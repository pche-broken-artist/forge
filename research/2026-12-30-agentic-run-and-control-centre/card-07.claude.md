---
date: 2026-12-30
project: forge
topic: what general multi-agent frameworks give a self-built control centre, and what is left to write
status: immutable
engine: claude
model: claude-fable-5-2
usage: —
run: tmp/research/2026-12-30-agentic-run-and-control-centre/card-07
derived_from: the plan: research/2026-12-30-agentic-run-and-control-centre/00-plan.md, card 7; web sources below
---

# General multi-agent frameworks give the plumbing of a control centre, not the control centre

<!-- Shape: templates/research.md -->

## In short

The frameworks read here (LangGraph, the OpenAI Agents SDK, Microsoft
Agent Framework, CrewAI, Google's ADK, the Claude Agent SDK) each give,
by their own documentation, the same four parts: an agent defined by a
role or instructions, a way for one agent to pass work to another, a
pause that stops a run and hands a payload to the calling program, and
a stream of trace events. None of the pages read gives the thing the
card's person wants: one place where a person sets the fleet, watches
it, steers it and answers every waiting agent. In every framework the
pause ends at "the caller"; the queue of open questions, the screen,
the storage of paused runs, the authentication of the answering person
and the routing of an answer back to the right run are the builder's.
Observation is either a vendor's hosted dashboard, a developer's
debugging tool, or an export to a third-party tool. A debate between
agents exists as a named pattern only in Microsoft's group chat among
what was read. Confidence is good on what the documentation says (all
primary, all read through a summarising fetch, which is a tertiary
reading of a primary page) and lower on effort: no source prices the
remaining build. The disconfirming query found a body of accounts of
teams leaving a framework, but the best-known one could not be opened
from its publisher; what was opened are two reasoned positions from
model and agent vendors advising against framework abstraction and
against multi-agent designs as such, and one academic study of
multi-agent failures. The unexpected thing: the strongest objections
are not to frameworks but to the multi-agent shape itself.

## Question

Card 7: general multi-agent frameworks.

- **Question:** what do the general multi-agent frameworks give to one
  who builds the control centre himself (roles, a debate or a hand-off
  between agents, a pause for a person, observation of runs), and what
  would he have to write on top?
- **Why it matters:** it prices the way "we build it ourselves" if no
  ready-made system fits.
- **What would answer it:** the frameworks' own documentation of their
  parts for human intervention and observation.
- **Where to look:** the documentation of the widely used agent
  frameworks and of the model providers' own agent kits; their pages on
  human-in-the-loop and on tracing.
- **Disconfirming query:** expected is that a framework shortens the
  build; the query looks for accounts of teams that left a framework,
  and why.
- **Stop rule:** nothing new from a differently worded query, a primary
  source for every perspective of the card, about fifteen pages opened.

Context given with the card: a person hands a problem over as a brief
and looks at the finished result; a fleet of agents in roles takes the
brief, researches, answers a specification framework's questions,
decides which documents to make and passes the result to a
realisation; the person wants one control centre to set how many
agents and of what kind, see what happens, steer, and answer in one
place when an agent needs him.

The baseline the note must beat: the common assumption that "a
multi-agent framework has human-in-the-loop and observability built
in", taken as meaning that a control centre comes with it. The note
must say, per part, where the framework stops and the builder starts.

## Key findings

**F1. Every framework read stops its human pause at the calling
program; the place where a person answers is the builder's.**
[consensus across vendor documentation; evidence: vendor documentation
of six products, read by summarised fetch] LangGraph's `interrupt()`
pauses a graph and its payload "is surfaced to the caller"; resuming
is a second call with `Command(resume=...)` on the same thread ID, and
the docs' own example calls an application function to get the user's
input [1]. The OpenAI Agents SDK pauses on tool approval and puts the
pending items in `RunResult.interruptions`; the page's example is a
command-line prompt and it prescribes no interface [2]. Microsoft
Agent Framework emits a `RequestInfoEvent` (Python: an event of type
`request_info`) and the application sends the response back; the
sample code carries the placeholder comment "Get the guess from the
human operator or any external system" (section Handling Requests and
Responses) [5]. The Claude Agent SDK says it in one sentence: "Your
application needs to surface these requests to users so Claude can
continue with their input" (opening paragraph) [7]. CrewAI's
production path is a webhook the builder must receive and a resume
endpoint he must call [6].

