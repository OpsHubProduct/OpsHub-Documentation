# API Name

API Name: Elements Get Comments

---

# Overview

This API retrieves comments associated with a specific element in the end system.

MBSE Core uses this API to:

- Fetch all comments on an element during synchronization
- Fetch specific comments when added or updated comment IDs are known from revision or element metadata

Connector responsibility:

- Retrieve comments for the given `elementId` within the specified `projectId`, optional `elementTypeId`, and optional `branchId` context.
- If `commentIds` is provided, return only the comments matching those IDs.
- If `commentIds` is omitted or empty, return all comments present on the element (MBSE Core handles time-based filtering).
- Convert all retrieved comments into `MbseCommentListResponse` format.

---

## API URI

```bash
POST: /mbse/api/1.0/comments/{elementId}/query
    ?projectId={projectId}
    &elementTypeId={elementTypeId}
    &branchId={branchId}
```

---

## Path Parameters

| Name      | Mandatory | Type   | Description |
|-----------|-----------|--------|-------------|
| elementId | True      | String | The unique identifier of the element whose comments are to be fetched. |

---

## URI Parameters

| Name          | Mandatory | Type         | Description |
|---------------|-----------|--------------|-------------|
| projectId     | True      | String       | The ID of the project where the element resides. |
| branchId      | False     | String       | The branch ID. If omitted or null, defaults to the project's root branch. |
| elementTypeId | False     | String       | The element type ID associated with the element context. |

---

## Request Body

The request body is optional. If it is not sent, all comments on the element are returned.

```json
{
  "commentIds": [
    "c1a2b3c4-0000-0000-0000-000000000001"
  ]
}
```

---

## Request Body Parameters

| Name       | Required | Type         | Description |
|------------|----------|--------------|-------------|
| commentIds | False    | List<String> | List of comment IDs. If provided, only those specific comments are returned. If omitted or empty, all comments on the element are returned. |

---

## Behavior Rules

1. If `commentIds` is provided and non-empty:
    - Return only the comments matching the specified IDs.
2. If `commentIds` is omitted or empty:
    - Return all comments associated with the element.
3. If the element does not exist:
    - Return HTTP `404 Not Found`.
4. Response must strictly follow `MbseCommentListResponse` structure.

---

## Response Payload

### Sample Response

```json
{
  "comments": [
    {
      "id": "c1a2b3c4-0000-0000-0000-000000000001",
      "title": "Architecture Note",
      "body": "<p>Initial design verification passed.</p>",
      "type": [
        "Annotated",
        "Owned"
      ],
      "author": "Administrator",
      "createdDate": "2026-10-22T13:30:00.000Z",
      "lastUpdatedDate": "2026-10-22T13:30:00.000Z"
    }
  ]
}
```

---

## Response Parameters

### MbseCommentListResponse

| Name     | Required | Type              | Description |
|----------|----------|-------------------|-------------|
| comments | True     | List<MbseComment> | List of comments associated with the element. |

### MbseComment Object

| Name            | Required | Type              | Description |
|-----------------|----------|-------------------|-------------|
| id              | True     | String            | Unique identifier of the comment. |
| title           | False    | String            | Title of the comment (if supported by the end system). |
| body            | True     | String            | Content/body of the comment. |
| type            | False    | List<String>      | Comment type(s) applicable to the comment. |
| author          | False    | String            | User who created or last updated the comment. |
| createdDate     | False    | String (ISO-8601) | Timestamp when the comment was created. |
| lastUpdatedDate | False    | String (ISO-8601) | Timestamp when the comment was last updated. |

---

## Error Handling

| HTTP Status | Description |
|-------------|-------------|
| 400         | Invalid input parameters. |
| 404         | Element or project not found. |
| 500         | Internal server error while fetching comments. |

---

## Example Use Case

### Fetch Specific Comments for an Element

```bash
POST /mbse/api/1.0/comments/el_101/query?projectId=123&elementTypeId=Requirement
```

Request Body:

```json
{
  "commentIds": [
    "c1a2b3c4-0000-0000-0000-000000000001"
  ]
}
```

### Fetch All Comments for an Element

```bash
POST /mbse/api/1.0/comments/el_101/query?projectId=123&elementTypeId=Requirement
```

---

## Implementation Guidelines

- Always scope comment retrieval to the specified `projectId` and `branchId` (defaulting to the root branch when `branchId` is omitted or null).
- Use `commentIds` when provided to avoid fetching unnecessary comment payloads.
- Ensure comment body formatting matches the `commentBodyDataType` declared in the [Get Element Type](../metadata/element-type-get.md) metadata.
- Ensure `author` matches the `authorDataType` declared in the [Get Element Type](../metadata/element-type-get.md) metadata.