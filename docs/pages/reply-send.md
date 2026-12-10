---
id: reply-send
title: reply.send() and payload types
status: built
summary: How reply.send decides what to do with a payload, and the other Reply methods around it.
area: reply
links: [serialization@e8861558, hooks-reply@87cd93f9, reply-write@6bb62a07, reply-streams@9791d8a9, reply-headers-trailers@53e32d31, error-handling@c21c764e, not-found@ecd472c4, request-lifecycle@ef2432f4]
code: [lib/reply.js#Reply@487c5c1a, lib/reply.js#preSerializationHookEnd@e2bae502]
---
`Reply.prototype.send(payload)` in `lib/reply.js` branches in this order:

1. Called inside an `onError` hook: throws `FST_ERR_SEND_INSIDE_ONERR`.
2. Reply already sent: logs a warning and returns; nothing is written twice.
3. An `Error` (or a value flagged as an error): the error path ([[error-handling]]).
4. `undefined`: straight to `onSend`.
5. A Node.js stream, a web `ReadableStream` or a `Response`: straight to `onSend` ([[reply-streams]]).
6. A Buffer or typed array: content type defaults to `application/octet-stream`; to `onSend`.
7. A string with no content type set: `text/plain; charset=utf-8`; to `onSend`.
8. A reply serializer was set with `reply.serializer(fn)`: non-strings go through `preSerialization` and the serializer; strings go to the serializer directly.
9. No content type, or one whose media type contains `json`: the content type becomes `application/json; charset=utf-8` (or `; charset=utf-8` is appended to a custom JSON type that has no charset). Non-strings go through `preSerialization` and serialization ([[serialization]]). A string is sent as it is.
10. Anything else (a non-JSON content type): to `onSend` unchanged; a non-string, non-buffer payload then fails with `FST_ERR_REP_INVALID_PAYLOAD_TYPE` ([[reply-write]]).

`null` takes route 9 and is serialized as JSON.

Also on `Reply`:

- `code(n)` / `status(n)`: 100 to 599, else `FST_ERR_BAD_STATUS_CODE`.
- `header`, `headers`, `getHeader`, `removeHeader`, `hasHeader`, `type`, trailers ([[reply-headers-trailers]]).
- `redirect(url, code)`: status 302 unless one was given or already set.
- `callNotFound()` ([[not-found]]).
- `hijack()`: fastify stops managing the response; `reply.sent` becomes true.
- `sent`: true once hijacked or the raw response has ended.
- `elapsedTime`: milliseconds since the request started.
- `then`: a reply is thenable, so an async handler may `return reply`.
- `getSerializationFunction`, `compileSerializationSchema`, `serializeInput`, `serialize` ([[serialization]]).

```facts
lib/reply.js: has "JSON: 'application/json; charset=utf-8',"
lib/reply.js: has "PLAIN: 'text/plain; charset=utf-8',"
lib/reply.js: has "OCTET: 'application/octet-stream'"
lib/reply.js: has "code = this[kReplyHasStatusCode] ? this.raw.statusCode : 302"
lib/reply.js: has "return (this[kReplyHijacked] || this.raw.writableEnded) === true"
lib/reply.js: has "} else if (!hasContentType || contentType.mediaType.indexOf('json') !== -1) {"
```