**F2. The pause needs durable state that the builder supplies and
guards.** [consensus across vendor documentation; evidence: vendor
documentation, summarised fetch] LangGraph requires a checkpointer and
a thread ID, and warns that "In-memory checkpointers lose checkpoints
on restart" [1]. The OpenAI SDK serialises a paused run as `RunState`
and asks for "application-controlled server storage"; it states that
loading a snapshot does "not authenticate the snapshot or the person
submitting it", so authentication and authorisation of the answering
person are the application's [2]. Microsoft saves pending requests
inside a checkpoint and re-emits them on restore [5]. The Claude Agent
SDK holds the call until the callback returns, and for a person who
answers later offers a hook that defers the call so that "the process
can exit and resume later from the persisted session" (section Detect
when Claude needs input) [7].

**F3. A pause re-runs code, so side effects before it must be made
safe by the builder.** [vendor documentation, two products; summarised
fetch] LangGraph: on resume "the runtime restarts the entire node from
the beginning", and the docs head a section "Side effects called
before `interrupt` must be idempotent"; an interrupt inside a
try/except is swallowed, and matching of several interrupts in a node
is "strictly index-based" [1]. OpenAI: "Approval permits a tool call
to execute; it does not guarantee exactly-once execution", with the
advice of a stable idempotency key per action [2].

**F4. Most built-in pauses are approvals of a tool call; an agent
asking the person an open question is a separate and thinner part.**
[vendor documentation; summarised fetch; the scope statement on [2] is
the fetch's reading of the page, not a quoted sentence] The OpenAI
page covers tool approval only [2]. Microsoft says that sequential,
concurrent and group chat orchestrations "do not pause for free-form
user input on their own" and must be paired with a request port in a
custom workflow; only the handoff orchestration returns control to the
user between turns [5]. LangGraph's interrupt carries any
JSON-serialisable payload, so a question is possible, but its wording
and form are the builder's; typed response schemas need
`langgraph>=1.2.12` [1]. The Claude Agent SDK has a ready question
tool (`AskUserQuestion`, one to four questions of two to four options
each, free text possible), with the stated limitation that it "is not
currently available in subagents spawned via the Agent tool" [7]. For
the card's fleet, whose agents are to ask the person where a
specification framework would, this is the part least covered.

**F5. Roles and hand-off are well covered; debate is not a general
primitive.** [vendor documentation; summarised fetch] CrewAI defines
an agent by `role`, `goal` and `backstory`, all required, with
`allow_delegation` off by default [14]. The OpenAI SDK represents a
handoff to the model as a tool (`transfer_to_<agent>`); the receiving
agent "takes over the conversation, and gets to see the entire
previous conversation history", and "Handoffs stay within a single
run"; a specialist that should not take over is an agent used as a
tool [3]. Microsoft lists sequential, concurrent, handoff and group
chat orchestrations over graph workflows [4][5]. Google's ADK lists
graph-based, dynamic and collaborative workflows (a coordinator with
named sub-agents) from version 2.0, beside fixed sequence, loop and
parallel templates [9]. Among the pages read, only Microsoft's group
chat is a named many-voices pattern; no page read documents a debate
with a judge or adversarial review as a ready part. A debate would be
composed from a loop or a graph by the builder (the agent's own
inference from the absence, not a statement of a source).

**F6. Observation is a trace export or a vendor's dashboard, built for
the developer who debugs, not for the person who directs.** [vendor
documentation; summarised fetch] The OpenAI SDK traces runs, model
calls, tool calls, guardrails and handoffs by default and sends them
to OpenAI's hosted Traces dashboard; the page describes no self-hosted
dashboard, lists more than forty third-party trace processors, and
states "Tracing is unavailable for organizations that use OpenAI's
APIs under a Zero Data Retention (ZDR) policy" [8]. LangSmith Studio
is part of the LangSmith platform and is described in the terms of a
developer's tool: editing prompts in nodes, running experiments
against datasets, opening traces for debugging [10]. Microsoft names
telemetry among the features taken from Semantic Kernel [4]; its
observability page was not opened. ADK's documentation lists a web
interface and logging, metrics and traces pages in its navigation [9];
they were not opened. No page read offers a view of a fleet by role
with the open questions of all runs in one list.

**F7. The frameworks are moving under their users.** [vendor
documentation; summarised fetch; dates as given] Microsoft Agent
Framework is "the direct successor" of AutoGen and Semantic Kernel,
"created by the same teams", with migration guides; its Go version is
in public preview (page updated 2026-10-28) [4]. ADK's graph, dynamic
and collaborative workflows require ADK 2.0; its older multi-agent
page now redirects to the workflows page [9]. CrewAI removed an agent
executor in release 1.15.29 and ties its flow-based human feedback to
1.8.0 and later [6][14]. LangGraph changed how interrupts are returned
between a default and a `version="v2"` form [1]. A build on a
framework inherits this churn; no source read measures its cost.

**F8. Model and agent vendors themselves advise against leaning on a
framework's abstractions, and one against the multi-agent shape.**
[contested; evidence: practitioner positions of two vendors with
products of their own to sell, summarised fetch] Anthropic's
engineering post (2024-12-19) says frameworks "often create extra
layers of abstraction that can obscure the underlying prompts and
responses, making them harder to debug" and advises: "We suggest that
developers start by using LLM APIs directly: many patterns can be
implemented in a few lines of code" (section on when and how to use
frameworks) [11]. The same vendor now ships an agent SDK of its own
[7], so the advice is against opaque abstraction, not against kits.
Cognition's post (2025-06-12, by the maker of a single-agent coding
product) says OpenAI's Swarm and Microsoft's AutoGen "actively push
concepts which I believe to be the wrong way of building agents" and
that collaborating agents give fragile systems because context is not
shared [12]. Contradicted in practice by [3][4][5][9], whose vendors
ship multi-agent orchestration as a main feature. Microsoft's own
overview adds: "If you can write a function to handle the task, do
that instead of using an AI agent" [4].

