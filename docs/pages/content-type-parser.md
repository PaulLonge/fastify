---
id: content-type-parser
title: Content-type parsers
status: built
summary: How a request body parser is registered and chosen by Content-Type, and the two built-in parsers.
area: parsing
links: [body-reading@d1887826, content-type-header@83f38432, http-methods@95a655cd, request-lifecycle@ef2432f4, plugins-encapsulation@6d460830, warnings@46850cc3, not-found@ecd472c4]
code: [lib/content-type-parser.js#ContentTypeParser@9ec53fae]
---
Each scope has a `ContentTypeParser` (`lib/content-type-parser.js`); a plugin scope starts with a copy of its parent's parsers ([[plugins-encapsulation]]).

**Built in:** `application/json` (parsed with secure-json-parse, honouring `onProtoPoisoning` and `onConstructorPoisoning`, both `'error'` by default) and `text/plain` (the body as a string). An empty JSON body is `FST_ERR_CTP_EMPTY_JSON_BODY`, invalid JSON `FST_ERR_CTP_INVALID_JSON_BODY`, both 400.

**Registering.** `fastify.addContentTypeParser(type, opts, parser)`; `type` may be an array.

- A string is trimmed, lower-cased and must be a valid media type. `'*'` registers the catch-all.
- A `RegExp` is tested against the normalised content type. One that does not start with `^` and does not contain `;?` emits security warning `FSTSEC001` ([[warnings]]).
- `opts.parseAs`: `'string'` or `'buffer'`. fastify then reads the whole body, enforcing the limit, and calls `parser(request, body, done)` ([[body-reading]]). Without `parseAs` the parser gets the stream: `parser(request, payload, done)`, and limits are its own business.
- `opts.bodyLimit`: per parser, defaulting to the instance's.
- A type already registered throws `FST_ERR_CTP_ALREADY_PRESENT`; the two built-ins may each be replaced once.
- Parsers return through `done(err, body)` or a promise.

`hasContentTypeParser`, `removeContentTypeParser` and `removeAllContentTypeParsers` complete the set. Changes after start throw `FST_ERR_CTP_INSTANCE_ALREADY_STARTED`.

**Choosing** (`getParser`), first match wins:

1. a cache of recent lookups (100 entries);
2. an exact match on the normalised header, parameters included;
3. a match on the media type alone;
4. the regular expressions, **most recently added first**;
5. the catch-all.

**No parser:** 415 `FST_ERR_CTP_INVALID_MEDIA_TYPE`, except on a not-found context, where the handler runs without a body ([[not-found]]). An unparseable `Content-Type` header is also 415 ([[content-type-header]]).

**Parser error:** the error is sent and the `connection: close` header is added, because the unread rest of the body makes the connection unusable. On success `request.body` is set and the lifecycle continues with `preValidation` ([[request-lifecycle]]).

```facts
lib/content-type-parser.js: has "this.parserList = ['application/json', 'text/plain']"
lib/content-type-parser.js: has "this.cache = new Fifo(100)"
lib/content-type-parser.js: has "this.parserRegExpList.unshift(contentType)"
lib/content-type-parser.js: has "this.customParsers.set('', parser)"
lib/content-type-parser.js: has "reply.header('connection', 'close')"
lib/content-type-parser.js: has "if (opts.parseAs !== 'string' && opts.parseAs !== 'buffer') {"
```
