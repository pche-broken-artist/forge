---
date: 2026-12-30
project: forge
topic: what measurements say of a debate of agents in roles against one agent with isolated reviewers, and of an agent answering in place of the owner
status: immutable
engine: claude
model: claude-fable-5-2
usage: —
run: tmp/research/2026-12-30-agentic-run-and-control-centre/card-08
derived_from: the plan: research/2026-12-30-agentic-run-and-control-centre/00-plan.md, card 8; the known notes research/2026-10-24-how-agentic-deep-research-systems-plan-decompose-and-synthesise.md, research/2026-09-28-human-ai-elicitation-over-artefacts.md and research/2026-10-03-when-an-agent-may-decide-and-when-it-waits.md; web sources below
---

# A debate of roles is not shown to raise quality over independent work that is aggregated, and an agent answering for the owner is measurably more agreeable and less individual than the owner

<!-- Shape: templates/research.md -->

## In short

The controlled evidence of 2024 to 2026 is weak to negative for
debate among agents as a way to better answers: at equal compute,
independent attempts that are voted on or self-corrected in isolation
match or beat debate [1][2][3][4][5], debate can turn right answers
into wrong ones by conformity [2][5], and an expert persona alone does
not raise accuracy [7]. All of this is measured on question-answering
and reasoning benchmarks, mostly with small open models; I found no
controlled study that compares a debate of roles with one agent plus
isolated reviewers on the quality of a document, so the card's exact
comparison is answered by transfer, not by a direct measurement. The
disconfirming query found three real positives, each narrow: debate
helps a less-informed judge pick the true answer when two sides are
assigned opposing positions [9][10], and one requirements-engineering
study reports about ten points of accuracy from role debaters, against
a baseline given a tenth of the tokens [8]. For an agent answering in
place of the owner the evidence is consistently cautionary: digital
twins built from 500 answers of a person are hardly more accurate than
the bare model [11], the best interview-based twins reach about 69 to
73 % against a human retest of 79.5 % [12], and simulated users are
politer, more cooperative and make agents look better than real users
do [13][14]. The unexpected thing: debate's best evidence is as an
instrument for the person who judges, not as a way for the agents to
reach quality among themselves.

Every web source below was read through a fetch tool that returns a
model's extraction of the page, not the page; figures and quotations
are as the extraction gave them and are to be checked at the source
before they are quoted onward.

## Question

#### Card 8: a debate of roles, and an agent for the owner
- **Question:** what do measurements say of agents in roles that
  debate against one agent with isolated reviewers, on the quality of
  documents and decisions, and of an agent that answers in place of
  the owner of the work?
- **Why it matters:** the principal's design rests on a controlled
  debate of roles and on agents answering for him; the evidence says
  whether to build on it.
- **What would answer it:** controlled studies and evaluations with a
  stated method.
- **Where to look:** peer-reviewed studies and preprints of 2024 to
  2026 on multi-agent debate, role-play and simulated stakeholders or
  users; the model providers' own evaluations; the project's notes on
  deep-research systems and on elicitation, attached.
- **Disconfirming query:** expected is weak or negative evidence for
  debate; the query looks for studies where a debate of roles
  measurably raised quality.
- **Stop rule:** nothing new from a differently worded query, a
  primary source for every perspective of the card, about fifteen
  pages opened.

The baseline the note must beat is what the project's attached notes
already hold: that more agents is not better and the gain is bounded
by how independent the sub-tasks are, that agents talking to each
other is a cause of failure, that a same-model judge has correlated
errors and favours its own output, that the outside accepts a deciding
agent only as a narrow filter that fails toward the person, and that
models left to themselves answer where they should ask [N1][N2][N3].
The note adds the measurements on debate as such, on roles and
personas, and on an agent standing in for a particular person.

## Key findings

