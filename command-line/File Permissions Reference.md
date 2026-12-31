---
theme: default
version: 1.0
tags: [shell, permissions, chmod, unix, reference]
plugins: [com.thoughtasylum.callout, com.thoughtasylum.copy]
---

# File Permissions Reference

Unix/Linux/macOS file permission bits — octal vs. symbolic `chmod` notation, `umask`, the special `setuid`/`setgid`/sticky bits, and how to read the permission string in `ls -l`.

## Build it or read it — interactively

Click the checkboxes to set owner/group/other read/write/execute, or type an octal value and watch the checkboxes and symbolic string update. Everything below stays in sync both ways.

<div class="rd-chmod" id="rdChmod">
  <div class="rd-chmod-grid">
    <div class="rd-chmod-cell rd-chmod-head"></div>
    <div class="rd-chmod-cell rd-chmod-head">Read (4)</div>
    <div class="rd-chmod-cell rd-chmod-head">Write (2)</div>
    <div class="rd-chmod-cell rd-chmod-head">Execute (1)</div>
    <div class="rd-chmod-cell rd-chmod-label">Owner (u)</div>
    <div class="rd-chmod-cell"><input type="checkbox" data-who="owner" data-bit="r"></div>
    <div class="rd-chmod-cell"><input type="checkbox" data-who="owner" data-bit="w"></div>
    <div class="rd-chmod-cell"><input type="checkbox" data-who="owner" data-bit="x"></div>
    <div class="rd-chmod-cell rd-chmod-label">Group (g)</div>
    <div class="rd-chmod-cell"><input type="checkbox" data-who="group" data-bit="r"></div>
    <div class="rd-chmod-cell"><input type="checkbox" data-who="group" data-bit="w"></div>
    <div class="rd-chmod-cell"><input type="checkbox" data-who="group" data-bit="x"></div>
    <div class="rd-chmod-cell rd-chmod-label">Other (o)</div>
    <div class="rd-chmod-cell"><input type="checkbox" data-who="other" data-bit="r"></div>
    <div class="rd-chmod-cell"><input type="checkbox" data-who="other" data-bit="w"></div>
    <div class="rd-chmod-cell"><input type="checkbox" data-who="other" data-bit="x"></div>
  </div>
  <div class="rd-chmod-outrow">
    <label class="rd-chmod-outlabel">Octal
      <input type="text" id="rdChmodOctal" class="rd-chmod-octal" maxlength="4" value="754" inputmode="numeric">
    </label>
    <div class="rd-chmod-symbolic" id="rdChmodSymbolic">-rwxr-xr--</div>
  </div>
  <div class="rd-chmod-cmd" id="rdChmodCmd">chmod 754 file</div>
</div>

<style>
.rd-chmod {
  margin: 1em 0;
  padding: 0.9em 1em 1em;
  border-radius: 8px;
  background: rgba(127, 127, 127, 0.08);
  border: 1px solid rgba(127, 127, 127, 0.18);
  max-width: 32em;
}
.rd-chmod-grid {
  display: grid;
  grid-template-columns: 5em repeat(3, 1fr);
  gap: 0.3em 0.5em;
  align-items: center;
  text-align: center;
}
.rd-chmod-cell.rd-chmod-head,
.rd-chmod-cell.rd-chmod-label {
  font-size: 0.85em;
  opacity: 0.75;
  text-align: left;
}
.rd-chmod-cell.rd-chmod-head { text-align: center; }
.rd-chmod-grid input[type="checkbox"] {
  width: 1.15em;
  height: 1.15em;
  cursor: pointer;
}
.rd-chmod-outrow {
  display: flex;
  align-items: center;
  gap: 1em;
  margin-top: 0.8em;
  flex-wrap: wrap;
}
.rd-chmod-outlabel {
  font-size: 0.85em;
  opacity: 0.8;
  display: flex;
  align-items: center;
  gap: 0.4em;
}
.rd-chmod-octal {
  font: inherit;
  font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
  font-size: 1.1em;
  width: 3.5em;
  padding: 0.15em 0.4em;
  border-radius: 4px;
  border: 1px solid rgba(127, 127, 127, 0.35);
  background: rgba(127, 127, 127, 0.06);
  color: inherit;
}
.rd-chmod-symbolic {
  font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
  font-size: 1.15em;
  letter-spacing: 0.04em;
}
.rd-chmod-cmd {
  margin-top: 0.6em;
  font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
  font-size: 0.9em;
  opacity: 0.75;
}
</style>

