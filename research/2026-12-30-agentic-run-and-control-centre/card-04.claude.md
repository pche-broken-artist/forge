---
date: 2026-12-30
project: forge
topic: running the forge unattended in Claude Code with an agent holding the conversation in place of the person
status: immutable
engine: claude
model: claude-fable-5-2
usage: —
run: tmp/research/2026-12-30-agentic-run-and-control-centre/card-04
derived_from: the plan: research/2026-12-30-agentic-run-and-control-centre/00-plan.md, card 4; the known notes research/2026-10-02-running-reviewers-without-the-conversation.md, research/2026-10-03-testing-the-behaviour-of-a-prompt-framework.md and research/2026-10-03-where-the-forge-asks-for-the-principals-word.md; web sources below
---

# Claude Code can run the forge unattended with an agent as the other party of the conversation

<!-- Shape: templates/research.md -->

## In short

Yes: the vendor documents every piece the card asks for, and none of
it needs a change to how the forge is loaded. A non-interactive run
(`claude -p` without `--bare`, or the Agent SDK with default
options) loads CLAUDE.md, the skills, the subagents and the hooks of
the repository as an interactive session does [1][8]. A conversation
of many turns is held either by one long-lived process with streamed
input, or by one process per turn resumed by session ID [3][5][6].
The forge's own consents are not a mechanism of the harness at all:
a verdict line ends a turn, and the "word" is simply the next user
message, which the driving agent writes. The harness's permission
prompts are a second, separate channel: set in advance by rules and
modes, answered by code through a callback or an MCP tool, or denied
when nobody answers [1][2][4]. A question the agent may not answer
reaches a person only through what the driver is built to do with
it; the vendor supplies the waiting points (a callback that may
block, a `defer` decision that parks the session on disk, a
notification hook, a preview feature that relays prompts to a chat)
but not the judgement of which question is the person's [2][7][11].

How sure: high on the flags, message shapes and settings, read on
the vendor's pages on 2026-12-30 (nine in full, the flag table of
the CLI reference in part, the hooks reference through a summarising
fetch). Nothing was run. The disconfirming query found bug reports
at the edges (piped stdin on resume, `AskUserQuestion` without a
host, hangs in the stream) and the vendor's own advice not to lean
on session resume across hosts, but no source saying that a
many-turn headless conversation is unreliable as such, and no
measurement either way. The unexpected thing: an agent that types
`/save` as its prompt is, to the harness, the user, so the forge's
wall of commands "only the principal can start" does not hold
against a driving agent (this note's inference from [1]).

## Question

Card 4: the forge unattended, spoken to by agents.

- **Question:** how is Claude Code, with a framework of skills,
  hooks and consent points loaded from a repository, run unattended
  so that another agent holds a conversation of many turns with it
  in place of the person: the channel, the resuming of a session,
  how consents and permission prompts are handed to an agent or set
  in advance, how hooks behave, and how a question the agent may not
  answer reaches a person?
- **Why it matters:** it is the condition of the forge being one of
  the fleet's tools at all, and says what in the forge would have to
  change.
- **What would answer it:** the vendor's documentation of its own
  product at the level of the flag, the message format and the
  permission setting.
- **Where to look:** the Claude Code documentation on headless runs,
  streamed input and output, session resume, permission modes and
  hooks; the Agent SDK documentation on sessions and on answering
  permission requests and questions by code; the project's notes on
  reviewers without the conversation and on testing behaviour,
  attached.
- **Disconfirming query:** expected is that it can be done through
  the SDK; the query looks for documented reasons or reports that a
  conversation of many turns with a headless session is not
  reliable.
- **Stop rule:** nothing new from a differently worded query, a
  primary source for every perspective of the card, about fifteen
  pages opened.

The baseline the note must beat is what the project already holds.
The note of 2026-10-02 knows `claude -p --agent` and the SDK as a
launcher of reviewers and left open what loads. The note of
2026-10-03 on testing knows `-p` without `--bare`, `--resume`,
`stream-json`, `--permission-prompts none`, and left uncertain
whether the SDK loads project settings by default. The note of
2026-10-03 on consent catalogues the forge's 37 consent points in
four classes and says the harness's own permission prompts "stand in
no definition". This note adds the channel for a live conversation,
the full path of a permission request, the behaviour of hooks, the
ways to a person, the credentials, and settles the SDK default.

## Key findings

**F1. A non-interactive run loads the whole framework unless it is
told not to, and that default is announced to change.** [vendor
claim; vendor documentation, undated, versions named up to v2.1.353]
Without `--bare`, "`claude -p` discovers and loads them as an
interactive session would" (hooks, skills, commands, subagents, MCP
servers, memory, CLAUDE.md) [1, Start faster with bare mode]. The
SDK does the same: "Omitting `settingSources` is equivalent to
`["user", "project", "local"]`", which includes project
`settings.json` with its hooks, CLAUDE.md, CLAUDE.local.md, skills,
commands and subagents, found from the `cwd` option [8]. This
settles the uncertainty of the project's testing note; the
third-party page it cited described that tool's own provider
default, not the SDK's. The risk the testing note named stands and
is re-verified: "`--bare` is the recommended mode for scripted and
SDK calls that don't need hooks, and will become the default for
`-p` in a future release" [1]. In bare mode no hook runs at all,
"Don't use bare mode for a run that needs these hooks" [1]. A
driver of the forge must therefore state what it loads and not
inherit it.

