---
id: THR.0190
concerns: intent
origin: research/2026-08-29-claude-code-packaging.md
owner: PCHe
priority: medium
status: closed
---

A plugin as a later distribution layer. Claude Code
plugins would give the only real upgrade channel and project =
repository, but a plugin carries no `CLAUDE.md`, and commands are
discovered only up to the repository root — so it forces changes
nobody needs yet: shortening the core to a bootstrap skill injected by
a SessionStart hook (as Superpowers does; its repository `CLAUDE.md`
is for contributors only), rewriting the commands from
`projects/<slug>/` to the repository root, solving multi-project
operations. A `CLAUDE.md` split is not a cheap step: 435 lines, and
moving half the rules from always-on to on-demand is a behaviour
change ("200 lines" is a recommendation, not a limit). `@import` of
the forge `CLAUDE.md` into a user's works but carries only
`CLAUDE.md`, not commands and agents. No preparation now; taken up
when `forge-pull` proves an insufficient upgrade channel. Research:
`2026-08-29-claude-code-packaging.md`,
`2026-08-29-framework-distribution-in-the-field.md`. Opened
2026-08-29.

2026-09-14: to be merged into the brief `engine-split` (THR.0230),
after THR.0350 (closed 2026-10-11). The research
above answered a different question — how
the forge reaches users with projects of their own, where the clone
with nested repositories won (POS.0940), rightly — and is not
reused for the three-layer question; that question gets research of
its own.

2026-09-28, from `00-brief-elicitation.md`: the objections
recorded here largely fall once CLAUDE.md stays in the engine and
a framework is a package of instances; for the brief
`engine-split`.

2026-12-06, closed: continued in THR.0230, as that thread said on
2026-09-26 it would be at the birth of the brief `engine-split`
(2026-11-13), which this thread outlived by an oversight. Nothing
was decided here. What it found, a plugin carrying no CLAUDE.md, a
bootstrap skill by a SessionStart hook, `@import` carrying
CLAUDE.md alone, stands in THR.0230 among the ways the engine
reaches a framework; the plugin as a step of the forge's growth
stands in THR.0850.

<!-- A thread (POS.1680), one file per thread in threads/; the header
is its state: what it concerns, where it came from, whether it is
open. The rules of a thread, its life and its closing:
`.claude/skills/forge/states/intent.md`, Threads and files. -->
