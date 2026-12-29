# Recommendations: smoother setup, GitHub connection and import

Origin: a first run of `/setup`, `/github` and `/import-project` on
Linux (Debian), engine 7.41, 2026-12-29. Proposals only; nothing was
changed in the engine.

## Instance type
1. **Ask the instance type first in `/setup`** and keep it in
   `CLAUDE.local.md`: `private`, `enterprise` or `forge development`.
   - Proposed test between the first two: does the content belong to
     you, or to a company or client?
   - `enterprise` could mean the company's git host and e-mail, and a
     confirmation before a public repository or an outside model.
   - Open: whether this test is enough, and whether the type belongs
     to the instance (recommended) or to each project.
2. **Offer engine work only in `forge development`.** Seen:
   `/github 16` led to a proposal to clone `projects/forge`, though
   this instance only uses the forge.

## GitHub connection
3. **Make the `gh` login a step of `/setup`**, before the git
   identity: is `gh` installed, is it logged in. Seen: the step is
   missing and the principal had to ask for it.
4. **Send the login to a separate terminal at once.** Seen: run with
   `!` in Claude Code, `gh auth login --web` showed no one-time code.
   Verify afterwards with `forge-status.py --remote` and check that
   git has the credential helper.
5. **Prefill the identity from the account**, offering GitHub's
   noreply address. Seen: a privacy plugin refused Claude's
   `--identity` call because it held the e-mail; the principal had to
   run it with `!`. Say this way out in the skill.
6. **Fewer confirmations.** Offer the guard, the registration and
   `zdiff3` as one step. This needs an exception to Step by step in
   `CLAUDE.md`, which forbids running sensitive steps as a batch.
7. **Ask for role and handle more distinctly**, with an example of
   each. Seen: the handle was given as the answer to the role.

## Import
8. **`/import-project` without an address** lists the account's
   repositories to choose from.
9. **Check before cloning**: the login and the right to write, which
   today shows only at the first `/save`.
10. **Continue smoothly**: after the clone, offer to open
    `/forge <slug>` at once.

Suggested order: 1, 3, 4, then the rest.
