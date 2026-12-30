---
title: "KubeRocketCI 3.18 Removes SSH for Git Access"
description: "KubeRocketCI 3.18 connects to GitHub, GitLab, and Bitbucket over HTTPS only. See if the change affects your installation and what to prepare on 3.17."
slug: kuberocketci-3-18-removes-ssh-git-access
tags: [KubeRocketCI, GitLab, Argo CD, Security, Migration, Kubernetes, Platform Engineering, GitOps]
keywords: [kuberocketci 3.18 upgrade, kuberocketci remove ssh, gitlab https access token ci/cd, migrate git ssh to https kubernetes, argo cd https repository credentials, argo cd repo-creds gitlab token, gitlab oauth2 username token, git submodules ssh to https, external secrets gitlab token, private ca git server kubernetes]
image: https://docs.kuberocketci.io/img/kuberocketci-social-card.jpg
authors: [sergk]
hide_table_of_contents: false
last_update:
  date: 2027-01-01
---

# KubeRocketCI 3.18 Removes SSH for Git Access

KubeRocketCI 3.18 stops using SSH between the platform and your Git servers. The platform and Argo CD read and write Git repositories over HTTPS, with a token in place of an SSH key. Release 3.17 is the last release that supports SSH. If you prepare the tokens and the Argo CD credential on 3.17, the maintenance window of the upgrade stays short.

<!--truncate-->

## Does This Affect You?

Each GitHub, GitLab, or Bitbucket Git Server needs a change at the upgrade, also one that uses no SSH key. You have more to prepare if at least one of these statements is true:

- A Git Server in KubeRocketCI connects to GitHub, GitLab, or Bitbucket with an SSH key.
- Argo CD reads your repositories with an SSH key, or an Application or ApplicationSet has an `ssh://` URL.
- A custom pipeline or trigger uses an SSH key or an SSH clone URL.
- A repository that you build has Git submodules with SSH URLs.
- An environment uses the `deploy-ansible` deploy pipeline. Release 3.18 removes this built-in pipeline. You can still deploy with Ansible through a custom deploy pipeline. The `deploy-ansible-awx` pipeline stays.

The change does not affect how developers work with GitHub, GitLab, or Bitbucket. A developer can still clone and push over SSH from their own computer.

## What Changes in 3.18

- **One secret format.** For GitHub and GitLab, the secret of a Git Server has three keys: `token`, `username`, and `secretString` (the webhook secret). The platform does not use the SSH key.
- **One address field.** The `GitServer` resource gets `spec.url`, for example `https://git.example.com:8443`. The 3.17 fields `gitHost`, `httpsPort`, `sshPort`, `gitUser`, and `nameSshKeySecret` are removed: 3.18 refuses a manifest that has them.
- **A secret reference.** Each Git Server names its secret in `spec.secretRef.name`. Both `spec.url` and `spec.secretRef` are required.
- **New Helm values.** In each `gitServers.<name>` entry, `url` replaces `host` and `httpsPort`, and `secretRef.name` is mandatory. The chart does not render with `nameSshKeySecret`, `gitUser`, or `sshPort`. In the values of the platform chart, the path is `edp-tekton.gitServers.<name>`.
- **One transport.** Clone, push, tags, and API calls all use the token. An expired token stops all of them.
- **A connection check with authentication.** The status of a Git Server comes from an authenticated call to the Git server, so the status shows a wrong or expired token.
- **No SSH input.** A new codebase with an SSH clone source URL is refused.

You set `spec.url`, `spec.secretRef`, and the new Helm values with the upgrade, not on 3.17. The two transports do not work side by side: 3.17 uses SSH for a Git Server with an SSH key, and 3.18 uses HTTPS only.

Plan a maintenance window for the upgrade. No Git Server works from the update of the `GitServer` CRD until the upgrade ends. Running applications are not affected.

## What to Prepare on 3.17

You can start now. SSH continues to work on 3.17 during the preparation.

:::warning
Do not delete an SSH key, an `id_rsa` key in a secret, or an Argo CD SSH credential before the upgrade. Release 3.17 needs them, and a rollback from 3.18 needs them too. Existing ApplicationSets keep their `ssh://` URLs after the upgrade: keep the Argo CD SSH credential until you change the URLs and you need no rollback.
:::

