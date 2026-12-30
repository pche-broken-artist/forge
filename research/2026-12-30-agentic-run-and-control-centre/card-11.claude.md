---
date: 2026-12-30
project: forge
topic: what a run of an agent fleet on one's own machines needs (isolation, hardware, local models, security)
status: immutable
engine: claude
model: claude-fable-5-2
usage: —
run: tmp/research/2026-12-30-agentic-run-and-control-centre/card-11
derived_from: the plan: research/2026-12-30-agentic-run-and-control-centre/00-plan.md, card 11; the known note research/2026-10-03-operating-claude-code-for-many-users-in-a-company.md; web sources below
---

# A run on one's own machines needs an isolation boundary around the whole agent process, little hardware while the models are remote, and local models only as a supplement

<!-- Shape: templates/research.md -->

## In short

With cloud models, the agents themselves are light: the vendor's
stated requirement for the coding agent is 4 GB of RAM and an x64 or
ARM64 processor on a mainstream Linux, macOS or Windows [4]. What
decides the host is isolation, not compute. The vendor's
documentation says an unattended session with permission prompts
switched off must run inside a container, a virtual machine or the
vendor's sandbox runtime as a non-root user, and that the built-in
shell sandbox alone is not enough [1]. Network egress allowlisting
and keeping credentials outside the boundary are the two controls
that the vendor's guidance and an independent practitioner source
both point to [2][5][11]. A NAS that runs containers or virtual
machines can in principle carry this, but no source read sizes it
for a fleet, and microVM sandboxes need hardware virtualization
(KVM) and a specific supported distribution [7][12]. Local models:
the disconfirming query found real evidence against replacement
(models that fit one consumer machine trail the frontier by about
11 months on a composite index, a gap that is widening, and the
harness vendor does not support non-Claude models at all [3][8]),
and one practitioner report that 30B-class local models are usable
for everyday coding at about 40 tokens a second [10]. The
expectation "local models supplement" stands; nothing read tested
local models on multi-role specification work of this kind. The
unexpected find: the harness vendor's own gateway page says routing
its agent to non-Claude models is unsupported [3], so a GPU machine
serves a different harness or accepts an unsupported configuration.
Seven of the twelve sources were read through a summarising fetch;
the findings resting on them say so.

## Question

**Card 11: running it on one's own machines.**

- **Question:** what does a run on one's own machines need: the
  isolation of agents that hold full permissions, what the machine
  must carry (a NAS, a workstation, a bought server), local models
  on a GPU machine as a replacement or a supplement, and security?
- **Why it matters:** it decides which of the principal's machines
  can host the fleet and whether a server is to be bought.
- **What would answer it:** the vendors' documentation of
  sandboxing and the documentation of local model runtimes, with
  security guidance.
- **Where to look:** the documentation of sandboxes and containers
  for coding agents; the documentation of local runtimes and of
  agent harnesses on local models; security guidance on unattended
  agents.
- **Disconfirming query:** expected is that local models
  supplement; the query looks for evidence that local models do not
  suffice for agentic work of this kind.
- **Stop rule:** nothing new from a differently worded query, a
  primary source for every perspective of the card, about fifteen
  pages opened.

The machine classes in question: a consumer or small-business NAS
that runs containers or virtual machines; a desktop workstation; a
desktop GPU machine of the class sold for local AI work; a server
bought for the purpose.

The baseline the note must beat is the project's known note of
2026-10-03 on operating Claude Code in a company. It already holds
that the security model is a permission system plus an optional
OS-level shell sandbox, that the vendor advises virtual machines
for untrusted content, that credentials sit in a mode 0600 file on
Linux, and that sandbox keys can be enforced by managed settings.
It says nothing on which isolation suffices for unattended runs,
on what a host must carry, on local models, or on credential
placement for a fleet. This note adds those and repeats none of
the rest.

## Key findings

**F1. An unattended session with prompts switched off must run
inside a container, a VM or the sandbox runtime; the built-in shell
sandbox alone is not sufficient.** [vendor documentation, primary,
read in full] The comparison page lists six approaches: sandboxed
Bash tool, sandbox runtime, dev container, custom container,
virtual machine, cloud sessions. Its instruction is "Always run
`--dangerously-skip-permissions` sessions inside a container, a VM,
or the sandbox runtime" (section "How isolation relates to
permission modes"), run as a non-root user, because the agent
refuses that flag as root. Of the shell sandbox it says it "is not
sufficient for fully unattended runs in either mode", since file
tools, MCP servers and hooks run on the host outside it. Under the
classifier-based auto mode an isolation boundary "is not required
the way it is" for the bypass flag, but is still recommended as
defence in depth [1].

