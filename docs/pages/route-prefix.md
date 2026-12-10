---
id: route-prefix
title: Route prefixes and trailing slashes
status: built
summary: How a plugin prefix is joined to a route path, and what prefixTrailingSlash does for the "/" route.
area: routing
links: [route-registration@bff0bb1d, plugins-encapsulation@6d460830, router-options@21b6423d, not-found@ecd472c4]
code: [lib/route.js#route@209@cb1b7eab, lib/plugin-override.js#buildRoutePrefix@6f1d4923]
---
A plugin registered with `{ prefix }` gets a route prefix made of its parent's prefix plus its own ([[plugins-encapsulation]]). `fastify.prefix` returns it. Every route added in that scope has the prefix put in front of its path.

Joining rules in `route` (`lib/route.js`):

- Path starts with `/` and the prefix ends with `/`: one slash is dropped, so `/v1/` + `/users` is `/v1/users`.
- Path is exactly `/` and there is a prefix: `prefixTrailingSlash` decides.
  - `'slash'`: only `/prefix/` is registered.
  - `'no-slash'`: only `/prefix` is registered.
  - `'both'` (the default): `/prefix` is registered, and `/prefix/` too, unless the router already treats them as equal: `ignoreTrailingSlash` is `true`, or `ignoreDuplicateSlashes` is `true` and the prefix ends with `/` ([[router-options]]).
- Otherwise the path is appended as is.

When `'both'` registers the second path, it is flagged `prefixing: true`: `onRoute` hooks are not run again for it, so a hook sees the route once.

The route context's `config.url` and `request.routeOptions.url` hold the full path including the prefix.

A scope with a prefix also gets its own not-found handling slot ([[not-found]]).

```facts
lib/route.js: has "addNewRoute.call(this, { path, prefixing: true, isFastify })"
lib/route.js: has "addNewRoute.call(this, { path: path.slice(1), isFastify })"
lib/route.js: has "switch (opts.prefixTrailingSlash) {"
```
