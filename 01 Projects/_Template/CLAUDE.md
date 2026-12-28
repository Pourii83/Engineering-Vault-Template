# {{NAME}} — {{ONE_LINE_DESCRIPTION}}

{{WHAT_AND_FOR_WHOM}}


## Root Vault

This project inherits from `{{VAULT_ROOT}}/CLAUDE.md`. **If that file is not already in your context, read it
now.** If it cannot be found, stop and tell me before doing anything else. Where the two disagree, this
project's file wins for project work.


## Claude's Role

{{CLAUDES_ROLE}}


## Where Things Are

```
{{CODE}}                          ← source (git repo)
01 Projects/{{NAME}}/             ← this vault
```


## Technical Baseline (measured {{DATE}})

{{STACK_VERSIONS_READ_FROM_THE_PROJECT_FILES}}


## Conventions

- `(C)` prefix on notes an agent creates.
- Code, comments and file names in English.
{{PROJECT_RULES}}


## Folder Structure

```
├── STATE.md                       ← Now, next, deferred. Read it first
├── COMMANDS.md                    ← Build, run and test commands
├── 00 Inbox/                      ← The brief as received, open questions
├── 01 Specs & Domain/             ← Requirements, domain terms
├── 02 Architecture & Decisions/   ← ADRs: (C) ADR-NNNN - <Decision as a sentence>.md
├── 03 Build Log/                  ← One note per session: YYYY-MM-DD — <what happened>.md
├── 04 Shipped/                    ← What reached users, with the commit
├── 05 System/                     ← Project-only conventions
├── 06 Skills/                     ← Project workflows
├── 07 Attachments/                ← Images, PDFs, drawings
├── 08 Iteration Logs/             ← Checklists for a repeated migration or review
├── 09 Findings/                   ← Audit findings and their register
└── 10 Knowledge/                  ← The engineering rules this project uses, and their index
```


## Knowledge

The engineering rules this project uses live in its own `10 Knowledge/`, so the folder can be shared on
its own. Index, with what is true only here: [[(C) {{NAME}} — Knowledge Used]]. A new rule goes in that
folder with a row in the index; a rule another project already has is copied in, not rewritten — see
[[capture-rule]].


## Current Status

Where the project stands, what is next and what is deferred: `STATE.md` in this folder. Read it first.
The last change: `git -C "{{CODE}}" log --oneline -10`.
