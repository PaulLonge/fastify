---
id: server-options
title: Server options and initialConfig
status: built
summary: How the options passed to fastify() are checked, defaulted and frozen into initialConfig.
area: server
links: [timeouts-and-limits@f01a4c2a, router-options@21b6423d, instance-factory@d8d2711e, build-generated@7ffaa6bd, request-id@b9022f6f, docs-vs-code@ee436ee8]
code: [fastify.js#processOptions@059eb705, lib/initial-config-validation.js@14426e4b, build/build-validation.js#defaultInitOptions@1d8f250c]
---
`processOptions` in `fastify.js` runs first. It rejects a non-object (`FST_ERR_OPTIONS_NOT_OBJ`), shallow-copies the options, and then:

- rejects the removed `ajv` option with `FST_ERR_AJV_OPT_REMOVED` (Ajv settings now go through `schemaController`, see [[schema-controller]]);
- checks `routerOptions.querystringParser` and `schemaController.bucket` are functions;
- validates `bodyLimit`;
- normalises `requestIdHeader` ([[request-id]]);
- applies defaults for the numeric limits ([[timeouts-and-limits]]);
- builds the router options ([[router-options]]).

The options are then validated by `getSecuredInitialConfig`: a deep clone is run through a generated Ajv validator ([[build-generated]]) that removes unknown keys, fills defaults and coerces types. A failure throws `FST_ERR_INIT_OPTS_INVALID`. The result is deep-frozen and exposed as `fastify.initialConfig`. Its `https` value is reduced to `true` unless it was a boolean, `null` or `{ allowHTTP1 }`, so certificates never appear in it.

Defaults come from one object, `defaultInitOptions`, written in `build/build-validation.js` and copied into the generated validator.

Options not covered by that schema (logger, `serverFactory`, `genReqId`, `trustProxy`, `rewriteUrl`, `frameworkErrors`, `clientErrorHandler`, and so on) are read directly where they are used.

Type note: `fastify.d.ts` types `requestIdHeader` as `string | false`, while the code also accepts `true` ([[docs-vs-code]]).

```facts
build/build-validation.js: pluginTimeout = 10000
build/build-validation.js: requestIdHeader = false
build/build-validation.js: exposeHeadRoutes = true
build/build-validation.js: allowErrorHandlerOverride = false
build/build-validation.js: onProtoPoisoning = error
build/build-validation.js: onConstructorPoisoning = error
build/build-validation.js: removeAdditional = true
build/build-validation.js: useDefaults = true
build/build-validation.js: coerceTypes = true
fastify.js: code-has "if (options.ajv !== undefined) {"
lib/initial-config-validation.js: has "return Object.freeze(object)"
fastify.d.ts: has "requestIdHeader?: string | false,"
```
