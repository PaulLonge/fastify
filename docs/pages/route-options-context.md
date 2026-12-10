---
id: route-options-context
title: Route options and the route context
status: built
summary: The options a route accepts and the per-route Context object that carries them at request time.
area: routing
links: [route-registration@bff0bb1d, hooks-overview@5a542a56, validation@0740e64c, serialization@e8861558, error-handling@c21c764e, body-reading@d1887826, handler-timeout@77590418, logging@3f599d58, docs-vs-code@ee436ee8]
code: [lib/context.js#Context@97637c9d, types/route.d.ts#RouteShorthandOptions@2c43faf4]
---
Each registered route gets one `Context` (`lib/context.js`). Requests reach it as `request[kRouteContext]`; it is what makes route settings cheap to read per request.

Options read by `lib/route.js`:

- `method`, `url`, `handler`
- `schema` ([[validation]], [[serialization]]), `attachValidation` (default `false`), `validatorCompiler`, `serializerCompiler`, `schemaErrorFormatter`
- `bodyLimit` ([[body-reading]]), `handlerTimeout` ([[handler-timeout]])
- `logLevel`, `logSerializers`, `childLoggerFactory` ([[logging]])
- `config`: copied into `context.config` together with `url` and `method`
- `constraints` ([[constraints-versioning]])
- `prefixTrailingSlash` ([[route-prefix]]), `exposeHeadRoute` ([[head-routes]])
- `errorHandler` ([[error-handling]])
- every lifecycle hook name: `onRequest`, `preParsing`, `preValidation`, `preHandler`, `preSerialization`, `onSend`, `onResponse`, `onTimeout`, `onError`, `onRequestAbort`, each a function or an array ([[hooks-overview]])

Fallbacks applied in `Context`:

- `handlerTimeout`: route value, else the server option, else 0;
- body limit: route value, else the instance's;
- `errorHandler`, `childLoggerFactory`: route value, else the instance's;
- `schemaErrorFormatter`: route, else instance, else a default that joins messages with `, ` into an `FST_ERR_VALIDATION` error.

`request.routeOptions` exposes a read-only summary built on each access ([[request-object]]).

Disagreements with the repo's docs ([[docs-vs-code]]): `docs/Reference/Routes.md` lists a `version` route option, but the code only reads `constraints`; and the same list omits `onRequestAbort`, which the code and the types accept.

```facts
lib/context.js: has "this.handlerTimeout = handlerTimeout || server[kHandlerTimeout] || 0"
lib/context.js: has "limit: bodyLimit || server[kBodyLimit]"
lib/route.js: lacks "opts.version"
lib/route.js: has "prefixTrailingSlash: (opts.prefixTrailingSlash || 'both'),"
types/route.d.ts: has "onRequestAbort?: RouteShorthandHook"
```
