---
date: 2026-12-30
project: forge
topic: cloud and commercial services that deliver an agent fleet with overview, inbox of questions and steering, and how each is paid
status: immutable
engine: claude
model: claude-fable-5-2
usage: —
run: tmp/research/2026-12-30-agentic-run-and-control-centre/card-06
derived_from: the plan: research/2026-12-30-agentic-run-and-control-centre/00-plan.md, card 6; web sources below
---

# Finished cloud services exist for a fleet of agents with an overview, an inbox of questions and steering, the model makers' own among them, each bound to its maker's models and mostly to one code host

<!-- Shape: templates/research.md -->

## In short

Finished services exist, and the closest match to the card is
delivered by a model maker itself: Anthropic's Projects for Claude
Code, in public beta, is one conversation with a coordinating agent
that starts parallel cloud threads, shows them in an Overview pane
grouped by state with a "Waiting on you" group, takes steering in
the conversation or per thread, handles work that is not code, and
is paid from the subscription plan with no separate charge for the
cloud machine [2][3]. The other candidates opened each cover part
of the list: OpenAI's Codex cloud and Google's Jules run parallel
cloud tasks on a subscription [4][5][6]; GitHub runs its own,
Anthropic's and OpenAI's coding agents from one place on a Copilot
plan [7][8]; LangSmith Fleet has a central agent inbox for
approvals, priced per seat plus usage units [9][10]; Claude Managed
Agents is the building kit, billed on tokens plus runtime, with
steering and waiting states in an API but no finished centre seen
in what was read [1][11][12]. Confidence is moderate: every claim
is the vendor's own documentation, several pages were read only
through a summarising fetch, and nothing was tested. The
disconfirming query confirmed the expected weak points: no service
opened offers named roles (business owner, project manager,
architect) out of the box, an explicit place for agents' questions
was documented for only two of them, and each is tied to its
maker's models and, for code, mostly to GitHub. The unexpected
thing: the two model makers bill their cloud agents opposite to
what the card's frame expects, the finished centre being on the
subscription and the build-it-yourself kit on tokens.

## Question

- **Question:** which cloud and commercial services offer the same
  as a finished thing (a fleet of agents, an overview, an inbox of
  questions, steering), the model providers' own cloud agents among
  them, what each can do and by what it is paid?
- **Why it matters:** it is the list of candidates that need no
  machine and no upkeep, and the place where the maker of the model
  may already deliver the centre.
- **What would answer it:** the vendors' documentation and price
  pages of their own services.
- **Where to look:** the documentation of the model providers' cloud
  and managed agents; the documentation and prices of commercial
  agent orchestration services.
- **Disconfirming query:** expected is that finished services exist;
  the query looks for lock-in and for the missing inbox of questions
  or the missing steering.
- **Stop rule:** nothing new from a differently worded query, a
  primary source for every perspective of the card, about fifteen
  pages opened.

Context of the card: a person wants to hand a problem over as a
brief and look at the finished result; a fleet of agents in roles
takes the brief, researches, answers a specification framework's
questions, decides which documents to make and passes the result to
a realisation; the person wants one control centre to set the
agents, see what happens, steer, and answer in one place.

The baseline the note must beat: the general belief that "cloud
agents exist" without knowing which of them has the four parts of
the card (fleet, overview, inbox, steering), which are finished
products and which are kits, and what each is paid by.

## Key findings

**F1. Anthropic's Projects for Claude Code is a finished centre with
all four parts of the card, in public beta, paid from the
subscription.** [vendor claim; vendor documentation, read as raw
page text, not tested] The page states "Projects are in public beta
on Pro, Max, Ultra, Team, and Enterprise plans" (opening note) [3].
A project is "one ongoing conversation where Claude coordinates a
stream of related work for you"; "Threads run in parallel, and you
can check on them and steer them from your phone" (opening
paragraphs) [3]. The Overview pane groups threads by state, among
them "Waiting on you: Threads that need your reply or approval, or
that failed", "Working" and "Ready for review" (section "See what
needs you in Overview") [3]. The desktop app notifies when "a
thread needs your input" (same section) [3]. Steering is by plain
instruction, the page's own examples being "Run at most two threads
at a time" and "Do this task with a smaller model" [3]. Work that
is not code is named as a use: documents are uploaded and "threads
deliver each write-up as a file in the project's Context tab" [3].
Cloud threads load each repository's skills, agents and commands
(section "What threads pick up from your repositories") [3], which
is where roles could come from; the page names no ready-made roles.

