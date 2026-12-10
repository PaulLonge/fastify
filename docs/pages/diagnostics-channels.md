---
id: diagnostics-channels
title: Diagnostics channels
status: built
summary: The two node:diagnostics_channel hooks fastify publishes: instance creation and handler tracing.
area: lifecycle
links: [instance-factory@d8d2711e, request-lifecycle@ef2432f4, not-found@ecd472c4, error-handling@c21c764e]
code: [lib/handle-request.js#preHandlerCallbackInner@6292c02f, lib/wrap-thenable.js@743fe60e]
---
Fastify publishes to `node:diagnostics_channel` in two places, so that tracing and APM tools can attach without patching it. Both cost nothing when nobody subscribes.

**`fastify.initialization`** (a plain channel). Published once at the end of `fastify()` with `{ fastify }`, the new root instance ([[instance-factory]]). A subscriber can add hooks or decorators to every application created in the process.

**`fastify.request.handler`** (a tracing channel, so the real channel names are `tracing:fastify.request.handler:start`, `:end`, `:asyncStart`, `:asyncEnd`, `:error`). It wraps the **handler step** of the lifecycle: what runs after `preHandler` hooks ([[request-lifecycle]]).

The message is one object per request, also stored as `reply[kDiagnosticsStore]`:

- `request`, `reply`;
- `route: { url, method }` from the route config;
- `async`: `false` at start, set when the handler returned a promise;
- `error`: set when the step failed.

Behaviour, from `lib/handle-request.js` and `lib/wrap-thenable.js`:

- `start` runs the handler inside the channel's stores, so `AsyncLocalStorage` bound to the channel is active in the handler.
- A `preHandler` error, a synchronous throw, or a rejected promise publishes `error`. Before publishing, the reply's status code is set from the error, so subscribers read the status the client will get.
- For promise-returning handlers, `asyncStart` and `asyncEnd` surround the sending of the resolved value.
- An error handler that returns a promise is tracked with the same store ([[error-handling]]).

Not traced: requests on a not-found context ([[not-found]]), and anything that fails before the handler step is reached other than through `preHandler` (for example validation errors sent directly).

Tests: `test/diagnostics-channel/`.

```facts
fastify.js: has "const initChannel = diagnostics.channel('fastify.initialization')"
fastify.js: has "initChannel.publish({ fastify })"
lib/handle-request.js: has "const channels = diagnostics.tracingChannel('fastify.request.handler')"
lib/handle-request.js: has "if (!channels.hasSubscribers || context[kFourOhFourContext] === null) {"
lib/wrap-thenable.js: has "channels.asyncEnd.publish(store)"
```
