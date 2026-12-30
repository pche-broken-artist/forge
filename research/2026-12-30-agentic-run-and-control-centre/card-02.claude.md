---
date: 2026-12-30
project: forge
topic: the vendor's guidance on multi-agent and long-running agentic work
status: immutable
engine: claude
model: claude-fable-5-2
usage: —
run: tmp/research/2026-12-30-agentic-run-and-control-centre/card-02
derived_from: the plan: research/2026-12-30-agentic-run-and-control-centre/00-plan.md, card 2; the known notes research/2026-10-03-when-an-agent-may-decide-and-when-it-waits.md and research/2026-10-24-how-agentic-deep-research-systems-plan-decompose-and-synthesise.md; web sources below
---

# Anthropic recommends one agent first, several only where contexts separate, a script or a lead to hold the plan, state in files outside the context, and the person at the brief, the gates and the result

<!-- Shape: templates/research.md -->

## In short

The vendor's guidance today is not "use a fleet". Its own article on
the question says to start with one agent and names three situations
where several win: context pollution, parallel work, specialisation
of tools or focus; "Outside these situations, the coordination costs
typically exceed the benefits" [1]. The disconfirming query found
more than expected: the same article advises against exactly the
split the card's context describes, agents by role (planner,
implementer, tester, reviewer), and reports that such a team "spent
more tokens on coordination than on actual work" [1]. The vendor is
not fully consistent: another of its engineering articles reports a
planner, generator and evaluator harness that clearly beat a solo
run, at over twenty times the cost [4], and its products ship
role-shaped examples [7][10]. For orchestration the documentation
now sorts five mechanisms by who holds the plan (the model turn by
turn, a lead, a script, the person) [8][9]; for long-running work
the state lives in files, git and a session log outside the context
window [3][4][5]; the person stands at the brief, at optional and
partly unenforced plan approval, at permission requests routed to
one place, and at the result [7][8][10][12]. All of it is vendor
guidance and vendor claims; six of the sources were read through a
summarising fetch and are marked. The unexpected thing: the vendor
itself now ships "one screen" surfaces for many sessions (agent
view, in research preview; Projects, in public beta) [9][13].

## Question

**Card 2: the vendor's guidance on multi-agent and long-running
work.**

- **Question:** what does Anthropic recommend today for multi-agent
  and long-running agentic work: when several agents and when one,
  how they are orchestrated, how state is handed across sessions,
  where the person stands?
- **Why it matters:** it is the best practice the principal asked
  for and the measure every candidate system is read against.
- **What would answer it:** the vendor's own engineering articles
  and documentation on its own products.
- **Where to look:** Anthropic's engineering articles on agents; the
  documentation of Claude Code, of the Agent SDK and of managed or
  cloud agents; the documentation of subagents, workflows and agent
  teams where they exist.
- **Disconfirming query:** expected is guidance in favour of
  orchestrated subagents; the query looks for where the vendor
  itself advises against several agents.
- **Stop rule:** nothing new from a differently worded query, a
  primary source for every perspective of the card, about fifteen
  pages opened.

Context of the card: a person hands a problem over as a brief and
looks at the finished result; a fleet of agents in roles (a business
owner, a project manager, an architect and others) takes the brief,
researches, answers the questions a specification framework would
put to the person, decides which documents to make and passes the
result to a realisation; the person wants one control centre.

The baseline the note must beat is what the project already holds
[15][16]: the vendor's 2025 account of its research system (an
orchestrator with narrowly briefed parallel workers, about fifteen
times the tokens of a chat), the permission modes and unattended
runs of Claude Code as of 2026-10, and the finding that an
agent-approves-agent step in agent teams is not a review. Those are
not repeated. New here: the vendor's explicit when-not guidance, the
current map of orchestration mechanisms, the long-running harness
articles, and the managed (cloud) agent surface.

## Key findings

