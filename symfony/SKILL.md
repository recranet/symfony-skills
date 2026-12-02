---
name: symfony
description: "Hub for Symfony 8.2 projects - routes every task to its symfony-* skill (Doctrine, Messenger, security, forms, testing, HTTP client, caching and more) and holds the 8.2 facts for controllers, routing, services, configuration, Twig and translation. Use for any task in a Symfony project, and before adding a third-party library that a Symfony component may replace."
---

# Symfony 8.2

These skills describe Symfony 8.2. When the project's `symfony/framework-bundle`
is another version, use the skills from the matching branch of
recranet/symfony-skills instead.

## Skills

Read the skill before writing code for its task. Docs pages are relative to
https://symfony.com/doc/8.2/.

| Task | Skill | Docs |
|------|-------|------|
| Any PHP, Composer or console command when `.ddev/config.yaml` exists | `symfony-ddev` | |
| Entities, repositories, migrations, entity arguments (`#[MapEntity]`), bulk imports | `symfony-doctrine` | `doctrine.html` |
| Console commands | `symfony-console` | `console.html` |
| Full-screen or interactive terminal UIs | `symfony-tui` | `tui/index.html` |
| Login, API tokens, voters, `#[IsGranted]`, `#[IsCsrfTokenValid]` | `symfony-security` | `security.html` |
| Forms and multi-step form flows | `symfony-form` | `forms.html` |
| Validation | `symfony-validator` | `validation.html` |
| JSON/XML/CSV, request DTOs (`#[MapRequestPayload]`, `#[MapQueryString]`), `#[Serialize]` | `symfony-serializer` | `serializer.html` |
| Copying data between DTOs and entities | `symfony-object-mapper` | `object_mapper.html` |
| Large JSON reads and writes, streamed JSON responses | `symfony-json-streamer` | `serializer/streaming_json.html` |
| PHP types for JsonStreamer, Serializer, PropertyInfo | `symfony-type-info` | `components/type_info.html` |
| JSON Schema of a class or tool method | `symfony-json-schema` | `components/json_schema.html` |
| Encrypting application data, KMS keys | `symfony-key-management` | `key_management.html` |
| Tests | `symfony-testing` | `testing.html` |
| Queues, workers, side effects of writes | `symfony-messenger` | `messenger.html` |
| Recurring work | `symfony-scheduler` | `scheduler.html` |
| Email | `symfony-mailer` | `mailer.html` |
| Chat, SMS and push notifications | `symfony-notifier` | `notifier.html` |
| Receiving and sending webhooks, delivery callbacks | `symfony-webhook` | `webhook.html` |
| Outbound HTTP | `symfony-http-client` | `http_client.html` |
| Caching | `symfony-cache` | `cache.html` |
| Work that must not run twice at once, `#[Lock]` | `symfony-lock` | `lock.html` |
| Rate limits, login throttling, `#[RateLimit]` | `symfony-rate-limiter` | `rate_limiter.html` |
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
  `framework.semaphore` has a store (`'%env(SEMAPHORE_DSN)%'`, e.g. Redis). `framework.semaphore: 'lock://'` keeps
  semaphores in the lock store.
- ExpressionLanguage for user-defined rules instead of `eval()`; Mime's
  `MimeTypesInterface::guessMimeType()` instead of `finfo`; Intl's `Countries`,
  `Currencies`, `Languages`, `Timezones` instead of hard-coded lists.
- Give an `ExpressionLanguage` you create a
  `new ConstantFunctionProvider(['App\Enum\*::*'])` (`Symfony\Component\ExpressionLanguage`) listing what
  `constant()`/`enum()` may read; the built-in ones are deprecated.
- AssetMapper: importmap and `asset-map:compile` instead of Webpack Encore or a
  Node build; `import data from './data.json'` gives a Promise of the parsed JSON
  (`frontend/asset_mapper.html`). In debug mode a missing import throws
  (`missing_import_mode: strict`).
- VarExporter: `DeepCloner::deepClone($value)` instead of
  `unserialize(serialize($value))` (`components/var_exporter.html`).
- Browser tests: JavaScript in a real browser with Panther (`testing/end_to_end.html`);
  other sites with BrowserKit's `HttpBrowser` and DomCrawler instead of Goutte.
- Runtime: FrankenPHP worker mode works without `runtime/frankenphp-symfony`; a
  worker restarts after `FRANKENPHP_LOOP_MAX` requests (default 500, 0 never);
  `FRANKENPHP_RESET_KERNEL=1` gives each request a fresh kernel clone.

## Controllers and routing

- `#[Route]` is `Symfony\Component\Routing\Attribute\Route`.
- `config/routes.yaml` imports `controllers: { resource: routing.controllers }`,
  which loads the `#[Route]` attributes of every autoconfigured service, wherever
  its class lives.
- `'_query' => ['sort' => 'date']` among the parameters of `generateUrl()` or
  `path()` always goes to the query string, also when a key matches a route
  parameter.
- Routes without a controller: `template: 'static/privacy.html.twig'`,
  `redirect_to_route: 'app_home'` or `redirect_to: 'https://…'` in YAML/PHP
  route config (FrameworkBundle's `TemplateController`/`RedirectController` are
  deprecated).
- A controller returning `void` answers 204.
- Route loader services carry Routing's `#[AsRouteLoader]`, routing condition
  services Routing's `#[AsRoutingConditionService]` (FrameworkBundle's
  `RouteLoaderInterface` and attribute are deprecated); subclasses don't
  inherit them.
