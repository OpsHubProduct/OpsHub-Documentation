---
if: >-
  visitor.claims.unsigned.product !== "OM4ADO" && visitor.claims.unsigned.product !== "OAM"
---

# Prerequisites

## User Privileges

* Configure a dedicated Bamboo user account with a name such as **OpsHub Sync** to represent activities performed by <code class="expression">space.vars.OIM</code>. This user shouldn't perform any other action from Bamboo's user interface. This user is referred to as the **Integration User** throughout the documentation.
* **Minimum required permissions**:
  * **Read** permission for the Deployment Projects and Environments that need to be synchronized.
* Users can authenticate using a **Personal Access Token (PAT)** (recommended) or **Basic Authentication**.
  * Refer to the [Appendix](#appendix) for details on generating a PAT or enabling basic authentication.

## API Rate Limiting

* In Bamboo Data Center, REST API rate limiting can be configured under **Bamboo Administration > Security > Rate Limiting**.
* To avoid synchronization delays or API throttling during high-frequency polling, it is recommended to add the dedicated integration user to the **Rate Limiting Exemptions** allowlist or increase the request threshold.
  * Refer to [How to Configure Rate Limiting Exemptions in Bamboo](#how-to-configure-rate-limiting-exemptions-in-bamboo) for step-by-step instructions.

# System Configuration

Before you continue to the integration, you must first configure Bamboo in <code class="expression">space.vars.OIM</code>. Click [System Configuration](../integrate/system-configuration.md) to learn the step-by-step process to configure a system.

Refer to the screenshot given below for reference:

<p align="center">
  <img src="../assets/Bamboo_System_Configuration.png" width="1200" alt="Bamboo System Configuration"/>
</p>

| Field Name | When field is visible on the System form | Description |
| --- | --- | --- |
| **System Name** | Always | Provide a unique name for the Bamboo system instance. |
| **Instance URL** | Always | Provide the base URL of the Bamboo instance. For example: `http://{hostname}:{port}`. |
| **Authentication Type** | Always | Select the authentication method: <br> • **Personal Access Token** (Recommended): Authenticates via Bearer token. <br> • **Basic Authentication**: Authenticates via username and password. |
| **Username** | Always | Provide the username of the dedicated user configured to communicate with the Bamboo instance. |
| **Password** | When Authentication Type is **Basic Authentication** | Provide the password for the specified user to access the Bamboo instance. |
| **Personal Access Token** | When Authentication Type is **Personal Access Token** | Provide the Personal Access Token (PAT) generated in Bamboo for the specified user. Refer to [How to Generate a Personal Access Token in Bamboo](#how-to-generate-a-personal-access-token-in-bamboo). |

If the system is deployed on HTTPS and a self-signed certificate is used, then you will have to import the SSL Certificate to be able to access the system from <code class="expression">space.vars.OIM</code>. Click [Import SSL Certificates](../getting-started/ssl-certificate-configuration.md) to learn how to import SSL certificate.

# Mapping Configuration

Map the fields between Bamboo and the target system to ensure that the data between both systems synchronizes correctly. Click [Mapping Configuration](../integrate/mapping-configuration.md) to learn the step-by-step process to configure mapping between the systems.

<p align="center">
  <img src="../assets/Bamboo_Mapping_Configuration.png" width="1200" alt="Bamboo Mapping Configuration"/>
</p>

In Bamboo, **Deployment Projects** represent parent projects, and **Environments** represent child projects. For example, in the screenshot below, **Test Deployment Project** is the parent Deployment Project, and **Dev Environment**, **QA Environment**, and **Prod Environment** are its child projects (Environments). While configuring mapping, you can select the project scope at either the parent project level (Deployment Project) or the child project level (Environment).

<p align="center">
  <img src="../assets/Bamboo_Project_Hierarchy.png" width="1200" alt="Bamboo Deployment Project and Environment Hierarchy"/>
</p>

# Integration Configuration

Set a time to synchronize data between Bamboo and the target system. Also, define parameters and conditions, if any, for integration.

Click [Integration Configuration](../integrate/integration-configuration.md) to learn the step-by-step process to configure an integration between two systems.

<p align="center">
  <img src="../assets/Bamboo_Integration_Configuration.png" width="1200" alt="Bamboo Integration Configuration"/>
</p>

## Child Project Synchronization

In Bamboo, **Deployment Projects** act as parent projects and **Environments** act as child projects. When selecting projects in an integration, the synchronization behaves as follows:

| Project Selection | Synchronization Behavior |
| --- | --- |
| **Environment (Child Project)** | Synchronizes deployment results for the selected environment only. |
| **Deployment Project (Parent Project)** | Synchronizes deployment results from all child environments under the selected deployment project. |

> **Note**: Selecting a parent Deployment Project automatically includes all of its environments in the synchronization.

## Criteria Configuration

Criteria-based synchronization is **not supported** for Bamboo Deployment Results as the Bamboo REST API does not provide query or search endpoints with filtering capabilities.

# Known Behaviors and Limitations

* The Bamboo connector supports **Read-only** synchronization for **Deployment Result**. Creating, updating, or deleting deployment results via the API is not supported.
* Looking up or mapping users by email address is **not supported** because Bamboo's search API does not index user email addresses. Users can only be mapped using their **Username** or **Display Name**.
* Although Bamboo's UI displays Jira issues associated with a deployment release, this information is not exposed via the REST API for a deployment result and cannot be synchronized.

# Appendix

## How to Generate a Personal Access Token in Bamboo

Personal Access Token (PAT) authentication using a Bearer token is the recommended authentication method.

<p align="center">
  <img src="../assets/Bamboo_PAT_Generation.png" width="1200" alt="Bamboo Personal Access Token Generation"/>
</p>

1. Log in to your Bamboo Data Center instance.
2. Click your profile avatar in the top-right corner and select **Profile** or **Personal Access Tokens**.
3. Under the **Personal Access Tokens** tab, click **Create token**.
4. Provide a descriptive **Token name** (e.g., `OpsHub Integration Token`).
5. Under **Permissions**, ensure **Read permissions** is selected so the token is allowed to read data from Bamboo (or select **Same as user** to inherit the integration user's permissions).
6. Under **Expiry**, select an appropriate expiration policy (e.g., **Do not expire**).
7. Click **Create**.
8. Copy the generated token immediately and store it securely. Use this token in the **Personal Access Token** field in <code class="expression">space.vars.OIM</code>.

## How to Enable Basic Authentication for API Calls in Bamboo

> **Note**: Atlassian marks Basic authentication over REST API as insecure and recommends using Personal Access Tokens instead. Basic authentication must be explicitly enabled by a Bamboo administrator.

<p align="center">
  <img src="../assets/Bamboo_Admin_Authentication.png" width="1200" alt="Bamboo Administration Authentication Methods"/>
</p>

1. Log in to Bamboo with administrator privileges.
2. Navigate to **Bamboo Administration > Security > Authentication methods**.
3. Locate the **Authentication on API calls** section.
4. Toggle the option **Allow basic authentication on API calls** to enabled.
5. Save the configuration.

## How to Configure Rate Limiting Exemptions in Bamboo

In Bamboo Data Center, REST API rate limiting can be configured under **Bamboo Administration > Security > Rate Limiting**.

<p align="center">
  <img src="../assets/Bamboo_Admin_Rate_Limiting.png" width="1200" alt="Bamboo Rate Limiting Settings"/>
</p>

1. Log in to Bamboo as an administrator.
2. Navigate to **Bamboo Administration > Security > Rate limiting**.
3. Click on the **Exemptions** tab below the settings form.
4. Search for the dedicated <code class="expression">space.vars.OIM</code> integration user account and add it to the exemptions list.
5. Click **Save** to apply the configuration.
