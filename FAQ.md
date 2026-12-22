## Will steerwright change a project's status by itself?

No. Status changes come from your answers on a review page or from a command you run. A review's suggested answer is a low-confidence guess, and an unanswered question stays unanswered.

## Does it edit askwright, chainwright or grindwright files?

No. It only reads them.

## My project has no grindwright ledger. Do the charts still work?

Partly. Without a ledger the project page uses git commits and log entries as a stand-in. That chart shows activity, not scope. Add items with `sw.py item` to give it scope.

## Why is the forecast a range?

It is a Monte Carlo run over the project's own past weeks, so it gives 50, 85 and 95 % dates. One date would hide the uncertainty. The output says how many weeks it drew from.

## Can other machines reach the pages?

No. They bind 127.0.0.1.

## How do I move the registry?

Set `STEERWRIGHT_HOME` to another folder.

## Why does my new project have no forecast?

It needs 8 full days of history. Until it is 8 weeks old it is measured in single days, which gives wide ranges.

## Can `tidy` delete my work?

A plain `tidy` deletes nothing. `tidy --apply` is off until you allow it, and then removes only what is merged and clean, empty or stale. Uncommitted changes and unmerged commits are kept. See [Tidy](Tidy).

## Does the weekly review run on a schedule?

No. Run `sw.py review NAME` when you want one.
