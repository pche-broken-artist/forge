---
date: 2026-12-29
project: forge
topic: vendors' documentation on logging in to a git server and on what git and gh report
status: immutable
engine: claude
model: claude-fable-5-2
usage: —
run: tmp/research/2026-12-29-logging-in-to-a-git-server/card-1
derived_from: the card confirmed by the principal on 2026-12-29, a quick research of one card (the packet of the run); no known notes attached; web sources below
---

# The vendors' own documentation on logging in to a git server and on what git and `gh` report

<!-- Shape: templates/research.md -->

## In short

Each of (a) to (g) has a primary source, with gaps named below. Git's
manual says `hasconfig:remote.*.url` takes "a pattern with standard
globbing wildcards and two additional ones, `**/` and `/**`" and is
met when "at least one remote URL" matches [1]; the manual says
nothing on scp-like or alias addresses, but git's source matches the
configured value of `remote.<name>.url` as stored, untransformed, with
`wildmatch(..., WM_PATHNAME)` and none of the `gitdir` conveniences
[2]. So an address is matched as written, alias included; this rests
on the source code, not on a sentence of the manual. SSH login, the
credential helper, `gh auth login`, `gh auth status`,
`gh auth setup-git`, GitLab's SSH, token and `glab` logins, the
noreply address and the `viewerPermission` field of `gh repo list`
and `gh repo view` are all documented by their vendors [3] to [17].
The disconfirming query found no report that `hasconfig` fails on an
scp-like or alias address, and GitHub's own troubleshooting page says
the noreply address counts for attribution [12]; one caveat stands:
the old username-only noreply form loses attribution on a username
change [11]. Unexpected: GitHub's key guide now shows
`ssh-keygen -t ecdsa -b 384`, not ed25519 [5]. Every page was read
through a summarising fetch that was asked for exact quotes; the
quotes below are as that fetch returned them and deserve a check by
eye where a word is load-bearing.

## Question

#### Card 1: the vendors' own documentation on logging in to a git server and on what git and `gh` report

- **Question:** What do the first publishers' documents (git, OpenSSH,
  GitHub and its CLI `gh`, GitLab) say today, word for word where a
  command or a format is concerned, on these facts, for a tool that
  leads a newcomer through the first login on a new machine and writes
  a commit identity per server into git's global configuration:
  (a) how `includeIf "hasconfig:remote.*.url:<pattern>"` matches a
  pattern against a remote URL: the glob rules, `**`, and whether an
  scp-like address without a user (`host:/path/repo.git`, the host an
  alias of the SSH configuration) and an `ssh://host/path` address
  are matched as written;
  (b) the steps of a login over SSH to any git server: making a key,
  giving the public key to the server, a host alias in the SSH
  configuration, the test of the connection;
  (c) the login over https: what git's credential helper is and how a
  credential is asked for and kept;
  (d) `gh auth login`: what it asks, the web flow with its one-time
  code, what it needs of the terminal, `gh auth status`, and
  `gh auth setup-git` with what it writes;
  (e) the login to GitLab from the command line: over SSH, over https
  with a token, and GitLab's own CLI if it has one;
  (f) GitHub's noreply commit address: its format, where the user
  finds it, what it does for the attribution of commits, and what the
  API returns of the authenticated account (login, name, id, e-mail
  and when the e-mail is returned);
  (g) how the authenticated account's right to write to a repository
  and the list of its repositories are read through `gh`.
  Against the alternative that these steps are written from memory.
- **Why it matters:** the guide to logging in, the third address
  pattern of `forge-config.py` and the new reads through `gh` of
  THR.1150 are written from these facts.
- **What would answer it:** the vendor's own documentation of its own
  product, a primary source, quoted at the command or the format.
- **Where to look:** the git manual (git-config, gitcredentials), the
  `gh` manual, GitHub's documentation, GitLab's documentation, the
  OpenSSH manual pages; two routes each, the manual page and the
  vendor's how-to. Must turn up: the `hasconfig:remote.*.url`
  paragraph of git-config; `gh auth setup-git`.
