---
name: symfony-json-streamer
description: "Read and write large JSON with symfony/json-streamer - StreamWriterInterface::write() and StreamReaderInterface::read() with TypeInfo types (Type::object, Type::list, Type::iterable), #[JsonStreamable] cache warm-up, #[StreamedName], #[ValueTransformer], transformer services and value object transformers, streamed JSON responses from controllers, lazy reading from a file or stream. Use whenever Symfony code exports or imports big JSON payloads or files, instead of json_encode()/json_decode() of the whole payload, or instead of the Serializer when memory or speed matters."
---

# symfony/json-streamer

`composer require symfony/json-streamer`. Inject
`JsonStreamWriter` / `JsonStreamReader` (`Symfony\Component\JsonStreamer`): `StreamWriterInterface` and
`StreamReaderInterface` have no autowiring alias (the docs' interface
examples fail). Types are `Symfony\Component\TypeInfo\Type` values:
`$jsonStreamWriter->write($rows, Type::list(Type::object(OrderRow::class)))`.
`#[StreamedName('total')]` on a property sets its JSON key. The attributes
(`StreamedName`, `ValueTransformer`, `JsonStreamable`) are in
`Symfony\Component\JsonStreamer\Attribute`.

Keep the Serializer for groups, name converters, discriminator maps, circular
references, `#[MapRequestPayload]`, non-JSON formats, and reading into
readonly/constructor DTOs.

## Writing

- `write()` returns lazy `\Traversable&\Stringable` chunks; `StreamedResponse`
  takes them but needs `headers: ['Content-Type' => 'application/json']`
  (else `text/html`). An
  exception mid-stream leaves truncated JSON under a 200 status.
- `Type::iterable(Type::object(X::class))` has `int|string` keys and writes
  `{"0":…,"1":…}`, even for a list: use `Type::list(...)` for arrays and
  `Type::iterable(..., Type::int())` for generators.
- Only public properties count (no getters, so an entity writes `{}`); reading
  also needs them writable: `readonly`/`private(set)` throw `Error`.
- Null values of nullable properties are left out unless the
  `include_null_properties` option is `true`. Options are the third argument of
  `write()`/`read()`.
- `framework.json_streamer.default_options` sets options for every call
  (`include_null_properties`, or your own keys, which reach transformers'
  `$options`).
- Dates are written as RFC 3339; the `date_time_format` and
  `date_time_timezone` options change that (reading too). `DateInterval` is
  an ISO 8601 duration (`date_interval_format`), `DateTimeZone` its name.
- Other objects (backed enums aside) are written property by property: a
  `Uuid` or `Ulid` property writes `{}`; give its class a value object
  transformer.

## Reading

- `read($input, $type)`: string input is fully decoded up front; a resource
  (`fopen()`) is read lazily. `Type::iterable(...)` yields a generator either
  way, `Type::list(...)` an array. Objects read from a resource are lazy
  ghosts filled on first property access, so keep the resource open until
  they are used; read errors surface on that access.
- String input calls `new X()` without arguments (a required constructor
  parameter fails); resource input skips the constructor.
- Missing keys leave the property uninitialized (or at its default); `null`
  for a non-nullable property throws `UnexpectedValueException`.
- A union of classes is not discriminated: the first class wins.
- Dates are read as `DateTimeImmutable`; type the property
  `DateTimeImmutable` or `DateTimeInterface`, never `DateTime`.
- PHPDoc collection types and generics need `phpstan/phpdoc-parser`; without
  it the items stay plain arrays.

## Transformers

- `#[ValueTransformer(nativeToStream: ..., streamToNative: ...)]` takes a public
  static method (`[self::class, 'toDecimal']`), a function name or a
  transformer service id. Callables get
  `($value, array $options)` (writing: `$options['_current_object']`); their
  return type (writing) or first parameter type (reading) is the JSON-side
  type, so declare it.
- A transformer service implements
  `Transformer\PropertyValueTransformerInterface` (`transform(mixed $value, array $options = []): mixed`, static
  `getStreamValueType(): Type` for the JSON-side type); it is autoconfigured (tag
  `json_streamer.property_value_transformer`) and referenced by its class
  name. `ValueTransformer\ValueTransformerInterface` and the
  `json_streamer.value_transformer` tag are deprecated.
- A `Transformer\ValueObjectTransformerInterface` service
  (`transform(object $object, array $options = []): int|float|string|bool|null`,
  `reverseTransform(int|float|string|bool|null $scalar, array $options = []): object`,
  static `getStreamValueType(): BuiltinType` and static
  `getValueObjectClassName(): string`) is autoconfigured and applies to every value of
  that class, with no attribute.
- Dynamic shapes: decorate `json_streamer.{write,read}.property_metadata_loader`
  with a `Mapping\PropertyMetadataLoaderInterface`
  (`load(string $className, array $options = [], array $context = []): array` of
  `PropertyMetadata` keyed by JSON name; rename a key to rename it, add
  `new PropertyMetadata($phpProperty, $type, $valueTransformers)`); change entries with their
  `withAdditionalValueTransformer()`.

## Generated code

- Code is generated and cached per type in `%kernel.cache_dir%/json_streamer/`,
  and metadata loaders run only then, so their output must not depend on
  per-call options. `#[JsonStreamable]` (`asObject:`, `asList:`) pre-generates
  `Type::object(X)` and `Type::list(Type::object(X))` at warm-up; other root
  types such as `Type::iterable(...)` are generated on first call.
- `#[JsonStreamable]` is found by autoconfiguration: classes outside the
  service `resource:` paths or in their `exclude:` are not warmed (entities in
  the `App\` resource are found).

`JsonCrawler` (symfony/json-path) on a `fopen()` resource needs json-streamer
and reads only what a simple path needs.

Namespaces: `PropertyMetadata` (`Symfony\Component\JsonStreamer\Mapping`; `withAdditionalValueTransformer(string|\Closure)` takes a transformer service id, a callable name or a closure).

https://symfony.com/doc/8.1/serializer/streaming_json.html
