---
theme: default
version: 1.0
tags: [yaml, config, reference]
plugins: [com.thoughtasylum.callout]
---

# YAML Syntax Reference

YAML ("YAML Ain't Markup Language") is a superset of JSON built around indentation and minimal punctuation — great for hand-written config, treacherous for implicit typing. This card covers scalars, block vs. flow style, anchors/aliases, multi-line strings, and the gotchas that tend to bite in practice.

## Scalars

```yaml
string: hello
quoted: "hello world"
number: 42
float: 3.14
boolean: true
nothing: null
also_nothing: ~
```

Unquoted strings are the default. Quote a string when it could otherwise be parsed as a number, boolean, or null (see the gotchas widget below) or when it contains YAML special characters (`: `, `#`, leading `- `, etc.).

## Block style vs. flow style

Block style (indentation-based, most common in config files):

```yaml
fruits:
  - apple
  - banana
  - cherry
person:
  name: Ada
  age: 36
```

Flow style (JSON-like, inline):

```yaml
fruits: [apple, banana, cherry]
person: { name: Ada, age: 36 }
```

Both parse to identical data structures — flow style is just JSON's own syntax, since YAML is a JSON superset. Mixing styles in one document is legal but hurts readability; pick one per section.

{callout type="note" title="Indentation rules"}
Only spaces are allowed for indentation - tabs are a parse error in most YAML implementations. Sibling keys/items must align to the exact same column.
{/callout}

## Multi-line strings: `|` vs `>`

```yaml
literal: |
  Line one.
  Line two.
    Indented line three.

folded: >
  This will be
  folded into
  a single line.

literal_strip: |-
  No trailing newline.

folded_keep: >+
  Keeps all trailing
  blank lines.
```

| Indicator                 | Behaviour                                                                |
| :------------------------ | :----------------------------------------------------------------------- |
| `\|` (literal)            | Preserves line breaks exactly as written                                 |
| `>` (folded)              | Line breaks become spaces (a blank line still becomes a real line break) |
| `-` modifier (e.g. `\|-`) | **Strip** — no trailing newline at all                                   |
| (default)                 | **Clip** — exactly one trailing newline                                  |
| `+` modifier (e.g. `\|+`) | **Keep** — preserve all trailing blank lines                             |

Use `|` for things that must keep their line breaks (scripts, poems, pre-formatted text) and `>` for prose you're wrapping in the source but want read as one paragraph.

## Anchors and aliases

```yaml
defaults: &defaults
  adapter: postgres
  host: localhost

development:
  <<: *defaults
  database: dev_db

test:
  <<: *defaults
  database: test_db
```

| Syntax      | Meaning                                                                                                                     |
| :---------- | :-------------------------------------------------------------------------------------------------------------------------- |
| `&name`     | Defines an **anchor** on this node, giving it a reusable name                                                               |
| `*name`     | An **alias** — reuses the anchored node's value by reference                                                                |
| `<<: *name` | **Merge key** — merges an anchored mapping's keys into the current mapping (can be overridden by keys defined alongside it) |

This is YAML's answer to "don't repeat yourself" in config files — define common values once, reference them everywhere. Note the merge key (`<<`) is a de facto convention from the original YAML 1.1 spec, not part of YAML 1.2 core, but nearly every parser still supports it.

## Comments

```yaml
# A full-line comment
key: value  # An inline comment
```

`#` starts a comment to end of line — unless it's inside a quoted string, where it's just a literal character.

## Common gotchas — try it live

