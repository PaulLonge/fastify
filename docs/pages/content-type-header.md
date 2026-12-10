---
id: content-type-header
title: Parsing the Content-Type header
status: built
summary: The ContentType class that parses and normalises media types for request parsing and reply serialization.
area: parsing
links: [content-type-parser@de88ac55, reply-send@5bd323f1, serialization@e8861558, validation@0740e64c, http-methods@95a655cd]
code: [lib/content-type.js@5d57ffad]
---
`lib/content-type.js` holds one class, `ContentType`, used wherever fastify has to understand a `Content-Type` value: picking a body parser ([[content-type-parser]]), picking a per-content-type schema ([[validation]], [[serialization]]), and deciding whether a reply is JSON ([[reply-send]]).

**Parsing.** The value is split into `type/subtype` and parameters following the RFC 9110 grammar. Type and subtype are lower-cased. Parameters are read with a sticky regular expression, so each one must start exactly where the previous ended; any character that does not fit makes the **whole value invalid** instead of being skipped. Quoted parameter values may contain `;` and escaped quotes. Empty segments (`;;`) and a trailing `;` are allowed.

**Properties.**

- `isEmpty`: no value was given (`null`, `undefined`, an empty string).
- `isValid`: the value parsed.
- `type`, `subtype`, `mediaType` (`type/subtype`, or `undefined` when invalid).
- `parameters`: a `Map`.
- `toString()`: the normalised form `type/subtype; key="value"`, with every parameter value quoted. This string is the key body parsers are stored and looked up under, so `application/json; charset=utf-8` and `application/json;charset="utf-8"` meet.

**Caching.** `ContentType.from(value)` returns a cached instance; the cache is shared by the process and holds 100 entries.

**In the request path** (`lib/handle-request.js`, for methods with a body, see [[http-methods]]):

- no `Content-Type` and no body: parsing is skipped;
- no `Content-Type` but a body: the parser lookup is done with an empty type, which only the catch-all parser can satisfy;
- an invalid value: 415 `FST_ERR_CTP_INVALID_MEDIA_TYPE`, before any parser is consulted;
- otherwise the normalised string is passed to the parser lookup.

`request.mediaType` exposes the parsed media type and reuses the same instance.

```facts
lib/content-type.js: has "const cache = new Fifo(100)"
lib/content-type.js: has "static from (headerValue) {"
lib/content-type.js: has "parameters.push(`${key}=\"${value}\"`)"
lib/handle-request.js: has "request[kRouteContext].contentTypeParser.run('', handler, request, reply)"
```
