---
project: forge
purpose: the infographic of the Forge of Thought, printed on A3
audience: people who do not know the Forge of Thought or know it by name only; a first look from a distance, then a reading up close
version: 0.6
output: /docs/articles/forge-infographic.png
---

# Recipe — the infographic of the Forge of Thought, printed on A3

<!-- Shape: templates/recipe.md -->

## Inputs
- none: everything the infographic says and how it looks stands in
  the Instructions; no file is read for it. The words and the numbers
  are those of the engine at 7.40 and are corrected here by
  hand when the engine moves.

## Instructions
One picture and nothing else: no introduction, no commentary. Its
text is English. It is a dense infographic that sells what the Forge
of Thought is worth and shows what it can do: a dark band of title
and numbers at the top, under it four rows of cards on a light
ground. The first impression is the title and the eight numbers; the
cards are read up close.

### The rule of the field
Every text has a field, the rectangle the layout below gives it, and
never leaves it. The drawing code measures every text with the font
it draws it in and wraps it to the width of its field by words. A
block that is then higher than its field is drawn smaller, the whole
card by the same step, until it fits; nothing is cut, nothing
overlaps and nothing is drawn outside its card. A line said to stand
on one line is made smaller rather than wrapped. Every size below is
the size to start from. The render says under the link which cards
were made smaller and by how much.

### The page
4961 × 3508 px, A3 in landscape at 300 dpi, drawn at that size. The
margin at the left and the right is 106 px. From the top:
- the band of the title, y 0 to 602, the whole width;
- row 1, y 644 to 1081, four cards;
- row 2, y 1119 to 1922, one card, the chain;
- row 3, y 1960 to 2997, four cards;
- row 4, y 3035 to 3425, four cards;
- the foot, y 3425 to 3508.
Between the cards of a row 40 px. A card is a rectangle in the panel
colour with a line 3 px in the line colour and corners rounded by
24 px; its text stands 40 px from its left and right edge and 34 px
from its top and bottom.

- Colours: the ground #F1EFEC; the panel #FBFAF8; the dark #24262A;
  the soft grey of secondary text #5C5F66; the dim #B9B6B1; the line
  #D6D2CB; the accent #E8703A; the dark accent #C2531F; the night of
  the band #1E2024; the tint of a box inside a card #F1EEE9; the
  tint of a chip #ECE8E2; the light of text on a dark ground
  #EDEAE5; white #FFFFFF.
- Fonts: the serif Georgia, bold (else DejaVu Serif Bold); the
  sans-serif Segoe UI, regular, semibold and bold (else DejaVu
  Sans); the mono Consolas, regular and bold (else DejaVu Sans
  Mono). A glyph a font lacks, the arrow "→" among them, is drawn in
  the fallback or as a shape, never as an empty box.
- Sizes to start from: the text of a card 30 px, its lines 42 px
  apart; small text 28 px; a chip 26 px; the smallest 25 px.
- The head of a card: its number in the accent, the mono bold,
  30 px, then its title in the dark, the sans bold, 34 px, in
  capitals, letter-spaced 4 px; where a head has a note, the note
  follows on the same line in the soft grey, 28 px. A head stands on
  one line.
- A chip: a word in the mono bold 26 px on a rounded box, 10 px of
  room at its left and right, 6 px between chips and 8 px between
  their rows; chips wrap to the next row inside their field. Kinds:
  plain (the tint of a chip, dark text), accent (accent, white
  text), dark (dark, white text), outline (no fill, a dashed line in
  the dim, soft grey text).
- A bullet: a square of 14 px in the accent turned by 45° before the
  first line, the text indented 32 px. The words before the first
  full stop of a bullet are bold where they are marked **so** below.
- In the words below, **bold** marks bold and `code` marks the mono;
  the marks themselves are never drawn.

### The band of the title
The ground is the night, with a soft glow of the accent rising from
the lower left corner and a fainter one at the upper right; no other
ornament. A glow fades into the night smoothly over its whole reach
and to nothing: it ends nowhere in an edge, a seam or a visible
step, across the band or along its height. The left part runs from x 106 to x 2900, the numbers stand
from x 3010 to x 4855.
- At y 71 a square of 38 px in the accent turned by 45°, then on one
  line "FORGE OF THOUGHT" in white, the sans bold, 36 px,
  letter-spaced 12 px, and after it in the dim, regular,
  letter-spaced 7 px: "7.40 · A WORKSHOP WHERE THOUGHT IS TEMPERED
  AND SHAPED".