**F1. The stated default is one agent; several are justified in
three named situations only.** [vendor claim; engineering article
and product documentation] The vendor's article of 2026-01-23 says
"A well-designed single agent with appropriate tools can accomplish
far more than many developers expect" and "we've identified three
situations where multiple agents consistently outperform a single
agent: when context pollution degrades performance, when tasks can
run in parallel, and when specialization improves tool selection or
task focus. Outside these situations, the coordination costs
typically exceed the benefits" (sections "The case for starting with
a single agent" and "What is a multi-agent system?"; quotes as a
summarising fetch returned them, joined from consecutive pieces)
[1]. Its closing advice: "Start with the simplest approach that
works, and add complexity only when evidence supports it" [1]. The
older article says the same of agentic systems as a whole: "finding
the simplest solution possible, and only increasing complexity when
needed. This might mean not building agentic systems at all"
(summarised fetch) [2]. The product documentation agrees and points
at [1]: the managed-agents page asks "Not sure a multiagent setup
fits your problem?" and links it [10]; the agent-teams page says
"For sequential tasks, same-file edits, or work with many
dependencies, a single session or subagents are more effective" and
"For routine tasks, a single session is more cost-effective" [7].

**F2. The vendor advises against dividing agents by role or type of
work, and for dividing by context; its own sources are not uniform
on this.** [contested within the vendor's own material; engineering
articles and documentation] The article [1], section "Context-centric
decomposition" (summarised fetch): "Dividing by type of work (one
agent writes features, another writes tests, a third reviews code)
creates constant coordination overhead. Each handoff loses context";
agents split by problem type "engage in a 'telephone game,' passing
information back and forth with each handoff degrading fidelity";
"In one experiment with agents specialized by software development
role (planner, implementer, tester, reviewer), the subagents spent
more tokens on coordination than on actual work"; and of teams it
observed, "separate agents for planning, execution, review, and
iteration ... suffered from lost context at each handoff and spent
more tokens coordinating than executing". The rule given: "Work
should only be split when context can be truly isolated"; "an agent
handling a feature should also handle its tests". Pulling the other
way: the long-running harness article of 2026-03-24 built "a
three-agent system" of planner, generator and evaluator and judged
the difference in output quality "immediately apparent" against a
solo run (summarised fetch) [4]; the managed-agents documentation
lists "Specialization: Route to agents with domain-focused system
prompts and tools, such as a security agent or a documentation
agent, rather than loading a single agent with every capability"
among "Patterns that work well" [10]; the agent-teams page's first
example spawns "one on UX, one on technical architecture, one
playing devil's advocate" and notes it works "because the three
roles are independent and can explore the problem without waiting on
each other" [7]. This note's own reading, marked as such: what the
vendor endorses is roles as independent perspectives on one input
and a judge kept apart from the maker; what it warns against is
roles as a relay in which one piece of work passes from hand to
hand.

**F3. Orchestration is sorted by who holds the plan, and the newest
recommendation for larger work is a script, not a conversation.**
[vendor documentation; read on the raw pages] Claude Code's
documentation names "five ways to work on several tasks at once:
subagents, agent view, agent teams, dynamic workflows, and projects"
[9] and compares them by "who holds the plan": with subagents
"Claude, turn by turn"; with agent teams "The lead agent, turn by
turn"; with workflows "The script" [8]. Scale per the same table:
subagents "A few delegated tasks per turn", teams "A handful of
long-running peers", workflows "Dozens to hundreds of agents per
run" [8]. "A workflow moves the plan into code ... so Claude's
context holds only the final answer", and it "can have independent
agents adversarially review each other's findings before they're
reported" [8]. The managed (cloud) documentation gives the plainest
steer: dynamic workflows are for "Most work that needs more than one
agent: work with many pieces, parallel work, or a long task that
should complete sooner", delegation to subagents for when "the agent
should follow up with a subagent after it reports, or it needs
specialists that you list", and an advisor model for when "One agent
should do the work, with an advisor model's judgment at key moments"
[10]. Agent teams remain "experimental and disabled by default", and
the page tells the reader to "check whether a lighter option does
the job" first [7]. Communication between workers is the exception,
not the rule: subagents report to their caller, agent-view sessions
"only to you", teammates alone message each other [9].

