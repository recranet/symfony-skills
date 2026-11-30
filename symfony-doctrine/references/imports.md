# Imports and batch commands

Every entity you `persist()`, `find()` or hydrate stays in the UnitOfWork
until `clear()`; `flush()` detaches nothing. A command that loads everything
and flushes once dies with `Allowed memory size exhausted` once the data
grows (often reported from an unrelated file such as Monolog). Never raise
`memory_limit`.

## Priorities

When rules conflict, the higher one wins:

1. **Atomic failure.** A run commits whole (bulk writes and their side
   effects) or rolls back whole and retries as a unit. Never a committed
   write next to a failed side effect that someone must reconcile.
2. **Flat memory.** Usage independent of row count. Otherwise: OOM, or
   silent no-op flushes on detached entities.
3. **One owner per behavior.** Each side effect lives in one place on the
   ORM path, whichever write path triggered it.

## The pattern

Select IDs only, `clear()` before the loop, load one entity per iteration,
`clear()` after each iteration.

```php
#[AsCommand('app:import-contacts')]
final class ImportContactsCommand
{
    public function __construct(
        private EntityManagerInterface $em,
        private ContactRepository $contacts,
        private ContactImporter $importer,
    ) {
    }

    public function __invoke(SymfonyStyle $io, #[Option] bool $dryRun = false): int
    {
        $ids = $this->contacts->createQueryBuilder('c')
            ->select('c.id')
            ->andWhere('c.archivedAt IS NULL')
            ->getQuery()
            ->getSingleColumnResult();

        $this->em->clear();
        $io->progressStart(\count($ids));

        foreach ($ids as $id) {
            // A row deleted since the ID query is skipped.
            $contact = $this->contacts->find($id);

            if (null !== $contact) {
                try {
                    $this->importer->sync($contact);
                    if (!$dryRun) {
                        $this->em->flush();
                    }
                } catch (ContactImportFailed $e) {
                    $io->warning(\sprintf('Contact %s failed: %s', $id, $e->getMessage()));
                }
            }

            $this->em->clear();
            $io->progressAdvance();
        }

        $io->progressFinish();
        $io->success(\sprintf('Processed %d contacts.', \count($ids)));

        return Command::SUCCESS;
    }
}
```

- Clearing every iteration also bounds each `flush()` to that iteration.
  Without it `flush()` computes change sets for every managed entity (the
  import that starts fast and then crawls, O(n²)), and a row that failed
  halfway is flushed by a later iteration.
- Catch only the importer's own exceptions, so one bad row doesn't stop the
  run. A database error inside `flush()` closes the EntityManager; let it
  end the run.
- Run with `--no-debug` (or in prod): in debug mode the DBAL profiling
  middleware keeps every query in memory and the logging middleware logs
  each one.

## Fetch every relation inside the loop. No exceptions.

`clear()` detaches everything, including entities and references resolved
before it. Re-fetch every iteration, always. The usual breakage is a shared
parent loaded once before the loop: after the first `clear()` it is
detached, and Doctrine throws `A new entity was found through the
relationship…` or inserts a duplicate.

```php
// WRONG: $organization is detached after the first clear().
$organization = $this->organizations->find($organizationId);
foreach ($ids as $id) { /* ... */ }

// RIGHT: hold the ID, fetch inside the loop.
foreach ($ids as $id) {
    $contact = $this->contacts->find($id);
    $contact->setOrganization($this->organizations->find($organizationId));
    $this->em->flush();
    $this->em->clear();
}
```

If profiling shows that query hot, use
`$this->em->getReference(Organization::class, $organizationId)` (no query),
still inside the loop.

## DBAL and bulk DQL skip the ORM

When write volume is the bottleneck (the ORM sends one `INSERT` per entity
and never merges them), use DBAL multi-row `INSERT`, upserts or `COPY`, or
bulk DQL `UPDATE`/`DELETE`. These bypass the ORM; first check what the
entity relies on and replicate it or drop it deliberately:

- setter logic (normalization, slugs, hashing, derived fields);
- lifecycle callbacks and entity/event listeners (timestampable, sluggable,
  audit logs);
- cascades and `orphanRemoval`;
- entities already in memory: a bulk DQL `UPDATE` leaves them stale, so
  `clear()` after it.

