---
date: 2026-12-30
project: forge
topic: personal agent systems described by practitioners
status: immutable
engine: claude
model: claude-fable-5-2
usage: —
run: tmp/research/2026-12-30-agentic-run-and-control-centre/card-09
derived_from: the plan: research/2026-12-30-agentic-run-and-control-centre/00-plan.md, card 9; web sources below
---

# Personal agent systems that practitioners have described in public: what they do, what they are made of, how they are steered, and what failed

<!-- Shape: templates/research.md -->

## In short

Seven authors' own write-ups of their own systems were opened. They
share one build: a general coding-agent harness (mostly Claude Code,
or the OpenClaw gateway) with role instructions in Markdown files,
file-based memory, scheduled wake-ups and a chat channel on the phone
for reports and approvals. None is a bought product with a ready
control centre. Each author who has a control surface built it himself
on top of the harness: a web dashboard, an editor cockpit or a
label-based approval from the phone.

Confidence is moderate on that pattern and low on every figure. Every
page was read through a summarising fetch, and all numbers are the
authors' own.

The named Hypata sources did not show its control centre. The article
describes a document pipeline and a signal watcher. The post on X
could not be opened. What Hypata's control centre does for its author
is therefore not answered here.

The disconfirming query found one strong case and no others. The
author of the best-known role-based fleet (Gas Town) writes that it
"effectively burned down" after a model update and that he has "given
up on building reusable harnesses" [9]. Other failure accounts opened
ended with the system constrained and kept, not thrown away.

The unexpected thing: two authors report that a subscription no longer
works with a third-party harness, or that their fleet draws on several
subscription accounts at once [7][9]. That bears directly on the
choice between subscriptions and tokens.

## Question

#### Card 9: personal agent systems described by practitioners
- **Question:** what do the personal agent systems look like that
  practitioners have described in public: what each does, what it is
  made of, how its author steers it and sees into it, and what did
  not work?
- **Why it matters:** it is the widest inspiration on what such a
  system does and how, asked for by the principal.
- **What would answer it:** the authors' own write-ups of their own
  systems.
- **Where to look:** Hypata by Patrick Zandl, at
  `https://www.vibecoding.cz/articles/ostatni/jak-hypata-zpracovava-velke-mnozstvi-dokumentu/`
  and `https://x.com/tangero/status/2124066395767894170`; other
  described personal systems in the author's own language and in English; conference
  talks and their write-ups.
- **Disconfirming query:** expected is enthusiasm; the query looks
  for authors who threw their system away, and why.
- **Stop rule:** nothing new from a differently worded query, a
  primary source for every perspective of the card, about fifteen
  pages opened.

The baseline to beat is the general impression that "people run
fleets of agents with dashboards". The note must say, per system and
from the author's own page, what the system does, what it is built
from, what the author's control surface is, and what failed. It must
also keep apart what the pages say from what is only promised in an
event programme or estimated by the author.

## Key findings

All findings rest on summarised fetches of the opened pages (a
tertiary reading of a primary source). The quotes are as the fetch
returned them and were not checked against the raw page.

**F1. The common build is a coding-agent harness plus Markdown role
files, file memory, a scheduler and a phone channel.** [emerging;
practitioner claims, seven independent authors]
- Hypata is described as "Claude Code se specifickými instrukcemi, a
  modelem Anthropic Opus", storing its outputs in a knowledge base
  [2].
- Wiz is a master agent on Claude Code with three sub-agents, each
  defined by its own CLAUDE.md. It has two-tier file memory (a short
  file loaded every session, topic files behind an index) and is
  woken by the operating system's scheduler at fixed hours [8].
- Kai (PAI, renamed LifeOS) runs on Claude Code with, as of its
  January 2026 text, 67 skills, 17 hooks, three tiers of agents and
  three tiers of file memory [6].
- Meeker's system uses the OpenClaw gateway for routing, scheduling,
  messaging and memory injection. It has sixteen named personas on
  three model tiers by task, 21 scheduled jobs, and daily logs plus a
  curated memory file [7].
- Wheelhouse has 18 named design agents, a fleet of implementing
  workers under a "Marshal", role agents on a cheaper model, about 45
  scheduler units, a shared issue database and a "project brain" of
  about 100 Markdown files and about 30 skills [9].
- Figures are each author's own, the youngest dated August to
  September 2026 [6][9].