**F2. Slash commands work as the prompt.** [vendor claim; vendor
documentation] "User-invoked skills and custom commands work. To run
one, start the prompt with `/skill-name`" [1, note under Create a
commit]. Built-in commands that need the terminal interface are not
available. The page does not treat a skill marked
`disable-model-invocation` separately; since the prompt is the
user's turn, such a skill is invoked by whoever writes the prompt
(inference, see Unexpected).

**F3. There are two documented channels for many turns, and they
differ in what they survive.** [vendor claim; vendor documentation]
(a) One process per turn: `claude -p "<turn>" --resume <session-id>`
with `--output-format json`, the ID read from `session_id` of the
result; `--continue` takes the most recent session of the directory
[1, Continue conversations]. `--session-id` sets a chosen UUID and
`--fork-session` branches [6]. (b) One long-lived process:
`claude -p --input-format stream-json --output-format stream-json
--verbose`, with `--replay-user-messages` to acknowledge input [6];
in the SDK this is streaming input, a `ClaudeSDKClient` in Python or
an async generator in TypeScript, each user turn an object
`{type: "user", message: {role: "user", content: ...},
parent_tool_use_id: null}` [5]. Each response ends with a result
message; the driver waits for it before the next turn, since "A
message you send during tool calls reaches Claude after those tool
calls finish" and is answered together with the earlier one [5].
The stdin message format is described on the SDK pages; the CLI's
headless page, read in full, has no section on `--input-format`
[1][6]. Channel (a) survives a restart of the driver by design;
channel (b) keeps hooks' and callbacks' state in one process and
allows `interrupt()` and a change of permission mode mid-session
[4][5].

**F4. A session is a transcript on one machine; resume restores the
conversation, not the files or the permission mode.** [vendor claim;
vendor documentation] Sessions are stored under
`~/.claude/projects/<encoded-cwd>/*.jsonl`; resume by ID works from
any directory but "Same machine only" [3]. Across hosts the options
are a session-store adapter, moving the file, or not resuming at
all: "Capture the results you need ... as application state and pass
them into a fresh session's prompt. This is often more robust than
shipping transcript files around" [3]. On resume with `-p` no stored
permission mode is restored; the run starts in the mode a new run
would [7, summarised fetch]. After a SIGTERM the unfinished turn is
left as it is and the next prompt drives on, unless
`CLAUDE_CODE_RESUME_INTERRUPTED_TURN=1` [1]. Sessions not otherwise
configured compact automatically at a size the vendor tunes per
model [1, Change when a session compacts].

