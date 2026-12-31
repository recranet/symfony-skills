---
name: symfony-ddev
description: Run shell commands in a Symfony project that has .ddev/config.yaml - bin/console, symfony lsp:check, composer, php, phpunit, Doctrine migrations, Messenger workers - inside the ddev web container, or run a git worktree as its own ddev project, add services, catch mail or profile in a ddev project (Mailpit, Redis, RabbitMQ, Elasticsearch, Gotenberg add-ons, XHGui). Use before running any command in a Symfony project with .ddev/config.yaml, instead of running php, composer or bin/console on the host.
---

# Symfony with ddev

Check for `.ddev/config.yaml` once per session. When it exists, every PHP,
Composer and console command runs in the web container: the database (host
`db`), Redis, RabbitMQ and Mailpit only resolve there, and the host PHP may
differ or be missing.

| Plain command | With ddev |
|---------------|-----------|
| `php bin/console …`, `symfony console …` | `ddev exec bin/console …`, or `ddev exec symfony console …` |
| `symfony lsp:check …` | `ddev exec symfony lsp:check …` |
| `composer …` | `ddev composer …` |
| `php …` | `ddev php …` |
| `bin/phpunit`, `vendor/bin/…`, other `symfony …` | `ddev exec …` (runs in the project root) |

The Symfony CLI is in the web image only with `type: symfony`. For another
type, install it the way ddev does, in `.ddev/web-build/Dockerfile.symfony-cli`,
then `ddev restart`:

```dockerfile
RUN curl -1sLf 'https://dl.cloudsmith.io/public/symfony/stable/setup.deb.sh' | bash \
    && apt-get update \
    && apt-get install -y --no-install-recommends symfony-cli \
    && rm -rf /var/lib/apt/lists/*
```

(`webimage_extra_packages` can't: the package comes from Symfony's own apt
repository.)

## Symfony Language Tools

- Before `ddev exec symfony lsp:check`, check that `ddev exec symfony version`
  is 5.20 or newer: an older CLI doesn't have `lsp:check` and passes it on,
  downloading the Upsun CLI. The image keeps the CLI it was built with;
  `ddev utility rebuild` rebuilds it without Docker cache and installs the
  current one.
- A language server or check running on the host boots the application in
  the container with this `.symfony-lsp.json` (`ddev exec` allocates no TTY
  when stdin and stdout aren't terminals, and forwards piped stdin):

  ```json
  {"version": 1, "phpCommand": ["ddev", "exec", "php"], "containerProjectRoot": "/var/www/html"}
  ```

  With that file, the check inside the container needs
  `ddev exec symfony lsp:check --php-command='["php"]' --no-container-project-root`.

Git and file edits stay on the host. From the host (a database GUI), connect
to `localhost` on the port from `ddev describe`.

## Git worktrees

A worktree inside a registered project (such as `.claude/worktrees/<name>`)
needs to be registered itself: until then, ddev commands there can act on the
outer project. Check with `ddev list`.

- Use the project's own worktree command in `.ddev/commands/host/` if it has one.
- Otherwise give the worktree a unique `name` in `.ddev/config.local.yaml` first,
  then run `ddev start` and answer `y` to "Use the nested project?". That
  registers it.
- Never use `ddev start -y` for this: it skips the question and starts the outer
  project.
- In a host command, find the worktree with `git rev-parse --show-toplevel`:
  `DDEV_APPROOT` is the outer project until the worktree is registered.
- Remove the stack with `ddev delete -Oy`, only once `ddev list` shows the
  worktree.

## Managed `.env.local`

With `type: symfony`, every `ddev start` rewrites these keys in `.env.local`:
`DATABASE_URL` (with `serverVersion`) and `DATABASE_*`, `MAILER_DSN`
(`smtp://127.0.0.1:1025`, Mailpit) and `MAILER_*`, and with the Redis add-on
`REDIS_URL` and `REDIS_*`. Don't hand-edit those keys there: override them in
`.env.dev.local`, or set `disable_settings_management: true` in
`.ddev/config.yaml` to stop ddev writing the file.

`.env.local` is not loaded in the `test` env, so `ddev exec bin/phpunit` does
not get that `DATABASE_URL`: put the `@db` URL in `.env.test` or
`.env.test.local`.

## Migrations

Never run `make:migration`, `doctrine:migrations:diff` or
`doctrine:migrations:migrate` without the prefix. On the host, `db` does not
resolve, or a `DATABASE_URL` override reaches some other local database: the
diff is generated against the wrong schema, or the migration runs (and is
recorded) where nobody looks, with no error. If `make:migration` says "No
changes detected" right after a mapping change, check the prefix first.

## Messenger workers

Foreground: `ddev exec bin/console messenger:consume async -vv`. To keep one
running, add a supervised daemon in `.ddev/config.yaml`, then `ddev restart`.
List every transport the project consumes (e.g. `scheduler_<name>` too).
`symfony run --watch` (needs the Symfony CLI in the web image) restarts the
worker when code changes:

```yaml
web_extra_daemons:
    - name: messenger
      command: symfony run --watch=config,src,templates,vendor php bin/console messenger:consume async -vv
      directory: /var/www/html
```

Without `--watch`, restart after changing handlers or messages:
`ddev exec supervisorctl restart 'webextradaemons:*'`. Output is in
`ddev logs`.

## Mail

Mailpit is built in and wired through the managed `MAILER_DSN`; open the UI
with `ddev mailpit`.

## Add-ons and extra services

`ddev add-on list --installed` before assuming a service is missing;
install with `ddev add-on get <repo>`. Hosts from the web container:

| Add-on | DSN / host | Commands |
|--------|------------|----------|
| `ddev/ddev-redis` | `redis://redis:6379` | `ddev redis-cli …`, `ddev redis-flush` |
| `ddev/ddev-rabbitmq` | `amqp://rabbitmq:rabbitmq@rabbitmq:5672/%2f` | `ddev rabbitmq apply`, `ddev rabbitmq wipe`, `ddev rabbitmq launch` |
| `ddev/ddev-elasticsearch` | `http://elasticsearch:9200` | none |
| `echavaillaz/ddev-gotenberg` | `http://gotenberg:3000` | none |

- The Messenger AMQP transport needs `ext-amqp`, which the web image lacks:
  add `webimage_extra_packages: ["php${DDEV_PHP_VERSION}-amqp"]` to
  `.ddev/config.yaml` and `ddev restart`.
- `ddev rabbitmq apply` creates the vhosts, queues and users from
  `.ddev/rabbitmq/config.yaml`; keep its queues in line with the Messenger
  transports. Apply it on every start with
  `hooks: { post-start: [ { exec-host: ddev rabbitmq apply } ] }` in
  `.ddev/config.yaml`.

- A service without an add-on: add `.ddev/docker-compose.<name>.yaml`; ddev
  merges every `docker-compose.*.yaml` in `.ddev/` on `ddev start`.

## Profiling requests

`bin/console --profile` covers one command. For page requests use XHGui (the
default `xhprof_mode`): `ddev xhgui on`, reproduce the request, open the UI
with `ddev xhgui`, then `ddev xhgui off`.

https://docs.ddev.com/en/stable/users/quickstart/#symfony
