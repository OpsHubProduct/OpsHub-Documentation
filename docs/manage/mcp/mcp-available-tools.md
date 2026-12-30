---
if: >-
  visitor.claims.unsigned.product !== "OM4ADO" && visitor.claims.unsigned.product !== "OAM"
---

This page lists all tools exposed by the <code class="expression">space.vars.OIM</code> MCP server. Your AI assistant uses these tools to perform operations on your <code class="expression">space.vars.OIM</code> instance.

> **Note**: You do not invoke these tools directly. Your AI assistant selects and calls the appropriate tools based on your natural language prompt. This reference helps you understand what is available and what each tool does.

> **Note**: Delete operations are not supported via any MCP tool. See [Known Behaviours and Limitations](mcp-known-limitations.md) for details.

---

## How the tools are organized

There is one tool for each area, such as mappings or integrations. Each tool offers several **actions**, and the AI assistant selects one with the tool's `action` input. For example, the `mapping` tool has the actions `get` and `list`. This page writes such a call as `mapping` (`list`).

Reading and changing data are separate tools. The names of tools that make changes end with `_write`, for example `mapping_write`. All other tools only read data. If your MCP client asks for approval per tool, you can allow the read tools and keep the approval for the `_write` tools.

---

## Guide tool

The `guide` tool tells the AI assistant how to use the other tools. The AI assistant calls it before it performs create, update, or other complex operations.

| Tool | Action | Description |
|------|--------|-------------|
| `guide` | `plan` | Provides the steps for an operation, together with the structure of the input it needs. See the topics below. |
| `guide` | `schema` | Provides only the structure of the input for a given tool and action. |
| `guide` | `xslt_rules` | Provides the strict rules and constraints that the AI assistant must follow when generating or updating advanced XSLT used in field mappings. |
| `guide` | `xslt_utilities` | Provides the library of available utility method definitions that can be used within XSLT transformations for field mappings. |

The `plan` action covers these topics:

| Topic | Description |
|-------|-------------|
| `system` | Provides a step-by-step execution plan for system operations (create, update, list, get). Ensures the AI assistant gathers all required inputs before calling the system tools. |
| `mapping` | Provides a step-by-step execution plan for mapping operations (create, update, list, get, configure reconcile rules). Ensures field metadata, entity types, and transformation requirements are resolved before creating or updating a mapping. |
| `integration` | Provides a step-by-step execution plan for integration operations (create, update, list, get, activate, inactivate, execute). |
| `folder` | Provides a step-by-step execution plan for folder operations (create, update, list, get). |
| `schedule` | Provides a step-by-step execution plan for schedule operations (create, update, list, get). |
| `health_checkup` | Guides the AI assistant through a comprehensive multi-stage health checkup of the <code class="expression">space.vars.OIM</code> instance — covering integrations, systems, mappings, failures, and instance resource parameters. Produces a visual dashboard with colour-coded health status and prioritised recommendations. |
| `failure_resolution` | Guides the AI assistant through a structured diagnostic process to identify the root cause of integration failures. Covers integration configuration, mapping, system connectivity, and permissions, and produces a step-by-step resolution plan. |
| `reconciliation` | Provides a step-by-step execution plan for reconciliation operations (get, switch to reconcile mode, switch back to integration mode, change status, configure reconcile rules). Establishes the prerequisites a reconciliation needs and ensures the impact is stated to you before anything is changed. |
| `notification` | Provides a step-by-step execution plan for failure notification operations (create, update, get). Resolves the mail system and the notification conditions before a notification is configured. |
| `reporting` | Provides a step-by-step execution plan for reporting operations (sync report, usage export, metrics export). Distinguishes *answering a question* about synchronised data from *producing a file*, so that a question is answered from sync data rather than by generating a report. |

---

## System tools

| Tool | Action | Description |
|------|--------|-------------|
| `system` | `list_types` | Lists all supported system types available in <code class="expression">space.vars.OIM</code> with their system type IDs. Supports search by system name and pagination. |
| `system` | `get_type_template` | Retrieves the required fields and configuration template for a given system type. Used by the AI assistant to understand what inputs are needed before creating or updating a system. |
| `system` | `list` | Lists all systems configured in the <code class="expression">space.vars.OIM</code> instance with search, filter, and sort capabilities. |
| `system` | `get` | Retrieves full details of a specific system by its ID. |
| `system_write` | `create` | Creates a new system (endpoint) in <code class="expression">space.vars.OIM</code>. |
| `system_write` | `update` | Updates an existing system's configuration by its ID. |

