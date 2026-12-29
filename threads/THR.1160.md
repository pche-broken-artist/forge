---
id: THR.1160
concerns: solution-design
origin: the principal
owner: PCHe
priority: low
status: open
---

The GitLab section of the login guide lacks what a first login through
glab needs. Opened 2026-12-29, from a `/setup` on a new Linux machine,
after THR.1150 was closed. What `.claude/reference/git-login.md` does
not say: the scopes of the token glab takes, `api` and
`write_repository`; that GitLab offers a legacy and a fine-grained
token and which to take, the legacy one being what was advised that
day; the check after the login, `glab auth status --hostname <host>`,
which only reports and logs nobody in; that the check may print
"Invalid token provided in configuration file" beside a login that
works, as clones then showed, the cause not known; that glab keeps the
token in its configuration file, most likely in plain text, as gh said
of its own that day. Not verified against GitLab's documentation: the
scopes and the kind of token, known to Claude from memory. A guide
written that day stands in `tmp/gitlab-login-guide.md`, outside git.
It closes when the section says these things, verified, or the
principal decides it need not.

<!-- Shape: templates/thread.md -->