- The title, the serif bold, 124 px, lines 132 px apart, two lines,
  the first in white, the second in the accent: "From a half-formed
  idea" and "to a handover you stand behind."
- Under it the lead, the sans regular, 37 px, lines 52 px apart, in
  the light, in sentence case, never in capitals, wrapped to the
  left part, three lines at most: "An **AI cognitive extension** of
  a thinking human. It asks until the idea is whole, keeps every
  decision in order, and sends blind reviewers against it before a
  team, a colleague or your future self has to build on it. **It
  proposes. You decide.**
  It runs in Claude Code, and everything it knows lives in files and
  git." The bold words in white. The lead ends above y 580.
- The numbers: eight tiles in two rows of four, each 441 × 212 px,
  26 px between them, the first row from y 71. A tile is a faint
  white veil with a thin lighter line, corners rounded 19 px. In it
  the number in the accent, the serif bold, 79 px, and under it the
  label in the light, the sans regular, 28 px, two lines at most:
  - "7" — "artefacts in the document chain"
  - "15" — "blind reviewers: lenses, personas, checks"
  - "28" — "slash commands, one definition each"
  - "14" — "named working methods"
  - "22" — "ID prefixes: every item has an address"
  - "29" — "scripts, tested in CI on Linux and Windows"
  - "100+" — "documentation pages, all generated"
  - "18" — "videos of real sessions, in two languages"

### Row 1
Four cards, their widths in the proportion 2.2 : 1 : 1 : 1.

Card 01, head "01 WHY IT EXISTS", note "Better with AI, or replaced
by it? This is for those who chose better." Under it a table of two
equal columns. The heads of the columns in the dim, the sans bold,
25 px, capitals: "WHAT GOES WRONG WITHOUT IT" and "WHAT THE FORGE
DOES ABOUT IT". Five rows, each on one line: the left text in the
soft grey, an arrow "→" in the accent at the right end of the left
column, the right text in the dark, semibold:
- "Thinking scattered across chats that lose their context" → "State
  lives in files and git, never only in a chat"
- "Handovers as complete as the mood of the day" → "An assignment is
  complete: a silent omission is a defect"
- "The same thinking rewritten by hand for every audience" → "Every
  output is generated from one source of truth"
- "Feedback and decisions with nowhere to land" → "Each finding and
  decision gets an ID and a verdict"
- "Assumptions nobody attacked before reality did" → "Blind
  challengers attack the substance first"

The three other cards carry a bar of the accent 13 px high along
their top edge and no number. In each: a key in the accent, the mono
bold, 29 px; a lead in the dark, the serif bold, 44 px, on one line;
a paragraph in the dark; a second paragraph in the soft grey.
- "A · THINK" — "It thinks with you." — "It interviews, criticises,
  challenges and inspires. It draws out what you have not yet put
  into words and lays out options with their trade-offs." —
  "Nothing enters the content because Claude proposed it, only
  because you took it up."
- "B · KEEP" — "It keeps the work consistent." — "The thinking lives
  in versioned, templated artefacts. Decisions, state and history
  keep themselves in order across every output." — "Come back after
  weeks and read the intent, not old conversations."
- "C · CARRY" — "It carries the tedious work." — "A pitch, a deck, a
  mail, the README, the whole documentation are **renders**:
  generated from the artefacts, never written by hand twice." —
  "The forge's own README, docs and release notes are made this
  way."

### Row 2, the chain
One card. Its right part, 780 px wide, is divided from the left by a
vertical line in the line colour and carries the renders; the left
part carries the chain.

The left part, from the top:
- The head "02 THE DOCUMENT CHAIN", note "One idea travels a chain
  of versioned documents. It ends where the project needs it to:
  below the intent, a project takes only the layers it needs."
