---
name: symfony-testing
description: Testing Symfony apps - KernelTestCase, WebTestCase and the test client, loginUser(), replacing services in the test container, test database isolation, in-memory Messenger transports. Use whenever writing or fixing unit, integration, functional or end-to-end tests in a Symfony project.
---

# Testing

Test tools of other components live in their skills: time (`mockTime()`,
`ClockMock`) in symfony-clock, commands (`runCommand()`) in symfony-console,
`MockHttpClient`, `mock_response_factory` and `#[UseRecord]` HAR replay in
symfony-http-client, email and notification assertions in symfony-mailer and
symfony-notifier, the test database schema in symfony-doctrine.

## Test client

- `static::createClient()` boots the kernel: call it before
  `static::getContainer()`. Calling it after `bootKernel()` throws.
- The client reboots the kernel before every request but the first, also for
  `followRedirect()`, `submitForm()` and `clickLink()`. Services replaced with
  `static::getContainer()->set()` then silently revert to the originals. Set
  them in the `configure_container` closure instead, which the client applies
  after every boot (it takes the DI `ContainerInterface`; not with
  `insulate()`):

  ```php
  $gateway = new FakePaymentGateway();
  $client = static::createClient(['configure_container' =>
      static fn (ContainerInterface $c) => $c->set(PaymentGateway::class, $gateway)]);
  ```
- A non-shared service is replaced with a closure acting as its factory, not
  an instance: `set(Mailer::class, fn (): Mailer => $this->createMock(Mailer::class))`.
- `$client->getSession()` seeds the session before a request: `set()`, then
  `save()`.
- `assertSessionHasFlashMessage('success', 'Saved.')` reads the flashes of the
  last request without consuming them: assert before `followRedirect()`.
- `loginUser($user, 'firewall')` stores the token in the session. On a
  stateless firewall it authenticates only the first request (the token sits
  in the token storage until the kernel resets): send the fixture user's test
  credentials (e.g. an `HTTP_AUTHORIZATION` server parameter) with each request
  instead. Stateless `access_token` firewalls are the exception: the client
  sends the token `loginUser()` created with
  each request (any token handler; the user must exist in the firewall's user
  provider, if the firewall has one; token attributes such as
  `AccessTokenAuthenticator::SCOPE_ATTRIBUTE` go in the third argument).
- The client sends a cookie without `Domain` only to the host that set it:
  switching from `example.com` to `admin.example.com` drops the session cookie
  unless `framework.session.cookie_domain` is set.
- Failed response assertions omit the response body; pass `verbose: true` to
  see it.
- `$client->sendWebhook($type, $event, $payload)` posts a webhook signed with
  the secret its `webhook.routing` entry has in the test environment (generic
  request parser only); the test never reads or passes it. To test a rejection,
  pass any wrong value as the fourth argument (`'wrong'`).
  `assertWebhookSent($url, $event, $payload)`
  and `assertWebhookCount()` check those sent through `webhook.transport`.
- With `framework.test`, password hashers default to the lowest bcrypt/argon2
  costs and `NotCompromisedPassword` accepts every password (unless
  `validation.not_compromised_password.enabled: true`).

## State between tests

- Isolate the database with `dama/doctrine-test-bundle` (each test rolls back,
  across kernel reboots); register
  `DAMA\DoctrineTestBundle\PHPUnit\PHPUnitExtension` under `<extensions>` in
  the PHPUnit config. A transaction opened by hand in `setUp()` doesn't
  span the requests: each reboot gets a new connection.
- With `framework.test`, the kernel shutdown at the end of each test clears
  the services tagged `kernel.test_state`: Symfony's own state pools built on
  `cache.app` (rate limiter, scheduler, HTTP client, security, ...) and the
  HTTP cache store. `cache.app` and your own pools are filesystem pools whose
  contents outlive the test and the run; tag a service of your own
  `#[AutoconfigureTag('kernel.test_state', ['method' => 'clear'])]` to clear
  it too (`keep: true` instead keeps a copy from before each reset until
  the test ends).

## Messenger

House rule, as in symfony-messenger: make async transports `in-memory://`
under `when@test` and assert dispatches with `messenger.transport.async` →
`getSent()`. Sync-routed handlers run inline: assert the resulting state, not
the message. Test an async handler's side effects by invoking it directly with
a constructed message.

The kernel resets in-memory transports before each client request, so
`getSent()` sees only the last request. `assertQueuedMessageCount(1, 'async',
OrderPlaced::class)` and `getQueuedMessages('async')` (`KernelTestCase`) see
the messages queued by all requests of the test.

## PHPUnit

`#[Group('time-sensitive')]`/`#[TimeSensitive]` and
`#[Group('dns-sensitive')]`/`#[DnsSensitive]` (`ClockMock`, `DnsMock`; the attributes
are in `Symfony\Bridge\PhpUnit\Attribute`) work on PHPUnit 10+ only with the bridge's extension registered in
`phpunit.dist.xml`: `<extensions><bootstrap class="Symfony\Bridge\PhpUnit\SymfonyExtension"/></extensions>`.

`KernelTestCase` reads `KERNEL_CLASS`, `APP_ENV` and `APP_DEBUG` from `$_SERVER`
before `$_ENV`: set them with `<server>` tags in the PHPUnit config, not
`<env>`, or values exported by the shell win.

https://symfony.com/doc/8.2/testing.html