**F2. No isolation approach stops data leaving through an allowed
network path, and none changes what goes to the model provider.**
[vendor documentation, primary, read in full] "With any approach, a
session that can reach the network can leak data Claude can read"
and "Isolation also does not change what is sent to the model"
(warning under the comparison table) [1]. The dev container page
adds that with the bypass flag a container does "not prevent a
malicious project from exfiltrating anything accessible inside the
container", the agent's own credentials in `~/.claude` included,
and that the bind-mounted workspace is modified directly on the
host [5]. An independent practitioner source names the same
structure: private data, untrusted content and outward
communication together are the dangerous combination, and "we
still don't know how to 100% reliably prevent this" [11, summarised
fetch, dated 2025-06-16]. The two agree from different sides; [2]
cites [11] as further reading, so the agreement is not fully
independent.

**F3. The isolation technologies trade strength against overhead,
and the strongest ones need kernel or hypervisor features of the
host.** [vendor documentation, primary, read in full] The secure
deployment guide's table rates the sandbox runtime "Good (secure
defaults)" with very low overhead, Docker containers "Setup
dependent", gVisor and VMs "Excellent (with correct setup)" with
medium to high overhead. Sandbox runtime and plain containers share
the host kernel: "A kernel vulnerability could theoretically enable
escape". gVisor's cost is concentrated in file I/O ("Up to 10-200×
slower for heavy open/close patterns"), which is what agents that
read and write many files do. The guide gives a hardened container
invocation (all capabilities dropped, read-only root, no network,
non-root user, memory, CPU and process limits, a proxy socket
mounted in) [2]. The sandbox runtime is "a beta research preview"
whose configuration format may change, and on Linux its deny list
is built once at launch and does not cover what the session creates
later [1].

**F4. Credentials belong outside the boundary, behind a proxy that
injects them and allowlists destinations.** [vendor documentation,
primary, read in full] "The recommended approach is to run a proxy
outside the agent's security boundary that injects credentials into
outgoing requests"; the same proxy enforces the endpoint allowlist
and logs requests. The guide lists files not to mount even
read-only (`.env`, git credentials, cloud and registry tokens,
private keys) and warns that a domain allowlist by hostname without
TLS inspection can be bypassed by domain fronting [2]. The dev
container page says to avoid mounting host secrets and to "prefer
repository-scoped or short-lived tokens" [5]. A long-lived
subscription token can be placed in a container as an environment
variable (`CLAUDE_CODE_OAUTH_TOKEN` from `claude setup-token`) [5];
whether a subscription's terms allow an unattended fleet on such a
token was not examined here and belongs to another card.

**F5. With remote models the host requirement of the agent is
small; nothing read sizes a fleet.** [vendor documentation,
primary, read in full] Stated requirements: "4 GB+ RAM, x64 or
ARM64 processor", Ubuntu 20.04+, Debian 10+, Alpine 3.19+, macOS
13+, Windows 10 1809+, with an internet connection required. The
shell sandbox is not supported on native Windows or WSL 1 [4][1].
The requirement is stated per installation, not per concurrent
session; no page read gives memory or CPU per session or for N
parallel agents. A separate caution for storage-centred machines:
the agent's executable should sit on local disk, because a binary
on network storage that becomes unreadable mid-session crashes the
session [4].

**F6. MicroVM sandboxes need hardware virtualization and a narrow
set of supported systems, which excludes some hosts.** [vendor
documentation, primary, summarised fetch] One container vendor's
agent sandbox product runs each agent in a microVM and supports
local sandboxes on macOS 14+ on Apple silicon, Windows 11 on x64,
and "Ubuntu 24.04 or later" on x64 or ARM64 with KVM enabled and
the user in the `kvm` group; inside a VM the environment "must
support nested virtualization" [7]. The agent vendor's page names
this product as a way to run the agent in a microVM [1].

**F7. A NAS can host virtual machines under stated limits, but the
specification read says nothing that qualifies it for agents.**
[vendor documentation of one NAS vendor as an example of the
class, primary, summarised fetch] The VM package of one NAS vendor
runs only on units "with more than 2 GB of memory", stores VM data
only on Btrfs volumes, and leaves maximum vCPU and RAM to the model;
the supported-model list is a separate page not opened [12]. The
page states no CPU virtualization requirement and nothing about
nested virtualization. That a VM on such a NAS could carry the
agent (4 GB+ for the agent per [4], more than the 2 GB floor) is
this note's inference, not a source's statement.