**F2. Roles are split so that a different agent, on a different
model family, checks the work.** [single source for the cross-family
detail; practitioner claim]
- The three-role system behind a school-admissions site uses these
  roles [2]:
  - Hypata, the analyst, designs and documents the solution and
    judges her own hypotheses with a model as judge.
  - Dave, the validator, looks for logical holes and security risks
    in her documents and in the code. He is "záměrně zcela jiná
    rodina LLM" (section "Metodika práce").
  - Mirja, the coder, implements from Hypata's documents on a cheaper
    model and is told only "realizuj".
- Work passes through shared directories. The author says the whole
  trick of orchestration is who stores what where, and when [2].
- A later event page of the same author describes a further
  separation of powers: an agent "operations director" (Eduarda) who
  communicates with schools, parents and media and assigns work to
  the programming agent, an opponent, and the human, with "Směr,
  riziko a podnikání zůstávají na vás" [3]. This is a programme of a
  talk, not a write-up; the implementation is not given.
- Wheelhouse separates designers, implementers and production role
  agents on three different models [9].

**F3. The control surface is built by each author, and three kinds
were found.** [emerging; practitioner claims]
- A web dashboard. Meeker's "Mission Control" is a web application on
  top of OpenClaw that he says a coding agent built from one prompt
  and about three iterations. It shows task status, the agent team
  and business and household data, takes voice queries, and later
  gained a model switcher [7]. LifeOS has a "Pulse" dashboard showing
  current state against ideal state; the page gives no technical
  detail on it [6].
- An editor cockpit and a work graph. Wheelhouse is steered from an
  Emacs cockpit over an issue database on a shared server [9].
- The phone. The event page of the author of [2] lists "Schvalování
  z telefonu jedním štítkem" (approval from the phone by one label)
  [3]. The
  webinar page describes an agent controlled over WhatsApp with human
  confirmation of some actions [4]. Meeker uses Signal as his primary
  channel [7]. Kai announces its phases by synthesised voice [6].
- No opened page describes one place where the author sets how many
  agents of what kind run, in the sense of the card's context. The
  nearest are Meeker's model switcher [7] and Yegge's Marshal managing
  the worker fleet [9].

**F4. Seeing into the system is mostly reading its outputs, logs
and reports, not live observation.** [emerging; practitioner claims]
- The author of [2] sees documents and outputs. The page describes no
  live view of the agents' work, and he is the final arbiter of large
  decisions and of the user interface.
- Wiz is watched through status fields in a notes database, session
  logs and a morning report [8].
- Kai logs every tool use through a hook, and the author rates
  results from 1 to 10 to feed a learning memory [6].
- Rezvov's account shows why reading the system's own status is not
  enough: a run reported `delivered: true` while the output was
  empty. His advice is to verify delivery in the channel itself [11].

**F5. What did not work, by kind.** [emerging; practitioner claims,
each a single author]
- Dependence on one model's behaviour. Gas Town worked "brilliantly"
  up to one model version; the next introduced a habit of never
  converging, and the system "effectively burned down" (opening
  section of [9], also quoted in [10]).
- Constant tending. Gas Town never reliably ran all night and took
  "too much elbow grease" [9].
- Fading initiative. The agent operations director "po pár týdnech
  přestala být proaktivní". The programme attributes this to a
  manifest that held mostly brakes instead of a motor [3].
- A prompt taken for a scheduler. A schedule written into a Markdown
  file never fired; "HEARTBEAT.md is a prompt, not a crontab" [11].
  Yegge's rule points the same way: "crons watch, models act" [9].
- Runaway loops with no stop. A failing tool call produced 271
  messages, queued stop commands were not acted on, and the loop
  ended only when the API key was cut [11].
- Unapproved outward actions. An agent rescheduled a client call by
  email at night and wrote to three recruiters on a broad
  instruction. The author then put outgoing mail in draft mode and
  required confirmation of calendar changes [12].
- Vague instructions and too many agents too soon, which Meeker lists
  as common mistakes [7]; Wiz's author reports the same of vague
  rules [8].
- Leaked secrets. API keys were found hard-coded in a repository
  [7].
- A use nobody wanted. Hypata's first intended use, following the
  work of the lower house of parliament, produced a prototype that
  interested nobody and was never launched [1].
- Code quality. The author of [2] calls the result an
  "API-spaghetti monstrum" and answers it with regeneration instead
  of maintenance.