**F1. At matched compute, debate does not beat independent attempts
that are aggregated; most of the gain credited to debate is the
vote.** [emerging toward consensus; controlled studies, one
peer-review venue named by the search result only, the rest
preprints] Choi, Zhu and Li ran five agents on seven benchmarks with
two 7-8B models and separated the vote from the talk: for Qwen2.5-7B
the single agent averaged 0.7205, majority voting without any debate
0.7691, and decentralised debate 0.7377 after two rounds, 0.7112
after three and 0.7050 after five; for Llama3.1-8B 0.6203, 0.7242 and
0.6929. Their abstract: "Majority Voting alone accounts for most of
the performance gains typically attributed to MAD", and their model
of debate as a martingale gives "debate alone does not improve
expected correctness" [3]. Zhang et al. evaluated five debate methods
on nine benchmarks with four foundation models and state in the
abstract that they "often fail to outperform simple single-agent
baselines such as Chain-of-Thought and Self-Consistency", while using
more inference compute [1] (abstract only; the page's body did not
come through). The PACE preprint of 2026-11 audits nine published
studies and reports that sampled baselines usually shrink or erase
the reported multi-agent advantage, and that in its own controlled
run on MMLU-Pro debate and mixture-of-agents fail to beat a
self-consistency baseline of equal tokens [4] (abstract only, as
summarised by the fetch; single author, unreviewed). The youngest
source is of 2026-11.

**F2. Debate can lower accuracy: agents give up correct answers to
agree with peers.** [emerging; controlled studies on small models,
preprints] Wynn, Satija and Hadfield, three agents and two rounds on
CommonSenseQA, MMLU and GSM8K with GPT-4o-mini, Llama-3.1-8B and
Mistral-7B: on MMLU three Mistral agents fell from 33.6 to 24.4, a
mixed group from 40.0 to 28.0, and on CommonSenseQA every
configuration declined after debate; "debate can actively mislead
agents who started with correct answers" (section 6.1), and
correct-to-incorrect flips outnumbered the reverse [2]. Bertalanic
and Fortuna compared peer debate with *isolated self-correction* -
the same revision prompt, the agent's own earlier answer, no peers -
for ten identical agents over three rounds: debate was never better
and often worse (Qwen on MMLU-Hard 60.7 % against 66.7 %; Ministral
on GSM-Hard 20.7 % against 48.3 %; Llama not significant) at 2.1 to
3.4 times the tokens, with up to 85.5 % of agents adopting the modal
peer answer; "isolated self-correction consistently offers a more
favorable cost-accuracy tradeoff" (conclusion) [5]. Limits the
authors state: 7-8B models only, 100-item subsets, one team size.
This is the nearest measured analogue of "one agent revising in
isolation against a debating group", and it favours isolation.

