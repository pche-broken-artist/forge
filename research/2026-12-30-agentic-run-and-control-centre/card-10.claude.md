---
date: 2026-12-30
project: forge
topic: joining a specification to a finished thing, and who routes a light task against a heavy one
status: immutable
engine: claude
model: claude-fable-5-2
usage: —
run: tmp/research/2026-12-30-agentic-run-and-control-centre/card-10
derived_from: the plan: research/2026-12-30-agentic-run-and-control-centre/00-plan.md, card 10; the known notes research/2026-08-25-comparable-projects-landscape.md and research/2026-08-29-framework-distribution-in-the-field.md; web sources below
---

# The chain from a specification to a finished thing is joined by a file and a command, and the routing by weight is done by a person or by the working agent's judgement, not by a separate router

<!-- Shape: templates/research.md -->

## In short

The expectation held: in every framework opened, the hand-off is a
file on disk plus the invocation of a skill or a command. Superpowers
takes a foreign specification at its planning skill, whose plan header
carries the path of the spec it implements, and then executes the plan
without pausing between tasks [2][4]. A headless run of the factory is
documented by the vendor: a non-interactive call that can start a
skill by name and run with permission prompts turned off [6]. Routing
by weight exists everywhere but nowhere as a separate classifier: the
frameworks publish a table of routes or scale one skill to the size
of the change, and the person, or the agent by judgement, picks the
smallest that fits [3][8][10]. The disconfirming query found real
limits: every framework keeps at least one human approval before the
build (design, spec or plan), a vendor's own autonomous harness
shipped a broken core feature without a separate evaluator and still
missed bugs with one [12], and a benchmark puts end-to-end agents at
about half of the requirements met [14]. The unexpected thing: an
unattended run removes the tool by which the factory asks questions,
so whatever the factory would ask must be answered upstream or by a
program standing in for the person [6]. Most pages were read through
a summarising fetch; the findings say where.

## Question

Card 10: from a brief to the finished thing.

- **Question:** how is the chain from a specification to a finished
  thing joined: the hand-off to a development factory (Superpowers
  and its relatives) or to a command-line tool, and who decides which
  way a task goes and what is skipped, for a light task against a
  heavy one?
- **Why it matters:** the principal wants to look at the result and
  not at the specification, and wants the agents to leave the forge
  out where it is not needed.
- **What would answer it:** the documentation of those frameworks and
  described routers of tasks by difficulty.
- **Where to look:** the documentation of Superpowers and of the
  spec-driven frameworks on their input and their autonomous modes;
  write-ups of pipelines from a specification to a deployed result;
  the vendors' guidance on routing. Known items: the project's notes
  `2026-08-25-comparable-projects-landscape.md` and
  `2026-08-29-framework-distribution-in-the-field.md`.
- **Disconfirming query:** expected is that the hand-off is a file
  and a command; the query looks for where a fully automatic pass
  from a specification to a finished thing fails without a person.
- **Stop rule:** nothing new from a differently worded query, a
  primary source for every perspective of the card, about fifteen
  pages opened.

The baseline to beat: the two attached notes already say that every
spec-driven framework "runs to code", that Superpowers goes
brainstorming, then plans, then execution with a two-stage review by
fresh subagents, that BMAD carries role agents from a brief to code,
and that Superpowers is a pure plugin with nothing landing in the
user's repository. They say nothing on what a framework accepts as
input from another system, on which of its steps wait for a person,
on running it unattended, or on who chooses a light path. This note
must add those.

## Key findings

**F1. Superpowers accepts a specification written elsewhere at its
planning skill; the join is a path in the plan's header.** [single
source; vendor documentation, read by summarised fetch] The planning
skill's description reads "Use when you have a spec or requirements
for a multi-step task, before touching code" (front-matter of the
skill) and its plan header carries a required "Spec:" line for the
path of the spec or design document the plan implements; the plan is
saved by default to `docs/superpowers/plans/YYYY-MM-DD-<feature-name>.md`
[2]. The framework's own design documents live at
`docs/superpowers/specs/YYYY-MM-DD-<topic>-design.md` [3]. The
agent's inference, not a documented statement: a specification made
by another system is handed over by placing the file and starting the
planning skill with its path.

**F2. The same framework also says that nothing is built before a
person approves a design, and it does not say whether a specification
approved elsewhere satisfies that.** [single source; vendor
documentation, summarised fetch] The brainstorming skill's
description opens "You MUST use this before any creative work" and
its gate reads "Nothing gets built until your human partner approves
the design" [3]; the README calls the skills "Mandatory workflows,
not suggestions" and says "The agent checks for relevant skills
before any task" [1]. F1 and F2 pull against each other for a
hand-off from an upstream fleet: the planning skill is written for an
existing spec, the brainstorming gate for every new piece of work. No
page opened resolves it (see Not found).

