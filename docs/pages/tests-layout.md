---
id: tests-layout
title: Tests and tooling
status: built
summary: Where the tests live, which runners are used, and the checks behind npm test.
area: test
links: [inject@910c817c, types-overview@d86d305d, build-generated@7ffaa6bd, architecture@8626586b]
code: [.borp.yaml@3af62586, package.json@c5085710]
---
These pages were written by reading the code; the tests were not run for them. This page describes how they are set up.

**Runners**

- **Unit tests**: `borp` (a runner on top of `node:test`), configured in `.borp.yaml` to pick up `test/**/*.test.js` and `test/**/*.test.mjs`. `npm run unit`.
- **Type tests**: `tstyche` over `test/types/*.tst.ts`. `npm run test:types` ([[types-overview]]).
- **Lint**: `eslint` with the neostandard preset (`eslint.config.js`). `npm run lint`.
- `npm test` runs lint, then unit, then type tests.
- `coverage:ci-check-coverage` asks for 100% line coverage.

**Layout of `test/`**

| Path | Content |
| --- | --- |
| `test/*.test.js` | the bulk: one file per feature or behaviour (135 files) |
| `test/internals/` | tests that require files from `lib/` directly |
| `test/types/` | type tests |
| `test/http2/`, `test/https/` | protocol-specific servers ([[http2-https]]) |
| `test/http-methods/` | one file per unusual method ([[http-methods]]) |
| `test/logger/` | logger and `LogController` |
| `test/diagnostics-channel/` | [[diagnostics-channels]] |
| `test/esm/` | importing the CommonJS package from ES modules |
| `test/bundler/` | bundling with webpack and esbuild |
| `test/build/` | the build scripts and the version constant ([[build-generated]]) |
| `test/helper.js`, `test/input-validation.js` | shared helpers |

**Style.** Most tests build an instance, register routes and call `fastify.inject()` ([[inject]]); tests that need a real socket call `listen({ port: 0 })`. Internals are reached through the symbols in `lib/symbols.js` ([[symbols]]).

**CI** (`.github/workflows/ci.yml`) runs the unit tests on a matrix of operating systems and Node.js versions, the type tests, a compatibility job against more than one pino version, and the bundler tests.

The folder `tools/specdoc/` and `docs/pages/` are this page set and its checker; they are not part of fastify and are not loaded by it.

```facts
.borp.yaml: has "- 'test/**/*.test.js'"
.borp.yaml: has "- 'test/**/*.test.mjs'"
package.json: scripts.unit = borp
package.json: scripts.test = npm run lint && npm run unit && npm run test:types
package.json: scripts.coverage:ci-check-coverage = borp --reporter=@jsumners/line-reporter --coverage --check-coverage --lines 100
test/internals/: has "require('../../lib/"
```
