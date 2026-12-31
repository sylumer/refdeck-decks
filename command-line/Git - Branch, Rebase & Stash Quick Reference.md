---
theme: default
version: 1.0
tags: [git, cli, reference]
---

# Git — Branch, Rebase & Stash Quick Reference

## Branches

| Command                          | Does                                                                                            |
| :------------------------------- | :---------------------------------------------------------------------------------------------- |
| `git branch`                     | List local branches (`*` marks current)                                                         |
| `git branch -a`                  | List local + remote-tracking branches                                                           |
| `git branch -vv`                 | List with last commit + upstream tracking info                                                  |
| `git switch NAME`                | Switch to an existing branch                                                                    |
| `git switch -c NAME`             | Create and switch to a new branch                                                               |
| `git switch -c NAME origin/NAME` | Create a local branch tracking a remote one                                                     |
| `git checkout NAME`              | Older equivalent of `switch` (also handles file checkout — `switch`/`restore` split that apart) |
| `git branch -d NAME`             | Delete a branch (refuses if unmerged)                                                           |
| `git branch -D NAME`             | Force-delete a branch                                                                           |
| `git branch -m OLD NEW`          | Rename a branch                                                                                 |
| `git push -u origin NAME`        | Push a new branch and set it as upstream                                                        |
| `git push origin --delete NAME`  | Delete a remote branch                                                                          |
| `git remote prune origin`        | Remove stale remote-tracking refs for branches deleted upstream                                 |

## Rebase

| Command                                    | Does                                                                                             |
| :----------------------------------------- | :----------------------------------------------------------------------------------------------- |
| `git rebase main`                          | Replay current branch's commits on top of `main`                                                 |
| `git rebase -i HEAD~N`                     | Interactive rebase of the last N commits (reorder/squash/edit/drop)                              |
| `git rebase -i main`                       | Interactive rebase of everything since diverging from `main`                                     |
| `git rebase --continue`                    | Resume after resolving a conflict during rebase                                                  |
| `git rebase --skip`                        | Skip the current commit entirely during rebase                                                   |
| `git rebase --abort`                       | Bail out and restore the branch to its pre-rebase state                                          |
| `git pull --rebase`                        | Fetch + rebase local commits on top instead of merging                                           |
| `git rebase --onto NEWBASE OLDBASE branch` | Replay `branch`'s commits since `OLDBASE` onto `NEWBASE` (moving a branch to a different parent) |

**Interactive rebase todo verbs**: `pick` (keep as-is), `reword` (keep, edit message), `edit` (pause to amend), `squash`/`fixup` (merge into previous commit — `fixup` discards the message), `drop` (remove the commit).

> **Golden rule**: don't rebase commits that have already been pushed and might be in someone else's history — it rewrites commit hashes, which forces anyone downstream into conflicts.

## Stash

| Command                           | Does                                                                                                    |
| :-------------------------------- | :------------------------------------------------------------------------------------------------------ |
| `git stash`                       | Stash tracked changes (staged + unstaged), restore working tree to `HEAD`                               |
| `git stash -u`                    | Also stash untracked files                                                                              |
| `git stash -a`                    | Also stash ignored files                                                                                |
| `git stash push -m "msg"`         | Stash with a description                                                                                |
| `git stash push -- path/to/file`  | Stash only specific paths                                                                               |
| `git stash list`                  | List all stashes (`stash@{0}` is most recent)                                                           |
| `git stash show -p stash@{0}`     | Show a stash's full diff                                                                                |
| `git stash pop`                   | Apply the most recent stash and remove it from the stash list                                           |
| `git stash apply stash@{N}`       | Apply a stash without removing it from the list                                                         |
| `git stash drop stash@{N}`        | Delete a stash without applying it                                                                      |
| `git stash branch NAME stash@{N}` | Create a new branch from a stash (handy when the stash no longer applies cleanly to the current branch) |
| `git stash clear`                 | Delete all stashes                                                                                      |

## Related everyday commands

| Command                           | Does                                                                                |
| :-------------------------------- | :---------------------------------------------------------------------------------- |
| `git log --oneline --graph --all` | Compact visual history across all branches                                          |
| `git reflog`                      | History of where `HEAD` has pointed — the safety net when a rebase/reset goes wrong |
| `git cherry-pick HASH`            | Apply a specific commit from elsewhere onto the current branch                      |
| `git reset --soft HEAD~1`         | Undo last commit, keep changes staged                                               |
| `git reset --mixed HEAD~1`        | Undo last commit, keep changes unstaged (default mode)                              |
| `git reset --hard HEAD~1`         | Undo last commit, discard changes entirely — destructive                            |
| `git restore --staged FILE`       | Unstage a file without touching its content                                         |
| `git restore FILE`                | Discard working-tree changes to a file — destructive                                |

## Recovering from a bad rebase/reset

`git reflog` records every `HEAD` movement, including ones "lost" by a rebase or hard reset:

```bash
git reflog
git reset --hard HEAD@{2}
```

Nothing is garbage-collected immediately, so a commit that seems to have vanished is almost always still reachable this way for a while.
