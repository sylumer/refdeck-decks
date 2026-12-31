---
theme: default
version: 1.0
tags: [dev, semver, versioning, reference]
plugins: [com.thoughtasylum.callout]
---

# Semver Quick Reference

Semantic Versioning ([semver.org](https://semver.org) 2.0.0): what MAJOR.MINOR.PATCH actually promises, pre-release/build metadata syntax, precedence rules, and the range syntax most package managers (`npm`, `cargo`, `composer`) build on top of it.

## The three numbers

`MAJOR.MINOR.PATCH` — e.g. `2.14.3`

| Bump                            | When                                  | Promise to consumers                 |
| :------------------------------ | :------------------------------------ | :----------------------------------- |
| **MAJOR** (`2.x.x` → `3.0.0`)   | Any breaking/incompatible API change  | Upgrading may require code changes   |
| **MINOR** (`2.14.x` → `2.15.0`) | New backward-compatible functionality | Safe to upgrade, new stuff is opt-in |
| **PATCH** (`2.14.3` → `2.14.4`) | Backward-compatible bug fix only      | Always safe to upgrade               |

{callout type="warning" title="A promise, not an enforcement"}
Semver is a convention the maintainer chooses to follow — nothing forces a package to actually keep it. "Technically semver" but ships a breaking change in a patch release is a real, common failure mode.
{/callout}

## Pre-release and build metadata

```txt
1.0.0-alpha  <  1.0.0-alpha.1  <  1.0.0-beta  <  1.0.0-rc.1  <  1.0.0
1.0.0+20130313144700          (build metadata — ignored for precedence)
1.0.0-beta+exp.sha.5114f85    (both at once)
```

- `-` introduces a **pre-release** tag (`alpha`, `beta`, `rc.1`, or anything else) — any pre-release version has **lower** precedence than the same version without one.
- `+` introduces **build metadata** (a commit hash, build number, timestamp) — it is kept as part of the version string, but plays **no role at all** in precedence. `1.0.0+build1` and `1.0.0+build2` are equal for ordering purposes.

## Precedence comparison

Try two versions:

<div class="refdeck-semver-widget">
  <div class="refdeck-semver-row">
    <input type="text" id="refdeck-semver-a" value="1.2.0-beta.2" spellcheck="false" />
    <span class="refdeck-semver-op" id="refdeck-semver-op">?</span>
    <input type="text" id="refdeck-semver-b" value="1.2.0-beta.11" spellcheck="false" />
  </div>
  <div class="refdeck-semver-explain" id="refdeck-semver-explain"></div>
</div>

<style>
.refdeck-semver-widget {
  border: 1px solid rgba(127, 127, 127, 0.25);
  border-radius: 8px;
  padding: 0.9em;
  margin: 0.75em 0;
  background: rgba(127, 127, 127, 0.05);
}
.refdeck-semver-row {
  display: flex;
  align-items: center;
  gap: 0.6em;
  flex-wrap: wrap;
}
.refdeck-semver-row input {
  flex: 1;
  min-width: 140px;
  font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
  font-size: 1em;
  padding: 0.4em 0.6em;
  border-radius: 6px;
  border: 1px solid rgba(127, 127, 127, 0.3);
  background: rgba(127, 127, 127, 0.06);
  color: inherit;
}
.refdeck-semver-op {
  font-weight: 700;
  font-size: 1.2em;
  min-width: 1.4em;
  text-align: center;
}
.refdeck-semver-explain {
  margin-top: 0.6em;
  padding: 0.6em 0.7em;
  border-radius: 6px;
  background: rgba(127, 127, 127, 0.08);
  border: 1px solid rgba(127, 127, 127, 0.15);
  font-size: 0.92em;
  line-height: 1.4;
  min-height: 1.4em;
}
.refdeck-semver-explain.bad {
  color: #c9871a;
}
</style>

<script>
(function () {
  var SEMVER_RE = /^(\d+)\.(\d+)\.(\d+)(?:-([0-9A-Za-z-.]+))?(?:\+([0-9A-Za-z-.]+))?$/;

  function parse(v) {
    var m = SEMVER_RE.exec(v.trim());
    if (!m) return null;
    return {
      core: [parseInt(m[1], 10), parseInt(m[2], 10), parseInt(m[3], 10)],
      pre: m[4] ? m[4].split(".") : null
    };
  }

  function comparePreIdentifier(a, b) {
    var an = /^\d+$/.test(a), bn = /^\d+$/.test(b);
    if (an && bn) return parseInt(a, 10) - parseInt(b, 10);
    if (an) return -1; // numeric identifiers always lower than alphanumeric
    if (bn) return 1;
    return a < b ? -1 : a > b ? 1 : 0;
  }

  function compare(a, b) {
    for (var i = 0; i < 3; i++) {
      if (a.core[i] !== b.core[i]) return a.core[i] - b.core[i];
    }
    if (!a.pre && !b.pre) return 0;
    if (!a.pre) return 1; // no pre-release > has pre-release
    if (!b.pre) return -1;
    var len = Math.min(a.pre.length, b.pre.length);
    for (var j = 0; j < len; j++) {
      var c = comparePreIdentifier(a.pre[j], b.pre[j]);
      if (c !== 0) return c;
    }
    return a.pre.length - b.pre.length;
  }

  function render() {
    var aEl = document.getElementById("refdeck-semver-a");
    var bEl = document.getElementById("refdeck-semver-b");
    var opEl = document.getElementById("refdeck-semver-op");
    var explainEl = document.getElementById("refdeck-semver-explain");
    if (!aEl) return;
    var a = parse(aEl.value), b = parse(bEl.value);
    if (!a || !b) {
      opEl.textContent = "?";
      explainEl.textContent = "Enter two valid semver strings (MAJOR.MINOR.PATCH[-pre][+build]).";
      explainEl.className = "refdeck-semver-explain bad";
      return;
    }
    var c = compare(a, b);
    opEl.textContent = c < 0 ? "<" : c > 0 ? ">" : "=";
    explainEl.className = "refdeck-semver-explain";
    if (c === 0) {
      explainEl.textContent = "Equal precedence" + ((a.pre || b.pre) ? " (build metadata, if any, never affects precedence)." : ".");
    } else {
      var lower = c < 0 ? aEl.value.trim() : bEl.value.trim();
      var higher = c < 0 ? bEl.value.trim() : aEl.value.trim();
      var reason;
      if (a.core.join(".") !== b.core.join(".")) {
        reason = "core version numbers differ (compared left to right: major, then minor, then patch).";
      } else if (!a.pre || !b.pre) {
        reason = "a version WITHOUT a pre-release tag always outranks the same core version WITH one.";
      } else {
        reason = "pre-release identifiers are compared left to right, dot-separated field by field — numeric fields compare numerically, alphanumeric fields compare as ASCII strings, and numeric always sorts below alphanumeric.";
      }
      explainEl.textContent = higher + " is higher than " + lower + " because " + reason;
    }
  }

  ["refdeck-semver-a", "refdeck-semver-b"].forEach(function (id) {
    var el = document.getElementById(id);
    if (el) el.addEventListener("input", render);
  });
  render();
})();
</script>

Try `1.0.0-alpha` vs `1.0.0-alpha.1`, or `1.0.0` vs `1.0.0-rc.1` — precedence surprises people most around pre-release comparisons.

## Range syntax (npm/cargo/composer style)

Package managers layer their own range syntax on top of semver's raw precedence rules:

| Range             | Meaning                                                                   | Example matches     |
| :---------------- | :------------------------------------------------------------------------ | :------------------ |
| `1.2.3`           | Exact version only (in Cargo it means `^1.2.3`; write `=1.2.3` for exact) | `1.2.3`             |
| `^1.2.3`          | Compatible within the same MAJOR (or same leading non-zero)               | `1.2.3` – `<2.0.0`  |
| `^0.2.3`          | For a `0.x` MAJOR, npm/cargo treat MINOR as the breaking boundary instead | `0.2.3` – `<0.3.0`  |
| `~1.2.3`          | Compatible within the same MINOR                                          | `1.2.3` – `<1.3.0`  |
| `>=1.2.3 <2.0.0`  | Explicit range (Cargo needs a comma: `>=1.2.3, <2.0.0`)                   | anything in between |
| `1.2.x` / `1.2.*` | Wildcard on the trailing field                                            | `1.2.0` – `<1.3.0`  |
| `*` / `x`         | Any version                                                               | anything            |

{callout type="tip" title="^ on a 0.x version is the sharp edge"}
This is the single most common semver-range surprise: `^1.2.3` protects you across the whole `1.x` line, but `^0.2.3` only protects you within `0.2.x` — because a `0.x` MAJOR is defined as "still unstable, anything might break," so npm/cargo treat the *first non-zero* component as the effective breaking boundary.
{/callout}
