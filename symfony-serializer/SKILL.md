---
name: symfony-serializer
description: "Serialize and deserialize with symfony/serializer - groups, context, name converters, named serializers, #[ExtendsSerializationFor] for vendor classes, #[MapRequestPayload]/#[MapQueryString] request DTOs, #[Serialize] controller results, JSON/XML/CSV. Use whenever a Symfony project converts objects to or from JSON, XML or CSV, or maps a request body to a DTO, even if the user mentions JMS Serializer, json_decode with manual hydration or hand-written toArray()."
---

# symfony/serializer

Object-to-object mapping (entity to DTO) is `symfony-object-mapper`; streaming
large JSON is `symfony-json-streamer`.

## Mapping

- Attributes live in `Symfony\Component\Serializer\Attribute\` (`Annotation\`
  is gone).
- With a `groups` context, attributes without `#[Groups]` are left out
  (`'groups' => ['*']` takes all). `#[Groups]` on the class adds its groups to
  every property.
- `ObjectNormalizer` exposes every public `get*()`, `is*()`, `has*()` and
  `can*()` method: a `canEdit()` on an entity is serialized as `edit`. Use
  groups or `#[Ignore]` on the method.
- A `DateTimeNormalizer::FORMAT_KEY` context is strict on input; the RFC 3339 default falls back
  to the loose `new \DateTimeImmutable($input)`, which is deprecated (pass
  `FORMAT_KEY => null` to keep it).
  `DateTimeNormalizer::FORCE_TIMEZONE_KEY` converts the result to `TIMEZONE_KEY`.
- Vendor classes get attributes from an abstract extension class marked
  `#[ExtendsSerializationFor(VendorProduct::class)]`
  (`Symfony\Component\Serializer\Attribute`) that redeclares the
  properties with their attributes (`#[Groups(['api'])] public string $name;`).
  It must be in a directory loaded as services and may only declare members
  that exist on the target, or the container fails to compile.

## Denormalizing

- Arrays of objects: `deserialize($json, Item::class.'[]', 'json')` at the top;
  nested ones need a PHPDoc type (`@param list<Item> $items`).
- `AbstractNormalizer::ALLOW_EXTRA_ATTRIBUTES => false` throws on unknown keys
  (ignored by default).
- `DenormalizerInterface::COLLECT_DENORMALIZATION_ERRORS => true` throws one
  `PartialDenormalizationException` with all type errors
  (`getNotNormalizableValueErrors()`, not the deprecated `getErrors()`). With
  `ALLOW_EXTRA_ATTRIBUTES => false`, `DenormalizerInterface::COLLECT_EXTRA_ATTRIBUTES_ERRORS => true`
  adds every unknown key by full path (`getExtraAttributesError()`).
- Strings are cast to `int`/`float`/`bool` only for the `xml` and `csv`
  formats; elsewhere a wrong scalar type throws unless the call context has
  `AbstractObjectNormalizer::ENABLE_TYPE_CONVERSION => true` (ignored in
  `default_context`).
- Custom (de)normalizers read property types with
  `PropertyTypeExtractorInterface::getType()`, a `Symfony\Component\TypeInfo\Type`
  (`symfony-type-info`).
- A custom name converter implements `NameConverterInterface` with the full
  `normalize(string $propertyName, ?string $class = null, ?string $format = null, array $context = [])`
  signature (same for `denormalize()`).

## Named serializers

`framework.serializer.named_serializers.partner_api` takes `name_converter`
(e.g. `'serializer.name_converter.camel_case_to_snake_case'`) and
`default_context` (e.g. `{ allow_extra_attributes: false }`). Inject `#[Target('partnerApi.serializer')] SerializerInterface $serializer`.
An autoconfigured normalizer joins only the default serializer unless tagged
`serializer.normalizer: { serializer: 'partner_api' }` (or a list, or `'*'`).

`framework.profiler.collect_serializer_data` is deprecated: remove it.

## Controllers

- `#[MapRequestPayload] CreateOrder $dto` / `#[MapQueryString] Filters $f`:
  type errors and violations both answer `validationFailedStatusCode` (422, but
  404 for `#[MapQueryString]`). Bodies other than form, JSON and XML (and
  `+json`/`+xml` types) need `acceptFormat:`. Also `validationGroups:`; a list:
  `#[MapRequestPayload(type: Item::class)] array $items` or
  `#[MapRequestPayload] Item ...$items`. `validationGroups:` also takes one
  `Expression` (`args["user"].getType()`; also `request`, `this`) or closure
  (PHP 8.5) `static fn (array $args, Request $request, ?object $controller)`,
  not inside a list; `?UploadedFile` properties receive multipart files.
- An empty body or query string gives a nullable or defaulted argument `null`
  or its default (`mapWhenEmpty: true` denormalizes `[]`); otherwise it is
  mapped as usual.

`#[Serialize]` (`Symfony\Component\HttpKernel\Attribute\Serialize`) on an action or class serializes a non-`Response` result in the
request format (route `format:`/`_format`, default `json`; unsupported: 415),
e.g. `#[Serialize(code: 201, context: ['groups' => ['order:read']])]` on an
action returning an `Order`.

https://symfony.com/doc/8.1/serializer.html
