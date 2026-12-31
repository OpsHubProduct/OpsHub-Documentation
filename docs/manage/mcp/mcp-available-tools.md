---
if: >-
  visitor.claims.unsigned.product !== "OM4ADO" && visitor.claims.unsigned.product !== "OAM"
---

This page lists all tools exposed by the <code class="expression">space.vars.OIM</code> MCP server. Your AI assistant uses these tools to perform operations on your <code class="expression">space.vars.OIM</code> instance.

> **Note**: You do not invoke these tools directly. Your AI assistant selects and calls the appropriate tools based on your natural language prompt. This reference helps you understand what is available and what each tool does.

> **Note**: Delete operations are not supported via any MCP tool. See [Known Behaviours and Limitations](mcp-known-limitations.md) for details.

---

## How the tools are organized

There is one tool for each functionality, such as mappings or integrations. Each tool offers several **actions**, and the AI assistant selects one with the tool's `action` input. For example, the `mapping` tool has the actions `get` and `list`. This page writes such a call as `mapping` (`list`).

Reading and changing data are separate tools. The names of tools that make changes end with `_write`, for example `mapping_write`. All other tools only read data. If your MCP client asks for approval per tool, you can allow the read tools and keep the approval for the `_write` tools.

---

## Guide tool

The `guide` tool tells the AI assistant how to use the other tools. The AI assistant calls it before it performs create, update, or other complex operations.

<table>
  <thead>
    <tr>
      <th width="80">Tool</th>
      <th width="150">Action</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>guide</code></td>
      <td><code>plan</code></td>
      <td>Provides the steps for an operation, together with the structure of the input it needs. See the topics below.</td>
    </tr>
    <tr>
      <td><code>guide</code></td>
      <td><code>schema</code></td>
      <td>Provides only the structure of the input for a given tool and action.</td>
    </tr>
    <tr>
      <td><code>guide</code></td>
      <td><code>xslt_rules</code></td>
      <td>Provides the strict rules and constraints that the AI assistant must follow when generating or updating advanced XSLT used in field mappings.</td>
    </tr>
    <tr>
      <td><code>guide</code></td>
      <td><code>xslt_utilities</code></td>
      <td>Provides the library of available utility method definitions that can be used within XSLT transformations for field mappings.</td>
    </tr>
  </tbody>
</table>

The `plan` action covers these topics:

<table>
  <thead>
    <tr>
      <th width="190">Topic</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>system</code></td>
      <td>Provides a step-by-step execution plan for system operations (create, update, list, get). Ensures the AI assistant gathers all required inputs before calling the system tools.</td>
    </tr>
    <tr>
      <td><code>mapping</code></td>
      <td>Provides a step-by-step execution plan for mapping operations (create, update, list, get, configure reconcile rules). Ensures field metadata, entity types, and transformation requirements are resolved before creating or updating a mapping.</td>
    </tr>
    <tr>
      <td><code>integration</code></td>
      <td>Provides a step-by-step execution plan for integration operations (create, update, list, get, activate, inactivate, execute).</td>
    </tr>
    <tr>
      <td><code>folder</code></td>
      <td>Provides a step-by-step execution plan for folder operations (create, update, list, get).</td>
    </tr>
    <tr>
      <td><code>schedule</code></td>
      <td>Provides a step-by-step execution plan for schedule operations (create, update, list, get).</td>
    </tr>
    <tr>
      <td><code>health_checkup</code></td>
      <td>Guides the AI assistant through a comprehensive multi-stage health checkup of the <code class="expression">space.vars.OIM</code> instance — covering integrations, systems, mappings, failures, and instance resource parameters. Produces a visual dashboard with colour-coded health status and prioritised recommendations.</td>
    </tr>
    <tr>
      <td><code>failure_resolution</code></td>
      <td>Guides the AI assistant through a structured diagnostic process to identify the root cause of integration failures. Covers integration configuration, mapping, system connectivity, and permissions, and produces a step-by-step resolution plan.</td>
    </tr>
    <tr>
      <td><code>reconciliation</code></td>
      <td>Provides a step-by-step execution plan for reconciliation operations (get, switch to reconcile mode, switch back to integration mode, change status, configure reconcile rules). Establishes the prerequisites a reconciliation needs and ensures the impact is stated to you before anything is changed.</td>
    </tr>
    <tr>
      <td><code>notification</code></td>
      <td>Provides a step-by-step execution plan for failure notification operations (create, update, get). Resolves the mail system and the notification conditions before a notification is configured.</td>
    </tr>
    <tr>
      <td><code>reporting</code></td>
      <td>Provides a step-by-step execution plan for reporting operations (sync report, usage export, metrics export). Distinguishes <em>answering a question</em> about synchronised data from <em>producing a file</em>, so that a question is answered from sync data rather than by generating a report.</td>
    </tr>
  </tbody>
