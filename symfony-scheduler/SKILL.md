---
name: symfony-scheduler
description: "Recurring work with symfony/scheduler - #[AsCronTask] and #[AsPeriodicTask], schedule providers, state and locking across workers, sending tasks to Messenger transports. Use whenever a Symfony task should run on an interval or cron expression, even if the user asks for a crontab entry or a cron bundle."
---

# symfony/scheduler

```php
#[AsPeriodicTask(frequency: '1 hour', schedule: 'feeds', jitter: 60)]
#[AsCommand('app:feeds:sync')]
final class SyncFeedsCommand
{
    public function __invoke(): int
    {
        return Command::SUCCESS;
    }
}
```

- On a service (class, or a method; repeatable) the task is a `ServiceCallMessage`
  (`method:`, `arguments:` as named arguments); on a command a `RunCommandMessage`
  (`arguments: 'foo --bar=1'` as a CLI string). Other options: `schedule` (default
  `default`), `jitter` (seconds), `timezone` (cron), `from`/`until` (periodic),
  `transports`.
- Cron needs `dragonmantank/cron-expression`. `#` picks a stable value per message to
  spread load: `# # * * *`, ranges `#(0-7)`, aliases `#hourly`, `#daily`, `#weekly`,
  `#monthly`, `#midnight` (between 0:00 and 2:59). Hashed day-of-month is 1-28.
- `every()` takes no comma-separated weekdays (use cron); without `from` the first
  run is one period after the worker starts.
- Schedule `<name>` runs only while `messenger:consume scheduler_<name>` runs (a regex
  such as `'scheduler_.*'` consumes them all); its transport is registered
  automatically.
- The scheduler worker handles scheduled messages itself, ignoring
  `framework.messenger.routing`: a slow task delays the rest of the schedule. Send
  work elsewhere with `transports: 'async'` or `new RedispatchMessage($message,
  'async')` (transport name required); it then carries a `ScheduledStamp`. The
  handlers of `ServiceCallMessage`, `RunCommandMessage` and `RedispatchMessage`
  require signed messages: see symfony-messenger.

## Schedule providers

```php
#[AsSchedule('default')]
final class DefaultSchedule implements ScheduleProviderInterface
{
    // ...
    public function getSchedule(): Schedule
    {
        return $this->schedule ??= (new Schedule())
            ->add(RecurringMessage::cron('0 3 * * *', new GenerateDailyReport()))
            ->stateful($this->cache)
            ->processOnlyLastMissedRun(true)
            ->lock($this->lockFactory->createLock('scheduler_default'));
    }
}
```

- One provider per schedule name (a second one throws). Attribute tasks with the same
  schedule name are added to the provider's schedule, so a provider that only sets
  `stateful()` and `lock()` gives attribute tasks state and a lock.
- Build with `add()`: `with()` returns a fresh `Schedule`, dropping a lock or state set
  before it.
- Memoize the `Schedule`: `add()`, `remove()`, `removeById()` and `clear()` at runtime
  restart the trigger heap, but only in the worker process holding that instance.
- Without `stateful()` a restarted worker forgets the last run: runs missed while it
  was down are skipped and periodic triggers restart their period. With it every
  missed run fires, unless `processOnlyLastMissedRun(true)` (the bool is required).
- Without `lock()` every consumer of `scheduler_<name>` fires every task. The lock
  covers the whole schedule: one worker generates messages, the others stand by (high
  availability, not throughput). Its TTL (300 s by default in `createLock()`) must
  exceed the time to handle all messages due at once, or another worker takes over and
  runs them again; send long tasks to a transport. Across hosts, lock store and cache
  must be shared (the default `lock.factory` is host-local, see symfony-lock).
- `before()`, `after()` and `onFailure()` throw unless the schedule was built with
  `new Schedule($dispatcher)`, and add the listener to that dispatcher: with the
  app's `event_dispatcher` it runs for the messages of every schedule.
  `PreRunEvent::shouldCancel(true)` skips the message, `FailureEvent::shouldIgnore(true)`
  swallows the error.
- `debug:scheduler` lists the next runs (`--sort` orders them by date).

https://symfony.com/doc/8.1/scheduler.html
