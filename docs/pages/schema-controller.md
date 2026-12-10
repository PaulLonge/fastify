---
id: schema-controller
title: Schema controller and compilers
status: built
summary: The per-scope object that holds shared schemas and decides which validator and serializer compilers are used.
area: schemas
links: [shared-schemas@f28a2241, validation@0740e64c, serialization@e8861558, plugins-encapsulation@6d460830, server-options@830652a7]
code: [lib/schema-controller.js#SchemaController@762930ab, lib/schema-controller.js#buildSchemaController@d0e3fde6]
---
Every instance has a `SchemaController` (`lib/schema-controller.js`). It owns the scope's shared schemas ([[shared-schemas]]) and its two compilers:

- the **validator compiler**: `({ schema, method, url, httpPart }) => validateFn` ([[validation]]);
- the **serializer compiler**: `({ schema, method, url, httpStatus, contentType }) => serializeFn` ([[serialization]]).

**Root.** Built in `fastify()` from the `schemaController` server option:

- `compilersFactory.buildValidator` / `buildSerializer`: factories that produce a compiler from the scope's schemas. When not given, `@fastify/ajv-compiler` and `@fastify/fast-json-stringify-compiler` are loaded. This is the only place those two packages are required.
- `validatorOptions`: defaults to `{ customOptions: {}, plugins: [] }` and is type-checked. It replaces the removed top-level `ajv` option ([[server-options]]).
- `bucket`: a factory for the schema store.

The serializer factory also receives the `serializerOpts` server option.

**Children.** Each plugin scope gets a controller whose parent is the enclosing scope's ([[plugins-encapsulation]]). It starts with a copy of the parent's schemas and inherits the compilers by walking up the parent links.

**Lazy building.** Compilers are built when a route needs one, at avvio's `preReady` ([[route-registration]]). `setupValidator` and `setupSerializer` reuse the compiler already present unless schemas were added in this scope, in which case a new compiler is built from the factory so it knows the scope's schemas. A scope that adds no schemas therefore shares its parent's compiler.

**Overrides.**

- `fastify.setValidatorCompiler(fn)` / `setSerializerCompiler(fn)` fix the compiler for a scope and mark it as custom; a custom validator compiler turns off header schema lower-casing ([[header-schema-normalization]]).
- `fastify.setSchemaController(opts)` swaps the controller for the scope, keeping the old one as parent.
- A route may pass its own `validatorCompiler` / `serializerCompiler`.

All setters throw after start ([[boot-ready]]).

```facts
lib/schema-controller.js: has "const ValidatorSelector = require('@fastify/ajv-compiler')"
lib/schema-controller.js: has "const SerializerSelector = require('@fastify/fast-json-stringify-compiler')"
lib/schema-controller.js: has "const isReady = this.validatorCompiler !== undefined && !this.addedSchemas"
lib/schema-controller.js: has "this.schemaBucket = this.opts.bucket(parent.getSchemas())"
lib/schema-controller.js: has "this.serializerCompiler = this.getSerializerBuilder()(this.schemaBucket.getSchemas(), serverOptions.serializerOpts)"
```
