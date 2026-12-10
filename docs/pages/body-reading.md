---
id: body-reading
title: Reading the body and bodyLimit
status: built
summary: How fastify collects a request body for parseAs parsers, and exactly where the size limit is enforced.
area: parsing
links: [content-type-parser@de88ac55, timeouts-and-limits@f01a4c2a, route-options-context@7ddef1b8, error-codes@27503be1, hooks-request@cc07c6be, docs-vs-code@ee436ee8]
code: [lib/content-type-parser.js#rawBody@3f69d6ba]
---
For parsers registered with `parseAs` (including the built-in JSON and text parsers), `rawBody` in `lib/content-type-parser.js` reads the stream to the end and hands the parser a string or Buffer ([[content-type-parser]]).

**Which limit applies.** The route's `bodyLimit` if it has one; otherwise the parser's `bodyLimit`, which defaults to the instance's `bodyLimit` option at the time the parser was added. The server default is 1048576 bytes ([[timeouts-and-limits]]).

**Where it is enforced.**

1. Before reading: a `Content-Length` header larger than the limit is rejected at once with 413 `FST_ERR_CTP_BODY_TOO_LARGE`; no body bytes are read.
2. While reading: as soon as the bytes received exceed the limit, same error. If a `preParsing` hook replaced the stream and reports `receivedEncodedLength` (for example the compressed size), that number is checked against the limit too ([[hooks-request]]).
3. At the end: if `Content-Length` was given and does not equal the bytes received, 400 `FST_ERR_CTP_INVALID_CONTENT_LENGTH`.

A stream error becomes a 400 unless the error already carries a status of 400 or more.

**How it is read.** Chunks are kept as Buffers and decoded once at the end, so multi-byte characters split across chunks stay intact, and a Buffer body is always a copy. To stop a client from forcing huge numbers of tiny chunks to be held, the reader merges the batch when it reaches 256 chunks whose average size is under 16 KiB.

**What the limit does not cover.**

- Parsers without `parseAs` receive the stream and must limit it themselves.
- The limit bounds size, not time; see the timeouts in [[timeouts-and-limits]].

`docs/Reference/Routes.md` describes `bodyLimit` as applying to the default JSON parser; in the code it applies to every `parseAs` parser ([[docs-vs-code]]).

```facts
lib/content-type-parser.js#rawBody: has "const limit = options.limit === null ? parser.bodyLimit : options.limit"
lib/content-type-parser.js#rawBody: has "if (contentLength > limit) {"
lib/content-type-parser.js#rawBody: has "if (receivedLength > limit || receivedEncodedLength > limit) {"
lib/content-type-parser.js: RAW_BODY_MAX_CHUNKS = 256
lib/content-type-parser.js: RAW_BODY_MAX_AVG_CHUNK_SIZE = 16 * 1024
build/build-validation.js: bodyLimit = 1024 * 1024
```
