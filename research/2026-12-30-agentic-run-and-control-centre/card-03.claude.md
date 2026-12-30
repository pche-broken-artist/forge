---
date: 2026-12-30
project: forge
topic: subscription against tokens for unattended agents on Claude and Gemini
status: immutable
engine: claude
model: claude-fable-5-2
usage: —
run: tmp/research/2026-12-30-agentic-run-and-control-centre/card-03
derived_from: the plan: research/2026-12-30-agentic-run-and-control-centre/00-plan.md, card 3; the known notes research/2026-10-03-operating-claude-code-for-many-users-in-a-company.md and research/2026-10-23-calling-another-model-from-the-forge-without-accounts.md; web sources below
---

# Unattended agents may run on a subscription through the vendor's own unmodified client, on one's own account, within limits written for ordinary individual use; a third-party product may not carry the subscription login

<!-- Shape: templates/research.md -->

## In short

On 2026-12-30 both vendors allow, in their own wording, unattended
and concurrent runs on a subscription, as long as the thing that
runs is the vendor's own unmodified client and the account is the
person's own. Anthropic documents a one-year subscription token
"for CI pipelines, scripts", a flag for runs where "nobody is
available to answer permission prompts", and parallel background
sessions that "consume your subscription usage the same as
interactive sessions" [2][3][8]. Google's Antigravity terms permit
"using the Antigravity CLI in headless mode" and "calling it as a
tool or subagent from another harness" [10]. What both forbid is
the other half: a third-party product that carries the subscription
login or its tokens itself, pooling or sharing of one entitlement,
and using the client as a raw model proxy [1][5][10]. The
disconfirming query therefore did find express permissive wording;
the expectation "a fleet on a consumer subscription is forbidden"
does not hold as put. What does hold is "limited": no vendor
publishes the size of an allowance, Anthropic says its advertised
limits "assume ordinary, individual usage" [1], ten parallel agents
spend the quota "roughly ten times as fast" [8], and when the quota
is spent the run stops or waits unless paid overage is switched on
[6][11]. How sure: the Claude Code documentation pages were read in
their own text; the terms and support pages of both vendors were
read through a summarising fetch, so their wording is to be re-read
before it is quoted onward. The unexpected thing: Anthropic
announced, then on 2026-06-15 paused, a move of `claude -p` and
Agent SDK usage off the plan limits [4]; the permission is current,
not settled.

## Question

Card 3: subscription against tokens.

- **Question:** what do the terms and the technical limits allow
  today for unattended agents that run on a subscription and not on
  tokens, for Claude (Max, Team, Enterprise) and for Gemini (the
  personal Pro plan, the Workspace plan): a subscription login in
  Claude Code run unattended, in the Agent SDK and in third-party
  tools; several concurrent sessions on one account; a run on a
  server or in a virtual machine; the usage limits and what happens
  when they are spent?
- **Why it matters:** it decides which ready-made systems come into
  question without paying for tokens, and what may run on a personal
  and what on a work account.
- **What would answer it:** the wording of the providers' terms and
  documentation, primary sources of a vendor on its own product.
- **Where to look:** Anthropic's commercial and consumer terms and
  its usage policy; the Claude Code documentation on login,
  unattended runs and plan limits; the Agent SDK documentation on
  authentication; Google's terms for Gemini, the Gemini CLI and
  Antigravity; the vendors' announcements of changed limits.
- **Disconfirming query:** expected is that a fleet on a consumer
  subscription is limited or forbidden; the query looks for a
  documented case or a wording where the vendor expressly allows
  unattended and concurrent runs on a subscription.
- **Stop rule:** for every plan either a cited wording or an express
  "not found"; otherwise nothing new from a differently worded
  query, a primary source for every perspective of the card, about
  fifteen pages opened. Users' reports of blocked accounts are a
  lead to a primary source, never evidence.

