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

- Symfony 7.4 runs with DoctrineBundle 2 (ORM 2 or 3, DBAL 3 or 4) or
  DoctrineBundle 3 (PHP 8.4, ORM 3.4+, DBAL 4). Write ORM 3 / DBAL 4 code.
- Mapping is attributes (or XML); annotation and YAML mapping are gone.
- `flush()` and `clear()` take no arguments and act on the whole
  UnitOfWork; `merge()` throws; `Query::iterate()` is `toIterable()`; entity
  aliases (`'App:Product'`) are gone.
- A failed `flush()` rolls back and closes the EntityManager: every later
  call throws "The EntityManager is closed" until
  `ManagerRegistry::resetManager()`. Don't catch and carry on with it.
- PHP 8.4 with ORM 3.4+: set `doctrine.orm.enable_native_lazy_objects: true`
  and remove `auto_generate_proxy_classes`, `proxy_dir` and
  `proxy_namespace` (deprecated in that setup). DoctrineBundle 3 always uses
  native lazy objects and has none of these keys.
- PostgreSQL with DBAL 4: `#[ORM\GeneratedValue]` (AUTO) makes IDENTITY
  columns, not SERIAL/sequences, so on an older schema `make:migration`
  alters the id columns.
- ORM 3.7+: `QueryBuilder::orderBy()`/`addOrderBy()`, `Expr\OrderBy` and
  `#[ORM\OrderBy]` take `\SortDirection::Ascending`/`Descending` (strings
  are deprecated; `findBy()` keeps `'ASC'`), and `Paginator` is deprecated:

  ```php
  use Doctrine\ORM\Tools\Pagination\OffsetPaginator;
  use Doctrine\ORM\Tools\Pagination\Window;

  $page = (new OffsetPaginator())->paginate($qb, Window::fromPageNumberAndSize($pageNumber, 25));
  $page->getTotalCount();
  foreach ($page as $product) {}
  ```

## Entities

```php
use Doctrine\ORM\Mapping as ORM;
use Symfony\Bridge\Doctrine\Types\UuidType;
use Symfony\Component\Uid\Uuid;
use function Symfony\Component\Clock\now;

#[ORM\Id]
#[ORM\Column(type: UuidType::NAME, unique: true)]
private Uuid $id;

#[ORM\Column]
private \DateTimeImmutable $createdAt;

public function __construct()
{
    $this->id = Uuid::v7();
    $this->createdAt = now();
}
```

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
- Test database: `doctrine:migrations:migrate --env=test`, or
  `doctrine:schema:create --env=test` without migrations.
- Inspect data with `bin/console dbal:run-sql 'SELECT ...'`: read-only
  inspection, never for schema or data changes.

## Entity arguments (`#[MapEntity]`)

- `{id}` in the route resolves with `find()`. Any other property needs
  explicit mapping: `#[Route('/product/{slug:product}')]` or
  `#[MapEntity(mapping: ['slug' => 'slug'])]`. Matching every route wildcard
  to entity fields (auto-mapping) is deprecated. With DoctrineBundle 2 set
  `doctrine.orm.controller_resolver.auto_mapping: false`; DoctrineBundle 3
  only allows `false` and deprecates setting it.
- A nullable argument gets `null` instead of a 404; `message:` replaces the
  404 text in dev only.
- Custom lookup: `#[MapEntity(expr: 'repository.findOneBySlug(slug)')]`
  (ExpressionLanguage; `repository`, `request` and route parameters are
  variables). An expression returning a list needs `class:` and an
  `iterable` argument.

## Listeners and validation

- Side effects of persisting go in `#[AsDoctrineListener(event:
  Events::prePersist)]` or `#[AsEntityListener]` services, not lifecycle
  callbacks on the entity. None of them run for bulk DQL or DBAL writes
  (see imports.md).
- `#[UniqueEntity('email')]` is a class-level constraint from the bridge;
  `repositoryMethod:` for a custom lookup.

https://symfony.com/doc/7.4/doctrine.html
