---
date: 2026-12-30
project: forge
topic: the forge run by agents and a control centre over a fleet of agents
status: immutable
engines: claude
derived_from: the principal's word of 2026-12-30; the notes research/2026-10-03-when-an-agent-may-decide-and-when-it-waits.md, research/2026-10-03-where-the-forge-asks-for-the-principals-word.md, research/2026-10-02-running-reviewers-without-the-conversation.md, research/2026-10-03-testing-the-behaviour-of-a-prompt-framework.md, research/2026-10-23-calling-another-model-from-the-forge-without-accounts.md, research/2026-10-03-operating-claude-code-for-many-users-in-a-company.md, research/2026-10-24-how-agentic-deep-research-systems-plan-decompose-and-synthesise.md, research/2026-09-28-human-ai-elicitation-over-artefacts.md, research/2026-08-25-comparable-projects-landscape.md; no second engine
---

# The forge run by agents and a control centre over a fleet of agents

<!-- Shape: templates/research-plan.md -->

## Summary

One engine made every note, so nothing below is a second voice; almost
every source is a vendor or an author on its own product, most read
through a summarising fetch, and nothing was run.

**No ready-made system does the whole thing.** No product found, open
or commercial, takes a brief, puts roles to work, answers a
specification method's questions in the owner's place and delivers the
finished thing. What exists are control centres over coding agents
(cards 5, 6) and methods that run inside one session (card 10); the
pairing is one's own configuration. The field has no settled name and
no independent comparison for this; "control plane" means enterprise
governance, the operator's seat is "mission control" or "command
center" (card 1).

**The nearest ready-made candidates.** In the cloud: the model maker's
own Projects for Claude Code (public beta), a coordinating
conversation over parallel threads with a "Waiting on you" group,
steering and non-code work, paid from the subscription, bound to
GitHub for code (card 6). On one's own machine: Paperclip (roles as an
org chart, approvals, budgets, stop, MIT, weekly releases, 4.3k open
issues) and Multica (board, inbox, steering; a source-available
licence), both driving the vendors' CLIs under the user's own sign-in
(card 5); and the vendor's agent view, one screen over background
sessions, in research preview (cards 2, 3).

**The forge can be driven by an agent today.** A headless Claude Code
run loads CLAUDE.md, skills and hooks unchanged; slash commands work
as the prompt; a conversation of many turns is one process per turn
resumed by session ID, or one long-lived stream. The forge's consents
are plain turns that the driver answers; permission prompts are a
separate channel set by rules or answered by code. What the forge
would need: stated loading, written permission rules, a
machine-readable end of turn, a rule of who may answer what, and a new
guard on the commands only the principal may start, which a driver can
type (card 4).

**A subscription carries a fleet only through the vendor's own
client.** Both vendors allow unattended and concurrent runs of their
unmodified command-line client under the person's own sign-in; neither
allows a third-party product to hold the login. No allowance is
published, the limits "assume ordinary, individual usage", a fleet
spends the quota in proportion to its size, and Anthropic paused in
June 2026 a change that would have moved such use off the plans. A
workspace plan of Google carries no agent allowance (card 3).

**The evidence is against the design as first drawn.** The vendor
advises one agent first, several only where contexts separate, and
names the split by job role as a failure it observed; measurements
show debate between agents no better than independent work that is
aggregated, and sometimes worse; an agent answering for a person is
more agreeable and less individual than the person. What is supported:
roles as isolated perspectives merged by one writer, a separate
verifier of the result, an assigned-side debate laid before the owner
on the few decisions that are his, and a proxy whose answers are
carried as assumptions the owner sees (cards 2, 7, 8).

**From specification to finished thing** the join is a file and a
command, documented for the development factory and for the engraving
program alike; every framework keeps a person before the build, an
unattended run cannot ask, and the measured weak point is verification
of the result, not the specification (card 10).

**Hosting** needs an isolation boundary around the whole agent
process and little hardware while models are remote; local models are
a supplement, unsupported by the harness vendor (card 11).

