---
title: "Exposed Secrets"
sidebar_label: "Exposed Secrets"
description: "The Exposed Secrets page of the KubeRocketCI portal: the secret findings of the platform in DefectDojo, in the source code and in the running containers."
---
<!-- markdownlint-disable MD025 -->

# Exposed Secrets

<head>
  <link rel="canonical" href="https://docs.kuberocketci.io/docs/user-guide/security/container-exposed-secrets" />
</head>

The **Security** > **Findings** > **Exposed Secrets** page lists the credentials and other sensitive values that the scanners found, such as API keys, tokens, passwords, or private keys. Use it to find the secrets to rotate and the code or images to fix. For the levels and the counting rules, refer to [Security Findings](./security-findings.md).

![Exposed Secrets page](../../assets/user-guide/security/security-exposed-secrets.png "Exposed Secrets page")

The page has two lists:

* **Secrets in source code**: the `Gitleaks Scan` findings in the code of the codebases, from the security scan pipeline.
* **Secrets in running containers**: the exposed secrets that Trivy Operator found in the images of the running containers, from krci-security-operator.

## Filters

The filters are the following:

* **Namespace**: one namespace of the secrets in running containers, with its cluster.
* **Project**: one project of the secrets in source code.
* **State**: **Active** by default, or **Mitigated**, **False positive**, **Out of scope**, or **Risk accepted**. Running containers have no **Mitigated** state.

The tiles above each list count its secrets by severity. To see one severity in both lists, click its tile.

## Secrets Lists

Both lists have the **Severity**, **Rule**, **File : line**, and **Found in** columns. The **Found in** column shows the project and the branch of a secret in source code, and the cluster, namespace, workload, and container of a secret in a running container. The icon next to the rule opens the finding in DefectDojo, and each list has its own pages.

The portal shows the rule and the file of a secret, and the line of a secret in source code, never the secret value. Rotate an exposed credential, then remove it from the code or the image: keep it in a Kubernetes Secret or an external secret store, and keep files such as `.env` out of the image build.

## Related Articles

* [Security Findings](./security-findings.md)
* [Security Overview](./container-scanning-overview.md)
* [Vulnerabilities](./container-vulnerability-reports.md)
