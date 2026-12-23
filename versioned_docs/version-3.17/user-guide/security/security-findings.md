---
title: "Security Findings"
sidebar_label: "Security Findings"
description: "Security findings of projects, Deployments, and Environments in the KubeRocketCI portal: the Code, Image, and Runtime levels from DefectDojo, their states, and how the portal counts them."
---
<!-- markdownlint-disable MD025 -->

# Security Findings

<head>
  <link rel="canonical" href="https://docs.kuberocketci.io/docs/user-guide/security/security-findings" />
</head>

The KubeRocketCI portal shows the security findings that DefectDojo holds for the codebases and the Environments of the platform. The findings come from the security scans of the pipelines and from the scans of the running workloads. The portal shows the findings and links to DefectDojo, where they are triaged.

The findings appear in the following places:

* The **Security Findings** tab and the **Overview** tab of a project. See [Project: Security Findings Tab](#project-security-findings-tab).
* The **Applications** and **Overview** tabs of an Environment. See [Environment: Applications and Overview Tabs](#environment-applications-and-overview-tabs).
* The **Environments** tab of a Deployment. See [Deployment: Environments Tab](#deployment-environments-tab).
* The **Security** > **Findings** pages: [Security Overview](./container-scanning-overview.md), [Vulnerabilities](./container-vulnerability-reports.md), and [Exposed Secrets](./container-exposed-secrets.md).

:::note
  The portal reads DefectDojo with its own connection. To configure it, refer to [Configure the KubeRocketCI Portal](../../operator-guide/devsecops/defectdojo.md#configure-the-kuberocketci-portal).
:::

## Levels and Producers

Each finding belongs to one of three levels, by the place where it was found:

| Level | Where | Scan types | Producer |
|---|---|---|---|
| **Code** | The source code of a branch | `Semgrep JSON Report` (SAST) and `Gitleaks Scan` (secret detection) | The security scan pipeline |
| **Image** | The container images built from a branch and the images of its Helm chart | `Trivy Scan` and `Anchore Grype` | The security scan pipeline |
| **Runtime** | The containers that run in the Environments | `Trivy Operator Scan`, with two report kinds: vulnerabilities and exposed secrets | krci-security-operator, from the reports of Trivy Operator |

Build, review, and deploy pipelines write nothing to DefectDojo, so a codebase that never ran a security scan has no Code or Image data. For the pipelines, refer to [Security Scanning Pipelines](../../operator-guide/devsecops/security-pipelines.md). For the runtime findings, refer to [Runtime Security Findings in DefectDojo](../../operator-guide/devsecops/runtime-security-findings.md).

## States

Each view shows the findings or one of the following states:

| State | Shown as | Meaning |
|---|---|---|
| Findings | The counts by severity, for example `C 4` and `H 2`, and the number of exposed secrets | The scans hold active findings |
| Clean | `Clean`, often with the date of the last upload | Scans exist and hold no active finding |
| No scan data | `No scan data`, and a dash (`—`) instead of the counts | No scan exists for the level, so nothing is known about it: a dash is not a zero. The view names the producer that writes the data: the CI security scan for Code and Image, the security operator for Runtime |
| Not running | `Not running` | No scanned container runs any more. The portal does not count the findings of stopped containers |
| Not connected | `DefectDojo is not connected` | The portal has no DefectDojo address or token. The full views add a link to the configuration guide |
| Unreachable | `DefectDojo is unreachable` and **Retry** | The portal cannot reach DefectDojo, or DefectDojo rejects its token. The rest of the page works |
| Load failed | `Failed to load security findings` and **Retry** | The request failed for another reason |

## How the Portal Counts Findings

The counts follow these rules:

* A card or a cell never adds up scans, containers, or Environments: it shows the most severe one, and its caption says what it was chosen from, for example `most severe scan · default branch`.
* The counts include active findings only. The triaged findings, which are mitigated, false positive, out of scope, or risk accepted, are behind the **State** filter of the **Findings** pages and the **Show triaged** switch of a scan.
* For the running workloads, the severity counts are those of the vulnerabilities, and the number of exposed secrets, counted apart, stands next to them.
* The image as built and the same image as running are counted apart, and their counts can differ even for one image tag: the CI scan and Trivy Operator run with their own settings.
* The portal keeps the counts of DefectDojo for a short time, so a new scan or a triage can appear after a few minutes. To see it earlier, reload the page.

## Project: Security Findings Tab

The **Security Findings** tab of a project shows the findings of the codebase by level. To open it, go to **Projects**, select a project, and open the **Security Findings** tab.

The **Code**, **Image**, and **Runtime** cards at the top sum up the levels, and each level has a table below. Code and Image show the default branch. To see the scans of the other branches, expand the line below the table, for example `1 other branch`.

![Security Findings tab of a project](../../assets/user-guide/security/codebase-security-findings-tab.png "Security Findings tab of a project")

The tables contain the following rows:

* **Code**: **Vulnerabilities** and **Exposed secrets** of the branch.
* **Image**: one row per image and scanner. The image that the codebase builds is marked `Own image`, and the other images of its chart are marked `Third-party image`. The **Image tag** column shows the scanned tag.
* **Runtime**: one row per container of the codebase in each Environment where it runs, with its workload, the image tag, and the number of exposed secrets. A container that no longer runs is marked `Not running`.

A row shows the severity bar, the **Critical** and **High** counts, and the date of the last upload. Expand a row to see its findings and to open the test in DefectDojo. Filter the findings by severity, and turn on **Show triaged** to see the triaged ones.

For the own image, the **Built vs running** tab puts the image as built next to the same image as running in each Environment, with the image tags and the counts of both. It groups the findings by component and marks an Environment that runs the scanned tag with `Same image tag`.

When the tab is opened from an Environment, it highlights that Environment.

### Security Findings Card on the Overview Tab

The **Security findings** card on the **Overview** tab of a project shows the same three verdicts: the state or the most severe count of **Code**, **Image**, and **Runtime**. Click the card to open the **Security Findings** tab.

![Security findings card of a project](../../assets/user-guide/security/codebase-security-card.png "Security findings card of a project")

## Environment: Applications and Overview Tabs

The page of an Environment shows the runtime findings of its namespace in two tabs. To open the page, go to **Deployments**, select a Deployment, and click the Environment name.

* The **Applications** tab has the **Security** column. For each application, it shows the most severe count of its running containers and the number of exposed secrets, or `Clean`, `No scan data`, or `Not running`. Click the cell to open the **Security Findings** tab of the codebase on this Environment.

    ![Security column of an Environment](../../assets/user-guide/security/environment-applications-security.png "Security column of an Environment")

* The **Overview** tab has the **Runtime security** card with two bars, **Vulnerabilities** and **Exposed secrets**, which count the findings of the whole namespace by severity. A bar opens this namespace on the **Vulnerabilities** or **Exposed Secrets** page. The card also says how many containers belong to no Application, and links to the namespace product in DefectDojo.

    ![Runtime security card of an Environment](../../assets/user-guide/security/environment-runtime-security.png "Runtime security card of an Environment")

## Deployment: Environments Tab

The **Environments** tab of a Deployment shows the runtime findings on each Environment card: the severity bar, the **Critical** and **High** counts, and the number of exposed secrets, or `Clean`, `Not running`, or `No scan data`. Click them to open the **Overview** tab of the Environment.

![Findings of the Environments of a Deployment](../../assets/user-guide/security/deployment-environments-security.png "Findings of the Environments of a Deployment")

## Related Articles

* [Security Overview](./container-scanning-overview.md)
* [Vulnerabilities](./container-vulnerability-reports.md)
* [Exposed Secrets](./container-exposed-secrets.md)
* [Install and Integrate DefectDojo](../../operator-guide/devsecops/defectdojo.md)
* [Manage Deployments](../manage-environments.md)
