---
id: types-overview
title: TypeScript types
status: built
summary: How the hand-written type declarations are organised and how the factory picks server types.
area: types
links: [type-providers@cbb13143, instance-factory@d8d2711e, http2-https@15f1c3d7, tests-layout@aac4c2c8, docs-vs-code@ee436ee8, architecture@8626586b]
code: [fastify.d.ts@733896f9, types/instance.d.ts#FastifyInstance@8408ad1c, types/hooks.d.ts@89ceaee2, types/request.d.ts@cea6edaa, types/reply.d.ts@fd4baead, types/schema.d.ts@4cd2b332, types/plugin.d.ts@6ac7454c, types/register.d.ts@b8ab697f, types/logger.d.ts@2a800ed8, types/content-type-parser.d.ts@ee51197d, types/errors.d.ts@4e103bb4, types/server-factory.d.ts@44b227ad, types/context.d.ts@285b28fa, types/utils.d.ts@633f0cda]
---
Fastify is written in JavaScript; its types are written by hand and shipped alongside. `package.json` points `types` at `fastify.d.ts`, which imports from the files in `types/` and re-exports everything inside a `fastify` namespace (the package is CommonJS, so the file ends with `export = fastify`).

**Files in `types/`**

| File | Declares |
| --- | --- |
| `instance.d.ts` | `FastifyInstance`: every method on the instance, `FastifyListenOptions` |
| `route.d.ts` | `RouteOptions`, `RouteShorthandOptions`, handler and constraint types |
| `request.d.ts`, `reply.d.ts` | `FastifyRequest`, `FastifyReply` |
| `hooks.d.ts` | one handler type per hook, callback and async forms (the largest file) |
| `schema.d.ts` | `FastifySchema`, compiler signatures, schema controller options |
| `type-provider.d.ts` | type inference from schemas ([[type-providers]]) |
| `plugin.d.ts`, `register.d.ts` | plugin function shapes and `register` overloads |
| `logger.d.ts` | logger and `LogController` types |
| `content-type-parser.d.ts`, `errors.d.ts`, `server-factory.d.ts`, `context.d.ts`, `utils.d.ts` | the rest |

**The factory** has four overloads, chosen by the options type: secure HTTP/2, plain HTTP/2, HTTPS, HTTP ([[http2-https]]). Each fixes the raw server type, from which the raw request and reply types follow. All return `FastifyInstance & SafePromiseLike<FastifyInstance>`, because the instance can be awaited ([[instance-factory]]).

**Generics** thread through instance, request and reply: raw server, raw request, raw reply, logger, type provider; routes add a route generic (`Body`, `Querystring`, `Params`, `Headers`, `Reply`), a context config and the schema.

**Decorators** are typed by declaration merging: an application augments `FastifyInstance`, `FastifyRequest` or `FastifyReply` in a `declare module 'fastify'` block.

**Checked by tests.** `test/types/*.tst.ts` are type tests run with tstyche (`npm run test:types`) ([[tests-layout]]).

Places where types and runtime differ are listed in [[docs-vs-code]].

```facts
fastify.d.ts: has "export = fastify"
fastify.d.ts: has "Server extends http2.Http2SecureServer,"
fastify.d.ts: has "TypeProvider> & SafePromiseLike<FastifyInstance<Server, Request, Reply, Logger, TypeProvider>>"
package.json: types = fastify.d.ts
package.json: scripts.test:types = tstyche
```