**F3. Once a plan exists, execution is designed to run without the
person; the stops are few and named.** [single source; vendor
documentation, summarised fetch] The execution skill says "Do not
pause to check in with your human partner between tasks" and "A
running plan does not wait on a human"; it stops for an irreversible
or destructive operation, a security-sensitive action, a side effect
outside the worktree "that norms say you ask about first (a merge, a
push to a shared branch, a publish)", and "a plan so broken that
every path forward is a guess" [4]. Each task gets a review with two
required verdicts, spec compliance and task quality, and the branch a
whole-branch review at the end [4]. The planning skill asks the
person to choose the execution method only "If no execution method
was supplied" [2], which implies it can be supplied in advance. The
README says "It's not uncommon for your agent to work autonomously
for a couple hours at a time" [1] (vendor claim).

**F4. A development factory built on the command-line agent can be
started headless, with a file and one command, and a skill can be
named as the prompt.** [vendor documentation, read in full] The
vendor's page on running the agent programmatically documents the
non-interactive flag, piped standard input, a permission mode for the
whole run, and continuing or resuming a session by its ID; it states
"User-invoked skills and custom commands work. To run one, start the
prompt with `/skill-name`" (note under "Create a commit") [6]. Without
the bare mode, a non-interactive run "discovers and loads" hooks,
skills, plugins and the project's instruction file "as an interactive
session would"; the bare mode skips them and "doesn't use your
subscription login" [6]. The agent's inference: a plugin-shaped
factory such as Superpowers needs the non-bare mode, or the plugin
named by a flag, to be present in a headless run.

**F5. In an unattended run the factory cannot ask.** [vendor
documentation, read in full] With permission prompts turned off for
an unattended run, the tool "removes the tools that need an answer
from a person, such as AskUserQuestion, so Claude can't call them",
and anything that would prompt is denied unless a hook allows it
(section "Turn off permission prompts in unattended runs") [6]. The
alternative the page names is a permission host: an application with
a callback, or a tool passed for permission prompts, on which the run
waits [6]. So the questions a factory puts to a person have two
documented destinations: nowhere, or a program that answers in the
person's place.

**F6. Routing by weight is published as a table of routes, and the
chooser is the person, helped by an agent that recommends the
smallest route.** [single source per framework; vendor documentation,
summarised fetch] BMAD's current documentation lists routes from
"Ask your AI coding tool directly with no BMad skill needed" for "An
obvious, low-risk edit" through a small self-contained change to
planning inside an organisation; its helper agent "follows the same
routes and recommends the smallest one that fits" [8]. It names two
axes, not one: "Scope and coupling decide how many stories or epics
the work needs" while stakes "decide how much planning and sign-off
happens up front", with the example "a small change to a regulated
system may need formal review" [8]. Its home page draws the two ends
as "FAST LANE ... Go straight to build" and "FULL DEPTH" [7].
Sizing is "by judgment" [8]; no scoring rule is published.

**F7. The other two frameworks scale inside the same entry instead
of routing.** [vendor documentation, summarised fetch] Superpowers'
gate names three weights in one sentence: "the change itself when you
showed it whole, the short design doc for a small change, the full
one for a project", and "There's no design doc and no plan for a
change you showed whole" [3]. Spec Kit's README says its commands
"are independent entry points, not mandatory phases", that for a bug
fix "No SDD feature workflow is required first", and "Start with the
smallest change that meets your needs" [5]. In both the working agent
or the person decides; neither documents a classifier.

**F8. The vendor guidance on routing describes a classifier in front
of specialised paths, and advises against building more than is
needed.** [vendor guidance, dated 2024-12-19; summarised fetch]
"Routing classifies an input and directs it to a specialized followup
task"; it fits "where classification can be handled accurately,
either by an LLM or a more traditional classification
model/algorithm"; the general advice is "finding the simplest
solution possible, and only increasing complexity when needed" [9].
The page's examples route by kind of query and by model size, not by
depth of process; applying it to "forge or no forge" is the agent's
inference.

**F9. An independent practitioner found that one workflow for all
sizes is the frameworks' weak point.** [practitioner claim, dated
2025-10-15; summarised fetch] Under "One workflow to fit all sizes?":
on a small bug the workflow "was like using a sledgehammer to crack a
nut", the requirements document "turned this small bug into 4 'user
stories' with a total of 16 acceptance criteria", and "An effective
SDD tool would at the very least have to provide flexibility for a
few different core workflows" [10]. Under "Reviewing markdown over
reviewing code?": "I'd rather review code than all these markdown
files" [10]. The author tested the tools in September 2025 and says
they move fast; F6 and F7 show that two of the frameworks have since
published lighter paths, which is consistent with, not proof of, a
response to this kind of criticism.

