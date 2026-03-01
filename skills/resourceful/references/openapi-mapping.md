# Resourceful Document → OpenAPI Mapping

Mechanical translation rules from Resourceful Document to OpenAPI 3.1. Every Resourceful Document element has an unambiguous OpenAPI equivalent. No design decisions are made here — if something is unclear, clarify the Resourceful Document first.

---

## Document Structure

```yaml
openapi: 3.1.0
info:
  title: {Domain Name}
  description: {Domain description}
  version: 1.0.0
paths: {}
components:
  schemas: {}
  parameters: {}
  responses: {}
```

---

## Defaults

These conventions apply unless overridden in the Resourceful Document `# Conventions` section:

| Convention | Default | Description |
|---|---|---|
| `casing` | `camelCase` | Property names, parameter names |
| `routing` | `kebab-case` | Route segments, pluralized |
| `pagination` | `cursor` | For list actions |
| `versioning` | `none` | No version prefix |
| `errors` | `problem+json` | RFC 9457 |
| `links` | `restful-json` | `url` and `{name}Url` properties |
| `mediaType` | `application/json` | Response content type |
| `strict` | `true` | `additionalProperties: false` on all object schemas |
| `actionUrls` | `true` | Action URLs on resource schemas as capability signals |

Supported overrides:

| Convention | Options |
|---|---|
| `casing` | `camelCase`, `snake_case`, `PascalCase` |
| `routing` | `kebab-case`, `snake_case`, `camelCase` |
| `pagination` | `cursor`, `offset`, `page` |
| `versioning` | `none`, `url` — prepends `/v1` to all routes (e.g. `/v1/orders`) |
| `errors` | `problem+json`, `standard` — a simple `{error: string, message: string}` shape |
| `strict` | `true`, `false` |
| `actionUrls` | `true`, `false` |

---

## Best Practices — Apply to Every Spec

### Descriptions and Examples Everywhere

Every schema, property, operation, and parameter must have a `description`. Every schema and request body must have an `example`. These are not optional — they are what make a spec usable for documentation, SDK generation, and mock servers.

- **Schema description**: what this resource represents in the domain
- **Property description**: what this field means, not just its type. Include valid values, constraints, and business rules.
- **Operation summary**: short verb phrase for tooling (e.g. "Confirm order")
- **Operation description**: fuller explanation of what the operation does, when to use it, and any side effects
- **Parameter description**: what it controls, valid values, and defaults
- **Example**: realistic domain data, not placeholder values like `"string"` or `0`

### Strict Schemas (default: on)

When `strict: true`, every `object` schema — resources, types, request bodies, inline objects — includes:

```yaml
additionalProperties: false
```

This enforces that clients and servers cannot send or receive undocumented fields. It catches integration bugs early and makes the contract explicit. Omit when `strict: false`.

### Action URLs (default: on)

When `actionUrls: true`, every custom action on a resource produces a corresponding `{action}Url` property on the resource schema. These URLs signal capability — the server includes the URL only when the action is available in the current state. Clients check for the presence of the URL rather than inspecting status fields to determine what they can do.

For example, an `archive` action on `Document` produces:

```yaml
archiveUrl:
  type: string
  format: uri
  readOnly: true
  description: >
    URL to archive this document. Present only when the document
    is in an archivable state.
  example: /documents/doc_123/archive
```

Action URL naming convention: `{actionName}Url` in the configured casing.

Action URLs are always `readOnly` and never `required` — their presence is conditional on server-side state.

CRUD actions (`list`, `read`, `create`, `update`, `delete`) do not produce action URLs — their availability is implicit in the resource's existence.

### operationId

Every operation must have an `operationId`. Convention: `{verb}{Resource}` in camelCase.

| Action | operationId pattern | Example |
|---|---|---|
| `list` | `list{Resources}` | `listOrders` |
| `read` | `get{Resource}` | `getOrder` |
| `create` | `create{Resource}` | `createOrder` |
| `update` | `update{Resource}` | `updateOrder` |
| `delete` | `delete{Resource}` | `deleteOrder` |
| custom | `{action}{Resource}` | `confirmOrder`, `archiveDocument` |

### Tags

Every operation must have a `tags` entry grouping it by resource name:

```yaml
tags:
  - Orders
```

### Reusable Components

Define shared elements once in `components` and reference with `$ref`:

**`components/parameters`**:
- `idParam` — path parameter `{id}`
- `cursorParam` — pagination cursor query param
- `limitParam` — pagination limit query param

