---
id: THR.1150
concerns: intent, solution-design
origin: the principal
owner: PCHe
priority: high
status: closed
---

The setup of an instance, the login to a git server and the import of
a project are made smooth, as one package. Found 2026-12-29 while a
new machine was given access: `scripts/forge-config.py --identity`
writes two shapes of address for a host (`https://<host>/**`,
`git@<host>:*/**`), so an address with a host alias from the user's
SSH configuration, such as `nas-git:/volume1/git/...`, gets no
identity from `/setup` and, with the guard on, the first save into
such a repository fails; the forge says nowhere how to log in to
GitHub or to a private server. The same day a first run of `/setup`,
`/github` and `/import-project` on another new machine gave ten
recommendations, `sources/2026-12-29-setup-github-import-recommendations.md`,
which the principal joined to this work. The closed thread on the
global git configuration, THR.0720, stands behind the present shape.

The direction the principal accepted 2026-12-29, not yet written into
any artefact: (1) the identity by address: `--identity` takes a host
or a whole repository address, takes the host out of it and adds a
third shape where the address fits neither of the two; nothing
changes for a host a user already has; (2) the identity asked at the
first clone: where git resolves none for a fresh clone,
`/import-project` asks for a name and an e-mail and writes them on
the user's word through the same script, and `/setup` says the
question may wait for that; (3) a guide to logging in, one page for
GitHub through `gh`, another server over https and a server over
SSH, cited by `/setup`, `/import-project` and `/save`: the forge
reads and writes nothing in `~/.ssh` and leads the user, who runs
the commands himself; (4) a first test of `forge-config.py`, on a
throwaway repository with its own empty git configuration, which
proves for every shape of address that git resolves the identity;
(5) what follows: the headers of `forge-config.py` and
`forge-clone.py`, POS.0950, SOL.0150, SOL.0160, the documentation at
the release.

Open now: the ten recommendations of the source await the
principal's verdict one by one; then one research on what the
accepted ones need as verified fact (how git matches a
`hasconfig:remote.*.url` pattern against an address without `git@`,
the login over SSH, over https and through `gh`), then one block of
wording and code for his approval and one write. Not verified: the
shape of the third pattern and the steps of the logins, known to
Claude from memory only. Claude's reading, his own: recommendations
3, 4, 5, 9 and 10 belong to the direction above; 6 asks for an
exception to Step by step in CLAUDE.md; 1 and 2, the type of an
instance, are a new notion of the forge and the heaviest of the ten.
The thread closes when what was accepted is written into the intent
and the solution design, built, tested and saved, and each
recommendation has its verdict. Opened 2026-12-29.

