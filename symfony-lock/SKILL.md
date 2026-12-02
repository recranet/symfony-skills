---
name: symfony-lock
description: "Prevent concurrent execution with symfony/lock - LockFactory, TTL and refresh(), blocking and shared locks, flock/semaphore/Redis/database stores, named lock factories, the #[Lock] controller attribute, Messenger DeduplicateStamp. Use whenever a Symfony task or request must not run twice at once - overlapping crons, duplicate webhooks or messages, concurrent edits of a resource - even if the user asks for Redis SETNX, flock() or SELECT ... FOR UPDATE."
---

# symfony/lock

- `createLock('invoice-run-'.$id, ttl: 600)`, return early when `acquire()` is
  `false`, and `release()` in a `finally`.
- Keep the `Lock` object referenced while the work runs: it releases itself when
  destructed, so `$factory->createLock('x')->acquire()` alone holds nothing.
- `createLock()` defaults to a 300 s TTL. Expiring stores (Redis, Memcached,
  PDO/DBAL table, MongoDB, DynamoDB) drop the lock after it even while the
  holder still runs: pass a TTL longer than one step and `refresh()` between
  steps (without an argument it reuses the TTL from `createLock()`); it throws
  `LockConflictedException` or `LockExpiredException` when the lock was lost.
  flock, semaphore, PostgreSQL and MySQL advisory and ZooKeeper ignore the TTL
  and release when the process or connection ends.
- `acquire(true)` waits with no timeout (stores without native blocking poll
  every ~100 ms). There is no `acquireBlocking()`; for a deadline, loop over
  `acquire()` with `usleep()`.
- `acquireRead()` falls back to an exclusive lock unless the store shares
  locks: only flock, Redis and PostgreSQL advisory do.
- flock and semaphore are local to one host. Written literally in the config
  they are scoped by `kernel.project_dir`, so two checkouts or release
  directories of the same app don't see each other's locks; through an env var
  (`LOCK_DSN=flock`) they are not scoped and every app on the server shares
  their lock names: write `flock`/`semaphore` literally, or prefix the names.
- `flock+remove` (or `flock+remove:///dir`) deletes the lock file when an
  exclusive lock is released, for many distinct keys. Every process on that
  directory must use it, or two can hold the same lock.

## Configuration

- `framework.lock` maps names to a DSN (`flock`, `semaphore`, `redis://...`,
  `pgsql+advisory:...`, `mysql+advisory://...`), a list of them, or a connection
  entry: `default: '%env(LOCK_DSN)%'`, `invoice: ['semaphore', 'redis://r2.docker']`,
  `report: [{ service_id: 'doctrine.dbal.lock_connection', advisory: true }]`.
- `framework.lock` and the `lock` root key are
  interchangeable (LockBundle, shipped by symfony/lock); follow
  the project's files.
- Declaring named locks without `default` leaves no autowirable `LockFactory`.
- Several stores form a `CombinedStore` that needs a majority (with two stores:
  both).
- A service id (written literally, not through an env var) reuses that
  connection: a DBAL connection or `\PDO` gives the table-based store
  (`lock_keys` table), a Redis client the Redis store.
- `{service_id: <conn>, advisory: true}` gives PostgreSQL/MySQL advisory locks
  on that connection. They vanish with the session (reconnect, idle timeout,
  `doctrine_close_connection`), so give locks their own DBAL connection.
  Without the bundle: `StoreFactory::createStore($connection, true)`; pass
  `true` positionally, a named `advisory:` throws (the parameter is undeclared).
- Inject a named factory with `#[Target('invoice')] LockFactory $lockFactory`;
  matching by parameter name alone (`$invoiceLockFactory`) is deprecated.
- `LockableTrait` for commands: see symfony-console.

## Controllers

- `#[Lock('order-{id}', ttl: 120)]` (`Symfony\Component\HttpKernel\Attribute\Lock`)
  on an action locks it per key; a `LockInterface $lock` argument receives the
  lock.
- A concurrent request gets a `ConcurrentRequestHttpException` (409). A
  nullable `?LockConflictedException $conflict = null` argument receives it
  instead, and the controller then runs without the lock.
- The key is a string with `{name}` placeholders for request attributes (route
  parameters), an `Expression` (`request`, `args`, `this`) or a closure
  `static fn (array $args, Request $request, ?object $controller)`. The
  lock is taken before argument resolvers and `#[IsGranted]` run, except for
  keys that read `args` or are closures.
- Options: `factory` (named lock), `ttl` (default 30 s, never refreshed by
  Symfony: refresh or release through the injected `LockInterface`),
  `blocking: true` (waits with no timeout), `read: true` (shared).
- Released after the controller, or after a `StreamedResponse` is sent.

## Messenger deduplication

`$bus->dispatch($message, [new DeduplicateStamp('sync-'.$id, 300)])` drops the
message while one with the same key is queued or being handled (3rd argument
`true`: only while queued). It uses the default lock store, which must
serialize keys for an async transport: flock, semaphore, PostgreSQL/MySQL
advisory and ZooKeeper throw `UnserializableKeyException`.

A message that fails for good releases its key; during retries the key stays
held until the TTL expires.

Namespaces: `DeduplicateStamp` (`Symfony\Component\Messenger\Stamp`).

https://symfony.com/doc/8.2/lock.html
