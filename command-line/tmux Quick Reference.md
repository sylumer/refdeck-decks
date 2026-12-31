---
theme: default
version: 1.0
tags: [tmux, cli, reference]
---

# tmux Quick Reference

All key bindings below assume the default prefix, `Ctrl-b` (written `PREFIX` here — press it, release, then press the following key). Session/window/pane are tmux's three levels of nesting: a **session** contains **windows** (like browser tabs), each window contains **panes** (splits).

## Sessions

| Command (shell)             | Does                      |
| :-------------------------- | :------------------------ |
| `tmux`                      | Start a new session       |
| `tmux new -s NAME`          | Start a new named session |
| `tmux ls`                   | List sessions             |
| `tmux attach -t NAME`       | Attach to a named session |
| `tmux kill-session -t NAME` | Kill a named session      |

| Key                     | Does                            |
| :---------------------- | :------------------------------ |
| `PREFIX d`              | Detach from the current session |
| `PREFIX $`              | Rename current session          |
| `PREFIX s`              | Interactive session picker      |
| `PREFIX (` / `PREFIX )` | Switch to previous/next session |

## Windows

| Key                     | Does                                 |
| :---------------------- | :----------------------------------- |
| `PREFIX c`              | Create a new window                  |
| `PREFIX ,`              | Rename current window                |
| `PREFIX n` / `PREFIX p` | Next / previous window               |
| `PREFIX 0`–`9`          | Jump to window by number             |
| `PREFIX w`              | Interactive window picker            |
| `PREFIX &`              | Kill current window (confirms first) |
| `PREFIX f`              | Find window by name/content          |

## Panes

| Key                         | Does                                                    |
| :-------------------------- | :------------------------------------------------------ |
| `PREFIX %`                  | Split pane side by side                                 |
| `PREFIX "`                  | Split pane stacked (one above the other)                |
| `PREFIX o`                  | Cycle to next pane                                      |
| `PREFIX ;`                  | Toggle between current and last-used pane               |
| `PREFIX ←/→/↑/↓`            | Move to pane in that direction                          |
| `PREFIX q`                  | Briefly show pane numbers (then press a number to jump) |
| `PREFIX z`                  | Zoom current pane to full-window size (toggle)          |
| `PREFIX x`                  | Kill current pane (confirms first)                      |
| `PREFIX {` / `PREFIX }`     | Swap pane with previous/next                            |
| `PREFIX SPACE`              | Cycle pane layouts                                      |
| Drag pane border with mouse | Resize (if `mouse on` is set)                           |
| `PREFIX Ctrl-arrow`         | Resize pane in that direction (repeatable)              |

## Copy mode (scrollback / selection)

| Key               | Does                                                                                             |
| :---------------- | :----------------------------------------------------------------------------------------------- |
| `PREFIX [`        | Enter copy mode (scroll with arrows/Page Up/Down, or `vi`-style `hjkl` if `set -g mode-keys vi`) |
| `q`               | Exit copy mode                                                                                   |
| `SPACE` (vi mode) | Start selection                                                                                  |
| `ENTER` (vi mode) | Copy selection, exit copy mode                                                                   |
| `PREFIX ]`        | Paste most recently copied text                                                                  |
| `/` (vi mode)     | Search forward in scrollback                                                                     |

## Useful config (`~/.tmux.conf`)

```sh
# Remap prefix to Ctrl-a (screen-style)
set -g prefix C-a
unbind C-b
bind C-a send-prefix

# Mouse support (click to select pane, drag to resize, scroll wheel)
set -g mouse on

# vi-style copy-mode keys
set -g mode-keys vi

# Start window/pane numbering at 1, not 0
set -g base-index 1
setw -g pane-base-index 1

# Reload config without restarting tmux
bind r source-file ~/.tmux.conf \; display "Reloaded"
```

## Command mode

`PREFIX :` opens a command prompt for any of these directly, e.g. `:kill-pane`, `:split-window -h`, `:rename-window foo`, `:set -g mouse on`.
