---
id: not-found
title: Not-found (404) handling
status: built
summary: How requests that match no route are answered, and how setNotFoundHandler scopes work.
area: routing
links: [request-lifecycle@ef2432f4, plugins-encapsulation@6d460830, route-prefix@28a7b577, constraints-versioning@12ab7112, reply-send@5bd323f1, handler-timeout@77590418, docs-vs-code@ee436ee8]
code: [lib/four-oh-four.js#fourOhFour@1cd1d0b6, fastify.js#defaultRoute@763c12d9]
---
Misses are served by a **second find-my-way router** owned by `lib/four-oh-four.js`. The main router's `defaultRoute` (in `fastify.js`) hands every unmatched request to it.

The 404 router holds, per prefix scope, a catch-all pair: `prefix` and `prefix/*`, for all methods. They are registered with the normal `routeHandler` and a `Context` of their own, so a 404 runs the usual lifecycle: `onRequest`, `preParsing`, body parsing, `preValidation`, `preHandler`, then the not-found handler, then `onSend` and `onResponse` ([[request-lifecycle]]). Instance hooks of the scope apply. `setNotFoundHandler(opts, handler)` may add its own: `preValidation` and `preHandler` are the documented ones (the code reads every lifecycle hook name from `opts`, plus `schema`, `config` and `errorHandler`).

Scopes: the root always has a handler. A plugin registered with a `prefix` gets a slot of its own, and may call `setNotFoundHandler` once; a second call in the same prefix scope throws a plain `Error`. A plugin without a prefix shares its parent's slot.

The default handler (`basic404`) logs "Route METHOD:URL not found" and replies 404 with `{ message, error: 'Not Found', statusCode: 404 }`.

Other details:

- `reply.callNotFound()` from a route switches to the scope's 404 context and runs its `preHandler` hooks and handler. Called from inside a not-found handler, it logs a warning and sends the plain text `404 Not Found`.
- A body with an unknown content type does not cause a 415 on a 404 context: the handler runs without a body.
- The handler tracing channel is not published for 404 contexts ([[diagnostics-channels]]).
- If the 404 router itself misses, `fourOhFourFallBack` logs two warnings and sends `FST_ERR_NOT_FOUND`.

Read from the code: a 404 context takes the server's `handlerTimeout` like any route, although `docs/Reference/Server.md` says it does not apply ([[docs-vs-code]]).

```facts
lib/four-oh-four.js: has "defaultRoute: fourOhFourFallBack"
lib/four-oh-four.js: has "router.all(prefix, routeHandler, context)"
lib/four-oh-four.js: has "error: 'Not Found',"
lib/four-oh-four.js: has "Not found handler already set for Fastify instance with prefix:"
lib/reply.js: has "reply.code(404).send('404 Not Found')"
```
