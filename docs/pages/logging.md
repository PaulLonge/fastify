---
id: logging
title: Logging
status: built
summary: How the logger is created from the options, what each request's child logger carries, and the default serializers.
area: logging
links: [log-controller@ed979c1a, request-id@b9022f6f, route-options-context@7ddef1b8, plugins-encapsulation@6d460830, server-options@830652a7]
code: [lib/logger-factory.js#createLogger@10736adf, lib/logger-factory.js#createChildLogger@04dabb8b, lib/logger-pino.js@51ecedc1]
---
**Creating the logger** (`createLogger` in `lib/logger-factory.js`), from the `logger` and `loggerInstance` server options:

| Options | Result |
| --- | --- |
| neither | a no-op logger from `abstract-logging`; pino is not loaded |
| `logger: true` or an options object | a pino logger; `level` defaults to `'info'` |
| `loggerInstance` | that logger, wrapped so the default serializers apply |
| both | throws `FST_ERR_LOG_LOGGER_AND_LOGGER_INSTANCE_PROVIDED` |

A `loggerInstance` must have the methods `info`, `error`, `debug`, `fatal`, `warn`, `trace` and `child`, else `FST_ERR_LOG_INVALID_LOGGER_INSTANCE`. Passing a ready-made logger as `logger` throws `FST_ERR_LOG_INVALID_LOGGER_CONFIG`. In the options object, `file` opens a pino destination; `file` together with `stream` is refused.

The logger is `fastify.log`.

**Default serializers** (`lib/logger-pino.js`), merged under any the user supplies:

- `req`: `method`, `url`, `version` (the `accept-version` header), `host`, `remoteAddress`, `remotePort`;
- `res`: `statusCode`;
- `err`: pino's standard error serializer.

**Per request.** `routeHandler` creates a child logger bound to the request id, under the label `reqId` by default ([[request-id]], [[log-controller]]). It is `request.log` and `reply.log`.

- The child is made by the `childLoggerFactory`: the route's, else the scope's (set with `setChildLoggerFactory`), else `logger.child(bindings, opts)`. The result of a custom factory is checked to be a valid logger.
- A route or plugin `logLevel` is passed to the child only when set; `logSerializers` likewise ([[route-options-context]], [[plugins-encapsulation]]). A route `logLevel` must be one of the logger's levels.
- When logging is off and the default factory is in use, no child is created at all: the no-op logger is reused.

What gets logged automatically is decided by the log controller: [[log-controller]].

```facts
lib/logger-factory.js: has "const nullLogger = require('abstract-logging')"
lib/logger-factory.js: has "localLoggerOptions.level = localLoggerOptions.level || 'info'"
lib/logger-factory.js: has "const methods = ['info', 'error', 'debug', 'fatal', 'warn', 'trace', 'child']"
lib/logger-pino.js: has "remoteAddress: req.ip,"
lib/logger-pino.js: has "statusCode: reply.statusCode"
```
