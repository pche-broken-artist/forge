---
id: THR.1120
concerns: solution-design
origin: the principal
owner: PCHe
priority: medium
status: open
---

The drawing code of a picture is not to be made anew at every
render. Today a recipe whose Format names `png` has the renderer
write the drawing code with Pillow into `tmp/` and the session run
it as `python tmp/<file>.py`, the picture drawn anew each time
(SOL.0940); the choice recorded there was the renderer drawing,
against a description format of the engine's own drawn by a script.
The principal's word of 2026-12-06: the script should not be made
again every time. What it costs today: code nobody has seen runs at
every render, and the hook of the shell asks the principal for it
each time, the one program outside `scripts/` it lets through at
all (POS.2220, SOL.1090, THR.0400). To be settled: what stays the
same between renders and becomes a script of the forge, and what
the renderer still gives it, a description of the picture or data;
whether SOL.0940's choice is reversed or narrowed; what happens to
the pictures that exist. Closed when a picture is rendered without
code written for that render, and the hook's exception for `tmp/`
is taken back or kept on a reason of its own. Opened 2026-12-06.

<!-- Shape: templates/thread.md -->