**F10. Disconfirming: every framework opened keeps a person before
the build, and two keep one after it.** [vendor documentation,
summarised fetch] Superpowers: design approval [3] and stops before
a merge, a push or a publish [4]. Spec Kit: "Run these skills in your
agent's chat, not your terminal, one at a time, reviewing each result
before continuing"; no non-interactive mode is described in its
README [5]. BMAD: the person reads "the concise spec it drafts" and
approves it to build [11]; "A build always stops at `built`; only
you, or a script or agent session you explicitly direct, mark a story
done"; unresolved assumptions are flagged "for your review" because
"the next session treats written decisions as settled" [8]. The BMAD
sentence is the one place found where a framework itself names an
agent session as a legitimate stand-in for the person's sign-off.

**F11. Disconfirming: where the pass is made fully automatic, the
measured weak points are omitted requirements and self-verification.**
[one vendor report dated 2026-03-24 and one preprint dated
2025-11-06; summarised fetch] A vendor's three-agent harness (a
planner that expands a "1-4 sentence prompt" into "a full product
spec", a generator, an evaluator; "Communication was handled via
files") reports that the run without an evaluator produced an
application whose core did not work ("the actual game was broken"),
that "Out of the box, Claude is a poor QA agent", that the evaluator
"tended to test superficially", that bugs remained "in more deeply
nested features" after tuning, and that the tuning was done by a
person reading the evaluator's logs over "several rounds" [12]. Cost
as reported: 20 minutes and $9 solo against 6 hours and $200 with
the full harness; a later run 3 hours 50 minutes and $124.70 [12].
The same report says the evaluator "is worth the cost when the task
sits beyond what the current model does reliably solo" [12], which is
a routing rule by difficulty stated by a vendor. The preprint's
abstract reports that "state-of-the-art agents can fulfill
approximately 50% of requirements" and that "the primary bottleneck
is the omission of requirements and inadequate self-verification"
[14]. Both figures are older than the current models and are not a
measure of today's rate.

**F12. For the non-software output, the join is the same shape: a
text file in, one command, a rendered file out.** [vendor
documentation of the engraving program, version-stamped 2.24;
summarised fetch] The invocation is "lilypond [option]… file…";
"When 'filename.ly' is processed it produces 'filename.pdf' as output
by default"; the format option takes "`ps`, `pdf`, `png` or `svg`";
verbosity is set by a log level; an option turns warnings into errors
[13]. The page opened does not document exit codes [13]. No source
was found on an agent driving this program end to end (see Not
found); that an agent can check the result by reading the rendered
image is the agent's inference, not a finding.

## Unexpected

The card assumes the specification is what the factory lacks. [12]
suggests the factory can make its own: a planner turned one line into
a sixteen-feature specification across ten sprints, and the reported
failures were in verification, not in the specification. For the
light end of the range this means the forge may be skipped without
the factory starving; what cannot be skipped is an independent check
of the result. A lead, not a conclusion: one vendor report, one
kind of application.

BMAD names stakes as an axis separate from size [8]. A router that
weighs a task only by size would send "a small change to a regulated
system" down the fast lane. The card speaks of light against heavy;
the source says two questions are being asked under that one word.

The unattended run's removal of the question tool [6] moves a design
decision upstream: the answers a factory would ask for have to exist
before it starts, or a program has to answer. This touches the
neighbouring question of where a person answers agents in one place,
which this card does not own.

The frameworks' texts have moved since the attached notes were
written. The Superpowers planning skill now offers "Subagent-driven"
and "Native" execution [2] while its README still lists
"subagent-driven-development or executing-plans" [1]; BMAD's official
pages now speak of routes and a planning agent by first name [8],
while third-party mirrors found by search still describe three named
tracks with story counts (not opened, not cited). Anything pinned to
a framework's step names will date quickly.

## Not found

- No documented statement, in the Superpowers files opened [1][2][3]
  [4], on whether a specification approved by an upstream system or
  agent satisfies the design-approval gate, or on running the
  framework headless. Looked for in the README and three skill files
  on the main branch.
- No published router that classifies a task by difficulty and then
  chooses the depth of a specification process. Looked for in the
  three frameworks' documentation and in the vendor guidance; what
  exists is a table for a person [8], a scaled gate [3], independent
  entry points [5] and a general pattern [9].
