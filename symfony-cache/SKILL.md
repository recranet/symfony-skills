---
name: symfony-cache
description: Cache expensive work with symfony/cache - pools, cache contracts, stampede protection, tags, sub-namespaces, Redis/Valkey/Memcached/APCu backends. Use for any caching task in a Symfony project, even if the user asks for a direct Redis or Memcached client.
---

# symfony/cache

- Use `Symfony\Contracts\Cache\CacheInterface::get($key, fn (ItemInterface $item) => ...)`
  (compute on miss, with stampede protection) rather than PSR-6
  `getItem()`/`save()`. `ItemInterface` is in the same namespace
  (`$item->expiresAfter()`, `$item->tag([...])`).
- Keys must not contain `{}()/\@:`; `"rate:$from"` throws. Use `.` or `_`.
- A pool whose adapter is e.g. `cache.adapter.redis` and that has no
  `provider` uses `framework.cache.default_redis_provider` (likewise
  `default_valkey_provider`, `default_memcached_provider`;
  `cache.adapter.doctrine_dbal` uses `default_doctrine_dbal_provider`, default
  `database_connection`).
- Filesystem pools default to `%kernel.share_dir%/pools/app`. The share dir is
  `APP_SHARE_DIR` (the recipe sets `var/share`), or the cache dir when that is
  unset; point it at a shared mount when several servers must see the same pool.
- Schedule `cache:pool:prune`: filesystem, PDO and DBAL pools never remove
  expired items on their own.

## Named pools

- Declare under `framework.cache.pools.<name>` with `adapter`, `tags`,
  `default_lifetime`.
- Autowire with `#[Target('app.product.cache')]`, or by the camelCased full
  pool name: `TagAwareCacheInterface $appProductCache` (not `$productCache`).
- `invalidateTags()` needs `tags: true` and the `Symfony\Contracts\Cache\TagAwareCacheInterface` type.
  Plain `cache.adapter.redis` + `tags: true` gives the generic
  `TagAwareAdapter`. `cache.adapter.redis_tag_aware` and
  `cache.adapter.valkey_tag_aware` store tags natively; they need Redis
  `maxmemory-policy` `noeviction` or `volatile-*`.
- `early_expiration_message_bus: messenger.default_bus` on a pool serves the
  stale value while a worker recomputes it, only when
  `Symfony\Component\Cache\Messenger\EarlyExpirationMessage` is routed to an
  async transport and the callback is an invokable service or `[$service, 'method']`, the service
  tagged `container.reversible` so the worker can fetch it (a closure is
  recomputed inline). It is silently ignored on the native `*_tag_aware`
  adapters.

## Sub-namespaces

`cache.app` and every configured pool also implement `NamespacedPoolInterface`,
whose only method is `withSubNamespace(): static`; type the injected pool
`Symfony\Contracts\Cache\NamespacedPoolInterface` (or the concrete pool) to call it (`$this->cache->withSubNamespace('v1-user-'.$id)->get(...)`). There is no
"clear namespace": invalidate by changing the namespace, e.g. bumping a version
prefix.

## Deprecations

- `CouchbaseBucketAdapter` is deprecated; use `CouchbaseCollectionAdapter`.

https://symfony.com/doc/7.4/cache.html
