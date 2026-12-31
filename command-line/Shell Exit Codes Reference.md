---
theme: default
version: 1.0
tags: [shell, bash, exit-codes, reference]
plugins: [com.thoughtasylum.callout, com.thoughtasylum.copy]
---

# Shell Exit Codes Reference

## Look up an exit code

Type a number (0-255) to see what it means.

<div class="rd-exit" id="rdExit">
  <input type="number" id="rdExitInput" min="0" max="255" value="1">
  <div class="rd-exit-result" id="rdExitResult"></div>
</div>

<style>
.rd-exit {
  margin: 1em 0;
  padding: 0.9em 1em 1em;
  border-radius: 8px;
  background: rgba(127, 127, 127, 0.08);
  border: 1px solid rgba(127, 127, 127, 0.18);
}
.rd-exit input {
  font: inherit;
  font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
  font-size: 1.2em;
  width: 5em;
  padding: 0.2em 0.4em;
  border-radius: 4px;
  border: 1px solid rgba(127, 127, 127, 0.35);
  background: rgba(127, 127, 127, 0.06);
  color: inherit;
}
.rd-exit-result {
  margin-top: 0.6em;
  font-size: 0.92em;
  min-height: 1.4em;
}
</style>

<script>
(function () {
  var input = document.getElementById('rdExitInput');
  var out = document.getElementById('rdExitResult');
  if (!input) return;

  var signals = {
    1: 'SIGHUP', 2: 'SIGINT', 3: 'SIGQUIT', 4: 'SIGILL', 5: 'SIGTRAP',
    6: 'SIGABRT', 7: 'macOS SIGEMT, Linux SIGBUS', 8: 'SIGFPE', 9: 'SIGKILL',
    10: 'macOS SIGBUS, Linux SIGUSR1', 11: 'SIGSEGV', 12: 'macOS SIGSYS, Linux SIGUSR2',
    13: 'SIGPIPE', 14: 'SIGALRM', 15: 'SIGTERM'
  };

  function describe(n) {
    if (n === 0) return 'Success — command completed without error.';
    if (n === 1) return 'General error — catch-all for miscellaneous errors.';
    if (n === 2) return 'Misuse of shell builtin — e.g. bad command syntax, missing argument.';
    if (n >= 3 && n <= 124) return 'Command-specific error code — meaning defined by the individual program, not a shell/POSIX reserved value.';
    if (n === 126) return 'Command found but not executable — permission denied, or not marked executable.';
    if (n === 127) return 'Command not found — bad PATH, typo, or missing binary.';
    if (n === 128) return 'No reserved meaning — signal exit codes are 128 + signal number, so they start at 129.';
    if (n === 255) return 'Often a generic failure — also what out-of-range values such as exit -1 wrap round to.';
    if (n > 128 && n < 255) {
      var sig = n - 128;
      var name = signals[sig] || ('signal ' + sig);
      return 'Terminated by signal ' + sig + ' (' + name + ') — exit code is 128 + signal number.';
    }
    return 'Out of the standard 0-255 exit code range (values wrap mod 256 in most shells).';
  }

  function render() {
    var n = parseInt(input.value, 10);
    if (isNaN(n)) { out.textContent = ''; return; }
    n = ((n % 256) + 256) % 256;
    out.textContent = n + ': ' + describe(n);
  }

  input.addEventListener('input', render);
  render();
})();
</script>

## Reading `$?`

After any command, `$?` holds its exit status (0-255):

```bash
grep "pattern" file.txt
echo $?     # 0 if found, 1 if not found, 2 if file.txt doesn't exist
```

`$?` is overwritten by the *next* command that runs — capture it into a variable immediately if you need it later:

```bash
some_command
status=$?
echo "Exit code was: $status"
```

{copy label="Copy pattern"}status=$?{/copy}

## Reserved / conventional codes

| Code        | Meaning                                                                                                   |
| :---------: | :-------------------------------------------------------------------------------------------------------- |
| `0`         | Success                                                                                                   |
| `1`         | General error (catch-all for uncaught errors)                                                             |
| `2`         | Misuse of shell builtin (bad syntax, invalid arguments)                                                   |
| `126`       | Command found but not executable (permission denied, or missing execute bit)                              |
| `127`       | Command not found (typo, bad `$PATH`)                                                                     |
| `2` / `255` | `exit` given a non-number (e.g. `exit "abc"`): Bash 5 returns `2`, macOS's Bash 3.2 returns `255`         |
| `128+n`     | Terminated by signal `n` (e.g. `130` = `128+2` = killed by `SIGINT`, Ctrl-C)                              |
| `255`       | Often a generic failure; out-of-range values wrap round modulo 256 (`exit -1` → `255`, `exit 300` → `44`) |

Codes `3`-`125` are free for individual programs to define their own meanings — always check that specific program's documentation.

## Common `128+n` signal exit codes

| macOS | Linux | Signal                       | Cause                                                    |
| :---: | :---: | :--------------------------- | :------------------------------------------------------- |
| `129` | `129` | `SIGHUP` (1)                 | Terminal hangup / controlling process ended              |
| `130` | `130` | `SIGINT` (2)                 | Interrupted, typically Ctrl-C                            |
| `131` | `131` | `SIGQUIT` (3)                | Quit, typically Ctrl-\                                   |
| `134` | `134` | `SIGABRT` (6)                | Process called `abort()`                                 |
| `138` | `135` | `SIGBUS` (macOS 10, Linux 7) | Bus error (misaligned/invalid memory access)             |
| `136` | `136` | `SIGFPE` (8)                 | Floating point exception (e.g. divide by zero)           |
| `137` | `137` | `SIGKILL` (9)                | Force-killed, e.g. `kill -9`, OOM killer                 |
| `139` | `139` | `SIGSEGV` (11)               | Segmentation fault                                       |
| `141` | `141` | `SIGPIPE` (13)               | Wrote to a pipe with no reader (common in `cmd \| head`) |
| `143` | `143` | `SIGTERM` (15)               | Terminated, e.g. plain `kill`, `docker stop`             |

`kill -l` lists your system's signals. Most of the numbers above are the same on macOS and Linux, but some differ: 7 is `SIGEMT` on macOS and `SIGBUS` on Linux, 10 is `SIGBUS` / `SIGUSR1`, and 12 is `SIGSYS` / `SIGUSR2`.

## Using exit codes in scripts

```bash
#!/bin/bash
some_command
if [ $? -ne 0 ]; then
  echo "some_command failed" >&2
  exit 1
fi

# Idiomatic equivalent, no explicit $? check needed
if ! some_command; then
  echo "some_command failed" >&2
  exit 1
fi

# Chaining on success/failure
some_command && echo "succeeded" || echo "failed"

# set -e: exit the script immediately on any non-zero exit code
set -e
```

{callout type="warning" title="set -e pitfalls"}
`set -e` does **not** trigger inside a condition (`if some_command; then`), for any command but the last in an `&&`/`||` chain, or for the non-last command in a pipeline unless `set -o pipefail` is also set. It's a useful safety net, not a substitute for explicit error handling in scripts that matter.
{/callout}

## `exit` vs `return`

| Keyword    | Scope              | Effect                                                              |
| :--------- | :----------------- | :------------------------------------------------------------------ |
| `exit N`   | Whole shell/script | Terminates the current shell process with status `N`                |
| `return N` | Function           | Returns from the current function with status `N`, script continues |

`return` outside a function (or sourced script) behaves like `exit` in most shells, or errors in strict POSIX `sh`.
