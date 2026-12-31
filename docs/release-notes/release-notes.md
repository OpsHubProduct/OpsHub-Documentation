{% if "OM4ADO" !== visitor.claims.unsigned.product && "OAM" !== visitor.claims.unsigned.product %}

# New Versions

* Jira Xray Data Center: 8.6.3

# New Entities

* Jira Xray (Cloud and Data Center): Test Repository Folder

# Enhancements

## Common

* Added support for synchronizing Remote Links as External Links without requiring additional fields.
    * Please refer to [Sync Remote Entity as an External Link](../integrate/integration-configuration.md#sync-remote-entity-link-as-an-external-link) for more details.

## GitHub

* Reduced GitHub API calls for repository and commit information by approximately 38%.

## MBSE

* Added support for bidirectional synchronization of entity mentions.

## qTest

* Enhanced the Test Log entity to support Test Step Results, and added support for the Parameter Values and Test Case Steps fields in the Test Run entity.
    * Please refer to the [Test Log documentation](../connectors/tricentis-qTest.md#test-log) for more details.

## ReadyOne

* Added a base Requirement entity type to support synchronizing Requirements across different classifications through a single integration.
    * Please refer to [Requirement Entity Type Synchronization](../connectors/readyone.md#known-behaviors) for more details.

## ServiceNow

* Enhanced Delete sync performance when processing large numbers of entities.

# Major Bug Fixes

## Common

* Fixed an issue where reconciliation ignored target lookup settings at the integration level and created or updated entities even when configured to **Skip the event** if the target entity is not found.

## Aha

* Fixed an issue where active integrations encountered a global failure with a `NullPointerException` after upgrading to OIM version 7.226 or later, when a lookup field from another system was mapped to the **--None--** field in Aha!.

## HubSpot

* Fixed an issue where synchronization failed for entity types with a large number of fields, resulting in an `HTTP 431` error.

## IBM Engineering Test Management

* Fixed an issue where the Description and Expected values of Entry Criteria and Exit Criteria from Test Plans were not synchronized to the target system.
* Fixed an issue where attachments of cloned work items across projects were skipped during synchronization to the target system.

## ReadyOne

* Fixed an issue where links between Requirements belonging to different classifications were not synchronized.

{% endif %}

{% if "OM4ADO" === visitor.claims.unsigned.product %}

# Enhancements

* Added support for migrating deployment groups with different names in the target project.
    * Please refer to [Release Pipeline known limitations and behavior](../.gitbook/includes/tfs-release-pipeline-known-limitations-behavior.md) for more details.

{% endif %}