**F5. The forge's consents and the harness's permission prompts are
two channels, and only the second has machinery.** [the first half
is this note's synthesis from the packet's description of the forge
and [5]; the second half vendor claim] A verdict line or the wait
for `write` is assistant text that ends a turn; the result message
that follows says only how the response ended (`success`, an error
subtype), not that a person's word is awaited [5]. The driving
agent's next user message is the word. A permission request is
different: a tool call that no rule or mode settled. Its documented
order is hooks, deny rules, ask rules, permission mode, allow rules,
then the host's callback [4]. Since v2.1.302 a `-p` or SDK run
starts in `default` (Manual) mode when nothing sets one, and there
"a call that needs approval is denied unless something approves it,
such as a `PermissionRequest` hook or a `--permission-prompt-tool`"
[1][4].

**F6. Permission prompts can be set in advance three ways.** [vendor
claim; vendor documentation] Rules: `--allowedTools` or
`permissions.allow` in settings, in rule syntax such as
`Bash(git commit *)`; deny rules hold "even in `bypassPermissions`
mode and when a hook returned `allow`" [1][4]. Modes:
`acceptEdits` (file edits and common filesystem commands in the
working directories), `auto` (a classifier reviews actions),
`dontAsk` (every would-be prompt becomes a denial, the callback is
never called), `bypassPermissions` (everything but a short list;
"Hooks still execute and can block operations") [4]. A switch:
`--permission-prompts none`, or the setting
`permissions.denyInsteadOfPrompting`, denies whatever would wait and
removes the tools that need a person, `AskUserQuestion` among them
[1]. Denials are visible to the driver: `permission_denied` system
messages in the stream and `permission_denials` in the result [1].

**F7. Permission prompts can be handed to an agent or a program.**
[vendor claim; vendor documentation] In the SDK the `canUseTool`
callback receives the tool name and input and returns
`{behavior: "allow", updatedInput}` or `{behavior: "deny",
message}`; it may change the input, persist a suggested rule, or
deny with guidance the model reads [2]. "A tool call that needs
approval or an answer waits until your callback returns" [2]; no
timeout of the callback is stated on the page. From the CLI the same
role is played by `--permission-prompt-tool mcp__<server>__<tool>`,
an MCP tool the run loads [6]. Auto-approved calls never reach the
callback; to see every call, a `PreToolUse` hook is the documented
place [2][4]. Subagents inherit `plan`, `acceptEdits`, `auto` or
`bypassPermissions` from the main session [4].

**F8. The model's structured question is a tool call, with limits.**
[vendor claim; vendor documentation; one user report]
`AskUserQuestion` arrives at `canUseTool` with one to four
questions of two to four options; the answer goes back as
`updatedInput` with an `answers` map keyed by question text, free
text allowed, or a general `response` [2]. No allow rule approves it
and `dontAsk` denies it [4]. It "is not currently available in
subagents spawned via the Agent tool" [2]. With no host to answer,
one report says the model treated the questions as dismissed and
went on by assumption, a regression between v2.1.131 and v2.1.140,
closed as not planned without a maintainer's answer; the reporter's
workaround was to disable the tool [13, summarised fetch]. The
forge's verdict lines are plain text and do not pass this way.

**F9. The project's hooks run in a headless session, without a
trust dialog, and keep their power to deny.** [vendor claim; vendor
documentation; the hooks reference through a summarised fetch]
"If you omit `--bare`, `claude -p` runs the hooks in a project's
`.claude/settings.json` ... even in a folder you've never trusted"
[1]. Filesystem hooks and the SDK's callback hooks "run side by
side" and fire in subagents too [8]. A `UserPromptSubmit` hook
receives the `prompt`, may block it or add `additionalContext`, and
its plain stdout is added as context; it fires on every submitted
prompt and also on turns the harness starts itself (a scheduled
task, a background subagent reporting back, a message from another
session) [7]. A `PreToolUse` hook returns `allow`, `deny`, `ask` or
`defer`, precedence `deny > defer > ask > allow`; a hook's deny
holds in every mode [4][7]. What an `ask` from a hook becomes in a
run with no host was not read verbatim; by F5 it falls to the host's
callback where there is one and to a denial where there is none
(inference). A `Stop` hook receives `last_assistant_message` and
can send the model back to work [7].

