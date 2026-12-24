{% if "OM4ADO" !== visitor.claims.unsigned.product && "OAM" !== visitor.claims.unsigned.product %}

# New Entities

* IBM Engineering DOORS Next: Diagram Artifact Format

# Enhancements

## Azure DevOps Server/Services

* Added support for synchronizing work item rank/hierarchy between Azure DevOps and other [supported systems](../integrate/configure-integrations/mapping-configuration.md#supported-connectors).
    * Please refer to [Azure DevOps Rank](../connectors/azure-devops.md#rank) for more details.

## Jira Zephyr Scale

* Added support for synchronizing attachments for Test Cases, Test Cycles, Test Plans, Test Executions, and their steps.
* Added support for synchronizing issue links in Execution Steps and web links in Test Cases, Test Cycles, and Test Plans.

## Jira Xray

* Added support for synchronizing dataset parameters in Jira Xray Cloud Tests.

## MBSE

* Added support for synchronizing comments.
* Added support for synchronizing elements based on a package's stereotypes. For example, syncing all elements from a package that contains the approved stereotype.
    * Please refer to the [Stereotype Grouping documentation](../mbse-sdk/metadata/stereotype-grouping.md) for more details.

# Major Bug Fixes

## Common

* Fixed an issue where processing was delayed in integrations with a large number of failed events when users deleted failures from the OIM UI while the integration was active.
* Fixed an issue where purging integration data failed when an integration contained more than 50 synchronized entities and rank synchronization was enabled.
* Fixed an issue where retrying a failed event after an entity was moved to another project through a separate integration could result in duplicate records in the target system during bidirectional synchronization.

## Enterprise Architect

* Improved EA Services stability to prevent integrations from becoming unresponsive and failing to load, and to reduce the need for manual service restarts.

## Aha

* Fixed a global failure where entity synchronization failed when a mapped custom table field contained records from workspaces the integration user could not access.
* Fixed an issue where history synchronization failed with a **ClassCastException** for Initiatives converted from Epics or Features when their history contained changes to fields unsupported by Initiatives (such as tags).

## ReadyOne

* Fixed an issue where integrations configured for a specific Requirement classification also synchronized items belonging to other classifications.
    * For example, when an integration was configured for Requirement (Process), updates to Requirement (Hardware) items in the same project were also picked up during polling and synchronized to the target system.

## Jira

* Fixed an issue where newly created Jira Cloud issues with an empty text field configured as the End System storage field were skipped during synchronization.
    * For example, when Description was configured as the storage field for End System criteria in OIM and the criteria were set to Priority = Highest, a newly created issue with Priority set to Highest and an empty Description was not synchronized.

## Jira Xray

* Fixed an issue where valid link types, such as Preconditions, Test Executions, Test Sets, and Test Plans, were missing from the relationship mapping configuration for Xray entities in Jira Data Center.

# Documentation

## Salesforce

* Updated the documentation with steps to configure OAuth authentication using an External Client App.
    * Please refer to [Salesforce Documentation](../connectors/salesforce.md#steps-to-enable-oauth-settings-in-salesforce) for more details.

{% endif %}


{% if "OM4ADO" === visitor.claims.unsigned.product %}

No product-specific updates in this release.

{% endif %}