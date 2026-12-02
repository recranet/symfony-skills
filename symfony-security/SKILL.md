---
name: symfony-security
description: "Symfony security - firewalls, authenticators, access tokens, voters and vote reasons, access_control, #[IsGranted], #[IsCsrfTokenValid], password hashers, user checkers. Use for any authentication or authorization task in a Symfony project - login, API tokens, roles, permissions, CSRF, securing endpoints - even if the user proposes hand-written session or token checks in controllers."
---

# symfony/security-bundle

## Voters

```php
final class PostVoter extends Voter
{
    protected function supports(string $attribute, mixed $subject): bool
    {
        return 'POST_EDIT' === $attribute && $subject instanceof Post;
    }

    protected function voteOnAttribute(string $attribute, mixed $subject, TokenInterface $token, ?Vote $vote = null): bool
    {
        if ($token->getUser() === $subject->getAuthor()) {
            return true;
        }
        $vote?->addReason('Only the author can edit this post.');

        return false;
    }
}
```

- Declare `?Vote $vote = null` on `voteOnAttribute()` (and on
  `VoterInterface::vote()`). Reasons end up in logs, on the exception page and
  in `AccessDecision::getMessage()`; `$vote->extraData[...]` carries any data.
- `Security::getAccessDecision($attribute, $subject)` and
  `getAccessDecisionForUser($user, ...)` return an `AccessDecision`
  (`->isGranted`, `->getMessage()`); Twig: `access_decision()`,
  `access_decision_for_user()`. Check reasons are safe before showing them.
- Without a logged-in user (Messenger handlers, commands) use
  `Security::isGrantedForUser($user, $attribute, $subject)` (Twig
  `is_granted_for_user()`): it never reads the token storage.

## Controllers

```php
#[IsGranted('ROLE_ADMIN', methods: ['POST', 'DELETE'])]
#[IsGranted('POST_EDIT', subject: 'post')]
public function edit(Post $post): Response
```

- Repeatable; on the class it applies to every action. `methods:` limits the
  check to those HTTP methods (`GET` includes `HEAD`).
- `#[IsGranted]` is not final: extend it to preset a check
  (`class IsAdmin extends IsGranted`, calling `parent::__construct('ROLE_ADMIN')`).
- Closures (PHP 8.5): `#[IsGranted(static fn (IsGrantedContext $context, mixed
  $subject): bool => $context->user === $subject->getAuthor(), subject: 'post')]`.
  `IsGrantedContext` has `token`, `user`, `isGranted()`, `isAuthenticated*()`,
  `isImpersonator()`. A closure subject receives
  `(array $args, Request $request)`.
- `#[CurrentUser] Admin|Customer $user` accepts a union of user classes.
- `#[IsCsrfTokenValid('delete-item', tokenKey: 'token', methods: ['DELETE'])]`;
  a per-item id is an `Expression` (`request`, `args`):
  `new Expression('"delete-item-" ~ args["post"].getId()')`. `tokenSource:` combines
  `IsCsrfTokenValid::SOURCE_PAYLOAD` (default), `SOURCE_QUERY`, `SOURCE_HEADER`.
- A failed `#[IsCsrfTokenValid]` throws the `Security\Core`
  `InvalidCsrfTokenException`, an `AuthenticationException`: the firewall
  answers with its entry point (login redirect or 401), not a 403.

## access_control

- One rule with `roles: [ROLE_A, ROLE_B]` (and `allow_if` next to `roles`)
  grants when any of them grants (default `affirmative` strategy). For "all of",
  write `allow_if: "is_granted('ROLE_A') and is_granted('ROLE_B')"`.

## Authentication

- API tokens: use the `access_token` authenticator with a `token_handler`
  service implementing `AccessTokenHandlerInterface::getUserBadgeFrom(string
  $accessToken): UserBadge` (reads `Authorization: Bearer` by default) on a
  `stateless: true` firewall, instead of a custom authenticator. Built-in
  handlers: `oidc` (`algorithms: [...]`, `keyset`, or `discovery`;
  `algorithm`/`key` are deprecated), `oidc_user_info`, `cas`, `oauth2`
  (introspection).
- `security:oidc:generate-token <user>` signs a test JWT for an `oidc` handler
  whose `keyset` holds the private key (not `discovery`); options `--firewall`
  and `--algorithm` (when several), `--issuer`, `--ttl=<seconds>`,
  `--not-before=<strtotime>`.
- `new UserBadge($id, identifierNormalizer: static fn (string $id): string =>
  mb_strtolower($id))` normalizes the identifier lazily, before the user loader
  and login throttling use it. An empty identifier is deprecated: throw
  `CustomUserMessageAuthenticationException` for a blank field instead.
- `expose_security_errors`: `none` (default, hides unknown users and account
  status), `account_status` (shows `AccountStatusException` messages), `all`.
  `hide_user_not_found` is deprecated (`true` = `none`, `false` = `all`).
- User checkers: `checkPostAuth(UserInterface $user, ?TokenInterface $token = null)`.
- `eraseCredentials()` is deprecated: keep it as an empty
  `#[\Deprecated] public function eraseCredentials(): void {}` (the interface
  still declares it) and drop secrets in `__serialize()` instead.
- Keep the password hash out of the session while password changes still log
  out other sessions:

```php
public function __serialize(): array
{
    $data = (array) $this;
    $data["\0".self::class."\0password"] = hash('crc32c', $this->password);

    return $data;
}
```

- A hasher keyed by a name instead of a class
  (`password_hashers: { recovery_code: auto }`) is injected with
  `#[Target('recovery_code')] PasswordHasherInterface $hasher`.
- `login_throttling` on the firewall needs symfony/rate-limiter; see
  symfony-rate-limiter.
- Custom firewall listeners extend `AbstractListener` or implement
  `FirewallListenerInterface`; callable listeners are deprecated.
- CSRF token ids in `framework.csrf_protection.stateless_token_ids` (the recipe
  sets `submit`, `authenticate`, `logout`) are checked against the
  `Origin`/`Referer`/`Sec-Fetch-Site` headers, without the session; behind a
  reverse proxy configure trusted proxies. Other ids use the session.

https://symfony.com/doc/7.4/security.html
