---
date: 2026-12-30
project: forge
topic: open-source parts for a control centre of one's own (Hermes Agent, OpenClaw, Agent Inbox, Langfuse)
status: immutable
engine: claude
model: claude-fable-5-2
usage: —
run: tmp/research/2026-12-30-open-source-parts-for-a-control-centre/card-01
derived_from: the principal's word of 2026-12-30, one card confirmed before the search; the known notes research/2026-12-30-agentic-run-and-control-centre/card-03.claude.md, card-05.claude.md, card-07.claude.md and card-09.claude.md; web sources below
---

# The two personal agent runtimes do give an environment in which one sets the fleet oneself, but a Claude subscription does not carry them as a plan allowance; Agent Inbox is archived and Langfuse only observes

<!-- Shape: templates/research.md -->

## In short

Hermes Agent and OpenClaw are both alive (stable releases of 27 and
29 December 2026) and both let the person define the agents himself
rather than take fixed roles. Of the two, Hermes Agent comes closer
to the card's list: user-made profiles as agents, a task board with
dependencies and a "blocked, needs input" state that reaches the
person on a dashboard and in chat, a scheduler and phone channels.
OpenClaw gives per-agent workspaces, routing, agent-to-agent calls, a
Control UI and the channels; no queue of questions for the person was
found on its pages.

The expectation on login half fails. Both runtimes can sign in with a
ChatGPT subscription, but for Claude both projects' own documentation
says the plan allowance is not what gets spent: Hermes says all its
usage bills as "extra usage" and needs a Max plan with purchased
credits; OpenClaw warns of extra-usage billing and recommends an API
key.

The expectation on the two tools also half fails. Agent Inbox was
archived by its owner on 20 September 2026 and is read-only; the
LangGraph UI page read no longer mentions it. Langfuse self-hosts and
traces LangGraph, but nothing read lets it answer or resume a run: it
covers the view, not the operator's screen.

Sureness: all sixteen pages were read through a summarising fetch, so
every finding is a project's own claim at one remove. The unexpected
thing: Hermes Agent's board already is a small control centre of the
kind the comparison sets against Paperclip and Multica.

## Question

#### Card: open-source parts for a control centre of one's own
- **Question:** what do the open-source personal agent runtimes
  (Hermes Agent, OpenClaw) give today as an environment in which one
  sets a fleet of roles oneself (role definitions, links between
  agents, a queue of questions for the person, intervention in a run,
  a scheduler, a phone channel), by which login each runs (a vendor's
  subscription through its own CLI, or API keys only), and do the
  open-source Agent Inbox and Langfuse cover the operator's screen
  and the view into runs for a build on LangGraph, self-hosted?
- **Why it matters:** it completes the comparison of a ready-made
  centre (Paperclip, Multica) against a build from open-source parts,
  three of which the comparison so far names from memory alone.
- **What would answer it:** the projects' own repositories and
  documentation, with releases and open issues as the evidence of
  state.
- **Where to look:** the repositories and documentation of Hermes
  Agent and OpenClaw; the repository of Agent Inbox and LangGraph's
  documentation of it; the self-hosting documentation of Langfuse;
  the model vendors' pages only where a project's claim about a
  subscription login must be checked.
- **Disconfirming query:** expected is that the runtimes fit the role
  of an environment and the two tools cover the screen; the query
  looks for reports that a subscription login does not work with
  these runtimes, and that Agent Inbox is unmaintained or tied to the
  hosted platform.
- **Stop rule:** nothing new from a differently worded query, a
  primary source for each of the four projects, about fifteen pages
  opened.

The baseline to beat is what the project's four attached notes hold.
The note on control centres (card 5) names OpenClaw and Hermes only
as adapters of Paperclip. The note on frameworks (card 7) says that
on LangGraph the queue, the screen and the view are the builder's,
and lists Agent Inbox as not opened. The note on practitioners
(card 9) has one author saying consumer subscriptions no longer work
with OpenClaw. The note on terms (card 3) has the test "does the
system run the vendor's client or hold the login itself". This note
must say, from the four projects' own pages, what each part gives and
in what state it is.

