---
id: hooks-overview
title: Hooks overview
status: built
summary: The sixteen hook names, how addHook stores them, and the rules shared by all hook runners.
area: lifecycle
links: [hooks-request@cc07c6be, hooks-reply@87cd93f9, hooks-application@67e24130, plugins-encapsulation@6d460830, route-registration@bff0bb1d, request-lifecycle@ef2432f4]
code: [lib/hooks.js#Hooks@465ce9ff, fastify.js#addHook@c762a41f]
---
`lib/hooks.js` names two groups.

- **Lifecycle hooks** (per request): `onTimeout`, `onRequest`, `preParsing`, `preValidation`, `preSerialization`, `preHandler`, `onSend`, `onResponse`, `onError`, `onRequestAbort`. See [[hooks-request]] and [[hooks-reply]].
- **Application hooks**: `onRoute`, `onRegister`, `onReady`, `onListen`, `preClose`, `onClose`. See [[hooks-application]].

(The array order above is the order in the source, not the execution order; that is in [[request-lifecycle]].)

**Adding.** `fastify.addHook(name, fn)` throws once the instance has started. It validates the name and function, and rejects mixed styles: an `async` function that also declares the `done` callback parameter throws `FST_ERR_HOOK_INVALID_ASYNC_HANDLER`. Then:

- `onClose` is handed to avvio (`this.onClose`); an object with `Symbol.asyncDispose` or `Symbol.dispose` is accepted in place of a function.
- `onReady`, `onListen`, `onRoute`, `preClose` are stored at once on the current instance.
- every other hook is stored inside `this.after()`, on the current instance **and on all its existing children**, recursively.

**Encapsulation.** Each plugin scope starts with a copy of its parent's hook lists ([[plugins-encapsulation]]), except `onReady`, `onListen` and `preClose`, which start empty because their runner walks the instance tree itself. A hook therefore applies to its own scope and the scopes below it.

**Per route.** Route options may add lifecycle hooks; on each route the instance hooks run first, then the route's ([[route-registration]]).

**Shared runner rules** for lifecycle hooks:

- hooks run one after another, in order of registration;
- each either calls `done` or returns a promise;
- the first error stops the chain; a promise rejected with a falsy value becomes `FST_ERR_SEND_UNDEFINED_ERR`;
- before each hook the runner checks `reply.sent` and stops quietly when the reply is already sent.

`this` inside a hook is the instance the hook was added on.

```facts
lib/hooks.js#lifecycleHooks: has "'onRequestAbort'"
lib/hooks.js#applicationHooks: has "'preClose',"
lib/hooks.js#buildHooks: has "hooks.onReady = []"
lib/hooks.js#buildHooks: has "hooks.preClose = []"
fastify.js#addHook: has "this[kChildren].forEach(child => _addHook.call(child, name, fn))"
fastify.js#addHook: has "throwIfAlreadyStarted('Cannot call \"addHook\"!')"
```
