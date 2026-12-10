---
id: type-providers
title: Type providers
status: built
summary: How request and reply types are inferred from route schemas at compile time, with no effect at runtime.
area: types
links: [types-overview@d86d305d, validation@0740e64c, serialization@e8861558, schema-controller@8d996d11]
code: [types/type-provider.d.ts#FastifyTypeProvider@f505d5ed, fastify.js#fastify@454eee81]
---
A type provider lets TypeScript derive the type of `request.body`, `request.query`, `request.params`, `request.headers` and the reply payload from the route's `schema`, so the schema is written once and serves both validation and typing.

**It is types only.** At runtime `fastify.withTypeProvider()` is a function that returns `this`. It changes nothing about validation or serialization; whether a schema is actually enforced depends on the compilers ([[validation]], [[schema-controller]]). A provider whose schema objects are not JSON Schema therefore needs a matching validator compiler set separately.

**The contract** (`types/type-provider.d.ts`):

```ts
interface FastifyTypeProvider {
  readonly schema: unknown
  readonly validator: unknown
  readonly serializer: unknown
}
```

A provider package extends this interface so that `validator` and `serializer` are computed from `this['schema']`. Fastify "calls" it at the type level by intersecting the provider with `{ schema: S }` and reading the property. `validator` gives the type after validation (what the handler receives); `serializer` gives the type the handler may send.

`FastifyTypeProviderDefault` is the empty provider: everything resolves to `unknown`.

**Resolution rules**

- For each request part there is a `Resolve...` type. If the route generic names that part (for example `fastify.get<{ Body: Foo }>`), **the generic wins**; otherwise the provider is applied to the schema for that part.
- Header types have their keys lower-cased (`RecordKeysToLowercase`), matching what Node.js delivers.
- For replies the provider is applied to every response schema, per status and per content type, and the reply type is their union; `reply.code()` is generic over the status keys so the payload can be narrowed (`types/reply.d.ts`).
- A part with no schema and no generic is `unknown`.

**Propagation.** The provider is one of the generics of `FastifyInstance`, so `const app = fastify().withTypeProvider<P>()` types every route on `app`. A plugin function must declare the same provider in its own instance type to get inference inside it.

Type tests for this are in `test/types/type-provider.tst.ts` ([[types-overview]]).

```facts
types/type-provider.d.ts: has "export interface FastifyTypeProvider {"
types/type-provider.d.ts: has "export interface FastifyTypeProviderDefault extends FastifyTypeProvider {}"
types/type-provider.d.ts: has "export type CallValidatorTypeProvider<F extends FastifyTypeProvider, S> = (F & { schema: S })['validator']"
fastify.js: has "function withTypeProvider () {"
test/types/type-provider.tst.ts: present
```
