---
id: inject
title: inject() for tests
status: built
summary: Sending a fake HTTP request through the real handler without opening a socket.
area: entry
links: [boot-ready@ad53fd89, server-close@0543bba5, request-lifecycle@ef2432f4, tests-layout@aac4c2c8, server-listen@27d7f6c3]
code: [fastify.js#inject@b624183a]
---
`fastify.inject(opts, cb?)` runs a request through the application without a network socket. It is a thin wrapper over the `light-my-request` package: fastify passes it the same HTTP handler the real server uses (the output of `wrapRouting`), so routing, hooks, parsing, validation and serialization all run as in production ([[request-lifecycle]]).

What `inject` itself does, in `fastify.js`:

- **Lazy load.** `light-my-request` is required on the first call, not at startup.
- **Boots the app.** If the instance has not started, `ready()` is called first; a boot error is returned to the caller ([[boot-ready]]). No call to `listen()` is needed, and `onListen` hooks do not run.
- **Refuses after close.** On a started instance that is closing or closed, it fails with `FST_ERR_REOPENED_CLOSE_SERVER` ([[server-close]]).
- **Three call styles**, as typed in `types/instance.d.ts`: with a callback; returning a promise for the response; and with no arguments, returning light-my-request's chainable builder.

`opts` may be a url string or an options object (method, url, headers, payload, query, and so on); their meaning is defined by light-my-request and is not verified here.

Because no real socket exists, things tied to the Node.js server do not apply to injected requests: server timeouts, `clientError` handling, connection tracking and multiple bindings ([[server-listen]], [[client-errors]]).

Most of fastify's own tests use `inject` ([[tests-layout]]).

```facts
fastify.js#inject: has "lightMyRequest = require('light-my-request')"
fastify.js#inject: has "const error = new FST_ERR_REOPENED_CLOSE_SERVER()"
fastify.js#inject: has "return lightMyRequest(httpHandler, opts, cb)"
types/instance.d.ts: has "inject(): LightMyRequestChain;"
```