The baseline the note must beat is what the project's two known
notes already hold: that each end user must authenticate with his
own credential and that "Advertised usage limits for Pro and Max
plans assume ordinary, individual usage" (the note of 2026-10-03),
and that `claude -p` without `--bare` rides on the subscription
login while `agy -p` reuses a cached personal login (the note of
2026-10-23). Neither says whether an unattended fleet is allowed,
what a third-party orchestrator may do with the login, how many
sessions may run at once, or what happens at the limit.

## Key findings

**F1. Anthropic documents the unattended use of a subscription
login in Claude Code as a supported case, not as a tolerated one.**
[vendor documentation, primary, read in the page's own text; date of
reading 2026-12-30] The authentication page gives a "long-lived
OAuth token generated by `claude setup-token`. Use this for CI
pipelines and scripts where browser login isn't available"; it is a
"one-year OAuth token" that "authenticates with your Claude
subscription and requires a Pro, Max, Ultra, Team, or Enterprise
plan" (section "Generate a long-lived token") [2]. The same page
says "Renewing early matters most for sessions that run unattended"
[2]. The headless page has a section "Turn off permission prompts in
unattended runs" with `--permission-prompts none` "when nobody is
available to answer permission prompts, for example in a scheduled
job" [3]. Limits of the token: it "can't establish Remote Control
sessions or fetch claude.ai connectors", and bare mode "does not
read `CLAUDE_CODE_OAUTH_TOKEN`" [2].

**F2. The Agent SDK and `claude -p` draw on the plan's limits when
signed in with the plan; that was to change in June 2026 and the
change was paused.** [vendor support article, primary, read through
a summarising fetch that returned the two notices in fragments;
page header dated 2026-10-30] "Update June 15, 2026: We've paused
the previously-announced changes to Claude Agent SDK usage. For now,
nothing has changed: Claude Agent SDK, claude -p, and third-party
app usage still draw from your subscription limits." And of
2026-10-07: "when you're signed in with your Claude plan, the Claude
Agent SDK and claude -p still draw from your subscription limits"
[4]. The headless page names `claude -p` as "using the Agent SDK via
the CLI" [3], so the two are one thing for billing. "For now" is the
vendor's own qualifier.

**F3. A third-party product may not carry the subscription login;
a person may sign in to the unmodified client himself, also where a
platform hosts it.** [vendor documentation, primary, read in the
page's own text] "Anthropic does not permit third-party developers
to offer Claude.ai login into their own applications, or to route
requests through Free, Pro, Max, or Ultra plan credentials on behalf
of their users. Moreover, developers may not collect, store, or
intermediate Claude.ai credentials or session tokens" (section
"Authentication and credential use") [1]. Developers "including
those using the Agent SDK, should use API key authentication" [1];
the SDK overview repeats it: "Unless previously approved, Anthropic
does not allow third party developers to offer claude.ai login or
rate limits for their products, including agents built on the
Claude Agent SDK" [7]. The other side, same section: this does not
"prevent an end user from signing in to the unmodified Claude Code
binary with their own Claude subscription, including where a
platform hosts Claude Code" [1]; a product that preinstalls or runs
Claude Code must leave the binary unmodified and "may not pay for,
resell, or intermediate Claude usage on their end users' behalf"
[1]. The sentence on routing names the consumer plans only; Team
and Enterprise are not in it, and no wording was found that says
what follows for them. Tension to name: [4] speaks of "third-party
app usage" drawing on subscription limits, while [1] and [7] forbid
third-party developers to offer the login; the two fit only if the
third-party app runs the vendor's client under the user's own
sign-in, and that reading is this note's inference, not a quoted
sentence.

