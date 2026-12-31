---
theme: default
version: 1.0
tags: [spdx, licenses, open-source, reference]
plugins: [com.thoughtasylum.callout]
---

# SPDX License Identifiers

What the common open-source licence identifiers actually permit/require at a glance, plus the SPDX expression syntax for combining them (`MIT OR Apache-2.0`). Identifiers here are exact SPDX License List IDs — the strings you put in a `package.json` `license` field, a `Cargo.toml` `license`, or an `SPDX-License-Identifier:` file header.

{callout type="danger" title="This is not legal advice"}
This table is a quick-reference summary, **not** a substitute for reading the actual licence text or consulting a lawyer for anything commercially significant.

Licence obligations have edge cases (patent scope, "derivative work" boundaries, network-use clauses) that a one-line summary cannot capture. When it actually matters, read the licence.
{/callout}

## Filter

<input type="text" id="spdxFilter" class="refdeck-spdx-filter" placeholder="Filter (e.g. copyleft, MIT, GPL)" autocomplete="off" />

<table id="spdxTable" class="refdeck-spdx-table">
<thead><tr><th>SPDX ID</th><th>Family</th><th>Commercial use</th><th>Modify</th><th>Distribute</th><th>Must disclose source</th><th>Same licence required downstream</th><th>Patent grant</th></tr></thead>
<tbody>
<tr><td><code>MIT</code></td><td>Permissive</td><td>Yes</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td><td>No (implicit/none stated)</td></tr>
<tr><td><code>ISC</code></td><td>Permissive</td><td>Yes</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td><td>No (implicit/none stated)</td></tr>
<tr><td><code>BSD-2-Clause</code></td><td>Permissive</td><td>Yes</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td><td>No (implicit/none stated)</td></tr>
<tr><td><code>BSD-3-Clause</code></td><td>Permissive</td><td>Yes</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td><td>No — plus a non-endorsement clause (can't use contributors' names to promote derivatives)</td></tr>
<tr><td><code>Apache-2.0</code></td><td>Permissive</td><td>Yes</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td><td>Yes — explicit grant, with termination on patent litigation against contributors</td></tr>
<tr><td><code>MPL-2.0</code></td><td>Weak copyleft (file-level)</td><td>Yes</td><td>Yes</td><td>Yes</td><td>Only modified MPL-licensed files</td><td>Only for the MPL-licensed files themselves</td><td>Yes</td></tr>
<tr><td><code>LGPL-3.0-only</code></td><td>Weak copyleft (library-level)</td><td>Yes</td><td>Yes</td><td>Yes</td><td>Yes, for the library and its modifications</td><td>Only the library itself; linking code can stay proprietary</td><td>Yes</td></tr>
<tr><td><code>GPL-3.0-only</code></td><td>Strong copyleft</td><td>Yes</td><td>Yes</td><td>Yes</td><td>Yes</td><td>Yes — whole derivative work</td><td>Yes</td></tr>
<tr><td><code>AGPL-3.0-only</code></td><td>Network copyleft</td><td>Yes</td><td>Yes</td><td>Yes</td><td>Yes — including for users interacting with it only over a network (SaaS)</td><td>Yes — whole derivative work</td><td>Yes</td></tr>
<tr><td><code>Unlicense</code></td><td>Public domain dedication</td><td>Yes</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td><td>No</td></tr>
<tr><td><code>CC0-1.0</code></td><td>Public domain dedication</td><td>Yes</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td><td>No</td></tr>
</tbody>
</table>

<p id="spdxEmpty" class="refdeck-spdx-empty" hidden>No licences match that filter.</p>

