# Advance Mapping Utility

## Overview
* This Advance Utility is useful when user want some customization in default xslt or user have some specific requirement. For acheiving those requirement <code class="expression">space.vars.OIM</code> provides some Utilities which handle some custom requirement.

## Common placeholder and its value

<p align="center">

| **Placeholder**   | **Value**                        | **Description** |
|:-----------------:|:--------------------------------:|-----------------|
| `<<Workflow Id>>`   | $workflowId                      | if workflowId is required for any utility pass it as $workflowId, it is always available in mapping xml. |
| `<<System Id>>`     | $sourceSystemId or $targetSystemId | If the requirement is to have the value for the source system then set this as '$sourceSystemId' and if the requirement is to have the value for the target system then set the value as '$targetSystemId'. |

</p>

## Utilities

### Get Field Value of Entity
* **Overview:** This Utility will help to fetch value of any field of specific entity.  
* **Utility Definition:**  
  ```code
  getEntityFieldValue(WorkflowId, SystemId, ProjectValue, EntityType, EntityId, FieldInternalName)
  ```
* This utility can be used in the advance xslt in this manner:  

  ```xml
  <xsl:value-of select="utils:getEntityFieldValue(<<Workflow Id>>,<<System Id>>,<<Project Value>>,<<Entity Internal Name>>,<<Entity Id>>,<<Internal Field Name>>)"/>
  ```