**`components/responses`**:
- `NotFound` — 404 with Problem schema
- `BadRequest` — 400 with Problem schema
- `Unprocessable` — 422 with Problem schema
- `Unauthorized` — 401 with Problem schema
- `Forbidden` — 403 with Problem schema
- `InternalError` — 500 with Problem schema

---

## Resources → Schemas + Paths

Each `(resource)` produces:
1. A schema in `components/schemas`
2. A set of paths based on its actions

Each `(type)` produces only a schema — no paths.

---

## Properties → Schema Fields

Every property must have a `description` and where possible an `example`.

| Resourceful Document | OpenAPI |
|---|---|
| `- id (required, readonly)` | `id` in schema, `readOnly: true`, in `required` array |
| `- status: pending \| confirmed` | `status` with `type: string`, `enum: [pending, confirmed]` |
| `- total: decimal` | `total` with `type: number`, `format: decimal` |
| `- placedAt: timestamp` | `placedAt` with `type: string`, `format: date-time` |
| `- note: string` | `note` with `type: string` |
| `- active: boolean` | `active` with `type: boolean` |
| `(required)` | property name in schema's `required` array |
| `(readonly)` | `readOnly: true` on property |
| `(writeonly)` | `writeOnly: true` on property |
| `(deprecated: reason)` | `deprecated: true` + reason appended to `description` |
| `(sunset: date)` | sunset date appended to `description`; use with `deprecated` |

### Type Mapping

| Resourceful Document Type | OpenAPI Type | Format |
|---|---|---|
| `string` | `string` | — |
| `number` | `number` | — |
| `integer` | `integer` | — |
| `boolean` | `boolean` | — |
| `decimal` | `number` | `decimal` |
| `timestamp` | `string` | `date-time` |
| enum `a \| b \| c` | `string` with `enum: [a, b, c]` | — |

---

## Relationships → Schema Fields

