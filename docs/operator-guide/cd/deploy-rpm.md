---
title: "Deploy RPM Packages"
description: "Deploy RPM packages to Linux hosts with KubeRocketCI and Ansible: create a custom deploy pipeline with a GitOps repository over HTTPS, or use AWX."
sidebar_label: "Deploy RPM Packages"
---
<!-- markdownlint-disable MD025 -->

# Deploy RPM Packages

<head>
  <link rel="canonical" href="https://docs.kuberocketci.io/docs/operator-guide/cd/deploy-rpm" />
</head>

KubeRocketCI can use two types of deployment packages: Helm chart and RPM packages. While the Helm chart is the default deployment package in KubeRocketCI, using RPM packages is beneficial for specific Linux distributions, such as Oracle, Fedora, openSUSE, and others where these packages are supported and widespread. To learn more about RPM packages, refer to the official [documentation](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/7/html/rpm_packaging_guide/getting-started-with-rpm-packaging#introduction-to-rpm-packaging_getting-started-with-rpm-packaging).

In KubeRocketCI, RPM support allows to collect applications, store them as Nexus artifacts, and deploy them using the [Ansible](https://docs.ansible.com/ansible/latest/index.html) tool. KubeRocketCI supports two approaches to deploy RPM packages:

 - **Custom pipeline approach**: You create a deploy pipeline that runs Ansible with the playbooks of a GitOps repository.
 - **AWX approach**: This approach involves deploying applications using the [AWX](https://ansible.readthedocs.io/projects/awx/en/latest/) tool.

### Features of Each Approach

#### Custom Pipeline

- **Full GitOps Configuration**: Roles, inventories, hosts, and tasks are in the GitOps repository. The SSH key for the hosts is in a Kubernetes Secret.
- **No Additional Tools**: Runs Ansible in a Tekton Task, without AWX.
- **Scalable**: Easily scales to accommodate an increasing number of tasks.
- **Customizable Task Execution**: Offers flexible configuration of task execution sequences.
- **No UI**: Operates entirely without a graphical user interface, relying on code-based configurations.

#### AWX Operator

- **User-Friendly Interface**: Features a convenient UI for managing configurations and tasks.
- **Partial Code-Based Configurations**: Retrieves some configurations (such as Ansible tasks) directly from the repository.
- **UI-Based Configuration**: All configurations are performed within the graphical user interface.

## Custom Pipeline Approach

The platform has no built-in pipeline for this approach. Create a [custom deploy pipeline](./customize-deploy-pipeline.md) from the example on this page. The pipeline clones the GitOps repository over HTTPS and runs Ansible, which connects to the hosts over SSH.

### Integration Flow

```mermaid
graph LR;
    A(Create GitOps repository) --> B(Create secret for Ansible hosts) --> C(Create deploy pipeline) --> D(Create application) --> E(Select deploy pipeline)
```

1. **Create GitOps repository**: The repository stores the Ansible inventory and the playbooks.
2. **Create secret for Ansible hosts**: Ansible uses this SSH key to connect to the hosts where the application is installed.
3. **Create deploy pipeline**: Apply the Task, the Pipeline, and the TriggerTemplate.
4. **Create application**: [Add application](../../user-guide/add-application.md) to KubeRocketCI as an RPM package.
5. **Select deploy pipeline**: Select the deploy pipeline when you create or edit an environment.

### Create the Custom Pipeline

:::note
The example is not tested with real hosts. Test it in a development environment first.
:::

1. Create a Git repository with the [GitOps repository structure](#gitops-repository-structure).

2. Find the Secret with the Git credentials. If the GitOps repository is on a [Git Server](../../user-guide/add-git-server.md) of the platform, use the Secret of this Git Server, for example `ci-gitlab`. For another Git server, create a Secret with the keys `username` and `token`. The token needs read access to the repository.

3. Create the Secret with the SSH key for the hosts. Ansible checks the SSH host keys, so add a `known_hosts` file with the keys of the hosts:

    ```bash
    kubectl create secret generic cd-ansible-ssh-key --namespace krci \
      --from-file=id_rsa=<path-to-private-key> \
      --from-file=known_hosts=<path-to-known-hosts>
    ```

4. Save the example as `deploy-rpm.yaml` and change these values:

    - `GITOPS_REPO_URL` and `GITOPS_REPO_REVISION` of the Pipeline: the `https://` URL and the branch of the GitOps repository.
    - `secretName` of the `git-creds` workspace in the TriggerTemplate: the Secret of step 2.

    The Task reads the Nexus credentials from the `ci-nexus` Secret.

    <details>
    <summary><b>View: deploy-rpm.yaml</b></summary>

    ```yaml title="deploy-rpm.yaml"
    apiVersion: tekton.dev/v1
    kind: Task
    metadata:
      name: deploy-rpm
    spec:
      description: Installs RPM packages on the hosts of an Environment with Ansible.
      params:
        - name: APPLICATIONS_PAYLOAD
          type: string
        - name: DEPLOYMENT_FLOW
          type: string
        - name: ENVIRONMENT
          type: string
      workspaces:
        - name: source
          description: The clone of the GitOps repository.
      results:
        - name: APPLICATIONS_PAYLOAD
          description: The deployed applications.
      volumes:
        - name: ansible-ssh-key
          secret:
            secretName: cd-ansible-ssh-key
      steps:
        - name: deploy
          image: docker.io/epamedp/tekton-ansible:0.1.1
          volumeMounts:
            - name: ansible-ssh-key
              mountPath: /etc/ansible-ssh-key
              readOnly: true
          envFrom:
            - configMapRef:
                name: $(params.DEPLOYMENT_FLOW)-$(params.ENVIRONMENT)
          env:
            - name: APPLICATIONS_PAYLOAD
              value: $(params.APPLICATIONS_PAYLOAD)
            - name: DEPLOYMENT_FLOW
              value: $(params.DEPLOYMENT_FLOW)
            - name: ENVIRONMENT
              value: $(params.ENVIRONMENT)
            - name: REPO_DIR
              value: $(workspaces.source.path)
            - name: RESULT_FILE
              value: $(results.APPLICATIONS_PAYLOAD.path)
            # The playbooks can read the Nexus credentials from these variables.
            - name: NEXUS_USERNAME
              valueFrom:
                secretKeyRef:
                  name: ci-nexus
                  key: username
            - name: NEXUS_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: ci-nexus
                  key: password
          script: |
            #!/usr/bin/env python
            import json
            import os
            import shutil
            import subprocess
            from glob import glob

            KEY_DIR = "/etc/ansible-ssh-key"
            SSH_DIR = os.path.expanduser("~/.ssh")
            # A Tekton result has a size limit of about 4 KB.
            RESULT_LIMIT = 3500

            repo = os.environ["REPO_DIR"]
            flow = os.environ["DEPLOYMENT_FLOW"]
            environment = os.environ["ENVIRONMENT"]
            payload = json.loads(os.environ["APPLICATIONS_PAYLOAD"])
            group = f"{flow}_{environment}"


            def run(*command):
                print("+", *command, flush=True)
                subprocess.run(command, check=True, cwd=repo)


            def run_playbook(path):
                run("ansible-playbook", "-i", "inventory.ini", path,
                    "-e", f"target={group} src_path={repo}")


            os.makedirs(SSH_DIR, mode=0o700, exist_ok=True)
            for key, name in (("id_rsa", "id_rsa_ansible"), ("known_hosts", "known_hosts")):
                source = os.path.join(KEY_DIR, key)
                if os.path.exists(source):
                    target = os.path.join(SSH_DIR, name)
                    shutil.copyfile(source, target)
                    os.chmod(target, 0o600)
            os.environ["ANSIBLE_PRIVATE_KEY_FILE"] = os.path.join(SSH_DIR, "id_rsa_ansible")

            run_playbook("pre-deploy.yml")

            for application, details in payload.items():
                package = f"{application}-{details['imageTag']}"
                run("ansible", "-i", "inventory.ini", group, "--become", "-m", "yum",
                    "-a", f"name={package} state=present allow_downgrade=true")

                if details.get("customValues"):
                    for path in sorted(glob(os.path.join(repo, flow, environment, application, "*.yml"))):
                        run_playbook(path)

            result = json.dumps(payload)
            with open(os.environ["RESULT_FILE"], "w") as result_file:
                result_file.write(result if len(result) <= RESULT_LIMIT else "{}")
    ---
    apiVersion: tekton.dev/v1
    kind: Pipeline
    metadata:
      name: deploy-rpm
      labels:
        app.edp.epam.com/pipelinetype: deploy
        app.edp.epam.com/triggertemplate: deploy-rpm
    spec:
      params:
        - name: CDPIPELINE
          type: string
        - name: CDSTAGE
          type: string
        - name: APPLICATIONS_PAYLOAD
          type: string
        - name: GITOPS_REPO_URL
          type: string
          default: https://gitlab.example.com/my-group/ansible-gitops.git
        - name: GITOPS_REPO_REVISION
          type: string
          default: main
      workspaces:
        - name: shared-workspace
        - name: git-creds
      results:
        - name: APPLICATIONS_PAYLOAD
          value: $(tasks.deploy-app.results.APPLICATIONS_PAYLOAD)
      tasks:
        - name: fetch-gitops-repository
          taskRef:
            kind: Task
            name: git-clone
          params:
            - name: url
              value: $(params.GITOPS_REPO_URL)
            - name: revision
              value: $(params.GITOPS_REPO_REVISION)
          workspaces:
            - name: output
              workspace: shared-workspace
              subPath: source
            - name: ssh-directory
              workspace: git-creds

        - name: deploy-app
          taskRef:
            kind: Task
            name: deploy-rpm
          runAfter:
            - fetch-gitops-repository
          params:
            - name: APPLICATIONS_PAYLOAD
              value: $(params.APPLICATIONS_PAYLOAD)
            - name: DEPLOYMENT_FLOW
              value: $(params.CDPIPELINE)
            - name: ENVIRONMENT
              value: $(params.CDSTAGE)
          workspaces:
            - name: source
              workspace: shared-workspace
              subPath: source

        - name: promote-images
          taskRef:
            kind: Task
            name: promote-images
          runAfter:
            - deploy-app
          params:
            - name: APPLICATIONS_PAYLOAD
              value: $(params.APPLICATIONS_PAYLOAD)
            - name: DEPLOYMENT_FLOW
              value: $(params.CDPIPELINE)
            - name: ENVIRONMENT
              value: $(params.CDSTAGE)
    ---
    apiVersion: triggers.tekton.dev/v1beta1
    kind: TriggerTemplate
    metadata:
      name: deploy-rpm
      labels:
        app.edp.epam.com/pipelinetype: deploy
    spec:
      params:
        - name: APPLICATIONS_PAYLOAD
        - name: CDPIPELINE
        - name: CDSTAGE
      resourcetemplates:
        - apiVersion: tekton.dev/v1
          kind: PipelineRun
          metadata:
            generateName: deploy-$(tt.params.CDPIPELINE)-$(tt.params.CDSTAGE)-
            labels:
              app.edp.epam.com/cdpipeline: $(tt.params.CDPIPELINE)
              app.edp.epam.com/cdstage: $(tt.params.CDPIPELINE)-$(tt.params.CDSTAGE)
              app.edp.epam.com/pipelinetype: deploy
          spec:
            taskRunTemplate:
              serviceAccountName: tekton-cd
            pipelineRef:
              name: deploy-rpm
            params:
              - name: APPLICATIONS_PAYLOAD
                value: $(tt.params.APPLICATIONS_PAYLOAD)
              - name: CDPIPELINE
                value: $(tt.params.CDPIPELINE)
              - name: CDSTAGE
                value: $(tt.params.CDSTAGE)
            workspaces:
              - name: shared-workspace
                volumeClaimTemplate:
                  spec:
                    accessModes:
                      - ReadWriteOnce
                    resources:
                      requests:
                        storage: 1Gi
              - name: git-creds
                secret:
                  secretName: ci-gitlab
    ```

    </details>

5. Apply the file in the platform namespace:

    ```bash
    kubectl apply -n krci -f deploy-rpm.yaml
    ```

6. When [creating codebases](../../user-guide/add-application.md), in the **Deployment option** field, select the **rpm-package** option:

    ![Create RPM application](../../assets/operator-guide/rpm/rpm.png "Create RPM application")

7. When [creating](../../user-guide/manage-environments.md#add-a-new-environment) or [editing](../../user-guide/manage-environments.md#edit-environment) environments, in the **Deploy pipeline template** field, select **deploy-rpm**.

For each deploy, the pipeline does these steps:

1. It runs the `pre-deploy.yml` playbook.
2. For each application, it installs the package `<application>-<version>` with `yum` on the hosts of the environment.
3. If **Values override** is enabled for the application, it runs the playbooks of the application in the order of their numbers.

### GitOps Repository Structure

Below is a structure of a GitOps repository designed for deploying RPM packages:

    <details>
    <summary><b>View: repository structure</b></summary>
    ```bash
    nexus.repo
    inventory.ini
    pre-deploy.yml
    ├── web
    │   ├── dev
    │   │   ├── nano
    │   │   │   ├── 01_playbook.yml
    │   │   │   └── 02_playbook.yml
    │   │   └── atop
    │   │       ├── 01_playbook.yml
    │   │       └── 02_playbook.yml
    │   ├── qa
    │   │   ├── nano
    │   │   │   ├── 01_playbook.yml
    │   │   │   └── 02_playbook.yml
    │   │   └── atop
    │   │       ├── 01_playbook.yml
    │   │       └── 02_playbook.yml
    │   └── prod
    │       ├── nano
    │       │   ├── 01_playbook.yml
    │       │   └── 02_playbook.yml
    │       └── atop
    │           ├── 01_playbook.yml
    │           └── 02_playbook.yml
    └── db
        ├── dev
        │   ├── nano
        │   │   ├── 01_playbook.yml
        │   │   └── 02_playbook.yml
        │   └── atop
        │       ├── 01_playbook.yml
        │       ├── 02_playbook.yml
        │       └── 03_playbook.yml
        ├── qa
        │   ├── nano
        │   │   ├── 01_playbook.yml
        │   │   ├── 02_playbook.yml
        │   └── atop
        │       ├── 01_playbook.yml
        │       ├── 02_playbook.yml
        │       └── 03_playbook.yml
        └── prod
            ├── mysql
            │   ├── 01_playbook.yml
            │   └── 02_playbook.yml
            └── cc
                ├── 01_playbook.yml
                ├── 02_playbook.yml
                └── 03_playbook.yml
    ```
    </details>

The main configuration files description:

- **nexus.repo**: Contains the configuration for connecting to Nexus, to pull artifacts to the instance.
- **inventory.ini**: Contains groups with instances, the remote user, and additional settings for connecting to the instances. The pipeline uses the group `<deployment-flow-name>_<environment-name>`, for example `web_qa`.
- **pre-deploy.yml**: Contains general playbooks that contain a set of tasks that must be done before starting work, such as copying and connecting Nexus config, installing additional packages depending on the group.

The pipeline runs each playbook with the variables `target` (the inventory group) and `src_path` (the directory of the repository). Use `hosts: "{{ target }}"` in the playbooks.

The rest of the files are examples of deployment configurations. The pipeline finds the playbooks of an application by this path:

```bash
<deployment-flow-name>/<environment-name>/<package-name>/01_<file>.yml
```

For example, the **web/qa/nano/01_copy-file.yml** file related to:

  - Application: **nano**
  - Deployment Flow: **web**
  - Environment: **qa**

The file name must begin with its serial number (e.g., 01, 02, 03, ...), followed by an underscore.

## AWX Approach

The second approach to manage RPM packages is AWX-based. It features user interface and considered more simple.

### AWX Integration Flow

The AWX approach involves the following steps:

```mermaid
graph LR;
    A(Onboard Ansible Git repository) --> B(Install AWX) --> C(Configure AWX)--> D(Create application) --> E(Select deploy pipeline)
```

Here is a breakdown of the scheme above:

1. **Onboard Ansible Git repository**: Create an Ansible Git repository that contains playbooks that will be used in deploy pipelines.
2. **Install AWX**: Set Up AWX application. We recommend using [cluster add-ons](../add-ons-overview.md) to install it.
3. **Configure AWX**: Once AWX tool is installed, open its UI to create AWX Project, Inventory, Templates, etc.
4. **Create application**: [Add application](../../user-guide/add-application.md) to KubeRocketCI as an RPM package.
5. **Select deploy pipeline**: Choose a specific deploy pipeline when creating/editing an environment to deploy RPM packages.

### AWX Integration

AWX Integration implies creating a Git repository, installing AWX and configuring it via UI.

### AWX Integration Prerequisites

Ensure that External Secrets Operator is [installed](../secrets-management/install-external-secrets-operator.md) and [configured](../secrets-management/external-secrets-operator-integration.md) properly.

### AWX Integration Procedure

To set up RPM integration using AWX tool, follow the steps below. Completing these steps enables the addition, building, and deployment of RPM applications:

1. Onboard Ansible Git repository where will store Ansible configuration files. Below is a structure of an Ansible Git repository designed for deploying RPM packages:

    <details>
    <summary><b>View: repository structure</b></summary>
      ```bash
      package-install.yaml
        └── roles
            ├── pre-deploy
            │   ├── tasks
            │   │   └── role.yaml
            │   ├── files
            │   │   └── nexus.repo
            ├── package-install
            │   └── tasks
            │       └── role.yaml
            └── test-app-dev-web
                └── tasks
                    └── role.yaml
      ```
    </details>

    Here is a breakdown of the scheme above:

    - **package-install.yaml**: This is the main file that refers to playbooks located in the **roles** directory.
    - **roles**: This directory contains all the Ansible roles that will be executed in deploy pipeline.
    - **pre-deploy**: This is the first role the **package-install.yaml** file refers to. It connects to Nexus storage to interact with the application. Need to specify the required parameters in the **\<repo-name\>/roles/pre-deploy/files/nexus.repo** file.
    - **package-install**: This role contains the playbooks that install all the dependencies to AWS EC2 instances.
    - **test-app-dev-web**: This role contains the application playbooks, named according to the **\<codebase-name\>-\<deployment-flow-name\>-\<environment-name\>** convention. It will be executed only if the **Values override** parameter is set to **true** in the Deployment Flow during the component deployment process.

2. Install AWX via [cluster add-ons](https://github.com/epam/edp-cluster-add-ons):

    a. Create private repository based on the [cluster add-ons](https://github.com/epam/edp-cluster-add-ons) fork.

    b. In the AWX Operator **[values.yaml](https://github.com/epam/edp-cluster-add-ons/blob/main/clusters/core/addons/awx-operator/values.yaml)** file, specify hostname, secretName. OIDC mechanism is optional.

    c. In the Argo CD application **[values.yaml](https://github.com/epam/edp-cluster-add-ons/blob/main/clusters/core/apps/values.yaml)** file, enable the AWX operator:

    ```bash
    awx-operator:
      createNamespace: true
      enable: true
    ```

    d. Synchronize state in Argo CD. Refer to the [README.md](https://github.com/epam/edp-cluster-add-ons/blob/main/README.md) file for more details.

3. Configure AWX via UI:

    a. Once AWX operator is deployed, navigate to its UI using the hostname specified earlier:

      ![AWX main menu](../../assets/operator-guide/rpm/awx-main-menu.png "AWX main menu")

    b. (Optional) Configure OIDC. Navigate to **Settings** -> **Generic OIDC settings** and specify the required fields:

    - **OIDC Key**: Enter **awx**
    - **OIDC Secret**: This is the client secret data
    - **URL**: Specify the Keycloak realm URL.

      ![Generic OIDC settings](../../assets/operator-guide/rpm/awx-oidc-settings.png "Generic OIDC settings")

    c. Navigate to **Resources** -> **Credentials** and create two credentials:

      **For Git repository**: These credentials of the **Source Control** type must contain the SSH key with access to the Ansible Git repo:

      ![Git credentials](../../assets/operator-guide/rpm/awx-git-credentials.png "Git credentials")

      **For AWS instances**: These credentials with access to the **Hosts** must contain the SSH key:

      ![AWS EC2 credentials](../../assets/operator-guide/rpm/awx-ec2-credentials.png "AWS EC2 credentials")

    d. Navigate to **Resources** -> **Project** and create a new project. The `Source Control URL` specifies the repository containing the [Ansible project](#awx-integration-flow).

      ![Create AWX project](../../assets/operator-guide/rpm/awx-create-project.png "Create AWX project")

    e. Navigate to **Resources** -> **Inventories** and create an inventory using the **Add inventory** option:

      ![AWX inventory](../../assets/operator-guide/rpm/awx-inventory.png "AWX inventory")

    f. Navigate to **Resources** -> **Hosts** and add hosts' IP addresses:

      ![AWX hosts](../../assets/operator-guide/rpm/awx-hosts.png "AWX hosts")

    g. Navigate to **Resources** -> **Templates**. Create job template called **package-install** as follows:

    :::note
      Don't forget to select the **Prompt on launch** checkbox for **inventory**, **limit**, and **variables** fields.
    :::

      ![AWX template](../../assets/operator-guide/rpm/awx-template.png "AWX template")

4. Create the `ci-awx` Secret. The deploy pipeline uses it to connect to AWX:

    ```bash
    kubectl create secret generic ci-awx --namespace krci \
      --from-literal=url=https://<awx-host> \
      --from-literal=username=<awx-user> \
      --from-file=password=<path-to-password-file>
    ```

5. Create application with the **rpm-package** deployment option. Refer to the [Add Application](../../user-guide/add-application.md) page for more details:

  ![Create RPM application](../../assets/operator-guide/rpm/rpm.png "Create RPM application")

6. When [creating environments](../../user-guide/manage-environments.md#add-a-new-environment), in the **Deploy pipeline template** field, select **deploy-ansible-awx**:

  ![Create Ansible environment](../../assets/operator-guide/rpm/ansible-deploy-ansible-awx.png "Create Ansible environment")

7. (Optional) When deploying application, enable the **Values override** option to apply configuration from the Ansible Git repository to be executed specifically for this component:

  ![Values override option](../../assets/operator-guide/rpm/ansible-values-override.png "Values override option")

## Related Articles

* [Customize Deploy Pipeline](../../operator-guide/cd/customize-deploy-pipeline.md)
* [Add Deployment Flow](../../user-guide/add-cd-pipeline.md)
* [Manage Deployment Flows](../../user-guide/manage-environments.md)
* [Add Application](../../user-guide/add-application.md)
