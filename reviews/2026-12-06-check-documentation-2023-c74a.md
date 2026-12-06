---
date: 2026-12-06
project: forge
check: documentation
target: the engine (docs/ at the engine root, the map projects/forge/docs-map.md)
reviewer: the documentation run
---

# Check (documentation) — the engine — 2026-12-06

2 findings, new; 4 brought to the owners in the map by this run, for
the principal to judge; 9 still open. The run of the release of 7.34:
116 entries, none new, 51 regenerated, 65 kept, none removed; 24
mirrored pages written on Sonnet, 27 derived on the session model,
Opus 5.5. The planner brought the map up to date entry by entry. The
check of the pages: 117 files, no failure at the first run. Nothing
was read again by the run beyond the agents' reports; the pages stand
as the writers wrote them.

## Findings

### FND.5620 — medium — The install entry forbids naming a shell the owner's install line needs
- **Where:** the entry of `docs/start/install.md`: its must-not forbids
  any mention of PowerShell, while the pinned facts give the Windows
  install line of Claude Code as a PowerShell line (`irm … | iex`). The
  writer kept the line, labelled "Windows" without naming the shell,
  and described the hooks as running before every command sent "to a
  shell".
- **Rule:** POS.0120: where an item and what realises it say different
  things, that is a finding; `templates/docs-map.md`, the must-not of
  an entry.
- **Fix:** The must-not narrowed to what it stands for (no PowerShell
  tool of Claude Code named), or the install line given another way.

### FND.5630 — low — Reason not recorded: new places
- **Where:** why the reviewers are kept blind to the conversation
  (`docs/start/what-it-is.md`); why the status must agree with the
  number (`docs/about/versioning-and-history.md`); why each check owns
  one concern, why a check reads a rule at its owner, why a report
  holds findings only (`docs/about/the-check.md`); why a library has no
  chain (`docs/use/share-material-through-a-library.md`); why a failing
  run on GitHub refuses no save
  (`docs/about/what-the-forge-reads-on-github.md`); why the skills, the
  agents, `CLAUDE.md` and the run of `md2video` are not tested, why
  macOS is left out, why a save never runs the tests
  (`docs/about/the-tests.md`); why the size of the core is counted in
  characters, why a catalogue the tree of files already says stands
  nowhere (`docs/about/the-core-and-what-is-read-on-demand.md`); why
  the rule on git binds the forge and not the principal, why
  portability is proved by a run (`docs/about/persistence-in-git.md`);
  why a repository of its own was chosen over a filtered branch, why a
  plugin as the only shape was rejected
  (`docs/about/projects-and-the-engine.md`); why the three readers are
  weighted in their order, why a documentation run asks nothing
  (`docs/about/the-documentation.md`); why state lives in Markdown and
  not in the conversation, why every file has a way of merging, why one
  working folder inside the engine (`docs/extend/what-it-is-made-of.md`);
  why propose-never-decide, honest opinion and recommend-do-not-push
  (`docs/about/working-methods.md`); why a bundle gathers related files
  (`docs/about/sources-and-research.md`); why a recipe names one format
  and never both (`docs/about/the-screenplay-and-its-player.md`); why
  what calls `gh` goes through one module (`docs/extend/add-a-script.md`).
- **Rule:** The documentation contract: a page says that a reason is
  not recorded rather than inventing one.
- **Fix:** The principal's reasons, one sentence each, in the owners
  named.

## Brought to the owners by this run (the principal to judge)
- FND.5510: the entry of the page on a conflict now names `git checkout
  --ours` and `--theirs` as the git hook lists them.
- FND.5520: the screenplay entry follows the header of `md2video.py` for
  the sidebar and forbids SOL.0660's ordering by title card; the design
  still says the other (planner, did not fit).
- FND.5530: fifteen mirrored entries say how an owner's long dash is
  written on a page; whether the owners drop it is still the
  principal's choice.
- FND.5550: `docs/extend/what-it-is-made-of.md` is now an explanation;
  `docs/start/what-it-is.md` and `docs/use/run-the-tests.md` keep their
  kinds, the planner judging that their matter fits them.

## Still open
- FND.5420: the planner's Unowned list stands as at 7.33 (session and
  harness, what Claude is, how the integrator fetches a merge-request
  branch, why a project records no engine version, the reason for
  intent-first, which command runs each script, when each template and
  genre fits, the address of the forge project's own repository), and
  the glossary's writer adds "slug", used everywhere and defined in no
  input of its entry.
- FND.5440: writers still reported claims of their own: a "CLAUDE.md is
  not followed" remedy inferred from a pinned fact
  (`docs/start/install.md`); the creating command `/forge <state>` of
  four templates inferred from the pairing by name
  (`docs/reference/templates.md`); invented "You should now see" lines
  (`docs/use/take-up-what-a-visitor-wrote.md`). The writer of
  `docs/about/the-screenplay-and-its-player.md` reported a reading pace
  given once as "unless the principal wants otherwise" and once as "by
  default"; the writer of `docs/reference/commands.md` placed the line
  on a writing command above the table, where the entry asks for it
  below.
- FND.5460, FND.5560: no owner gained the reasons they list.
- FND.5540: the release-notes recipe still reads the design's history,
  its genre the intent alone.
- FND.5310: the planner carried the owners unchanged since the last map
  without reading them again, as it reported.
- FND.5450: whether every writer read all its inputs again is not shown
  by the run.
- FND.3920: POS.1090 and SOL.0520 still say web access is approved per
  domain; `.claude/settings.json` holds no such rule, as the planner
  reported.
- FND.3160: the pages now say the roster of areas is a library document
  of the instance, cited by path; the planner calls it handled.

## Not raised
- SOL.0530 leaving out `unreachable` among what a release refuses, and
  the planner's older disagreements of design and scripts (SOL.0510,
  SOL.0900, SOL.0170, SOL.0180, SOL.0030), and its carried items (`/man`
  reads files no entry takes, the count of tests in the test skill, the
  mailmap, the three senses of "engine", instance content in the
  owners, the map's template without a Shape line): nothing new of
  them.