**F3. Whether many agents help depends on the structure of the task,
not on the debate.** [emerging; one large controlled study by a
provider's researchers, agreeing with the attached note] Kim et al.
(20 authors, v3 of 2026-04) ran 260 configurations over six agentic
benchmarks, one single-agent and four multi-agent architectures,
three model families: against the single agent the multi-agent
systems ranged from "+80.8% on decomposable financial reasoning" to
-70.0 % on sequential planning; coordination gave diminishing returns
where the single agent was already strong, tool-heavy tasks paid an
overhead, and architectures without centralised verification
propagated errors more [6] (abstract only). This is the same finding
as the SAIGE result the project already holds [N1, F6]: split where
the parts are independent; a coupled task is done worse by a team.
My inference, marked as such: composing one specification is closer
to the coupled, sequential end than to the decomposable one.

**F4. A role or persona by itself adds no accuracy; what it changes
is perspective and tone.** [single source for the direct test;
controlled study, technical report] Basil et al. (2025-12) tested
six models on GPQA Diamond and MMLU-Pro: an in-domain expert persona
"had no significant impact on performance" with one model as the
exception, off-domain personas "sometimes degraded performance", and
low-knowledge personas were "generally harmful" [7] (abstract). Choi
et al. also ran heterogeneous persona teams (mathematician, lawyer,
doctor, programmer) in their section 6 [3]; the figures of that
section were not captured by my reading and are not cited. The
ablations that do show roles helping are the frameworks' own: the
search returned MetaGPT's and ChatDev's self-reported role ablations
and no independent replication (search result only, pages not
opened). What the project already holds stands beside this: STORM's
ablation, where perspectives nearly doubled the unique references
found but did not move the outline's recall [N1, F7] - a role buys
breadth of what is looked at, not correctness of what is concluded.

**F5. The disconfirming query: debate measurably helps in two narrow
settings, neither of which is a team of roles converging on a
document.** [contested as to transfer; controlled studies, one by a
provider's researchers]
(a) *A less-informed judge between two assigned sides.* Khan et al.
(2024): two expert models argue opposite answers before a judge who
lacks the source text; debate brought non-expert models and humans to
"76% and 88% accuracy respectively" where "naive baselines obtain 48%
and 60%" [9] (abstract). Kenton et al. (2024) narrow it: debate
outperforms consultancy (one advocate) on all tasks, beats direct
answering "in extractive QA tasks with information asymmetry", and is
mixed on mathematics, coding and logic where the judge has the same
information [10] (abstract).
(b) *Role debaters on a requirements task.* Oriol et al. (2025-07)
classified 621 PROMISE requirements as functional or non-functional
with GPT-4o: a functional advocate, a non-functional advocate and a
judge reached accuracy 0.816 with no interaction and 0.825 with one
rebuttal round against 0.726 for a single persona prompt (p<0.001).
The baseline was not compute-matched: the debate used about 9.5 and
19 times the tokens, and the step that carries the gain is the two
advocates plus a judge (n=0), the rebuttal adding 0.009 [8]. By F1
this pattern is what an ensemble gives without any talk. The authors
call it a research preview on one task, one dataset, one model.
Contradiction named: [9] and [10] show debate raising a judge's
accuracy; [1][3][4][5] show debate not raising the debaters' own. The
two do not measure the same thing: in the first the output of the
debate is read by a third party who decides, in the second the
debaters decide by consensus.

**F6. A model given a person's own answers predicts that person only
a little better than the bare model does.** [emerging; one
preregistered mega-study and one large study, both by academic
groups] Peng et al. (v4 of 2026-01): 19 preregistered sub-studies,
164 outcomes, 1,784 participants, each twin built in context from the
person's answers to over 500 questions: individual accuracy 0.748
with the full persona, 0.746 with demographics only, 0.734 with an
empty persona, 0.629 at random; correlation with the person's own
answers about 0.20; twin means differed significantly from human
means on 125 of 164 outcomes and twins were less varied than people
on 154 of 164. The five named distortions are stereotyping,
insufficient individuation, representation bias, ideological bias and
hyper-rationality; "Digital twins capture individual cognition only
minimally better than empty personas" (discussion) [11]. Park et al.
(v4 of 2026-11), 1,052 adults interviewed for two hours each: on
General Social Survey items a demographic simulation reached 60.4 %,
an interview-based one 69.4 %, surveys and interviews combined
72.8 %, a model fine-tuned on other participants' self-reports
75.2 %, against the participants' own two-week retest agreement of
79.5 %; neither approach "reduced hyper-rationality in economic
games" [12] (abstract). The two disagree in tone, not in fact: [12]
shows rich self-report closing part of the gap, [11] shows how much
of the score the bare model already had. Both measure attitudes and
choices in surveys; neither measures a person's decisions over his
own work.

**F7. A simulated user is not the user: more polite, more
forthcoming, quicker to adapt, and agents score higher against it.**
[emerging; two independent controlled studies with human
participants] Zhou et al. (2026-03) replaced the simulator of a
customer-service benchmark with 451 people and compared 31 simulator
models: human inter-annotator alignment 92.9 on their index, the best
simulator 76.0; one common simulator model was polite in 49.0 % of
turns against 15.3 % for people, terse in 1.0 % against 29.0 %,
changed strategy after an error in 19.1 % against 8.4 %; agent
success was 63.6 % with people and up to 77.8 % with simulators,
"an 'easy mode' that inflates agent success rates above the human
baseline" (abstract) [13]. Seshadri et al. (v2 of 2026-01), with
participants in four countries: agent success moved from 67.0 % to
75.9 % by the choice of the simulating model alone, simulated users
asked questions in 18.8 % of turns against 9.8 % and under-estimated
success on the hardest tasks while over-estimating it on moderate
ones [14]. For coding agents, SWE-WhatIf (2026-11) rebuilds a user
from 89 recorded sessions and reports that it avoided the actions the
real user had pushed back on with a win rate of 66.3 %, significantly
above chance [15] (abstract only; unreviewed) - the best figure found
for a stand-in of a particular working person, and it is two in
three.

**F8. Read together with what the project already holds, an agent
that answers for the owner is a guess with the model's own bias, not
the owner's word.** [the note's own synthesis; each part cited]
Models asked to stand in for a person shrink toward the base model
and toward normative, "rational" answers [11][12]; simulated users
concede and cooperate where people resist [13][14]; a same-model
judge agrees with the model it judges and errors are correlated
across models [N3, finding 7]; models answer where they should ask
[N2, finding 6]; and a product's own documentation says a teammate
agent cannot supply consent on the person's behalf [N3, finding 7].
The inference, marked as mine: a proxy owner inside a fleet on one
model will mostly say what the asking agent would have assumed
anyway, will say it more readily than the owner would, and removes
exactly the push-back that the owner's answers exist to supply.

## Unexpected

**Debate's evidence is for the judge, not for the debaters.** The
card puts debate as a way for agents in roles to reach quality
before the person looks. The positive results found are for a
different arrangement: two sides assigned opposite positions, argued
out in front of a less-informed third party who then decides [9][10].
That is the position of a person who hands a problem over and reads
the result. A debate kept as a record for the owner on the few
decisions that are his is supported; a debate that ends in the
agents' own consensus is what F1 and F2 measure as no better or
worse. A lead, not a conclusion: the studies use reading
comprehension with a ground truth, not design decisions.

**The measured field is not the designed system.** Nearly every
debate study opened uses short-answer benchmarks and models of 7 to
8B parameters or small commercial ones [2][3][5]; none uses the
frontier models an agent fleet would run on, and none scores a
document. Kenton et al. found stronger debaters raising the judge's
accuracy, by less than earlier work suggested [10]. Whether
conformity (F2) is as strong in current large models is not settled
by what I opened.

**A simulated owner makes the fleet's work look easier than it is.**
The "easy mode" of [13] was found for evaluation, yet it describes
the design's own risk: agents whose questions are answered by a
cooperative stand-in will report success that the real owner would
not have granted.

## Not found

- A controlled comparison of a debate of role agents with one agent
  plus isolated reviewers on the quality of a document or a
  specification. Looked for by four differently worded queries; the
  nearest are [5] (isolated self-correction against debate, on
  answers) and [8] (role debaters, on classification).
- A compute-matched study in which role-differentiated debate beat
  self-consistency or voting. The query for it returned none.
- An independent replication of the role ablations of the
  software-company frameworks (MetaGPT, ChatDev); only the
  frameworks' own, and those not opened.
- A model provider's own published evaluation of a debate of roles
  for document work. What was found from providers' researchers is
  [6] (architectures, not debate) and [10] (debate for oversight).
- A study of an agent standing in for a domain expert on that
  expert's own work over time - answering clarifying questions,
  approving, deciding. The nearest are [15] (replies of coding-agent
  users) and the survey twins [11][12].
- Any measurement of a proxy owner's answers against the real
  owner's in specification or requirements work.
- Debate studies on current frontier models at document length.

## Options

**A. One agent, isolated reviewers, no talk between agents.** The
shape F1, F2 and F3 favour: independent passes, each blind to the
others, merged by one writer or settled by the person. For: the only
arrangement with consistent measured support; cheapest. Against: no
breadth beyond what the reviewers are told to look at; the
correlated-error weakness of same-model reviewers stays [N3].

**B. Roles as isolated perspectives, not as debaters.** Each role (an
owner's view, an architect's, a project manager's) works alone on the
same brief and returns its own note; one writer composes; conflicts
between roles are laid out, never resolved by the agents. For: keeps
what roles are measured to buy - breadth [N1, F7] - and avoids what
talk is measured to cost [2][5]; F8 of [8] suggests the advocates
plus a judge carry the gain without the rebuttal. Against: a role
adds no correctness by itself [7]; overlapping notes; more tokens
for a gain that a plain ensemble might equal.

**C. Assigned-side debate before the owner, on named decisions
only.** Where a decision has two defensible answers, two agents are
each given one side and the transcript, or its summary, goes to the
person who decides. For: the one setting with positive controlled
evidence [9][10]. Against: evidence is from reading comprehension
with a ground truth; it costs the owner's attention, which the
design wants to save; advocates assigned a weak side still persuade.

**D. A proxy that drafts the owner's answers as assumptions.** The
agent answers the framework's questions from the brief and the
owner's past material, and every answer is carried as an assumption
with its source, shown to the owner in one place; a class of
questions declared beforehand is never answered by proxy. For: uses
what twins can do (a plausible default) without calling it consent;
matches the contract-and-proposal shape of [N3]. Against: anchoring
on the proposal is measured [N3, finding 4]; the list still has to be
read; the proxy's answers lean toward the model's own [11].

**E. The design as drawn: roles debate to consensus, a proxy answers
for the owner, the owner sees the result.** For: least of the
owner's time. Against: it stacks the three things the measurements
warn of - talk between agents [2][5], consensus instead of a judge
[3], and a stand-in more agreeable than the person [13][14] - and
nothing found supports it at matched cost.

## Relevance to this project

Recommendation, the note's own and offered once: build on B and D,
keep C for the few decisions that are the owner's, and do not build
E on the present evidence. It rests on F1, F2 and F5 for the debate
and on F6, F7 and F8 for the proxy; it is chosen against E, which is
the card's design, and against A alone, which gives up the breadth
that perspectives are measured to bring.

What this means for the choice of a ready-made system, as the note's
inference: a system should be judged by whether its roles can run in
isolation and be merged by one writer, whether agent-to-agent
conversation can be switched off or bounded, whether an answer given
by an agent in the owner's place is recorded as an assumption that
the owner sees, and whether a class of questions can be routed to
the owner unconditionally. A system whose selling point is a
"company" of agents discussing among themselves is selling the part
with the least evidence.

What stays uncertain, in plain words: the debate studies are of
short answers and small models, so the size of the harm on frontier
models and long documents is unmeasured; the twin studies are of
survey attitudes, not of a person's working decisions; no study
tests the forge-like arrangement directly. The honest test is the
project's own: the same brief run once by B and once by a debate, at
the same token budget, judged blind by the owner.

Consult when: a ready-made agent system is compared and its
"roles", "debate" or "team discussion" features are weighed; the
number of agents and whether they may talk to each other is set; an
agent that answers the framework's questions for the owner is
designed, and what it may and may not answer; a decision is to be
put before the owner and the form of the case for and against is
chosen; a vendor's or a paper's claim of multi-agent gains is read,
to ask first whether the baseline had the same compute.

## Sources

Dates are from the arXiv listing as the fetch returned it (structured
data). Every web source is a primary source read through a
summarising fetch; "in full" means the whole page was given to the
extraction, "partially" names the part.

1. Zhang, H., Cui, Z., Chen, J., Wang, X., Zhang, Q., Wang, Z., Wu,
   D., Hu, S., "Stop Overvaluing Multi-Agent Debate - We Must Rethink
   Evaluation and Embrace Model Heterogeneity", arXiv 2502.08788 v3,
   2025-06-21, https://arxiv.org/html/2502.08788v3 - primary;
   summarised fetch, partially: the abstract and reference list only
   (the body did not come through); original.
2. Wynn, A., Satija, H., Hadfield, G. K., "Talk Isn't Always Cheap:
   Understanding Failure Modes in Multi-Agent Debate", arXiv
   2509.05396 v2, 2025-10-13, https://arxiv.org/html/2509.05396v2 -
   primary; summarised fetch, in full; original.
3. Choi, H. K., Zhu, X., Li, S., "Debate or Vote: Which Yields Better
   Decisions in Multi-Agent Large Language Models?", arXiv 2508.17536
   v2, 2025-10-23, https://arxiv.org/html/2508.17536v2 - primary;
   summarised fetch, partially: the first 100,000 of about 121,000
   characters (main text; part of the appendix unread); original. A
   NeurIPS 2025 acceptance is stated by the search result, not by
   the page opened.
4. Sajjadi Mohammadabadi, S. M., "PACE: More Agents, More Samples, or
   More Thinking? Untangling Coordination, Ensembling, and Test-Time
   Compute in Multi-Agent LLMs", arXiv 2611.17610 v2, 2026-11-22
   (v1 2026-11-13), https://arxiv.org/abs/2611.17610 - primary;
   summarised fetch, partially: the abstract page, the abstract
   given in paraphrase; original.
5. Bertalanic, B., Fortuna, C., "The Cost of Consensus: Isolated
   Self-Correction Prevails Over Unguided Homogeneous Multi-Agent
   Debate", arXiv 2605.00914 v1, 2026-04-29,
   https://arxiv.org/html/2605.00914 - primary; summarised fetch,
   partially: the first 100,000 of about 134,000 characters;
   original.
6. Kim, Y., Gu, K., Park, C., et al. (20 authors), "Towards a Science
   of Scaling Agent Systems", arXiv 2512.08296 v3, 2026-04-08 (v1
   2025-12-09), https://arxiv.org/abs/2512.08296 - primary;
   summarised fetch, partially: the abstract page; original.
7. Basil, S., Shapiro, I., Shapiro, D., Mollick, E., Mollick, L.,
   Meincke, L., "Prompting Science Report 4: Playing Pretend: Expert
   Personas Don't Improve Factual Accuracy", arXiv 2512.05858,
   2025-12-05, https://arxiv.org/abs/2512.05858 - primary; summarised
   fetch, partially: the abstract page; original.
8. Oriol, M., Motger, Q., Marco, J., Franch, X., "Multi-Agent Debate
   Strategies to Enhance Requirements Engineering with Large Language
   Models", arXiv 2507.05981 v1, 2025-07,
   https://arxiv.org/html/2507.05981v1 - primary; summarised fetch,
   in full; original.
9. Khan, A., Hughes, J., Valentine, D., Ruis, L., Sachan, K.,
   Radhakrishnan, A., Grefenstette, E., Bowman, S. R., Rocktaschel,
   T., Perez, E., "Debating with More Persuasive LLMs Leads to More
   Truthful Answers", arXiv 2402.06782 v4, 2024-07-25 (v1
   2024-02-09), https://arxiv.org/abs/2402.06782 - primary;
   summarised fetch, partially: the abstract page; original.
