---
date: 2026-12-30
project: forge
topic: the field of supervised agent fleets and the words it uses
status: immutable
engine: claude
model: claude-fable-5-2
usage: —
run: tmp/research/2026-12-30-agentic-run-and-control-centre/card-01
derived_from: the plan: research/2026-12-30-agentic-run-and-control-centre/00-plan.md, card 1; web sources below
---

# Surveys and comparisons of supervised agent fleets exist, but the field is split into three vocabularies and none names the wanted system

<!-- Shape: templates/research.md -->

## In short

Surveys and comparisons exist, in quantity, but they do not describe
one category. Three communities each have their own words. Enterprise
analysts settled in 2026 on "AI agent management platform" (Gartner,
first Magic Quadrant reported in autumn 2026) and "agent control
plane" (Forrester, from December 2025); both mean governance of an
organisation's agent estate, not a person steering a working fleet.
Practitioners around coding agents keep two large curated lists
under the words "agent orchestrators", "parallel coding agents",
"multi-agent swarms" and "coordination and team systems"; the
vendors' words for the person's seat are "mission control" and
"command center". Academia has one survey of "LLM-based human-agent
systems" and a loop vocabulary (in, on, out of the loop). The
disconfirming query partly succeeded: an established name and a
standard comparison do exist, but for the enterprise governance
layer only. For the thing the card describes, a role-based fleet
with one place to see, steer and answer, no independent standard
comparison was found, and the names are unsettled. The unexpected
thing: "control plane" is the settled analyst term, and it means
the governance layer, which is a different product from the
operator's seat. Every page was read through a summarising fetch,
so the quotes below are as that fetch returned them.

## Question

#### Card 1: the field and its words
- **Question:** does a survey or a comparison exist of systems that run a fleet of AI agents under a person's supervision, with a place where the person sees, steers and answers, and in what words does the field speak of it?
- **Why it matters:** its return may reword every other card and tells whether the category is established at all.
- **What would answer it:** survey and comparison pages, and the terms they use, from publishers who do not sell one of the systems.
- **Where to look:** survey articles and comparisons of 2025 and 2026, curated lists of agent orchestration tools, academic surveys of multi-agent systems with a human in the loop.
- **Disconfirming query:** expected is an emerging category with unsettled names; the query looks for an established category with a settled name and a standard comparison.
- **Stop rule:** nothing new from a differently worded query, a primary source for every perspective of the card, about fifteen pages opened.

The baseline the note must beat: the expectation that the category
is emerging and its names unsettled, held without a source. The note
beats it if it names the terms in use, says who uses each and for
what, and shows whether any of them is settled with a standard
comparison behind it.

## Key findings

