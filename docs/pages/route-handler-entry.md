---
id: route-handler-entry
title: First steps of a request (routeHandler)
status: built
summary: What happens between the router match and the first hook, including the 503 reply while closing.
area: routing
links: [request-lifecycle@ef2432f4, request-id@b9022f6f, logging@3f599d58, server-close@0543bba5, handler-timeout@77590418, hooks-request@cc07c6be, request-object@9908f238]
code: [lib/route.js#routeHandler@2ece7f06]
---
`routeHandler(req, res, params, context, query)` in `lib/route.js` is what the router calls for every matched route, and also for not-found contexts ([[not-found]]). In order:

1. Generate the request id ([[request-id]]).
2. Create the child logger for the request ([[logging]]). The route `logLevel` is passed only when set.
3. **Closing check.** If the instance is closing ([[server-close]]): on HTTP/1 the `Connection: close` header is set; then, unless `return503OnClosing` is `false`, a fixed 503 JSON body is written directly, a "service unavailable" line is logged, and nothing else runs (no hooks). `return503OnClosing` defaults to `true`.
4. Track the socket when the request has `Connection: keep-alive` (used by force close).
5. Restore the `accept-version` header that the not-found path may have hidden ([[constraints-versioning]]).
6. Build `Request` and `Reply` from the classes stored on the route context ([[request-object]], [[decorators]]).
7. Log "incoming request".
8. Arm the handler timeout when it is above 0 ([[handler-timeout]]).
9. Attach response listeners when there is a logger, an `onResponse` hook or a handler timeout ([[hooks-reply]]).
10. Register the `onTimeout` socket handler when the route has `onTimeout` hooks.
11. Run `onRequest` hooks, then `runPreParsing` ([[hooks-request]]).

Separately, when the route has `onRequestAbort` hooks, a `close` listener on the raw request runs them if the request was aborted; their errors are only logged.

```facts
lib/route.js: has "'Content-Length': '80'"
lib/route.js: has "res.end('{\"error\":\"Service Unavailable\",\"message\":\"Service Unavailable\",\"statusCode\":503}')"
lib/route.js: has "return503OnClosing = Object.hasOwn(options, 'return503OnClosing') ? options.return503OnClosing : true"
lib/route.js: has "if (connHeader === 'keep-alive') {"
lib/route.js#routeHandler: has "onRequestAbortHookRunner"
```
