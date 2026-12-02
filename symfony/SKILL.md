---
name: symfony
description: "Hub for Symfony 7.4 projects - routes every task to its symfony-* skill (Doctrine, Messenger, security, forms, testing, HTTP client, caching and more) and holds the 7.4 facts for controllers, routing, services, configuration, Twig and translation. Use for any task in a Symfony project, and before adding a third-party library that a Symfony component may replace."
---

# Symfony 7.4

These skills describe Symfony 7.4. When the project's `symfony/framework-bundle`
is another version, use the skills from the matching branch of
recranet/symfony-skills instead.

## Skills

Read the skill before writing code for its task. Docs pages are relative to
https://symfony.com/doc/7.4/.

| Task | Skill | Docs |
|------|-------|------|
| Any PHP, Composer or console command when `.ddev/config.yaml` exists | `symfony-ddev` | |
| Entities, repositories, migrations, entity arguments (`#[MapEntity]`), bulk imports | `symfony-doctrine` | `doctrine.html` |
| Console commands | `symfony-console` | `console.html` |
| Login, API tokens, voters, `#[IsGranted]`, `#[IsCsrfTokenValid]` | `symfony-security` | `security.html` |
| Forms and multi-step form flows | `symfony-form` | `forms.html` |
| Validation | `symfony-validator` | `validation.html` |
| JSON/XML/CSV, request DTOs (`#[MapRequestPayload]`, `#[MapQueryString]`) | `symfony-serializer` | `serializer.html` |
| Copying data between DTOs and entities | `symfony-object-mapper` | `object_mapper.html` |
| Large JSON reads and writes, streamed JSON responses | `symfony-json-streamer` | `serializer/streaming_json.html` |
| PHP types for JsonStreamer, Serializer, PropertyInfo | `symfony-type-info` | `components/type_info.html` |
| Tests | `symfony-testing` | `testing.html` |
| Queues, workers, side effects of writes | `symfony-messenger` | `messenger.html` |
| Recurring work | `symfony-scheduler` | `scheduler.html` |
| Email | `symfony-mailer` | `mailer.html` |
| Chat, SMS and push notifications | `symfony-notifier` | `notifier.html` |
| Receiving and sending webhooks, delivery callbacks | `symfony-webhook` | `webhook.html` |
| Outbound HTTP | `symfony-http-client` | `http_client.html` |
| Caching | `symfony-cache` | `cache.html` |
| Work that must not run twice at once | `symfony-lock` | `lock.html` |
| Rate limits, login throttling | `symfony-rate-limiter` | `rate_limiter.html` |
| Status fields with allowed transitions | `symfony-workflow` | `workflow.html` |
| Running other programs | `symfony-process` | `components/process.html` |
| Finding files | `symfony-finder` | `components/finder.html` |
| Files and paths | `symfony-filesystem` | `components/filesystem.html` |
| Strings, slugs, inflection, emoji | `symfony-string` | `string.html` |
| UUIDs and ULIDs | `symfony-uid` | `components/uid.html` |
| Current time, mocking time | `symfony-clock` | `components/clock.html` |
| User-submitted HTML | `symfony-html-sanitizer` | `html_sanitizer.html` |
| How a route, service, template or config key resolves; checking a change | `symfony-lsp` | |

## Components without a skill

Before adding a third-party library, check the skills above and these. Use a
third-party library only when none fits, and say so.

- JsonPath: `(new JsonCrawler($json))->find('$.store.book[*].author')` instead
  of walking decoded arrays or a JSONPath package (`components/json_path.html`).
- Semaphore: `$semaphoreFactory->createSemaphore('pdf-render', 3)` lets at
  most 3 processes in at once, instead of counting in Redis
  (`components/semaphore.html`). `SemaphoreFactory` exists only once
  `framework.semaphore` has a store (`'%env(SEMAPHORE_DSN)%'`, e.g. Redis).
- ExpressionLanguage for user-defined rules instead of `eval()`; Mime's
  `MimeTypesInterface::guessMimeType()` instead of `finfo`; Intl's `Countries`,
  `Currencies`, `Languages`, `Timezones` instead of hard-coded lists.
- AssetMapper: importmap and `asset-map:compile` instead of Webpack Encore or a
  Node build; `import data from './data.json'` gives a Promise of the parsed JSON
  (`frontend/asset_mapper.html`).