### GitLab: Check the Token

The GitLab token of the Git Server secret takes over the work of the SSH key.

- Use a personal, group, or project access token with the scope `api` and the role Maintainer. A project access token fits only one imported project.
- Check that the token reaches each repository that the SSH key reaches.
- Check your rules for protected branches and tags: the platform pushes with the identity of the token owner.
- Check the expiry date of the token.
- Check that your GitLab instance permits Git over HTTPS.

### GitLab: Add the User Name to the Secret

For GitLab, the user name is `oauth2`, for each class of token. On 3.17, the additional key changes nothing.

```bash title="Add username to a GitLab secret"
kubectl -n <namespace> patch secret <secret> -p '{"stringData":{"username":"oauth2"}}'
```

Check that the secret also has the `secretString` key.

If External Secrets Operator writes the secret, do not patch it: the operator removes the key again. Add the key to the `ExternalSecret` that writes the secret. If the platform chart creates the `ci-gitlab` secret this way, you have nothing to do: the 3.18 chart adds the key.

### GitHub: Plan a GitHub App

In 3.18, GitHub connects through a GitHub App instead of an SSH key and a personal token.

- Find out who can create and install an App in your GitHub organization.
- External Secrets Operator creates the short-lived token of the App. Install version 0.11.0 or later if your cluster does not have it.
- A GitHub App cannot create repositories in a personal account. In a personal account, create the repository first or import it.

### Bitbucket

3.18 needs an Atlassian API token as Bitbucket shows it. It refuses the base64 value that 3.17 uses.

- Do not change the current secret: 3.17 and a rollback need it.
- Check the scopes of the token. 3.18 also needs `delete:webhook:bitbucket` and `read:pipeline:bitbucket`. You cannot add a scope to an existing token: if one is missing, create a new token.

### Argo CD: Add an HTTPS Credential

Add an HTTPS repository credential for your Git server next to the SSH credential. Argo CD selects the credential by the URL of the repository, so the current `ssh://` Applications keep their SSH credential. For GitLab, use a separate read-only token with the scope `read_repository` and the user name `oauth2`.

If your AppProjects restrict `sourceRepos`, add the `https://` entries and keep the `ssh://` entries.

### Private Certificate Authority

If a private CA signs the certificate of your Git server, get the CA certificate in PEM format. The platform components and Argo CD need it to connect over HTTPS. In 3.18, the platform components read it from one secret, `custom-ca-certificates`, with the key `ca.crt`, and the chart values of the upgrade turn it on. If your secret has the key `CA.crt`, add the key `ca.crt`: key names are case-sensitive.

### Git Server Address

Write the host of each Git server in lower case. In 3.18, `spec.url` refuses upper case letters and underscores in the host name. Do not write port 443: `spec.url` refuses `:443`.

### Custom Pipelines and Submodules

- Find the custom pipelines, tasks, and triggers that read `id_rsa`, call `ssh-keyscan`, have an SSH clone URL, take `git_ssh_url` or `ssh_url` from the webhook, or use the `ssh-creds` workspace. They need a change with the upgrade. In 3.18, the platform workspace has the name `git-creds`.
- Find the submodules with SSH URLs. Run this command in each repository, on each active branch:

    ```bash title="Find submodules with an SSH URL"
    git grep -nE 'url *= *(ssh://|[^/:]+@[^/:]+:)' -- .gitmodules
    ```

    Change them to relative URLs, which work on 3.17 and on 3.18. Do not change a private submodule to an `https://` URL on 3.17: the clone has no HTTPS credential. In 3.18, the token works only for the host of the Git Server.

- For each environment that uses `deploy-ansible`, plan a [custom deploy pipeline](/docs/operator-guide/cd/customize-deploy-pipeline) that clones the GitOps repository over HTTPS, or select another deploy pipeline. The SSH key that Ansible uses for the target hosts can stay.

## What Comes Next

The 3.18 release will have an upgrade guide with the full order of the steps, a check for each step, commands that find old SSH data, and the rollback procedure.

Until then, start with the GitLab token and the Argo CD credential: they usually need another person or team.
