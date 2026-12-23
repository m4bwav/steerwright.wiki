The inbox is one list of everything that waits on you, across all projects. It only reads. Clearing an item happens in the tool that owns it.

```sh
python skills/steerwright/scripts/sw.py inbox
```

```text
3 waiting, about 12 minutes of your time
  0.0d  handoff        my-game                Pick the title font.
  0.0d  handoff        my-game                Publish the demo build on itch.io.
  0.0d  backlog        -                      Decide whether the game needs a map
```

The same list is a page: "Waiting on you" in the tabs, or `/inbox`. It adds filters by project, kind and source, a lane for what takes under two minutes, and a link to each thing. Its buttons copy the askwright command that clears an item. They do not run it.

## Where items come from

| Source | What counts |
|---|---|
| `prs` | Open pull requests that are assigned to you, that ask for your review, or that carry the label `needs-review` in your own repositories. Needs the `gh` command line, signed in. |
| `ask-unanswered` | askwright pages with a visible question that has no answer. A page with some answers is listed as "2 of 5 still open". |
| `ask` | Answered askwright pages that no session has used yet. |
| `grind` | Lines for you in grindwright's `WAITING.md`. |
| `handoff` | Bullets and numbered lines under a `## Waiting on Sam` heading in a project's `ai-docs/HANDOFF.md`. Since 0.13.3 also under "Waits on Sam", "Waiting for Sam" and "Open, needs Sam". |
| `backlog` | Open checkboxes tagged `#needs-sam` in the files of the `inbox_backlogs` folders. `#S`, `#M` or `#L` gives the size. |
| `chain` | chainwright chains that are blocked. |
| `evergreen` | One line when skills are due for a refresh. That is agent work and counts no minutes. |

"Sam" stands for the `owner` in [Settings](Settings). Without an owner every name counts as you.

## Options

| Option | What it does |
|---|---|
| `--fresh` | Reads the sources again. Otherwise the last result is used for 15 minutes. |
| `--source NAME` | One source only. Can be given more than once. |
| `--metrics` | Items waiting per week, minutes queued and median age, per project. Weeks before the first snapshot are worked out from today's ages and are a lower bound. |
| `--json` | The full list for a script. |

A source that fails leaves a note, and the others are still listed.
