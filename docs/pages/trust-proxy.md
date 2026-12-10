---
id: trust-proxy
title: trustProxy
status: built
summary: When and how forwarded headers are believed for ip, host and protocol.
area: reply
links: [request-object@9908f238, server-options@830652a7, types-overview@d86d305d]
code: [lib/request.js#buildRequestWithTrustProxy@f424015e, lib/request.js#getTrustProxyFn@d5e9ca38]
---
By default `request.ip` is the socket's remote address, `request.host` comes from the `Host` header, and `X-Forwarded-*` headers are ignored.

With the `trustProxy` server option set, fastify builds a different `Request` class (`buildRequestWithTrustProxy`) whose getters consult a trust function made by `getTrustProxyFn`:

| `trustProxy` value | Meaning |
| --- | --- |
| a function `(address, hop)` | used as is |
| `true` | every proxy is trusted |
| a number | **nothing is trusted**: the function always returns `false` |
| a string | comma-separated addresses or subnets, compiled by `@fastify/proxy-addr` |
| an array | compiled by `@fastify/proxy-addr` |

The number case fails closed on purpose in this version; a hop count is not supported, and the TypeScript option type does not include `number` ([[types-overview]]).

Effect on the request ([[request-object]]):

- `ips`: the address chain from `X-Forwarded-For` as far as the trust function allows.
- `ip`: the last entry of that chain, the furthest address still trusted.
- `host`: `X-Forwarded-Host` is used only when the **directly connected** peer (`socket.remoteAddress`) is trusted; otherwise the normal `Host` / `:authority` value.
- `protocol`: `X-Forwarded-Proto` under the same condition; otherwise `https` or `http` from the socket.

When a forwarded header holds several comma-separated values, the last one is taken.

Without `trustProxy` there is no `ips` property.

```facts
lib/request.js#getTrustProxyFn: has "if (typeof tp === 'number') {"
lib/request.js: has "if (headers['x-forwarded-host'] && socket != null && proxyFn(socket.remoteAddress, 0)) {"
lib/request.js: has "if (headers['x-forwarded-proto'] && socket != null && proxyFn(socket.remoteAddress, 0)) {"
fastify.d.ts: has "trustProxy?: boolean | string | string[] | TrustProxyFunction,"
```
