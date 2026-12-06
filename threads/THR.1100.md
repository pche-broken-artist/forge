---
id: THR.1100
concerns: intent
origin: the principal
owner: PCHe
priority: medium
status: closed
---

Whether a hook enforces POS.2220 on the shell, as hook-git.py
enforces the door of git (POS.1200). Today the rule stands in the
intent, in CLAUDE.md (prime directive 10) and in the tools of the
agents the forge runs (renderer, researcher, the reviewers and the
documentation agents have no shell); Claude in the session still
has one, and in the release of 7.34 two agents started as
general-purpose ran nine commands of a shell, each a prompt to the
principal. To be settled: a PreToolUse hook on the Bash and the
PowerShell tool that lets through `python scripts/...` and the
reading of git and refuses everything else with a pointer to Read,
Glob, Grep, Write or Edit, with tests; where it hangs beside
hook-git.py and hook-scripts.py, and what it does with a command it
cannot read. The principal expects it will not work the first time.
Closed when the hook stands with its tests or the intent says why
there is none. Opened 2026-12-06.

2026-12-06, closed: a duplicate of THR.0400, the gate in front of the
tools, open since 2026-09-20 on the same matter; the case and the
hook are continued there.

<!-- Shape: templates/thread.md -->