- **Disconfirming query:** reports that `hasconfig` does not match an
  scp-like or an alias address, or that the noreply address breaks
  the attribution of commits. Expected: the documentation describes a
  glob match on the URL as written, and the noreply address
  attributes commits.
- **Stop rule:** each of (a) to (g) has a primary source or is
  reported as not found; about fifteen openings.

The baseline the note must beat is the same steps written from
memory: every command and format below is taken from a page opened in
this run, and where the run's finding differs from what memory would
have written (the key type in GitHub's guide, the silence of the `gh`
manual on the terminal and on what `setup-git` writes) the note says
so.

## Key findings

All findings rest on summarised fetches of primary pages (a small
model returned the quotes on request); none rests on a search snippet.

**F1. `hasconfig:remote.*.url` is a glob over remote URLs, met when
any one remote URL matches.** [vendor documentation, single source;
git manual] The paragraph, git-config for git 2.98.0 [1]: "The data
that follows this keyword and a colon is taken to be a pattern with
standard globbing wildcards and two additional ones, `**/` and `/**`,
that can match multiple components. The first time this keyword is
seen, the rest of the config files will be scanned for remote URLs
(without applying any values). If there exists at least one remote
URL that matches this pattern, the include condition is met." And:
"Files included by this option (directly or indirectly) are not
allowed to contain remote URLs." The manual's example [1]:
`[includeIf "hasconfig:remote.*.url:https://example.com/**"]` with
`path = foo.inc`, against `url = https://example.com/git`. The manual
adds that "currently Git only supports the exact keyword described
above" [1].

