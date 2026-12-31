---
theme: default
version: 1.0
tags: [zsh, shell, reference]
plugins: [com.thoughtasylum.callout]
---

# Zsh Quick Reference

Core Zsh syntax and interactive-shell features that differ from (or extend) plain POSIX `sh`/Bash — globbing, parameter expansion, and the config file layout.

{callout type="note" title="Zsh & macOS"}
Zsh has been the Mac's default login shell since the release of macOS Catalina.
{/callout}

## Startup files (load order)

| File                           | Loaded for                  | Typical use                          |
| :----------------------------- | :-------------------------- | :----------------------------------- |
| `/etc/zshenv`, `~/.zshenv`     | Every shell (incl. scripts) | Env vars needed everywhere, `PATH`   |
| `/etc/zprofile`, `~/.zprofile` | Login shells                | Login-time setup, once per session   |
| `/etc/zshrc`, `~/.zshrc`       | Interactive shells          | Aliases, prompt, plugins, completion |
| `/etc/zlogin`, `~/.zlogin`     | Login shells, after `zshrc` | Rarely used; runs last               |
| `~/.zlogout`                   | Login shell exit            | Cleanup on logout                    |

`~/.zshenv` runs for *every* invocation (including non-interactive scripts via `#!/usr/bin/env zsh`) — keep it minimal, since anything slow there taxes every subshell.

## Extended globbing

`^` needs `setopt extended_glob`, which is off by default (Oh My Zsh leaves it off too). The other patterns here work without it.

| Pattern     | Matches                                               |
| :---------- | :---------------------------------------------------- |
| `*(.)`      | Regular files only in current dir                     |
| `*(/)`      | Directories only                                      |
| `*(*)`      | Executable files only                                 |
| `*.txt(.)`  | Regular `.txt` files                                  |
| `**/*.md`   | Recursive glob, any depth                             |
| `*(.om[1])` | Most recently modified regular file                   |
| `*(.Lk+10)` | Regular files larger than 10KB                        |
| `^*.log`    | Anything *not* matching `*.log`                       |
| `foo(-.)`   | Follow symlink `foo` if it resolves to a regular file |

## Parameter expansion flags

Zsh's `${(flags)name}` syntax has no direct Bash equivalent for most of these.

| Expansion         | Effect                                              |
| :---------------- | :-------------------------------------------------- |
| `${(U)var}`       | Uppercase                                           |
| `${(L)var}`       | Lowercase                                           |
| `${(j:,:)array}`  | Join array elements with `,`                        |
| `${(s:,:)string}` | Split string on `,` into an array                   |
| `${(k)assoc}`     | Keys of an associative array                        |
| `${(v)assoc}`     | Values of an associative array                      |
| `${(f)"$(cmd)"}`  | Split command output into an array by newline       |
| `${#array}`       | Element count of an array                           |
| `${array[1]}`     | First element (Zsh arrays are 1-indexed by default) |
| `${var:-default}` | `default` if `var` unset/empty                      |
| `${var:=default}` | Same, and also assigns `default` to `var`           |

## Directory navigation

| Command             | Effect                                                                            |
| :------------------ | :-------------------------------------------------------------------------------- |
| `cd -`              | Previous directory                                                                |
| `cd +2`             | Two directories back in the stack (`cd -2` in Oh My Zsh, which swaps `+` and `-`) |
| `dirs -v`           | List the directory stack with indices                                             |
| `setopt auto_cd`    | Typing a bare path `cd`s into it                                                  |
| `setopt auto_pushd` | Every `cd` pushes onto the directory stack                                        |
| `%~` in prompt      | Current dir, `~`-abbreviated                                                      |

## Useful shell options (`setopt`)

| Option                             | Effect                                               |
| :--------------------------------- | :--------------------------------------------------- |
| `share_history`                    | Share history live across all open sessions          |
| `hist_ignore_dups`                 | Don't record a command identical to the previous one |
| `correct`                          | Suggest a fix for a mistyped command                 |
| `nomatch` off (`unsetopt nomatch`) | Don't error on a glob with no matches                |
| `interactivecomments`              | Allow `#` comments in interactive shells             |

## Globbing qualifiers vs. Bash

Bash needs `find`/loops for what Zsh does inline:

```zsh
# All .log files older than 7 days
rm *.log(mh+168)

# All directories, sorted by name
print -l *(/)

# Nth most recent file
ls *(om[2])
```

## Plugin managers (landscape)

| Tool      | Notes                                                          |
| :-------- | :------------------------------------------------------------- |
| Oh My Zsh | Framework + huge plugin/theme ecosystem, heavier startup       |
| zinit     | Fast, async loading, popular for startup-time-sensitive setups |
| zplug     | Declarative plugin spec, `zplug install`                       |
| Antidote  | Successor to antibody, static plugin loading                   |
