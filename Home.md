Steerwright (version 0.13.1) is an agent plugin for one maker running many projects. It keeps a list of every project, shows how each one is moving on local pages, and asks the keep, table or abandon question once a week. The aim is that each project ends as done, tabled or abandoned rather than drifting.

It reads the files of three sibling plugins and never writes them:

- [askwright](https://github.com/m4bwav/askwright): open and answered questions, and the page where the weekly review asks its question.
- [chainwright](https://github.com/m4bwav/chainwright): running chains, continue prompts and HANDOFF.md.
- [grindwright](https://github.com/m4bwav/grindwright): ledger items by lane and state, which feed the flow charts and the forecast.

None of the three is required. Without them you add projects by hand and keep items with `sw.py item`.

## Pages

- [Getting started](Getting-Started): install, first discovery, opening the pages.
- [Settings](Settings): your name, your project folders and what cleanup may touch.
- [Commands](Commands): every `sw.py` command and option.
- [Command list](Command-List): every command of `sw.py` 0.13.3 with its options, from the tool's own help.
- [Inbox](Inbox): one list of everything that waits on you.
- [Tidy](Tidy): finding and removing leftover worktrees, branches and scratch folders.
- [Troubleshooting](Troubleshooting)
- [FAQ](FAQ)
- [Versions](Versions)
- [Development](Development)
