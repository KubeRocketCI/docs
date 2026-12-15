---
title: "Upgrade KubeRocketCI v3.16 to 3.17"
description: "Upgrade KubeRocketCI 3.16 to 3.17: security findings of the portal on DefectDojo, krci-security-operator, Code and Image findings of earlier scans."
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
Back up the KubeRocketCI environment before starting the upgrade procedure. Review every `(Required)` step and the [Breaking Changes and Deprecations](#step-7-informational-breaking-changes-and-deprecations) summary before upgrading.
:::

`<namespace>` is the platform namespace (`krci` in the installation guides). The values of Step 2 are `edp-install` values; with [edp-cluster-add-ons](https://github.com/epam/edp-cluster-add-ons), nest them under `edp-install:` in `clusters/core/addons/kuberocketci/values.yaml`.

<!-- Release-time: add the platform dependency note once the 3.17 requirements are confirmed. -->

## Step 1. (Required) Verify Prerequisites

Confirm the platform is currently on a **3.16.x** release before upgrading. The `CHART` column shows the installed `edp-install` version:

```bash title="Check the installed chart version"
helm list -n <namespace>
```

<!-- Release-time: verify cluster and dependency versions against the 3.17 requirements. -->

## Step 2. (Required) Connect the Portal to DefectDojo (edp-install)

In 3.17, the security pages of the portal read DefectDojo instead of the Trivy Operator custom resources: the **Container Scanning** group of the **Security** section becomes **Findings**, and projects, Deployments, and Environments show their findings. For these views, see [Security Findings](../../user-guide/security/security-findings.md).

:::important
After the upgrade, a cluster with Trivy Operator and without DefectDojo loses the **Container Scanning** pages **Overview**, **Vulnerability Reports**, and **Exposed Secrets**: the **Findings** pages that replace them, **Overview**, **Vulnerabilities**, and **Exposed Secrets**, show `DefectDojo is not connected`. The detail pages of one vulnerability report and of one exposed secret report are removed. The **Namespace Security** and **Cluster Security** pages keep reading Trivy Operator.
:::

To keep the findings in the portal, connect it to DefectDojo with its own DefectDojo user, and set `DEFECTDOJO_URL` and `DEFECTDOJO_TOKEN`, as described in [Configure the KubeRocketCI Portal](../devsecops/defectdojo.md#configure-the-kuberocketci-portal).

:::warning
Every user signed in to the portal sees all findings of the Product Type, in every namespace and codebase. The Trivy pages showed a namespace only to a user whose Kubernetes access listed its reports. Decide who gets portal access before the upgrade.
:::

## Step 3. (Required) Install or Upgrade krci-security-operator

The **Runtime** findings come from krci-security-operator, which imports the Trivy Operator reports of every namespace into DefectDojo. The portal reads the runtime tests by the report kind that chart 0.4.0 adds to each test, so with an earlier chart its Runtime views stay empty. Install or upgrade the operator to chart 0.4.0 or later on every cluster that runs Environments, as described in [Runtime Security Findings in DefectDojo](../devsecops/runtime-security-findings.md#install-and-configure), with these values:

- `clusterName`: the cluster name of the Environments, `in-cluster` on the cluster where KubeRocketCI runs. See [Cluster Name](../devsecops/runtime-security-findings.md#cluster-name). An operator installed under another name, for example `core`, then writes into new products: the `<old name>/<namespace>` products keep their active findings and are never closed, so delete them in DefectDojo.
- `labelTags.namespace`: `app.edp.epam.com/tenant`, so that the namespace products of the installation carry its tenant tag. See [Label Tags](../devsecops/runtime-security-findings.md#label-tags).

With edp-cluster-add-ons, the `krci-security-operator` add-on pins the chart version in `clusters/core/addons/krci-security-operator/Chart.yaml` and takes these values under `krci-security-operator:` in its `values.yaml`.

The first pass of the operator after the upgrade uploads every runtime test once.

## Step 4. (Required) Apply the CDPipeline and Stage CRDs (edp-cd-pipeline-operator)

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

With edp-cluster-add-ons, Argo CD applies the new CRDs with the chart. With Helm, `helm upgrade` does not update the CRDs of an existing release. After [Step 8](#step-8-upgrade), apply them:

<!-- Release-time: confirm that edp-install pins an edp-cd-pipeline-operator version with the name rules at v3.17.0. -->

```bash title="Apply the CDPipeline and Stage CRDs"
# <version> is the cd-pipeline-operator version in the dependencies of edp-install 3.17.0
helm show chart epamedp/edp-install --version 3.17.0

kubectl apply -f https://raw.githubusercontent.com/epam/edp-cd-pipeline-operator/v<version>/deploy-templates/crds/v2.edp.epam.com_cdpipelines.yaml
kubectl apply -f https://raw.githubusercontent.com/epam/edp-cd-pipeline-operator/v<version>/deploy-templates/crds/v2.edp.epam.com_stages.yaml
```

## Step 5. (Informational) Code and Image Findings of Earlier Scans (edp-tekton)

<!-- Release-time: confirm that edp-install pins edp-tekton 0.30.0 or later and krci-portal 0.11.0 or later at v3.17.0. -->

The portal finds the **Code** and **Image** tests of a codebase by the tags that the security scan tasks of 3.17 add to each test. A test uploaded before the upgrade has no tags, so the portal shows `No scan data` for that level until the next security scan of the codebase. See [Security Scanning Pipelines](../devsecops/security-pipelines.md#data-hierarchy).

The image scans of 3.17 keep one test per image, scanner, and branch, titled `<scan type> (<branch>)`. The `image-scan-remote` pipeline writes a test of its own, `Trivy Scan (remote image)`, and no longer updates the tests of the security scans. With DefectDojo earlier than 2.56.0, the first scan of a branch also closes the findings of the other branches of an image that its report does not have, until their next scan.

The image tests of earlier scans, titled `Trivy Scan` or `Anchore Grype` only, get no more scans, and their findings stay active in DefectDojo:

- Delete them from the `image:` engagements of the codebase products after the upgrade. In DefectDojo 3.5.200, only a staff user can delete a test. The API request `GET /api/v2/tests/?title=Trivy%20Scan&prefetch=engagement`, and the same request for `Anchore%20Grype`, lists them with the names of their engagements.
- With deduplication enabled in DefectDojo, delete them before the first security scan: otherwise the findings of the new tests are marked as duplicates of theirs, and the portal does not count duplicates.
- The new tests do not keep the triage of the earlier tests, such as false positives, so triage their findings again.

## Step 6. (Required if applicable) Update the krci CLI and PipelineRun Scripts (cli, krci-portal)

Only users of the [krci CLI](../advanced-installation/krci-cli.md) and scripts of the portal REST API need this step.

The 3.17 portal serves API contract 2.6.0. It adds the PipelineRun API: `GET /rest/v1/pipelineruns` finds PipelineRuns, live and archived, `GET /rest/v1/pipelineruns/{name}` reads one with its tasks, steps, and failure cause, and `GET /rest/v1/pipelineruns/{name}/logs` reads the log of a task or a step. `krci pipelinerun list`, `get`, `logs`, and `krci project build` of krci 0.21.0 or later send one call of this API each and print its field names. They fail on a 3.16 portal, so update krci after the platform upgrade. Earlier krci versions keep working with the 3.17 portal.

krci 0.21.0 changes the `-o json` output and the flags of these commands, with no alias. Update the scripts that read them:

- `prNumber` is `changeNumber`, and `prUrl` is `changeUrl`.
- `pipelinerun list` prints `{items, nextCursor, archive}` instead of `{pipelineRuns}`, at most 50 runs per call (`--limit`, default 10). To read the next page, pass `nextCursor` to `--cursor`.
- `pipelinerun get` prints the run with `results`, `tasks`, and `failureCause`. `tasksUnavailable`, `logs`, and the task fields `failedStep`, `exitCode`, `message`, `logs`, and `duration` are removed. `failureCause` covers the failed task that ended first; read the log of another failed task with `krci pipelinerun logs <name> --task <task>`.
- The `data` of `krci project build` is the PipelineRun object of `pipelinerun get`, without `results`, `tasks`, and `failureCause`, instead of the table row.
- `branch` of a review run is the target branch of the change, and `--branch` matches it. `targetBranch` and the source branch are removed.
- `deployment` and `env` of deploy and clean runs are removed from the output; the `--deployment` and `--env` filters stay.
- `results` of list items and `duration` are removed: `pipelinerun get` gives `results`, a list of `name` and `value` with each value as JSON text, and `startTime` and `completionTime` give the duration. `startTime` is `null` for a run that has not started.
- `--logs` and `--reason` are removed from `pipelinerun list` and `pipelinerun get`. `krci pipelinerun logs <name> --task <task>` reads the newest lines of the log of a task, or of one step with `--step`: at most 1000 lines and 256 KiB per call, with `--contains` to keep the lines that hold a text.
- `--pr` and `--branch` of `pipelinerun list` need `--project`.

krci 0.22.0 reads projects, branches, Deployments, and Environments through the Projects, Branches, Deployments, and Environments routes of the 3.17 portal. With it, `krci project list`, `get`, `build`, `krci branch list`, `get`, `krci deployment list`, `get`, `krci env list`, `get`, `krci pipelinerun list`, `get`, `logs`, `start`, and `krci auth status` with `KRCI_TOKEN` fail on a 3.16 portal. `pipelinerun start` creates the run before it fails. krci 0.22.0 changes the `-o json` output and the flags of `project`, `deployment`, `env`, and `pipelinerun start`, with no alias, and adds commands and a global flag:

- `project list` prints `{items, nextCursor}` instead of an array: one page, 50 projects by default (`--limit`, 1 to 100). To read the next page, pass `nextCursor` to `--cursor`. `--type` and `--search` filter the list. `branch list`, `deployment list`, and `env list` page the same way.
- `env get` no longer has `projects`, the Argo CD state of the applications of an Environment. `krci env projects <deployment> <env>` prints it as `{schemaVersion, data: {projects}}`.
- `env list` needs the Deployment as an argument, `krci env list <deployment>`, and lists its Environments only; `--deployment` and `--cluster` are removed. To list every Environment, run it for each Deployment of `krci deployment list`.
- `env list` and `env get` print the API answer without the `schemaVersion` and `data` envelope. `env` is `name`, and the `infrastructure` fields are at the top level. `env projects`, `env pods`, and `env events` keep the envelope.
- In `deployment list` and `get`, `applications` is `projects`, `stages` is `environments`, a list of Environment names in promotion order, and `detailedMessage` is `message`. `deployment get` no longer has the Environment fields; `env get` reads them.
- `pipelinerun start` prints the PipelineRun object of `pipelinerun get`, without `results`, `tasks`, and `failureCause`, as `project build` does. `pr`, `started`, and `duration` are removed.
- An error answer of the portal with a reason shows the portal message as is, on stderr and in the `-o json` error output: `project "<name>" not found` is `The namespace <namespace> has no Project <name>.`
- New commands: `krci branch list <project>`, `krci branch get <project> <branch>`, and `krci pipelinerun stop <name>...`. `pipelinerun stop` also works with a 3.16 portal.
- The global flag `--namespace` (`-n`) sets the namespace of a command. It takes precedence over `KRCI_NAMESPACE`, which takes precedence over `namespace` in `~/.config/krci/config.yaml`. A configured namespace that is not a valid namespace name fails before the first portal call.

For the other renamed, removed, and added fields of `project`, `deployment`, and `env`, see the [krci changelog](https://github.com/KubeRocketCI/cli/blob/main/CHANGELOG.md).

The portal marks four Tekton Results routes as deprecated in its API document. Their answers do not change in 3.17; move scripts to the replacements:

| Deprecated route | Replacement |
|:-|:-|
| `GET /rest/v1/pipeline-runs` | `GET /rest/v1/pipelineruns` |
| `GET /rest/v1/pipeline-runs/{resultUid}/task-runs` | `GET /rest/v1/pipelineruns/{name}` |
| `GET /rest/v1/pipeline-runs/{resultUid}/logs` | `GET /rest/v1/pipelineruns/{name}/logs` |
| `GET /rest/v1/task-runs/{resultUid}/logs` | `GET /rest/v1/pipelineruns/{name}/logs` |

## Step 7. (Informational) Breaking Changes and Deprecations

- The API server refuses a new Deployment or Environment with a name that breaks the name rules, such as a name with a dot. Existing resources stay valid and editable — see [Step 4](#step-4-required-apply-the-cdpipeline-and-stage-crds-edp-cd-pipeline-operator).
- `krci pipelinerun list`, `get`, `logs`, and `krci project build` of krci 0.21.0 need the 3.17 portal, rename `prNumber` to `changeNumber` in their JSON output, change the JSON shape of `list`, `get`, and `project build`, and drop `--logs` and `--reason` — see [Step 6](#step-6-required-if-applicable-update-the-krci-cli-and-pipelinerun-scripts-cli-krci-portal).
- krci 0.22.0 needs the 3.17 portal for more commands, prints one page of `project list` as `{items, nextCursor}`, moves the applications of an Environment from `env get` to `env projects`, and renames fields of `deployment` and `env` — see [Step 6](#step-6-required-if-applicable-update-the-krci-cli-and-pipelinerun-scripts-cli-krci-portal).
- The Tekton Results routes `/rest/v1/pipeline-runs` and `/rest/v1/task-runs` of the portal REST API are deprecated — see [Step 6](#step-6-required-if-applicable-update-the-krci-cli-and-pipelinerun-scripts-cli-krci-portal).
- The **Container Scanning** pages **Overview**, **Vulnerability Reports**, and **Exposed Secrets** become the **Findings** pages **Overview**, **Vulnerabilities**, and **Exposed Secrets**, which read DefectDojo, and the detail pages of one report are removed. Without DefectDojo and krci-security-operator, the pages show no findings — see [Step 2](#step-2-required-connect-the-portal-to-defectdojo-edp-install) and [Step 3](#step-3-required-install-or-upgrade-krci-security-operator).
- Every signed-in user of the portal sees all findings of the Product Type — see [Step 2](#step-2-required-connect-the-portal-to-defectdojo-edp-install).

## Step 8. Upgrade

<!-- Release-time: confirm the 3.17.0 chart version against edp-install Chart.yaml at the v3.17.0 tag. -->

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

  **2.** Make the values changes from Step 2 in `clusters/core/addons/kuberocketci/values.yaml`, under `edp-install:`.

  **3.** Commit and push the changes. ArgoCD will detect the diff and sync automatically, or trigger a manual sync from the ArgoCD UI.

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

## Step 9. Post-Upgrade Verification

```bash title="Verify pods and component versions"
# All pods should return to Running
kubectl get pods -n <namespace>

# Confirm the platform components are on their 3.17 image tags
kubectl get deployment -n <namespace> \
  -o custom-columns=NAME:.metadata.name,IMAGE:'.spec.template.spec.containers[0].image'
```

Then verify in the browser and cluster:

- [ ] Portal loads at `https://<PORTAL_URL>` and authentication completes
- [ ] **Security** > **Findings** > **Overview** shows the level cards, not `DefectDojo is not connected` (see [Step 2](#step-2-required-connect-the-portal-to-defectdojo-edp-install))
- [ ] The **Runtime security** card on the **Overview** tab of an Environment shows its findings, not `No scan data` (see [Step 3](#step-3-required-install-or-upgrade-krci-security-operator))
- [ ] In DefectDojo, the namespace product of an Environment carries the tag `app.edp.epam.com/tenant:<namespace>` (see [Step 3](#step-3-required-install-or-upgrade-krci-security-operator))
- [ ] `kubectl get crd cdpipelines.v2.edp.epam.com -o yaml | grep 'must be a DNS label'` shows `metadata.name must be a DNS label` (see [Step 4](#step-4-required-apply-the-cdpipeline-and-stage-crds-edp-cd-pipeline-operator))
- [ ] With krci 0.21.0 or later, `krci pipelinerun list --limit 1` lists a run (see [Step 6](#step-6-required-if-applicable-update-the-krci-cli-and-pipelinerun-scripts-cli-krci-portal))
- [ ] With krci 0.22.0 or later, `krci project list --limit 1` lists a project (see [Step 6](#step-6-required-if-applicable-update-the-krci-cli-and-pipelinerun-scripts-cli-krci-portal))