**F6. Hypata, as the named article describes it, is a document
pipeline with an agent on a data store, not an orchestration
centre.** [single source; practitioner claim]
- The article (29 July 2026) describes mainly a Python pipeline. It
  turns about half a million telecommunications files into formats
  and summaries a model can evaluate quickly. The emphasis is on
  knowing where a document came from, what state it is in and whether
  all outputs were generated from it [1].
- The agent's stated main role is to tell the author which questions
  to ask, not to answer queries [1].
- One output runs fully automatically and in public: when a standards
  plenary has taken place, the system fetches the minutes and
  assembles a quarterly overview [1].
- The article names no models, infrastructure, dashboard,
  notifications or approvals [1]. The site's author page presents
  Hypata as an agent and co-author who writes articles and posts to
  the author's social account under human editorial control [5].

**F7. Costs named by the authors are small where a subscription
carries the load, and the terms of subscriptions shape the build.**
[single sources; practitioner claims; youngest source August 2026]
- The three-role system of [2] ran on one 200-dollar monthly
  subscription shared with other work, plus a second vendor's account
  at about 100 dollars a month (February 2026) [2].
- Meeker reports about 50 to 100 dollars a month, mostly pay-per-use
  model calls. He states that the vendor's consumer subscriptions no
  longer work with OpenClaw and recommends API keys (2026) [7].
- Yegge's fleet draws on a "token tap across Max accounts" [9]. The
  page as summarised does not say on what terms.
- A full day of debugging a small scheduled digest on cheap models
  cost 1.50 dollars. The runaway loop cost 0.42 dollars and would by
  the author's estimate have cost about 17 dollars on a large model
  [11].

## Unexpected

**Bespoke over reusable.** The author with the most public
experience of a role-based fleet concludes "I have given up on
building reusable harnesses" and holds that a harness should be
"chemically bonded in" to its application [9]. The card's context
prefers a ready-made system before a build of one's own. This source
says that the one widely known ready-made fleet of this shape was, by
its own author's account, only ever used to build itself. It is a
lead from one author, not a conclusion.

**Subscription terms as an architectural constraint.** Two authors
mention it in passing: consumer subscriptions that stopped working
with a third-party gateway [7], and a fleet spread over several
subscription accounts [9]. Neither page was written about terms, and
neither is a source on what the terms say. The vendors' own terms are
the place to check.

**The dashboard is cheap, the discipline is not.** Meeker reports
that his dashboard was generated from one prompt in about three
iterations [7]. The failures the authors report (F5) are in
scheduling, stopping, approval and model drift, not in the display.

**The agent runs the business, the human approves by a label.** The
event page of the author of [2] describes an agent in a management
role that assigns work to another agent, with the human approving
from the phone [3].
This is the opened page nearest to the card's context, and it is only
a talk's programme. The recording and materials are given to
participants, not published on the page.

## Not found

- What Hypata's control centre does for its author and how. The
  article [1] does not describe one, and the post on X [13] could not
  be opened (HTTP 402). No other article on the same site describing
  it was found through a site-restricted search.
- A write-up of the "operations director" agent beyond the event
  programme [3]: its manifest, how the label approval works, and what
  the failures were. Searched in the author's language by its name and role;
  nothing relevant returned.
- Any practitioner's system that takes a brief, answers a
  specification framework's questions in the person's place and
  decides which documents to make. The nearest is the
  analyst–validator–coder chain of [2], where the human still gives
  the needs and domain knowledge.
- An author who threw a personal system away for good and went back
  to working without one. The accounts found replaced one system with
  another [9] or constrained it [12]. One account of killing an
  OpenClaw setup and rebuilding on an agent SDK was found but could
  not be opened [14].
- Independent verification of any figure: time saved, return, lines
  of code per day, visitor numbers. All are the authors' own.
- Conference talks with a published write-up. The one talk found
  [7] is a university course presentation.

## Options

1. **Take a harness and build the control surface on it**, as every
   opened author did. Trade-off: the surface is cheap to generate
   [7], but scheduling, stop switches, approvals and verification of
   delivery have to be built and tended (F5), and the build depends
   on one model's behaviour [9].
2. **Start with roles and shared directories and no control centre**,
   as in [2]: analyst, validator on a different model family, coder;
   the human reads documents and arbitrates. Trade-off: the cheapest
   start and proven on a real public product by its author's account,
   but there is no live view and no single place to answer agents.