**Cost** is dominated by the model, not the host: a personal plan of
100 or 200 USD a month against tokens at roughly 10 to 60 USD per ten
million input tokens of work, three to ten times that for multi-agent
forms. The comparison is in the Synthesis.

Unexpected: the vendor itself now ships control-centre surfaces; the
author of the best-known role fleet abandoned it after a model update;
the finished centre is on the subscription and the build-it-yourself
kit on tokens, the opposite of what was expected.

## Plan (confirmed 2026-12-30)

### Purpose

The principal wants to hand a problem over as a brief and look at the
finished result, not at a specification: sheet music printed, a web
site standing. A fleet of agents in roles (a business owner, a project
manager, an architect and others) takes the brief, researches, answers
the questions the forge would put to the principal, decides how far
down the chain to go and which artefacts to make, and passes the
result to a realisation: a development factory for software, a
command-line tool for other outputs. The forge is one tool among
several, and the agents may leave it out for a light task. The
principal wants one control centre: set how many agents and of what
kind, see what happens, steer the orchestration, answer in one place
when an agent needs him; how much stays his is a setting of a project.
He wants a ready-made system before a build of his own, the widest
inspiration on what such a system does and how, and at the end a
comparison of what each solution costs, on subscriptions where the
terms allow and on tokens where they do not, on his own machines and
in the cloud.

The research feeds the threads on a chain handed over whole
(THR.0670), on one head against several (THR.0950) and on work sent
to a model of another family (THR.0740), and a brief that may follow.

Already known in the project: when an agent may decide and when it
waits, and the 37 points where the forge asks for the principal's
word (the two notes of 2026-10-03); reviewers launched without the
conversation (2026-10-02); a framework's behaviour tested through
headless runs (2026-10-03); another model called through its CLI
without accounts (2026-10-23); the plans, data and cost of Claude
Code in a company (2026-10-03); that more than about four parallel
agents lowered the quality of deep-research systems (2026-10-24);
that the further an AI goes into the drafting the weaker the owner's
ownership (2026-09-28); the comparable spec-driven frameworks
(2026-08-25). Of the practitioner named as inspiration the sources
hold one article on another subject.

### Perspectives

- The operator of the control centre: see the runs, set the number
  and kind of agents, steer, answer questions in one place (cards 5,
  6, 9).
- The forge as a tool: how it runs unattended and what in it rests on
  the principal's word (card 4).
- The builder: ready-made against one's own, what can be taken over
  (cards 5, 6, 7, 9).
- The payer: subscription, tokens, hardware, cloud (cards 3, 11, 12).
- The model's provider: what it recommends and what its terms allow
  (cards 2, 3).
- The sceptic: whether more agents and a debate of roles help at all,
  and what is lost when an agent answers for the owner (card 8).
- The result: the way from a brief to finished sheet music or a web
  site (card 10).
- The company: work data and work plans, what may run where (cards 3,
  11).

### Assumptions

The plan takes for granted that the category has primary sources:
vendors' documentation and terms, repositories with their own
documentation, practitioners' write-ups, and measured studies on
multi-agent work. It takes for granted that the field moves by the
week, so no list of systems is fixed in advance: the only items that
must turn up by name are the practitioner's system Hypata, the
Superpowers framework and the family of spec-driven frameworks the
project surveyed before. If card 1 finds an established synthesis or
a vocabulary the cards do not use, the cards are reworded before
their findings are read against each other.

The comparison of cost is the work of the synthesis, not of a card:
card 12 gathers prices, and the cost per solution is computed from it
and from cards 3, 5, 6 and 11. The realisation has one card and no
depth, on the principal's word that joining it is easy once the
principle holds.

Premortem, Claude's own: the research is done and missed the most
interesting thing. It was not a system. It was that the field answers
"an agent in place of the owner" by a mandate written in advance and
not by agents in roles, or that the control centre is already
delivered by the maker of the model. Cards 2, 6 and 8 are worded to
catch either.

### Left out

