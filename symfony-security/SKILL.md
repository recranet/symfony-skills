---
name: symfony-security
description: "Symfony security - firewalls, authenticators, access tokens, OpenID Connect login (oidc_login), voters and vote reasons, access_control, #[IsGranted], #[IsCsrfTokenValid], recent authentication (sudo mode), password hashers, user checkers. Use for any authentication or authorization task in a Symfony project - login, API tokens, roles, permissions, CSRF, securing endpoints - even if the user proposes hand-written session or token checks in controllers or an OAuth client bundle for \"Log in with ...\" an OpenID Connect provider."
---

# symfony/security-bundle

## Voters

- `voteOnAttribute()` and `VoterInterface::vote()` take `?Vote $vote = null` as the last parameter
  (`Symfony\Component\Security\Core\Authorization\Voter\Vote`); an override
  without it is a fatal error. Explain a denial with
  `$vote?->addReason('Only the author can edit this post.')`. Reasons end up in
  logs, on the exception page and in `AccessDecision::getMessage()`;
  `$vote->extraData[...]` carries any data.
- `Security::getAccessDecision($attribute, $subject)` and
  `getAccessDecisionForUser($user, ...)` return an `AccessDecision`
  (`->isGranted`, `->getMessage()`); Twig: `access_decision()`,
  `access_decision_for_user()`. Check reasons are safe before showing them.
- Without a logged-in user (Messenger handlers, commands) use
  `Security::isGrantedForUser($user, $attribute, $subject)` (Twig
  `is_granted_for_user()`): it never reads the token storage. A `null` user
  checks what anonymous visitors may do.

## Controllers

- `#[IsGranted('POST_EDIT', subject: 'post')]`
  (`Symfony\Component\Security\Http\Attribute\IsGranted`) passes the `$post` argument as
  subject. Repeatable; on the class it applies to every action. `methods:` limits the
  check to those HTTP methods (`GET` includes `HEAD`).
- `#[IsGranted]` is not final: extend it to preset a check
  (`class IsAdmin extends IsGranted`, calling `parent::__construct('ROLE_ADMIN')`);
  the subclass repeats `#[\Attribute(\Attribute::TARGET_CLASS | \Attribute::TARGET_METHOD | \Attribute::IS_REPEATABLE)]`,
  which PHP does not inherit.
- Closures (PHP 8.5): `#[IsGranted(static fn (IsGrantedContext $context, mixed
  $subject): bool => $context->user === $subject->getAuthor(), subject: 'post')]`.
  `IsGrantedContext` has `token`, `user`, `isGranted()`, `isAuthenticated*()`,
  `isImpersonator()`. A closure subject receives
  `(array $args, Request $request, ?object $controller)`.
- `#[RateLimit]`/`#[Lock]` run before `#[IsGranted]` whatever their position
  (denied requests still consume tokens / take the lock), unless their key or
  `if` reads `args` or is a closure (see symfony-rate-limiter, symfony-lock).
- A subject that reads a `#[MapRequestPayload]`/`#[MapQueryString]`/
  `#[MapUploadedFile]` argument maps and validates it before the vote; the
  voter gets the DTO.
- `#[CurrentUser] Admin|Customer $user` accepts a union of user classes.
- `#[IsCsrfTokenValid('delete-item', tokenKey: 'token', methods: ['DELETE'])]`;
  a per-item id is an `Expression` (`request`, `args`, `this`) or a closure
  `static fn (array $args, Request $request, ?object $controller): string`:
  `new Expression('"delete-item-" ~ args["post"].getId()')`. `tokenSource:` combines
  `IsCsrfTokenValid::SOURCE_PAYLOAD` (default), `SOURCE_QUERY`, `SOURCE_HEADER`.
- A failed `#[IsCsrfTokenValid]` throws
  `Symfony\Component\Security\Http\Exception\InvalidCsrfTokenException` (403); a nullable argument of that type receives
  it instead and the controller runs.

## access_control

- A rule with several `roles`, or with both `roles` and `allow_if`, is
  deprecated: write one role or an `allow_if` expression
  (`"is_granted('ROLE_A') or is_granted('ROLE_B')"`), or use the role hierarchy.
- `role_hierarchy` keys take `*` placeholders between underscores or at the end
  (`ROLE_BLOG_*: [ROLE_BLOG_READER]`); inspect with `debug:roles [ROLE_X]`
  (`--format=mermaid` replaces the deprecated `debug:security:role-hierarchy`).
- With debug off, an invalid `allow_if` expression fails `cache:warmup`;
  `lint:expressions` checks those and the `#[IsGranted]` ones.

## Authentication

- API tokens: use the `access_token` authenticator with a `token_handler`
  service implementing `Symfony\Component\Security\Http\AccessToken\AccessTokenHandlerInterface::getUserBadgeFrom(string
  $accessToken): UserBadge` (reads `Authorization: Bearer` by default) on a
  `stateless: true` firewall, instead of a custom authenticator. Built-in
  handlers, under `firewalls.<name>.access_token.token_handler`: `oidc` (`audience`, `issuers: [...]`, `claim`, `algorithms: [...]`, and
  `keyset` (a JSON-encoded JWK Set) or `discovery: { base_uri: [...], cache: { id: <pool> } }`; set
  `enforce_at_jwt_type: true`, leaving it unset is deprecated),
  `oidc_user_info`, `cas`, `oauth2` (introspection).
