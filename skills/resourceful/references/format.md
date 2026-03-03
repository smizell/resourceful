# Resourceful Document

A markdown format for capturing API domain models before any HTTP details are introduced. Resources, actions, and relationships are expressed in domain language. OpenAPI is generated from this artifact.

---

## Document Structure

```
# Domain Name

## Resource Name (resource)

Description of the resource.

### Properties
### Actions
### Relationships
```

- `#` — Domain name
- `##` — Section with type tag: `(resource)` or `(type)`
- `###` — Section label: Properties, Actions, Relationships
- `####` — Individual action names

---

## Resources

Resources are the core nouns of the domain. Each resource section is tagged with `(resource)`.

```markdown
## Order (resource)

An order placed by a customer for one or more products.
```

### Shared Types

Reusable structured types that aren't resources (no actions, no routes) use `(type)`:

```markdown
## Address (type)

A postal address used across multiple resources.

### Properties
- street: string (required)
- city: string (required)
- state: string (required)
- zip: string
```

Referenced in relationships:
```markdown
- address: Address (embed, required)
```

---

## Properties

Properties are scalar values only. Structured types belong in Relationships.

```markdown
### Properties
- name: type (annotations)
```

### Types

- `string` — default, may be omitted
- `number`
- `integer`
- `boolean`
- `timestamp`
- `decimal`
- Enum: `value1 | value2 | value3`

### Annotations

- `required` — always present (in requests if writable, in responses if readable)
- `readonly` — server-set, never accepted from client
- `writeonly` — accepted from client, never returned
- `deprecated: {reason}` — still works but will be removed; include what to use instead
- `sunset: {date}` — date after which this property will stop being returned; use with `deprecated`

Defaults: optional, read-write. Unannotated properties need no parentheses.

Only set `readonly` or `writeonly` if the need calls for it, usually when there are `create` or `update` actions. An API with only GET requests does not need `readonly` for all properties as it's not needed. These annotations are meant to include/remove properties in requests and responses.

### Examples

```markdown
### Properties
- id (required, readonly)
- status: pending | confirmed | shipped | cancelled (required)
- placedAt: timestamp (required, readonly)
- total: decimal (readonly)
- password: string (writeonly)
- note: string
- legacyCode: string (deprecated: use id instead, sunset: 2026-06-01)
```

---

## Actions

All actions are listed explicitly — CRUD and custom. No defaults are assumed.

```markdown
### Actions

#### actionName (scope, response?)
optional description

- propertyName: type (annotations)
```

### Scope

- `single` — targets one resource: `POST /resources/{id}/action`
- `collection` — targets the collection: `POST /resources/action`

CRUD actions use their conventional scope:
- `list` → `(collection)`
- `read` → `(single)`
- `create` → `(collection)`
- `update` → `(single)`
- `delete` → `(single)`

### Response

Default responses by scope:
- `single` → returns the resource
- `collection` → returns the collection

Override with `none` when there is no response body:
- `(single, none)`
- `(collection, none)`

If a different response type is needed, it must be a new resource.

### Deprecated and Sunset Actions

Actions can be deprecated and given a sunset date using annotations after the scope:

```markdown
#### export (single, deprecated: use download instead)
#### bulkExport (collection, deprecated: use export instead, sunset: 2026-06-01)
```

A deprecated action still works but signals it is going away. A sunset date is the deadline after which it will stop working. Always include what to use instead.

### Request Body

Properties listed under an action define the request body schema. CRUD actions (`list`, `read`, `delete`) have no request body. `create` and `update` use the resource's writable properties by convention.

### Examples

```markdown
### Actions

#### list (collection)
#### read (single)
#### create (collection)
#### update (single)
#### delete (single, none)

#### confirm (single)
Confirms a pending order.

#### cancel (single)
Cancels a confirmed order.

#### ship (single)
Marks an order as shipped and records tracking info.

- trackingNumber: string (required)
- carrier: string (required)

#### import (collection)
Bulk imports orders from an external system.

- source: string (required)
- dryRun: boolean
```


### Action URLs

When `actionUrls: true` (the default), every custom action automatically produces a `{action}Url` property on the resource schema in the generated OpenAPI spec. This URL is only present in responses when the action is available given the resource's current state — it signals capability to the client.

No changes are needed in the Resourceful Document to enable this — it is driven entirely by the presence of custom actions and the convention setting.

---

## Relationships

Relationships connect resources. Properties are scalars; everything structured belongs here.

```markdown
### Relationships
- name: ResourceName (pattern, annotations)
```

### Integration Patterns

- `embed` — resource data included inline in the response
- `id` — foreign key scalar(s) in the response
- `url` — hyperlink(s) to the related resource

### Annotations

- `required` — relationship is always present
- `many` — array of related resources (default is one)
- `parent` — this resource is nested under the related resource for routing

### Cardinality and Routing

`many` wraps the pattern in an array. `parent` changes the route of the child resource's collection actions from `/children` to `/parents/{id}/children`.

For resources that should be accessible both nested and at the top level, use `(parent, also)`.

### Examples

```markdown
### Relationships
- customer: Customer (id, required)
- billingAddress: Address (embed, required)
- items: LineItem (embed, many, required)
- shipment: Shipment (url)
- tags: Tag (id, many)
- attachments: Document (url, many)
```

