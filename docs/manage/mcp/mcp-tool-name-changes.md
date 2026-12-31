---
if: >-
  visitor.claims.unsigned.product !== "OM4ADO" && visitor.claims.unsigned.product !== "OAM"
---

This page lists the names of the MCP tools in <code class="expression">space.vars.OIM</code> versions prior to 7.245, and the tool and action that replace each of them. For the steps to follow after an upgrade, refer to [Post Migration Checklists](../upgrade/post-migration-checklist.md). For a description of each tool, refer to [Available Tools](mcp-available-tools.md).

| Earlier tool | Tool | Action |
|--------------|------|--------|
| `system_planner` | `guide` | `plan`, topic `system` |
| `mapping_planner` | `guide` | `plan`, topic `mapping` |
| `integration_planner` | `guide` | `plan`, topic `integration` |
| `folder_planner` | `guide` | `plan`, topic `folder` |
| `schedules_planner` | `guide` | `plan`, topic `schedule` |
| `failure_notification_planner` | `guide` | `plan`, topic `notification` |
| `reconciliation_planner` | `guide` | `plan`, topic `reconciliation` |
| `reporting_planner` | `guide` | `plan`, topic `reporting` |
| `failure_resolution_planner` | `guide` | `plan`, topic `failure_resolution` |
| `health_checkup_planner` | `guide` | `plan`, topic `health_checkup` |
| `get_schema` | `guide` | `schema` |
| `Advanced_XSLT_Transformation_Guidelines` | `guide` | `xslt_rules` |
| `Core_Utility_Methods_Reference_for_advanced_XSLT` | `guide` | `xslt_utilities` |
| `getSystemTypes` | `system` | `list_types` |
| `getSystemTypeTemplate` | `system` | `get_type_template` |
| `get_systems_list` | `system` | `list` |
| `get_system` | `system` | `get` |
| `create_system` | `system_write` | `create` |
| `update_system` | `system_write` | `update` |
| `get_projects` | `metadata` | `projects` |
| `get_entities` | `metadata` | `entities` |
| `get_fields_meta` | `metadata` | `fields` |
| `get_lookup_values` | `metadata` | `lookup_values` |
| `get_complex_fields_meta` | `metadata` | `complex_fields` |
| `get_advanced_transformation_comment` | `metadata` | `comment_xslt` |
| `get_workflows` | `metadata` | `workflows` |
| `get_advanced_config_settings_integration` | `metadata` | `advanced_config` |
| `get_oim_system_information` | `metadata` | `oim_system` |
| `get_mappings_list` | `mapping` | `list` |
| `get_mapping` | `mapping` | `get` |
| `create_mapping` | `mapping_write` | `create` |
| `update_mapping` | `mapping_write` | `update` |
| `get_integrations_list` | `integration` | `list` |
| `get_integration` | `integration` | `get` |
| `create_integration` | `integration_write` | `create` |
| `update_integration` | `integration_write` | `update` |
| `execute_status_change` | `integration_write` | `activate`, `inactivate`, or `execute` |
| `get_folders_list` | `folder` | `list` |
| `get_folder` | `folder` | `get` |
| `create_folder` | `folder_write` | `create` |
| `update_folder` | `folder_write` | `update` |
| `get_schedules_list` | `schedule` | `list` |
| `get_schedule` | `schedule` | `get` |
| `create_schedule` | `schedule_write` | `create` |
| `update_schedule` | `schedule_write` | `update` |
| `get_global_failures_list` | `failure` | `list_global` |
| `get_global_failure` | `failure` | `get_global` |
| `get_processing_failures_list` | `failure` | `list_processing` |
| `get_processing_failure` | `failure` | `get_processing` |
| `retry_processing_failures` | `failure_write` | `retry` |
| `get_failure_notification` | `notification` | `get` |
| `create_failure_notification` | `notification_write` | `create` |
| `update_failure_notification` | `notification_write` | `update` |
| `get_reconciliation` | `reconciliation` | `get` |
| `switch_to_reconcile_mode` | `reconciliation_write` | `reconcile_mode` |
| `switch_to_integration_mode` | `reconciliation_write` | `integration_mode` |
| `update_reconciliation_status` | `reconciliation_write` | `update_status` |
| `get_sync_report_list` | `reporting` | `sync_report_list` |
| `get_chart_filter_values` | `reporting` | `chart_filter_values` |
| `export_usage_report` | `reporting` | `export_usage` |
| `export_chart_report` | `reporting` | `export_chart` |