- Browser tests: JavaScript in a real browser with Panther (`testing/end_to_end.html`);
  other sites with BrowserKit's `HttpBrowser` and DomCrawler instead of Goutte.
- Runtime: FrankenPHP worker mode works without `runtime/frankenphp-symfony`; a
  worker restarts after `FRANKENPHP_LOOP_MAX` requests (default 500, 0 never).

## Controllers and routing

- `#[Route]` is `Symfony\Component\Routing\Attribute\Route`; the
  `Annotation\Route` alias is deprecated.
- `config/routes.yaml` imports `controllers: { resource: routing.controllers }`,
  which loads the `#[Route]` attributes of every autoconfigured service, wherever
  its class lives.
- `'_query' => ['sort' => 'date']` among the parameters of `generateUrl()` or
  `path()` always goes to the query string, also when a key matches a route
  parameter.
- Read request data from `$request->query`, `->request` (body) or `->attributes`
  (not `$request->get()`, deprecated); on PHP 8.4, multipart PUT/PATCH/DELETE/QUERY
  bodies also fill `->request` and `->files`. `getInt()`/`getBoolean()` throw on
  a value that doesn't convert (`?page=abc`): 400 on `query`, `request` and
  `cookies`.
- `QUERY` requests are safe and cacheable; HttpCache keys them by URI and body.
- Controllers that don't extend `AbstractController` take its helpers from
  `ControllerHelper` (`Symfony\Bundle\FrameworkBundle\Controller`) through constructor
  parameters: `#[AutowireMethodOf(ControllerHelper::class)] private \Closure $render`.
- Signed URLs: `$uriSigner->sign($url, $expiration)` (a `\DateInterval`, a
  `\DateTimeInterface` or an int Unix timestamp, not seconds from now), and
  `#[IsSignatureValid]` (`Symfony\Component\HttpKernel\Attribute`) on an action or controller class (`methods:` to limit it) rejects unsigned or
  tampered requests with 404 and expired ones with 403.
- `#[Cache]` (HttpKernel) sets HTTP cache headers; `etag:` and `lastModified:`
  are expressions over the controller arguments.

## Services and configuration

- Select a named autowiring alias with `#[Target('name')]` (bare `#[Target]`
  uses the parameter name) rather than by the parameter name alone.
- Inject tagged services with `#[AutowireIterator('app.handler')]` or
  `#[AutowireLocator]`, indexed and ordered by `#[AsTaggedItem]` on the
  services; `#[TaggedIterator]`, `#[TaggedLocator]` and YAML `!tagged` (use
  `!tagged_iterator`) are deprecated.
- PHP config files return arrays, `return App::config(['framework' => [...]]);`
  (`Routes::config([...])` in `config/routes.php`), typed by the generated
  `config/reference.php`, which declares `App` in
  `Symfony\Component\DependencyInjection\Loader\Configurator` and `Routes` in
  `Symfony\Component\Routing\Loader\Configurator`: config files declare that
  namespace instead of importing.
- The `App\` resource needs no `exclude:` for Doctrine entities, enums,
  `#[AsMessage]` messages, attribute classes, constraints or test cases:
  autoconfiguration keeps them out of the container.
- Put per-environment config in a `when@<env>` block in the package's file,
  not in `config/packages/<env>/`.
- XML config, including imports of the Symfony bundles'
  `Resources/config/routing/*.xml` (import the `.php` files), and the fluent
  config builders (`static function (FrameworkConfig $framework)`) are
  deprecated.
- URLs generated outside a request (commands, workers) take their host from
  `framework.router.default_uri`.

## Twig and translation

- Twig functions, filters and tests: `#[AsTwigFunction('name')]`,
  `#[AsTwigFilter('name')]` or `#[AsTwigTest('name')]` (Twig's own
  `Twig\Attribute`; the name is required) on public
  methods of any service; no
  `AbstractExtension` needed.
- A `TranslatableMessage` goes through `|trans` or `->trans($translator)`;
  casting it to string is deprecated and returns the untranslated key.
  `StaticMessage` is a translatable that is never translated.

## Debugging

- `bin/console --profile -v <command>` profiles a command run (dev environment;
  the link opens it in the web profiler).
