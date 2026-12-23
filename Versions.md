| Version | Changes |
|---|---|
| 0.13.3 | The [inbox](Inbox) reads numbered lists too, and lists under "Waits on", "Waiting for" and "Open, needs". Before, it skipped them without a word. 2026-12-23. |
| 0.13.2 | `sw.py --help` says what each of its 26 commands does. 2026-12-22. |
| 0.13.1 | A git call that runs out of time leaves no lock behind. 2026-12-22. |
| 0.13.0 | Forecasts read only full weeks of the project's own past and name their sample. The inbox counts only what is open, part-answered pages included. `tidy` rates fewer things safe and runs one at a time. `sw.py set`. Name, folders and ports moved to [Settings](Settings). Released together with 0.13.1. |
| 0.12.1 | Activity dates come from the event files in `ai-docs/log/` too. 2026-11-28. |
| 0.12.0 | Pages show a loading state, sort and filter their tables and page long ones. |
| 0.11.0 | `inbox --metrics`: items waiting per week, minutes queued, median age. |
| 0.10.0 | The weekly review page shows what waits on you and the last `tidy` counts. |
| 0.9.0 | [Tidy](Tidy): a dry run that lists leftovers, and `--apply`, off until allowed. |
| 0.8.0 | Buttons on the inbox page that copy the command which clears an item. |
| 0.7.0 | The [inbox](Inbox), as `sw.py inbox` and as a page. 0.7.1, 0.7.2 and 0.8.1 fixed its loading inside askwright's server. |
| 0.6.0 | A project page shows which agents are running and links to the askwright and grindwright pages. |
| 0.5.1 | `apply-review` marks the review set as used in askwright. |
| 0.5.0 | One server: with askwright 0.29.0 or later the pages live inside askwright's. |
| 0.4.0 | Parking lot: status `parked`, `sw.py park`, Projects and Parking lot tabs with one sub-tab per lot. 2026-11-09. |
| 0.3.2 | Dashboard and `status` hide tabled, done and abandoned projects (`/?all=1`, `status --all`); SVG favicon. |
| 0.3.1 | Indefinite tabling, repo-traffic dashboard at `/traffic`, HANDOFF head and continue prompt in review pages, `down` stops a server it did not start. |
| 0.3.0 | `rename`, `apply-review`, milestones, risks, a git and log stand-in chart for projects without a ledger, a faster first load. First GitHub release, 2026-11-09. |
| 0.2.0 | Setup answers applied (grouping, WIP limit 8, stall rule 8 weeks), a gather cache, `merge` and `stall`, unit tests. |

The registry at `~/.steerwright/projects.json` carries over. Coming from 0.12 or older, fill the settings file once: see [Settings](Settings#coming-from-012-or-older).