**F2. The URL is matched as written: the stored value of
`remote.<name>.url`, untransformed, by `wildmatch` with
`WM_PATHNAME`.** [single source; git's source code, master branch]
In `config.c` [2] the values are collected by
`string_list_append(remote_urls, value);` for every key
`remote.<name>.url`, and matched by
`if (!wildmatch(pattern.buf, url_item->string, WM_PATHNAME)) {`. The
fetch reports no transformation of the URL or the pattern before the
match, no `WM_CASEFOLD` (so case-sensitive), and none of the `gitdir`
conveniences (`~/`, `./`, the prepended `**/`, the `**` added after a
trailing `/`) [2]. The manual [1] says nothing of scp-like addresses,
SSH aliases or `ssh://` in this paragraph. The agent's own inference
from [2]: an scp-like `host:/path/repo.git` and an `ssh://host/path`
are plain strings to the match, so a pattern must be written in the
form the remote is written in; an alias of the SSH configuration is
never resolved, since git does not read that configuration here; and
a remote rewritten by `url.<base>.insteadOf` is matched in its
configured, unrewritten form. The last point is inference from the
code quoted, not a sentence read.

**F3. With `WM_PATHNAME`, a single `*` does not cross a `/`; `**/`
and `/**` do.** [vendor documentation for the two wildcards [1];
the rest unverified, from memory] The manual names only `**/` and
`/**` as matching "multiple components" and refers to gitignore for
details [1]; the gitignore page was not opened. From memory, not
verified in this run: a `**` that is not bounded by slashes counts as
ordinary asterisks, so `host:**` would not cross a slash while
`host:/**` matches everything under an absolute path; a relative
scp-like path (`host:group/repo.git`) would need `host:*/**` or
`host:**/*`-style care. This should be tried on a fixture before a
pattern is fixed.

**F4. SSH login, generic part: the alias is `Host` plus `HostName`,
the key `IdentityFile`, first value wins.** [vendor documentation;
OpenSSH manual, page dated December 23, 2026] ssh_config(5) [3]:
"Unless noted otherwise, for each configuration directive, the first
specified value will be used." `Host`: "Restricts the following
declarations (up to the next `Host` or `Match` keyword) to be only
for those hosts that match one of the patterns given after the
keyword." `HostName`: "Specifies the real host name to log into. This
can be used to specify nicknames or abbreviations for hosts." `User`:
"Specifies the user to log in as." `IdentityFile`: "Specifies a file
from which the user's authentication identity is read."
`IdentitiesOnly`: "Specifies that ssh(1) should only use the
configured authentication identity and certificate files ... even if
ssh-agent(1) ... offers more identities." The default identity files
listed today include `~/.ssh/id_ecdsa`, `~/.ssh/id_ed25519` and
`~/.ssh/id_rsa` beside newer types [3].

**F5. SSH login on GitHub: key, agent, test.** [vendor documentation]
Key [5]: `ssh-keygen -t ecdsa -b 384 -C "your_email@example.com"`,
with the note "If your system doesn't support ECDSA with the P-384
curve, use:" `ssh-keygen -t rsa -b 4096 -C "your_email@example.com"`;
"This creates a new SSH key, using the provided email as a label."
The prompt for the file is answered with Enter "to accept the default
file location", then "At the prompt, type a secure passphrase." Agent
[5]: `eval "$(ssh-agent -s)"` and `ssh-add ~/.ssh/id_ecdsa` on Linux;
on Windows, in an elevated PowerShell,
`Get-Service -Name ssh-agent | Set-Service -StartupType Manual` and
`Start-Service ssh-agent`, then `ssh-add c:/Users/YOU/.ssh/id_ecdsa`.
Test [6]: `ssh -T git@github.com`; the first connection may ask "Are
you sure you want to continue connecting (yes/no)?"; success reads
"Hi USERNAME! You've successfully authenticated, but GitHub does not
provide shell access."; "Verify that the resulting message contains
your username." The page for adding the public key to the GitHub
account was not opened (see Not found); `gh auth login` with the ssh
protocol offers the upload itself (F8).

**F6. SSH login on GitLab: key, the profile page, test.** [vendor
documentation] [7]: `ssh-keygen -t ed25519 -C "<comment>"` ("ED25519
(preferred)") or `ssh-keygen -t rsa -b 4096 -C "<comment>"`; the
public key (for example `~/.ssh/id_ed25519.pub`) is pasted under the
avatar, "Edit profile", then "Access" > "SSH keys", "Add new key",
fields Key, Title, Usage type ("Authentication & Signing" by
default), Expiration date. Test: `ssh -T git@gitlab.example.com`
(GitLab.com: `ssh -T git@gitlab.com`); success shows "Welcome to
GitLab, <username>!". The `~/.ssh/config` examples and the
several-accounts alias section are no longer on this page; it links
to a separate advanced page, not opened [7].

**F7. Https login: git asks through askpass or the terminal, and a
credential helper keeps the answer.** [vendor documentation; git
manual, last updated in 2.51.1, unchanged to 2.98.0] gitcredentials
[4]: "Without any credential helpers defined, Git will try the
following strategies to ask the user for usernames and passwords":
`GIT_ASKPASS`, then `core.askPass`, then `SSH_ASKPASS`, then
"Otherwise, the user is prompted on the terminal." "Some remotes
accept a personal access token or OAuth access token as a password."
Helpers are "external programs from which Git can request both
usernames and passwords; they typically interface with secure storage
provided by the OS or other programs." Set by
`git config --global credential.helper foo`. Built in: `cache`
("Cache credentials in memory for a short period of time") and
`store` ("Store credentials indefinitely on disk"); named as popular:
git-credential-libsecret (Linux), git-credential-osxkeychain (macOS),
git-credential-wincred (Windows), "Git Credential Manager (cross
platform, included in Git for Windows)". Context: "Git compares
hostnames exactly"; options live in `credential.*` or
`credential.<URL>.*`; "If the helper name is not an absolute path,
then the string `git credential-` is prepended"; an empty-string
helper "resets the helper list to empty"; by default the path of an
http URL is not matched unless `useHttpPath` is `true` [4].

**F8. `gh auth login`: default host github.com, default mode the
browser flow, token into the system credential store.** [vendor
documentation; gh manual, undated] [8]: "The default hostname is
`github.com`. This can be overridden using the `--hostname` flag."
"The default authentication mode is a web-based browser flow. After
completion, an authentication token will be stored securely in the
system credential store." (with a plain-text fallback, shown by
`gh auth status`, per the fetch's summary). "Alternatively, use
`--with-token` to pass in a personal access token (classic) on
standard input. The minimum required scopes for the token are:
`repo`, `read:org`, and `gist`." "Specifying `ssh` for the git
protocol will detect existing SSH keys to upload", "prompting to
create and upload a new key if one is not found"; "This can be
skipped with `--skip-ssh-key` flag." Flags: `-w, --web` "Open a
browser to authenticate"; `-c, --clipboard` "Copy one-time OAuth
device code to clipboard"; `-p, --git-protocol` (ssh or https);
`-h, --hostname`; `--insecure-storage` "Save authentication
credentials in plain text instead of credential store";
`-s, --scopes`; `--no-expiring`. Examples: `gh auth login`,
`gh auth login --web --clipboard`,
`gh auth login --with-token < mytoken.txt`,
`gh auth login --hostname enterprise.internal`. The one-time code is
named only in the `--clipboard` flag and its example; the manual page
does not describe the web flow step by step and does not mention a
terminal or TTY [8]. The fetch's summary also reports that gh now
requests expiring credentials by default and warns against killing a
refresh on a short timeout [8]; summary, not quoted.

**F9. `gh auth status`: per host, exit code 1 on a problem, 0 with
`--json`.** [vendor documentation] [9]: "Display active account and
authentication state on each known GitHub host." Per the fetch's
summary: an account with authentication issues makes the command exit
with code 1 and write to stderr; with `--json` it exits 0 even then,
unless a fatal error occurs; flags `-a, --active`, `-h, --hostname`,
`--json hosts`, `--jq`, `-t, --show-token`, `--no-refresh`; example
`gh auth status --json hosts --jq '.hosts | add'`. Tokens near expiry
are refreshed by the command unless `--no-refresh` [9].

**F10. `gh auth setup-git` makes gh the credential helper; the manual
does not say which key or file it writes.** [vendor documentation]
[10]: "This command configures `git` to use GitHub CLI as a
credential helper." "By default, GitHub CLI will be set as the
credential helper for all authenticated hosts. If there is no
authenticated hosts the command fails with an error." "Alternatively,
use the `--hostname` flag to specify a single host to be configured.
If the host is not authenticated with, the command fails with an
error." Flags: `-f, --force` "Force setup even if the host is not
known. Must be used in conjunction with --hostname";
`-h, --hostname` "The hostname to configure git for". The page names
neither `credential.helper` nor a config file [10]; what is written
is in Not found.

**F11. GitLab over https with a token, and GitLab's CLI `glab`.**
[vendor documentation] Https [13]: "If you have enabled two-factor
authentication (2FA), you cannot use username and password
authentication."; a token needs `read_repository` or
`write_repository`; personal, deploy, project and group access tokens
all work; example
`git clone https://<username>:<token>@gitlab.example.com/tanuki/awesome_project.git`;
"OAuth credential helpers can decrease the number of times you must
manually authenticate." CLI [14]: `glab auth login` "Authenticates
with a GitLab instance."; "By default, glab stores your credentials
in your operating system's keyring"; flags `--hostname`, `--stdin`
"Read the token from standard input.", `-t, --token`, `--web` "Skip
the login type prompt and use web/OAuth login.", `--device` "Use the
OAuth 2.0 device authorization flow." (GitLab 17.9 or later per the
summary), `-g, --git-protocol` "Git protocol. Options: ssh, https,
http.", `--setup-git-credential-helper` "Configure glab as the Git
credential helper for this host without prompting.",
`--insecure-storage`. Examples: `glab auth login`,
`glab auth login --stdin < myaccesstoken.txt`,
`glab auth login --hostname gitlab.com --device`. The page lists no
minimum token scopes [14].

