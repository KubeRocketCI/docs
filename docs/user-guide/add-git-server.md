---
title: "Add Git Server"
description: "Connect KubeRocketCI to GitHub, GitLab or Bitbucket: create the access token and the Git Server secret, then add the Git Server over HTTPS."
sidebar_label: "Add Git Server"
---
<!-- markdownlint-disable MD025 -->

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# Add Git Server

<head>
  <link rel="canonical" href="https://docs.kuberocketci.io/docs/user-guide/add-git-server" />
</head>

This guide provides a step-by-step procedure for integrating KubeRocketCI with Version Control Systems (VCS) such as GitHub, GitLab, or Bitbucket. This is the mandatory step to enable KubeRocketCI to interact with code repositories, allowing users to automate workflows, manage components, and streamline the CI/CD process.

<div style={{ display: 'flex', justifyContent: 'center' }}>
<iframe width="560" height="315" src="https://www.youtube-nocookie.com/embed/pzheGwBLZvU" title="Install KubeRocketCI via Civo" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen="allowfullscreen"></iframe>
</div>

## Integration Procedure

To integrate KubeRocketCI with appropriate VCS, follow the steps below:

1. Generate access token for [GitLab](https://docs.gitlab.com/ee/user/profile/personal_access_tokens.html) or [GitHub](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/creating-a-personal-access-token) account with read/write access to the API.
For [Bitbucket](https://support.atlassian.com/bitbucket-cloud/docs/create-an-api-token/), generate an API token with the required permissions.

    <Tabs
      defaultValue="github"
      values={[
        {label: 'GitHub', value: 'github'},
        {label: 'GitLab', value: 'gitlab'},
        {label: 'Bitbucket', value: 'bitbucket'}
      ]}>

      <TabItem value="github">
      To create access token in GitHub, follow the steps below:

      * Log in to GitHub.
      * Click the profile account and navigate to **Settings** -> **Developer Settings**.
      * Select *Personal access tokens (classic)* and generate a new token with the following scopes:

        - `repo` - full control of private repositories, including cloning, commit statuses, and posting pipeline result comments on pull requests.
        - `admin:repo_hook` - to create and manage repository webhooks.
        - `admin:org_hook` - to create and manage organization webhooks.
        - `user` - to read user account and email information (Pull Request author details).

        ![Repo permissions](../assets/operator-guide/github-scopes-1.png "Repo permissions")

      :::note
        The access above is required for the codebase operator to setup hooks. The `repo` scope also lets KubeRocketCI post pipeline result comments on pull requests, so no additional scope is needed for that feature.
      :::

      ![Admin:repo permission](../assets/operator-guide/github-scopes-2.png "Admin:repo permission")
      ![Admin:org permission](../assets/operator-guide/github-scopes-4.png "Admin:org permission")
      ![User permission](../assets/operator-guide/github-scopes-3.png "User permission")

      :::warning
        Make sure to save a new personal access token because it won't be displayed later.
      :::
      </TabItem>

      <TabItem value="gitlab">

      **Prepare GitLab**

      Choose the token class:

      |Token class|Repository access|Create a new project|Import a project|
      |:-|:-|:-|:-|
      |Personal access token|Projects of the user|Yes|Yes|
      |Group access token|Projects of the group|Yes, in the group|Yes|
      |Project access token|One project|No|Yes, that project only|

      Each token needs the following:

      * The `api` scope. The `write_repository` scope adds nothing to it.
      * The **Maintainer** role or higher on each project. With the Developer role, webhooks and protected branches fail.
      * Permission in the protected branch and protected tag rules. KubeRocketCI pushes with the identity of the token.

      :::note
        The `api` scope grants full API access, which also lets KubeRocketCI post pipeline result comments as merge request notes. No additional scope is needed for that feature.
      :::

      :::note
        The token classes are tested on self-managed GitLab CE 19.5.8. They are not tested on gitlab.com, on GitLab EE, or with a group access token on a subgroup.
      :::

      To create a personal access token:

      * Log in to GitLab.
      * In the top-right corner, click the avatar and select **Settings**.
      * On the **User Settings** menu, select **Access Tokens**.
      * Choose a name and an optional expiry date for the token.
      * In the **Scopes** block, select the **api** scope for the token.

        ![Personal access tokens](../assets/operator-guide/scopes.png "Personal access tokens")

      * Click the **Create personal access token** button.

      :::note
        Make sure to save the access token as there will not be any ability to access it once again.
      :::

      To create a group or project access token:

      * Log in to GitLab and navigate to the group or the project.
      * On the **Settings** menu, select **Access Tokens**.
      * Choose a name and an optional expiry date for the token.
      * Choose a role: *Owner* or *Maintainer*.
      * In the **Scopes** block, select the *api* scope for the token.

        ![Project access tokens](../assets/operator-guide/scopes-project.png "Project access tokens")

      * Click the button that creates the token.

      **Create the Git Server Secret**

      The Secret of a Git Server has the label `app.edp.epam.com/secret-type: repository` and the following keys:

      |Key|Value for GitLab|
      |:-|:-|
      |token|The access token, with no newline at its end|
      |username|`oauth2`|
      |secretString|A random string. It is the webhook secret.|

      If `externalSecrets.enabled` is set in `edp-install`, the chart creates `ci-gitlab`. Do not create it with `kubectl`. Set `gitlab-config.token` and `gitlab-config.secretString` in the store secret that `externalSecrets.manageGitProviderSecretsName` names.

      Otherwise, create the Secret with `kubectl` when you add the Git Server with Helm or YAML. Run the first command, paste the token and press **Enter**. Then run the other commands:

      ```bash
      read -rs GITLAB_TOKEN
      ```

      ```bash
      kubectl create secret generic ci-gitlab --namespace krci \
        --from-file=token=<(printf %s "$GITLAB_TOKEN") \
        --from-literal=username=oauth2 \
        --from-literal=secretString="$(openssl rand -hex 32)"
      kubectl label secret ci-gitlab --namespace krci app.edp.epam.com/secret-type=repository
      unset GITLAB_TOKEN
      ```

      Add `gitlab` to the `global.gitProviders` value of the platform. Without it, the Git Server starts no pipelines.

      Then add the Git Server with the `gitServers` value of the [platform installation](../operator-guide/install-kuberocketci.md), or apply a `GitServer` resource. `url` is `https://<host>`, or `https://<host>:<port>` for a port other than 443:

      ```yaml title="gitserver.yaml"
      apiVersion: v2.edp.epam.com/v1
      kind: GitServer
      metadata:
        name: gitlab
        namespace: krci
      spec:
        gitProvider: gitlab
        url: https://gitlab.example.com
        secretRef:
          name: ci-gitlab
      ```

      If you added the Git Server with Helm or YAML, skip step 2.

      If the status of the Git Server shows an error, see [Git Server Status Errors](../operator-guide/troubleshooting/git-server-errors.md).
      </TabItem>

      <TabItem value="bitbucket">
      To create an API token in Bitbucket, follow the steps below:

      * Log in to Bitbucket.
      * In the top navigation bar, click the **Settings** icon located in the upper-right corner.
      * Navigate to **Personal settings** and select **Atlassian account settings**.
      * Select the **Security** tab on the top navigation bar.
      * In the **API tokens** section, click the **Create and manage API tokens** button.
      * In the opened **API tokens** page, click the **Create API token with scopes** button.

        ![Create API token](../assets/operator-guide/git-servers/bitbucket-create-api-token.png "Create API token")

      * In the **Name and expiry** section, provide a name for the token and set the desired expiration period.

        ![Name and expiry](../assets/operator-guide/git-servers/bitbucket-name-and-expiry.png "Name and expiry")

      * In the **Select app** section, choose the "Bitbucket" option as API token app.

        ![Select app](../assets/operator-guide/git-servers/bitbucket-select-app.png "Select app")

      * In the **Select scopes** section, select the required scopes for the token. The following scopes are required for KubeRocketCI integration:

        - `admin:repository:bitbucket` - to manage repositories.
        - `read:repository:bitbucket` - to read repository data.
        - `write:repository:bitbucket` - to write repository data, including commit build statuses.
        - `read:pullrequest:bitbucket` - to read pull request information.
        - `write:pullrequest:bitbucket` - to post pipeline result comments on pull requests.
        - `read:webhook:bitbucket` - to read webhook configurations.
        - `write:webhook:bitbucket` - to create and manage webhooks.
        - `delete:webhook:bitbucket` - to delete the webhook when you delete a codebase.
        - `read:workspace:bitbucket` - to check the connection and to list workspaces.
        - `read:pipeline:bitbucket` - to list the Bitbucket pipelines of a repository.

        ![Select scopes](../assets/operator-guide/git-servers/bitbucket-select-scopes.png "Select scopes")

      * In the **Create token** section, verify the provided information and click the **Create token** button.

        ![Create token](../assets/operator-guide/git-servers/bitbucket-create-token.png "Create token")

      * Copy the generated token and store it securely, as it will not be displayed again.

        ![Copy token](../assets/operator-guide/git-servers/bitbucket-copy-token.png "Copy token")

      KubeRocketCI supports Atlassian API tokens for Bitbucket Cloud.

      **Create the Git Server Secret**

      The Secret of a Git Server has the label `app.edp.epam.com/secret-type: repository` and the following keys:

      |Key|Value for Bitbucket|
      |:-|:-|
      |token|The API token as Bitbucket shows it, with no newline at its end. Do not encode it.|
      |username|`x-bitbucket-api-token-auth`|
      |secretString|A random string. It is the webhook secret.|

      If `externalSecrets.enabled` is set in `edp-install`, the chart creates `ci-bitbucket`. Do not create it with `kubectl`. Set `bitbucket-config.token` and `bitbucket-config.secretString` in the store secret that `externalSecrets.manageGitProviderSecretsName` names.

      Otherwise, create the Secret with `kubectl` when you add the Git Server with Helm or YAML. Run the first command, paste the token and press **Enter**. Then run the other commands:

      ```bash
      read -rs BITBUCKET_TOKEN
      ```

      ```bash
      kubectl create secret generic ci-bitbucket --namespace krci \
        --from-file=token=<(printf %s "$BITBUCKET_TOKEN") \
        --from-literal=username=x-bitbucket-api-token-auth \
        --from-literal=secretString="$(openssl rand -hex 32)"
      kubectl label secret ci-bitbucket --namespace krci app.edp.epam.com/secret-type=repository
      unset BITBUCKET_TOKEN
      ```

      Add `bitbucket` to the `global.gitProviders` value of the platform. Then add the Git Server with the `gitServers` value of the [platform installation](../operator-guide/install-kuberocketci.md), or apply a `GitServer` resource. For Bitbucket, `url` is `https://bitbucket.org`:

      ```yaml title="gitserver.yaml"
      apiVersion: v2.edp.epam.com/v1
      kind: GitServer
      metadata:
        name: bitbucket
        namespace: krci
      spec:
        gitProvider: bitbucket
        url: https://bitbucket.org
        secretRef:
          name: ci-bitbucket
      ```

      Bitbucket sends webhooks to public addresses only.

      To deploy from Bitbucket repositories, also add the [Argo CD credential for Bitbucket](../operator-guide/cd/argocd-integration.md#argo-cd-credential-for-bitbucket).

      If you added the Git Server with Helm or YAML, skip the step that enables the integration.

      If the status of the Git Server shows an error, see [Git Server Status Errors](../operator-guide/troubleshooting/git-server-errors.md).

      </TabItem>
    </Tabs>

2. Enable integration in KubeRocketCI:

    :::warning
    For **Bitbucket**, the token is the API token as Bitbucket shows it. Do not encode it.
    :::

    To enable integration with the selected VCS, it is necessary to add a new Git Server in KubeRocketCI portal.

    Navigate to the **Configuration** section and select the **Git Servers** under **Version Control System**. Click the **Add Git Server** button and fill in the following fields in the opened dialog:

    * **Git provider** – select the Git hosting service: GitHub, GitLab, or Bitbucket. KubeRocketCI supports one Git Server per provider, so a provider that already has a Git Server is disabled in the list. GitHub is preselected when it is free; otherwise, the first free provider is preselected.
    * **Host** – the hostname of your Git server, without a scheme (e.g., `github.com`, `gitlab.com`, `bitbucket.org`, or your self-hosted GitLab/GitHub/Bitbucket hostname).
    * **User** – the username or account name used to access the Git server (e.g., your GitHub username or GitLab user name).
    * **SSH port** – the port used for SSH connections to the Git server. Default is usually `22`; change only if your server uses a different SSH port.
    * **HTTPS port** – the port used for HTTPS connections. Default is usually `443`; change only if your server uses a different HTTPS port.
    * **Override WebHook URL** – (optional) a custom URL where the Git server will send webhook events. Leave empty to use the default KubeRocketCI webhook endpoint. See [Advanced Configuration: Using a Custom Webhook URL](#advanced-configuration-using-a-custom-webhook-url) for details.
    * **Skip Webhook SSL Verification** – (optional) enable this to skip TLS/SSL verification for webhook requests (e.g., for self-signed certificates in development). Not recommended for production.
    * **Disable Tekton Resources** – (optional) enable this to prevent KubeRocketCI from creating Tekton pipeline resources (e.g., Pipelines, Tasks) for this Git server. Use when you manage Tekton resources externally.
    * **Private SSH Key** – the content of the private SSH key (the one that corresponds to the public key you added to GitHub/GitLab/Bitbucket). Paste the full key including the `-----BEGIN OPENSSH PRIVATE KEY-----` and `-----END OPENSSH PRIVATE KEY-----` lines.
    * **Token** – the token you generated in step 1.

    :::info
    Bitbucket Cloud: set **Host** to `bitbucket.org`.
    :::

    Click **Save** to create the Git Server. As a result, you will be able to create codebases using an integrated Version Control System.

    :::note
    The portal has no **Name** field. It names the Git Server after its provider (`github`, `gitlab`, `bitbucket`, or `gerrit`) and stores the credentials in a Secret named `ci-<provider>`, for example `ci-github`. For Gerrit, the Secret is `gerrit-ciuser-sshkey`. The Tekton triggers and pipelines look up the credentials by these names.

    For example, adding a GitHub Git Server creates the following objects:

    ```text
    Secret    ci-github   data: id_rsa, token, username   label: app.edp.epam.com/secret-type=repository
    GitServer github      spec.gitProvider: github, spec.nameSshKeySecret: ci-github
    ```

    When all providers already have a Git Server, the **Add Git Server** button is disabled, and its tooltip reads *Every Git provider already has a Git Server.*
    :::

    :::warning
    If the `ci-<provider>` or `gerrit-ciuser-sshkey` Secret already exists, for example, it is managed by External Secrets, the portal fails to create the Git Server with a `409 Conflict` error and leaves no Git Server behind. Delete the Secret (or the External Secret that manages it) and retry, or edit the existing Git Server instead.
    :::

## Bitbucket Default Branch Management

When onboarding components via KubeRocketCI with Bitbucket as the Git Server, Bitbucket automatically creates a `master` branch as the default, regardless of the branch specified during component creation (e.g., `main`). This may result in inconsistencies with the expected default branch.

To change the default branch from `master` to desired branch in Bitbucket, follow these steps:

* Log in to Bitbucket.
* Navigate to the repository where the default branch needs to be changed.
* In the left sidebar menu, select **Repository Settings**.


* Proceed to the **Advanced** section. Locate the **Main branch** field and select your desired branch to set it as the default.


* Click **Save changes** to apply your modifications.

## Advanced Configuration: Using a Custom Webhook URL

Custom Webhook URL configuration is effectively utilized in Kubernetes clusters facing specific restrictions on traffic routing or requiring customized webhook event handling. Beyond the conventional Ingress, alternative traffic routing solutions such as Service Mesh (e.g., Istio), NodePort services, or external Load Balancers can be employed to manage traffic into the cluster, offering flexibility in addressing diverse networking policies and security requirements.

User is responsible for the following action:

* **Ingress Traffic Routing:** The configuration and management of Ingress for custom webhook URL. This entails ensuring that the custom URL is configured to accept incoming traffic and webhook events from your VCS (e.g., GitHub, GitLab). It's essential that your networking setup, including firewalls and DNS, allows your git hosting service to reach the specified URL endpoint.

* **Tekton EventListener Setup:** The creation and configuration of the Tekton EventListener, which processes webhook events directed to the custom URL. This setup involves defining the EventListener to capture and handle events from your VCS, triggering the necessary CI/CD pipelines within KubeRocketCI based on these events.

For more information on setting up a Ingress and Tekton EventListener for custom webhook URL, refer to the [Helm Chart](https://github.com/epam/edp-tekton/tree/release/0.12/charts/pipelines-library/templates/resources/gitservers).

## Related Articles

* [Add Application](add-application.md)
* [Manage Git Servers](git-server-overview.md)
