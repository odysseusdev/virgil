---
description: how to locate the directory to write a handoff file into. apply before writing any handoff.
---

# resolving the handoff directory

the directory to write into arrives as a relative path (e.g. `.hephaestus`, `docs/handoffs`) — do not invent, rename, or normalise it.

## locating it

- run `git rev-parse --show-toplevel` to find the git root; if the command exits non-zero (not inside a git repo), fall back to using the current working directory as the starting point.
- check for an existing directory at that relative path from the git root first. check the filesystem directly (e.g. `test -d`, `ls`) — never infer existence from `git status` or `git ls-files`, since the directory may be empty, untracked, or gitignored and so invisible to git.
- if not found at the git root, walk upward through parent directories from the git root, checking each level for that same relative path, until it is found or the filesystem root is reached — this covers layouts where the directory sits above the git root.
- use the first existing match. never create a second one alongside it.

## when nothing is found

- do not blindly create the directory.
- stop, report to the caller that the directory could not be located, and state where you propose creating it.
- only create it after the caller confirms, or when the prompt explicitly authorises creating it without confirmation.