- Agent platforms for customer support and robotic process
  automation.
- A comparison of the quality of models.
- The choice of a particular program for engraving sheet music.
- A legal analysis beyond the wording of the terms.
- Any build.

### Cards

Every card shares one stop rule beyond its own: nothing new from a
differently worded query, a primary source for every perspective of
the card, about fifteen pages opened.

#### Card 1: the field and its words
- **Question:** does a survey or a comparison exist of systems that run a fleet of AI agents under a person's supervision, with a place where the person sees, steers and answers, and in what words does the field speak of it?
- **Why it matters:** its return may reword every other card and tells whether the category is established at all.
- **What would answer it:** survey and comparison pages, and the terms they use, from publishers who do not sell one of the systems.
- **Where to look:** survey articles and comparisons of 2025 and 2026, curated lists of agent orchestration tools, academic surveys of multi-agent systems with a human in the loop.
- **Disconfirming query:** expected is an emerging category with unsettled names; the query looks for an established category with a settled name and a standard comparison.
- **Stop rule:** the shared rule.

#### Card 2: the vendor's guidance on multi-agent and long-running work
- **Question:** what does Anthropic recommend today for multi-agent and long-running agentic work: when several agents and when one, how they are orchestrated, how state is handed across sessions, where the person stands?
- **Why it matters:** it is the best practice the principal asked for and the measure every candidate system is read against.
- **What would answer it:** the vendor's own engineering articles and documentation on its own products.
- **Where to look:** Anthropic's engineering articles on agents; the documentation of Claude Code, of the Agent SDK and of managed or cloud agents; the documentation of subagents, workflows and agent teams where they exist.
- **Disconfirming query:** expected is guidance in favour of orchestrated subagents; the query looks for where the vendor itself advises against several agents.
- **Stop rule:** the shared rule.

#### Card 3: subscription against tokens
- **Question:** what do the terms and the technical limits allow today for unattended agents that run on a subscription and not on tokens, for Claude (Max, Team, Enterprise) and for Gemini (the personal Pro plan, the Workspace plan): a subscription login in Claude Code run unattended, in the Agent SDK and in third-party tools; several concurrent sessions on one account; a run on a server or in a virtual machine; the usage limits and what happens when they are spent?
- **Why it matters:** it decides which ready-made systems come into question without paying for tokens, and what may run on a personal and what on a work account.
- **What would answer it:** the wording of the providers' terms and documentation, primary sources of a vendor on its own product.
- **Where to look:** Anthropic's commercial and consumer terms and its usage policy; the Claude Code documentation on login, unattended runs and plan limits; the Agent SDK documentation on authentication; Google's terms for Gemini, the Gemini CLI and Antigravity; the vendors' announcements of changed limits.
- **Disconfirming query:** expected is that a fleet on a consumer subscription is limited or forbidden; the query looks for a documented case or a wording where the vendor expressly allows unattended and concurrent runs on a subscription.
- **Stop rule:** for every plan either a cited wording or an express "not found"; otherwise the shared rule. Users' reports of blocked accounts are a lead to a primary source, never evidence.

#### Card 4: the forge unattended, spoken to by agents
- **Question:** how is Claude Code, with a framework of skills, hooks and consent points loaded from a repository, run unattended so that another agent holds a conversation of many turns with it in place of the person: the channel, the resuming of a session, how consents and permission prompts are handed to an agent or set in advance, how hooks behave, and how a question the agent may not answer reaches a person?
- **Why it matters:** it is the condition of the forge being one of the fleet's tools at all, and says what in the forge would have to change.
- **What would answer it:** the vendor's documentation of its own product at the level of the flag, the message format and the permission setting.
- **Where to look:** the Claude Code documentation on headless runs, streamed input and output, session resume, permission modes and hooks; the Agent SDK documentation on sessions and on answering permission requests and questions by code; the project's notes on reviewers without the conversation and on testing behaviour, attached.
- **Disconfirming query:** expected is that it can be done through the SDK; the query looks for documented reasons or reports that a conversation of many turns with a headless session is not reliable.
- **Stop rule:** the shared rule.