- Error responses holding a problem document (`type`, `title`, `status`) are
  `application/problem+json`, format `problem`, not `json`.
- Read request data from `$request->query`, `->request` (body) or `->attributes`;
  multipart PUT/PATCH/DELETE/QUERY bodies also fill `->request` and `->files`.
  `getInt()`/`getBoolean()` throw on a value that doesn't convert (`?page=abc`):
  400 on `query`, `request` and `cookies`.
- `QUERY` requests are safe and cacheable; HttpCache keys them by URI and body.
- An `int`, `float` or `bool` route argument whose value doesn't convert
  (`/posts/abc` for `int $id`) answers 404 instead of a TypeError.
- `#[MapRequestHeader] string $acceptLanguage` maps the `accept-language` header
  (`name:` for another one); an `array` or `AcceptHeader` argument gets the
  parsed values. A missing required header answers 400.
- Controllers that don't extend `AbstractController` take its helpers from
  `ControllerHelper` (`Symfony\Bundle\FrameworkBundle\Controller`) through constructor
  parameters: `#[AutowireMethodOf(ControllerHelper::class)] private \Closure $render`.
- Signed URLs: `$uriSigner->sign($url, $expiration)` (a `\DateInterval`, a
  `\DateTimeInterface` or an int Unix timestamp, not seconds from now), and
  `#[IsSignatureValid]` (`Symfony\Component\HttpKernel\Attribute`) on an action or controller class (`methods:` to limit it) rejects unsigned or
  tampered requests with 404 and expired ones with 403. `sign()` without an
  expiration is deprecated unless `framework.uri_signer.expiration` sets a
  default; in Twig `url('route', {...})|sign_url`.
- `#[Cache]` (HttpKernel) sets HTTP cache headers; `etag:`, `lastModified:` and
  `if:` take expressions or closures (PHP 8.5)
  `static fn (array $args, Request $request, ?object $controller)`.
- After changing an object read from the session, `$session->set()` it again;
  in-place changes saved without `set()` are deprecated
  (`framework.session.isolate_attributes: true` hands out copies).

## Services and configuration

- Select a named autowiring alias with `#[Target('name')]` (bare `#[Target]`
  uses the parameter name) rather than by the parameter name alone (deprecated).
  `#[AsAlias(FormatterInterface::class, target: 'htmlFormatter')]` on a class
  registers such an alias.
- Inject tagged services with `#[AutowireIterator('app.handler')]` or
  `#[AutowireLocator]`, indexed and ordered by `#[AsTaggedItem]` on the
  services; default index and priority methods are deprecated.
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
- Component bundles (registered when installed) own their root config keys
  (`cache`, `messenger`, `mailer`, ...); `framework.<key>` stays an alias, so
  follow what the project's files use. Spelled differently at the root: `asset`
  (`framework.assets`), `translation` (`framework.translator`) and `workflow`
  (`framework.workflows`). Inspect with `debug:config <key>`;
  `debug:config framework <key>` doesn't resolve.
- `%env()%` in options that shape the container (service ids, `enabled:` flags,
  `router.utf8`, firewall `stateless`) is resolved at compile time: rebuild the
  container when it changes. DSNs and credentials stay runtime values.
- URLs generated outside a request (commands, workers) take their host from
  `framework.router.default_uri` (the `router.request_context.host` and `scheme`
  parameters are deprecated).
- Env var names from the real environment may contain dots
  (`'%env(DATABASE.PRIMARY.URL)%'`); `.env` files can't define them.

## Events

- `#[AsEventListener(before: LocaleListener::class.'::onKernelRequest')]` (or
  `after:`) orders a listener relative to another one, no priority needed.
- The `event_dispatcher` service is compiled: calling `addListener()` or
  `addSubscriber()` on it is deprecated. Declare listeners as services, or wrap
  it, `new ScopedEventDispatcher($dispatcher)` (same namespace as
  `EventDispatcher`), add temporary listeners to it and dispatch through it;
  it runs them with the compiled ones, by priority.
- Autowire `Symfony\Contracts\EventDispatcher\EventDispatcherInterface`; the
  component's interface alias is deprecated.

## Twig and translation

- Twig functions, filters and tests: `#[AsTwigFunction('name')]`,
  `#[AsTwigFilter('name')]` or `#[AsTwigTest('name')]` (Twig's own
  `Twig\Attribute`; the name is required) on public
  methods of any service; no
  `AbstractExtension` needed.
- A `TranslatableMessage` goes through `|trans` or `->trans($translator)`;
  it can't be cast to string.
  `StaticMessage` is a translatable that is never translated.
- `'signup.terms'|trans_html({terms: {tag: 'a', attr: {href: '/terms'}}})`
  renders the `<terms>…</terms>` part of the message as a link and escapes the
  rest.
- `render_hinclude()` is deprecated: use `render_esi()`, `render()` or Turbo
  frames.

## Debugging

- `bin/console --profile -v <command>` profiles a command run (dev environment;
  the link opens it in the web profiler).
- `var/log/dev.log` gets each main request's profiler URL (`See profiler at
  …`, `profiler` channel, debug), toolbar or not.
- Exceptions with a status below 500 are logged at `warning`, so a
  `fingers_crossed` handler with `action_level: error` ignores them; set the
  class's `log_level` under `framework.exceptions` or put `#[WithLogLevel]` on
  the exception to log it higher.
- Editor links come from the `SYMFONY_IDE` env var (`framework.ide` is
  deprecated).
