---
name: symfony-process
description: Run external processes with symfony/process - Process, PhpSubprocess, ExecutableFinder, timeouts, streaming output, async processes, RunProcessMessage. Use instead of exec, shell_exec, system, passthru, proc_open or backticks whenever Symfony code shells out to another program.
---

# symfony/process

- `fromShellCommandline()` only for shell features (pipes, redirects), with
  variable values passed as env vars and referenced as `"${:NAME}"`, which is
  escaped portably and fails if unset.
- `env` is merged into the inherited environment, it does not replace it; set
  a variable to `false` to remove it (`['APP_ENV' => false]`).
- Timeout (60 s) and idle timeout are only checked in `run()`, `wait()`,
  `waitUntil()` and `getIterator()` (and once in `start()`): in your own loop
  after `start()`, call `checkTimeout()`; it throws `ProcessTimedOutException`.
- The destructor stops a running process, so a `start()`ed process dies when
  its object goes out of scope or PHP exits; `setOptions(['create_new_console'
  => true])` lets it outlive the script.
- `new PhpSubprocess(['bin/console', ...])` runs PHP with the parent's current
  ini settings (e.g. a `-d memory_limit`); `Process`/`PhpProcess` use php.ini.
- `ProcessFailedException` (from `mustRun()`) includes stdout and stderr in its
  message.
- `setIgnoredSignals([SIGINT])` stops signal forwarding to the child.
- `inheritStdio()` gives the child PHP's own stdin/stdout/stderr (the script's
  redirects and pipes apply, unlike `setTty()`). Output is not captured or
  passed to callbacks, `setInput()` still overrides stdin; TTY, idle timeout,
  `getIterator()` and `waitUntil()` throw. Ctrl+C reaches both: to survive it
  use a no-op `pcntl_signal(SIGINT, ...)` handler (not `SIG_IGN`, the child
  inherits it) and catch `ProcessSignaledException`.
- Dispatch `new RunProcessMessage([...])` (or `RunProcessMessage::fromShellCommandline()`)
  to run a process in a Messenger worker: the handler `mustRun()`s it and
  returns a `RunProcessContext`; on failure it throws
  `RunProcessFailedException` (`->context`). The message and context are in
  `Symfony\Component\Process\Messenger`, the exception in
  `Symfony\Component\Process\Exception`. Route it to a transport with
  `sign: true` (see symfony-messenger).

https://symfony.com/doc/8.2/components/process.html
