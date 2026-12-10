---
id: hooks-request
title: Request-side hooks
status: built
summary: onRequest, preParsing, preValidation, preHandler, onTimeout and onRequestAbort: when each runs and what an error does.
area: lifecycle
links: [hooks-overview@5a542a56, hooks-reply@87cd93f9, request-lifecycle@ef2432f4, content-type-parser@de88ac55, validation@0740e64c, error-handling@c21c764e, handler-timeout@77590418, route-handler-entry@cfc840d3]
code: [lib/hooks.js#hookRunnerGenerator@094ef262, lib/hooks.js#preParsingHookRunner@5c493512, lib/hooks.js#onRequestAbortHookRunner@4dabf68d]
---
In execution order ([[request-lifecycle]]):

**`onRequest(request, reply, done)`** runs first, right after the request and reply objects exist ([[route-handler-entry]]). `request.body` is not set yet.

**`preParsing(request, reply, payload, done)`** receives the raw request stream as `payload`. Passing a new stream to `done(null, stream)`, or returning one from an async hook, replaces the stream that the body parser will read ([[content-type-parser]]). It runs for every method, including bodyless ones.

**`preValidation(request, reply, done)`** runs after the body is parsed and before schema validation, so it may change `request.body` ([[validation]]).

**`preHandler(request, reply, done)`** runs after validation, just before the handler.

For these four, when a hook errors (callback error, throw, or rejection), the remaining hooks and the handler are skipped and the error is sent with `reply.send(err)`, which leads to [[error-handling]]. When a hook sends a reply itself, the rest is skipped silently.

Two hooks sit outside the main line:

**`onTimeout(request, reply, done)`** runs when the socket times out, which only happens with a `connectionTimeout` above 0. The socket listener is installed only for routes that have this hook. Its result is ignored. It is not related to the handler timeout ([[handler-timeout]]).

**`onRequestAbort(request, done)`** runs when the raw request emits `close` and was aborted by the client. Errors are logged ("onRequestAborted hook failed") and otherwise ignored. There is no reply argument: the connection is gone.

Async hooks must not declare the callback parameter ([[hooks-overview]]): at most 2 parameters for `onRequest`, `preValidation`, `preHandler`, `onTimeout`; 3 for `preParsing`; exactly 1 for `onRequestAbort`.

```facts
lib/hooks.js#preParsingHookRunner: has "reply.sent"
lib/route.js: has "request.raw.socket._meta = { context, request, reply, onTimeout: handleTimeout }"
lib/route.js: has "if (context.onRequestAbort !== null) {"
lib/log-controller.js: has "'onRequestAborted hook failed'"
```