**F9. An academic study finds multi-agent systems fail often and for
reasons of design, not of the model alone.** [single source; evidence:
peer-reviewed empirical study, abstract page read by summarised fetch,
paper body not read] "Why Do Multi-Agent LLM Systems Fail?"
(submitted 2025-03-17, revised 2025-10-26) reports from its abstract
that gains of multi-agent systems on popular benchmarks are often
minimal, and gives a taxonomy of 14 failure modes in three groups
(system design, inter-agent misalignment, task verification), built on
150 traces and applied to more than 1,600 traces from seven
frameworks [13]. Which frameworks, and the failure rates, are in the
body and were not read.

**F10. What the builder writes on top, by the frameworks' own
boundaries.** [the agent's own synthesis of F1 to F6; no source states
this list] (a) a store of runs and paused states with their
identifiers; (b) a service that receives every pause from every run
and holds it as an open item; (c) the screen or channel where the
person sees the items and answers, with his identity checked; (d) the
routing of an answer to the right run and the resume call; (e) a
definition of the fleet (which roles, how many, which model each) and
the code that builds a graph or a crew from it; (f) a view of what
each agent is doing, made from trace events or bought as a tracing
tool; (g) steering during a run (stop, redirect, add context), for
which the frameworks give cancel and streaming-input calls but no
operator's surface [7][9]; (h) idempotency of everything an agent does
before a pause; (i) the bridge to the realisation that takes the
result. No source read prices any of these.

## Unexpected

The card assumes the choice is between a ready-made control centre and
a framework to build one on. Two of the sources reached by the
disconfirming query object one level lower: [12] says the multi-agent
shape itself is fragile because agents decide on partial context, and
[13] finds design-level failures across seven frameworks. This is a
lead, not a conclusion: both concern mainly task-solving agents (code,
benchmarks), and a fleet whose agents produce separate documents under
review may differ. It suggests asking, before any build, whether roles
must be separate agents or can be stages of one agent with shared
context.

The Claude Agent SDK page [7] shows a kit that is not a multi-agent
framework in the graph sense but covers the pause for an open question
more fully than the frameworks read, at the price that the question
tool does not work in its subagents. A build on a model provider's kit
and a build on a graph framework are two different builds; the card
names both under one heading.

Vendor lock of observation: the default trace destination of the
OpenAI SDK is the vendor's own dashboard and is unavailable under zero
data retention [8]; LangGraph's developer view is part of a hosted
platform [10]. Where the brief's content is confidential, observation
may have to be built or self-hosted even if the framework "has
tracing".

## Not found

- No account of a team that left a framework was opened from its first
  publisher. The best-known one (Octomind, on leaving LangChain) did
  not resolve at its publisher's address in two attempts and the
  archive was not reachable with the tools; the search result list
  showed several first-person posts on a developer blogging host,
  which were not opened (self-published, unverifiable authorship,
  mostly about LangChain's chain abstractions, not about multi-agent
  orchestration).
