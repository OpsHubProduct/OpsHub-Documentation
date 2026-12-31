# API Name

API Name: Elements Add Comment

---

# Overview

This API allows a connector to create a new comment on an existing element in the end system.

MBSE Core uses this API to synchronize comments from a source system to the corresponding element in the target system.

Connector responsibility:

- Identifying the target element using the provided element ID.
- Creating a comment on that element using the details provided in the request.
- Return the newly created comment in `MbseComment` format.

---

## API URI

```bash
POST: /mbse/api/1.0/comments/{elementId}
    ?projectId={projectId}
    &elementTypeId={elementTypeId}
    &branchId={branchId}
```

---

## Path Parameters

| Name      | Mandatory | Type   | Description                                                                |
|-----------|-----------|--------|----------------------------------------------------------------------------|
| elementId | True      | String | Unique identifier of the element on which the comment needs to be created. |

---

## URI Parameters

| Name          | Mandatory | Type   | Description                                                                |
|---------------|-----------|--------|----------------------------------------------------------------------------|
| projectId     | True      | String | The ID of the project where the element resides.                           |
| branchId      | False     | String | The branch ID. If not provided or null, the project's root branch is used. |
| elementTypeId | False     | String | Identifier of the element type associated with the target element.         |

---

## Request Body

The request body contains the details of the comment to be created.

```json
{
  "title": "",
  "body": "",
  "type": [],
  "author": ""
}
```

---

## Request Body Parameters

| Name   | Required | Type   | Description |
|--------|----------|--------|-------------|
| title  | False    | String | Title of the comment. |
| body   | True     | String | Content/body of the comment. |
| type   | False    | List<String> | Comment type(s) for the comment being created. Values are from `typesOfComments` declared in [Get Element Type](../metadata/element-type-get.md). |
| author | False    | String | Author of the comment. |

---

## Behavior Rules

1. **Validate the target element**: Verify that the specified element exists in the given project and branch.
2. **Handle missing elements**: If the target element does not exist, return `HTTP 404` Not Found.
3. **Create a single comment**: Each API request must create exactly one comment.
4. **Return the created comment**: After successful creation, return the newly created comment in the `MbseComment` format.

---

## Response Payload

### Sample Response

```json
{
  "id": "e2fd140f-44af-4fe3-8f24-20ad44123169",
  "title": "Review Feedback",
  "body": "<p>Updated requirements per stakeholder review.</p>",
  "type": [
    "Annotated",
    "Owned"
  ],
  "author": "john.doe",
  "createdDate": "2026-10-22T13:35:00.000Z",
  "lastUpdatedDate": "2026-10-22T13:35:00.000Z"
}
```

---

## Response Parameters

### MbseComment Object

| Name            | Required | Type         | Description                                          |
|-----------------|----------|--------------|------------------------------------------------------|
| id              | True     | String       | Unique identifier of the created comment.            |
| title           | False    | String       | Title of the comment.                                |
| body            | True     | String       | Content/body of the comment.                         |
| type            | False    | List<String> | Comment type(s) associated with the created comment. |
| author          | False    | String       | User who created/updated the comment.                |
| createdDate     | False    | String       | Timestamp when the comment was created.              |
| lastUpdatedDate | False    | String       | Timestamp when the comment was created/last updated. |

---

## Error Handling

| HTTP Status | Description |
|-------------|-------------|
| 400         | Invalid input parameters or missing required comment body. |
| 404         | Element or project not found. |
| 500         | Internal server error during comment creation. |

---

## Example Use Case

### Add a Comment to an Element

```bash
POST /mbse/api/1.0/comments/el_101?projectId=123&elementTypeId=Requirement
```

Request Body:

```json
{
  "title": "Review Feedback",
  "body": "<p>Updated requirements per stakeholder review.</p>",
  "type": [
    "Annotated"
  ],
  "author": "john.doe"
}
```

---

## Implementation Guidelines

- Respect the `comments` metadata configuration declared in [Get Element Type](../metadata/element-type-get.md) (such as `commentBodyDataType`, `authorDataType`, and `typesOfComments`).
- Return the created `MbseComment` object with its assigned `id` and `lastUpdatedDate`.
- If `elementReferenceSupported` is `true` in the `comments` metadata, the `body` can contain references to other elements, already in the format given in `elementReference`. Store the `body` as received.
