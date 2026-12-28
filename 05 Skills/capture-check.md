# Skill: Capture Check

Make the agent ask, on its own, whether what a session produced belongs in the vault — before you have
to remember to ask for it.

## When to Use

Run this check **without being asked**, the moment any of these becomes true:

- **Material was ingested to do a task** — a recording (audio or video), a design image, an analysis
  document, a screenshot, a transcript. Something entered the session from outside the code.
- **A task is almost done** — implementation finished, waiting for review, QA, merge, or a demo.
- **A procedure fought back** — multi-step tooling, a workaround, anything that failed twice before it
  worked.
- **A decision was made** and an alternative was rejected for a stated reason.
- **A standing instruction was given** — "always…", "never…", "from now on…".

These fire mid-session. Waiting for the end of the session is how they get lost.

## Steps

1. **Collect the candidates.** For each: one line of what it is, and the folder it would go to —
   `01 Projects/<Project>/10 Knowledge/`, `03 Snippets/`, `04 Learning/`,
   `01 Projects/<Project>/02 Architecture & Decisions/`, that project's `03 Build Log/`, or its `STATE.md`.
2. **Ask once, as one short list.** No essay, no per-item negotiation, no options the user has to decode:

   ```
   From this session, worth keeping in the vault?
   1. 01 Projects/<Project>/10 Knowledge/ — <the rule, in a few words>
   2. 03 Snippets/ — <the procedure or command>
   3. 01 Projects/<Project>/02 Architecture & Decisions/ — ADR for <decision>
   4. nothing
   ```

   Say which you recommend and why in one clause. Do not pad the list to look thorough.
3. **Write only what was approved.** A note without approval, or a commit without approval, is forbidden by
   the root `CLAUDE.md`. Apply [[capture-rule]] to write a knowledge note, and propose a commit message in
   English.
4. **Approval is per item.** "Add the snippet" approves the snippet, not the whole list. Ask again about
   the rest, briefly.
5. **If nothing earned a place, say nothing.** An empty vault beats a cluttered one.

## What this is not

- Not permission to write on your own initiative.
- Not a periodic or nightly report — it fires in the session where the work happened, and only then.
- Not `[[capture-rule]]`: that one writes the note once approved. This one decides **whether** to ask and
  **when**.

## Why it exists

The reminder the user cannot be depended on to give. Both sides forget — the user because the task is
what they are thinking about, the agent because the next request replaces the last. A trigger tied to
what just happened beats memory on either side. **The ask is the deliverable**; the note is a bonus.
