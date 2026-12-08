---
if: >-
  visitor.claims.unsigned.product !== "OM4ADO" && visitor.claims.unsigned.product !== "OAM"
---

# Parent Package Selection Criteria (MBSE)

For MBSE-based systems, OIM provides the Parent Package Selection Criteria setting to control which model packages and their nested elements are included in synchronization.

Users can define Parent package-level filters using a JSON query in [OpsHub Query Format](../../integrate/configure-integrations/integration-configuration/opshub-query-format.md) to determine which entities are synchronized based on the package hierarchy.

---

## Configuration Steps

1. Navigate to **Configuration Integrations** and open the required integration.
2. Click the **Global Configuration** icon.
3. In **Global Level Advanced Configuration**, locate **Parent Package Selection Criteria** under the MBSE configuration.
4. Enter the JSON query and click **Save**.

<p align="center">
  <img src="../../assets/MBSE/MBSE_Package_Selection_Criteria.png"
       alt="Parent Package Selection Criteria Configuration"
       width="418" height="436"/>
</p>

---

## Query Format

| Key         | Description                                                                                                     |
|-------------|-----------------------------------------------------------------------------------------------------------------|
| `field`     | Package field for which condition is defined.                                                                   |
| `condition` | Operator to apply, or `AND` / `OR` to combine conditions.                                                       |
| `value`     | Single value. Used with single-value conditions such as `EQUALS`, `NOT_EQUALS`, `GREATER_THAN` and `LESS_THAN`. |
| `values`    | List of values. Used with `IN`, `NOT_IN` and `MATCHES` (regex).                                                 |
| `criterias` | List of nested conditions. Used with `AND` (all true) or `OR` (any true).                                       |

**Supported fields**

All package-level fields are supported for selecting the packages to sync, for example:

---

## Examples

| Query | Selects all nested model elements under… |
|-------|------------------------------------------|
| `{"condition":"MATCHES","field":"qualifiedName","values":[".*::Requirements"]}` | packages named **Requirements**, at any level |
| `{"condition":"MATCHES","field":"qualifiedName","values":[".*::P1::Sync.*"]}` | packages whose name starts with **Sync** and whose parent package is **P1** |
| `{"condition":"EQUALS","field":"qualifiedName","value":"System::Interfaces"}` | the package with the qualified name **System::Interfaces** |
| `{"condition":"MATCHES","field":"appliedStereotype","values":[".*::OIMSync"]}` | packages with an **OIMSync** stereotype from any profile |
| `{"condition":"EQUALS","field":"appliedStereotype","value":"Profile::OIMSync"}` | packages with the **Profile::OIMSync** stereotype |

**Combined conditions**: packages under `02_Logical_Architecture` that also have the `OIMSync` stereotype:

```json
{
  "condition": "AND",
  "criterias": [
    {"condition": "MATCHES", "field": "qualifiedName", "values": ["02_Logical_Architecture(::.*)?"]},
    {"condition": "EQUALS", "field": "appliedStereotype", "value": "Profile::OIMSync"}
  ]
}
```

---

## Behavior Notes

- When the Parent Package Selection Filter is configured, an element is selected for synchronization if its immediate owning package or any ancestor/any level parent package matches the query. All elements within the matching package hierarchy, including nested sub-packages, are included in synchronization.
- If no criteria are defined, the default integration behavior applies.
- Integration-level criteria configuration is applied to the elements filtered by the Parent Package Selection Criteria.