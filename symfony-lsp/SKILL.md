---
name: symfony-lsp
description: "Symfony Language Tools (symfony lsp:check, the symfony-lsp language server) - checks names in PHP, Twig, YAML and XML against the booted application: routes and route parameters, templates and Twig components, translation keys and placeholders, container services and parameters, bundle config keys and types, env processors, Messenger buses, transports and handlers, form and constraint options, console argument and option names, Security firewalls and providers, Stimulus controllers. Use whenever you need to know how a route, service, template, translation, config key, env var, message handler or event listener resolves in a Symfony project, and to validate every change to config, services, routes, controllers, templates, translations or forms before calling it done."
---

# Symfony Language Tools

Boots the application (environment `dev`, debug mode, like `debug:router`)
and checks the Symfony names in your files against what it really has:
routes from every loader, templates through the Twig loader paths and bundle
overrides, form options inherited from parent types and extensions, handlers
and listeners as registered.

- Look things up before grepping: through the `LSP` tool when it is backed by
  `symfony-lsp`, else with the matching `bin/console debug:*` command. If
  hover on a name in `path('…')` returns no route info, the server isn't
  there.
- Verify after editing config, services, routes, controllers, templates,
  translations, forms or handlers: `symfony lsp:check <changed paths>`, and
  the whole workspace after renaming a route, template, translation key,
  bus or transport. Fix every error before reporting the change as done.

## Language server (`LSP` tool)

Hover, go to definition and find references work on Symfony names across
PHP, Twig and YAML:

- route name: path, host, methods, requirements, defaults, controller
- service ID or `#[Target]` name: class, visibility, lazy, decorated service,
  tags, autowiring types; parameter: name and deprecation, never the value
- template name: the file it resolves to; template variables from
  `render()`, `#[Template]` and `{% types %}`
- message: transports and handlers; handler: messages and buses; event:
  listeners in priority order
- `%env(…)%`: processor chain and the `.env` files that declare it, never the
  value
- entity field: Doctrine type, association target, repository (also XML/YAML
  and vendor mappings)
- firewall, user provider, role hierarchy, form option type, translation key

It only resolves names: read the class for what a service or handler does.
Edits get the server's diagnostics pushed back. Completion, rename and quick
fixes exist in the server but not in the `LSP` tool.

Claude Code connects it only through a plugin's `.lsp.json`. The server is
the standalone `symfony-lsp` executable from
https://github.com/symfony/language-tools/releases (linux-x64, linux-arm64,
macos-arm64, windows-x64); the Symfony CLI has no server mode.

```json
{
    "symfony": {
        "command": "symfony-lsp",
        "extensionToLanguage": {
            ".php": "php",
            ".twig": "twig",
            ".yaml": "yaml",
            ".yml": "yaml",
            ".xml": "xml"
        },
        "initializationOptions": { "workspaceTrust": true }
    }
}
```

- Without `workspaceTrust: true` the server asks for trust through a prompt
  Claude Code doesn't answer, and stays limited to file-based features. It
  executes the project's code: set it only for a trusted project.
- Claude Code gives each extension to one server. With a PHP server plugin
  (intelephense) also enabled, the first registered gets `.php` and the
  other is unused for it. Leave `.php` out to keep the PHP server; PHP-side
  Symfony checks then come only from `lsp:check`. `.json`, `.js` and `.ts`
  are left out for the same reason (a TypeScript server).

## `symfony lsp:check`

Symfony CLI 5.20+ downloads the tool and runs it with the project's PHP,
passing every argument to `symfony-lsp check` (same options as the
standalone binary). Never run `symfony lsp …` without the colon, or
`lsp:check` on an older CLI: the CLI hands commands it doesn't have to
`bin/console` or to the Upsun cloud CLI, which it downloads first.

```sh
symfony lsp:check                                   # every app in the workspace
symfony lsp:check src/Controller/ templates/order/ 'config/**/*.yaml'
symfony lsp:check --environment=test                # config/packages/test/, when@test
symfony lsp:check --translation-diagnostics         # missing keys and domains: off by default
symfony lsp:check --format=json                     # also github, gitlab, sarif
symfony lsp:check --list-codes
```

- Exit codes: `0` nothing blocking, `10` blocking diagnostics, `11` invalid
  invocation, config or baseline (also a path that matches nothing), `12`
  incomplete (kernel doesn't boot, timeout), `1` the Symfony CLI couldn't
  fetch or start the tool (see stderr). A `12` run may have missed findings:
  rerun with `--verbose` to see the cause, never treat it as clean.
- Check the project line (`Project .: runtime metadata, environment dev,
  complete`): `source-only` or anything but `complete` means most checks
  were skipped. Paths narrow the report, not the boot.
- Errors block; warnings don't. `config.unknown_key`, `config.invalid_type`,
  `config.deprecated_key` and `env.incompatible_type` are always warnings:
  read them anyway.
- Options take `=`: `--environment prod` fails. Quote glob patterns.
- Each environment and kernel is checked separately (`--environment=`,
  `--kernel=`); a name in a file another environment loads is skipped, but
  config keys and values are checked in every environment.
- It never edits files; no progress output, no watch mode; the report goes
  to stdout.
- It executes the application and writes `var/symfony-lsp/` and the Symfony
  cache. For code you don't trust use `--source-only`, which keeps only
  `env.malformed_chain`, `event.invalid_listener_method`,
  `translation.placeholders` and `config.malformed_structure`.
- Intentional cases: `/* @symfony-lsp-ignore template.not_found (checked at runtime) */`,
  also in Twig, YAML and XML comments, on its own line for the next line.
- `.symfony-lsp.json` at the workspace root (`"version": 1` required) holds
  `environment`, `kernel`, `projectRoots`, `excludePaths`,
  `translationDiagnostics`, and `phpCommand` plus `containerProjectRoot` when
  PHP runs only in a container (a non-interactive command without TTY, such
  as `["docker", "compose", "exec", "-T", "php", "php"]`). Command-line
  options override it.
- CI: `--generate-baseline` writes `.symfony-lsp-baseline.json` (never
  overwrites; `--refresh-baseline` replaces it), then
  `--baseline=.symfony-lsp-baseline.json`; `--strict-baseline` also fails on
  stale entries. `--fail-on=<codes>` sets exactly which codes block, warnings
  included.

## Where it doesn't help

- Not diagnosed: `#[Target]` names, roles, Doctrine criteria fields, asset
  paths; unknown service IDs only as `@id` in YAML `services:` and
  `#[Autowire(service:)]` (`service.not_found`). Use
  `bin/console lint:container`, `debug:container` and the tests for the rest.
- Not seen: XML route files, `#[Route]` without an explicit name as a
  navigation target, names built from variables, messages dispatched through
  a variable, options of non-Symfony constraints, commands in `vendor/`.
- Twig syntax: `lint:twig`. Parameter, env and secret values: the tool never
  shows them; use `debug:container --parameter=`, `debug:dotenv`.
- An application that doesn't boot (no `vendor/`, broken config) gets only the
  file-based checks: fix the boot first.
- Each run boots the kernel, seconds to minutes on a large app. For one fact
  without the `LSP` tool, the matching `debug:*` command is quicker.

https://github.com/symfony/language-tools/tree/main/docs
