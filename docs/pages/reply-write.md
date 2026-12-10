---
id: reply-write
title: Writing the response (onSendEnd)
status: built
summary: The last step of a reply: content-length rules, bodiless statuses, Response objects and HTTP/2 chunking.
area: reply
links: [reply-send@5bd323f1, hooks-reply@87cd93f9, reply-streams@9791d8a9, reply-headers-trailers@53e32d31, head-routes@1b883483, http2-https@15f1c3d7]
code: [lib/reply.js#onSendEnd@2cee2efc, lib/reply.js#writePayload@64dca853]
---
After the `onSend` hooks ([[hooks-reply]]), `onSendEnd(reply, payload)` writes to the raw response. In order:

1. **Trailers.** If trailers were registered, the `Trailer` header is set and, on HTTP/1 only, `Transfer-Encoding: chunked` ([[reply-headers-trailers]]).
2. **`Response` payload.** Its status and headers are copied onto the reply and its body becomes the payload. A body that was already consumed throws `FST_ERR_REP_RESPONSE_BODY_CONSUMED`.
3. **No payload** (`null` or `undefined`): `content-length: 0` is set when the status is 200 or above, is not 204 or 304, the method is not HEAD and there are no trailers. Headers are written and the response ends.
4. **Status 1xx or 204 with a payload:** `content-type` and `content-length` are removed, the payload is dropped (a stream is drained), headers are written.
5. **Node.js stream** or **web stream:** handed to the stream writers ([[reply-streams]]).
6. **Anything that is not a string or Buffer:** `FST_ERR_REP_INVALID_PAYLOAD_TYPE`.
7. **String or Buffer:** without trailers, `content-length` is set to the byte length when missing, and corrected when it is wrong (a wrong value is left alone for HEAD). Then `writeHead` and the body.

Details:

- Headers are sent with one `res.writeHead(statusCode, headers)`. If the user already called `writeHead` on the raw response, the resulting `ERR_HTTP_HEADERS_SENT` is caught and logged as a warning that suggests a missing `return reply`.
- On HTTP/2, a payload larger than 64 KiB is written in 64 KiB slices, waiting for `drain` between them, so one large reply does not flood the session ([[http2-https]]). HTTP/1 payloads are written in one call.
- Trailers, if any, are sent after the body.

```facts
lib/reply.js: HTTP2_WRITE_CHUNK_SIZE = 64 * 1024
lib/reply.js#onSendEnd: has "if (statusCode >= 200 && statusCode !== 204 && statusCode !== 304 && req.method !== 'HEAD' && reply[kReplyTrailers] === null) {"
lib/reply.js#onSendEnd: has "if ((statusCode >= 100 && statusCode < 200) || statusCode === 204) {"
lib/reply.js#onSendEnd: has "throw new FST_ERR_REP_INVALID_PAYLOAD_TYPE(typeof payload)"
lib/reply.js: has "res.writeHead(statusCode, reply[kReplyHeaders])"
```
