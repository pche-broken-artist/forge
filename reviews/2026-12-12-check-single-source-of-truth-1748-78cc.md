---
date: 2026-12-12
project: forge
check: single-source-of-truth
target: the engine
reviewer: check single-source-of-truth (isolated context)
---

# Check (single-source-of-truth) — the engine root — 2026-12-12

11 findings (10 new, 1 known and parked: FND.0650); 141 files of the operating layer read from disk: CLAUDE.md, the 7 files of `.claude/reference/`, `.claude/settings.json`, 47 skill files (29 commands, 7 state files, 6 genres, 4 contracts, the walkthrough), 19 agent files, 33 templates (`html-player.html` by its header comment), the help headers of 33 scripts (27 commands, 6 modules). Beside them: the single-source rows of the Findings table of projects/forge/ledger.md, my reports of 2026-11-16 and 2026-11-08 in full, and the headings of DEC.0170, DEC.0180, DEC.0340 and DEC.0520.

## Findings

### FND.6000 — medium — The Format placeholder of the recipe skeleton restates how `/render` makes a `png` and a screenplay's file, and the two now differ
- **Where:** templates/recipe.md:36-43 ("A `png` is drawn by the renderer itself in the render's run ... no plain file through a script, no published file"; a `video` or `html-player` "made through `scripts/md2video.py` instead ... it has no published file") against .claude/skills/render/SKILL.md:44-49 (the subagent writes the drawing code into `tmp/` and the session runs it) and :95-105; the same step a third time in .claude/agents/renderer.md:28-30
- **Rule:** One owner per rule, cited by path (CLAUDE.md, prime directive 10; POS.1070); the skeleton "owns the shape only" (templates/recipe.md:14-16), and how a format file is made is `/render` steps 3 and 7.
- **Fix:** Cut the placeholder to the fields a recipe states (reference, page size, pace, date, look, width) and "how each format is made: `.claude/skills/render/SKILL.md`, steps 3 and 7", and let the renderer cite step 3 for the `png`.

### FND.6010 — medium — The development reference restates three things beside naming their owners, and its list of the shared modules has fallen behind
- **Where:** .claude/reference/development.md:23-25 (five modules listed, `forge_shell.py` missing) against .claude/reference/scripts.md:42-44, the index made from the scripts; development.md:41-44 (text posted to GitHub is not hard-wrapped, with its reason, "and the rule lives there alone") against scripts/forge-github.py:34-42; development.md:37-41 (the body and the announcement of a release on GitHub) against .claude/skills/release/SKILL.md:164-173 and forge-github.py:98-116
- **Rule:** POS.1070; the scripts are listed in their index and nowhere else (.claude/reference/repository-layout.md:48-55, POS.2100); a rule in full beside the sentence that names its owner is the pattern of FND.2200.
- **Fix:** immediate fix: the module list becomes "the modules named in `.claude/reference/scripts.md`", the unwrapping rule "`forge-github.py`, its header", and the release on GitHub "made by `/release` step 7".

### FND.6020 — medium — The SAD check's Lens restates the shape of an element and of the Principles line beside its citations of them
- **Where:** .claude/agents/check-sad.md:24-30 (the four category words, `Effect: none` for a used element, an INT's `Domain:`, `Provider:`, `Users:`, `Crosses:` before `Category:`) against .claude/skills/forge/states/sad.md:138-153; check-sad.md:41-43 (replacement named both ways) against sad.md:156-159; check-sad.md:44-46 (a TBC's owner, what would close it, its mark) against sad.md:163-165; check-sad.md:47-51 (met, traded off, open, met and open together) against templates/sad.md:71-76
- **Rule:** A Lens names the owner of each rule and never restates it (.claude/skills/check-contract/SKILL.md, Subject; POS.1120; POS.1070); the pattern of FND.4800, settled for the BRD check's Lens, whose item 4 of this same file (:38-40) already follows.
- **Fix:** Cut items 1, 5, 6 and 7 to what is verified and where the rule stands ("every element in the shape and the order of The shape of an element, every Principles line as `templates/sad.md` has it; every breach a finding"), keeping what is the check's own: what is a fact and not a finding.

### FND.6030 — low — The critic's contract restates sentences of three Aims in its Calibration, beside the citation of each
- **Where:** .claude/skills/critic-contract/SKILL.md:65-68 and :82-84 against .claude/skills/forge/states/assignment.md:28-34 and :126-128; critic-contract/SKILL.md:72-75 against .claude/skills/forge/states/solution-design.md:27-29, nearly word for word; critic-contract/SKILL.md:77-81 against .claude/skills/forge/states/sad.md:37-39 and :147-149
- **Rule:** POS.1070; each artefact's definition owns its rules (CLAUDE.md, Document chain). The copy has already gone stale once: FND.5360 was resolved by bringing the contract's sentence to what the solution design's Aim says today.
- **Fix:** Keep the lists of what is never reported as a defect, each with its citation of the Aim, and drop the sentences that repeat the Aim.

### FND.6040 — low — The SAD template's comments restate the definition in its header and at Decisions
- **Where:** templates/sad.md:16-19 (every element once, what a layer above holds cited by ID and never restated, the approval the instance's act) against .claude/skills/forge/states/sad.md:34-39 and :129-132; templates/sad.md:25-28 (the impact a render of the genre `sad-impact`, never kept here) against sad.md:97-102; templates/sad.md:85-90 (one line per decision, cited where it was made, with the elements it bears on, no decision of the SAD's own, the ID alone) against sad.md:160-162, nearly word for word
- **Rule:** POS.1070; the template says what comes out, the definition owns the rules (CLAUDE.md, Document chain); the pattern of FND.4210, settled for the BRD template.
- **Fix:** Cut each comment to what the section holds and one citation of the definition (Aim, Instruments, The shape of an element).

