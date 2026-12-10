---
id: validation
title: Request validation
status: built
summary: How route schemas for params, body, querystring and headers are compiled and applied, and what a failure produces.
area: schemas
links: [schema-controller@8d996d11, shared-schemas@f28a2241, header-schema-normalization@0328aeb9, serialization@e8861558, request-lifecycle@ef2432f4, error-handling@c21c764e, route-options-context@7ddef1b8, warnings@46850cc3]
code: [lib/validation.js#validate@9e944fe6, lib/validation.js#compileSchemasForValidation@f953e6a4, lib/validation.js#validateParam@aa8dd3bd]
---
A route's `schema` may hold `params`, `body`, `querystring` (alias `query`; giving both throws `FST_ERR_SCH_DUPLICATE`) and `headers`. `response` is for output ([[serialization]]).

**Compile time** (avvio `preReady`, see [[route-registration]]). Each present part is passed to the validator compiler as `{ schema, method, url, httpPart }`, and the returned function is stored on the route context. The compiler is the route's `validatorCompiler`, else the scope's ([[schema-controller]]). Notes:

- A part is "present" when it is not `undefined`, so the boolean schemas `true` and `false` are compiled. A key that exists with the value `undefined` emits warning `FSTWRN001` ([[warnings]]).
- `body` may be `{ content: { 'media/type': { schema } } }`: one validator per content type.
- `headers` is lower-cased first ([[header-schema-normalization]]).

**Request time** (after `preValidation`). Parts are checked in a fixed order: **params, body, querystring, headers**. The first failing part ends validation; later parts are not checked.

- With a per-content-type body schema, the validator for the request's media type is used; if there is none for that type the body is **not validated**.
- A validator may return `false` (errors read from `fn.errors`, as Ajv does), `{ error }`, `{ value }` (the value replaces that part of the request, which is how coercion and defaults from non-Ajv validators reach the handler), or a promise.
- A validator that throws produces a 500, not a 400.

**Failure.** The error gets `statusCode` 400 and `code` `FST_ERR_VALIDATION` unless it already has them, plus `validation` (the raw error list) and `validationContext` (the part name). Its message comes from the `schemaErrorFormatter` ([[route-options-context]]). Then:

- `attachValidation: false` (default): the error is sent, the handler does not run ([[error-handling]]);
- `attachValidation: true`: the error is put on `request.validationError` and the handler runs.

`request.compileValidationSchema(schema, httpPart)`, `getValidationFunction` and `validateInput` expose the same machinery inside handlers.

```facts
lib/validation.js#validate: has "validateParam(context[paramsSchema], request, 'params')"
lib/validation.js#validate: has "const contentSchema = context[bodySchema][request.mediaType]"
lib/validation.js: has "error.statusCode = error.statusCode || 400"
lib/validation.js: has "error.code = error.code || 'FST_ERR_VALIDATION'"
lib/validation.js: has "err.statusCode = 500"
lib/schemas.js: has "throw new FST_ERR_SCH_DUPLICATE('querystring')"
```