- A ribbon with a dashed line in the dim, one line of small text in
  the soft grey, its first words bold in capitals: "**SOURCES &
  RESEARCH ↓** arrive at any stage. A source is immutable once
  registered and enters the intent only as your explicit act, cited
  with its file."
- The stations: nine columns side by side. Each has a square of
  165 px at its top left, corners rounded 16 px, its mark in the
  serif bold 62 px centred; under the square the name, the sans
  bold, 36 px, capitals, on one line; under it the description,
  small text in the soft grey, its bold words in the dark, four
  lines at most; under it the chips. One bar in the accent, 14 px
  thick, runs behind the squares through their centres from the
  first to the last. The first and the last station are narrower
  than the seven between them, which are equal.
  1. mark "?", the square in the panel colour with a dashed line in
     the dim and the mark in the dim; "RAW IDEA"; "Half-formed, in
     your head, in a chat, in a meeting."; no chips.
  2. mark "00", the square dark, the mark white; "BRIEF"; "**Your
     idea put together.** Free-form and rough on purpose. Found with
     Claude or handed over; yours by approval."; one outline chip
     "no IDs yet".
  3. mark "10", the square in the accent with a faint halo of the
     accent 13 px around it, the mark white; "INTENT"; "**What you
     hold**, as items with stable IDs. Briefs chiselled by
     questions, rewritten every round."; accent chips "POS", "REJ",
     "FCT". At the right of its square, at the square's top, a flag
     of two lines in the dark accent, the sans bold, 25 px,
     capitals, on the panel colour so that the bar does not cross
     it: "THE TRUNK · MANY" and "PROJECTS END HERE".
  4. mark "20", dark; "ASSIGNMENT"; "**The handover.** Complete and
     self-contained for the recipients. Nothing left out in
     silence."; plain chips "REQ", "CON", "ASM", "DEL", "OOS",
     "SCR".
  5. mark "30", dark; "BRD"; "**Business requirements.** Rules,
     behaviour and qualities stakeholders review and delivery
     estimates."; plain chips "BR", "UC", "NFR", "DEP".
  6. mark "35", dark; "USER STORIES"; "**Behaviour seen from
     outside**, with acceptance criteria. Approved as a whole, built
     from and tested from."; plain chip "US".
  7. mark "40", dark; "SOLUTION DESIGN"; "**How it is realised**,
     part by part, with the choices it rests on. Made from the
     lowest layer above it."; plain chip "SOL".
  8. mark "50", dark; "SAD"; "**What it is built from.** Building
     blocks and interfaces, each classified by its role in the
     change to the architecture as it stands."; plain chips "BB",
     "INT".
  9. mark "+", as the first; "NOT BUILT YET"; "Room to grow: an RFP,
     a strategy, an implementation deck. A new layer is one
     definition and one template."; no chips.
- A ribbon filled with the dark, one line of small text in the
  light, its first words bold in capitals in the accent: "**↑ BLIND
  REVIEWERS** press on every layer: the critic on the documents, the
  challenger on the thinking, the checks on the conventions. Open
  questions travel with the chain as TBC items, each with an owner."
  The word "TBC" is an accent chip inside the line.

The right part, from the top:
- an arrow "→" in the accent, the serif bold, 66 px;
- "FROM ANY LAYER" in the dark accent, the sans bold, 26 px,
  capitals, letter-spaced 3 px;
- "Renders for every audience", the serif bold, 44 px, one line;
- small text in the soft grey: "Generated from the artefacts through
  a recipe. A render assigns nothing; the artefacts stay the one
  source of truth.";
- dark chips: "pitch", "deck .pptx", "mail", "summary", "README",
  "release notes", "documentation", "teaching video", "translation",
  "picture .png";
- at the foot of the part, a bar of the accent 11 px wide at the
  left of a quote in the serif bold italic 32 px: "A render is never
  edited by hand: what is iterated is its recipe."

### Row 3
Four cards, their widths in the proportion 1.08 : 1 : 1 : 1.

Card 03, head "03 BLIND ADVERSARIAL REVIEW".
- A paragraph: "Each reviewer is a **separate run of Claude**. It
  reads the files from disk and never sees the conversation that
  wrote them."