### FND.6050 — low — The `/github` skill restates what the script does with a pull request, straight after saying that this is its header's
- **Where:** .claude/skills/github/SKILL.md:26-31 (the head fetched into a ref that is no branch, how it stands against the base, the two commands the script prints, a pull request of another repository named with its command) against scripts/forge-github.py:58-85; the skill's own sentence at :9-10 gives the header what the script does
- **Rule:** POS.1070; a script is described by its header and the skill that runs it cites it; the pattern of FND.4290.
- **Fix:** immediate fix: step 1 says "of a pull request the script also fetches the head and prints how to read the change with git (its header); the change is read before anything is said of it".

### FND.6060 — low — The release skill states the rules of `--auto` and of the advisory check twice within the file
- **Where:** .claude/skills/release/SKILL.md:21-34 (the opening paragraph on `--auto`) against the steps: the question on the documentation at :24-27 and :104-107, the one proposition before the save at :28-29, :83-84, :130-132 and :159-163, "nothing is parked on the principal's behalf" at :33 and :86-87, the model and the size said at :31-32 and :106-107; the closing paragraph :178-180 against step 2 at :75-77; the order of the steps written out at :16-19 above the steps themselves
- **Rule:** POS.1070; a rule echoed in two places of one file is the pattern of FND.0620 and FND.4270.
- **Fix:** Let the opening paragraph say only what `--auto` is and that each step says what it does under it, and drop the closing paragraph for its citation in step 2.

### FND.6070 — low — The launch of a reviewer is written out in three commands with the kind swapped
- **Where:** .claude/skills/check/SKILL.md:31-35, .claude/skills/critique/SKILL.md:30-35, .claude/skills/challenge/SKILL.md:27-32 (each: the ledger remade first so that the agent reads a current file, SOL.0680; the subagent invoked on the project; only the project path and the target passed, nothing else)
- **Rule:** POS.1070; the same steps in two places whatever the wording; the pattern of FND.4230, which gave the filing of a report one owner in `/check` step 1 and left the launch beside it in three.
- **Fix:** Let `/critique` and `/challenge` say "launched as `/check` launches a check (`.claude/skills/check/SKILL.md`)", each keeping only its agent's name and how its target is named.

### FND.6080 — low — The light check's Lens carries the rule of the history archive, which no other file owns
- **Where:** .claude/agents/check-light.md:23-29 (a companion written before the log keeps its table, moves as it stands to `<file>.history.archive.md`, immutable from then on, the log beginning with the next version, the history of an item a search of both); the only other mentions are the file's line in .claude/reference/project-layout.md:36-37 and an input line of templates/recipe-release-notes.md:19-21
- **Rule:** A Lens names the owner of each rule (check-contract, Subject; POS.1120); where a rule has no owner the finding proposes one (POS.1070).
- **Fix:** Give the rule a home in the comment of templates/history.md, or in CLAUDE.md, Versioning & status, beside the history companion, and let the Lens cite it.

### FND.6090 — low — Five one-liners have a second home
- **Where:** (1) The words of a repository's state against its origin: .claude/skills/forge/SKILL.md:52-54 and .claude/skills/pull/SKILL.md:15-17, the second with "not under git" and the first without, against scripts/forge-status.py:31-35. (2) The states and the default of a work product: .claude/skills/work/SKILL.md:25 and :34-35 against templates/ledger.md:65-69. (3) What a check does not judge: .claude/skills/check/SKILL.md:66-67 against .claude/skills/check-contract/SKILL.md, Subject, and CLAUDE.md, Isolated reviewers. (4) What a project's `.gitignore` holds: .claude/skills/new-project/SKILL.md:31-34 against templates/gitignore:3-8. (5) "A declined recommendation is not re-argued without new facts": .claude/skills/walkthrough/SKILL.md:37-39 against CLAUDE.md:205-207.
- **Rule:** POS.1070; a reminder names its owner and does not restate it (FND.1150).
- **Fix:** immediate fix: (1) both say "in the words of POS.1490, as the script prints them"; (2) "its state, as the ledger's Work table has it (`templates/ledger.md`)"; (3) drop the paragraph; (4) "`.gitignore` from `templates/gitignore`"; (5) keep the citation, drop the sentence.

### low — Genre checklists repeat the rules their skeletons carry: one more genre since the last naming
- **Where:** as filed, and new: .claude/skills/recipe/genres/sad-impact.md:11-19 (the render made from the elements alone and adding none, every building block and interface with its category and effect, an element without a category and an interface with an end outside the inventory marked) against templates/recipe-sad-impact.md:20-26
- **Rule:** POS.1070; a genre file "carries the elicitation checklist and points at the canonical skeleton" (.claude/skills/recipe/SKILL.md:7-9).
- **Fix:** as filed: let the genre file ask its questions and leave what every recipe of the genre keeps to the skeleton it points at.
- **Known as:** FND.0650, still open (parked)

## Facts
- FND.2920 (the verdict line written out in CLAUDE.md beside the walkthrough skill) is rejected by DEC.0340 and FND.4840 (the sentence on a question that asks the principal to decide) by DEC.0520; neither is raised. FND.0710 (DEC.0170) and the caveat part of FND.0720 (DEC.0180) likewise.