**F8. The local runtime documents a working connection to the
coding agent, with a context floor and stated limits.** [vendor
documentation, primary, summarised fetch] The runtime exposes an
Anthropic-compatible endpoint; the agent is pointed at it with
`ANTHROPIC_BASE_URL=http://localhost:11434` and a placeholder
token, or with a one-line launcher that also works
non-interactively. For local models the page asks for a model that
supports tools and a context window of 64k or higher; the summary
relays that "basic chat and file edits work with compatible
models" and that autonomous operation needs permission rules or
the bypass flag "in an isolated environment" [6]. A GPU vendor's
playbook for the same pairing uses a 27B model and says the
runtime's default context is 4096 tokens, to be raised to 64K, and
up to 198K for large codebases, at the cost of memory [9,
summarised fetch, undated]. Conflict, not resolved: a search
result (page not opened) states the runtime's default context
depends on detected GPU memory, and another (not opened) gives 32K
as the runtime's own minimum; only the 64k figure is from a page
opened [6].

**F9. The agent's vendor does not support non-Claude models behind
it.** [vendor documentation, primary, read in full] "Anthropic
doesn't endorse, maintain, or audit third-party gateway products,
and doesn't support routing Claude Code to non-Claude models
through any gateway" (gateway page, second paragraph after the
note). The same page warns that a gateway which does not forward
new capabilities "breaks the corresponding features" [3]. So the
connection of F8 is documented by the runtime's vendor and
unsupported by the harness's vendor; both statements are true at
once.

**F10. Models small enough for one consumer machine trail the
frontier by about 11 months on a composite index, and the gap is
widening; on agentic coding benchmarks the lag is shorter.**
[independent research organisation, primary, summarised fetch;
figures as of the 2026-12-21 refit, published 2026-12-22] Open
models under 40B parameters "took 11.2 months on average to match
frontier models' capabilities" (90% interval 9.8 to 12.2), the gap
moving from 6.3 months in January 2024 to 16.2 months in December
2026. On two agentic coding benchmarks the lag is about five to
seven months, stated as a lower bound because several frontier
models lack published scores; on offline factual recall it is
about 28.5 months. Caveats the page states: one roughly one-hour
coding task for speed, quantization tested in three comparisons
only [8]. The largest open-weight models, which need datacentre
hardware, lagged by "an average of four months" since January 2026
[13, summarised fetch, dated 2026-05-29]. The two figures measure
different model sizes and do not conflict.

**F11. One practitioner reports 30B-class local models as usable
for everyday coding in agent harnesses.** [single source,
practitioner claim, summarised fetch, dated 2026-06-26] A machine
learning author ran local open-weight models in three coding
harnesses and calls 30B-class mixture-of-experts models a "nice
sweet spot" that "can solve challenging problems", at "roughly 40
tok/sec on a Mac or DGX Spark", with one harness using "2x as many
tokens" as another. Task success rates are in a chart image the
fetch did not read, the sample is five tasks, and the page is a
summary of a longer piece not opened [10]. It tests coding tasks,
not research, specification or review roles.

## Unexpected

The card frames local models as "a replacement or a supplement"
for the fleet. [3] says the harness the project already runs on is
not supported with non-Claude models at all. The question as put
is still answered (F8 to F11), but it has a third branch the card
does not name: local models reached through a different harness
than the one the forge is written for, which is a porting question
before it is a hardware question.

The sandbox runtime wraps the whole agent process without Docker
and is rated by its vendor as good with very low overhead [1][2].
For a host where Docker or KVM is awkward this is a lead: it needs
only bubblewrap, socat and ripgrep on Linux. It is a beta research
preview, and whether bubblewrap runs on a given NAS kernel was not
found.

The small-model gap on agentic coding (five to seven months) is
much shorter than on factual recall (about 28.5 months) [8]. For
roles that rest on recall without web access, a local model is
weaker than its coding score suggests; with web research in the
loop this may matter less. The second sentence is speculation.

## Not found

- No source sizing a host for N concurrent agents: memory, CPU or
  disk per session. Looked for in the agent's setup page [4] and
  the two isolation pages [1][2].
- No vendor statement that a NAS-class machine is or is not suited
  to hosting coding agents; no data on bubblewrap, gVisor or KVM
  availability on NAS operating systems. One NAS specification
  page was read [12]; the supported-model list was not opened.
- No measurement of local models on multi-role agent work
  (research, answering specification questions, review). Every
  capability source read measures coding or general benchmarks
  [8][10][13].
- No throughput figure for several agents sharing one local GPU
  machine. The 40 tokens a second of [10] is a single stream.
