---
name: symfony-mailer
description: Send email with symfony/mailer - Email and TemplatedEmail, transports and DSNs, failover, rate limiting, provider-hosted templates, open/click tracking, async sending via Messenger, mailer test assertions. Use whenever a Symfony project sends mail, even if the user mentions PHPMailer, SwiftMailer, mail() or a vendor email SDK.
---

# symfony/mailer

- `framework.mailer` is an alias of the `mailer` root key (MailerBundle,
  shipped by symfony/mailer).
- Prefer sending mail from user-facing flows asynchronously: route
  `Symfony\Component\Mailer\Messenger\SendEmailMessage` to an async transport.
  With Messenger installed, `send()` always dispatches through the bus
  (`framework.mailer.message_bus`, `false` sends directly); without that route
  the bus handles it synchronously.
- Async `send()` returns before delivery: transport errors end up in the
  worker's retries and failure transport, not in the caller.
- A queued `TemplatedEmail` is serialized with its `context`: pass scalars or
  DTOs, not Doctrine entities, or render it first with
  `BodyRendererInterface::render($email)`.
- A default `From` goes in `framework.mailer.headers.From`.
  `envelope.sender` only sets the SMTP envelope sender (bounce address).
- `envelope.recipients` redirects every email (e.g. under `when@staging`);
  `envelope.allowed_recipients` (regexes) still get their original copy too.
- `dkim_signer` (`key: 'file://%kernel.project_dir%/...'`, `domain`,
  `select`) and `smime_signer` under `framework.mailer` sign every message;
  API providers usually DKIM-sign themselves. `smime_encrypter` (with a
  `repository` service or a `certificates` map) only encrypts emails carrying an `X-SMime-Encrypt`
  header, and sends unencrypted if any recipient lacks a certificate.
  Set `smime_encrypter.on_missing_certificate` to `fail`, `encrypt` or `skip`
  (per email: `X-SMime-Encrypt` header); the default `send_unencrypted` is
  deprecated.
- Pick a transport per email with
  `$email->getHeaders()->addTextHeader('X-Transport', 'newsletter')` (a key of
  `framework.mailer.transports`; the first is the default). The header is
  stripped before sending.
- A transport's `rate_limiter: <limiter name>` (only in the `transports` form,
  ignored by failover/roundrobin) makes `send()` throw
  `RateLimitExceededException` over the limit; routed async, Messenger
  retries it.
- `new RemoteTemplateEmail()->template('order-confirmation', [...vars])`
  (`Symfony\Component\Mailer\RemoteTemplateEmail`) sends a provider-hosted
  template; only the API transports of most big providers support it (see
  the docs table), others throw `LogicException`, which failover/roundrobin
  don't retry. `null://` accepts it. No text/HTML body allowed. It replaces
  the deprecated Brevo `templateid`/`params`, Mailgun `template` and Mailjet
  `X-MJ-TemplateID` headers.
- `$email->getHeaders()->add(new TrackingHeader(opens: false, clicks: false))`
  (`Mailer\Header\TrackingHeader`, `null` keeps the provider default) or
  `framework.mailer.tracking: { opens: false, clicks: false }` controls
  open/click tracking: supported providers map it to their own setting; other
  transports send a literal `X-Track` header that does nothing.
- In tests with async routing, emails count as queued:
  `assertQueuedEmailCount()`, not `assertEmailCount()`. Mailer assertions see
  the emails of all earlier requests of the test client, not only the last one.

## DSNs

- `failover(a b)` and `roundrobin(a b)` take `?retry_period=60` (seconds
  before a failed transport is retried).
- SMTP options: `require_tls=true`, `auto_tls=false`, `source_ip=0.0.0.0`
  (`[::]` for IPv6), `verify_peer=0`, `peer_fingerprint=...`, `timeout=10`
  (seconds, default `default_socket_timeout`).
- `ses+smtp` behind Messenger needs `?ping_threshold=9`.
- Microsoft 365 / Exchange Online:
  `microsoftgraph+api://CLIENT_APP_ID:CLIENT_APP_SECRET@default?tenantId=TENANT_ID`
  (symfony/microsoft-graph-mailer).
- Cloudflare Email Sending: `cloudflare+api://ACCOUNT_ID:API_TOKEN@default`
  or `cloudflare+smtp://api_token:API_TOKEN@default` (literal user
  `api_token`; symfony/cloudflare-mailer).
- Google Workspace without app passwords:
  `gmail+api://SERVICE-ACCOUNT:PRIVATE-KEY@default?user=USER-EMAIL` (service
  account with domain-wide delegation, base64 PEM key; always sends as
  `USER-EMAIL`).
- URL-encode special characters in user and password.

https://symfony.com/doc/8.2/mailer.html
