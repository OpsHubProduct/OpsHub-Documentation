---
if: >-
  visitor.claims.unsigned.product !== "OM4ADO" && visitor.claims.unsigned.product !== "OAM"
---

# Integration-Level Criteria Configuration (MBSE)

[Integration-Level Criteria Configuration](../../integrate/integration-configuration.md#criteria-configuration) lets user define element-level filters that decide which elements are synchronized from an MBSE system.

These criteria are applied to the elements filtered by the [Parent Package Selection Criteria](parent-package-selection-criteria.md), if configured. 

---

## Query Format
The query must be provided in JSON format, following the [OpsHub Query Format](../../integrate/configure-integrations/integration-configuration/opshub-query-format.md).

| Key         | Description |
|-------------|-------------|
| `field`     | Element field to evaluate. |
| `condition` | Operator to apply, or `AND` / `OR` to combine conditions. |
| `value`     | Single value, for single-value conditions. |
| `values`    | List of values, for list conditions. |
| `criterias` | List of nested conditions, for `AND` / `OR`. Can be nested. |

---

## Supported Conditions

| Condition      | Uses        | Matches elements where… |
|----------------|-------------|-------------------------|
| `EQUALS`       | `value`     | the field value exactly equals the given value. |
| `NOT_EQUALS`   | `value`     | the field value does not equal the given value. |
| `GREATER_THAN` | `value`     | the field value is greater than the given value. |
| `LESS_THAN`    | `value`     | the field value is less than the given value. |
| `IN`           | `values`    | the field value is in the given list. |
| `NOT_IN`       | `values`    | the field value is not in the given list. |
| `MATCHES`      | `values`    | the field value matches any of the given regex patterns. |
| `AND`          | `criterias` | all nested conditions are true. |
| `OR`           | `criterias` | at least one nested condition is true. |

---

## Examples

| Query | Selects elements… |
|-------|-------------------|
| `[{"field":"Name","condition":"EQUALS","value":"Meeting Criteria"}]` | named **Meeting Criteria** |
| `[{"field":"Status","condition":"NOT_EQUALS","value":"Closed"}]` | whose status is not **Closed** |
| `[{"field":"Status","condition":"IN","values":["Open","In Progress"]}]` | with status **Open** or **In Progress** |
| `[{"field":"Name","condition":"MATCHES","values":["REQ-.*"]}]` | whose name starts with **REQ-** |
| `[{"field":"Status","condition":"EQUALS","value":"Approved"},{"field":"Priority","condition":"EQUALS","value":"High"}]` | with status **Approved** and priority **High** (root-level `AND`) |

**Combined conditions**: elements with status **Approved** and priority **High** or **Critical**:

```json
[
  {
    "condition": "AND",
    "criterias": [
      {"field": "Status", "condition": "EQUALS", "value": "Approved"},
      {
        "condition": "OR",
        "criterias": [
          {"field": "Priority", "condition": "EQUALS", "value": "High"},
          {"field": "Priority", "condition": "EQUALS", "value": "Critical"}
        ]
      }
    ]
  }
]
```

---

## Behavior Notes

- Criteria are evaluated per element type, only for elements included in the integration configuration.
- If no criteria are defined, all elements (subject to other configured filters) are eligible for synchronization.