</table>

---

## System tools

<table>
  <thead>
    <tr>
      <th width="140">Tool</th>
      <th width="180">Action</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>system</code></td>
      <td><code>list_types</code></td>
      <td>Lists all supported system types available in <code class="expression">space.vars.OIM</code> with their system type IDs. Supports search by system name and pagination.</td>
    </tr>
    <tr>
      <td><code>system</code></td>
      <td><code>get_type_template</code></td>
      <td>Retrieves the required fields and configuration template for a given system type. Used by the AI assistant to understand what inputs are needed before creating or updating a system.</td>
    </tr>
    <tr>
      <td><code>system</code></td>
      <td><code>list</code></td>
      <td>Lists all systems configured in the <code class="expression">space.vars.OIM</code> instance with search, filter, and sort capabilities.</td>
    </tr>
    <tr>
      <td><code>system</code></td>
      <td><code>get</code></td>
      <td>Retrieves full details of a specific system by its ID.</td>
    </tr>
    <tr>
      <td><code>system_write</code></td>
      <td><code>create</code></td>
      <td>Creates a new system (endpoint) in <code class="expression">space.vars.OIM</code>.</td>
    </tr>
    <tr>
      <td><code>system_write</code></td>
      <td><code>update</code></td>
      <td>Updates an existing system's configuration by its ID.</td>
    </tr>
  </tbody>
</table>

---

## Metadata tools

The `metadata` tool retrieves structural information about systems — such as available projects, entity types, fields, and lookup values. The AI assistant uses it when building or validating mappings and integrations. It also provides the details of the <code class="expression">space.vars.OIM</code> instance.

<table>
  <thead>
    <tr>
      <th width="100">Tool</th>
      <th width="160">Action</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>metadata</code></td>
      <td><code>projects</code></td>
      <td>Retrieves the list of projects available in a specific system.</td>
    </tr>
    <tr>
      <td><code>metadata</code></td>
      <td><code>entities</code></td>
      <td>Retrieves the list of entity types (e.g., issues, defects, stories) available for a given system and project.</td>
    </tr>
    <tr>
      <td><code>metadata</code></td>
      <td><code>fields</code></td>
      <td>Retrieves field metadata for a given system and entity type, including field names, types, and whether they are required or read-only.</td>
    </tr>
    <tr>
      <td><code>metadata</code></td>
      <td><code>lookup_values</code></td>
      <td>Retrieves the allowed values for a specific lookup-type field in a system (e.g., status values, priority values).</td>
    </tr>
    <tr>
      <td><code>metadata</code></td>
      <td><code>complex_fields</code></td>
      <td>Retrieves internal metadata for complex field types — comments, links, and attachments — for both systems in a mapping. Used to configure advanced field-level transformations.</td>
    </tr>
    <tr>
      <td><code>metadata</code></td>
      <td><code>comment_xslt</code></td>
      <td>Retrieves the advanced XSLT transformation scripts for comment field mapping, including user mention, entity mention, and comment XSLT scripts. Called after a base mapping is created when comment field mapping requires advanced configuration.</td>
    </tr>
    <tr>
      <td><code>metadata</code></td>
      <td><code>workflows</code></td>
      <td>Lists all workflows available in the instance with search, filter, and sort capabilities. Workflows can be referenced when configuring integration settings.</td>
    </tr>
    <tr>
      <td><code>metadata</code></td>
      <td><code>advanced_config</code></td>
      <td>Retrieves the settings that are specific to the connectors of an entity pair, for one direction: the read settings of the source system and the write settings of the target system. Can be used before the integration is created, based on the mapping. Can optionally include the inputs for overriding the authentication.</td>
    </tr>
    <tr>
      <td><code>metadata</code></td>
      <td><code>oim_system</code></td>
      <td>Retrieves complete details about the <code class="expression">space.vars.OIM</code> instance — including OS, heap memory usage, disk space, database connection pool utilisation, HTTP thread pool usage, active thread count, log folder size, and global log level. Used during health checkup to assess instance resource health.</td>
    </tr>
  </tbody>
