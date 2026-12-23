---
title: "Upgrade KubeRocketCI v3.16 to 3.17"
description: "Upgrade KubeRocketCI 3.16 to 3.17: removed stacks, renamed cache values, PORTAL_URL, security findings on DefectDojo, REST API routes, krci 0.25.0."
sidebar_label: "v3.16 to 3.17"
---
<!-- markdownlint-disable MD025 -->
<!--
Adding a 3.17 change to this guide:
- Add a `## Step N. (Classification) Title` step. Order steps by urgency: breaking changes first, after Step 1.
- Renumber steps contiguously. Step 1 stays Verify Prerequisites; the last three stay Breaking Changes and Deprecations, Upgrade, Post-Upgrade Verification.
- Update every `#step-N-...` anchor and every plain "Step N" mention after renumbering.
- Breaking change: add a bullet to Breaking Changes and Deprecations, with a link to its step.
- Required step: add an item to Post-Upgrade Verification, with a link to its step.
- Keep the front matter `description` within 160 characters: name a new topic only if it outranks one already listed.
- Run `npm run build` and check the log: broken anchors are reported as warnings, not errors.
- Link to this guide from other pages by page URL, not by step anchor.
-->

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# Upgrade KubeRocketCI v3.16 to 3.17

<head>
  <link rel="canonical" href="https://docs.kuberocketci.io/docs/operator-guide/upgrade/upgrade-krci-3.17" />
</head>

