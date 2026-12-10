---
id: error-codes
title: Error codes (FST_ERR_*)
status: built
summary: How fastify's own errors are defined, which ones are caused by request input, and how avvio errors are mapped.
area: shared
links: [error-handling@c21c764e, boot-ready@ad53fd89, warnings@46850cc3, validation@0740e64c, body-reading@d1887826, handler-timeout@77590418]
code: [lib/errors.js#createRequestError@b03208b0]
---
All of fastify's own errors are created in `lib/errors.js` with `@fastify/error`: each is a constructor with a fixed `code` (`FST_ERR_...`), a message template and a default status code. The table is exported as `fastify.errorCodes`, so applications can test `error instanceof errorCodes.FST_ERR_NOT_FOUND` or compare `error.code`.

There are 95 codes. They match, name for name, the list in `docs/Reference/Errors.md` and the type declarations in `types/errors.d.ts` (compared when this page was written).

**Request errors.** Nine codes are made with `createRequestError`, which turns off stack trace capture: they are caused by what a client sent, can be produced in bulk, and the stack would point into fastify anyway.

| Code | Status |
| --- | --- |
| `FST_ERR_VALIDATION` | 400 |
| `FST_ERR_CTP_BODY_TOO_LARGE` | 413 |
| `FST_ERR_CTP_INVALID_MEDIA_TYPE` | 415 |
| `FST_ERR_CTP_INVALID_CONTENT_LENGTH` | 400 |
| `FST_ERR_CTP_EMPTY_JSON_BODY` | 400 |
| `FST_ERR_CTP_INVALID_JSON_BODY` | 400 |
| `FST_ERR_BAD_URL` | 400 |
| `FST_ERR_MAX_PARAM_LENGTH` | 414 |
| `FST_ERR_ROUTE_MISSING_CONTENT_TYPE` | 400 |

Other codes with a client-facing status: `FST_ERR_NOT_FOUND` (404) and `FST_ERR_HANDLER_TIMEOUT` (503, [[handler-timeout]]).

Most remaining codes are programmer errors thrown at registration or boot (bad options, duplicate routes, decorators after start, and so on); the page for each feature names the ones it throws.

**avvio mapping.** `AVVIO_ERRORS_MAP` translates avvio's error codes into fastify ones at `ready()` ([[boot-ready]]); the original error is attached as `cause`.

Two codes are defined but not used anywhere in `fastify.js` or `lib/`: `FST_ERR_MISSING_MIDDLEWARE` and `FST_ERR_REP_SENT_VALUE`.

Process warnings are separate: [[warnings]].

```facts
lib/errors.js: has "FST_ERR_VALIDATION: createRequestError("
lib/errors.js: has "FST_ERR_MAX_PARAM_LENGTH: createRequestError("
lib/errors.js: has "AVV_ERR_PARENT_PLG_LOADED: codes.FST_ERR_PARENT_PLUGIN_BOOTED,"
lib/errors.js: has "Request timed out after %s ms on route '%s'"
lib/reply.js: lacks "FST_ERR_REP_SENT_VALUE"
fastify.js: lacks "FST_ERR_MISSING_MIDDLEWARE"
```