**F10. The vendor gives four waiting points on the way to a person,
none of which decides what is the person's.** [vendor claim; vendor
documentation, [7] through a summarised fetch] (1) The callback of
F7 may simply wait while the driver asks someone. (2) Where a person
may take longer than a process should live, a `PreToolUse` hook
returns `defer`: the turn ends with stop reason `tool_deferred`, the
driver reads `deferred_tool_use` from the result, the process exits,
and a later `claude -p --resume <session-id>` (or `query()` with the
session ID and no prompt) lets the hook return `allow` with the
answer in `updatedInput`; "There is no timeout or retry limit", the
session staying on disk until the retention sweep, 30 days by
default; `defer` works only in non-interactive mode [2][7]. (3) A
`PermissionRequest` hook runs when a prompt is about to be shown or
auto-denied and may notify, allow or deny; with a host, "whichever
decides first applies" [7]. (4) Channels, a research preview: an MCP
server pushes messages into an open session, and one that declares
permission relay forwards prompts so a person can "approve or deny
remotely"; in `-p` the tools that need terminal input are disabled;
Team and Enterprise organisations must switch channels on, and only
allow-listed plugins register during the preview [11]. All four
concern tool calls. For a conversational question, the forge's kind,
the only route is the driver: it reads the assistant's text and
either answers or carries it to a person, and the session waits
between turns at no cost because nothing runs (synthesis).

**F11. A subscription login works for `claude -p`; bare mode and
third-party products are the stated limits.** [vendor claim; vendor
documentation; youngest dated statement inside the page 2026-11]
Credential precedence puts `ANTHROPIC_API_KEY` above the
subscription login, and in `-p` "the key is always used when
present" [10]. `claude setup-token` makes a one-year token for
`CLAUDE_CODE_OAUTH_TOKEN`, "For CI pipelines, scripts, or other
environments where interactive browser login isn't available", on a
Pro, Max, Ultra, Team or Enterprise plan [10]. Bare mode reads
neither the login nor that token [1][10]. A stored login has an end
date that use does not extend: "Renewing early matters most for
sessions that run unattended" [10]. The SDK overview states:
"Unless previously approved, Anthropic does not allow third party
developers to offer claude.ai login or rate limits for their
products, including agents built on the Claude Agent SDK" [9]. What
the pages opened do not say is where a person's own orchestrator,
driving his own subscription for his own work, stands; see Not
found.

**F12. The disconfirming query found brittle edges, not a
refutation.** [contested at the edges; user reports against vendor
documentation] Reports opened: resume with the turn piped on stdin
hanging (v2.1.198, WSL; the maintainer could not reproduce it and
pointed to a lost EOF; closed as not planned; passing the turn as an
argument works) [12, summarised fetch]; the `AskUserQuestion`
regression of F8 [13]. The search list also showed reports of the
stream hanging after the result event, of messages sent on stdin
during an active turn not being persisted, and of duplicated history
with stream input; these were seen on a mirror of the issue tracker
and not opened, so they are named here as leads and not as findings.
The vendor's own pages carry cautions of the same kind: resume
across hosts is "often" less robust than a fresh session with the
state passed in [3]; the experimental V2 session API was removed in
TypeScript SDK 0.3.142 [3]; a result can be followed by another turn
when background work reports, so results are found by type and not
by position [1]; a `-p` run stops background work 10 minutes after
the last turn by default [1].

## Unexpected

**The wall of principal-only commands is a wall against the model,
not against a driver.** The project's consent note lists nine
commands "only the principal can start" through
`disable-model-invocation`. In a headless session the prompt is the
user's turn, and a prompt that starts with `/skill-name` runs the
skill [1]. An agent that drives the session can therefore start a
save, a release or a publish by typing it. This is this note's
inference from [1]; the page says nothing of that front-matter key
in `-p`, and it was not tried. If it holds, the protection of those
commands in a fleet moves from the forge's definitions to whatever
limits the driver, for example a hook on the prompt or a deny rule
on the scripts behind the commands.

