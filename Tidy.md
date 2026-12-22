Agent sessions leave things behind: git worktrees, merged branches, local servers and scratch folders. `sw.py tidy` finds them and says which are safe to remove. Without `--apply` it changes nothing.

```sh
python skills/steerwright/scripts/sw.py tidy --root D:/code --only worktrees --all
```

```text
dry run: 0 safe (--apply would remove 0), 0 need your word, 1 keep
keep worktree my-game worktree my-game-old (old-idea)                      young (0.0 d); a session may still use it
```

Without `--only` and `--all` it runs all four scanners and hides what it keeps.

It looks at the clones directly under `--root`, or under `tidy_roots` from [Settings](Settings). With neither, only servers and scratch folders are scanned.

## The three verdicts

| Verdict | Meaning |
|---|---|
| `safe` | Merged and clean, an empty folder, or a stale record. For a scratch folder: no file in it changed for 7 days. |
| `ask` | Only you can say: files left in a worktree folder, a branch whose last commit is not in its merged pull request, any local server. |
| `keep` | Uncommitted changes, commits that are not merged, or touched in the last 3 days. Hidden unless you pass `--all`. |

The scanners are `worktrees`, `branches`, `servers` and `scratch`. `--only` can be given more than once.

## Removing

`tidy --apply` removes the `safe` items and nothing else. It is off until you allow it. Look at a dry run first, then put `"tidy_apply_ok": true` into `~/.steerwright/config.json`.

- It scans again and rechecks each item just before the step.
- Worktrees go through `git worktree remove` without `--force`.
- It never touches a remote or stops a server.
- One run at a time.
- Each step is written to `~/.steerwright/tidy-log.jsonl` with a note on how to undo it. A removed scratch folder cannot be brought back.
