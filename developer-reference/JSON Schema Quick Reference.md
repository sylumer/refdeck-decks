---
theme: default
version: 1.0
tags: [json, json-schema, validation, reference]
plugins: [com.thoughtasylum.callout]
---

# JSON Schema Quick Reference

The keywords you reach for to describe and validate JSON documents.

*Assumes Draft 2020-12 semantics (current), and notes where older drafts differ.*

## Type keywords

```json
{ "type": "string" }
{ "type": "integer" }
{ "type": "number" }
{ "type": "boolean" }
{ "type": "object" }
{ "type": "array" }
{ "type": "null" }
{ "type": ["string", "null"] }
```

| Type      | Notes                                                        |
| :-------- | :----------------------------------------------------------- |
| `string`  | Any text                                                     |
| `integer` | A JSON number with no fractional part (`5`, `5.0` both pass) |
| `number`  | Any JSON number, integer or float                            |
| `boolean` | `true` / `false` only                                        |
| `object`  | JSON object                                                  |
| `array`   | JSON array                                                   |
| `null`    | Literal `null`                                               |

`type` accepts an array to allow more than one type, e.g. `["string", "null"]` for a nullable string.

## Object validation

```json
{
  "type": "object",
  "properties": {
    "id": { "type": "integer" },
    "name": { "type": "string" },
    "email": { "type": "string", "format": "email" }
  },
  "required": ["id", "name"],
  "additionalProperties": false
}
```

| Keyword                           | Meaning                                                                                                                                       |
|:----------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------|
| `properties`                      | Schema for each named key, if present                                                                                                         |
| `required`                        | Array of key names that **must** be present                                                                                                   |
| `additionalProperties`            | `false` rejects keys matched by neither `properties` nor `patternProperties`; a schema validates them instead; omitted/`true` allows anything |
| `patternProperties`               | Schema applied to keys matching a regex, e.g. `{"^S_": {...}}`                                                                                |
| `minProperties` / `maxProperties` | Bounds on the number of keys                                                                                                                  |

{callout type="warning" title="'additionalProperties' defaults to true"}
Forgetting `"additionalProperties": false` means extra, unexpected keys silently pass validation - a common source of "why did this garbage data get through" bugs.
{/callout}

## String, number, and array constraints
| Keyword                                 | Applies to     | Meaning                                                                                                                          |
| :-------------------------------------- | :------------- | :------------------------------------------------------------------------------------------------------------------------------- |
| `minLength` / `maxLength`               | string         | Character count bounds                                                                                                           |
| `pattern`                               | string         | Must match this regex (ECMA-262 syntax)                                                                                          |
| `format`                                | string         | Semantic hint, e.g. `email`, `date-time`, `uri`, `uuid`, `ipv4` — **advisory only** unless the validator opts in to enforcing it |
| `minimum` / `maximum`                   | number/integer | Inclusive bounds                                                                                                                 |
| `exclusiveMinimum` / `exclusiveMaximum` | number/integer | Exclusive bounds                                                                                                                 |
| `multipleOf`                            | number/integer | Must be evenly divisible by this value                                                                                           |
| `minItems` / `maxItems`                 | array          | Element count bounds                                                                                                             |
| `uniqueItems`                           | array          | `true` rejects duplicate elements                                                                                                |
| `items`                                 | array          | Schema every element must satisfy                                                                                                |
| `enum`                                  | any            | Value must be exactly one of the listed values (any JSON type)                                                                   |
| `const`                                 | any            | Value must exactly equal this one literal                                                                                        |

```json
{ "type": "string", "pattern": "^[A-Z]{2}\\d{4}$" }
{ "type": "string", "format": "date-time" }
{ "type": "string", "enum": ["draft", "published", "archived"] }
{ "type": "array", "items": { "type": "integer" }, "uniqueItems": true }
```

{callout type="note" title="format is not validated by default"}
Most validators treat `format` as documentation, not a check, unless you enable a "format assertion" vocabulary/option. Don't rely on `format: "email"` alone to reject bad input - pair it with `pattern` if you need it enforced.
{/callout}

## Composition: allOf / anyOf / oneOf / not

| Keyword | Passes when                                               |
| :------ | :-------------------------------------------------------- |
| `allOf` | The instance validates against **every** subschema        |
| `anyOf` | The instance validates against **at least one** subschema |
| `oneOf` | The instance validates against **exactly one** subschema  |
| `not`   | The instance does **not** validate against the subschema  |

```json
{
  "oneOf": [
    { "type": "string" },
    { "type": "number" }
  ]
}
```

`allOf` is typically used to merge/extend schemas (mixing in a shared base). `oneOf` is stricter than `anyOf` — a value matching two branches of a `oneOf` fails validation, which is a common gotcha when branches aren't mutually exclusive.
## `$ref` and reuse

```json
{
  "$defs": {
    "address": {
      "type": "object",
      "properties": {
        "street": { "type": "string" },
        "city": { "type": "string" }
      }
    }
  },
  "type": "object",
  "properties": {
    "billingAddress": { "$ref": "#/$defs/address" },
    "shippingAddress": { "$ref": "#/$defs/address" }
  }
}
```

| Keyword   | Meaning                                                                                                                            |
|:----------|:-----------------------------------------------------------------------------------------------------------------------------------|
| `$ref`    | Apply the schema found at the given URI/JSON Pointer here. In 2020-12, sibling keywords apply too; draft 7 and earlier ignore them |
| `$defs`   | Conventional home for reusable subschemas referenced by `$ref` (was `definitions` pre-2019-09)                                     |
| `$id`     | Sets the base URI for resolving relative `$ref`s in this (sub)schema                                                               |
| `$schema` | Declares which JSON Schema draft this document uses                                                                                |

`#/$defs/address` means: from the document root (`#`), go to `$defs`, then `address` — a JSON Pointer. `$ref` can also point to another file or URL entirely for cross-document reuse.

{callout type="tip" title="Draft differences"}
`required` lived inside each property in Draft 3, moved to a sibling array in Draft 4+. `definitions` was renamed `$defs` in 2019-09. If a schema looks subtly wrong, check which `$schema` draft it declares.
{/callout}
