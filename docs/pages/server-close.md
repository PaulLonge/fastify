---
id: server-close
title: close() and connection draining
status: built
summary: The order of steps when an instance closes, what happens to requests arriving meanwhile, and forceCloseConnections.
area: entry
links: [hooks-application@67e24130, route-handler-entry@cfc840d3, server-listen@27d7f6c3, http2-https@15f1c3d7, boot-ready@ad53fd89, inject@910c817c]
code: [fastify.js#fastify@454eee81, lib/server.js#createServer@95bab805, lib/noop-set.js@d55aa7e5]
---
`fastify.close()` is avvio's close. Fastify registers its own close step as an `onClose` callback at avvio's `preReady` ([[boot-ready]]). That step, in order:

1. Mark the instance **closing**, in the instance state and in the router wrapper.
2. Run `preClose` hooks ([[hooks-application]]).
3. If the server is listening, deal with open connections according to `forceCloseConnections` (below).
4. Close HTTP/2 sessions when session tracking is on ([[http2-https]]).
5. Call `server.close()`. This is done even when the server never listened, to avoid a leak; the one exception is a `serverFactory` server that is not listening. Secondary `localhost` servers are closed too ([[server-listen]]).

User `onClose` hooks are run by avvio around this; their order relative to the core step is avvio's (not verified here).

**Requests that arrive while closing** (on connections still open): `routeHandler` answers them before any hook runs. On HTTP/1 it sets `Connection: close`; and unless `return503OnClosing: false` it replies 503 immediately ([[route-handler-entry]]). With `return503OnClosing: false` the request is processed normally.

**`forceCloseConnections`**

| Value | Effect at close |
| --- | --- |
| `true` | all connections are destroyed: `server.closeAllConnections()` when the server has it, otherwise the keep-alive sockets fastify tracked itself |
| `'idle'` | with a `serverFactory` server, `closeIdleConnections()` is called; a server without that method makes fastify throw `FST_ERR_FORCE_CLOSE_CONNECTIONS_IDLE_NOT_AVAILABLE` at startup |
| `false` | nothing; close waits for connections to end |
| not set | `'idle'` if the server supports it, else `false` |

Sockets are tracked by fastify only in the case that needs it (`true` on a server without `closeAllConnections`); otherwise a no-op set is used.

After close, `listen` fails with `FST_ERR_REOPENED_CLOSE_SERVER`, and so does `inject` ([[inject]]). `await using app = fastify()` closes the instance through `Symbol.asyncDispose`.

```facts
fastify.js: has "fastify[kState].closing = true"
fastify.js: has "if (forceCloseConnections === 'idle' && options.serverFactory) {"
fastify.js: has "} else if (serverHasCloseAllConnections && forceCloseConnections === true) {"
fastify.js: has "if (!options.serverFactory || fastify[kState].listening) {"
lib/server.js: has "forceCloseConnections = serverHasCloseIdleConnections ? 'idle' : false"
lib/server.js: has "const keepAliveConnections = !serverHasCloseAllConnections && forceCloseConnections === true ? new Set() : noopSet()"
```
