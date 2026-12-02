---
name: symfony-testing
description: Testing Symfony apps - KernelTestCase, WebTestCase and the test client, loginUser(), replacing services in the test container, test database isolation, in-memory Messenger transports. Use whenever writing or fixing unit, integration, functional or end-to-end tests in a Symfony project.
---

# Testing

Test tools of other components live in their skills: time (`mockTime()`,
`ClockMock`) in symfony-clock, commands (`runCommand()`) in symfony-console,
`MockHttpClient` and `mock_response_factory` in symfony-http-client, email and
notification assertions in symfony-mailer and symfony-notifier, the test
database schema in symfony-doctrine.

## Test client

- `static::createClient()` boots the kernel: call it before
  `static::getContainer()`. Calling it after `bootKernel()` throws.
- The client reboots the kernel before every request but the first, also for
  `followRedirect()`, `submitForm()` and `clickLink()`. Services replaced with
  `static::getContainer()->set()` then silently revert to the originals. Call
  `$client->disableReboot()` to keep them (services tagged `kernel.reset` are
  still reset: the security token, Doctrine's identity map).
- A non-shared service is replaced with a closure acting as its factory, not
  an instance: `set(Mailer::class, fn (): Mailer => $this->createMock(Mailer::class))`.
- `$client->getSession()` seeds the session before a request: `set()`, then
  `save()`.
- `assertSessionHasFlashMessage('success', 'Saved.')` reads the flashes of the
  last request without consuming them: assert before `followRedirect()`.
- `loginUser($user, 'firewall')` stores the token in the session. On a
  stateless firewall it authenticates only the first request (the token sits
  in the token storage until the kernel resets): send the credentials (e.g.
  an `HTTP_AUTHORIZATION` server parameter) with each request instead.
- Keep the recipe's `when@test` block under `security.password_hashers`
  (`cost: 4`, `time_cost: 3`, `memory_cost: 10`), or every hash slows the
  suite down.
- `$client->useHtml5Parser()` and `new Crawler(useHtml5Parser: false)` are
  deprecated (PHP 8.4+): keep the default HTML5 parsing.

## State between tests

- Isolate the database with `dama/doctrine-test-bundle` (each test rolls back,
  across kernel reboots); register
  `DAMA\DoctrineTestBundle\PHPUnit\PHPUnitExtension` under `<extensions>` in
  the PHPUnit config. A transaction opened by hand in `setUp()` doesn't
  span the requests: each reboot gets a new connection.
- `cache.app` and the pools built on it (`cache.rate_limiter`,
  `cache.scheduler`) are filesystem pools: their contents outlive the test and
  the run. Rate limits hit in one test fail the next one; clear the pool in
  `setUp()` or make it an array adapter under `when@test`.

## Messenger

House rule, as in symfony-messenger: make async transports `in-memory://`
under `when@test` and assert dispatches with `messenger.transport.async` →
`getSent()`. Sync-routed handlers run inline: assert the resulting state, not
the message. Test an async handler's side effects by invoking it directly with
a constructed message.

The kernel resets in-memory transports before each client request: assert
right after the request that dispatched.

## PHPUnit

`#[Group('time-sensitive')]`/`#[TimeSensitive]` and
`#[Group('dns-sensitive')]`/`#[DnsSensitive]` (`ClockMock`, `DnsMock`) work on PHPUnit 10+ only with the bridge's extension registered:

```xml
<extensions>
    <bootstrap class="Symfony\Bridge\PhpUnit\SymfonyExtension"/>
</extensions>
```

https://symfony.com/doc/8.1/testing.html