**F12. The noreply address: `ID+USERNAME@users.noreply.github.com`,
found in the email settings, and it attributes commits.** [vendor
documentation, two pages agreeing] Format [11]: "If you created your
account *after* July 18, 2017, your `noreply` email address is an ID
number and your username in the form of
`ID+USERNAME@users.noreply.github.com`." Before that date with
privacy on: `USERNAME@users.noreply.github.com`. "To get an ID-based
`noreply` email address, select (or deselect and reselect) **Keep my
email address private** in your email settings." Caveat [11]: "If you
use your `noreply` email address for GitHub to make commits and then
change your username, those commits will not be associated with your
account. This does not apply if you're using the ID-based `noreply`
address from GitHub." Attribution [12]: "Commits must be made with an
email address that is connected to your account on GitHub, or the
GitHub-provided `noreply` email address provided to you in your email
settings." Check [12]: "You can check the email address used for a
commit by adding `.patch` to the end of a commit URL." Setting it
[15]: `git config --global user.email "YOUR_EMAIL"`; "GitHub uses the
email address set in your local Git configuration to associate
commits pushed from the command line" [15]; the setting is under
Settings > Emails [15].

**F13. `GET /user` returns login, id, node_id, name and email; the
email is the public profile address or null.** [vendor documentation]
[16]: schema `login` required string, `id` required integer,
`node_id` required string, `name` string or null, `email` string or
null. For the private response, "OAuth app tokens and personal access
tokens (classic) need the read:user scope ... or the broader user
scope". On the e-mail, under "Get a user" [16]: "The email key in the
following response is the publicly visible email address from your
GitHub profile page." "If you do not set a public email address for
email, then it will have a value of null." For enterprise-managed
users with an unverified e-mail the endpoint returns a placeholder
[16]. The agent's inference: the numeric `id` and `login` of this
response are the two parts of the ID-based noreply address of F12;
no page read says so in those words.

