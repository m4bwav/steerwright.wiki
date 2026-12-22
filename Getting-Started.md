New to this? Do these in order, skipping any you already have.

1. Python 3.9 or later. Skip if `python --version` prints 3.9 or later; otherwise see [Install Python](Install-Python).
2. The plugin, as in [Install](#install) below. Nothing else is needed.

Stuck? See [Troubleshooting](Troubleshooting).

## Needs

Python 3.9 or later. The script uses the standard library only.

## Install

Add the repository as a plugin source in Claude Code and install `steerwright`. The skill loads on requests such as "how are my projects doing" or "review my projects". The script lives at `skills/steerwright/scripts/sw.py`.

## Set it up once

Write your name and your project folders into `~/.steerwright/config.json`:

```json
{
  "owner": "Sam",
  "discover_roots": ["D:/code"],
  "tidy_roots": ["D:/code"]
}
```

Everything in that file is optional. [Settings](Settings) lists the other keys.

## First run

Discovery only proposes entries until you pass `--apply`:

```sh
python skills/steerwright/scripts/sw.py discover
python skills/steerwright/scripts/sw.py discover --apply
```

It looks at askwright projects, chain ledgers, grind states and `ai-docs/HANDOFF.md` files with activity in the last 30 days (`--since` changes that). Folders that hold plugins or skills are proposed as one project unless you pass `--no-group`.

Add a project by hand:

```sh
python skills/steerwright/scripts/sw.py add "My game" --path D:/code/mygame --kind game --goal "Ship a demo" --done-when "Demo on itch.io" --target 2026-12-01
```

## Open the pages

```sh
python skills/steerwright/scripts/sw.py up
```

This starts the page servers, rebuilds the chainwright and grindwright indexes and opens the main page in a browser. With askwright 0.29.0 or later installed, the pages live inside its server at `http://127.0.0.1:47631/steer/`. Without it, steerwright runs its own on port 47630.

`sw.py down` stops what `up` started. `sw.py shortcut` writes a desktop `.cmd` that runs `up` (Windows).

## See what waits on you

```sh
python skills/steerwright/scripts/sw.py inbox
```

Pull requests, unanswered decision pages, handoff notes and blocked chains in one list, oldest first. See [Inbox](Inbox).

## Where things are kept

The registry is `~/.steerwright/projects.json`. Set `STEERWRIGHT_HOME` to keep it somewhere else. Weekly review sets are written under `~/.steerwright/reviews`.
