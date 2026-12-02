---
name: symfony-json-schema
description: "Generate JSON Schema from PHP classes and TypeInfo types with symfony/json-schema - SchemaGeneratorInterface::generate(), generateForParameters() and flatten() for AI/MCP tool inputs, Configuration (OpenAPI dialects, serializer groups, Direction), #[JsonSchemaConstraint], SchemaDocument. Use whenever Symfony code needs a JSON Schema or OpenAPI schema of a DTO, entity or tool method, instead of writing it by hand or adding a third-party generator."
---

# symfony/json-schema

Experimental (no BC promise). FrameworkBundle registers its bundle once installed, no
config: inject `SchemaGeneratorInterface` (standalone: `SchemaGenerator::create()`).
`SchemaGeneratorInterface`, `Configuration`, `Dialect`, `Direction` and `SchemaDocument`
are in `Symfony\Component\JsonSchema`, `JsonSchemaConstraint` in its `Attribute` namespace.
Generates schemas only; it does not validate data.
`composer require symfony/json-schema`; types are TypeInfo `Type::` factories (see symfony-type-info).

- `$generator->generate(Type::object(Book::class), new Configuration(...))` with named
  arguments `dialect:` (`Dialect::jsonSchema202012()` default, `openApi30()`,
  `openApi31()`), `groups:` (serializer groups), `direction:` (`Direction::Input`:
  writable properties only; `Output`: readable only) and `allowExtraAttributes: false`
  (`additionalProperties: false`).
- The result has `getRoot()` (a `$ref`), `getDefinitions()` and is JSON-serializable
  (`toArray()`: root plus `$defs` or `components/schemas`).
- AI/MCP tool input: `generateForParameters((new \ReflectionMethod(SearchBooks::class, '__invoke'))->getParameters())->flatten()`
  gives one property per parameter, with the `@param` text as description
  (phpstan/phpdoc-parser 2).
- Objects always become `$ref` definitions; `flatten()` inlines them (keeps `$ref`
  only for cycles). Tool/LLM schemas need `flatten()`.
- Follows the serializer mapping (groups, `#[SerializedName]`, `#[SerializedPath]`,
  name converter, discriminator map → `anyOf`).
- `required`: public constructor arguments without default and not nullable; with
  `Direction::Output`, properties always initialized. Without a direction, both sides
  are described with `readOnly`/`writeOnly`.
- Date and UID `format` follows the serializer `datetime_format`/`uid_normalization_format`
  (default context or `#[Context]`).
- Validator constraints become keywords; `NotBlank` (unless `allowNull`) and `NotNull`
  also make the property required. Skipped: constraints with a `normalizer` or
  `propertyPath`, non-numeric bounds (`GreaterThan('today')`). `Configuration(validationGroups: [...])`
  selects the groups. `generateForParameters()` ignores Validator constraints.
- `#[JsonSchemaConstraint(description: 'ISO code', pattern: '^[A-Z]{2}$', required: true)]`
  on a property or parameter adds keywords and wins over the Validator mapping.
- OpenAPI document: pass one `new SchemaDocument()` as the third argument of
  every `generate($type, $config, $document)` call (each still returns its schema), then
  `$document->getDefinitions()` for `components/schemas`; one document can't mix JSON
  Schema and OpenAPI dialects (`LogicException`). Names: short class name + config
  suffix (the `Configuration` arguments `definitionPrefix`/`definitionName` override); two shapes on one name throw
  `LogicException`.
- Generics (`Type::generic(Type::object(Envelope::class), Type::object(Book::class))`
  → `Envelope-of.Book`) need `phpstan/phpdoc-parser` and `phpdocumentor/type-resolver`,
  else arguments are ignored. Properties typed with a `Traversable`/`ArrayAccess` class
  are described as arrays.
- Nothing caches generated schemas: cache the array when serving it per request.
- Autoconfigured extensions, each in a namespace named after it under
  `Symfony\Component\JsonSchema` (`ClassSchemaResolver\ClassSchemaResolverInterface`):
  `ClassSchemaResolverInterface::resolve($type, $config, $document, $parent = null): ?array`
  (inline schema for a value object), `PropertySchemaProviderInterface::provide(string $class,
  string $property, $config, $document): ?array`, `PropertySchemaEnricherInterface::enrich(
  PropertySchema $property, $config, $document): PropertySchema`,
  `DefinitionProcessorInterface::process(array $definition, $type, $config, $document, $parent): array`.
  `$type` is `ObjectType|GenericType`, `$parent` a `?DefinitionParent` (`Symfony\Component\JsonSchema`),
  `PropertySchema` is in `\PropertySchemaEnricher`; `null` defers to the
  next one. Custom naming: override the `json_schema.definition_policy` service with a
  `DefinitionPolicy\DefinitionPolicyInterface` (`nameFor($type, $config, $document, $parent = null): string`).

https://symfony.com/doc/8.2/components/json_schema.html
