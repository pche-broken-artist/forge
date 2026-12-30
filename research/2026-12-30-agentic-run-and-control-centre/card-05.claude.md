---
date: 2026-12-30
project: forge
topic: open-source self-hosted control centres over a fleet of agents
status: immutable
engine: claude
model: claude-fable-5-2
usage: —
run: tmp/research/2026-12-30-agentic-run-and-control-centre/card-05
derived_from: the plan: research/2026-12-30-agentic-run-and-control-centre/00-plan.md, card 5; the known note research/2026-08-25-comparable-projects-landscape.md; web sources below
---

# Open-source, self-hosted control centres over a fleet of agents exist and several are alive; none covers the whole brief-to-result picture out of the box

<!-- Shape: templates/research.md -->

## In short

Several living open-source projects give a self-hosted control centre
over a fleet of agents, and the disconfirming query did not overturn
that: of nine systems opened, seven show current activity (three with
releases dated December 2026) and one is sunsetting. Every finding
below rests on a summarised fetch of the project's own page, and on
nothing independent.

The closest to the card's four functions are Paperclip (org chart
with roles, approvals, budgets, pause and terminate, MIT) and Multica
(board, squads, an inbox, steering of a running agent, but a
source-available licence and no Gemini CLI). Coral is the smallest
with the most explicit "one Inbox". Gas Town and its successor path
Gas City are role-based software factories with a dashboard and
escalations. Codeman and Orchestrator (agent-orchestrator) supervise
sessions, without business roles. kandev's roles and inbox sit in an
experimental mode. Vibe Kanban is sunsetting after its company shut
down, though it still ships security fixes.

All of them drive agent CLIs installed on the host, and most say they
reuse the CLI's own login; four state subscription sign-in or host
logins in plain words. Superpowers and BMAD are methods that run
inside one agent session and carry no control centre.

Unexpected: two of the projects say Gemini CLI is no longer usable on
a consumer login or is not supported, which the card's frame does not
assume.

## Question

**Card 5: open-source control centres, self-hosted**

- **Question:** which open-source systems run on one's own machine
  give a control centre over a fleet of agents (an overview of runs,
  the setting of roles and of their number, an inbox of questions for
  the person, intervention in a run), on which agents and models each
  runs, by which login, and in what state each is?
- **Why it matters:** it is the list of ready-made candidates for the
  principal's own machines.
- **What would answer it:** the repositories and their own
  documentation, with releases and reported issues as the evidence of
  state.
- **Where to look:** the repositories of orchestrators of coding
  agents and of general agent fleets; their documentation and release
  pages; the Superpowers framework and the spec-driven family (BMAD,
  Spec Kit) as known neighbours.
- **Disconfirming query:** expected is several living projects; the
  query looks for abandonment and for projects that carry no more
  than a demonstration.
- **Stop rule:** nothing new from a differently worded query, a
  primary source for every perspective of the card, about fifteen
  pages opened.

The baseline to beat is the project's own landscape note of
2026-08-25, which profiled the spec-driven family (Spec Kit, BMAD,
Superpowers, MetaGPT and others) as methods and scored them for
document properties. It names no control centre: it says nothing of
an overview of runs, of an inbox for the person or of intervention.
This note must add the systems that sit above the agents, and say for
the known neighbours whether they carry such a centre.

## Key findings

