---
if: >-
  visitor.claims.unsigned.product !== "OM4ADO" && visitor.claims.unsigned.product !== "OAM"
---

# Prerequisites

## System Prerequisites
* **API Enablement**: 
  - Polarion's REST API must be enabled in the `polarion.properties` file by setting the following property: 
    - `com.siemens.polarion.rest.enabled=true`
  - You can find this file in Polarion installed directory at: 
      - `@POLARION_INSTALLATION_PATH@\polarion\configuration`
  - Refer [Polarion API Reference](https://docs.sw.siemens.com/en-US/doc/230235217/PL20241023686685479.polarion_help_sc.xid2134849/xid2137943) for more details.
* **Library Setup for Polarion Connectivity:**
    
   To connect <code class="expression">space.vars.OIM</code> with Polarion, a required library needs to be added in <code class="expression">space.vars.OIM</code>'s installation folder.
    
    **Why this is needed:**
    
    The Polarion web service client used by <code class="expression">space.vars.OIM</code> depends on Apache Axis. Without this library, the connection will not work.
    
    **Steps:**
    1. Download the required file 
        * Download the **axis-1.3.jar** file from the Apache Axis 1.3 package available on Maven Repository.
        * Download link: [axis-1.3.jar](https://mvnrepository.com/artifact/axis/axis/1.3).
    2. Copy the file to the correct location
        * Place the downloaded file in the following folder:
          `<opshub_installation_directory>\OpsHubServer\bundle_config\POLARION_LIB`

## User Privileges
* Configure a dedicated Polarion user account with a name such as **OpsHub Sync** to represent activities performed by <code class="expression">space. vars.OIM</code>. This user shouldn't perform any other action from Polarion's user interface.
* Following are the user privileges required:
1. The user must have access to the default SVN repository:
   - To grant user access to the default repository, refer [Grant Permission To Access Repository](#grant-permission-to-access-repository).
2. The user must have the role of '**project_admin**' in the project which they are going to configure in <code class="expression">space.vars.OIM</code>.
   - To assign this role, refer [Assign Role To User](#assign-role-to-user).
3. The user must have the following minimal permissions:

| Access Level       | READ Permissions    | WRITE Permissions                                                                                                     |
|--------------------|:--------------------|-----------------------------------------------------------------------------------------------------------------------|
| Projects           | Permission to VIEW  | Permission to VIEW                                                                                                    |
| REST API Endpoints | Permission to GET   | Permission to GET <br> Permission to PATCH  <br> Permission to POST  <br> Permission to DELETE (For attachments only) |   
   - To check if the user has above permissions, refer to section [Check API Permissions Required](#check-api-permissions-required)
 

# System Configuration

Before you continue with the integration, you must first configure the Polarion system in <code class="expression">space.vars.OIM</code>.

Refer to [System Configuration](../integrate/system-configuration.md) for steps on how to configure the system.
Refer to the screenshot below:

<p align="center"><img src="../assets/PolarionSystemConfig.png" width="1000" /></p>

## Polarion System Form Details

| Field Name                   | When is the field visible  | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
|:-----------------------------|----------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **System Name**              | Always                     | Provide a unique name for the Polarion system.                                                                                                                                                                                                                                                                                                                                                                                                                        |
| **Instance URL**             | Always                     | Provide the Server URL of the Polarion instance. <br> Format: `http://[host name]:[port no]` or `http://[your_domain_name]`. <br> Example: `http://10.13.27.200:8080`.                                                                                                                                                                                                                                                                                                |
| **User Name**                | Always                     | Provide the username of the dedicated user for Polarion API communication.                                                                                                                                                                                                                                                                                                                                                                                            |
| **Personal Access Token**    | Always                     | Provide the **Personal Access Token** for the user specified in the "User Name" field. <br> Refer to [Access API Token](#get-api-token) section for details.                                                                                                                                                                                                                                                                                                          |
| **Instance Time Zone**       | Always                     | Provide the time zone of the host machine where Polarion is installed.                                                                                                                                                                                                                                                                                                                                                                                                |
| **Metadata JSON**            | Always                     | Provide link metadata for Polarion workitem type in JSON format. For more details refer to [Link Metadata Configuration](#link-metadata-configuration). <br/> This same field is also used to declare custom fields for the **Plan** entity (refer to [Plan Field Configuration](#plan-field-configuration)) and to override the data type of **Rich Text** custom fields on a **Test Run** (refer to [Test Run Field Configuration](#test-run-field-configuration)). |
| **Base URL for Remote Link** | Always                     | Provide a different instance URL of the Polarion instance. This URL will be used for generating the Remote Link. <br> Note: If "Base URL for Remote Link" is empty, it will use default **Instance URL** to generate remote link if configured on integration.                                                                                                                                                                                                        |

# Mapping Configuration

Map the fields between Polarion and the other system to be integrated to ensure that the data between both systems synchronizes correctly.

Refer to [Mapping Configuration](../integrate/mapping-configuration.md) for steps on configuring field mappings.

<p align="center">
  <img src="../assets/PolarionMappingCreation.png" />
</p>

## Test Step Field Configuration

* To synchronize Test Steps in Polarion, map the "Test Steps" field in <code class="expression">space.vars.OIM</code> as shown in image below.

<p align="center">
  <img src="../assets/PolarionMappingConfigTestStep.png" />
</p>

### Known Behaviors in Test Step Sync

1. **When custom columns are added in Polarion Test Steps**
   - Polarion supports both **standard** and **custom** columns in Test Step fields.
   - To populate a custom column fields during synchronization, use **advanced mapping** in <code class="expression">space.vars.OIM</code>.
   - For example, if your custom column has an internal ID *customColumnId*, you can access it under *additionalFields*.
   - Values stored in *additionalFields* can also be reused in other mappings (e.g., **description, expected result, or other supported fields**), helping you avoid duplicate mapping logic.
   - Example XSLT:
       ```xml
       <testSteps op_type="TestSteps">
            <xsl:for-each xmlns:xsl="http://www.w3.org/1999/XSL/Transform" select="SourceXML/updatedFields/Property/testSteps/com.opshub.eai.TestStep">
                <com.opshub.eai.TestStep>
                    <order>
                        <xsl:value-of select="order"/>
                    </order>
                    <associationId>
                        <xsl:value-of select="associationId"/>
                    </associationId>
                    <id>
                        <xsl:value-of select="id"/>
                    </id>
                    <step>
                        <xsl:value-of select="step"/>
                    </step>
                    <expected>
                        <xsl:value-of select="expected"/>
                    </expected>
                    <description>
                        <xsl:value-of select="additionalFields/customColumnId"/>
                    </description>
                    <additionalFields>
                        <customColumnId>
                            <xsl:value-of select="step"/>
                        </customColumnId>
                    </additionalFields>
                </com.opshub.eai.TestStep>
            </xsl:for-each>
       </testSteps>
       ```
2. **When standard columns are renamed in Polarion Test Steps**
    - If the internal names of standard Test Step columns (e.g., Step, Step Description, Expected Result) are changed:
        1. During synchronization, these standard fields will **remain empty**,  by default, **sync will not populate these fields to/from Polarion**.
        2. The data intended for these fields will instead be stored under **additionalFields**.
    - How to handle this:
        1. Use **advanced mapping** to extract the required values from *additionalFields*.
        2. Map them explicitly back to the desired fields (e.g., Step, Description, Expected Result) as needed.

## Plan Field Configuration

Polarion does not provide any API to list the custom fields configured on a **Plan**. Because of this,
if you want to synchronize a Plan custom field, you must declare it yourself in the **Metadata
JSON** field on the Polarion system form.

### Understanding Metadata JSON Input for Plan Custom Fields

This JSON is to be added in system form. Refer to section [System Form configuration](#Polarion-System-Form-Details)
Add each Plan custom field as an entry under `entities` → `plan` → `fields` → `custom`:

```json
{
  "entities": [
    {
      "internalName": "plan",
      "fields": {
        "custom": [
          {
            "internalName": "customRichText",
            "displayName": "customRichText",
            "dataType": "html",
            "mandatory": false,
            "readOnly": false,
            "systemSpecific": {
              "systemNativeDataType": "richText"
            }
          },
          {
            "internalName": "customLookup",
            "displayName": "customLookup",
            "dataType": "lookup",
            "mandatory": false,
            "readOnly": false,
            "lookUpValues": {
              "windows": "MS Windows",
              "linux": "Linux",
              "osx": "Mac OS X",
              "other": "Other"
            }
          }
        ]
      }
    }
  ]
}
```

| Property | Description                                                                                                                                                                         |
|---|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `internalName` | Internal name (id) of the custom field, exactly as configured in Polarion. Refer to [Get Custom Fields for Plan](#get-custom-fields-for-plan) to find this value.                   |
| `displayName` | Name shown for the field in <code class="expression">space.vars.OIM</code>'s mapping screen.                                                                                        |
| `dataType` | The field's type. Supported values: `text`, `numeric`, `boolean`, `date` , `date_string`, `lookup`, `html`, `wiki`, `user`, `link`, `reference`.                                    |
| `mandatory` | Set to `true` if the field is required in Polarion. Defaults to `false`.                                                                                                            |
| `readOnly` | Set to `true` if the field cannot be written to. Defaults to `false`.                                                                                                               |
| `systemSpecific.systemNativeDataType` | Only needed for rich text fields — set to `richText` so the value is sent to Polarion as HTML.                                                                                      |
| `lookUpValues` | Only needed when `dataType` is `lookup` — a list of `"<internal id>": "<display value>"` pairs, since Polarion does not expose an API to fetch a custom field's option list either. |

### Template Field

The **Template** field of a Plan can only be set when the Plan is created — Polarion does not allow it
to be changed afterwards. While mapping the Template field, set its **Sync When?** option to **Create**
(not the default **Both**). Refer to [Sync When](../integrate/mapping-configuration.md#sync-when) for
steps.

> **Note**: If **Sync When?** is left as **Both**, every update sync for that Plan will fail with a
> Polarion error.

## Test Run Field Configuration

Polarion custom fields configured on a **Test Run** are discovered automatically — you do
not need to declare them in the Metadata JSON.

**Exception — Rich Text fields:** Polarion's API response reports a rich text (HTML) custom field
the same way it reports a plain text custom field, so <code class="expression">space.vars.OIM</code>
cannot tell the two apart on its own. If a Test Run custom field is Rich Text in Polarion, you must
override its data type in the **Metadata JSON** field on the Polarion system form so it is synchronized
as HTML instead of plain text.

### Understanding Metadata JSON Input for Test Run Rich Text Fields
This JSON is to be added in system form. Refer to section [System Form configuration](#Polarion-System-Form-Details)
Add an entry for the field under `entities` → `testRun` → `fields` → `custom`, with `dataType` set to
`html`:

```json
{
  "entities": [
    {
      "internalName": "testRun",
      "fields": {
        "custom": [
          {
            "internalName": "customRichText",
            "dataType": "html",
            "systemSpecific": {
              "systemNativeDataType": "richText"
            }
          }
        ]
      }
    }
  ]
}
```

| Property | Description |
|---|---|
| `internalName` | Internal name (id) of the Rich Text custom field, exactly as configured in Polarion. Refer to [Get Custom Fields for Test Run](#get-custom-fields-for-test-run) to find this value. |
| `dataType` | Set to `html` to override the field's discovered type. |
| `systemSpecific.systemNativeDataType` | Set to `richText` so the value is sent to Polarion as HTML. |

> **Note**: Only fields that are Rich Text in Polarion need to be listed here.

### Template Field

The **Template** field of a Test Run can only be set when the Test Run is created — Polarion does not
allow it to be updated later. While mapping the Template field, set its **Sync When?** option to
**Create** (not the default **Both**). Refer to [Sync When](../integrate/mapping-configuration.md#sync-when)
for steps.

> **Note**: If **Sync When** flag is configured as **Both**, every update sync for that Test Run will fail with a
> Polarion error.

# Integration Configuration

Set a time to synchronize data between Polarion and the other system. Define parameters and conditions, if any, for integration.

Refer to [Integration Configuration](../integrate/integration-configuration.md) for step-by-step instructions.
<p align="center">
  <img src="../assets/PolarionIntegrationConfiguration.png" />
</p>


## Criteria Configuration

If you want to specify conditions for synchronizing an entity between Polarion and the other system to be integrated, you can use the Criteria Configuration feature.

Navigate to [Criteria Configuration](../integrate/integration-configuration.md/#criteria-configuration) to learn in detail about Criteria Configuration.

- To configure criteria in Polarion, integration needs to be created with Polarion as the source system. Set the **Query** as per Polarion's **Lucene query syntax**.
  - Refer to [Polarion API Reference](https://developer.siemens.com/polarion/basic-concepts.html#querying) for more details on query format.
- While adding the criteria, user needs to add the internal names of the fields on which the criteria has to be applied.
  - Refer to [Access Field Internal Name](#access-field-internal-name) section for details.
- Given below are the sample snippets of how the Polarion queries can be used as criteria query in <code class="expression">space.vars.OIM</code>:

### Sample criteria:

| Field name   | Field internal name | Criteria description                                   | Criteria snippet                         |
|--------------|---------------------|--------------------------------------------------------|------------------------------------------|
| Title        | title               | Sync items with title containing "API"                 | (title:\*API\*)                          |
| Status       | status              | Sync items where status equals "Open"                  | (status:open)                            |
| Created Date | created             | Sync items created between 1 June 2025 to 30 June 2025 | (created:[20250601 TO 20250630])         |
| Status       | status              | Sync items where status is not reviewed                | (NOT status:reviewed)                    |
| Severity     | severity            | Sync items where severity is either normal or blocker  | (severity:normal OR severity:blocker)    |


## Target LookUp Configuration

- Provide query in Target Search Query field such that it is possible to search the entity in the Polarion as the target system. In the target search query field, you can provide a placeholder for the source system's field value in the '@'.
- To learn in detail about how to configure Target LookUp, refer to **Search in Target Before Sync** section on [Integration Configuration](../integrate/integration-configuration.md) page.
- Overall, Target LookUp Query is similar to [Criteria configuration](#criteria-configuration), except that the value part contains a field name with '@' instead of static value.
- While adding the query, user needs to add the internal names of the fields on which the query is to be applied.

### Sample target lookup query:

| Field name      | Field internal name | Target Lookup use case                                                                       | Query snippet                     |
|-----------------|---------------------|----------------------------------------------------------------------------------------------|-----------------------------------|
| Target Item ID  | targetItem          | Target Lookup on the item having the source entity's id in custom field called 'targetItem'  | targetLookup:@oh_internal_id@     |

## Sync Remote Entity Link as an External Link

**Want to open the synchronized entity of the other system directly from Polarion, without adding a custom attribute for its URL?** <code class="expression">space.vars.OIM</code> can add its link as an External Link on the Polarion entity. To know more, refer to [Sync Remote Entity Link as an External Link](../integrate/integration-configuration.md#sync-remote-entity-link-as-an-external-link).

For example:

* You have an integration in which requirements are synchronized from Jira (source) to Polarion (target).
* If you do not want to create a custom attribute in Polarion to store the Remote Entity Link (the Jira URL), you can use this feature.
* In this case, select an External Link type in **Remote Entity Link Field Name** in **Override parameters for write operations (Destination)**.
* <code class="expression">space.vars.OIM</code> adds an External Link on each Polarion entity, and you can open the Jira issue directly from this link.

### External Remote Link Configuration for Polarion

Click the **Entity level advance settings** icon > Select **Override parameters for write operations (Source)** if Polarion is the source system, or **Override parameters for write operations (Destination)** if Polarion is the target system. To know how to open the advance settings of an integration, refer to [Advance Settings](../integrate/integration-configuration.md#advance-settings).

Configure the following:

* **Remote Entity Link Field Name**: Along with the attributes, this list contains the following External Link type. Select this option:
  * **Hyperlink (Link)**: <code class="expression">space.vars.OIM</code> adds an External Link on the Polarion entity.
* **Remote URL Identifier (For external links)**: Enter a suitable and unique identifier, such as the name of the other system. If you leave it blank, <code class="expression">space.vars.OIM</code> uses the default identifier **OpsHub Entity Remote Link**.
  * <code class="expression">space.vars.OIM</code> stores this value as the title of the External Link, and uses it to identify the External Link that it added.
  * The URL of the entity in the other system can change, for example, when the entity is moved to another project, its type is changed, or the server URL is changed. As <code class="expression">space.vars.OIM</code> identifies its External Link by this identifier and not by the URL, it updates the existing External Link instead of adding a duplicate one.

In the following example, **Hyperlink (Link)** is selected in **Remote Entity Link Field Name**.

<p align="center">
  <img src="../assets/polarion_remotelink.png" width="400"/>
</p>

After synchronization, the Polarion entity has an External Link with the **Remote URL Identifier** as its title, and the URL of the entity in the other system as its URL.

<p align="center">
  <img src="../assets/polarion_hyperlink.png" width="1000"/>
</p>

# Known Behaviors and Limitations

- History based synchronization is not supported due to API unavailability.
- **Comments**:
  - Replies to comments or edits in Polarion will be synced as separate comments by <code class="expression">space.vars.OIM</code>.
- **Project Groups**:
  - Project Groups are not visible in the Project mapping list due to API limitations; projects are listed individually.
- **Test Steps sync**:
    - If your test steps contain custom columns, or if standard columns have been renamed [like Expected results renamed as Results], then advanced mapping needs to be performed in <code class="expression">space.vars.OIM</code> to sync those values. For more details, refer to this section [Known Behaviors in Test Step Sync](#known-behaviors-in-test-step-sync).
- **Links**
  - For link synchronization it is required to provide link metadata for Polarion entity types in JSON format in OpsHub Integration Manager.
    - Reason: API unavailability.
  - The Suspect and Revision properties of a link will not be explicitly synchronized due to API limitations as these properties are auto-populated by Polarion when links are added.
- **Plan**:
  - Attachments and comments are not supported for Plan, as Polarion does not provide them for this entity.
  - Custom fields on a Plan must be declared using the Metadata JSON field, since Polarion provides no API to fetch them. Refer to [Plan Field Configuration](#plan-field-configuration).
- **Test Run**:
  - Polarion reports a Rich Text custom field the same way it reports a plain text one, so a Rich Text custom field on a Test Run must be declared in the Metadata JSON field, otherwise it will be synchronized as plain text instead of HTML. Refer to [Test Run Field Configuration](#test-run-field-configuration).

# Appendix

## Grant Permission To Access Repository

To make sure the user (Example, ID = automationtest) has access to the SVN repository:
- Update the 'access' file located at `@POLARION_INSTALLATION_PATH@\data\svn`, add the following entries:

   ```ini
   # Append automationtest to existing lists
    [groups]
    user = ..., automationtest
    
    [/]
    automationtest = rw
   
    [repo:/]
    automationtest = rw

    [repo:/.polarion/access]
    automationtest = rw
   ```

## Assign Role To User

To assign user the role of 'project_admin':
1. Log in to your Polarion account as admin.
2. Go to the 'Administration' section by clicking on the settings icon in the top left-hand corner of your screen. Refer to the screenshot below:
    <p align="center">
       <img src="../assets/PolarionAppendix_FieldInternalName1.png" width="936"  alt=""/>
     </p>
    <br>
3. Click 'User Management' -> 'Users' in the left pane. Refer to the screenshot below:
   <br>
    <p align="center">
      <img src="../assets/PolarionAppendix_User1.png" width="936"  alt=""/>
    </p>
   <br>
4. In 'Project Roles', give the user 'project_admin' role. For example, refer to the screenshot below for Role assigned to the user in Project 'Automation_Unit_Project':
   <br>
    <p align="center">
      <img src="../assets/PolarionAppendix_User2.png" width="936"  alt=""/>
    </p>
   <br>


## Check API Permissions Required

To give user the relevant permissions that allows synchronization of entities:
1. Log in to your Polarion account as admin.
2. Go to the 'Administration' section by clicking on the settings icon in the top left-hand corner of your screen. Refer to the screenshot below:
    <p align="center">
       <img src="../assets/PolarionAppendix_FieldInternalName1.png" width="936"  alt=""/>
     </p>
    <br>
3. Now, go to 'User Management' -> 'Permissions Management' -> 'By Role'. Here, make sure the following permissions are checked.
   <br>
    <p align="center">
      <img src="../assets/PolarionAppendix_User3.png" width="936"  alt=""/>
    </p>
   <br>


## Get API Token

To get the API token for a user:
1. Log in to your Polarion account.
2. Go to the 'My Account' section by clicking on the settings icon in the top left-hand corner of your screen. Refer to the screenshot below:
   <p align="center">
      <img src="../assets/PolarionAppendix_Token1.png" width="936"  alt=""/>
    </p>
   <br>
3. Click 'Personal Access Token' in the top pane and copy the token value. Refer to the screenshot below:
   <br>
    <p align="center">
      <img src="../assets/PolarionAppendix_Token2.png" width="936"  alt=""/>
    </p>
4. Provide the toke details. Refer to the screenshot below:
   <br>
    <p align="center">
      <img src="../assets/PolarionAppendix_Token3.png" width="936"  alt=""/>
    </p>

Note:
- It is recommended to regenerate API token before it expires, to avoid unexpected processing failures in <code class="expression">space.vars.OIM</code>.

## Access Field Internal Name

To get the field internal names:
1. Log in to your Polarion account.
2. Go to the 'Administration' section by clicking on the settings icon in the top left-hand corner of your screen. Refer to the screenshot below:
   <p align="center">
      <img src="../assets/PolarionAppendix_FieldInternalName1.png" width="936"  alt=""/>
    </p>
   <br>
3. Click 'Work Items' -> 'Custom Fields' in the left pane. Refer to the screenshot below:
   <br>
    <p align="center">
      <img src="../assets/PolarionAppendix_FieldInternalName2.png" width="936"  alt=""/>
    </p>
4. The column named 'ID' contains internal names of the field. Refer to the screenshot below:
   <br>
    <p align="center">
      <img src="../assets/PolarionAppendix_FieldInternalName3.png" width="936"  alt=""/>
    </p>

## Get Custom Fields for Plan

To get the internal names of Plan's custom fields:
1. Log in to your Polarion account.
2. Go to the 'Administration' section by clicking on the settings icon in the top left-hand corner of your screen, then click 'Plans' -> 'Plan Custom Fields' in the left pane.
3. The column named 'ID' contains internal names of the field. Refer to the screenshot below:
   <p align="center">
     <img src="../assets/Polarion_Plan_Custom_Fields.png" width="936"  alt=""/>
   </p>

## Get Custom Fields for Test Run

To get the internal names of Test Run's custom fields:
1. Log in to your Polarion account.
2. Go to the 'Administration' section by clicking on the settings icon in the top left-hand corner of your screen, then click 'Testing' -> 'Test Run Custom Fields' in the left pane.
3. The column named 'ID' contains internal names of the field. Refer to the screenshot below:
   <p align="center">
     <img src="../assets/Polarion_Test_Run_Custom_Fields.png" width="936"  alt=""/>
   </p>

## Link Metadata Configuration
This section includes a sample Link Metadata JSON template used for configuring links in Polarion. Modify the template according to your requirements
<br>
Link Metadata JSON Example:
```json
{
   "entities": [
      {
         "internalName": "task",
         "relationship": {
            "linkTypes": [
               {
                  "linkType": "has parent",
                  "linkTypeInternalName": "parent",
                  "linkTypeDirection": "FORWARD",
                  "reverseLinkType": "is parent of",
                  "supportedAsSource": true,
                  "supportedAsTarget": true,
                  "mandatory": false
               },
               {
                  "linkType": "is parent of",
                  "linkTypeInternalName": "parent",
                  "linkTypeDirection": "BACKWARD",
                  "reverseLinkType": "has parent",
                  "supportedAsSource": true,
                  "supportedAsTarget": true,
                  "mandatory": false
               }
            ]
         }
      },
      {
         "internalName": "epic",
         "relationship": {
            "linkTypes": [
               {
                  "linkType": "has parent",
                  "linkTypeInternalName": "parent",
                  "linkTypeDirection": "FORWARD",
                  "reverseLinkType": "is parent of",
                  "supportedAsSource": true,
                  "supportedAsTarget": true,
                  "mandatory": false
               },
               {
                  "linkType": "is parent of",
                  "linkTypeInternalName": "parent",
                  "linkTypeDirection": "BACKWARD",
                  "reverseLinkType": "has parent",
                  "supportedAsSource": true,
                  "supportedAsTarget": true,
                  "mandatory": false
               }
            ]
         }
      }
   ]
}
```
<br>
The following steps describe how to populate the Link JSON metadata values for 'linkType', 'linkTypeInternalName', 'linkTypeDirection' and other related link properties. 
Steps:
1. Log in to your Polarion account.
2. Navigate to the 'Administration' section by clicking on the settings icon in the top left-hand corner of the screen. Refer to the screenshot below:
   <p align="center">
      <img src="../assets/PolarionAppendix_FieldInternalName1.png" width="936"  alt=""/>
    </p>
   <br>
3. Navigate to 'Work Items' → 'Enumerations', open 'workitem-link-role-enum.xml', and select 'Edit'. Refer to the screenshot below for guidance.
    <p align="center">
      <img src="../assets/PolarionAppendix_Link_Names.png" width="936"  alt=""/>
    </p>
   <br>
4. Within the enumeration file:
   - The values listed under 'ID' represent the internal names of the links and should be mapped to the 'linkTypeInternalName' property in the JSON metadata.
   - The values under 'Name' and 'Opposite Name' correspond to the display names of the links and should be mapped to the 'linkType' property in the JSON metadata.
   - For entries under 'Name', the 'linkTypeDirection' property should be set to 'FORWARD', while for entries under 'Opposite Name', it should be set to 'BACKWARD'.
   - The values of 'supportedAsSource' and 'supportedAsTarget' must be set to 'true' because Polarion supports links in both directions.
   - The 'mandatory' property should be set to 'true' if the link is required, otherwise, it should be set to 'false'.
    <p align="center">
      <img src="../assets/PolarionAppendix_LinkInternalName.png" width="936"  alt=""/>
    </p>
   <br>
   