<style>
.refdeck-spdx-filter {
  width: 100%;
  box-sizing: border-box;
  font: inherit;
  padding: 0.5em 0.7em;
  margin: 0.5em 0 0.8em;
  border-radius: 6px;
  border: 1px solid rgba(127, 127, 127, 0.35);
  background: rgba(127, 127, 127, 0.06);
  color: inherit;
}
.refdeck-spdx-table {
  width: 100%;
  border-collapse: collapse;
  font-size: 0.85em;
}
.refdeck-spdx-table th,
.refdeck-spdx-table td {
  text-align: left;
  padding: 0.4em 0.5em;
  border-bottom: 1px solid rgba(127, 127, 127, 0.2);
  vertical-align: top;
}
.refdeck-spdx-table th {
  border-bottom: 2px solid rgba(127, 127, 127, 0.4);
}
.refdeck-spdx-table tbody tr:hover {
  background: rgba(127, 127, 127, 0.08);
}
.refdeck-spdx-empty {
  opacity: 0.7;
  font-style: italic;
}
</style>

<script>
(function () {
  var input = document.getElementById("spdxFilter");
  var rows = Array.prototype.slice.call(document.querySelectorAll("#spdxTable tbody tr"));
  var empty = document.getElementById("spdxEmpty");

  input.addEventListener("input", function () {
    var q = input.value.trim().toLowerCase();
    var visible = 0;
    rows.forEach(function (row) {
      var match = q === "" || row.textContent.toLowerCase().indexOf(q) !== -1;
      row.hidden = !match;
      if (match) visible++;
    });
    empty.hidden = visible !== 0;
  });
})();
</script>

## What "copyleft strength" actually means here

- **Permissive** — do almost anything, including relicensing under a proprietary licence, as long as you keep the copyright/licence notice.
- **Weak copyleft** — only the *licensed component itself* (a file, or a library linked rather than compiled-in) must stay under the same licence and have its source available; code that merely uses/links it can remain proprietary.
- **Strong copyleft** — the *entire combined/derivative work*, if distributed, must be licensed under the same terms and its source made available to recipients.
- **Network copyleft** (AGPL) — extends strong copyleft to cover running the software as a network service, closing the "SaaS loophole" where GPL's disclosure trigger (distribution) never fires because nothing is ever shipped to the user, only served.

{callout type="warning" title="&quot;Permissive&quot; doesn't mean &quot;no obligations&quot;"}
Every licence in this table except the public-domain dedications requires *something* — at minimum, preserving the copyright notice and licence text in copies/substantial portions. Apache-2.0 additionally requires stating what you changed and carrying forward any `NOTICE` file content. Dropping the licence text entirely is a violation even under MIT/BSD.
{/callout}

## SPDX licence expression syntax

An SPDX expression combines one or more licence IDs with operators to describe how a work is actually licensed:

```text
MIT
MIT OR Apache-2.0
MIT AND BSD-3-Clause
(MIT OR Apache-2.0) AND BSD-3-Clause
GPL-2.0-only WITH Classpath-exception-2.0
GPL-3.0-or-later
```

| Operator / suffix | Meaning                                                                                                                                                  |
|:------------------|:---------------------------------------------------------------------------------------------------------------------------------------------------------|
| `OR`              | Recipient may choose either licence — "dual-licensed"                                                                                                    |
| `AND`             | Recipient must comply with **both** licences simultaneously (rare; usually means different parts of a work carry different licences)                     |
| `WITH`            | A licence plus a named, specific exception (e.g. linking exceptions)                                                                                     |
| `()`              | Groups sub-expressions to control precedence, same as arithmetic                                                                                         |
| `-only`           | Exactly that licence version, no later version permitted                                                                                                 |
| `-or-later`       | That version, or any later version the licensor published — replaces the older ambiguous `+` suffix style (e.g. `GPL-2.0+`) still seen in older projects |

## Notes

- SPDX identifiers are case-insensitive per the spec, but always written in their canonical case (`MIT`, not `mit`) by convention/tooling.
- `GPL-3.0-only` and `GPL-3.0-or-later` are deliberately *different* identifiers from plain `GPL-3.0` (an older, now-discouraged form) precisely because "which versions are allowed" is a real legal distinction, not a formatting detail.
- A package with no licence field or file is not automatically open source or public domain — absent an explicit grant, default copyright law applies and no rights are extended to others.