</table>

---

## Mapping tools

<table>
  <thead>
    <tr>
      <th width="150">Tool</th>
      <th width="90">Action</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>mapping</code></td>
      <td><code>list</code></td>
      <td>Lists all mappings configured in the instance with search, filter, and sort capabilities. Returns a summary of each mapping: its systems, projects, entity types, direction, folder, and number of mapped fields.</td>
    </tr>
    <tr>
      <td><code>mapping</code></td>
      <td><code>get</code></td>
      <td>Retrieves a specific mapping by its ID. Each field mapping is listed with the names of its settings. The assistant can request all settings, including value mappings and transformation rules, for selected fields or for the whole mapping.</td>
    </tr>
    <tr>
      <td><code>mapping_write</code></td>
      <td><code>create</code></td>
      <td>Creates a new mapping between two entity types.</td>
    </tr>
    <tr>
      <td><code>mapping_write</code></td>
      <td><code>update</code></td>
      <td>Updates an existing mapping by its ID. The assistant sends only the changes, and all other settings of the mapping stay as they are. The systems of a mapping cannot be changed.</td>
    </tr>
  </tbody>
</table>

---

## Integration tools

<table>
  <thead>
    <tr>
      <th width="180">Tool</th>
      <th width="120">Action</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>integration</code></td>
      <td><code>list</code></td>
      <td>Lists all integrations configured in the instance with search, filter, and sort capabilities.</td>
    </tr>
    <tr>
      <td><code>integration</code></td>
      <td><code>get</code></td>
      <td>Retrieves a specific integration by its ID, including its project pairs, entity pairs, sync directions, status, and main settings, such as the schedule, criteria, and workflows. Other configured settings are listed by name only, and the assistant can request all of them with their values.</td>
    </tr>
    <tr>
      <td><code>integration_write</code></td>
      <td><code>create</code></td>
      <td>Creates a new integration from existing mappings. The entity types are taken from the mappings. The projects and directions are also taken from them, unless you specify others. All other settings that you do not mention get their default value.</td>
    </tr>
    <tr>
      <td><code>integration_write</code></td>
      <td><code>update</code></td>
      <td>Updates an existing integration by its ID. The assistant sends only the changes, and all other settings of the integration stay as they are. Project pairs and entity pairs can be added, changed, or removed. The systems of an integration cannot be changed.</td>
    </tr>
    <tr>
      <td><code>integration_write</code></td>
      <td><code>activate</code></td>
      <td>Enables one or more integrations for scheduled sync.</td>
    </tr>
    <tr>
      <td><code>integration_write</code></td>
      <td><code>inactivate</code></td>
      <td>Disables one or more integrations.</td>
    </tr>
    <tr>
      <td><code>integration_write</code></td>
      <td><code>execute</code></td>
      <td>Triggers an immediate on-demand sync cycle for one or more integrations.</td>
    </tr>
  </tbody>
</table>

> **Note**: If you do not specify a start time when an integration is created, only the changes made from then on are synchronized. Mention the start time in your prompt if existing entities must be synchronized as well.

---

## Folder tools