**F4. OAuth login is "designed to support ordinary use", and the
advertised limits "assume ordinary, individual usage"; neither term
is defined.** [vendor documentation, primary, in the page's own
text] "OAuth authentication is intended exclusively for purchasers
of Claude Free, Pro, Max, Ultra, Team, and Enterprise subscription
plans and is designed to support ordinary use of Claude Code and
other native Anthropic applications"; "Advertised usage limits for
Pro, Max, and Ultra plans assume ordinary, individual usage of
Claude Code and the Agent SDK"; "Anthropic reserves the right to
take measures to enforce these restrictions and may do so without
prior notice"; for a specific case the page says to contact sales
[1]. This is the wording a round-the-clock fleet would be measured
against, and it is a judgement left to the vendor.

**F5. The consumer terms forbid automated access except where
Anthropic explicitly permits it, and forbid sharing an account.**
[vendor terms, primary, summarised fetch with short quotes;
effective date given as 2025-10-08] Section 3 lists as prohibited,
"Except when you are accessing our Services via an Anthropic API
Key or where we otherwise explicitly permit it", "to access the
Services through automated or non-human means, whether through a
bot, script, or otherwise"; section 2: "You may not share your
Account login information, Anthropic API key, or Account credentials
with anyone else" [5]. F1 and F2 are the explicit permission for
Claude Code and the Agent SDK; nothing found extends it to the
claude.ai web or desktop interface driven by a script. The
commercial terms (Team, Enterprise, API) were read through a
summary that reported no clause on automated access, on seats or on
credential sharing, only "Customer is responsible for all activity
under its account" and a ban on reselling [13].

**F6. Several concurrent sessions on one account are a documented
feature with no stated cap; they spend one shared quota.** [vendor
documentation, primary, Limitations section read in the page's own
text; the feature is a research preview] Agent view: "You can run
several in parallel this way"; "background sessions consume your
subscription usage the same as interactive sessions, so running ten
agents in parallel uses quota roughly ten times as fast as running
one"; "Background sessions don't need any terminal open to keep
working" [8]. No numeric limit on concurrent sessions was found on
any page read. The documentation also describes separate accounts
side by side on one machine through `CLAUDE_CONFIG_DIR`, "such as
work and personal accounts" [2].

