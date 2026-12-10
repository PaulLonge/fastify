---
id: request-lifecycle
title: Request lifecycle
status: built
summary: The fixed order of steps a request goes through, from the router to the response.
area: lifecycle
links: [route-handler-entry@cfc840d3, hooks-request@cc07c6be, hooks-reply@87cd93f9, content-type-parser@de88ac55, validation@0740e64c, reply-send@5bd323f1, error-handling@c21c764e, not-found@ecd472c4, handler-timeout@77590418]
code: [lib/handle-request.js#handleRequest@4e6c301c, lib/route.js#routeHandler@2ece7f06, lib/route.js#runPreParsing@c2768367]
---
The order is fixed in code. For a matched route:

1. **Router** (find-my-way) picks the route and calls `routeHandler` ([[route-handler-entry]]): request id, child logger, the closing check, `Request` and `Reply` objects, the "incoming request" log, the handler timeout.
2. **`onRequest`** hooks.
3. **`preParsing`** hooks (may replace the body stream).
4. **Body parsing** ([[content-type-parser]]), only for methods that carry a body ([[http-methods]]).
5. **`preValidation`** hooks.
6. **Validation** of params, body, querystring, headers ([[validation]]).
7. **`preHandler`** hooks.
8. **The route handler**.
9. **`preSerialization`** hooks (only for payloads that get serialized), then **serialization** ([[serialization]]).
10. **`onSend`** hooks.
11. The response is written ([[reply-write]]).
12. **`onResponse`** hooks, then the "request completed" log, when the raw response finishes or errors.

Steps 2 to 7 are detailed in [[hooks-request]], 9 to 12 in [[hooks-reply]].

At every step, an error (or a reply already sent) leaves the path: errors go to `reply.send(err)`, which runs `onError` hooks and the error handler chain ([[error-handling]]), and the error response still goes through `onSend`.

How the handler's result is used (`lib/handle-request.js`, `lib/wrap-thenable.js`):

- `undefined` from a non-async handler: nothing is sent; the handler must call `reply.send()`.
- a promise: its value is sent; a rejection is sent as an error. When it resolves to `undefined` and nothing was sent yet, `reply.send(undefined)` is called.
- any other value: sent with `reply.send(value)`.

A request that matches no route goes through the same steps on a 404 context ([[not-found]]).

```facts
lib/route.js#runPreParsing: has "handleRequest"
lib/handle-request.js: has "if (result !== undefined) {"
lib/handle-request.js: has "if (reply[kRouteContext].attachValidation === false) {"
lib/wrap-thenable.js: has "if (payload !== undefined || //"
lib/wrap-thenable.js: has "reply[kReplyIsError] = true"
```