**The card assumes the agent stands "in place of the person" at one
point; the harness has two.** The driver that writes user turns and
the host that answers permission requests are separate roles with
separate interfaces [2][5]. They can be one program, but they can
also be split: an agent holds the conversation while permission
requests go by rule, by a classifier (`auto`) or to a person. The
question is still answered as put.

**Sessions can message each other, and the per-prompt hook fires on
it.** The hooks reference lists "a message another session sends to
your main conversation" among the turns on which `UserPromptSubmit`
runs, and the features page names agent teams as "a CLI feature
where one session acts as the team lead" that is "Not directly
configured via SDK options" [7][8]. The pages behind these (agent
teams, agent view, background sessions) were not opened; they may be
a ready-made channel between agents and belong to another card.

**A person's own channel to a running session already exists, but
not for the agent's token.** Remote Control drives a local
interactive session from the vendor's web and mobile apps [11]; the
long-lived token of F11 "can't establish Remote Control sessions"
[10]. The Remote Control page itself was not opened.

## Not found

- No statement, on the pages opened, of whether a person may run his
  own unattended orchestrator on his own subscription through the
  SDK or `claude -p` beyond what F11 quotes; the consumer terms and
  usage policy were not opened. Looked in [9] and [10].
- No vendor signal that a turn ended because the assistant awaits an
  answer to a plain-text question. Looked in [1], [2], [5]; [13]
  asks for such a signal and got no reply.
- No documented timeout for the `canUseTool` callback or for the MCP
  permission tool. Looked in [2] and the flag row of [6].
- No measurement of the reliability of many-turn headless sessions:
  no rate of hangs, no study. The searches returned individual bug
  reports only.
- No vendor statement on whether CLAUDE.md and the output of a
  per-prompt hook keep their force after automatic compaction in a
  long headless session; the second search returned only third-party
  pages, none opened.
- The `Notification` hook's input and the verbatim text of what a
  hook's `ask` does without a host: the hooks reference is about
  309,000 characters, of which the first 200,000 were read through a
  summarising fetch.
- The exact wire protocol by which the CLI passes a permission
  request to an SDK host over stdout and stdin (the control
  messages); only the SDK-level callback and the MCP tool are
  documented on the pages opened.

## Options

1. **A driver on the Agent SDK, one long-lived session per
   project.** Streaming input for the turns, `canUseTool` for the
   permission requests, default setting sources so the forge loads
   as it is. For: every interface of F3, F7 and F10 in one process;
   interrupt and mode change mid-session. Against: a Python or Node
   program as a new dependency of the engine, an SDK whose session
   API has already been reworked once [3], and state lost if the
   process dies between turns unless the session ID is kept.

2. **A driver that starts one `claude -p --resume` per turn.** The
   turn passed as an argument, the result read as JSON, permission
   prompts settled in advance by rules and a mode, the rest denied
   and read from `permission_denials`. For: no SDK, any language,
   survives restarts by construction, fits a conversation whose
   turns are far apart, which the forge's are. Against: no callback,
   so a prompt cannot be answered live without an MCP permission
   tool or the `defer` round trip; a start-up per turn; the stdin
   edge of [12] to be avoided.

3. **Either of the above with the person kept on classes I and A.**
   The driver answers what the consent note calls bookkeeping and
   cost, and carries to a person, through the control centre, every
   turn whose question is of irreversibility or authorship. For: it
   follows the project's own record of where every failure lay.
   Against: the driver must tell the classes apart from text, which
   nothing in the harness does for it.

4. **The vendor's ready-made remote surfaces instead of a driver.**
   An interactive session with channels or Remote Control, the
   person answering from a chat or the app. For: nothing to build.
   Against: it puts a person, not an agent, on the other end; the
   channel feature is a research preview behind an allowlist and an
   organisation switch [11]; it does not answer the card.

## Relevance to this project

Recommendation, this note's own: treat the forge as drivable today
and spend the first effort on option 2 as a trial, then decide
between 1 and 2 on what the trial shows. It rests on F1, F2, F3 and
F5: the framework loads unchanged, its commands run from a prompt,
and its consents are ordinary turns. It is chosen against option 1
as a first step because the forge's conversation is slow and gated,
which is the case one process per turn fits, and because it adds no
dependency; and against option 4 because that keeps the person in
the loop the card wants to hand over.