**F1. Enterprise analysts have a settled name and a standard
comparison, for the governance layer.** [emerging; analyst reports,
read through a trade-press report and the analyst's own blog] Gartner
names the market "AI agent management platforms". Its own pages
refused the fetch (HTTP 403) [9][10], so this rests on one secondary
source: CX Today reported on 2 November 2026 "The first Gartner
Magic Quadrant for AI Agent Management Platforms", with the
definition quoted as "centralized tools for managing AI agents
regardless of where they run", combining security, governance and
FinOps capabilities, and with thirteen vendors placed, Microsoft,
IBM and ServiceNow as Leaders [8]. The same article reports a
Gartner forecast: "by 2029, 60% of AI agents will be managed through
an agent management platform" [8]; that is a forecast, not a fact.
The article contradicts itself on one placement: its subheadline
puts ServiceNow among the Challengers, its body among the Leaders
[8]. Forrester names the same layer "agent control plane", defined
on 4 December 2025 as "an enterprise control plane that inventories,
governs, orchestrates, and assures" heterogeneous agents "across
vendors and domains" (section introducing the term) [6]. Both
definitions describe an organisation governing an estate of agents
from many vendors: registry, policy, audit, cost. Neither describes
a person handing a brief to a fleet and answering its questions.

**F2. Forrester splits the field into three planes, and only one of
them is the control plane.** [single source; analyst blog] The
planes are build, orchestration (agents embedded in business
workflows, called adaptive process orchestration) and management and
governance, "emerging as the 'agent control tower' or 'agent control
plane'" [6]. The post argues that oversight "must live outside the
agent's execution loop" [6]. In late February 2026 Forrester polled
47 vendors: "Seventy-nine percent of participating vendors recognize
agent control planes as a meaningful and distinct product category"
(introduction) [7]. That is a poll of sellers, not of buyers. The
same post places the whole field early: "We are in the 'dial-up
internet' phase of the agentic era" [7].

**F3. Independent trade-press comparisons exist under "agent
orchestration", and they call the category new.** [consensus of two
independent trade publications; journalism, no testing reported]
CIO published "21 agent orchestration tools for managing your AI
fleet" on 5 March 2026; it uses "agentic orchestration tools" and
"platforms for orchestrating AI agents", calls the space "quickly
evolving", and does not use "control plane" or "command center" [3].
Its 21 tools span unlike things: agent frameworks (LangGraph,
CrewAI, AutoGen), workflow engines (Temporal, Prefect, n8n),
enterprise suites (Agentforce, ServiceNow), IT-operations products
(PagerDuty, Dynatrace) and one coding agent (Devin) [3]. InfoWorld
on 5 August 2026 counts "more than 60 commercial and open source
platforms", says "AI agent orchestration platforms are a new
category" (section 5), and describes them as serving "as a control
plane to manage work between AI agents, people, and automations"
(introduction) [4]. Its first evaluation criterion is "Observable
control, oversight, and trust" [4]. Neither is a tested comparison
with a shared method; both are lists with commentary.

**F4. Practitioners around coding agents keep two large curated
lists, with their own taxonomy.** [emerging; community-curated
lists, undated, read live on 2026-12-30] The list
awesome-agent-orchestrators describes itself as "A curated list of
open source and source available tools for orchestrating agents"
and sorts entries under: Parallel Coding Agents (Terminal), Parallel
Coding Agents (Desktop & Web), Multi-Agent Swarms, Autonomous Loop
Runners, Autonomous Task Runners, Agent Infrastructure & Primitives,
Personal Assistants [1]. The fetch counted about 172 entries in the
desktop and web section and 58 under Multi-Agent Swarms; the last
part of the file was not read, so the counts are of the first
100,000 characters [1]. A second list,
awesome-multi-agent-orchestrators, uses: Parallel Coding-Agent
Runners, Multi-Agent Platforms And Builders, Coordination And Team
Systems, Not Open But Important, CLI Agent Session Workspaces,
Governance And Enforcement, Agent-Friendly Tooling [2]. Its
publisher lists a product of its own name under Agent-Friendly
Tooling [2], so it is not fully disinterested, though that product
is not an orchestrator. The role-based fleets of the card's context
sit in "Multi-Agent Swarms" [1] and "Coordination And Team Systems"
[2]; both lists name Paperclip, Squad, CrewAI and Gas Town there or
nearby [1][2].

