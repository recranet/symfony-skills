---
name: symfony-http-client
description: Outbound HTTP with symfony/http-client - scoped clients, retries, throttling, RFC 9111 response caching, SSRF protection, MockHttpClient and HAR fixtures in tests. Use whenever a Symfony project calls an external API or fetches a URL, even if the user asks for Guzzle, curl, file_get_contents or a thin vendor SDK.
---

# symfony/http-client

- Scoped clients (`framework.http_client.scoped_clients.<name>`) take, besides
  `base_uri` and `auth_bearer`: `retry_failed: { max_retries: 3 }`,
  `rate_limiter: <name of a framework.rate_limiter limiter>` (requires
  symfony/rate-limiter) and `caching: true` (a `CachingHttpClient` on the
  `cache.http_client` pool).
- `framework.http_client` and the `http_client` root key are
  interchangeable (HttpClientBundle, shipped by symfony/http-client); follow
  the project's files.
- Autowire a scoped client with `#[Target('github.client')]`; matching by
  parameter name alone is deprecated.
- Failover: `retry_failed: { base_uris: ['https://b.example.com/'] }` on a
  scoped client retries against these URIs in turn after `base_uri` (one per
  retry, the last repeats; needs `base_uri` and retries enabled), with the
  scope's options on all of them. Standalone, the retryable client must wrap
  the scoping one: `(new RetryableHttpClient(ScopingHttpClient::forBaseUris($client,
  $uris, $opts)))->withOptions(['base_uri' => $uris])`.
- Repeated fields (`?tag=a&tag=b`, several files under one name): pass
  `query` or `body` as a list of single-entry arrays,
  `[['tag' => 'a'], ['tag' => 'b']]`, so allow-list forwarded user input.
- Redirects from `https://` to `http://` are not followed: the 3xx response
  is returned, with the target in `getInfo('redirect_url')`.
- `http_version`: unset negotiates; `'2.0'` forces HTTP/2 with no HTTP/1.1
  fallback; `'3.0'` tries HTTP/3 (with fallback) only in `CurlHttpClient`, for
  `https` URLs without a proxy, with libcurl 7.88+ built with HTTP/3; otherwise
  it acts as unset.
- A response whose status is never read throws on destruct for 3xx-5xx
  (after redirects): call `getStatusCode()` or read the body, or pass `false`
  to `getContent()`/`toArray()` to handle error statuses yourself.
- Fetching user-supplied URLs: wrap the client in `NoPrivateNetworkHttpClient`
  (blocks private and local IPs, also on redirects).
- `max_connect_duration` (seconds; request option, `default_options` or
  scoped client) caps DNS + TCP + TLS setup, unlike idle
  `timeout` and total `max_duration`. On `NativeHttpClient` it is best-effort
  and also lowers the read timeout to that value.
- In tests, inject a `MockHttpClient` (with `MockResponse`, `JsonMockResponse`
  (`Symfony\Component\HttpClient\Response`) or `new HarFileResponseFactory($harPath)`
  (`Symfony\Component\HttpClient\Test`)) instead of mocking `HttpClientInterface`; in
  functional tests set `framework.http_client.mock_response_factory` to a
  callable service under `when@test`: `__invoke(string $method, string $url, array $options): ResponseInterface`. `true` mocks with empty `200`
  responses; a scoped client can set its own value, `false` to stay real.
- A third-party SDK that needs Guzzle: give it
  `new GuzzleHttp\Client(['handler' => new GuzzleHttpHandler($httpClient)])`
  with the injected (scoped) client. Without an argument the handler uses
  `HttpClient::create()`, bypassing framework config, mocks and recording.

## Recording in tests

With `framework.test` on, every client is wrapped in a `RecorderHttpClient`
(`http_client.recorder: false` disables it). It acts only in tests marked
`#[UseRecord]` (`Symfony\Bridge\PhpUnit\Attribute\UseRecord`, needs the
`Symfony\Bridge\PhpUnit\SymfonyExtension` PHPUnit extension): they replay
`<TestClass>/<testMethod>.har` next to the test file, and a request missing
from it fails without reaching the network.

- Record with `SYMFONY_HTTP_RECORDER=missing` (only missing requests) or
  `record` (overwrite all); review and commit the `.har` files.
  `passthrough` makes real requests.
- Requests match by method, URL and body. Credentials (auth headers, cookies,
  token/password/secret fields) are masked; add names with
  `http_client.recorder.redact`, exempt them with
  `http_client.recorder.redact_except`.
- Only responses whose body was read entirely are recorded
  (`getContent(false)` for error responses).

## Response caching

`caching` (on a scoped client or `default_options`) decorates the client with
`CachingHttpClient`, an RFC 9111 cache on a tag-aware pool. As a map, `caching: { cache_pool: ...,
shared: ..., max_ttl: ... }`: `cache_pool` (default `cache.http_client`), `shared` (default `true`), `max_ttl`
(default `86400`; `null` is deprecated).

- It follows the response's cache headers: only `GET`/`HEAD` without body and
  `QUERY` with a non-streamed body (body and `Content-Type` are part of the
  key; a raw string body needs a `Content-Type` header), never with `Range`; a response without `max-age`, `s-maxage`, `Expires` or
  `Last-Modified` is revalidated on every request. To cache an API that sends
  no cache headers, set `extra.cache_policy` on the request (below).
- `shared: true` skips responses to requests with an `Authorization` header
  (`auth_bearer`, `auth_basic`) unless the response is `public`, has
  `s-maxage` or `must-revalidate`, and responses that are `private` or set
  cookies. Use `shared: false` for a client only this app uses.
- A response is stored only once its body has been read entirely.
- `extra.no_cache: true` on a request bypasses the cache.

- Per request, `'extra' => ['cache_policy' => fn (CachePolicy $policy) => $policy->tag('new-products')->expiresAfter(3600)]`
  (`Symfony\Component\HttpClient\CachePolicy`; called positionally as
  `($policy, int $statusCode, array $headers)`, headers as lowercase names to lists of values).
  `tag()` makes it invalidatable with `invalidateTags()` on the `cache_pool`;
  `expiresAfter()` keeps it fresh whatever the headers say, even `no-store`,
  still capped by `max_ttl`.

`$policy->tagFromBody(fn (string $body): array => [...])` derives tags from
the body (needs the default `buffer: true`); on revalidation the
`cache_policy` callable runs again (not `tagFromBody`) and can only add tags.

Namespaces: `GuzzleHttpHandler` (`Symfony\Component\HttpClient`), `HarFileResponseFactory` (`Symfony\Component\HttpClient\Test`).

https://symfony.com/doc/8.2/http_client.html
