---
id: request-object
title: The Request object
status: built
summary: What a Fastify request carries, which properties are computed, and what routeOptions exposes.
area: reply
links: [trust-proxy@1dea5a95, decorators@8eee000a, route-options-context@7ddef1b8, validation@0740e64c, handler-timeout@77590418, request-id@b9022f6f, not-found@ecd472c4]
code: [lib/request.js#Request@9330a16e]
---
`lib/request.js` defines `Request`. One is created per request by `routeHandler` ([[route-handler-entry]]) from the class stored on the route context, which may be a decorated subclass ([[decorators]]).

**Own fields** set in the constructor (these names cannot be used as decorators): `id` ([[request-id]]), `params`, `raw` (the Node.js request), `query`, `log` (the child logger), `body` (filled after parsing).

**Computed** on the prototype:

- `server`: the instance the route was registered on.
- `url`, `originalUrl`, `method`: from the raw request.
- `headers`: the raw headers; assigning to it stores extra headers that are merged in on read.
- `ip`, `host`, `hostname`, `port`, `protocol`, and `ips` when proxies are trusted ([[trust-proxy]]). `host` is the `Host` header, else HTTP/2's `:authority`, else an empty string. `hostname` strips the port and keeps IPv6 brackets.
- `socket`: the raw socket.
- `signal`: an `AbortSignal`, created on first access, aborted when the raw request closes; with a handler timeout it is also aborted on timeout ([[handler-timeout]]).
- `is404`: true when the context has no route url ([[not-found]]).
- `mediaType`: the media type of the request's `Content-Type`, without parameters.
- `routeOptions`: a new object on each access with `method`, `url`, `bodyLimit`, `handlerTimeout`, `attachValidation`, `logLevel`, `exposeHeadRoute`, `prefixTrailingSlash`, `handler`, `config`, `schema`, `version` ([[route-options-context]]).

**Methods:** `getValidationFunction`, `compileValidationSchema` and `validateInput` give access to the route's validators or compile one on demand ([[validation]]); `getDecorator` and `setDecorator` read and assign declared decorators.

`request.validationError` is set when validation fails on a route with `attachValidation`.

```facts
lib/request.js: has "Request.instanceProperties = new Set(['id', 'params', 'raw', 'query', 'log', 'body'])"
lib/request.js: has "return this.raw.headers.host ?? this.raw.headers[':authority'] ?? ''"
lib/request.js: has "return this[kRouteContext].config?.url === undefined"
lib/request.js#routeOptions: has "bodyLimit: (routeLimit || serverLimit),"
```
