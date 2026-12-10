---
id: http2-https
title: HTTPS and HTTP/2
status: built
summary: Which server is created for the https and http2 options, and where HTTP/2 behaves differently inside fastify.
area: server
links: [server-listen@27d7f6c3, timeouts-and-limits@f01a4c2a, server-close@0543bba5, reply-write@6bb62a07, reply-headers-trailers@53e32d31, request-object@9908f238, types-overview@d86d305d]
code: [lib/server.js#getServerInstance@1d8f6166, lib/server.js#createCloseHttp2SessionsByHttp2Server@933042cb]
---
The protocol is chosen by two server options, read in `getServerInstance` ([[server-listen]]):

| `http2` | `https` | Server |
| --- | --- | --- |
| off | off | `http.createServer(options.http, handler)` |
| off | object or `true` | `https.createServer(httpsOptions, handler)` |
| on | off | `http2.createServer(options.http, handler)`: cleartext HTTP/2 |
| on | object or `true` | `http2.createSecureServer(httpsOptions, handler)` |

`https: true` is turned into an empty options object. For HTTP/1 fallback on a secure HTTP/2 server, Node's `allowHTTP1` goes inside the `https` object; it is the only `https` key kept in `initialConfig` ([[server-options]]).

**Timeouts on HTTP/2** ([[timeouts-and-limits]])

- Each session gets `http2SessionTimeout` (default 72000 ms); when it fires the session is closed.
- `connectionTimeout` is applied with `server.setTimeout`.
- `keepAliveTimeout`, `requestTimeout` and `maxRequestsPerSocket` are HTTP/1 settings and are not applied.

**Closing.** With `forceCloseConnections: true`, fastify tracks open sessions itself and closes them at shutdown; a code comment says this is only needed on Node.js before 24, where `server.close()` does not do it ([[server-close]]).

**Elsewhere in the code**

- While closing, the `Connection: close` header is not set on HTTP/2 requests ([[route-handler-entry]]).
- Payloads over 64 KiB are written in slices with backpressure on HTTP/2 only ([[reply-write]]).
- Trailers do not add `Transfer-Encoding: chunked` on HTTP/2 ([[reply-headers-trailers]]).
- `request.host` falls back to the `:authority` pseudo-header ([[request-object]]).
- The default `clientErrorHandler` writes an HTTP/1.1 response ([[client-errors]]).

`reply.writeEarlyHints(hints, cb)` passes straight through to the raw response.

The TypeScript overloads of `fastify()` pick the server, request and reply types from these two options ([[types-overview]]). Tests live in `test/http2/` and `test/https/`.

```facts
lib/server.js: has "const httpsOptions = options.https === true ? {} : options.https"
lib/server.js: has "http2.createSecureServer(httpsOptions, httpHandler) : http2.createServer(options.http, httpHandler)"
lib/server.js: has "server.on('session', (session) => session.setTimeout(options.http2SessionTimeout, () => {"
lib/server.js: has "server.closeHttp2Sessions = createCloseHttp2SessionsByHttp2Server(server)"
build/build-validation.js: http2SessionTimeout = 72000
lib/route.js: has "if (req.httpVersionMajor !== 2) {"
```
