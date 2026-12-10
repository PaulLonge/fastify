---
id: http-methods
title: Supported HTTP methods
status: built
summary: Which methods are accepted by default, which carry a body, and how to add more.
area: entry
links: [route-registration@bff0bb1d, content-type-parser@de88ac55, request-lifecycle@ef2432f4, validation@0740e64c]
code: [fastify.js#addHttpMethod@1bbf89d8, lib/handle-request.js#handleRequest@4e6c301c]
---
The instance keeps two sets of method names:

- **bodyless**: `GET`, `HEAD`, `TRACE`
- **with body**: `DELETE`, `OPTIONS`, `PATCH`, `PUT`, `POST`, `QUERY`

The sets are created on the root instance and are reached by children through the prototype chain, so they are shared by the whole application.

What the split means:

- Only methods in the "with body" set go through body parsing ([[content-type-parser]]); for the others the handler step starts right after `preParsing`.
- A `body` schema on a bodyless method is rejected at registration ([[route-registration]]).
- `QUERY` is special: a `QUERY` request without a `Content-Type` header is answered with 400 `FST_ERR_ROUTE_MISSING_CONTENT_TYPE`.
- For the other body methods, a request with no content type, no `transfer-encoding` and a `content-length` that is absent or `0` skips parsing.

Each default method has a shorthand (`fastify.get`, `.post`, `.query`, ...). `fastify.all` registers a route for every method in `fastify.supportedMethods`.

`fastify.addHttpMethod(method, { hasBody = false, overrideExisting = false })` adds a method:

- the name must be in Node's `http.METHODS`, else `FST_ERR_ROUTE_METHOD_INVALID`;
- an already supported method throws `FST_ERR_ROUTE_METHOD_ALREADY_SUPPORTED` unless `overrideExisting` is set, in which case it is moved to the requested set;
- a lower-case shorthand is decorated on the instance if no property of that name exists.

Unlike most setters, `addHttpMethod` has no "already started" check.

The test folder `test/http-methods/` exercises WebDAV-style methods (`PROPFIND`, `MKCOL`, `LOCK`, ...) added this way.

```facts
fastify.js: has "bodyless: new Set(["
fastify.js: has "bodywith: new Set(["
fastify.js: has "function addHttpMethod (method, { hasBody = false, overrideExisting = false } = {}) {"
lib/handle-request.js: has "if (method === 'QUERY') {"
```
