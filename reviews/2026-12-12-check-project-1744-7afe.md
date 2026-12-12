---
date: 2026-12-12
project: forge
check: project
target: projects/forge
reviewer: check project (isolated context)
---

# Check (project) — projects/forge — 2026-12-12

1 finding

## Findings

### FND.5930 — low — Six prose lines still run past the hard wrap: two recipes, three open threads and one draft brief
- **Where:**
  - `recipes/contributing.md:112` (~92 columns, Instructions prose)
  - `recipes/executive-pitch.md:71` (~88 columns, the Published line of Format)
  - `threads/THR.0320.md:23` (~88 columns)
  - `threads/THR.0400.md:84` (~90 columns)
  - `threads/THR.0420.md:32` (~93 columns)
  - `00-brief-collaboration.md:324` (~115 columns, one italic sentence of the brief's body)
- **Rule:** "Prose in every document is hard-wrapped at about 72 columns so that git diffs stay legible; tables, code blocks and front-matter are never wrapped" (CLAUDE.md, Document kinds). This is the rule of FND.5610, which is resolved. Its re-wrap covered the intent, the solution design, `recipes/readme.md`, `recipes/cto-pitch.md`, the four work specifications and THR.0230; none of these six lines was in its list.
- **Fix:** immediate fix: re-wrap the paragraph or list item holding each line to about 72 columns, wording unchanged. The two recipes each need a version bump with a record, as `cto-pitch` 0.7 had.

## Facts
- **`logo.png`:** the project has none; it is optional (POS.1010).
- **Coverage, since the Lens asks for the whole:** the intent (3,526 lines) and the solution design (2,471 lines) were not read whole.
  - **Intent:** read at lines 1-50, 1118-1271, 3160-3200 and 3498-3526. The rest was covered by search only: headings, the ID of every item, line lengths and the citation of each mined brief.
  - **Solution design:** read at lines 1-34, 164-217, 954-1021, 2103-2146 and 2430-2471. The rest was covered by search only: headings, every item ID, the order of `Realises`, `Choice` and `Where` in all 76 items, and what follows each `Where`.
  - **Consequence:** a shape defect inside an unread position or part would not have been seen.
- **Read in part or by search:**
  - the nine recipes (header, section order, Inputs, line lengths);
  - the four work specifications (header, sections, ASM and TBC items, line lengths);
  - the brief headers;
  - the headers of THR.1060 to THR.1140, and the open threads for line lengths;
  - `decisions.md` (the field order from DEC.0360 on, and the records from DEC.0570 whole);
  - `docs-map.md` (header and first entry);
  - the provenance of every render and the three published companions;
  - `project.md`, `.gitattributes` and `.gitignore` against their templates.
- **Not opened:** the text of the renders, the three Markdown work files, `work/engine-map.xlsx`, the research notes and bundles, the sources, the closed threads, the archives, and the history companions. Git was not read, because this run has no shell. The only evidence used for after-the-fact edits of immutables was the ledger's Reports section.
- **Known and not raised again:**
  - The ledger's one report, THR.1070 closed and touched by a later commit, is FND.5810, parked by DEC.0620 until THR.1140 is settled.
  - No finding of this check is open in the ledger.
  - The rejected FND.2720 (DEC.0330), FND.2960 (DEC.0350), FND.3560 (DEC.0370) and FND.5220 (DEC.0560) stand as decided.
  - `00-brief.md` is a placeholder (DEC.0010), and POS.0005 and REJ.0125 sit outside the tens (DEC.0110).
- **Decisions out of date order:** DEC.0590 to DEC.0610, dated 2026-11-12 and 2026-11-13, stand after DEC.0580 of 2026-12-06. POS.0220 has this outcome for items of a branch merged second, so it was not raised.
