---
theme: default
version: 1.0
tags: [security, networking, url, reference]
plugins: [com.thoughtasylum.callout]
---

# URL Percent-Encoding

Which characters in a URL need escaping, why, and the query-string `+`-vs-`%20` gotcha that trips almost everyone up at least once. Based on RFC 3986.

## Reserved vs unreserved characters

RFC 3986 splits ASCII into two buckets:

- **Unreserved** — always safe, literal, never need encoding: `A–Z`, `a–z`, `0–9`, and `- _ . ~`
- **Reserved** — have special meaning as URL *delimiters* (separating scheme, host, path, query, fragment). They can appear literally where their delimiter meaning is intended, but must be percent-encoded when they appear as *data* inside a component, otherwise the parser reads them as structure, not content.

| Reserved character                          | Delimiter role                                | Encoded form                                                      |
| :------------------------------------------ | :-------------------------------------------- | :---------------------------------------------------------------- |
| `:`                                         | scheme/port separator                         | `%3A`                                                             |
| `/`                                         | path segment separator                        | `%2F`                                                             |
| `?`                                         | starts the query string                       | `%3F`                                                             |
| `#`                                         | starts the fragment                           | `%23`                                                             |
| `[` `]`                                     | IPv6 host literal brackets                    | `%5B` `%5D`                                                       |
| `@`                                         | userinfo separator                            | `%40`                                                             |
| `!` `$` `&` `'` `(` `)` `*` `+` `,` `;` `=` | sub-delimiters (query param separators, etc.) | `%21` `%24` `%26` `%27` `%28` `%29` `%2A` `%2B` `%2C` `%3B` `%3D` |

Everything outside both buckets — spaces, non-ASCII characters, control characters, and anything else — must always be percent-encoded.

## How percent-encoding works

Each byte that needs escaping is written as `%` followed by its two-digit uppercase hex value. Non-ASCII text is first encoded as UTF-8 bytes, then each byte is percent-encoded individually:

```
"café"                           → UTF-8 bytes: 63 61 66 C3 A9
                                 →  percent-encoded: caf%C3%A9

" "   (space, 0x20)              → %20
"?"   (0x3F)                     → %3F
"日"  (U+65E5, UTF-8: E6 97 A5)   →  %E6%97%A5
```

## `+` vs `%20` for spaces

Both represent a space, but only in specific contexts — mixing them up is the single most common percent-encoding mistake:

- **`%20`** is the correct percent-encoding for a space *anywhere* in a URL — path, query, or fragment.
- **`+`** means space *only* inside a query string's `application/x-www-form-urlencoded` content (the format HTML forms use for `GET` query strings and `POST` bodies) — a convention from that encoding, not from RFC 3986 itself. A literal `+` in that context must itself be encoded as `%2B` to avoid being read as a space.

{callout type="danger" title="Don't use + in a path"}
`/search+results` in a URL *path* is a literal plus sign, not "search results" — `+`-as-space only applies inside query strings encoded as form data. Use `%20` in the path.
{/callout}

```
https://example.com/search?q=hello+world      → query "q" decodes to "hello world"
https://example.com/hello+world               → path segment "hello+world" (literal +)
https://example.com/search?q=hello%20world    → also decodes to "hello world" — always correct
```

## Common mistakes

{callout type="warning" title="Double encoding"}
Encoding an already-encoded URL turns `%20` into `%2520` (the `%` itself gets encoded to `%25`). Only encode raw, unencoded data — never re-encode a string that might already be a URL.
{/callout}

{callout type="warning" title="Encoding reserved characters that are meant as delimiters"}
Encoding a `/` in a path when it's meant to separate segments (`%2Fetc%2Fpasswd` instead of `/etc/passwd`) changes the parsed structure, not just the appearance — some servers reject or mis-route it entirely.
{/callout}

{callout type="note" title="Encode components, not whole URLs"}
`encodeURIComponent()` (or your language's equivalent) is for encoding a single *value* going into a URL — a query parameter, a path segment. Applying it to an entire URL string encodes the `:`, `/`, and `?` that need to stay literal for the URL to parse at all. Use `encodeURI()` (or build the URL from parts) for a whole-URL string instead.
{/callout}