**F5. One practitioner's guide gives the clearest taxonomy and says
nothing in it is mature.** [single source; practitioner claim by an
engineer employed at a networking vendor's incubation unit, on a
personal site] Dated 6 April 2026, updated 8 April 2026, it sorts
tools into Cloud-Based Autonomous Agents, Issue-to-PR Orchestrators,
Multi-Agent Team Orchestrators, Local Multi-Agent Orchestrators,
Fleet-Scale Platforms, Frameworks That Enable Orchestration and
Custom Roll Your Own [5]. Its verdict: "Every tool in this landscape
is either early-stage, alpha, or a managed service with
constraints", and "None of the tools in this landscape provide a
complete enterprise control framework out of the box" [5]. It names
three gates of supervision: human-in-the-loop ("Agent proposes,
human approves every significant action"), human-on-the-loop, and
autonomous with harness, and says most tools sit in the first [5].
The figure is eight months old on the date of this note.

**F6. The vendors' words for the person's seat are "mission control"
and "command center"; "control plane" they keep for the
administrator.** [vendor claim; one vendor's own announcement] The
announcement of Agent HQ on 28 October 2025 names the seat "mission
control" and glosses it as "a unified command center that follows
you wherever you work", a single place to assign, steer and track
several agents; "control plane" is a separate feature there, "your
agent governance layer", for administrators setting policy and
audit; "fleet" appears as framing, "orchestrate a fleet of
specialized agents" [11]. This is one vendor's usage, cited as a
primary source for the words, not for the product's merit. It agrees
with F1 and F2 on what "control plane" means.

**F7. Academia has a survey of the human-agent relation, not of the
control surface.** [single source for the survey; peer-review status
not confirmed on the page opened] "LLM-Based Human-Agent
Collaboration and Interaction Systems: A Survey" (arXiv 2505.00753,
first version 1 May 2025, fifth version 6 May 2026) coins "LLM-HAS"
and states: "This paper provides the first comprehensive and
structured survey of LLM-HAS" (abstract) [12]. Its components are
environment and profiling, human feedback, interaction types,
orchestration and communication [12]. Only the abstract page was
read. A search summary said the paper appeared in the Findings of
ACL 2026; that page was not opened and the claim is not confirmed.

**F8. The loop vocabulary is the common language for how much the
person is involved.** [emerging; practitioner essay] An essay of 4
March 2026 on a widely read software-engineering site distinguishes
humans out of the loop, in the loop ("we become a bottleneck") and
on the loop ("The right place for us humans is to build and manage
the working loop"), and reports "middle loop" as another group's
word for the same [13]. It does not discuss fleets or a control
surface [13]. The same three words are used as gates in [5]. The
words describe a stance, not a product category.

**F9. The disconfirming query found an established category, and it
is not the card's.** [the agent's own reading of F1 to F8] The
expectation was an emerging category with unsettled names. For
enterprise governance of agents it is disconfirmed: two analyst
firms, a named market each, a first standard comparison in 2026
[6][7][8]. For a person supervising a working fleet from one seat
it stands: the independent sources call the field new [4], early
[5][7] and quickly evolving [3], the lists hold hundreds of entries
under headings that differ between lists [1][2], and no independent
comparison of such systems by a shared method was found.

## Unexpected

"Control plane" does not mean what a reader of the card's context
would take it to mean. The card's context speaks of one control
centre where a person sets the fleet, watches and answers. In the
analysts' usage [6][8] and in the one vendor announcement read [11]
the control plane is the administrator's governance layer over all
agents of an organisation, and the operator's seat has other names:
mission control, command center [11], dashboard, manager view [5].
A search for "control plane" returns governance products; a search
for the operator's seat needs the other words. A search summary
suggested that some practitioner tools call themselves a control
plane for parallel coding agents; that usage was not confirmed on an
opened page.

The practitioner field is overwhelmingly about coding. Both curated
lists [1][2] and the practitioner's guide [5] are organised around
coding agents working on a repository. The card's context describes
a fleet that turns a brief into specification documents before any
code. The nearest headings are "Multi-Agent Swarms" [1],
"Coordination And Team Systems" [2] and "Multi-Agent Team
Orchestrators" and "Fleet-Scale Platforms" [5], and what stands
under them was not examined in this card.

The count of tools is itself a signal. One list holds on the order
of four hundred entries [1], most of them small projects. A category
with that many entrants and no shared comparison is one where a
choice by reputation is not possible and each candidate has to be
read at its source. This is the agent's inference from [1], not a
claim of the list.

One list has a section "Not Open But Important" and one "Governance
And Enforcement" kept apart from the orchestrators [2], which
mirrors the analysts' split of planes [6] from the practitioners'
side.

## Not found

- No independent, tested, like-for-like comparison of systems that
  run a role-based fleet under one person's supervision. Looked for
  in trade press, curated lists and analyst pages; found only lists
  with commentary [3][4] and curated catalogues [1][2].
- No academic survey of supervisory interfaces for a fleet of
  agents. The one human-oversight paper opened studies a single
  computer-use agent (see Opened and not used).
- No settled name for the operator's seat. "Mission control" and
  "command center" are confirmed on one vendor's page only [11].
- Gartner's own definition and the date of its Magic Quadrant: the
  pages refused the fetch [9][10]; the definition is known only as
  quoted by a trade publication [8], and the date of 27 October 2026
  only from a search summary, unconfirmed.
- Forrester's landscape report and any Wave on the control plane:
  the blog announces questionnaires for a landscape report in April
  2026 [7]; the report itself and a Wave that vendor pages in the
  search results claim for the fourth quarter of 2026 were not
  opened and are not confirmed.
- No source on how many of the listed tools run on a subscription
  as against tokens, or on one's own machine as against a cloud;
  the card did not ask it and nothing opened says it.

## Relevance to this project

The recommendation, the agent's own: treat the wanted system as
belonging to the practitioner field of F4 and F5, not to the analyst
category of F1, and word the other cards accordingly. It rests on
the match of the card's context (a brief in, roles, one person
answering) with the headings "multi-agent team orchestrators",
"coordination and team systems", "multi-agent swarms" and
"fleet-scale platforms" [1][2][5], and on the mismatch with the
governance products the analysts compare [6][8]. It is chosen
against starting from the Magic Quadrant, which is the only standard
comparison found but compares enterprise governance suites for
organisations with agents from many vendors.