<script>
(function () {
  var root = document.getElementById('rdChmod');
  if (!root) return;
  var boxes = root.querySelectorAll('input[type="checkbox"]');
  var octalInput = document.getElementById('rdChmodOctal');
  var symOut = document.getElementById('rdChmodSymbolic');
  var cmdOut = document.getElementById('rdChmodCmd');
  var whos = ['owner', 'group', 'other'];
  var bits = ['r', 'w', 'x'];

  function boxFor(who, bit) {
    return root.querySelector('input[data-who="' + who + '"][data-bit="' + bit + '"]');
  }

  function digitFor(who) {
    var v = 0;
    if (boxFor(who, 'r').checked) v += 4;
    if (boxFor(who, 'w').checked) v += 2;
    if (boxFor(who, 'x').checked) v += 1;
    return v;
  }

  // Leading (4th) octal digit: setuid 4, setgid 2, sticky 1. No checkboxes, so only typing sets it.
  var special = 0;

  function symbolicFor(who, i) {
    var s = '';
    s += boxFor(who, 'r').checked ? 'r' : '-';
    s += boxFor(who, 'w').checked ? 'w' : '-';
    var x = boxFor(who, 'x').checked;
    if (special & [4, 2, 1][i]) {
      var letter = i === 2 ? 't' : 's';
      s += x ? letter : letter.toUpperCase();
    } else {
      s += x ? 'x' : '-';
    }
    return s;
  }

  function updateFromBoxes() {
    var octal = (special || '') + whos.map(digitFor).join('');
    octalInput.value = octal;
    var sym = '-' + whos.map(symbolicFor).join('');
    symOut.textContent = sym;
    cmdOut.textContent = 'chmod ' + octal + ' file';
  }

  function updateFromOctal() {
    var raw = octalInput.value.trim();
    if (!/^[0-7]{1,4}$/.test(raw)) return;
    special = raw.length === 4 ? parseInt(raw[0], 10) : 0;
    var digits = raw.slice(-3).padStart(3, '0');
    for (var i = 0; i < 3; i++) {
      var val = parseInt(digits[i], 10);
      boxFor(whos[i], 'r').checked = !!(val & 4);
      boxFor(whos[i], 'w').checked = !!(val & 2);
      boxFor(whos[i], 'x').checked = !!(val & 1);
    }
    var sym = '-' + whos.map(symbolicFor).join('');
    symOut.textContent = sym;
    cmdOut.textContent = 'chmod ' + raw + ' file';
  }

  boxes.forEach(function (b) {
    b.addEventListener('change', updateFromBoxes);
  });
  octalInput.addEventListener('input', updateFromOctal);

  updateFromOctal();
})();
</script>

## Octal digit reference

Each of the three digits (owner, group, other) is a sum of bit values:

| Value | Meaning | Symbolic |
| :---: | :------ | :------- |
| 4     | Read    | `r`      |
| 2     | Write   | `w`      |
| 1     | Execute | `x`      |
| 0     | None    | `-`      |

Add the values you want: `7` = `rwx`, `6` = `rw-`, `5` = `r-x`, `4` = `r--`, `0` = `---`.

## Common octal values

| Octal | Symbolic    | Typical use                              |
| :---: | :---------- | :--------------------------------------- |
| `755` | `rwxr-xr-x` | Executables, scripts, directories        |
| `644` | `rw-r--r--` | Regular files (default, readable by all) |
| `700` | `rwx------` | Private executable/script, owner only    |
| `600` | `rw-------` | Private file, owner only (e.g. SSH keys) |
| `775` | `rwxrwxr-x` | Shared group-writable directory          |
| `666` | `rw-rw-rw-` | World-writable file (rare, avoid)        |
| `777` | `rwxrwxrwx` | Fully open (avoid unless truly needed)   |

{callout type="warning"}
`777`/`666` grant write access to every user on the system — almost always the wrong answer. Prefer the narrowest permission that still works, and use group membership instead of "other" write access when several users need shared access.
{/callout}