**F2. Projects and Claude Code cloud sessions draw on the plan's
usage limits, and a fleet uses them up fast.** [vendor claim;
vendor documentation, raw page text] A cloud session "counts toward
your plan's usage limits alongside the rest of your Claude and
Claude Code usage, and there's no separate charge for the cloud VM"
(opening) [2]. "Running multiple tasks in parallel consumes more
rate limits proportionately" (section "Limitations") [2]. "You
reach your usage limits sooner with a project than with a single
session, especially on a Pro plan"; the coordinating conversation
"uses tokens of its own"; a thread that stops at the limit "waits
and by default continues on its own when the limit resets"; usage
credits can be added to the subscription (section "Usage and cost")
[3]. No figure for how many threads a given plan carries was found.

**F3. Claude Code's cloud is tied to GitHub for code.** [vendor
claim; vendor documentation, raw page text] "repository cloning in
Anthropic-hosted environments and pull request creation require
GitHub"; a repository from another host can be sent as a bundle
"but the session can't push results back to that remote" (section
"Limitations") [2]. Projects require that "your code is on
github.com rather than GitHub Enterprise Server, GitLab, or
Bitbucket" (prerequisites) [3]. A self-hosted environment is named
as the way for other hosts [2]; its page was not opened.

**F4. Claude Managed Agents is a kit, not a centre: an API for
agents, environments, sessions and events, in beta, billed on
tokens plus runtime.** [vendor claim; vendor documentation, raw
page text] It is a "Pre-built, configurable agent harness that runs
in managed infrastructure"; steering is by API: "Send additional
user events to guide the agent while it runs, or interrupt it to
change direction" (section "How it works") [1]. "Claude Managed
Agents is in beta" and needs "A Claude API key" (section "Beta
access") [1]. Billing is "on two dimensions: tokens and session
runtime", runtime at "$0.08 USD per session-hour", and time spent
"idle (waiting for your next message or a tool confirmation)" is
not counted (section "Claude Managed Agents pricing") [11]. Token
prices are the model price list, for example $2 input and $10
output per million tokens for Claude Sonnet 5.6 and $4 and $20 for
Claude Opus 5.6, as read 2026-12-30 [11]. Multiagent orchestration
exists inside a session, with limits: "The agent can delegate to
only one level of agents", and up to 20 predefined agents per list
(limits and reference table) [12]. In what was read, the place
where a person sees sessions and answers a waiting agent is the
caller's own application; a finished inbox was not described on
the pages read, which were read in part only [1][12].

**F5. OpenAI's Codex cloud runs isolated cloud tasks on a ChatGPT
subscription and cannot be paid by an API key.** [vendor claim;
vendor documentation through a summarising fetch] Plans listed:
Free, Go at $8, Plus at $20, Pro from $100 (tiers at $100, $200 and
$500), Business at $20 per user per month billed annually or $25
monthly, Enterprise by sales; the page gives no count of cloud
tasks per plan and says "Cloud tasks may use more of your allowance
than local messages"; credits extend usage; the feature table gives
Codex cloud as not available with an API key, as read 2026-12-30
[4]. Each task "has its own workspace and can keep working while
your computer is asleep"; follow-ups are asked "in the same chat";
the page speaks of a "connected GitHub or GitLab account", GitLab
marked beta [5]. Whether a cloud task can put a question to the
person mid-task and where such questions gather is not said on the
page read [5].

**F6. Google's Jules gives a fixed number of daily and concurrent
tasks per subscription tier.** [vendor claim; vendor documentation
through a summarising fetch, page undated] Daily tasks in a rolling
24 hours: 15 free, 100 on Google AI Pro, 300 on Google AI Ultra;
concurrent tasks 3, 15 and 60; paid plans are limited to individual
accounts ending in @gmail.com; no prices on the page [6]. The
page's model row names models older than the reading date, so the
page may be stale. What Jules offers for overview, questions and
steering was not read.

