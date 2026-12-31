---
theme: default
version: 1.0
tags: [macos, spotlight, mdfind, search, reference]
plugins: [com.thoughtasylum.callout, com.thoughtasylum.kbd]
---

# Spotlight Search Operators

Query syntax for the Spotlight search field ({kbd}⌘Space{/kbd}) and its CLI equivalent, `mdfind`. Both search the same underlying metadata index built by `mdimport`.

## Search-field operators

Type these directly into the Spotlight field.

| Operator       | Example                                             | Matches                           |
| :------------- | :-------------------------------------------------- | :-------------------------------- |
| `kind:`        | `kind:pdf`, `kind:image`, `kind:folder`, `kind:app` | Files of a given category         |
| `name:`        | `name:invoice`                                      | Filename contains the term        |
| `date:`        | `date:today`, `date:yesterday`, `date:this week`    | Date-modified falls in that range |
| `kind:` + type | `kind:png`, `kind:zip`, `kind:json`                 | Files of one specific type        |
| `author:`      | `author:"Jane Smith"`                               | Document author metadata          |
| `tag:`         | `tag:important`                                     | Finder tag                        |
| `size:`        | `size:>10mb`                                        | File size (with `>`/`<`)          |

{callout type="note"}
`kind:` takes broad UTI-backed categories (`image`, `movie`, `pdf`, `document`, `presentation`, `app`, `folder`, ...) and many specific types (`png`, `jpeg`, `zip`, `json`). These are type names, not file extensions: `kind:image` matches PNG, JPEG, HEIC and anything else the system considers an image, and `kind:jpeg` finds `.jpg` files too.
{/callout}

## Boolean operators

| Operator                | Effect                                               |
| :---------------------- | :--------------------------------------------------- |
| *(space between terms)* | Implicit AND                                         |
| `OR`                    | Either term matches                                  |
| `-term`                 | Exclude results matching `term`                      |
| `"exact phrase"`        | Match the phrase literally, not each word separately |

```
invoice date:this month -draft
kind:image OR kind:movie vacation
```

## `mdfind` — the CLI equivalent

```bash
mdfind "search terms"                       # same as typing into Spotlight, whole-volume search
mdfind -onlyin ~/Documents "budget"         # restrict to one directory tree
mdfind -name "report.pdf"                   # match by filename only
mdfind -live "meeting notes"                # keep running and report the updated match count
mdfind 'kMDItemFSName == "*.png"'            # raw query-predicate syntax (see below)
```

## Metadata attribute queries (`kMDItem*`)

`mdfind` also accepts a raw NSPredicate-style query against specific metadata attributes — the same attributes `kind:`/`author:`/etc. translate to under the hood. List every attribute a specific file actually has with `mdls /path/to/file`.

| Attribute                                  | Holds                                                      |
| :----------------------------------------- | :--------------------------------------------------------- |
| `kMDItemFSName`                            | Filename                                                   |
| `kMDItemDisplayName`                       | Display name (may differ from filename, e.g. no extension) |
| `kMDItemContentType`                       | The file's UTI (e.g. `public.png`)                         |
| `kMDItemContentTypeTree`                   | The full UTI conformance chain, as an array                |
| `kMDItemAuthors`                           | Document author(s), where the format stores it             |
| `kMDItemContentCreationDate`               | Creation date                                              |
| `kMDItemContentModificationDate`           | Last-modified date                                         |
| `kMDItemUserTags`                          | Finder tags                                                |
| `kMDItemPixelHeight` / `kMDItemPixelWidth` | Image/video dimensions                                     |
| `kMDItemDurationSeconds`                   | Audio/video duration                                       |

```bash
# Raw predicate: filenames ending in .png, modified in the last 7 days
mdfind 'kMDItemFSName == "*.png" && kMDItemContentModificationDate >= $time.today(-7)'

# All PDFs authored by a specific person
mdfind 'kMDItemContentType == "com.adobe.pdf" && kMDItemAuthors == "*Jane Smith*"'
```

{callout type="tip"}
`mdls /path/to/file` dumps every `kMDItem*` attribute Spotlight actually indexed for that one file — the fastest way to find the exact attribute name and value format to query on, rather than guessing.
{/callout}

## Related CLI tools

| Command                    | Purpose                                                  |
| :------------------------- | :------------------------------------------------------- |
| `mdfind`                   | Run a Spotlight query from the shell                     |
| `mdls`                     | Dump all indexed metadata attributes for a specific file |
| `mdimport -t -d2 FILE`     | Debug how a file's metadata would be (re-)imported       |
| `mdutil -s /Volumes/X`     | Check whether Spotlight indexing is on for a volume      |
| `mdutil -i off /Volumes/X` | Disable indexing for a volume                            |
| `mdutil -E /`              | Erase and rebuild the index (last resort — slow)         |

{callout type="warning"}
To keep a folder out of Spotlight, add it under System Settings → Spotlight → Search Privacy, or give its name a `.noindex` suffix — worth checking when a search you expect to find something mysteriously doesn't. The old `.metadata_never_index` marker file no longer works for folders.
{/callout}
