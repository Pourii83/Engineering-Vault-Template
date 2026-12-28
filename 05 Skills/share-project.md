# Skill: Share Project

Turn a project's vault into its own git repository that a team shares, so each person's state and build log stay
theirs and nobody spends a session resolving merge conflicts. The knowledge (rules, decisions, findings) stays shared.

## When to Use

- A project's notes are to be shared with other people who keep their own vaults.
- `new-project` was run with the vault kind **Own repo (shared)**.
- A teammate sends their copy of a shared project's notes, and the two have to be merged (see **Merging a Copy**).

## The Model

| Where | Who edits | What it holds |
|---|---|---|
| `00 Team/<Name>/` | only `<Name>` and their agent | `STATE.md` and `Build Log/` |
| everything else | anyone | shared knowledge: specs, ADRs, findings, rules, checklists, commands |
| `CLAUDE.local.md` | nobody else; never committed | who runs sessions on this machine, where the code is, the parent vault |

- Work is logged in the folder of the person who did it, whatever the task. Hand-offs go in a `## For <Name>` section
  of your own `STATE.md`; the other person moves them into theirs.
- Shared notes hold no machine paths and no personal state: code is named by repository, and paths come from
  `CLAUDE.local.md`.
- Index notes (`*Register.md`, `*Knowledge Used.md`) merge with `merge=union`, so rows added on both sides are kept.
- `.githooks/pre-commit` refuses a commit that touches another person's `00 Team/` folder.

## Steps

1. **Names.** Ask for the owner's name (the folder under `00 Team/`; ASCII, no spaces) and each teammate who will
   use the vault. Ask whether a remote exists; create one only if asked, and private by default.
2. **Copy the kit** over the project folder, without overwriting anything that exists:

   ```bash
   cp -Rn "01 Projects/_Template-Shared/." "01 Projects/<Name>/"
   ```

   Rename `00 Team/{{OWNER}}/` to the owner's name, and fill `{{NAME}}`, `{{OWNER}}`, `{{REMOTE}}` and `{{DATE}}`.
   If the project already has a `.gitignore` or `.gitattributes`, merge the kit's lines into it instead.
3. **Move the personal state.** The project's `STATE.md` content goes into `00 Team/<Owner>/STATE.md`; the root
   `STATE.md` becomes the kit's signpost. Existing `03 Build Log/` notes stay where they are as the team's history:
   new logs go in `00 Team/<Name>/Build Log/`. Wiki-links resolve by name, so moving a note breaks none; check for
   path references with `grep -rn "03 Build Log/"`.
4. **Remove machine paths from shared notes.** `grep -rnE '[A-Z]:[\\/]|/c/Users' --include=*.md .`, excluding
   build logs (history) and `00 Team/`. Replace each with a path from the repository root, or a variable named in
   `CLAUDE.local.example.md` (`$CODE`, or one per repository). Commands in `COMMANDS.md` use the variables.
   Then replace the parent vault's own variables (`$ACME_API`, …), which [[new-project]] put in `CLAUDE.md` and
   `STATE.md`: a teammate does not have that list. `grep -rnE '\$[A-Z][A-Z0-9_]+' --include=*.md .` must show
   only variables named in this project's `CLAUDE.local.example.md`.
5. **Write `CLAUDE.local.md`** for this machine from the example, with the parent vault set to this vault's
   `CLAUDE.md`. Replace the project `CLAUDE.md`'s **Root Vault** section with the block below.
6. **Make it a repository.** `git init` inside the project folder (if needed), add the remote, and add
   `01 Projects/<Name>/` to this vault's `.gitignore`. Set **Vault kind** to *Own repo* in [[Projects]].
7. **Mark the hook executable**: `git update-index --chmod=+x .githooks/pre-commit` after the first `git add`.
   Make the first commit **before** turning the hook on (it creates folders for other people when merging a
   copy), then `git config core.hooksPath .githooks`. Commit and push only after the user approves.
8. **Tell the teammates** to follow the project's `README.md`: clone, write their own `CLAUDE.local.md`, turn on
   the hook, create their folder.

The block for the project `CLAUDE.md`, replacing its **Root Vault** section:

~~~markdown
## Shared Vault — Who Writes Where

This folder is its own git repository, shared by the team. It works on its own: everything a session needs is
inside it, including the engineering rules in `10 Knowledge/`.

**First, who is running this session.** Read `CLAUDE.local.md` next to this file. It is not committed: it names
the person (`Owner:`), where their code clones are, and their parent vault if they have one. Read that parent
vault's `CLAUDE.md` too, if it is not in your context. Where the two disagree, this file wins for project work.
**If `CLAUDE.local.md` is missing, stop and ask for it** (template: `CLAUDE.local.example.md`).

**Ownership is by folder.**

| Where | Who edits | What it holds |
|---|---|---|
| `00 Team/<Name>/` | only `<Name>` and their agent | `STATE.md` (now, next, deferred, done), `Build Log/` |
| everything else | anyone | shared knowledge: specs, ADRs, findings, rules, checklists, commands |

- **Work is logged in the folder of the person who did it, whatever the task.** If you finish part of a
  teammate's task, the build log and the state entry go in *your* `00 Team/<you>/`. Never write in another
  person's folder.
- **Hand-offs go in your own state.** A `## For <Name>` section in *your* `STATE.md`: what you did, and what they
  need to change. At the start of a session, read the `## For <you>` sections in everyone else's `STATE.md`.
- **No personal facts in shared notes.** A branch you are on, a machine path, your clone's commit: those go in your
  folder or in `CLAUDE.local.md`.
- **Shared notes are edited in place, in small changes.** When two people improve the same rule at once, the
  conflict is a real disagreement to settle, not noise.

**Sync.** At the start: `git pull --rebase`. At the end: commit only your own changes, `git pull --rebase`, push.
Index notes merge with `merge=union` (`.gitattributes`); after a pull, check that no count or total row appears twice.

**Guard.** `.githooks/pre-commit` refuses a commit that touches another person's `00 Team/` folder. Turn it on once
per clone: `git config core.hooksPath .githooks`. Setup for a new teammate: `README.md`.
~~~

## Merging a Copy

When a teammate's copy of the notes arrives as a folder (not through git):

1. Compare it with the repository: `diff -rq --strip-trailing-cr <repo> <copy> -x .git`.
2. Filter out the noise before reading: the copy usually has its own machine paths and header comments. Normalise
   those on a scratch copy, then diff again; what is left is the real change.
3. Their state and new build logs go into `00 Team/<Teammate>/` unchanged. New rules and edits to shared notes are
   merged into the shared notes; a rule is checked against the registry like any other (see [[capture-rule]]).
4. Show the user the list of what came from each side before committing.

## Confirm

Show the tree of `00 Team/`, the `git status`, and the steps the teammates have to take.
