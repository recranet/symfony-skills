---
name: symfony-webhook
description: "Receive and send webhooks with symfony/webhook and symfony/remote-event - webhook routing, request parsers, secrets, #[AsRemoteEventConsumer], Mailer/Notifier bridge parsers for delivery and bounce events, SendWebhookMessage. Use whenever a Symfony app receives or sends webhooks or handles email/SMS delivery callbacks, instead of a hand-written webhook controller, HMAC signature check or HTTP POST loop to subscribers."
---

# symfony/webhook + symfony/remote-event

`composer require symfony/webhook symfony/remote-event` (needs Messenger).

```yaml
# config/routes/webhook.yaml
webhook:
    resource: '@FrameworkBundle/Resources/config/routing/webhook.php'
    prefix: /webhook

# config/packages/webhook.yaml
framework:
    webhook:
        routing:
            acme:                       # URL /webhook/acme and consumer name
                service: App\Webhook\AcmeRequestParser
                secret: '%env(ACME_WEBHOOK_SECRET)%'
```

Route `Symfony\Component\RemoteEvent\Messenger\ConsumeRemoteEventMessage` and
`Symfony\Component\Webhook\Messenger\SendWebhookMessage` to an async transport
(see symfony-messenger).

A custom parser extends `Symfony\Component\Webhook\Client\AbstractRequestParser`
(exceptions in `Symfony\Component\Webhook\Exception`, the event is
`Symfony\Component\RemoteEvent\RemoteEvent`): `getRequestMatcher(): RequestMatcherInterface`
returns e.g. `new ChainRequestMatcher([new MethodRequestMatcher('POST'), new IsJsonRequestMatcher()])`
(`ChainRequestMatcher` and `RequestMatcherInterface` in `Symfony\Component\HttpFoundation`,
the matchers in its `RequestMatcher` namespace),
and `doParse()` verifies and builds the event:

```php
protected function doParse(Request $request, #[\SensitiveParameter] string $secret): RemoteEvent|array|null
{
    if (!$secret) {
        throw new InvalidArgumentException('A non-empty secret is required.');
    }
    $signature = hash_hmac('sha256', $request->getContent(), $secret);
    if (!hash_equals($signature, $request->headers->get('X-Acme-Signature', ''))) {
        throw new RejectWebhookException(406, 'Invalid signature.');
    }
    $payload = $request->toArray();

    return new RemoteEvent($payload['type'], $payload['id'], $payload);
}
```

The consumer is `#[AsRemoteEventConsumer('acme')]` implementing
`ConsumerInterface::consume(RemoteEvent $event): void` (`Symfony\Component\RemoteEvent\Attribute\AsRemoteEventConsumer`,
`Symfony\Component\RemoteEvent\Consumer\ConsumerInterface`).

## Receiving

- The routing key must equal the consumer name, else the handler throws.
- `doParse()` returns `RemoteEvent|array|null` (an array for several events);
  `null` or `[]` answers 406, which providers retry: to
  ignore an event, return it and skip it in the consumer.
- Brevo, Mailjet, Postmark (Basic `user:password`), Sendgrid (base64 public
  key) and Lox24 skip verification with an empty secret; Smsbox has no
  secret, only its IP list. Brevo, Postmark and Smsbox match the provider's
  IPs: behind a proxy set `framework.trusted_proxies`.
- Bridge parsers: services `mailer.webhook.request_parser.<provider>` and
  `notifier.webhook.request_parser.<provider>`. Compare `getName()` with the
  constants of `MailerDeliveryEvent`, `MailerEngagementEvent` or `SmsEvent`.
  `getMetadata()`/`getTags()` return the `MetadataHeader`/`TagHeader` values
  of the sent email (not AhaSend or Mailomat; Brevo tags only).
- `Symfony\Component\Webhook\Test\AbstractRequestParserTestCase` parses each
  `Fixtures/x.json` (next to the test class) and compares it with the event
  returned by `x.php`. Implement `createRequestParser(): RequestParserInterface`;
  override `getSecret()` and `createRequest(string $payload): Request` to sign or
  shape the request.

## Sending

- Dispatch `new SendWebhookMessage(new Subscriber($url, $secret), new RemoteEvent($name, $id, $payload))`
  (`Symfony\Component\Webhook\Subscriber`).
- `webhook.transport` POSTs JSON with `Webhook-Event`, `Webhook-Id` and
  `Webhook-Signature: <algo>=<hex HMAC of name, id and body concatenated>`,
  which the generic parser `webhook.request_parser` verifies. Both follow
  `framework.webhook.event_header_name`, `id_header_name`,
  `signature_header_name` and `signing_algorithm`.
- A 3xx-5xx answer throws, so Messenger retries.
- Customer-supplied URLs: give `webhook.transport` a
  `NoPrivateNetworkHttpClient` against SSRF: redefine it in `services.yaml` with
  `class: Symfony\Component\Webhook\Server\Transport` and all four arguments
  (`'@app.webhook_client'`, `'@webhook.headers_configurator'`,
  `'@webhook.body_configurator.json'`, `'@webhook.signer'`), where
  `app.webhook_client` is a `Symfony\Component\HttpClient\NoPrivateNetworkHttpClient`
  wrapping `'@http_client'`.

Namespaces: `MailerDeliveryEvent`, `MailerEngagementEvent` (`Symfony\Component\RemoteEvent\Event\Mailer`), `SmsEvent` (`Symfony\Component\RemoteEvent\Event\Sms`).

https://symfony.com/doc/8.1/webhook.html