- No memory requirement for a 27B to 35B model at a 64k or larger
  context from a page opened; [9] says only that context raises
  memory use.
- No independent audit of any of the sandboxes named; strength
  ratings in [2] are the vendor's own.
- Whether a consumer subscription may be used for an unattended
  fleet on one's own machine: not looked for here, another card's
  question.
- The security standards body pages (OWASP) named as further
  reading in [2] were not opened.

## Options

**A. Remote models, agents in containers on an existing always-on
machine.** One container per agent, non-root, hardened as in [2],
with an egress allowlist and a credential proxy on the host.
Cheapest in hardware (F5). Its limits: a shared kernel (F3), a
bind-mounted workspace that is written on the host (F2), and
upkeep of the allowlist. Suits a workstation or a NAS that runs
containers, if the NAS has the memory.

**B. Remote models, agents in a dedicated VM or microVMs.** One VM
for the fleet, or a microVM per agent [7]. Strongest separation
from the host and its data (F3), which matters most on a machine
that also holds private files. Its costs: KVM or nested
virtualization and a supported distribution (F6), more memory, and
on a NAS the limits of F7.

**C. A bought server or a workstation as a dedicated agent host.**
Runs A or B with nothing else of value on the machine, so that the
boundary protects little that matters. The sources give no reason
to buy for compute while models are remote (F5); the reason would
be separation and always-on operation. That reasoning is this
note's own.

**D. The GPU machine as a local model server for chosen roles.** A
runtime with an Anthropic-compatible endpoint [6], a 30B-class
model at 64k context or more, used for roles where the lag of F10
is tolerable and tokens are many. Its costs: unsupported by the
harness vendor (F9), a capability gap that is widening (F10), one
stream's speed shared among agents, and no evidence for non-coding
roles (Not found).

**E. Cloud sessions of the vendor instead of own machines.** A
managed VM with an egress proxy and a credential proxy already in
place [1]. Named because the page offers it as the zero-setup row;
it needs a subscription and is outside the card's "own machines".

## Relevance to this project

Recommendation, this note's own inference from F1 to F11: host the
fleet on remote models inside a boundary that holds the whole agent
process (option A or B), on a machine that does not also hold
private data in reach of the agents, and treat the GPU machine as a
supplement for selected roles (option D) only after a trial of the
forge's own operations on it. It rests on three things: the
vendor's flat instruction for unattended runs (F1), the statement
that no boundary stops leakage over an allowed network path (F2),
which makes what is mounted and which domains are open the real
decisions, and the measured and widening lag of small models (F10)
together with the lack of vendor support (F9).

It is chosen against two alternatives. Against buying a server for
compute: no source read shows the agents needing it while models
are remote (F5), so a purchase is justified by separation and
uptime, not by performance, and that case was not costed here.
Against local models as the fleet's replacement: the evidence found
is one favourable practitioner report on coding (F11) against a
composite lag of about 11 months (F10) and no test of the roles the
fleet needs; the forge's reviewers are worth their judgement, which
is where a weaker model fails silently (the known note of
2026-10-03, section 4, makes the same point for cheaper cloud
models).

What stays open and decides the machine: the memory a fleet of the
intended size needs, which no source gave and only a trial will;
whether the NAS in question supports nested virtualization or a
suitable kernel; and the subscription terms for unattended use.

Consult when: choosing the host for unattended agents; deciding
whether to buy a server; writing the container or VM configuration
and its egress allowlist; deciding where tokens and keys live;
considering a local model for any role of the fleet; re-checking
the small-model lag, whose figures are of 2026-12-21.

## Sources

