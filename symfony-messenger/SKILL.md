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
- `sync://`: small, local, pure-DB side effects that must commit atomically
  with their trigger.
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
  knows what else is pending. The dispatch site flushes directly below the
  dispatch:

  ```php
  $this->bus->dispatch(new OrderArchived($ids)); // sync handler changes entities
  $this->em->flush();                            // the dispatcher owns the write
  ```

- An async handler runs in the worker with its own EntityManager context and
  flushes itself (directly or through a service).
- Routing is part of a handler's contract: write the handler for its routing.
- Don't add the `doctrine_transaction` bus middleware: it runs on every
  dispatch, at the dispatch site too, and flushes the whole EntityManager.
  `Symfony\Bridge\Doctrine\Messenger\DoctrineDbalTransactionMiddleware` wraps
  the handlers in a DBAL transaction without flushing.
- `doctrine_close_connection` and `doctrine_open_transaction_logger` are
  deprecated. Their `DoctrineDbal*` replacements and
  `DoctrineDbalTransactionMiddleware` have no shortcut: register them as
  services and list their service IDs under the bus `middleware`. Arguments:
  `@doctrine`, for the logger one then `@logger`, then optional connection
  names (none = every connection); the transaction one takes a single
  connection name (default connection if omitted).

## Sync dispatch preconditions

A sync handler shares the dispatcher's identity map and transaction, and its
exceptions reach the dispatcher (wrapped in `HandlerFailedException`).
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
      `messenger.identity_stamps: true` and `DoctrineDbalTransactionMiddleware`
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
  back). Keep the old class until the queue is drained.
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
- `framework.messenger` is an alias of the `messenger` root key
  (MessengerBundle, shipped by symfony/messenger).
- Per-message AMQP priority: `new AmqpPriorityStamp(5)` (namespace
  `Symfony\Component\Messenger\Bridge\Amqp\Transport`; the docs'
  `Stamp\PriorityStamp` does not exist). The queue needs
  `arguments: { x-max-priority: N }`, which RabbitMQ can't add to an existing queue.
- `DeduplicateStamp` and its lock store limits: see symfony-lock.

https://symfony.com/doc/8.2/messenger.html
