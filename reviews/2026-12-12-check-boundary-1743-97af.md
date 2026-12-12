---
date: 2026-12-12
project: forge
check: boundary
target: projects/forge
reviewer: check boundary (isolated context)
---

# Check (boundary) — projects/forge — 2026-12-12

7 findings

Read: `10-intent.md` (7.39) and `40-solution-design.md` (0.103), both whole.

Shared by every finding, so it is said once here:
- **Rule.** POS.1390 of the forge intent says what goes where: a sentence that would not hold if the thing were built a wholly different way belongs to the solution, and what is wanted or why belongs to the intent. `.claude/skills/forge/states/intent.md` (Aim; Threads and files) and `.claude/skills/forge/states/solution-design.md` (Aim, The shape of an item) say the same from each side.
- **Record.** Each cut gives `projects/forge/10-intent.history.md` one line in the shape of `templates/history.md`: `- <date> | <round's version> | <author> | POS.NNNN | changed | <reason given in the finding> | Was: <the text that leaves, word for word>`. Where a position gains a sentence and nothing leaves, the line carries no `Was`.
- **Not filed before.** The 25 findings of the earlier run of this check (FND.4410 to FND.4660, `reviews/2026-11-10-check-boundary-1846-a281.md`) are all resolved in the ledger; none is reopened here and none of the seven below is among them. No finding of this check is rejected.

## Findings

### FND.5830 — medium — SOL.0510 alone holds that a pull brings every tag of the origin and moves none
- **Where:** projects/forge/40-solution-design.md:1571-1576 (and the Choice, 1595-1599: "the fetch of the tags the principal's word of 2026-12-06")
- **Rule:** POS.1390, the other way round. What must be true after a pull, whatever fetches it, is intent, and no position holds it: POS.1100, POS.0940 and POS.1490 are silent on tags at a pull.
- **Fix:** POS.1100 gains, after "so that every release can be found by its tag, the comparison with the release before and the release on GitHub among what hangs on it.": "A pull brings every tag of the origin to the clone, one set late on a commit the clone already has among them, and moves no tag the clone has."
  - SOL.0510 keeps the mechanism (`forge_repos.fetch_tags`, `git fetch --tags`, no `--force`) and cites POS.1100 for the rule; POS.1100 is already in its Realises.
  - Record: `<date> | <version> | <author> | POS.1100 | changed | the tags a pull brings, standing only in SOL.0510, given their position (POS.1390)`. No `Was`: nothing ceases to hold.

### FND.5840 — medium — POS.1050 carries how `/setup` writes the git configuration, which SOL.0150 holds (cut alone)
- **Where:** projects/forge/10-intent.md:3129-3135
- **Rule:** POS.1390. The script, the git command it goes through and the relative path of a stanza are the mechanism that honours the principle.
- **Fix:** New wording of the sentence: "The forge names no path to the user's global git configuration: what `/setup` writes lands in the file git itself reads, wherever the user keeps his profile (THR.0720)." The rest of the position stands as it is.
  - Leaves, word for word: "`/setup` writes the user's global git configuration only through `scripts/forge-config.py`, which goes through `git config --global` and so lands in the file git itself reads, wherever HOME puts it: the forge names no path to that file, and an identity stanza points to its file by a path relative to it, since a user may keep his profile anywhere and the global file moves with HOME (THR.0720)."
  - Already stands: SOL.0150 (the script, `git config --global`, `path = .gitconfig-<host>` relative to the file; its Choice: "against a path named by the forge, which moves with HOME").
  - Record reason: "the script, the git command and the stanza's path cut; SOL.0150 carries them (POS.1390)".

### FND.5850 — low — SOL.0930 alone holds the licence of the forge's own project
- **Where:** projects/forge/40-solution-design.md:2432-2433
- **Rule:** POS.1390, the other way round. Under which licence a public repository stands is the principal's decision and would hold however the repository were made; POS.0990 gives the licence to the engine only, and POS.1980 and POS.0760 are silent on the project's.
- **Fix:** POS.1980 gains, after "its repository named `forge` so that `/import-project` brings it into `projects/forge` without a rename;": "it stands under the engine's licence (POS.0990);".
  - SOL.0930 keeps "The project carries a copy of the engine's `LICENSE`, CC BY 4.0." as where it is realised; POS.1980 is already in its Realises.
  - Record: `<date> | <version> | <author> | POS.1980 | changed | the licence of the project, standing only in SOL.0930, given its position (POS.1390)`. No `Was`.

### FND.5860 — low — POS.1490 names `forge-status --remote` (cut alone)
- **Where:** projects/forge/10-intent.md:2365-2367
- **Rule:** POS.1390. The same script and flag left POS.1970 by FND.4530.
- **Fix:** New wording of the sentence opening: "The `/forge` map and `/pull` look at the origin of the engine and of the project and say the state of each against it as a fact:". The rest stands.
  - Leaves, word for word: "ask `forge-status --remote` for the state of the engine and of the project against its origin and say it as a fact".
  - Already stands: SOL.0180 (`/pull` asks `forge-status --remote`), SOL.0510 (what the flag does), SOL.0780 (the map and the reflection).
  - Record reason: "the script and its flag cut; SOL.0180, SOL.0510 and SOL.0780 carry them (POS.1390)".

### FND.5870 — low — POS.0550 says the commands of a conflict run "on the hook's ask" (cut alone)
- **Where:** projects/forge/10-intent.md:1833-1835
- **Rule:** POS.1390. The same words left POS.1710 by FND.4420; POS.1200 now says the principle without the mechanism.
- **Fix:** "which run on the hook's ask and the principal's yes (POS.1710, POS.1200)" becomes "which run on the principal's yes (POS.1710, POS.1200)".
  - Leaves, word for word: "the hook's ask and".
  - Already stands: SOL.0520 (the ask and its list of commands), SOL.0840.
  - Record reason: "the hook's ask cut; SOL.0520 carries it (POS.1390)".

### FND.5880 — low — POS.1040 names the conversion script (cut alone)
- **Where:** projects/forge/10-intent.md:3085-3086
- **Rule:** POS.1390. POS.0180 already says the principle, "one script of the forge, never by ad-hoc parsing".
- **Fix:** "Yes: `doc2md` writes `sources/<slug>.md`, and that extract is the source;" becomes "Yes: the extract is written as `sources/<slug>.md` and is the source;".
  - Leaves, word for word: "`doc2md` writes `sources/<slug>.md`, and that extract is the source".
  - Already stands: SOL.0220 (`scripts/doc2md.py`, the output `sources/<slug>.md`, "the source itself").
  - Record reason: "the script cut; SOL.0220 carries it (POS.1390)".

### FND.5890 — low — POS.1940 carries the fixture's flag (cut alone)
- **Where:** projects/forge/10-intent.md:2627
- **Rule:** POS.1390. The same flag left POS.1590 by FND.4650.
- **Fix:** "`fixture: true` in its project file; never a copy of a real project and never under `projects/`." becomes "never a copy of a real project and never under `projects/`."
  - Leaves, word for word: "`fixture: true` in its project file; ".
  - Already stands: SOL.0670 ("A fixture project carries `fixture: true`") and SOL.0830 ("`project.md` with `fixture: true`").
  - Record reason: "the fixture's flag cut; SOL.0670 and SOL.0830 carry it (POS.1390)".
