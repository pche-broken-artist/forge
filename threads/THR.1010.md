---
id: THR.1010
concerns: intent, solution-design
origin: the principal
owner: PCHe
priority: high
status: closed
---

`/release --auto` needs no permission beyond its one proposition. In
the release of 7.30, on 2026-12-04, `--auto` drew the principal into a
run of the harness's permission prompts, because two steps have no
script and Claude reached for raw commands of his own around them. The
scan of a render: release step 5 stops only on a hit of the scan the
released version did not carry, and `docs-check.py --file` cannot tell
a new hit from a carried one, so the comparison was made by hand with
git; proposal: `--since <ref>`, printing only the hits absent from the
file at that ref. The failed page: `/document` step 6 regenerates a
page that failed "with the failure named in its task", which is a hand
edit of `tmp/docs-tasks/`; proposal: `docs-state.py` takes the
failures of `docs-check.py` and writes them into the tasks itself. A
third slip, the state render written to the engine root and saved
there (moved into the project the same day), came from a relative
`--out`; Claude's proposal: release step 5 names the full path from
the engine root, or the script resolves `--out` against the project.
Claude's own part, not a gap of the forge: the reads he made with
`ls`, `tail` and a compound `git grep` belonged to Read and Grep and
the status script. A release also leaves no trace on GitHub beyond
the commit: no step of `/release` makes a GitHub release or an
announcement, the last release there was v7.13 and the last
announcement v6-last-stable, all of them made by hand, and 7.14 to
7.29 have neither. On the principal's word on 2026-12-05 the release
v7.30 was made by hand with `gh release create`, its tag at the head
of `main`, its body the sections 7.27 to 7.30 of `RELEASE-NOTES.md`,
its announcement in Discussions, Announcements. Both went up
hard-wrapped at 72 columns, broken into short lines, since GitHub
keeps every line break, and were replaced the same day with every
paragraph and list item on one line (`gh release edit`, the
discussion's body through the API); the same slip recurs at every
post, because the forge says only that prose in a document is
hard-wrapped (CLAUDE.md, Document kinds) and nowhere that text posted
to GitHub, an issue, a comment, a release or a discussion, is not.
Claude's proposal: that sentence beside the rule of wrapping in
CLAUDE.md and in the position that owns it, cited by `/github` and by
whatever makes the GitHub release. To settle: whether
every release or only a tagged one gets a GitHub release and an
announcement, what tag a release without one hangs on, which script
makes it, and whether 7.14 to 7.29 are made up. Claude's view: one
GitHub release per release, its body the new sections of the release
notes, made by a script after the push within the one proposition. It
closes when a `--auto` release runs from the tests to its one
proposition with no prompt and makes its GitHub release itself.
Opened 2026-12-04.

2026-12-05: the third slip is settled: release step 5 names the full
path from the engine root, `--out projects/<slug>/renders/state.md`
(`.claude/skills/release/SKILL.md`), the first of the two ways
proposed; the script is left as it is, since its dry run writes
`--out` from the place it is run. Open now: the two steps without a
script, the GitHub release with its announcement, and the sentence on
text posted to GitHub.

2026-12-06: walked with the principal and agreed, nothing of it built
yet. The line: what calls `git` serves any remote and is the
framework's, what calls `gh` serves GitHub alone and is the
development's (`.claude/reference/development.md`). It holds for what
is new: the sentences of `/save`, `/release`, `/pull`, `/forge` and
`/thread` that call a script of the `gh` side stay where they are,
being places of a call, POS.1970 and POS.2070 unchanged, and
development.md gains a paragraph naming the scripts that call `gh`.
Every release is tagged `v<version>`, a major alike (`v8.0`), and the
engine's is announced: a GitHub release with its announcement in
Discussions, its body the sections of `RELEASE-NOTES.md` since the
release before. `--auto` asks at the start whatever can be asked
there, the documentation and at a major that it is one, stops once
before the save as today, and after the principal's word runs to the
end alone: the tag, the push, the wait for CI, the GitHub release; the
stop at the tag of a major goes. The GitHub release is a new
subcommand `release` of `scripts/forge-github.py`, and the script
joins the lines of every paragraph and list item of what it posts, a
reply and a release alike, so that the rule of not wrapping lives in
the script and development.md cites it; no sentence in CLAUDE.md, and
POS.2060 widens by the release. Five steps get a script or a guard:
`docs-check.py --file --since <ref>`; `docs-check.py --tasks`, writing
the failures into the tasks, in place of the `docs-state.py` proposed
above; the reports of the planner and the writers written to files
beside the tasks and printed by one command, a change of both agents
and their contract, since at 7.33 they were dug out of the session's
transcript; the count of pages by model in the summary of
`docs-state.py`, where it is not there already; git through the Bash
tool, said in the per-prompt line and by a branch of `hook-git.py` on
the PowerShell tool, whose refusal today names no way. Made up on
GitHub by the new script, each write on the principal's word: 7.33
with tag, release and announcement, 7.26 with tag and release and no
announcement, nothing older. Read on GitHub that day: 7.26 and 7.33
have neither tag nor release, v7.13 and v7 a release without an
announcement. Open now: the round on the intent that carries this
(POS.1100, POS.2060), the solution design, then the build.

2026-12-06, later: built on branch `thr-1010` and tested, 434 tests
passing, then written into the intent 7.34 on the principal's word
(POS.1100, POS.1200, POS.2060, and POS.2140 new). Beyond the walk the
build gained: the release summary written by Claude, drafted in the
one proposition and opening the body on GitHub; `/pull` fetching
every tag, since git follows a tag only with commits it downloads;
`hook-scripts.py`, by which a script runs without asking only as
committed; and a test that `.claude/` holds no code. A trial on the
principal's machine alone, not the forge's: the PowerShell tool
denied in his `.claude/settings.local.json`, to be judged after a few
sessions by the refusals and the troubles of Git Bash in the
transcripts. Open now: the solution design; the thread closes when a
`--auto` release runs from the tests to its one proposition with no
prompt and makes its release on GitHub itself.

2026-12-06, last: the solution design brought to 0.99 on the
principal's word, handed over to Claude (SOL.0510, SOL.0520,
SOL.0530, SOL.1000, SOL.0460, SOL.0950, SOL.0900, SOL.1080 new), the
choices Claude made marked at their items. Saved on the branch
`thr-1010`; its first run on GitHub failed on Python 3.8,
`Path.write_text` taking no `newline` before 3.10, mended in
`docs-check.py`, `docs-state.py` and `docs-index.py`, the run then
passing. Open now: the merge into `main`, then the release 7.34 by
`/release forge --auto`, which closes the thread if it runs from the
tests to its one proposition with no prompt and makes its release on
GitHub itself.

2026-12-06, closed: the release 7.34 ran by `/release forge --auto`
from `main` and made its release on GitHub itself, `v7.34`
published that day with its body from the release notes (read
through the GitHub API on 2026-12-06). The run was not free of
prompts: the two renders ran as `general-purpose` agents and put
nine commands of a shell to the principal. That cause lies outside
this thread's matter and is settled by THR.1030, closed, where
`/render` and `/research` start agents without a shell; the hook on
the session's own shell stays with THR.0400. What was decided
stands in the intent 7.34 (POS.1100, POS.1200, POS.2060, POS.2140)
and the solution design 0.99 (SOL.0510, SOL.0520, SOL.0530,
SOL.0460, SOL.0900, SOL.0950, SOL.1000, SOL.1080).

<!-- Shape: templates/thread.md -->
