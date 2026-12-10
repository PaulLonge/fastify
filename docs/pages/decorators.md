---
id: decorators
title: Decorators
status: built
summary: How decorate, decorateRequest and decorateReply add properties, and the rules that keep them safe.
area: plugins
links: [plugins-encapsulation@6d460830, request-object@9908f238, reply-send@5bd323f1, plugin-metadata@9b9d5650, boot-ready@ad53fd89]
code: [lib/decorate.js#decorate@97088534, lib/decorate.js#decorateConstructor@242d0cf2]
---
Decorators add named properties to the instance, to every request, or to every reply.

**`fastify.decorate(name, value, deps)`** defines an own property on the current instance. Children see it through the prototype chain; parents and siblings do not ([[plugins-encapsulation]]). A child may decorate the same name again, shadowing the parent's.

**`decorateRequest` / `decorateReply`** work on the scope's `Request` or `Reply` class. Each plugin scope has its own subclass, so the same encapsulation applies. The value is placed by kind:

- a function goes on the prototype, shared by all requests;
- `{ getter, setter }` becomes an accessor on the prototype;
- any other value is recorded in the class's `props` list and assigned to each new object in the constructor.

Rules, enforced in `lib/decorate.js`:

- After the instance has started: `FST_ERR_DEC_AFTER_START`.
- The name already exists on that target: `FST_ERR_DEC_ALREADY_PRESENT`. Core properties of requests and replies cannot be redeclared either.
- A request or reply decorator whose value is an object or array (a reference type): `FST_ERR_DEC_REFERENCE_TYPE`, because it would be shared by every request. Use a getter, or decorate with `null` and assign in a hook.
- `deps` must be an array of names that already exist: `FST_ERR_DEC_DEPENDENCY_INVALID_TYPE`, `FST_ERR_DEC_MISSING_DEPENDENCY`.

Reading: `hasDecorator`, `hasRequestDecorator`, `hasReplyDecorator` test for a name. `getDecorator(name)` on the instance, request or reply returns the value (functions bound to their object) and throws `FST_ERR_DEC_UNDECLARED` for an unknown name. `request.setDecorator(name, value)` assigns a declared request decorator.

At `preReady` each route picks the nearest decorated `Request`/`Reply` class up the scope chain, so undecorated scopes reuse their parent's class ([[route-registration]]).

```facts
lib/decorate.js: has "konstructor.props.push({ key: name, value: fn })"
lib/decorate.js: has "throw new FST_ERR_DEC_REFERENCE_TYPE(name, typeof fn)"
lib/decorate.js: has "throw new FST_ERR_DEC_AFTER_START(name)"
lib/decorate.js: has "konstructor[kHasBeenDecorated] = true"
```
