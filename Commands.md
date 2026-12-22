All commands run as `python skills/steerwright/scripts/sw.py COMMAND`. This list matches `sw.py --help` for 0.13.1. Most commands print JSON. A wrong date, id, kind or source is refused with the valid ones.

## Registry

| Command | What it does |
|---|---|
| `discover [--root DIR] [--since DAYS] [--no-group] [--apply]` | Proposes projects from the three sibling plugins and from folders that hold an `ai-docs/HANDOFF.md`. It looks under `--root` (can be given more than once), else under `discover_roots` from [Settings](Settings), else in the current folder. `--since` defaults to 30 days. Nothing is written without `--apply`. |
| `add NAME --path DIR [--kind K] [--goal G] [--done-when D] [--target YYYY-MM-DD]` | Adds a project. Kinds: software, game, film, art, music, writing, engineering, other (the default). |
| `set NAME [--goal G] [--done-when D] [--target YYYY-MM-DD] [--kind K] [--path DIR]` | Changes a project after `add`. `--target none` clears the date, `--path` adds one more folder. |
| `rename NAME NEW` | Renames a project. |
| `merge NAME... --into NAME` | Folds projects into one that exists, with their items, milestones and risks. A group counts once against the WIP limit. |

## Status and forecast

| Command | What it does |
|---|---|
| `status [NAME] [--json] [--all]` | The portfolio, or one project: health, activity, open questions, items left. `--all` includes tabled, done and abandoned projects. |
| `forecast NAME [--trials N] [--weeks N]` | A finish range as 50, 85 and 95 % dates. Defaults: 10000 trials, at most 12 weeks of history. |

The forecast draws from full 7-day periods of the project's own past, ending yesterday. A project younger than 8 weeks is measured in single days, and one younger than 8 days gets no forecast. The output names its sample:

```text
$ sw.py forecast my-game
{
 "remaining": 12,
 "p50": { "weeks": 3, "days": 21, "date": "2027-01-12" },
 "p85": { "weeks": 3, "days": 21, "date": "2027-01-12" },
 "p95": { "weeks": 3, "days": 21, "date": "2027-01-12" },
 "sample": { "unit": "week", "n": 10, "finished": 49, "from": "2026-10-13", "to": "2026-12-21" },
 ...
}
```

This project finished 4 to 6 items every week for ten weeks, so all three dates fall in the same week. An uneven history spreads them.

## Items, milestones, risks

| Command | What it does |
|---|---|
| `item NAME add TITLE`, `item NAME done ID`, `item NAME drop ID` | Steerwright's own list of remaining items, for projects with no grindwright ledger. |
| `milestone NAME add TITLE [--date YYYY-MM-DD]`, also `done` and `drop` | Milestones shown on the project page. |
| `risk NAME add TEXT [--likelihood low/med/high] [--impact low/med/high] [--plan TEXT]`, `risk NAME close ID` | The risk list. Likelihood and impact default to med. |

Where a command takes an id, the title works too: `item "My film" done "Storyboard"`.

## Reviews and status changes

| Command | What it does |
|---|---|
| `review NAME [--weeks N] [--no-serve]` | Writes the weekly review as an askwright set and serves it. It flags no progress for the stall period, an 85 % forecast past the target, going over the WIP limit, a missing definition of done, and open questions. |
| `apply-review [NAME] [--dry-run]` | Applies answered review sets. Keep stores the next three actions, table stores the revisit date and wake condition, abandon writes the post-mortem. |
| `table NAME [--revisit YYYY-MM-DD] [--wake TEXT]` | Tables a project until a date or condition. Without `--revisit` it never wakes on its own. |
| `park NAME --lot LOT [--note TEXT]` | Moves a project to the parking lot (a named lot such as "Video projects"). Parked projects stay off the main table, the WIP count and stall reviews. |
| `abandon NAME --why TEXT [--keep TEXT]` | Closes a project with a short post-mortem. |
| `done NAME [--note TEXT]` | Marks a project finished. |
| `activate NAME` | Makes a tabled, parked or closed project active again. |

## Limits

| Command | What it does |
|---|---|
| `wip [N]` | Shows or sets the limit on active projects. Default 8. |
| `stall [WEEKS]` | Shows or sets how many weeks without progress a review flags. Default 8. |

On a fresh registry with one project added, `wip` printed `{"wip_limit": 8, "active": 1}` and `stall` printed `{"stall_weeks": 8}`.

## Across all projects

| Command | What it does |
|---|---|
| `inbox [--json] [--fresh] [--source NAME] [--metrics]` | Everything that waits on you, oldest first. See [Inbox](Inbox). |
| `tidy [--only KIND] [--root DIR] [--all] [--json] [--apply]` | Leftover worktrees, branches, servers and scratch folders. A dry run unless you pass `--apply`. See [Tidy](Tidy). |

## Pages

| Command | What it does |
|---|---|
| `up [--no-open]` | Starts the page servers, rebuilds the chainwright and grindwright indexes, and opens the main page. |
| `down` | Stops the processes `up` started, by process number, and steerwright's own server. |
| `serve [--port P] [--own] [--detach] [--open]` | Serves the pages only. With askwright 0.29.0 or later they live inside its server at `http://127.0.0.1:47631/steer/`. Otherwise, or with `--own` or `--port`, steerwright runs its own server on 127.0.0.1, port 47630 unless set. |
| `shortcut` | Writes a desktop `.cmd` that runs `up` (Windows). |
| `traffic [PATH] [--off]` | Points the main page at a repo-traffic dashboard (a clone folder or its `data/dashboard.html`), served at `/traffic`. |
| `--version` | Prints the version. |
