---
name: symfony-rate-limiter
description: Rate limiting with symfony/rate-limiter - fixed window, sliding window, token bucket and compound limiters, per-key limiters, reservations, the #[RateLimit] controller attribute, login throttling. Use whenever a Symfony task involves throttling, quotas, login attempt limits or API rate limits, even if the user proposes counting requests in Redis.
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
- Outbound: a scoped HTTP client's (see symfony-http-client) and a Messenger
  transport's `rate_limiter: <name>` (on the transport, next to `dsn`, not in
  its `options`).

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
- `tokens: 5` consumes 5 per request. An unknown limiter name throws on the
  request, not at compile time.
- Checked after the controller arguments are resolved.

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

https://symfony.com/doc/8.1/rate_limiter.html