Words worth carrying into other cards' queries, each confirmed on an
opened page: "agent orchestrator", "parallel coding agents",
"multi-agent swarm", "coordination and team systems", "fleet-scale
platform", "mission control", "command center", "human-on-the-loop",
"approval gate". Words to use with care: "control plane" and "agent
management platform", which lead to governance products.

The two curated lists [1][2] and the guide [5] are the practical
entry points for a card that looks for candidates; none of them is
a verdict on any candidate, and the guide's own verdict is that
nothing is mature [5]. Whether the category is established: as a
market for enterprises, yes since 2026; as the thing wanted here,
no, and a ready-made system has to be judged tool by tool.

Consult when: wording a search for candidate systems; someone
proposes a product described as an agent control plane or agent
management platform; deciding whether an independent comparison can
be relied on in place of reading each candidate; the terms in, on
and out of the loop need a source.

## Sources

1. awesome-agent-orchestrators, README. A community-curated list on
   a code-hosting site, maintained under a personal account.
   Undated; read live on 2026-12-30.
   https://raw.githubusercontent.com/andyrewlee/awesome-agent-orchestrators/main/README.md
   Kind: primary (the list itself). How read: summarised fetch,
   partially: the first 100,000 of about 116,600 characters, so the
   last sections were not read. Original.
2. awesome-multi-agent-orchestrators, README. A curated list
   published by an organisation that lists its own analytics product
   in the section Agent-Friendly Tooling. Undated; read live on
   2026-12-30.
   https://raw.githubusercontent.com/Agent-Analytics/awesome-multi-agent-orchestrators/main/README.md
   Kind: primary. How read: summarised fetch, in full. Original.
3. "21 agent orchestration tools for managing your AI fleet", Peter
   Wayner, CIO, 5 March 2026 (byline).
   https://www.cio.com/article/4138739/21-agent-orchestration-tools-for-managing-your-ai-fleet.html
   Kind: secondary. How read: summarised fetch, in full. Original.
4. "Five ways to evaluate AI agent orchestration platforms", Isaac
   Sacolick, InfoWorld, 5 August 2026 (byline).
   https://www.infoworld.com/article/4204665/five-ways-to-evaluate-ai-agent-orchestration-platforms.html
   Kind: secondary. How read: summarised fetch, in full. Original.
5. "Autonomous Coding Orchestration: A Practitioner's Guide to the
   Emerging Tool Landscape", Sri Aradhyula, personal site, posted 6
   April 2026, updated 8 April 2026 (byline).
   https://sriaradhyula.github.io/posts/autonomous-coding-orchestration-tools
   Kind: secondary (practitioner). How read: summarised fetch, in
   full. Original.