#### Card 5: open-source control centres, self-hosted
- **Question:** which open-source systems run on one's own machine give a control centre over a fleet of agents (an overview of runs, the setting of roles and of their number, an inbox of questions for the person, intervention in a run), on which agents and models each runs, by which login, and in what state each is?
- **Why it matters:** it is the list of ready-made candidates for the principal's own machines.
- **What would answer it:** the repositories and their own documentation, with releases and reported issues as the evidence of state.
- **Where to look:** the repositories of orchestrators of coding agents and of general agent fleets; their documentation and release pages; the items card 1 names; the Superpowers framework and the spec-driven family as known neighbours.
- **Disconfirming query:** expected is several living projects; the query looks for abandonment and for projects that carry no more than a demonstration.
- **Stop rule:** the shared rule.

#### Card 6: cloud and commercial services
- **Question:** which cloud and commercial services offer the same as a finished thing (a fleet of agents, an overview, an inbox of questions, steering), the model providers' own cloud agents among them, what each can do and by what it is paid?
- **Why it matters:** it is the list of candidates that need no machine and no upkeep, and the place where the maker of the model may already deliver the centre.
- **What would answer it:** the vendors' documentation and price pages of their own services.
- **Where to look:** the documentation of the model providers' cloud and managed agents; the documentation and prices of commercial agent orchestration services; the items card 1 names.
- **Disconfirming query:** expected is that finished services exist; the query looks for lock-in and for the missing inbox of questions or the missing steering.
- **Stop rule:** the shared rule.

#### Card 7: general multi-agent frameworks
- **Question:** what do the general multi-agent frameworks give to one who builds the control centre himself (roles, a debate or a hand-off between agents, a pause for a person, observation of runs), and what would he have to write on top?
- **Why it matters:** it prices the way "we build it ourselves" if no ready-made system fits.
- **What would answer it:** the frameworks' own documentation of their parts for human intervention and observation.
- **Where to look:** the documentation of the widely used agent frameworks and of the model providers' own agent kits; their pages on human-in-the-loop and on tracing.
- **Disconfirming query:** expected is that a framework shortens the build; the query looks for accounts of teams that left a framework, and why.
- **Stop rule:** the shared rule.

#### Card 8: a debate of roles, and an agent for the owner
- **Question:** what do measurements say of agents in roles that debate against one agent with isolated reviewers, on the quality of documents and decisions, and of an agent that answers in place of the owner of the work?
- **Why it matters:** the principal's design rests on a controlled debate of roles and on agents answering for him; the evidence says whether to build on it.
- **What would answer it:** controlled studies and evaluations with a stated method.
- **Where to look:** peer-reviewed studies and preprints of 2024 to 2026 on multi-agent debate, role-play and simulated stakeholders or users; the model providers' own evaluations; the project's notes on deep-research systems and on elicitation, attached.
- **Disconfirming query:** expected is weak or negative evidence for debate; the query looks for studies where a debate of roles measurably raised quality.
- **Stop rule:** the shared rule.

#### Card 9: personal agent systems described by practitioners
- **Question:** what do the personal agent systems look like that practitioners have described in public: what each does, what it is made of, how its author steers it and sees into it, and what did not work?
- **Why it matters:** it is the widest inspiration on what such a system does and how, asked for by the principal.
- **What would answer it:** the authors' own write-ups of their own systems.
- **Where to look:** Hypata by Patrick Zandl, at `https://www.vibecoding.cz/articles/ostatni/jak-hypata-zpracovava-velke-mnozstvi-dokumentu/` and `https://x.com/tangero/status/2124066395767894170`; other described personal systems in the author's own language and in English; conference talks and their write-ups.
- **Disconfirming query:** expected is enthusiasm; the query looks for authors who threw their system away, and why.
- **Stop rule:** the shared rule.