What in the forge would have to change, each an inference of this
note from the findings and the attached notes, none verified by a
run:

- **A stated loading.** The driver names what it loads (no
  `--bare`, the setting sources, the working directory at the
  repository root) so that the announced change of the default (F1)
  cannot silently strip CLAUDE.md and the hooks.
- **Permission rules written down.** Today the harness's prompts
  "stand in no definition" (consent note). Unattended, a call that
  would prompt is denied (F5), so the allow rules for the forge's
  scripts and file tools, and the mode, become part of the engine's
  settings. The hooks that deny git writes keep working in every
  mode (F9); the few commands the git hook puts to the principal
  need a host or a decision in advance.
- **A machine-readable end of turn.** The driver has to tell "a
  verdict is awaited", "a write is awaited" and "done" apart from
  the last assistant text. The verdict line is fixed wording, which
  a pattern can find; whether that is enough or the forge should
  emit an explicit marker is a design question, and a new
  convention is the principal's to decide.
- **Who may answer what.** The four classes of the consent note are
  the natural rule for the driver: classes B and C to the agent,
  classes I and A to a person. The definitions say "the principal"
  throughout and know no second kind of party; whether an agent's
  answer is the principal's word, and under which handle a record
  names who decided, is open and the principal's.
- **The principal-only commands.** If the inference under Unexpected
  holds, their protection must be restated for a driven session.
- **Records of a run.** The `stream-json` transcript and the
  `permission_denials` of each turn are the evidence of what the
  agent answered in the person's place; where they are kept is
  undecided.

Not touched by any of this: the isolated reviewers, which already
run without the conversation, and the scripts.

Consult when: deciding how a fleet's agents talk to the forge;
writing the engine's permission settings for unattended use;
choosing between the SDK and `claude -p` for a driver; weighing
which consent points an agent may answer; a new Claude Code release
changes the default of `-p`; a headless session hangs or loses a
turn and the known edges are wanted.

## Sources

1. "Run Claude Code programmatically", Anthropic, Claude Code
   documentation; undated (names versions up to v2.1.353), fetched
   2026-12-30; https://code.claude.com/docs/en/headless.md ;
   primary; read in full; original.
2. "Handle approvals and user input", Anthropic, Agent SDK
   documentation; undated, fetched 2026-12-30;
   https://code.claude.com/docs/en/agent-sdk/user-input.md ;
   primary; read in full; original.
3. "Work with sessions", Anthropic, Agent SDK documentation;
   undated, fetched 2026-12-30;
   https://code.claude.com/docs/en/agent-sdk/sessions.md ; primary;
   read in full; original.
4. "Configure permissions", Anthropic, Agent SDK documentation;
   undated (names a change effective 2027-02-16), fetched
   2026-12-30;
   https://code.claude.com/docs/en/agent-sdk/permissions.md ;
   primary; read in full; original.
5. "Send messages to a running agent", Anthropic, Agent SDK
   documentation; undated, fetched 2026-12-30;
   https://code.claude.com/docs/en/agent-sdk/streaming-vs-single-mode.md
   ; primary; read in full; original.
6. "CLI reference", Anthropic, Claude Code documentation; undated,
   fetched 2026-12-30;
   https://code.claude.com/docs/en/cli-reference.md ; primary; read
   partially: the rows of the flag table for `--agent`, `--bare`,
   `--bg`, `--channels`, `--continue`, `--dangerously-skip-permissions`,
   `--fork-session`, `--input-format`, `--max-turns`,
   `--no-session-persistence`, `--output-format`,
   `--permission-mode`, `--permission-prompt-tool`,
   `--permission-prompts`, `--remote-control`,
   `--replay-user-messages`, `--resume`, `--session-id`,
   `--setting-sources`; original.