- No source that prices the remaining build (person-days, lines of
  code) on any framework. Looked for in the frameworks' documentation
  and in the result lists of the disconfirming query.
- No framework documentation of a ready debate, adversarial review or
  judge pattern among the pages opened. Microsoft's group chat page
  and ADK's collaborative workflow page, where it would stand, were
  not opened.
- No independent comparison of the frameworks' human-in-the-loop
  parts; everything on them here is each vendor's own page.
- No statement in any page read on running these frameworks on a
  consumer subscription instead of metered API access.
- The observability pages of Microsoft Agent Framework and of ADK, and
  LangGraph's own multi-agent and Agent Inbox pages, were not opened;
  the opening budget ended first.

## Options

1. **Build on a graph framework** (LangGraph, Microsoft Agent
   Framework, ADK 2.0). Gives durable pause and resume, explicit
   control of order, several orchestration patterns. Costs: the whole
   list of F10 is still to write; the idempotency rules of F3; version
   churn (F7); observation tied to a hosted platform or a third-party
   tool (F6).
2. **Build on a model provider's agent kit** (Claude Agent SDK, OpenAI
   Agents SDK). Gives a working agent loop, tool approval, a question
   tool in one case, hand-offs in the other. Costs: one provider; the
   fleet, the queue of questions and the screen are still the
   builder's; the question tool does not reach subagents [7];
   hand-offs stay within one run [3].
3. **Build on the model API directly, with no framework**, as [11]
   advises for a start. Gives full sight of prompts and the least
   churn. Costs: pause, persistence and tracing are written by hand,
   which is the very part the frameworks do cover.
4. **Build nothing and take a ready-made control centre**, if another
   card finds one. This note gives the list (F10) against which such a
   system can be checked: each item is either covered by it or still
   to write.

## Relevance to this project

Recommendation (the agent's own inference, resting on F1 to F6 and
F10): a general multi-agent framework should be priced as saving the
run-time plumbing (roles, hand-off, durable pause, trace events) and
as saving none of the control centre. The parts the person in the
card's context names as what he wants, namely setting the fleet,
seeing it, steering it and answering in one place, are in every
framework read on the builder's side of the line. So "we build it
ourselves on a framework" is a build of an application with a store,
a service, a screen and an identity check, not a configuration. This
is chosen against the reading that human-in-the-loop and tracing in a
feature list mean a usable operator's surface.

Second, and marked as inference: because F8 and F9 put the multi-agent
shape itself in doubt, the cheaper first question is how many of the
roles need to be separate agents at all. A fleet of fewer agents with
shared context shrinks the queue, the routing and the view that F10
lists.

What it rests on is vendor documentation read by a summarising fetch,
current to late 2026; the field moves (F7), so version-bound
statements should be re-read before a decision. What it does not rest
on: any measured effort, any independent comparison, any opened
account of a team that left.

Consult when: a ready-made system is being checked for what it really
covers (use F10 as the list); a build of one's own is being sized;
someone says a framework "has human-in-the-loop" or "has
observability" and the meaning must be pinned down; the number of
separate agent roles is being decided; the question of confidential
traces and hosted dashboards comes up.

## Sources

1. "Interrupts", LangChain (LangGraph documentation), undated page,
   https://docs.langchain.com/oss/python/langgraph/interrupts ;
   primary; summarised fetch of the whole page; original.
2. "Human-in-the-loop", OpenAI (OpenAI Agents SDK for Python
   documentation), undated page,
   https://openai.github.io/openai-agents-python/human_in_the_loop/ ;
   primary; summarised fetch of the whole page; original.
3. "Handoffs", OpenAI (OpenAI Agents SDK for Python documentation),
   undated page,
   https://openai.github.io/openai-agents-python/handoffs/ ; primary;
   summarised fetch of the whole page; original.
4. "Microsoft Agent Framework Overview", Microsoft Learn, dated
   2026-10-28 by the page's structured data (updated_at),
   https://learn.microsoft.com/en-us/agent-framework/overview/agent-framework-overview
   ; primary; in full (returned as page text); original.
5. "Microsoft Agent Framework Workflows - Human-in-the-loop (HITL)",
   Microsoft Learn, dated 2026-08-25 by the page's structured data
   (updated_at),
   https://learn.microsoft.com/en-us/agent-framework/workflows/human-in-the-loop
   ; primary; in full (returned as page text); original.