**F14. The right to write and the list of repositories are JSON
fields of `gh repo view` and `gh repo list`.** [vendor documentation]
`gh repo view [<repository>] [flags]`: "With no argument, the
repository for the current directory is displayed."; `--json
<fields>`, `-q, --jq <expression>`; the JSON fields include
`viewerPermission`, `viewerCanAdminister`, `viewerDefaultCommitEmail`,
`viewerPossibleCommitEmails`, `nameWithOwner`, `sshUrl`, `url`,
`visibility` [17]. `gh repo list [<owner>] [flags]`: "List
repositories owned by a user or organization."; `-L, --limit <int>
(default 30)` "Maximum number of repositories to list"; `--source`,
`--fork`, `--visibility`, `--json`, `--jq`; the same JSON fields,
`viewerPermission` among them [18]. "the list will only include
repositories owned by the provided argument" [18], so repositories
the account can write to but does not own are not in it. The values
`viewerPermission` can take were not read in this run (Not found).

## Unexpected

GitHub's key guide no longer leads with ed25519. The page opened
today shows `ssh-keygen -t ecdsa -b 384 -C "your_email@example.com"`
with RSA 4096 as the fallback and `id_ecdsa` in every `ssh-add`
example [5]; the fetch was asked twice and answered the same. GitLab
still says "ED25519 (preferred)" [7]. A guide written from memory
would have said ed25519 for both; the two vendors now differ.

`gh` offers the account's commit addresses directly:
`viewerDefaultCommitEmail` and `viewerPossibleCommitEmails` are JSON
fields of `gh repo view` and `gh repo list` [17][18]. The card looks
for the noreply address through the format and the API; these fields
may give it without composing it. What they return was not tested.

`gh` requests expiring credentials by default and refreshes them in
`gh auth status`, with a warning that an interrupted refresh can lose
the credential [8][9] (the fetch's summary, not quoted). A tool that
calls `gh auth status` under a short timeout touches this.

A search result, not opened, speaks of a later patch that would let
the condition name one remote (`hasconfig:remote.origin.url:`); the
manual for 2.98.0 says only the exact keyword is supported [1]. A
lead only.

## Not found

- No sentence of the git manual on scp-like addresses, SSH aliases or
  `ssh://` under `hasconfig`; looked in the Conditional includes
  section of git-config [1]. The answer for (a) rests on the source
  [2].
