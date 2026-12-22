<!-- wikiwright commands: written from the tool's own help. Run the command again instead of editing. -->

Every command of `sw.py` 0.13.2, printed from the tool's own help.

| command | what it does |
|---|---|
| [`discover`](#discover) | propose registry entries from sibling state (askwright projects, chain ledgers, grind states, ai-docs/HANDOFF.md); --apply adds them |
| [`merge`](#merge) | fold projects into one (a group counts once against the WIP limit) |
| [`stall`](#stall) | show or set the stall rule for reviews (default 8 weeks) |
| [`rename`](#rename) | new name and key; the old name still finds its askwright sets |
| [`apply-review`](#apply-review) | carry out answered weekly reviews: keep, table, abandon or done |
| [`milestone`](#milestone) | milestones of a project |
| [`risk`](#risk) | risks of a project |
| [`add`](#add) | register a project |
| [`set`](#set) | change what `add` recorded |
| [`status`](#status) | portfolio or one project: health, activity, open asks, flow |
| [`item`](#item) | steerwright's own remaining-items list (for projects with no grind ledger) |
| [`forecast`](#forecast) | Monte Carlo finish range from past throughput (50/85/95 %) |
| [`review`](#review) | weekly review: progress, stalls, next actions, keep/table/abandon check written as an askwright set under ~/.steerwright/reviews and served |
| [`traffic`](#traffic) | show a repo-traffic dashboard.html at /traffic |
| [`table`](#table) | put a project aside (no --revisit: indefinitely) |
| [`park`](#park) | parking lot: finished-enough work you may pick up again |
| [`abandon`](#abandon) | close a project with a short post-mortem |
| [`done`](#done) | close a finished project |
| [`activate`](#activate) | take a tabled, parked or closed project up again |
| [`wip`](#wip) | show or set the WIP limit on active projects (default 8) |
| [`serve`](#serve) | pages inside askwright's server when installed, else its own |
| [`up`](#up) | start steerwright + askwright dashboard, build chain/grind indexes, open |
| [`down`](#down) | stop only the servers that up started |
| [`inbox`](#inbox) | everything waiting on you across tools (read-only, cached 15 min) |
| [`tidy`](#tidy) | dry run: leftover worktrees, branches, servers, scratch, each safe/ask/keep with why |
| [`shortcut`](#shortcut) | put a file on the desktop that runs `sw.py up` |

## discover

Propose registry entries from sibling state (askwright projects, chain ledgers, grind states, ai-docs/HANDOFF.md); --apply adds them

<details><summary>Usage and options</summary>

```text
usage: sw.py discover [-h] [--root ROOT] [--apply] [--since SINCE] [--no-group]

options:
  -h, --help     show this help message and exit
  --root ROOT    a folder that holds projects (default: discover_roots in config.json, else the
                 current folder)
  --apply
  --since SINCE
  --no-group
```

</details>

## merge

Fold projects into one (a group counts once against the WIP limit)

<details><summary>Usage and options</summary>

```text
usage: sw.py merge [-h] --into INTO names [names ...]

positional arguments:
  names

options:
  -h, --help   show this help message and exit
  --into INTO
```

</details>

## stall

Show or set the stall rule for reviews (default 8 weeks)

<details><summary>Usage and options</summary>

```text
usage: sw.py stall [-h] [weeks]

positional arguments:
  weeks

options:
  -h, --help  show this help message and exit
```

</details>

## rename

New name and key; the old name still finds its askwright sets

<details><summary>Usage and options</summary>

```text
usage: sw.py rename [-h] name new

positional arguments:
  name
  new

options:
  -h, --help  show this help message and exit
```

</details>

## apply-review

Carry out answered weekly reviews: keep, table, abandon or done

<details><summary>Usage and options</summary>

```text
usage: sw.py apply-review [-h] [--dry-run] [name]

positional arguments:
  name

options:
  -h, --help  show this help message and exit
  --dry-run
```

</details>

## milestone

Milestones of a project

<details><summary>Usage and options</summary>

```text
usage: sw.py milestone [-h] [--date DATE] name {add,done,drop} arg

positional arguments:
  name
  {add,done,drop}
  arg

options:
  -h, --help       show this help message and exit
  --date DATE
```

</details>

## risk

Risks of a project

<details><summary>Usage and options</summary>

```text
usage: sw.py risk [-h] [--likelihood {low,med,high}] [--impact {low,med,high}] [--plan PLAN]
                  name {add,close} arg

positional arguments:
  name
  {add,close}
  arg

options:
  -h, --help            show this help message and exit
  --likelihood {low,med,high}
  --impact {low,med,high}
  --plan PLAN
```

</details>

## add

Register a project

<details><summary>Usage and options</summary>

```text
usage: sw.py add [-h] --path PATH
                 [--kind {software,game,film,art,music,writing,engineering,other}] [--goal GOAL]
                 [--done-when DONE_WHEN] [--target TARGET]
                 name

positional arguments:
  name

options:
  -h, --help            show this help message and exit
  --path PATH
  --kind {software,game,film,art,music,writing,engineering,other}
  --goal GOAL
  --done-when DONE_WHEN
  --target TARGET
```

</details>

## set

Change what `add` recorded

<details><summary>Usage and options</summary>

```text
usage: sw.py set [-h] [--goal GOAL] [--done-when DONE_WHEN] [--target TARGET]
                 [--kind {software,game,film,art,music,writing,engineering,other}] [--path PATH]
                 name

positional arguments:
  name

options:
  -h, --help            show this help message and exit
  --goal GOAL
  --done-when DONE_WHEN
  --target TARGET       YYYY-MM-DD, or none
  --kind {software,game,film,art,music,writing,engineering,other}
  --path PATH           one more folder
```

</details>

## status

Portfolio or one project: health, activity, open asks, flow

<details><summary>Usage and options</summary>

```text
usage: sw.py status [-h] [--json] [--all] [name]

positional arguments:
  name

options:
  -h, --help  show this help message and exit
  --json
  --all       include tabled, done and abandoned
```

</details>

## item

Steerwright's own remaining-items list (for projects with no grind ledger)

<details><summary>Usage and options</summary>

```text
usage: sw.py item [-h] name {add,done,drop} arg

positional arguments:
  name
  {add,done,drop}
  arg

options:
  -h, --help       show this help message and exit
```

</details>

## forecast

Monte Carlo finish range from past throughput (50/85/95 %)

<details><summary>Usage and options</summary>

```text
usage: sw.py forecast [-h] [--trials TRIALS] [--weeks WEEKS] name

positional arguments:
  name

options:
  -h, --help       show this help message and exit
  --trials TRIALS
  --weeks WEEKS
```

</details>

## review

Weekly review: progress, stalls, next actions, keep/table/abandon check written as an askwright set under ~/.steerwright/reviews and served

<details><summary>Usage and options</summary>

```text
usage: sw.py review [-h] [--weeks WEEKS] [--no-serve] name

positional arguments:
  name

options:
  -h, --help     show this help message and exit
  --weeks WEEKS
  --no-serve
```

</details>

## traffic

Show a repo-traffic dashboard.html at /traffic

<details><summary>Usage and options</summary>

```text
usage: sw.py traffic [-h] [--off] [path]

positional arguments:
  path

options:
  -h, --help  show this help message and exit
  --off
```

</details>

## table

Put a project aside (no --revisit: indefinitely)

<details><summary>Usage and options</summary>

```text
usage: sw.py table [-h] [--revisit REVISIT] [--wake WAKE] name

positional arguments:
  name

options:
  -h, --help         show this help message and exit
  --revisit REVISIT  YYYY-MM-DD; omit to table indefinitely
  --wake WAKE
```

</details>

## park

Parking lot: finished-enough work you may pick up again

<details><summary>Usage and options</summary>

```text
usage: sw.py park [-h] --lot LOT [--note NOTE] name

positional arguments:
  name

options:
  -h, --help   show this help message and exit
  --lot LOT
  --note NOTE
```

</details>

## abandon

Close a project with a short post-mortem

<details><summary>Usage and options</summary>

```text
usage: sw.py abandon [-h] --why WHY [--keep KEEP] name

positional arguments:
  name

options:
  -h, --help   show this help message and exit
  --why WHY
  --keep KEEP
```

</details>

## done

Close a finished project

<details><summary>Usage and options</summary>

```text
usage: sw.py done [-h] [--note NOTE] name

positional arguments:
  name

options:
  -h, --help   show this help message and exit
  --note NOTE
```

</details>

## activate

Take a tabled, parked or closed project up again

<details><summary>Usage and options</summary>

```text
usage: sw.py activate [-h] name

positional arguments:
  name

options:
  -h, --help  show this help message and exit
```

</details>

## wip

Show or set the WIP limit on active projects (default 8)

<details><summary>Usage and options</summary>

```text
usage: sw.py wip [-h] [n]

positional arguments:
  n

options:
  -h, --help  show this help message and exit
```

</details>

## serve

Pages inside askwright's server when installed, else its own

<details><summary>Usage and options</summary>

```text
usage: sw.py serve [-h] [--port PORT] [--own] [--detach] [--open]

options:
  -h, --help   show this help message and exit
  --port PORT
  --own        its own server, not inside askwright's
  --detach
  --open
```

</details>

## up

Start steerwright + askwright dashboard, build chain/grind indexes, open

<details><summary>Usage and options</summary>

```text
usage: sw.py up [-h] [--no-open]

options:
  -h, --help  show this help message and exit
  --no-open
```

</details>

## down

Stop only the servers that up started

<details><summary>Usage and options</summary>

```text
usage: sw.py down [-h]

options:
  -h, --help  show this help message and exit
```

</details>

## inbox

Everything waiting on you across tools (read-only, cached 15 min)

<details><summary>Usage and options</summary>

```text
usage: sw.py inbox [-h] [--json] [--fresh] [--source SOURCE] [--metrics]

options:
  -h, --help       show this help message and exit
  --json
  --fresh
  --source SOURCE  one collector only (repeatable)
  --metrics        weekly waiting count, minutes and median age, per project
```

</details>

## tidy

Dry run: leftover worktrees, branches, servers, scratch, each safe/ask/keep with why

<details><summary>Usage and options</summary>

```text
usage: sw.py tidy [-h] [--json] [--all] [--only {worktrees,branches,servers,scratch}]
                  [--root ROOT] [--apply]

options:
  -h, --help            show this help message and exit
  --json
  --all                 show kept items too
  --only {worktrees,branches,servers,scratch}
                        one scanner only (repeatable)
  --root ROOT           a folder that holds clones (default: tidy_roots in config.json)
  --apply
```

</details>

## shortcut

Put a file on the desktop that runs `sw.py up`

<details><summary>Usage and options</summary>

```text
usage: sw.py shortcut [-h]

options:
  -h, --help  show this help message and exit
```

</details>