**F7. GitHub offers one place for coding agents of several makers,
paid by the Copilot plan, limited to GitHub repositories.** [vendor
claim; vendor documentation through a summarising fetch] Copilot's
cloud agent "can research a repository, plan changes, and implement
them in the background"; "Copilot only works with repositories
hosted on GitHub"; a session on GitHub Actions has "a maximum
execution time of 59 minutes" [7]. Third-party agents listed are
Anthropic Claude and OpenAI Codex, "currently in public preview",
each "can be powered by your existing Copilot subscription";
"Coding agents consume GitHub Actions minutes and AI credits";
sessions are reached from the repository's Agents tab, issues, pull
requests, the mobile app and the editor [8]. The pages read do not
describe an inbox of agents' questions, a limit on parallel tasks,
or steering beyond asking for refinements [7][8]. GitHub's own
posts on a "mission control" were seen in search results and not
opened.

**F8. LangSmith Fleet is the one commercial service opened that
names a central inbox, and it is priced per seat plus usage units
that include the model.** [vendor claim; vendor marketing and price
pages through a summarising fetch] "Review, edit, and approve
actions with a centralized agent inbox" (section "Approve") [9].
Plans: Developer at $0 per seat with 7 usage units for Fleet per
organisation per month, Plus at $39 per seat per month with 37,
Enterprise by sales; "1 LSU = $1"; "Fleet pricing now includes
underlying model costs", as read 2026-12-30 [10]. Self-hosting is
offered on the enterprise plan [9]. The two pages disagree on
models: [9] says "Use your preferred model" and that custom models
are supported, [10] says "LangChain manages model-provider access
for Fast, Pro, and Max"; neither was picked. The inbox is described
for approving actions, not for answering open questions; whether it
carries questions was not established.

**F9. Devin and the cloud agents of the product reached at the
Cursor address are further candidates of the same kind, known here
only by their price and feature pages.** [vendor claim; summarising
fetch] Devin's price page lists Free, Pro at $20 per month, Max at
$200, Teams at $80 flat and Enterprise, with up to 150 concurrent
sessions on paid plans, as read 2026-12-30; the billing unit is not
defined on the page [13]. The cloud-agent page reached from the
Cursor address describes agents in isolated cloud machines, managed
from a web app, mobile, desktop, Slack and an API, cloning from
GitHub, GitLab, Azure DevOps Services or Bitbucket Cloud, billed as
"your plan's usage like other agent work, at the selected model's
rate", with a self-hosted machines option [14]. Neither page
describes an inbox of questions.

**F10. Disconfirming result: none of the services opened delivers
the card's whole picture.** [the agent's synthesis of F1 to F9] No
page read offers a fleet in named business roles that takes a
brief, answers a specification framework's questions and chooses
documents; roles would be supplied by the user as instructions,
agent definitions or skills [1][3][12]. An explicit place for what
waits on the person was documented for Projects [3] and Fleet [9]
only. Steering was documented everywhere it was looked for, at
least as follow-up messages [1][2][3][5][14]. Lock-in is real in
three forms: each maker's service runs that maker's models (GitHub
being the exception with two outside makers in preview [8]), code
work is mostly bound to GitHub [2][3][7], and the settings that
make a fleet (project instructions, environments, agent
definitions) live in the vendor's product [1][3].

## Unexpected

The card's frame expects subscriptions where terms allow and tokens
where they do not. For the two model makers read, the line runs
through the product, not the terms: the finished centre (Projects,
Codex cloud) is on the subscription, Codex cloud not being
available with an API key at all [4], and the kit (Managed Agents)
is on tokens only [1][11]. The price page also says Max, Ultra and
Team plans include monthly API credits that can be claimed [11];
the page it links to was not opened, so the amount is unknown.

The Cursor documentation address redirected to documentation on
another domain for a product named Grok Build, with mixed branding
on the page [14]. This is a lead only: what happened to the
product, and whether its terms changed, was not looked into.

Projects is described as fit for "Work that isn't code" and for "A
build or migration bigger than a session", starting from a spec
file in the repository [3]. That is close to the card's hand-over
of a brief, and it reaches a local machine too: a thread can be run
on the person's own computer [3].