7. "Hooks reference", Anthropic, Claude Code documentation; undated,
   fetched 2026-12-30; https://code.claude.com/docs/en/hooks.md ;
   primary; summarised fetch of the first 200,000 of about 309,000
   characters, in two openings, so every quotation from it is as the
   fetch relayed it; original.
8. "Use Claude Code features in the SDK", Anthropic, Agent SDK
   documentation; undated, fetched 2026-12-30;
   https://code.claude.com/docs/en/agent-sdk/claude-code-features.md
   ; primary; read in full; original.
9. "Agent SDK overview", Anthropic, Agent SDK documentation;
   undated, fetched 2026-12-30;
   https://code.claude.com/docs/en/agent-sdk/overview.md ; primary;
   read in full; original.
10. "Authentication", Anthropic, Claude Code documentation; undated
    (an example inside the page is dated 2026-11), fetched
    2026-12-30; https://code.claude.com/docs/en/authentication.md ;
    primary; read in full; original.
11. "Push events into a running session with channels", Anthropic,
    Claude Code documentation; undated, fetched 2026-12-30;
    https://code.claude.com/docs/en/channels.md ; primary; read in
    full; original.
12. "Headless: `claude -p -r <session_id>` combined with stdin input
    hangs indefinitely; argv positional works", issue 73373 of the
    repository anthropics/claude-code, a user report with a
    maintainer's reply; opened 2026-07-02, closed 2026-08-24 (dates
    as the fetch relayed them from the page);
    https://github.com/anthropics/claude-code/issues/73373 ;
    primary for the report; summarised fetch; original.
13. "[BUG] Headless mode (`-p --output-format stream-json`) breaks
    AskUserQuestion handling — model continues on assumptions
    instead of stopping", issue 64265 of the repository
    anthropics/claude-code, a user report without a maintainer's
    reply; opened 2026-05-31, closed 2026-07-12 (dates as the fetch
    relayed them);
    https://github.com/anthropics/claude-code/issues/64265 ;
    primary for the report; summarised fetch; original.

Known notes of the project, read in full before searching and built
on: `projects/forge/research/2026-10-02-running-reviewers-without-the-conversation.md`,
`projects/forge/research/2026-10-03-testing-the-behaviour-of-a-prompt-framework.md`,
`projects/forge/research/2026-10-03-where-the-forge-asks-for-the-principals-word.md`.

Not opened, named in the text as leads only: the mirror listings of
further issue reports on hangs and lost input in stream mode (a
copy of the issue tracker, below the bar as a source); the pages on
Remote Control, agent teams, agent view, the channels reference,
permission modes, the session-store adapter and the SDK's own hooks
page (the opening budget); the vendor's consumer terms.

## Opened and not used

None. Every page opened is cited.

## Search record

Queries, in order:

1. Claude Code headless, stream-json input, multi-turn, session
   resume, permission-prompt-tool: located the headless page and
   the CLI reference.
2. Agent SDK canUseTool, AskUserQuestion, approvals and user input:
   located the user-input page.
3. The disconfirming query: stream-json input, multi-turn, hangs or
   unreliable, session resume bug, headless, 2026: returned a list
   of issue reports, most on a mirror of the tracker.
4. The disconfirming query reworded: long-running multi-turn SDK
   session, reliability, compaction, instructions lost, an agent
   driving a Claude Code conversation: returned third-party pages
   only, nothing opened.

Pages opened, fourteen openings: [1], [2], [3], [4], [5], [6], [7]
twice (two parts of one page), [12], [13], [9], [11], [10], [8].

What the disconfirming query found: two reports opened at their
first publisher, [12] (not reproduced by the maintainer, an
environment cause suggested) and [13] (a regression with no
maintainer answer), further unopened listings of hangs and lost
input, and the vendor's own cautions gathered in F12. It found no
documented reason and no report that a many-turn headless
conversation is unreliable in general, and no measurement.

Why the run ended: the card's stop rule, on two of its parts
together. A primary source stood for every perspective of the card
(the channel, the resume, the permissions in advance and by code,
the hooks, the way to a person), and the openings had reached about
fifteen; the reworded disconfirming query brought nothing new of
the required kind.
