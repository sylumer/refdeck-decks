---
theme: default
version: 1.0
tags: [vim, cli, reference]
---

# Vim Quick Reference

Modes, motions, editing, search/replace, registers, and window management — the commands that cover most day-to-day editing once you're past `hjkl` and `:wq`.

## Modes

| Key              | Enters                              |
| :--------------- | :---------------------------------- |
| `i`              | Insert before cursor                |
| `a`              | Insert after cursor                 |
| `I`              | Insert at start of line             |
| `A`              | Insert at end of line               |
| `o` / `O`        | Open new line below / above, insert |
| `v`              | Visual (character-wise)             |
| `V`              | Visual line-wise                    |
| `Ctrl-v`         | Visual block-wise                   |
| `R`              | Replace mode                        |
| `Esc` / `Ctrl-[` | Back to Normal mode                 |
| `:`              | Command-line mode                   |

## Motions

| Key                   | Moves                                                  |
| :-------------------- | :----------------------------------------------------- |
| `h j k l`             | Left / down / up / right                               |
| `w` / `b`             | Next / previous word start                             |
| `e`                   | Next word end                                          |
| `0` / `^` / `$`       | Start of line / first non-blank / end of line          |
| `gg` / `G`            | Start / end of file                                    |
| `NG`                  | Go to line N                                           |
| `{` / `}`             | Previous / next paragraph (blank-line-separated block) |
| `%`                   | Jump to matching bracket/paren                         |
| `f{char}` / `F{char}` | Jump to next/previous occurrence of char on the line   |
| `t{char}` / `T{char}` | Jump to just before/after next/previous occurrence     |
| `;` / `,`             | Repeat last `f`/`t`/`F`/`T`, same/opposite direction   |
| `Ctrl-d` / `Ctrl-u`   | Half-page down / up                                    |
| `Ctrl-f` / `Ctrl-b`   | Full-page forward / back                               |

## Editing

| Key                | Does                                         |
| :----------------- | :------------------------------------------- |
| `x` / `X`          | Delete char under / before cursor            |
| `dd`               | Delete (cut) line                            |
| `dw` / `de` / `d$` | Delete to next word / word end / end of line |
| `yy`               | Yank (copy) line                             |
| `yw`               | Yank word                                    |
| `p` / `P`          | Paste after / before cursor                  |
| `cc`               | Change (delete + insert) whole line          |
| `cw`               | Change word                                  |
| `r{char}`          | Replace single char under cursor             |
| `~`                | Toggle case of char under cursor             |
| `u` / `Ctrl-r`     | Undo / redo                                  |
| `.`                | Repeat last change                           |
| `J`                | Join current line with next                  |
| `>>` / `<<`        | Indent / unindent line                       |
| `==`               | Auto-indent line                             |

**The verb+motion grammar**: most edits are `{count}{verb}{motion}` — `d` (delete), `c` (change), `y` (yank) combine with any motion above, e.g. `d3w` deletes 3 words, `ci"` changes inside the next quoted string, `y$` yanks to end of line. This composability is the core of Vim's editing model — learn the verbs and motions once, combine freely.

## Text objects (used with verbs, e.g. `di(`, `ya{`, `cit`)

| Object         | Means                    |
| :------------- | :----------------------- |
| `iw` / `aw`    | Inner / a word           |
| `is` / `as`    | Inner / a sentence       |
| `ip` / `ap`    | Inner / a paragraph      |
| `i(` `i)` `ib` | Inside parentheses       |
| `i{` `i}` `iB` | Inside braces            |
| `i[` `i]`      | Inside brackets          |
| `i"` `i'`      | Inside quotes            |
| `it` / `at`    | Inner / a tag (HTML/XML) |

## Search & replace

| Command             | Does                                          |
| :------------------ | :-------------------------------------------- |
| `/pattern`          | Search forward                                |
| `?pattern`          | Search backward                               |
| `n` / `N`           | Repeat search, same / opposite direction      |
| `*` / `#`           | Search forward/backward for word under cursor |
| `:%s/old/new/g`     | Replace all occurrences in file               |
| `:%s/old/new/gc`    | Replace all, confirming each                  |
| `:s/old/new/g`      | Replace all occurrences on current line only  |
| `:'<,'>s/old/new/g` | Replace within a visual selection             |

## Registers & marks

| Key           | Does                                           |
| :------------ | :--------------------------------------------- |
| `"ayy`        | Yank line into register `a`                    |
| `"ap`         | Paste from register `a`                        |
| `"+y` / `"+p` | Yank/paste using the system clipboard register |
| `ma`          | Set mark `a` at cursor                         |
| `` `a ``      | Jump to mark `a`                               |
| ``` `` ```    | Jump back to position before last jump         |

## Macros

| Key        | Does                                                |
| :--------- | :-------------------------------------------------- |
| `qa ... q` | Record keystrokes into register `a` (stop with `q`) |
| `@a`       | Play macro `a`                                      |
| `@@`       | Repeat last-played macro                            |
| `5@a`      | Play macro `a` 5 times                              |

## Windows & buffers

| Command/Key                          | Does                               |
| :----------------------------------- | :--------------------------------- |
| `:split` / `:vsplit` (`:sp` / `:vs`) | Horizontal / vertical window split |
| `Ctrl-w w`                           | Cycle to next window               |
| `Ctrl-w h/j/k/l`                     | Move to window in that direction   |
| `Ctrl-w q`                           | Close current window               |
| `:e FILE`                            | Edit a file (new buffer)           |
| `:bn` / `:bp`                        | Next / previous buffer             |
| `:ls`                                | List open buffers                  |
| `:b N`                               | Switch to buffer N                 |

## Saving & quitting

| Command        | Does                                                   |
| :------------- | :----------------------------------------------------- |
| `:w`           | Save                                                   |
| `:w FILE`      | Save as                                                |
| `:q`           | Quit (fails if unsaved changes)                        |
| `:q!`          | Quit, discard changes                                  |
| `:wq` / `:x`   | Save and quit (`:x` only writes if there were changes) |
| `ZZ`           | Save and quit (Normal-mode shortcut for `:x`)          |
| `:qa` / `:qa!` | Quit all windows / force                               |