- Three boxes side by side in the tint of a box, their widths in the
  proportion 1 : 1 : 1.45, corners rounded 16 px. In each: a name,
  the sans bold, 33 px, capitals; a command in the dark accent, the
  mono bold, 26 px; a sentence in the soft grey, 27 px; plain chips
  at 25 px, none of them wider than its box:
  - "CRITIC" — "/critique" — "The quality of the documents, never
    the substance." — "clarity", "essence"
  - "CHALLENGER" — "/challenge" — "The substance of the thinking,
    never the document." — "cto", "architect", "business-analyst",
    "architecture-board"
  - "CHECK" — "/check" — "Mechanical conformance with the
    conventions." — "light", "project", "engine", "boundary",
    "history", "brd", "user-stories", "sad",
    "single-source-of-truth"
- Three bullets:
  - "Reports are **immutable and dated**; every finding gets an ID."
  - "Settled one by one: **fixed, or rejected with a recorded
    reason**. A rejected finding is not raised again."
  - "**Advisory, never blocking.** A reviewer runs only on your
    word."
- At the foot a box filled with the dark, corners rounded 16 px,
  small text in the light, its first sentence bold in the accent:
  "**Isolation is not independence.** Author and reviewers share one
  model family, so their agreement is consistency, never validation.
  The calibration lies outside: people, or a model of another
  family."

Card 04, head "04 HOW A ROUND RUNS".
- Six steps, each with its number in white, the sans bold, on a
  dark disc of 48 px before the first line, the text indented 70 px:
  1. "**Research.** Before inventing, current best practice is
     looked up from a plan you confirm; what lasts is kept in
     `research/`."
  2. "**Elicit.** One question per message draws out what you have
     not yet articulated."
  3. "**Propose.** Options with trade-offs and one recommendation,
     stated once."
  4. "**Verdict.** Every proposition closes with one line, and a
     single letter answers it:" and under it a box in the night,
     corners rounded 14 px, with one line in the mono bold 28 px, in
     the light, the five bracketed letters in the accent: "(a)ccept
     / (m)odify / (q)uestion / (r)eject / (p)ark"
  5. "**Reflect back.** What was understood is restated, so the
     write confirms and never surprises."
  6. "**One write.** On your word `write`: one version bump for the
     whole round, its history record in the same step."
- A label in the soft grey, the sans bold, 26 px, capitals,
  letter-spaced 3 px: "14 WORKING METHODS, NONE OF THEM A COMMAND"
- Chips, plain but the third, which is accent: "Walkthrough",
  "Propose, never decide", "?? honest opinion", "Step by step",
  "Elicitation interview", "In pieces", "Draft early", "Reflect
  back", "One write per round", "Intent-first", "Handing over",
  "Recommend, do not push", "Plain speech", "Kind, not count"

Card 05, head "05 MEMORY THAT OUTLIVES THE CHAT".
- Bullet: "**Stable IDs.** `POS.0110`, `REQ.0020`: global, never
  renumbered, even when an item moves."
- Plain chips, twenty-two: "POS", "REJ", "FCT", "THR", "DEC", "REQ",
  "CON", "ASM", "DEL", "OOS", "SCR", "TBC", "BR", "UC", "NFR",
  "DEP", "US", "SOL", "BB", "INT", "FND", "CHL"
- Bullet: "**Versions you can read.** An integer is a signed-off
  version."
- One line of four chips joined by arrows "→" in the dim, the whole
  on one line: plain "0.1 draft", accent "1.0 approved", plain "1.1
  changed", accent "2.0 approved"
- Bullets:
  - "**History beside every document.** The body is the current
    state; the append-only companion says why it changed. `/history
    POS.0110` gives one item's whole story."
  - "**A ledger nobody writes.** The project's state is built from
    the documents by a script at read time."
  - "**Threads and decisions.** An unfinished matter waits in a
    thread; a verdict stands in `decisions.md`."
  - "**Git underneath.** Every project is a repository of its own.
    Scripts are the only door to a git write, and hooks hold that
    line."

Card 06, head "06 ONE SOURCE, EVERY AUDIENCE".
- A paragraph: "**A recipe** holds a render's inputs, audience,
  instructions and output template in one versioned file. An output
  is made in two steps:"
