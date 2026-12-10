---
id: server-listen
title: Creating the server and listen()
status: built
summary: Which Node.js server is created, what listen() does, and why localhost binds more than one address.
area: server
links: [timeouts-and-limits@f01a4c2a, http2-https@15f1c3d7, boot-ready@ad53fd89, hooks-application@67e24130, server-close@0543bba5, log-controller@ed979c1a, warnings@46850cc3]
code: [lib/server.js#createServer@95bab805, lib/server.js#getServerInstance@1d8f6166, lib/server.js#multipleBindings@8eeed137]
---
**The server** is created once, inside `fastify()`, by `getServerInstance` in `lib/server.js`:

- `serverFactory(handler, options)` given: its return value is used untouched. None of fastify's timeouts are applied to it ([[timeouts-and-limits]]).
- `http2: true`: an HTTP/2 server ([[http2-https]]).
- `https` set: `https.createServer`; otherwise `http.createServer(options.http, handler)`.

It is `fastify.server`. Nothing listens until `listen` is called.

**`fastify.listen(options, cb?)`** takes one options object: `port` (default 0, any free port), `host` (default `localhost`), `path` for a socket, `signal`, `listenTextResolver`, and the other Node.js listen options. With no callback it returns a promise for the address string.

1. `ready()` is awaited first ([[boot-ready]]).
2. Already listening: `FST_ERR_REOPENED_SERVER`; listening and closing: `FST_ERR_REOPENED_CLOSE_SERVER`.
3. `server.listen(options)`.
4. **Only when the host is `localhost`:** the name is resolved with `dns.lookup(host, { all: true })`, and for every other address it maps to (typically `::1` next to `127.0.0.1`) a **secondary server** is created on the same port with the same handler. Secondary servers are closed together with the main one and forward `upgrade` events to it. Any other host, including `127.0.0.1` or `0.0.0.0`, binds exactly once.
5. The address is logged, one line per address, "Server listening at ..." unless `listenTextResolver` supplies the text ([[log-controller]]). For `0.0.0.0` each IPv4 interface address is listed.
6. `onListen` hooks run ([[hooks-application]]).

When `path` is given, the host is not defaulted, so the server does not also bind `localhost`.

`signal`: an `AbortSignal`. If it is already aborted, or aborts later, `close()` is called ([[server-close]]).

An `async` function passed as the callback emits warning `FSTWRN003` ([[warnings]]).

`fastify.addresses()` lists all bound addresses; `fastify.listeningOrigin` gives the main server's address as an origin string (or the socket path).

```facts
lib/server.js: has "listenOptions = { port: 0, host: 'localhost' },"
lib/server.js: has "host = listenOptions.host ?? 'localhost'"
lib/server.js: has "dns.lookup(listenOptions.host, { all: true }, (dnsErr, addresses) => {"
lib/server.js: has "secondaryServer.on('upgrade', mainServer.emit.bind(mainServer, 'upgrade'))"
lib/server.js: has "return `Server listening at ${address}`"
lib/server.js: has "FSTWRN003('listen method')"
```