6. "Announcing Our Evaluation Of The Agent Control Plane Market",
   Leslie Joseph, Forrester, 4 December 2025 (byline).
   https://www.forrester.com/blogs/announcing-our-evaluation-of-the-agent-control-plane-market/
   Kind: primary (the analyst's own definition). How read:
   summarised fetch, in full. Original.
7. "Agent Control Planes Still Need A Robust Standards Stack",
   Leslie Joseph, Forrester, 20 March 2026 (byline).
   https://www.forrester.com/blogs/agent-control-planes-still-need-a-robust-standards-stack/
   Kind: primary. How read: summarised fetch, in full. Original.
8. "Gartner unveils inaugural Magic Quadrant for AI agent
   management", Rhys Fisher, CX Today, 2 November 2026 (structured
   data).
   https://cxtoday.com/gartner-unveils-inaugural-magic-quadrant-for-ai-agent-management
   Kind: secondary. How read: summarised fetch, in full. A report of
   Gartner's result, cited because the original [9][10] could not be
   opened.
9. Magic Quadrant for AI Agent Management Platforms, abstract page,
   Gartner. https://www.gartner.com/en/documents/8557473
   Not opened: the server returned HTTP 403. Never cited for
   content.
10. AI Agent Management Platforms, market page of Gartner's review
    site.
    https://www.gartner.com/reviews/market/ai-agent-management-platforms
    Not opened: the server returned HTTP 403. Never cited for
    content.
11. "Introducing Agent HQ: Any agent, any way you work", Kyle
    Daigle, GitHub, 28 October 2025 (byline).
    https://github.blog/news-insights/company-news/welcome-home-agents/
    (read at the address it redirects to,
    https://blog.github.com/news-insights/company-news/welcome-home-agents/)
    Kind: primary (a vendor on its own product). How read:
    summarised fetch, in full. Original.
12. "LLM-Based Human-Agent Collaboration and Interaction Systems: A
    Survey", Henry Peng Zou and nineteen co-authors, arXiv
    2505.00753, first version 1 May 2025, fifth version 6 May 2026
    (the listing's own dates). https://arxiv.org/abs/2505.00753
    Kind: primary. How read: summarised fetch, partially: the
    abstract page only, not the paper. Original.
13. "Humans and Agents in Software Engineering Loops", Kief Morris,
    martinfowler.com, 4 March 2026 (byline).
    https://martinfowler.com/articles/exploring-gen-ai/humans-and-agents.html
    Kind: secondary (practitioner essay). How read: summarised
    fetch, in full. Original.

## Opened and not used

- "Overseeing Agents Without Constant Oversight: Challenges and
  Opportunities", arXiv 2602.16844, 18 February 2026,
  https://arxiv.org/abs/2602.16844 : off the question; the abstract
  page shows it studies verification of a single computer-use agent,
  not a fleet. Named under Not found only.

## Search record

Queries, in order:
1. survey of human-in-the-loop multi-agent LLM systems, orchestration
   and oversight.
2. agent orchestration tools comparison 2026 with "agent command
   center", "agent control plane", "mission control", fleet.
3. awesome list of agent orchestrators, parallel coding agents,
   kanban, dashboard.
4. Gartner "agent management platform", market guide or magic
   quadrant 2026 (the disconfirming query).
5. Forrester "agent control plane", market category definition (the
   disconfirming query, second wording).
6. "agentic development environment" or orchestrator, humans
   managing fleets of coding agents, "human on the loop", 2026
   essay.
7. Gartner press release on the Magic Quadrant for AI Agent
   Management Platforms, for a first publisher's page that opens.
8. Agent HQ "mission control" announcement on the vendor's blog.

Openings: sixteen fetches. Thirteen returned a page ([1] to [8],
[11] to [13] and the unused arXiv page, with [11] and [7] each
needing a second fetch after a redirect, the redirect counted as an
opening); two were refused with HTTP 403 ([9], [10]).

The disconfirming query found something: an established analyst
category with a settled name at each of two firms and, by one
secondary report, a first Magic Quadrant in autumn 2026. It
disconfirms the expectation for enterprise governance of agents and
leaves it standing for a supervised working fleet with one seat for
the person (F9).

The run ended on the opening budget, about fifteen pages, which is
also the third part of the card's stop rule. The first part was not
fully reached: the last queries still returned new names. The second
part was reached but for Gartner, whose own pages could not be
opened.