- No reliable source on a pipeline from a specification to a
  deployed web site run without a person, with its failure rate. The
  write-ups returned by search were vendors' blogs on their own
  market and were excluded by kind; [12] stops at a running
  application, not a deployment.
- No source on an agent driving the engraving program from a brief
  to checked sheet music. Not searched beyond the program's own
  manual; the opening budget ended first.
- No exit-code contract for the engraving program on the page opened
  [13].
- The files `references/handling-reports.md` and
  `references/final-review.md` of the Superpowers execution skill,
  which carry what happens when a subagent reports itself blocked and
  how the run finishes, were not opened.
- Two benchmarks of building from a requirements document, returned
  by search (arXiv listings other than [14]), were not opened and are
  not cited.
- GSD Core's and Kiro's light modes, and OpenSpec's, were not opened
  in this run.

## Options

1. **A file and a command, the factory's gates answered by an agent.**
   The specification is placed in the repository, the factory's
   planning skill is started headless with its path [2][6], and a
   program stands in as the permission host for the questions [6].
   Gains the look-at-the-result flow; rests on the unresolved F2 and
   on a stand-in the frameworks do not describe except in one BMAD
   sentence [8].
2. **A file and a command, the factory's own human gates kept.** The
   person approves one thing, the plan or the short design [2][3],
   and looks next at the result. Uses the frameworks as written; the
   person still reads one document per task.
3. **No specification framework for the light end.** A light task
   goes straight to the factory or to the coding agent, as BMAD's
   fast lane and Spec Kit's entry points do [5][8]; the forge is used
   where stakes or coupling pull the work into planning [8]. The
   chooser is an agent recommending "the smallest one that fits" [8]
   with the person able to overrule.
4. **A classifier in front** [9], weighing size and stakes
   separately [8]. Nothing ready-made was found; it would be built.
5. Whichever is taken, **an independent check of the finished thing**
   [4][12][14]: a reviewer that did not build it, and for [12]'s
   kind of output one that exercises the running result.

## Relevance to this project

