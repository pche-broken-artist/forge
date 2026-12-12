---
date: 2026-12-12
project: forge
check: documentation
target: the engine (docs/ at the engine root, the map projects/forge/docs-map.md)
reviewer: the documentation run
---

# Check (documentation) — the engine — 2026-12-12

5 findings, new; 6 still open. The run of the release of 7.41: 118
entries, 2 new (`docs/use/write-a-sad.md`, `docs/about/the-sad.md`),
97 regenerated, 19 kept, none removed; 44 mirrored pages written on
Sonnet, 55 derived on the session model, Opus 5.5. The planner brought
the map up to date entry by entry. The check of the pages: 119 files,
no failure at the first run. Nothing was read again by the run beyond
the agents' reports; the pages stand as the writers wrote them.

## Findings

### FND.6150 — medium — Owners that disagree, new this run
- **Where:** POS.2040 says only the solution design and the work
  specification state what would close a question, while the SAD's
  definition asks the SAD to say it too; `docs/about/open-questions.md`
  follows the definition (planner, did not fit). The thread skill
  names threads opened from issues and discussions only, while the
  github skill opens one from a pull request as well; each page follows
  its own owner (planner). The brief's definition calls the wide
  exploration around a brief "the finding", a word the documentation
  contract keeps for a reviewer's result; `docs/about/the-brief.md`
  says "the exploration" (writer).
- **Rule:** POS.0120: where an item and what realises it say different
  things, that is a finding.
- **Fix:** POS.2040 and the thread skill brought to the SAD's
  definition and the github skill, or those to them; the brief's
  definition given another word.

### FND.6160 — medium — Glossary lines whose word no owner defines
- **Where:** `docs/reference/glossary.md`: "origin" (Git and GitHub) is
  defined by no input; the writer read its meaning from the header of
  `scripts/forge-status.py` and the pull skill, against the entry's
  must-not on definitions drawn from use. "Instance" is defined only in
  the documentation contract's word list, by no file of the operating
  layer.
- **Rule:** POS.1450: a fact without an owner waits for the principal
  to give it a home.
- **Fix:** Each word defined in one sentence by an owner, or its line
  dropped from the entry.

### FND.6170 — medium — Entries ask for what the page outline has no place for
- **Where:** the entries of `docs/about/the-intent.md`,
  `docs/about/the-assignment.md` and `docs/about/the-solution-design.md`
  carry kind explanation while their `says` asks for an artefact page;
  the writers took the artefact outline. The artefact outline has no
  heading for the worked example, the reviewers or a neighbouring
  artefact (`docs/about/the-sad.md`, `docs/about/the-brd.md`,
  `docs/about/the-user-stories.md`), and the add outline none for the
  worked example or for what goes wrong
  (`docs/extend/add-an-engine.md`, `docs/extend/add-a-command.md`);
  each writer placed the matter where it judged best, so pages of one
  kind differ in their headings.
- **Rule:** `templates/docs-map.md`, the kind of an entry and its
  outline; the writer's outlines in `.claude/agents/docs-writer.md`.
- **Fix:** The outlines given the headings the entries ask for, or the
  entries brought to the outlines.

### FND.6180 — low — Reason not recorded: new places
- **Where:** why the SAD restates nothing of the layers above, makes
  no decision of its own, never guesses `Owner:` and `Model:`, keeps
  its labels and category words English, keeps its tailoring in the
  project's recipe, and why the engine carries no board, and why the
  layer it draws on never changes for its sake
  (`docs/about/the-sad.md`); why the four layers that carry the mark
  of an open question are those four (`docs/about/open-questions.md`);
  why the way to a position is kept out of it
  (`docs/about/the-intent.md`); why the synthesis of a research gathers
  the Unexpected before any judgement (`docs/about/the-research.md`);
  why the dispatcher of `/recipe` never changes
  (`docs/extend/add-a-recipe-genre.md`); why the header of a module is
  free and why a script never installs a tool
  (`docs/extend/add-a-script.md`). The other places the writers named
  repeat those of FND.5330, FND.5460, FND.5560 and FND.5630.
- **Rule:** The documentation contract: a page says that a reason is
  not recorded rather than inventing one.
- **Fix:** The principal's reasons, one sentence each, in the owners
  named.

### FND.6190 — low — Pages keep slips their writers reported
- **Where:** `docs/extend/add-a-script.md` states two rules without a
  reason and without the sentence that none is recorded;
  `docs/about/the-sad.md` and `docs/about/the-solution-design.md` do
  the same at one rule each; `docs/about/the-intent.md` says it in
  other words than the contract's and shows the template's placeholder
  `POS.0010` in its worked example; `docs/about/isolated-reviewers.md`
  keeps two possessives without their noun. The check of the pages does
  not see any of them.
- **Rule:** The documentation contract: the sentence of a page, and no
  ID of the chain on a page.
- **Fix:** The pages regenerated at the next run; whether the check of
  the pages learns to see the missing sentence is the principal's
  choice.

## Still open
- FND.5420: the planner's Unowned list stands as before (session and
  harness, what Claude is, how the integrator fetches a merge-request
  branch, why a project records no engine version, the reason for
  intent-first, which command runs each script, when each template and
  genre fits, the address of the forge project's own repository);
  writers glossed "session" on their own
  (`docs/start/what-it-is.md`,
  `docs/about/the-screenplay-and-its-player.md`).
- FND.5440: writers still reported claims of their own: the typed form
  `/ingest <path> <slug>` for citing another project's document
  (`docs/use/share-material-through-a-library.md`); that Claude takes up
  the step of a conflict as soon as it meets it
  (`docs/use/settle-a-conflict.md`); the folder name after a clone
  (`docs/start/install.md`); the creating command of the templates
  (`docs/reference/templates.md`); the reading of REJ.0160's
  "two-command shape" (`docs/about/renders-and-recipes.md`); the file
  number of the user stories in a gap of ten
  (`docs/about/the-document-chain.md`).
- FND.5540: the release-notes recipe and its genre still disagree.
- FND.5310: the planner carried every owner it did not name unchanged
  since the last map without reading it again, as it reported.
- FND.3920: POS.1090 and SOL.0520 still say web access is approved per
  domain; `.claude/settings.json` holds no such rule.
- FND.5330, FND.5460, FND.5560, FND.5630: no owner gained the reasons
  they list.

## Not raised
- The planner's older disagreements of design and scripts (SOL.0510,
  SOL.0900, SOL.0170, SOL.0180, SOL.0660, SOL.0530) and its carried
  items (`/man` reads files no entry takes, the count of tests in the
  test skill, the mailmap, the three senses of "engine", instance
  content in the owners, the map's template without a Shape line,
  explanation pages in how-to sections): nothing new of them.
- The publish skill was read by the planner as modified and
  uncommitted: it is the auto-fix of FND.6100 in this release.
