# Engineering Vault Template

A plain-Markdown home for a developer's work: one documentation folder per project, plus the rules, snippets
and lessons shared between them. It works with Claude Code, and opens in any editor.

## Set It Up

1. Copy this folder to where you want your vault, and rename it.
2. Open that folder in Claude Code.
3. Say: **run the setup-vault skill in 05 Skills**
4. On each machine, copy `CLAUDE.local.example.md` to `CLAUDE.local.md` and fill in that computer's code
   checkouts and tools. It is ignored by git; notes name its variables instead of absolute paths. Follow
   the `setup-machine` skill for the check.

The setup asks about your stack, how you work and how you want Claude to behave, then fills in the
placeholders, and can set up git and your first project. Nothing is committed without your approval.

## How It Grows

- **Start a project:** run the `new-project` skill.
- **Keep a lesson:** at the end of a session Claude proposes what is worth keeping, and applies only what you
  approve. To add one directly, run the `capture-rule` skill.
- **Capture while it is fresh:** when material is ingested, a task is nearly done, a procedure fights back,
  or a decision or standing instruction appears, the `capture-check` skill asks whether it belongs in the
  vault in that same turn.
- **Pick up later, in any tool:** read the project's `STATE.md`.
- **Share a project with a team:** run the `share-project` skill. The project becomes its own git
  repository; each person writes only in their own `00 Team/<Name>/` folder, so nobody fights merge
  conflicts over state, and the rules and findings stay shared.

There is no weekly routine. Fill only what you use; empty folders cost nothing.

## Layout

```
CLAUDE.md       How Claude works here and how the vault is organised
CLAUDE.local.example.md  Template for the private, per-machine paths and tools list
Person.md       Who you are as a developer, and your failure modes
00 Now/         Priorities, this week, open decisions, risks
01 Projects/    Projects.md (the index), one folder per project, _Template/, _Template-Shared/
02 Knowledge/   The registry of rules: which project holds a copy of which
03 Snippets/    Reusable code and one-liners
04 Learning/    Courses and books, with takeaways and where you applied them
05 Skills/      setup-vault, setup-machine, new-project, capture-rule, capture-check, share-project
99 Archive/     Stopped projects
```