All findings rest on a summarised fetch of the page named (the fetch
tool returns a small model's reading of the page, not the page), so
each is a vendor claim read at one remove. Counts and dates are as
shown on 2026-12-30.

**F1. Paperclip is the candidate whose own description comes closest
to all four functions of the card.** [vendor claim; project README
and release page, summarised fetch] The README describes a Node.js
server with a React UI that orchestrates agents one brings, with
"If OpenClaw is an _employee_, Paperclip is the _company_" as its
frame [1]. Roles and number: hierarchies, reporting lines, titles and
job descriptions in an org chart of people and agents; approval of
hires [1]. Overview: work and costs in one dashboard [1]. Inbox:
configurable review and approval stages and an inbox state for issues
[1]. Intervention: work paused, reassigned or stopped; agents paused,
resumed or terminated; budgets per company, agent and project with
hard stops, with the caveat that "usage reporting and in-flight work
can delay a stop" [1]. Agents: adapters for Claude Code, Codex,
OpenClaw, Cursor, Gemini CLI, OpenCode, Pi, Hermes, Grok Build, Kimi
Code, GitHub Copilot and Google Antigravity, plus custom processes
and HTTP endpoints [1]. Login: local Claude and Codex subscription
sign-in is named (it needs Python 3 and the provider's CLI on the
host), and API keys appear in the examples [1]. Deployment: one
Node.js process with embedded PostgreSQL locally, or one's own
Postgres and Docker; MIT [1]. State: releases v2026.1221.0,
v2026.1214.0, v2026.1207.0 and v2026.1202.0 within December 2026,
the third adding "a headless way to run a board" (a `pc` command and
an SDK export); 4.3k open issues and 2.4k open pull requests [2].
Telemetry is on by default [1]. The star count was not shown on the
pages opened.

**F2. Multica covers board, inbox and steering, with two limits: its
licence is not open source in the strict sense and it does not
support Gemini CLI.** [vendor claim; repository page and release
page, summarised fetch] It calls itself "The team workspace for your
coding agents" [3]. Overview: a shared board and an execution log
[3]. Roles and number: named agents with a runtime, squads of agents
and people where a leader routes the work, projects with a Lead
Agent, reusable skills, scheduled "Autopilots" [3]. Inbox:
notifications when an agent needs a decision [3]. Intervention:
guidance to a running agent by a comment ("Add to current run") or
chat ("Steer"), for a listed set of providers; pause or cancel was
not found on the page [3]. Agents: 31 CLIs listed, among them Claude
Code, Codex, Cursor Agent, Copilot CLI, OpenCode and Antigravity; the
page says Gemini CLI is not supported [3]. Login: it ships no model
and drives CLIs "already installed and signed in" on the machine that
runs its daemon [3]. Deployment: Docker, Helm charts; a self-hosted
server sends one anonymous daily usage snapshot unless
`DO_NOT_TRACK=1` is set [3]. Licence: a "Multica License", Apache 2.0
text with added conditions on hosted services, commercial embedding
and branding; the conditions themselves were not read [3]. State:
62.5k stars, 1.3k open issues, 8,335 commits [3]; releases v0.19.1
(30 Dec 2026), v0.19.0 (29 Dec) and v0.18.0 (28 Dec) [4].

**F3. Coral names the card's inbox most directly, and is the
smallest and youngest of the candidates.** [vendor claim; repository
page, summarised fetch] Its tagline is "one Inbox for your coding
agents": the person sets goals, an Orchestrator breaks them into
tasks and workers carry them out [5]. Inbox: agent questions and
permission requests collected in a "Needs you" view, reachable from a
phone [5]. Overview: a dashboard of chats, activity and cost [5].
Roles: an Orchestrator plus workers per team, each member assigned an
agent type; no richer role model is described [5]. Intervention:
approve or request changes on plans, comment on passages; no explicit
stop control was found [5]. Agents: Claude Code, Codex and
Antigravity, on one's own subscriptions or API keys [5]. Local
install on macOS, Linux and Windows; Apache-2.0 [5]. State: 157
stars, 24,361 commits; databases stored unencrypted in standard
builds; its remote-access hub is an invite-only beta; its demo runs
on sample data and scripted agents [5].

**F4. Gas Town is a role-based factory for code with a dashboard and
escalations, and its own README points to Gas City as the path that
gets new features first.** [vendor claim; two repository pages,
summarised fetch] Gas Town: fixed roles (Mayor as coordinator,
Polecats as workers, Witness, Refinery as merge queue, Deacon as
supervisor, Crew for the person's own work) [6]. Overview:
`gt dashboard`, a web page of agents, convoys, queues, issues and
escalations, and a terminal feed [6]. Inbox: agents raise blockers
with `gt escalate` at three severities, routed through Deacon, Mayor
and an Overseer; a dedicated human inbox is not clearly described
[6]. Intervention: nudge or hand off an agent from the feed, pause
and resume dispatch [6]. Number: the README says it scales to 20-30
agents, with a scheduler that caps concurrency against rate limits
[6]. Agents: Claude Code by default, presets for Gemini, Codex, Kiro,
Cursor, Auggie, Amp, OpenCode, Copilot, Pi [6]. Login: not described
per runtime [6]. Needs Git, Go, Beads, Dolt, tmux; Docker Compose as
an alternative; MIT; 19.2k stars, 407 open issues [6]. Gas City: "The
open-source platform for building software factories from teams of
coding agents", configured in `city.toml` with reusable packs of
agents, a live dashboard on localhost, runtimes tmux, subprocess, ACP
and Kubernetes; MIT; 1.7k stars, about 1.2k issues and 916 pull
requests on its tabs; no human inbox mentioned on its page [7].
Neither page showed a release tag or date.

**F5. Codeman and Orchestrator (agent-orchestrator) are control
centres over sessions rather than over roles.** [vendor claim;
repository pages, summarised fetch] Codeman calls itself "a
self-hosted mission control for AI coding agents": agent CLIs in
persistent tmux sessions streamed to a browser, up to 20 parallel
sessions, tabs that change colour when an agent waits or is blocked
by a question, push notifications, an opt-in Approvals Inbox for
Claude Code, Codex and DeepSeek, a controller that re-prompts idle
agents and resumes them after subscription limits reset [8]. It
reuses host logins, copying credentials into its Docker sessions;
MIT; 877 stars, 12 open issues; version 1.50.0 named, no date shown
[8]. Its page warns that the default launch uses
`--dangerously-skip-permissions`, so the web UI is a remote-code-
execution surface for whoever can reach it [8]. Orchestrator
describes itself as "Plan, run and supervise fleets of agents from
task to merged PR": a main agent per project plans and starts a
worker per piece; a board with lanes Working, Needs you, In review,
Ready to merge; push alerts when an agent has a question; reply,
approve, open the agent's terminal, switch agent or model mid-session
[9]. It lists 45 agents on the page (the About text says "35+"),
Gemini CLI among them; it is a local desktop app and CLI, with
running on one's own Linux VM marked "experimental"; Apache-2.0;
16.3k stars, 1.5k open issues and 1.2k open pull requests; telemetry
on by default [9]. The page opened under the ComposioHQ address
identifies the project as OrchestratorInc/agent-orchestrator [9].

**F6. kandev has the board and the workflows, but its roles and its
inbox are in an experimental mode.** [vendor claim; repository page,
summarised fetch] "AI Kanban & Development Environment": parallel
tasks in git worktrees, multi-step workflows that assign a different
agent to each step, review gates; about 22 agent CLIs (Claude Code,
Codex, Copilot, Gemini CLI, Cursor, OpenCode, Antigravity and
others), mostly over the Agent Client Protocol [10]. A Go binary with
an embedded web UI, self-hostable, with runtimes local, Docker,
Kubernetes and SSH; AGPL-3.0; 1.4k stars, 181 open issues [10].
Agent roles, permissions and the inbox of approvals exist only in
"Office mode", which the page calls experimental, "disabled by
default in production" and "not yet a stable production contract"
[10].

**F7. Vibe Kanban is sunsetting: its company shut down in April
2026, and the repository still ships fixes.** [single source, the
publisher's own announcement and repository; summarised fetch] The
announcement of 10 April 2026 says "Today we're shutting down bloop,
the company behind Vibe Kanban" and "The Vibe Kanban project will
live on, open source and community maintained" [11]. The README
opens with "Vibe Kanban is sunsetting."; the repository is not
archived; 29.1k stars, 338 open issues, Apache-2.0 [12]. Releases
continue: v0.1.48 on 5 December 2026 with security fixes, v0.1.47 on
29 November removing the hosted cloud features, all three latest
releases from one maintainer account [13]. The two statements do not
quite agree: [11] promises a community-maintained future, [12] says
sunsetting, and [13] does not say how the project will be maintained.

**F8. The known neighbours are methods that run inside an agent
session and carry no control centre.** [vendor claim; repository
pages, summarised fetch] Superpowers is "a complete software
development methodology for your coding agents", a skills library
installed per harness (Claude Code, Codex, Gemini CLI, Antigravity,
Cursor and others); its page describes no dashboard, fleet overview
or inbox; it dispatches fresh subagents per task inside the session;
MIT; 346k stars [14]. BMAD is "Agile Ai Driven Development", role
agents (clarify, plan and design, slice, build) as skills inside a
coding tool; no dashboard or inbox is mentioned; an optional module
BMad Loop is described as a "deterministic loop orchestrator and
TUI" that "drives unattended epic builds, reviews, verification, and
commits"; MIT; 57.5k stars; the page refers to v7 [15]. Spec Kit was
not opened in this run; the attached note of 2026-08-25 describes it
as a CLI and slash-command toolkit, which is consistent with the same
reading but is not re-verified here.

**F9. By login, the candidates split into those that say they reuse
the CLI's own sign-in and those that do not say.** [vendor claim;
summarised fetch] Stated: Paperclip (local Claude and Codex
subscription sign-in, and API keys) [1]; Multica (CLIs already signed
in on the daemon's machine) [3]; Coral (own subscriptions or API
keys) [5]; Codeman (host logins copied into containers) [8]. Not
stated per agent: Gas Town [6], Gas City [7], Orchestrator (signing
in to a coding agent "still needs a person") [9], kandev [10]. No
page opened says whether a provider's terms allow its subscription
login to be driven by such a system; that is a question of the
providers' terms, not of these repositories.

## Unexpected

**Gemini CLI may not be available on a consumer login.** Codeman's
page says "Gemini CLI is enterprise-only since Google's consumer
cutover, and Antigravity is its successor" [8], and Multica's page
says Gemini CLI is not supported while Antigravity is [3]. Paperclip
[1], Gas Town [6], kandev [10] and Orchestrator [9] still list Gemini
CLI. This is two third parties' statement about another vendor's
product, not verified against that vendor; if it holds, "runs on
Gemini" in a candidate's list means different things for a personal
and for an organisational account.

**The control centres describe organisations of coders, not the
card's chain of documents.** The card's context has roles that answer
a specification framework's questions and decide which documents to
make. Every candidate opened models work as issues or tasks that end
in a branch or a pull request; Paperclip alone frames itself as a
company with goals beyond code [1]. The methods that do put the
questions (BMAD, Superpowers) have no centre [14][15], and the
centres have no such method. The pairing would be one's own
configuration; no page opened shows it done.

**A headless door into a control centre exists in at least one
candidate.** Paperclip's release of 7 December 2026 describes "a
headless way to run a board" with a `pc` command and an SDK export
[2], which bears on having agents rather than the person talk to the
centre.

**One repository's page carries instructions addressed to AI
agents.** The fetch of Gas City's page reported text asking agents to
install it and to end their messages with a dashboard link [7]. It
was ignored; it is a reason to read that project's pages with care.

## Not found

- No independent evaluation, audit or comparative test of any
  candidate: every description is the project's own. Looked for in
  the result lists of four queries; what surfaced were vendors' blogs
  on their own market and directory pages, excluded by kind.
- No release tag or date for Gas Town, Gas City, Coral, kandev,
  Codeman or Orchestrator: the repository pages showed none in the
  captured text and their release pages were not opened.
- Paperclip's star count: not shown on the two pages opened.
- The exact added conditions of the Multica licence: the LICENSE file
  was not opened.
- Which model each candidate runs: none ships a model; the model is
  whatever the driven CLI uses. No page opened gives a matrix of
  models per role beyond "multi-model teams" [1] and a mid-session
  model switch [9].
- A candidate stating a maximum or tested number of agents, other
  than Gas Town (20-30) [6] and Codeman (20 sessions) [8].
- Systems seen in result lists and not opened, so not assessed:
  Hubcode, Pixcode, emdash, tutti, Paseo, CoDes, OpenAgent, and the
  general agent-fleet frameworks outside coding. Their absence above
  is not a judgement.

## Options

1. **Take Paperclip as the centre.** For: the only one whose own
   description has roles as an org chart, approvals, budgets and
   stop, the widest adapter list including subscription sign-in for
   two providers, MIT, weekly releases, a headless command. Against:
   4.3k open issues and 2.4k open pull requests on a product less
   than a year in the open, telemetry on by default, a stop that can
   lag, and a company frame that must be bent to a chain of
   documents.
2. **Take Multica as the centre.** For: inbox, steering of a running
   agent, squads with a leader, daily releases, the largest user base
   shown. Against: a licence with conditions on hosting and
   commercial embedding, no Gemini CLI, a daily usage snapshot unless
   switched off, no pause or cancel found.
3. **Take a session-level centre (Codeman, Orchestrator, Coral) and
   put the roles into the agents' own instructions.** For: small,
   close to the CLIs and their logins, an explicit needs-you view.
   Against: no role model; Codeman's default permission mode is a
   stated risk; Orchestrator's own-server mode is experimental;
   Coral is very young.
4. **Take Gas City where the output is software.** For: packs and
   configuration as files, MIT, a dashboard, a lineage with a stated
   scale. Against: a heavy toolchain (Dolt, Beads, tmux), no human
   inbox on its page, no release dates seen, built for code.
5. **Do not take Vibe Kanban.** Its publisher calls it sunsetting.

## Relevance to this project

The recommendation, as the agent's own inference from vendor claims:
try Paperclip first and Multica second, each on a small real brief,
before any build of one's own. It rests on F1 and F2: these two alone
describe all four of the card's functions, are released weekly or
daily, and state that they run on the CLI's own sign-in. It is chosen
against the session-level centres (F5, F3), which leave the roles to
be built, and against Gas Town and Gas City (F4), which fit a
software factory better than a chain of documents. It is weak in one
respect: nothing here is independently tested, and the open-issue
counts of both first choices say that a trial is the evidence, not
the README.

Also the agent's own inference: Superpowers, BMAD and Spec Kit are
not alternatives to these systems but what a role inside them would
run (F8); and the remark on Gemini CLI (Unexpected) should be checked
with the provider before a candidate is chosen for its Gemini
support.

Consult when: a control centre for a fleet of agents is being chosen
for one's own machine; a candidate's licence, login or state is in
question; someone proposes Vibe Kanban; the question arises whether
a spec-driven method brings its own centre; a build of one's own is
weighed against a ready-made system.

## Sources

1. Paperclip README, Paperclip Labs, Inc. (paperclipai/paperclip),
   undated page, read 2026-12-30.
   https://raw.githubusercontent.com/paperclipai/paperclip/master/README.md
   Primary; summarised fetch of the whole file; original.
2. Releases of paperclipai/paperclip, Paperclip Labs, dated by the
   release headers (latest 22 Dec 2026).
   https://github.com/paperclipai/paperclip/releases
   Primary; summarised fetch, first 100,000 characters of the page
   (the five latest releases and the tab counts); original.
3. multica-ai/multica repository page, Multica, undated page, read
   2026-12-30. https://github.com/multica-ai/multica
   Primary; summarised fetch of the README and repository header;
   original.
4. Releases of multica-ai/multica, Multica, dated by the release
   headers (latest 30 Dec 2026).
   https://github.com/multica-ai/multica/releases
   Primary; summarised fetch, first 100,000 characters (the three
   latest releases); original.
5. Coral repository page (opened under cdknorow/coral; the page
   reports subgentic/coral), undated, read 2026-12-30.
   https://github.com/cdknorow/coral
   Primary; summarised fetch of the README and header; original.
6. gastownhall/gastown repository page, Gas Town, undated, read
   2026-12-30. https://github.com/gastownhall/gastown
   Primary; summarised fetch of the README and header; original.
7. gastownhall/gascity repository page, Gas City, undated, read
   2026-12-30. https://github.com/gastownhall/gascity
   Primary; summarised fetch of the README and header; original.
8. Ark0N/Codeman repository page, undated, read 2026-12-30.
   https://github.com/Ark0N/Codeman
   Primary; summarised fetch, first 100,000 characters of the page;
   original.
9. agent-orchestrator repository page (opened under ComposioHQ; the
   page identifies itself as OrchestratorInc/agent-orchestrator),
   undated, read 2026-12-30.
   https://github.com/ComposioHQ/agent-orchestrator
   Primary; summarised fetch of the README and header; original.
10. kdlbs/kandev repository page, undated, read 2026-12-30.
    https://github.com/kdlbs/kandev
    Primary; summarised fetch of the README and header; original.
11. Shutdown announcement of Vibe Kanban, Louis Knight-Webb, Bloop AI
    Limited, 10 April 2026 (byline).
    https://vibekanban.com/blog/shutdown
    Primary; summarised fetch of the whole post; original.
12. BloopAI/vibe-kanban repository page, undated, read 2026-12-30.
    https://github.com/BloopAI/vibe-kanban
    Primary; summarised fetch of the README and header; original.
13. Releases of BloopAI/vibe-kanban, dated by the release headers and
    asset timestamps (latest 5 Dec 2026).
    https://github.com/BloopAI/vibe-kanban/releases
    Primary; summarised fetch, the three latest releases; original.
14. obra/superpowers repository page, undated, read 2026-12-30.
    https://github.com/obra/superpowers
    Primary; summarised fetch of the README and header; original.
15. bmad-code-org/BMAD-METHOD repository page, undated, read
    2026-12-30. https://github.com/bmad-code-org/BMAD-METHOD
    Primary; summarised fetch of the README and header; original.

Not opened, named in the note: GitHub Spec Kit
(https://github.com/github/spec-kit), the opening budget was spent;
what is said of it comes from the attached note of 2026-08-25 and is
marked so.

## Opened and not used

None: every page opened is cited.

## Search record

Queries, in order:

1. open source self-hosted orchestrator dashboard, fleet of coding
   agents, Claude Code, Codex, Gemini.
2. Paperclip, open-source agent company, org chart, control plane.
3. Vibe Kanban sunset, archived or discontinued (the disconfirming
   query).
4. Multica, Gas Town, agent-orchestrator, managed agents platform,
   assign issues to agents, self-host.

Pages opened, fifteen: sources 1 to 15 above.

The disconfirming query found one sunset: Vibe Kanban, whose company
shut down in April 2026, with the repository still releasing security
fixes in December 2026. Beyond it, it found signs of weaker state
rather than abandonment: Gas Town's README pointing to Gas City as
the path that gets features first; kandev's roles and inbox in an
experimental mode; Coral at 157 stars with a demo on scripted agents;
very large open-issue and pull-request counts at Paperclip and
Orchestrator. No project opened was archived or without recent
activity, and none proved to be a demonstration only; the systems
seen only in result lists were not checked for this.

The run ended on the opening budget (fifteen pages), with a primary
source for every perspective of the card but for Spec Kit, which was
left to the attached note. A differently worded fifth query was not
run, so the first part of the stop rule ("nothing new") was not
tested.
