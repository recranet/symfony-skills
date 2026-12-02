---
name: symfony-notifier
description: Send notifications with symfony/notifier - chat (Slack, Discord, Teams, Telegram), SMS (Twilio, Vonage), push, Notification with channel policy and recipients, notification test assertions. Use whenever a Symfony project sends a notification to a chat channel, phone or device, even if the user reaches for a vendor SDK.
---

# symfony/notifier

- `framework.notifier` and the `notifier` root key are
  interchangeable (NotifierBundle, shipped by symfony/notifier); follow
  the project's files.
- Chat DSNs go in `framework.notifier.chatter_transports`; SMS, push and
  desktop DSNs go in `texter_transports`. Firebase is a chatter. Without a
  transport of a kind, the `chatter`/`texter` service and its interface alias
  don't exist.
- With Messenger installed, `ChatterInterface::send()`,
  `TexterInterface::send()` and every channel dispatch through the default bus
  (`framework.notifier.message_bus` picks another), and `send()` returns
  `null` instead of a `SentMessage`. Route `ChatMessage`, `SmsMessage` and
  `PushMessage` to an async transport to send in a worker; unrouted, the bus
  sends them synchronously.
- `message_bus: false` makes the chatter and texter send directly; with
  Messenger enabled the Notifier channels then have neither transport nor bus
  and throw `LogicException`.
- A message without `->transport('slack')` goes to the first transport that
  supports it, not to all of them. The same holds for channel `chat` versus
  `chat/slack`.

## Notification

- Channels come from the constructor or an overridden `getChannels()`; without
  them `framework.notifier.channel_policy` (`{ urgent: ['email', 'chat'], ... }`) picks by importance (`urgent`, `high`, `medium`,
  `low`; the default importance is `high`). No channel at all throws.
- `sms` needs a recipient with a phone: `new Recipient(email: ..., phone: ...)`.
  `send()` without recipients uses `NoRecipient`, enough for `chat`.
- SMS and chat text is the subject only. `content()` reaches email, push,
  desktop and bridges that build rich messages from the notification (Slack
  blocks). To shape a channel's message, implement `ChatNotificationInterface`
  (`asChatMessage(RecipientInterface $recipient, ?string $transport = null): ?ChatMessage`),
  or the `Sms`/`Email`/`Push`/`Desktop` variant (`asSmsMessage()` takes an
  `SmsRecipientInterface`, `asEmailMessage()` an `EmailRecipientInterface` and
  returns `?EmailMessage`, built with `EmailMessage::fromNotification($this, $recipient)`); returning `null` keeps the
  default message.
- The `email` channel exists only with the mailer enabled. Its From is a from
  set in `asEmailMessage()` (`$message->getMessage()->from(...)`), else `framework.mailer.envelope.sender`, else the
  mailer's `headers.From` (one address); otherwise `LogicException`. Its
  emails count in the mailer assertions, not the notification ones.
- `framework.notifier.admin_recipients` (`[{ email: ..., phone: ... }]`) get a notification for each Messenger message that failed
  for good (`framework.notifier.notification_on_failed_messages: true`) and, once the
  `notifier.monolog_handler` service is added as a Monolog handler, for each
  error log. These carry no channels, so `channel_policy` needs their
  importance (`high` for failed messages and error logs, `urgent` for critical
  logs). Read them by autowiring `AdminRecipientsProviderInterface`. A
  decorator of the `notifier` service must implement it too (a bare
  `getAdminRecipients()` is deprecated), or these notifications go out
  without recipients.

## Tests

- `KernelTestCase` has `assertNotificationCount()` (messages a transport
  sent), `assertQueuedNotificationCount()` (`Chatter`/`Texter::send()` calls
  made with a bus, whatever the routing) and `getNotifierMessage()`. Channels
  dispatch with no queued event, so a `Notification` routed async counts in
  neither. The assertions see the notifications of all earlier requests of
  the test client, not only the last one.
- `null://null` as a transport DSN (under `when@test`) disables delivery.

## Bridges

- seven.io (formerly Sms77): `symfony/sevenio-notifier`,
  `sevenio://API_KEY@default?from=FROM`.
- Discord bot instead of a webhook: `discord+bot://BOT_TOKEN@default`; each
  message needs `(new DiscordOptions())->recipient($channelId)`.
- WhatsApp Cloud API is a chatter: `symfony/whats-app-notifier`,
  `whatsapp://TOKEN@default?phone_number_id=PHONE_NUMBER_ID`; each message
  needs `(new WhatsAppOptions())->recipientPhoneNumber(...)`, plus
  `->template($name, $languageCode)` for business-initiated messages.
- Page/profile posts are chatters too: `symfony/facebook-page-notifier`
  (`facebook-page://PAGE_ACCESS_TOKEN@default?page_id=PAGE_ID`),
  `symfony/instagram-notifier` (`instagram://ACCESS_TOKEN@default?user_id=USER_ID`,
  needs an image or video URL in `InstagramOptions`),
  `symfony/threads-notifier` (`threads://ACCESS_TOKEN@default?user_id=USER_ID`).
- Firebase uses the FCM v1 API with a service account:
  `firebase://CLIENT_EMAIL@default?project_id=...&private_key_id=...&private_key=...`
  (URL-encoded key); the old `firebase://USERNAME:PASSWORD@default` no longer
  sends (`IncompleteDsnException`). `new FirebaseOptions($target, $options = [], $data = [], $targetType = TargetType::Topic)`
  targets a topic; a device token needs `targetType: TargetType::Token`.
  `AndroidNotification`/`IOSNotification`/`WebNotification` are deprecated
  (use `FirebaseOptions`).
- The LineNotify bridge is deprecated (LINE Notify was shut down): use LINE
  Bot, `linebot://TOKEN@default?receiver=RECEIVER`; `LineBotOptions`
  overrides the recipient per message.
- Novu sends only `PushMessage`s and needs `NovuOptions`, built in
  `asPushMessage()`; overrides and context go there (`overrides:`, `context:`).
  `NovuSubscriberRecipient`'s `$overrides` and `getOverrides()` are deprecated.

Namespaces: `AdminRecipientsProviderInterface` (`Symfony\Component\Notifier`, `getAdminRecipients(): array`), `FirebaseOptions`, `TargetType` (`Symfony\Component\Notifier\Bridge\Firebase`), `Recipient`, `NoRecipient` (`Symfony\Component\Notifier\Recipient`), `Notification`, `*NotificationInterface` (`Symfony\Component\Notifier\Notification`), `EmailMessage` and the other messages (`Symfony\Component\Notifier\Message`), `<Bridge>Options` (`Symfony\Component\Notifier\Bridge\<Bridge>`).

https://symfony.com/doc/8.2/notifier.html
