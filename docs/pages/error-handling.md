---
id: error-handling
title: Error handling chain
status: built
summary: What happens to an error sent on a reply: onError hooks, the chain of error handlers, the default handler and the last-resort fallback.
area: reply
links: [reply-send@5bd323f1, hooks-reply@87cd93f9, plugins-encapsulation@6d460830, error-codes@27503be1, serialization@e8861558, not-found@ecd472c4, url-errors-rewrite@8164cc1e, client-errors@b605eb3e, log-controller@ed979c1a]
code: [lib/error-handler.js#handleError@d16ef1e1, lib/error-handler.js#defaultErrorHandler@123d733b, lib/error-handler.js#fallbackErrorHandler@665f723c, fastify.js#setErrorHandler@5809b113, lib/error-status.js@4e0ac99c]
---
Any error in the lifecycle ends in `reply.send(err)` ([[reply-send]]). From there:

1. **`onError` hooks**, once per reply ([[hooks-reply]]).
2. **`handleError`** picks the handler to try: the route's, and on later attempts the next one up. It removes `content-type` and `content-length` from the reply, then calls `handler(error, request, reply)`.
   - a returned promise is awaited, any other non-`undefined` return value is sent;
   - if the handler **throws or rejects**, the new error is sent, and this time the **next handler up the chain** gets it.
3. When no handler is left, the **fallback** builds the response itself.

**The chain.** Handlers are linked by prototype: route `errorHandler` option, then the handler of the plugin scope the route is in, then each enclosing scope's, then the built-in default. `setErrorHandler(fn)` adds a link on the current scope ([[plugins-encapsulation]]). Calling it twice in one scope throws `FST_ERR_ERROR_HANDLER_ALREADY_SET` unless `allowErrorHandlerOverride` is on (default `false`).

**The default handler** (`defaultErrorHandler`):

- copies `error.headers` onto the reply;
- status: `error.statusCode` or `error.status` when it is 400 to 599; else the reply's current status when that is 400 to 599; else 500;
- logs the error, at `error` level for 500 and above, `info` below ([[log-controller]]);
- sends the error again, which reaches the fallback.

**The fallback** (`fallbackErrorHandler`) writes `{ error, code, message, statusCode }`, where `error` is the HTTP status text. It uses the route's response schema for that status when there is one, else a prebuilt serializer ([[build-generated]]). If serializing fails: status 500 with `FST_ERR_FAILED_ERROR_SERIALIZATION`. That body still goes through `onSend`. If an error arrives after the fallback was used, the body is written straight to the raw response, or the response is destroyed when headers are already out.

A custom handler gets the reply with whatever status was set before; fastify does not set an error status for it.

Errors outside any route take other paths: [[url-errors-rewrite]], [[client-errors]].

```facts
lib/error-handler.js: has "reply[kReplyNextErrorHandler] = Object.getPrototypeOf(errorHandler)"
lib/error-handler.js: has "const errorHandler = Object.create(parent)"
lib/error-handler.js: has "statusCode = (statusCode >= 400 && statusCode <= 599) ? statusCode : 500"
lib/error-handler.js: has "delete reply[kReplyHeaders]['content-type']"
lib/reply.js#onErrorHook: has "if (reply[kRouteContext].onError !== null && !reply[kReplyNextErrorHandler]) {"
fastify.js: has "if (this[kErrorHandlerAlreadySet] && !options.allowErrorHandlerOverride) {"
build/build-validation.js: allowErrorHandlerOverride = false
```