6. "Human-in-the-Loop (HITL) Workflows", CrewAI documentation, undated
   page, https://docs.crewai.com/en/learn/human-in-the-loop ; primary;
   summarised fetch of the whole page; original.
7. "Handle approvals and user input", Anthropic (Claude Agent SDK
   documentation), undated page,
   https://code.claude.com/docs/en/agent-sdk/user-input ; primary; in
   full (returned as page text); original.
8. "Tracing", OpenAI (OpenAI Agents SDK for Python documentation),
   undated page,
   https://openai.github.io/openai-agents-python/tracing/ ; primary;
   summarised fetch of the whole page; original.
9. "Workflows" (agent workflows overview), Google (Agent Development
   Kit documentation), undated page, https://adk.dev/workflows/ ;
   primary; summarised fetch of the whole page, navigation included;
   original. Reached by redirect from
   https://google.github.io/adk-docs/agents/multi-agents/ .
10. "Studio" observability page, LangChain (LangSmith documentation),
    undated page,
    https://docs.langchain.com/langsmith/observability-studio ;
    primary; summarised fetch of the whole page; original.
11. "Building effective agents", Erik S. and Barry Zhang, Anthropic,
    2024-12-19 (byline),
    https://www.anthropic.com/engineering/building-effective-agents ;
    primary for the vendor's position, secondary on frameworks;
    summarised fetch, the sections on frameworks, agents and
    orchestrator-workers; original.
12. "Don't Build Multi-Agents", Walden Yan, Cognition, 2025-06-12
    (byline), https://cognition.com/blog/dont-build-multi-agents ;
    secondary (a vendor's position on its own market, used only as a
    named position in F8, not as fact); summarised fetch of the whole
    page; original. Reached by redirect from the cognition.ai address.
13. "Why Do Multi-Agent LLM Systems Fail?", Mert Cemri, Melissa Z.
    Pan, Shuyi Yang and ten others, arXiv 2503.13657v3, submitted
    2025-03-17, revised 2025-10-26 (arXiv listing),
    https://arxiv.org/abs/2503.13657v3 ; primary; partially, the
    abstract page only, by summarised fetch, the paper body not read;
    original.
14. "Agents", CrewAI documentation, undated page,
    https://docs.crewai.com/en/concepts/agents ; primary; summarised
    fetch of the whole page; original.
15. "Why we no longer use LangChain for building our AI agents",
    Octomind,
    https://octomind.dev/blog/why-we-no-longer-use-langchain-for-building-our-ai-agents
    ; not opened: the host did not resolve in two attempts (with and
    without www) and the web archive is not reachable with the tools;
    not cited for content.

## Opened and not used

- https://adk.dev/agents/multi-agents/ : a redirect stub with no
  content, superseded by [9].

## Search record

Queries, in order:

1. multi-agent framework human-in-the-loop interrupt documentation
   (LangGraph).
2. why teams left LangChain / replaced an agent framework with own
   code (the disconfirming query).
3. OpenAI Agents SDK handoffs, tracing, human-in-the-loop docs.
4. Microsoft Agent Framework as AutoGen successor, workflows,
   human-in-the-loop, observability.
5. "Why Do Multi-Agent LLM Systems Fail" arXiv (second wording of the
   disconfirming query, toward studies and not blog posts).

Pages opened (fifteen fetches returned content, one of them an empty
redirect stub): [1], [2], [8], [4], [11], [6], [7], [5], the ADK stub,
[13], [12], [9], [3], [10], [14]. Failed or refused fetches, not
counted as read: Octomind twice (host not resolved), the web archive
once (not reachable), and two redirect notices followed to [9] and
[12].

What the disconfirming query found: a result list of first-person
posts about leaving LangChain, none opened from a first publisher that
could be reached and that met the bar; the one company account ([15])
was unreachable. In its place two vendor positions against framework
abstraction and against multi-agent designs ([11], [12]) and one
academic study of multi-agent failures ([13], abstract only). The
expectation "a framework shortens the build" is not refuted for the
run-time plumbing and is not supported for the control centre itself;
the accounts of leaving remain unverified here.

The run ended on the opening budget (about fifteen pages), with a
primary source in hand for each perspective of the card (roles,
hand-off, pause for a person, observation) and the gaps named under
Not found.
