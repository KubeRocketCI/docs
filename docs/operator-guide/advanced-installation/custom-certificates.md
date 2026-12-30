---
title: "Custom Certificates"
description: "Trust a private CA in KubeRocketCI: one secret for the Git server, the chart values of each component, the Argo CD entry, and the Keycloak truststore."
sidebar_label: "Custom Certificates"
---
<!-- markdownlint-disable MD025 -->

# Custom Certificates

<head>
  <link rel="canonical" href="https://docs.kuberocketci.io/docs/operator-guide/advanced-installation/custom-certificates" />
</head>

A component that connects to a server with a certificate of a private certificate authority (CA) must trust that CA. This page describes the CA of a Git server, the CA of other services, and the setup for Keycloak.

## Prerequisites

- The CA certificate in PEM format, for example in the file `ca.crt`
- Kubectl version 1.34.0+ is installed. Please refer to the [Kubernetes official website](https://kubernetes.io/releases/download/) for details.
- [Helm](https://helm.sh) version 3.19.0+ is installed. Please refer to the [Helm page](https://github.com/helm/helm/releases) on GitHub for details.
- For Keycloak only: [Java](https://www.oracle.com/in/java/technologies/downloads/) with the `keytool` command inside

## Private CA of a Git Server

The platform uses one secret for the CA of a Git server: `custom-ca-certificates` with the key `ca.crt`, in the platform namespace. Argo CD has its own certificate entry.

### Create the Secret

Create the secret before you turn on the chart values: a component with `caCerts.enabled` does not start without it.

```bash
kubectl -n krci create secret generic custom-ca-certificates \
  --from-file=ca.crt=<path-to-ca-certificate>
```

:::warning
An earlier version of this page created the secret with the key `CA.crt`. Key names are case-sensitive, and the Git Tasks and the status Tasks read `ca.crt` only. If your secret has the key `CA.crt`, add the key `ca.crt`:

```bash
kubectl -n krci patch secret custom-ca-certificates --type merge \
  -p "{\"data\":{\"ca.crt\":\"$(kubectl -n krci get secret custom-ca-certificates -o jsonpath='{.data.CA\.crt}')\"}}"
```

If you run Gerrit with `caCerts.enabled`, change each chart value that names `CA.crt` to `ca.crt`, then remove the old key. Gerrit does not start with two keys that differ only in letter case:

```bash
kubectl -n krci patch secret custom-ca-certificates --type json \
  -p '[{"op":"remove","path":"/data/CA.crt"}]'
```

Without Gerrit, do not delete the key `CA.crt` while your chart values name it.
:::

### Components That Use the CA

|Component|How It Gets the CA|
|:-|:-|
|codebase-operator|`codebase-operator.caCerts`|
|Tekton interceptor|`edp-tekton.interceptor.caCerts`|
|Tekton reporter|`edp-tekton.reporter.caCerts`|
|gitfusion|`gitfusion.caCerts`|
|Git Tasks `git-clone`, `git-cli`, and `gitlab-set-label`|No value. The Task reads the key `ca.crt` when the secret exists.|
|Status Tasks `github-set-status`, `gitlab-set-status`, `bitbucket-set-status`, and `gerrit-set-review`|No value. The Task reads the key `ca.crt` when the secret exists.|
|Task `argocd-diff-preview`|No value. The Task reads the key `ca.crt` when the secret exists.|
|Gerrit, if you install it with the platform|`gerrit-operator.gerrit.caCerts`|
|Argo CD|The ConfigMap `argocd-tls-certs-cm`. Argo CD does not use the secret.|

### Set the Chart Values

The platform chart `edp-install` has the values file [values-custom-certs.yaml](https://github.com/epam/edp-install/blob/master/deploy-templates/values-custom-certs.yaml) that turns on the CA for the components of the table. It also sets `edp-tekton.kaniko.customCert`, so image builds use the same CA for the container registry. Pass the file after your own values:

```bash
helm pull epamedp/edp-install --version <version> --untar
helm upgrade --install krci epamedp/edp-install --namespace krci --version <version> \
  --values values.yaml \
  --values edp-install/values-custom-certs.yaml
```

:::warning
Helm replaces a list of your values with the list of a later file. If your values set `volumes` or `volumeMounts` of a component that the file also sets, merge the entries into one list.
:::

If Argo CD installs the platform, copy the values of the file into the values of your platform application.

:::warning
The codebase-operator verifies TLS on every outbound HTTPS connection it makes (integration secret connection checks, git provider APIs), and this verification cannot be disabled. When `caCerts.enabled` is `true`, certificates from the referenced secret are trusted in addition to the system bundle.
:::

:::note
Gerrit imports only the first certificate of each secret key.
:::

### Add the CA to Argo CD

Argo CD reads the CA of a Git server from the ConfigMap `argocd-tls-certs-cm` in its namespace. The key is the host name of the Git server, without a scheme or a port. Add the entry and keep the entries that exist:

```bash
kubectl -n argocd edit configmap argocd-tls-certs-cm
```

```yaml
data:
  git.example.com: |
    -----BEGIN CERTIFICATE-----
    ...
    -----END CERTIFICATE-----
```

If a Helm chart manages the ConfigMap, add the entry to the values of that chart.

### Restart After a Change of the Certificate

The codebase-operator, the interceptor, the reporter, and gitfusion read the certificate at start. After you change the certificate, restart them:

```bash
kubectl -n krci rollout restart deployment/codebase-operator \
  deployment/tekton-interceptor deployment/tekton-reporter deployment/gitfusion
```

Restart Gerrit too, if you use it. Tekton Tasks read the secret at each new run.

If a Git Server has a certificate error, see [Git Server Status Errors](../troubleshooting/git-server-errors.md).

## Custom Certificates of Other Components

The secret `custom-ca-certificates` also serves the CA of other services. These charts support custom certificates:

| Helm Chart | Sub Resources |
| - | - |
| codebase-operator | codebase-operator |
| gerrit-operator | edp-gerrit |
| sonar-operator | sonar-operator, edp-sonar |
| keycloak-operator | keycloak-operator |
| nexus-operator | oauth2-proxy |
| edp-install | oauth2-proxy |
| krci-portal | krci-portal |

For a chart with no `caCerts` value, mount the `custom-ca-certificates` secret to the pod as a volume.

Example of specifying custom certificates for the `keycloak-operator`:

```yaml
...
keycloak-operator:
  enabled: true

  # -- Additional volumes to be added to the pod
  extraVolumes:
    - name: custom-ca
      secret:
        defaultMode: 420
        secretName: custom-ca-certificates

  # -- Additional volumeMounts to be added to the container
  extraVolumeMounts:
    - name: custom-ca
      mountPath: /etc/ssl/certs/ca.crt
      readOnly: true
      subPath: ca.crt
...
```

## Enable the SPI Truststore of Keycloak

To import custom certificates to Keycloak, follow the steps below:

1. Generate the `cacerts` local keystore and import the certificate there using the keytool tool:

    ```bash
    keytool -importcert -file ca.crt \
    -alias ca.crt -keystore ./cacerts \
    -storepass changeit -trustcacerts \
    -noprompt
    ```

2. Create the `custom-keycloak-keystore` keystore secret from the `cacerts` file in the `security` namespace:

    ```bash
    kubectl -n security create secret generic custom-keycloak-keystore \
    --from-file=./cacerts
    ```

3. Create the `spi-truststore-data` SPI truststore secret in the `security` namespace:

    ```bash
    kubectl -n security create secret generic spi-truststore-data \
    --from-literal=KC_SPI_TRUSTSTORE_FILE_FILE=/opt/keycloak/spi-certs/cacerts \
    --from-literal=KC_SPI_TRUSTSTORE_FILE_PASSWORD=changeit
    ```

4. Update the Keycloak `values.yaml` file from the [Install Keycloak](../auth/keycloak.md) page.

   <details>
      <summary><b>values.yaml</b></summary>
        ```yaml
        ...
        extraVolumeMounts: |
          ...
          # Use the Keycloak truststore for SPI connection over HTTPS/TLS
          - name: spi-certificates
            mountPath: /opt/keycloak/spi-certs
            readOnly: true
          ...

        extraVolumes: |
          ...
          # Use the Keycloak truststore for SPI connection over HTTPS/TLS
          - name: spi-certificates
            secret:
              secretName: custom-keycloak-keystore
              defaultMode: 420
          ...

        ...
        extraEnvFrom: |
          - secretRef:
              name: spi-truststore-data
        ...
        ```
    </details>

## Related Articles

* [Install KubeRocketCI](../install-kuberocketci.md)
* [Install Keycloak](../auth/keycloak.md)
* [Git Server Status Errors](../troubleshooting/git-server-errors.md)
