---
name: symfony-cache
description: Cache expensive work with symfony/cache - pools, cache contracts, stampede protection, tags, sub-namespaces, Redis/Valkey/Memcached/APCu/MongoDB backends. Use for any caching task in a Symfony project, even if the user asks for a direct Redis or Memcached client.
---

# symfony/cache

- Use `CacheInterface::get($key, $callback)` (compute on miss, with stampede
  protection) rather than PSR-6 `getItem()`/`save()`.
- Keys must not contain `{}()/\@:`; `"rate:$from"` throws. Use `.` or `_`.
- A pool whose adapter is e.g. `cache.adapter.redis` and that has no
  `provider` uses `framework.cache.default_redis_provider` (likewise
  `default_valkey_provider`, `default_memcached_provider`,
  `default_mongodb_provider`;
  `cache.adapter.doctrine_dbal` uses `default_doctrine_dbal_provider`, default
  `database_connection`).
- `framework.cache` is an alias of the `cache` root key (CacheBundle, shipped
  by symfony/cache).
- A computed value that could not be stored is still returned; pass a 4th
  `$metadata` argument to `get()` and check
  `isset($metadata[ItemInterface::METADATA_SAVE_FAILED])` to log it.
- Filesystem pools default to `%kernel.share_dir%/pools/app`. The share dir is
  `APP_SHARE_DIR` (the recipe sets `var/share`), or the cache dir when that is
  unset; point it at a shared mount when several servers must see the same pool.
- Schedule `cache:pool:prune`: filesystem, PDO and DBAL pools never remove
  expired items on their own; on Redis tag-aware pools it removes stale tag sets.

## Backend from a DSN

```yaml
framework:
    cache:
        default_provider: '%env(APP_CACHE_DSN)%'   # instead of `app:`; adapter deduced from the DSN
        pools:
            app.catalog.cache:
                provider: '%env(CATALOG_CACHE_DSN)%' # no `adapter`: deduced too
```

A DSN-deduced pool with `tags: true` gets the generic `TagAwareAdapter`; set
the `*_tag_aware` adapter explicitly for native tags.

Outside a pool, `AbstractAdapter::createAdapter($connection, $namespace)` builds
the adapter for a connection: `AbstractAdapter::createConnection($dsn)` or an
existing `\Redis`, `\PDO`, ... instance.

## Named pools

```yaml
framework:
    cache:
        pools:
            app.product.cache:
                adapter: cache.adapter.redis_tag_aware
                tags: true
                default_lifetime: 3600
```

- Autowire with `#[Target('app.product.cache')]`; matching by parameter name
  alone is deprecated.
- `invalidateTags()` needs `tags: true` and the `TagAwareCacheInterface` type.
  Plain `cache.adapter.redis` + `tags: true` gives the generic
  `TagAwareAdapter`. `cache.adapter.redis_tag_aware`,
  `cache.adapter.valkey_tag_aware`, `cache.adapter.pdo_tag_aware` and
  `cache.adapter.mongodb_tag_aware` store tags natively; the Redis/Valkey ones
  need Redis `maxmemory-policy` `noeviction` or `volatile-*`.
- `early_expiration_message_bus: messenger.default_bus` on a pool serves the
  stale value while a worker recomputes it, only when
  `Symfony\Component\Cache\Messenger\EarlyExpirationMessage` is routed to an
  async transport and the callback is a service callable (a closure is
  recomputed inline). It is silently ignored on the native `*_tag_aware`
  adapters.

## Sub-namespaces

`cache.app` and every configured pool also implement `NamespacedPoolInterface`,
whose only method is `withSubNamespace(): static`; call it on the injected
pool. There is no "clear namespace": invalidate by changing the namespace.

```php
$userCache = $this->cache->withSubNamespace(sprintf('v1-user-%d', $user->getId()));
$userCache->get('dashboard', fn (ItemInterface $item): array => $this->build($user));
```

https://symfony.com/doc/8.2/cache.html