*How to set the placeholders:*  
- `<Workflow Id>`: refer [Common placeholder and its value](#common-placeholder-and-its-value) section.  
- `<System Id>`: refer [Common placeholder and its value](#common-placeholder-and-its-value) section.  
- `<Project Value>`: Pass project's value if required else pass null.  
- `<Entity Internal Name>`: Pass internal name for the entity.  
- `<Entity Id>`: Pass internal id of specific entity for fetching particular field's value.  
- `<Internal Field Name>`: Pass field's internal name for fetching value of it.  

---

### Get Matching Lookup Value of Target from Source

- **Overview:** This Utility will help to find matching lookup value from system by giving regular expression.  
- **Utility Definition:**  
  ```text
  getMatchingLookupValue(WorkflowId, SystemId, projectValue, EntityType, RegexExpression, isRegexOnInternalValue, isThrowErrorOnMultipleMatch, isRefreshOnCacheMiss)
  ```
* This utility can be used in advance xslt in this manner:  

```xml
<xsl:value-of select="utils:getMatchingLookupValue(<<Workflow Id>>,$targetSystemId,<<Project Value>>,<<Internal Field Name>>,<<RegexExpression>>,<<Regex on Internal Value>>,<<Throw Error On Multiple Match>>,<<Refresh On Cache Missing>>)"/>
```
*How to set the placeholders:*  
- `<<Workflow Id>>`: refer [Common placeholder and its value](#common-placeholder-and-its-value) section.  
- `<<Project Value>>`: Pass project's value if required else pass null.  
- `<<Internal Field Name>>`: Pass field's internal name for fetching value of it.  
- `<<RegexExpression>>`: Here, the user can pass a valid regular expression. If user wants to map the lookup values in such a way that it fetches the value which ends with field value of source entity, then pass `concat('.*','<<Searched value>>')`.  
- `<<Regex On Internal Value>>`: Pass this as `'true'`, if user wants to search value on basis of internal value of lookup, else pass `'false'` which will search on the basis of display value of lookup.  
- `<<Throw Error On Multiple Match>>`: Pass this as `'true'`, if user wants to throw error if multiple match are found for given expression, else pass `'false'` which will throw error in case there are multiple lookups with the same value found.  
- `<<Refresh On Cache Miss>>`: <code class="expression">space.vars.OIM</code> maintains cache for lookups to decrease the number of times API is called for the end system. If the user passes the value as `'true'`, <code class="expression">space.vars.OIM</code> will reload the cache if a lookup with a certain value is not found. If this is passed as `'false'`, <code class="expression">space.vars.OIM</code> will always refer the cache and will not reload the cache if a certain matching lookup is not found.  

---

### Get Values from a JSON Field

- **Overview:** This utility searches for a given key at every level of the JSON structure and returns the distinct values associated with that key.  
- **Utility Definition:**  
  ```text
  getJsonValues(json, key)
  ```
* This utility can be used in advance xslt in this manner:  

```xml
<xsl:for-each select="utils:getJsonValues(<<JSON>>,<<Key>>)">
  <!-- "." is the current value -->
</xsl:for-each>
```
*How to set the placeholders:*  
- `<<JSON>>`: Pass the field value that contains the JSON text. It can be a JSON object or a JSON list.  
- `<<Key>>`: Pass the name of the key whose values are required. The name must match exactly, including upper and lower case.  

---

### Replace Values in a JSON Field

- **Overview:** This utility replaces the values of a given key in a JSON field and returns the updated JSON. The key is searched at every level, and the rest of the JSON is not changed. Use it when a name inside a JSON field is different in the source and target systems.  
- **Utility Definition:**  
  ```text
  mapJsonValues(json, key, map)
  ```
* This utility can be used in advance xslt in this manner:  

```xml
<xsl:value-of select="utils:mapJsonValues(<<JSON>>,<<Key>>,<<Map>>)"/>
```
*How to set the placeholders:*  
- `<<JSON>>`: Pass the field value that contains the JSON text. It can be a JSON object or a JSON list.  
- `<<Key>>`: Pass the name of the key whose values need to be replaced. All the matching keys in the JSON are updated, so use a key that is specific to the data you want to change.  
- `<<Map>>`: Pass the source to target values as a JSON object, for example `{"Prod-Deploy":"Prod-Deploy-New"}`. A value that is not in the map, or is mapped to blank, is kept as it is.  

#### Example: Map Names in Azure DevOps Pipeline Fields

For example, this utility can be used for the Azure DevOps Release Pipeline and Build Pipeline entities. These pipelines refer to items, such as deployment groups and secure files, that must already exist in the target project. <code class="expression">space.vars.OIM</code> finds these items in the target by their name. If an item has a different name in the target, replace its name in the advanced mapping of the field that contains it. The following table lists the field and the key for each item:

| **Entity**       | **Field**       | **Item**         | **Key**                                              |
|------------------|-----------------|------------------|------------------------------------------------------|
| Release Pipeline | Stages          | Deployment Group | `OH_DEPLOYMENT_GROUP_NAME`                           |
| Release Pipeline | Stages          | Secure File      | Input name of the task, for example `secureFile`     |
| Release Pipeline | Artifacts       | Feed             | `OH_FEED_NAME`                                       |
| Release Pipeline | Artifacts       | Package          | `name`                                               |
| Release Pipeline | Artifacts       | Git Repository   | `OH_REPO_NAME`                                       |
| Release Pipeline | Triggers        | Git Repository   | `OH_REPO_NAME`                                       |
| Build Pipeline   | process         | Secure File      | `OH_name`                                            |
| Build Pipeline   | Repository name | Git Repository   | Not required, as the field contains only the name    |

* **Secure File in Stages:** The key depends on the task that uses the secure file. The supported keys are `secureFile`, `certSecureFile`, `provProfileSecureFile`, `keystoreFile`, `sshKeySecureFile`, `caCert`, `certificate` and `privatekey`. If your stages use more than one of these keys, replace the values for each key.
* **Git Repository in a Release Pipeline:** If the repository is used in both **Artifacts** and **Triggers**, configure the same mapping in both the fields.
* **Package:** The key `name` is also used for other data in **Artifacts**, such as the project and the branch. Do not replace all the values of this key. Pass a map with only the package names, for example `'{&quot;abc-package&quot;:&quot;abc-package_target&quot;}'`. Any other `name` with the same value as a package name will also be replaced.
* **Secure File in process:** The key `OH_name` is also used for task groups. If the Build Pipeline uses task groups, pass a map with only the secure file names.

#### Example: Map Deployment Groups of a Release Pipeline

In this example, each deployment group in the target project has the same name as in the source, with `_target` added at the end. For example, `Prod-Deploy` in the source is `Prod-Deploy_target` in the target.

Open the advanced mapping of the **Stages** field and configure it as given below. Refer to [View/Edit XSLT Configurations options](mapping-configuration.md#view-edit-xslt-configurations-options).

```xml
<Stages xmlns:xsl="http://www.w3.org/1999/XSL/Transform" xmlns:utils="http://com.opshub.eai.core.utility.OIMCoreUtility">
  <xsl:variable name="stages" select="string(SourceXML/updatedFields/Property/Stages)"/>
  <!-- Build the map: {"Prod-Deploy":"Prod-Deploy_target", ...} -->
  <xsl:variable name="groupMap">
    <xsl:text>{</xsl:text>
    <xsl:for-each select="utils:getJsonValues($stages,'OH_DEPLOYMENT_GROUP_NAME')">
      <xsl:if test="position() != 1">,</xsl:if>
      <xsl:value-of select="concat('&quot;',string(.),'&quot;:&quot;',string(.),'_target&quot;')"/>
    </xsl:for-each>
    <xsl:text>}</xsl:text>
  </xsl:variable>
  <!-- Replace the names in Stages -->
  <xsl:value-of select="utils:mapJsonValues($stages,'OH_DEPLOYMENT_GROUP_NAME',string($groupMap))"/>
</Stages>
```

> **Note**: If a name contains a double quote (`"`) or a backslash (`\`), escape it with a backslash so that the map remains a valid JSON.

To map any other item from the [table](#example-map-names-in-azure-devops-pipeline-fields), use the same mapping with the field name and the key of that item. For **Package** and **Secure File in process**, refer to the points given below the table.

#### Example: Map the Git Repository of a Build Pipeline

The **Repository name** field contains only the repository name and not a JSON, so the utilities are not required. If the repository in the target has `_target` added at the end of its name, configure the advanced mapping as given below:

```xml
<{fieldvalue} xmlns:xsl="http://www.w3.org/1999/XSL/Transform">
  <xsl:value-of select="concat(SourceXML/updatedFields/Property/{fieldvalue},'_target')"/>
</{fieldvalue}>
```

The `{fieldvalue}` should be replaced with the element name shown in the advanced mapping of the **Repository name** field.

If the repository belongs to a different project than the Build Pipeline, the value of the field is in the format `<repository name>/crossProjectRepo/<project name>`. In this case, change only the repository name and keep the rest of the value as it is.
