---
title: "Git Server Status Errors"
description: "Find the cause and correction of KubeRocketCI Git Server status errors: refused token, unknown CA, missing secret or key, and missing secretRef."
sidebar_label: "Git Server Status Errors"
---
<!-- markdownlint-disable MD025 -->

# Git Server Status Errors

<head>
  <link rel="canonical" href="https://docs.kuberocketci.io/docs/operator-guide/troubleshooting/git-server-errors" />
</head>

The codebase-operator checks each Git Server with an authenticated call to the Git server. A failed check sets the status of the `GitServer` resource to `failed`, with `connected: false` and an error text.

## Read the Error

```bash
kubectl -n krci get gitservers.v2.edp.epam.com <git-server-name> \
  -o jsonpath='{.status.error}'
```

The operator checks a failed Git Server again after 30 seconds. A change of the Git Server or of its secret starts a check at once.

## Address and Secret Errors

The operator does not call the Git server while the address or the secret reference is wrong. A Git Server from release 3.17 has neither `spec.url` nor `spec.secretRef`, and its status shows both errors.

|Error Text|Cause|Correction|
|:-|:-|:-|
|`GitServer <name> has no url: set spec.url, for example https://git.example.com or https://git.example.com:8443`|`spec.url` is not set.|[Set the address and the secret](#set-the-address-and-the-secret).|
|`GitServer <name>: spec.url must be https://bitbucket.org for Bitbucket`|A Bitbucket Git Server has no `spec.url` or another value.|Set `spec.url` to `https://bitbucket.org`.|
|`GitServer <name> has no secretRef: set spec.secretRef.name`|`spec.secretRef` is not set.|[Set the address and the secret](#set-the-address-and-the-secret).|
|`failed to get GitServer secret <secret>: ...`|The operator cannot read the secret. Most often the secret does not exist in the namespace of the Git Server.|Create the secret, or correct `spec.secretRef.name`.|
|`GitServer secret <secret> has no value for required keys: <keys>`|The secret does not have a key, or the value of a key is empty.|Add each key that the text names. See [Secret Keys](#secret-keys).|

### Set the Address and the Secret

Before you run the command, add the [secret keys](#secret-keys) to the secret.

```bash
kubectl -n krci patch gitserver <git-server-name> --type merge \
  -p '{"spec":{"url":"https://<host>","secretRef":{"name":"<secret>"}}}'
```

If the Git Server has neither field, set both in one command: the API server refuses a change that sets only one of them. The value of `spec.url` is `https://<host>` or `https://<host>:<port>`, with the host in lower case. Do not write port 443, a path, or a final slash. If a Helm chart manages the Git Server, change the chart values in place of the resource.

### Secret Keys

|Key|Value|
|:-|:-|
|`token`|Access token of the Git provider. For GitHub, an installation token of the GitHub App. It expires after one hour, so renew it automatically, for example with External Secrets Operator. For Bitbucket, the raw API token. For Gerrit, the HTTP credential of the Gerrit user.|
|`username`|User name for Git over HTTPS. For GitLab, `oauth2`. For GitHub, `x-access-token`. For Bitbucket, `x-bitbucket-api-token-auth`. For Gerrit, the name of the Gerrit user.|
|`secretString`|Webhook secret.|

## Connection Errors

The table has the common texts. In these texts, `<provider>` is `GitHub`, `GitLab`, `Bitbucket`, or `Gerrit`, and `<host>` is the host of the API.

|Error Text|Cause|Correction|
|:-|:-|:-|
|`<provider> host <host> refused the credential: HTTP status 401 Unauthorized` (or `403 Forbidden`)|The token is wrong, expired, or revoked, or it does not have the necessary rights. A personal access token does not work for GitHub.|Put a valid token into the secret. For GitLab, the token needs the scope `api`. For Gerrit, check `username` too.|
|`<provider> host <host> rate limit reached: HTTP status <status>`|The Git server limits the requests. GitHub can answer a rate limit with status 403.|Wait. Do not change the token.|
|`failed to connect to <provider> host <host>: x509: certificate signed by unknown authority: set caCerts.enabled and caCerts.secret in the values of the codebase-operator chart`|A private CA signs the certificate of the Git server, and the operator does not have this CA.|[Add the private CA](../advanced-installation/custom-certificates.md#private-ca-of-a-git-server).|
|`failed to connect to <provider> host <host>: x509: certificate is not valid for <name>`|The certificate does not name the host of `spec.url`.|Use a host name of the certificate in `spec.url`, or replace the certificate.|
|`failed to connect to <provider> host <host>: x509: certificate has expired or is not yet valid`|The certificate of the Git server is out of its validity period.|Replace the certificate. Check the clock of the cluster nodes.|
|`failed to connect to <provider> host <host>: no such host`|The host name does not resolve in the cluster.|Correct `spec.url` or the DNS record.|
|`failed to connect to <provider> host <host>: timeout` (or `connection refused`)|The operator cannot reach the Git server.|Check the port, the network policies, and the firewall.|
|`failed to connect to <provider> host <host>: the token has a character that an HTTP header does not permit, for example a line break`|The value of `token` has a line break.|Write the token into the secret with no line break at its end.|
|`<provider> host <host> gave an unexpected answer: HTTP status <status>` or `gave an answer that is not from the API`|The address leads to a server or a page that is not the API of the Git provider, for example a login page. A status from 500 to 599 means a fault of the Git server or of a proxy.|Correct `spec.url` and check `spec.gitProvider`. For a status from 500 to 599, do not change them.|
|`failed to connect to <provider> host <host>: the HTTP proxy did not accept the connection`|The HTTP proxy of the operator refuses the connection, or the operator cannot reach the proxy.|Check the proxy settings of the operator and the rules of the proxy.|

## Related Articles

* [Add Git Server](../../user-guide/add-git-server.md)
* [Custom Certificates](../advanced-installation/custom-certificates.md)
