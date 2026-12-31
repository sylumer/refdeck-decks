---
theme: default
version: 1.0
tags: [http, headers, web, reference]
---

# HTTP Headers Reference

The headers you actually look up — request vs. response, grouped by what they control.

## Request headers

Sent by the client, describing the request or the client itself.

| Header              | Purpose                                                                                            |
| :------------------ | :------------------------------------------------------------------------------------------------- |
| `Host`              | Target hostname (and port) — mandatory in HTTP/1.1, enables name-based virtual hosting             |
| `User-Agent`        | Identifies the client application/OS/engine making the request                                     |
| `Accept`            | Media types the client can handle, e.g. `application/json`                                         |
| `Accept-Language`   | Preferred natural languages, e.g. `en-GB,en;q=0.9`                                                 |
| `Accept-Encoding`   | Compression the client can decode, e.g. `gzip, br`                                                 |
| `Authorization`     | Credentials for the request, e.g. `Bearer <token>` or `Basic <base64>`                             |
| `Cookie`            | Cookies previously set by the server via `Set-Cookie`, sent back on later requests                 |
| `Content-Type`      | Media type of the request body (for requests that have one), e.g. `application/json`               |
| `Content-Length`    | Size of the request body in bytes                                                                  |
| `If-None-Match`     | Conditional request: only proceed if the resource's `ETag` differs (cache revalidation)            |
| `If-Modified-Since` | Conditional request: only proceed if changed since this timestamp                                  |
| `Referer`           | URL of the page that linked to this request (yes, the misspelling is permanent)                    |
| `Origin`            | Scheme+host+port the request originated from — sent on cross-origin requests, used for CORS checks |

## Response headers

Sent by the server, describing the response or instructing the client what to do with it.

| Header                        | Purpose                                                                                                 |
| :---------------------------- | :------------------------------------------------------------------------------------------------------ |
| `Content-Type`                | Media type of the response body, e.g. `text/html; charset=utf-8`                                        |
| `Content-Length`              | Size of the response body in bytes                                                                      |
| `Set-Cookie`                  | Tells the client to store a cookie for later requests                                                   |
| `Location`                    | Redirect target (with a `3xx` status) or the URL of a newly created resource (with `201`)               |
| `ETag`                        | Opaque version identifier for the resource, used for cache revalidation                                 |
| `Last-Modified`               | Timestamp the resource was last changed                                                                 |
| `Cache-Control`               | Caching directives — see below                                                                          |
| `WWW-Authenticate`            | Sent with `401`, tells the client what auth scheme to use                                               |
| `Access-Control-Allow-Origin` | CORS: which origin(s) may read this response                                                            |
| `Vary`                        | Which request headers affect the response, so caches know what to key on (e.g. `Vary: Accept-Encoding`) |
| `Server`                      | Identifies the server software (often stripped/faked for security)                                      |
| `Retry-After`                 | With `429` or `503`, how long to wait before retrying (seconds or an HTTP-date)                         |

## `Cache-Control` directives

Can appear in both requests and responses; combine multiple directives with commas.

| Directive           | Meaning                                                                             |
|:--------------------|:------------------------------------------------------------------------------------|
| `no-cache`          | May be cached, but must revalidate with the origin before reuse (not "don't cache") |
| `no-store`          | Must not be cached at all, anywhere                                                 |
| `private`           | Cacheable only by the end client, not shared/intermediate caches                    |
| `public`            | Cacheable by any cache, including shared ones                                       |
| `max-age=<seconds>` | How long a response stays fresh, counted from when the server generated it          |
| `must-revalidate`   | Once stale, must revalidate before use — don't serve stale on error                 |
| `immutable`         | Content will never change for the life of the URL — skip revalidation entirely      |

## Conditional requests and `ETag`

`ETag` is a hash or version token for a resource's current state. The client stores it, then sends it back on the next request as `If-None-Match`. If it still matches, the server replies `304 Not Modified` with no body — saving bandwidth without giving up freshness the way a long `max-age` would. `Last-Modified` / `If-Modified-Since` is the same idea using a timestamp instead of an opaque token, and is generally treated as the weaker of the two (second-resolution, easy to get wrong across replicas).

## CORS headers at a glance

Cross-Origin Resource Sharing headers govern whether a browser lets a page's script read a response from a different origin. The server opts in; the browser enforces it.

| Header                             | Sent by                     | Purpose                                                                                 |
| :--------------------------------- | :-------------------------- | :-------------------------------------------------------------------------------------- |
| `Origin`                           | Browser (request)           | The requesting page's origin                                                            |
| `Access-Control-Allow-Origin`      | Server (response)           | Origin(s) allowed to read the response, or `*`                                          |
| `Access-Control-Allow-Methods`     | Server (preflight response) | HTTP methods allowed for the actual request                                             |
| `Access-Control-Allow-Headers`     | Server (preflight response) | Request headers the actual request may use                                              |
| `Access-Control-Allow-Credentials` | Server (response)           | Whether cookies/auth may be included (`true`) — incompatible with `*` on `Allow-Origin` |
| `Access-Control-Max-Age`           | Server (preflight response) | How long the browser may cache the preflight result, in seconds                         |

A "preflight" is a browser-issued `OPTIONS` request sent automatically before certain cross-origin requests (custom headers, non-simple methods/content-types), asking permission before the real request goes out.
