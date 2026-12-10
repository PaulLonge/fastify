---
id: constraints-versioning
title: Route constraints and versioning
status: built
summary: Routes can be matched on more than method and url; version and host are the common cases.
area: routing
links: [route-registration@bff0bb1d, router-options@21b6423d, not-found@ecd472c4, url-errors-rewrite@8164cc1e, request-object@9908f238, docs-vs-code@ee436ee8]
code: [lib/route.js#addNewRoute@b94fdc7c, fastify.js#defaultRoute@763c12d9, fastify.js#buildAsyncConstraintCallback@c1804d43]
---
A route may carry `constraints`, an object such as `{ version: '1.2.0' }` or `{ host: 'example.com' }`. fastify does not interpret it: `addNewRoute` passes `opts.constraints` to find-my-way, which does the matching. The types name `version` and `host` and allow any other key.

What fastify itself does around constraints:

- **Custom strategies.** `routerOptions.constraints` at startup or `fastify.addConstraintStrategy(strategy)` later (before start, otherwise it throws). `hasConstraintStrategy(name)` reports whether one exists.
- **Versioning.** There is no separate `version` route option in `lib/route.js`; versioned routes are written as `constraints: { version }`. `docs/Reference/Routes.md` still lists `version` as a route option ([[docs-vs-code]]).
- **404 and `accept-version`.** When no route matches, `defaultRoute` moves the `accept-version` header to a symbol key before looking up the not-found router, so the 404 lookup is not version-constrained; `routeHandler` puts it back ([[not-found]]).
- **`request.routeOptions.version`** reports the `accept-version` header, and only when a `version` strategy exists ([[request-object]]).
- **Async constraints.** If any strategy in use is asynchronous, requests are looked up with a callback. An error from it goes to `frameworkErrors` as `FST_ERR_ASYNC_CONSTRAINT`, or without that option a raw 500 is written ([[url-errors-rewrite]]). Whether async strategies exist is checked once, on the first request.

HEAD twins copy the GET route's constraints ([[head-routes]]), and `hasRoute`/`findRoute` take them into account.

```facts
lib/route.js: has "const constraints = opts.constraints || {}"
lib/route.js: has "return router.constrainer.asyncStrategiesInUse.size > 0"
fastify.js: has "req.headers[kRequestAcceptVersion] = req.headers['accept-version']"
fastify.js: has "Unexpected error from async constraint"
types/route.d.ts: has "version?: string"
```
