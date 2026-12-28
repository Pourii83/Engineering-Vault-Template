# Skill: New Project

Create a project's entry in `01 Projects/<Name>/`: either a full documentation vault, or a pointer to a
vault that lives in the code repository.

## Before Anything — The Priority Check

Read [[Priorities]]. If the new project is not committed work, say plainly that it competes with what is
above it on that list, and ask for the reason it exists now. Continue only on a clear answer.

## Interview (one question at a time, skip what is already known)

1. **Name** — folder name under `01 Projects/` (PascalCase, ASCII).
2. **What and for whom** — one paragraph.
3. **Track** — own product, client, in-house team, or free time.
4. **Stack** — framework and version, database, front end. "Undecided" is an answer; record it as an open question.
5. **Code location** — repository path and remote. Add the checkout to the vault's `CLAUDE.local.md` under a
   stable variable and use that variable in the project notes, never the absolute path. If there is none yet,
   recommend `git init` before the first line of code.
6. **Vault kind** — ask this with AskUserQuestion:
   - **Full** — the documentation lives in `01 Projects/<Name>/`. Choose it for most projects.
   - **Pointer only** — the documentation lives inside the code repository and is committed with the code;
     `01 Projects/<Name>/` holds only a pointer. Choose it when the notes must ship with the code.
   - **Own repo (shared)** — a full vault that is also its own git repository, shared with other people
     who keep their own vaults. Choose it when a team shares the notes but not your whole vault.
7. **Claude's role** — writes the code, completes half-built work, or reviews.
8. **Done** — what "shipped" means for this project, concretely.
9. **Language** — conversation language and who the end user is (sets how technical the explanations are).

Then follow the section for the chosen kind, and finish with **Register It**. For **Own repo**, do
**Full Vault** first, then run [[share-project]].

## Full Vault

```bash
cp -R "01 Projects/_Template" "01 Projects/<Name>"
```

In the copy:

1. Rename `10 Knowledge/(C) {{NAME}} — Knowledge Used.md`, using the project's name.
2. Replace every `{{PLACEHOLDER}}` in `CLAUDE.md`, `STATE.md` and that note. `{{VAULT_ROOT}}` is the relative
   path from the project folder to the vault root, `../..`. `{{CODE}}` is the `$` plus the checkout's variable
   name in `CLAUDE.local.md` (for example `$ACME_API`); add its path to that local file first if it is not
   listed. Fill the technical baseline from the project's files, not from memory; if there is no code yet,
   say so.
3. Check that nothing is left, from inside the copy: `grep -rl "{{" .` must print nothing.

Keep all the folders, even empty.

Create `<code path>/CLAUDE.md` in the code repository, and ask before overwriting one that already exists:

```markdown
# <Name> — pointer

The documentation for this project lives in the vault, not here:

**`<vault absolute path>/01 Projects/<Name>/CLAUDE.md`** — read it first.

Do not let project knowledge accumulate in this file; it is a pointer and nothing else.
```

## Pointer Only

Do not copy `_Template` into `01 Projects/`. Create only `01 Projects/<Name>/CLAUDE.md`:

```markdown
# <Name> — pointer

The documentation for this project lives in its repository, not here:

- Repository: <remote>, checked out at `<code path>`
- Vault: `<code path>/Vault/`

Do not add notes here: a second copy would drift from the real one without anyone noticing.
```

Copy `_Template` to `<code path>/Vault/` and fill it as in **Full Vault**, with these differences: its `Where
Things Are` names the repository path, and `{{CODE}}` is that literal path rather than a `$` variable, because
this copy lives outside the parent vault and cannot read its `CLAUDE.local.md`. Keep `{{VAULT_ROOT}}` as the
absolute path to the parent vault's root so the link there still resolves. Its rules live in
`<code path>/Vault/10 Knowledge/` like any other project's; add each one to the registry in the root
`02 Knowledge/` under the project's name.

## Register It

Add a row to [[Projects]] (project, what, stack, code, vault, vault kind, track), and add the project to
[[Priorities]].

## Confirm

Show the created tree, the open questions recorded, and the next concrete step.