The Projects page has a troubleshooting section titled "Threads
guessed or stalled instead of asking" [3]: the vendor itself
documents that threads may assume instead of putting a question,
and gives the remedy as fixing project instructions.

## Not found

- No reliable source on how many parallel threads or tasks a given
  subscription tier carries for Projects or Codex cloud; both
  vendors give ranges or none [3][4].
- No documentation, in what was read, of an inbox of agents'
  questions for Codex cloud, Jules, Copilot's cloud agent, Devin or
  the product at [14].
- No service found that offers ready-made business roles (business
  owner, project manager, architect) as a fleet; looked for in the
  broad search and on every page opened.
- No independent test, audit or comparison of these services was
  opened; the search returned vendor write-ups and roundups, which
  were excluded by kind.
- Not looked at, the openings being spent: the agent platforms of
  the large clouds, further commercial orchestration services,
  GitHub's "mission control" posts, the Managed Agents console and
  its self-hosted variant, the self-hosted environments of Claude
  Code, the terms of service of any vendor.
- Prices of the Google AI tiers that carry Jules: not on the page
  read [6].

## Options

1. **Take the model maker's finished centre (Projects).** All four
   parts of the card, paid by an existing kind of subscription, no
   machine. Against it: public beta, GitHub for code, one maker's
   models, roles and the specification framework's questions to be
   supplied as instructions and agent definitions, plan limits
   reached fast by a fleet.
2. **Take a coding-task cloud of another maker (Codex cloud,
   Jules).** Subscription-paid parallel tasks. Against it: an inbox
   and a coordinating agent were not documented in what was read;
   fits the realisation step more than the whole fleet.
3. **Take a neutral front over several makers (GitHub).** One place
   for three makers' coding agents on one plan. Against it: code in
   GitHub only, third-party agents in preview, no inbox documented,
   a session limit of 59 minutes on one of its two runtimes.
4. **Take a commercial orchestration service (LangSmith Fleet).** A
   central inbox and a builder for agents by non-developers.
   Against it: usage units on top of seats, a conflict in its own
   pages on model choice, aimed at business automations more than
   at a document chain.
5. **Build on the kit (Managed Agents).** Full control of roles and
   flow, steering and waiting states in the API, one level of
   delegation. Against it: tokens plus runtime, beta, and the
   centre itself (overview and inbox) is the builder's work, which
   the card wanted to avoid.

## Relevance to this project

The agent's own inference: the first thing worth a trial is option
1, since it is the only candidate read whose documentation shows
the fleet, the overview, the place for what waits on the person
and the steering together, and it is paid by subscription. It is
chosen against option 5, which gives more control and costs the
build, and against options 2 to 4, each of which lacks a documented
part of the card. It rests on vendor documentation alone; a short
trial with one real brief would show what the documentation cannot:
whether threads ask or guess, and how far a plan's limits carry a
fleet. The roles and the specification framework are not delivered
by any service; they would come from the project's own
instructions, skills and agent definitions in a repository, which
the documentation says cloud threads load [3]. That inference is
the agent's own and untested.

Consult when: a ready-made cloud centre is weighed against a build
on one's own machines; the payment of a fleet (subscription or
tokens) is decided; the question arises whether a model maker
already delivers the control centre; a code host other than GitHub
is considered; an inbox of agents' questions is specified.

## Sources

1. Claude Managed Agents overview, Anthropic; undated, read
   2026-12-30;
   https://platform.claude.com/docs/en/managed-agents/overview ;
   primary; read in full as raw page text; original.
2. Use Claude Code in the cloud, Anthropic; undated, read
   2026-12-30;
   https://code.claude.com/docs/en/claude-code-on-the-web ; primary;
   partially: the opening, the sections on terminal use, permission
   modes and Limitations, by search within the raw page text;
   original.
3. Let Claude coordinate ongoing work with Projects, Anthropic;
   undated, read 2026-12-30;
   https://code.claude.com/docs/en/claude-projects.md ; primary;
   partially: the opening, "How a project is organized", the
   prerequisites, "See what needs you in Overview", "Usage and
   cost" and one troubleshooting section, by search within the raw
   page text; original.
