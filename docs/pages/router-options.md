---
id: router-options
title: Router options
status: built
summary: The options passed to find-my-way, their defaults, and the fallback from top-level options.
area: routing
links: [server-options@830652a7, url-errors-rewrite@8164cc1e, constraints-versioning@12ab7112, route-prefix@28a7b577, timeouts-and-limits@f01a4c2a]
code: [lib/route.js#buildRouterOptions@7fc7f34d, lib/route.js#routerKeys@22f0958d]
---
Router settings live under `routerOptions` in the server options. `buildRouterOptions` in `lib/route.js` builds the object handed to find-my-way from the keys in `routerKeys`:

`allowUnsafeRegex`, `buildPrettyMeta`, `caseSensitive`, `constraints`, `defaultRoute`, `ignoreDuplicateSlashes`, `ignoreTrailingSlash`, `maxParamLength`, `onBadUrl`, `onMaxParamLength`, `querystringParser`, `useSemicolonDelimiter`.

For each key that is not set in `routerOptions`, the value is looked up in this order: the same key at the top level of the server options, then the default, then fastify's own handler for that key. So the older top-level spelling (for example `ignoreTrailingSlash` next to `logger`) still works as a fallback.

Defaults ([[timeouts-and-limits]] has the numeric ones):

- `allowUnsafeRegex`: `false`
- `caseSensitive`: `true`
- `ignoreTrailingSlash`: `false`
- `ignoreDuplicateSlashes`: `false`
- `maxParamLength`: 100
- `useSemicolonDelimiter`: `false`
- `compile`: `false`

`compile` is read only from `routerOptions`. When it is `true`, both routers (routes and not-found) are compiled once at avvio's `preReady`.

`defaultRoute`, `onBadUrl` and `onMaxParamLength` are supplied by `fastify.js` ([[url-errors-rewrite]], [[not-found]]). `constraints` holds custom constraint strategies ([[constraints-versioning]]).

After validation, the boolean router options are copied back from `initialConfig`, so the values in use are the validated ones ([[server-options]]).

```facts
build/build-validation.js: allowUnsafeRegex = false
build/build-validation.js: caseSensitive = true
build/build-validation.js: compile = false
build/build-validation.js: ignoreTrailingSlash = false
build/build-validation.js: ignoreDuplicateSlashes = false
build/build-validation.js: useSemicolonDelimiter = false
fastify.js: has "if (options.routerOptions.compile === true) {"
lib/route.js#routerKeys: has "'useSemicolonDelimiter'"
```
