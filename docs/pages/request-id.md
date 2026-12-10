---
id: request-id
title: Request ids
status: built
summary: How each request gets its id, by default a counter, optionally taken from a header or a custom generator.
area: logging
links: [logging@3f599d58, log-controller@ed979c1a, server-options@830652a7, route-handler-entry@cfc840d3, docs-vs-code@ee436ee8]
code: [lib/req-id-gen-factory.js@87d0a1ed]
---
Every request gets an id as the very first step of `routeHandler` ([[route-handler-entry]]). It is available as `request.id` and is bound into the request's logger ([[logging]]).

**Default generator.** `lib/req-id-gen-factory.js` keeps a counter per fastify instance and returns `req-` followed by the counter in base 36: `req-1`, `req-2`, ... `req-a`, and so on. The counter is kept within 31 bits (`(n + 1) & 2147483647`), so it wraps to 0 after 2147483647 requests; ids are unique only within that window and only within one process.

**From a header.** The `requestIdHeader` server option names a header whose value, when present and non-empty, is used as the id; otherwise the generator runs.

- default: `false`, no header is read;
- a non-empty string: that header, lower-cased;
- `true`: the header `request-id`;
- anything else: off.

A header-supplied id comes from the client; it is not validated.

**Custom generator.** The `genReqId(rawRequest)` server option, or `fastify.setGenReqId(fn)` per scope (before start), replaces the counter. The header rule still applies on top: with `requestIdHeader` set, the header wins and the generator is the fallback.

**Log label.** The id is logged under `reqId` unless the log controller's `requestIdLogLabel` says otherwise ([[log-controller]]).

Disagreements ([[docs-vs-code]]): `docs/Reference/Server.md` describes the `genReqId` default as using the `request-id` header and "monotonically increasing integers"; the code reads no header by default and produces `req-` strings that wrap. The TypeScript type of `requestIdHeader` is `string | false` although `true` is handled.

```facts
lib/req-id-gen-factory.js: maxInt = 2147483647
lib/req-id-gen-factory.js: has "nextReqId = (nextReqId + 1) & maxInt"
lib/req-id-gen-factory.js: has "return `req-${nextReqId.toString(36)}`"
lib/req-id-gen-factory.js: has "return req.headers[requestIdHeader] || genReqId(req)"
build/build-validation.js: requestIdHeader = false
fastify.js: has "'request-id'"
```