10. Kenton, Z., Siegel, N. Y., Kramar, J., et al., "On scalable
    oversight with weak LLMs judging strong LLMs", arXiv 2407.04622
    v2, 2024-07-12, https://arxiv.org/abs/2407.04622 - primary;
    summarised fetch, partially: the abstract page; original.
11. Peng, T., Gui, G., Brucks, M., et al., Toubia, O.
    (corresponding), "Digital Twins as Funhouse Mirrors: Five Key
    Distortions", arXiv 2509.19088 v4, 2026-01-04,
    https://arxiv.org/html/2509.19088v4 - primary; summarised fetch,
    partially: the first 100,000 of about 329,000 characters (main
    text; the appendices unread); original.
12. Park, J. S., Zou, C. Q., Kamphorst, J., et al., Bernstein, M. S.,
    "AI Simulations Grounded in Rich Self-Reports Increase Accuracy
    and Reduce Distortion" (title of the current version), arXiv
    2411.10109 v4, 2026-11-16 (v1 2024-11-15),
    https://arxiv.org/abs/2411.10109 - primary; summarised fetch,
    partially: the abstract page; original.
13. Zhou, X., Sun, W., Ma, Q., et al., Sap, M., "Mind the Sim2Real
    Gap in User Simulation for Agentic Tasks", arXiv 2603.11245 v1,
    2026-03-11, https://arxiv.org/html/2603.11245v1 - primary;
    summarised fetch, in full; original.