This API uses [RESTful JSON](http://restfuljson.org) for links. Every resource schema includes a `url` property pointing to itself. Related resources are linked using `{name}Url` properties for single links and embedded objects with their own `url` for arrays.

### url property (all resources)

Every resource schema gets a `url` property automatically — no need to declare it in the Resourceful Document:

```yaml
url:
  type: string
  format: uri
  readOnly: true
  description: URL of this resource.
  example: /resources/123
```

`url` is always `required` and `readOnly`.

### embed (one)

```yaml
address:
  $ref: '#/components/schemas/Address'
```

With `required`: add `address` to the `required` array. Note: `$ref` cannot have sibling properties in OpenAPI 3.1 — omit `description` on embed fields.

### embed (many)

```yaml
items:
  type: array
  items:
    $ref: '#/components/schemas/LineItem'
```

### id (one)

Name convention: `{resourceName}Id`.

```yaml
customerId:
  type: string
  description: ID of the customer who placed this order.
  example: cust_456
```

### id (many)

Name convention: `{resourceName}Ids`.

```yaml
tagIds:
  type: array
  description: IDs of tags applied to this order.
  items:
    type: string
  example: [tag_1, tag_2]
```

### url (one)

Name convention: `{resourceName}Url`.

```yaml
shipmentUrl:
  type: string
  format: uri
  readOnly: true
  description: URL of the shipment associated with this order.
  example: /shipments/shp_789
```

### url (many)

Name convention: plural resource name.

```yaml
attachments:
  type: array
  description: Documents attached to this order.
  items:
    type: object
    additionalProperties: false
    properties:
      url:
        type: string
        format: uri
        readOnly: true
        description: URL of the attached document.
        example: /documents/doc_101
```

---

## Errors — RFC 9457 Problem JSON

All error responses use `application/problem+json`. Add the `Problem` schema to `components/schemas` in every generated spec:

```yaml
Problem:
  type: object
  description: An error response conforming to RFC 9457 Problem Details.
  additionalProperties: false
  properties:
    type:
      type: string
      format: uri
      description: URI identifying the problem type.
      example: https://example.com/problems/not-found
    title:
      type: string
      description: Short human-readable summary of the problem type.
      example: Resource not found
    status:
      type: integer
      description: HTTP status code for this occurrence.
      example: 404
    detail:
      type: string
      description: Human-readable explanation specific to this occurrence.
      example: Order ord_123 was not found.
    instance:
      type: string
      format: uri
      description: URI identifying this specific occurrence of the problem.
      example: /orders/ord_123
  example:
    type: https://example.com/problems/not-found
    title: Resource not found
    status: 404
    detail: Order ord_123 was not found.
    instance: /orders/ord_123
```

Define all error responses in `components/responses` and reference them with `$ref` on every path. Standard error responses per action type:

| Action | Error responses |
|---|---|
| `list` | 400, 401, 403, 500 |
| `read` | 401, 403, 404, 500 |
| `create` | 400, 401, 403, 422, 500 |
| `update` | 400, 401, 403, 404, 422, 500 |
| `delete` | 401, 403, 404, 500 |
| custom | 400, 401, 403, 404, 422, 500 |

---

## Pagination — Cursor

List actions use cursor-based pagination. Define shared parameters in `components/parameters` and reference with `$ref`.

List responses use a pagination envelope with a RESTful JSON link for the next page:

```yaml
'200':
  description: A paginated list of {resources}.
  content:
    application/json:
      schema:
        type: object
        additionalProperties: false
        required:
          - items
        properties:
          items:
            type: array
            description: The current page of {resources}.
            items:
              $ref: '#/components/schemas/{Resource}'
          nextUrl:
            type: string
            format: uri
            description: URL to retrieve the next page of results. Absent when this is the last page.
            example: /{resources}?cursor=abc123&limit=20
```

Clients follow `nextUrl` directly without constructing URLs. Absence of `nextUrl` signals the last page.

### Filtering and Sorting

List actions commonly need filtering and sorting beyond pagination. These are not expressed in the Resourceful Document — document them as additional query parameters on the list operation after generation. Common patterns:

- Filter by property: `?status=confirmed`
- Filter by relationship: `?customerId=cust_456`  
- Sort: `?sort=createdAt&order=desc`
- Search: `?q=keyword`

Add these manually to the generated spec where needed, following the same parameter documentation standards (description, example, schema).

---


## Deprecation and Sunset

Use deprecation and sunsetting to evolve APIs without breaking clients. Deprecation is the warning; the sunset date is the deadline.

### Deprecated properties

```yaml
legacyCode:
  type: string
  deprecated: true
  description: >
    [Deprecated: use `id` instead. Sunset: 2026-06-01]
    The legacy code identifier for this resource.
```

### Deprecated actions

Add `deprecated: true` to the operation, include the reason and replacement in the description, and add a `Sunset` response header:

```yaml
/orders/{id}/export:
  post:
    operationId: exportOrder
    summary: Export order (deprecated)
    deprecated: true
    description: >
      [Deprecated: use `download` instead. Sunset: 2026-06-01]
      Exports the order as a file. This operation will be removed after the sunset date.
    parameters:
      - $ref: '#/components/parameters/idParam'
    responses:
      '200':
        description: The exported order.
        headers:
          Sunset:
            description: The date after which this operation will no longer be available.
            schema:
              type: string
              example: Sat, 01 Jun 2026 00:00:00 GMT
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/Order'
```

### Deprecation and sunset policy note

Add this to the `info.description` field of every spec that contains deprecated elements. Tailor the sunset window to the team's policy:

```yaml
info:
  title: Order Management
  description: |
    API for managing orders, customers, and fulfillment.

    ## Deprecation Policy

    Deprecated operations and properties are marked with `deprecated: true` and include
    a notice in their description indicating what to use instead and when they will be removed.

    The `Sunset` response header is included on all deprecated operations, following
    [RFC 8594](https://www.rfc-editor.org/rfc/rfc8594). Clients should monitor this header
    and migrate before the sunset date. After the sunset date, deprecated operations will
    return `410 Gone`.

    Deprecated properties will stop being returned after their sunset date. Clients sending
    deprecated properties in request bodies will continue to be accepted until the sunset date,
    after which they will be ignored.
  version: 1.0.0
```

### Changelog entries for deprecation

Mark deprecations and sunsets clearly in the Resourceful Document changelog:

```markdown
## 2025-03-01
- [deprecated] `export` action — use `download` instead, sunset 2026-06-01
- [deprecated] `legacyCode` property — use `id` instead, sunset 2026-06-01
```

---

## Security

Almost every production API requires authentication. Add a security scheme to `components/securitySchemes` and reference it globally or per-operation.

### Bearer Token (most common)

```yaml
components:
  securitySchemes:
    bearerAuth:
      type: http
      scheme: bearer
      bearerFormat: JWT
      description: JWT token obtained from the authentication endpoint.

security:
  - bearerAuth: []
```

### API Key

```yaml
components:
  securitySchemes:
    apiKey:
      type: apiKey
      in: header
      name: X-API-Key
      description: API key issued from the developer portal.
```

Apply globally at the document level with `security:` or override per-operation. The 401 and 403 error responses are already included on all paths — add the security scheme to complete the picture.

---

## Actions → Paths

### Route Generation

| Action | Scope | Route | Method |
|---|---|---|---|
| `list` | collection | `/resources` | GET |
| `create` | collection | `/resources` | POST |
| `read` | single | `/resources/{id}` | GET |
| `update` | single | `/resources/{id}` | PATCH |
| `delete` | single | `/resources/{id}` | DELETE |
| custom | collection | `/resources/actionName` | POST |
| custom | single | `/resources/{id}/actionName` | POST |

Resource name is pluralized and kebab-cased for the route: `OrderItem` → `/order-items`.

### Nested Resources (parent)

When a relationship has `(parent)`, the child resource's collection routes are nested:

- `list` → `GET /parents/{parentId}/children`
- `create` → `POST /parents/{parentId}/children`
- Single-resource routes remain at `/children/{id}` (not nested)

With `(parent, also)`, both nested and top-level collection routes are generated.

### Response Bodies

| Resourceful Document | OpenAPI Response |
|---|---|
| `(single)` default | `200` with resource schema |
| `(collection)` default | `200` with pagination envelope |
| `(single, none)` | `204` no content |
| `(collection, none)` | `204` no content |

### Request Bodies

| Action | Request Body |
|---|---|
| `list` | none (cursor and limit query params) |
| `read` | none |
| `create` | resource schema minus `readonly` properties |
| `update` | resource schema minus `readonly` properties, all fields optional |
| `delete` | none |

Custom actions with listed properties produce a request body schema from those properties.

Custom actions with no listed properties have no request body.

All request body schemas include `additionalProperties: false` when `strict: true`.

### PATCH Body for update

The `update` request body uses PATCH semantics — only send fields being changed. Generate the body schema from the resource's writable (non-readonly) properties, with all fields optional. Relationship ID fields (e.g. `customerId`) may be included if they are writable. Do not include `url`, `id`, or any `readonly` property.

---

## Naming Conventions

| Context | Convention | Example |
|---|---|---|
| Schema names | PascalCase | `LineItem` |
| Route segments | kebab-case, plural | `/line-items` |
| Property names | camelCase | `placedAt` |
| operationId | camelCase verb+resource | `listOrders`, `confirmOrder` |
| Tags | PascalCase plural | `Orders`, `LineItems` |
| ID relationship fields | `{name}Id` / `{name}Ids` | `customerId`, `tagIds` |
| URL relationship fields (one) | `{name}Url` | `shipmentUrl` |
| URL relationship fields (many) | plural resource name | `attachments` |
| Action URL fields | `{action}Url` | `archiveUrl`, `confirmUrl` |
| Path parameters | camelCase | `{orderId}` |

---

## Complete Example

Resourceful Document:
```markdown
## Document (resource)

A document that can be archived when no longer active.

### Properties
- id (required, readonly)
- title: string (required)
- status: draft | published | archived (required)
- createdAt: timestamp (required, readonly)

### Actions
#### list (collection)
#### read (single)
#### create (single)
#### update (single)
#### delete (single, none)
#### archive (single)
Moves a published document to archived status.

### Relationships
- author: User (id, required)
```

OpenAPI:
```yaml
openapi: 3.1.0
info:
  title: Document Management
  description: API for managing documents and their lifecycle.
  version: 1.0.0

components:
  parameters:
    idParam:
      name: id
      in: path
      required: true
      description: Unique identifier of the resource.
      schema:
        type: string
      example: doc_123
    cursorParam:
      name: cursor
      in: query
      description: Opaque cursor for the next page of results, obtained from `nextUrl` in a previous response.
      schema:
        type: string
    limitParam:
      name: limit
      in: query
      description: Maximum number of results to return per page.
      schema:
        type: integer
        default: 20
        minimum: 1
        maximum: 100

  responses:
    NotFound:
      description: The requested resource does not exist.
      content:
        application/problem+json:
          schema:
            $ref: '#/components/schemas/Problem'
    BadRequest:
      description: The request was malformed or missing required fields.
      content:
        application/problem+json:
          schema:
            $ref: '#/components/schemas/Problem'
    Unprocessable:
      description: The input was valid but could not be processed due to a business rule violation.
      content:
        application/problem+json:
          schema:
            $ref: '#/components/schemas/Problem'

  schemas:
    Problem:
      type: object
      description: An error response conforming to RFC 9457 Problem Details.
      additionalProperties: false
      properties:
        type:
          type: string
          format: uri
          description: URI identifying the problem type.
          example: https://example.com/problems/not-found
        title:
          type: string
          description: Short human-readable summary of the problem type.
          example: Resource not found
        status:
          type: integer
          description: HTTP status code for this occurrence.
          example: 404
        detail:
          type: string
          description: Human-readable explanation specific to this occurrence.
          example: Document doc_123 was not found.
        instance:
          type: string
          format: uri
          description: URI identifying this specific occurrence of the problem.
          example: /documents/doc_123
      example:
        type: https://example.com/problems/not-found
        title: Resource not found
        status: 404
        detail: Document doc_123 was not found.
        instance: /documents/doc_123

    Document:
      type: object
      description: A document that can be archived when no longer active.
      additionalProperties: false
      required:
        - url
        - id
        - title
        - status
        - createdAt
        - authorId
      properties:
        url:
          type: string
          format: uri
          readOnly: true
          description: URL of this document.
          example: /documents/doc_123
        id:
          type: string
          readOnly: true
          description: Unique identifier for the document.
          example: doc_123
        title:
          type: string
          description: Title of the document.
          example: Q3 Financial Report
        status:
          type: string
          enum: [draft, published, archived]
          description: >
            Current status of the document. draft — being edited, not visible to readers.
            published — visible to readers. archived — no longer active, read-only.
          example: published
        createdAt:
          type: string
          format: date-time
          readOnly: true
          description: Timestamp when the document was created.
          example: '2024-03-15T09:00:00Z'
        authorId:
          type: string
          description: ID of the user who created this document.
          example: usr_789
        archiveUrl:
          type: string
          format: uri
          readOnly: true
          description: >
            URL to archive this document. Present only when the document
            is in a published state and can be archived.
          example: /documents/doc_123/archive
      example:
        url: /documents/doc_123
        id: doc_123
        title: Q3 Financial Report
        status: published
        createdAt: '2024-03-15T09:00:00Z'
        authorId: usr_789
        archiveUrl: /documents/doc_123/archive

paths:
  /documents:
    get:
      operationId: listDocuments
      summary: List documents
      description: Returns a paginated list of documents. Use `nextUrl` from the response to retrieve subsequent pages.
      tags: [Documents]
      parameters:
        - $ref: '#/components/parameters/cursorParam'
        - $ref: '#/components/parameters/limitParam'
      responses:
        '200':
          description: A paginated list of documents.
          content:
            application/json:
              schema:
                type: object
                additionalProperties: false
                required:
                  - items
                properties:
                  items:
                    type: array
                    description: The current page of documents.
                    items:
                      $ref: '#/components/schemas/Document'
                  nextUrl:
                    type: string
                    format: uri
                    description: URL to retrieve the next page of results. Absent when this is the last page.
                    example: /documents?cursor=abc123&limit=20
        '400':
          $ref: '#/components/responses/BadRequest'

    post:
      operationId: createDocument
      summary: Create document
      description: Creates a new document. The document is created in `draft` status.
      tags: [Documents]
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              additionalProperties: false
              required:
                - title
                - authorId
              properties:
                title:
                  type: string
                  description: Title of the document.
                  example: Q3 Financial Report
                authorId:
                  type: string
                  description: ID of the user creating this document.
                  example: usr_789
            example:
              title: Q3 Financial Report
              authorId: usr_789
      responses:
        '200':
          description: The created document.
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Document'
        '400':
          $ref: '#/components/responses/BadRequest'
        '422':
          $ref: '#/components/responses/Unprocessable'

  /documents/{id}:
    get:
      operationId: getDocument
      summary: Get document
      description: Returns a single document by ID.
      tags: [Documents]
      parameters:
        - $ref: '#/components/parameters/idParam'
      responses:
        '200':
          description: The requested document.
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Document'
        '404':
          $ref: '#/components/responses/NotFound'

    delete:
      operationId: deleteDocument
      summary: Delete document
      description: Permanently deletes a document. Only documents in `draft` status can be deleted.
      tags: [Documents]
      parameters:
        - $ref: '#/components/parameters/idParam'
      responses:
        '204':
          description: Document successfully deleted.
        '404':
          $ref: '#/components/responses/NotFound'
        '422':
          $ref: '#/components/responses/Unprocessable'

  /documents/{id}/archive:
    post:
      operationId: archiveDocument
      summary: Archive document
      description: >
        Moves a published document to archived status. Only documents with `archiveUrl`
        present in their response can be archived. Archived documents are read-only.
      tags: [Documents]
      parameters:
        - $ref: '#/components/parameters/idParam'
      responses:
        '200':
          description: The archived document.
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Document'
        '404':
          $ref: '#/components/responses/NotFound'
        '422':
          $ref: '#/components/responses/Unprocessable'
```
