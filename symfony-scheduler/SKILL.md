---
name: symfony-scheduler
description: "Recurring work with symfony/scheduler - #[AsCronTask] and #[AsPeriodicTask], schedule providers, state and locking across workers, sending tasks to Messenger transports. Use whenever a Symfony task should run on an interval or cron expression, even if the user asks for a crontab entry or a cron bundle."
---

# symfony/scheduler

- `#[AsPeriodicTask(frequency: '1 hour', schedule: 'feeds', jitter: 60)]` or
  `#[AsCronTask('0 3 * * *')]` goes on a service or next to `#[AsCommand]` on a
  command. Attributes (`AsPeriodicTask`, `AsCronTask`, `AsSchedule`) are in
  `Symfony\Component\Scheduler\Attribute`; `Schedule`, `RecurringMessage` and
  `ScheduleProviderInterface` in `Symfony\Component\Scheduler`.
- On a service (class, or a method; repeatable) the task is a `ServiceCallMessage` (`Symfony\Component\Scheduler\Messenger`)
  (`method:`, `arguments:` as named arguments); on a command a `RunCommandMessage`
  (`arguments: 'foo --bar=1'` as a CLI string). Other options: `schedule` (default
  `default`), `jitter` (seconds), `timezone` (cron), `from`/`until` (periodic),
  `transports`, `env` (`'prod'` or a list; all environments when empty) and `stamps`
  (classes, not instances: `[DelayStamp::class => [5000], SomeStamp::class]`).
- Cron needs `dragonmantank/cron-expression`. `#` picks a stable value per message to
  spread load: `# # * * *`, ranges `#(0-7)`, aliases `#hourly`, `#daily`, `#weekly`,
  `#monthly`, `#midnight` (between 0:00 and 2:59). Hashed day-of-month is 1-28.
- `every()` takes no comma-separated weekdays (use cron); without `from` the first
  run is one period after the worker starts.
- Schedule `<name>` runs only while `messenger:consume scheduler_<name>` runs (a regex
  such as `'scheduler_.*'` consumes them all); its transport is registered
  automatically.
- The scheduler worker handles scheduled messages itself (a slow task delays the rest
  of the schedule) unless `scheduler.use_messenger_routing: true`, which sends them to
  the senders configured for their class; a class without a sender still runs in the
  worker. Leaving the option unset is deprecated (it becomes `true` in 9.0).
- Attribute tasks are `ServiceCallMessage`/`RunCommandMessage`, so routing the task's
  own class does nothing: route those classes in `messenger.yaml` (the routing rule of
  symfony-messenger); `transports:` on one task wins over routing. `new RedispatchMessage($message, 'async')` does the same in a provider;
  without transport names it goes to the class's senders. Middleware and scheduler
  events see the wrapped message, which carries a `ScheduledStamp`. Attribute tasks
  routed off the worker need a signing transport (symfony-messenger).
- A routed message must be serializable. `PreRunEvent`, `PostRunEvent` and
  `FailureEvent` fire twice per run: in the scheduler worker (`getResult()` is `null`)
  and in the consuming worker. In the consuming worker `MessageContext::$trigger` is a
  `SerializedTrigger` whose `getNextRunDate()` throws; read
  `$envelope->last(ScheduledStamp::class)->messageContext->nextTriggerAt`
  (`Symfony\Component\Scheduler\Messenger\ScheduledStamp`; a handler can take the stamp as an argument).

- Config: `scheduler.use_messenger_routing: true` and per schedule
  `scheduler.schedules.<name>.stateful: true` / `process_only_last_missed_run: true`.
- `framework.scheduler` and the `scheduler` root key are
  interchangeable (SchedulerBundle, shipped by symfony/scheduler); follow
  the project's files.
- `stateful: true` keeps the state in `cache.scheduler` and, when `lock.factory`
  exists, locks the schedule; on multi-host setups point the schedule's own
  `scheduler.schedules.<name>.cache_pool`/`lock_factory` at shared stores. It covers attribute tasks and provider schedules alike.

## Schedule providers

A class with `#[AsSchedule('default')]` implements `ScheduleProviderInterface`;
`getSchedule()` returns `$this->schedule ??= (new Schedule())->add(RecurringMessage::cron(...))`
chained with `->stateful($cache)` (any `Symfony\Contracts\Cache\CacheInterface`,
e.g. an injected `cache.app`), `->processOnlyLastMissedRun(true)` and
`->lock($lockFactory->createLock('scheduler_default'))`.
`RecurringMessage::cron($expression, $message)` and
`RecurringMessage::every($frequency, $message)` take the message last; for a
command the message is `new RunCommandMessage('app:x --y=1')`
(`Symfony\Component\Console\Messenger`).

- One provider per schedule name (a second one throws). Attribute tasks with the same
  schedule name are added to the provider's schedule.
- Build with `add()`. `with()` is deprecated: it returns a fresh `Schedule`, dropping a
  lock, state or listeners set before it; `clone` a schedule to derive one.
- Memoize the `Schedule`: `add()`, `remove()`, `removeById()` and `clear()` at runtime
  restart the trigger heap, but only in the worker process holding that instance.
  When the tasks come from data edited elsewhere, read it in the provider and call
  the invokable `WorkerRestarter` service with `'scheduler_default'` after each change
  (`messenger:stop-workers scheduler_default` from the CLI).
- Without `stateful()` a restarted worker forgets the last run: runs missed while it
  was down are skipped and periodic triggers restart their period. With it every
  missed run fires, unless `processOnlyLastMissedRun(true)` (the bool is required).
- Without `lock()` every consumer of `scheduler_<name>` fires every task. The lock
  covers the whole schedule: one worker generates messages, the others stand by (high
  availability, not throughput). Its TTL (300 s by default in `createLock()`) must
  exceed the time to handle all messages due at once, or another worker takes over and
  runs them again; send long tasks to a transport. Across hosts, lock store and cache
  must be shared (the default `lock.factory` is host-local, see symfony-lock).
- `before()`, `after()` and `onFailure()` register on the schedule itself and run for
  its messages only; passing a dispatcher to `new Schedule()` is deprecated.
  `PreRunEvent::shouldCancel(true)` skips the message, `FailureEvent::shouldIgnore(true)`
  swallows the error.
- `RecurringMessage::trigger(new ExcludeTimeOfDayTrigger($inner, '23:00', '04:00', ?$timezone), $message)`
  skips the same window every day (it may span midnight); `$inner` is any
  `TriggerInterface`, e.g. `CronExpressionTrigger::fromSpec('*/5 * * * *')` (both in
  `Symfony\Component\Scheduler\Trigger`).
- `debug:scheduler` lists the next runs (`--sort` orders them by date).

Namespaces: `RedispatchMessage` (`Symfony\Component\Messenger\Message`), `PreRunEvent`, `PostRunEvent`, `FailureEvent` (`Symfony\Component\Scheduler\Event`; the `before()`/`after()`/`onFailure()` listener receives one).

https://symfony.com/doc/8.2/scheduler.html
