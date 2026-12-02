---
name: symfony-console
description: "Console commands with symfony/console - invokable #[AsCommand] classes, #[Argument]/#[Option]/#[MapInput] input mapping, #[Ask]/#[Interact] prompts, SymfonyStyle, LockableTrait, signals, CommandTester. Use whenever creating or editing a CLI command, bin/console task, cron entrypoint or backfill script in a Symfony project, instead of a standalone PHP script."
---

# symfony/console

- Write a command as a class with `#[AsCommand]` and an `__invoke()` that
  returns an `int` (`Command::SUCCESS`, `FAILURE`, `INVALID`); it does not
  extend `Command`. Extend `Command` only for the `initialize()`/`interact()`
  hooks or a definition change in `configure()` (below); `configure()` + `execute()` is the legacy style. A `Command`
  subclass runs its `__invoke()` only when it does not override `execute()`.
- `name`, `description`, `help`, `usages`, `aliases` and `hidden` go in
  `#[AsCommand]` (keeps the command lazy), not in `configure()`. Static
  `getDefaultName()`/`getDefaultDescription()` and `Application::add()` are
  deprecated: use `#[AsCommand]` and `addCommand()`.
- `__invoke()` accepts only `InputInterface`, `OutputInterface`,
  `SymfonyStyle`, `Cursor`, `Application` and parameters mapped with
  `#[Argument]`, `#[Option]` or `#[MapInput]`; any other type throws
  "Unsupported type". Inject services in the constructor.
- A `setCode()` closure with untyped parameters or a non-`int` return (`: void`)
  is deprecated: type them and return an `int`.
- Never `exit()`: return the exit code.

## Input

`AsCommand`, `Argument`, `Option`, `Ask`, `Interact` and `MapInput` are in
`Symfony\Component\Console\Attribute`.

```php
public function __invoke(
    SymfonyStyle $io,
    #[Argument(description: 'Target file'), Ask('Where should the export go?')] string $target,
    #[Option] ?Format $format = null,         // backed enum
    #[Option(shortcut: 'l')] int $limit = 1000,
    #[Option] array $status = [],             // --status=new --status=paid
): int
```

- Names are the parameter name in kebab-case (`$dryRun` is `--dry-run`);
  `name:` overrides it.
- An argument is required unless it has a default or is nullable; an `array`
  argument takes all remaining values.
- An option must have a default. `bool = false` is a flag; `bool = true` or
  `?bool = null` is negatable (`--x`/`--no-x`); a nullable option must default
  to `null`; `string|bool $x = false` (also `int|bool`, `float|bool`) takes an
  optional value (`--x` gives `true`).
- Types: `string`, `int`, `float`, `bool`, `array` and backed enums (invalid
  values fail with the list of valid ones; the cases become completions).
  Defaults must be scalars, arrays or `null`: an enum case as default is a
  `TypeError`, so an optional enum is `?Format $format = null`.
- `#[Ask]` prompts for a missing value: only on required arguments (optional
  ones throw), yes/no for `bool`, `hidden: true` for secrets, skipped with
  `--no-interaction`.

## Input DTOs and `#[Interact]`

- `__invoke(#[MapInput] ImportInput $input)` maps input onto a DTO whose public
  properties carry `#[Argument]` or `#[Option]`, with `#[Ask]` next to an
  `#[Argument]` (`#[Argument, Ask('Source file')]`).
- Properties take the same attributes and rules as parameters; a property
  with `#[MapInput]` nests another DTO.
- `#[Interact]` marks a public, non-static method on the command or the DTO;
  it accepts the same parameter types as `__invoke()` and runs after the
  `#[Ask]` prompts. The command's `#[Interact]` runs last.

## Calling another command

Prefer a shared service. Otherwise take
`Symfony\Component\Console\Application $application` in `__invoke()` and call
`$application->doRun($input, $output)`, which returns the exit code, with an
`ArrayInput(['command' => 'app:...', 'username' => $username, '--status' => ['new', 'paid']])`
(repeatable options take an array, also in `CommandTester::execute()`) on
which you called `setInteractive(false)`. `doRun()`, not `run()` (may exit the process) nor
`find()->run()` (skips the console events). Run `cache:clear`/`cache:warmup` in
a separate process.

## Locking and signals

- `use LockableTrait;` (`Symfony\Component\Console\Command`; it takes the
  `#[AsCommand]` name, so invokable commands work) then
  `if (!$this->lock()) { return Command::SUCCESS; }`.
  It locks per server (semaphore or flock, shared by every project on that
  server); for another store assign `$this->lockFactory = $lockFactory;` in the
  constructor (no promoted property: the trait declares it).
- Expiring stores (e.g. Redis) release the lock after 300 seconds.
- On a signal (SIGINT, SIGTERM, SIGQUIT, SIGUSR1/2) the command stops with
  exit code `0` unless a `ConsoleEvents::SIGNAL` listener or the command
  changes it. To clean up or stop gracefully, implement
  `SignalableCommandInterface` (`Symfony\Component\Console\Command`; an
  invokable `#[AsCommand]` class can)
  (`getSubscribedSignals(): array`,
  `handleSignal(int $signal, int|false $previousExitCode = 0): int|false`,
  return `false` to keep running).

## Tests

- `new CommandTester((new Application(self::bootKernel()))->find('app:...'))`,
  with FrameworkBundle's `Symfony\Bundle\FrameworkBundle\Console\Application`.
- `setInputs([...])` answers prompts; in `execute()` flags take `true`
  (`['--dry-run' => true]`); then `assertCommandIsSuccessful()`.
- `CommandTester` does not dispatch console events; use `ApplicationTester`
  (with `setAutoExit(false)`) for that.

https://symfony.com/doc/7.4/console.html
