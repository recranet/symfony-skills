---
name: symfony-console
description: "Console commands with symfony/console - invokable #[AsCommand] classes, #[Argument]/#[Option]/#[MapInput] input mapping, #[Ask]/#[AskChoice]/#[Interact] prompts, method-based commands, sub-commands (`app user create`), value resolvers (services, entities, dates in __invoke()), SymfonyStyle, LockableTrait, signals, runCommand() tests. Use whenever creating or editing a CLI command, bin/console task, cron entrypoint or backfill script in a Symfony project, instead of a standalone PHP script."
---

# symfony/console

- Write a command as a class with `#[AsCommand]` and an `__invoke()` that
  returns an `int` (`Command::SUCCESS`, `FAILURE`, `INVALID`); it does not
  extend `Command`. Extend `Command` only for the `initialize()`/`interact()`
  hooks; `configure()` + `execute()` is the legacy style. A `Command`
  subclass runs its `__invoke()` only when it does not override `execute()`.
- Full-screen interactive terminal apps: use the `symfony-tui` skill.
- `name`, `description`, `help`, `usages`, `aliases` and `hidden` go in
  `#[AsCommand]` (keeps the command lazy), not in `configure()`. Options the
  code reads from `InputInterface` go in `options: [new InputOption(...)]`.
  In `help`, `%command.invocation%` renders the shell line that runs the
  command, including the Symfony CLI launcher (`symfony console app:x`,
  `bin/console app:x`).
- Commands start with the `framework.default_locale` locale, not php.ini's
  `intl.default_locale`.
- Never `exit()`: return the exit code.

## Input

```php
#[AsCommand('app:export-orders', description: 'Export orders to a file')]
final class ExportOrdersCommand
{
    public function __construct(private OrderExporter $exporter)
    {
    }

    public function __invoke(
        SymfonyStyle $io,
        #[Argument(description: 'Target file'), Ask('Where should the export go?')] string $target,
        #[Option] Format $format = Format::Csv,   // backed enum
        #[Option(shortcut: 'l')] int $limit = 1000,
        #[Option] bool $dryRun = false,           // --dry-run
        #[Option] array $status = [],             // --status=new --status=paid
    ): int {
        // ...
        return Command::SUCCESS;
    }
}
```

- Names are the parameter name in kebab-case (`$dryRun` is `--dry-run`);
  `name:` overrides it.
- An argument is required unless it has a default or is nullable; an `array`
  argument takes all remaining values.
- An option must have a default. `bool = false` is a flag; `bool = true` or
  `?bool = null` is negatable (`--x`/`--no-x`); a nullable option must default
  to `null`; `string|bool $x = false` (also `int|bool`, `float|bool`) takes an
  optional value (`--x` gives `true`). A variadic parameter (`string ...$ids`,
  `Format ...$formats`) acts like an `array` argument or option, with no default.
- Types: `string`, `int`, `float`, `bool`, `array` and backed enums (invalid
  values fail with the list of valid ones; the cases become completions),
  plus the types of the value resolvers below. Defaults may be objects
  (`Format::Csv`, `new DatePoint('-1 week')`). An `array` of enums needs the
  item type in PHPDoc (`@param list<Format> $formats`, `@var Format[]`).
- `#[Option(hidden: true)]` leaves an option out of help and completion (still
  accepted); `deprecated: true` warns on stderr when it is passed.
- `#[Ask]` prompts for a missing value: only on required arguments (optional
  ones throw), yes/no for `bool`, `hidden: true` for secrets, skipped with
  `--no-interaction`.
  `constraints: [new Assert\Email()]` re-asks until the answer is valid.
- `#[AskChoice('Select a role', ['admin', 'editor'])]` asks a choice question;
  a backed enum type supplies the choices, an `array` type makes it
  multi-select (no default then).
- `Symfony\Component\Console\Input\File\InputFile` with `#[Argument, Ask(...)]`
  takes a path, or an image pasted in terminals that support it
  (`isTempFile()`, `move()`, `getMimeType()`). `InputFile ...$files` or an
  `array` with `@param InputFile[]` takes several.
- A wrapper that forwards its trailing arguments extends `Command` and calls
  `$this->getDefinition()->setIgnoreExtraArguments()` in `configure()`:
  parsing stops at the first extra argument instead of throwing
  `UnexpectedArgumentException` (options before it are still parsed), and
  `$input->getUnparsedTokens()` (`ArgvInput`/`ArrayInput`) returns it and
  every token after it.

## Value resolvers

`__invoke()` parameters resolve like controller arguments:

```php
public function __invoke(
    ReportGenerator $reports,                                    // any service
    #[Autowire('%kernel.project_dir%')] string $projectDir,
    #[Argument, MapEntity(mapping: ['user' => 'email'])] User $user,
    #[Argument] Uuid $batch,                                     // Uuid, Ulid
    #[Option, MapDateTime(format: 'Y-m-d')] ?\DateTimeImmutable $since = null,
): int
```