## Key findings

Every finding rests on a summarised fetch of the page named (a small
model's reading of the page, not the page), so each is a vendor claim
read at one remove; quotes are as the fetch returned them. Counts and
dates are as shown on 2026-12-30.

**F1. Hermes Agent lets the person define the agents himself, as
profiles, and gives a durable board to link them.** [vendor claim;
project documentation and README, summarised fetch] The documentation
index lists "Agents: Running Multiple Agents" ("Run multiple
independent Hermes agents on the same machine"), running many
gateways, each agent "with its own bot tokens, sessions, and memory",
and a page that turns agents "into a roster of named teammates" [3].
The board is "a durable task board, shared across all your Hermes
agents", stored in SQLite, each worker its own operating-system
process; a task has one assignee, which is an agent name; agents are
profiles the person creates (`hermes profile create`), each with a
description the decomposer routes by (section Auto vs Manual
orchestration, as relayed) [4]. Links: a parent-to-child link
promotes a child to `ready` when its parents are `done`; agents
coordinate through comments on tasks; orchestrators create and link
child tasks, workers change only their own card [4]. Inside one
agent, `delegate_task` spawns "isolated subagents for parallel
workstreams" [1][3]. Number: `kanban.max_in_progress` defaults to a
value derived from system memory, clamped 2 to 8, with an optional
cap per profile [4]. The role model is thus the person's own; no
fixed set of roles was found.

**F2. Hermes Agent has a path by which a blocked agent reaches the
person, but it is a board state, not a question tool.** [vendor
claim; project documentation, summarised fetch of the first 100,000
of 138,459 characters] Task states are `triage | todo | ready |
running | blocked | review | done | archived`; a worker calls
`kanban_block` with a reason, of kinds `dependency`, `needs_input`,
`capability` and `transient`; repeated blocks go to `triage` for a
person [4]. The person answers by a comment and unblocks from the
command line, from the dashboard or by `/kanban unblock` in chat; a
task created from a chat subscribes that chat to its completed and
blocked events [4]. Where the person sees it: a Kanban tab with
status columns, drag-and-drop and live updates, and a board switcher
in the desktop app [4]. A separate page for a tool that asks the
person an open question was not found in the documentation index
[3].

**F3. Hermes Agent covers intervention, scheduler and phone
channel.** [vendor claim; README and documentation, summarised
fetch] Intervention: "interrupt-and-redirect"; "`/stop` or send a new
message" in messaging and `Ctrl+C` in the terminal [1]; on the board,
comment at any time, automatic reclaim of stale claims, and a
run-terminate endpoint that stops the worker and frees the task [4].
Scheduler: "Built-in cron scheduler with delivery to any platform"
[1], with a page on cron jobs that skip the model entirely [3].
Phone: "Telegram, Discord, Slack, WhatsApp, Signal, and CLI — all
from a single gateway process" [1]. It can also be driven from
outside by three protocols, "ACP, the TUI gateway JSON-RPC, and the
OpenAI-compatible HTTP API" [3]. MIT [1].

**F4. Hermes Agent is released daily and carries a very large
backlog; its browser panel is in transition.** [vendor claim;
release page and documentation index, summarised fetch] v1.1.2,
dated 27 December 2026 and marked Latest, rolls up "343 merged PRs
since v1.1.1"; canary builds are dated 28, 29 and 30 December; open
issues and open pull requests are each shown as "5k+" [2]. The
canary of 30 December lists "many subagent fixes" covering stop
reasons and missed steers [2]. The two pages disagree on the
dashboard: the index calls the Web Dashboard a "Deprecated
browser-based administration panel — replaced by the gateway Webapp
(hermes webapp) and Hermes Desktop" [3], while the board's page
still names `hermes dashboard` as the place of the Kanban tab [4].
The board's page carries no maturity label and no version [4]. The
star count was not shown on the pages opened.

**F5. OpenClaw lets the person define agents as entries, each with
its own workspace, model, credentials, sandbox and tools, and routes
channels to them.** [vendor claim; project documentation, summarised
fetch] Agents stand under `agents.entries`; each gets "its own
workspace with `SOUL.md`, `AGENTS.md`, and optional `USER.md`", may
set its own model, has its own directory for credentials ("Never
share an `agentDir` between agents"), and may set its own `sandbox`
and `tools.allow` and `tools.deny` [8]. Routing: "A **binding** sends
the messages of a channel account or conversation to one agent"; the
most specific binding wins [8]. Links between agents: agent-to-agent
calls are "On by default. Omitted/empty `allow` permits every agent
pair", restricted by an allow list; `subagents.allowAgents` limits
which agents a coordinator may start [8]. Stated limits: the
workspace is not a hard sandbox, session history returns another
session's text as saved, and "for strict separation" one runs
separate gateways [8].

**F6. OpenClaw covers the phone channel, a Control UI and steering;
a queue of questions for the person was not found, and its scheduler
is evidenced only by release notes.** [vendor claim; repository page
and release page, summarised fetch of the first 100,000 characters
of each] Channels: WhatsApp, Telegram, Signal, Slack, Discord and
others; `openclaw dashboard` opens the Control UI [6]. Steering: the
beta of 25 December 2026 "lets you steer a running turn or queue
messages in the terminal", and a later beta lets voice notes steer a
task in progress [7]. Scheduler: the release notes speak of
automations, of a warning "when automation scheduling is off" and of
owners deleting automations [7]; the documentation page of the
scheduler was not opened. Approvals found are of held messages, of
plugin installs and of unknown senders [6][7]; nothing read shows an
agent's open question collected in one list. The attached
practitioners' note records an author for whom a schedule written
into a Markdown file never fired (card 9, F5).

**F7. OpenClaw is released almost daily, with the largest backlog of
the four.** [vendor claim; repository and release pages, summarised
fetch] Stable 2026.12.23 (29 December 2026, 209 commits, 183 pull
requests, 69 contributors) and 2026.12.22 (28 December); three betas
between 25 and 28 December [7]. 397.1k stars, "5k+" open issues and
3.8k pull requests; MIT; Node 24.16.0 or later; the page warns to
"treat inbound messages as untrusted input" and that tools run on
the host for the main session unless sandboxing is configured [6].

**F8. For Claude, neither runtime runs on the subscription's own
allowance by its own account; both point to extra-usage credits or
an API key.** [vendor claim, two projects on another vendor's
billing; contested against the model vendor's own page as the
attached note holds it] Hermes: its Claude login "only works if
you're on a Claude Max plan and have purchased extra usage credits";
"Claude Pro subscribers cannot use this path"; "All Hermes usage
bills as 'extra usage'" [5]. OpenClaw offers two routes: reuse of a
Claude CLI login on the same host ("Claude owns the login. OpenClaw
never reads, stores, refreshes, or forwards its tokens") and a token
from `claude setup-token` held by OpenClaw [9][10]. Its billing
section says the vendor counts `claude -p` and Agent SDK usage
toward plan limits, that a request treated as third-party use "may
charge you for extra usage instead" (marked "checked December 23,
2026"), and quotes the error "Third-party apps now draw from your
extra usage, not your plan limits" [10]. Its advice: "For Anthropic
in production, an API key is the safer choice" [9]; "For shared
production automation, use an Anthropic API key" [10]. Conflict to
name: the attached note on terms (card 3, F2) quotes the model
vendor's support article as saying, with a notice of 15 June 2026,
that "third-party app usage still draw from your subscription
limits". The two runtimes' pages, younger by their own dating, say
otherwise for their own case. The model vendor's page was not
re-opened in this run; which statement holds today is open.

**F9. A ChatGPT subscription login works in both runtimes, held by
the runtime itself; the other subscription logins are narrow.**
[vendor claim; project documentation, summarised fetch] Hermes: the
Codex provider "authenticates via device code by default" and "No
Codex CLI installation is required"; which plan tiers are eligible
is "not currently documented" [5]; an optional runtime hands turns
to "the Codex CLI app-server" instead of Hermes's own loop [3].
OpenClaw: `openclaw models auth login --provider openai`, one
sign-in per workspace, credentials stored per agent, and the warning
that using OpenClaw beside Claude Code or the Codex CLI can sign one
of them out because some providers cancel the old refresh token [9].
Hermes on Google: sign-in "requires an active Google AI Ultra
subscription", "non-Ultra plans such as Google AI Pro are not
eligible", and "sign-in grants expire every 7 days" [5]. Hermes on
GitHub Copilot: moved to a plugin "built by Nous Research, but not
supported" [5]. OpenClaw's page names no Google subscription login
[9]. Both runtimes are otherwise built for API keys and for
aggregators; Hermes's first-run path is its publisher's own paid
portal ("One OAuth login covers 300+ frontier agentic models") [5].

**F10. Agent Inbox is archived and read-only since 20 September
2026, and no successor is named on its page.** [single source, the
repository's own page; summarised fetch] The repository "was
archived by the owner on Sep 20, 2026. It is now read-only"; 1.1k
stars, 13 open issues, 12 open pull requests, 397 commits, MIT [11].
While it lived it was "An inbox UX for interacting with
human-in-the-loop agents", worked with "A LangGraph deployment set
up and running (locally, or in production through LangGraph
Platform)", and expected interrupts in a fixed schema
(`HumanInterrupt` with `action_request`, `config` and `description`;
answers of type accept, ignore, response or edit) [11]. So it was
not tied to the hosted platform for the runs themselves; but the
page asks for a key and is unclear which, naming a "LangGraph API
key" in one place and `LANGSMITH_API_KEY` in another [11]. The
LangGraph page on user interfaces read in this run ("Build a chat
UI") mentions neither Agent Inbox nor Agent Chat UI; it documents
four chat component libraries over a `useStream` hook, one
conversation at a time, and no list of runs waiting for a person
[12].

**F11. Langfuse can be self-hosted and traces a LangGraph run, as a
service of six parts; nothing read lets it act on a run.** [vendor
claim; project documentation and repository, summarised fetch]
Licence: "This repository is MIT licensed, except for the `ee`
folders"; "Some add-on features require a license key" [13][15].
Parts: PostgreSQL, ClickHouse, Redis or Valkey, and blob storage,
beside a web and a worker container [13]. Docker Compose is for
"Local use and small single-VM deployments", a "Single VM without
high availability or horizontal scaling; you schedule backups";
production paths are Kubernetes and the clouds; the page is labelled
version 4 [13]. Telemetry is on by default for a self-hosted
instance and is switched off with `TELEMETRY_ENABLED=false` [15].
LangGraph: "Instrumenting LangGraph follows the same pattern. Simply
pass the `langfuse_handler` to the agent invocation"; runs are
grouped by session and user attributes; "Python SDK v5 requires
`langchain-core>=1`" [14]. The integration page does not mention
interrupts, a person's answer or resuming a run, and the repository
page describes human input only as feedback and manual labelling
[14][15]. 39.2k stars, 448 open issues [15].

**F12. Against the card's list, part by part.** [the agent's own
synthesis of F1 to F11; no source states this table]

| Part | Hermes Agent | OpenClaw | LangGraph with the two tools |
|---|---|---|---|
| Role definitions, set by the person | profiles [3][4] | agent entries with workspace files [8] | the builder's code (card 7) |
| Links between agents | board dependencies, comments, delegation [4] | agent-to-agent calls, sub-agents [8] | the graph |
| Queue of questions for the person | blocked tasks on the board and in chat [4] | not found | Agent Inbox, archived [11] |
| Intervention in a run | stop, redirect, terminate, comment [1][4] | steer, queue, stop of runs [7] | the builder's |
| Scheduler | built in [1] | automations, by release notes only [7] | the builder's |
| Phone channel | messaging gateway [1] | channels [6] | the builder's |
| View into runs | board, dashboard or webapp [3][4] | Control UI [6] | Langfuse, observation only [13][14] |

## Unexpected

**Hermes Agent's board is itself a small control centre.** The card
treats the runtimes as parts and sets them against ready-made
centres. The board's page describes profiles as a roster, an
orchestrator that decomposes and assigns, a dispatcher with
concurrency caps, a blocked state that reaches the person, and a
board on screen [4]. That places Hermes Agent closer to the
ready-made centres of the comparison than to a part, with the
difference that its workers are its own agent, not the vendors'
command-line agents. Whether a profile can be made to run a vendor's
client as its worker ("worker lanes" are listed as "a class of
process that the kanban dispatcher can route tasks to" [3]) was not
read.

**The card's login question has a third answer.** The card asks
"subscription through the vendor's own CLI, or API keys only". The
pages show a third case: the runtime holds a subscription login
itself (ChatGPT in both, Claude's setup token in OpenClaw, a
"borrowed login" in Hermes's words) [5][9]. By the test of the
attached note on terms, that is the case the model vendors forbid
for third-party products or bill apart. Only OpenClaw's reuse of a
Claude CLI login is described as leaving the login with the vendor's
client [10].

**A secondary account dates the change.** A press article of 13 May
2026 reports that the vendor barred subscriptions from powering
third-party harnesses on 4 April 2026 and then announced a fixed
monthly credit for programmatic use in its place [16]. The attached
note on terms has that change paused on 15 June 2026. The sequence
is a lead to check on the vendor's own pages, not a finding.

**Two fetched pages carried text addressed to automated readers.**
The LangGraph page's front matter held instructions on using a site
search endpoint [12]; it was ignored.

## Not found

- A tool or page by which a Hermes or an OpenClaw agent puts an open
  question to the person and waits for the answer, outside the
  board's blocked state. Looked for in [1], [3], [4], [6], [8].
- OpenClaw's scheduler documentation and its approval of commands:
  not on the pages opened; the repository page's captured part did
  not mention them [6].
- A successor to Agent Inbox named by its publisher: not on [11] or
  [12]. The documentation pages on a chat interface with interrupts
  and on human-in-the-loop through the server interface appeared in
  result lists and were not opened.
- The date of Agent Inbox's last commit and the reason for
  archiving: not shown on [11].
- Whether a self-hosted LangGraph server without the publisher's
  platform key could serve Agent Inbox: [11] is unclear on the key.
- The list of Langfuse features that need a licence key beyond the
  three marked on [13]; Langfuse's minimum resources; its latest
  release tag and date.
- Whether Langfuse shows what happens inside a command-line agent
  started as a subprocess of a graph node: no page read addresses
  it.
- Any independent test, audit or comparison of the four projects:
  every description is the project's own.
- A statement of the model vendors on these two runtimes by name,
  read at the vendor: the vendors' pages were not opened in this
  run; what is known is the attached note's.
- Star count of Hermes Agent; any stated tested number of agents for
  either runtime beyond the board's default cap [4].

## Options

1. **Take Hermes Agent as the environment.** For: the person's own
   profiles, a board with dependencies and a blocked state, a
   scheduler, phone channels, three protocols to drive it from
   outside, MIT, daily releases. Against: its workers are its own
   agent on its own logins, so a Claude subscription pays as extra
   usage and Google needs the top personal plan; more than 5,000
   open issues and as many pull requests; the browser panel is
   between two generations.
2. **Take OpenClaw as the environment.** For: per-agent workspaces,
   sandbox and tools, routing by channel, agent-to-agent calls, the
   one route found that leaves a Claude login with the vendor's
   client, the largest user base. Against: no queue of questions
   found, the scheduler unverified here, the same billing warning
   for Claude, stated weak separation between agents on one gateway.
3. **Build on LangGraph with the vendors' command-line agents as
   workers, Langfuse for the view.** For: the login stays with the
   vendors' own clients, which is the form the attached note on
   terms finds allowed; Langfuse self-hosts. Against: the operator's
   screen must now be written or forked from archived code; Langfuse
   is six parts to run and only observes; the list of what the
   builder writes (card 7, F10) stands whole.
4. **Take a ready-made centre** (the attached note on control
   centres), which already drives the vendors' clients and has an
   inbox, and use neither runtime.

## Relevance to this project

Recommendation, the agent's own inference: do not count Agent Inbox
as a part of the build on LangGraph, and do not count Langfuse as
its operator's screen. That removes the one ready piece the
comparison assumed for the screen, so the build of one's own is an
application to write, as the attached note on frameworks already
said. It rests on F10 and F11 and is chosen against the card's
expectation that the two tools cover the screen.

Second, also inference: if an environment is wanted in which the
roles are set by the person and not given, Hermes Agent is the one
of the two runtimes worth a trial on a small real brief, because its
board answers the queue-of-questions part that OpenClaw's pages do
not (F2 against F6). The trial has to settle the login first: by F8
and F9 it runs on a ChatGPT subscription, on API keys or on its
publisher's portal, and not on a Claude plan's allowance. Where the
fleet must run on Claude and Google subscriptions through the
vendors' own clients, neither runtime fits as the worker, and the
ready-made centres of the attached note, which start those clients,
fit better.

What this rests on: the four projects' own pages, read through a
summarising fetch on one day, with two of the four moving daily.
What it does not rest on: any trial, any independent source, or the
model vendors' own current wording on third-party use.

Consult when: a build on LangGraph is priced and someone names Agent
Inbox or Langfuse as its screen; Hermes Agent or OpenClaw is
proposed as the place where the agents live; the login of a fleet is
decided and a runtime that is not the vendor's own client is in
play; the statement "third-party use draws on the plan" is about to
be relied on.

## Sources

1. Hermes Agent README, Nous Research (NousResearch/hermes-agent),
   undated, read 2026-12-30.
   https://raw.githubusercontent.com/NousResearch/hermes-agent/main/README.md
   Primary; summarised fetch of the whole file; original.
2. Releases of NousResearch/hermes-agent, Nous Research, dated by
   the release headers (latest stable 27 Dec 2026, canary 30 Dec
   2026). https://github.com/NousResearch/hermes-agent/releases
   Primary; summarised fetch, the first 100,000 of 160,041
   characters (v1.1.2 and four canary builds); original.
3. Hermes Agent documentation index for automated readers, Nous
   Research, undated, read 2026-12-30.
   https://hermes-agent.nousresearch.com/docs/llms.txt
   Primary; summarised fetch, the entries on agents, board,
   delegation, dashboard, scheduler, gateway, providers and
   programmatic use; original. An index of titles and one-line
   descriptions, not the pages themselves.
4. "Kanban (Multi-Agent Board)", Hermes Agent documentation, Nous
   Research, undated, read 2026-12-30.
   https://hermesagent.com/docs/user-guide/features/kanban
   Primary; summarised fetch, the first 100,000 of 138,459
   characters; original.
5. "LLM and Model Providers", Hermes Agent documentation, Nous
   Research, undated, read 2026-12-30.
   https://hermesagent.com/docs/integrations/providers
   Primary; summarised fetch, the first 100,000 of 108,418
   characters; original.
6. openclaw/openclaw repository page, OpenClaw, undated, read
   2026-12-30. https://github.com/openclaw/openclaw
   Primary; summarised fetch, the first 100,000 of 106,788
   characters (README and header); original.
7. Releases of openclaw/openclaw, OpenClaw, dated by the release
   headers (latest stable 29 Dec 2026).
   https://github.com/openclaw/openclaw/releases
   Primary; summarised fetch, the first 100,000 of 188,886
   characters (two stable releases and three betas); original.
8. Multi-agent concepts page, OpenClaw documentation, undated, read
   2026-12-30. https://docs.openclaw.ai/concepts/multi-agent
   Primary; summarised fetch of the whole page; original.
9. OAuth concepts page, OpenClaw documentation, undated, read
   2026-12-30. https://docs.openclaw.ai/concepts/oauth.md
   Primary; summarised fetch of the whole page, condensed by the
   fetch; original.
10. Anthropic provider page, OpenClaw documentation, undated but for
    one sentence marked "checked December 23, 2026".
    https://docs.openclaw.ai/providers/anthropic
    Primary for OpenClaw's own routes, secondary on the model
    vendor's billing; summarised fetch of the whole page; original.
11. langchain-ai/agent-inbox repository page, LangChain, archive
    notice dated 20 Sep 2026 on the page.
    https://github.com/langchain-ai/agent-inbox
    Primary; summarised fetch of the README and header; original.
12. "Build a chat UI", LangGraph documentation, LangChain, undated,
    read 2026-12-30.
    https://docs.langchain.com/oss/python/langgraph/ui.md
    Primary; summarised fetch of the whole page; original.
13. Self-hosting overview, Langfuse documentation, undated, labelled
    version 4, read 2026-12-30. https://langfuse.com/self-hosting.md
    Primary; summarised fetch of the whole page; original.
14. LangChain and LangGraph integration page, Langfuse
    documentation, undated, read 2026-12-30.
    https://langfuse.com/integrations/frameworks/langchain
    Primary; summarised fetch of the whole page; original.
15. langfuse/langfuse repository page, Langfuse, undated, read
    2026-12-30. https://github.com/langfuse/langfuse
    Primary; summarised fetch of the README and header; original.
16. "Anthropic reinstates OpenClaw and third-party agent usage on
    Claude subscriptions, with a catch", Carl Franzen, VentureBeat,
    13 May 2026 (byline).
    https://venturebeat.com/technology/anthropic-reinstates-openclaw-and-third-party-agent-usage-on-claude-subscriptions-with-a-catch
    Secondary (press report of a vendor's announcement made on a
    social network); summarised fetch of the whole article;
    original. Used only under Unexpected, as a lead.

Not opened, named in the note: the model vendor's support article on
plan use with its agent kit, which is source [4] of the attached
note `projects/forge/research/2026-12-30-agentic-run-and-control-centre/card-03.claude.md`
and is cited here only through that note; the press reports of
4 April 2026 on the block, seen in a result list; the LangChain
documentation pages on a chat interface with interrupts and on
human-in-the-loop through the server interface, seen in a result
list, the opening budget being spent.

Known notes of the project built on, read from disk:
`projects/forge/research/2026-12-30-agentic-run-and-control-centre/card-03.claude.md`,
`card-05.claude.md`, `card-07.claude.md` and `card-09.claude.md` in
the same folder.

## Opened and not used

None: every page opened is cited.

## Search record

Queries, in order:

1. Hermes Agent, open source, repository.
2. OpenClaw, multi-agent routing, model providers, OAuth,
   subscription.
3. Agent Inbox repository of its publisher.
4. Langfuse self-hosting documentation, LangGraph integration.
5. Agent Inbox archived, successor, human-in-the-loop interface
   (the disconfirming query, second half).
6. The model vendor blocking subscription use in OpenClaw and Hermes
   Agent, "extra usage" (the disconfirming query, first half).
7. LangChain documentation, chat interface with interrupts,
   self-hosted server, open-source inbox.

Pages opened, sixteen: sources 1 to 16 above, in the order 1, 2, 9,
11, 3, 8, 10, 13, 4, 5, 6, 14, 16, 12, 7, 15.

What the disconfirming query found. On the login: both runtimes' own
documentation says a Claude subscription does not carry them as a
plan allowance (F8), and a press report dates a block to 4 April
2026 [16]; against it stands the model vendor's notice as the
attached note quotes it, so the point is contested, not settled.
For a ChatGPT subscription nothing disconfirming was found; both
runtimes document the login. On Agent Inbox: it is archived and
read-only since 20 September 2026 [11], which is stronger than
"unmaintained"; it was not found to be tied to the hosted platform
for the runs, only unclear on the key it asks for. The expectation
that the two tools cover the screen does not hold.

The run ended on the opening budget (sixteen pages, one over the
card's fifteen), with a primary source for each of the four
projects. The first part of the stop rule was not met: the last
query still returned pages not opened (the chat interface with
interrupts, the server-side human-in-the-loop page), which may name
what replaced Agent Inbox.
