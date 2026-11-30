---
name: symfony-webhook
description: "Receive and send webhooks with symfony/webhook and symfony/remote-event - webhook routing, request parsers, secrets, #[AsRemoteEventConsumer], Mailer/Notifier bridge parsers for delivery and bounce events, SendWebhookMessage, Standard Webhooks signatures. Use whenever a Symfony app receives or sends webhooks or handles email/SMS delivery callbacks, instead of a hand-written webhook controller, HMAC signature check or HTTP POST loop to subscribers."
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
    messenger:
        routing:
            Symfony\Component\RemoteEvent\Messenger\ConsumeRemoteEventMessage: async
            Symfony\Component\Webhook\Messenger\SendWebhookMessage: async
```

```php
final class AcmeRequestParser extends AbstractRequestParser
{
    protected function getRequestMatcher(): RequestMatcherInterface
    {
        return new ChainRequestMatcher([new MethodRequestMatcher('POST'), new IsJsonRequestMatcher()]);
    }

    protected function doParse(Request $request, #[\SensitiveParameter] string $secret): RemoteEvent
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
}

#[AsRemoteEventConsumer('acme')]
final class AcmeConsumer implements ConsumerInterface
{
    public function consume(RemoteEvent $event): void {}
}
```

`framework.webhook` and `framework.remote_event` are aliases of the `webhook`
and `remote_event` root keys (WebhookBundle, RemoteEventBundle).

## Receiving

- The routing key must equal the consumer name, else the handler throws.
  `#[AsRemoteEventConsumer]` is repeatable.
- `service` defaults to the generic parser `webhook.request_parser`. Inject a
  parser as `RequestParserInterface` with `#[Target('webhook')]`,
  `#[Target('mailer.mailgun')]` or `#[Target('notifier.twilio')]`; the aliases
  named after parser classes are deprecated.
- `doParse()` returning `null` or `[]` answers 406, which providers retry: to
  ignore an event, return it and skip it in the consumer.
- Brevo, Mailjet, Postmark, TurboSmtp (Basic `user:password`), Sendgrid
  (base64 public key) and Lox24 skip verification with an empty secret;
  Smsbox has no secret, only its IP list. Azure's secret is the `?secret=`
  query parameter, Scaleway's the SNS `TopicArn`. Brevo, Postmark and Smsbox
  match the provider's IPs: behind a proxy set `framework.trusted_proxies`.
- Bridge parsers: services `mailer.webhook.request_parser.<provider>` and
  `notifier.webhook.request_parser.<provider>`. Compare `getName()` with the
  constants of `MailerDeliveryEvent`, `MailerEngagementEvent` or `SmsEvent`.
  `getMetadata()`/`getTags()` return the `MetadataHeader`/`TagHeader` values
  of the sent email (not AhaSend, Azure, Mailomat, Scaleway or TurboSmtp;
  Brevo tags only).
- `Symfony\Component\Webhook\Test\AbstractRequestParserTestCase` parses each
  `Fixtures/x.json` and compares it with the event returned by `x.php`.
  `$client->sendWebhook()` and `assertWebhookSent()`: see symfony-testing.

## Sending

```php
$bus->dispatch(new SendWebhookMessage(
    new Subscriber($endpoint->getUrl(), $endpoint->getSecret()),
    new RemoteEvent('order.paid', $deliveryId, ['order' => $order->getId()]),
));
```

- `webhook.transport` POSTs JSON with `Webhook-Event`, `Webhook-Id`,
  `Webhook-Timestamp` and
  `Webhook-Signature: <algo>=<hex HMAC of name, id and body concatenated>`,
  which the generic parser `webhook.request_parser` verifies. Both follow
  `webhook.event_header_name`, `id_header_name`, `timestamp_header_name`,
  `signature_header_name` and `signing_algorithm` (legacy only).
- `webhook.signature_format`: `legacy` (default, above), `standard` (Standard
  Webhooks: `v1,<base64 HMAC-SHA256 of id.timestamp.body>`, a `whsec_` secret
  is base64-decoded, the event name moves to the payload's `type` key,
  timestamps beyond `timestamp_tolerance` (300 s, 0 = off) are rejected) or
  `transitional` (both signatures, either accepted) to migrate receivers.
- A 3xx-5xx answer throws, so Messenger retries.
- Customer-supplied URLs: `webhook.no_private_network: true` (optional
  `subnets`, `allow_list`) against SSRF; `webhook.http_client` picks the client.

https://symfony.com/doc/8.2/webhook.html