---

## Metadata tools

The `metadata` tool retrieves structural information about systems — such as available projects, entity types, fields, and lookup values. The AI assistant uses it when building or validating mappings and integrations. It also provides the details of the <code class="expression">space.vars.OIM</code> instance.

| Tool | Action | Description |
|------|--------|-------------|
| `metadata` | `projects` | Retrieves the list of projects available in a specific system. |
| `metadata` | `entities` | Retrieves the list of entity types (e.g., issues, defects, stories) available for a given system and project. |
| `metadata` | `fields` | Retrieves field metadata for a given system and entity type, including field names, types, and whether they are required or read-only. |
| `metadata` | `lookup_values` | Retrieves the allowed values for a specific lookup-type field in a system (e.g., status values, priority values). |
| `metadata` | `complex_fields` | Retrieves internal metadata for complex field types — comments, links, and attachments — for both systems in a mapping. Used to configure advanced field-level transformations. |
| `metadata` | `comment_xslt` | Retrieves the advanced XSLT transformation scripts for comment field mapping, including user mention, entity mention, and comment XSLT scripts. Called after a base mapping is created when comment field mapping requires advanced configuration. |
| `metadata` | `workflows` | Lists all workflows available in the instance with search, filter, and sort capabilities. Workflows can be referenced when configuring integration settings. |
| `metadata` | `advanced_config` | Retrieves all advanced configuration settings available for a given integration and direction — including override parameters for read/write operations and criteria configuration. |
| `metadata` | `oim_system` | Retrieves complete details about the <code class="expression">space.vars.OIM</code> instance — including OS, heap memory usage, disk space, database connection pool utilisation, HTTP thread pool usage, active thread count, log folder size, and global log level. Used during health checkup to assess instance resource health. |

---

## Mapping tools

| Tool | Action | Description |
|------|--------|-------------|
| `mapping` | `list` | Lists all mappings configured in the instance with search, filter, and sort capabilities. Returns a summary of each mapping: its systems, projects, entity types, direction, folder, and number of mapped fields. |
| `mapping` | `get` | Retrieves a specific mapping by its ID. Each field mapping is listed with the names of its settings. The assistant can request all settings, including value mappings and transformation rules, for selected fields or for the whole mapping. |
| `mapping_write` | `create` | Creates a new mapping between two entity types. |
| `mapping_write` | `update` | Updates an existing mapping by its ID. The assistant sends only the changes, and all other settings of the mapping stay as they are. The systems of a mapping cannot be changed. |

---

## Integration tools

| Tool | Action | Description |
|------|--------|-------------|
| `integration` | `list` | Lists all integrations configured in the instance with search, filter, and sort capabilities. |
| `integration` | `get` | Retrieves the full configuration of a specific integration by its ID, including project pairs, entity pairs, sync directions, and settings. |
| `integration_write` | `create` | Creates a new integration. |
| `integration_write` | `update` | Updates an existing integration by its ID. |
| `integration_write` | `activate` | Enables one or more integrations for scheduled sync. |
| `integration_write` | `inactivate` | Disables one or more integrations. |
| `integration_write` | `execute` | Triggers an immediate on-demand sync cycle for one or more integrations. |

---

## Folder tools

| Tool | Action | Description |
|------|--------|-------------|
| `folder` | `list` | Lists all folders in the instance with search, filter, and sort capabilities. |
| `folder` | `get` | Retrieves details of a specific folder by its ID. |
| `folder_write` | `create` | Creates a new folder. The parent folder must exist. |
| `folder_write` | `update` | Updates an existing folder by its ID. |

---

## Schedule tools

| Tool | Action | Description |
|------|--------|-------------|
| `schedule` | `list` | Lists all schedules configured in the instance. Supports filtering by schedule type, status, and name. |
| `schedule` | `get` | Retrieves details of a specific schedule by its ID, including type, configuration, status, and next execution time. |
| `schedule_write` | `create` | Creates a new schedule for automating integration execution. |
| `schedule_write` | `update` | Updates an existing schedule by its ID. |

---

## Failure tools

