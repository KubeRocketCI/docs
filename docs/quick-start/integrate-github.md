---

title: "Integrate GitHub"
description: "Connect GitHub to KubeRocketCI with a GitHub App: create and install the App, store its private key, and renew its token with External Secrets Operator."
sidebar_label: "Integrate GitHub"

---
<!-- markdownlint-disable MD025 -->

# Integrate GitHub

<head>
  <link rel="canonical" href="https://docs.kuberocketci.io/docs/quick-start/integrate-github" />
</head>

To initiate work in the KubeRocketCI, integration with a Version Control System (VCS) is essential. This integration facilitates the use of create, clone, and import strategies for handling source code.
This tutorial focuses on the create strategy, wherein an application is directly created in the integrated VCS solution for subsequent work. Here, you will find instructions on how to integrate KubeRocketCI with GitHub.

KubeRocketCI connects to GitHub with a GitHub App. External Secrets Operator gets a token of the App and renews it. No secret store is necessary.

Before you start, make sure that you have:

- KubeRocketCI 3.18 or later, installed as described in [Install KubeRocketCI](./platform-installation.md), and [External Secrets Operator](./platform-installation.md#install-external-secrets-operator).
- A GitHub organization that you own. A GitHub App cannot create repositories in a personal account. If you do not have an organization, [create one](https://docs.github.com/en/organizations/collaborating-with-groups-in-organizations/creating-a-new-organization-from-scratch).

Use the name of this organization for `<github_account>` and where the next pages ask for the GitHub account name.

:::note
If integration with a different Version Control System (VCS) is required, refer to the [Add Git Server](../user-guide/add-git-server.md) section for details on configuring alternative VCS providers.
:::

## Create the GitHub App

1. In GitHub, open the settings of the organization, navigate to **Developer settings** -> **GitHub Apps**, and click **New GitHub App**.

2. Define the following values:

    - GitHub App name: a name that is unique on GitHub, for example, `<github_account>-krci`
    - Homepage URL: `https://github.com/<github_account>`
    - Webhook: clear **Active**. The platform adds a webhook to each repository, and a webhook of the App can start each pipeline twice.

3. In **Repository permissions**, select the following access. Do not select organization or account permissions:

    | Permission | Access | Used to |
    |:-|:-|:-|
    | Administration | Read and write | Create repositories and set the default branch |
    | Commit statuses | Read and write | Show the pipeline result on a commit |
    | Contents | Read and write | Clone repositories, push code and tags |
    | Issues | Read and write | Write the pipeline report to a pull request |
    | Pull requests | Read and write | Read pull requests and write the pipeline report |
    | Webhooks | Read and write | Add a webhook to each repository |
    | Workflows | Read and write | Push application templates that contain GitHub Actions workflows |

    GitHub adds read access to **Metadata**.

4. In **Where can this GitHub App be installed?**, select **Only on this account** and click **Create GitHub App**.

5. On the page of the App, write down the **App ID**. In **Private keys**, click **Generate a private key**. The browser downloads a `.pem` file. Keep it in a safe place: the [Argo CD integration](./integrate-argocd.md) also needs it.

6. In the left menu, click **Install App**, and then click **Install** next to the organization. Select **All repositories** and click **Install**.

7. Write down the installation ID. It is the number at the end of the page address: `https://github.com/organizations/<github_account>/settings/installations/<installation_id>`.

## Connect the Platform to GitHub

1. Create a secret with the private key of the App. `<private_key_file>` is the path to the `.pem` file:

    ```bash
    kubectl create secret generic github-app-key -n krci --from-file=privateKey="<private_key_file>"
    ```

2. Create the `ci-github` secret of the Git Server. `secretString` is the webhook secret, and the command generates it:

    ```bash
    kubectl create secret generic ci-github -n krci \
      --from-literal=username=x-access-token \
      --from-literal=secretString="$(openssl rand -hex 16)"
    kubectl label secret ci-github -n krci app.edp.epam.com/secret-type=repository
    ```

3. Create the `github-app.yaml` file. Replace `<app_id>` and `<installation_id>`, and keep the quotation marks:

    ```yaml title="github-app.yaml"
    # Gets a token of the GitHub App
    apiVersion: generators.external-secrets.io/v1alpha1
    kind: GithubAccessToken
    metadata:
      name: github-app
      namespace: krci
    spec:
      appID: "<app_id>"
      installID: "<installation_id>"
      auth:
        privateKey:
          secretRef:
            name: github-app-key
            key: privateKey
    ---
    # Adds the token to the ci-github secret and renews it. The token expires after one hour
    apiVersion: external-secrets.io/v1
    kind: ExternalSecret
    metadata:
      name: ci-github
      namespace: krci
    spec:
      refreshInterval: 30m
      target:
        name: ci-github
        creationPolicy: Merge
      dataFrom:
        - sourceRef:
            generatorRef:
              apiVersion: generators.external-secrets.io/v1alpha1
              kind: GithubAccessToken
              name: github-app
    ---
    apiVersion: v2.edp.epam.com/v1
    kind: GitServer
    metadata:
      name: github
      namespace: krci
    spec:
      gitProvider: github
      url: https://github.com
      secretRef:
        name: ci-github
    ```

4. Apply the file:

    ```bash
    kubectl apply -f github-app.yaml
    ```

5. Check the connection:

    ```bash
    kubectl get externalsecret ci-github -n krci
    kubectl get gitserver github -n krci
    ```

    The external secret shows `READY` `True`, and the Git Server shows `CONNECTED` `true`. The Git Server can need about 30 seconds.

    If the external secret is not ready, run `kubectl describe externalsecret ci-github -n krci` and check the App ID, the installation ID, and the private key. If only the Git Server does not connect, see [Git Server Status Errors](../operator-guide/troubleshooting/git-server-errors.md).

:::note
If you add a permission to the App later, approve it on the installation page of the organization. Until then, each new token has the old permissions. After the approval, get a new token:

```bash
kubectl annotate externalsecret ci-github -n krci force-sync="$(date +%s)" --overwrite
```

:::

To store container images, integrate the platform with a container registry by navigating to the [Integrate DockerHub](./integrate-container-registry.md) page.
