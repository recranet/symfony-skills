---
name: symfony-rate-limiter
description: Rate limiting with symfony/rate-limiter - fixed window, sliding window, token bucket and compound limiters, per-key limiters, reservations, RateLimiterBuilder, the #[RateLimit] controller attribute, login throttling. Use whenever a Symfony task involves throttling, quotas, login attempt limits or API rate limits, even if the user proposes counting requests in Redis.
---

# symfony/rate-limiter

- Limiters live under `framework.rate_limiter.<name>` with `policy`
  (`fixed_window`, `sliding_window`, `token_bucket`, `compound`, `no_limit`),
  `limit` and `interval`. `token_bucket` takes `limit` (bucket size, the largest
  burst) and `rate: { interval: '1 second', amount: 1 }`; `compound` takes
  `limiters: [other, names]`.
- `$limiter->create($key)->consume()` returns a `RateLimit`: `isAccepted()`,
  `getRetryAfter()`, `getRemainingTokens()`.
- Type `RateLimiterFactoryInterface` with `#[Target('<limiter name>')]`;
  matching by parameter name alone (`$anonymousApiLimiter`) is deprecated.
- The service id is `limiter.<name>`.
- `framework.rate_limiter` and the `rate_limiter` root key are
  interchangeable (RateLimiterBundle, shipped by symfony/rate-limiter); follow
  the project's files. The root key holds the limiters directly:
  `rate_limiter: {api: {...}}`.
- Compound: `consume()` stops at the first sub-limiter that rejects, so list
  them from most specific to most global. A map gives some a fixed key shared
  by all clients: `limiters: { two_per_minute: ~, global_quota: { key: 'global' } }`.
- `create($key)` gives each key its own state; `create()` without a key makes
  everyone share one.
- `fixed_window` starts a key's window at its first hit, not at clock
  boundaries. `anchor_at: '2026-01-05 00:00:00 Europe/Amsterdam'` aligns its
  windows to that calendar point instead (only with an `interval` of at least
  one month; UTC without a timezone).
- `token_bucket` is a steady refill plus a burst, not "N per interval".
- State is stored in `cache.rate_limiter`, a child of `cache.app`: with the
  default filesystem adapter each server counts on its own. Use a shared
  `cache.app`, or set `cache_pool` or `storage_service` per limiter.
  `lock_factory` defaults to `auto` (`lock.factory` when symfony/lock is
  installed; `null` disables locking).
- `consume()` never waits. `reserve(1, maxTime: 5.0)` takes the tokens at once
  and returns a `Reservation` to `wait()` on; it throws
  `MaxWaitDurationExceededException` when the wait would exceed `maxTime`.
  Compound limiters throw `ReserveNotSupportedException` on `reserve()`.
- `consume()->ensureAccepted()` throws `RateLimitExceededException`.
- Limits known only at runtime: inject `RateLimiterBuilder`
  (`slidingWindow($id, $limit, $interval)`, `fixedWindow($id, $limit, $interval,
  $anchorAt = null)`, `tokenBucket($id, $limit, $interval, $amount = 1)`,
  `compound(...$factories)`, `noop()`; `$interval` is a `\DateInterval` or a
  string like `'1 hour'`). Equal `$id`s share
  state, also with a configured limiter of that name.
- With `framework.test`, `cache.rate_limiter` is cleared when each test ends;
  limiters with their own `cache_pool`/`storage_service` are not.
- Outbound: a scoped HTTP client's (see symfony-http-client), a Messenger
  transport's and a mailer transport's (see symfony-mailer) `rate_limiter:
  <name>` (on the transport, next to `dsn`, not in its `options`).

## Controllers

- `#[RateLimit('password_reset', methods: ['POST'], key: new Expression('request.request.get("email")'))]`
  (`Symfony\Component\HttpKernel\Attribute\RateLimit`,
  `Symfony\Component\ExpressionLanguage\Expression`) on an action limits it.
- A rejected request gets a `TooManyRequestsHttpException` (429 with
  `Retry-After`). Repeatable, and every attribute must pass; on the class it
  applies to all actions. `methods: ['GET']` also covers `HEAD`.
- Without `key`, the key is the client IP (an IPv6 client's /64 network) plus
  the path. Otherwise `key` is a literal string, an `Expression` (`request`,
  `args`, `this`) or a static closure receiving `(array $args, Request
  $request, ?object $controller)` (closures in attributes need PHP 8.5). That
  key is used as is (no path added) and must evaluate to a string, else a
  `TypeError`: guard a missing form field.
- In a string key, `{name}` is replaced by that request attribute, e.g. a route
  parameter: `key: 'user-{id}'`. Expressions can call the security functions:
  `key: new Expression('current_user().getUserIdentifier()')`.
- `if:` (bool, `Expression` or closure) skips the limit without consuming when
  false, e.g. `if: new Expression('!is_authenticated()')` for an anonymous
  quota.
- `tokens: 5` consumes 5 per request. An unknown limiter name throws on the
  request, not at compile time.
- Checked before argument resolvers and `#[IsGranted]` run, so a denied request
  still counts; limits whose `key` or `if` is a closure or reads `args` are
  checked after argument resolution, in attribute order.
- `exposeHeaders: true` adds `X-RateLimit-Limit/-Remaining/-Reset` (response
  becomes private); with several limits the exposed one closest to rejecting
  wins, and a rejecting unexposed limit suppresses them.
- A `Symfony\Component\RateLimiter\RateLimit $rateLimit` argument receives the
  consumed limit with the fewest requests left (its default, or null, when no
  attribute applied). A nullable `?RateLimitExceededException $exceeded = null`
  argument receives the rejection instead of the 429, and the controller runs.
- Rejections dispatch `RateLimitExceededEvent` (`Symfony\Component\RateLimiter\Event`;
  `getLimiterName()`, `getKey()`,
  `getRateLimit()`), observation only; a manual `consume()` does not.
- `RateLimit` is not final: extend it to preset arguments shared by several
  controllers.

## Login throttling

- `security.firewalls.<name>.login_throttling` with `max_attempts` (default 5)
  and `interval` (default `'1 minute'`).
- Needs symfony/rate-limiter. The default limiter combines two fixed windows:
  `max_attempts` per username and IP, and `5 * max_attempts` per IP.
- `cache_pool` (default `cache.rate_limiter`), `storage_service` and
  `lock_factory` tune its storage; `limiter` takes a custom
  `Symfony\Component\HttpFoundation\RateLimiter\RequestRateLimiterInterface` service
  instead (`consume(Request $request): RateLimit`, `reset(Request $request): void`;
  extend `AbstractRequestRateLimiter` there and implement
  `protected function getLimiters(Request $request): array` of `LimiterInterface`).
- A rejected login also dispatches `RateLimitExceededEvent` (null key).

Namespaces: `RateLimiterBuilder` (`Symfony\Component\RateLimiter`).

https://symfony.com/doc/8.2/rate_limiter.html
