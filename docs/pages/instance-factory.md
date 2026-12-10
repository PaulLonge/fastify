---
id: instance-factory
title: The fastify() factory
status: built
summary: What fastify(options) builds, in which order, and what the module exports.
area: entry
links: [architecture@8626586b, server-options@830652a7, boot-ready@ad53fd89, plugins-encapsulation@6d460830, diagnostics-channels@65ae6fc4, not-found@ecd472c4]
code: [fastify.js#fastify@454eee81]
---
`fastify(options)` returns the root instance: a plain object whose properties are mostly symbol-keyed state ([[symbols]]) plus the public methods. Child instances made by `register` inherit from it through the prototype chain ([[plugins-encapsulation]]).

Order of construction, as written in `fastify.js`:

1. `processOptions` checks and defaults the options ([[server-options]]).
2. `buildRouting` creates the router wrapper ([[route-registration]]) and `build404` the not-found machinery ([[not-found]]).
3. `wrapRouting` produces the HTTP handler (URL rewrite and async constraints, see [[url-errors-rewrite]]).
4. `createServer` builds the Node.js server and the `listen` function ([[server-listen]]).
5. The root schema controller is built ([[schema-controller]]).
6. The instance object is created, then avvio is attached with `autostart: false` and `register` exposed as avvio's `use` ([[boot-ready]]).
7. A default not-found handler is set and the router is configured.
8. `clientError` is bound on the server ([[client-errors]]).
9. The `fastify.initialization` diagnostics channel is published when it has subscribers ([[diagnostics-channels]]).

The instance supports `await using`: `Symbol.asyncDispose` calls `close()`.

The instance is also a thenable through avvio, so `await fastify` waits for plugins loaded so far; the type reflects this ([[types-overview]]).

Module exports: the function itself, plus `fastify.fastify`, `fastify.default`, `fastify.errorCodes` ([[error-codes]]) and `fastify.LogController` ([[log-controller]]).

```facts
fastify.js: has "autostart: false"
fastify.js: has "diagnostics.channel('fastify.initialization')"
fastify.js: has "fastify[Symbol.asyncDispose] = function dispose"
fastify.js: has "module.exports.errorCodes = errorCodes"
fastify.js: has "module.exports.LogController = LogController"
```