#### Card 10: from a brief to the finished thing
- **Question:** how is the chain from a specification to a finished thing joined: the hand-off to a development factory (Superpowers and its relatives) or to a command-line tool, and who decides which way a task goes and what is skipped, for a light task against a heavy one?
- **Why it matters:** the principal wants to look at the result and not at the specification, and wants the agents to leave the forge out where it is not needed.
- **What would answer it:** the documentation of those frameworks and described routers of tasks by difficulty.
- **Where to look:** the documentation of Superpowers and of the spec-driven frameworks on their input and their autonomous modes; write-ups of pipelines from a specification to a deployed result; the vendors' guidance on routing.
- **Disconfirming query:** expected is that the hand-off is a file and a command; the query looks for where a fully automatic pass from a specification to a finished thing fails without a person.
- **Stop rule:** the shared rule.

#### Card 11: running it on one's own machines
- **Question:** what does a run on one's own machines need: the isolation of agents that hold full permissions, what the machine must carry (a NAS, a workstation, a bought server), local models on a GPU machine as a replacement or a supplement, and security?
- **Why it matters:** it decides which of the principal's machines can host the fleet and whether a server is to be bought.
- **What would answer it:** the vendors' documentation of sandboxing and the documentation of local model runtimes, with security guidance.
- **Where to look:** the documentation of sandboxes and containers for coding agents; the documentation of local runtimes and of agent harnesses on local models; security guidance on unattended agents.
- **Disconfirming query:** expected is that local models supplement; the query looks for evidence that local models do not suffice for agentic work of this kind.
- **Stop rule:** the shared rule.

#### Card 12: the prices
- **Question:** what do the subscriptions, the tokens, the hosted services of card 6 and the hardware of card 11 cost today?
- **Why it matters:** it is the price list the comparison of cost per solution is computed from.
- **What would answer it:** the vendors' own price pages, dated.
- **Where to look:** the price pages of the model providers' plans and APIs; the price pages of hosted agent services; the list prices of the hardware classes of card 11.
- **Disconfirming query:** expected is the list prices; the query looks for hidden costs: charges for runtime, storage and seats.
- **Stop rule:** the shared rule; an undated price is not taken.

### Agents

Twelve isolated agents, one per card, on the session model; no second
engine. A second round only for gaps the notes name, on the
principal's word.

### The second engine's review of the draft

None: the research runs on one engine, on the principal's word.

## Deviations from the plan

- The attached notes were named in the packets by their path in the
  project, not copied into the packet folders: a copy would have been
  made by rewriting each note, and a shell may not copy.
- Cards 5 and 6 went to their agents without the phrase "the items
  card 1 names", since the agents ran in parallel and card 1's return
  could reword nothing in time. Card 12 named the classes of services
  and machines directly instead of citing cards 6 and 11, for the same
  reason.
- Cards 4, 9, 10 and 11 carried one paragraph of context beyond the
  card: what the forge is, what to read of the named system, the two
  examples of a finished thing, the classes of machine.
- The agent's prompt was a pointer to `packet.md`, read from disk by
  the agent; the packet's text was not pasted into the prompt.
- Card 9's "Where to look" was reworded after the run, in the plan and
  in the note: it named a language, which is a fact of the instance.
- The notes of cards 9 and 12 failed the scan for instance facts and
  went back to their agents once. The agents returned the replaced
  passages only, old and new, and those were applied to the held
  notes; the whole note was not returned a second time.
- Every note carries the line that names its shape, added at filing.
- No citation failed for content. The dead and unverifiable addresses
  the citation check reports are sources the notes themselves list as
  not opened, a configuration value, and one page listed as opened and
  not used.
- The independence of engines was not measured: there is one engine.
- Card 9 did not reach the named post on X (the server refused the
  fetch), so the control centre of the named system is not described.

## Synthesis (2026-12-30)

### Completeness, card by card

1. **The field and its words.** Answered. Ended on the opening budget;
   new names were still turning up. Disconfirming: an established
   category with a standard comparison exists, for enterprise
   governance only.
