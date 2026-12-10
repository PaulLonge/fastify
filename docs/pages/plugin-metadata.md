---
id: plugin-metadata
title: Plugin metadata and checks
status: built
summary: The symbols a plugin function can carry (name, version range, required decorators and plugins) and how they are checked.
area: plugins
links: [plugins-encapsulation@6d460830, decorators@8eee000a, boot-ready@ad53fd89, error-codes@27503be1]
code: [lib/plugin-utils.js#registerPlugin@2ba1d9ec, lib/plugin-utils.js#checkVersion@04034210]
---
A plugin function can carry metadata under well-known global symbols. `fastify-plugin` sets them, but any code may. `lib/plugin-utils.js` reads:

- `Symbol.for('plugin-meta')`: an object with `name`, `fastify` (a semver range), `decorators: { fastify, reply, request }` and `dependencies`;
- `Symbol.for('skip-override')`: do not create a new scope ([[plugins-encapsulation]]);
- `Symbol.for('fastify.display-name')`: a name to show.

`registerPlugin` runs when the plugin is about to load, in this order:

1. **Name.** The plugin name is recorded in the scope's list. Without metadata the name falls back to: the display name, the file that exports the function (found in `require.cache`), the function's name, and last the first two lines of its source.
2. **Async shape.** An `async` plugin that declares three parameters (so also `done`) throws `FST_ERR_PLUGIN_INVALID_ASYNC_HANDLER`.
3. **Version.** If `meta.fastify` is set and the running version does not satisfy it: `FST_ERR_PLUGIN_VERSION_MISMATCH`. A prerelease of fastify (suffix `-rc`, `-pre` or `-alpha`) is accepted when it is newer than the required range's base version.
4. **Decorators.** Every name listed must already be decorated on the instance, request or reply, else `FST_ERR_PLUGIN_NOT_PRESENT_IN_INSTANCE` ([[decorators]]).
5. **Dependencies.** Every plugin name listed must already be registered in this scope chain, else `FST_ERR_PLUGIN_DEPENDENCY_NOT_REGISTERED`.

Because the checks happen at load time, the order of `register` calls matters: a dependency must be registered earlier.

`fastify.printPlugins()` is avvio's pretty printer for the resulting tree.

```facts
lib/plugin-utils.js: has "return fn[Symbol.for('plugin-meta')]"
lib/plugin-utils.js: has "return fn[Symbol.for('fastify.display-name')]"
lib/plugin-utils.js: has "const rcRegex = /-(?:rc|pre|alpha).+$/u"
lib/plugin-utils.js: has "const kRegisteredPlugins = Symbol.for('registered-plugin')"
```
