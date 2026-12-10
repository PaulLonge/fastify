---
id: reply-streams
title: Sending streams
status: built
summary: How Node.js streams, web streams and Response objects are piped to the client, and what happens when one side fails.
area: reply
links: [reply-send@5bd323f1, reply-write@6bb62a07, error-handling@c21c764e, head-routes@1b883483, log-controller@ed979c1a]
code: [lib/reply.js#sendStream@5d55cf5d, lib/reply.js#sendWebStream@0f15762c]
---
`reply.send()` accepts three streaming payloads: a Node.js readable stream (anything with `pipe`), a web `ReadableStream` (anything with `getReader`), and a `Response`, whose body is a web stream or `null` ([[reply-send]], [[reply-write]]). They skip serialization, pass through `onSend`, and no `content-length` is computed for them.

**Node.js streams** (`sendStream`)

- Headers are set with `setHeader`, not `writeHead`, so they are only flushed when the first chunk is written. This keeps the door open for a proper error response when the source fails before producing data (a missing file, say).
- Source error **before headers are sent**: the error path runs, as if the handler had failed ([[error-handling]]).
- Source error **after headers are sent**, or after the client aborted: the error is logged and the response is destroyed. The status line is already gone, so no error body is possible.
- Response ends first (client went away): the source is released with `destroy()`, else `close()`, else `abort()`; if it has none of them a warning is logged.
- The source is piped with `payload.pipe(res)`; with trailers the pipe does not end the response, the trailer step does.

**Web streams** (`sendWebStream`)

- A locked stream throws `FST_ERR_REP_READABLE_STREAM_LOCKED`.
- A reader loop writes each chunk and respects backpressure: when `res.write` returns `false` it waits for `drain`.
- If the response ends early the reader is cancelled. A read error after headers are sent is logged and the response destroyed.

In both, if headers were already sent on the raw response by user code, a warning is logged ("you shouldn't use res.writeHead in stream mode").

For generated HEAD routes the stream is drained or cancelled without being sent ([[head-routes]]).

```facts
lib/reply.js#sendStream: has "payload.pipe(res, { end: false })"
lib/reply.js#sendStream: has "onErrorHook(reply, err)"
lib/reply.js#sendWebStream: has "throw new FST_ERR_REP_READABLE_STREAM_LOCKED()"
lib/reply.js#sendWebStream: has "res.once('drain', onDrain)"
```