- Two boxes side by side, equal, corners rounded 16 px, each with a
  command in the accent, the mono bold, 36 px, over small text: the
  first in the tint of a box with dark text, "/render" — "The
  Markdown render and its plain file. Cheap, repeated freely."; the
  second filled with the dark with text in the light, "/publish" —
  "The designed .pptx or .docx through a model and your own
  template. Only on your command."
- Dark chips: ".md", ".docx", ".pptx", ".png", "video", "HTML
  player"
- A label as in card 04: "RECIPE GENRES"
- Plain chips "presentation", "readme", "release-notes",
  "screenplay", "user-stories-export", "sad-impact" and one outline
  chip "or free-form"
- Bullets:
  - "**Stale is visible.** A render cites every input at its
    version; when one moves, the render is reported stale."
  - "**Research** starts from a plan you confirm: quick or deep, and
    on a second model family where you name one."
  - "**Work products** (`/work`) for a model, an analysis or a mail
    that needs work of its own."

### Row 4
Four cards, their widths in the proportion 1.7 : 1 : 1.15 : 0.95.

Card 07, head "07 28 COMMANDS", note "Ask in your own words: `/man
how do I bring a document into a project?`" Under it eight groups
side by side, spread evenly over the width of the card, each a label
in the dark accent, the sans bold, 25 px, capitals, over its
commands, one per line, in the dark, the mono bold, 27 px, lines
39 px apart:
- "START": "/setup", "/new-project", "/import-project"
- "FORGE": "/forge", "/thread", "/work", "/ingest", "/research"
- "REVIEW": "/critique", "/challenge", "/check"
- "OUTPUT": "/recipe", "/render", "/publish", "/document"
- "SEE": "/ledger", "/history", "/man"
- "KEEP": "/save", "/release", "/pull", "/github"
- "RUN": "/end", "/test"
- "GROW": "/new-artefact", "/new-reviewer", "/spinoff", "/migrate"

Card 08, head "08 WHAT IT IS NOT". Four bullets:
- "**Not a builder.** Nothing is implemented; it specifies."
- "**Not a delivery tool.** A run ends with an artefact you stand
  behind."
- "**Not a chat.** What lives only in the chat is lost."
- "**Not tied to a domain.** A platform or a D&D campaign."

Card 09, head "09 WHERE IT IS GOING". Four steps, each with a disc
of 48 px before its first line: the first two discs dark with a
white number, the last two without fill, with a dashed line in the
accent and the number in the dark accent:
1. "**Up to 7.0:** one monolith."
2. "**At 7.0:** the forge's own project is a repository apart; you
   clone the engine alone."
3. "**Next:** the general base, **Anvil**, a Claude Code plugin."
4. "**Then:** a family of forges, **Forge of Proof** for tests,
   **Forge of Form** for UX/UI. Working names."

Card 10, head "10 START IN ONE SITTING". One box in the night,
corners rounded 14 px, with five lines in the mono bold 28 px, lines
40 px apart, each on one line; plain words in the light, the
commands that begin with a slash in the accent, the comments, which
begin with "#" or stand in angle brackets, in a grey #8F8C87; the
comments of the lines that have one begin at one column:
- "git clone <the engine>"
- "claude" with the comment "# from the engine root"
- "/setup" with the comment "# once per machine"
- "/new-project my-idea"
- "/forge intent" with the comment "# the interview begins"

### The foot
One line of text at 27 px in the soft grey, centred in its height.
At the left, "Forge of Thought 7.40" bold in the dark, then " ·
facts of the engine's README, documentation and CLAUDE.md at
7.40". At the right, ending at the right margin:
"github.com/pche-broken-artist/forge-of-thought · © Petr Chlumsky
(PCHe) · CC BY 4.0".

Nothing else is drawn: no logo, no photograph, no frame around the
page, no word that is not written above.

## Format
- Format: png
- Width: 4961 px; the height 3508 px, A3 in landscape at 300 dpi.
- Made by `/render` as its step 3 has it (SOL.0940); no plain file
  through a script, no published file.

## Template
# Forge of Thought — the infographic

![Forge of Thought — the infographic](https://raw.githubusercontent.com/pche-broken-artist/forge-of-thought/main/docs/articles/forge-infographic.png)
