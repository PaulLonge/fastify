---
id: client-errors
title: Client errors (clientErrorHandler)
status: built
summary: How errors raised by the HTTP parser are answered before any request object exists.
area: entry
links: [url-errors-rewrite@8164cc1e, timeouts-and-limits@f01a4c2a, log-controller@ed979c1a, instance-factory@d8d2711e]
code: [fastify.js#defaultClientErrorHandler@666fa8c7]
---
Node's HTTP server emits `clientError` when it cannot parse what a client sent or a server-level timeout fires. fastify binds the `clientErrorHandler` server option (or its default) to that event, with `this` set to the root instance.

There is no request, reply, route or hook at this point. The handler gets `(err, socket)` and writes raw bytes.

The default handler, `defaultClientErrorHandler` in `fastify.js`:

1. Does nothing if the error code is `ECONNRESET` or the socket is already destroyed.
2. Picks a response:

| Error code | Status | Message |
| --- | --- | --- |
| `ERR_HTTP_REQUEST_TIMEOUT` | 408 | Client Timeout |
| `HPE_HEADER_OVERFLOW` | 431 | Exceeded maximum allowed HTTP header size |
| anything else | 400 | Client Error |

3. Logs the error at `trace` level through the log controller ([[log-controller]]), so it is invisible at the default `info` level.
4. Writes an `HTTP/1.1` response with a JSON body `{ error, message, statusCode }` if the socket is still writable, then destroys the socket with the error.

`ERR_HTTP_REQUEST_TIMEOUT` is what Node raises when `requestTimeout` expires ([[timeouts-and-limits]]).

A custom `clientErrorHandler` replaces all of this, including the socket cleanup.

```facts
fastify.js#defaultClientErrorHandler: has "\"message\":\"Client Timeout\",\"statusCode\":408"
fastify.js#defaultClientErrorHandler: has "\"message\":\"Exceeded maximum allowed HTTP header size\",\"statusCode\":431"
fastify.js#defaultClientErrorHandler: has "\"message\":\"Client Error\",\"statusCode\":400"
lib/log-controller.js: has "logger.trace({ err: error }, `client ${label}`)"
```
