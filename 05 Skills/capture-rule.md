# Skill: Capture Rule

Turn a gotcha, a root cause or a standing instruction found during a session into a rule note that
the next session — in this project or another — will find.

## When to Use

- A bug's root cause was found and it can happen again.
- Something "worked" while being wrong (green build, silent zero, swallowed exception).
- The user gave a standing instruction ("always…", "never…").
- The user approved it from the end-of-session list in the root `CLAUDE.md`.

## Steps

1. **Check it is not already written.** Search the registry, `02 Knowledge/(C) Knowledge — Index.md`, for
   the same subject.
   - **This project already holds it:** extend that note, then do step 6.
   - **Another project holds it:** copy that file unchanged into this project's `10 Knowledge/`, add this
     project to the rule's row in the registry, and go to step 5. Do not write a second version.
2. **Decide where it belongs.** A rule that could apply in any other project goes to this project's
   `10 Knowledge/(C) <Area> — The <Name> Rule.md`. A convention that makes no sense outside this project
   goes to the project's `05 System/` instead, and stops here.
3. **Use the house format:**

   ```markdown
   <!-- Created YYYY-MM-DD. -->
   # <Area> — The <Name> Rule

   **Written:** YYYY-MM-DD, <what triggered it>
   **Related:** [[<another rule in this project's 10 Knowledge>]]

   <The rule in one or two sentences, in bold where it matters.>

   ## Why
   <The mechanism — what actually happens, with the code or query that shows it.>

   ## How to check
   <A command or a search that finds every violation.>
   ```

   Write it in general form and in English: no project's names, paths, tickets, counts or people. Use generic
   examples (`Order`, `Thing`). This is what keeps the copies in different projects identical. A **Related**
   link only names a rule this project also holds; copy that rule in if it is missing.
4. **Register it.** Add a row to the registry: rule name, topic, the projects that hold a copy.
5. **Link from the project.** Add a row to `10 Knowledge/(C) <Project> — Knowledge Used.md`, with only what is
   true here: file paths, the local shape to copy, ticket or checklist ids, counts. Link the rule from the
   session's build-log note.
6. **Changing a rule changes every copy.** The registry lists them. Apply the same edit to each, in this
   session, then run the drift check in the registry: it must print nothing.

Measured numbers only: a count in a `Knowledge Used` row comes from a command run in this session.
