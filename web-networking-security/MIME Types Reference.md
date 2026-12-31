---
theme: default
version: 1.0
tags: [http, mime, content-type, reference]
plugins: [com.thoughtasylum.callout]
---

# MIME Types Reference

{callout type="note" title="Common MIME Types Only"}
This is a summary of the more common `Content-Type`/`Accept` values mapped to the corresponding file extensions — it is not intended to be a full copy of [the IANA registry](https://www.iana.org/assignments/media-types), which is thousands of entries.
{/callout}

A MIME type is `type/subtype`, optionally followed by parameters like `; charset=utf-8`. The top-level `type` is a broad category; `subtype` narrows it.

## text/*

| MIME type         | Extension(s)                                     |
| :---------------- | :----------------------------------------------- |
| `text/plain`      | `.txt`                                           |
| `text/html`       | `.html`, `.htm`                                  |
| `text/css`        | `.css`                                           |
| `text/csv`        | `.csv`                                           |
| `text/javascript` | `.js`, `.mjs` (legacy: `application/javascript`) |
| `text/markdown`   | `.md`, `.markdown`                               |
| `text/xml`        | `.xml` (see also `application/xml`)              |

## application/*

| MIME type                                                                 | Extension(s)                                               |
| :------------------------------------------------------------------------ | :--------------------------------------------------------- |
| `application/json`                                                        | `.json`                                                    |
| `application/xml`                                                         | `.xml`                                                     |
| `application/pdf`                                                         | `.pdf`                                                     |
| `application/zip`                                                         | `.zip`                                                     |
| `application/gzip`                                                        | `.gz`                                                      |
| `application/x-tar`                                                       | `.tar`                                                     |
| `application/x-7z-compressed`                                             | `.7z`                                                      |
| `application/octet-stream`                                                | *(any/unknown binary)* — generic fallback for "just bytes" |
| `application/x-www-form-urlencoded`                                       | *(form POST bodies, no file extension)*                    |
| `application/vnd.ms-excel`                                                | `.xls`                                                     |
| `application/vnd.openxmlformats-officedocument.spreadsheetml.sheet`       | `.xlsx`                                                    |
| `application/msword`                                                      | `.doc`                                                     |
| `application/vnd.openxmlformats-officedocument.wordprocessingml.document` | `.docx`                                                    |
| `application/wasm`                                                        | `.wasm`                                                    |
| `application/sql`                                                         | `.sql`                                                     |
| `application/x-sh`                                                        | `.sh`                                                      |
| `application/graphql`                                                     | `.graphql`, `.gql`                                         |

## image/*

| MIME type       | Extension(s)    |
| :-------------- | :-------------- |
| `image/jpeg`    | `.jpg`, `.jpeg` |
| `image/png`     | `.png`          |
| `image/gif`     | `.gif`          |
| `image/svg+xml` | `.svg`          |
| `image/webp`    | `.webp`         |
| `image/avif`    | `.avif`         |
| `image/x-icon`  | `.ico`          |
| `image/heic`    | `.heic`         |
| `image/tiff`    | `.tif`, `.tiff` |
| `image/bmp`     | `.bmp`          |

## audio/*

| MIME type    | Extension(s)    |
| :----------- | :-------------- |
| `audio/mpeg` | `.mp3`          |
| `audio/wav`  | `.wav`          |
| `audio/ogg`  | `.ogg`          |
| `audio/aac`  | `.aac`          |
| `audio/flac` | `.flac`         |
| `audio/midi` | `.mid`, `.midi` |
| `audio/webm` | `.weba`         |

## video/*

| MIME type          | Extension(s) |
| :----------------- | :----------- |
| `video/mp4`        | `.mp4`       |
| `video/mpeg`       | `.mpeg`      |
| `video/webm`       | `.webm`      |
| `video/quicktime`  | `.mov`       |
| `video/x-msvideo`  | `.avi`       |
| `video/x-matroska` | `.mkv`       |

## font/*

| MIME type    | Extension(s) |
| :----------- | :----------- |
| `font/woff`  | `.woff`      |
| `font/woff2` | `.woff2`     |
| `font/ttf`   | `.ttf`       |
| `font/otf`   | `.otf`       |

## Notes on the top-level types

- **`text/*`** — content meant to be human-readable as-is, even if the client doesn't understand the subtype. A browser will show raw `text/x-whatever` as plain text rather than downloading it.
- **`application/*`** — everything else structured that isn't naturally text, audio, video, or image; the catch-all for "you need to know the format to do anything useful with this."
- **`multipart/*`** — a body made of multiple parts with their own headers, most commonly `multipart/form-data` for file-upload forms.
- Charset matters for text types: `text/html; charset=utf-8` vs. an unspecified charset can change how a browser decodes non-ASCII bytes — always set it explicitly for text responses.