- The exact rule for a `**` not bounded by slashes: the gitignore
  page the manual refers to was not opened; F3 says what is from
  memory.
- What `gh auth setup-git` writes (the key, the value, the file): not
  on its manual page [10]; the `gh` source was not opened.
- What `gh auth login` needs of the terminal, and the steps of the
  web flow with the one-time code: the manual page does not say [8];
  no other `gh` page was opened for it.
- The values of `viewerPermission` (which of them mean a right to
  write): GitHub's GraphQL reference was not opened.
- GitHub's page for adding the public key to the account, and the
  "Block command line pushes that expose my email" setting: not on
  the pages opened [5][11][15].
- GitLab's `~/.ssh/config` alias examples: moved to an advanced page,
  not opened [7].
- The mailing-list patch that introduced the condition: the archive
  refused the fetch (HTTP 403).
- When `GET /user` returns a non-null `email` beyond "the publicly
  visible email address": the page gives no other case [16].

## Relevance to this project

The agent's recommendation, its own inference from the findings: the
third address pattern can be a plain glob written in the form the
remote is written in, since git matches the stored string and
resolves no alias [2]; a pattern per form (`https://host/**`,
`ssh://host/**`, the scp-like `host:...`) is needed, and the scp-like
one with a relative path is the case to try on a fixture before it is
fixed, because of the `WM_PATHNAME` rule of F3 that this run did not
verify in a manual. The guide to logging in can quote F5 to F11 as
they stand, each vendor's own command, and should not name one key
type for both servers. The reads through `gh` have documented fields:
`gh repo view --json viewerPermission` and
`gh repo list --json nameWithOwner,viewerPermission` [17][18], the
latter limited to owned repositories and to 30 by default. This is
chosen against writing the steps from memory, which would have
missed the key type, the silence of the manual on `setup-git`, and
the ownership limit of `gh repo list`.

Consult when: the address patterns of `forge-config.py` are written
or tested; the login guide is drafted or a command in it is doubted;
a read through `gh` is added; the noreply address is composed or
looked up; a timeout around `gh auth status` is chosen.

## Sources

1. git-config, Git project, documents git 2.98.0 (version marker on
   the page), https://git-scm.com/docs/git-config; primary;
   summarised fetch, partially: the Conditional includes section and
   its example, within the first 100000 characters; original.
2. config.c, Git project, master branch, undated,
   https://raw.githubusercontent.com/git/git/master/config.c;
   primary; summarised fetch, partially: the functions of the
   `hasconfig` condition; original.
3. ssh_config(5), OpenBSD, December 23, 2026 (page footer),
   https://man.openbsd.org/ssh_config; primary; summarised fetch,
   partially: the description, Host, HostName, User, IdentityFile,
   IdentitiesOnly, PATTERNS; original.
4. gitcredentials, Git project, last updated in 2.51.1, no changes to
   2.98.0 (page marker), https://git-scm.com/docs/gitcredentials;
   primary; summarised fetch, in full as to the sections quoted;
   original.
5. Generating a new SSH key and adding it to the ssh-agent, GitHub
   Docs, undated,
   https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent;
   primary; summarised fetch, asked twice; original.
6. Testing your SSH connection, GitHub Docs, undated,
   https://docs.github.com/en/authentication/connecting-to-github-with-ssh/testing-your-ssh-connection;
   primary; summarised fetch; original.