<table>
  <thead>
    <tr>
      <th width="140">Tool</th>
      <th width="90">Action</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>folder</code></td>
      <td><code>list</code></td>
      <td>Lists all folders in the instance with search, filter, and sort capabilities.</td>
    </tr>
    <tr>
      <td><code>folder</code></td>
      <td><code>get</code></td>
      <td>Retrieves details of a specific folder by its ID.</td>
    </tr>
    <tr>
      <td><code>folder_write</code></td>
      <td><code>create</code></td>
      <td>Creates a new folder. The parent folder must exist.</td>
    </tr>
    <tr>
      <td><code>folder_write</code></td>
      <td><code>update</code></td>
      <td>Updates an existing folder by its ID.</td>
    </tr>
  </tbody>
</table>

---

## Schedule tools

<table>
  <thead>
    <tr>
      <th width="150">Tool</th>
      <th width="90">Action</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>schedule</code></td>
      <td><code>list</code></td>
      <td>Lists all schedules configured in the instance. Supports filtering by schedule type, status, and name.</td>
    </tr>
    <tr>
      <td><code>schedule</code></td>
      <td><code>get</code></td>
      <td>Retrieves details of a specific schedule by its ID, including type, configuration, status, and next execution time.</td>
    </tr>
    <tr>
      <td><code>schedule_write</code></td>
      <td><code>create</code></td>
      <td>Creates a new schedule for automating integration execution.</td>
    </tr>
    <tr>
      <td><code>schedule_write</code></td>
      <td><code>update</code></td>
      <td>Updates an existing schedule by its ID.</td>
    </tr>
  </tbody>
</table>

---

## Failure tools

<table>
  <thead>
    <tr>
      <th width="150">Tool</th>
      <th width="160">Action</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>failure</code></td>
      <td><code>list_global</code></td>
      <td>Lists global failures across all integrations with search, filter, and sort capabilities. Global failures indicate errors that stopped an entire integration cycle.</td>
    </tr>
    <tr>
      <td><code>failure</code></td>
      <td><code>get_global</code></td>
      <td>Retrieves full details of a specific global failure by its ID, including the stack trace.</td>
    </tr>
    <tr>
      <td><code>failure</code></td>
      <td><code>list_processing</code></td>
      <td>Lists processing failures with search, filter, and sort capabilities. Processing failures are record-level failures where a specific item failed to sync.</td>
    </tr>
    <tr>
      <td><code>failure</code></td>
      <td><code>get_processing</code></td>
      <td>Retrieves full details of a specific processing failure by its ID. Can optionally include dependent failure records.</td>
    </tr>
    <tr>
      <td><code>failure_write</code></td>
      <td><code>retry</code></td>
      <td>Retries one or more processing failures, re-queuing the failed records for synchronization.</td>
    </tr>
  </tbody>
</table>

---

## Failure notification tools

Failure notifications email a configured set of recipients when an integration starts failing. Each integration can have its own notification, sent through a mail system that's configured in <code class="expression">space.vars.OIM</code>.

<table>
  <thead>
    <tr>
      <th width="190">Tool</th>
      <th width="90">Action</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>notification</code></td>
      <td><code>get</code></td>
      <td>Retrieves the failure notification configured for an integration. An integration with no notification configured is returned as is.</td>
    </tr>
    <tr>
      <td><code>notification_write</code></td>
      <td><code>create</code></td>
      <td>Creates a failure notification for an integration, covering the recipients, the failure conditions, and the directions the notification applies to.</td>
    </tr>
    <tr>
      <td><code>notification_write</code></td>
      <td><code>update</code></td>
      <td>Updates the failure notification configured for an integration.</td>
    </tr>
  </tbody>
</table>

> **Note**: Updating a notification replaces its configuration rather than merging into it. The AI assistant reads the existing configuration first so that recipients and conditions that were not mentioned are carried forward. It's still a good idea to double-check the final recipient list when the assistant presents it.

> **Note**: Deleting a failure notification is not supported via MCP.

---

## Reconciliation tools