- `MapEntity` is `Symfony\Bridge\Doctrine\Attribute\MapEntity` and
  `MapDateTime` is `Symfony\Component\Console\Attribute\MapDateTime`. Entity,
  date, UID and enum parameters still need `#[Argument]` or `#[Option]`.
- Custom resolvers implement
  `Symfony\Component\Console\ArgumentResolver\ValueResolver\ValueResolverInterface`
  (not HttpKernel's); `#[ValueResolver(Foo::class)]` targets one.

## Input DTOs and `#[Interact]`

```php
final class ImportInput
{
    #[Argument, Ask('Source file')]
    public string $source;

    #[Option]
    public ?Format $format = null;

    #[Interact]
    public function prompt(SymfonyStyle $io): void
    {
        // custom prompts; runs after the #[Ask] prompts
    }
}

public function __invoke(#[MapInput] ImportInput $input): int
```

- Properties take the same attributes and rules as parameters; a property
  with `#[MapInput]` nests another DTO.
- Validator constraints on the properties are checked after the input is
  resolved (`#[MapInput(validationGroups: ['import'])]` selects groups) and
  throw `InputValidationFailedException`. Without symfony/validator they are
  silently ignored.
- `#[Interact]` marks a public, non-static method on the command or the DTO;
  it accepts the same parameter types as `__invoke()`. The command's
  `#[Interact]` runs last.

## Method-based commands

```php
#[AsCommand('app:user')]
final class UserCommands
{
    public function __construct(private UserManager $users)
    {
    }

    #[AsCommand('create', description: 'Create a user')] // app:user:create
    public function create(#[Argument] string $email): int { /* ... */ }

    #[AsCommand('delete', aliases: ['remove'])]          // app:user:delete, app:user:remove
    public function delete(#[Argument, MapEntity] User $user): int { /* ... */ }
}
```

- Method names and aliases are relative to the class-level name; repeating the
  prefix (`app:user:create`) throws. Without a class-level attribute, methods
  use full names. A `Command` subclass can't declare method-level commands.
- The class-level attribute registers `app:user`: `__invoke()` if the class
  has one, otherwise a parent command that lists its sub-commands (its
  `options:` are the parent's options). `hidden: true` on it hides all methods.

## Sub-commands

- Every `a:b:c` name also runs as `a b c`; each level parses its own options
  (`docker --context=prod compose up --detach`), and sub-commands do not
  inherit their parent's options; read them via a `CommandChain $chain`
  parameter: `$chain->getInput('docker')?->getOption('context')`.
- A word that names a registered sub-command runs it instead of filling the
  parent's argument: with `app:import` and `app:import:users` registered,
  `app:import users` runs `app:import:users`. Use `app:import -- users` to pass
  it as the argument.
- `list` shows only the parent line; `list app` or `--raw` shows all.

## Calling another command

Prefer a shared service. Otherwise:

```php
public function __invoke(OutputInterface $output, Application $application): int
{
    $input = new ArrayInput(['command' => 'app:send-welcome-email', 'username' => $username]);
    $input->setInteractive(false);
    $exitCode = $application->doRun($input, $output);
    // ...
}
```

`doRun()`, not `run()` (may exit the process) nor `find()->run()` (skips the
console events). Run `cache:clear`/`cache:warmup` in a separate process.

## Locking and signals

- `use LockableTrait;` then `if (!$this->lock()) { return Command::SUCCESS; }`.
  It locks per server (semaphore or flock, shared by every project on that
  server); for another store assign `$this->lockFactory = $lockFactory;` in the
  constructor (no promoted property: the trait declares it).
- A lock resource named `console` (`lock: {resources: {console: ...}}`, e.g. a
  Redis DSN) is autowired via `setLockFactory()`; a `$this->lockFactory` set
  in the constructor wins.
- Expiring stores (e.g. Redis) release the lock after 300 seconds; pass a TTL
  for longer runs: `$this->lock(null, false, 3600)`.
- On a signal (SIGINT, SIGTERM, SIGQUIT, SIGUSR1/2) the command stops with
  exit code 128 + the signal number (`130` for SIGINT, `143` for SIGTERM)
  unless a `ConsoleEvents::SIGNAL` listener or the command changes it; under
  systemd, handle SIGTERM or set `SuccessExitStatus=143`. To clean up or stop
  gracefully, implement `SignalableCommandInterface`
  (`getSubscribedSignals(): array`,
  `handleSignal(int $signal, int|false $previousExitCode = 0): int|false`,
  return `false` to keep running).

## Tests

```php
$result = static::runCommand('app:export-orders', ['--dry-run' => true], ['orders.csv']); // KernelTestCase; input, answers
$this->assertCommandIsSuccessful($result); // also assertCommandFailed(), assertCommandIsInvalid()
```

`ExecutionResult`: `getOutput()`, `getErrorOutput()`, `getDisplay()`, `statusCode`.

`CommandTester` does not dispatch console events; use `ApplicationTester`
(with `setAutoExit(false)`) for that.

https://symfony.com/doc/8.2/console.html
