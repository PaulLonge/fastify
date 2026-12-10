---
id: warnings
title: Process warnings (FSTWRN, FSTSEC)
status: built
summary: The five warnings fastify can emit through process-warning, and what triggers each.
area: shared
links: [error-codes@27503be1, validation@0740e64c, header-schema-normalization@0328aeb9, content-type-parser@de88ac55, server-listen@27d7f6c3, docs-vs-code@ee436ee8]
code: [lib/warnings.js@b0437ff7]
---
Warnings are not errors: nothing is thrown, a Node.js process warning is emitted and the program continues. They are defined in `lib/warnings.js` with the `process-warning` package. All five are created with `unlimited: true`, so each occurrence is emitted rather than only the first.

| Code | Emitted when | From |
| --- | --- | --- |
| `FSTWRN001` | a route schema has a `headers`, `body`, `querystring` or `params` key whose value is `undefined` | [[validation]] |
| `FSTWRN003` | `listen()` is given an `async` function as its callback | [[server-listen]] |
| `FSTSEC001` | a content-type parser is registered with a `RegExp` that neither starts with `^` nor contains `;?` | [[content-type-parser]] |
| `FSTSEC002` | a headers schema references an external `$ref` | [[header-schema-normalization]] |
| `FSTSEC003` | a headers schema uses a `$ref` inside `propertyNames` | [[header-schema-normalization]] |

`FSTSEC` codes mark configurations that may be a security problem: a loose content-type pattern can match a type the author did not intend; a header schema that is not lower-cased may silently not apply.

A comment in the file reserves `FSTWRN001` and `FSTWRN002` as used by v4 and not to be reused; `FSTWRN002` does not exist in this version.

`FSTWRN003`'s message is "The %s mixes async and callback styles that may lead to unhandled rejections. Please use only one of them.", and its only caller passes `'listen method'`. `docs/Reference/Warnings.md` words it as a plugin mixing styles ([[docs-vs-code]]); mixed-style plugins and hooks are in fact rejected with errors, not warned about ([[plugin-metadata]], [[hooks-overview]]).

To act on a warning, listen for the process `warning` event and compare `warning.code`.

```facts
lib/warnings.js: has "code: 'FSTWRN001',"
lib/warnings.js: has "code: 'FSTWRN003',"
lib/warnings.js: has "code: 'FSTSEC003',"
lib/warnings.js: has "message: 'The %s mixes async and callback styles that may lead to unhandled rejections. Please use only one of them.',"
lib/warnings.js: lacks "code: 'FSTWRN002'"
lib/server.js: has "FSTWRN003('listen method')"
```