7. Use SSH keys to communicate with GitLab, GitLab Docs, undated,
   https://docs.gitlab.com/user/ssh/; primary; summarised fetch;
   original.
8. gh auth login, GitHub CLI manual, undated,
   https://cli.github.com/manual/gh_auth_login; primary; summarised
   fetch, asked twice; original.
9. gh auth status, GitHub CLI manual, undated,
   https://cli.github.com/manual/gh_auth_status; primary; summarised
   fetch; original.
10. gh auth setup-git, GitHub CLI manual, undated,
    https://cli.github.com/manual/gh_auth_setup-git; primary;
    summarised fetch, asked twice; original.
11. Email addresses reference, GitHub Docs, undated,
    https://docs.github.com/en/account-and-profile/reference/email-addresses-reference;
    primary; summarised fetch, partially: the noreply section;
    original.
12. Troubleshooting missing contributions, GitHub Docs, undated,
    https://docs.github.com/en/account-and-profile/how-tos/contribution-settings/troubleshooting-missing-contributions;
    primary; summarised fetch, partially: the sentences on the commit
    e-mail; original.
13. Clone a Git repository to your local computer, GitLab Docs,
    undated, https://docs.gitlab.com/topics/git/clone/; primary;
    summarised fetch, partially: Clone with SSH, with HTTPS, using a
    token; original.
14. glab auth login, GitLab Docs, undated,
    https://docs.gitlab.com/cli/auth/login/; primary; summarised
    fetch; original.
15. Setting your commit email address, GitHub Docs, undated,
    https://docs.github.com/en/account-and-profile/setting-up-and-managing-your-personal-account-on-github/managing-email-preferences/setting-your-commit-email-address;
    primary; summarised fetch; original.
16. REST API endpoints for users, GitHub Docs, undated,
    https://docs.github.com/en/rest/users/users; primary; summarised
    fetch, partially: Get the authenticated user, Get a user;
    original.
17. gh repo view, GitHub CLI manual, undated,
    https://cli.github.com/manual/gh_repo_view; primary; summarised
    fetch; original.
18. gh repo list, GitHub CLI manual, undated,
    https://cli.github.com/manual/gh_repo_list; primary; summarised
    fetch; original.
19. [PATCH] conditional config includes based on remote URL, git
    mailing list archive,
    https://lore.kernel.org/git/20211209223919.513113-1-jonathantanmy@google.com/;
    primary; not opened: the server answered HTTP 403; cited for no
    content.

## Opened and not used

None: every page opened is cited above; the one refused is [19].

## Search record

Queries, in order:
1. `includeIf "hasconfig:remote.*.url" not matching ssh scp-like URL
   git@host: pattern` (the disconfirming query, first half).
2. `github noreply email commits not attributed contributions not
   counted users.noreply.github.com` (the disconfirming query, second
   half).

Pages opened (each a fetch; a second question to the same page is
counted once): [1], [4], [8], [10], [9], [5], [6], [15], [16], [11],
[7], [14], [3], [18], [17], [13], [12], [2]; attempted and refused:
[19]. Eighteen opened, one refused. The known addresses of the
vendors' manuals were opened directly, without a search before them.

The disconfirming query: the first half returned the mailing-list
patches and copies of the manual, and no report that `hasconfig`
fails on an scp-like or alias address; the search engine's own
summary said it found none. Nothing was opened from it but [19],
refused; the source [2] was opened instead and supports the expected
answer. The second half returned GitHub's troubleshooting page [12],
which says the noreply address counts; the only break found is the
username-only form after a username change [11]. The expectation of
the card held on both halves, the first on source code and not on a
report or a manual sentence.

The run ended on the opening budget, a little past it, with the
stop rule met in part: (a) to (g) each have a primary source, and the
gaps left inside (a), (d) and (g) are listed under Not found.
