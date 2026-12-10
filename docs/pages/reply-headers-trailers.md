---
id: reply-headers-trailers
title: Reply headers and trailers
status: built
summary: How reply headers are stored and merged, the set-cookie special case, and how trailers are declared and sent.
area: reply
links: [reply-send@5bd323f1, reply-write@6bb62a07, error-handling@c21c764e, log-controller@ed979c1a]
code: [lib/reply.js#INVALID_TRAILERS@a03e7315, lib/reply.js#sendTrailer@378f0faa]
---
**Headers.** A reply keeps its headers in its own object until the response is written; they are passed to `writeHead` at the end ([[reply-write]]).

- `reply.header(key, value = '')` lower-cases the key and stores the value, replacing any earlier one.
- `set-cookie` is the exception: setting it again **adds** to the existing value, which becomes an array. An array passed the first time is copied, so the caller's array is never modified.
- `reply.headers(obj)` calls `header` for each key.
- `getHeader(key)` looks in the reply's headers first, then in headers set directly on the raw response. `getHeaders()` merges both, the reply's winning. `hasHeader` checks both.
- `removeHeader(key)` removes it from both (from the raw response only if headers are not sent yet).
- `reply.type(value)` sets `content-type`.

When an error is handled, `content-type` and `content-length` are removed before the error handler runs; other headers set so far stay ([[error-handling]]).

**Trailers.** `reply.trailer(name, fn)` declares a trailer whose value is computed after the body:

- `fn(reply, payload, done)` calls `done(err, value)`, or returns a promise.
- These names are refused with `FST_ERR_BAD_TRAILER_NAME`: `transfer-encoding`, `content-length`, `host`, `cache-control`, `max-forwards`, `te`, `authorization`, `set-cookie`, `content-encoding`, `content-type`, `content-range`, `trailer`.
- A non-function value throws `FST_ERR_BAD_TRAILER_VALUE`.
- `hasTrailer(name)` and `removeTrailer(name)` exist.

With trailers present no `content-length` is set; HTTP/1 responses use chunked encoding. A trailer function that fails is logged at `debug` level and that trailer is skipped; the response still completes.

```facts
lib/reply.js: has "Reply.prototype.header = function (key, value = '') {"
lib/reply.js: has "this[kReplyHeaders][key] = value.slice()"
lib/reply.js#INVALID_TRAILERS: has "'transfer-encoding',"
lib/reply.js#INVALID_TRAILERS: has "'set-cookie',"
lib/reply.js: has "reply.header('Transfer-Encoding', 'chunked')"
```