<table>
  <thead>
    <tr>
      <th width="200">Tool</th>
      <th width="170">Action</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>reconciliation</code></td>
      <td><code>get</code></td>
      <td>Retrieves the reconciliation details for an integration group, including the entity pairs configured for reconciliation and their current state.</td>
    </tr>
    <tr>
      <td><code>reconciliation_write</code></td>
      <td><code>reconcile_mode</code></td>
      <td>Switches integrations into reconciliation mode. The integration must be inactive, reconcile rules must already be configured on the field mappings of the entity pairs, and a reconciliation workflow must exist.</td>
    </tr>
    <tr>
      <td><code>reconciliation_write</code></td>
      <td><code>integration_mode</code></td>
      <td>Switches integrations back to normal synchronisation. This stops any reconciliation currently in progress.</td>
    </tr>
    <tr>
      <td><code>reconciliation_write</code></td>
      <td><code>update_status</code></td>
      <td>Changes the status of one or more reconciliations - including activating a reconciliation so that it starts running.</td>
    </tr>
  </tbody>
</table>

> **Note**: Switching an integration into reconciliation mode stops its synchronisation normally until it is switched back. Reconciliation also covers comments, attachments, and links where these are configured on the mapping in addition to the mapped fields.

> **Note**: Moving a reconciliation to **EXPIRED** cannot be undone.

> **Note**: Reconcile rules are configured on the **mapping**, not on the reconciliation. 

---

## Reporting tools

The `reporting` tool answers questions about what has synchronised, and produces the usage and metrics reports as downloadable files.

<table>
  <thead>
    <tr>
      <th width="110">Tool</th>
      <th width="200">Action</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>reporting</code></td>
      <td><code>sync_report_list</code></td>
      <td>Retrieves synchronised entity information with search, filter, and sort capabilities. Each record pairs a source entity with its target entity and carries both IDs, both entity types, both project names, both sync states, the last read and last processed times, and the failure count. Use this to answer questions such as how many items have synced, which entity maps to which, whether an entity was deleted, and what synced over a given period.</td>
    </tr>
    <tr>
      <td><code>reporting</code></td>
      <td><code>chart_filter_values</code></td>
      <td>Retrieves the filter values available for metrics reporting - the systems, projects, and entity types that can be filtered on. Called before exporting the metrics report to discover valid filter values.</td>
    </tr>
    <tr>
      <td><code>reporting</code></td>
      <td><code>export_usage</code></td>
      <td>Exports the usage report. By default, returns a ZIP file containing the last-six-months and last-one-year usage workbooks. Takes an optional <code>months</code> input (a whole number from 1 to 12) to return only the usage workbook for the last N months, as a single spreadsheet file. See <a href="../advanced-utilities/usage-reports.md#report-period">Usage Report Manual</a> for the period each report covers.</td>
    </tr>
    <tr>
      <td><code>reporting</code></td>
      <td><code>export_chart</code></td>
      <td>Exports the metrics report as a spreadsheet file, for the supplied filters.</td>
    </tr>
  </tbody>
</table>

> **Note**: The two export actions return a **file to download, rather than data the AI assistant can read**. So if a question about synchronised data is asked, the assistant will typically answer it using `sync_report_list` instead of generating a report and trying to read it.

> **Note**: How a returned file is presented depends on your MCP client. See [Receiving exported files](#receiving-exported-files) below.

---

## Receiving exported files

The usage and metrics reports are returned over MCP as file content. MCP clients differ in how they present a returned file, so each export is returned in more than one form and your client uses whichever it supports:

<table>
  <thead>
    <tr>
      <th width="150">Form</th>
      <th>What it is</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Text summary</td>
      <td>The file name, type, and size, stated in the assistant's reply. Every client shows this.</td>
    </tr>
    <tr>
      <td>Download link</td>
      <td>A link to the equivalent <code class="expression">space.vars.OIM</code> REST endpoint, provided where the report is reachable through one. Available for the usage report.</td>
    </tr>
    <tr>
      <td>Attached file</td>
      <td>The file content itself, attached to the tool result.</td>
    </tr>
  </tbody>
</table>

> **Note**: An export above the size limit supported over MCP is refused with a message rather than truncated. Narrow the filters, or take the report from the <code class="expression">space.vars.OIM</code> UI.