**F4. Hard and advised limits keep the shape shallow and small.**
[vendor documentation; raw pages; figures as of 2026-12-30]
Managed agents: "Delegation is one level deep, and a session can
have at most 25 child threads at a time" [10]. Agent teams: "No
nested teams"; "Start with 3-5 teammates for most workflows"; "Three
focused teammates often outperform five scattered ones"; "5-6 tasks
per teammate" [7]. Workflows: "Up to 16 concurrent agents by
default", "1,000 `agent()` calls per run", a size guideline whose
default is `medium`, "Fewer than 10 agents", and an advisory "Large
workflow" warning above 25 agents or a projected 1.5 million tokens
[8]. This agrees with the bound of about four the project already
holds from independent studies [16].

**F5. The one multi-agent pattern recommended without reservation is
a separate verifier, and it comes with its own warning.** [vendor
claim; engineering articles, summarised fetches, and documentation]
The verification subagent is "a dedicated agent whose sole
responsibility is testing or validating the main agent's work" [1].
The reason is in [4]: "agents reliably skew positive when grading
their own work". The warning: "The most significant failure mode for
verification subagents is marking outputs as passing without
thorough testing", answered by concrete criteria and explicit
instructions [1]. The evaluator is not always worth having: "It is
worth the cost when the task sits beyond what the current model does
reliably solo" [4]. The documentation carries the pattern into
practice: a workflow prompt such as "have a second agent review
every contract, not only the ones where the first agent found
something" [10], and "adversarially verify each finding before
reporting it" [8]. The project's earlier note holds the other half:
a reviewer asked for gaps reports some regardless [15].

**F6. State is handed across sessions through artefacts outside the
context window, never through the conversation.** [vendor claim;
engineering articles, summarised fetches, and documentation]
The 2025-11-26 article starts from "each new session begins with no
memory of what came before" and answers with "an initializer agent
that sets up the environment on the first run", a progress file "
alongside the git history", a feature list the agent may edit "only
by changing the status of a passes field", and commits "with
descriptive commit messages"; the failures it answers are doing "too
much at once" and declaring "the job done" [3]. The 2026-03-24
article distinguishes "Context resets - clearing the context window
entirely and starting a fresh agent, combined with a structured
handoff" from compaction, "where earlier parts of the conversation
are summarized in place", and passes work between agents by files:
"one agent would write a file, another agent would read it" [4]. The
2025-09-29 article assigns three techniques to three kinds of work:
"Compaction maintains conversational flow for tasks requiring
extensive back-and-forth; Note-taking excels for iterative
development with clear milestones; Multi-agent architectures handle
complex research and analysis where parallel exploration pays
dividends"; a subagent may use "tens of thousands of tokens or more"
and "returns only a condensed, distilled summary of its work (often
1,000-2,000 tokens)" [6]. The managed service makes the same idea
infrastructure: the session log is "a context object that lives
outside Claude's context window", "nothing in the harness needs to
survive a crash", and a new harness "can be rebooted with
`wake(sessionId)`" [5]; the documentation calls the service
"stateful by design: sessions are long-running, resume cleanly after
pauses, and store conversation history, sandbox state, and outputs
server-side" [11]. The local mechanisms resume unevenly: a workflow
is "Resumable in the same session" and, after the session is left,
"the run doesn't continue on its own" [8]; in agent teams "Exiting
and resuming leaves in-process teammates stopped" [7].

