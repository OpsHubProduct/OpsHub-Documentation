# Prerequisites

## Privileges for User
{% include "../.gitbook/includes/tfs-prerequisites-user.md" %}

## Service configuration
{% include "../.gitbook/includes/tfs-prerequisites-service-configuration.md" %}

## Internet Information Services(IIS) Configurations
{% include "../.gitbook/includes/tfs-prerequisites-IIS.md" %}

## Delivery Plan Prerequisites

* For using the Delivery Plan entity, the Team Foundation Server below version 2022 must have the Delivery Plan Market Place Extension installed.
  * Link to the extension: [Delivery Plan Market Place Extension](https://marketplace.visualstudio.com/items?itemName=ms.vss-plans)

# System Configuration

Before you continue to the integration, you must first configure Azure DevOps.

Click [System Configuration](../integrate/system-configuration.md) to learn the step-by-step process to configure a system.

Refer the screenshot given below for reference.

<div align="center"><img src="../assets/Team_Foundation_Server_Image_System_Configuration_Edit4.png" alt="" width="1100"></div>

<div align="center"><img src="../assets/VSTS_SP_system.png" alt="" width="1100"></div>

**Azure DevOps System Form Details**

| **Field Name**            | **When field is visible on the System form**                                                                                     | **Description**                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| ------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **System Name**           | Always                                                                                                                           | Provide Azure DevOps System Name                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| **Deployment Mode**       | Always                                                                                                                           | Choose the deployment type of server.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| **Version**               | Deployment type is On-Premises                                                                                                   | Put the version for the Team Foundation Server. Refer section [How to find Team Foundation Server's version](azure-devops.md#how-to-find-azure-devops-team-foundation-servers-version)  to learn how to find version of installed Team Foundation Server.                                                                                                                                                                                                                                                                                                                                                                                                                             |
| **Server URL**            | Always                                                                                                                           | In case of On-Premises deployment, set the URL to: `http://<host name>:<port no>/tfs`; in case of Visual Studio Team Services (VSTS On-Cloud) instance, set the URL to: `https://<instance name>.visualstudio.com`; and for a new Azure DevOps (On-Cloud) instance, set the URL to: `https://dev.azure.com/<organization name>`.                                                                                                                                                                                                                                                                                                                                                   |
| **Authentication Mode**   | Always                                                                                                                           | Select the authentication mode you would like to use for communicating with Azure DevOps systems API.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| **User Name**             | Deployment type is On-Premises                                                                                                   | Enter a primary username with the user domain (if there is any). User must have administrator privileges in Project Administrators user group or Project Collection Administrators user group. Please make sure this user has a unique display name across the instance. Refer to the [Add User in Group](azure-devops.md#how-to-add-user-or-service-principal-in-group) section to learn how to add user in user group list.                                                                                                                                                                                                                                                         |
| **User Email**            | Deployment type is On-Cloud                                                                                                      | Enter User Email Address. User must have administrator privileges in Project Administrators user group or Project Collection Administrators user group.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| **User Password**         | Authentication mode is Basic                                                                                                     | In On-Premises deployed server, enter the primary password.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| **Personal Access Token** | Authentication mode is Personal Access Token                                                                                     | Enter the Personal Access Token generated for the integration user in the Azure DevOps. Refer [Create Personal Access Token](azure-devops.md#create-personal-access-token) section to learn about how to create Personal Access Token.                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| **Tenant ID**             | Deployment type is On-Cloud & Authentication mode is Service Principal - Client Secret or Service Principal - Client Certificate | Enter the Tenant Id of Azure Active Directory to which organization is connected. This can be found in the Microsoft Entra (Azure Active Directory).                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| **Application ID**        | Deployment type is On-Cloud & Authentication mode is Service Principal - Client Secret or Service Principal - Client Certificate | Enter the Application (client) ID of a dedicated application for API communication with your Azure DevOps instance. This can be found in the Microsoft Entra (Azure Active Directory).                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| **Secret Value**          | Deployment type is On-Cloud & Authentication mode is Service Principal - Client Secret                                           | Provide the Secret Value generated in Azure Active Directory for the application given in "Application ID" input. This can be found in the Microsoft Entra (Azure Active Directory) while generating secret key.                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| **Private Key**           | Deployment type is On-Cloud & Authentication mode is Service Principal - Client Certificate                                      | Provide the Private Key of a certificate uploaded in Azure Active Directory for the application given in "Application ID" input.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| **Thumbprint**            | Deployment type is On-Cloud & Authentication mode is Service Principal - Client Certificate                                      | Provide the Thumbprint of a certificate uploaded in Azure Active Directory for the application given in "Application ID" input. This can be found in the Microsoft Entra (Azure Active Directory) in "Certificates & secrets" section.                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| **Team Collection Name**  | Deployment type is On-Premises                                                                                                   | Enter the Collection name. For example, PrimaryCollection.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| **Service URL**           | Always                                                                                                                           | Provide the Service URL where the Service is installed. For example: `http://<service_host>:<port>/TFSService`. The Service URL is mandatory for all versions of Azure DevOps Server below 2020, regardless of the work item being integrated. For Azure DevOps Server 2020 and later and Azure DevOps Service, the Service URL is required when integrating Query, Dashboard, Widget, or Pull Request, and additionally Team, Group, and User for Azure DevOps Server.                                                                                                                                                                        |
| **Bypass rules**          | Always                                                                                                                           | Setting Bypass Rules to 'Yes' means disabling the rules while writing the changes to the system. This change will allow users to write invalid value(s) to any field in the system. For over writing, 'Changed By', 'Changed Date', etc. fields, enable the Bypass rules. Refer [Bypass Rule with User Impersonation](azure-devops.md#bypass-rule-with-user-impersonation) in the appendix section to learn in detail about User Impersonation and ByPass Rule. **Note** If Bypass Rules is set to 'Yes' in the system configuration, make sure the user or Service Principal has the 'Bypass rules on work item updates permission' set to Allow at the project level in Azure DevOps. |

# Mapping Configuration

Map the fields between Azure DevOps and the other system to be integrated to ensure that the data between both the systems synchronizes correctly.

Click [Mapping Configuration](../integrate/mapping-configuration.md) to learn the step-by-step process to configure mapping between the systems.

<div align="center"><img src="../assets/Mapping_Configuration_TFS_Edit1.png" alt="" width="1200"></div>

* For **Changed By** and **Changed Date** synchronization please marked _overwrite true_ in the mapping (For source system). Refer [Overwrite](../integrate/mapping-configuration.md#overwrite) section to learn how to marked field overwrite.
*   When Azure DevOps Server or Services is the target system and Iterations and Area Paths are not considered separate entities, the default behavior is to verify and create these entities within the Azure DevOps system if they are mapped as fields in work items or test entities.

    * If the iteration and area path do not already exist in the target system, they will be created without start and end dates unless the checkAndCreate property is either not specified or set to 'true'. If these entities already exist, the new entity will be placed under the designated Area Path or Iteration.
    * If the user wants to disable this "Check and Create" behavior, they can set the checkAndCreate property to false. This will prevent the creation of new iterations or area paths in the ADO system if they do not already exist.
    * In such cases, processing will fail for any work item or test entity that references non-existent area paths or iterations.

    ```xml
    <Area-space-Path checkAndCreate="false">
      <xsl:value-of xmlns:xsl="http://www.w3.org/1999/XSL/Transform" select="SourceXML/updatedFields/Property/Area-space-Path"/>
    </Area-space-Path>
    ```
* For Azure DevOps to Azure DevOps integration, if source and target project names are different, then, for Path field, advance mapping is to be done. The mapping is as follows:


```xml
<xsl:choose xmlns:xsl="http://www.w3.org/1999/XSL/Transform">
  <xsl:when test="SourceXML/updatedFields/Property/Path !='<Source Project Name>'">
    <Path>
      <xsl:value-of select="concat('<Target Project Name>', substring-after(SourceXML/updatedFields/Property/Path ,'\'))"/>
    </Path>
  </xsl:when>
  <xsl:otherwise>
    <Path>
      <xsl:value-of select="'<Target Project Name>'"/>
    </Path>
  </xsl:otherwise>
</xsl:choose>
```

* If you want to create mapping between HP Test and TFS Test case with HP Test Parameters and TFS Parameters, then few changes needs to be done in the Parameter default mapping. Find field mapping between HP **''Test Parameters''** field and TFS **''Parameter''**, then click **''View/Edit XSLT Configuration''** to open advance mapping, and do following changes:
  * In case of HP to TFS mapping, find **`<xsl:value-of select="value"/>`** in default mapping and replace with **`<xsl:value-of select="utils:convertHTMLToPlainText(value)"/>`**.
  * In case of HP to TFS mapping, find **`<xsl:value-of select="parameterName"/>`** in default mapping and replace with **`<xsl:value-of select="utils:replace(parameterName,' ','_')"/>`**. Here in replace method, you can use any character which will be replaced in place of space.
  * In case of Bi-directional configuration from TFS to HP, find **`<xsl:value-of select="parameterName"/>`** in default mapping and replace with **`<xsl:value-of select="utils:replace(parameterName,'_','')"/>`**. Here character provided in second parameter of replace method should be same which is given in previous configuration, during HP to TFS mapping.
* To synchronize **Steps** field [having "Shared Steps"] of Test Case entity to other systems, the advanced mapping needs to be configured in <code class="expression">space.vars.OIM</code> to convert Shared Steps to single level steps.
  *Given below is a sample advanced mapping from TFS to Jira to synchronize Steps field [having "Shared Steps"] of Test Case entity to Zephyr Teststep field of Test entity along with formatting:**

```xml
<Zephyr-space-Teststep xmlns:xsl="http://www.w3.org/1999/XSL/Transform">
  <xsl:variable name="testCaseId" select="SourceXML/opshubEntityId"/>
  <xsl:variable name="orderedSteps" select="utils:getSharedStepsInSingleLevel($workflowId,$sourceSystemId,$testCaseId)"/>
  <xsl:for-each xmlns:map="http://java.util.Map" select="$orderedSteps">
    <xsl:variable name="testStep" select="."/>
    <xsl:variable name="position">
      <xsl:value-of select="map:get($testStep,'position')"/>
    </xsl:variable>
    <xsl:variable name="action">
      <xsl:value-of select="map:get($testStep,'action')"/>
    </xsl:variable>
    <xsl:variable name="expectedResult">
      <xsl:value-of select="map:get($testStep,'expectedResult')"/>
    </xsl:variable>
    <xsl:variable name="description">
      <xsl:value-of select="map:get($testStep,'description')"/>
    </xsl:variable>

    <xsl:element name="{concat('_',$position)}">
      <xsl:element name="order">
        <xsl:value-of select="$position"/>
      </xsl:element>
      <xsl:element name="step">
        <xsl:value-of select="utils:convertHTMLToPlainText($action)"/>
      </xsl:element>
      <xsl:element name="expected">
        <xsl:value-of select="utils:convertHTMLToPlainText($expectedResult)"/>
      </xsl:element>
      <xsl:element name="description">
        <xsl:value-of select="utils:convertHTMLToPlainText($description)"/>
      </xsl:element>
    </xsl:element>
  </xsl:for-each>
</Zephyr-space-Teststep>
```

## Test Point Advance Mapping Configuration

* **Test Point** is an association between Test Suite and Test Case with configuration and tester. This association is synchronized by configuring the **Test-Case linkage** with Test Suite integration.

<div align="center"><img src="../assets/TFSTestPoint.png" alt="" width="1600"></div>

* The **Advance Mapping** required for synchronizing configuration/tester with **Test-Case linkage** is given in the snippet below:

```xml
<OHEntityReferences>
  <xsl:variable xmlns:xsl="http://www.w3.org/1999/XSL/Transform" name="nonDefaultLinks" as="item()*">
    <Item targetLinkType="Test-Case-space-Linkage">Test-Case Linkage</Item>
    <Item targetLinkType="Tested-space-By">Tested By</Item>
    <Item targetLinkType="Test-space-Suite-space-Child">Test Suite Child</Item>
    <Item targetLinkType="Test-space-Case">Test Case</Item>
    <Item targetLinkType="Test-space-Suite-space-Parent">Test Suite Parent</Item>
    <Item targetLinkType="Tests">Tests</Item>
  </xsl:variable>

  <xsl:variable xmlns:xsl="http://www.w3.org/1999/XSL/Transform" name="entityTypeMapping" as="item()*">
    <Item targetEntityType="Test Case">Test Case</Item>
    <Item targetEntityType="Test Suite">Test Suite</Item>
    <Item targetEntityType="Test Result">Test Result</Item>
  </xsl:variable>

  <xsl:variable xmlns:xsl="http://www.w3.org/1999/XSL/Transform" name="defaultLinkWithSourceLinks" as="item()*" />
  <xsl:variable xmlns:xsl="http://www.w3.org/1999/XSL/Transform" name="defaultLinkWithOH_DEFAULT" as="item()*" />

  <xsl:variable xmlns:xsl="http://www.w3.org/1999/XSL/Transform" name="entityReferencecontext" select="/SourceXML/updatedFields/Property/OHEntityReferences/OHEntityReference" />

  <xsl:variable xmlns:xsl="http://www.w3.org/1999/XSL/Transform" name="linksToBeCarriedFromSourceEvent" as="item()*">
    <xsl:for-each select="$nonDefaultLinks">
      <xsl:variable name="currentLinkType" select="." />
      <xsl:if test="$entityReferencecontext/linkType[text()=$currentLinkType]">
        <xsl:if test="$entityReferencecontext/links/EAILinkEntityItem">
          <Item targetLinkType="{@targetLinkType}">
            <xsl:value-of select="." />
          </Item>
        </xsl:if>
      </xsl:if>
    </xsl:for-each>
  </xsl:variable>

  <xsl:variable xmlns:xsl="http://www.w3.org/1999/XSL/Transform" name="linksToBeAddedAsDefault" as="item()*">
    <xsl:for-each select="$defaultLinkWithOH_DEFAULT">
      <Item lookupQuery="{@lookupQuery}" entityType="{@entityType}">
        <xsl:value-of select="." />
      </Item>
    </xsl:for-each>
    <xsl:for-each select="$defaultLinkWithSourceLinks">
      <xsl:variable name="currentLinkType" select="." />
      <xsl:if test="not($linksToBeCarriedFromSourceEvent[text() = $currentLinkType] = $currentLinkType)">
        <Item lookupQuery="{@lookupQuery}" entityType="{@entityType}">
          <xsl:value-of select="./@targetLinkType" />
        </Item>
      </xsl:if>
    </xsl:for-each>
  </xsl:variable>

  <xsl:for-each xmlns:xsl="http://www.w3.org/1999/XSL/Transform" select="$linksToBeCarriedFromSourceEvent">
    <xsl:variable name="currentLinkType" select="." />
    <op_list>
      <xsl:element name="{@targetLinkType}">
        <xsl:for-each select="$entityReferencecontext[linkType=$currentLinkType]/links/EAILinkEntityItem">
          <xsl:element name="{concat('_',position())}">
            <xsl:element name="EntityType">
              <xsl:variable name="sourceEntityType" select="entityType" />
              <xsl:value-of select="$entityTypeMapping[text()=$sourceEntityType]/@targetEntityType" />
            </xsl:element>
            <xsl:element name="GlobalId">
              <xsl:value-of select="linkGlobalId" />
            </xsl:element>
            <xsl:element name="LinkAddedDate">
              <xsl:value-of select="linkAddedDate" />
            </xsl:element>
            <xsl:element name="LinkedID">
              <xsl:value-of select="entityInternalId" />
            </xsl:element>
            <xsl:element name="IsExternalLink">
              <xsl:value-of select="isExternalLink" />
            </xsl:element>
            <xsl:element name="EntityLinkComment">
              <xsl:value-of select="linkComment" />
            </xsl:element>
            <xsl:if test="order!=''">
              <xsl:element name="order">
                <xsl:value-of select="order" />
              </xsl:element>
            </xsl:if>
            <xsl:if test="id!=''">
              <xsl:element name="id">
                <xsl:value-of select="id" />
              </xsl:element>
            </xsl:if>
            <config>
              <xsl:for-each select="linkProps/Property/config/string">
                <fieldvalue>
                  <xsl:value-of select="." />
                </fieldvalue>
              </xsl:for-each>
            </config>
            <testers>
              <xsl:for-each select="linkProps/Property/testers/Property/*">
                <xsl:element name="{name()}">
                  <xsl:for-each select="com.opshub.eai.metadata.UserMeta">
                    <fieldvalue>
                      <xsl:variable name="tgtUserOutput" select="userUtils:getUserNameFromEmail($workflowId, $targetSystemId, SourceXML/updatedFields/Property/testers, 'false', 'false')" />
                      <xsl:choose>
                        <xsl:when test="$tgtUserOutput != ''">
                          <xsl:value-of select="$tgtUserOutput" />
                        </xsl:when>
                        <xsl:otherwise>
                          <xsl:value-of select="userName" />
                        </xsl:otherwise>
                      </xsl:choose>
                    </fieldvalue>
                  </xsl:for-each>
                </xsl:element>
              </xsl:for-each>
            </testers>
          </xsl:element>
        </xsl:for-each>
      </xsl:element>
    </op_list>
  </xsl:for-each>

  <xsl:for-each xmlns:xsl="http://www.w3.org/1999/XSL/Transform" select="$linksToBeAddedAsDefault">
    <op_list>
      <xsl:element name="{.}">
        <xsl:element name="_1">
          <xsl:element name="EntityType">
            <xsl:value-of select="@entityType" />
          </xsl:element>
          <xsl:element name="LookupQuery">
            <xsl:value-of select="@lookupQuery" />
          </xsl:element>
        </xsl:element>
      </xsl:element>
    </op_list>
  </xsl:for-each>
</OHEntityReferences>
```

* To preserve **Test Case order**, the `OH Enable Rank` field must be configured in the Test Suite mapping.

## Lookup Fields Configuration

* In Azure DevOps, if any lookup field contains the value which is same as one of the values of "State" field [case is not same], the lookup field value will not sync to the target. For example, if one of the states is "In Progress" and lookup field value is also "in progress", then the "In Progress" (instead of "in progress") will be present in the mapping of lookup field. Hence, the lookup field value "in progress" will not sync to the target.

> **Note**: For the above mentioned case, if the lookup field of Azure DevOps is mapped to the mandatory field of the target, the processing failure will be generated during the synchronization.

* The images below show that value list of State field and one of the lookup fields. In both the lists, the "In progress" option is common but alphabetical case is different.

<div align="center"><img src="../assets/Mapping_Configuration_TFS_LookupFieldConf_1.png" alt="" width="600"></div>

<div align="center"><img src="../assets/Mapping_Configuration_TFS_LookupFieldConf_2.png" alt="" width="1000"></div>

* The images below depicts the sample mapping which will be generated, when the lookup field contains the "in progress" option. The "In Progress" value is visible in the mapping.

<div align="center"><img src="../assets/Mapping_Configuration_TFS_LookupFieldConf_3.png" alt="" width="800"></div>

<div align="center"><img src="../assets/Mapping_Configuration_TFS_LookupFieldConf_4.png" alt="" width="800"></div>

* Corrective actions to be taken to configure the advanced mapping and replace the current value in the mapping with the actual field value of the lookup field of Azure DevOps. For example, to sync the lookup field value "in progress" to the target, update the advance XSLT as given below:

```xml
<xsl:variable xmlns:xsl="http://www.w3.org/1999/XSL/Transform" name="xPathVariable" select="SourceXML/updatedFields/Property/Lookup_Field_Name"/>
<xsl:choose xmlns:xsl="http://www.w3.org/1999/XSL/Transform">
  <xsl:when test="$xPathVariable='in progress'">
    <xsl:value-of select="'target_field_option'"/>
  </xsl:when>
</xsl:choose>
```

## Relationship Configuration

### Git Commit/Branch/Pull Request Link Configuration

* To synchronize **Git Commit/Branch/Pull Request** links of an entity to other systems, the Commit/Branch/Pull Request links need to be mapped in <code class="expression">space.vars.OIM</code> relationship mapping.
* When the **Git Commit/Branch/Pull Request** links are mapped in <code class="expression">space.vars.OIM</code>:
  * While synchronizing a workitem, if any GIT artifact's project or repository is not found in the target system, this artifact will get skipped by `<code class="expression">space.vars.OIM</code>`.
  * If any GIT artifact is missing in target repository, workitem's artifact link will be synced with the missing object. On syncing delta changes, those links will be re-establised with an artifact object if it is found in target repository.
  * To sync delta changes from source repository to target repository, refer to this link for more details: https://docs.github.com/en/repositories/creating-and-managing-repositories/duplicating-a-repository#mirroring-a-repository.
* For syncing the link **Git Commit/Branch/Pull Request** with a workitem to target [TFS/VSTS] systems, you must import source repository into target repository to bring all the Git commit, branch and pull request links into target repository.
* If Commit/Branch/Pull Request link has a different project name or a different repository name:
  * Provide the respective project's name or repository's name using advance XSLT.
  * For example, if source commit is found in project, 'project-xyz' and repository, 'repository-xyz', corresponding in target this commit is found in project, 'project-abc' and repository, 'repository-abc'. Therefore, to sync commit link of an entity, update the advance XSLT from this:

```xml
<xsl:for-each select="linkProps/Property">
 <xsl:for-each select="*">
  <xsl:element name="{name(.)}">
   <xsl:value-of select="."/>
  </xsl:element>
 </xsl:for-each>
</xsl:for-each>
```

to this:

```xml
 <xsl:for-each select="linkProps/Property">
  <xsl:for-each select="*">
   <xsl:element name="{name(.)}">
    <xsl:choose>
     <xsl:when test="name(.)='GitProject'">
      <xsl:if test=".='project-xyz'">
       <xsl:value-of select="'project-abc'"/>
      </xsl:if>
     </xsl:when>
     <xsl:when test="name(.)='GitRepository'">
      <xsl:if test=".='repository-xyz'">
       <xsl:value-of select="'repository-abc'"/>
      </xsl:if>
     </xsl:when>
     <xsl:otherwise>
      <xsl:value-of select="."/>
     </xsl:otherwise>
    </xsl:choose>
   </xsl:element>
  </xsl:for-each>
 </xsl:for-each>
```

## Rank

Rank synchronization keeps work items under the same parent in Azure DevOps in the **same order as in the source system**. It is optional and is not enabled by default.

| Do you need it?                                                                   | What to do                                                              |
| --------------------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| **Yes**, the order of items in the source system must also be seen in Azure DevOps | Follow the steps in [Enable rank synchronization](#enable-rank-synchronization) |
| **No**, only the data and the parent-child structure are needed                   | Do not map **OH Enable Rank**. Work items are still synchronized, but their order can differ from the source system |

> **Note**: This section is for work items on backlogs. For ordering Test Cases within a Test Suite, refer to [Test Point Advance Mapping Configuration](azure-devops.md#test-point-advance-mapping-configuration).

### Check that your setup is supported

**Version**

| Azure DevOps version                                       | Rank synchronization                                                  |
| ---------------------------------------------------------- | --------------------------------------------------------------------- |
| Azure DevOps Services (cloud)                              | Supported                                                             |
| Azure DevOps Server 2022 and above                         | Supported                                                             |
| Azure DevOps Server 2020 and below, Team Foundation Server | Not supported. The **OH Enable Rank** field is not shown in the mapping |

**Work item type**

| Work item type                                           | Rank synchronization                            |
| -------------------------------------------------------- | ----------------------------------------------- |
| Types on a backlog: Epic, Feature, User Story, Issue, Task, and types on a custom backlog | Supported                                       |
| Bug                                                      | Depends on the team setting, see the table below |
| Types that are not on any backlog                        | Not supported                                   |

**Bug**

Each team in Azure DevOps chooses where its bugs are shown, in **Team configuration > General > Working with bugs**:

| Option selected by the team                     | Can bugs be ranked?                  |
| ----------------------------------------------- | ------------------------------------ |
| Bugs are managed with requirements              | Yes, together with User Stories      |
| Bugs are managed with tasks                     | Yes, together with Tasks             |
| Bugs are not managed on backlogs and boards     | No, as bugs are not on any backlog   |

### Enable rank synchronization

1. Map the **Parent** and **Child** relationships. Refer to [Relationship Configuration](../integrate/mapping-configuration.md#relationships).
2. Map the **OH Enable Rank** field. Refer to [Rank configuration](../integrate/mapping-configuration.md#configuration).
3. Map items that are siblings in the source system to work item types of the **same backlog level**, and keep them in the **same team**. This gives the same order as the source system. For the hierarchy recommended by Microsoft, refer to [Natural hierarchy for work item types](https://learn.microsoft.com/en-us/azure/devops/boards/backlogs/resolve-backlog-reorder-issues?view=azure-devops#natural-hierarchy-for-work-item-types).

### What you will see in Azure DevOps

Azure DevOps orders work items separately for each **backlog level** (for example, Epics, Issues, Tasks) and each **team**. So, the result depends on your mapping:

<table>
    <thead>
        <tr>
            <th width="70">Case</th>
            <th width="330">Sibling work items</th>
            <th width="330">Same order as the source system?</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>1</td>
            <td>On the same backlog level <strong>(Recommended)</strong></td>
            <td>Yes</td>
        </tr>
        <tr>
            <td>2</td>
            <td>Higher backlog level than their parent</td>
            <td>No, they are shown on a different backlog</td>
        </tr>
        <tr>
            <td>3</td>
            <td>Lower backlog level than their siblings</td>
            <td>No, they are listed after their siblings</td>
        </tr>
        <tr>
            <td>4</td>
            <td>In different teams</td>
            <td>Only within each team's own backlog</td>
        </tr>
    </tbody>
</table>

Cases 1 to 3 use this source structure from IBM Engineering Requirements Management DOORS Next. "child 2.2.5" and "child 2.2.6" are of type Term (Text). All the others are of type Requirement (Text).

<div align="center"><img src="../assets/ADO_Rank_Source_DNG.jpg" alt="Source structure in DOORS Next" width="400"></div>

#### Case 1: Same backlog level (Recommended)

**Mapping**: Requirement (Text) to Task, Term (Text) to Bug, with bugs managed with tasks.

**Result**: The order is the same as in the source system.

<div align="center"><img src="../assets/ADO_Rank_Same_Level.png" alt="Tasks and Bugs in the same order as the source" width="800"></div>

#### Case 2: Some children on a higher level than their parent

**Mapping**: Requirement (Text) to Issue, Term (Text) to Epic.

**Result**: "child 2.2.5" and "child 2.2.6" are not shown under their parent on the Issues backlog. They are shown only on the Epics backlog.

**Reason**: Azure DevOps expects a parent to be on a higher backlog level than its children. Epic is a higher level than Issue, so an Epic is not shown under an Issue. Refer to [Natural hierarchy for work item types](https://learn.microsoft.com/en-us/azure/devops/boards/backlogs/resolve-backlog-reorder-issues?view=azure-devops#natural-hierarchy-for-work-item-types).

Issues backlog:

<div align="center"><img src="../assets/ADO_Rank_Child_Higher_Level_Issues.jpg" alt="Issues backlog without the children mapped to Epic" width="600"></div>

Epics backlog:

<div align="center"><img src="../assets/ADO_Rank_Child_Higher_Level_Epics.jpg" alt="Epics backlog with the children mapped to Epic" width="480"></div>

#### Case 3: Some children on a lower level than their siblings

**Mapping**: Requirement (Text) to Epic, Term (Text) to Issue.

**Result**: "child 2.2.5" and "child 2.2.6" are listed after the Epics under "child 2.2", as Azure DevOps does not allow Epics and Issues to be ordered among each other.

<div align="center"><img src="../assets/ADO_Rank_Child_Lower_Level.jpg" alt="Issues listed after the Epics under the same parent" width="700"></div>

#### Case 4: Different teams

**Result**: The order is correct on each team's own backlog. On a backlog that shows the work items of several teams, the order across teams can differ.

Source structure in DOORS Next:

<div align="center"><img src="../assets/ADO_Rank_Teams_Source_DNG.jpg" alt="Source structure with the items of two teams" width="340"></div>

Team 1 backlog:

<div align="center"><img src="../assets/ADO_Rank_Team1_Backlog.jpg" alt="Team 1 backlog" width="500"></div>

Team 2 backlog:

<div align="center"><img src="../assets/ADO_Rank_Team2_Backlog.jpg" alt="Team 2 backlog" width="450"></div>

Backlog showing all the teams. Azure DevOps does not allow reordering the items of another team here:

<div align="center"><img src="../assets/ADO_Rank_Teams_Parent_Backlog.jpg" alt="Backlog where items of other teams cannot be reordered" width="280"></div>

### Known behavior of rank synchronization

| Situation                                                                                        | What happens                                                                                                             |
| ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------ |
| The area path of a work item is not covered by any team                                          | The work item is not on any backlog, so its rank cannot be synchronized. Add the area path to a team                       |
| Work items were synchronized before **OH Enable Rank** was mapped, or were created in Azure DevOps | They may not have a rank yet. Azure DevOps lists them after the ranked work items under the same parent                   |
| The order of such a work item is changed in the source system                                    | The moved work item gets a rank, and so does the one it is placed next to, if needed. The others stay as they are until they are updated or reordered in the source system |

**Example**: Item 1 to Item 5 were synchronized before **OH Enable Rank** was mapped. Then, Item 5 is moved before Item 3 in the source system.

<table>
    <thead>
        <tr>
            <th width="90">Position</th>
            <th width="200">Source system</th>
            <th width="220">Azure DevOps can show</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>1</td>
            <td>Item 1</td>
            <td><strong>Item 5</strong></td>
        </tr>
        <tr>
            <td>2</td>
            <td>Item 2</td>
            <td><strong>Item 3</strong></td>
        </tr>
        <tr>
            <td>3</td>
            <td><strong>Item 5</strong></td>
            <td>Item 1</td>
        </tr>
        <tr>
            <td>4</td>
            <td><strong>Item 3</strong></td>
            <td>Item 2</td>
        </tr>
        <tr>
            <td>5</td>
            <td>Item 4</td>
            <td>Item 4</td>
        </tr>
    </tbody>
</table>

Item 5 is correctly placed before Item 3. The remaining items are placed correctly when their own order changes are synchronized, or when the items are updated in the source system and the update is synchronized.

## Mapping for Entity mention field

* When Team Foundation Server ALM/Azure Devops service is configured as source system in the integration and its field/comment type is rich text (HTML), then the entity mention synchronization is supported.
* Click on [**Known Behaviors & Limitation**](azure-devops.md#known-behaviors--limitations) to know about entity mention sync limitation for this system.
* Click on [Rank configuration](../integrate/mapping-configuration.md#configuration) to know more about entity mention mapping and synchronization behavior in general.

## Mapping for Soft Delete Configuration

* When Team Foundation Server is the target system, the Soft delete operation is performed by default in the synchronization of the [Source Delete event](../integrate/source-delete-synchronization.md).
* After the Soft Delete operation is performed by <code class="expression">space.vars.OIM</code> in Team Foundation Server, the entity will be deleted in the Team Foundation Server, and it can be found in the "Recycle bin" of the corresponding project, where it existed earlier.
* To only enable the logical delete operation in the target, "OH Soft Delete" field shall be mapped with the default value "No" in the [Delete Mode](../integrate/mapping-configuration.md#delete-mode) mapping.

> **Note**: The above behavior is supported only for Workitems. Additionally it is supported from Team Foundation Server 2017 and above.

## Kanban Board Field Configuration

* To sync the Kanban Board field, advanced mapping is required in <code class="expression">space.vars.OIM</code>.
* Below is the sample advanced mapping for syncing Kanban Board field between Azure DevOps to Azure DevOps systems.

```xml
<Kanban-space-Board>
  <xsl:for-each xmlns:xsl="http://www.w3.org/1999/XSL/Transform"  select="SourceXML/updatedFields/Property/Kanban-space-Board/list">
    <op_list>
      <xsl:element name="teamName">
        <xsl:value-of select="Property/teamName"/>
      </xsl:element>
      <xsl:element name="boardRef">
        <xsl:value-of select="Property/boardRef"/>
      </xsl:element>
      <xsl:element name="column">
        <xsl:value-of select="Property/column"/>
      </xsl:element>
      <xsl:element name="columnDone">
        <xsl:value-of select="Property/columnDone"/>
      </xsl:element>
      <xsl:element name="lane">
        <xsl:value-of select="Property/lane"/>
      </xsl:element>
    </op_list>
  </xsl:for-each>
</Kanban-space-Board>
```

## Build Pipeline Variables Advance Mapping Configuration

* To sync variables of pipeline, advance mapping is required in <code class="expression">space.vars.OIM</code>.
* Below is the sample advanced mapping for syncing Variables field:

```xml
<variables>
  <xsl:for-each xmlns:xsl="http://www.w3.org/1999/XSL/Transform" select="SourceXML/updatedFields/Property/variables/Property/*">
    <xsl:element name="{name()}">
      <xsl:for-each select="./Property/*">
        <xsl:element name="{name()}">
          <xsl:value-of select="."/>
        </xsl:element>
      </xsl:for-each>
    </xsl:element>
  </xsl:for-each>
</variables>
```

{% if "OM4ADO" !== visitor.claims.unsigned.product && "OAM" !== visitor.claims.unsigned.product %}    
### Comments Field Advance Mapping Configuration for Build Pipeline Entity

* By default, the comments field is synchronised, as it is, for each revision in the pipeline entity.
* If there is a need to add actual revision time and user email with each revision comment, the following XSLT can be used:

```xml
<comment xmlns:xsl="http://www.w3.org/1999/XSL/Transform">
  <xsl:variable name="date" select="SourceXML/updatedFields/Property/createdDate"/>
  <xsl:variable name="user" select="SourceXML/updatedFields/Property/authoredBy/userEmail"/>
  <xsl:variable name="info" select="concat('[ Originally changed by ',$user,' on ', $date, ' ]')"/>
  <xsl:variable name="comment" select="SourceXML/updatedFields/Property/comment"/>
  <xsl:value-of  select="concat($comment, ' ',$info)"/>
</comment>
```
{% endif %}

## Variable Groups in Pipeline

* If you are **upgrading to <code class="expression">space.vars.OIM</code> version 7.214 or later**, the **existing advanced workflow will remain associated** with the Build Pipeline or Release Pipeline integrations after the upgrade.
* After the upgrade, **if there are no processing failures and the integrations are in a clean state**, you may **switch to the Default Integration Workflow**. To associate the Default Integration Workflow, refer to the [Workflow Association](../integrate/integration-configuration.md#workflow-association) section.
* For **fresh installations of version 7.214 or later, no advanced workflow configuration is required**.
  * Reason: From version **7.214 onwards, Variable Groups are supported separate entities** and are handled as **reference fields in pipeline mappings**, eliminating the need for advanced workflow logic.


## Delivery Plan Entity

* Delivery Plan entities contain many complex fields that require special customized mapping handling to ensure accurate synchronization within  <code class="expression">space.vars.OIM</code>.
* For detailed mapping configurations and field mapping examples, please refer to [Delivery Plan Mapping Configuration](../knowledge-resources/integration-combination-examples/azure-devops-server-and-azure-devops-services-delivery-plan-mapping.md).

# Integration Configuration

In this step, set a time to synchronize data between Azure DevOps and the other system to be integrated. Also, define parameters and conditions, if any, for integration.
Click [Integration Configuration](../integrate/integration-configuration.md) to learn the step-by-step process to configure integration between two systems.

<div align="center"><img src="../assets/Integration_Configuration_TFS_EDIT2.png" alt="" width="1500"></div>

## Criteria Configuration

If you want to specify conditions for synchronizing an entity between Azure DevOps and the other system to be integrated, you can use the **Criteria Configuration** feature.

To configure criteria in Azure DevOps, integration needs to be created with Azure DevOps as the source system. Query in Azure DevOps system is a valid Azure DevOps project query that contains a reference column as criteria available in the Azure DevOps system for a project. Values for the criteria fields are same as display value in Azure DevOps system's UI.

**How to get the reference name for Azure DevOps work-item fields**:
To know the reference name of Azure DevOps work-item fields refer section [Find Reference name of field](azure-devops.md#find-reference-name-of-field). It will open a window in which you can find the Ref Name for the field for which you want to enter query.

> **Note**: Table Sample Criteria Examples include examples for all work-items except Test Suite (TFS<2013), Build entity and Pull Request for which separate tables have been included below.

### Sample Criteria Examples

| **Field Type**  | **Criteria Description**                                                                | **Criteria Snippet**                                                                 |
| --------------- | --------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------ |
| Lookup          | Synchronize all entities which have priority value as '1'                               | `[Microsoft.VSTS.Common.Priority] = '1'`                                             |
| Lookup          | Synchronize all entities which have backlog status value 'Active' or 'Done'             | `[Microsoft.VSTS.Common.State] in ('Active', 'Done')`                                |
| Text            | Synchronize all entities which contain 'Bug Title' in title field                       | `[System.Title] = 'Bug Title'`                                                       |
| User            | Synchronize all entities which are created by 'user@domain.com' user                    | `[System.CreatedBy] = 'user@domain.com'`                                             |
| Lookup and User | Synchronize all entities which are created by 'user@domain.com' user and primary as '1' | `[System.AssignedTo] = 'user@domain.com' and [Microsoft.VSTS.Common.Priority] = '1'` |

### Criteria Based on WorkItemLinks Query (Work Item Relationships)

#### Use case ####
Use this criteria when you want to filter an entity based on fields of a linked work item, rather than fields of the entity itself.

For example:
` Return User Stories that are linked to Bugs in a specific state.
Return Features that have linked User Stories assigned to a particular team. 
Return Tasks that are linked to active Product Backlog Items.`

Azure DevOps supports this scenario through a workItemLinks WIQL query, which allows filtering based on:
- Source work item
- Link relationship type
- Target work item

This enables criteria evaluation using fields from related work items instead of only the selected entity.

#### Steps to configure ####
- Configure the criteria in the existing Criteria Configuration field.

- To indicate that the criteria should be evaluated against linked work items, the query must be prefixed with: `WorkItemLinks:`

- Configure this in entity integration for which you want to filter on basis of its linked entity state.

#### Important ####
- This configuration is must in case you need to filter entities on the basis of their link relationships.
- If the WorkItemLinks: prefix is not specified, OIM treats the expression as a standard work item criteria and evaluates it only against the configured entity. Linked work item fields will not be considered.

Snippet of Workitem Link Query in Criteria Configuxration :
<p align="center">
  <img src="../assets/TFS_Link_Query_Criteria_Config.png" width="500"/>
</p> 

**General syntax:**

To learn how to get/build a workitemLinks query, refer to [How to Build a WorkItemLinks Query](azure-devops.md#how-to-build-a-workitemlinks-query).

Example:
`WorkItemLinks:`(`[Source].[Field_Reference_Name]` operator `'value'`) `AND` (`[System.Links.LinkType] = 'Link_Type_Reference_Name'`) `AND` (`[Target].[Field_Reference_Name]` operator `'value'`)

**Sample WorkItemLinks criteria examples:**

| **Criteria Description**                                                    | **Criteria Snippet**                                                                                                                                                    |
| ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Synchronize only Features that have at least one Active child User Story      | `WorkItemLinks:([System.Links.LinkType] = 'System.LinkTypes.Hierarchy-Forward') AND ([Target].[System.WorkItemType] = 'User Story' AND [Target].[System.State] = 'Active')` |
| Synchronize only Bugs that are linked to a Test Case via a "Tested By" link    | `WorkItemLinks:([System.Links.LinkType] = 'Microsoft.VSTS.Common.TestedBy-Reverse') AND ([Target].[System.WorkItemType] = 'Test Case')`                                 |
| Synchronize only User Stories whose parent Feature is in the 'Doing' state    | `WorkItemLinks:([System.Links.LinkType] = 'System.LinkTypes.Hierarchy-Reverse') AND ([Target].[System.WorkItemType] = 'Feature' AND [Target].[System.State] = 'Doing')` |
| Synchronize only Tasks that are related to a Bug with priority '1'            | `WorkItemLinks:([System.Links.LinkType] = 'System.LinkTypes.Related') AND ([Target].[System.WorkItemType] = 'Bug' AND [Target].[Microsoft.VSTS.Common.Priority] = '1')` |

> **Note**: By default, criteria is processed as a workitems query. If the `WorkItemLinks:` tag is not present.

### Sample Criteria Examples for 'Test Suite' entity (Team Foundation Server version < 2013)

| **Field Type** | **Criteria Description**                                               | **Criteria Snippet**                      |
| -------------- | ---------------------------------------------------------------------- | ----------------------------------------- |
| User           | Synchronize all entities which are updated by 'TestUser'               | `LastUpdatedBy='TestUser'`                |
| Text           | Synchronize all entities whose title contains 'Demo'                   | `Title contains 'Demo'`                   |
| Text           | Synchronize all entities whose status is 'In Progress'                 | `Status = 'In Progress'`                  |
| Date           | Synchronize all entities which are updated before 01 Jan 2020          | `LastUpdated < '2020-01-01 00:00:00.000'` |
| Text           | Synchronize entity whose id is 10                                      | `SuiteId = '10'`                          |
| Text           | Synchronize all entities whose description contains 'Test Description' | `Description Contains 'Test Description'` |

> **Note**: Please refer to table **Sample Criteria Examples** for Team Foundation Server version >= 2013 or Azure DevOps

### Sample Criteria Examples for 'Build' entity

| **Field Type**       | **Criteria Description**                                             | **Criteria Snippet**                            |
| -------------------- | -------------------------------------------------------------------- | ----------------------------------------------- |
| Lookup               | Synchronize builds data including the deleted builds                 | `deletedFilter=includeDeleted`                  |
| Lookup               | Synchronize builds data with the specific result                     | `resultFilter=failed`                           |
| Multiple lookup      | Synchronize builds where result is succeeded and status is completed | `resultFilter=succeeded&statusFilter=completed` |
| Text multivalue list | Only synchronize builds with id 38 and 39                            | `buildIds=38,39`                                |
| User                 | Synchronize all builds requested for user 'test@domain.com'          | `requestedFor=test@domain.com`                  |

You can refer to [Microsoft API documentation](https://docs.microsoft.com/en-us/rest/api/azure/devops/build/builds/list?view=azure-devops-rest-5.1#uri-parameters) to check all the possible criterias available for the build entity.
Special symbols \[%, $, !, |] are not supported in criteria.

### Sample Criteria Examples for 'Pull Request' entity

| **Field Name**                | **Criteria Description**                                                           | **Criteria Snippet**                                                           |
| ----------------------------- | ---------------------------------------------------------------------------------- | ------------------------------------------------------------------------------ |
| Status                        | Synchronize only active state Pull Requests                                        | `searchCriteria.status=active`                                                 |
| Status                        | Synchronize only completed state Pull Requests                                     | `searchCriteria.status=completed`                                              |
| Source Branch Name            | Synchronize all Pull Requests having the "main" source branch name                 | `searchCriteria.sourceRefName=refs/heads/main`                                 |
| Target Branch Name and Status | Synchronize all completed state Pull Requests having the "main" source branch name | `searchCriteria.targetRefName=refs/heads/main&searchCriteria.status=completed` |

> **Note**: If we do not use `searchCriteria.status` in the query, it assumes active state automatically.

You can refer to [Microsoft API documentation](https://docs.microsoft.com/en-us/rest/api/azure/devops/git/pull%20requests/get%20pull%20requests?view=azure-devops-rest-4.1) to check all the possible criterias available for the Pull Request entity.

### Sample Criteria Examples for 'Build Pipeline' entity

| **Field Name**                    | **Criteria Description**                                                                  | **Criteria Snippet**                                 |
| --------------------------------- | ----------------------------------------------------------------------------------------- | ---------------------------------------------------- |
| Name                              | Synchronize all entities with the name 'TestPipeline'                                     | `name=TestPipeline`                                  |
| path                              | Synchronize all entities present on the Folder path "/Pipeline"                           | `path=%5CPipeline`                                   |
| Repository Id and Repository Type | Synchronize all entities with repository Id "$/" and repository Type "TfsVersionControl". | `repositoryId=$%2F&repositoryType=TfsVersionControl` |

> **Note**: Set the query as per Native ADO URL encoded query format.

Refer to [Microsoft API documentation](https://learn.microsoft.com/en-us/rest/api/azure/devops/build/definitions/list?view=azure-devops-rest-7.0) to check all the possible criterias available for the Build Pipeline entity.

### Sample Criteria Examples for 'Release Pipeline' entity

| **Field Name**                       | **Criteria Description**                                                       | **Criteria Snippet**                                   |
|--------------------------------------|--------------------------------------------------------------------------------|--------------------------------------------------------|
| Name                                 | Synchronize all entities with the name 'TestReleasePipeline'                   | `searchText=TestReleasePipeline&isExactNameMatch=true` |
| Path                                 | Synchronize all entities present on the Folder path "/ChildFolder"             | `path=%5CChildFolder`                                  |
| Artifact Source Id and Artifact Type | Synchronize all entities with artifact source Id "$/" and artifact type "Git". | `artifactSourceId=$%2F&artifactType=Git`               |

> **Note**: Set the query as per Native ADO URL encoded query format.

Refer to [Microsoft API documentation](https://learn.microsoft.com/en-us/rest/api/azure/devops/release/definitions/list?view=azure-devops-rest-7.0) to check all the possible criterias available for the Release Pipeline entity.

### Sample Criteria Examples for 'Service Connection' entity

| **Field Name** | **Criteria Description**                                       | **Criteria Snippet**                  |
|----------------|----------------------------------------------------------------|---------------------------------------|
| Name           | Synchronize all entities with the name 'TestServiceConnection' | `endpointNames=TestServiceConnection` |
| Type           | Synchronize all entities with 'github' type                    | `type=github`                         |

> **Note**: Set the query as per Native ADO URL encoded query format.

Refer to [Microsoft API documentation](https://learn.microsoft.com/en-us/rest/api/azure/devops/serviceendpoint/endpoints/get-service-endpoints?view=azure-devops-rest-7.0) to check all the possible criterias available for the Service Connection entity.

### Sample Criteria Examples for 'Agent Pool' entity

| **Field Name** | **Criteria Description**                               | **Criteria Snippet**         |
|----------------|--------------------------------------------------------|------------------------------|
| Name           | Synchronize all entities with the name 'TestAgentPool' | `agentName=TestAgentPool`    |
| Pool Type      | Synchronize all entities with 'deployment' pool type   | `poolType=deployment`        |

> **Note**: Set the query as per Native ADO URL encoded query format.

Refer to [Microsoft API documentation](https://{instance}/{collection}/_apis/distributedtask/pools/{poolId}/agents?api-version=6.0) to check all the possible criterias available for the Agent Pool entity.

### Sample Criteria Examples for 'Task Group' entity

| **Field Name** | **Criteria Description**                               | **Criteria Snippet**                                                          |
|----------------|--------------------------------------------------------|-------------------------------------------------------------------------------|
| Name           | Synchronize all entities with the name 'TestTaskGroup' | `[{\"condition\":\"EQUALS\",\"field\":\"name\",\"value\":\"TestTaskGroup\"}]` |
| Category       | Synchronize all entities with the category of 'Deploy' | `[{\"condition\":\"EQUALS\",\"field\":\"category\",\"value\":\"Deploy\"}]`    |

### Sample Criteria Examples for 'Variable Group' entity

| **Field Name** | **Criteria Description**                                   | **Criteria Snippet**                                                              |
|----------------|------------------------------------------------------------|-----------------------------------------------------------------------------------|
| Name           | Synchronize all entities with the name 'TestVariableGroup' | `[{\"condition\":\"EQUALS\",\"field\":\"name\",\"value\":\"TestVariableGroup\"}]` |
| Type           | Synchronize all entities with the type of 'Vsts'           | `[{\"condition\":\"EQUALS\",\"field\":\"type\",\"value\":\"Vsts\"}]`              |

### Sample Criteria Examples for 'Delivery Plan' entity

| **Field Name** | **Criteria Description**                                                                                         | **Criteria Snippet**                      |
|----------------|------------------------------------------------------------------------------------------------------------------|-------------------------------------------|
| Id             | Synchronize the delivery plan with id `0a793357-ea1a-4182-a73d-218916cf3fac` | `id=0a793357-ea1a-4182-a73d-218916cf3fac` |

The Criteria is only supported on the Id field of Delivery Plan due to ADO API limitations. To get the Id of a delivery plan, follow the below steps:
- Open the delivery plan from the ADO UI for which you want to get the Id.
- Browse to the url in the address bar. The address will be containing the Id of the respective delivery plan.
  - The delivery plan address will be having the format: `https://<server_or_instance_url>/<project_name>/_deliveryplans/plan/<Id_of_delivery_plan>`.
  - Take the Id of the delivery plan from the address bar url.



You can find more Criteria Configuration details on [Integration Configuration](Integration_Configuration/) page.

## Target LookUp Configuration

### Target Lookup Queries for Work Items

Provide a query in **Target Search Query** such that it is possible to search the entity in the Azure DevOps as destination system.

**General syntax:**
`[Target_System_Field_Referance_Name]` operators (`=`, `in`, `under`, `not under`, `<`, `>`, `<>`, etc...) `@Source_System_Field_name@`

**Sample queries for work items:**

* Target Lookup query based on title field:
  `[System.Title] = '@Title@'`
* Target Lookup query based on AreaPath field:
  `[System.AreaPath] under '@AreaPathValue@'`

### Target Lookup query based on WorkItemLinks

Use this when you want to map an entity based on fields of a linked work item, rather than fields of the entity itself.

For example:
Map User Story in target where linked Feature has a field containing id for source User Story.

#### Steps to configure ####
- Configure the target lookup in the existing Target Lookup field.

- To indicate that the target lookup should be evaluated against linked work items, the query must be prefixed with: `WorkItemLinks:`

- Configure this in entity integration for which you want to filter on basis of its linked entity state.

#### Important ####
If the WorkItemLinks: prefix is not specified, OIM treats the expression as a standard work item query and evaluates it only against the configured entity. Linked work item fields will not be considered.

Snippet of Workitem Link Query in Criteria Configuration :
<p align="center">
  <img src="../assets/TFS_Link_Query_Target_Lookup_Snippet.png" width="500"/>
</p> 

Example: 
* Target Lookup query to find the Feature linked as parent of a Source's matching User Story:
  `WorkItemLinks:([System.Links.LinkType] = 'System.LinkTypes.Hierarchy-Reverse') AND ([Target].[System.WorkItemType] = 'Feature' AND [Target].[System.Title] = '@Title@')`

To learn how to get/build a workitemLinks query, refer to [How to Build a WorkItemLinks Query](azure-devops.md#how-to-build-a-workitemlinks-query).

### Supported Target Lookup Query for Query Entity

The query must be in the format:
`Path=@path@/@name@`

Here, `@path@` and `@name@` are internal field names (`Folder` and `Name` respectively), and are dynamically replaced from the source query.

If a query named `TestQuery` exists in the folder `Shared Queries/FolderA`, then the target lookup query becomes:\
`Shared Queries/FolderA/TestQuery`


### Supported Target Lookup Query for Build Pipeline Entity

The query must be in the format:
`name=@name@`

### Supported Target Lookup Query for Release Pipeline Entity

The query must be in the format:
`searchText=@Name@&isExactNameMatch=true`
- `searchText` performs the lookup on the release pipeline name
- `isExactNameMatch=true` ensures that only release pipelines with an **exact name match** are returned.


### Supported Target Lookup Query for Service Connection Entity

The query must be in the format:
`endpointNames=@Name@`
- Returns Service Connections whose **endpoint name** matches the provided value.

### Supported Target Lookup Query for Agent Pool Entity

The query must be in the format:
`agentName=@name@`
- This retrieves Agent Pools based on the **agent name** provided.

### Supported Target Lookup Query for Task Group and Variable Group Entities

The query must be in the format:
`[{\"condition\":\"EQUALS\",\"field\":\"name\",\"value\":\"@name@"}]`
- `field` specifies that the lookup is performed on the **name** field
- `condition: EQUALS` ensures an exact name match
- `value` is the Task Group name to be searched

### Supported Target Lookup Query for Delivery Plan Entity

- The Delivery Plan entity supports lookup by ID only. This limitation is imposed by the ADO API.
- The query must be in the format: id=@id@


### Supported Target Lookup Queries for Other Entities

* **Users:** Supported user attributes and their equivalent queries:
  * Username: `UserName=@FullUserName@`
  * Display Name: `UserDisplayName=@UserDisplayName@`
  * Email address: `UserEmail=@UserEmail@`
* **Groups:** Only supported on the group name attribute:
  `GroupName=@Name@`
* **Teams:** Teams can only be queried by name:
  `Name=@Name@`

## How to Build a WorkItemLinks Query

To use the WorkItemLinks query format in [Criteria Based on WorkItemLinks Query (Work Item Relationships)](azure-devops.md#criteria-based-on-workitemlinks-query-work-item-relationships) or [Target Lookup query based on WorkItemLinks](azure-devops.md#target-lookup-query-based-on-workitemlinks) Configuration, you need the native Azure DevOps WorkItemLinks WIQL query.
The easiest and recommended way to get this query is:

1. Create and validate your Work Item Links query in the Azure DevOps web interface using below steps.
    <p align="center">
      <img src="../assets/TFS_Link_Query_Save.png" width="1100"/>
    </p> 
2. Use the Azure DevOps REST API[GET] to retrieve the generated WIQL query text from browser only.
   * **Cloud:** `GET https://dev.azure.com/{organization}/{project}/_apis/wit/queries/{queryId}?$expand=wiql`
   * **On-Premises:** `GET https://{server}/{collection}/{project}/_apis/wit/queries/{queryId}?$expand=wiql`  
    <p align="center">
      <img src="../assets/TFS_Link_Query_Browser.png" width="1100"/>
    </p>
3. Copy the returned workItemLinks WIQL, modify as per below steps and use it in your configuration.
   1. In the API response, locate the **`wiql`** field. It contains the complete native query with the `SELECT`, `FROM` and `WHERE` clauses. 
   2. Copy the portion of the query **after the `WHERE` clause** untill before **order by clause**
    For Example:
  `(Source.[System.TeamProject] = 'DemoProject1' and Source.[System.WorkItemType] = 'Bug') and ([System.Links.LinkType] = 'Microsoft.VSTS.Common.Affects-Reverse') and (Target.[System.TeamProject] = 'DemoProject1' and Target.[System.WorkItemType] = 'Task' and Target.[System.State] = 'Active')`
   3. Trim Source.[System.TeamProject],Target.[System.TeamProject] and Source.[System.WorkItemType] predicates from the query.
   For Example:
   `([System.Links.LinkType] = 'Microsoft.VSTS.Common.Affects-Reverse') and (Target.[System.WorkItemType] = 'Task' and Target.[System.State] = 'Active')`
   4. Prefix it with the `WorkItemLinks:` tag, use it as the input for Criteria Configuration or Target Search Query. 
   5. For example:
   `WorkItemLinks:([System.Links.LinkType] = 'Microsoft.VSTS.Common.Affects-Reverse') and (Target.[System.WorkItemType] = 'Task' and Target.[System.State] = 'Active')`
> **Note**: This is the recommended approach as it does not require manually looking up reference names of fields or link types, requires only a single API call, and produces an error-free query.

For more details refer to azure devops official doc for workitem link query
[https://learn.microsoft.com/en-us/azure/devops/boards/queries/wiql-syntax?view=azure-devops#query-for-links-between-work-items](https://learn.microsoft.com/en-us/azure/devops/boards/queries/wiql-syntax?view=azure-devops#query-for-links-between-work-items)

## Configuring Rich Text Field Format for Write Operations

* Azure DevOps Services (Cloud) now supports using Markdown in rich text fields like Description and Acceptance Criteria.
* By default, these fields use HTML, but user can now choose to use Markdown when syncing data.
* This setting in <code class="expression">space.vars.OIM</code> lets you decide whether content should be written in HTML or Markdown when syncing to Azure DevOps.
This configuration option in <code class="expression">space.vars.OIM</code> allows you to decide whether a rich text field should be written in HTML or Markdown syncing when Azure DevOps Service as a Target system.

* Steps to Configure
    * To configure this rich text field format, please navigate to 'Override parameters for write operations(Destination)' in Entity level advance configurations.
    * As shown in below image, please select either HTML or Markdown as the target format in field Rich Text Field Format.

    <p align="center">
     <img src="../assets/RichTextFieldFormatConfig.png" width="800" />
    </p>


>**Note**: If no format is selected, the content will be written in HTML by default.

* **Best Practices**
  * Keep the format consistent: Once you choose HTML or Markdown, avoid changing it later. Switching formats after writing data can cause display/rendering or sync issues.
  * Use HTML for complex formatting: As per the [Microsoft Guidelines](https://devblogs.microsoft.com/devops/markdown-support-arrives-for-work-items/#existing-work-items), If your content has more complex HTML formatting, its recommended to keeping it in HTML only.
**Important**
  * Remote Link and Id field Configuration: When using Azure DevOps Services as the source system, it's recommended not to change the format of the field used for remote links. By default, <code class="expression">space.vars.OIM</code> uses HTML format to write the remote link.
## Meta Entities

<code class="expression">space.vars.OIM</code> supports migration of meta-entities including **Users, Groups, Teams, Areas, Iterations & Security Permissions** for Team Foundation Server and Azure DevOps.

Supported versions of Team Foundation Server are listed in the [Systems Supported List](../supported-connectors/systems-supported-oim.md).


### Users

* **Pre-requisite:** Same set of users must exist in both source and target systems and domain names must match for successful migration.
* **Behavior:**
  Users are not created in the target system but rather linked to their equivalents.
  This enables <code class="expression">space.vars.OIM</code> to use source user equivalents during other migrations (e.g., assign work-items, impersonation).
* **Known Issues:**
  If a user exists in the source but not in the target, the migration user (i.e., the integration user) will be assigned to all related changes.

### Groups

*   **Pre-requisite:**
    Source and target should either use the same Active Directory or have AD groups with identical names.\
    AD groups in the source must exist as members in at least one native group in the target.

    Example target lookup query:
    `GroupName=@Name@&Requestor=@Requestor@`
* **Behavior:**
  * Default Collection/Project group(s) is not duplicated on the target side. They will be auto-detected, and their hierarchy and permission will be updated as per source. 'Members' and 'Member of' relationships will be set as source.
  * For Collection Level Group synchronization, the integration user must be a '''Project Collection Administrator''' to sync 'Members' and 'Member of' relationships. Otherwise, synchronization may fail due to insufficient permissions.
* **Active Directory Groups:**
  * Active directory group(s) will not be duplicated or created on the target side due to unavailability of the APIs.
  * They will be auto-detected, and their hierarchy and permission will be updated as per source via <code class="expression">visitor.claims.unsigned.product</code>.
  * If groups are missing in the target:
    * **Same AD:** Add AD groups to a native group in the target.
    * **Different AD:** Create groups with matching names in the target AD and assign them as needed.

### Teams

* **Behavior:**
  Collection/Project teams are not duplicated.
  Hierarchy and permissions are updated based on the source system.


#### Areas & Iterations

* **Behavior:**
  Default project-level nodes are not duplicated.
  Existing nodes are updated.
  Hierarchical Area and Iteration nodes are created to match the source.

## Security Permissions

* **Pre-requisite:**
  The migration user must have permissions to read security namespaces and user/group permissions in the source.
*   **Behavior:**
    Permissions are migrated for:

    * Collection level (Users & Groups)
    * Project level (Users, Groups & Teams)
    * Area & Iteration nodes
    * Version Control paths
    * Build definitions

    If a security namespace is missing in the target, related permissions are ignored.
* **Known Issues:**
  * Permissions with value `Not Set` in source overwrite target values.
  * To retain existing values in target, remove the `Permissions` field from mapping configuration.
  * The following collection-level permissions are not supported:
    * Delete team project (unless at user/group level)
    * Delete team project collection

## Widgets

Widgets can refer to various items like Queries, Teams, Projects. To resolve the correct references in the target:

* A **JSON input** is required that defines:
  * Referenced item types per widget
  * Their location within the API response

If not provided, <code class="expression">space.vars.OIM</code> uses a default JSON.

<div align="center"><img src="../assets/WIdgetSettingIntegration.png" alt="" width="700"></div>

### JSON Structure Overview

The JSON input consists of the following sections:

* **generic**: Defines a set of default reference rules for widgets that do not have specific configurations in the JSON input. Each object in this section contains:
  **referenceTypes** (array of strings): Specifies the types of referenced items (e.g., "Query", "Team"). Other than the entities synced by <code class="expression">space.vars.OIM</code>, it can have following values - Release (for Release Pipelines), Project, Repository (for Git Repos).
  **jsonPath** (string): A valid JSON Path expression to locate values in the API response. Either **jsonPath** or **regex** must be provided.
  **regex** (string): A regular expression to search for referenced IDs within the API response. When combined with **jsonPath**, the search is confined to values found at the specified path.
* **widgetSpecific**: Defines widget-specific reference rules for certain widget types. Each object in this section contains:
  **widgetType** (string): Specifies the widget type, corresponding to the contributionId key in the widget API response.
  **referenceInformation** (array of objects): A list of reference rules specific to this widget type. Each object in this list contains:
  * **referenceTypes** (array of strings): Same as described above.
  * **regex** (string): Same as described above.
  * **jsonPath** (string): Same as described above.

> **Note** :Using jsonPath is preferred for accurate transformation of referenced IDs.

A sample snippet of JSON is given below:

```json
{
  "generic": [
    {
      "referenceTypes": [
        "Team",
        "Query",
        "Project"
      ],
      "regex": "[0-9a-fA-F]{8}\\-[0-9a-fA-F]{4}\\-[0-9a-fA-F]{4}\\-[0-9a-fA-F]{4}\\-[0-9a-fA-F]{12}"
    }
  ],
  "widgetSpecific": [
    {
      "widgetType": "ms.vss-dashboards-web.Microsoft.VisualStudioOnline.Dashboards.QueryScalarWidget",
      "referenceInformation": [
        {
          "referenceTypes": [
            "Query"
          ],
          "jsonPath": "$.queryId"
        }
      ]
    }
  ]
}
```

## Release Pipeline

* **<code class="expression">space.vars.OIM</code>** supports Release Pipeline bidirectional synchronization along with all the dependent Azure DevOps artifacts such as agents, pools, service connections, variable groups, and tasks, ensuring that the complete release execution context is synced accurately.
* To understand the pre-requisites for enabling Release Pipeline synchronization, refer to the section: [Release Pipeline Pre-Requisites](#release-pipeline-entity)
* For detailed steps on configuring the Release Pipeline integration, refer to the section: [Release Pipeline configuration](../knowledge-resources/integration-combination-examples/azure-devops-server-and-azure-devops-services-releasepipeline-integration.md)

## Sync Remote Entity Link as an External Link

**Want to open the synchronized entity of the other system directly from Azure DevOps, without adding a custom attribute for its URL?** <code class="expression">space.vars.OIM</code> can add its link as an External Link on the Azure DevOps entity. To know more, refer to [Sync Remote Entity Link as an External Link](../integrate/integration-configuration.md#sync-remote-entity-link-as-an-external-link).

For example:

* You have an integration in which requirements are synchronized from Jira (source) to Azure DevOps (target).
* If you do not want to create a custom attribute in Azure DevOps to store the Remote Entity Link (the Jira URL), you can use this feature.
* In this case, select an External Link type in **Remote Entity Link Field Name** in **Override parameters for write operations (Destination)**.
* <code class="expression">space.vars.OIM</code> adds an External Link on each Azure DevOps entity, and you can open the Jira issue directly from this link.

### External Remote Link Configuration for Azure DevOps

Click the **Entity level advance settings** icon > Select **Override parameters for write operations (Source)** if Azure DevOps is the source system, or **Override parameters for write operations (Destination)** if Azure DevOps is the target system. To know how to open the advance settings of an integration, refer to [Advance Settings](../integrate/integration-configuration.md#advance-settings).

Configure the following:

* **Remote Entity Link Field Name**: Along with the attributes, this list contains the following External Link type. Select this option:
  * **Hyperlink (Link)**: <code class="expression">space.vars.OIM</code> adds an External Link on the Azure DevOps entity.
* **Remote URL Identifier (For external links)**: Enter a suitable and unique identifier, such as the name of the other system. If you leave it blank, <code class="expression">space.vars.OIM</code> uses the default identifier **OpsHub Entity Remote Link**.
  * <code class="expression">space.vars.OIM</code> stores this value as the comment of the External Link, and uses it to identify the External Link that it added.
  * The URL of the entity in the other system can change, for example, when the entity is moved to another project, its type is changed, or the server URL is changed. As <code class="expression">space.vars.OIM</code> identifies its External Link by this identifier and not by the URL, it updates the existing External Link instead of adding a duplicate one.

In the following example, **Hyperlink (Link)** is selected in **Remote Entity Link Field Name**.

<p align="center">
  <img src="../assets/ADO_remotelink.png" width="400"/>
</p>

After synchronization, the Azure DevOps entity has an External Link with the **Remote URL Identifier** as its comment, and the URL of the entity in the other system as its Link.

<p align="center">
  <img src="../assets/ADO_hyperlink.png" width="1000"/>
</p>

# Known Behaviors & Limitations

## Common
{% include "../.gitbook/includes/tfs-common-known-limitations-behavior.md" %}

## Work Item Entities (Bug, User Story, Task, etc)
{% include "../.gitbook/includes/tfs-workitem-known-limitations-behavior.md" %}

## Test Entities (Test Case, Test Plan, Test Suite, Test Result, Test Run)
{% include "../.gitbook/includes/tfs-testentities-known-limitations-behavior.md" %}

## Meta Entities (User, Group and Team, Area, Iteration)
{% include "../.gitbook/includes/tfs-metaentities-known-limitations-behavior.md" %}

## Delivery Plan Entity
{% include "../.gitbook/includes/tfs-deliveryplan-known-limitations-behavior.md" %}

## Dashboard/Query/Widgets Entities
{% include "../.gitbook/includes/tfs-dashboardquerywidget-known-limitations-behavior.md" %}

## Pull Request
{% include "../.gitbook/includes/tfs-pullrequest-known-limitations-behavior.md" %}

## Build Pipeline Entity
{% include "../.gitbook/includes/tfs-pipeline-known-limitations-behavior.md" %}

## Release Pipeline Entity
{% include "../.gitbook/includes/tfs-release-pipeline-known-limitations-behavior.md" %}

## Dependent Artifacts of Pipeline
{% include "../.gitbook/includes/tfs-serviceconnection-agentpool-taskgroup-known-limitations-behavior.md" %}

# Appendix

## Query Synchronization

* The Query entity has a field **WIQL** that represents the actual criteria that has been given in the Query. The **WIQL** follows a specific format for which you can refer to [https://docs.microsoft.com/en-us/azure/devops/boards/queries/wiql-syntax?view=azure-devops WIQL syntax].
  As WIQL is an internal format of Team Foundation Server/Azure DevOps, it will contain details of source end point in a pre-defined format.
  **For example** field names being in form of [System.Id] and user values being in form of 'automationsyncuser [automationsyncuser@opshub.com](mailto:automationsyncuser@opshub.com)'.
  With the synchronization, such details need to be transformed to the corresponding detail of target end point for the fields and user. Below is the detailed information around this transformation.

### **Field names in WIQL**

* Team Foundation Server/Azure DevOps End point Format - [Field internal name]. **Example :** [System.ID]
* Format being used for processing/synchronization - [Field display name]. **Example :** [ID]

**For example**
Consider a WIQL:
`select [System.Id], [System.WorkItemType], [System.Assigned To] from WorkItems where [System.TeamProject] = @project and [System.RemoteLink] = '[System.TestField]'`
This will be transformed internally to:
`select [ID], [Work Item Type], [Assigned To] from WorkItems where [Team Project] = @project and [Remote Link] = [Test Field]`
for processing.

{% if "OM4ADO" !== visitor.claims.unsigned.product && "OAM" !== visitor.claims.unsigned.product %}    

> **Note**: If field name is present in WIQL, which is not in this format, then <code class="expression">space.vars.OIM</code> will not do any transformation and the details will be available as stated in the "Team Foundation Server/Azure DevOps End point Format" only. In such case, if any transformation is needed, you can do it with the help of advance mapping as per the expected format.

* **What happens when the source field is not present in target system**
  During synchronization, failures will occur for the entities to which the missing target field is referred.
  To resolve these failures, any one of the following configurations can be done:
  * Create the missing field with the same datatype in any unused template in the target system.
    For adding the field, refer to [https://docs.microsoft.com/en-us/azure/devops/organizations/settings/work/add-custom-field?view=azure-devops-2020 Add custom field].
  * Replace the missing field names with the matching existing field name of the same datatype using advanced XSLT.

```xml
<wiql>
	<xsl:variable xmlns:xsl="http://www.w3.org/1999/XSL/Transform" name="wiqlUpdatedValue" select="SourceXML/updatedFields/Property/wiql"/>
	<xsl:value-of xmlns:xsl="http://www.w3.org/1999/XSL/Transform" select="replace(replace(replace(replace(replace($wiqlUpdatedValue,'\[Custom_Field\]','[ID]'),'\[Custom_Date_Field\]','[ID]'),'\[Custom_Integer_Field\]','[ID]'),'\[Custom Date 2\]','[ID]'),'\[Custom Field\]','[ID]'),"/>
</wiql>
```

{% endif %}  

> **Note**: The behavior is the same for the missing field values in the target. **For example:** If WIQL refers to area path 'Area1' in the source which is not present in the target, then advance mapping can be done to transform the source area path to the corresponding target area path.

**User values mentioned in WIQL**

* Team Foundation Server/Azure DevOps End point Format - User Display Name .
  **Example:** demouser1 [demouser1@opshub.com](mailto:demouser1@opshub.com)
* Format being used for processing/synchronization - User Display Name .
  **Example:** demouser1 [demouser1@opshub.com](mailto:demouser1@opshub.com)
  [No change is done here and hence it's expected that User Display Name is same in Source and Target End Point and based on that the user values will be synchronized in the target end point]
  * In case the user with same display name is not available in target end point then the source user display name will be synchronized as text in the WIQL field in the target end system.\
    **For example -**
    Consider a WIQL :
    `select [System.ID], [System.WorkItemType] from WorkItems where [System.State] = 'Active' and [System.AssignedTo] in ('demouser1 <demouser1@opshub.com>', 'demouser2 <demouser2@opshub.com>')`
    This will be synchronized as :
    `select [System.ID], [System.WorkItemType] from WorkItems where [System.State] = 'Active' and [System.AssignedTo] in ('demouser1 <demouser1@opshub.com>', demouser2)`,
    if no user with user name **demouser2** exists in target end system.

**Id values mentioned in WIQL**

* In WIQL, an id of a work item can be referred in the field value.
    * Azure DevOps End point Format for querying based on ID- `[ID] [=, <, >, <=, >=, <>, In, Not In, Was Ever] [Source entity id].` **Example:** `[ID] = [12345]`
    * Format being used for processing/synchronization - `[ID] = [12345]`
        * By default, no change is done while processing and hence the source id will be synchronized/visible in the target end point.
        * If an ID-related value in the WIQL, such as **ID, Parent ID, Area/Iteration ID, or Team ID in Area Path/Iteration Path**, needs to be transformed to the corresponding target entity ID, the workflow **Default Integration Workflow - TFS to TFS - Query.xml** is required to be selected at integration level.
        * If the corresponding target entity is not found, the workflow throws an error by default. This behavior can be configured through the workflow.

      **For example -**
      Consider a WIQL:
      `select [System.ID], [System.WorkItemType] from WorkItems where [System.ID] = 1234 and [System.Parent] = 5678 and [System.IterationPath] = @currentIteration(['Project]\\Team <id:9012>')`
      This will be synchronized as:
      `select [System.ID], [System.WorkItemType] from WorkItems where [System.ID] = 6789 and [System.Parent] = 7890 and [System.IterationPath] = @currentIteration('[Project]\\Team <id:3456>')`
      Here, `1234` is the source work item ID and `6789` is the corresponding target work item ID, `5678` is the source Parent ID and `7890` is the corresponding target Parent ID, and `9012` is the source Team ID and `3456` is the corresponding target Team ID.

## Create Personal Access Token

* Log in with the integration user in AzureDevOps server.
* Click on your user name at the top-right corner and select **Security** option.

<div align="center"><img src="../assets/Alternate_User_Creds_Edit1.png" alt="" width="500"></div>

* Select **Personal Access Tokens** and click on **New Token** option.

<div align="center"><img src="../assets/TFS_CREATE_TOKEN_1.png" alt="" width="900"></div>

* Provide the name for the token and select appropriate organization. Then choose the scope for the Personal Access Token, and click on the **create** button.

<div align="center"><img src="../assets/TFS_CREATE_TOKEN.png" alt="" width="600"></div>

* Copy the token value.

<div align="center"><img src="../assets/TFS_CREATE_TOKEN_3.png" alt="" width="900"></div>

## Proxy settings for the Service

1. Click [Proxy Setting](../manage/administrator/proxy-setting.md) to see step by step details about how to configure proxy in <code class="expression">space.vars.OIM</code>. After configuring the proxy in <code class="expression">space.vars.OIM</code> please follow given steps.
2.  Open file explorer and navigate to the service installation folder (Ex: `<OPSHUB_INSTALLATION_PATH>\Other_Resources\Resources\OpsHubTFSService`) and open file named **OpsHubTFSService.exe.config** in any text editor. Un-comment the following code from **OpsHubTFSService.exe.config** file:

    ```xml
    <!--
    <system.net>
      <defaultProxy enabled="true" useDefaultCredentials="false" >
        <module type="com.opshub.tfs.test.Proxy, opshubtfsservice" />
      </defaultProxy>
    </system.net>
    -->
    ```
3. Open run in machine (You can open it by pressing **Windows + R** button).
4. Type `services.msc` and click OK.
5. Find service name **OpsHubTFSService** and click on Restart.

## Find Reference name of field

1. Log in Team Foundation Server with a user having administrative rights.
2. Select the **'Open WIT from Server'** menu item under the Tools > Process Editor > Work Item Types menu.
   Note : Please make sure Microsoft Visual Studio has been installed with extension **'Process Template Editor'** to see above options.

<div align="center"><img src="../assets/TFS_WORK_ITEMS_OPTIONS.png" alt="" width="800"></div>

3. Select the Team Foundation Server collection which contains the project to synchronize.
4. Expand the project and then select the entity which is used for synchronization(in this case Bug).
5. Click **'OK'** to open the Work Item Type Fields screen.

<div align="center"><img src="../assets/TFS_WORK_ITEMS.png" alt="" width="600"></div>

6. Here the user will see the list of all the fields with it's data-type and reference name for selected work-item.

<div align="center"><img src="../assets/TFS_Field_Ref_Name_Edit1.png" alt="" width="700"></div>

## How to change the port of service

* Open file explorer and navigate to the service installation folder (Ex: C:\Program Files\OpsHub\Other_Resources\Resources\OpsHubTFSService).
* Open the file named "opshubtfsservice.exe.config" in any text editor.
* Search **`<baseAddresses>`** tag in the file. In **`<add baseAddress`** tag change the **<9090>** with the port on which you want to deploy service. Save the changes. Refer the image below for reference.

<div align="center"><img src="../assets/TFS_SERVICE_PORT_CHANGE.png" alt="" width="800"></div>

* Open the command prompt as **'Run As Administrator'** and navigate to the service installation folder (Sample Path: C:\Program Files\OpsHub\Other_Resources\Resources\OpsHubTFSService).
* Run "registerTFSWCFService.bat".
* Once the command is executed, go to Windows Services and look for a service with the name "OpsHubTFSService". Check if the service has started or not. If it has not started, then start the service.
* Test the web service by opening this URL in browser: `http://<hostname>:<port>/TFSService`.
  E.g. `http://localhost:<port>/TFSService`.
  For Troubleshooting, refer [Service Troubleshooting](service-troubleshooting.md) section.

## How to add a user in Collection/Organization

### Add User in Team Foundation Server Collection

1. Open Team Foundation Server Administration Console.
2. Click "Team Foundation Collection" under "Application Tier".
3. Select Collection and click "Administer Security".

<div align="center"><img src="../assets/Select_collection.png" alt="" width="700"></div>

4. Under "Add Users and Groups", select "Windows User or Group" option and Click "Add".

<div align="center"><img src="../assets/Add_user_tfs.png" alt="" width="700"></div>

5. Enter the name of the user and then click "Check Names" to check user existence.

<div align="center"><img src="../assets/Check_name.png" alt="" width="700"></div>

6. Click "Ok". This will add the user in the selected collection.

### Add User in Azure DevOps Organization

1. Login into Azure DevOps with a user having administrative rights.

2. Click the "Organization Settings".

<div align="center"><img src="../assets/Azure_DevOps_Organization_Settings_Edit1.png" alt=""></div>

3. In the left panel, under "General" option, click "Users" option and then click "Add New Users".

<div align="center"><img src="../assets/Adure_devops_add_user.png" alt="" width="700"></div>

4. Add the email address of the user/s under "Users" field and select "Access Level".


<div align="center"><img src="../assets/Add_emailid.png" alt="" width="700"></div>

5. Click "Ok".


## How to add user or Service Principal in group

### Add User or Service Principal in Collection Administration Group

1. Login into Azure DevOps with the user having administrative rights.

2. For Azure DevOps system click on the "Organization Settings"

<div align="center"><img src="../assets/Azure_DevOps_Organization_Settings_Edit1.png" alt="" ></div>

For Team Foundation Server click on "Settings".

<div align="center"><img src="../assets/TFS_Collection_Settings_Edit1.png" alt="" width="700"></div>

3. Click on the "Security" option.

<div align="center"><img src="../assets/TFS_Security_Option_Edit1.png" alt="" width="700"></div>

4. Click on the "Project Collection Administrators" group. Then click on "Members".

<div align="center"><img src="../assets/Azure_Project_Collection_Administrator_Group_Edit1.png" alt="" width="700"></div>

5. Click on "+ Add" button.

<div align="center"><img src="../assets/TFS_Group_Add_Member_Edit1.png" alt="" width="700"></div>

6. Search the User or Service Principal or user group name in searchbox. Then click on "Save Changes" button.

<div align="center"><img src="../assets/TFS_Save_User_In_User_Group_Edit_2.png" alt="" width="800"></div>

### Add User or Service Principal in Project Administration Group

1. Login into Azure DevOps with the user having administrative rights.

2. Navigate to the project. Then click on "Settings" icon and select "Security" option.

<div align="center"><img src="../assets/TFS_Project_Security_Settings_Edit1.png" alt="" width="700"></div>

3. Select "Project Administration" group and select members.

4. Follow number 5 to 7 point of section Add User in Collection Administration Group to add a User or Service Principal in "Project Administration".

## Secret key & Certificate in Microsoft Entra (Azure Active Directory)

### Generate Secret key in Microsoft Entra (Azure Active Directory)

1. Log into Microsoft Entra (Azure Active Directory) with the administrative user.

2. Navigate to **Microsoft Entra Id** -> **Applications** and select application added as Service Principal in Azure DevOps collection -> **Certificates & secrets**.

3. Navigate to **Client secrets** tab and add a new client secret.

<div align="center"><img src="../assets/VSTS_SP_Secret.png" alt="" width="900"></div>

### Upload Certificate in Microsoft Entra (Azure Active Directory)

1. Log into Microsoft Entra (Azure Active Directory) with the administrative user.

2. Navigate to **Microsoft Entra Id** -> **Applications** and select application added as Service Principal in Azure DevOps collection -> **Certificates & secrets**.

3. Navigate to **Certificates** tab and upload a new certificate.

<div align="center"><img src="../assets/VSTS_SP_Certificate.png" alt="" width="700"></div>

## How to find Azure DevOps/Team Foundation Server's version

please follow given steps fo find Team Foundation/Azure DevOps Server version.

* Open **Team Foundation Server Administration Console**.
* You can see the Team Foundation Server instance version detila in right side of panel. Please refere given screenshot for reference.

<div align="center"><img src="../assets/TFS_Server_Version_Edit1.png" alt="" width="800"></div>

* In case of Azure DevOps Server (2025), you have to put the version as "2025" during system configuration.

## QTP MTM Test Extension Installation and Configuration

1. QtpMtmTestInstall.zip is bundled with the <code class="expression">space.vars.OIM</code> installation.
2. On <code class="expression">space.vars.OIM</code> installation machine, navigate to: `<OpsHub_Installation_Directory>\Other_Resources\Resources` and copy and extract QtpMtmTestInstall.zip to machine where QTP MTM Test Extension has to be installed (i.e. MTM Test Agent, MTM Test Controller, etc.).
3. For installation of QTP MTM Test Extension for MTM 2010 launch `Install QTP MTM Test Extension - MTM 2010.bat`.

> **Note**: Launch as Administrator

4. For installation of QTP MTM Test Extension for MTM 2012 launch `Install QTP MTM Test Extension - MTM 2012.bat`.

> **Note**: Launch as Administrator

## Test Storage File Configuration

1. Copy default.qtpmtm Test Storage file `QtpMtmTestInstall > QtpMtmTestExtension` directory into your Team Foundation Server source project.
2. Open default.qtpmtm Test Storage file in Notepad.
3. Provide the QTP Test Case Storage directory windows share path in the `default.qtpmtm` file in the first line. All the QTP Test available in the given directory will be discoverable by the QTP MTM Test Extension.
4. Save the default.qtpmtm file and check into the Team Foundation ServerProject.

### Azure DevOps Web Hook Support

Web Hooks provides functionality to trigger synchronization process on create/update of any workitem on Azure DevOps. This enables real-time synchronization of any changes made on Azure DevOps to any target system. For more details on Azure DevOps Web Hooks, please refer the following document link for configuring web hook:
[https://docs.microsoft.com/en-us/azure/devops/service-hooks/services/webhooks?view=azure-devops](https://docs.microsoft.com/en-us/azure/devops/service-hooks/services/webhooks?view=azure-devops)

<code class="expression">space.vars.OIM</code> supports the following workitem events:

* Work item created
* Work item updated
* Comments added to a work item

> **Note**: OpsHub supports web hook for Azure DevOps instance only.

While configuring web hook on Azure DevOps, provide URL in this pattern:
`http://[Opshub_Path]/OpsHubWS/ServiceHook/tfs` for sending Web Hook request to valid OpsHub instance. Provide the URL of OpsHub which is accessible from Visual Studio Team Services instance. Refer following figure for URL configuration of Web Hook for OpsHub Service.

<div align="center"><img src="../assets/TFS4.png" alt="" width="800"></div>

## Bypass Rule with User Impersonation

* If an integration is configured to Azure DevOps from any other system with 'Bypass Rule' option enabled, <code class="expression">space.vars.OIM</code> will consider the audit revision's author as the user on the basis of which impersonation is to be performed.
* Link impersonation will be supported between Azure DevOps systems. When two entities are linked then on Azure DevOps side, only one entity will contain actual linked added by user while on another entity link will be added by default integration user.
* Bypass rules also allow Azure DevOps system to write any data ( valid or invalid ) data into server. <code class="expression">space.vars.OIM</code> can create data on past dates as well by enabling this feature.
* In case of Current State Synchronization/ Reconciliation:
  * Fields and Attachments:
    * They will be impersonated with the **last changed by user** of source entity.
  * Comments:
    * They will be impersonated with the comment user of source entity

## Bypass Rule with Time Impersonation

* If an integration is configured to Azure DevOps from any other system with 'Bypass Rule' option enabled, <code class="expression">space.vars.OIM</code> will consider the audit revision's timestamp as the timestamp on the basis of which impersonation is to be performed.
* In case of Current State Synchronization/ Reconciliation:
  * Fields, Comments and Attachments will be impersonated with the **last changed time** of source entity.

## State Transitions known behavior

* For Team Foundation Server system, state transitions is performed implicitly by OIM using API, given no customization has been done for dependent fields of state transitions. If a user-defined field is configured as a dependent field for the state transition, then it would require configuring the state transitions using mapping XML.*

How to configure transitions XML using mapping? Refer this: [Transition Section (../integrate/mapping-configuration.md#attachments-comments-relationships-and-workflow-transition).

* Following is the example of a transition script for the Team Foundation Server:*

Particular field "customblock" is required in the end system when state is changed from 'Active' to 'Block', otherwise its hidden. Other dependent field(s) are system defined, for example 'Reasons' field. As the user-defined field configure for transition field, we must configure transitions in the mapping as shown below:

```xml
<FieldTransitions>
  <FieldTransition>
    <transitionName>transitionName 1</transitionName>
    <fromField>State</fromField>
    <toField>State</toField>
    <sourceValue/>
    <targetValue>Proposed</targetValue>
    <defaultTransition>true</defaultTransition>
  </FieldTransition>
  <FieldTransition>
    <transitionName>transitionName 2</transitionName>
    <fromField>State</fromField>
    <toField>State</toField>
    <sourceValue>Proposed</sourceValue>
    <targetValue>Active</targetValue>
    <dependentFields>
      <dependentField>
        <fieldName>Reason</fieldName>
        <possibleTargetValues>
          <possibleValue>Approved</possibleValue>
        </possibleTargetValues>
        <defaultValue>Approved</defaultValue>
      </dependentField>
    </dependentFields>
  </FieldTransition>
  <FieldTransition>
    <transitionName>transitionName 3</transitionName>
    <fromField>State</fromField>
    <toField>State</toField>
    <sourceValue>Active</sourceValue>
    <targetValue>Block</targetValue>
    <dependentFields>
      <dependentField>
        <fieldName>Reason</fieldName>
        <possibleTargetValues>
          <possibleValue>Fixed</possibleValue>
        </possibleTargetValues>
        <defaultValue>Fixed</defaultValue>
      </dependentField>
      <dependentField>
        <fieldName>customblock</fieldName>
        <possibleTargetValues>
        </possibleTargetValues>
      </dependentField>
    </dependentFields>
  </FieldTransition>
</FieldTransitions>
```

# Troubleshoot

## **Test Point does not exist failure**

* For detailed understanding of Test Point, please refer to [Test Point Advance Mapping Configuration](azure-devops.md#test-point-advance-mapping-configuration) section.
* Some possible scenarios that may cause this failure:
  1. **Test point is yet not synchronized in target system**
     * To resolve this issue do following. Let first TestCase then TestSuite sync with **Test-Case linkage** configuration prior to Test Run sync or failure retry. For synchronizing configuration/tester with **Test-Case linkage** advance mapping is required. For advance mapping, please refer [Test Point Advance Mapping Configuration](azure-devops.md#test-point-advance-mapping-configuration) section.
  2. **TestPoint is deleted from Target System**
     * TestPoint can be deleted with either of following ways:
       * TestCase Linkage will remove from TestSuite. In such case all TestPoint corresponds to that TestCase will deleted. For example, If we remove TestCase 81639 this will remove the first TestPoint shown in above screenshot. Whereas if we remove TestCase 81640 then it will remove both the TestPoints belong to TestCase 81640 i.e. 2nd and 3rd both TestPoints will removed.
       * Remove/change the configuration of particular TestPoint. For example, change the configuration for first TestPoint to Firefox instead Chrome, then it will create new TestPoint and remove old TestPoint.
       * Deleting the TestCase will remove all TestPoints corresponds to that TestCase.
       * Deleting the TestSuite itself will remove all TestPoints corresponds to that TestSuite.
     * In such cases the failure remains for Test Run until the required TestPoint not added back to TestSuite in target system.
  3. **TestCase can be added in Query-Based Suite or Requirement-Based suite after TestSuite synced in target system, or **Test-Case Linkage** configured after synchronization.**
     * Perform following steps to resolve failure due to this scenario:
       * Update the TestSuite of source end system for which failure is generated.
       * Execute the TestSuite Integration.
       * Once updates of TestSuite synced to target end system the retry then Test-Run failure.
