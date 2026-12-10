---
id: route-registration
title: Registering a route
status: built
summary: What fastify.route() and the shorthands check and do when a route is added.
area: routing
links: [route-options-context@7ddef1b8, route-prefix@28a7b577, head-routes@1b883483, http-methods@95a655cd, constraints-versioning@12ab7112, hooks-application@67e24130, boot-ready@ad53fd89, schema-controller@8d996d11]
code: [lib/route.js#prepareRoute@9878cdc1, lib/route.js#addNewRoute@b94fdc7c]
---
Shorthands (`get`, `post`, ...) go through `prepareRoute`, which accepts `(url, handler)` or `(url, options, handler)`; `fastify.route(options)` goes straight to `route`. Both end in `addNewRoute`.

Checks, in order:

- the instance must not have started (`FST_ERR_INSTANCE_ALREADY_STARTED`, "Cannot add route!");
- a handler must exist (`FST_ERR_ROUTE_MISSING_HANDLER`), and not be given twice in a shorthand (`FST_ERR_ROUTE_DUPLICATED_HANDLER`);
- `errorHandler`, `bodyLimit` and `handlerTimeout` are validated;
- each method is upper-cased and must be supported ([[http-methods]]);
- a body schema on a bodyless method is refused.

Then, per method and path ([[route-prefix]] decides the paths):

1. `logLevel` is validated against the logger's levels; `logSerializers` are merged over the instance's.
2. **`onRoute` hooks run synchronously** with the route options, so they can change them ([[hooks-application]]).
3. Route-level hooks are validated.
4. A `Context` is created ([[route-options-context]]) and the route is added to the router with `opts.constraints` ([[constraints-versioning]]). A duplicate throws `FST_ERR_DUPLICATED_ROUTE`.
5. A HEAD route may be added ([[head-routes]]).

Two things are deferred:

- inside `this.after()`: the route's error handler, body limit and schema error formatter are resolved;
- at avvio's `preReady` ([[boot-ready]]): hook lists are frozen onto the context (**instance hooks first, then route-level hooks**), the `Request`/`Reply` classes are picked, and schemas are compiled ([[validation]], [[serialization]]). Compile errors become `FST_ERR_SCH_VALIDATION_BUILD` or `FST_ERR_SCH_SERIALIZATION_BUILD`.

So a hook added after a route in the same scope still applies to it, as long as it is added before `ready`.

`hasRoute` and `findRoute` look a route up by method, url and constraints.

```facts
lib/route.js: has "throwIfAlreadyStarted('Cannot add route!')"
lib/route.js: has ".concat(opts[hook] || [])"
lib/route.js: has "const constraints = opts.constraints || {}"
lib/route.js: has "opts.attachValidation = false"
```
