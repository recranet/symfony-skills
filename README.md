# symfony-skills

Claude Code skills for Symfony projects. They give Claude the APIs, deprecations
and house conventions of one Symfony version, and steer it to first-party
components instead of vendor libraries.

## Branches

The repo follows the Symfony branching model: one branch per maintained Symfony
version, each describing exactly that version.

| Branch | Symfony |
|--------|---------|
| `7.4` | 7.4 LTS |
| `8.1` | 8.0 and 8.1 |
| `8.2` | 8.2, the default branch |

Install the skills from the branch that matches the project's
`symfony/framework-bundle`. How changes move between branches is described in
[CONTRIBUTING.md](CONTRIBUTING.md).

## Skills

This branch describes Symfony 8.2. Each directory is a skill (`SKILL.md`,
sometimes with `references/` for house conventions).

| Skill | Covers |
|-------|--------|
| `symfony` | The hub: routes every task to its skill, lists the components without a skill, and holds the version's facts for controllers, routing, services, configuration, Twig and translation |
| `symfony-doctrine` | Entities, migrations, `#[MapEntity]`, ORM 3 and DBAL 4; `references/imports.md` for memory-safe batch imports |
| `symfony-console` | Invokable `#[AsCommand]` commands, input attributes, prompts, `SymfonyStyle` |
| `symfony-tui` | Full-screen and interactive terminal UIs |
| `symfony-security` | Firewalls, authenticators, access tokens, OIDC login, voters, CSRF |
| `symfony-form` | Forms and multi-step form flows |
| `symfony-validator` | Constraint attributes, custom constraints, groups |
| `symfony-serializer` | Serialization, groups, name converters, request payload DTOs |
| `symfony-object-mapper` | Mapping between DTOs, entities and API resources |
| `symfony-json-streamer` | Reading and writing large JSON as a stream |
| `symfony-type-info` | PHP types for JsonStreamer, Serializer and PropertyInfo |
| `symfony-json-schema` | JSON Schema generated from PHP classes and tool methods |
| `symfony-key-management` | Encrypting application data with KMS or local keys |
| `symfony-testing` | `KernelTestCase`, `WebTestCase`, the test container, test database isolation |
| `symfony-messenger` | Messages, handlers, transports; routing, flush ownership, sync vs async, outbox |
| `symfony-scheduler` | `#[AsCronTask]` / `#[AsPeriodicTask]`, schedule providers |
| `symfony-mailer` | Email, transports, async sending |
| `symfony-notifier` | Chat, SMS and push notifications |
| `symfony-webhook` | Receiving and sending webhooks, RemoteEvent consumers |
| `symfony-http-client` | Outbound HTTP, scoped clients, retries, caching, `MockHttpClient` |
| `symfony-cache` | Pools, cache contracts, tags, backends |
| `symfony-lock` | Locks, TTLs, stores |
| `symfony-rate-limiter` | Limiter policies, reservations, login throttling |
| `symfony-workflow` | State machines, transitions, guards, `#[AsWorkflow]` classes |
| `symfony-process` | Running external processes |
| `symfony-finder` | Finding and iterating files |
| `symfony-filesystem` | Filesystem operations, atomic writes, paths |
| `symfony-string` | Unicode strings, slugger, inflector, emoji |
| `symfony-uid` | UUIDs and ULIDs, Doctrine types |
| `symfony-clock` | Testable time, `MockClock` |
| `symfony-html-sanitizer` | Sanitizing user-submitted HTML |
| `symfony-lsp` | Symfony Language Tools: how names resolve, `symfony lsp:check` |
| `symfony-ddev` | Running commands in a project with `.ddev/config.yaml` |

## Installation

Install with [`npx skills`](https://github.com/vercel-labs/skills):

```sh
npx skills add recranet/symfony-skills
```

This installs the default branch. For another Symfony version, pass the branch:

```sh
npx skills add https://github.com/recranet/symfony-skills/tree/7.4
```

Install all skills, or at least the `symfony` hub plus the component skills you
need: the hub routes tasks to the others.

## Verifying it's active

Open a Symfony project in Claude Code and try:

- "Add a controller for `GET /health` that returns `{"ok": true}`": Claude
  should use `#[Route]` and `$this->json()`.
- "Make sure the webhook handler doesn't run twice": Claude should reach for
  `symfony/lock`, not a Redis SETNX wrapper.
- "Make a console command that backfills user data": Claude should write an
  invokable `#[AsCommand]` class and follow the batch import rules of
  `symfony-doctrine`.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

MIT, see [LICENSE](LICENSE).
