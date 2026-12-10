---
id: boot-ready
title: Boot sequence and ready()
status: built
summary: How plugins load through avvio, what ready() does, and what gets locked once the instance has started.
area: entry
links: [instance-factory@d8d2711e, plugins-encapsulation@6d460830, hooks-application@67e24130, route-registration@bff0bb1d, server-listen@27d7f6c3, inject@910c817c, error-codes@27503be1, docs-vs-code@ee436ee8]
code: [fastify.js#ready@545@b8bc333b]
---
Plugin loading is done by avvio, created with `autostart: false`: nothing loads until something asks for it. `register`, `after`, `ready`, `onClose` and `close` are avvio methods exposed on the instance; fastify replaces `ready` with its own and keeps avvio's as an internal boot function.

**`fastify.ready(cb?)`**

1. The first call creates one promise (`Promise.withResolvers()`); every later call while booting gets the same promise, so the boot runs once.
2. On the next tick avvio boots: plugins run in registration order, each in its scope ([[plugins-encapsulation]]).
3. avvio emits `preReady`: routes freeze their hook lists and compile schemas ([[route-registration]]), and the core close handler is registered ([[server-close]]).
4. avvio emits `start`: the instance is marked **started**.
5. `onReady` hooks run across the instance tree ([[hooks-application]]).
6. The promise resolves with the instance (or the callback gets `(null, fastify)`).

`listen()` and `inject()` call `ready()` themselves ([[server-listen]], [[inject]]).

**Errors.** avvio's errors are translated to fastify codes with the original kept as `cause`; for example both avvio timeouts become `FST_ERR_PLUGIN_TIMEOUT`. The timeout is `pluginTimeout`, 10000 ms by default; a non-numeric value falls back to the default. (`docs/Reference/Server.md` names a different error code: [[docs-vs-code]].)

**Locked after start.** These throw `FST_ERR_INSTANCE_ALREADY_STARTED` or their own "after start" code: adding routes, hooks, schemas, decorators, content-type parsers, constraint strategies; and `setErrorHandler`, `setNotFoundHandler`, `setValidatorCompiler`, `setSerializerCompiler`, `setReplySerializer`, `setSchemaController`, `setSchemaErrorFormatter`, `setChildLoggerFactory`, `setGenReqId`.

`fastify.after()` runs a callback once the plugins registered so far have loaded.

```facts
fastify.js: has "this[kState].readyResolver = Promise.withResolvers()"
fastify.js: has "avvio.on('start', () => (fastify[kState].started = true))"
fastify.js: has "use: 'register'"
lib/errors.js: has "AVV_ERR_READY_TIMEOUT: codes.FST_ERR_PLUGIN_TIMEOUT,"
lib/errors.js: has "AVV_ERR_PLUGIN_EXEC_TIMEOUT: codes.FST_ERR_PLUGIN_TIMEOUT"
build/build-validation.js: pluginTimeout = 10000
```
