---
id: shared-schemas
title: Shared schemas (addSchema)
status: built
summary: How schemas added with addSchema are stored, scoped and made available to route schemas through $ref.
area: schemas
links: [schema-controller@8d996d11, validation@0740e64c, serialization@e8861558, plugins-encapsulation@6d460830]
code: [lib/schemas.js#Schemas@80b5cdc6, lib/schemas.js#normalizeSchema@4b80267a, fastify.js#addSchema@ec214e95]
---
`fastify.addSchema(schema)` stores a reusable JSON Schema so route schemas can point to it with `$ref`. The store is the `Schemas` class in `lib/schemas.js`, one per scope, held by the scope's [[schema-controller]].

Rules of `Schemas.add`:

- The schema is **deep-cloned** on the way in, so later changes to the caller's object have no effect.
- It must have a `$id`, else `FST_ERR_SCH_MISSING_ID`.
- An `$id` already present in the scope throws `FST_ERR_SCH_ALREADY_PRESENT`.
- Fluent schema builders (objects flagged as fluent schemas) are converted with `valueOf()` first.

Scoping:

- `addSchema` adds to the current scope **and to every child scope that already exists**.
- A scope created later starts with a copy of its parent's schemas ([[plugins-encapsulation]]).
- Nothing travels upwards: a schema added in a plugin is unknown to the parent and to siblings.
- `addSchema` throws after the instance has started.

`fastify.getSchemas()` returns a shallow copy of the scope's store; `fastify.getSchema(id)` returns one schema.

How the schemas reach validation: they are given to the compiler factories when the scope's compiler is built, so the resolving of `$ref` is done by the compiler (Ajv or fast-json-stringify by default), not by fastify ([[validation]], [[serialization]]).

**Route schema normalisation.** Before compiling, `normalizeSchema` prepares each route's schema once (it marks the object as visited):

- `query` is renamed to `querystring`;
- fluent schemas in any part are converted with `valueOf()`;
- in `body.content` and `response[status].content`, every media type entry must have a `schema`, else `FST_ERR_SCH_CONTENT_MISSING_SCHEMA`.

```facts
lib/schemas.js: has "const fastClone = require('rfdc')({ circles: false, proto: true })"
lib/schemas.js: has "throw new FST_ERR_SCH_MISSING_ID()"
lib/schemas.js: has "throw new FST_ERR_SCH_ALREADY_PRESENT(id)"
lib/schemas.js: has "routeSchemas[kSchemaVisited] = true"
fastify.js#addSchema: has "this[kChildren].forEach(child => child.addSchema(schema))"
```
