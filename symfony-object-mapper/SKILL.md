---
name: symfony-object-mapper
description: "Map objects to objects with symfony/object-mapper - ObjectMapperInterface::map(), #[Map] with target/source/if/transform, condition and transformer services, MapCollection, ObjectMapperAwareInterface, DTO to entity and entity to DTO, updating existing entities. Use whenever Symfony code copies data between DTOs, entities and API resources, instead of hand-written mapping code (fromEntity()/toEntity() methods, property-by-property assignments) or AutoMapper, automapper-plus or other mapping libraries."
---

# symfony/object-mapper

`composer require symfony/object-mapper symfony/property-access`; inject
`Symfony\Component\ObjectMapper\ObjectMapperInterface`. `Map` is in `Symfony\Component\ObjectMapper\Attribute`,
`MapCollection` in `Symfony\Component\ObjectMapper\Transform`. On the source
class, `#[Map(target: Order::class)]` names the target class; on a source
property, `#[Map(target: 'email')]` renames it and
`#[Map(transform: [self::class, 'toCents'])]` converts it (both arguments may
be combined).

## How map() works

- `map($source, Target::class)` builds a new object, `map($source, $existing)`
  updates it in place, `map($source)` uses the source's class-level
  `#[Map(target:)]`. Several class-level targets without `if` throw "Ambiguous
  mapping" unless the target is passed.
- Same-named properties copy implicitly; source properties the target lacks are
  ignored.
- Metadata comes from one side only: the source if its class has any `#[Map]`
  (class or property level), otherwise the target. On the target,
  `#[Map(source: 'product_name')]` names the source property (default: the same
  name), with `#[Map(source: Payload::class)]` on the class; these apply only
  when the source class has no `#[Map]` of its own, unless the pair is
  registered (next bullet).
- In the framework, a class-level `#[Map]` on an autoconfigured class (under a
  service resource path, not an excluded one) registers the pair: with
  `#[Map(source: X::class)]` the class's property mappings also apply when X
  has its own `#[Map]`, and `map($x)` and nested X objects resolve to it.
- A new target is instantiated without its constructor, which is then called
  with source values matched by parameter name; a missing one gets its default
  or `null` (TypeError if not nullable). Mapping into an existing object never
  calls the constructor. A class-level `transform` replaces construction: it
  receives the empty instance and must return the target object.
- Updating an existing object overwrites it with every readable source value,
  `null` included. Uninitialized source properties are skipped, so partial
  update DTOs declare properties without defaults or use
  `#[Map(if: new IsNotNull())]`.
- Without symfony/property-access only public properties are read and written;
  private source properties are skipped silently, and a target property only a
  setter can write throws `LogicException`. The framework's
  `object_mapper` service gets `property_accessor` when the package is
  installed; then getters, setters and adders/removers are used, and target
  properties it can't write are still skipped silently.
- A `BackedEnum` property and a property of its backing type convert in both
  directions; a scalar matching no case throws.
- `#[Serialize(map: OrderOutput::class)]` on a controller maps the result first.

## if and transform

- A callable string (`'strlen'`, `'Foo::bar'`) receives only the value; other
  callables and services receive `($value, object $source, ?object $target)`. In class-level
  conditions the mapped object is `$source` at the top level, but `$value` (with
  the parent as `$source`) when it is nested. `transform:` takes a list to chain
  several.
- Services implement `ConditionCallableInterface` or `TransformCallableInterface`
  (`__invoke(mixed $value, object $source, ?object $target)`, returning `bool` or the value)
  (autoconfigured into the mapper's locators) and are referenced by service id:
  `#[Map(transform: FullNameTransformer::class)]`. A string that is neither a
  callable nor such a service, or an object (closures included) that doesn't
  implement the interface, throws `NoSuchCallableException`.
- `if: new TargetClass(AdminProfile::class)` limits a property to one of the
  source's targets, `new SourceClass(...)` to one of the target's sources; both
  take an array of classes. `new ClassRule(sources: [...], targets: [...])`
  requires both to match, `new ClassRuleList([...])` any of its rules.
- A transformer that maps nested values implements `ObjectMapperAwareInterface`
  (`withObjectMapper(ObjectMapperInterface $objectMapper): static` returns a
  clone holding the mapper) instead of injecting
  `ObjectMapperInterface`; it then gets the mapper running the current `map()`,
  as `MapCollection` does.
- A transformer shared by several properties implements
  `MappingAwareTransformCallableInterface` (`Symfony\Component\ObjectMapper`):
  `__invoke(mixed $value, object $source, ?object $target, ?Map $mapping = null): mixed`;
  the `Map`'s `source`/`target` are the property names being mapped.

## Nested objects and collections

- A nested object is mapped only when its class has a class-level
  `#[Map(target:)]` or a target registered through `#[Map(source:)]` (with
  several, the one matching the target property's type), or when the target
  property is typed with a concrete class declaring `#[Map(source:)]` for it.
  Otherwise the instance itself is assigned: an entity relation lands in the DTO
  as the entity, or fails with a TypeError.
- A nested source object whose class maps to the parent's target class (and
  that the target has no property for) is merged into the same target object.
- Nested targets are lazy ghosts, filled on first access, so nested mapping
  errors surface there, not in `map()`. Cyclic graphs reuse the already mapped
  targets.
- Arrays and iterables are copied as they are. `#[Map(transform: new
  MapCollection())]` maps each item to its class's `#[Map(target:)]`
  (MappingException without one), `new MapCollection(targetClass: Line::class)`
  to that class; both return a plain array with the keys kept.
- For a Doctrine `Collection` property, wrap it:
  `new IterableToArrayCollection(new MapCollection(...))` (`Symfony\Bridge\Doctrine\ObjectMapper\Transform`)
  returns an `ArrayCollection`; or let the property accessor write the array
  through an `addX()`/`removeX()` pair. The items are new objects on every
  `map()`, so updating an existing entity replaces all its children; sync
  children by id by hand.

Namespaces: `TargetClass` (`Symfony\Component\ObjectMapper\Condition`), `ConditionCallableInterface`, `TransformCallableInterface`, `ObjectMapperAwareInterface` (`Symfony\Component\ObjectMapper`), `IsNotNull`, `SourceClass`, `ClassRule`, `ClassRuleList` (`Symfony\Component\ObjectMapper\Condition`).

https://symfony.com/doc/8.2/object_mapper.html
