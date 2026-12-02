---
name: symfony-http-client
description: Outbound HTTP with symfony/http-client - scoped clients, retries, throttling, RFC 9111 response caching, SSRF protection, MockHttpClient and HAR fixtures in tests. Use whenever a Symfony project calls an external API or fetches a URL, even if the user asks for Guzzle, curl, file_get_contents or a thin vendor SDK.
---

# symfony/http-client

```yaml
framework:
    http_client:
        scoped_clients:
            github.client:
                base_uri: 'https://api.github.com/'
                auth_bearer: '%env(GITHUB_TOKEN)%'
                retry_failed: { max_retries: 3 }
                rate_limiter: github_api   # a framework.rate_limiter limiter; requires symfony/rate-limiter
                caching: true              # CachingHttpClient on the cache.http_client pool
```

- Autowire a scoped client with `#[Target('github.client')]`, or by the
  camelCased full name: `HttpClientInterface $githubClient` (not `$github`).
- A response whose status is never read throws on destruct for 3xx-5xx
  (after redirects): call `getStatusCode()` or read the body, or pass `false`
  to `getContent()`/`toArray()` to handle error statuses yourself.
- Fetching user-supplied URLs: wrap the client in `NoPrivateNetworkHttpClient`
  (blocks private and local IPs, also on redirects).
- `http_version: '3.0'` tries HTTP/3 (with fallback) only in `CurlHttpClient`,
  for `https` URLs without a proxy, with libcurl 7.88+ built with HTTP/3 and
  PHP 8.4+ or symfony/polyfill-php84; otherwise it acts as unset.
- In tests, inject a `MockHttpClient` (with `MockResponse`, `JsonMockResponse`
  or `HarFileResponseFactory`) instead of mocking `HttpClientInterface`; in
  functional tests set `framework.http_client.mock_response_factory` to a
  callable service under `when@test`.

## Response caching

`caching` (on a scoped client or `default_options`) decorates the client with
`CachingHttpClient`, an RFC 9111 cache on a tag-aware pool (`cache_pool`,
default `cache.http_client`). Sub-options: `shared` (default `true`), `max_ttl`
(default `null`, no cap).

- It follows the response's cache headers: only `GET`/`HEAD` without body or
  `Range`, and a response without `max-age`, `s-maxage`, `Expires` or
  `Last-Modified` is revalidated on every request. To cache an API that sends
  no cache headers, wrap the call in a cache pool `get()` instead.
- `shared: true` skips responses to requests with an `Authorization` header
  (`auth_bearer`, `auth_basic`) unless the response is `public`, has
  `s-maxage` or `must-revalidate`, and responses that are `private` or set
  cookies. Use `shared: false` for a client only this app uses.
- A response is stored only once its body has been read entirely.
- `extra.no_cache: true` on a request bypasses the cache.
- Passing an HttpKernel `StoreInterface` to `new CachingHttpClient()` is
  deprecated; pass a `TagAwareCacheInterface`.

https://symfony.com/doc/7.4/http_client.html
