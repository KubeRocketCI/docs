---
title: "SonarQube Integration"
description: "Guide on integrating SonarQube with KubeRocketCI for code quality and security analysis, including setup instructions and project analysis flow."
sidebar_label: "SonarQube Integration"
---
<!-- markdownlint-disable MD025 -->

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# SonarQube Integration

<head>
  <link rel="canonical" href="https://docs.kuberocketci.io/docs/operator-guide/code-quality/sonarqube" />
</head>

This documentation offers detailed guidance on seamlessly integrating SonarQube into KubeRocketCI.
It covers essential steps to ensure a robust connection between SonarQube's code quality and security
analysis capabilities with the platform's continuous delivery ecosystem,
facilitating enhanced code inspection and improvement practices within your development workflow.

<div style={{ display: 'flex', justifyContent: 'center' }}>
<iframe width="560" height="315" src="https://www.youtube-nocookie.com/embed/0duxqmIKFpQ" title="SonarQube Integration" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen="allowfullscreen"></iframe>
</div>

## Prerequisites

Before proceeding, ensure the following prerequisites are in place:

- Kubectl version 1.34.0+ is installed. Please refer to the [Kubernetes official website](https://kubernetes.io/releases/download/) for details.
- [Helm](https://helm.sh) version 3.19.0+ is installed. Please refer to the [Helm page](https://github.com/helm/helm/releases) on GitHub for details.

## Installation

To install SonarQube in environment, it's recommended to use the resources provided in the [Cluster Add-Ons](https://github.com/epam/edp-cluster-add-ons) repository. This approach involves installing both the sonarqube and the [sonar-operator](https://github.com/epam/edp-sonar-operator). Leveraging the Cluster Add-Ons simplifies the deployment and management process, providing a streamlined method to integrate SonarQube into infrastructure.

1. Navigate to the forked cluster Add-Ons repository and align the [sonar values.yaml](https://github.com/epam/edp-cluster-add-ons/tree/main/clusters/core/addons/sonar/values.yaml) and [sonar-operator values.yaml](https://github.com/epam/edp-cluster-add-ons/tree/main/clusters/core/addons/sonar-operator/values.yaml) files. Follow the instructions to deploy sonarqube, ensuring it's correctly configured to serve as artifact repository.

2. Update the configuration to enable **sonar** and **sonar-operator** in [Add-Ons](https://github.com/epam/edp-cluster-add-ons/blob/main/clusters/core/apps/values.yaml) repository:

    ```yaml title="clusters/core/apps/values.yaml"
    sonar:
      createNamespace: true
      enable: true

    sonar-operator:
      createNamespace: true
      enable: true
    ```

3. Sync resources and wait till the all **sonar** and **sonar-operator** resources is created:

    ![sonarqube ArgoCD applications](../../assets/operator-guide/code-quality/sonarqube-addons-deploy.png "sonarqube ArgoCD applications")

4. **Sign In** into **sonarqube** using the default credentials **Username**: `admin` and **Password**: `admin` and update the default password for better security for that click on profile icon in the upper right corner, click on **Security**, enter a new password and click **Update** button:

    ![sonarqube change password](../../assets/operator-guide/code-quality/sonarqube-change-password.png "sonarqube change password")

### Applying GitOps approach installation changes

To update SonarQube configurations:

1. Modify the relevant configuration files in the forked add-ons repository.
2. Commit and push the changes to the forker Git repository.
3. Synchronize the changes with ArgoCD.

## Configuration

With Add-ons approach add predefined [SonarQube plugins](https://github.com/epam/edp-cluster-add-ons/blob/build/0.1.0-SNAPSHOT.236/clusters/core/addons/sonar/values.yaml#L26) and [sonar-operator](https://github.com/epam/edp-cluster-add-ons/tree/build/0.1.0-SNAPSHOT.236/clusters/core/addons/sonar-operator/templates/sonar) create the necessary groups, users, permission templates, quality profiles, quality gates automatically by deploy preconfigured custom resources. Manage these configurations centrally through a GitOps-based workflow.

## Configuration SonarQube with sonar-operator

1. Create a Kubernetes Secret that the **sonar-operator** will use to connect to the **sonarqube** and create all resources:

  <Tabs
    defaultValue="manifests"
    values={[
      {label: 'Manifests', value: 'manifests'},
      {label: 'External Secrets Operator', value: 'externalsecret'},
    ]}>
    <TabItem value="manifests">
      ```yaml
      apiVersion: v1
      kind: Secret
      metadata:
        name: sonar-admin-password
        namespace: sonar
      type: Opaque
      data:
        user: YWRtaW4=     # base64-encoded value of "admin"
        password: cGFzcw== # base64-encoded value of "pass"
      ```
    </TabItem>
    <TabItem value="externalsecret">
      ```json
      "sonarqube":
      {
        "user": "XXXXXXX",
        "password": "XXXXXXX"
      }
      ```
      </TabItem>
  </Tabs>

2. Create a secret using `manifests` or with `External Secrets Operator` to enable the **sonar-operator** to connect to the **sonarqube** for provisioning:

  <Tabs
    defaultValue="manifests"
    values={[
      {label: 'Manifests', value: 'manifests'},
      {label: 'External Secrets Operator', value: 'externalsecret'},
    ]}>
    <TabItem value="manifests">
      ```yaml
      apiVersion: v1
      kind: Secret
      metadata:
        name: ci-sonar
        namespace: sonar
      type: Opaque
      stringData:
        password: <sonar-ci-password>
      ```
    </TabItem>
    <TabItem value="externalsecret">
      ```json
      "sonarqube-ci-user":
      {
        "password": "XXXXXXX"
      }
      ```
      </TabItem>
  </Tabs>

## SonarQube configuration overview with sonar-operator

### Plugin Management

The SonarQube instance includes pre-installed plugins to meet common project needs. Additional plugins, if required, can be installed by updating the [SonarQube values.yaml](https://github.com/epam/edp-cluster-add-ons/blob/build/0.1.0-SNAPSHOT.236/clusters/core/addons/sonar/values.yaml#L26) file in the forked add-ons repository.

### Group Permissions

Access control in SonarQube is organized through predefined groups:

- **sonar-administrators:** System administrators with full access to manage the instance.
- **sonar-developers:** Developers who can view and edit project settings (managed by the Sonar Operator).
- **sonar-users:** Default group for all authenticated users with basic project viewing rights.
- **view-group:** Grants browsing access for users requiring read-only permissions.

    ![sonarqube kuberocketci permission template](../../assets/operator-guide/code-quality/sonarqube-kuberocketci-permission-template.png "sonarqube kuberocketci permission template")

### Permission Templates

Permissions in SonarQube are associated with projects through permission templates:

- **edp-default:** The default template applied to all projects, ensuring consistent group-level access management across the platform.

### Quality Gates

Quality Gates ensure that code quality standards are met before further development or deployment proceeds. The Sonar Operator manages them as `SonarQualityGate` resources:

- **Mastery (default):** The strictest gate. Requires no new issues (`new_violations`), 80% overall and new-code coverage, at most 3% duplicated lines on new code, all security hotspots reviewed, and no worse than C security rating and D reliability rating. Tests must pass without errors or failures.
- **Standard:** The same conditions as Mastery, except that new issues are not blocking.
- **Light-no-Bugs, Light-no-Coverage, Light-no-Coverage-no-Hotspots, Light-no-NewCodeCoverage, Light-no-Security, Light-no-SecurityHotspots:** Relaxed variants for projects with a temporary exception. Each one drops the check named in its title, for example, **Light-no-Security** drops the security rating and security hotspots review conditions.
- **Out-of-scope:** A gate without conditions for projects that are not subject to quality checks.
- **Sonar way (built-in):** The predefined SonarQube gate, not customized for any specific project.

To use a gate other than the default for a project, assign it to the project in SonarQube under **Project Settings** > **Quality Gate**.

    ![sonarqube kuberocketci quality gate](../../assets/operator-guide/code-quality/sonarqube-kuberocketci-qualitygate.png "sonarqube kuberocketci quality gate")

### Quality Profiles

Quality Profiles define the rules used during code analysis. The Sonar Operator manages them as `SonarQualityProfile` resources:

- **New way (default for Java):** Inherits from the built-in **Sonar way** profile (`spec.parent: Sonar way`) and adds the FindBugs, FindSecBugs, and Checkstyle rules with the KubeRocketCI severity overrides. The profile requires the FindBugs plugin 4.7.0 and the Checkstyle plugin, which are installed with the add-ons [SonarQube plugins](https://github.com/epam/edp-cluster-add-ons/blob/main/clusters/core/addons/sonar/values.yaml).
- **Sonar way (built-in):** The profile that **New way** inherits from. Rules inherited from the parent are not listed in the resource and follow the parent profile.

The previous **edp-way** profile and **EDP way** quality gate are no longer provided. Analyses of projects that used them continue with the default profile and gate.

:::note
The Sonar Operator does not deactivate inherited rules, so the rule `java:S4544` stays active in **New way**. Deactivate it once in SonarQube after the first sync under **Quality Profiles** > **New way** > **Rules**. Also, Java analysis with the FindBugs rules requires `sonar.java.binaries` to be set in the project.
:::

:::warning
When upgrading the Sonar Operator to 3.5.0, update the `SonarQualityProfile` CRD before syncing the `New way` profile, since the older CRD does not have the `spec.parent` field:

```bash
kubectl apply --server-side --force-conflicts -f https://raw.githubusercontent.com/epam/edp-sonar-operator/v3.5.0/config/crd/bases/edp.epam.com_sonarqualityprofiles.yaml
```
:::

## Configuration SonarQube ci-user without sonar-operator

To establish robust authentication and precise access control, generating a SonarQube token is essential. This token is a distinct identifier, enabling effortless integration between SonarQube and KubeRocketCI. To generate the SonarQube token, proceed with the following steps:

1. Open the SonarQube UI and navigate to **Administration** -> **Security** -> **User**. Create a new user or select an existing one. Click the `Options List` icon to create a token:

    ![SonarQube user settings](../../assets/operator-guide/code-quality/sonar-create-user.png "SonarQube user settings")

2. Type the `ci-user` username, define an expiration period, and click the `Generate` button to create the token:

    ![SonarQube create token](../../assets/operator-guide/code-quality/sonar-generate-token.png "SonarQube create token")

3. Click the `Copy` button to copy the generated `<Sonarqube-token>`:

    ![SonarQube token](../../assets/operator-guide/code-quality/sonar-copy-token.png "SonarQube token")

## Integrate SonarQube With KubeRocketCI

For provision secret using manifest, KubeRocketCI portal or with the externalSecrets operator:

<Tabs
  defaultValue="kuberocketci"
  values={[
    {label: 'KubeRocketCI portal', value: 'kuberocketci'},
    {label: 'Manifests', value: 'manifests'},
    {label: 'External Secrets Operator', value: 'externalsecret'},
  ]}>

  <TabItem value="kuberocketci">
  Go to the **Portal** open **Configuration** -> **Code Quality** -> **SonarQube**. Update or click **+ Add integration** fill in the `URL` and `Token` fields and click the `Save` button:

  ![SonarQube update manual secret](../../assets/operator-guide/code-quality/sonar-secret-password.png "SonarQube update manual secret")
  </TabItem>

  <TabItem value="manifests">

  ```yaml
  apiVersion: v1
  kind: Secret
  metadata:
    name: ci-sonarqube
    namespace: krci
    labels:
      app.edp.epam.com/secret-type: sonar
      app.edp.epam.com/integration-secret: "true"
  type: Opaque
  stringData:
    url: https://sonarqube.example.com
    token: <sonarqube-token>
  ```

  </TabItem>

  <TabItem value="externalsecret">

  ```json
  "ci-sonarqube":
  {
    "url": "https://sonarqube.example.com",
    "token": "XXXXXXXXXXXX"
  },
  ```

  Go to the **Portal** open **Configuration** -> **Code Quality** -> **SonarQube** and see the `Managed by External Secret` message:

  ![SonarQube managed by external secret operator](../../assets/operator-guide/code-quality/sonar-externalsecret-password.png "SonarQube managed by external secret operator")

  More details about External Secrets Operator integration can be found in the [External Secrets Operator Integration](https://epam.github.io/edp-install/operator-guide/code-quality/external-secrets-operator-integration/) page.
  </TabItem>

</Tabs>

## Configure the KubeRocketCI Portal

The KubeRocketCI Portal reads SonarQube data for the **Code Quality** tab of a project and for the SAST pages. It uses its own connection, separate from the `ci-sonarqube` secret that pipelines use.

1. Use a SonarQube token of a user that has the `Browse` and `View Issues` permissions on the projects. The `ci-user` token from the previous section can be used.

2. Set the SonarQube URL in the `krci-portal` values:

    ```yaml
    krci-portal:
      configEnv:
        SONAR_HOST_URL: https://sonarqube.example.com
        # Optional: browser-facing URL, when it differs from SONAR_HOST_URL
        SONAR_WEB_URL: https://sonarqube.example.com/
    ```

3. Add the token to the Portal secret as `SONAR_TOKEN` (see [Create the portal-secret Kubernetes Secret](../upgrade/upgrade-krci-3.13.md#62-create-the-portal-secret-kubernetes-secret)). With the External Secrets Operator, store it under the Portal `eso.secretPath`; change the value in the external store, because the Operator overwrites manual changes of the Secret. Restart the Portal to apply the token.

4. Run a build pipeline for the codebase, then open **Projects** -> *the project* -> **Code Quality** to verify the data. The portal looks up the SonarQube project by the codebase name:

    ![SonarQube Code Quality widget](../../assets/operator-guide/code-quality/sonarqube-widget-working.png "SonarQube Code Quality widget")

If the tab shows `SONAR_HOST_URL environment variable is not configured` or `SONAR_TOKEN environment variable is not configured`, set the missing variable and restart the Portal. If the tab shows `SonarQube upstream failure`, see [SonarQube Upstream Failure](../troubleshooting/sonarqube-upstream-failure.md).

## Project Analysis Flow

1. SonarQube analysis is seamlessly integrated into KubeRocketCI pipelines, triggered during both review and build pipelines:

- **Review Pipeline:** Analyzes only the changes made in a pull request.
- **Build Pipeline:** Analyzes the main branch codebase to ensure overall project quality.

2. SonarQube projects are named based on the corresponding KubeRocketCI project names, making it easy to navigate analysis results in the SonarQube UI mode details how to configure repo [project-project.settings](../../user-guide/application-sonarqube-project-properties.md):

    ![SonarQube project](../../assets/operator-guide/code-quality/sonarqube-project-analysis.png "[SonarQube project")

## Related Articles

* [KubeRocketCI Widgets](../../user-guide/widgets.md)
* [Publish SonarQube Reports to Pull Requests](sonarqube-pr-decoration.md)
* [Sonarqube Project Properties for Application](../../user-guide/application-sonarqube-project-properties.md)
* [Install KubeRocketCI With Values File](../install-kuberocketci.md)
* [Install External Secrets Operator](../secrets-management/install-external-secrets-operator.md)
* [External Secrets Operator Integration](../secrets-management/external-secrets-operator-integration.md)
* [Cluster Add-Ons Overview](../add-ons-overview.md)
