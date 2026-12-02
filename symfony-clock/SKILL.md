---
name: symfony-clock
description: Testable time with symfony/clock - ClockInterface, ClockAwareTrait, the now() helper, DatePoint and its Doctrine column types, MockClock and ClockSensitiveTrait in tests. Use whenever Symfony code needs the current time (instead of new DateTimeImmutable(), time() or date()) or a test needs to freeze or move time.
---

# symfony/clock

- Services inject `Symfony\Component\Clock\ClockInterface` (a PSR-20 clock)
  and call `$this->clock->now()`, or `use ClockAwareTrait;` and call
  `$this->now()`. Entities and other non-services call the `now()` function
  (`use function Symfony\Component\Clock\now;`). Never `new \DateTimeImmutable()`,
  `time()` or `date()` for the current time, and never inject a fixed date.
- The `clock` service is a `Clock` that delegates to the global clock
  (`Clock::get()`, a `NativeClock` unless replaced). `now()`,
  `new DatePoint()` and the `uri_signer` service (signed-URL expiration) read
  the same global clock, so mocking it covers all of them; a hand-built
  `new NativeClock()` is not covered.
- All of these return `DatePoint`: a final `\DateTimeImmutable` subclass (keep
  `\DateTimeImmutable` type hints) that throws `\DateMalformedStringException`
  instead of returning `false`. Its `modify()`, `add()`, `setDate()` and other
  modifiers are `#[\NoDiscard]`: an unused result warns on PHP 8.5.
- Relative strings follow the clock only through `DatePoint`: `now('+30 days')`
  and `new DatePoint('tomorrow')` do, `new \DateTimeImmutable('+30 days')` uses
  the real time. Comparison constraints (`#[Assert\GreaterThan('today')]`,
  `Range`, ...) resolve relative strings against the `clock` service (so
  `mockTime()` covers them).
- Durations: `MonotonicClock` (hrtime based), not differences of `now()`.

## Doctrine

`date_point` (datetime), `day_point` (date) and `time_point` (time) store a
`DatePoint` property. A bare `#[ORM\Column]` on a `DatePoint` property maps to
`date_point`; the other two need the explicit type.

```php
#[ORM\Column]
private DatePoint $createdAt;

#[ORM\Column(type: 'day_point')]
private DatePoint $birthday;
```

## Tests

```php
use Symfony\Component\Clock\Test\ClockSensitiveTrait;

final class SubscriptionTest extends KernelTestCase
{
    use ClockSensitiveTrait;

    public function testExpiry(): void
    {
        $clock = self::mockTime('2026-01-01 00:00:00');
        // ...
        $clock->sleep(86_400 * 31);
        $this->assertTrue($subscription->isExpired());
    }
}
```

- `mockTime()` replaces the global clock with a `MockClock` (also in a plain
  `TestCase`) and the trait restores it after each test. Without an argument
  it freezes the current time. Messenger's `DelayStamp::delayFor()`/
  `delayUntil()` and `RedeliveryStamp` follow it too.
- `MockClock::sleep()` only moves the clock; `MockClock::modify('+1 month')`
  also works.
- `new MockClock(...)` and a bare `mockTime()` are in UTC unless given a
  timezone; `mockTime('2026-01-01')` uses the default timezone.
- Code that calls `time()`, `date()` or `strtotime()` itself needs the PHPUnit
  bridge's `ClockMock` (`#[Group('time-sensitive')]`), which follows the
  `MockClock` set by `mockTime()`.

https://symfony.com/doc/8.2/components/clock.html
