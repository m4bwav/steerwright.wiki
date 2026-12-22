Errors a missing or wrong prerequisite gives, and their fixes.

## Python

- **`'python' is not recognized as the name of a cmdlet`** (Windows) or **`python: command not found`** (macOS, Linux). Python is missing or not on the PATH. See [Install Python](Install-Python). On macOS and Linux, try `python3`.
- **Typing `python` opens the Microsoft Store.** A Windows shortcut stands in for Python. Install it from python.org ([Install Python](Install-Python#windows)).
- **`SyntaxError` when `sw.py` starts.** The Python is older than 3.9. Install a newer one.
- **`No such file or directory` for `sw.py`.** Give the full path to the script inside the plugin folder, or `cd` to that folder first.

## Inbox and tidy

- **The inbox is empty or `tidy` finds nothing after an update from 0.12.** Your name and folders are settings now. See [Settings](Settings#coming-from-012-or-older).
- **`note: no folder to look in for worktrees and branches`.** Pass `--root DIR`, or set `tidy_roots`.
- **`tidy --apply is off until the user has seen the dry run and said yes`.** Look at a dry run, then set `tidy_apply_ok` to `true` in the settings file.
- **`another tidy --apply is running`.** Wait for it. A lock left by a run that was killed is removed by itself.
- **`no inbox source ...`.** The name after `--source` is wrong. The message lists the valid ones.
- **`Unable to create '.git/index.lock': File exists` in one of your clones.** Versions before 0.13.1 could leave this lock behind when a check ran out of time. Make sure that no git command is running there, then delete the file.