2. **The vendor's guidance.** Answered. Stop rule met. Disconfirming:
   the vendor itself advises against several agents outside three
   situations and against a split by role.
3. **Subscription against tokens.** Answered for every plan by a cited
   wording or an express "not found"; the size of any allowance and a
   cap on concurrent sessions are not published. Disconfirming:
   express permission for unattended runs through the vendor's client
   was found.
4. **The forge unattended.** Answered from documentation; nothing was
   run. Stop rule met. Disconfirming: bug reports at the edges, no
   source that a many-turn headless conversation is unreliable as
   such, no measurement.
5. **Open-source control centres.** Answered for nine systems; seven
   named systems were seen and not opened. Ended on the budget.
   Disconfirming: one sunset, signs of weak state, no abandonment.
6. **Cloud and commercial services.** Answered in part: the large
   clouds' agent platforms and further orchestration services were not
   opened. Disconfirming: lock-in to the maker's models and to one
   code host, an inbox documented for two services only.
7. **General frameworks.** Answered for what they give; what the
   remaining build costs is priced by no source. Disconfirming: no
   account of a team leaving a framework could be opened; two vendor
   positions and one study against the multi-agent shape were.
8. **Debate of roles, an agent for the owner.** Answered by transfer:
   no study compares a debate of roles with one agent and isolated
   reviewers on a document. Disconfirming: three narrow positives.
9. **Practitioners' systems.** Answered for seven authors; the named
   system's control centre was not reached. Disconfirming: one author
   who gave up his fleet, none who gave up such systems altogether.
10. **From a brief to the finished thing.** Answered. Ended over the
    budget. Disconfirming: a person before the build in every
    framework, and measured failure in self-verification.
11. **One's own machines.** Answered for isolation and local models;
    no source sizes a host for a fleet, and the NAS class rests on one
    page. Disconfirming: evidence on both sides, the expectation
    stands.
12. **The prices.** Answered for the model providers; not obtained:
    the price of Google's hosted agent runtime, a NAS, the live price
    of the desktop GPU machine. No price page carries a date; each
    price is dated by the day it was read, which the card's stop rule
    did not foresee. Disconfirming: hidden costs in every perspective.

### Answers side by side

One engine answered every card; there is nothing to lay beside it, and
agreement between cards below is consistency of one reader, not
validation.

Where the cards meet:

- **Role fleets.** Card 2 (the vendor's when-not guidance), card 7 (a
  vendor position and a failure study), card 8 (measurements of
  debate) and card 9 (the abandoned fleet) point the same way from
  four kinds of source: roles as a relay or a debate are the part with
  the least support. Against them stand the vendor's own three-role
  harness that beat a solo run at over twenty times the cost (cards 2,
  10) and one requirements study (card 8).
- **Subscription.** Card 3 (terms), card 4 (the token and its limits),
  card 5 (the centres that drive the vendors' CLIs under the user's
  sign-in) and card 9 (an author for whom a subscription stopped
  working with a third-party gateway) fit one reading: the vendor's
  unmodified client under one's own sign-in is the only subscription
  road. That reading joins a support article to the legal page and is
  card 3's inference.
- **The person's place.** Card 2 (no agent's message counts as the
  person's intent), card 4 (a driver is, to the harness, the user) and
  card 8 (a proxy is a guess) do not contradict each other but pull
  apart: the harness can be driven, the vendor's own mechanisms refuse
  an agent's approval, the evidence says the proxy's answers lean to
  the model's own.
- **No question inside an unattended run.** Cards 2, 4 and 10 agree: a
  scripted workflow takes no mid-run input, and a run with prompts
  switched off loses the question tool.

Where they differ:

- Card 5 lists Gemini CLI as supported by four centres and reports two
  saying it is gone for consumer logins; card 3 has the vendor's page
  saying it was replaced by the Antigravity CLI in June 2026. The
  centres' lists are behind.
- Card 6 says Managed Agents shows no finished centre; card 2 says its
  event stream is where every request for the person arrives. Both
  hold: the stream exists, the screen is the builder's.
