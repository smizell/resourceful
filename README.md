# Resourceful

> [!NOTE]  
> Resourceful is in development and experimental at this point. If you use this, please reach out and share any issues.

Resourceful is a skill to help design APIs with LLM tools like Claude or Cursor. Resource follows [a language-oriented approach to API development](https://smizell.com/language-oriented-approach/) and provides an opinionated way to talk about an API design and map that into an OpenAPI document rather than writing OpenAPI document directly. The benefit is that people can keep their API design sessions focused on the use cases of the API and let the LLM fill in the HTTP-related details in the OpenAPI document.

This skill makes this possible by helping you write a **Resource Document** which is a loosely defined Markdown format that captures the important parts of your API design. The skill then uses instructions to generate conformant, production-ready OpenAPI documents for you.

## Installation

Register Resourceful as a plugin marketplace, then install it:

```
/plugin marketplace add smizell/resourceful-marketplace
/plugin install resourceful@smizell
```

Once installed, Claude Code will automatically use the Resourceful skill whenever you ask about API design, OpenAPI, or resource modeling.

---

## Overview

The Resourceful approach will start you with use cases to talk about what it is your users will do with your API. This should be in plain language. The Resourceful skill will then help you extract your API design from this conversation and generate what we call a Resourceful Document.

Resourceful Documents leave out the HTTP details that LLM tools can fill in for you. They have just the right amount of details that help you see what Resources, Actions, and Relationships exist in your API design.

Once you have captured the API design in a Resourceful Document, you can then generate an OpenAPI document from it. This skill will also try to help you make sure your design is consistent and capture a changelog.

---

## Focus on use cases

Good API design emerges from real conversations around how you want people to use your API. Most API design conversations include HTTP details like URLs, methods, and status codes. This muddies the discussion and makes it hard to explore and think through what your API is going to do.

Resource pushes you to start with use cases, as in, what will the API help your users do? What are your users problems? What are the steps your users will take in plain english.

An example conversation might go like this:

> **You:** I want to provide an API for managing todos. People start by viewing their todos, create a new todo, toggle a todo as complete or incomplete, archive it, edit it, etc.
>
> **Resourceful:** I see one resource — a **Todo** — with these actions: viewing the list, creating, editing, toggling complete, toggling incomplete, and archiving. A couple of questions before I write this up: when you say "toggle complete" and "toggle incomplete" — are these two separate actions, or one toggle? And when you archive a todo, does it disappear from the main list?
>
> **You:** I want two separate action. And yes I think the archived todos should be a separate view.
>
> **Resourceful:** Got it. Here's the Resourceful Document:

```markdown
# Todo App

## Todo (resource)

A task to be completed and tracked.

### Properties
- id (required, readonly)
- title: string (required)
- status: active | complete | archived (required)
- createdAt: timestamp (required, readonly)

### Actions
#### list (collection)
#### read (single)
#### create (collection)
#### update (single)
#### delete (single, none)
#### complete (single)
#### uncomplete (single)
#### archive (single)
```

Now you have a design document without all the technical details. You can quickly read it and work through it. Once you’re ready, ask the skill the map this into your OpenAPI document.

---

## Core concepts

### Resources

A resource is a thing in your system that has an identity, can be stored, and can be acted upon. If you'd give it an ID, it's probably a resource.

Good resources: `Order`, `Customer`, `Invoice`, `Product`, `Comment`

Not resources: actions (`Submit`), states (`Pending`), abstract concepts (`Authentication`)

**How to decide:** Can you ask "show me this thing" and get a meaningful answer? Can you list all of them? If yes, it's a resource.

### Properties

Properties are the scalar values that describe a resource — strings, numbers, booleans, timestamps, decimals, and enums. They are simple values, not structured objects.

```markdown
### Properties
- id (required, readonly)
- name: string (required)
- status: active | suspended (required)
- createdAt: timestamp (required, readonly)
- balance: decimal
- verified: boolean
```

**Annotations** tell Resourceful how a property behaves:

- `required` — always present in responses, required in requests if writable
- `readonly` — the server sets it, clients cannot send it
- `writeonly` — clients send it, the server never returns it (e.g. passwords)

If a property has no annotations, it is optional and read-write.

**Types** are: `string` (default), `number`, `integer`, `boolean`, `decimal`, `timestamp`, or an enum using `|` to separate values.

**If a value is a structured object, it belongs in Relationships, not Properties.**

### Actions

Actions are things you can do with a resource. Resourceful has five standard CRUD actions built in — `list`, `read`, `create`, `update`, `delete` — plus any custom actions your domain needs.

Always list all actions explicitly, including CRUD ones you want:

```markdown
### Actions
#### list (collection)
#### read (single)
#### create (collection)
#### update (single)
#### delete (single, none)
#### suspend (single)
#### reinstate (single)
```

**Scope** is where the action operates:

- `(single)` — acts on one resource: `POST /accounts/{id}/suspend`
- `(collection)` — acts on the whole collection: `POST /accounts/import`

CRUD actions have conventional scopes: `list` and `create` are collection, the rest are single.

**Response** — by default, single actions return the resource and collection actions return the list. Add `none` when there is no response body:

```markdown
#### delete (single, none)
#### notify (collection, none)
```

**Request body** — custom actions can accept properties:

```markdown
#### transfer (single)
Transfers the account balance to another account.

- destinationAccountId: string (required)
- note: string
```

**How to decide between action and resource:** If the thing you're modeling has state, history, or needs to be queried — it's probably a resource. If it's a one-time operation with no persistent identity, it's an action. A `payment` might start as an action (`pay`) but become a resource (`Payment`) once you need to list payments, check their status, or refund them.

### Relationships

Relationships connect resources to other resources. When a value in your domain is structured — an object, a list of objects, a reference to another thing — it goes here, not in Properties.

```markdown
### Relationships
- owner: User (id, required)
- billingAddress: Address (embed, required)
- lineItems: LineItem (embed, many, required)
- shipment: Shipment (url)
- tags: Tag (id, many)
```

**Integration patterns** control how the related resource appears in responses:

| Pattern | What it means | When to use |
|---|---|---|
| `embed` | Full resource data included inline | When clients always need the related data |
| `id` | Just the ID(s) of the related resource | When clients look up the related resource separately |
| `url` | A link to the related resource | When clients may or may not follow the link |

**How to decide:**

- `embed` — if clients will almost always need the data and it's not too large. Line items on an order, address on a shipment.
- `id` — if clients need to reference the related resource but not always fetch it. The customer who placed an order.
- `url` — if the relationship is optional to follow, or the related resource is large. A link to a user's full activity history.

**Cardinality:**

- Default is one. Add `many` for arrays.
- `(embed, many)` → array of inline objects
- `(id, many)` → array of IDs
- `(url, many)` → array of links

**Nested resources:**

If a resource only makes sense in the context of a parent — like a `Comment` that belongs to a `Post` — use `parent`:

```markdown
- post: Post (id, required, parent)
```

This generates nested routes: `GET /posts/{id}/comments` rather than `GET /comments`.

### Shared Types

If a structured value appears in multiple resources, define it as a `(type)` rather than a resource. Types have properties but no actions and no routes.

```markdown
## Address (type)

A postal address.

### Properties
- street: string (required)
- city: string (required)
- state: string (required)
- zip: string
```

Then reference it in relationships:

```markdown
- billingAddress: Address (embed, required)
- shippingAddress: Address (embed)
```

---

## Naming well

The language-oriented approach lives or dies on good names. A well-named API is self-explanatory. A poorly named one requires documentation to compensate for names that don't say what they mean.

### Resources

Use the word your users and stakeholders actually use. If everyone calls it a "booking" — not a "reservation" or an "appointment" — name it `Booking`. Don't translate domain language into technical language.

- Use singular nouns: `Order`, not `Orders`; `Invoice`, not `Invoicing`
- Avoid generic names that carry no meaning: `Item`, `Entity`, `Object`, `Record`, `Data`
- Avoid technical names that leak implementation: `OrderRow`, `UserRecord`, `InvoiceDTO`

### Actions

Action names should be the verb the user would use to describe what they're doing.

- Use domain verbs: `publish`, `archive`, `suspend`, `approve` — not `updateStatus`, `setFlag`, `processAction`
- Avoid HTTP verbs leaking in: `getOrder`, `postComment`, `putUser` are implementation names, not domain names
- CRUD actions (`list`, `read`, `create`, `update`, `delete`) are the exception — these are intentionally generic because they are universal operations

### Properties

Property names should match what the domain calls the value, not what the database column is named.

- Use the term stakeholders use: `totalAmount` if finance calls it that, not `calc_total` or `amt`
- Be specific: `billingAddress` and `shippingAddress`, not `address1` and `address2`
- Avoid abbreviations unless universally understood: `isbn` yes, `custId` no — use `customerId`
- Boolean properties should read as statements: `isVerified`, `isActive` — or drop the `is` if the name is clear: `verified`, `active`

### Consistency

- Use the same term for the same concept everywhere — if it's `customer` in one resource it should be `customer` in all of them, not `user` in some and `client` in others
- Keep casing consistent with your convention — camelCase throughout if that's your choice
- Enum values should be consistent in style: all lowercase, all uppercase, or all kebab-case — pick one

---

## Prefer small, focused resources

A common mistake in API design is building large resources that try to capture everything about a concept. Large resources become hard to use — their PATCH bodies are complex, their responses carry fields irrelevant to most requests, and their actions start to feel inconsistent.

Prefer many small, focused resources over fewer large ones.

**Signs a resource is too large:**

- Many optional properties that only apply in certain states
- Actions that only make sense for some instances of the resource
- Different consumers only ever use different subsets of the properties
- The resource description requires "and" to explain what it is

**How to split:**

If an `Order` has shipping properties that only exist after it ships, consider a separate `Shipment` resource. If a `User` has billing details that only apply to paid accounts, consider a `Subscription` resource. The relationship between them is cheap — the complexity inside a large resource is not.

```markdown
## Order (resource)

A customer's request to purchase products.

### Relationships
- shipment: Shipment (url)        ← separate resource, not properties on Order
- subscription: Subscription (url) ← separate resource, not properties on User
```

**Splitting later is a breaking change. Starting small is not.**

Adding a new resource is always non-breaking. Splitting an existing resource into two means removing properties from the original — which is breaking. When in doubt, lean toward a separate resource early.

---

## Walkthrough: designing a library system

Let's design a library system — books, members, and loans — starting from use cases.

### Step 1: Describe what users do

Start by describing use cases in plain language, as if explaining to a colleague:

> A librarian adds books to the collection. Members browse available books and reserve ones they want. When a member comes in, the librarian checks out a book to them as a loan. The member returns it later. If a book is overdue, the librarian can flag it. Members can also be suspended if they have too many overdue loans.

### Step 2: Spot the resources and actions

Reading back through that description:

- **Book** — added, browsed, reserved, checked out, returned. A book has state (`available`, `on-loan`, `reserved`).
- **Member** — created, can be suspended, has loans. Has state (`active`, `suspended`).
- **Loan** — created when a book is checked out, closed when returned, can be flagged overdue. Has its own identity and history — so it's a resource, not just a status on Book.

Actions spotted: `reserve` on Book, `checkout` and `return` on Loan, `suspend` on Member.

### Step 3: Agree on terminology

Before writing the doc, confirm the terms:

- Is it `checkout` or `borrow`? Is it `return` or `checkin`? Pick one and use it everywhere.
- Is it `member` or `patron`? Is it `loan` or `borrowing`?
- Is the overdue flag an action (`flag`) or a status change (`markOverdue`)?

In this example the library uses: `member`, `loan`, `reserve`, `checkout`, `return`, `suspend`, `reinstate`.

### Step 4: Write the Resourceful Document

```markdown
# Library System

## Book (resource)

A title available in the library collection.

### Properties
- id (required, readonly)
- title: string (required)
- author: string (required)
- isbn: string (required)
- status: available | on-loan | reserved (required, readonly)
- addedAt: timestamp (required, readonly)

### Actions
#### list (collection)
#### read (single)
#### create (collection)
#### update (single)
#### delete (single, none)
#### reserve (single)
Reserves an available book for a member.

### Relationships
- loans: Loan (url, many)

## Member (resource)

A registered library card holder.

### Properties
- id (required, readonly)
- name: string (required)
- email: string (required)
- memberSince: timestamp (required, readonly)
- status: active | suspended (required, readonly)

### Actions
#### list (collection)
#### read (single)
#### create (collection)
#### update (single)
#### delete (single, none)
#### suspend (single)
Suspends a member with too many overdue loans.
#### reinstate (single)
Reinstates a suspended member.

### Relationships
- activeLoans: Loan (url, many)

## Loan (resource)

A record of a book being borrowed by a member.

### Properties
- id (required, readonly)
- checkedOutAt: timestamp (required, readonly)
- dueAt: timestamp (required, readonly)
- returnedAt: timestamp (readonly)
- status: active | returned | overdue (required, readonly)

### Actions
#### list (collection)
#### read (single)
#### create (collection)
Checks out a book to a member.
#### return (single, none)
Returns the book and closes the loan.

### Relationships
- book: Book (id, required)
- member: Member (id, required)

# Changelog

## 2025-03-01
- Initial design
```

Notice a few things: `status` on both Book and Member is `readonly` because the system manages it, not the user directly. The Loan's `create` action has a description because it's doing something meaningful — checking out a book — not just storing data. And `book` and `member` on Loan use `id` rather than `embed` because clients fetching a loan list don't need the full book and member data every time.

---

## Quick reference

### Document structure

```
# Domain Name

## TypeName (type)        ← shared structured type, no routes
## ResourceName (resource) ← has routes and actions

### Properties
- name: type (annotations)

### Actions
#### actionName (scope, response?)
description
- requestProperty: type (annotations)

### Relationships
- name: ResourceName (pattern, annotations)

# Conventions
- convention: value

# Changelog

## YYYY-MM-DD
- change description
```

### Property annotations

| Annotation | Meaning |
|---|---|
| `required` | Always present |
| `readonly` | Server-set, not accepted from client |
| `writeonly` | Accepted from client, never returned |

### Property types

`string` · `number` · `integer` · `boolean` · `decimal` · `timestamp` · `value1 | value2`

### Action scopes and responses

| Scope | Route | Default response |
|---|---|---|
| `(single)` | `POST /resources/{id}/action` | Returns the resource |
| `(collection)` | `POST /resources/action` | Returns the collection |
| `(single, none)` | `POST /resources/{id}/action` | No body |
| `(collection, none)` | `POST /resources/action` | No body |

### Relationship patterns

| Pattern | Annotations | Meaning |
|---|---|---|
| `embed` | `required`, `many`, `parent` | Inline data |
| `id` | `required`, `many`, `parent` | Foreign key(s) |
| `url` | `required`, `many`, `parent` | Hyperlink(s) |

### Conventions

| Convention | Default | Options |
|---|---|---|
| `casing` | `camelCase` | `camelCase`, `snake_case`, `PascalCase` |
| `routing` | `kebab-case` | `kebab-case`, `snake_case`, `camelCase` |
| `pagination` | `cursor` | `cursor`, `offset`, `page` |
| `versioning` | `none` | `none`, `url` |
| `errors` | `problem+json` | `problem+json`, `standard` |
| `strict` | `true` | `true`, `false` |
| `actionUrls` | `true` | `true`, `false` |

---

## Roadmap

This section outlines some missing concepts from this skill. I’ll be looking into these later to see if I want to add them.

### Idempotency
Idempotency keys allow clients to safely retry non-idempotent requests (creates, custom actions) without risk of duplicates. Critical for payments and order creation. Standard approach is an `Idempotency-Key` request header.

### Rate limiting
Most production APIs enforce rate limits. Standard response headers (`X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset`) and a `429 Too Many Requests` error response are not yet generated by Resourceful.

### Async operations
Some actions cannot complete synchronously — file processing, report generation, bulk operations. The standard pattern is a `202 Accepted` response with a link to a job or status resource the client can poll. Resourceful does not yet support expressing async actions in the Resourceful Document.

### Sorting and filtering
Resourceful notes that filtering and sorting parameters should be added manually to list operations after generation, but provides no conventions for how to name or structure them. A consistent approach (`?sort=createdAt&order=desc`, `?filter[status]=active`) is planned.

### Batch operations and partial success
Creating, updating, or deleting multiple resources in one request with a mixed success/failure response is not addressed. The `import` collection action pattern handles simple bulk creation but not partial failure response shapes.

### Conditional requests
`ETag` and `If-Match` headers for optimistic concurrency — preventing two clients from overwriting each other's changes — are not yet supported.

### Sparse fieldsets
Allowing clients to request only specific fields (`?fields=id,name,status`) to reduce response size is not addressed.

### Health and meta endpoints
`GET /health`, `GET /status`, and `GET /version` are nearly universal in production APIs but are not domain resources. Resourceful has no convention for these.

### CORS
Cross-origin resource sharing headers and documentation are not generated. Relevant for any browser-consumed API.

### Content negotiation
Resourceful defaults to `application/json` for all responses. Multiple response format support is not addressed.
