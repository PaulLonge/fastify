---
id: handler-timeout
title: handlerTimeout
status: built
summary: A per-request time limit on the whole lifecycle, signalled through request.signal and answered with a 503.
area: routing
links: [timeouts-and-limits@f01a4c2a, route-handler-entry@cfc840d3, request-object@9908f238, error-handling@c21c764e, not-found@ecd472c4, hooks-request@cc07c6be, docs-vs-code@ee436ee8]
code: [lib/route.js#routeHandler@2ece7f06, lib/route.js#validateHandlerTimeoutOption@b0c4917e]
---
`handlerTimeout` limits how long a request may take from the moment `routeHandler` starts until the reply is sent. It is off by default (0). It can be set for the server and overridden per route; a route value must be an integer from 1 to 2147483647, else `FST_ERR_ROUTE_HANDLER_TIMEOUT_OPTION_NOT_INT` ([[timeouts-and-limits]]).

**Arming.** When the route's effective value is above 0, `routeHandler` creates an `AbortController` for the request and starts a timer, before the first hook ([[route-handler-entry]]). Routes without a timeout pay nothing.

**When the timer fires**

1. If the reply is already sent (or hijacked): nothing.
2. The signal is aborted with an `FST_ERR_HANDLER_TIMEOUT` error (status 503, message naming the timeout and the route url). Listeners on `request.signal` run synchronously.
3. If a listener sent the reply: nothing more.
4. If response headers are already on the wire (a stream in progress): the raw response is destroyed with the error. No second response is attempted.
5. Otherwise the error is sent through the normal error path, so `onError` hooks and error handlers see it ([[error-handling]]).

**The handler keeps running.** Fastify cannot stop user code. The timeout only answers the client and aborts the signal; work that should stop must observe `request.signal` ([[request-object]]), for example by passing it to `fetch`.

**Clearing.** The timer is cleared when the response finishes, when the client disconnects (which also aborts the signal), and by `reply.hijack()`.

**Not the same as** `connectionTimeout` / `requestTimeout`, which are socket and parser timeouts in Node.js, or the `onTimeout` hook, which belongs to the socket timeout ([[hooks-request]]).

**404s.** Read from the code: a not-found context is built with the server as its owner and no route value, so it takes the server-level `handlerTimeout`, and it is dispatched by the same `routeHandler`. `docs/Reference/Server.md` says the option does not apply to 404 handlers ([[docs-vs-code]]). This was established by reading, not by running the code.

```facts
lib/route.js: has "if (!Number.isInteger(handlerTimeout) || handlerTimeout <= 0 || handlerTimeout > MAX_TIMEOUT) {"
lib/route.js#routeHandler: has "const err = new FST_ERR_HANDLER_TIMEOUT(handlerTimeout, context.config?.url)"
lib/route.js#routeHandler: has "reply.raw.destroy(err)"
lib/context.js: has "this.handlerTimeout = handlerTimeout || server[kHandlerTimeout] || 0"
build/build-validation.js: handlerTimeout = 0
build/build-validation.js: has "handlerTimeout: { type: 'integer', maximum: 2147483647, default: defaultInitOptions.handlerTimeout },"
```
