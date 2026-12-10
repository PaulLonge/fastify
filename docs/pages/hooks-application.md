---
id: hooks-application
title: Application hooks
status: built
summary: onRoute, onRegister, onReady, onListen, preClose and onClose: when each runs and how errors are treated.
area: lifecycle
links: [hooks-overview@5a542a56, boot-ready@ad53fd89, server-listen@27d7f6c3, server-close@0543bba5, route-registration@bff0bb1d, plugins-encapsulation@6d460830]
code: [lib/hooks.js#hookRunnerApplication@8cd5d969, lib/hooks.js#onListenHookRunner@20af21b1]
---
**`onRoute(routeOptions)`**: synchronous, called while a route is being registered, with `this` set to the registering instance. It may edit the options. It also sees generated HEAD routes, but not the second path of a `'both'` prefix pair ([[route-registration]], [[route-prefix]]).

**`onRegister(instance, opts)`**: synchronous, called when a new encapsulated scope is created, with the new instance; `this` is the parent. Not called for plugins that skip encapsulation ([[plugins-encapsulation]]).

**`onReady(done)`** or async with no parameters: run by `ready()` after all plugins have loaded ([[boot-ready]]). The runner (`hookRunnerApplication`) runs an instance's own hooks in order, then descends into each child scope in registration order. An error stops the run and rejects `ready()`. A hook that exceeds avvio's timeout is reported as `FST_ERR_HOOK_TIMEOUT`.

**`onListen(done)`** or async with no parameters: run after the server is listening ([[server-listen]]), same tree order. Errors are logged and the remaining hooks still run; `listen` still succeeds. Not run for `inject()` or `ready()` alone.

**`preClose(done)`** or async: run at the start of `close()`, after the instance is marked closing and before connections and the server are closed ([[server-close]]). Same runner as `onReady`.

**`onClose(instance, done)`**: registered with avvio's `onClose`, which decides the order (not verified here). Meant for releasing resources after the server stopped.

For `onReady`, `onListen` and `preClose`, a function declared with exactly one parameter is treated as callback style; otherwise it is called without arguments and its promise is awaited. `this` is the instance.

```facts
lib/hooks.js#hookRunnerApplication: has "if (err.code === 'AVV_ERR_READY_TIMEOUT') {"
lib/hooks.js#hookRunnerApplication: has "if (fn.length === 1) {"
lib/plugin-override.js: has "for (const hook of instance[kHooks].onRegister) hook.call(old, instance, opts)"
fastify.js: has "hookRunnerApplication('preClose', fastify[kAvvioBoot], fastify, function () {"
fastify.js: has "hookRunnerApplication('onReady', fastify[kAvvioBoot], fastify, manageErr)"
```