The recommendation, the agent's own: take option 3 as the routing
rule and option 2 as the first hand-off, and treat option 1 as the
thing to try once, on a task that does not matter, before relying on
it. It rests on F1, F3 and F4 (the join is a file and a command and
is documented), on F6 and F7 (the field's routing is "smallest route
that fits", judged, with a person able to overrule), and on F10 and
F11 (no framework opened is written to run from specification to
finished thing with no person, and the measured failures sit in
verification). It is chosen against option 4, because no source
describes such a router working and the vendor guidance says to add
complexity only when needed [9], and against going straight to
option 1, because F2 is unresolved and F5 means a factory that
cannot ask will guess.

Three things follow for the forge's side of the join, all inferences
of the agent: the artefact handed over should be one file with a
stable path, since the plan cites the spec by path [2]; what the
factory would ask at its design gate should already be answered in
that file, since an unattended run cannot ask [6]; and the weight of
a task should be said on two axes, size and stakes [8], so that a
small change with high stakes is not routed past the specification.

The weakest parts of this note: all sources but [6] were read through
a summarising fetch, so the quotes are as the fetch returned them;
the Superpowers and BMAD texts are undated files of a moving main
branch; [12] and [14] predate the current models.

Consult when: the hand-off from the chain's last document to a
factory is designed; a headless run of a factory is set up and its
questions need a destination; a rule for when the forge is left out
is written; the check of a finished thing is decided; someone
proposes a difficulty router and asks what the field does.

## Sources

1. Superpowers, README. Jesse Vincent (obra). Undated; main branch as
   served on 2026-12-30.
   https://raw.githubusercontent.com/obra/superpowers/main/README.md
   Primary. Summarised fetch (sections "How it works" and "Basic
   Workflow"). Original.
2. Superpowers, skill `writing-plans`. Same publisher. Undated; main
   branch as served on 2026-12-30.
   https://raw.githubusercontent.com/obra/superpowers/main/skills/writing-plans/SKILL.md
   Primary. Summarised fetch (front-matter, plan header, execution
   hand-off). Original.
3. Superpowers, skill `brainstorming`. Same publisher. Undated; main
   branch as served on 2026-12-30.
   https://raw.githubusercontent.com/obra/superpowers/main/skills/brainstorming/SKILL.md
   Primary. Summarised fetch (description, gate, where the design
   document is written). Original.
4. Superpowers, skill `subagent-driven-development`. Same publisher.
   Undated; main branch as served on 2026-12-30.
   https://raw.githubusercontent.com/obra/superpowers/main/skills/subagent-driven-development/SKILL.md
   Primary. Summarised fetch (stop conditions, reviews, end of work;
   the two reference files it names not opened). Original.
5. Spec Kit, README. GitHub. Undated; main branch as served on
   2026-12-30.
   https://raw.githubusercontent.com/github/spec-kit/main/README.md
   Primary. Summarised fetch (workflow examples and their notes).
   Original.
6. "Run Claude Code programmatically". Anthropic, Claude Code
   documentation. Undated; the page names client versions up to
   v2.1.353.
   https://code.claude.com/docs/en/headless
   Primary. Read in full. Original.
7. BMAD Method documentation, home page. BMad Code, LLC. Undated;
   footer "© 2026".
   https://docs.bmad-method.org/
   Primary. Summarised fetch (the loop diagram's labels and the list
   of sub-pages). Original.
8. BMAD Method documentation, "How BMad works". Same publisher.
   Undated; footer "© 2026".
   https://docs.bmad-method.org/start/how-bmad-works/
   Primary. Summarised fetch (sections "Pick a Route" and "Size and
   Stakes", statements on review). Original.
9. "Building effective agents". Anthropic. 2024-12-19 (byline).
   https://www.anthropic.com/engineering/building-effective-agents
   Primary (vendor guidance). Summarised fetch (section "Workflow:
   Routing" and the general advice). Original.
10. "Understanding Spec-Driven-Development: Kiro, spec-kit, and
    Tessl". Birgitta Böckeler, on martinfowler.com. 2025-10-15
    (byline).
    https://www.martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html
    Secondary (independent practitioner on others' tools). Summarised
    fetch (the three sections of observations quoted). Original.
11. BMAD Method documentation, "Build your first change". BMad Code,
    LLC. Undated; footer "© 2026".
    https://docs.bmad-method.org/start/build-your-first-change/
    Primary. Summarised fetch (the checkpoints of the tutorial).
    Original.
12. "Harness design for long-running application development".
    Prithvi Rajasekaran, Anthropic. 2026-03-24 (byline).
    https://www.anthropic.com/engineering/harness-design-long-running-apps
    Primary (vendor report on its own experiment). Summarised fetch
    (architecture, failures, cost, the remark on the evaluator).
    Original.
13. LilyPond 2.24 Usage manual, "Command-line usage". The LilyPond
    development team. Undated; version-stamped 2.24.
    https://lilypond.org/doc/v2.24/Documentation/usage/command_002dline-usage
    Primary. Summarised fetch (invocation, output formats, log
    levels). Original.
14. "Benchmarking and Studying the LLM-based Agent System in
    End-to-End Software Development". Zeng, Li, Xie, Ye, Zhang.
    Submitted 2025-11-06 (arXiv listing), arXiv 2511.04064.
    https://arxiv.org/abs/2511.04064
    Primary (preprint). Summarised fetch, abstract page only; the
    paper itself not read. Original.

## Opened and not used

- https://docs.bmad-method.org/tutorials/getting-started/ : a
  redirect notice only, to [11].

## Search record

Queries, in order:

1. Superpowers, an existing spec, skipping brainstorming, the plan
   and execution skills, autonomy.
2. BMAD scale-adaptive tracks, quick flow against the full method.
3. Spec-driven development, fully autonomous from spec to code,
   failing without human review (disconfirming).
4. The martinfowler.com article on Kiro, Spec Kit and Tessl and its
   remark on small bugs.
5. The vendor's post on a harness for long-running application
   development.
6. Autonomous coding agents end to end from requirements, failure
   without intervention, benchmarks (disconfirming, reworded).

Pages opened: seventeen fetches, the sixteen listed above ([1] to
[14], with [7], [8] and [11] three pages of one site) and the one
redirect.

The disconfirming query found: a human approval before the build in
every framework opened and a stop before merge or sign-off in two
(F10); a vendor's own report of a broken result without an
independent evaluator and of bugs remaining with one, tuned by a
person (F11); a preprint putting requirement fulfilment near half,
with omitted requirements and weak self-verification as the cause
(F11); and a practitioner's finding that agents did not follow all
instructions and that one workflow does not fit all sizes (F9). It
did not find a controlled study of a fully unattended pass from a
specification to a deployed result.

The run ended on the opening budget (seventeen openings against
about fifteen). The stop rule's other parts stood as follows: a
primary source was reached for each perspective of the card (the
factory's input, its autonomous mode, the headless run, routing, the
command-line tool, the failure of the automatic pass); "nothing new
from a differently worded query" was not reached, since the second
disconfirming query still returned unopened benchmarks.
