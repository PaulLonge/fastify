---
id: docs-vs-code
title: Where the repo's docs and the code disagree
status: built
summary: Statements in docs/Reference and the type files that the code at this commit does not match.
area: shared
links: [route-options-context@7ddef1b8, constraints-versioning@12ab7112, handler-timeout@77590418, not-found@ecd472c4, request-id@b9022f6f, boot-ready@ad53fd89, warnings@46850cc3, body-reading@d1887826, server-options@830652a7, timeouts-and-limits@f01a4c2a]
code: [docs/Reference/Server.md@02d8db19, docs/Reference/Routes.md@0adbec1e, docs/Reference/Warnings.md@beb54cba]
---
Found while writing these pages from the code (version 6.0.0-alpha.6). The code was read, not run. Each item names the page that describes the behaviour.

**`docs/Reference/Routes.md`**

1. Lists a `version` route option. `lib/route.js` reads only `constraints`; a version is given as `constraints: { version }`, which the same document also shows further down. ([[constraints-versioning]])
2. Says `bodyLimit` "prevents the default JSON body parser" from parsing larger bodies. The limit is applied to every parser registered with `parseAs`. ([[body-reading]])
3. The options list has no `onRequestAbort`, which the code accepts as a route-level hook and `types/route.d.ts` declares. ([[route-options-context]])

**`docs/Reference/Server.md`**

4. Says `handlerTimeout` "does not apply to 404 handlers". By reading, 404 contexts inherit the server-level value and go through the same `routeHandler` that arms the timer. No test covers either reading. ([[handler-timeout]], [[not-found]])
5. Gives the `genReqId` default as the `request-id` header if provided, or "monotonically increasing integers". By default no header is read (`requestIdHeader` is `false`) and ids are `req-` plus a base-36 counter that wraps. ([[request-id]])
6. Says a plugin timeout fails `ready` with code `'ERR_AVVIO_PLUGIN_TIMEOUT'`. The code maps both avvio timeout codes to `FST_ERR_PLUGIN_TIMEOUT`. ([[boot-ready]])

**`docs/Reference/Warnings.md`**

7. Describes `FSTWRN003` as "The `%s` plugin mixes async and callback styles". The message has no "plugin" and the only caller is `listen`. ([[warnings]])

**Types**

8. `fastify.d.ts` declares `requestIdHeader?: string | false`; the code and `Server.md` accept `true`, meaning the header `request-id`. ([[server-options]])

**Not a contradiction, but easy to misread**

9. The limits defaulted with `||` cannot be set to 0 to mean "off" where the default is non-zero: `keepAliveTimeout: 0` yields 72000. ([[timeouts-and-limits]])

Everything else that was compared matched, including the list of error codes in `docs/Reference/Errors.md` ([[error-codes]]).

```facts
docs/Reference/Routes.md: has "* `version`: a [semver](https://semver.org/) compatible string that defines the"
docs/Reference/Routes.md: has "* `bodyLimit`: prevents the default JSON body parser from parsing request bodies"
docs/Reference/Routes.md: lacks "onRequestAbort"
docs/Reference/Server.md: has "> `handlerTimeout` does not apply to 404 handlers or custom not-found handlers"
docs/Reference/Server.md: has "monotonically increasing"
docs/Reference/Server.md: has "'ERR_AVVIO_PLUGIN_TIMEOUT'"
docs/Reference/Warnings.md: has "The `%s` plugin mixes async and callback styles"
lib/route.js: lacks "opts.version"
lib/errors.js: lacks "ERR_AVVIO_PLUGIN_TIMEOUT"
```