1. "Choose a sandbox environment", Anthropic, Claude Code
   documentation; undated, dated by the fetch of 2026-12-30;
   https://code.claude.com/docs/en/sandbox-environments.md ;
   primary; read in full (the page's own Markdown); original.
2. "Securely deploying AI agents", Anthropic, Claude Code and
   Agent SDK documentation; undated, dated by the fetch of
   2026-12-30;
   https://code.claude.com/docs/en/agent-sdk/secure-deployment.md ;
   primary; read in full (the page's own Markdown); original.
3. "Other LLM gateways", Anthropic, Claude Code documentation;
   undated, dated by the fetch of 2026-12-30 (cites client
   v2.1.285); https://code.claude.com/docs/en/llm-gateway.md ;
   primary; read in full (the page's own Markdown); original.
4. "Advanced setup", Anthropic, Claude Code documentation;
   undated, dated by the fetch of 2026-12-30 (cites client
   v2.1.323); https://code.claude.com/docs/en/setup.md ; primary;
   read in full (the page's own Markdown); original.
5. "Development containers", Anthropic, Claude Code documentation;
   undated, dated by the fetch of 2026-12-30;
   https://code.claude.com/docs/en/devcontainer.md ; primary; read
   in full (the page's own Markdown); original.
6. "Claude Code" integration page, Ollama documentation; undated;
   https://docs.ollama.com/integrations/claude-code.md ; primary;
   summarised fetch; original.
7. "Install Docker Sandboxes", Docker documentation; undated;
   https://docs.docker.com/ai/sandboxes/install/ ; primary;
   summarised fetch; original.
8. "Frontier AI performance arrives in laptop-sized open models
   approximately 11 months later", Avery Yen, Epoch AI; 2026-12-22
   (byline, as the fetch relayed it);
   https://epoch.ai/data-insights/laptop-open-models-eci-gap ;
   primary (the organisation's own analysis); summarised fetch;
   original.
9. "A coding agent connected to a local Ollama model" (Claude Code
   playbook), NVIDIA; undated;
   https://build.nvidia.com/playbooks/local-coding-agent/claude-code.md ;
   primary for the vendor's own playbook, secondary on the
   runtime's default; summarised fetch; original.
10. "Local open-weight LLMs in coding harnesses", Sebastian
    Raschka; 2026-06-26 (byline, as the fetch relayed it);
    https://sebastianraschka.com/blog/2026/local-open-weight-llms-coding-harnesses.html ;
    primary (the author's own trial); summarised fetch, text only,
    the chart with success rates not read; original, itself a
    summary of a longer piece not opened.
11. "The lethal trifecta for AI agents: private data, untrusted
    content, and external communication", Simon Willison;
    2025-06-16 (byline, as the fetch relayed it);
    https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/ ;
    primary (the author's own argument); summarised fetch;
    original.
12. "Virtual Machine Manager" software specification, DSM 7.2,
    Synology; undated;
    https://www.synology.com/en-global/dsm/7.2/software_spec/vmm ;
    primary, one vendor as an example of the NAS class; summarised
    fetch; original.
13. "Open models lag state-of-the-art closed models by 4 months",
    Jack Edwards and Luke Emberson, Epoch AI; 2026-05-29 (byline,
    as the fetch relayed it);
    https://epoch.ai/data-insights/open-closed-eci-gap ; primary;
    summarised fetch of the first 100,000 characters, the rest not
    read; original.

Known note built on: `projects/forge/research/2026-10-03-operating-claude-code-for-many-users-in-a-company.md`,
read in full from disk.

## Opened and not used

- https://docs.docker.com/ai/sandboxes/install.md : returned HTTP
  404; superseded by [7].

## Search record

Queries, in order:
1. Claude Code sandboxing documentation, bubblewrap, devcontainer,
   unattended.
2. Local runtime integration with Claude Code, local models,
   context length.
3. Securely deploying AI agents, isolation, gVisor, Firecracker,
   credentials proxy.
4. Open-weight local models, agentic coding benchmark, gap to
   frontier, quantized (the disconfirming query, first wording).
5. Container vendor's agent sandboxes, requirements, microVM, KVM.
6. Research organisation on open-weight lag behind the closed
   frontier (the disconfirming query, second wording).
7. NAS virtual machine manager requirements, container manager.
8. Claude Code LLM gateway, non-Claude models not supported.
9. Open models under 40B parameters on consumer hardware, lag,
   restricted to the research organisation's site (the
   disconfirming query, third wording).

Pages opened, fifteen openings: [1], [2], [6], [10] in the first
round; [13], [3], the 404 page, [9] in the second; [4], [7] in the
third; [8], [5], [11], [12] in the fourth. Fourteen pages read,
one failed.

What the disconfirming query found: evidence on both sides. Against
sufficiency: a composite lag of about 11 months for models that fit
a consumer machine, widening since 2024 [8]; the harness vendor's
refusal to support non-Claude models [3]; the runtime's own page
limiting its claim to basic chat and file edits [6]. For
sufficiency in a narrow sense: one practitioner's report of
30B-class models solving challenging coding tasks at usable speed
[10], and a shorter lag of five to seven months on agentic coding
benchmarks [8]. Nothing found on local models doing multi-role
specification work. The expectation that local models supplement
is not overturned.

The run ended on the opening budget (about fifteen pages), with a
primary source for each perspective of the card: isolation [1][2]
[5], the machine [4][7][12], local models [6][8][10], security
[2][11]. The NAS perspective is the thinnest, resting on one
summarised specification page.
