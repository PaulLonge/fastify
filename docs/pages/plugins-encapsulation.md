---
id: plugins-encapsulation
title: Plugins and encapsulation
status: built
summary: register() creates a child instance that inherits from its parent; what the child owns and what it shares.
area: plugins
links: [plugin-metadata@9b9d5650, boot-ready@ad53fd89, decorators@8eee000a, hooks-overview@5a542a56, route-prefix@28a7b577, not-found@ecd472c4, schema-controller@8d996d11, content-type-parser@de88ac55, error-handling@c21c764e]
code: [lib/plugin-override.js@1718ff0f]
---
`fastify.register(plugin, opts)` is avvio's `use` under another name ([[boot-ready]]). When avvio is about to run a plugin it calls `override(old, fn, opts)` from `lib/plugin-override.js`, and the plugin function receives what that returns.

`override` first runs the metadata checks ([[plugin-metadata]]). Then:

- If the plugin has the `skip-override` marker, **no new scope is made**: the parent itself is returned. This is what `fastify-plugin` relies on to share decorators and hooks with the parent.
- Otherwise a child is created with `Object.create(old)` and pushed onto the parent's children list.

The child inherits everything through the prototype chain and gets its own copies of the parts that must not leak upwards:

- `Request` and `Reply` subclasses ([[decorators]]);
- the content-type parser set ([[content-type-parser]]);
- the hook lists ([[hooks-overview]]);
- a schema controller chained to the parent's ([[schema-controller]]);
- the route prefix, parent prefix plus `opts.prefix` ([[route-prefix]]);
- the log level (`opts.logLevel` or the parent's) and log serializers;
- the plugin name chain and list of registered plugin names;
- a fresh "error handler already set" flag ([[error-handling]]);
- a not-found slot when `opts.prefix` is given ([[not-found]]).

Finally `onRegister` hooks run with the new instance ([[hooks-application]]).

Result: what a plugin adds (decorators, hooks, parsers, schemas, error handler) is visible in its own scope and below, never in its parent or siblings. Settings that live on the root object only, such as the supported HTTP methods, are shared by all ([[http-methods]]).

`fastify.pluginName` joins the name chain with ` -> `; `fastify.hasPlugin(name)` checks the registered names.

```facts
lib/plugin-override.js: has "const instance = Object.create(old)"
lib/plugin-override.js: has "old[kChildren].push(instance)"
lib/plugin-override.js: has "instance[kFourOhFour].arrange404(instance)"
lib/plugin-utils.js: has "return !!fn[Symbol.for('skip-override')]"
fastify.js: has "return this[kPluginNameChain].join(' -> ')"
```