2026-12-29: The ten recommendations walked, each with the principal's
verdict; nothing of it is written into an artefact yet. (1) The type
of an instance: parked in its part `private` against `enterprise`
until a case shows what the forge would do differently by it; the
part `forge development` decided under 2. (2) Accepted, narrowed:
`/setup` asks once whether the instance is to develop the forge as
well and, for one that is, offers to bring the forge's own project in
through `/import-project`; a developer of the forge is known, for
now, by the project being there, with no flag kept anywhere; a
command that needs the project and does not find it says that this
cannot be done here, only by a developer of the forge, stops at the
step that needs it and does what it can without it; Claude never
offers the clone on his own judgement (POS.1980, POS.1050). An
attribute in `project.md` for it, and the principal's wider thought
of projects that use only the base of the forge, by attributes
rather than by types of project, are not thought through and are
left out of this package. (3) Accepted, reshaped: in `/setup` the git
servers one at a time, three direct questions, GitHub first, then
GitLab, then a private git server; each yes goes straight into the
login of that server, led by the guide, and then into its own
identity, asked anew for each server since a user may sign
differently on each; it replaces today's identity step, whose rules
of what is reported and left stay. (4) Accepted: a login that asks
questions runs in a terminal of the user's own, never in the session
with `!`, which showed no one-time code; afterwards the forge checks
that `gh` is logged in and that git takes its credential from it,
`gh auth setup-git` where it does not. (5) Accepted: after the login
to GitHub the script takes the name and GitHub's noreply address
from the logged-in account (a new option of `forge-config.py
--identity`, the name `--from-account` Claude's proposal), so that no
address is carried in a command; the user chooses between the
noreply address and an e-mail of his own; where the harness refuses
a call that carries an e-mail, the command is printed for the user
to run with `!`. (6) Accepted, without the exception to Step by step
the source asked for: the guard, the registration and `zdiff3`
offered as one step, one call `forge-config.py --guard --register
--zdiff3` that only adds; what removes or rewrites
(`--unset-identity`, `--replace`) stays apart. (7) Accepted: the role
and the handle asked with examples and with what each is not; an
answer that plainly belongs to the other question is said and asked
again. (8) Accepted: bare `/import-project`, where `gh` is logged in,
lists the account's repositories, the most recently pushed first;
the ones the principal names are cloned one after another, naming
them being his word for each; otherwise it asks for the address.
(9) Accepted, reshaped: no gate before the clone; a clone that fails
on the login is led by the guide and run again on the user's word;
of a GitHub repository `forge-clone.py` reports whether the account
may write, as a fact, and of another server says it is not known
before the first save. (10) Accepted: after the clone the command
offers to open the project and runs `/forge <slug>` on the
principal's word, once after several clones. Open now: one research
on what these need as verified fact: the `hasconfig` pattern for an
address without `git@`, the logins over SSH, over https, through
`gh` and to GitLab, the noreply address and what GitHub returns of
an account, how the right to write and the list of repositories are
read through `gh`, `gh auth setup-git`; then one block of wording
and code and one write, the DEC of the park among it. To settle in
the block: by which script the state of `gh` and of git's credential
is reported, where `/setup` takes the address of the forge's own
project from, which other author's commands need the sentence of 2.

2026-12-29, later: The block written on the principal's word, after
the research `research/2026-12-29-logging-in-to-a-git-server.md`.
Intent 7.42: POS.0950, POS.1050, POS.1060 and POS.1980 changed,
POS.2240 new (the forge leads a login and never makes one); DEC.0640
parks the type of an instance. Solution design 0.106: SOL.0150,
SOL.0160 and SOL.1060 changed, SOL.1110 (the login guide and what is
read of the account) and SOL.1120 (the prerequisites) new. Built:
`scripts/forge-config.py` (a host or an address, the third stanza,
`--account`, `--from-account`), `scripts/forge-clone.py` (`--list`,
`--forge`, the may write line), three reads of GitHub in
`scripts/forge_repos.py`, `scripts/forge-prerequisites.py`, which the
principal added to the package the same day (a notice of what the
forge uses of the machine, run by `/setup` and at any moment), the
page `.claude/reference/git-login.md`, the skills `/setup` and
`/import-project` rewritten, a sentence each in `/save`, `/github`,
`CLAUDE.md` and `development.md`. Tested: `tests/test_forge_config.py`
proves on a throwaway repository with its own empty configuration
that git resolves the identity for every shape of address the script
writes, and none for another server; the whole suite passes, 591
tests. Open now, not tried: the three reads of GitHub and the
credential line of `--account` against GitHub itself, written from
memory; the guide followed on a real new machine, its parts on
`gh auth login`'s questions, `ssh-copy-id` and `authorized_keys` from
memory; the principal's own server set up through `/setup`. Not yet
saved to git; the documentation and the README follow at the
release. A guide for one maker of servers, a Synology among them, is
left out on the principal's word.

2026-12-29, closed: The principal went through `/setup` twice and it
answers what was agreed; the thread closes on his word. One of the
runs, on a new Linux machine, tried what stands above as not tried:
the account and the credential line of `--account` before and after
the login, the right to write read from GitHub, `--forge`, and the
guide for GitHub and for a company GitLab through glab; git resolved
the right identity in the clones from both servers. Not tried in that
run: `--list`, `--from-account`, a login over SSH and a private
server; what fails there is a new thread. What was decided stands in
POS.0950, POS.1050, POS.1060, POS.1980 and POS.2240, in DEC.0640 and
in SOL.0150, SOL.0160, SOL.1060, SOL.1110 and SOL.1120; it is saved
to git, and the pages of the documentation follow at the next
release.

<!-- Shape: templates/thread.md -->
