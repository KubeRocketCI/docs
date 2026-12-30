---

title: "Codebase Creation Issues"
description: "Troubleshooting guidance for resolving issues encountered during codebase creation in KubeRocketCI portal, including insufficient permissions and naming conflicts."
sidebar_label: "Codebase Creation Issues"

---
<!-- markdownlint-disable MD025 -->

# Codebase Creation Issues

<head>
  <link rel="canonical" href="https://docs.kuberocketci.io/docs/operator-guide/troubleshooting/codebase-creation-issues" />
</head>

This troubleshooting page covers issues related to codebases.

## Problem

Application can't be added in the KubeRocketCI portal:

  ![Insufficient permissions error](../../assets/operator-guide/troubleshooting/insufficient_permissions.png "Insufficient permissions error")

## Cause

Multiple factors can contribute to this issue occurring:

| Short error | Description |
|-------------|-------------|
| Need at least read:org scope | This error occurs when the token used for Git Server integration lacks specific rights. To resolve this issue, adjust the token rights or create a new token with the required set of permissions. Refer to [Manage Git Providers](../../user-guide/add-git-server.md) for details. Ensure to set correct Git Server properties as described in [Manage Git Servers](../../user-guide/add-git-server.md). |
| Name already exist | This error indicates that the application name you are trying to add in the KubeRocketCI portal already exists. Check if the application or codebase with the same name has been created previously. If necessary, choose a different name for your application or codebase to avoid naming conflicts. |
| Failed to push changes | This error might occur due to insufficient permissions or issues with the repository access. Ensure the token of the Git Server has the proper rights to push changes to the repository. Additionally, verify that the repository URL and branch specified in the codebase configuration are correct and accessible. |
| Invalid project ID | The "Invalid project ID" error message appears when creating a codebase with an incorrectly set repository relative path. To resolve this issue, ensure that the Git repository relative path is formatted correctly, prefixing the repository name with the respective account or organization name. |

:::note
  Starting with KubeRocketCI 3.15, the **create codebase** wizard checks a duplicate project name or a Git repository path already onboarded by another `Codebase` inline while you are typing, naming the conflicting project so you can resolve it before submitting. The raw Kubernetes 409 error described in the **Name already exist** row above remains as a fallback for conflicts that are not caught inline (for example, a codebase created by another user after the wizard was opened).
:::

## Solution

For instance, to address the `Need at least read:org` scope issue:

1. Adjust token rights or create a new token with the required set of permissions. Please refer to the [Manage Git Providers](../../user-guide/add-git-server.md) for details.

2. Ensure to set correct Git Server properties. The process of adding a Git Server is described in the [Manage Git Servers](../../user-guide/add-git-server.md) page.

3. Retry to create application.

  ![Codebase created](../../assets/operator-guide/troubleshooting/codebase_synced.png "Codebase created")

## Related Articles

* [Manage GitServer](../../user-guide/add-git-server.md)