**F7. A harness is expected to shrink as models improve.** [vendor
claim; two engineering articles, summarised fetches] "every
component in a harness encodes an assumption about what the model
can't do on its own" [4]; "harnesses encode assumptions about what
Claude can't do on its own" and "those assumptions need to be
frequently questioned" [5]. In [4] the author, on a newer model,
"started by removing the sprint construct entirely" and kept the
planner and the evaluator. The 2025-11 article left open the very
question of this card: "it's still unclear whether a single,
general-purpose coding agent performs best across contexts" or
whether "specialized agents like a testing agent, a quality
assurance agent" do better [3]. Read with F2: the vendor treats the
number and kind of agents as something to re-test per model, not as
a settled architecture.

**F8. The person stands at four places: the brief, an optional plan
gate, the permission requests, and steering or stopping; none of the
mechanisms lets an agent stand in for him.** [vendor documentation;
raw pages unless marked] The brief: teammates "don't inherit the
lead's conversation history", so the spawn prompt carries the task
[7]. The plan gate exists but is uneven: a workflow's "per-run
prompt shows the planned phases" with "View raw script" in the
interactive modes, but in bypass mode, `claude -p` and the Agent
SDK "Claude Code doesn't prompt you" [8]; in the managed service
"There's no approval step before a run starts, so nothing enforces
this" [10]. Inside a workflow there is "No mid-run user input ...
For sign-off between stages, run each stage as its own workflow"
[8]. Permission requests come to one place: "Teammate permission
prompts appear in the lead session, so approve them there yourself"
[7]; in the managed service a subagent's request "is cross-posted to
the primary thread" and the client answers with
`user.tool_confirmation`, routed back by the server [12]. No agent
answers for the person: a message from a teammate "can't answer a
permission prompt on your behalf", and the classifier "treats an
approval claim relayed from another agent as untrusted input" [7];
in the managed service "Nothing in a subagent's thread counts as
your intent" [12]. Steering: "Send additional user events to guide
the agent while it runs, or interrupt it to change direction" [11];
"Monitor and steer ... Letting a team run unattended for too long
increases the risk of wasted effort" [7]; a workflow run can be
paused, stopped or have one agent restarted from its progress view
[8]. A cost ceiling is the person's too: a session budget is "a
single shared cap across all of a session's threads" and must be set
at creation [10][12]. Where an agent needs him, the stated answer is
a state on one screen: agent view lists sessions as working, "Needs
input", idle, completed, failed or stopped, and a question can be
answered from the list (summarised fetch) [13].

**F9. Cost is the stated price of every multi-agent form, and the
surfaces differ in what pays for it.** [vendor claim; figures dated
by their sources] "multi-agent implementations typically use 3-10x
more tokens than single-agent approaches for equivalent tasks"
(2026-01-23; summarised fetch) [1]. A solo run of 20 minutes and 9
USD against a full harness of 6 hours and 200 USD: "over 20x more
expensive" (2026-03-24; summarised fetch) [4]. "Token costs scale
linearly" with teammates [7]; "Running several sessions or subagents
at once multiplies token usage" [9]. On a subscription a workflow's
tokens "draw on your usage limits", and a run that hits the limit
waits for the reset only in an interactive terminal session or a
local desktop session, not under `claude -p`, the Agent SDK or a
background session, where "the affected agent fails instead" [8];
each agent-view session "uses your subscription quota independently"
(summarised fetch) [13]. The managed service is reached with "A
Claude API key" [11]; no subscription route is named on the pages
read. All as of 2026-12-30.

**F10. Unattended (headless) runs do not get every orchestration
form.** [vendor documentation; raw pages] "In non-interactive mode
with the `-p` flag, including Agent SDK sessions, Claude doesn't
spawn teammates" [7]. Workflows are available under `claude -p` and
the Agent SDK, with the start governed by permission rules and not
by a prompt, and the opt-in keyword does not fire from "a prompt
passed with `-p`", "a scheduled task prompt" or "a webhook payload"
[8]. "In every approach the workers are Claude sessions. To involve
a different tool, expose it to Claude as an MCP server" [9].

## Unexpected

