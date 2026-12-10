---
id: timeouts-and-limits
title: Timeouts and limits (defaults)
status: built
summary: The default numbers for timeouts, body size and related limits, and where each is applied.
area: server
links: [server-options@830652a7, handler-timeout@77590418, body-reading@d1887826, server-listen@27d7f6c3, http2-https@15f1c3d7, router-options@21b6423d, boot-ready@ad53fd89]
code: [build/build-validation.js#defaultInitOptions@1d8f250c, lib/server.js#getServerInstance@1d8f6166]
---
All defaults are in `defaultInitOptions` (see the facts). Times are in milliseconds.

| Option | Default | Applied in |
| --- | --- | --- |
| `connectionTimeout` | 0 (none) | `server.setTimeout()` |
| `keepAliveTimeout` | 72000 | `server.keepAliveTimeout` (HTTP/1 only) |
| `requestTimeout` | 0 (none) | `server.requestTimeout` (HTTP/1 only) |
| `maxRequestsPerSocket` | 0 (no limit) | set on the server only when above 0 |
| `http2SessionTimeout` | 72000 | per HTTP/2 session ([[http2-https]]) |
| `handlerTimeout` | 0 (off) | per request ([[handler-timeout]]) |
| `bodyLimit` | 1048576 bytes (1 MiB) | body reading ([[body-reading]]) |
| `pluginTimeout` | 10000 | avvio ([[boot-ready]]) |
| `maxParamLength` | 100 | router ([[router-options]]) |

Things worth knowing:

- `bodyLimit`, `connectionTimeout`, `keepAliveTimeout`, `maxRequestsPerSocket` and `requestTimeout` are defaulted with `||`, so a falsy value means "use the default". Passing `keepAliveTimeout: 0` therefore gives 72000, not "disabled".
- `bodyLimit` must be a positive integer, both as a server option and as a route option.
- `handlerTimeout` has an upper bound of 2147483647 in the options schema and in the route check.
- None of the server timeouts are applied when a `serverFactory` is given: the custom server is returned as is ([[server-listen]]).
- A code comment in the body reader notes that with `requestTimeout` and `connectionTimeout` at 0 a slow client can hold a body open; the limit bounds memory, not time.

```facts
build/build-validation.js: connectionTimeout = 0
build/build-validation.js: keepAliveTimeout = 72000
build/build-validation.js: maxRequestsPerSocket = 0
build/build-validation.js: requestTimeout = 0
build/build-validation.js: handlerTimeout = 0
build/build-validation.js: bodyLimit = 1024 * 1024
build/build-validation.js: http2SessionTimeout = 72000
build/build-validation.js: maxParamLength = 100
fastify.js: has "options.keepAliveTimeout = options.keepAliveTimeout || defaultInitOptions.keepAliveTimeout"
fastify.js: has "options.bodyLimit = options.bodyLimit || defaultInitOptions.bodyLimit"
lib/server.js: has "if (options.maxRequestsPerSocket > 0) {"
lib/route.js: MAX_TIMEOUT = 0x7FFFFFFF
```