- `security:oidc:generate-token <user>` signs a test JWT for an `oidc` handler
  whose `keyset` holds the private key (not `discovery`); options `--firewall`
  and `--algorithm` (when several), `--issuer`, `--ttl=<seconds>`,
  `--not-before=<strtotime>`.
- `new UserBadge($id, identifierNormalizer: static fn (string $id): string =>
  mb_strtolower($id))` normalizes the identifier lazily, before the user loader
  and login throttling use it.
- "Log in with ..." an OpenID Connect provider: the `oidc_login` authenticator
  (`provider_uri`, `client_id`, `client_authentication: { client_secret_basic:
  '%env(OIDC_CLIENT_SECRET)%' }` or another method key, `scope`) with an
  `oidc: ~` user provider. `authorization_params: { acr_values: ... }` only
  requests a level: check the token attribute `oidc_acr` (the ID token's
  `acr`, `null` when absent) in a voter.
  Logout and oidc_login routes (`_oidc_login_callback_<fw>`,
  `_oidc_login_start_<fw>`) come from `{ resource: security.route_loader, type:
  service }`; `security.route_loader.logout` is deprecated.
- `security.expose_security_errors` (top level): `none` (default, hides unknown users and account
  status), `account_status` (shows `AccountStatusException` messages), `all`.
- User checkers: `checkPostAuth(UserInterface $user, ?TokenInterface $token = null)`.
  `user_checker_on_refresh: true` on a stateful firewall runs the checker on
  every request, so an account disabled mid-session is rejected.
- Only the firewall's `remember_me` key enables remember-me; the `remember_me`
  option of `form_login`, `json_login`, `login_link`, `access_token` and
  `oidc_login` is deprecated and does nothing.
- Login links: `createLoginLink($user, $request, null, [...])` signs extra query
  parameters (positional only: the autowired handler declares no
  `$parameters`); after login read them from the `_login_link_parameters`
  request attribute, which holds only the signed ones.
- `UserInterface` has no `eraseCredentials()`: drop secrets in `__serialize()`.
  The `security.erase_credentials` option is deprecated and does nothing.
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
- Logout over POST: own route `app_logout` with `methods: [POST]`,
  `logout.path: app_logout`, `{{ logout_button() }}` (adds the CSRF token);
  `target: null` lets that route's controller return the response.
- Impersonation over POST: declare `app_switch_user` with `methods: [POST]` (no
  controller needed), set `switch_user: { path: app_switch_user, enable_csrf:
  true }`, render `impersonation_button('Impersonate', user.userIdentifier)` /
  `impersonation_exit_button()`.
- `login_throttling` on the firewall needs symfony/rate-limiter; see
  symfony-rate-limiter.
- CSRF token ids in `framework.csrf_protection.stateless_token_ids` (the recipe
  sets `submit`, `authenticate`, `logout`) are checked against the
  `Origin`/`Referer`/`Sec-Fetch-Site` headers, without the session; behind a
  reverse proxy configure trusted proxies. Other ids use the session.

## Recent authentication (sudo mode)

- `IS_AUTHENTICATED_RECENTLY` (default 2 h) and `IS_AUTHENTICATED_VERY_RECENTLY`
  (5 min), set in seconds by `security.recent_authentication_lifetime` and
  `very_recent_authentication_lifetime` (top level, not per firewall), work wherever roles do
  (`is_recently_authenticated()` in expressions). `access_token`, `http_basic` and
  `remember_me` users never have them.
- Denied, they give a 403 unless the firewall can re-authenticate: `form_login`
  and `oidc_login` entry points do (the login page reads the attribute with
  `AuthenticationUtils::getReAuthenticationAttribute()`), otherwise set
  the firewall's `re_authentication_entry_point:` to a `ReAuthenticationEntryPointInterface`
  service (`startReAuthentication(Request $request, TokenInterface $token): Response`). Not on stateless firewalls.
- After re-authentication only GET pages are redirected back: require the
  attribute on the page showing the form too, not only on the POST action.
- `$vote?->requestReAuthentication($attribute)` before `return false` asks for
  re-authentication; `$token->getAuthenticationProofs()` maps
  `AuthenticationMethod::*` to timestamps; custom interactive authenticators
  record methods with `new AuthenticationMethodBadge(AuthenticationMethod::PASSWORD, AuthenticationMethod::ONE_TIME_PASSWORD)`
  (variadic string constants; otherwise `UNSPECIFIED`).

Namespaces: `IsGrantedContext`, `IsCsrfTokenValid` (`Symfony\Component\Security\Http\Attribute`), `AccessDecision` (`Symfony\Component\Security\Core\Authorization`), `ReAuthenticationEntryPointInterface` (`Symfony\Component\Security\Http\EntryPoint`), `AuthenticationMethod` (`Symfony\Component\Security\Core\Authentication`), `AuthenticationMethodBadge` (`Symfony\Component\Security\Http\Authenticator\Passport\Badge`).

https://symfony.com/doc/8.2/security.html
