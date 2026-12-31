---
theme: default
version: 1.0
tags: [curl, cli, http, reference]
plugins: [com.thoughtasylum.callout]
---

# curl Quick Reference

Common `curl` flags for working with web APIs.

## Common flags

| Flag               | Long form            | Does                                                                                                    |
| :----------------- | :------------------- | :------------------------------------------------------------------------------------------------------ |
| `-X`               | `--request`          | HTTP method (`GET` is the default; implied by `-d`/`-F` as `POST`)                                      |
| `-H`               | `--header`           | Add a request header (repeatable)                                                                       |
| `-d`               | `--data`             | Send data in the request body (implies `POST`; sends `Content-Type: application/x-www-form-urlencoded`) |
| `--data-urlencode` |                      | Like `-d`, but URL-encodes the value first                                                              |
| `-F`               | `--form`             | Send `multipart/form-data` (for file uploads and form fields)                                           |
| `-L`               | `--location`         | Follow redirects (curl does **not** follow them by default)                                             |
| `-I`               | `--head`             | Fetch headers only (`HEAD` request), no body                                                            |
| `-i`               | `--include`          | Include response headers in the output, alongside the body                                              |
| `-o`               | `--output FILE`      | Write the response body to a named file                                                                 |
| `-O`               | `--remote-name`      | Write to a file named after the URL's last path segment                                                 |
| `-s`               | `--silent`           | Suppress the progress meter                                                                             |
| `-v`               | `--verbose`          | Show the full request/response exchange, including headers                                              |
| `-k`               | `--insecure`         | Skip TLS certificate verification (never use against anything but a known dev/test host)                |
| `-u`               | `--user USER:PASS`   | HTTP Basic auth                                                                                         |
| `-b`               | `--cookie`           | Send a cookie (`name=value`, or a filename to read cookies from)                                        |
| `-c`               | `--cookie-jar FILE`  | Save response cookies to a file                                                                         |
| `-w`               | `--write-out FORMAT` | Print extra info after the transfer (e.g. `%{http_code}`)                                               |
| `--fail`           |                      | Exit non-zero on HTTP 4xx/5xx instead of printing the error body as success                             |
| `-A`               | `--user-agent`       | Override the `User-Agent` header                                                                        |
| `-m`               | `--max-time SECONDS` | Abort the whole operation after this many seconds                                                       |

## GET requests

```bash
curl https://api.example.com/users
curl -s https://api.example.com/users | jq .          # -s to drop the noisy progress meter first
curl -i https://api.example.com/users                  # show response headers too
curl -L https://example.com/                            # follow a redirect chain
```

## Sending data

```bash
# JSON body
curl -X POST https://api.example.com/users \
  -H "Content-Type: application/json" \
  -d '{"name":"Ada"}'

# form-encoded body (default content-type when using plain -d)
curl -X POST https://api.example.com/login -d "user=ada&pass=hunter2"

# multipart form with a file upload
curl -X POST https://api.example.com/upload -F "file=@report.pdf" -F "title=Q3 Report"

# read the body from a file instead of inline
curl -X POST https://api.example.com/users -H "Content-Type: application/json" -d @payload.json
```

{callout type="note"}
`-d` alone sends `POST`; combine with `-X GET` if a body needs to go on a `GET` request (unusual, but some APIs expect it). `-G` turns `-d` fields into a query string instead of a body.
{/callout}

## Authentication

```bash
curl -u ada:hunter2 https://api.example.com/private              # HTTP Basic
curl -H "Authorization: Bearer $TOKEN" https://api.example.com/private   # bearer token
curl --cacert ca.pem https://internal.example.com/                # trust a custom CA instead of -k
```

## Cookies

```bash
curl -c cookies.txt https://example.com/login -d "user=ada&pass=hunter2"   # save cookies set by the response
curl -b cookies.txt https://example.com/dashboard                           # send them back on the next request
curl -b "session=abc123" https://example.com/dashboard                      # or set one directly
```

## Downloading & inspecting

```bash
curl -O https://example.com/archive.tar.gz         # save as archive.tar.gz
curl -o out.json https://api.example.com/data       # save under a chosen name
curl -I https://example.com/                         # headers only, no body
curl -sw "%{http_code}\n" -o /dev/null https://example.com/   # just the status code
curl -v https://example.com/ 2>&1 | grep '^>'         # only the request lines from verbose output
```

## Troubleshooting

### Common gotchas
- No `-L`: curl does not follow redirects by default - a 301/302 response prints as-is unless you add `-L`.
- `-d` sends `Content-Type: application/x-www-form-urlencoded` unless told otherwise: for a JSON API add `-H "Content-Type: application/json"`, or the server may reject/misparse the body.
- Shell quoting: wrap JSON bodies in single quotes on macOS/Linux shells so double quotes inside the JSON survive; on Windows cmd.exe the quoting rules would invert.
- `--fail` (or `-f`) is worth adding to scripts: without it, a 404/500 response still exits 0 and prints the error page as if it were normal output.
- `-k` disables certificate verification entirely - fine for a throwaway local dev cert, never for anything that touches real traffic.
