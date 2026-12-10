---
id: log-controller
title: LogController
status: built
summary: The one class through which fastify writes its own log lines; which lines can be switched off and which cannot.
area: logging
links: [logging@3f599d58, request-id@b9022f6f, error-handling@c21c764e, client-errors@b605eb3e, server-listen@27d7f6c3, reply-streams@9791d8a9]
code: [lib/log-controller.js#LogController@c5ba9f4a]
---
Every log line fastify writes on its own goes through a method of `LogController` (`lib/log-controller.js`). The class is exported as `fastify.LogController`, so an application can subclass it, override a method to change or silence one kind of line, and pass an instance as the `logController` server option. Anything that is not a `LogController` instance throws `FST_ERR_LOG_INVALID_LOG_CONTROLLER`. Without the option a default instance is created.

**Constructor options**

- `disableRequestLogging`: `false` by default; `true`, or a function `(request) => boolean` evaluated per request.
- `requestIdLogLabel`: `'reqId'` by default; the key the request id is bound under ([[request-id]]).

These two are options of the controller, not of `fastify()`.

**Gated by `disableRequestLogging`**

| Method | Level and message |
| --- | --- |
| `incomingRequest` | info, "incoming request" |
| `requestCompleted` | info "request completed", or error "request errored"; both with `responseTime` |
| `defaultErrorLog` | error for status 500 and above, else info ([[error-handling]]) |
| `streamError` | info or warn ([[reply-streams]]) |
| `routeNotFound` | info, "Route METHOD:URL not found" |
| `writeHeadError` | warn |
| `serializerError` | error |

**Always emitted**: `serviceUnavailable` (the 503 while closing), `onRequestAbortError`, `replyAlreadySent`, `headersAlreadySent`, `replyThenRejection`, `streamHeadersAlreadySent`, `streamPayloadNotClosable`, `trailerError` (debug), `notFoundInNotFoundHandler`, `fourOhFourFallback`, `promiseRejectedAfterSent`, `headStreamError`, `onListenHookError`, `clientError` (trace, see [[client-errors]]), `serverListening` ([[server-listen]]).

A subclass that overrides a gated method must call `isLogDisabled(request)` itself if it wants to keep the switch; the check lives inside each default method.

Application logging through `request.log` or `fastify.log` is unaffected by any of this ([[logging]]).

```facts
lib/log-controller.js: has "this.disableRequestLogging = opts.disableRequestLogging || false"
lib/log-controller.js: has "this.requestIdLogLabel = opts.requestIdLogLabel || 'reqId'"
lib/log-controller.js: has "request.log.info({ req: request }, 'incoming request')"
lib/log-controller.js: has "'request completed')"
lib/log-controller.js: has "'request errored')"
lib/logger-factory.js: has "if (userController instanceof LogController) {"
fastify.js: lacks "disableRequestLogging"
```
