---
theme: default
version: 1.0
tags: [jq, json, cli, reference]
plugins: [com.thoughtasylum.callout, com.thoughtasylum.collapse]
---

# jq Syntax Reference

`jq` filters transform JSON into JSON (or text, with `-r`). Filters chain with `|` the same way shell pipes do — each stage's output becomes the next stage's input.

## Basics

| Filter                 | Does                                                                                                    |
| :--------------------- | :------------------------------------------------------------------------------------------------------ |
| `.`                    | Identity — the whole input, pretty-printed                                                              |
| `.name`                | Value of the `name` field                                                                               |
| `.user.name`           | Nested field access                                                                                     |
| `.items[0]`            | First element of an array                                                                               |
| `.items[-1]`           | Last element                                                                                            |
| `.items[2:5]`          | Slice, elements 2 through 4                                                                             |
| `.items[]`             | Stream every element of an array (or every value of an object) — one output per element                 |
| `.["key with spaces"]` | Bracket form for keys that aren't valid identifiers                                                     |
| `.a.b?`                | `?` suppresses the error raised when `.a` is not an object (a `null` or missing `.a` just gives `null`) |
| `keys`                 | Array of an object's keys, sorted                                                                       |
| `[.[]]`                | Array of an object's values                                                                             |
| `length`               | Length of a string/array/object                                                                         |
| `type`                 | `"object"`, `"array"`, `"string"`, `"number"`, `"boolean"`, or `"null"`                                 |

## Piping

Each `|` stage receives the previous stage's output as its input — exactly like a shell pipeline.

```bash
echo '{"users":[{"name":"Ada","age":30},{"name":"Bo","age":17}]}' \
  | jq '.users[] | .name'
```

```
"Ada"
"Bo"
```

## select — filtering a stream

`select(condition)` passes a value through unchanged if `condition` is truthy, drops it otherwise. Almost always used after `[]` to filter a stream of elements.

| Input → filter                                                           | Output             |
| :----------------------------------------------------------------------- | :----------------- |
| `[{"age":30},{"age":17}]` → `.[] \| select(.age >= 18)`                  | `{"age":30}`       |
| `[1,2,3,4,5]` → `.[] \| select(. % 2 == 0)`                              | `2`<br>`4`         |
| `[{"role":"admin"},{"role":"user"}]` → `.[] \| select(.role == "admin")` | `{"role":"admin"}` |

## map — transforming a stream

`map(f)` is shorthand for `[.[] | f]` — apply `f` to every element and collect the results back into an array.

| Input → filter                                        | Output         |
| :---------------------------------------------------- | :------------- |
| `[1,2,3]` → `map(. * 2)`                              | `[2,4,6]`      |
| `[{"name":"Ada"},{"name":"Bo"}]` → `map(.name)`       | `["Ada","Bo"]` |
| `[{"age":30},{"age":17}]` → `map(select(.age >= 18))` | `[{"age":30}]` |

## Object & array construction

```bash
# build a new object from existing fields
echo '{"first":"Ada","last":"Lovelace"}' | jq '{name: (.first + " " + .last)}'
# => {"name":"Ada Lovelace"}

# pull specific fields into a new shape
echo '{"id":1,"name":"Ada","password":"x"}' | jq '{id, name}'
# => {"id":1,"name":"Ada"}

# array of just the values you want
echo '{"a":1,"b":2}' | jq '[.a, .b]'
# => [1,2]
```

`{id, name}` is shorthand for `{id: .id, name: .name}` — bare keys pull the same-named field from the input.

## Common one-liners

```bash
jq '.'                                            # pretty-print
jq -c '.'                                         # compact, one line per object (good for jsonlines)
jq -r '.name'                                     # raw output, no surrounding quotes on strings
jq 'length'                                       # array/object/string length
jq '. | length'                                   # same thing, explicit pipe
jq 'keys'                                         # object's keys, sorted
jq 'sort_by(.age)'                                # sort an array of objects by a field
jq 'group_by(.category)'                          # group an array of objects by a field
jq 'unique'                                       # dedupe (and sort) an array
jq 'add'                                          # sum a numeric array, or flatten+concat an array of arrays
jq -s '.'                                         # slurp: read multiple JSON values into one array
jq -r '.[] | [.id,.name] | @csv'                  # array of objects -> CSV rows
jq 'if .age >= 18 then "adult" else "minor" end'  # classified as “adult” or “minor” based on age
jq '.items | length'                              # count elements in a nested array
jq 'to_entries'                                   # object -> [{key, value}, ...] array
jq 'from_entries'                                 # the reverse of to_entries
jq '..'                                           # recurse: every value at every depth
```

{callout type="tip"}
`-r` matters any time you want the result piped somewhere that expects plain text (a loop, `xargs`, a filename) — without it, string results come back wrapped in JSON quotes.
{/callout}

{collapse label="Worked example: filter + reshape a list of records"}

**Input:**

```json
[
  {"name": "Ada", "age": 30, "dept": "eng"},
  {"name": "Bo", "age": 17, "dept": "eng"},
  {"name": "Cy", "age": 45, "dept": "sales"}
]
```

**Filter:**

```sh
jq '[.[] | select(.dept == "eng" and .age >= 18) | {name, age}]'
```

**Output:**

```json
[
  {"name": "Ada", "age": 30}
]
```

{/collapse}
