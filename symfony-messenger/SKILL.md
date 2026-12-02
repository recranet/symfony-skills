---
name: symfony-messenger
description: "Async and background work with symfony/messenger - messages, handlers, transports, retries, failure transport, plus the house rules for explicit routing, flush ownership, sync vs async dispatch and the transactional outbox. Use for any queue, background job, worker, event bus or side-effect dispatch in a Symfony project, even if the user names RabbitMQ, SQS, Redis or a jobs table directly."
---

# symfony/messenger

House rules for every message follow. Why side effects of bulk writes are
sync-routed messages, and what the doctrine-transport outbox costs: see
`references/imports.md` in symfony-doctrine, "Side effects of bulk writes:
messages, never setters".

## Routing

- Route every message class explicitly in `messenger.yaml`, not with
  `#[AsMessage]`, including the routes a handler's `transport:` option would
  add. An unrouted message is handled synchronously at the dispatch site, like
  `sync://` but invisible in config; a missing routing entry is a bug. Mail is
  a message too: `SendEmailMessage` needs its entry (see symfony-mailer).
- A routing value is a transport name or a list of them; the `senders:`
  nesting is deprecated.
- `sync://` (a transport `sync: 'sync://'`, routed to like any other): small,
  local, pure-DB side effects that must commit atomically with their trigger.
- Async on `doctrine://`: background work, consumed by `messenger:consume`
  from cron (`--stop-when-empty`) or Supervisor. A failure parked unnoticed in
  the failure transport is divergence: check `messenger:failed:show` when
  async side effects seem missing.
- Never move an in-transaction dispatch to AMQP or Redis without the
  transport's `outbox` option: a broker can't join the DB transaction, so the
  outbox guarantee silently disappears.
  `outbox: 'doctrine://default?queue_name=outbox'` (over the connection the
  dispatcher writes through; Symfony doesn't check) stores the message inside
  the transaction in a `<transport>.outbox` transport;
  `messenger:consume <transport>.outbox` is the relay.

## Flush ownership

- A sync-routed handler runs at the dispatch site, inside the dispatcher's
  EntityManager and transaction. It never flushes (and doesn't inject the EM
  for that): `flush()` writes the whole UnitOfWork, and only the dispatcher
  knows what else is pending. The dispatch site calls `$this->em->flush()`
  directly below the `dispatch()`.

- An async handler runs in the worker with its own EntityManager context and
  flushes itself (directly or through a service).
- Routing is part of a handler's contract: write the handler for its routing.
- Don't add the `doctrine_transaction` bus middleware: it runs on every
  dispatch, at the dispatch site too, and flushes the whole EntityManager.
  `doctrine_dbal_transaction` (one connection name, default if omitted) wraps
  the handlers in a DBAL transaction without flushing.
- `doctrine_close_connection` and `doctrine_open_transaction_logger` are
  deprecated: use `doctrine_dbal_close_connection` and
  `doctrine_dbal_open_transaction_logger` (connection names, none = all).
  `doctrine_dbal_*` needs DoctrineBundle 3.4; below it, register
  `Symfony\Bridge\Doctrine\Messenger\DoctrineDbal*Middleware` services
  (`@doctrine`, `@logger` for the logger one, then the connection arguments)
  and list their IDs under the bus `middleware`.

## Sync dispatch preconditions

A sync handler shares the dispatcher's identity map and transaction, and its
exceptions reach the dispatcher (wrapped in `HandlerFailedException`; with
the bus option `unwrap_exceptions: true` and one failing handler, as thrown).
Dispatch sync-routed messages only where the EntityManager is clean (empty or
fully flushed UnitOfWork). A dirty dispatch point is a bug in the dispatch
point; fix it there, never by rewriting the handler in DQL. The handler is the
ORM path (setter logic, cascades, the flush that fires onFlush subscribers):
DQL for the dumb bulk marker, ORM for behavior.

Keep the sync transport a plain `sync://`. Its `retry` option re-runs the
handler in the dispatcher's EntityManager, and with `failure_transport`
`dispatch()` returns instead of throwing, so the trigger commits without its
side effect.

## Moving a message sync → async

The escape hatch when a side effect gains external I/O or gets too slow for
the dispatcher's transaction. A behavioral migration, not a routing edit:

- [ ] Route it async on `doctrine://` over the connection the dispatcher
      writes through, still dispatched inside the transaction: the message row
      commits with the state change (transactional outbox).
- [ ] Transfer flush ownership: the handler now flushes itself; the
      dispatch-site flush no longer covers it.
- [ ] Make it idempotent and race-aware: the doctrine transport redelivers, a
      batched message retries whole, and rows can be deleted or restored
      between dispatch and consumption; skip rows that no longer match.
      The transport's `inbox: true` option (with
      `messenger.identity_stamps: true` and `doctrine_dbal_transaction`
      on the inbox connection, not `doctrine_transaction`) skips redelivered
      messages, not the race guards.