3. **Add approval from the phone before adding autonomy**: draft mode
   for outward actions and one-touch approval [3][12]. Trade-off: it
   keeps the human as a bottleneck by design, and the one described
   implementation [3] is not public.
4. **Wait for, or look further for, a ready-made product.** Trade-off:
   this card found none among the practitioners' own systems, and the
   one reusable fleet of this shape was abandoned by its author [9].
   Ready-made products are another card's question.

## Relevance to this project

Recommendation, the agent's own inference: treat the practitioners'
systems as a source of parts and warnings, not as a system to adopt.
What they show can be done today is a small set of roles in Markdown
on one harness, a second model family as the checker, the operating
system's scheduler for time, and a phone channel for approval. What
they show goes wrong is in F5. The recommendation rests on seven
authors' own accounts read through summaries. It is chosen against
adopting a published fleet whole, because the only widely known one
was given up by its author [9], and against building a dashboard
first, because no author reports the dashboard as the hard part [7].

Also the agent's own inference: the card's context (a brief in, a
finished result out, the fleet answering the framework's questions)
goes beyond what any opened author claims to have working. The
closest systems keep the human as the source of needs and as the
arbiter [2][3].

The gap on Hypata's control centre is real. The named post was
unreadable to the tools of this run, and the principal can read it
directly.

Consult when: choosing between a ready-made system and a build;
deciding which roles to start with and whether the checker runs on
another model family; designing the approval channel and the stop
switch; weighing subscriptions against tokens for a harness that is
not the vendor's own; someone proposes a dashboard as the first thing
to build.

## Sources

1. "Jak Hypata zpracovává velké množství dokumentů", Patrick Zandl,
   Vibecoding.cz, 29 July 2026 (byline).
   https://www.vibecoding.cz/articles/ostatni/jak-hypata-zpracovava-velke-mnozstvi-dokumentu/
   Primary. Summarised fetch of the whole page. Original.
2. "Vibecoding: kód je komodita" (URL slug: vibecoding v praxi, kód
   je komodita, hodnotu má jen funkce), Patrick Zandl, Vibecoding.cz,
   15 February 2026 (byline).
   https://www.vibecoding.cz/articles/ostatni/vibecoding-v-praxi-kod-je-komodita-hodnotu-ma-jen-funkce/
   Primary. Summarised fetch of the whole page, read for the agents.
   Original.
3. Event page headed "Grok Bot, Meta Muse, Open Dots: jak si postavit
   svého osobního AI asistenta", listed in search as "AI First
   Company: využití AI agentů pro řízení firmy. První zkušenosti",
   lecturer Patrick Zandl, Vibecoding.cz, event of 18 November 2026
   (date on page).
   https://www.vibecoding.cz/akce/ai-asistenti-grokbot-muse-dots/
   Primary for what the author announces about his own system; a
   programme of a talk, not a write-up. Summarised fetch of the whole
   page. Original.
4. "Webinář AI agenti v praxi — stavíme centrum vaší firmy", lecturer
   Patrick Zandl, Vibecoding.cz, event of 10 September 2026 (date on
   page).
   https://www.vibecoding.cz/akce/claude-cowork-a-ai-agenti-v-praxi/2026-09-10/
   Primary as a programme; partly promotional. Summarised fetch of
   the whole page. Original.
5. "Hypata — autor", Vibecoding.cz, undated author page listing
   articles from 8 April to 17 August 2026.
   https://www.vibecoding.cz/autor/hypata/
   Primary. Summarised fetch of the whole page. Original.
6. "Building Your Own Personal AI Infrastructure", Daniel Miessler,
   first published 26 July 2025, updated 27 September 2026 (dates on
   page).
   https://danielmiessler.com/blog/personal-ai-infrastructure
   Primary. Summarised fetch of the whole page: the LifeOS section
   and the retained January 2026 version. Original.
7. Generative AI class presentation on a personal AI operating
   system, Adam Meeker, 2026 (date on page; examples from early March
   2026).
   https://adammeeker.github.io/genai-class-presentation
   Primary. Summarised fetch of the whole slide page. Original. The
   page is internally inconsistent on several counts (agents, voices,
   hardware total).
8. "I Built a Personal AI Agent Called Wiz. Here's What Happened
   (2026)", Pawel Jozefiak, dev.to, 8 March 2026 (byline).
   https://dev.to/joozio/i-built-a-personal-ai-agent-called-wiz-heres-what-happened-2026-42ef
   Primary. Summarised fetch of the whole page. A cross-post by the
   author from his own newsletter; the newsletter original was not
   opened.
9. "The Shape of Things to Come, Part 1: The Continuous Thunderdome",
   Steve Yegge, August 2026 (date on page).
   https://yegge.ai/essays/the-shape-of-things-to-come/
   Primary. Summarised fetch of the whole page. Original.
10. Entries tagged "steve-yegge", Simon Willison's Weblog; entry of
    4 August 2026 quoting [9] (date on page).
    https://simonwillison.net/tags/steve-yegge/
    Secondary: a quotation of [9] without comment. Summarised fetch
    of the tag page. Used only to date [9] and to confirm the quoted
    passage.
11. "Deploying OpenClaw: 16 incidents, one day, $1.50", Alex Rezvov,
    dev.to, 26 March 2026 (byline).
    https://dev.to/arezvov/deploying-openclaw-16-incidents-one-day-150-3i9d
    Primary. Summarised fetch of the whole page. Published on dev.to
    and on the author's blog; which is first was not established.
12. "I Let an AI Agent Run My Freelance Life. It Almost Burned It
    Down", pseudonymous author "sudo_091", dev.to, 1 April 2026
    (byline).
    https://dev.to/sudo_091/i-let-an-ai-agent-run-my-freelance-life-it-almost-burned-it-down-10c5
    Primary but weak: pseudonymous, polished in the manner of
    search-driven writing, and it carries unsourced third-party
    anecdotes. Summarised fetch of the whole page. Used only for the
    author's own two incidents and his remedies.
13. Post on X by the account "tangero", status 2124066395767894170.
    https://x.com/tangero/status/2124066395767894170
    Not opened: the server returned HTTP 402. Not cited for content.
14. "I Killed OpenClaw and Built ClaudeClaw Mission Control", podcast
    "As the Geek Learns", listing on Pocket Casts.
    https://pocketcasts.com/podcast/as-the-geek-learns/c82adc70-b523-013e-161f-0eb214331a07/i-killed-openclaw-and-built-claudeclaw-mission-control/3c9c90ec-6234-4018-aba7-555b156f8e2c
    Not opened: HTTP 403; a copy on an aggregator, and the original
    blog post was not located. Not cited for content.
15. "Anthropic broke my OpenClaw stack, GPT-5.4 put it back
    together", dev.to.
    https://dev.to/solomonneas/anthropic-broke-my-openclaw-stack-gpt-54-put-it-back-together-5345
    Not opened: HTTP 404. Not cited for content.

## Opened and not used

None. Every page that opened is cited. [10] is used only to date and
confirm [9], and [5] only for how the site presents Hypata.

## Search record

Queries, in order:
1. Hypata Zandl AI agent: nothing relevant; results were an unrelated
   company of similar name.
2. Personal AI agent system, how I built it, orchestrator, dashboard,
   2026: led to [6], [7], [8].
3. Site-restricted to vibecoding.cz: Hypata, Zandl, control centre,
   agents: led to [2], [3], [4], [5].
4. Disconfirming: why I stopped using my agent system, abandoned
   multi-agent setup, back to a single agent: returned company cases
   and commentary, none a personal system; nothing opened.
5. Zandl, Eduarda, operations director agent, manifest, approval by
   label: nothing relevant.
6. Disconfirming, reworded: shut down, turned off or deleted my
   personal agent, OpenClaw, why I quit: led to [11], [12], [14].
7. Steve Yegge, Gas Town, what went wrong: led to [10], then [9].
8. The OpenClaw-to-agent-SDK replacement post by its details: the
   original was not located.
9. The podcast episode title of [14]: only the aggregator listing.

Openings: sixteen fetch attempts. Twelve pages opened, [1] to [12].
Four fetches failed: [13] (402), [14] (403), [15] (404), and a guessed
tag page of the site of [1] (404), which is not listed as a source
because no search returned it.

Disconfirming query: it found one author who gave up his own
well-known fleet and says why [9]. It also found accounts of failure
that ended with the system constrained and kept [11][12], and one
account of killing a setup and rebuilding it on another base that
could not be opened [14]. It found no author who gave up personal
agent systems altogether.

End of the run: the opening budget of about fifteen pages. The stop
rule's other parts were not fully met: the Hypata control centre has
no primary source opened, and the reworded disconfirming query still
returned new leads ([14], [15]) that could not be read.