---

## Complete Example

```markdown
# Order Management

## Address (type)

A postal address.

### Properties
- street: string (required)
- city: string (required)
- state: string (required)
- zip: string

## Order (resource)

An order placed by a customer for one or more products.

### Properties
- id (required, readonly)
- status: pending | confirmed | shipped | cancelled (required)
- placedAt: timestamp (required, readonly)
- total: decimal (readonly)
- note: string

### Actions

#### list (collection)
#### read (single)
#### create (collection)
#### update (single)
#### delete (single, none)

#### confirm (single)
Confirms a pending order.

#### cancel (single)
Cancels a confirmed order.

#### ship (single)
- trackingNumber: string (required)
- carrier: string (required)

### Relationships
- customer: Customer (id, required)
- billingAddress: Address (embed, required)
- items: LineItem (embed, many, required)
- shipment: Shipment (url)
- tags: Tag (id, many)

## LineItem (resource)

A single product line within an order.

### Properties
- id (required, readonly)
- quantity: integer (required)
- unitPrice: decimal (required, readonly)
- total: decimal (required, readonly)

### Actions

#### list (collection)
#### read (single)
#### create (collection)
#### update (single)
#### delete (single, none)

### Relationships
- order: Order (id, required, parent)
- product: Product (id, required)

## Customer (resource)

A registered user who can place orders.

### Properties
- id (required, readonly)
- name: string (required)
- email: string (required)
- passwordHash: string (writeonly)
- createdAt: timestamp (required, readonly)

### Actions

#### list (collection)
#### read (single)
#### create (collection)
#### update (single)
#### delete (single, none)

### Relationships
- orders: Order (url, many)
- defaultAddress: Address (embed)
```

---

## Conventions

The optional `# Conventions` section appears at the bottom of the Resourceful Document document. When absent, all defaults apply. Only include entries that override a default.

```markdown
# Conventions

- casing: snake_case
- strict: false
- actionUrls: false
```

Only change defaults if the user asks for the change. For example, don't set `actionUrls` to `false` because a design isn't including actions.

### Available Conventions

| Convention | Default | Options |
|---|---|---|
| `casing` | `camelCase` | `camelCase`, `snake_case`, `PascalCase` |
| `routing` | `kebab-case` | `kebab-case`, `snake_case`, `camelCase` |
| `pagination` | `cursor` | `cursor`, `offset`, `page` |
| `versioning` | `none` | `none`, `url` |
| `errors` | `problem+json` | `problem+json`, `standard` |
| `strict` | `true` | `true`, `false` |
| `actionUrls` | `true` | `true`, `false` |

A Resourceful Document with no `# Conventions` section produces a spec with all defaults — camelCase properties, kebab-case plural routes, cursor pagination, no versioning, Problem JSON errors, strict schemas, and action URLs.
---

## Changelog

The optional `# Changelog` section appears at the very end of the Resourceful Document, after Conventions. Entries are date-descending — most recent first. Each entry describes what changed in the domain model and briefly why if worth noting.

Claude appends a changelog entry automatically whenever it modifies the Resourceful Document.

```markdown
# Changelog

## 2025-03-01
- Added `archive` action to Document
- Changed `author` relationship from `embed` to `id` — too large to inline

## 2025-02-14
- Added `tags` relationship to Order
- Removed `priority` property — modeled as a separate resource instead

## 2025-01-30
- Initial design
```

### Guidelines

- One entry per date, even if multiple changes were made that day
- List each change as a bullet — resource, action, property, or relationship affected
- Note the reason when the decision is non-obvious or was debated
- Keep it brief — this is a log, not documentation
- "Initial design" is always the first entry at the bottom

### Breaking Changes

A breaking change is any modification that would cause existing API clients to fail. Mark these explicitly with `[breaking]` and always include a reason.

Breaking changes include:
- Removing a property, action, or relationship
- Renaming a property, action, or resource
- Changing a property type or enum values
- Changing a relationship pattern (e.g. `embed` → `id`)
- Changing an action scope (e.g. `single` → `collection`)
- Adding a required property to an existing resource

Non-breaking changes include:
- Adding a new optional property
- Adding a new action
- Adding a new resource
- Adding a new enum value
- Adding a new relationship
- Deprecating a property or action (with a sunset date)

Deprecation is always preferable to an immediate breaking removal. When Claude detects a request to remove something, it will suggest deprecating with a sunset date first unless there is a strong reason to remove immediately.

When Claude detects a breaking change it will ask for a reason before proceeding. If no good reason exists, it will suggest a non-breaking alternative — such as adding a new property alongside the old one rather than replacing it, or deprecating an action before removing it.

```markdown
# Changelog

## 2025-03-01
- [breaking] Removed `priority` property — clients were ignoring it and it created false expectations; use tags instead
- [breaking] Renamed `confirm` action to `approve` — aligns with updated business terminology; coordinate client deploys
- [deprecated] `export` action — use `download` instead, sunset 2026-06-01
- [deprecated] `legacyCode` property — use `id` instead, sunset 2026-06-01
- Added `archivedAt` timestamp property to Document

## 2025-02-14
- Added `archive` action to Document
- Changed `author` relationship from `embed` to `id` — too large to inline
```
