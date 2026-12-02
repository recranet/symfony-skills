---
name: symfony-key-management
description: "Encrypt application data with symfony/key-management - EncrypterInterface and envelope encryption through AWS KMS, Azure Key Vault, Google Cloud KMS, HashiCorp Vault, Scaleway, KMIP or local sodium/openssl keys, the data key store and key rotation, #[Encrypted] Doctrine columns and #[BlindIndexed] search. Use whenever Symfony code must encrypt or decrypt data or a database column, instead of openssl_encrypt(), defuse/php-encryption or an encryption bundle."
---

# symfony/key-management

Experimental (no BC promise). `composer require symfony/key-management` plus a bridge
(`symfony/aws-key-management`, ...), `symfony/doctrine-dbal-key-management` (store, types) and
`symfony/doctrine-orm-key-management` (attributes). The secrets vault holds config secrets
(the KMS DSN included); this component encrypts app data.

```yaml
key_management:
    default_client: app   # needed with several clients
    clients:
        app: '%env(KMS_DSN)%'
    store:
        key_id: 'alias/app-key'
```

DSNs: `aws-kms://default?region=eu-west-1` (no credentials: async-aws chain),
`sodium://?keys[app-key]=<base64url of 32 bytes>` (the user generates the key and stores the
DSN with `secrets:set`; never print it), `sodium+dir:///etc/kms?ext=.bin`,
`service://<id>` (not from an env var); others: see the clients docs. Percent-encode `/` in
secrets.

- The default client is injected without `#[Target('name')]`, used by `#[Encrypted]` without
  a store and reads `read_self_contained` payloads.
- `EncrypterInterface::encrypt($keyId, $plaintext, $aad = ''): Ciphertext` calls the provider
  (4 KiB cap on AWS); store `$c->blob` and `$c->keyId`, read with
  `decrypt(new Ciphertext($blob, $keyId), $aad)`. Larger data:
  `EnvelopeEncrypterInterface::encrypt()` returns an `Envelope`; store `(string) $envelope`,
  read with `EnvelopeDecrypterInterface::decrypt(Envelope::fromBytes($bytes), $aad)`.
- AAD comes from the context (column, tenant), never the ciphertext. Backends that can't
  enforce it throw `UnsupportedOperationException` (direct calls; envelopes enforce it everywhere).
- A client with `members: {aws: ~, azure: 'app-key'}` wraps under each, reads through any;
  `retired: [name]` keeps a member readable only.
- Without a store, a DB writer can forge envelopes under any key your credentials can use:
  scope IAM to your key ARNs or check `$envelope->keyId`; a sealed-box public key or one
  composite member's encrypt right also forges. A store (its `secret`) closes this.

## Store and rotation

- A `store` switches the envelope interfaces: the first argument becomes a scope
  (`'user.email'`) sharing a data key for `max_age` (30 days). Older self-contained payloads
  are refused unless `read_self_contained: true`.
- `key-management:rewrap-data-keys [--to= --key-id= --from= --dry-run]` moves the store rows to
  another master key or client (`client` or `allowed_clients`); resumable, payloads untouched.
  Run it with `--dry-run -v` first (lists the rows, unwraps nothing) and for real only once the
  user confirms.
- Rows are signed with `secret` (default `%kernel.secret%`): changing `kernel.secret` makes
  every stored key unreadable. Rotate as `secret: [new, old]`, rewrap, drop the old.
- `bind_wrapping_context: true` is irreversible (set it only when the user asks); existing keys
  fail until `rewrap-data-keys --accept-unbound` runs (same dry run and confirmation); needs a backend that authenticates AAD (not
  sealed box, Azure non-GCM, Vault non-derived keys).

## Doctrine columns

```php
#[ORM\Column(nullable: true)]
#[Encrypted(key: 'user.email')] // omit key with a store: per-column scope
private ?string $email = null;

#[ORM\Column(length: 64, nullable: true)]
#[BlindIndexed('email', 'user-email')]
private ?string $emailIndex = null;
```

- The mapped type converts, then the value is encrypted into a blob. For XML mapping or
  entities outside the service dirs, declare
  `key_management.doctrine_dbal.types.<name>: {type: string, key: user.email}` and map the
  column with that type name.
- Key and wrapped type name are authenticated: changing either needs a data rewrite. Existing
  rows are not encrypted by adding `#[Encrypted]`; migrate them or reads fail.
- Not searchable. Blind index: a `BlindIndex` service with `$kms`,
  `$wrappedKey: Ciphertext(<wrapped, base64-decoded: '%env(base64:BLIND_INDEX_WRAPPED)%'>,
  <key_id>)` from `key-management:generate-data-key alias/app-key | jq '{key_id, wrapped}'`
  (the command also prints the plaintext key; the filter keeps it out of the output; no
  `--aad`, the index unwraps without one) and
  `$projection` (`Email`, `EmailDomain`, `Verbatim`), tagged `key_management.blind_index` with
  `index: user-email`. ORM flushes fill the column; query
  `findOneBy(['emailIndex' => $index->of($email)])`. Backfill existing rows; DBAL writes and
  bulk `UPDATE`s leave tags stale; never change its key or name; index high-entropy values only.
- `NULL` is stored in clear and values can be copied between rows: for 2FA-like secrets keep
  the row id inside a non-nullable encrypted value and check it.

## Commands, tests, safety

- `key-management:encrypt|decrypt` read stdin, self-contained envelopes only; `decrypt`
  prints plaintext: redirect it to a file instead of reading it.
- Tests: `Test\InMemoryKms`, `new StoredEnvelopeEncrypter(new Test\InMemoryDataKeyStore())`,
  `Test\SwitchableKms` (`->down = true`); app tests use a `sodium://` DSN.
- Losing the master key, a store `secret` or the only member wrapping a frame loses the data.
  Local and Flysystem keys sit in the process: dev or self-hosted only.

https://symfony.com/doc/8.2/key_management.html