4. Codex Pricing, OpenAI; undated, read 2026-12-30;
   https://learn.chatgpt.com/docs/pricing (reached by redirect from
   https://developers.openai.com/codex/pricing ); primary;
   summarised fetch; original.
5. Codex cloud documentation, OpenAI; undated, read 2026-12-30;
   https://learn.chatgpt.com/docs/cloud ; primary; summarised fetch;
   original.
6. Jules usage limits, Google; undated, read 2026-12-30;
   https://jules.google/docs/usage-limits ; primary; summarised
   fetch; original.
7. About Copilot's cloud agent, GitHub; undated, read 2026-12-30;
   https://docs.github.com/en/copilot/concepts/agents/coding-agent/about-coding-agent ;
   primary; summarised fetch; original.
8. About third-party agents, GitHub; undated, read 2026-12-30;
   https://docs.github.com/en/copilot/concepts/agents/about-third-party-agents ;
   primary; summarised fetch; original.
9. LangSmith Fleet product page, LangChain; undated, read
   2026-12-30; https://www.langchain.com/langsmith/fleet ; primary
   (vendor marketing page about its own product); summarised fetch;
   original.
10. LangChain pricing, LangChain; undated, read 2026-12-30;
    https://www.langchain.com/pricing ; primary; summarised fetch;
    original.
11. Pricing, Anthropic; undated, read 2026-12-30;
    https://platform.claude.com/docs/en/about-claude/pricing ;
    primary; read in full as raw page text; original.
12. Multiagent orchestration, Anthropic; undated, read 2026-12-30;
    https://platform.claude.com/docs/en/managed-agents/multiagent-orchestration
    (the address the page gives for itself; fetched under
    https://platform.claude.com/docs/en/managed-agents/multi-agent );
    primary; partially: the opening, the limits list and the
    reference table of agent lists, by search within the raw page
    text; original.
13. Devin pricing, Cognition; undated, read 2026-12-30;
    https://devin.ai/pricing ; primary; summarised fetch; original.
14. Cloud Agents documentation of the product named Grok Build;
    undated, read 2026-12-30;
    https://docs.grok.com/build/agents-window/cloud-agent (reached
    by redirect from https://cursor.com/docs/cloud-agent ); primary;
    summarised fetch; original.

## Opened and not used

None: every page opened is cited above.

## Search record

Queries, in order:
1. Managed agents of the first model maker, documentation and
   pricing.
2. GitHub's agent headquarters and mission control, overview and
   steering.
3. Cloud agent fleet orchestration service, dashboard, human in the
   loop, inbox, pricing.
4. Codex cloud task pricing and Jules limits.
5. Disconfirming: cloud coding agents, vendor lock-in, GitHub only,
   no way for the agent to ask, blocked waiting for a human.

Pages opened (fetches): fourteen pages in fifteen fetches, sources
1 to 14 above; the Jules page was fetched twice, the first attempt
timing out, and two addresses answered with a redirect that was
followed by hand (sources 4 and 14).

Search results were read as lists only; no finding rests on a
snippet. Pages seen in results and not opened, so not cited for
content: the vendor's launch post on Managed Agents, GitHub's posts
on its agent headquarters and mission control, third-party pricing
guides and roundups (excluded by kind: vendor blogs on their own
market and mass-produced guides), press coverage of the GitHub
announcement.

Disconfirming query: the search itself returned no opened primary
on a missing inbox; the answer came from the vendors' own pages.
It found lock-in to one maker's models and to GitHub as code host
[2][3][7], an explicit place for what waits on the person in two
services only [3][9], no ready-made roles anywhere, and the
vendor's own admission that threads may guess instead of asking
[3]. Steering was not found missing where it was looked for.

One fetched documentation site carried a header block addressed to
automated readers, telling them to use its search endpoint instead
of reading pages; it was not followed, and the pages were read
directly.

The run ended on the opening budget, about fifteen pages, which is
also the third part of the card's stop rule. The first two parts
were not fully met: a differently worded query still returned new
names, and the large clouds' agent platforms and further commercial
orchestration services have no primary source in this note.
