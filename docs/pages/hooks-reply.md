---
id: hooks-reply
title: Reply-side hooks
status: built
summary: preSerialization, onSend, onError and onResponse: when each runs, what it may change, and what an error does.
area: lifecycle
links: [hooks-overview@5a542a56, hooks-request@cc07c6be, reply-send@5bd323f1, serialization@e8861558, error-handling@c21c764e, reply-write@6bb62a07, head-routes@1b883483]
code: [lib/hooks.js#onSendHookRunner@0a60b8f6, lib/reply.js#onErrorHook@47111519, lib/reply.js#setupResponseListeners@4404b1df]
---
**`preSerialization(request, reply, payload, done)`** runs inside `reply.send()` only for payloads that will be serialized: not for strings, buffers, streams, `Response` objects, `undefined`, or errors ([[reply-send]]). `done(null, newPayload)` or a returned value replaces the payload. An error goes to the error path.

**`onSend(request, reply, payload, done)`** runs for every response, including error responses and 404s, with the payload already serialized (a string, buffer, stream or `null`). It may replace the payload; a value of `undefined` keeps the current one. An error from `onSend` goes to the error path ([[error-handling]]). The generated HEAD routes use an `onSend` handler to drop the body ([[head-routes]]).

`preSerialization` and `onSend` share one runner, `onSendHookRunner`.

**`onError(request, reply, error, done)`** runs when an error is sent, before the error handler. It runs once per reply: if the error handler itself fails and the next handler is tried, `onError` is not run again. Results and errors from `onError` hooks are ignored, and calling `reply.send()` inside one throws `FST_ERR_SEND_INSIDE_ONERR`. It is for observing, not for answering.

**`onResponse(request, reply, done)`** runs when the raw response emits `finish` or `error`, after the handler timeout and socket bookkeeping are cleared. The response is already on the wire, so it cannot be changed. The "request completed" log line is written after the hooks finish ([[log-controller]]). The listeners are attached only when there is a logger, an `onResponse` hook, or a handler timeout.

Async forms: `preSerialization`, `onSend` and `onError` take at most 3 parameters; `onResponse` at most 2.

After `reply.hijack()` the reply counts as sent, so fastify sends nothing more for it ([[reply-send]]); `onResponse` depends only on the raw response finishing.

```facts
lib/hooks.js: has "const preSerializationHookRunner = onSendHookRunner"
lib/reply.js#onErrorHook: has "kReplyIsRunningOnErrorHook"
lib/route.js: has "if (hasLogger === true || context.onResponse !== null || handlerTimeout > 0) {"
lib/errors.js: has "FST_ERR_SEND_INSIDE_ONERR"
```
