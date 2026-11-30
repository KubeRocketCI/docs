---
title: "Security Overview"
sidebar_label: "Overview"
description: "The Security Overview page of the KubeRocketCI portal: the DefectDojo findings of the platform by level, namespace, and codebase, with filters."
---
<!-- markdownlint-disable MD025 -->

# Security Overview

<head>
  <link rel="canonical" href="https://docs.kuberocketci.io/docs/user-guide/security/container-scanning-overview" />
</head>

The **Security** > **Findings** > **Overview** page shows the findings of the platform in DefectDojo by level, namespace, and codebase. It covers the namespace products of every cluster in DefectDojo: the Runtime findings start on the clusters of the Environments of this installation, and the **Clusters** filter adds the others. For the levels, the states, and the counting rules, refer to [Security Findings](./security-findings.md).

![Security Overview page](../../assets/user-guide/security/security-overview.png "Security Overview page")

## Filters

The filters at the top of the page narrow every part of it:

* **Level**: **All**, **Runtime**, **Image**, or **Code**.
* **Clusters**: the clusters of the Runtime findings. The page starts with the clusters of the Environments of this installation, marked `(this installation)`.
* **Namespace** and **Environment**: one namespace or one Environment of the Runtime findings.
* **Codebase**: one codebase of the Code and Image findings.
* **Severity**: one severity, or **All**.
* **State**: **Active** by default, or **Mitigated**, **False positive**, **Out of scope**, or **Risk accepted**. Running workloads have no **Mitigated** state.

The **Clusters**, **Namespace**, and **Environment** filters appear when the Runtime level is in view, and the **Codebase** filter when the Code or Image level is in view.

## Level Cards

The **Code**, **Image**, and **Runtime** cards show one line per scan type, with the number of scans and the counts by severity:

* **Code**: `Semgrep JSON Report` and `Gitleaks Scan` of the branches of the codebases in view.
* **Image**: `Trivy Scan` and `Anchore Grype` of the images that the CI security scan scanned.
* **Runtime**: **Vulnerabilities** and **Exposed secrets** of the workloads that run in the namespaces in view, from `Trivy Operator Scan`.

A card has no total, because the portal does not add the counts of two scanners. The icon of a line opens the matching findings on the **Vulnerabilities** or **Exposed Secrets** page.

## Top Namespaces and Codebases

Below the cards are two lists:

* **Namespaces with the most findings**: the namespace, its Environment or `Managed`, the counts by severity, and the number of exposed secrets.
* **Codebases with the most findings**: the codebase, its scan with the most severe findings with the branch and the image, and the counts by severity.

## Namespaces and Codebases Tabs

The **Namespaces** tab lists the namespace products of each cluster in a table, with the Environment, the counts by severity, and the number of exposed secrets. The namespaces of the Environments and the namespaces that the installation manages come first, under **Environments and managed namespaces**. A namespace is managed when its namespace product carries the tenant tag of the installation, which krci-security-operator writes when it is [configured for it](../../operator-guide/devsecops/runtime-security-findings.md#label-tags). The other namespaces of the cluster follow under **Other namespaces**. A row links to its Environment, to the vulnerabilities and exposed secrets of the namespace, and to the namespace product in DefectDojo.

The **Codebases** tab lists every Code and Image scan of the codebases: the level, the scan with its branch and image, the counts by severity, and the date of the last upload. An image is marked `Own image` or `Third-party image`. A codebase without a scan has a row with `No scan data`. A row links to the **Security Findings** tab of the codebase, to the findings of the scan, and to the test in DefectDojo.

## Related Articles

* [Security Findings](./security-findings.md)
* [Vulnerabilities](./container-vulnerability-reports.md)
* [Exposed Secrets](./container-exposed-secrets.md)
