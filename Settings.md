Settings live in `~/.steerwright/config.json`. The file is optional and so is every key. Write it once, by hand or through the agent.

```json
{
  "owner": "Sam",
  "github_user": "sam-example",
  "discover_roots": ["D:/code"],
  "tidy_roots": ["D:/code"],
  "inbox_backlogs": ["D:/notes/backlog"]
}
```

| Key | What it does |
|---|---|
| `owner` | Your name as notes use it ("Waiting on Sam", `#needs-sam`). Without it every name counts as you. |
| `github_user` | The login whose pull requests the [inbox](Inbox) lists. Without it, the account `gh` is signed in to. |
| `discover_roots` | Folders in which `discover` searches for projects. Without it, the current folder. |
| `tidy_roots` | Folders whose clones [tidy](Tidy) checks. Without it, `tidy` needs `--root`. |
| `inbox_backlogs` | Folders with backlog files in markdown. |
| `inbox_aged_days` | After how many days an inbox item is marked as old. Default 14. |
| `tidy_days` | Younger worktrees and branches are kept. Default 3. |
| `tidy_scratch_days` | A scratch folder is old when no file in it changed for this many days. Default 7. |
| `tidy_keep_ports` | Ports of local servers that `tidy` leaves out of its questions. Default 47630 and 47631, the ports of steerwright and askwright. A list of your own replaces the default. |
| `tidy_apply_ok` | `true` allows `tidy --apply`. Off by default. |
| `groups` | Folders that `discover` proposes as one project, by folder or by a word in the path. |
| `ask_py` | Path of askwright's `ask.py`, when it is not found by itself. |

A group looks like this:

```json
"groups": [{"name": "Films", "kind": "film", "under": ["D:/films"], "contains": ["trailer"]}]
```

## Coming from 0.12 or older

Those versions had one person's name, folders and ports built in. Since 0.13.0 they are settings. Set `owner`, `github_user`, `discover_roots`, `tidy_roots` and `inbox_backlogs` once.

## Environment variables

| Variable | What it does |
|---|---|
| `STEERWRIGHT_HOME` | Another folder for steerwright's own files: registry, settings, reviews, logs. |
| `ASKWRIGHT_HOME`, `CHAINWRIGHT_HOME`, `GRINDWRIGHT_HOME` | Where the sibling plugins keep theirs. Move them too for a trial run, or your real open questions are counted. |
| `STEERWRIGHT_OWN_SERVER` | Set to any value to run steerwright's own server instead of using askwright's. |
