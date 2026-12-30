---
title: "Argo CD Integration"
description: "Connect Argo CD to your Git server over HTTPS for KubeRocketCI: repository credentials, private CA certificates, AppProject settings and Keycloak SSO."
sidebar_label: "Argo CD Integration"
---
<!-- markdownlint-disable MD025 -->

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# Argo CD Integration

<head>
  <link rel="canonical" href="https://docs.kuberocketci.io/docs/operator-guide/cd/argocd-integration" />
</head>

KubeRocketCI uses Argo CD as a [part of the Continuous Delivery/Continuous Deployment](../../user-guide/cd-pipeline-details.md)
implementation. Argo CD follows the best GitOps practices, uses Kubernetes native approach for the Deployment Management, has rich UI and
required RBAC capabilities.

## Argo CD Deployment Approach in KubeRocketCI

Argo CD can be installed using [two different approaches](https://argo-cd.readthedocs.io/en/stable/operator-manual/installation):

- Cluster-wide scope with the cluster-admin access
- Namespaced scope with the single namespace access

Both approaches can be deployed with High Availability (HA) or Non High Availability (non HA) installation manifests.

KubeRocketCI uses the HA deployment with the cluster-admin permissions, to minimize cluster resources consumption by sharing
single Argo CD instance across multiple KubeRocketCI Tenants. Please follow [the installation instructions](../install-argocd.md) to deploy Argo CD.

## Integration

- Argo CD is deployed in a separate `argocd` namespace.
- Argo CD uses a `cluster-admin` role for managing cluster-scope resources.
- The `control-plane` application is created using the App of Apps approach, and its code is managed by the `control-plane` members.
- The `control-plane` is used to onboard new Argo CD Tenants (Argo CD Projects - AppProject).
- The `KubeRocketCI Tenant Member` manages `Argo CD Applications` using `kind: Application` in the `krciTenant` namespace.

The [App Of Apps approach](https://argo-cd.readthedocs.io/en/stable/operator-manual/cluster-bootstrapping/) is used to
manage the `KubeRocketCI Tenants`. Inspect the [edp-grub](https://github.com/SergK/edp-grub) repository structure that is used to
provide the KubeRocketCI Tenants for the Argo CD Projects:

```bash
edp-grub
├── LICENSE
├── README.md
├── apps                      ### All Argo CD Applications are stored here
│   ├── grub-argocd.yaml      # Application that provisions Argo CD Resources - Argo Projects (KubeRocketCI Tenants)
│   └── grub-keycloak.yaml    # Application that provisions Keycloak Resources - Argo CD Groups (KubeRocketCI Tenants)
├── apps-configs
│   └── grub
│       ├── argocd            ### Argo CD resources definition
│       │   └── edp.yaml
│       └── keycloak          ### Keycloak resources definition
│           └── edp.yaml
├── bootstrap
│   └── root.yaml             ### Root application in App of Apps, which provision Applications from /apps
└── examples                  ### Examples
    └── tenant
        └── edp-petclinic.yaml
```

The Root Application must be created under the `control-plane` scope.

## Argo CD Configuration

Now that Argo CD is integrated, it is time to configure it properly. To configure Argo CD for KubeRocketCI, follow the steps below:

1. Modify the `argocd-cmd-params-cm` ConfigMap in the `argocd` namespace and add the `application.namespaces` parameter to the `data` subsection:

    <Tabs
      defaultValue="kubectl"
      values={[
        {label: 'kubectl', value: 'kubectl'},
        {label: 'manifest', value: 'manifest'}
      ]}>

      <TabItem value="kubectl">
        ```bash
        kubectl patch configmap argocd-cmd-params-cm -n argocd --type merge -p '{"data":{"application.namespaces":"krci"}}'
        ```
      </TabItem>

      <TabItem value="manifest">
        ```yaml
        data:
          application.namespaces: krci
        ```
      </TabItem>
    </Tabs>

2. Add a repository credential for each Git server. Argo CD reads the repositories over HTTPS. A [credential template](https://argo-cd.readthedocs.io/en/stable/user-guide/private-repositories/#credential-templates) gives one user name and token to each repository whose URL starts with its `url`.

    * `url` starts with `https://` and ends with `/`. It has a port only if the port is not 443.
    * `url` is the `spec.url` of the GitServer with a final slash, or a longer prefix for one group, for example `https://gitlab.example.com/my-group/`.
    * Argo CD uses the credential with the longest matching prefix.
    * Use a separate read-only token for Argo CD. The token of the GitServer Secret also works.
    * When the token expires, running workloads stay and new deploys fail.

    Use a different Secret name for each credential.

    <Tabs
      defaultValue="gitlab"
      values={[
        {label: 'GitLab', value: 'gitlab'},
        {label: 'Gerrit', value: 'gerrit'},
        {label: 'GitHub', value: 'github'},
        {label: 'Bitbucket', value: 'bitbucket'}
      ]}>

      <TabItem value="gitlab">

      The user name is `oauth2`. The token is a personal, group or project access token with the `read_repository` scope and the role **Reporter** or higher. A project access token reads one project only: for a `url` of a group, use a group or personal access token.

      1. In an editor, write the token to the file `~/argocd-token`.
      2. Create the Secret and delete the file:

          ```bash
          tr -d '\r\n' < ~/argocd-token |
            kubectl create secret generic argocd-bootstrap-repo -n argocd \
              --from-literal=type=git \
              --from-literal=url="https://<host>/<group>/" \
              --from-literal=username=oauth2 \
              --from-file=password=/dev/stdin &&
          kubectl label secret argocd-bootstrap-repo -n argocd argocd.argoproj.io/secret-type=repo-creds &&
          rm ~/argocd-token
          ```

      </TabItem>

      <TabItem value="gerrit">

      The Gerrit operator creates the read-only account `argocd` and keeps its HTTP password in the Secret `gerrit-argocd-password`. The `url` of the credential is the `spec.url` of the Gerrit GitServer with a final slash.

      ```bash
      GERRIT_URL=$(kubectl get gitserver gerrit -n krci -o jsonpath='{.spec.url}')
      kubectl get secret gerrit-argocd-password -n krci -o jsonpath='{.data.password}' | base64 -d |
        kubectl create secret generic argocd-bootstrap-repo -n argocd \
          --from-literal=type=git \
          --from-literal=url="${GERRIT_URL}/" \
          --from-literal=username=argocd \
          --from-file=password=/dev/stdin
      kubectl label secret argocd-bootstrap-repo -n argocd argocd.argoproj.io/secret-type=repo-creds
      ```

      </TabItem>

      <TabItem value="github">

      Argo CD connects to GitHub with a GitHub App. To create the credential by hand, see [GitHub App Credential](https://argo-cd.readthedocs.io/en/stable/user-guide/private-repositories/#github-app-credential) in the Argo CD documentation. With the add-ons repository and External Secrets Operator, see [GitHub App Credentials](https://github.com/epam/edp-cluster-add-ons/blob/main/argo-cd/README.md#github-app-credentials-https).

      </TabItem>

      <TabItem value="bitbucket">

      See [Argo CD Credential for Bitbucket](#argo-cd-credential-for-bitbucket).

      </TabItem>
    </Tabs>

3. For a Git server with a private CA, add its CA certificate to Argo CD. The key is the host name, with no scheme and no port. Skip this step for a public CA.

    <Tabs
      defaultValue="addons"
      values={[
        {label: 'Add-ons chart', value: 'addons'},
        {label: 'ConfigMap', value: 'configmap'}
      ]}>

      <TabItem value="addons">

      Add the certificate to `argo-cd/values.yaml`, then run `helm upgrade argocd argo-cd/ -n argocd`:

      ```yaml title="argo-cd/values.yaml"
      argo-cd:
        configs:
          tls:
            certificates:
              gitlab.example.com: |
                -----BEGIN CERTIFICATE-----
                <CA certificate>
                -----END CERTIFICATE-----
      ```

      </TabItem>

      <TabItem value="configmap">

      Run `kubectl edit configmap argocd-tls-certs-cm -n argocd` and add the key to `data`:

      ```yaml
      data:
        gitlab.example.com: |
          -----BEGIN CERTIFICATE-----
          <CA certificate>
          -----END CERTIFICATE-----
      ```

      </TabItem>
    </Tabs>

4. Create an Argo CD Project (Tenant), for example, with the `krci` name:

    ```yaml title="AppProject"
    apiVersion: argoproj.io/v1alpha1
    kind: AppProject
    metadata:
      name: krci
      namespace: argocd
      # Finalizer that ensures that project is not deleted until it is not referenced by any application
      finalizers:
        - resources-finalizer.argocd.argoproj.io
    spec:
      destinations:
        # by default krci work with 'krci-*' namespace
        - namespace: 'krci-*'
        # allow to deploy to specific server (local in our case)
          name: in-cluster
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
      # enable access only for specific git servers. Add one entry for each
      sourceRepos:
        - https://gitlab.example.com/<group>/**
      # enable capability to deploy objects from namespaces
      sourceNamespaces:
        - krci
    ```

    In `sourceRepos`, `*` does not match `/` and `**` does. GitLab subgroups need `**`. If the port is not 443, the entry has the port.

    With the add-ons chart, set the entries in `appProjects.krci.sourceRepos`. `helm upgrade` does not change an existing AppProject. Patch it:

    ```bash
    kubectl patch appproject krci -n argocd --type=json \
      -p='[{"op":"add","path":"/spec/sourceRepos/-","value":"https://<host>/<group>/**"}]'
    ```

5. Check that your repository credential and **AppProject** are in the Argo CD UI.

6. Generate Argo CD project token for deploy integration:

    <Tabs
      defaultValue="yaml"
      values={[
        {label: 'YAML', value: 'yaml'},
        {label: 'UI', value: 'ui'}
      ]}>

      <TabItem value="yaml">

        ```bash
        URL=<ARGO CD URL>
        TOKEN=$(argocd proj role create-token krci developer -i argocd-ci -t)


        cat <<EOF | kubectl apply -f -
        apiVersion: v1
        kind: Secret
        metadata:
          name: argocd-ci
          namespace: krci
          labels:
            app.edp.epam.com/integration-secret: "true"
            app.edp.epam.com/secret-type: "argocd"
        type: Opaque
        stringData:
          token: $TOKEN
          url: $URL
        EOF
        ```

      </TabItem>

      <TabItem value="ui">
        Generate Argo CD project token via UI, follow the steps below:

        1. Open your Argo CD endpoint.

        2. In the Argo CD main menu, select **Settings**:

          ![Argo CD settings](../../assets/operator-guide/cd/argo-cd-open-settings.png "Argo CD settings")

        3. On the **Settings** page, select **Projects**:

          ![Argo CD projects](../../assets/operator-guide/cd/argo-cd-open-projects.png "Argo CD projects")

        4. On the **Projects** page, select the previously created Argo CD project:

          ![Select krci project](../../assets/operator-guide/cd/argo-cd-project-krci.png "Select krci project")

        5. On the project details page, select the **Roles** tab:

          ![Roles tab](../../assets/operator-guide/cd/argo-cd-project-roles-tab.png "Roles tab")

        6. On the **Roles** tab, select the **developer** role:

          ![Developer role](../../assets/operator-guide/cd/argo-cd-project-select-role.png "Developer role")

        7. On the appeared window, scroll down to the **JWT Tokens** section, specify the required fields and click **Create**:

          - **Token ID**: Token name.
          - **Expires in**: Defines the period for which the token is considered valid. Must be in the "[0-9]+[s,m,h,d]" format. For example, "12h", "7d".

          ![Create JWT token](../../assets/operator-guide/cd/argo-cd-project-create-token.png "Create JWT token")

        8. Confirm the token creation:

          ![Confirm token creation](../../assets/operator-guide/cd/argo-cd-create-token-confirmation.png "Confirm token creation")

        9. Copy the data of the newly created token:

          ![Copy token data](../../assets/operator-guide/cd/argo-cd-project-copy-token.png "Copy token data")

        10. Navigate to **KubeRocketCI portal** -> **Configuration** -> **Deployment** -> **Argo CD** and click **+ Add integration**:

          ![Argo CD configuration page](../../assets/operator-guide/cd/argo-cd-integration-portal.png "Argo CD configuration page")

        11. In the integration window, specify the required fields and click **Save**:

          - **Quick Link URL**: Enter the URL of your Argo CD instance (e.g., https://argocd.example.com). A quick link will be added to the Overview section for quick access to Argo CD from the KubeRocketCI portal.
          - **URL**:  Enter the URL of your Argo CD instance (e.g., https://argocd.example.com).
          - **Token**: Paste the JWT token data copied earlier.

          ![Specify required fields](../../assets/operator-guide/cd/argo-cd-project-integration-portal.png "Specify required fields")

        12. Verify that the integration status is green:

          ![Verify integration status](../../assets/operator-guide/cd/argo-cd-project-token-added.png "Verify integration status")

      </TabItem>
    </Tabs>

Once Argo CD is successfully integrated, KubeRocketCI user can utilize Argo CD to deploy [CD pipelines](../../user-guide/add-cd-pipeline.md).

## Argo CD Credential for Bitbucket

Argo CD reads a Bitbucket Cloud repository over HTTPS with a repository credential template for the workspace. Use a separate API token for Argo CD. The token of the GitServer Secret also works. A token with the `read:repository:bitbucket` scope only is not tested. If this is your first repository credential, use the Secret name `argocd-bootstrap-repo` in place of `argocd-bitbucket`.

1. Run the first command, paste the token and press **Enter**:

    ```bash
    read -rs BITBUCKET_TOKEN
    ```

2. Create the credential:

    ```bash
    printf %s "$BITBUCKET_TOKEN" |
      kubectl create secret generic argocd-bitbucket -n argocd \
        --from-literal=type=git \
        --from-literal=url="https://bitbucket.org/<workspace>/" \
        --from-literal=username=x-bitbucket-api-token-auth \
        --from-file=password=/dev/stdin
    kubectl label secret argocd-bitbucket -n argocd argocd.argoproj.io/secret-type=repo-creds
    unset BITBUCKET_TOKEN
    ```

3. Add the entry `https://bitbucket.org/<workspace>/*` to `sourceRepos` of the AppProject.

## Check Argo CD Integration (Optional)

This section provides the information on how to test the integration with Argo CD and is not mandatory to be followed.

1. Add an Argo CD application:

    <details>
      <summary><b>View: argocd-values.yaml</b></summary>

        ```yaml
        apiVersion: argoproj.io/v1alpha1
        kind: Application
        metadata:
          name: demo
        spec:
          project: krci
          destination:
            namespace: krci-demo
            server: https://kubernetes.default.svc
          source:
            helm:
              parameters:
                - name: image.tag
                  value: master-0.1.0-1
                - name: image.repository
                  value: image-repo
            path: deploy-templates
            # github/gitlab example https://github.com/<github_account_name>/<repository_name>.git
            # gerrit example https://gerrit.example.com/<repository_name>.git
            # The AppProject must permit this URL in sourceRepos
            repoURL: https://gitlab.example.com/<group>/demo.git
            targetRevision: master
          syncPolicy:
            syncOptions:
              - CreateNamespace=true
            automated:
              selfHeal: true
              prune: true
        ```

    </details>

2. Check that your new Application is added to the Argo CD UI under the `krci` Project scope.

## Deploy Argo CD Application to Remote Cluster (Optional)

KubeRocketCI also supports deploying Argo CD applications to a remote cluster. To deploy applications to remote clusters, follow the steps below:

1. Create `ServiceAccount` `ClusterRoleBinding` and `Secret` for that `ServiceAccount`.

2. Receive the bearer token:

    ```bash
    BEAR_TOKEN=$(kubectl get secret <serviceaccount-secret-name> -o jsonpath='{.data.token}' | base64 --decode)
    ```

3. Create ArgoCD secret for remote cluster in the ArgoCD namespace (Argo CD only discovers cluster secrets in its own control-plane namespace):

    ```yaml title="manifest"
    apiVersion: v1
    kind: Secret
    metadata:
      name: krci-remote-cluster
      namespace: argocd
      labels:
        argocd.argoproj.io/secret-type: cluster
    type: Opaque
    stringData:
      # Remote cluster name. Must exactly match the cluster name used in the
      # Environment (Stage) and in the 'available_clusters' parameter of the
      # krci-config ConfigMap: the generated Argo CD Applications reference
      # the destination cluster by this name.
      name: "krci-remote-cluster"
      # Cluster endpoint URL
      server: "https://xxxxxxxxxxxxxxxxxxxx.sk1.eu-central-1.eks.amazonaws.com"
      # Remote cluster config
      config: |
        {
          "bearerToken": "<BEAR_TOKEN>",
          "tlsClientConfig": {
            "insecure": false,
            "caData": "<certificate-authority-data>"
          }
        }
    ```

4. Update an Argo CD Project (KubeRocketCI Tenant), with the `krci` name. Without this step, deployments to the remote cluster fail with `InvalidSpecError: application destination server 'krci-remote-cluster' and namespace 'krci-...' do not match any of the allowed destinations`:

    ```yaml title="AppProject"
    apiVersion: argoproj.io/v1alpha1
    kind: AppProject
    metadata:
      name: krci
    spec:
      destinations:
          # Add block that allow deploy in remote cluster
          # by default, krci works with 'krci-*' namespaces
        - namespace: 'krci-*'
          # allow to deploy to specific server (remote in our case)
          name: krci-remote-cluster
    ```

5. Add a remote cluster in the KubeRocketCI portal. Please refer to the [Add Cluster](../../user-guide/add-cluster.md) page for details.

:::note
  When a cluster is added through the KubeRocketCI portal with the Bearer credentials type, the cd-pipeline-operator generates an equivalent Argo CD cluster secret in the platform namespace after the connectivity check succeeds. Its name is the cluster Secret name with the `-argocd-cluster` suffix appended: a cluster added as `dev2` is stored as Secret `dev2-cluster` and produces `dev2-cluster-argocd-cluster`. You can copy that secret into the ArgoCD namespace instead of composing the manifest above manually.
:::

## Keycloak Integration (Optional)

:::note
  To proceed with the steps below, you need the [edp-keycloak-operator](https://github.com/epam/edp-keycloak-operator) to be deployed.
:::

To provide Argo CD with the Keycloak SSO authorization mechanism, follow the guidelines below:

1. Create secret `keycloak-client-argocd-secret`.

    ```bash
    kubectl create secret generic keycloak-client-argocd-secret \
    --from-literal=clientSecret=$(openssl rand -base64 32) \
    --namespace=argocd
    ```

2. Update the `argocd-cm` ConfigMap:

    <Tabs
      defaultValue="kubectl"
      values={[
        {label: 'kubectl', value: 'kubectl'},
        {label: 'manifest', value: 'manifest'}
      ]}>

      <TabItem value="kubectl">
        ```bash
        kubectl patch configmap argocd-cm -n argocd --patch "$(cat <<EOF
        data:
          oidc.config: |
            name: Keycloak
            issuer: https://<keycloakEndpoint>/auth/realms/edp
            clientID: argocd-tenant
            clientSecret: $keycloak-client-argocd-secret:clientSecret
            requestedScopes:
              - openid
              - profile
              - email
              - groups
        EOF
        )"
        ```
      </TabItem>

      <TabItem value="manifest">

        ```yaml
        data:
          oidc.config:
            url: "https://argocd.<.Values.global.dnsWildCard>"
            application.instanceLabelKey: argocd.argoproj.io/instance-edp
            oidc.config: |
              name: Keycloak
              issuer: https://<.Values.global.keycloakEndpoint>/auth/realms/edp
              clientID: argocd-tenant
              clientSecret: $keycloak-client-argocd-secret:clientSecret
              requestedScopes:
                - openid
                - profile
                - email
                - groups
        ```

      </TabItem>
    </Tabs>

3. Create a Keycloak Group:

    ```yaml
    apiVersion: v1.edp.epam.com/v1
    kind: KeycloakRealmGroup
    metadata:
      name: argocd-krci-users
    spec:
      name: ArgoCD-krci-users
      realm: main
    ```

4. Create a Keycloak Client:

    ```yaml
    apiVersion: v1.edp.epam.com/v1
    kind: KeycloakClient
    metadata:
      name: argocd
      namespace: argocd
    spec:
      advancedProtocolMappers: true
      attributes:
        post.logout.redirect.uris: +
      clientId: argocd-tenant
      defaultClientScopes:
        - groups
      realmRef:
        kind: ClusterKeycloakRealm
        name: main
      secret: keycloak-client-argocd-secret
      webUrl: "https://argocd.<.Values.global.dnsWildCard>"
    ```

5. In Keycloak, add users to the `ArgoCD-krci-users` Keycloak Group.

6. Update spec in project:

    ```yaml title="AppProject"
    spec:
      description: CD pipelines for krci
      roles:
        - name: developer
          description: Users for krci tenant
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
          groups:
            # Keycloak Group name
            - ArgoCD-krci-users
    ```

7. Then restart the deployment:

    ```bash
    kubectl -n argocd rollout restart deployment argo-argocd-server
    ```

## Related Articles

* [Install Argo CD](../install-argocd.md)
