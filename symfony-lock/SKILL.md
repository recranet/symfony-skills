---
name: symfony-lock
description: "Prevent concurrent execution with symfony/lock - LockFactory, TTL and refresh(), blocking and shared locks, flock/semaphore/Redis/database stores, named lock factories, Messenger DeduplicateStamp. Use whenever a Symfony task must not run twice at once - overlapping crons, duplicate webhooks or messages, serialized access to a resource - even if the user asks for Redis SETNX, flock() or SELECT ... FOR UPDATE."
---

# symfony/lock

- `createLock('invoice-run-'.$id, ttl: 600)`, return early when `acquire()` is
  `false`, and `release()` in a `finally`.
- Keep the `Lock` object referenced while the work runs: it releases itself when
  destructed, so `$factory->createLock('x')->acquire()` alone holds nothing.
- `createLock()` defaults to a 300 s TTL. Expiring stores (Redis, Memcached,
  PDO/DBAL table, MongoDB, DynamoDB) drop the lock after it even while the
  holder still runs: pass a TTL longer than one step and `refresh()` between
  steps (without an argument it reuses the TTL from `createLock()`); it throws `LockConflictedException` or `LockExpiredException` when the
  lock was lost. flock, semaphore, PostgreSQL advisory and ZooKeeper ignore the
  TTL and release when the process or connection ends.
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

## Configuration

- `framework.lock` maps names to a DSN (`flock`, `semaphore`, `redis://...`,
  `pgsql+advisory:...`) or a list of them: `default: '%env(LOCK_DSN)%'`,
  `invoice: ['semaphore', 'redis://r2.docker']`.
- Declaring named locks without `default` leaves no autowirable `LockFactory`.
- Several stores form a `CombinedStore` that needs a majority (with two stores:
  both).
- A service id (written literally, not through an env var) reuses that
  connection: a DBAL connection or `\PDO` gives the table-based store
  (`lock_keys` table), a Redis client the Redis store.
- Inject a named factory with `#[Target('invoice')] LockFactory $lockFactory`;
  matching by parameter name alone (`$invoiceLockFactory`) is deprecated.
- `LockableTrait` for commands: see symfony-console.

## Messenger deduplication

`$bus->dispatch($message, [new DeduplicateStamp('sync-'.$id, 300)])` drops the
message while one with the same key is queued or being handled (3rd argument
`true`: only while queued). It uses the default lock store, which must
serialize keys for an async transport: flock, semaphore, PostgreSQL advisory
and ZooKeeper throw `UnserializableKeyException`.

A message that fails for good releases its key; during retries the key stays
held until the TTL expires.

Namespaces: `DeduplicateStamp` (`Symfony\Component\Messenger\Stamp`).

https://symfony.com/doc/8.1/lock.html
