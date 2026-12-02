---
name: symfony-doctrine
description: "Doctrine ORM in Symfony - entities, repositories, migrations, #[MapEntity] entity resolution, Doctrine listeners, UniqueEntity, ORM 3 and DBAL 4 API changes, and memory-safe batch imports. Use for any database or model work in a Symfony project - adding fields, relations, indexes, repositories, migrations, bulk updates or large imports - even if the user only mentions SQL."
---

# Doctrine ORM

Any command or job that loops over many rows (import, backfill, re-sync):
read [references/imports.md](references/imports.md) before writing code. It
holds the house rules: IDs first, `clear()` every iteration, relations
fetched inside the loop, side effects of bulk SQL through sync-routed
messages.

## Versions and ORM 3

- Symfony 8 runs with DoctrineBundle 3: PHP 8.4, ORM 3.4+, DBAL 4.3+.
- Mapping is attributes (or XML); annotation and YAML mapping are gone.
- ORM 3.6+ and DoctrineBundle 3.4+: an entity manager with neither `mappings`
  nor `auto_mapping` (the recipe sets both: remove them) maps every
  `#[Entity]`/`#[MappedSuperclass]` in the `App\` resource scan, so don't
  exclude `src/Entity/`; `auto_discover_entities: true` does the same alongside
  explicit `mappings`.
- `flush()` and `clear()` take no arguments and act on the whole
  UnitOfWork; `merge()` throws; `Query::iterate()` is `toIterable()`; entity
  aliases (`'App:Product'`) are gone.
- A failed `flush()` rolls back and closes the EntityManager: every later
  call throws "The EntityManager is closed" until
  `ManagerRegistry::resetManager()`. Don't catch and carry on with it.
- Proxies are native PHP 8.4 lazy objects: `doctrine.yaml` has no
  `auto_generate_proxy_classes`, `proxy_dir` or `proxy_namespace`, and
  setting `enable_native_lazy_objects` is deprecated.
- PostgreSQL with DBAL 4: `#[ORM\GeneratedValue]` (AUTO) makes IDENTITY
  columns, not SERIAL/sequences, so on an older schema `make:migration`
  alters the id columns.
- ORM 3.7+: `QueryBuilder::orderBy()`/`addOrderBy()`, `Expr\OrderBy` and
  `#[ORM\OrderBy]` take the global enum `\SortDirection::Ascending`/`Descending` (symfony/polyfill-php86) (strings
  are deprecated; `findBy()` keeps `'ASC'`), and `Paginator` is deprecated:
  use `(new OffsetPaginator())->paginate($qb, Window::fromPageNumberAndSize($page, 25))`
  (both in `Doctrine\ORM\Tools\Pagination`); the returned page is iterable and
  has `getTotalCount()`.

## Entities

- IDs: `#[ORM\Id] #[ORM\Column(type: UuidType::NAME, unique: true)] private Uuid $id;`,
  assigned `Uuid::v7()` in the constructor (`Symfony\Bridge\Doctrine\Types\UuidType`,
  `Symfony\Component\Uid\Uuid`).
- Current time through `now()` (or the `ClockInterface` service), never
  `new \DateTimeImmutable()`, so tests can mock it. Date properties are
  `\DateTimeImmutable`, never `\DateTime`. `DatePoint` columns
  (`date_point`, `day_point`, `time_point`): see `symfony-clock`.
- Inject the entity's repository class (a `ServiceEntityRepository`), not
  `$em->getRepository(Product::class)`.
- The connection comes from the `DATABASE_URL` env var; keep
  `serverVersion` in it so DBAL doesn't connect to detect the platform.

## Migrations

- After every mapping change: `make:migration`, review the SQL, then
  `doctrine:migrations:migrate`. Never write a migration by hand or change
  the schema manually; `doctrine:schema:update --force` is for
  throwaway sandboxes only.
- The recipe keeps migrations in `src/Migrations` (`App\Migrations`) as
  autowired services (`enable_service_migrations: true`), so a migration
  can take services in its constructor; older projects use `migrations/`.
- Test database: `doctrine:migrations:migrate --env=test`, or
  `doctrine:schema:create --env=test` without migrations.
- Inspect data with `bin/console dbal:run-sql 'SELECT ...'`: read-only
  inspection, never for schema or data changes.

## Entity arguments (`#[MapEntity]`)

`MapEntity` is `Symfony\Bridge\Doctrine\Attribute\MapEntity`.

- `{id}` in the route resolves with `find()`. Any other property needs
  explicit mapping: `#[Route('/product/{slug:product}')]` or
  `#[MapEntity(mapping: ['slug' => 'slug'])]`; route wildcards are not
  matched to entity fields automatically. Remove
  `doctrine.orm.controller_resolver.auto_mapping`: `true` is a config
  error, `false` is deprecated.
- A nullable argument gets `null` instead of a 404; `message:` replaces the
  404 text in dev only.
- An `array` argument without `expr:` runs `findBy()`:
  `#[MapEntity(class: Post::class)] array $posts` with
  `/posts_by/{author:posts}` (or `mapping:`) gives `[]` instead of a 404.
- Custom lookup: `#[MapEntity(expr: 'repository.findOneBySlug(slug)')]`
  (ExpressionLanguage; `repository`, `request` and route parameters are
  variables). An expression returning a list needs `class:` and an
  `iterable` argument.
- `expr:` also takes a closure (PHP 8.5: closures in attributes):
  `static function (Request $request, PostRepository $repository): ?Post`.
  With `{slug:product}` its request attribute is `product`, not `slug`.
- Console commands resolve entities the same way
  (`#[Argument, MapEntity]`): see `symfony-console`.

## Listeners and validation

- Side effects of persisting go in `#[AsDoctrineListener(event:
  Events::prePersist)]` or `#[AsEntityListener(event: Events::prePersist, entity: Product::class)]`
  services (`Doctrine\Bundle\DoctrineBundle\Attribute`), not lifecycle
  callbacks on the entity. None of them run for bulk DQL or DBAL writes
  (see imports.md). With DoctrineBundle 3.4+, `#[AsDoctrineListener]` takes
  `before:`/`after:` (service ids or classes) to order listeners of the same
  event.
- `#[UniqueEntity('email')]` is a class-level constraint
  (`Symfony\Bridge\Doctrine\Validator\Constraints`);
  `repositoryMethod:` for a custom lookup, required for an array or to-many
  field (otherwise `ConstraintDefinitionException`).
- `#[EntityExists(Product::class)]` on a property holding an id (DTOs,
  payloads) checks that the entity exists; `identifierField:` looks up by
  another field.

Namespaces: `EntityExists` (`Symfony\Bridge\Doctrine\Validator\Constraints`).

https://symfony.com/doc/8.2/doctrine.html
