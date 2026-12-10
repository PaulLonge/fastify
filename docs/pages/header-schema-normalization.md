---
id: header-schema-normalization
title: Header schemas are lower-cased
status: built
summary: Why and how a headers schema is rewritten to lower-case names before it is compiled, and the cases it cannot cover.
area: schemas
links: [validation@0740e64c, warnings@46850cc3, schema-controller@8d996d11]
code: [lib/validation.js#lowerCaseHeadersSchema@a8a599d3]
---
Node.js delivers header names in lower case, while people write schemas with names like `Content-Type` or `X-Api-Key`. A schema that says `required: ['X-Api-Key']` would never match the request object and the check would silently not apply. So fastify rewrites the `headers` schema before compiling it ([[validation]]).

`lowerCaseHeadersSchema` in `lib/validation.js` walks the whole schema and lower-cases every place a header name can appear:

- keys of `properties`;
- entries of `required`;
- `dependencies`, `dependentRequired` and `dependentSchemas`: the trigger keys and the dependent names;
- `enum` and `const` values inside `propertyNames`;
- and it recurses into subschemas (`allOf`, `anyOf`, `oneOf`, `not`, `if`/`then`/`else`, and the like).

`patternProperties` keys are regular expressions and are left untouched: a pattern meant to match header names must itself be written for lower case.

The rewrite is **skipped** when:

- a custom validator compiler is in use (the schema may not be JSON Schema at all, for example Joi or TypeBox objects);
- the schema is not a plain object (boolean schemas, class instances).

Two situations cannot be normalised, and each emits a security warning once per route ([[warnings]]):

- **`FSTSEC002`**: the headers schema points to an external `$ref`. The referenced schema keeps its original case.
- **`FSTSEC003`**: a `$ref` is used inside `propertyNames`.

In both the fix is on the schema author's side: write the referenced header names in lower case.

```facts
lib/validation.js#lowerCaseHeadersSchema: has "normalized[prop.toLowerCase()] = lowerCaseHeadersSchema(value[prop], insidePropertyNames)"
lib/validation.js#lowerCaseHeadersSchema: has "case 'patternProperties': {"
lib/validation.js: has "FSTSEC002(method, url, externalRef)"
lib/validation.js: has "FSTSEC003(method, url, propertyNamesRef)"
```