- [ ] Document the new semantics at the dispatch site: eventual consistency,
      failures retry on their own instead of rolling back the trigger,
      interleaving with work that runs after the commit.

## Testing

Make async transports `in-memory://` in the test env and assert dispatches
with `messenger.transport.async` → `getSent()`. Sync-routed handlers run
inline: assert the resulting state, not the message. Test an async handler's
side effects by invoking it directly with a constructed message.

## Other

- Inject a named bus with `#[Target('query.bus')] MessageBusInterface $bus`;
  matching by parameter name alone (`$queryBus`) is deprecated.
- Renaming or moving a message class strands its queued messages: the
  receiver can't decode them and they go through the retries to the failure
  transport (`messenger:failed:retry` decodes them again once the class is
  back). Keep the old class until the queue is drained. On a transport using
  `messenger.transport.symfony_serializer`, `#[AsMessage(serializedTypeName:
  '...', serializedTypeNameAliases: ['App\Message\OldName'])]` decodes the old
  name instead; the default PHP serializer can't.
- `RedispatchMessage` outside schedules is deprecated: dispatch the inner
  message with `[new TransportNamesStamp('async')]`.
- `ChainStamp::envelope($a, $b, $c)` dispatches each message once the previous
  one is handled (async: each step retries on its own; under `inbox`, the next
  step's transport needs an `outbox`). `new DispatchOnFailureStamp($m)`
  dispatches `$m` when the carrier fails for good, instead of sending it to
  the failure transport. `(new BatchDispatcher($bus))->dispatch($messages)`
  sends in batches; one message failing in the bus sends none.
- `#[AsMessageMiddleware(bus: 'command.bus', before: ..., after: ...)]` adds a
  middleware to a bus (`before:`/`after:` take ids or classes of middleware on that bus) (`'*'` = all); `#[AsMessageHandler(before:, after:)]`
  orders the handlers of one message. A handler method may take `Envelope` or
  stamp-typed arguments after the message. Bus option `messages: [...]`
  restricts which classes a bus accepts.
- Transport keys (next to `dsn` and `options`, not inside `options`): `outbox`,
  `inbox`, `sign`, `claim_check: { cache_pool, max_size }` keeps bodies over
  `max_size` bytes in a cache pool (with a `default_lifetime`);
  `cooldown_strategy: true` pauses consuming after failures in a row;
  `priority` orders `messenger:consume --all`.
- `messenger:consume --concurrency=N` (needs `amphp/parallel`);
  `messenger:show <transport> [<id>]` (`--stats`, `--class-filter`; listable
  transports); `messenger:failed:*` take `--failed-after`/`--failed-before`,
  `retry` also `--class-filter` and `--redispatch`; `FailedMessageRepository`
  (`Messenger\Failure`) has `all()`, `find($id)`, `remove($envelope)` and
  `redispatch($envelope)`, each with an optional `$transport`.
  `messenger:stop-workers <transport>` or the invokable `WorkerRestarter`
  service (`$restarter('async')`, any number of transport names) restarts only
  some workers.
- `sign: true` on a transport HMAC-signs all its messages and refuses
  unsigned or tampered ones; its failure transport and outbox must sign too.
  Enable it only on transports with no pending messages. Rotate the secret
  (default `kernel.secret`) with a list in
  `framework.messenger.serializer.signing_secret`, new first:
  `['%env(MESSENGER_SIGNING_SECRET)%', '%kernel.secret%']`.
- `#[AsMessageHandler(sign: true)]` makes a handler refuse messages without a
  verified signature; signing per handler on a non-signing transport is
  deprecated. Symfony's handlers of `RunCommandMessage`, `RunProcessMessage`,
  `ServiceCallMessage` and `RedispatchMessage` have it: route those messages
  to a signing transport.
- `framework.messenger` and the `messenger` root key are
  interchangeable (MessengerBundle, shipped by symfony/messenger); follow
  the project's files.
- Per-message AMQP priority: `new AmqpPriorityStamp(5)` (namespace
  `Symfony\Component\Messenger\Bridge\Amqp\Transport`; the docs'
  `Stamp\PriorityStamp` does not exist). The queue needs
  `options: { queues: { <name>: { arguments: { x-max-priority: N } } } }`, which RabbitMQ can't add to an existing queue.
- `DeduplicateStamp` and its lock store limits: see symfony-lock.

Namespaces: `ChainStamp`, `DispatchOnFailureStamp` (`Symfony\Component\Messenger\Stamp`), `BatchDispatcher` (`Symfony\Component\Messenger`), `AsMessageMiddleware` (`Symfony\Component\Messenger\Attribute`), `WorkerRestarter` (`Symfony\Component\Messenger`).

https://symfony.com/doc/8.2/messenger.html
