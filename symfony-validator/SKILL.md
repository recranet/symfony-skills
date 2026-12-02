---
name: symfony-validator
description: "Validate data with symfony/validator - constraint attributes, custom constraints and validators, groups and group sequences, #[ExtendsValidationFor]. Use whenever a Symfony task validates user input, DTOs, entities or payloads, instead of hand-rolled checks or respect/validation."
---

# symfony/validator

- Pass constraint options as named arguments. An options array
  (`#[Assert\Length(['min' => 2])]`) throws, and so does a list of choices
  as the first argument: `#[Assert\Choice(choices: ['a', 'b'])]`, not
  `Choice(['a', 'b'])`. In YAML/XML mappings name the option of a list value
  (`- Callback: { callback: [App\Foo, check] }`).
- `#[Assert\Url]` requires a TLD by default; `requireTld: false` accepts
  `http://localhost`.
- Lesser-known built-ins: `WordCount`, `Week`, `Charset`, `MacAddress`,
  `Yaml`, `Twig` (Twig bridge),
  `Unique(fields: [...])`, `When` (expression or closure, with `otherwise:`),
  `Video` (needs the `ffprobe` binary and symfony/process), `Xml`
  (`schemaPath:` for an XSD).
- On an SVG, `Image` reads the size from `width`/`height` or `viewBox` and
  checks only the ratio and `allow*` options; width, height and pixel limits
  are ignored, and `detectCorrupted` (GD) rejects every SVG.
- Relative date strings in comparison and `Range` constraints: see
  symfony-clock. `#[UniqueEntity]`: see symfony-doctrine.
- `#[MapRequestPayload]`/`#[MapQueryString]` validate the mapped DTO; see
  symfony-serializer.
- A class-level `#[Assert\GroupSequence]` cascades `#[Assert\Valid]` objects
  only in the `Default` group: their constraints in the sequence groups never
  run.
- `#[Assert\Valid(groups: [...])]` validates the nested object in only those
  groups, even when `Default` is validated too.
- `framework.validation.cache` is deprecated and has no effect: remove it.

## Custom constraint

```php
use Symfony\Component\Validator\Constraint;

#[\Attribute(\Attribute::TARGET_PROPERTY)]
final class AllowedCountry extends Constraint
{
    public function __construct(
        public array $countries,
        public string $message = 'Country "{{ value }}" is not allowed.',
        ?array $groups = null,
        mixed $payload = null,
    ) {
        parent::__construct(null, $groups, $payload);
    }
}
```

- Options are constructor properties; a required option is a constructor
  argument without default. A `Composite` subclass must assign the property its
  `getCompositeOption()` names before `parent::__construct()` (promote it).
- The validator extends `ConstraintValidator` and implements `validate()`;
  overriding `initialize()` is deprecated. In a `ConstraintValidatorTestCase`
  call `$this->validate($value, $constraint)`, not `$this->validator->validate()`.
  A class implementing `ConstraintValidatorInterface` directly implements
  `validateInContext($value, $constraint, $context)`.

## Constraints for a class you can't edit

```php
use Symfony\Component\Validator\Attribute\ExtendsValidationFor;

#[ExtendsValidationFor(Product::class)]
abstract class ProductValidation
{
    #[Assert\Length(min: 10, groups: ['app'])]
    public string $name = '';
}
```

The constraints are added to `Product` as if declared there. Every property and
method must be declared on the target itself, not inherited (`MappingException`
otherwise). The class is found by service autoconfiguration, so it must be in a
path the service loader scans and does not exclude.

https://symfony.com/doc/8.1/validation.html
