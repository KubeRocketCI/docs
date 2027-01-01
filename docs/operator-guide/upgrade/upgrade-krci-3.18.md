---
title: "Upgrade KubeRocketCI v3.17 to 3.18"
description: "Upgrade KubeRocketCI 3.17 to 3.18: move Git access from SSH to HTTPS, set the GitServer url and secretRef, private CA, Argo CD credentials, rollback."
sidebar_label: "v3.17 to 3.18"
---
<!-- markdownlint-disable MD025 -->
<!--
Adding a 3.18 change to this guide:
- Add a `## Step N. (Classification) Title` step where the user does it. Steps before Breaking Changes run on 3.17.
- Renumber steps contiguously. Step 1 stays Verify Prerequisites.
- Update every `#step-N-...` anchor and every plain "Step N" mention after renumbering.
- Breaking change: add a bullet to Breaking Changes and Deprecations, with a link to its step.
- Required step: add an item to Post-Upgrade Verification, with a link to its step.
- Keep the front matter `description` within 160 characters.
- Run `npm run build` and check the log: broken anchors are reported as warnings, not errors.
- Link to this guide from other pages by page URL, not by step anchor. The edp-tekton chart prints this page URL.
- Steps 9 to 11 are one maintenance window. Do not put a step between them.
-->

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# Upgrade KubeRocketCI v3.17 to 3.18

<head>
  <link rel="canonical" href="https://docs.kuberocketci.io/docs/operator-guide/upgrade/upgrade-krci-3.18" />
</head>

KubeRocketCI 3.18 removes SSH between the platform and the Git servers. The platform reads and writes Git repositories over HTTPS only. Each `GitServer` must have two fields: `spec.url`, the HTTPS address of the Git server, and `spec.secretRef`, the Secret with the access token.