**F7. A run on a server or in a virtual machine is foreseen for
Claude Code; the stored login has an end date that use does not
extend.** [vendor documentation, primary, in the page's own text]
On Linux credentials sit in `~/.claude/.credentials.json`; a dev
container may keep them in a volume; a platform may host Claude
Code with the user's own sign-in (F3) [1][2]. "Using Claude Code
doesn't extend the login"; `claude auth status --text` shows
"Sign-in ends"; a `claude -p` run prints a warning on stderr when
the end is under ten days away; after expiry requests fail, or fall
to "Another credential ... billed to its organization" [2].
Background sessions "run on your machine" and "stop if the machine
shuts down" [8]. Anthropic's cloud sessions "always use your
subscription credentials" [2].

**F8. Claude limits: a five-hour and a weekly window on Pro and
Max, weekly only on a verified Ultra account, per-seat on Team;
when spent, the work stops unless usage credits are on.** [vendor
support articles, primary, summarised fetch; pages undated,
"Updated over a week ago" at 2026-12-30] "Pro and Max plans have a
five-hour session limit and a weekly limit. Ultra plans have a
weekly limit, and verified Ultra accounts don't have a five-hour
session limit"; "These limits are shared across Claude and Claude
Code"; at the limit the options are to upgrade, to "Enable usage
credits", billed "at standard API rates", or to "Wait until your
usage limits reset" [6]. Team and seat-based Enterprise: "you can
enable usage credits to allow team members to continue working ...
after reaching their included usage limits"; usage-based Enterprise:
"there are no per-seat usage limits—usage is based on consumption
and billed at API rates" [12], which is tokens under another name.
For a script: a rate limit ends a `claude -p` run with `is_error`
true while `subtype` stays "success", and a stream event field
`usage_limit` with `resets_at` exists while a retry waits for a
reset under `CLAUDE_CODE_RETRY_WATCHDOG` [3]. An API key in the
environment silently moves a run to token billing: in `-p` mode
"the key is always used when present" [2].

**F9. Since 2026-10-07 Max, Ultra and Team carry monthly API
credits, a token allowance beside the plan, not part of it.**
[vendor support article, primary, summarised fetch; undated page,
the change dated 2026-10-07 by [4]] As relayed: Max 100 USD and
Ultra 200 USD a month, Team 20 USD per Standard and 100 USD per
Premium seat pooled and "capped at $500"; "Free, Pro, and
Enterprise plans aren't eligible"; they cover the API, Managed
Agents, and "`claude -p` and the Claude Agent SDK when you run them
yourself with an API key"; when spent, "API requests stop until
your next monthly credits arrive"; the credit announced in June
"isn't available" [9]. They "can't be used in Claude Code or the
Claude apps" as usage credits [6][12].

**F10. Google: the personal Pro plan may run Antigravity unattended
and from another harness, through the unmodified client only; its
OAuth tokens may not leave the official runtime.** [vendor terms,
primary, summarised fetch with short quotes; page undated, so the
wording is dated by the reading, 2026-12-30] Clause 6 of the
Antigravity Additional Terms prohibits "using entitlements or
credentials (such as OAuth tokens)" outside the official runtime,
"modifying or bypassing the Antigravity runtime", "sharing, pooling,
or reselling individual entitlements across multiple users", and
use of the harness as a raw model proxy for an external agent loop;
it permits "running the unmodified Antigravity harness through its
supported interfaces", naming a third-party interface around it,
"calling it as a tool or subagent from another harness", and "using
the Antigravity CLI in headless mode". "Violations may result in
suspension of your Antigravity access with an appeal path"; "This
will have no impact on your broader Google account" [10]. Clause 4
puts the agent's actions and its supervision on the user [10].

**F11. Google's quota: five-hour refresh under a weekly limit on
Pro and Ultra, metered by the agent's work, parallel runs spending
it faster; when spent, requests wait or draw paid credits.** [vendor
documentation, primary, summarised fetch; undated] "Limits correlate
with the amount of work the agent performs per prompt"; "Parallel
and long-running commands consume quota faster than a single chat
turn"; "Baseline rate limits are primarily determined by available
capacity and exist to prevent abuse"; "When overages are turned off,
requests wait until baseline quota refreshes"; with overage on,
"Antigravity draws from your AI credits automatically". "Parallel
background agents, subagents, browser use, scheduled tasks" are
listed as baseline workflows of all personal plans [11]. No figure
for the Pro quota is published on the page.

**F12. The Workspace plan gives no Antigravity allowance and no
Gemini CLI access; the business roads are Gemini Enterprise, a Code
Assist licence or tokens.** [vendor documentation, primary, two
pages, both through a summarising fetch] "standard Google Workspace
subscriptions don't include Antigravity usage or higher individual
rate limits"; teams in Gemini Enterprise and Google Cloud projects
are "Governed by the Google Cloud Terms of Service" [11]. The Gemini
CLI page, last updated 2026-06-18, says the CLI "was replaced by
Antigravity CLI on June 18th, 2026" for unpaid-tier and Google One
users, lists as unsupported "Workspace AI Standard/Plus and AI
Expanded", says Gemini for Workspace plans "do not apply to the API
usage which powers the Gemini CLI", and gives per-user daily request
limits for the licences it still serves: Code Assist Standard 1,500,
Code Assist Enterprise 2,000, Workspace AI Ultra 2,000 [14]. The
same table still shows Google AI Pro at 1,500 and Ultra at 2,000 a
day, against its own banner and against the project's note of
2026-10-23 (F1 there), which has those subscribers moved to
Antigravity; the table is read here as stale for personal plans.
At the limit the page recommends "a pay-as-you-go model" [14].

## Unexpected

The permission is recent and has already been reversed once.
Anthropic announced a move of Agent SDK and `claude -p` usage off
the plan limits, then wrote on 2026-06-15 that the change was
"paused" and that "For now, nothing has changed" [4]. A system
built on a subscription fleet stands on a wording that the vendor
has shown itself ready to change; a lead to follow in the vendor's
changelog, not a conclusion.

The card names Max, Team and Enterprise; the documentation now
names a fourth personal plan, Ultra, above Max, whose verified
accounts have no five-hour limit [2][6]. Its price and what
"verified" means were not read.

The card sets subscription against tokens as two roads; since
2026-10-07 the Max, Ultra and Team plans carry a small token
allowance of their own [9], so an orchestrator that needs API-key
authentication is not wholly outside the subscription. Whether 100
or 200 USD a month carries a fleet is not answered by any page.

The headless page says `--bare` "will become the default for `-p`
in a future release", and bare mode "doesn't use your subscription
login" [3]. If that default lands, a script that rides on the
subscription would have to opt out of it; that is speculation about
a stated intention.

Google's terms and plans pages carry no date [10][11]; the search
results pointed to press reports of November 2026 on a revision of
clause 6 after account suspensions. Those pages were not opened and
are a lead only.

## Not found

- A numeric cap on concurrent sessions per account, for Claude or
  for Antigravity: looked for in [2][3][6][8][11]; none stated.
- The size of any allowance (tokens, messages, hours) for Max,
  Ultra, a Team seat or Google AI Pro: not published on [6][9][11]
  [12]; the project's note of 2026-10-03 found the same.
- A definition of "ordinary, individual usage" or of "ordinary use"
  [1]; no example of what exceeds it.
- Any wording on whether a Team or Enterprise seat may be used by an
  unattended system, a service account or more than one person:
  [12] and [13] are silent as summarised.
- Whether the ban on routing requests through plan credentials
  extends to Team and Enterprise credentials: [1] names only Free,
  Pro, Max and Ultra there.
- The full text of the Claude Code error page on session and weekly
  limits and on `CLAUDE_CODE_RETRY_WATCHDOG`: the page was too long
  for the fetch; only the message table was seen, and nothing from
  it is cited.
- Anthropic's Usage Policy: named by [1] and [5], not opened.
- Limits and terms of Gemini Enterprise for Antigravity
  (`oauth-business`), and whether a Workspace account can sign in to
  the Antigravity CLI at all: not on the pages read.
- A statement by Google on running Antigravity on a server or in a
  virtual machine: none found; the project's note of 2026-10-23 has
  the login cached in the operating system's keyring.
- A dated version of the Antigravity Additional Terms.

## Options

**A. A fleet on the personal subscription, through the vendor's
client.** The orchestrator starts `claude -p`, Agent view sessions
or `agy -p` as processes under the person's own sign-in. Allowed by
the wording found (F1, F2, F6, F10). Costs nothing beyond the plan.
Its limits: one quota shared by all agents and by the person's own
interactive work, of unpublished size; a stop or a wait when it is
spent; the "ordinary, individual usage" judgement; a login that
expires; a rule the vendor paused once.

**B. A ready-made third-party system that signs in with the
subscription itself.** Forbidden on both sides when the product
holds the login or the tokens (F3, F10). A candidate system comes
into question only if it drives the unmodified vendor client as a
subprocess; that is the one test to put to each.

**C. Tokens.** An API key from the Console, or a cloud provider; on
Google an API key or Vertex. No terms question, concurrency bounded
by rate limits and money, the only road for a product offered to
others and for a system that needs API-key authentication. Cost
scales with the fleet; the project's note of 2026-10-03 has the
vendor's own figure that agent teams use about seven times the
tokens of a standard session.

**D. Subscription with paid overflow.** Option A with usage credits
(Claude) or AI credits (Google) switched on, with a spend limit, so
a spent quota does not stop a run (F8, F11). Keeps the fleet alive
at token prices past the allowance; needs a cap set deliberately.

**E. The plan's monthly API credits as a small token budget.** For
the parts that must run on a key (F9). Bounded at 100 to 200 USD a
month on a personal plan and 500 USD on a Team pool; stops when
spent.

**F. The work account.** Team: per-seat limits, usage credits an
owner may enable, API credits pooled; nothing found on unattended
use of a seat. Usage-based Enterprise is billed at API rates in any
case. Google Workspace gives nothing for Antigravity; a company
would need Gemini Enterprise or a Code Assist licence.

## Relevance to this project

Recommendation, this note's own: take as the working assumption
that a control centre for a fleet can run on a subscription only in
the form of option A, an orchestrator that launches the vendors'
own unmodified command-line clients under the person's own sign-in,
with option D or C as the overflow, and judge every ready-made
system first by one question: does it run the vendor's client, or
does it hold the login itself. It rests on F1, F2, F3, F6 and F10.
It is chosen against two readings the card expected: that a
subscription fleet is forbidden outright (the vendors' own pages
say otherwise), and that a subscription is a free replacement for
tokens (no allowance is published, the limits assume one person's
ordinary use, and a fleet spends the quota in proportion to its
size).

Inferences of this note, not found stated: that a third-party
orchestrator spawning `claude -p` is the "third-party app usage" of
[4]; that a continuous multi-agent fleet may be judged as beyond
"ordinary, individual usage"; that a work Team seat should not carry
a personal fleet, since nothing permits it and the customer answers
for all activity under its account [13]. For a case that matters,
[1] itself names the way to certainty: ask the vendor.

What may run where, as far as the wording goes: a personal Claude
plan and a personal Google AI Pro plan may run the person's own
unattended agents through the official clients; a Claude Team seat
has the same technical means (the token requires "a Pro, Max, Ultra,
Team, or Enterprise plan" [2]) and no found wording on unattended
use; a Google Workspace plan carries no agent allowance at all.

Consult when: a ready-made orchestration system is compared and its
way of authenticating must be judged; the choice between
subscription and tokens is costed; a run is to be placed on a
server; a fleet stops and the reason may be the quota or an expired
login; either vendor announces changed limits, since the wording
here is of 2026-12-30 and the Anthropic side changed twice in 2026.

## Sources

1. "Legal and compliance", Claude Code documentation, Anthropic;
   undated, read 2026-12-30;
   https://code.claude.com/docs/en/legal-and-compliance ; primary;
   read in full (the fetch returned the page's own text); original.
2. "Authentication", Claude Code documentation, Anthropic; undated,
   cites client versions up to v2.1.318, read 2026-12-30;
   https://code.claude.com/docs/en/authentication ; primary; read in
   full (page's own text); original.
3. "Run Claude Code programmatically", Claude Code documentation,
   Anthropic; undated, cites client versions up to v2.1.353, read
   2026-12-30; https://code.claude.com/docs/en/headless ; primary;
   read in full (page's own text); original.
4. "Use the Claude Agent SDK with your Claude plan", Claude Help
   Center, Anthropic; page header 2026-10-30 as the fetch relayed
   it, notices dated 2026-06-15 and 2026-10-07 in the text;
   https://support.claude.com/en/articles/15036540-use-the-claude-agent-sdk-with-your-claude-plan
   ; primary; summarised fetch, twice, the notices returned in
   quoted fragments; original.
5. "Consumer Terms of Service", Anthropic; effective 2025-10-08 as
   relayed (stated on the page);
   https://www.anthropic.com/legal/consumer-terms ; primary;
   summarised fetch, sections 2, 3, 4 and 13 in short quotes;
   original.
6. "Use Claude Code with your Pro, Max, or Ultra plan", Claude Help
   Center, Anthropic; undated ("Updated over a week ago" on
   2026-12-30);
   https://support.claude.com/en/articles/11145838-use-claude-code-with-your-pro-max-or-ultra-plan
   ; primary; summarised fetch with quoted sentences; original.
7. "Agent SDK overview", Claude Code documentation, Anthropic;
   undated, read 2026-12-30;
   https://code.claude.com/docs/en/agent-sdk/overview ; primary;
   read in full (page's own text); original.
8. "Agent view", Claude Code documentation, Anthropic; undated,
   version history up to v2.1.337, read 2026-12-30;
   https://code.claude.com/docs/en/agent-view ; primary; partially:
   the first part through a summary with quotes, the Limitations
   section and version history in the page's own text; original.
9. "Monthly API credits for Max, Ultra, and Team plans", Claude Help
   Center, Anthropic; undated ("Updated over a week ago"), the
   change dated 2026-10-07 by [4];
   https://support.claude.com/en/articles/17154008-monthly-api-credits-for-max-ultra-and-team-plans
   ; primary; summarised fetch, the table paraphrased by the
   summary; original.
10. Antigravity Additional Terms of Service, Google; undated;
    https://antigravity.google/docs/terms ; primary; summarised
    fetch, clause 6 in short quotes, other clauses in paraphrase;
    original.
11. "Plans", Antigravity documentation, Google; undated;
    https://antigravity.google/docs/plans ; primary; summarised
    fetch with quoted sentences; original.
12. "Use Claude Code with your Team or Enterprise plan", Claude Help
    Center, Anthropic; undated ("Updated over 3 weeks ago");
    https://support.claude.com/en/articles/11845131-use-claude-code-with-your-team-or-enterprise-plan
    ; primary; summarised fetch with quoted sentences; original.
13. "Commercial Terms of Service", Anthropic; no calendar date
    relayed; https://www.anthropic.com/legal/commercial-terms ;
    primary; summarised fetch, sections A.1, D.2, D.4, D.5, I.3 in
    short quotes; original.
14. "Quota and pricing", Gemini CLI documentation, Google; last
    updated 2026-06-18 (stated on the page);
    https://geminicli.com/docs/resources/quota-and-pricing/ ;
    primary; summarised fetch, the limits as a table made by the
    summary; original.

Known notes of the project built on, read from disk:
`projects/forge/research/2026-10-03-operating-claude-code-for-many-users-in-a-company.md`
and
`projects/forge/research/2026-10-23-calling-another-model-from-the-forge-without-accounts.md`.

## Opened and not used

- "Error reference", Claude Code documentation,
  https://code.claude.com/docs/en/errors : too long for the fetch,
  the sections sought (session limit, retry watchdog, account on
  hold) lay beyond the part returned; nothing cited.

## Search record

Queries, in order: (1) Agent SDK subscription credit, `claude -p`,
Max plan, programmatic usage billing 2026; (2) Help Center "Monthly
API credits" for Max, Ultra and Team; (3) Antigravity terms,
third-party tools, OAuth, subscription quota, automated use, Google
AI Pro; (4) Antigravity plans, quota, Pro, Ultra, Workspace, CLI
rate limits.

Pages opened, fifteen: Claude Code legal and compliance,
authentication, headless, Agent SDK overview, agent view (read on
once to its Limitations section), error reference; the Help Center
articles 15036540 (fetched twice), 17154008, 11145838, 11845131;
Anthropic's consumer terms and commercial terms; Antigravity terms
and plans; the Gemini CLI quota page. Search results not opened and
not cited for content: press and forum pages on the June credit and
on Antigravity suspensions, Google's forum threads on permitted
setups, the Google blog entry on new Antigravity rate limits, the
Anthropic changelog entry of 2026-10-07.

The disconfirming query found what it looked for: express vendor
wording that allows unattended and concurrent runs on a
subscription, for Claude in [2][3][4][8] and for Antigravity in
[10][11], each bound to the vendor's own unmodified client and the
person's own account. It found no wording that allows a fleet
without limit, and none that allows a third-party product to carry
the login.

The run ended on the opening budget of about fifteen pages, with the
stop rule's first part met in the form the card allows: for Max,
Team, Enterprise, the personal Google plan and Workspace there is
either a cited wording or an express "not found" above.
