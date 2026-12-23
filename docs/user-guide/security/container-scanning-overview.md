---
title: "Security Overview"
sidebar_label: "Overview"
description: "The Security Overview page of the KubeRocketCI portal: the DefectDojo findings of the platform by level, namespace, and project, with filters."
---
<!-- markdownlint-disable MD025 -->

# Security Overview

<head>
  <link rel="canonical" href="https://docs.kuberocketci.io/docs/user-guide/security/container-scanning-overview" />
</head>

The **Security** > **Findings** > **Findings Overview** page shows the findings of the platform in DefectDojo by level, namespace, and project. It opens when you click **Security** in the menu. For the levels, the states, and the counting rules, refer to [Security Findings](./security-findings.md).

![Security Overview page](../../assets/user-guide/security/security-overview.png "Security Overview page")

## Filters

The filters at the top of the page are the following:

* **Level**: **All**, **Code**, **Image**, or **Runtime**.
* **Namespace**: one namespace of the Runtime findings, with its cluster.
* **Project**: one project of the Code and Image findings.
* **Severity**: one severity, or **All severities**. It narrows only the **Namespaces** and **Projects** tabs.
* **State**: **Active** by default, or **Mitigated**, **False positive**, **Out of scope**, or **Risk accepted**. Running containers have no **Mitigated** state.

## Level Blocks

The **Code**, **Image**, and **Runtime** blocks show how many projects or namespaces need attention, which means that they have an active finding of the **Critical** or **High** severity:

* **Code** and **Image** judge the default branch of each project. A list below names the most severe projects by scanner.
* **Runtime** judges all containers of each namespace and also counts the exposed secrets. The list names the most severe namespaces, with their Environments.

A list has at most five rows. To see all of them, click **All projects** or **All namespaces**. The blocks cover active findings only, so they are hidden when **State** has another value.

## Namespaces and Projects Tabs

The **Namespaces** tab lists the namespaces of the clusters that run the Environments of the installation, with the Environment, the counts by severity, the number of exposed secrets, and the date of the last upload. To see a namespace of another cluster, select it in the **Namespace** filter. The namespaces of the Environments and the [managed namespaces](../../operator-guide/devsecops/runtime-security-findings.md#label-tags) come first, under **Environments and managed namespaces**, and the others follow under **Other namespaces**.

The **Projects** tab lists the projects with their default branch, the state of its **Code** and **Image** levels, and the date of the last upload.

## Related Articles

* [Security Findings](./security-findings.md)
* [Vulnerabilities](./container-vulnerability-reports.md)
* [Exposed Secrets](./container-exposed-secrets.md)