**The vendor now ships its own control-centre surfaces.** The card's
context assumes a control centre has to be found or built. The
documentation describes agent view, "One screen to dispatch and
monitor sessions running in the background ... Research preview",
for when "You have several independent tasks and want to hand them
off, check status at a glance, and step in only when one needs you",
and Projects, "One ongoing conversation ... Claude starts parallel
sessions called threads, gives each one the project's instructions,
and shows you which ones need you", running in the cloud, in public
beta on the paid plans [9]. Neither is described as a fleet in
roles, and neither lets the person set the number and kind of agents
as a configuration; whether they cover what is wanted is for another
card. The Projects page itself was not opened.

**A role fleet is what the vendor's when-not guidance names.** The
card's context assumes agents in organisational roles; [1] says that
dividing by role "creates constant coordination overhead" and that a
role-specialised team spent more on coordinating than on working.
The question is answered above as put; this is a lead for the plan's
synthesis, and F2 records that the vendor's own material is not of
one mind.

**The managed service can run on one's own infrastructure.** The
overview lists "Self-hosted execution: Sandboxes on infrastructure
you control" and "Self-hosted service: The whole Managed Agents
service on your own infrastructure" [11]. The linked pages were not
opened; what it needs and costs is not known here.

**A name has moved since the project's last note.** The
documentation index describes "scheduled tasks, formerly routines"
(summarised fetch of the index) [14]; the note of 2026-10-03 [15]
speaks of routines.

## Not found

- Vendor guidance on agents that answer, in a person's place, the
  questions a specification method would put to him, or on agents in
  business roles (owner, project manager, architect). Looked for in
  [1], [4], [7], [8], [10]; the nearest statements are F2 and the
  rule that no agent's message counts as the person's intent (F8).
- A vendor measurement comparing its own mechanisms (subagents,
  teams, workflows, one session) on the same task. The figures found
  are one article's 3-10x [1] and one experiment's 20x [4].
- An independent test of these vendor claims was not searched for in
  depth; a search result pointed to third-party commentary and a
  preprint on single against multi-agent at equal token budgets,
  none opened, none used.
- The Agent SDK's pages on sessions, session storage, hosting and
  user input: seen in the index [14], not opened, the budget being
  spent. How state is handed across sessions in a self-built SDK
  harness is therefore not covered by this note.
- The subagents page: opened, but the fetch returned an outline and
  no text; whether subagents may spawn subagents, how background
  subagents surface questions, and the concurrent-subagent limit
  were not verified here.
- The Limitations section of the agent-view page and any cap on the
  number of background sessions: the fetch covered the first
  100,000 of about 141,000 characters and found no numeric cap.
- Publication dates of the documentation pages: undated; read on
  2026-12-30.
- The vendor's 2025 research-system article was not re-opened; what
  the project holds of it is in [15] and [16].

## Options

**A. One orchestrating session, subagents split by context, a
separate verifier.** The shape [1] recommends first. For: least
coordination, the cheapest of the multi-agent forms, works headless.
Against: the orchestrator's context is the bottleneck; no roles, so
no "fleet" to configure.

**B. A scripted pipeline (dynamic workflow), one workflow per stage
with the person's sign-off between stages.** The vendor's
recommendation for "most work that needs more than one agent"
[8][10]. For: the plan is a readable, rerunnable script; cross-
checking is built in; available headless and in the cloud. Against:
no question can reach the person inside a run; resumption is tied to
the session locally; token use is the highest.

**C. A team of peers for the exploring stages only (research,
review, competing drafts).** Where [7] says teams are strongest and
where roles as perspectives are endorsed. For: closest to the fleet
in roles. Against: experimental, interactive sessions only, poor
resumption, no per-teammate permission mode, the person is advised
not to leave it unattended.

**D. The managed service with a coordinator and listed specialist
agents.** For: durable sessions, a session budget, one event stream
on which every request for the person arrives, self-hosting named.
Against: reached by API key, so paid by tokens on the pages read;
beta; a client has to be built or found to be the screen.

