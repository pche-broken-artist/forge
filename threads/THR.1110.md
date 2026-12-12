---
id: THR.1110
concerns: intent, solution-design
origin: the principal
owner: PCHe
priority: medium
status: closed
---

`/github` reads a pull request as well. Today it does not:
`scripts/forge-github.py read` refuses a number that is a pull
request, and the skill says a pull request is the integrator's with
git, while the map reports an open pull request from
`forge-status.py --remote` and offers `/github <number>` for what
waits on GitHub. The case of 2026-12-06: two pull requests of one
contributor, one on the engine and one on the forge's own project,
each needing the other; they were read by Claude's own commands, a
`git fetch` of the pull request's head without a local branch, then
`log`, `diff` and a trial merge in memory, which the hook lets
through as reading. To be settled: what a reading of a pull request
gives, its text and comments, its commits and changed files, the
difference against `main`, whether it merges cleanly, and the pull
request of the other repository it belongs with; whether one reply
is posted to it as to an issue; and that the merge itself stays
git's and the integrator's, the step of a conflict the save
skill's. It changes the position on GitHub (POS.2060) and its part
of the design (SOL.1000), then the skill, the script and its tests.
It answers half of the parked finding FND.3580 (DEC.0390), how a
merge request's branch reaches the integrator's clone; how the
merge is started there stays that finding's. Closed when a pull
request is read through `/github` and the map's offer holds.
Opened 2026-12-06.

2026-12-12: closed. `/github <number>` reads a pull request:
`scripts/forge-github.py read` finds it after a discussion and an
issue, prints it with its commits, files, reviews and comments,
fetches its head into `refs/pull/<number>/head`, says how it stands
against the base here with a merge tried in memory, and names the
pull request of another repository its text names; `reply` posts to
it as to an issue; the merge stays git's and the integrator's. Both
pull requests of 2026-12-06 were read through it. What was decided
stands in POS.2060 (intent 7.37) and SOL.1000 (design 0.101), the
skill `/github` and the header of the script. Of the parked FND.3580
(DEC.0390) the first half, how a merge request's branch reaches the
integrator's clone, is answered for GitHub by that fetch; how the
merge is started there stays that finding's. How a pull request is
judged, whether to take it and what to finish first, has no
procedure and was no part of this thread.

<!-- Shape: templates/thread.md -->
