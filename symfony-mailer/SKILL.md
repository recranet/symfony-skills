---
name: symfony-mailer
description: Send email with symfony/mailer - Email and TemplatedEmail, transports and DSNs, failover, async sending via Messenger, mailer test assertions. Use whenever a Symfony project sends mail, even if the user mentions PHPMailer, SwiftMailer, mail() or a vendor email SDK.
---

# symfony/mailer

- Prefer sending mail from user-facing flows asynchronously: route
  `Symfony\Component\Mailer\Messenger\SendEmailMessage` to an async transport.
  With Messenger installed, `send()` always dispatches through the bus
  (`framework.mailer.message_bus`, `false` sends directly); without that route
  the bus handles it synchronously.
- Async `send()` returns before delivery: transport errors end up in the
  worker's retries and failure transport, not in the caller.
- A queued `TemplatedEmail` is serialized with its `context`: pass scalars or
  DTOs, not Doctrine entities, or render it first with
  `BodyRendererInterface::render($email)` (`Symfony\Component\Mime`, autowirable).
- A default `From` goes in `framework.mailer.headers.From`.
  `envelope.sender` only sets the SMTP envelope sender (bounce address), but
  the Notifier email channel takes its From from it (symfony-notifier).
- `envelope.recipients` redirects every email (e.g. under `when@staging`);
  `envelope.allowed_recipients` (regexes) still get their original copy too.
- `dkim_signer` (`key: 'file://%kernel.project_dir%/...'`, `domain`,
  `select`) and `smime_signer` under `framework.mailer` sign every message;
  API providers usually DKIM-sign themselves. `smime_encrypter` (with a
  `repository` service implementing
  `Symfony\Component\Mailer\EventListener\SmimeCertificateRepositoryInterface::findCertificatePathFor(string $email): ?string`) only encrypts emails carrying an `X-SMime-Encrypt`
  header, and sends unencrypted if any recipient lacks a certificate.
- Pick a transport per email with
  `$email->getHeaders()->addTextHeader('X-Transport', 'newsletter')` (a key of
  `framework.mailer.transports`; the first is the default). The header is
  stripped before sending.
- In tests with async routing, emails count as queued:
  `assertQueuedEmailCount()`, not `assertEmailCount()`.

## DSNs

- `failover(a b)` and `roundrobin(a b)` take `?retry_period=60` (seconds
  before a failed transport is retried).
- SMTP options: `require_tls=true`, `auto_tls=false`, `source_ip=0.0.0.0`
  (`[::]` for IPv6), `verify_peer=0`, `peer_fingerprint=...`.
- `ses+smtp` behind Messenger needs `?ping_threshold=9`.
- Microsoft 365 / Exchange Online:
  `microsoftgraph+api://CLIENT_APP_ID:CLIENT_APP_SECRET@default?tenantId=TENANT_ID`
  (symfony/microsoft-graph-mailer).
- URL-encode special characters in user and password.

https://symfony.com/doc/8.1/mailer.html
