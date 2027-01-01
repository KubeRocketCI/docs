---

title: "Integrate Argo CD"
description: "Integrate Argo CD with KubeRocketCI: install Argo CD with Helm, give it access to GitHub with a GitHub App, and create the Argo CD project."
sidebar_label: "Integrate Argo CD"

---
<!-- markdownlint-disable MD025 -->

# Integrate Argo CD

<head>
  <link rel="canonical" href="https://docs.kuberocketci.io/docs/quick-start/integrate-argocd" />
</head>

KubeRocketCI employs Argo CD as a Continuous Deployment tool for its purposes. This page provides guidance on the installation procedure for Argo CD.

## Installation

To install Argo CD, follow the steps below:

1. Add a Helm Chart repository:

    ```bash
    helm repo add argocd https://argoproj.github.io/argo-helm
    helm repo update
    ```

2. Create the `argocd-values.yaml` file and paste the following data:

    <details>
    <summary><b>View: argocd-values.yaml</b></summary>

    ```yaml
    redis-ha:
      enabled: false
    redis:
      enabled: true

    server:
      replicas: 1
      env:
        - name: ARGOCD_API_SERVER_REPLICAS
          value: '1'

      ingress:
        enabled: true
        hosts:
          # after domain creation update
          - "argocd-dev.example.com"

    applicationSet:
      # Cluster-wide RBAC, required with applicationsetcontroller.namespaces
      allowAnyNamespace: true
      serviceAccount:
        # -- Annotations applied to created service account
        annotations: {}

    # we use Keycloak so no DEX is required
    dex:
      enabled: false

    configs:
      secret:
        # -- Create the argocd-secret
        createSecret: true
      cm:
        application.instanceLabelKey: argocd.argoproj.io/instance-kuberocketci

      params:
        server.insecure: true
        applicationsetcontroller.namespaces: krci
        # Required with applicationsetcontroller.namespaces, unless allowed.scm.providers is set
        applicationsetcontroller.enable.scm.providers: "false"
        application.namespaces: krci
    ```

    </details>

3. Apply the argocd-values.yaml file using the `helm install` command:

    ```bash
    helm install argo-cd argocd/argo-cd --values argocd-values.yaml --version 9.3.4 --create-namespace --wait -n argocd
    ```

:::info
  It may take a while for the Argo CD to be installed. The installation time depends on cluster capabilities.
:::

## Integration

The next step is to integrate Argo CD with the platform. Proceed with the instructions below:

1. Create a repository credential in the Argo CD namespace. Argo CD reads the repositories over HTTPS with the GitHub App from the [GitHub integration](./integrate-github.md). Replace `<github_account>` with the name of the GitHub organization, and keep the final slash of `url`. Replace `<app_id>` and `<installation_id>` with the IDs of the App, and `<private_key_file>` with the path to its `.pem` file:

    ```bash
    kubectl create secret generic argocd-github-app -n argocd \
      --from-literal=type=git \
      --from-literal=url="https://github.com/<github_account>/" \
      --from-literal=githubAppID="<app_id>" \
      --from-literal=githubAppInstallationID="<installation_id>" \
      --from-file=githubAppPrivateKey="<private_key_file>"
    kubectl label secret argocd-github-app -n argocd argocd.argoproj.io/secret-type=repo-creds
    ```

2. Create the argocd-project.yaml file, using, for example, the `krci` name:

    <details>
    <summary><b>View: argocd-project.yaml</b></summary>
      ```yaml
        apiVersion: argoproj.io/v1alpha1
        kind: AppProject
        metadata:
          name: krci
          namespace: argocd
          # Finalizer that ensures that project is not deleted until it is not referenced by any application
          finalizers:
            - resources-finalizer.argocd.argoproj.io
        spec:
          description: CD pipelines for my application
          roles:
            - name: developer
              description: Users for kuberocketci tenant
              policies:
                - p, proj:krci:developer, applications, create, krci/*, allow
                - p, proj:krci:developer, applications, delete, krci/*, allow
                - p, proj:krci:developer, applications, get, krci/*, allow
                - p, proj:krci:developer, applications, override, krci/*, allow
                - p, proj:krci:developer, applications, sync, krci/*, allow
                - p, proj:krci:developer, applications, update, krci/*, allow
                - p, proj:krci:developer, repositories, create, krci/*, allow
                - p, proj:krci:developer, repositories, delete, krci/*, allow
                - p, proj:krci:developer, repositories, update, krci/*, allow
                - p, proj:krci:developer, repositories, get, krci/*, allow
          destinations:
            # ensure we can deploy to ns with tenant prefix
            - namespace: 'krci-*'
            # allow to deploy to specific server (local in our case)
              server: https://kubernetes.default.svc
          # Deny all cluster-scoped resources from being created, except for Namespace
          clusterResourceWhitelist:
          - group: ''
            kind: Namespace
          # Allow all namespaced-scoped resources to be created, except for ResourceQuota, LimitRange, NetworkPolicy
          namespaceResourceBlacklist:
          - group: ''
            kind: ResourceQuota
          - group: ''
            kind: LimitRange
          - group: ''
            kind: NetworkPolicy
          # we are ok to create any resources inside namespace
          namespaceResourceWhitelist:
          - group: '*'
            kind: '*'
          # enable access only for specific git server. The example below 'krci' - it is namespace where KubeRocketCI is deployed
          sourceRepos:
            - https://github.com/<github_account>/*
          # enable capability to deploy objects from namespaces
          sourceNamespaces:
            - krci
      ```

      :::info
        Replace `<github_account>` with the name of the GitHub organization.
      :::
    </details>

3. Apply the argocd-project.yaml file:

    ```bash
    kubectl apply -f argocd-project.yaml
    ```

4. Retrieve the Argo CD admin secret and securely save it, as it will be required for further steps:

    ```bash
    kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d
    ```

Now that all the necessary preparations are completed, we can proceed with the [Application Deployment](./deploy-application.md).
