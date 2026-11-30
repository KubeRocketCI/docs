---
title: "Install and Integrate DefectDojo"
description: "Install DefectDojo on Kubernetes with Helm, integrate it with KubeRocketCI pipelines, and connect the KubeRocketCI Portal to its findings: step-by-step setup for vulnerability management."
sidebar_label: "DefectDojo"
---
<!-- markdownlint-disable MD025 -->

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# Install and Integrate DefectDojo

<head>
  <link rel="canonical" href="https://docs.kuberocketci.io/docs/operator-guide/devsecops/defectdojo" />
</head>

Install DefectDojo on Kubernetes with Helm and integrate it into KubeRocketCI pipelines for vulnerability management. Once installed, you can enable single sign-on by following the [DefectDojo Microsoft Entra OIDC SSO Setup](../microsoft-entra/defectdojo-oidc-authentication.md) guide.

:::info
  It is also possible to install DefectDojo using the add-ons approach. For details, please refer to the [KubeRocketCI addons approach](https://github.com/epam/edp-cluster-add-ons).
:::

:::note
  For details on how KubeRocketCI pipelines report findings to DefectDojo, including the data model, engagement naming, and scan types, refer to [Security Scanning Pipelines](./security-pipelines.md). For the runtime findings of the cluster workloads, refer to [Runtime Security Findings in DefectDojo](./runtime-security-findings.md). To show the findings in the KubeRocketCI Portal, refer to [Configure the KubeRocketCI Portal](#configure-the-kuberocketci-portal).
:::

## Prerequisites

- Kubectl version 1.34.0+ is installed. Please refer to the [Kubernetes official website](https://kubernetes.io/releases/download/) for details.
- [Helm](https://helm.sh) version 3.19.0+ is installed. Please refer to the [Helm page](https://github.com/helm/helm/releases) on GitHub for details.
- DefectDojo 3.5.0 is the tested and recommended version (chart 1.9.65); earlier versions may work but are not tested.

## Installation Options

To install DefectDojo on Kubernetes, deploy the official [DefectDojo Helm chart](https://github.com/DefectDojo/django-DefectDojo/tree/master/helm/defectdojo), which ships the application with its PostgreSQL database and Valkey message broker. KubeRocketCI supports two paths: a GitOps deployment through the [Cluster Add-Ons](https://github.com/epam/edp-cluster-add-ons) repository (recommended, managed by Argo CD), or a direct `helm upgrade --install` with your own values.

Upstream reference: [DefectDojo Helm chart 1.9.65 README](https://github.com/DefectDojo/django-DefectDojo/blob/3.5.0/helm/defectdojo/README.md).

:::warning Open Source SSO Limitation
  DefectDojo 3.x open source has **no SSO support**. Keycloak/OIDC integration is available only in DefectDojo Pro. The [DefectDojo Microsoft Entra OIDC SSO Setup](../microsoft-entra/defectdojo-oidc-authentication.md) guide applies to DefectDojo 2.x or DefectDojo Pro only. For open source 3.x, only local username/password login is supported.
:::

## Install DefectDojo via Cluster Add-Ons

To install DefectDojo in environment, it's recommended to use the resources provided in the [Cluster Add-Ons](https://github.com/epam/edp-cluster-add-ons) repository. Leveraging the Cluster Add-Ons simplifies the deployment and management process, providing a streamlined method to integrate DefectDojo into infrastructure.

1. Navigate to the forked cluster Add-Ons repository and align the [defectdojo values.yaml](https://github.com/epam/edp-cluster-add-ons/tree/main/clusters/core/addons/defectdojo/values.yaml) file. Follow the instructions to deploy DefectDojo.

2. Update the configuration to enable **DefectDojo** in [Add-Ons](https://github.com/epam/edp-cluster-add-ons/blob/main/clusters/core/apps/values.yaml) repository:

    ```yaml title="clusters/core/apps/values.yaml"
    defectdojo:
      createNamespace: true
      enable: true
    ```

3. Sync resources and wait till the all **DefectDojo** resources is created:

    ![DefectDojo ArgoCD applications](../../assets/operator-guide/devsecops/defectdojo-addons-deploy.png "DefectDojo ArgoCD applications")

## Install DefectDojo with the Helm Chart

1. Check that a security namespace is created. If not, run the following command to create it:

    ```bash
    kubectl create namespace defectdojo
    ```

    :::warning For the OpenShift users
        When using the OpenShift platform, install the `SecurityContextConstraints` resource. In case of using a custom namespace for `defectdojo`, change the namespace in the `users` section.

      <details>
      <summary><b>View: defectdojo-scc.yaml</b></summary>
          ```yaml
          allowHostDirVolumePlugin: false
          allowHostIPC: false
          allowHostNetwork: false
          allowHostPID: false
          allowHostPorts: false
          allowPrivilegeEscalation: true
          allowPrivilegedContainer: false
          allowedCapabilities: null
          apiVersion: security.openshift.io/v1
          allowedFlexVolumes: []
          defaultAddCapabilities: []
          fsGroup:
            type: MustRunAs
            ranges:
              - min: 999
                max: 65543
          groups: []
          kind: SecurityContextConstraints
          metadata:
            annotations:
                "helm.sh/hook": "pre-install"
            name: defectdojo
          priority: 1
          readOnlyRootFilesystem: false
          requiredDropCapabilities:
          - KILL
          - MKNOD
          - SETUID
          - SETGID
          runAsUser:
            type: MustRunAsRange
            uidRangeMin: 1
            uidRangeMax: 65543
          seLinuxContext:
            type: MustRunAs
          supplementalGroups:
            type: RunAsAny
          users:
          - system:serviceaccount:defectdojo:defectdojo
          - system:serviceaccount:defectdojo:defectdojo-valkey
          - system:serviceaccount:defectdojo:default
          volumes:
          - configMap
          - downwardAPI
          - emptyDir
          - persistentVolumeClaim
          - projected
          - secret
          ```
      </details>
    :::

2. Add a chart repository:

    ```bash
    helm repo add defectdojo 'https://raw.githubusercontent.com/DefectDojo/django-DefectDojo/helm-charts'
    helm repo update
    ```

3. Create PostgreSQL admin secret:

    ```bash
    kubectl -n defectdojo create secret generic defectdojo-postgresql-specific \
    --from-literal=postgresql-password=<postgresql_password> \
    --from-literal=postgresql-postgres-password=<postgresql_postgres_password>
    ```

    :::note
      The `postgresql_password` and `postgresql_postgres_password` passwords must be 16 characters long.
    :::

4. Create Valkey secret:

    ```bash
    kubectl -n defectdojo create secret generic defectdojo-valkey-specific \
    --from-literal=valkey-password=<valkey_password>
    ```

    :::note
      The `valkey_password` password must be 10 characters long.
    :::

5. Create DefectDojo admin secret:

    ```bash
    kubectl -n defectdojo create secret generic defectdojo \
    --from-literal=DD_ADMIN_PASSWORD=<dd_admin_password> \
    --from-literal=DD_SECRET_KEY=<dd_secret_key> \
    --from-literal=DD_CREDENTIAL_AES_256_KEY=<dd_credential_aes_256_key> \
    --from-literal=METRICS_HTTP_AUTH_PASSWORD=<metric_http_auth_password>
    ```

    :::note
      The `dd_admin_password` password must be 22 characters long.

      The `dd_secret_key` password must be 128 characters long.

      The `dd_credential_aes_256_key` password must be 128 characters long.

      The `metric_http_auth_password` password must be 32 characters long.
    :::

6. Install DefectDojo 3.5.200 using the [defectdojo/defectdojo](https://github.com/DefectDojo/django-DefectDojo/tree/3.5.200/helm/defectdojo) Helm chart 1.9.70:

    ```bash
    helm upgrade --install \
    defectdojo \
    --version 1.9.70 \
    defectdojo/defectdojo \
    --namespace defectdojo \
    --values values.yaml
    ```

    The chart uses the DefectDojo images of its app version, 3.5.200, so the *values.yaml* file sets no image tag. Check out the *values.yaml* file sample of the DefectDojo customization:

    <details>
    <summary><b>View: values.yaml</b></summary>

      ```yaml
      fullnameOverride: defectdojo
      host: defectdojo.<ROOT_DOMAIN>
      siteUrl: https://defectdojo.<ROOT_DOMAIN>
      alternativeHosts:
        - defectdojo-django.defectdojo

      initializer:
        # runs the database migrations on install and upgrade; keep it enabled
        run: true
      django:
        ingress:
          enabled: true # change to 'false' for OpenShift
          activateTLS: false
      ```

    </details>

7. For the OpenShift platform, install a Route:

    <details>
    <summary><b>View: defectdojo-route.yaml</b></summary>

      ```yaml
      kind: Route
      apiVersion: route.openshift.io/v1
      metadata:
        name: defectdojo
        namespace: defectdojo
      spec:
        host: defectdojo.<ROOT_DOMAIN>
        path: /
        tls:
          insecureEdgeTerminationPolicy: Redirect
          termination: edge
        to:
          kind: Service
          name: defectdojo-django
        port:
          targetPort: http
        wildcardPolicy: None

      ```

    </details>

## Configure the DefectDojo ci-user

DefectDojo 3.5.200 has no global roles. A user gets access either as a staff user or as an authorized user of a Product Type, shown as an **Organization** in the UI. The KubeRocketCI pipelines write to the `KubeRocketCI` Organization by default. To prepare DefectDojo for integration with KubeRocketCI, follow the steps below:

1. Create the ci user in the DefectDojo UI:

    - Log in to the DefectDojo UI with the `admin` credentials:

      ```bash
      echo "DefectDojo admin password: $(kubectl \
      get secret defectdojo \
      --namespace=defectdojo \
      --output jsonpath='{.data.DD_ADMIN_PASSWORD}' \
      | base64 --decode)"
      ```

    - Go to **Users**, click **New User**, and create the user, for example `ci-user`.

    - Grant the user access with one of these options:

      - **Staff user**: select **Staff status** when you create the user. Only a superuser, such as `admin`, can set it.

      - **Authorized user of the `KubeRocketCI` Organization**: leave **Staff status** cleared. Go to **Organizations** -> **Add Organization** and create the `KubeRocketCI` Organization. Open it, and in the **Authorized Users** panel, click **Add Users** and add the user.

    :::warning
      With the second option, create the `KubeRocketCI` Organization before the first pipeline run. A user without the staff status has access only to the Organizations that list it in **Authorized Users**. DefectDojo does not add the user there when its import creates the Organization.
    :::

2. Get a token of the DefectDojo user:

    - Log in to the DefectDojo UI with the credentials of the user from the previous step.

    - Open the user menu and select **API v2 Key**.

    - Copy the API key.

      ![DefectDojo api key](../../assets/operator-guide/devsecops/defectdojo-api-key.png "DefectDojo api-key")

## Integrate DefectDojo with KubeRocketCI

Provision the secret using `KubeRocketCI portal`, `Manifest` or with the `externalSecrets` operator:

    <Tabs
      defaultValue="portal"
      values={[
        {label: 'KubeRocketCI portal', value: 'portal'},
        {label: 'Manifest', value: 'manifest'},
        {label: 'External Secrets Operator', value: 'eso'}
      ]}>
      <TabItem value="portal">
      Go to the **Portal** open **Configuration** -> **SECURITY** -> **DEFECTDOJO**. Update or click **+ ADD INTEGRATION** fill fields `Quick Link URL`, `URL` and `Token` click the `save` button.

      ![DefectDojo update manual secret](../../assets/operator-guide/devsecops/defectdojo-token.png "DefectDojo update manual secret")
      </TabItem>

      <TabItem value="manifest">
      ```yaml
      apiVersion: v1
      kind: Secret
      metadata:
        name: ci-defectdojo
        namespace: krci
        labels:
          app.edp.epam.com/secret-type: defectdojo
          app.edp.epam.com/integration-secret: "true"
      stringData:
        url: https://defectdojo.example.com
        token: <token>
      ```
      </TabItem>

      <TabItem value="eso">
        Store defectdojo URL and Token in AWS Parameter Store with following format:

      ```json
      "ci-defectdojo":
      {
        "url": "https://defectdojo.example.com",
        "token": "XXXXXXXXXXXX"
      }
      ```

      Go to the **Portal** open **Configuration** -> **SECURITY** -> **DefectDojo** and see the `Managed by External Secret` message.

      ![DefectDojo managed by external secret operator](../../assets/operator-guide/devsecops/defectdojo-external-secret.png "DefectDojo managed by external secret operator")

      More details about the External Secrets Operator integration procedure can be found in the [External Secrets Operator Integration](../secrets-management/external-secrets-operator-integration.md) page.
      </TabItem>
    </Tabs>

After following the instructions provided, you should be able to integrate your DefectDojo with the KubeRocketCI using one of the available scenarios.

## Configure the KubeRocketCI Portal

The KubeRocketCI Portal reads DefectDojo to show the security findings of projects, Deployments, Environments, and the platform. For these views, refer to [Security Findings](../../user-guide/security/security-findings.md). The portal uses its own DefectDojo user and is tested with DefectDojo 3.5.200.

Each DefectDojo user of the platform has one purpose:

| User | Purpose | Token location |
|---|---|---|
| CI user, for example `ci-user` | Uploads the results of the security scan pipelines | The `ci-defectdojo` Secret |
| Operator user, one per cluster | Uploads the runtime findings of krci-security-operator | The `defectdojo.secretName` Secret of the operator. See [DefectDojo API Token](./runtime-security-findings.md#defectdojo-api-token) |
| Portal user, one per KubeRocketCI installation | Reads the findings for the portal | The `DEFECTDOJO_TOKEN` key of the `portal-secret` Secret |

:::warning
  Every user signed in to the portal sees all findings of the Product Type that the portal reads, in every namespace and codebase, whatever their Kubernetes access. Decide who gets portal access with this in mind.
:::

To connect the portal to DefectDojo, follow the steps below:

1. Create the portal user. Log in to the DefectDojo UI as a superuser, such as `admin`, go to **Users**, click **New User**, and create the user, for example `krci-portal`, with a password. Leave **Staff status** and **Superuser status** cleared.

2. Give the user access to one Organization. Open **Organizations** and the Organization that the platform writes to, `KubeRocketCI` by default. If it does not exist yet, create it with **Add Organization** before the first pipeline run or import: DefectDojo does not add the portal user to an Organization that an import creates. In the **Authorized Users** panel, click **Add Users** and add the portal user. Do not add the user to any other Organization.

    The user gets access to the products of this Organization, including the products created later, and to nothing else.

    :::note
      Open-source DefectDojo has no read-only role. An authorized user of an Organization can also add, edit, and import findings in its products. The portal sends only read requests, but protect its token as the token of the CI user.
    :::

3. Get the token of the portal user. Log in to the DefectDojo UI as this user, open the user menu, select **API v2 Key**, and copy the API key.

4. Add the token to the `portal-secret` Secret as `DEFECTDOJO_TOKEN`:

    * If the Secret is created manually, add the key to it:

        ```bash
        kubectl -n <krci-namespace> patch secret portal-secret --type merge \
          -p '{"stringData":{"DEFECTDOJO_TOKEN":"<api-key>"}}'
        ```

    * If the External Secrets Operator creates the Secret, add `DEFECTDOJO_TOKEN` as a top-level property of the portal `eso.secretPath`, next to `SERVER_SECRET`. Do not put it inside the `ci-defectdojo` property: the `ExternalSecret` copies each top-level property into a key of `portal-secret`, at its next refresh. To apply the key at once, force-sync the `ExternalSecret` as in [Feature Is Not Configured](../troubleshooting/feature-not-configured.md#solution), check that `portal-secret` holds `DEFECTDOJO_TOKEN`, and restart the portal.

    For the other keys of the Secret, see [Create the portal-secret Kubernetes Secret](../upgrade/upgrade-krci-3.13.md#62-create-the-portal-secret-kubernetes-secret).

5. Set the DefectDojo address in the `krci-portal` values of `edp-install` and upgrade the release:

    ```yaml
    krci-portal:
      configEnv:
        DEFECTDOJO_URL: http://defectdojo-django.defectdojo
        # Browser-facing URL of the links to DefectDojo; needed when DEFECTDOJO_URL is an in-cluster address
        DEFECTDOJO_WEB_URL: https://defectdojo.example.com
    ```

    * `DEFECTDOJO_URL` is the address that the portal server calls. An in-cluster Service address, such as `http://defectdojo-django.defectdojo`, must be listed in `alternativeHosts` of the DefectDojo values, as in the sample of [Install DefectDojo with the Helm Chart](#install-defectdojo-with-the-helm-chart). Otherwise, DefectDojo rejects the requests, and the portal reports it as unreachable.
    * `DEFECTDOJO_WEB_URL` is the address that the browser uses. The portal builds its links to DefectDojo from it, or from `DEFECTDOJO_URL` when it is not set, so set it with an in-cluster `DEFECTDOJO_URL`.
    * `DEFECTDOJO_PRODUCT_TYPE` is the Product Type, shown as an Organization in the UI, that the portal reads. Keep the default `KubeRocketCI`. See [Product Type](./runtime-security-findings.md#product-type).

    The upgrade restarts the portal when `configEnv` changes. After a change of the Secret alone, restart the portal.

6. Open **Security** > **Findings** > **Overview** in the portal: the level cards show the findings of the platform. If the page shows `DefectDojo is not connected` or `DefectDojo is unreachable`, see [Feature Is Not Configured](../troubleshooting/feature-not-configured.md) and the [states of the views](../../user-guide/security/security-findings.md#states). If every level shows `No scan data` although scans ran, check that the portal user is an authorized user of the Organization (step 2) and that `DEFECTDOJO_PRODUCT_TYPE` names it (step 5).

For the **Runtime** findings, install krci-security-operator 0.4.0 or later on every cluster that runs Environments, with the cluster name that the Environments use and `labelTags.namespace` set to `app.edp.epam.com/tenant`. The portal reads the runtime tests by the `report-kind` tag that 0.4.0 writes. See [Cluster Name](./runtime-security-findings.md#cluster-name) and [Label Tags](./runtime-security-findings.md#label-tags).

:::warning
  Use one DefectDojo per KubeRocketCI installation. Installations that share one write into the same `<codebase>` product when their codebases have one name. Installations on two clusters also write into the same `in-cluster/<namespace>` products, because each names its own cluster `in-cluster`. Their findings mix.
:::

## Related Articles

* [Security Findings](../../user-guide/security/security-findings.md)
* [Runtime Security Findings in DefectDojo](./runtime-security-findings.md)
* [Install External Secrets Operator](../secrets-management/install-external-secrets-operator.md)
* [External Secrets Operator Integration](../secrets-management/external-secrets-operator-integration.md)
* [Install Harbor](../artifacts-management/harbor-installation.md)
* [DefectDojo Microsoft Entra OIDC SSO Setup](../microsoft-entra/defectdojo-oidc-authentication.md)