:::important
Back up the KubeRocketCI environment before starting the upgrade procedure. Review every `(Required)` step and the [Breaking Changes and Deprecations](#step-12-informational-breaking-changes-and-deprecations) summary before upgrading.
:::

:::note
**3.17 keeps the 3.16 dependencies** (cert-manager, GitFusion, Tekton Pipelines, Tekton Triggers, Tekton Results). No custom resource needs conversion.
:::

`<namespace>` is the platform namespace (`krci` in the installation guides). Values are `edp-install` values; with [edp-cluster-add-ons](https://github.com/epam/edp-cluster-add-ons), nest them under `edp-install:` in `clusters/core/addons/kuberocketci/values.yaml`.

## Step 1. (Required) Verify Prerequisites

Confirm that the platform runs **3.16.x**:

```bash title="Check the installed platform version"
kubectl get configmap krci-config -n <namespace> -o jsonpath='{.data.edp_version}'
```

## Step 2. (Required if applicable) Move Codebases off the Removed Stacks (edp-tekton)

3.17 removes the pipelines of **Beego**, **Groovy** (CodeNarc), **.NET 3.1**, and **.NET 6.0**. A codebase on these stacks stays in the portal, but its review and build runs fail with `CouldntGetPipeline`.

Before the upgrade, find the affected branches:

```bash title="Find the branches that use the removed pipelines"
kubectl get codebasebranches -n <namespace> -o json | jq -r '
  .items[] | . as $b
  | [.spec.pipelines[]? | select(test("-(beego|codenarc|dotnet-(3\\.1|6\\.0))-"))]
  | select(length > 0) | [$b.metadata.name, $b.spec.codebaseName, join(", ")] | @tsv'
```

The output lists the CodebaseBranch, its codebase, and the removed pipelines. Move each one:

- **Beego.** The Gin pipelines run the same steps. Set them in every listed branch, before or after the upgrade:

  ```bash title="Move a Beego branch to the Gin pipelines"
  # <git-provider> and <versioning> (default or semver) are the same as in the current pipeline names
  kubectl patch codebasebranch <codebasebranch> -n <namespace> --type merge -p '{"spec":{"pipelines":{
    "review":"<git-provider>-go-gin-app-review",
    "build":"<git-provider>-go-gin-app-build-<versioning>"}}}'
  ```

- **.NET 3.1 and 6.0.** Enable the .NET 10.0 pipelines in the values:

  ```yaml title="values.yaml"
  edp-tekton:
    pipelines:
      deployableResources:
        cs:
          dotnet10.0: true
  ```

  If Nexus has an `http://` address, the .NET 10 SDK refuses it with `NU1302`, and the review and the build fail. Before the upgrade, create a ConfigMap that allows it:

  ```bash title="Allow Nexus with an http:// address"
  kubectl get configmap custom-nuget-settings -n <namespace> -o json | jq '
    {apiVersion, kind, metadata: {name: "nuget-settings-http"},
     data: {"nuget.config": .data["nuget.config"]
       | gsub("(?<source>/krci-dotnet-(snapshots|releases)\")"; "\(.source) allowInsecureConnections=\"true\"")}}' \
    | kubectl apply -n <namespace> -f -
  ```

  Then set its name in the values:

  ```yaml title="values.yaml"
  edp-tekton:
    tekton:
      configs:
        nugetConfigMap: nuget-settings-http
  ```

  After the upgrade, replace `dotnet-3.1` or `dotnet-6.0` with `dotnet-10.0` in the pipeline names of the branch, with the same command as for Beego. Then move the project in one commit: set `net10.0` in the project files, change the base image in `Dockerfile`, for example to `mcr.microsoft.com/dotnet/aspnet:10.0-alpine3.24`, and add this file to the repository root:

  ```xml title="Directory.Build.props"
  <Project>
    <PropertyGroup>
      <PackRelease>false</PackRelease>
    </PropertyGroup>
  </Project>
  ```

  Without the file, the `push` step of the build fails: the pipeline builds the `Debug` configuration, and `dotnet pack` takes `Release` since the .NET 8 SDK.

- **Groovy.** There are no replacement pipelines. Before the upgrade, delete the codebase, or change its language to `other` to keep it:

  ```bash title="Change the language of a Groovy codebase"
  kubectl patch codebase <codebase> -n <namespace> --type merge -p '{"spec":{"lang":"other"}}'
  ```

  :::warning
  If skipped: 3.17 refuses every change of the codebase with `provided unsupported language: groovy-pipeline`, and a deleted codebase stays in the `Terminating` state. The command above also releases it after the upgrade.
  :::

## Step 3. (Required if applicable) Rename the Cache Values (edp-tekton)

Applies if your values set `edp-tekton.tekton-cache`. The pipeline cache `tekton-cache` is now `krci-cache`, and the old key is ignored without an error. If skipped:

- With `enabled: false` and an external `url`, a local cache is deployed, and the pipelines use it instead of the external one.
- With a `cacheSize` above `5Gi`, the upgrade fails: the chart asks for the default `5Gi`, and Kubernetes does not shrink a volume.

Rename the key and keep the values under it:

```yaml title="values.yaml"
edp-tekton:
  krci-cache:
    cacheSize: 20Gi
```

`image.registry` has no successor: put the registry into `krci-cache.image.repository`.

The volume `cache` keeps its name and its content.

## Step 4. (Required if applicable) Set the Portal Address (krci-portal)

Applies if `PORTAL_URL` is not the address that users open, for example still the default `https://portal.example.com`. The 3.17 portal accepts live connections only from the address in `PORTAL_URL`. On any other address the pages open, but lists, logs, and notifications do not update, and the browser console shows `Unexpected response code: 403`.

Set `PORTAL_URL` with the scheme, and with the port if it is not the default one:

```yaml title="values.yaml"
krci-portal:
  configEnv:
    PORTAL_URL: https://portal.example.com
```

If the portal has several host names, redirect the others to this one.

## Step 5. (Required if applicable) Connect the Portal to DefectDojo (edp-install)

Applies if you use the security pages of the portal. In 3.17, they read DefectDojo instead of the Trivy Operator custom resources. For these views, see [Security Findings](../../user-guide/security/security-findings.md).

:::important
After the upgrade, without DefectDojo, the **Findings** pages, which replace the **Container Scanning** pages **Overview**, **Vulnerability Reports**, and **Exposed Secrets**, show `DefectDojo is not connected`. The detail pages of one report are removed. **Namespace Security** and **Cluster Security** keep reading Trivy Operator.
:::

To keep the findings in the portal, connect it to DefectDojo with its own DefectDojo user, and set `DEFECTDOJO_URL` and `DEFECTDOJO_TOKEN`, as described in [Configure the KubeRocketCI Portal](../devsecops/defectdojo.md#configure-the-kuberocketci-portal).

:::warning
Every user signed in to the portal sees all findings of the Product Type, in every namespace and codebase, including the rule, the file, and the line of a secret found in the code. The value of a secret is never shown. The Trivy pages showed a namespace only to a user whose Kubernetes access listed its reports. Before the upgrade, decide who gets portal access, and keep in the Product Type (`DEFECTDOJO_PRODUCT_TYPE`, `KubeRocketCI` by default) only the products that all of them may see.
:::

## Step 6. (Required if applicable) Install or Upgrade krci-security-operator

Applies if you use the **Runtime** findings: they come from krci-security-operator, which imports the Trivy Operator reports into DefectDojo. With a chart earlier than 0.4.0, the Runtime views of the portal stay empty. Install or upgrade the operator to chart 0.4.0 or later on every cluster that runs Environments, as described in [Runtime Security Findings in DefectDojo](../devsecops/runtime-security-findings.md#install-and-configure), with these values:

- `clusterName`: the cluster name of the Environments, `in-cluster` on the cluster where KubeRocketCI runs. See [Cluster Name](../devsecops/runtime-security-findings.md#cluster-name). An operator installed under another name, for example `core`, then writes into new products: the `<old name>/<namespace>` products keep their active findings and are never closed, so delete them in DefectDojo.
- `labelTags.namespace`: `app.edp.epam.com/tenant`, so that the namespace products of the installation carry its tenant tag. See [Label Tags](../devsecops/runtime-security-findings.md#label-tags).

## Step 7. (Required) Apply the CDPipeline and Stage CRDs (edp-cd-pipeline-operator)

The 3.17 `CDPipeline` and `Stage` CRDs add name rules. The API server refuses a new Deployment or Environment with a name that breaks them:

- `CDPipeline` `metadata.name` (Deployment name): a DNS label of at most 60 characters.
- `CDPipeline` `spec.name`: equal to `metadata.name`.
- `Stage` `spec.name` (Environment name): a DNS label.
- `Stage` `<spec.cdPipeline>-<spec.name>`: at most 63 characters.

A DNS label contains only lowercase letters, numbers, and dashes, and starts and ends with a letter or number. See [Name Rules](../../user-guide/add-cd-pipeline.md#name-rules).

The portal wizards already apply stricter rules. The new rules affect only resources created with `kubectl` or GitOps:

- A name with a dot, such as Deployment `demo.v2` or Environment `qa.1`, is refused. In 3.16, such a resource works with a deploy namespace typed by hand.
- The other names that the rules refuse are accepted in 3.16, but fail later: the operator or the deploy runs cannot write the labels and names that contain them.

Existing `CDPipeline` and `Stage` resources stay valid, and you can still edit them. Before the upgrade, rename the Deployments and Environments that break the rules in the manifests of your GitOps repositories, so that a new cluster can create them.

The API server also refuses a change of the `spec.name` of a `Stage`, and a second `Stage` with the same `spec.name` in one Deployment. To rename an Environment, create a new one.

With edp-cluster-add-ons, Argo CD applies the new CRDs with the chart. With Helm, `helm upgrade` does not update the CRDs of an existing release. After [Step 13](#step-13-upgrade), apply them:

```bash title="Apply the CDPipeline and Stage CRDs"
kubectl apply -f https://raw.githubusercontent.com/epam/edp-cd-pipeline-operator/v2.35.0/deploy-templates/crds/v2.edp.epam.com_cdpipelines.yaml
kubectl apply -f https://raw.githubusercontent.com/epam/edp-cd-pipeline-operator/v2.35.0/deploy-templates/crds/v2.edp.epam.com_stages.yaml
```

## Step 8. (Required if applicable) Update Projects and Custom Pipelines (edp-tekton)

- **Maven multi-module projects.** The `<deployable.module>` property of `pom.xml` is no longer read, and the build context of the image is always the repository root instead of the module folder. Before the upgrade, remove the property, and in the same commit change the paths in `Dockerfile`, and in `.dockerignore` if there is one, for example `./target/*.jar` to `./<module>/target/*.jar`. If skipped, the review and the build can still pass with an image that has no application: `COPY ./target/*.jar` finds no file and does not fail, and the container stops with `Unable to access jarfile`.
- **Custom pipelines.** The tasks `codenarc` and `get-maven-module` are removed. The default image is JDK 17 instead of JDK 11 in the tasks `gradle`, `edp-gradle`, and `sonarqube-gradle`, and .NET 10.0 in the tasks `dotnet` and `edp-dotnet`: to keep another version, pass `BASE_IMAGE`. The task `terraform` runs Terraform 1.5.7 instead of the latest version: to keep another version, pass `TFENV_TERRAFORM_VERSION`.
- **Image mirrors.** Add the images of 3.17 to the mirror before the upgrade. `epamedp/krci-cache`, `semgrep/semgrep`, and `hadolint/hadolint` come from Docker Hub.
- **Scripts and policies.** New CodebaseBranch resources have no `app.edp.epam.com/codebaseName` label. Select them by `app.edp.epam.com/codebase`, which every branch has.

## Step 9. (Required if applicable) Update the krci CLI and REST API Scripts (cli, krci-portal)

Only users of the [krci CLI](../advanced-installation/krci-cli.md) and scripts of the portal REST API need this step.

The 3.17 portal serves API contract 3.1.0, which removes and renames routes of 3.16, so update the clients together with the platform.

### krci CLI

Install krci [0.25.0](https://github.com/KubeRocketCI/cli/releases/tag/v0.25.0) after the platform upgrade. Earlier versions call the removed routes, and some commands of later versions need a later platform.

The flags and the `-o json` output change without aliases. Update the scripts by [Upgrading krci](https://github.com/KubeRocketCI/cli/blob/v0.25.0/docs/upgrading.md), which covers 0.22.0 to 0.25.0, and by these changes of 0.21.0:

- `prNumber` is `changeNumber`, and `prUrl` is `changeUrl`.
- `pipelinerun list` prints `{items, nextCursor, archive}` instead of `{pipelineRuns}`, 10 runs by default and at most 50 (`--limit`). To read the next page, pass `nextCursor` to `--cursor`.
- `pipelinerun list` no longer prints `results` and `duration`. `pipelinerun get` prints `results`, `tasks`, and `failureCause`.
- `branch` of a review run is the target branch of the change, and `sourceBranch` is its source branch.
- `--logs` and `--reason` are removed. Read a log with `krci pipelinerun logs <name> --task <task>`.
- `--pr` and `--branch` of `pipelinerun list` need `--project`.

### REST API

The removed routes answer 404. All routes start with `/rest/v1`:

| 3.16 | 3.17 |
|:-|:-|
| `POST /pipelineruns/start` | `POST /pipelineruns` |
| `POST /pipelineruns/build` | `POST /projects/{project}/branches/{branch}/builds` |
| `POST /pipelineruns/stop` | `PATCH /pipelineruns/{name}` with `{"state":"stopped"}`, one run per call |
| `GET /pipeline-runs` | `GET /pipelineruns` |
| `GET /pipeline-runs/{resultUid}/task-runs` | `GET /pipelineruns/{name}` |
| `GET /pipeline-runs/{resultUid}/custom-runs` | None |
| `GET /pipeline-runs/{resultUid}/logs`, `GET /task-runs/{resultUid}/logs` | `GET /pipelineruns/{name}/logs?task=<task>`, for one task of an ended run |
| `GET /sca/list` | `GET /sca/projects` |
| `GET /sca/get` | `GET /projects/{project}/branches/{branch}/sca` |
| `GET /sca/components` | `GET /projects/{project}/branches/{branch}/sca/components` |
| `GET /sca/findings` | `GET /projects/{project}/branches/{branch}/sca/findings` |
| `GET /sonar/list` | `GET /sonar/projects` |
| `GET /sonar/get` | `GET /sonar/projects/{projectKey}` |
| `GET /sonar/gate` | `GET /sonar/projects/{projectKey}/quality-gate` |
| `GET /sonar/issues` | `GET /sonar/projects/{projectKey}/issues` |

The requests and answers change too:

- A `/` in a branch name is sent as `%2F`. Envoy Gateway decodes it by default, and the request ends with `404`: set `spec.path.escapedSlashesAction: KeepUnchanged` in the `ClientTrafficPolicy` of the gateway. krci needs this setting too.
- Start and build answer `201` with the run in `pipelineRun` instead of `row`. Build needs a JSON body, at least `{}`.
- An error answer is `{"error":{"code","reason","message"}}`. Compare `reason`, not `message`. The reasons `codebase_not_found` and `codebase_branch_*` are now `project_not_found` and `branch_*`.
- A build of a branch that is deleted in Git answers `409` with the reason `branch_stale`.
- The SCA routes answer `200` with `"status":"NONE"` for an unknown project or branch, instead of `404`.

## Step 10. (Recommended) Clean Up the Findings of Earlier Scans (edp-tekton)

A **Code** or **Image** test uploaded before the upgrade has no tags, so the portal shows `No scan data` for that level until the next security scan of the codebase. For the new tests, see [Security Scanning Pipelines](../devsecops/security-pipelines.md#data-hierarchy).

The image tests of earlier scans, titled `Trivy Scan` or `Anchore Grype` only, get no more scans, and their findings stay active in DefectDojo:

- As a staff user of DefectDojo, delete them from the `image:` engagements of the codebase products after the upgrade. To list them, call `GET /api/v2/tests/?title=Trivy%20Scan&prefetch=engagement`, and the same for `Anchore%20Grype`.
- With deduplication enabled in DefectDojo, delete them before the first security scan: otherwise the findings of the new tests are marked as duplicates of theirs, and the portal does not count duplicates.
- The new tests do not keep the triage of the earlier tests, such as false positives, so triage their findings again.

## Step 11. (Informational) New Capabilities

These changes need no upgrade action:

- The pipelines work with SonarCloud. See [Use SonarCloud](../code-quality/sonarqube.md#use-sonarcloud).
- The **PipelineRuns** page saves filters as views. See [Saved Views](../../user-guide/pipelines.md#saved-views).
- The home page of the portal has the **Connect an AI assistant** button. See [Connect an AI Assistant](../../user-guide/portal-settings.md#connect-an-ai-assistant).
- The portal does not build a branch that was deleted in Git. See [Stale Branches](../../user-guide/manage-branches.md#stale-branches).
- The portal creates one Git Server per provider, and existing Git Servers keep working. See [Git Server Overview](../../user-guide/git-server-overview.md).
- The sidebar of the portal has a third mode, **Factory**, an alpha feature that needs Agent Substrate.

## Step 12. (Informational) Breaking Changes and Deprecations

- The Beego, Groovy, .NET 3.1, and .NET 6.0 pipelines are removed — see [Step 2](#step-2-required-if-applicable-move-codebases-off-the-removed-stacks-edp-tekton).
- The `edp-tekton.tekton-cache` values are renamed to `edp-tekton.krci-cache`, and the old key is ignored — see [Step 3](#step-3-required-if-applicable-rename-the-cache-values-edp-tekton).
- The portal accepts live connections only from the address in `PORTAL_URL` — see [Step 4](#step-4-required-if-applicable-set-the-portal-address-krci-portal).
- The security pages of the portal read DefectDojo, and the detail pages of one report are removed — see [Step 5](#step-5-required-if-applicable-connect-the-portal-to-defectdojo-edp-install) and [Step 6](#step-6-required-if-applicable-install-or-upgrade-krci-security-operator).
- Every signed-in user of the portal sees all findings of the Product Type — see [Step 5](#step-5-required-if-applicable-connect-the-portal-to-defectdojo-edp-install).
- The API server refuses a new Deployment or Environment with a name that breaks the name rules, and a change of the name of an Environment — see [Step 7](#step-7-required-apply-the-cdpipeline-and-stage-crds-edp-cd-pipeline-operator).
- Maven multi-module builds are removed, some tasks for custom pipelines are removed or have new defaults, and new CodebaseBranch resources have no `app.edp.epam.com/codebaseName` label — see [Step 8](#step-8-required-if-applicable-update-projects-and-custom-pipelines-edp-tekton).
- The portal REST API removes the 3.16 routes of runs, SCA, and SonarQube, and krci 0.25.0 is the version for 3.17 — see [Step 9](#step-9-required-if-applicable-update-the-krci-cli-and-rest-api-scripts-cli-krci-portal).
- The image scans write new tests in DefectDojo, and the tests of earlier scans get no more scans — see [Step 10](#step-10-recommended-clean-up-the-findings-of-earlier-scans-edp-tekton).

## Step 13. Upgrade

<Tabs
  defaultValue="addons"
  values={[
    {label: 'edp-cluster-add-ons (recommended)', value: 'addons'},
    {label: 'Helm', value: 'helm'}
  ]}>

  <TabItem value="addons">

  The recommended approach is to manage the upgrade through [edp-cluster-add-ons](https://github.com/epam/edp-cluster-add-ons) via ArgoCD. Update the chart version and values in your add-ons repository, then let ArgoCD apply the changes.

  **1.** In your `edp-cluster-add-ons` repository, update the chart version in `clusters/core/addons/kuberocketci/Chart.yaml`:

  ```yaml title="clusters/core/addons/kuberocketci/Chart.yaml"
  apiVersion: v2
  name: edp-install
  version: 3.17.0
  appVersion: 3.17.0
  dependencies:
    - name: edp-install
      version: 3.17.0
      repository: https://epam.github.io/edp-helm-charts/stable
  ```

  **2.** Make the values changes from Steps 2 to 5 in `clusters/core/addons/kuberocketci/values.yaml`, under `edp-install:`.

  **3.** Commit, push, and sync the `in-cluster-kuberocketci` Application with **Prune** enabled: `krci-cache` replaces the Deployment `tekton-cache`, and their volume can be attached to one node only.

  </TabItem>

  <TabItem value="helm">

  For environments managed directly with Helm:

  ```bash title="Run the Helm upgrade"
  # Update the Helm repository
  helm repo update

  # Confirm the target chart version is available
  helm search repo epamedp/edp-install --versions | grep 3.17.0

  # Preview changes against your values
  helm diff upgrade <release-name> epamedp/edp-install \
    --version 3.17.0 \
    -f values.yaml \
    -n <namespace>

  # Run the upgrade
  helm upgrade --install <release-name> epamedp/edp-install \
    --version 3.17.0 \
    -f values.yaml \
    -n <namespace> \
    --timeout 10m \
    --wait
  ```

  </TabItem>
</Tabs>

Allow 3-5 minutes for all pods to reach the Running state.

## Step 14. Post-Upgrade Verification

```bash title="Verify pods and component versions"
# All pods should return to Running
kubectl get pods -n <namespace>

# Confirm the platform components are on their 3.17 image tags
kubectl get deployment -n <namespace> \
  -o custom-columns=NAME:.metadata.name,IMAGE:'.spec.template.spec.containers[0].image'
```

Then verify in the browser and cluster:

- [ ] Portal loads at `<PORTAL_URL>` and authentication completes
- [ ] A new PipelineRun appears on the **PipelineRuns** page without a page reload (see [Step 4](#step-4-required-if-applicable-set-the-portal-address-krci-portal))
- [ ] The command of [Step 2](#step-2-required-if-applicable-move-codebases-off-the-removed-stacks-edp-tekton) that finds the removed pipelines prints only the Groovy codebases that you kept with the language `other`
- [ ] `kubectl get deployment -n <namespace>` lists `krci-cache` and no `tekton-cache` (see [Step 3](#step-3-required-if-applicable-rename-the-cache-values-edp-tekton))
- [ ] **Security** > **Findings** > **Findings Overview** shows the blocks **Code**, **Image**, and **Runtime**, not `DefectDojo is not connected` (see [Step 5](#step-5-required-if-applicable-connect-the-portal-to-defectdojo-edp-install))
- [ ] The **Runtime security** card on the **Overview** tab of an Environment shows its findings, not `No scan data` (see [Step 6](#step-6-required-if-applicable-install-or-upgrade-krci-security-operator))
- [ ] In DefectDojo, the namespace product of an Environment carries the tag `app.edp.epam.com/tenant:<namespace>` (see [Step 6](#step-6-required-if-applicable-install-or-upgrade-krci-security-operator))
- [ ] `kubectl get crd cdpipelines.v2.edp.epam.com -o yaml | grep -om1 'metadata.name must be a DNS label'` prints `metadata.name must be a DNS label` (see [Step 7](#step-7-required-apply-the-cdpipeline-and-stage-crds-edp-cd-pipeline-operator))
- [ ] The application of each Maven multi-module project starts from a new image: a passed build does not prove it (see [Step 8](#step-8-required-if-applicable-update-projects-and-custom-pipelines-edp-tekton))
- [ ] With krci 0.25.0, `krci project list --limit 1` lists a project, and `krci sonar list` prints no `portal has no endpoint` error (see [Step 9](#step-9-required-if-applicable-update-the-krci-cli-and-rest-api-scripts-cli-krci-portal))
