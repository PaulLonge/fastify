---
id: url-errors-rewrite
title: Bad URLs, long params and rewriteUrl
status: built
summary: What happens before a route is matched: URL rewriting and the router-level errors.
area: entry
links: [router-options@21b6423d, constraints-versioning@12ab7112, client-errors@b605eb3e, error-handling@c21c764e, logging@3f599d58]
code: [fastify.js#wrapRouting@73184c78, fastify.js#onBadUrl@0af109d6]
---
Some requests never reach a route. `fastify.js` handles them.

**`rewriteUrl`.** When the server option is set, `wrapRouting` calls it with the raw request (and `this` set to the instance) before routing. The original url is kept in `req.originalUrl`. The function must return a string; otherwise the request is destroyed with `FST_ERR_ROUTE_REWRITE_NOT_STR`.

**Router errors.** find-my-way reports two problems through callbacks supplied by fastify:

| Problem | Status | Code | Message |
| --- | --- | --- | --- |
| url cannot be decoded | 400 | `FST_ERR_BAD_URL` | `'<path>' is not a valid url component` |
| a parameter is longer than `maxParamLength` | 414 | `FST_ERR_MAX_PARAM_LENGTH` | `'<path>' is exceeding the max param length` |

A third case is an error thrown by an asynchronous constraint ([[constraints-versioning]]): status 500.

How they are answered depends on the `frameworkErrors` option:

- **Not set**: a small JSON body is written straight to the raw response. No hooks, no error handler, no request log.
- **Set** to `(error, request, reply)`: fastify builds a `Request` and `Reply` on a dedicated context (empty `config`, no route), logs the incoming request, and calls the function, which is responsible for replying.

Because no route matched, these errors do not go through the route error handler chain described in [[error-handling]]. Errors at the HTTP parser level (before any url exists) are a different path: [[client-errors]].

```facts
fastify.js: has "message: `'${path}' is not a valid url component`,"
fastify.js: has "message: `'${path}' is exceeding the max param length`,"
fastify.js#wrapRouting: has "originalUrl"
lib/errors.js: has "FST_ERR_ROUTE_REWRITE_NOT_STR"
```
