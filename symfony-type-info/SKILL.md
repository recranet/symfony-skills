---
name: symfony-type-info
description: "Build and resolve PHP types with symfony/type-info - Type::list(), Type::dict(), Type::nullable(), Type::generic(), isIdentifiedBy(), accepts(), TypeResolver for property, parameter, return and PHPDoc types, PropertyInfo getType(). Use whenever Symfony code passes a type to JsonStreamer, the Serializer or PropertyInfo, or reads a property's type, instead of parsing ReflectionType or PHPDoc by hand."
---

# symfony/type-info

```php
Type::list(Type::object(Item::class));  // list<Item>
Type::dict(Type::int());                // array<string, int>
Type::array($value, $key);              // value first; also iterable()
Type::generic(Type::object(Page::class), Type::object(Product::class));
Type::collection(Type::object(ArrayCollection::class), $value, $key);
Type::arrayShape(['id' => Type::int(), 'tag' => ['type' => Type::string(), 'optional' => true]]);
Type::objectShape(['id' => Type::int()]); // object{id: int}, always sealed
```

- Gone: `isA()`/`is()` (now `isIdentifiedBy()`/`isSatisfiedBy()`),
  `getBaseType()`/`asNonNullable()` (`getWrappedType()`) and `__call()`
  forwarding: unwrap a `NullableType` before `getCollectionValueType()`.
- `isIdentifiedBy(TypeIdentifier::INT, Foo::class)` is true when any part
  matches: a union member (intersection: all members), the type a nullable or
  collection wraps (`list<int>` is `array`, not `int`), a parent class or
  interface.
- `accepts($value)` checks array items too; `isNullable()` is true for `mixed`.
- `getMismatches($value)` → `TypeMismatch[]` (`path` `[tags][1]`,
  `expectedType`, `actualType` null = missing); slower: only after
  `accepts()` fails.
- `map(fn (Type $t): Type => ...)` rebuilds a type bottom-up.

## Resolving

- Inject `TypeResolverInterface` (`type_info.resolver`), else
  `TypeResolver::create()` (both in `Symfony\Component\TypeInfo\TypeResolver`). `resolve()` takes a `\ReflectionProperty`,
  `\ReflectionParameter`, `\ReflectionMethod` (return type) or a string
  (`'array{id: int}'`).
- PHPDoc (`@var`, `@param`, `@return`, shapes, `@template`, `@phpstan-type`)
  needs `phpstan/phpdoc-parser`; without it the native type (`array`) comes
  back silently and strings throw `UnsupportedException`.
- An override without PHPDoc inherits the parent's if the native types match
  (else the native type, silently). A member declared only in a generic parent
  gets the child's `@extends` type for `T` only via PropertyInfo or
  `resolve($r, (new TypeContextFactory())->createFromClassName(Child::class, Parent::class))`
  (`Symfony\Component\TypeInfo\TypeContext`);
  else `T` stays a `TemplateType`.
- `type_info.aliases` (`Money: int`; `framework.type_info` is an alias) adds
  global aliases.

## PropertyInfo

`getType($class, $property)` (extractors' `getTypeFromConstructor()`) returns a
TypeInfo `?Type`; a custom `PropertyTypeExtractorInterface` implements `getType()`.

Namespaces: `Type` (`Symfony\Component\TypeInfo`), its subclasses `BuiltinType`, `ObjectType`, `GenericType`, `CollectionType`, `NullableType`, `UnionType`, `TemplateType`, ... (`Symfony\Component\TypeInfo\Type`).

https://symfony.com/doc/8.2/components/type_info.html
