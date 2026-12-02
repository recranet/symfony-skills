---
name: symfony-uid
description: UUIDs and ULIDs with symfony/uid - UuidV7, Ulid, Doctrine uuid/ulid types, UuidFactory and MockUuidFactory. Use whenever a Symfony project generates, stores, queries or tests unique identifiers, even if the user asks for ramsey/uuid.
---

# symfony/uid

- Primary keys: `Uuid::v7()` (time-ordered, microsecond precision), assigned in
  the entity constructor, so the id exists before flush; no `#[GeneratedValue]`.
  `new Ulid()` is the time-ordered alternative with a 26-char base32 string.
  `Uuid::v4()` is not recommended as a primary key on large tables: its random
  order fragments the index.
- Doctrine `uuid`/`ulid` types (`UuidType::NAME`, `UlidType::NAME`) are
  registered automatically when symfony/uid is installed; no
  `doctrine.dbal.types` entry. They map to a native column (PostgreSQL `UUID`,
  SQL Server) and to `BINARY(16)` otherwise (MySQL, MariaDB, SQLite).
- `findBy()`/`findOneBy()` convert ids themselves; DQL and QueryBuilder
  parameters don't: `->setParameter('id', $id, UuidType::NAME)`. For `IN (:ids)`
  pass `array_map(fn (Uuid $id) => $id->toBinary(), $ids)` with
  `ArrayParameterType::BINARY` (on a native `UUID` column: `toRfc4122()` and
  `ArrayParameterType::STRING`).
- `Uuid::isValid($s)` accepts only the RFC 4122 form; pass a format to accept
  others: `Uuid::isValid($s, Uuid::FORMAT_BASE_58 | Uuid::FORMAT_RFC_4122)`
  (or `Uuid::FORMAT_ALL`). `Ulid::isValid($s)` accepts only base32 and takes the
  same kind of mask (`Ulid::FORMAT_*`). `fromString()` accepts every format and
  throws `InvalidArgumentException` on invalid input.
- `UuidV7::createBoundaries($time)` (also `UuidV6`, `Ulid`; all
  `TimeOrderedUidInterface`) returns `[$min, $max]`, the lowest and highest ids
  of that timestamp's millisecond (100 ns tick for v6), for
  `BETWEEN :min AND :max`. For a period take `[0]` of its start and `[1]` of
  its end.
- To expose UUIDv7 keys without their creation time, inject
  `Uuid47Transformer` (`Symfony\Component\Uid`, needs ext-sodium): `encode(UuidV7): UuidV4` on the way
  out, `decode(UuidV4): UuidV7` on the way in. Its key defaults to
  `kernel.secret`; set `framework.uid.uuid47_secret` (16+ bytes) so rotating the
  app secret doesn't break ids already handed out. A wrong key decodes to a
  different UUIDv7 without an error.
- `EntityType` renders a UID id as RFC 4122 (UUID) or base32 (ULID) choice
  value; its `uid_format` option (`base32`, `base58`, `binary`, `hex`,
  `rfc4122`) picks another.
- The `uuid:generate`, `uuid:inspect`, `ulid:generate` and `ulid:inspect`
  commands are not registered by default; register
  `Symfony\Component\Uid\Command\{Generate,Inspect}{Uuid,Ulid}Command` as
  services to use them.
- Services that generate ids inject `UuidFactory` (`create()` gives UUIDv7;
  `randomBased()`, `timeBased()`, `nameBased($namespace)`) or `UlidFactory`, so
  tests can swap in `MockUuidFactory` (all in `Symfony\Component\Uid\Factory`). Defaults are set under `framework.uid`
  (`default_uuid_version`, `time_based_uuid_version`, both 7;
  `name_based_uuid_version` 5; `name_based_uuid_namespace`), an alias of the
  `uid` root key (UidBundle, shipped by symfony/uid).
- `new MockUuidFactory(['0198c0de-...', ...])` (strings or `Uuid` objects)
  returns the UUIDs in order, also from `randomBased()`, `timeBased()` and
  `nameBased()`. It throws when the list is exhausted or the next UUID's version
  doesn't match the requested kind; `nameBased()` must get the exact UUID for
  that namespace and name, `timeBased()->create($time)` one carrying `$time`.

https://symfony.com/doc/8.2/components/uid.html