**E. The role fleet as the card's context describes it, as a relay
of business roles.** Against the vendor's explicit guidance [1]. If
chosen all the same, the vendor's own practice gives the guards:
hand work over by files and not by messages [4], keep the judge
apart from the maker [4], and re-test each role's worth when the
model changes [4][5].

## Relevance to this project

The measure this card supplies for every candidate system, in plain
words: does it let one agent do the work where one suffices; does it
split by separable context and not by job title; who holds the plan
(a model turn by turn, a lead, a script) and can the person read it;
is state kept in files and a log that outlive a session; do requests
for the person arrive in one place, and can no agent answer them for
him; is there a cap on spend and a way to stop; does it run
unattended, and on which kind of account.

The recommendation, this note's own inference from the findings: a
staged pipeline (option B) whose stages are few, each with one
working agent or a small fan-out by context and a separate verifier
(option A inside each stage), and roles used only as independent
perspectives in the exploring stages (option C's idea, without
depending on the experimental mechanism). It rests on F1 to F5 and
F8, and is chosen against the role relay of option E, which is the
one form the vendor names as a known failure. It should be held
loosely: F2 shows the vendor contradicting itself with a working
three-role harness, F7 shows it expecting the answer to change with
each model, and every figure here is the vendor's own.

Two things to carry into the other cards as questions, not
conclusions: the brief-and-result wish meets a documented limit, no
mid-run question in a workflow and no enforced plan gate in the
managed service (F8), so "answer in one place when an agent needs
him" is served by agent view, by a team lead's session or by the
managed event stream, not by the scripted form; and the subscription
route narrows exactly where the run is unattended (F9, F10).

Consult when: a candidate orchestration system is judged against the
vendor's practice; the number and kind of agents for a pipeline is
decided; roles are proposed for agents; the handover of state
between stages or sessions is designed; the place where the person
answers an agent is chosen; or the field is re-checked, the agent
view, Projects, agent teams and the managed multiagent block being
previews or betas on 2026-12-30 and the most perishable facts here.

## Sources

1. "Building multi-agent systems: when and how to use them", Cara
   Phillips with contributions from Paul Chen, Andy Schumeister,
   Brad Abrams and Theo Chu, Anthropic (Claude blog), 2026-01-23
   (byline, as the fetch returned it),
   https://claude.com/blog/building-multi-agent-systems-when-and-how-to-use-them
   - primary; summarised fetch, twice, quotes returned in pieces of
   a sentence; original.
2. "Building effective agents", Erik S. and Barry Zhang (as
   printed), Anthropic, 2024-12-19 (byline),
   https://www.anthropic.com/engineering/building-effective-agents
   - primary; summarised fetch; original.
3. "Effective harnesses for long-running agents", Justin Young,
   Anthropic, 2025-11-26 (byline),
   https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents
   - primary; summarised fetch; original.
4. "Harness design for long-running application development",
   Prithvi Rajasekaran, Anthropic, 2026-03-24 (byline),
   https://www.anthropic.com/engineering/harness-design-long-running-apps
   - primary; summarised fetch; original.
5. Engineering article on the design of Managed Agents (the brain
   decoupled from the hands; the title was not captured from the
   page), Lance Martin, Gabe Cemaj and Michael Cohen, Anthropic,
   2026-04-08 (byline),
   https://www.anthropic.com/engineering/managed-agents
   - primary; summarised fetch; original.
6. "Effective context engineering for AI agents", Anthropic Applied
   AI team (Prithvi Rajasekaran, Ethan Dixon, Carly Ryan, Jeremy
   Hadfield and others), 2025-09-29 (byline),
   https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents
   - primary; summarised fetch, the section on long-horizon tasks
   only; original.
7. Claude Code documentation, "Orchestrate teams of Claude Code
   sessions", Anthropic, undated, read 2026-12-30,
   https://code.claude.com/docs/en/agent-teams.md
   - primary; in full, the page's own Markdown; original.
