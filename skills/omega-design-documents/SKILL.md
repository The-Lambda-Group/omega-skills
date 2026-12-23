---
name: omega-design-documents
description: Use when a database page should hold a result kept current from another database page (a count, sum, minimum or maximum per group, or one row per mapped value): create, check the status of, read, update (it merges), resume, rebuild or delete a Design Document block by Path with the block_design_document_* tools.
---

Announce: "I will read `Notes/Skills/omega-design-documents` first before doing anything."

**Parent skill: `omega-navigation`.** If you have not invoked `omega-navigation` yet, invoke it
first — it establishes how to find your bearings in a workspace — then come back here.

**Workspace notes:** read `Notes/Skills/SKILL_NAME_HERE` in your default workspace, where SKILL_NAME_HERE is this skill's `name`.

# Omega Design Documents

A Design Document block, on a page, keeps an **Output Page** (a database page) current from an
**Input Table** (another database page). It runs a **Map method** on every row, and optionally a
**Reduce method** per key, as a **Service Account**, and writes one Output Page row per key. Every
reference is a Path (`Page`, or `Page@Name` for a block), never an id.

## Before you create one

- **Input Table:** an existing database page (`omega-database-pages`).
- **Output Page:** an existing database page you make, with exactly the text columns `Key`
  (primary key) and `Value`. The block never creates, owns or changes it.
- **Service Account:** an existing service account block, named `Page@Name`. You need read and
  write permission on it (its owner, or an Admin of the workspace); without it, create and update
  are refused with `PERMISSION_DENIED_EXCEPTION`.
- **Methods:** methods of a component on a page (`omega-components`). The Map binds `Result` to
  `[Key Value]`; the Reduce must be associative and commutative (a sum, count, minimum or maximum).
  A method must finish quickly: one that never returns is not stopped for you.

## The worked example

It counts the rows of `Orders` per `Group` into `Orders per group`, as `Reports@counter`, with the
methods `map-group` and `sum` of protocol `CountMethods` on the page `Libraries/count-methods`.
`WORKSPACE_ID` is your Session Workspace's app id.

Create — `block_design_document_create`:

```json
{"app_id": "WORKSPACE_ID", "path": "Reports@orders-per-group", "input": "Orders", "output": "Orders per group", "service_account": "Reports@counter", "map_page": "Libraries/count-methods", "map_protocol": "CountMethods", "map_method": "map-group", "reduce_page": "Libraries/count-methods", "reduce_protocol": "CountMethods", "reduce_method": "sum"}
```

Wait — `block_design_document_status`, every few seconds until `state` is `in sync`
(`running` means the engine is catching up; `failed` carries the method's error message):

```json
{"app_id": "WORKSPACE_ID", "path": "Reports@orders-per-group"}
```

Read the result — `query`. Expect Key `["A"]` with Value `2` and Key `["B"]` with Value `1`.
The rows land a moment after `in sync`; read again if one is missing.

```json
{"app_id": "WORKSPACE_ID", "page_path": "Orders per group", "limit": 100}
```

Read the document — `block_design_document_get`:

```json
{"app_id": "WORKSPACE_ID", "path": "Reports@orders-per-group"}
```

Update — `block_design_document_update`. It MERGES: send only the fields to change, every field
you leave out is kept. A method is three fields together. An update that names no field is
refused. A Reduce cannot be removed by an update: delete the block and create it again.

```json
{"app_id": "WORKSPACE_ID", "path": "Reports@orders-per-group", "reduce_page": "Libraries/count-methods", "reduce_protocol": "CountMethods", "reduce_method": "sum"}
```

Resume a `failed` document after its method is fixed — `block_design_document_resume`; replay it
from the start — `block_design_document_rebuild` (both writes):

```json
{"app_id": "WORKSPACE_ID", "path": "Reports@orders-per-group"}
```

Delete — `block_design_document_delete`. The document stops; the Output Page keeps its rows, and
the Input Table, Output Page and Service Account stay:

```json
{"app_id": "WORKSPACE_ID", "path": "Reports@orders-per-group"}
```

## Refusals

| Error | Meaning |
|---|---|
| `QO_DESIGN_DOCUMENT_NOT_A_DATABASE_PAGE` | the Input Table or Output Page is not a database page |
| `QO_DESIGN_DOCUMENT_OUTPUT_SCHEMA` | the Output Page's columns are not exactly `Key` (primary key) and `Value` |
| `QO_DESIGN_DOCUMENT_SERVICE_ACCOUNT_MISSING` | the Service Account path is not a service account block |
| `QO_DESIGN_DOCUMENT_CROSS_APP` | a referenced page is in another workspace |
| `QO_DESIGN_DOCUMENT_MAP_REQUIRED` | no Map method was named |
| `QO_DESIGN_DOCUMENT_REFERENCED` | you tried to delete a page or account a document refers to: delete the block first |
| `QO_DESIGN_DOCUMENT_COLUMNS_REFERENCED` | you tried to change the columns of a page a document refers to |
| `PERMISSION_DENIED_EXCEPTION` | you lack permission on the block or on its Service Account |

Never pass an id where a Path is asked for, and never change the Output Page's columns.