- Card 12 has plan names (a 200 USD tier called Ultra) that the plan's
  cards did not use; cards 3 and 6 confirm the name.

**Cost per solution.** Figures from card 12 with cards 3, 5, 6 and 11,
as read on 2026-12-30, before tax; only the token table was read in
full, the rest through summaries. The plans publish no allowance, so
no row says how much work a plan carries.

| Solution | Fixed a month | Per work | One-off | What it leaves open |
|---|---|---|---|---|
| The model maker's cloud centre on a personal plan (Projects) | 100 or 200 USD (20 on the smallest plan) | nothing until the plan's limit; past it usage credits at token rates | none | how many threads a plan carries; public beta; GitHub for code |
| An open-source centre on a machine one has, driving the vendor's client under one's own sign-in (Paperclip, Multica, agent view) | the same plan | the same | none; a bought tower from 3,499 USD, or a cloud server from 5.49 to 36.99 EUR a month | the vendor's judgement of "ordinary, individual usage"; upkeep |
| One's own driver of the forge on the same footing | the same plan | the same | the build | the same, and the build's time |
| The same on a work team plan | 20 to 125 USD a seat, two seats at least | credits an owner may switch on | none | no wording found on unattended use of a seat |
| Tokens: the API or Managed Agents | none | see below; plus 0.08 USD a session-hour on Managed Agents, 10 USD per 1,000 web searches | the centre's screen, if Managed Agents | nothing in the terms; cost grows with the fleet |
| The monthly API credits inside a plan | in the plan: 100 or 200 USD, a team pool to 500 | stops when spent | none | a small token budget, not a fleet's |
| A commercial orchestration service (LangSmith Fleet) | 39 USD a seat | usage units at 1 USD each, the model included | none | aimed at business automation |
| Another maker's coding cloud (Codex cloud, Jules, Devin) | 20 to 200 USD; Jules inside a personal Google plan, 549.99 CZK | within the plan; Jules 100 tasks a day and 15 at once | none | fits the realisation step, no inbox documented |
| The personal Google plan through the Antigravity client, unattended | 549.99 CZK | waits at the quota, or paid credits | none | quota unpublished; a workspace plan gives nothing |
| A desktop GPU machine with local models, as a supplement | electricity, not priced | none | 4,699 USD list price of February 2026, not confirmed today | unsupported by the harness vendor; models about a year behind |

Tokens, to make the fifth row concrete. The vendor's own reference
points: a solo application build at 9 USD, the same with a three-agent
harness at 125 to 200 USD (March 2026, older models); multi-agent
forms at three to ten times the tokens of one agent. An illustration
of Claude's own, with assumed volumes and no measurement behind it: a
piece of work that reads ten million input tokens, eight of them from
cache, and writes one million costs about 15 USD on Sonnet 5.6, 30 USD
on Opus 5.6 and 58 USD on Fable 5.2. At that rate a plan of 200 USD
equals about seven such pieces of work a month on Opus 5.6; whether a
plan carries more or less than that is exactly what no vendor
publishes.

### Unexpected, gathered

Finds that reconfigure a question:

- The vendor ships control-centre surfaces of its own: agent view and
  Projects (cards 2, 6). The plan assumed a centre had to be found
  elsewhere or built.
- The finished centre is on the subscription and the kit on tokens;
  the line runs through the product, not the terms (card 6).
- A driver that types a command is the user: the forge's commands that
  only the principal may start are not protected against it (card 4).
- Debate's positive evidence is for the judge who reads it, not for
  the debaters (card 8).
- The factory can write its own specification from one line; what
  cannot be skipped is an independent check of the result (card 10).
- Weight has two axes, size and stakes; a router by size alone sends a
  small change with high stakes down the fast lane (card 10).
- The author with the most public experience of a role fleet gave up
  reusable harnesses (card 9).
- "Control plane" names the governance layer, not the operator's seat
  (card 1).
- The permission to run headless on a plan was reversed once and
  restored "for now"; a bare default announced for headless runs would
  drop the subscription login (cards 3, 4).