8. Claude Code documentation, "Orchestrate subagents at scale with
   dynamic workflows", Anthropic, undated, read 2026-12-30,
   https://code.claude.com/docs/en/workflows.md
   - primary; in full, the page's own Markdown; original.
9. Claude Code documentation, "Run agents in parallel", Anthropic,
   undated, read 2026-12-30,
   https://code.claude.com/docs/en/agents.md
   - primary; in full, the page's own Markdown; original.
10. Claude Platform documentation, "Multiagent orchestration"
    (Managed Agents, beta), Anthropic, undated, read 2026-12-30,
    https://platform.claude.com/docs/en/managed-agents/multiagent-orchestration.md
    - primary; partially, the page's own Markdown: the opening
    through "List the subagents", the introduction of "Dynamic
    workflows", the limits list and "Tell the agent when to use a
    run", and the headings of the rest; the code samples and the
    advisor section not read through; original.
11. Claude Platform documentation, "Claude Managed Agents overview"
    (beta), Anthropic, undated, read 2026-12-30,
    https://platform.claude.com/docs/en/managed-agents/overview.md
    - primary; in full, the page's own Markdown; original.
12. Claude Platform documentation, "Session threads" (Managed
    Agents, beta), Anthropic, undated, read 2026-12-30,
    https://platform.claude.com/docs/en/managed-agents/session-threads.md
    - primary; in full as to the prose, the code samples passed
    over; the page's own Markdown; original.
13. Claude Code documentation, "Manage multiple agents with agent
    view" (research preview), Anthropic, undated, read 2026-12-30,
    https://code.claude.com/docs/en/agent-view.md
    - primary; summarised fetch of the first 100,000 of about
    141,000 characters, the Limitations section not reached;
    original.
14. Claude Code documentation index, Anthropic, undated, read
    2026-12-30, https://code.claude.com/docs/llms.txt
    - primary; summarised fetch, used only for which pages exist
    and their one-line descriptions; original.
15. The project's note
    `projects/forge/research/2026-10-03-when-an-agent-may-decide-and-when-it-waits.md`
    - secondary to its own sources; read in full on disk.
16. The project's note
    `projects/forge/research/2026-10-24-how-agentic-deep-research-systems-plan-decompose-and-synthesise.md`
    - secondary to its own sources; read in full on disk.

## Opened and not used

- Claude Code documentation, "Create custom subagents",
  https://code.claude.com/docs/en/sub-agents.md - the fetch returned
  an outline of the page and no text to quote; nothing cited from
  it.

## Search record

Queries, in order:

1. Anthropic engineering, multi-agent, long-running agents, harness.
2. Anthropic, when to use multi-agent systems and when a single
   agent.
3. Claude Managed Agents documentation, multiagent sessions.
4. (Disconfirming, reworded) Anthropic, single agent instead of
   multi-agent, coordination overhead, documentation advising
   against subagents.

Pages opened (16 distinct pages, one of them fetched twice): [1]
twice, [2], [3], [4], [5], [6], [7], [8], [9], [10], [11], [12],
[13], [14], and the subagents page listed above. The two attached
notes were read on disk before searching.

The disconfirming query: it found what it looked for, and in the
vendor's own voice. [1] advises starting with one agent, limits
several agents to three situations, and names the split by role as a
failure it observed; [7] and [8] repeat the cost and the when-not in
the product documentation; [3] leaves the single-against-specialised
question open. Against that stand [4], [10] and the examples of [7]
(F2). The reworded query brought no further primary source, only the
same article and third-party commentary, which was not opened.

The run ended on the card's stop rule, in two of its parts together:
the opening budget of about fifteen pages was reached, and each
perspective of the card (when several and when one, orchestration,
state across sessions, where the person stands) had at least one
primary source. The reworded query adding nothing new confirmed it.
