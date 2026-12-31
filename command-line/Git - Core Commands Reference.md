---
theme: default
version: 1.0
tags: [git, cli, reference]
plugins: [com.thoughtasylum.callout]
---

# Git — Core Commands Reference

## Getting a repo

| Command                   | Does                                                               |
| :------------------------ | :----------------------------------------------------------------- |
| `git init`                | Turn the current directory into a new repo                         |
| `git clone URL`           | Copy a remote repo down, including its full history                |
| `git clone URL DIR`       | Clone into a specific directory name                               |
| `git clone --depth 1 URL` | Shallow clone — only the latest commit, faster for large histories |

## Checking state

| Command             | Does                                                         |
| :------------------ | :----------------------------------------------------------- |
| `git status`        | Show staged/unstaged/untracked changes                       |
| `git status -s`     | Short-format status (`M`/`A`/`??` per file)                  |
| `git diff`          | Unstaged changes vs. the index                               |
| `git diff --staged` | Staged changes vs. the last commit (`--cached` is a synonym) |
| `git diff HEAD~1`   | Changes vs. one commit back                                  |
| `git diff -- PATH`  | Limit a diff to one file or folder                           |
| `git show HASH`     | Show a specific commit's diff and message                    |
| `git log`           | Full commit history                                          |
| `git log --oneline` | One line per commit                                          |
| `git log -p`        | History with full diffs                                      |
| `git log --stat`    | History with per-file change counts                          |
| `git log -n 5`      | Last 5 commits only                                          |
| `git log -- PATH`   | History that touched a specific file                         |

## Staging & committing

| Command                | Does                                                                         |
| :--------------------- | :--------------------------------------------------------------------------- |
| `git add FILE`         | Stage a specific file                                                        |
| `git add .`            | Stage everything in and below the current directory                          |
| `git add -A`           | Stage everything in the whole repo, including deletions                      |
| `git add -p`           | Interactively stage chunks of a file (hunk by hunk)                          |
| `git commit -m "msg"`  | Commit staged changes with a message                                         |
| `git commit -am "msg"` | Stage all tracked changes and commit in one step (skips new/untracked files) |
| `git commit --amend`   | Rewrite the last commit (message and/or staged changes)                      |

{callout type="warning" title="Amend is a rewrite"}
Only `--amend` a commit that hasn't been pushed anywhere else — like rebase, it changes the commit hash.
{/callout}

## Remotes

| Command                       | Does                                                           |
| :---------------------------- | :------------------------------------------------------------- |
| `git remote -v`               | List remotes and their URLs                                    |
| `git remote add NAME URL`     | Add a new remote                                               |
| `git remote remove NAME`      | Remove a remote                                                |
| `git remote rename OLD NEW`   | Rename a remote                                                |
| `git remote set-url NAME URL` | Change a remote's URL                                          |
| `git fetch`                   | Download remote history without merging it into local branches |
| `git fetch --all`             | Fetch from every configured remote                             |

## Push & pull

| Command                     | Does                                                                |
| :-------------------------- | :------------------------------------------------------------------ |
| `git push`                  | Push the current branch to its upstream                             |
| `git push -u origin BRANCH` | Push and set upstream tracking for a new branch                     |
| `git push origin --tags`    | Push all local tags                                                 |
| `git pull`                  | Fetch + merge remote changes into the current branch                |
| `git pull --ff-only`        | Only pull if it can fast-forward (no merge commit); fails otherwise |

## Tags

| Command                         | Does                                                                  |
| :------------------------------ | :-------------------------------------------------------------------- |
| `git tag`                       | List tags                                                             |
| `git tag NAME`                  | Create a lightweight tag on the current commit                        |
| `git tag -a NAME -m "msg"`      | Create an annotated tag (recommended — carries message, author, date) |
| `git tag -a NAME HASH -m "msg"` | Annotate a specific past commit                                       |
| `git tag -d NAME`               | Delete a local tag                                                    |
| `git push origin NAME`          | Push a single tag                                                     |
| `git push origin --delete NAME` | Delete a remote tag                                                   |

## Notes

- `git commit -am` still won't pick up brand-new (untracked) files — that always needs an explicit `git add` first.
- Lightweight vs. annotated tags:
    - **lightweight** is just a named pointer to a commit.
    - **annotated** is a full object with its own message, tagger, and date — annotated is the one to use for *release* tags.
