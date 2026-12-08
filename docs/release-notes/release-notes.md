{% if "OM4ADO" !== visitor.claims.unsigned.product && "OAM" !== visitor.claims.unsigned.product %}

# New Versions

* Jira Xray Cloud: 16.29.0

# Enhancements

## Aras Innovator

* Enhanced the Aras connector to enable integration without requiring the OpsHub Aras Service or proxy.
    * In certain cases where the OpsHub Aras Service is required, refer to [Hosting the OpsHub Aras Service](../connectors/aras.md#hosting-opshub-aras-service).
* Enhanced the Aras connector to support synchronizing relationships in both directions, from base entities to linked entities and vice versa, enabling end-to-end traceability.
    * For details, refer to [Reverse Linkage section](../connectors/aras.md#known-behaviors).

## qTest

* Enhanced the qTest connector to support synchronizing history/audits to rich-text or comment fields in target systems, allowing users to preserve change history even when the target system does not support audit history.

# Major Bug Fixes

## Common

* Resolved an issue where synchronization failures caused by failed updates in the opposite direction were not displayed or available for retry.
* Resolved an issue where reconciliation failed when an entity mentioned in another entity’s rich-text field was purged, synchronized again, and the referencing entity was subsequently reconciled.

## Azure DevOps Server/Services

* Resolved an issue where Test Step data was not synchronized correctly during reconciliation, causing the corresponding target field to be cleared.
* Resolved an issue where synchronization failed with the global error `AzureDevOps-0180: Not able to execute query` when more than 20,000 work items were updated through bulk update.
* Resolved an issue where Test Plans were synchronized with incorrect states when the configured initial state was not supported during Test Plan creation (i.e., states other than **Active** and **Inactive**).

## IBM Engineering Workflow Management

* Resolved an issue where user mentions were synchronized as plain text instead of actual user mentions when EWM was the source and a mention was followed by punctuation such as a period, exclamation mark, or question mark.

## IBM Engineering Test Management

* Resolved an issue where synchronization failed with an unknown identity error when ETM was the source and entities referenced users beyond the first 50 users returned.
* Resolved an issue where polling failed with the global error `Maximum attribute size limit (524288) exceeded` when entities contained inline images larger than 512 KB.

## IBM Engineering Requirements Management DOORS Next

* Resolved an issue where configuring Remote ID during current-state synchronization populated the Remote ID field with the artifact's internal ID instead of its display ID.

## Jira

* Resolved an issue where inline images in comments or fields were duplicated during reconciliation after work items were migrated to another Jira instance using any other migration/integration tool.
* Resolved an issue where entities skipped because no matching target entity was found were incorrectly assigned Remote IDs and Remote URLs when the **Skip if no target entity is found** option was enabled in Target Lookup.

## Jira Zephyr

* Resolved an issue where Test Execution synchronization failed with `OH-JIRA-0711: Test and Test Cycle links needs to be configured to synchronize Test Execution` when Entity Type mapping was not configured in the relationship configuration.

## Jama

* Resolved an issue where adding links to Test Runs for Test Cycles or other entities intermittently failed during initial synchronization because the links already existed in Jama.

## ServiceNow

* Resolved an issue where records could be skipped during polling when multiple records had the same update timestamp, particularly during bulk updates.

## Codebeamer

* Resolved an issue where moving requirements between trackers or projects could create duplicate entities in the target instead of updating existing ones when Codebeamer was the source and its system version was configured in a two-part format (e.g., 2.2).

## MSDynamics

* Resolved an issue where synchronization to Microsoft Dynamics was delayed when source lookup fields referenced tables containing more than 5,000 records.
* Resolved an issue where synchronizing Note attachments could cause `Connection pool shut down` errors, disrupting synchronization across integrations.

# Documentation

* Updated the [Supported connectors](../supported-connectors/systems-supported-oim.md) documentation to include the Sync Mode (History Based, Current State, or Non-Timestamp) for all connectors and entity types.

{% endif %}

{% if "OM4ADO" === visitor.claims.unsigned.product %}

No product-specific updates in this release.

{% endif %}