| Tool | Action | Description |
|------|--------|-------------|
| `failure` | `list_global` | Lists global failures across all integrations with search, filter, and sort capabilities. Global failures indicate errors that stopped an entire integration cycle. |
| `failure` | `get_global` | Retrieves full details of a specific global failure by its ID, including the stack trace. |
| `failure` | `list_processing` | Lists processing failures with search, filter, and sort capabilities. Processing failures are record-level failures where a specific item failed to sync. |
| `failure` | `get_processing` | Retrieves full details of a specific processing failure by its ID. Can optionally include dependent failure records. |
| `failure_write` | `retry` | Retries one or more processing failures, re-queuing the failed records for synchronization. |

---

## Failure notification tools

Failure notifications email a configured set of recipients when an integration starts failing. Each integration can have its own notification, sent through a mail system that's configured in <code class="expression">space.vars.OIM</code>.

| Tool | Action | Description |
|------|--------|-------------|
| `notification` | `get` | Retrieves the failure notification configured for an integration. An integration with no notification configured is returned as is. |
| `notification_write` | `create` | Creates a failure notification for an integration, covering the recipients, the failure conditions, and the directions the notification applies to. |
| `notification_write` | `update` | Updates the failure notification configured for an integration. |

> **Note**: Updating a notification replaces its configuration rather than merging into it. The AI assistant reads the existing configuration first so that recipients and conditions that were not mentioned are carried forward. It's still a good idea to double-check the final recipient list when the assistant presents it.

> **Note**: Deleting a failure notification is not supported via MCP.

---

## Reconciliation tools

| Tool | Action | Description |
|------|--------|-------------|
| `reconciliation` | `get` | Retrieves the reconciliation details for an integration group, including the entity pairs configured for reconciliation and their current state. |
| `reconciliation_write` | `reconcile_mode` | Switches integrations into reconciliation mode. The integration must be inactive, reconcile rules must already be configured on the field mappings of the entity pairs, and a reconciliation workflow must exist. |
| `reconciliation_write` | `integration_mode` | Switches integrations back to normal synchronisation. This stops any reconciliation currently in progress. |
| `reconciliation_write` | `update_status` | Changes the status of one or more reconciliations - including activating a reconciliation so that it starts running. |

> **Note**: Switching an integration into reconciliation mode stops its synchronisation normally until it is switched back. Reconciliation also covers comments, attachments, and links where these are configured on the mapping in addition to the mapped fields.

> **Note**: Moving a reconciliation to **EXPIRED** cannot be undone.

> **Note**: Reconcile rules are configured on the **mapping**, not on the reconciliation. 

---

## Reporting tools

The `reporting` tool answers questions about what has synchronised, and produces the usage and metrics reports as downloadable files.

| Tool | Action | Description |
|------|--------|-------------|
| `reporting` | `sync_report_list` | Retrieves synchronised entity information with search, filter, and sort capabilities. Each record pairs a source entity with its target entity and carries both IDs, both entity types, both project names, both sync states, the last read and last processed times, and the failure count. Use this to answer questions such as how many items have synced, which entity maps to which, whether an entity was deleted, and what synced over a given period. |
| `reporting` | `chart_filter_values` | Retrieves the filter values available for metrics reporting - the systems, projects, and entity types that can be filtered on. Called before exporting the metrics report to discover valid filter values. |
| `reporting` | `export_usage` | Exports the usage report. By default, returns a ZIP file containing the last-six-months and last-one-year usage workbooks. Takes an optional `months` input (a whole number from 1 to 12) to return only the usage workbook for the last N months, as a single spreadsheet file. See [Usage Report Manual](../advanced-utilities/usage-reports.md#report-period) for the period each report covers. |
| `reporting` | `export_chart` | Exports the metrics report as a spreadsheet file, for the supplied filters. |

> **Note**: The two export actions return a **file to download, rather than data the AI assistant can read**. So if a question about synchronised data is asked, the assistant will typically answer it using `sync_report_list` instead of generating a report and trying to read it.

> **Note**: How a returned file is presented depends on your MCP client. See [Receiving exported files](#receiving-exported-files) below.

---

## Receiving exported files

The usage and metrics reports are returned over MCP as file content. MCP clients differ in how they present a returned file, so each export is returned in more than one form and your client uses whichever it supports:

| Form | What it is |
|------|------------|
| Text summary | The file name, type, and size, stated in the assistant's reply. Every client shows this. |
| Download link | A link to the equivalent <code class="expression">space.vars.OIM</code> REST endpoint, provided where the report is reachable through one. Available for the usage report. |
| Attached file | The file content itself, attached to the tool result. |

> **Note**: An export above the size limit supported over MCP is refused with a message rather than truncated. Narrow the filters, or take the report from the <code class="expression">space.vars.OIM</code> UI.
