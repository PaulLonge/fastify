---
id: symbols
title: Internal symbols
status: built
summary: Fastify keeps its internal state under Symbol keys; where they are defined and what the main ones hold.
area: shared
links: [instance-factory@d8d2711e, plugins-encapsulation@6d460830, route-options-context@7ddef1b8, plugin-metadata@9b9d5650, architecture@8626586b]
code: [lib/symbols.js@bddfadc6]
---
Internal state on the instance, request, reply and route context is stored under `Symbol` keys rather than string properties. That keeps it out of the way of decorators and user properties, and out of `Object.keys`. All of them are declared in one file, `lib/symbols.js`, as a plain object of about sixty entries that the other modules destructure. The file imports nothing ([[architecture]]).

They are created with `Symbol('fastify.something')`, not `Symbol.for`, so they are **private to one loaded copy of fastify**: code outside cannot obtain them by name, and two copies of fastify in one process do not share them. They are not a public API.

The ones that explain the most when reading the code:

| Symbol | On | Holds |
| --- | --- | --- |
| `kState` | instance | `listening`, `closing`, `started`, `ready`, `booting`, `aborted`, `readyResolver` |
| `kChildren` | instance | child scopes ([[plugins-encapsulation]]) |
| `kHooks` | instance | the scope's hook lists |
| `kRoutePrefix` | instance | the scope's prefix |
| `kRequest`, `kReply` | instance | the scope's `Request` / `Reply` classes |
| `kSchemaController` | instance | [[schema-controller]] |
| `kContentTypeParser` | instance | [[content-type-parser]] |
| `kErrorHandler` | instance | head of the error handler chain |
| `kFourOhFourContext` | instance, context | the scope's 404 context |
| `kOptions` | instance | the processed server options |
| `kRouteContext` | request, reply | the route's `Context` ([[route-options-context]]) |
| `kReplyHeaders`, `kReplyIsError`, `kReplyHijacked`, `kReplyTrailers` | reply | reply state |
| `kRequestSignal`, `kTimeoutTimer` | request | [[handler-timeout]] |

Tests reach internals by requiring `lib/symbols.js` directly.

A different family uses the **global** registry on purpose, because other packages must be able to set them: `Symbol.for('plugin-meta')`, `Symbol.for('skip-override')`, `Symbol.for('fastify.display-name')` and `Symbol.for('registered-plugin')` in `lib/plugin-utils.js` ([[plugin-metadata]]).

```facts
lib/symbols.js: has "kState: Symbol('fastify.state'),"
lib/symbols.js: has "kRouteContext: Symbol('fastify.context'),"
lib/symbols.js: has "kSupportedHTTPMethods: Symbol('fastify.acceptedHTTPMethods'),"
lib/symbols.js: lacks "Symbol.for("
lib/symbols.js: lacks "require("
```