Type a plain (unquoted) scalar below and see how a typical YAML 1.1-flavoured parser (e.g. PyYAML's default loader, or older SnakeYAML) would interpret its type. This is exactly the ambiguity that quoting avoids.

<div id="yamlGotcha" class="refdeck-yg-wrap">
  <div class="refdeck-yg-row">
    <label for="yamlGotchaInput" class="refdeck-yg-label">Unquoted value:</label>
    <input id="yamlGotchaInput" class="refdeck-yg-input" type="text" value="no" spellcheck="false" autocomplete="off" />
  </div>
  <div class="refdeck-yg-result">
    <span class="refdeck-yg-result-label">Parsed as:</span>
    <span id="yamlGotchaType" class="refdeck-yg-badge">boolean</span>
    <span id="yamlGotchaValue" class="refdeck-yg-value">false</span>
  </div>
  <div id="yamlGotchaNote" class="refdeck-yg-note"></div>
  <div class="refdeck-yg-quick">
    <span class="refdeck-yg-quick-label">Try:</span>
    <button type="button" class="refdeck-yg-chip" data-val="no">no</button>
    <button type="button" class="refdeck-yg-chip" data-val="NO">NO</button>
    <button type="button" class="refdeck-yg-chip" data-val="yes">yes</button>
    <button type="button" class="refdeck-yg-chip" data-val="on">on</button>
    <button type="button" class="refdeck-yg-chip" data-val="off">off</button>
    <button type="button" class="refdeck-yg-chip" data-val="null">null</button>
    <button type="button" class="refdeck-yg-chip" data-val="~">~</button>
    <button type="button" class="refdeck-yg-chip" data-val="2026-09-06">2026-09-06</button>
    <button type="button" class="refdeck-yg-chip" data-val="007">007</button>
    <button type="button" class="refdeck-yg-chip" data-val="1_000">1_000</button>
    <button type="button" class="refdeck-yg-chip" data-val="Norway">Norway</button>
    <button type="button" class="refdeck-yg-chip" data-val="hello">hello</button>
  </div>
</div>

<style>
.refdeck-yg-wrap {
  margin: 0.75em 0 1em;
  padding: 0.8em 0.9em;
  border-radius: 8px;
  background: rgba(127, 127, 127, 0.08);
  border: 1px solid rgba(127, 127, 127, 0.18);
}
.refdeck-yg-row {
  display: flex;
  align-items: center;
  gap: 0.6em;
  flex-wrap: wrap;
}
.refdeck-yg-label {
  font-weight: 600;
  white-space: nowrap;
}
.refdeck-yg-input {
  flex: 1;
  min-width: 8em;
  font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
  font-size: 1em;
  padding: 0.35em 0.5em;
  border-radius: 6px;
  border: 1px solid rgba(127, 127, 127, 0.4);
  background: rgba(127, 127, 127, 0.05);
  color: inherit;
}
.refdeck-yg-input:focus {
  outline: 2px solid rgba(127, 127, 127, 0.5);
  outline-offset: 1px;
}
.refdeck-yg-result {
  display: flex;
  align-items: baseline;
  gap: 0.5em;
  margin-top: 0.6em;
  flex-wrap: wrap;
}
.refdeck-yg-result-label {
  opacity: 0.75;
  font-size: 0.9em;
}
.refdeck-yg-badge {
  display: inline-block;
  padding: 0.1em 0.6em;
  border-radius: 999px;
  background: rgba(59, 130, 246, 0.2);
  border: 1px solid rgba(59, 130, 246, 0.5);
  font-weight: 600;
  font-size: 0.9em;
}
.refdeck-yg-value {
  font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
  opacity: 0.9;
}
.refdeck-yg-note {
  margin-top: 0.5em;
  font-size: 0.9em;
  opacity: 0.85;
  min-height: 1.2em;
  line-height: 1.35;
}
.refdeck-yg-quick {
  margin-top: 0.7em;
  display: flex;
  align-items: center;
  gap: 0.4em;
  flex-wrap: wrap;
}
.refdeck-yg-quick-label {
  font-size: 0.85em;
  opacity: 0.7;
  margin-right: 0.2em;
}
.refdeck-yg-chip {
  font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
  font-size: 0.85em;
  padding: 0.2em 0.55em;
  border-radius: 6px;
  border: 1px solid rgba(127, 127, 127, 0.35);
  background: rgba(127, 127, 127, 0.08);
  color: inherit;
  cursor: pointer;
}
.refdeck-yg-chip:hover {
  background: rgba(127, 127, 127, 0.18);
}
</style>

<script>
(function () {
  var input = document.getElementById('yamlGotchaInput');
  var typeEl = document.getElementById('yamlGotchaType');
  var valueEl = document.getElementById('yamlGotchaValue');
  var noteEl = document.getElementById('yamlGotchaNote');
  if (!input) return;

  var BOOL_TRUE = ['yes', 'Yes', 'YES', 'true', 'True', 'TRUE', 'on', 'On', 'ON'];
  var BOOL_FALSE = ['no', 'No', 'NO', 'false', 'False', 'FALSE', 'off', 'Off', 'OFF'];
  var NULLS = ['~', 'null', 'Null', 'NULL', ''];

  function classify(raw) {
    var v = raw;

    if (NULLS.indexOf(v) !== -1) {
      return { type: 'null', value: 'null', note: 'YAML 1.1 treats ~, null, and an empty value as null.' };
    }
    if (BOOL_TRUE.indexOf(v) !== -1) {
      return { type: 'boolean', value: 'true', note: '"' + v + '" is a YAML 1.1 boolean synonym for true — the classic "Norway problem" (the ISO country code NO parses as false).' };
    }
    if (BOOL_FALSE.indexOf(v) !== -1) {
      return { type: 'boolean', value: 'false', note: '"' + v + '" is a YAML 1.1 boolean synonym for false. Quote it ("no") if you mean the literal string.' };
    }
    if (/^[-+]?0[0-7_]+$/.test(v)) {
      var octal = parseInt(v.replace(/_/g, ''), 8);
      return { type: 'integer', value: String(octal), note: 'A leading zero means octal in YAML 1.1. YAML 1.2 reads it as decimal.' };
    }
    if (/^[-+]?(0|[1-9]\d*)$/.test(v) || /^0x[0-9a-fA-F]+$/.test(v)) {
      return { type: 'integer', value: v, note: 'Integer.' };
    }
    if (/^[-+]?(\d+\.\d*|\.\d+)([eE][-+]?\d+)?$/.test(v) || /^[-+]?\.(inf|Inf|INF)$/.test(v) || /^\.(nan|NaN|NAN)$/.test(v)) {
      return { type: 'float', value: v, note: 'Floating-point number.' };
    }
    if (/^\d{4}-\d{2}-\d{2}(T\d{2}:\d{2}:\d{2})?/.test(v)) {
      return { type: 'timestamp', value: v, note: 'ISO 8601 dates are auto-parsed into a date/timestamp type — not a string — unless quoted.' };
    }
    if (/^[1-9][\d_]*$/.test(v) && v.indexOf('_') !== -1) {
      return { type: 'integer', value: v.replace(/_/g, ''), note: 'Underscores in numbers are stripped as digit-group separators by some parsers.' };
    }
    return { type: 'string', value: '"' + v + '"', note: v.toLowerCase() === 'norway' ? 'A plain string here — but "NO" (Norway\'s ISO 3166 country code) parses as boolean false. This is literally called the "Norway problem."' : '' };
  }

  function render() {
    var raw = input.value;
    var result = classify(raw);
    typeEl.textContent = result.type;
    valueEl.textContent = '→ ' + result.value;
    noteEl.textContent = result.note || '';
  }

  input.addEventListener('input', render);

  var chips = document.querySelectorAll('.refdeck-yg-chip');
  for (var i = 0; i < chips.length; i++) {
    chips[i].addEventListener('click', function (e) {
      input.value = e.currentTarget.getAttribute('data-val');
      render();
      input.focus();
    });
  }

  render();
})();
</script>

{callout type="danger" title="The Norway problem"}
Unquoted `NO`, `no`, `No` are parsed as boolean `false` under YAML 1.1 rules (used by PyYAML's default loader, older SnakeYAML, etc.) - which famously broke country-code data using ISO 3166's `NO` for Norway. YAML 1.2 narrowed the boolean set to just `true`/`false`, but many real-world parsers still default to 1.1 behaviour. Quote any value that could be mistaken for a bool, null, or number.
{/callout}

## Quoting cheat sheet

| If the value...                                                            | Do this                             |
| :------------------------------------------------------------------------- | :---------------------------------- |
| Could be read as boolean/null/number                                       | Quote it: `"no"`, `"null"`, `"007"` |
| Looks like a date but should be a string                                   | Quote it: `"2026-09-06"`            |
| Contains `: ` or starts with `- `                                          | Quote it                            |
| Contains special characters (`#`, `&`, `*`, `!`, `\|`, `>`, `%`, backtick) | Prefer quoting                      |
| Is plain, unambiguous text                                                 | Leave unquoted                      |

- Single quotes (`'...'`) treat everything literally except a doubled `''` for an embedded quote.
- Double quotes (`"..."`) support backslash escapes (`\n`, `\t`, `\"`, `\uXXXX`).
