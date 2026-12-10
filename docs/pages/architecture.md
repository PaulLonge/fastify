---
id: architecture
title: Architecture overview
status: built
summary: How the fastify package is laid out and which part does what.
area: entry
links: [instance-factory@d8d2711e, request-lifecycle@ef2432f4, plugins-encapsulation@6d460830, hooks-overview@5a542a56, build-generated@7ffaa6bd, docs-vs-code@ee436ee8]
code: [fastify.js#fastify@454eee81, package.json@c5085710]
---
Fastify is one CommonJS package. `fastify.js` is the only entry point: it exports the factory described in [[instance-factory]], and everything else lives in `lib/`. Types are hand-written in `fastify.d.ts` and `types/` ([[types-overview]]); nothing is compiled from TypeScript.

The work is split into these parts (the areas of this page set):

- **entry**: `fastify.js` builds the instance object and wires the parts together.
- **routing**: `lib/route.js` registers routes on a find-my-way router and is the first code a request reaches ([[route-registration]], [[route-handler-entry]]); `lib/four-oh-four.js` owns a second router for misses ([[not-found]]).
- **lifecycle**: hook runners and the handler step ([[hooks-overview]], [[request-lifecycle]]).
- **reply**: `Request`, `Reply` and the error path ([[request-object]], [[reply-send]], [[error-handling]]).
- **parsing**: body parsers and the `Content-Type` header parser ([[content-type-parser]]).
- **schemas**: validation and serialization compilers ([[validation]], [[serialization]], [[schema-controller]]).
- **plugins**: encapsulation and decorators ([[plugins-encapsulation]], [[decorators]]).
- **server**: the Node.js server, `listen` and option validation ([[server-listen]], [[server-options]]).
- **logging**: logger creation and the log controller ([[logging]], [[log-controller]]).
- **shared**: symbols, error codes and warnings ([[symbols]], [[error-codes]], [[warnings]]).

Two files in `lib/` are generated and checked in ([[build-generated]]).

Plugin loading is delegated to avvio, routing to find-my-way, logging to pino, JSON Schema work to `@fastify/ajv-compiler` and `@fastify/fast-json-stringify-compiler`. These pages describe fastify's own code; the internals of those packages are not verified here.

The boundaries below are the ones that hold in the imports today.

```facts
package.json: version = 6.0.0-alpha.6
package.json: main = fastify.js
package.json: type = commonjs
package.json: types = fastify.d.ts
fastify.js: VERSION = 6.0.0-alpha.6
area shared uses nothing
area logging uses only shared
area parsing uses only shared
area schemas uses only shared, parsing
area server uses only shared, lifecycle
```