:::important
Back up the KubeRocketCI environment before starting the upgrade procedure. The separate backup of the GitServers in [Step 1](#step-1-required-verify-prerequisites) is required. Do not remove an SSH key or an SSH credential before [Step 14](#step-14-recommended-remove-the-ssh-keys-and-credentials): the [rollback](#rollback) needs them.
:::

`<namespace>` is the platform namespace (`krci` in the installation guides). Values are `edp-install` values; with [edp-cluster-add-ons](https://github.com/epam/edp-cluster-add-ons), nest them under `edp-install:` in `clusters/core/addons/kuberocketci/values.yaml`.

The upgrade has three parts:

1. Steps 1 to 7: prepare on 3.17. SSH stays in use.
2. Steps 9 to 11: one maintenance window with the builds stopped. Apply the 3.18 GitServer CRD, set `url` and `secretRef`, and upgrade the platform, directly after each other.
3. Steps 12 to 14: finish the move and, later, remove the SSH keys.

:::warning
Each GitServer is down from [Step 9](#step-9-required-apply-the-gitserver-crd-edp-codebase-operator) until [Step 11](#step-11-required-upgrade) ends. The 3.18 CRD does not have the fields that the 3.17 components read, and the 3.17 components do not read `url` and `secretRef`. Running applications are not affected. See [Outage Window](#outage-window).
:::

## Step 1. (Required) Verify Prerequisites

1. Confirm that the platform runs **3.17.x**, and write down the revision of the Helm release:

    ```bash title="Check the installed platform version"
    kubectl get configmap krci-config -n <namespace> -o jsonpath='{.data.edp_version}{"\n"}'
    helm list -n <namespace>
    ```

    `edp_version` is the version of `edp-install`. If you installed the component charts as separate releases, check the chart versions in the output of `helm list`.

2. Check that the cluster runs a Kubernetes version that 3.18 supports, see [Supported Versions](../../supported-versions.md). The 3.18 GitServer CRD needs it.
3. For GitLab, use GitLab 15.5 or later.
4. Check that each Git server permits Git over HTTPS.
5. Save the manifests of the ApplicationSets and your 3.17 values file.
6. Back up the GitServers:

    ```bash title="Back up the GitServers"
    kubectl get gitservers.v2.edp.epam.com -A -o yaml > gitservers-3.17.yaml
    ```

    The file has the names of the Secrets, not their values. After [Step 9](#step-9-required-apply-the-gitserver-crd-edp-codebase-operator), it is the only source of the old addresses, SSH ports, and Secret names. The [rollback](#rollback) needs it.

**Check:** `gitservers-3.17.yaml` shows `gitHost` and `nameSshKeySecret` for each GitServer.

## Step 2. (Required) Find the SSH Data

Run the commands on 3.17 and write down the results. After [Step 9](#step-9-required-apply-the-gitserver-crd-edp-codebase-operator), the commands no longer show the old hosts, ports, and Secret names.

```bash title="Find the GitServers to move"
# GitServers without url
kubectl get gitservers.v2.edp.epam.com -A -o json | jq -r '.items[] | select((.spec.url // "") == "") | [.metadata.namespace, .metadata.name, .spec.gitHost, (.spec.httpsPort|tostring)] | @tsv'

# GitServers without secretRef, with the name of the SSH Secret
kubectl get gitservers.v2.edp.epam.com -A -o json | jq -r '.items[] | select((.spec.secretRef.name // "") == "") | [.metadata.namespace, .metadata.name, .spec.nameSshKeySecret] | @tsv'
```

`<release>` is the Helm release that installed `edp-tekton`; with `edp-install`, the `edp-install` release. The object search below skips the objects of that release, because the upgrade replaces them. With Argo CD, the output can also list library objects.

```bash title="Find custom objects, Stages, and Secrets with SSH data"
# Objects with an SSH URL or SSH code
kubectl get applicationsets,pipelineruns,codebases,triggertemplates,triggerbindings,triggers,eventlisteners,pipelines,tasks -n <namespace> -o json | jq -r '.items[] | select(.metadata.annotations["meta.helm.sh/release-name"] != "<release>") | select([.spec | .. | strings | select(test("ssh://|git@|GIT_SSH|id_rsa|ssh-keyscan|gerrit-ssh-cmd"))] | length > 0) | .kind + "/" + .metadata.name'

# Environments with the Ansible deploy
kubectl get stages -n <namespace> -o custom-columns=NAME:.metadata.name,TEMPLATE:.spec.triggerTemplate | grep -E 'deploy-ansible[[:space:]]*$'

# Secrets of the GitServers with an SSH key. The output has key names and sizes, not values
kubectl get gitservers -n <namespace> -o json | jq -r '.items[].spec | .secretRef.name, .nameSshKeySecret | select((. // "") != "")' | sort -u | xargs -I{} kubectl describe secret {} -n <namespace> | grep -E '^Name:|^id_rsa'

# Secrets of the GitServers that a GitServer owns
kubectl get gitservers -n <namespace> -o json | jq -r '.items[].spec | .secretRef.name, .nameSshKeySecret | select((. // "") != "")' | sort -u | xargs -I{} kubectl get secret {} -n <namespace> -o json | jq -r '.metadata | select(any(.ownerReferences[]?; .kind == "GitServer")) | .name + "  owner: " + ([.ownerReferences[] | .kind + "/" + .name] | join(", "))'
```

In a clone of each repository with Git submodules, check each active branch:

```bash title="Find submodules with an SSH URL"
git grep -nE 'url[[:space:]]*=[[:space:]]*(ssh:|git:|[^/:[:space:]]+@)' -- .gitmodules
```

| Result | Correction |
|:-|:-|
| GitServer without `url` or `secretRef` | [Step 10](#step-10-required-set-url-and-secretref-on-each-gitserver) |
| `ApplicationSet` | [Step 12](#step-12-required-if-applicable-rewrite-the-applicationsets) |
| `PipelineRun` | After the upgrade, start a new run. A rerun keeps the old URL and fails |
| `Codebase` with an SSH clone source | No action. The existing Codebase stays valid |
| Custom `TriggerTemplate`, `TriggerBinding`, `Trigger`, `EventListener`, `Pipeline`, or `Task` | [Step 7](#step-7-required-if-applicable-update-custom-pipelines-submodules-and-environments) |
| Submodule, or Environment with `deploy-ansible` | [Step 7](#step-7-required-if-applicable-update-custom-pipelines-submodules-and-environments) |
| Secret with `id_rsa` | Keep the key now. Remove it in [Step 14](#step-14-recommended-remove-the-ssh-keys-and-credentials) |
| Secret that a GitServer owns | A deletion of the GitServer also deletes the Secret, also after the upgrade: 3.18 does not remove the owner. To keep the Secret, remove the owner reference |

## Step 3. (Required) Prepare the Git Server Secrets

In 3.18, the token of the GitServer Secret does all Git operations: API calls, clone, push, and tags. Each Secret has the keys `token`, `username`, and `secretString`.

| Git provider | `token` | `username` |
|:-|:-|:-|
| GitLab | Access token with the scope `api` and the role Maintainer | `oauth2` |
| Bitbucket | Atlassian API token as issued, not base64 encoded | `x-bitbucket-api-token-auth` |
| GitHub | Credential of a GitHub App | From the GitHub App |
| Gerrit | HTTP credential of the Gerrit user, not an SSH key | The Gerrit user name |

`secretString` is the webhook secret. Keep its current value. Write the token without a newline at its end: the operator refuses it.

:::warning
3.18 refuses a GitHub GitServer without a GitHub App. This guide does not yet describe how to create the GitHub App. Do not upgrade a platform with a GitHub GitServer before you have its GitHub App Secret.
:::

**Check:** `kubectl -n <namespace> describe secret <secret>` shows the keys `token`, `username`, and `secretString`.

**If skipped:** the GitServer fails after the upgrade with `has no value for required keys`.

For Gerrit, do this check after [Step 11](#step-11-required-upgrade).

### GitLab

1. Check the token:

    | Token | Coverage |
    |:-|:-|
    | Personal access token | All projects that the user can access |
    | Group access token | The projects of the group, including new projects |
    | Project access token | One project. It cannot create a project |

2. Check that the token reaches each repository that the SSH key reached, including the GitOps repository and submodules.
3. Check the rules for protected branches and tags. The platform now pushes with the identity of the token owner.
4. Check the expiry date. An expired token stops all Git operations.
5. Add `username` to the Secret. SSH continues to work. Keep `id_rsa`.

    ```bash title="Add username to a GitLab Secret"
    kubectl -n <namespace> patch secret <secret> -p '{"stringData":{"username":"oauth2"}}'
    ```

With External Secrets Operator, do not patch the Secret: the operator can remove the key. The 3.18 `edp-install` chart adds `username` to the `ci-gitlab` Secret that it creates. For your own `ExternalSecret`, add `username` there.

### Bitbucket

3.17 uses `token` as a base64 encoded value, and 3.18 refuses that value with HTTP status `401`. To keep 3.17 and the rollback working, do not change the existing Secret: create a second one.

:::note
The commands of this section are not tested on a platform.
:::

1. Check the [scopes of your API token](../../user-guide/add-git-server.md#integration-procedure). 3.18 also needs `delete:webhook:bitbucket` and `read:pipeline:bitbucket`. You cannot add a scope to an existing token: if one is missing, create a new token.
2. Create the Secret `ci-bitbucket-https`. It gets the `secretString` of `ci-bitbucket`, so the existing webhooks stay valid.

    To use the token of `ci-bitbucket`, run this command. It prints no value:

    ```bash title="Create the Secret with the existing token"
    kubectl -n <namespace> get secret ci-bitbucket -o json |
      jq '{apiVersion:"v1",kind:"Secret",type:.type,
        metadata:{name:"ci-bitbucket-https",labels:{"app.edp.epam.com/secret-type":"repository"}},
        data:{token:(.data.token|@base64d|@base64d|sub("^[^:]*:";"")|@base64),
          username:("x-bitbucket-api-token-auth"|@base64),
          secretString:.data.secretString}}' |
      kubectl -n <namespace> create -f -
    ```

    To use a new token, run `read -rs BITBUCKET_TOKEN`, paste the token, and press **Enter**. Then run these commands:

    ```bash title="Create the Secret with a new token"
    kubectl create secret generic ci-bitbucket-https --namespace <namespace> \
      --from-file=token=<(printf %s "$BITBUCKET_TOKEN") \
      --from-literal=username=x-bitbucket-api-token-auth \
      --from-file=secretString=<(kubectl get secret ci-bitbucket -n <namespace> -o jsonpath='{.data.secretString}' | base64 -d)
    kubectl label secret ci-bitbucket-https --namespace <namespace> app.edp.epam.com/secret-type=repository
    unset BITBUCKET_TOKEN
    ```

3. Name `ci-bitbucket-https` in `secretRef` in [Step 10](#step-10-required-set-url-and-secretref-on-each-gitserver) and in the values of [Step 11](#step-11-required-upgrade).

With External Secrets Operator, do not create the second Secret: `secretRef` names `ci-bitbucket`. The 3.18 `edp-install` chart adds `username` to this Secret and reads `token` from your secret store. Change the token in the store in [Step 11](#step-11-required-upgrade), not before.

### Gerrit

The Gerrit operator of 3.18 (2.28.0) creates the Secret `ci-gerrit`. The Secret does not exist on 3.17: set its name in [Step 10](#step-10-required-set-url-and-secretref-on-each-gitserver) anyway. If you install the Gerrit operator outside `edp-install`, upgrade it in [Step 11](#step-11-required-upgrade) too. It needs Gerrit 3.14 or later.

Do not name the SSH Secret `gerrit-ciuser-sshkey` in `secretRef`. 3.17 uses it: keep it until [Step 14](#step-14-recommended-remove-the-ssh-keys-and-credentials).

## Step 4. (Required if applicable) Prepare the CA Certificate (edp-install)

Applies if a Git server uses a certificate of a private CA. The platform components read the CA from the Secret `custom-ca-certificates` in the platform namespace, key `ca.crt`. See [Custom Certificates](../advanced-installation/custom-certificates.md).

1. Create the Secret before the upgrade. With the CA values and without the Secret, the Pods do not start.

    ```bash title="Create the CA Secret"
    kubectl create secret generic custom-ca-certificates --from-file=ca.crt=<ca.pem> -n <namespace>
    ```

    If the Secret exists with another key, such as `CA.crt`, add the key `ca.crt`. Key names are case-sensitive. Keep the old key while a volume mounts it.

2. Add these values in [Step 11](#step-11-required-upgrade). The file `values-custom-certs.yaml` of the `edp-install` chart holds them.

    ```yaml title="values.yaml"
    codebase-operator:
      caCerts:
        enabled: true
        secret: custom-ca-certificates

    edp-tekton:
      interceptor:
        caCerts:
          enabled: true
          secret: custom-ca-certificates
      reporter:
        caCerts:
          enabled: true
          secret: custom-ca-certificates
      kaniko:
        customCert: true

    gitfusion:
      caCerts:
        enabled: true
        secret: custom-ca-certificates
    ```

3. Remove your own volumes that mount the same CA into these components.
4. Argo CD does not read this Secret. Add the CA to its ConfigMap `argocd-tls-certs-cm`, with the host name of the Git server as the key.

After a later change of the CA, restart the components that mount the Secret.

**Check:** `kubectl -n <namespace> describe secret custom-ca-certificates` shows the key `ca.crt`.

**If skipped:** connections to the Git server fail with `x509: certificate signed by unknown authority`.

## Step 5. (Required if applicable) Add an Argo CD HTTPS Credential

Applies if Argo CD reads Git repositories over SSH. Add the HTTPS credential next to the SSH credential. Keep the SSH credential: the current Applications use it.

| Git provider | `<username>` | Token |
|:-|:-|:-|
| GitLab | `oauth2` | Scope `read_repository` |
| Bitbucket | `x-bitbucket-api-token-auth` | Atlassian API token |
| Gerrit | `edp-ci` | HTTP password of this user, in the Secret `gerrit-ciuser-password` |

The `argocd-diff-preview` add-on has its own repository credential, which this guide does not cover. Check it: after the move, Applications use HTTPS.

1. Write the token to the file `~/argocd-token`.
2. Create the repository credential template. Use a different Secret name for each credential.

    ```bash title="Create an HTTPS repository credential"
    tr -d '\r\n' < ~/argocd-token |
      kubectl create secret generic argocd-bootstrap-repo -n argocd \
        --from-literal=type=git \
        --from-literal=url="https://<host>/<group>/" \
        --from-literal=username="<username>" \
        --from-file=password=/dev/stdin
    kubectl label secret argocd-bootstrap-repo -n argocd argocd.argoproj.io/secret-type=repo-creds
    ```

3. Delete the file `~/argocd-token`.
4. Permit the HTTPS URLs in the AppProjects. Run the command for `core` and for `krci`:

    ```bash title="Permit HTTPS repositories in an AppProject"
    kubectl patch appproject core -n argocd --type=json -p='[{"op":"add","path":"/spec/sourceRepos/-","value":"https://<host>/<group>/**"}]'
    ```

    `*` does not match `/`: for GitLab subgroups, use `**`. Add the same entries to the `sourceRepos` values of your Argo CD charts, so that a new installation has them.

**Check:** `kubectl -n argocd describe secret <secret-name>` shows the keys `password`, `type`, `url`, and `username`.

**If skipped:** after the upgrade, Argo CD cannot read a new `https://` repository URL, or reports that the repository is not permitted in the project.

## Step 6. (Required if applicable) Move the Add-Ons Repository URLs to HTTPS

Applies if Argo CD reads your `edp-cluster-add-ons` repository or your pipelines repository over SSH.

:::note
This step is not tested with Applications that Argo CD reads from Git.
:::

1. In your add-ons repository, set `https://` URLs in:

    - `clusters/core/apps/values.yaml`: `repoUrl` and `kuberocketci-pipelines.repoUrl`;
    - `clusters/core/bootstrap-addons.yaml`: `spec.source.repoURL`.

2. Commit and push the change.
3. Apply the root Application, then sync it:

    ```bash title="Apply the root Application"
    kubectl apply -f clusters/core/bootstrap-addons.yaml
    ```

**Check:** the Applications of the add-ons are in sync.

**If skipped:** the add-ons lose access to the repository when you remove the SSH credential in [Step 14](#step-14-recommended-remove-the-ssh-keys-and-credentials).

## Step 7. (Required if applicable) Update Custom Pipelines, Submodules, and Environments

Prepare the changes of custom Tekton resources now, and apply them together with [Step 11](#step-11-required-upgrade): the 3.17 library uses the old names.

- **Workspace name.** Rename the workspace `ssh-creds` to `git-creds` in custom Pipelines and TriggerTemplates. The commands of [Step 2](#step-2-required-find-the-ssh-data) do not find this name.
- **Clone URL.** In a custom TriggerBinding, use `$(extensions.gitServer.cloneUrl)`. With a library TriggerTemplate, also pass `gitSecretName`; without it, the run hangs until the timeout.
- **SSH code.** Remove `GIT_SSH`, `ssh-keyscan`, and `id_rsa` from the Git access of custom Tasks. An SSH key for other access, such as Ansible to its target hosts, can stay. The library Git Tasks refuse a URL that does not start with `https://`.
- **Gerrit.** Replace the Task `gerrit-ssh-cmd` with `gerrit-set-review`.
- **Status Tasks.** Pass the host or the HTTPS clone URL to each step that uses `github-set-status`, `gitlab-set-status`, or `bitbucket-set-status`. The Tasks have no default host.
- **Submodules.** The 3.18 `git-clone` Task has no SSH key. Before the upgrade, use a relative URL in `.gitmodules`, on each active branch. An `https://` URL works only after [Step 11](#step-11-required-upgrade): the 3.17 build has no HTTPS credential.
- **Ansible deploy.** The built-in pipeline `deploy-ansible` is removed. To continue with Ansible, create a [custom deploy pipeline](../cd/deploy-rpm.md#custom-pipeline-approach) with its own name that clones the GitOps repository over HTTPS, and select it for each Environment that uses `deploy-ansible`. Ansible can still connect to the target hosts with the Secret `cd-ansible-ssh-key`. `deploy-ansible-awx` stays.

**Check:** the commands of [Step 2](#step-2-required-find-the-ssh-data) for Stages and submodules print nothing.

**If skipped:** custom pipelines fail with a missing workspace, submodules fail to clone, and an Environment with `deploy-ansible` cannot deploy.

## Step 8. (Informational) Breaking Changes and Deprecations

- The 3.18 GitServer CRD requires `spec.url` and `spec.secretRef`. It does not have the 3.17 fields `gitHost`, `httpsPort`, `sshPort`, `gitUser`, and `nameSshKeySecret` — see [Step 9](#step-9-required-apply-the-gitserver-crd-edp-codebase-operator) and [Step 10](#step-10-required-set-url-and-secretref-on-each-gitserver).
- `kubectl apply` refuses a GitServer manifest with a 3.17 field. The message can be long, because it can contain the full object. It ends with `strict decoding error: unknown field "spec.gitHost"` — see [Step 10](#step-10-required-set-url-and-secretref-on-each-gitserver).
- The Secret of a GitServer needs `token`, `username`, and `secretString` — see [Step 3](#step-3-required-prepare-the-git-server-secrets).
- The status of a GitServer comes from an authenticated API call. A wrong or expired token gives `connected: false`.
- A GitHub GitServer requires a GitHub App, and a Bitbucket token is no longer base64 encoded — see [Step 3](#step-3-required-prepare-the-git-server-secrets).
- A new Codebase with an SSH clone source is refused: `spec.repository.url must start with https://`.
- The `codebase-operator.knownHosts` values are not used. Keep them until the rollback period ends.
- The `gitServers` values of `edp-tekton` take `url` and `secretRef` — see [Step 11](#step-11-required-upgrade).
- The `ci-gitlab` and `ci-bitbucket` ExternalSecrets of `edp-install` write `username` and no `id_rsa`.
- `deploy-ansible` and `gerrit-ssh-cmd` are removed, the workspace `ssh-creds` is `git-creds`, and SSH submodules fail — see [Step 7](#step-7-required-if-applicable-update-custom-pipelines-submodules-and-environments).
- The Gerrit operator 2.28.0 uses the REST API only, and its Gerrit has no SSH daemon: developers clone and push over HTTPS. The values `global.gerritSSHPort` and `gerrit.sshHostKeys` are removed.
- A new Environment gets an `https://` repository URL. Existing ApplicationSets do not change — see [Step 12](#step-12-required-if-applicable-rewrite-the-applicationsets).

## Step 9. (Required) Apply the GitServer CRD (edp-codebase-operator)

This step starts the maintenance window. From here until [Step 11](#step-11-required-upgrade) ends, each GitServer is down: the 3.17 components read an empty host and an empty Secret name.

Before the window:

1. Write the command of [Step 10](#step-10-required-set-url-and-secretref-on-each-gitserver) for each GitServer, with its `url` and Secret name.
2. Prepare the values of [Step 11](#step-11-required-upgrade).
3. Check the file `gitservers-3.17.yaml` of [Step 1](#step-1-required-verify-prerequisites). If a GitServer changed after the backup, make the backup again. Do not make it after the CRD step: the API server hides the old fields then, and the next write of a GitServer deletes them.
4. Read the `codebase-operator` version in the dependencies of the `edp-install` 3.18.0 chart. It is `<codebase-operator-version>` in the command below:

    ```bash title="Read the codebase-operator version"
    helm show chart epamedp/edp-install --version 3.18.0
    ```

5. Find the chart objects that you changed with `kubectl`, for example a patched Task. With Helm 4, they stop the upgrade with a conflict. Move the changes to your values, or write them down: the upgrade replaces them.

    ```bash title="Find chart objects that were changed with kubectl"
    kubectl get tasks,pipelines,triggertemplates,triggerbindings,deployments,configmaps -n <namespace> -o json --show-managed-fields | jq -r '.items[] | select(.metadata.annotations["meta.helm.sh/release-name"]) | select(any(.metadata.managedFields[]; .manager | test("^kubectl(-(patch|edit|replace|set|client-side-apply))?$"))) | .kind + "/" + .metadata.name'
    ```

6. Stop the builds. Tell the teams not to push, merge, or create Codebases and Environments until the window ends. Wait until no build, review, or deploy is running.

Then do Steps 9, 10, and 11 directly after each other.

`helm upgrade` does not update the CRDs of an existing release. Apply the 3.18 GitServer CRD:

```bash title="Apply the GitServer CRD"
kubectl apply --server-side --force-conflicts -f https://raw.githubusercontent.com/epam/edp-codebase-operator/v<codebase-operator-version>/deploy-templates/crds/v2.edp.epam.com_gitservers.yaml
```

If you use the Gerrit operator, replace its CRD too. The 3.17 CRD requires a field that the 2.28.0 chart does not set. Use `kubectl replace`, not `kubectl apply`:

```bash title="Replace the Gerrit CRD"
kubectl replace -f https://raw.githubusercontent.com/epam/edp-gerrit-operator/v2.28.0/deploy-templates/crds/v2.edp.epam.com_gerrits.yaml
```

With Argo CD, turn off the automatic sync of the `in-cluster-kuberocketci` Application, if it is on, and do not sync the Application before [Step 11](#step-11-required-upgrade): a sync of the 3.17 chart applies the 3.17 CRDs again. This order is not tested with Argo CD.

**Check:** `kubectl get gitservers -n <namespace>` shows the column `URL` in place of `HOST`. `CONNECTED` can stay `true` for some seconds. Then each GitServer shows the error `failed to get secret : resource name may not be empty`. This error is expected until [Step 11](#step-11-required-upgrade).

Do not use the status of the Codebases as a check in the window: a Codebase can stay available while its GitServer is down.

**If skipped:** the command of [Step 10](#step-10-required-set-url-and-secretref-on-each-gitserver) prints `unknown field` warnings and changes nothing, and the 3.17 CRD refuses the GitServers of the 3.18 chart.

## Step 10. (Required) Set url and secretRef on Each GitServer

Run the command for each GitServer, including those of the chart values. Set both fields in one command: the API server refuses a change that sets only one of them.

```bash title="Move a GitServer to HTTPS"
kubectl patch gitserver <name> -n <namespace> --type merge -p '{"spec":{"url":"https://<host>","secretRef":{"name":"<secret>"}}}'
```

`url` is `https://<host>` or `https://<host>:<port>`. [Step 2](#step-2-required-find-the-ssh-data) printed the old host and HTTPS port:

- The host is a DNS name in lower case or an IP address, with an IPv6 address in brackets.
- Do not write port `443`, a path, a final `/`, or credentials.
- For Bitbucket, use `https://bitbucket.org`.
- For Gerrit, use its HTTPS address. An in-cluster name without HTTPS, such as `gerrit.edp`, does not work.

`<secret>` is the Secret of [Step 3](#step-3-required-prepare-the-git-server-secrets). The API server refuses a wrong `url`. The command also deletes the old fields of the GitServer: their values are only in `gitservers-3.17.yaml`.

If you keep the manifest of a GitServer in Git, change it too: remove `gitHost`, `httpsPort`, `sshPort`, `gitUser`, and `nameSshKeySecret`, and set `url` and `secretRef`.

For a GitServer that is not in the `gitServers` values, and whose Secret is not named `ci-<provider>`, add the Secret name to your values for [Step 11](#step-11-required-upgrade). Otherwise the platform loses its webhook events, and the Git server still receives HTTP `202`.

```yaml title="values.yaml"
edp-tekton:
  extraGitServerSecretNames:
    - <secret>
```

**Check:** both commands for GitServers of [Step 2](#step-2-required-find-the-ssh-data) print nothing. The GitServers are still down: the 3.17 components do not read the new fields. Go to [Step 11](#step-11-required-upgrade) at once.

**If skipped:** a GitServer of the chart values gets both fields from the chart in [Step 11](#step-11-required-upgrade). Each other GitServer stays down, and no Codebase on it is available until you set the fields.

## Step 11. (Required) Upgrade

:::note
An upgrade of one `edp-install` release from 3.17 to 3.18 is not tested as a whole. Rehearse it before you upgrade production.
:::

:::warning
With External Secrets Operator, the 3.18 `edp-install` chart removes `id_rsa` from the `ci-gitlab` Secret. Keep the SSH key in your secret store for the rollback. For Bitbucket, save the old value of the store before you change it: 3.17 needs it.
:::

In your values, change each `gitServers` entry: replace `host` and `httpsPort` with `url`, remove `nameSshKeySecret`, `gitUser`, and `sshPort`, and set `secretRef`. Use the same `url` and Secret as in [Step 10](#step-10-required-set-url-and-secretref-on-each-gitserver). `quickLink.host` and `webhook.url` do not change.

```yaml title="values.yaml"
edp-tekton:
  gitServers:
    my-gitlab:
      gitProvider: gitlab
      url: https://gitlab.example.com
      secretRef:
        name: ci-gitlab
```

Add the values of [Step 4](#step-4-required-if-applicable-prepare-the-ca-certificate-edp-install) and [Step 10](#step-10-required-set-url-and-secretref-on-each-gitserver), if they apply.

<Tabs
  defaultValue="addons"
  values={[
    {label: 'edp-cluster-add-ons (recommended)', value: 'addons'},
    {label: 'Helm', value: 'helm'},
    {label: 'Component charts', value: 'components'}
  ]}>

  <TabItem value="addons">

  **1.** In your `edp-cluster-add-ons` repository, update the chart version in `clusters/core/addons/kuberocketci/Chart.yaml`:

  ```yaml title="clusters/core/addons/kuberocketci/Chart.yaml"
  apiVersion: v2
  name: edp-install
  version: 3.18.0
  appVersion: 3.18.0
  dependencies:
    - name: edp-install
      version: 3.18.0
      repository: https://epam.github.io/edp-helm-charts/stable
  ```

  **2.** Make the values changes in `clusters/core/addons/kuberocketci/values.yaml`, under `edp-install:`.

  **3.** Commit, push, and sync the `in-cluster-kuberocketci` Application.

  </TabItem>

  <TabItem value="helm">

  ```bash title="Run the Helm upgrade"
  # Update the Helm repository
  helm repo update

  # Confirm the target chart version is available
  helm search repo epamedp/edp-install --versions | grep 3.18.0

  # Preview changes against your values
  helm diff upgrade <release-name> epamedp/edp-install \
    --version 3.18.0 \
    -f values.yaml \
    -n <namespace>

  # Run the upgrade
  helm upgrade --install <release-name> epamedp/edp-install \
    --version 3.18.0 \
    -f values.yaml \
    -n <namespace> \
    --timeout 10m \
    --wait
  ```

  </TabItem>

  <TabItem value="components">

  For component charts that you installed as separate releases. The versions are in the dependencies of the `edp-install` 3.18.0 chart. A component chart has no first level in its values: `edp-tekton.gitServers` of this guide is `gitServers` in the values of `edp-tekton`.

  Upgrade the charts in this order:

  ```bash title="Upgrade the component charts"
  helm upgrade codebase-operator epamedp/codebase-operator --version <version> -f codebase-operator.yaml -n <namespace> --timeout 10m --wait
  helm upgrade cd-pipeline-operator epamedp/cd-pipeline-operator --version <version> -f cd-pipeline-operator.yaml -n <namespace> --timeout 10m --wait
  helm upgrade edp-tekton epamedp/edp-tekton --version <version> -f edp-tekton.yaml -n <namespace> --timeout 10m --wait
  helm upgrade gitfusion epamedp/gitfusion --version <version> -f gitfusion.yaml -n <namespace> --timeout 10m --wait
  ```

  Then upgrade your other platform charts.

  </TabItem>
</Tabs>

The chart refuses a wrong `gitServers` entry. It names the first wrong entry only:

| Message | Correction |
|:-|:-|
| `gitServers.<name>: SSH is not supported: remove ...` | Remove the listed SSH keys and set `secretRef.name` |
| `gitServers.<name>: url replaces host and httpsPort: remove ...` | Replace the listed keys with `url` |
| `gitServers.<name>: a <provider> GitServer requires url, ...` | Set `url` |
| `gitServers.<name>: a <provider> GitServer requires secretRef.name. ...` | Set `secretRef.name` |

If the API server refuses a `url` during `helm upgrade`, Helm has already changed other objects and the release is `failed`. Correct the value and run the upgrade again.

With Helm 4, `helm upgrade` can stop with `UPGRADE FAILED: conflict`. This occurs for a chart object that you changed with `kubectl patch` or `kubectl edit`, and for `LISTEN_ADDR`, which the Gerrit operator of 3.17 owns. Move your own changes to the values, then add `--force-conflicts` to the command one time: the flag replaces the changes in the cluster with the chart content.

For Bitbucket with External Secrets Operator, put the API token into the store directly after the upgrade, then refresh the Secret. This command is not tested:

```bash title="Refresh the Bitbucket Secret"
kubectl annotate externalsecret ci-bitbucket -n <namespace> force-sync=$(date +%s) --overwrite
```

**Check:** all Pods are `Running`, and each GitServer shows `CONNECTED` `true`. The GitServers can need about 30 seconds after the upgrade to connect. The maintenance window ends here.

**If skipped:** each GitServer stays down: the 3.17 components do not work with the 3.18 GitServer CRD.

## Step 12. (Required if applicable) Rewrite the ApplicationSets

Applies if [Step 2](#step-2-required-find-the-ssh-data) found an `ApplicationSet`. Do this step after [Step 5](#step-5-required-if-applicable-add-an-argo-cd-https-credential), when no deploy is running. The rewrite changes the Applications in place: it starts no sync and deletes nothing.

With the Gerrit operator, do this step directly after [Step 11](#step-11-required-upgrade). Gerrit then has no SSH daemon, and Argo CD cannot read the `ssh://` URLs.

1. Read an SSH URL of the ApplicationSet. It has the form `ssh://<ssh-user>@<ssh-host>:<ssh-port>/<path>`. For Gerrit, the user is usually `edp-ci`. For Bitbucket, the host is `ssh.bitbucket.org`.
2. Create the file `rewrite.jq` with these values. `<url>` is the `url` of the GitServer.

    ```text title="rewrite.jq"
    def https: gsub("ssh://<ssh-user>@<ssh-host>:<ssh-port>/(?<p>[A-Za-z0-9_./-]+)"; "<url>/\(.p).git");
    .spec |= walk(if type == "string" then https else . end)
    ```

3. Rewrite each ApplicationSet. On a conflict error, run the command again.

    ```bash title="Rewrite the URLs of an ApplicationSet"
    kubectl get applicationset <name> -n <namespace> -o json | jq -f rewrite.jq | kubectl replace -f -
    ```

4. Check the new URLs. The filter adds `.git`: if an old URL ended with `.git`, remove the second one.

A URL can be inside the text of `templatePatch`, which the Applications do not show until an Environment uses custom values. Check the ApplicationSets, not only the Applications.

The rewrite is not tested with an HTTPS port other than `443`, with Gerrit, or with Bitbucket.

**Check:** the object search of [Step 2](#step-2-required-find-the-ssh-data) lists no `ApplicationSet`.

**If skipped:** existing Environments keep using the SSH credential, and their deploys fail after [Step 14](#step-14-recommended-remove-the-ssh-keys-and-credentials). With the Gerrit operator, they fail from [Step 11](#step-11-required-upgrade).

## Step 13. (Required) Post-Upgrade Verification

```bash title="Verify pods, component versions, and GitServers"
# All pods should return to Running
kubectl get pods -n <namespace>

# Confirm the platform components are on their 3.18 image tags
kubectl get deployment -n <namespace> \
  -o custom-columns=NAME:.metadata.name,IMAGE:'.spec.template.spec.containers[0].image'

# Each GitServer shows its URL and CONNECTED true
kubectl get gitservers -n <namespace>
```

For a failed GitServer, read `status.error`. `<host>` can include a port. For more errors, see [Git Server Status Errors](../troubleshooting/git-server-errors.md).

| Status error | Correction |
|:-|:-|
| `GitServer <name> has no url: set spec.url, for example https://git.example.com or https://git.example.com:8443` | Run the command of [Step 10](#step-10-required-set-url-and-secretref-on-each-gitserver) |
| `GitServer <name> has no secretRef: set spec.secretRef.name` | Run the command of [Step 10](#step-10-required-set-url-and-secretref-on-each-gitserver) |
| `GitServer <name>: spec.url must be https://bitbucket.org for Bitbucket` | Set this `url` with the command of [Step 10](#step-10-required-set-url-and-secretref-on-each-gitserver) |
| `GitServer secret <secret> has no value for required keys: ...` | Add the keys, see [Step 3](#step-3-required-prepare-the-git-server-secrets) |
| `GitLab host <host> refused the credential: HTTP status 401 Unauthorized` | Correct `token` in the Secret |
| `failed to connect to GitLab host <host>: x509: certificate signed by unknown authority: set caCerts.enabled and caCerts.secret in the values of the codebase-operator chart` | [Step 4](#step-4-required-if-applicable-prepare-the-ca-certificate-edp-install) |

A GitServer that you did not move shows the first two errors together, one on each line. One command of [Step 10](#step-10-required-set-url-and-secretref-on-each-gitserver) corrects both. For Bitbucket, the first error is `spec.url must be https://bitbucket.org for Bitbucket`. A Codebase on this GitServer shows only the `url` error.

The connection errors name the Git provider of the GitServer. A corrected GitServer recovers without a restart; its repository lists in gitfusion can take about one minute.

A webhook event for a GitServer without `url` or `secretRef` is lost. After the correction, write `/recheck` in the merge request.

Then verify:

- [ ] Each GitServer shows `CONNECTED` `true` (see [Step 10](#step-10-required-set-url-and-secretref-on-each-gitserver))
- [ ] For each Git server, a merge request starts a review, and a merge starts a build that pushes a Git tag: the connection check does not prove clone and push
- [ ] A deploy to an existing Environment and a deploy to a new Environment pass (see [Step 5](#step-5-required-if-applicable-add-an-argo-cd-https-credential) and [Step 12](#step-12-required-if-applicable-rewrite-the-applicationsets))
- [ ] The object search of [Step 2](#step-2-required-find-the-ssh-data) lists only old PipelineRuns, existing Codebases, and custom Tasks that use an SSH key for other access than Git
- [ ] (If used) Custom pipelines and a build of a repository with submodules pass (see [Step 7](#step-7-required-if-applicable-update-custom-pipelines-submodules-and-environments))
- [ ] (Private CA) The logs of the interceptor, the reporter, and gitfusion have no `x509` error (see [Step 4](#step-4-required-if-applicable-prepare-the-ca-certificate-edp-install))

## Step 14. (Recommended) Remove the SSH Keys and Credentials

:::warning
After this step, the [rollback](#rollback) is not possible. Do it after the rollback period ends and [Step 13](#step-13-required-post-upgrade-verification) passes.
:::

1. Confirm that no Application and no ApplicationSet has an SSH URL. Run the object search of [Step 2](#step-2-required-find-the-ssh-data) for the platform namespace and for each other namespace with ApplicationSets, such as `argocd`: it finds a URL inside `templatePatch`. Then run this command for the Applications of all namespaces. It prints nothing:

    ```bash title="Find Applications and ApplicationSets with an SSH URL"
    kubectl get applications,applicationsets -A -o json | jq -r '.items[]|select([.spec|..|strings|select(startswith("ssh://"))]|length>0)|.kind+"/"+.metadata.name'
    ```

2. Remove the Argo CD SSH credentials and the `ssh://` entries of the AppProjects.
3. Remove the key `id_rsa` from the GitServer Secrets that [Step 2](#step-2-required-find-the-ssh-data) found, and from your secret store.
4. Remove the Secret `cd-ansible-gitops-key` and the `knownHosts` values. Remove the Secret `cd-ansible-ssh-key` only if no custom deploy pipeline uses it.
5. If you use the Gerrit operator, remove the Secrets `gerrit-admin`, `gerrit-ciuser-sshkey`, and `gerrit-argocd-sshkey`. Version 2.28.0 does not use them. Keep the `gerrit-*-password` Secrets.
6. Remove the public SSH keys of the platform and of Argo CD from the Git servers.

**Check:** a new build and a new deploy pass, and all Applications are in sync.

**If skipped:** nothing fails, but SSH keys without a use keep their access to the Git servers.

## Rollback

:::warning
This procedure is for component charts that are separate releases. Do not start it with one `edp-install` release: a way back for that release is not tested. `helm upgrade` with a component chart would replace the whole release.
:::

:::warning
This procedure does not restore Gerrit of the Gerrit operator. 3.17 connects to Gerrit over SSH, and Gerrit of version 2.28.0 has no SSH daemon. A move back of the Gerrit operator is not tested.
:::

A rollback to 3.17 is possible until [Step 14](#step-14-recommended-remove-the-ssh-keys-and-credentials). It needs:

- the file `gitservers-3.17.yaml` of [Step 1](#step-1-required-verify-prerequisites);
- your 3.17 values file;
- the key `id_rsa` in the GitServer Secret or in your secret store;
- the public SSH key on the Git server;
- the Argo CD SSH credential;
- the SSH host keys of a self-hosted Git server in `codebase-operator.knownHosts.entries`;
- for Bitbucket, the old Secret.

:::note
This rollback is tested with GitLab and component charts as separate releases, with a build on 3.17 after it. A `helm rollback`, a rollback through Argo CD, and a rollback with Bitbucket are not tested.
:::

With External Secrets Operator, check that the `ci-gitlab` Secret has `id_rsa` again. The steps below do not restore it: the 3.17 `ExternalSecret` of `edp-install` writes it from the secret store, which is not tested. For Bitbucket, restore the old value in the store.

1. Stop the builds. Each GitServer is down from the CRD change until 3.17 has its old fields again.
2. If you created a GitServer on 3.18, save its `url` and Secret name. The 3.17 CRD hides them:

    ```bash title="Save the GitServers of 3.18"
    kubectl get gitservers.v2.edp.epam.com -A -o yaml > gitservers-3.18.yaml
    ```

3. Apply the GitServer CRD of 3.17:

    ```bash title="Apply the GitServer CRD of 3.17"
    kubectl apply --server-side --force-conflicts -f https://raw.githubusercontent.com/epam/edp-codebase-operator/v2.38.0/deploy-templates/crds/v2.edp.epam.com_gitservers.yaml
    ```

    Do this before the charts. The 3.18 CRD refuses the GitServers of the 3.17 chart. With the 3.18 CRD, the patch with the old fields prints `unknown field` warnings and `patched (no change)`: it writes nothing and reports no error.

    **Check:** `kubectl get gitservers -n <namespace>` shows the column `HOST` in place of `URL`. A GitServer with an empty `HOST` can still show `CONNECTED` `true`: it does not work.

4. With your 3.17 values, move the charts back with `helm upgrade` in this order:

    1. `edp-tekton` 0.30.0;
    2. `codebase-operator` 2.38.0;
    3. `cd-pipeline-operator` 2.35.0 and `gitfusion` 0.8.1.

    A GitServer of the chart values gets its old fields from the `edp-tekton` chart. Until the operator is back, the GitServers can show `has no url` and `has no secretRef`. If Helm 4 stops with a conflict, see [Step 11](#step-11-required-upgrade).

    Then make your own changes of the 3.17 chart objects again, for example a patched Task. The upgrade and this step replace them with the chart content, and builds that need them fail.

5. Put the old fields back on each GitServer that has an empty `HOST` column. These are the GitServers outside the chart values. A GitServer of the chart values can also have an empty column if [Step 11](#step-11-required-upgrade) did not complete. Take the values from `gitservers-3.17.yaml`:

    ```bash title="Return a GitServer to SSH"
    kubectl patch gitserver <name> -n <namespace> --type merge -p '{"spec":{"gitHost":"<host>","httpsPort":<https-port>,"sshPort":<ssh-port>,"gitUser":"<git-user>","nameSshKeySecret":"<secret>"}}'
    ```

    Without the old fields, the GitServer shows `failed to get secret : resource name may not be empty`, and its Codebases fail. For a GitServer that you created on 3.18, take the host and the port from its `url` in `gitservers-3.18.yaml`. `<https-port>` is `443` if `url` has no port, and `<git-user>` is `git`. Its Secret needs `id_rsa`.

6. Check each GitServer. `CONNECTED` `true` is not sufficient: 3.17 shows it without a connection check if the Secret has no `id_rsa`.

    - `kubectl get gitservers -n <namespace>` shows a value in `HOST` and `CONNECTED` `true`.
    - `kubectl -n <namespace> describe secret <secret>` shows the key `id_rsa`.
    - One build for each Git server passes.
7. 3.17 can make a GitServer the owner of its SSH Secret. Run the owner command of [Step 2](#step-2-required-find-the-ssh-data) again before you delete a GitServer.

Argo CD can stay on HTTPS. Keep both credentials: the rewritten ApplicationSets use HTTPS, and an Environment created on 3.17 gets an SSH URL.

To upgrade again, repeat the steps from [Step 9](#step-9-required-apply-the-gitserver-crd-edp-codebase-operator). The 3.17 CRD does not have `url` and `secretRef`: the next write of a GitServer deletes them.

## Outage Window

| Case | Effect |
|:-|:-|
| Each GitServer, from [Step 9](#step-9-required-apply-the-gitserver-crd-edp-codebase-operator) until [Step 11](#step-11-required-upgrade) ends | Down. Reviews, builds, branch lists, and changes of Codebases do not work. The 3.18 CRD hides the old fields from the 3.17 components, which do not read `url` and `secretRef` |
| A GitServer without `url` and `secretRef` after [Step 11](#step-11-required-upgrade) | Down until you set both fields |
| Deploys of existing Environments on Gerrit of the Gerrit operator | Fail from [Step 11](#step-11-required-upgrade) until you do [Step 12](#step-12-required-if-applicable-rewrite-the-applicationsets) |
| Running applications | Not affected |
| Webhook events during the window | Can be lost. Send them again from the Git server |

Example from a small test cluster with four GitServers and component charts, with prepared commands and the images on the node:

| Procedure | GitServers connected again | Last chart done |
|:-|:-|:-|
| Upgrade, from [Step 9](#step-9-required-apply-the-gitserver-crd-edp-codebase-operator) | After 22 seconds | After 63 seconds |
| Rollback, from the CRD change | After 68 seconds | After 67 seconds |

Plan more time: image downloads and corrections make the window longer.
