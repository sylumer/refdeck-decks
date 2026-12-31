---
theme: default
version: 1.0
tags: [shell, cli, reference]
---

# She Bangs — Shell Shebang Reference

A shebang (`#!`) is the first line of a script, telling the OS which interpreter should run the rest of the file.

## Quick reference table

| Shell             | Shebang               | Typical path(s)                                                                             | Notes                                                                                                                                                                                                                    |
| :---------------- | :-------------------- | :------------------------------------------------------------------------------------------ | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Bash              | `#!/bin/bash`         | `/bin/bash`, `/usr/bin/bash`                                                                | GNU Bourne-Again Shell. The de facto Linux default; macOS ships an old 3.2 build for licensing reasons (GPLv3) unless replaced via Homebrew.                                                                             |
| Zsh               | `#!/bin/zsh`          | `/bin/zsh`, `/usr/bin/zsh`                                                                  | macOS's default login shell since Catalina (10.15). Bash-compatible-ish, with richer globbing, completion, and plugin ecosystems (oh-my-zsh, etc).                                                                       |
| sh (POSIX/Bourne) | `#!/bin/sh`           | `/bin/sh`                                                                                   | Not a shell in its own right on most systems — usually a symlink to `dash` (Debian/Ubuntu), `bash` in POSIX mode, or `ash`. Use this shebang when you specifically want POSIX-only portable syntax, no bashisms.         |
| Dash              | `#!/bin/dash`         | `/bin/dash`                                                                                 | Minimal, fast POSIX shell; what `/bin/sh` actually points to on Debian/Ubuntu. No arrays, no `[[`, no `function` keyword.                                                                                                |
| Ksh (Korn Shell)  | `#!/bin/ksh`          | `/bin/ksh`, `/usr/bin/ksh93`                                                                | David Korn's shell (AT&T, 1983) — predates Bash, influenced it heavily. Still the default `/bin/sh` on some commercial Unix (AIX, Solaris).                                                                              |
| Csh (C Shell)     | `#!/bin/csh`          | `/bin/csh`                                                                                  | C-like syntax (`if (...) then ... endif`, `while (...) ... end`), from BSD Unix. Notoriously bad for scripting (see "Csh Programming Considered Harmful") — mostly encountered interactively or in legacy scripts today. |
| Tcsh              | `#!/bin/tcsh`         | `/bin/tcsh`, `/usr/bin/tcsh`                                                                | "TENEX C Shell" — csh plus command-line editing, completion, history. On macOS, `/bin/csh` and `/bin/tcsh` are the same binary (a hard link).                                                                            |
| Fish              | `#!/usr/bin/env fish` | `/usr/bin/fish`, `/usr/local/bin/fish`, `/opt/homebrew/bin/fish`                            | "Friendly Interactive Shell" — deliberately *not* POSIX-compatible; scripting syntax differs the most of anything on this list (blocks close with `end`, and there is no `[[`, though `$()` and `[ ]` work).             |
| PowerShell        | `#!/usr/bin/env pwsh` | `pwsh` (cross-platform, PS 6+), `powershell.exe` (Windows PS 5.1 and earlier, Windows-only) | Object pipeline, not text pipeline — commands pass structured .NET objects between each other, not strings. Cross-platform build is `pwsh`; the legacy Windows-only build is `powershell`.                               |

## The `env` portability trick

Hard-coding `#!/bin/bash` assumes Bash lives at that exact path. Safer for portability:

```bash
#!/usr/bin/env bash
```

`env` looks up the interpreter on `$PATH` instead, so it finds whichever `bash` (or `zsh`, `fish`, `python3`, etc.) is first in the user's environment — important on systems (older macOS, Nix, custom-built shells) where the interpreter isn't at the "usual" path.

## Telling them apart at a glance

- **Prompt symbol convention** (not enforced, just tradition): `$` for a regular user's sh/bash/ksh prompt, `#` for root; `%` for zsh and csh; `>` is common for fish and PowerShell.
- **Array syntax** is one of the fastest tells in a script: `${arr[@]}` (bash/ksh/zsh), `$arr` unpacking directly (fish), `$arr[1]` (csh/tcsh, 1-indexed), `$arr` as a first-class object (PowerShell).
- **String comparison**: `[[ "$a" == "$b" ]]` (bash/zsh, double-bracket test builtin) vs. `[ "$a" = "$b" ]` (POSIX sh/dash/ksh, single-bracket, `=` not `==`) vs. `if ($a == $b)` (csh/tcsh, C-like) vs. `if test "$a" = "$b"` (fish) vs. `if ($a -eq $b)` (PowerShell, `-eq` not `==`).

## Family tree (rough)

```
Bourne shell (sh, 1977)
├── POSIX sh / dash
├── Ksh (Korn, 1983)
├── Bash (GNU, 1989)
└── Zsh (1990)

(unrelated lineage)
C shell (csh, 1978) ── Tcsh (1983)

Fish (2005) and PowerShell (2006) are clean-slate designs, not Bourne/C descendants.
```