If any of that must run, stay on the ORM. Mixing is fine: DBAL for the dumb
bulk part, ORM for rows that need behavior.

## Side effects of bulk writes: messages, never setters

Side effects a bulk write can't drop (status recompute, detaching a
relation, audit logs from an onFlush subscriber) go behind a Messenger
domain message (`ContactsArchived($ids)`, batched IDs), not into setters or
inline SQL after the statement. Its handler loads each row fresh and changes
it through the ORM, so the listeners fire and the side effect has one
owner whichever path triggered it.

- Bulk DQL never needs a `flush()`; it runs immediately.
- Messenger never flushes for you (the `doctrine_transaction` middleware
  would, so it stays off the buses). A sync-routed handler borrows the
  dispatcher's EntityManager and never flushes; the dispatch site flushes
  directly below the dispatch. An async handler owns its consumer's
  EntityManager and flushes itself. See `symfony-messenger`.

**Route these messages explicitly to `sync://`.** This is prescribed: they
are small, same-database domain logic, and sync runs the handler at the
dispatch site inside the import transaction. That gives:

- one atomic commit: a handler failure rolls the whole run back, and it
  retries as a unit;
- no window in which readers (UIs, later import phases) see half-applied
  state;
- no dependency on a consumer running or a failed queue being watched;
- no concurrency: in a command with several phases (each its own
  transaction) the handler finishes inside phase N. Async would let it run
  alongside phase N+1's open transaction: same-table writes from two
  connections, lock waits, deadlocks.

The sync handler runs in the dispatcher's EntityManager: it sees the
identity map (its `find()` may return already loaded instances), its
exceptions reach the dispatcher, and a `flush()` in it would write the
dispatcher's pending changes too. So dispatch only from points where the
EntityManager is clean (empty or fully flushed, e.g. after the loop's last
`flush()` and `clear()`, as the last step before commit). A dirty dispatch point is a bug in the dispatch
point; fix it there.

**Escape hatch: async on the doctrine transport (transactional outbox).**
When one side effect gains external I/O (an API call, mail) that must not
extend the transaction or tie the import to a third party, route that
message to async on `doctrine://default`, over the same connection the
import writes through, still dispatched inside the transaction. The
dispatch is an `INSERT` into `messenger_messages` in your transaction:
commit keeps both, rollback neither, a crash after commit keeps the message.
The cost: the handler runs at the next poll after commit (unbounded if no
worker runs), the side effect is eventually consistent, and its failures
retry on their own via the failure transport instead of rolling back the
write; a failure nobody notices there is divergence. Do it only for the
message that needs it, as a behavioral migration: the handler now flushes
itself. Follow the sync → async checklist in `symfony-messenger`.

Rules:

- Route every message explicitly. An unrouted message also runs
  synchronously, but invisibly; a missing routing entry is a bug.
- Never move an in-transaction dispatch to AMQP or Redis without the
  transport's `outbox` option (see `symfony-messenger`): a foreign broker
  can't join the transaction, so the outbox guarantee disappears. Put a
  warning comment on the routing block.
- Keep handlers on the ORM path; never rewrite a handler in bulk DQL to
  narrow its flush. That would duplicate subscriber logic in SQL. DQL for
  the dumb bulk marker, ORM for behavior.
- Handlers are idempotent and race-aware: the doctrine transport
  redelivers, a batched message is retried whole, and (async) rows can be
  deleted or restored before consumption; skip rows that no longer match.
- Whatever must be atomic with the bulk write goes in the bulk statement or
  a sync-routed handler, never an async one.
- Tests: async transport `in-memory://`, assert with `getSent()`, call
  handlers directly to test side effects.

## Odds and ends

- Per-row logging leaks: `fingers_crossed` buffers every record. Log
  summaries before and after the loop.
- Very large or remote sources: page the source, persist a cursor, make
  `sync()` idempotent (upsert by external key), add `--since`/`--limit`.
- Profile before tuning; for API imports, latency and rate limits usually
  dwarf the DB writes. `bin/console --profile -vvv <command>` needs debug
  mode, so profile in a separate run, not with `--no-debug`.

https://www.doctrine-project.org/projects/doctrine-orm/en/current/reference/batch-processing.html