- The harness vendor does not support non-Claude models behind its
  agent, so local models mean another harness (card 11).

Finds that add to a point already made:

- A subscription plan above the one the plan named, with monthly API
  credits inside three plans (cards 3, 12).
- Gemini CLI replaced for consumer accounts (cards 3, 5).
- One candidate has a headless door of its own (card 5); the managed
  service can be self-hosted (card 2).
- The dashboard is the cheap part, the discipline the dear one (card
  9); observation in the frameworks is tied to hosted dashboards (card
  7).
- Two fetched pages carried text addressed to automated readers; both
  agents ignored it (cards 5, 6).

### Not found, gathered

- A product that does the whole of what is wanted, and any independent
  test or comparison of the candidates (cards 1, 5, 6, 9).
- The control centre of the system the principal named: its post could
  not be opened (card 9).
- The size of any plan's allowance, a cap on concurrent sessions, a
  definition of "ordinary, individual usage", any wording on unattended
  use of a team seat (cards 3, 6, 12).
- A measurement of a debate of roles against one agent with isolated
  reviewers on a document, and of a proxy's answers against the
  owner's in specification work (card 8).
- Vendor guidance on agents in business roles or answering for a
  person (card 2).
- A signal that a headless turn ended because a plain-text question is
  open; the reliability of many-turn headless sessions as a number
  (card 4).
- Whether the factory's design gate accepts a specification approved
  upstream; a router by difficulty; an agent driving the engraving
  program end to end (card 10).
- The cost of the build on a framework (card 7).
- Memory and processor per agent for a fleet; whether a NAS kernel
  carries the sandboxes (card 11).
- The price of Google's hosted agent runtime, of a NAS, and today's
  price of the desktop GPU machine; a date on any price page (card
  12).

### Claude's view

Claude's own, a hypothesis resting on the notes above and on nothing
run:

1. What is wanted splits into three things of unequal difficulty. The
   seat (see, steer, answer in one place) exists ready-made. The
   forge driven without a person is a small build with documented
   parts. The fleet of roles that debates and answers for the owner is
   the part the evidence speaks against, and it is not needed for the
   first two.
2. The cheapest honest trial is one real brief on the vendor's own
   centre and one on an open-source centre, each with the forge loaded
   from its repository, roles as isolated perspectives and a separate
   check of the result. It would show the three things no page says:
   whether agents ask or guess, how far a plan carries, and whether
   the forge's turns can be told apart by a driver.
3. How much stays with the owner should be a rule of the project by
   kind of question, as the consent note's four classes already sort
   them, with every answer an agent gives in his place carried as an
   assumption he sees. This touches the forge's core and is the
   principal's to decide.
4. For the chain: the findings bear on the thread on a chain handed
   over whole (THR.0670), on one head against several (THR.0950) and
   on work sent to another model family (THR.0740), and would feed a
   brief on the forge driven by an agent. Nothing is proposed into an
   artefact here; a brief is born on the principal's word.

## Notes

Each made from its packet folder under
`tmp/research/2026-12-30-agentic-run-and-control-centre/`.

- `card-01.claude.md`, from `card-01/`: the field and its words.
- `card-02.claude.md`, from `card-02/`: the vendor's guidance.
- `card-03.claude.md`, from `card-03/`: subscription against tokens.
- `card-04.claude.md`, from `card-04/`: the forge unattended.
- `card-05.claude.md`, from `card-05/`: open-source control centres.
- `card-06.claude.md`, from `card-06/`: cloud and commercial services.
- `card-07.claude.md`, from `card-07/`: general frameworks.
- `card-08.claude.md`, from `card-08/`: debate of roles, an agent for
  the owner.
- `card-09.claude.md`, from `card-09/`: practitioners' systems.
- `card-10.claude.md`, from `card-10/`: from a brief to the finished
  thing.
- `card-11.claude.md`, from `card-11/`: one's own machines.
- `card-12.claude.md`, from `card-12/`: the prices.