## Symbolic `chmod` notation

Symbolic mode uses `who` `op` `permission`, and can be combined with commas:

| Symbol | Meaning                                  |
| :----- | :--------------------------------------- |
| `u`    | User (owner)                             |
| `g`    | Group                                    |
| `o`    | Other                                    |
| `a`    | All (u+g+o)                              |
| `+`    | Add permission                           |
| `-`    | Remove permission                        |
| `=`    | Set exactly (clears anything not listed) |

```bash
chmod u+x script.sh        # add execute for owner
chmod go-w file.txt        # remove write for group and other
chmod a=r file.txt         # set read-only for everyone
chmod u=rwx,g=rx,o=r file  # equivalent to chmod 754 file
```

{copy label="Copy example"}chmod u=rwx,g=rx,o=r file{/copy}

## Reading `ls -l` output

```bash
-rwxr-xr--  1 alice  staff  1240 Sep  6 09:12 deploy.sh
```

| Position   | 1                  | 2-4         | 5-7         | 8-10        |
| :--------- | :----------------- | :---------- | :---------- | :---------- |
| Meaning    | File type          | Owner (`u`) | Group (`g`) | Other (`o`) |
| Value here | `-` (regular file) | `rwx`       | `r-x`       | `r--`       |

File type characters in position 1:

| Char | Type              |
| :--: | :---------------- |
| `-`  | Regular file      |
| `d`  | Directory         |
| `l`  | Symbolic link     |
| `c`  | Character device  |
| `b`  | Block device      |
| `p`  | Named pipe (FIFO) |
| `s`  | Socket            |

## `umask` — default permission mask

`umask` sets which permission bits are **removed** from the maximum default when a new file or directory is created. Files default to `666` (no execute), directories to `777`, before the mask is subtracted.

| umask | New file (from 666) | New directory (from 777)                          |
| :---: | :------------------ | :------------------------------------------------ |
| `022` | `644` (`rw-r--r--`) | `755` (`rwxr-xr-x`) — common default              |
| `002` | `664` (`rw-rw-r--`) | `775` (`rwxrwxr-x`) — group-collaborative default |
| `077` | `600` (`rw-------`) | `700` (`rwx------`) — private/paranoid default    |

```bash
umask          # show current mask
umask 022      # set mask for this shell session
```

Set permanently in `~/.zshrc`/`~/.bash_profile`/`/etc/profile` for it to persist across sessions.

## Special bits: setuid, setgid, sticky

A 4th (leading) octal digit, or a symbolic letter that replaces `x` in the listing:

| Bit    | Octal  | Symbolic (on files)                                  | Effect                                                                                                                         |
| :----- | :----: | :--------------------------------------------------- | :----------------------------------------------------------------------------------------------------------------------------- |
| setuid | `4000` | `u+s` → owner `x` becomes `s` (or `S` if no execute) | Runs the executable as its **owner**, not the invoking user (e.g. `passwd`)                                                    |
| setgid | `2000` | `g+s` → group `x` becomes `s` (or `S` if no execute) | On a file: runs as the file's group. On a **directory**: new files inherit the directory's group                               |
| sticky | `1000` | `o+t` → other `x` becomes `t` (or `T` if no execute) | On a directory: only the file's owner (or root) can delete/rename files inside, even if others have write access (e.g. `/tmp`) |

```bash
chmod 4755 /usr/bin/passwd   # setuid + rwxr-xr-x
chmod 2775 /shared/project   # setgid + rwxrwxr-x, new files inherit group
chmod 1777 /tmp              # sticky + rwxrwxrwx, classic /tmp permissions
```

Seeing `s`/`S`/`t`/`T` in an `ls -l` string in place of the usual `x` is how you spot these bits:

```bash
-rwsr-xr-x  1 root  wheel  file with setuid
drwxrwsr-x  1 root  staff  directory with setgid
drwxrwxrwt  1 root  wheel  directory with sticky bit (e.g. /tmp)
```

{callout type="note" title="Uppercase vs lowercase"}
Lowercase (`s`/`t`) means the special bit **and** the execute bit are both set. Uppercase (`S`/`T`) means the special bit is set but execute is **not** — usually a sign of an unusual, deliberately-locked-down permission combination.
{/callout}