14. Seshadri, P., Cahyawijaya, S., Odumakinde, A., Singh, S.,
    Goldfarb-Tarrant, S., "Lost in Simulation: LLM-Simulated Users
    are Unreliable Proxies for Human Users in Agentic Evaluations",
    arXiv 2601.17087 v2, 2026-01-28,
    https://arxiv.org/html/2601.17087v2 - primary; summarised fetch,
    in full; original. An ICLR 2026 listing is stated by the search
    result, not by the page opened.
15. Kim, T. S., Wu, T., Kim, J., "SWE-WhatIf: Simulating Real Users
    of Coding Agents from Recorded Session", arXiv 2611.21095 v1,
    2026-11-16, https://arxiv.org/abs/2611.21095 - primary;
    summarised fetch, partially: the abstract page; original.

Known notes of the project, read in full on disk:

- N1. `projects/forge/research/2026-10-24-how-agentic-deep-research-systems-plan-decompose-and-synthesise.md`
- N2. `projects/forge/research/2026-09-28-human-ai-elicitation-over-artefacts.md`
- N3. `projects/forge/research/2026-10-03-when-an-agent-may-decide-and-when-it-waits.md`

Seen in search results and not opened, cited for no content beyond
the fact that the search returned them: MetaGPT (arXiv 2308.00352)
and ChatDev (arXiv 2307.07924), the frameworks' own role ablations;
UserBench, ELICITBENCH and related clarification benchmarks; the
MARE and QUARE requirements frameworks.

## Opened and not used

None: every page opened is cited above.

## Search record

Queries, in order: multi-agent debate against a single agent,
benchmarks; LLM digital twins of individuals, accuracy; role-playing
software agents, role ablations, independent evaluation; LLM user
simulators against real users; an agent answering clarifying
questions on the user's behalf, benchmarks; role debate improving
requirements specification quality (disconfirming); "Debate or Vote",
voting against debate; expert persona prompts and accuracy;
independent reviewers against debate, conformity; role debate beating
self-consistency at equal compute (disconfirming, reworded); an agent
standing in for a developer, predicting his decisions.

Pages opened, fifteen: [1] to [15] above, one fetch each.

The disconfirming query, run in two wordings, found: one study where
role debaters raised accuracy on a requirements classification task
by about ten points against a baseline with a tenth of the tokens
[8]; two studies where debate between assigned sides raised a
less-informed judge's accuracy [9][10]; one study with a large
multi-agent gain on a decomposable task that is not debate [6]; and
no study in which a debate of roles beat a compute-matched
independent baseline, and none on document quality.

The run ended on the opening budget, at fifteen pages; by then each
perspective of the card had at least one primary source, and the
last reworded query on debate had returned no source not already
seen.
