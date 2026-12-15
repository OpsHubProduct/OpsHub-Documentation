{% if "OM4ADO" !== visitor.claims.unsigned.product && "OAM" !== visitor.claims.unsigned.product %}

# New Connectors

## Atlassian Bamboo

* Supported Version: 12.1.8 (Data Center)
* Supported Entities: Deployment Result
* Please refer to [Bamboo documentation](../connectors/bamboo.md) for more details.

# Enhancements

## Jira

* Updated Jira naming and logo to comply with [Atlassian Trademark Guidelines](https://www.atlassian.com/legal/trademark).
* Added support for converting Atlassian Document Format (ADF) tables in the description to HTML when Jira is the source, so table formatting is preserved in the target.

## Jira Zephyr Scale

* Improved sync performance by moving from non-timestamp-based polling to current-state sync. Only new and updated work items are now fetched instead of all work items, which reduces sync time for large projects, and updates are now processed in under 5 minutes.

## IBM Engineering DOORS Next

* Added support for syncing links of both module-level requirements and their base artifacts, giving complete traceability.

## IBM Engineering Test Management

* Improved change detection when ETM is the source. Only the entity ID and the required fields are now fetched, which reduces load on the ETM server.

## Aras Innovator

* Added support for OAuth authentication.

# Major Bug Fixes

## Common

* Updates to Test Case Results containing step-level attachments are now processed successfully without the error `OH-Connector-0004: Inconsistent datatype for old and new value for field OHAttachments`.
* Addressed intermittent synchronization failures (EOF, Broken Pipe, and CommunicationsException errors) caused by stale database connections in OIM deployments on MySQL.
* Descriptions and comments containing inline images are now synchronized successfully when their content exceeds the text length limit of the target system.

## Jira Zephyr Scale

* Updated the URL format of Remote Links for Test Cases following the Jira plugin upgrade, ensuring valid Remote Links.

## IBM Engineering DOORS Next

* Corrected an issue where inline images synchronized to DOORS Next appeared as alt text instead of rendering correctly.

## IBM Engineering Test Management

* Fixed a global failure during synchronization of Test Case Results when the Tested By field contained multiple users.
* Fixed the synchronization of hyperlinks in ETM rich-text fields. Hyperlinks are synchronized as links to the original pages instead of as file attachments, so users can open the linked content directly from the target system.
* Corrected an issue where Test Cases were linked to all Test Suites in the project instead of only their parent Test Suites.
* Fixed the incorrect Run On date displayed in the target system for Test Suite Execution Records.

{% endif %}

{% if "OM4ADO" === visitor.claims.unsigned.product %}

No product-specific updates in this release.

{% endif %}