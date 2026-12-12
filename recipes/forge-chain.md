---
project: forge
purpose: the picture of the document chain in the shape of the forge's logo
audience: a reader of the README on GitHub who meets the chain for the first time
version: 0.4
output: /docs/articles/forge-chain.png
---

# Recipe — the picture of the document chain in the shape of the forge's logo

<!-- Shape: templates/recipe.md -->

## Inputs
- .claude/skills/forge/states/   # the definitions of the artefacts:
                                 # one box each
- logo.png                       # the forge's logo: its shapes and
                                 # colours are the picture's

## Instructions
One picture and nothing else: no introduction, no commentary. Its
text is English. The document chain is drawn as the forge's logo
draws a chain: flat square boxes on a dark ground, joined by grey
bars into one path that winds between two rows, one box in the
accent. The first four boxes of the picture stand as the four boxes
of the logo do, and the chain goes on from them. It is a picture for
a web page, shown at half the size it is drawn at: few words, large.

A note of the recipe, never rendered: composed by Claude on a
hand-over of 2026-12-12, its wording not yet judged by the principal.

### What is read from the inputs
The boxes of the chain are the definitions in
`.claude/skills/forge/states/`, one box per file, and nothing else
decides how many there are. Of each definition:
- its number, the two digits its Target line gives the artefact's
  file (`50-sad.md` gives "50", a bare `00-brief.md` "00"), which
  stands in its box and gives the order of the boxes, ascending;
- its name, the file's name after the number in capitals, a hyphen
  read as a space ("SOLUTION DESIGN", "USER STORIES", "BRD", "SAD").
Nothing else of a definition is drawn. The logo is looked at for its
manner, flat shapes with square corners and no shadow, glow, gradient
or outline; nothing of it is copied into the picture as an image.

### The size of the words
The page is shown at half its size, so no text is smaller than
24 px. A text too wide for its field gives the layout way, never its
size below 24 px. The code prints every size it changed.

### The page
1760 × 740 px, drawn at that size, the ground over the whole page.
The margin at the left and the right is 60 px. From the top:
- the head, y 40 to 140;
- the names of the upper row, y 172 to 206;
- the upper row of boxes, y 220 to 370;
- the lower row of boxes, y 440 to 590;
- the names of the lower row, y 604 to 638;
- the line of the foot, y 672 to 712.

- Colours: the ground #24262A; a box #E5E3DE; a bar #686C75; the
  accent #E8703A; the dim of secondary text #9A979F; the light of
  text #EDEAE5; the dark of a number in a light box #24262A; white
  #FFFFFF.
- Fonts: the serif Georgia, bold (else DejaVu Serif Bold); the
  sans-serif Segoe UI, regular and bold (else DejaVu Sans). A glyph a
  font lacks is drawn as a shape, never as an empty box.
- Every shape is flat, one colour, with square corners and smooth
  edges.

### The head
- At y 44 a square of 22 px in the accent turned by 45°, then on one
  line "FORGE OF THOUGHT" in white, the sans bold, 24 px,
  letter-spaced 8 px.
- Under it the title in white, the serif bold, 56 px, on one line:
  "The document chain".
- At the right, ending at the right margin, on the line of the title,
  in the dim, the sans regular, 26 px: "one box per artefact, read
  from the definitions".

### The path
The boxes in their order are: a first box, one box per definition by
its number, a last box. Counted from zero, the box at place k stands
in the column k divided by two, rounded down, and in the lower row
where k divided by four leaves 0 or 3, else in the upper row. So the
path runs: lower, up to upper, right along the upper row, down to
lower, right along the lower row, up again, and so on; two boxes in
every column but perhaps the last.

A box is a square of 150 px. The columns are spread evenly between
the margins, the first box touching the left margin and the last
column the right. Two neighbours on the path are joined by a bar
32 px thick in the bar colour, from the edge of one box to the edge
of the other, centred on their common axis: a standing bar between
the two boxes of a column, a lying bar between two boxes of a row.
No bar joins boxes that are not neighbours on the path.

- A definition's box: filled with the box colour; in it, centred by
  its ink, its number in the dark, the serif bold, 62 px.
- The intent's box alone is filled with the accent, its number in
  white.
- The first box is not yet an artefact: no fill, its outline a dashed
  line 5 px in the bar colour; in it "?" in the bar colour, the serif
  bold, 62 px. Its bar to the next box is whole.
- The last box is not yet built: drawn as the first, its mark "+"
  drawn as a shape in the bar colour; the bar that leads to it is
  dashed.

### The names
A box of the upper row has its name above it, a box of the lower row
under it, in the light, the sans bold, 26 px, capitals, on one line,
beginning at the left edge of its box. The first box is named "RAW
IDEA" and the last "NEXT LAYER", both in the dim. The intent's name
is followed on the same line by " · THE TRUNK" in the accent.

### The line of the foot
One line, beginning at the left margin, the sans regular, 28 px, in
the light, its second sentence in the dim: "It ends where your
project needs it to. Below the intent, a project takes only the
layers it needs."

Nothing else is drawn: no logo, no frame, no arrow, no legend, no
word that is not written above or read from the inputs.

## Format
- Format: png
- Plain file, made by `/render`
  (`.claude/skills/render/SKILL.md`, steps 3 and 7): reference none;
  the width 1760 px, the height 740 px, shown on a web page at half
  that size.
- Published file, made by `/publish` through a model: none.

## Template
# Forge of Thought — the document chain

![Forge of Thought — the document chain](https://raw.githubusercontent.com/pche-broken-artist/forge-of-thought/main/docs/articles/forge-chain.png)
