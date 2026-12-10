---
id: serialization
title: Response serialization
status: built
summary: How a payload becomes a string: which serializer wins, how response schemas are chosen by status and content type.
area: schemas
links: [reply-send@5bd323f1, validation@0740e64c, schema-controller@8d996d11, hooks-reply@87cd93f9, error-handling@c21c764e]
code: [lib/schemas.js#getSchemaSerializer@f8ed0751, lib/validation.js#compileSchemasForSerialization@3cccb53a, lib/reply.js#serialize@7dd0c37f]
---
Serialization applies to payloads that `reply.send()` treats as JSON: objects, arrays, numbers, booleans, `null` ([[reply-send]]). It runs after `preSerialization` hooks.

**Which serializer** (`preSerializationHookEnd` in `lib/reply.js`), first match wins:

1. the one set for this reply with `reply.serializer(fn)`;
2. the scope's default set with `fastify.setReplySerializer(fn)`, called with `(payload, statusCode)`;
3. the route's compiled response schema for the reply's status and content type;
4. `JSON.stringify`.

**Response schemas.** `schema.response` maps status keys to schemas. Keys must be a status (`200`), a class (`2xx`) or `default`; anything else throws `FST_ERR_SCH_RESPONSE_SCHEMA_NOT_NESTED_2XX` at compile time. A value may be `{ content: { 'media/type': { schema } } }` for per-content-type schemas. Compilation uses the route's `serializerCompiler`, else the scope's ([[schema-controller]]); the default is fast-json-stringify, which also drops properties not in the schema.

**Lookup** (`getSchemaSerializer`): exact status, then the `Nxx` class, then `default`. With a content map: the reply's media type, then `*/*`. If a content map exists for the status but nothing matches the reply's content type, serialization **fails** with `FST_ERR_MISSING_CONTENTTYPE_SERIALIZATION_FN` instead of falling back to `JSON.stringify`, so data is not sent unfiltered by mistake. (The error fallback uses the same lookup without failing: [[error-handling]].)

**Errors.** A serializer that throws sends the error down the error path, with `error.serialization` set to the route's `config`.

**On demand.** `reply.getSerializationFunction(statusOrSchema, contentType)`, `reply.compileSerializationSchema(schema, status, contentType)` and `reply.serializeInput(data, schemaOrStatus, contentType)` let a handler use the route's serializers or compile a schema once; compiled functions are cached per route, up to 100 entries per schema.

```facts
lib/validation.js: has "const scChecker = /^[1-5](?:\\d{2}|xx)$|^default$/"
lib/schemas.js#getSchemaSerializer: has "const fallbackStatusCode = (statusCode + '')[0] + 'xx'"
lib/schemas.js: has "if (contentSchema['*/*']) {"
lib/reply.js#serialize: has "{ failClosed: true }"
lib/reply.js#serialize: has "return JSON.stringify(data)"
lib/reply.js: has "cachedFns = new Fifo(100)"
```
