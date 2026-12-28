# Skill: Set Up This Machine

## When to Use

A new computer, a fresh clone of the vault, or a path in `CLAUDE.local.md` that no longer exists. The vault
itself is portable; only this computer's paths are local.

## The Idea

Machine-specific values for the parent vault live in one file: `CLAUDE.local.md` at the vault root (ignored
by git; template: `CLAUDE.local.example.md`). Notes name a variable from that file and never an absolute path
on one computer. An empty variable means that project or tool is not on this machine. The default clone root
is `SOURCE_REPOS`: a new checkout goes there unless its variable says otherwise.

A shared project is its own repository and keeps its own `CLAUDE.local.md` next to its notes, because it must
work when a teammate clones it without this vault. That file carries the person and code path for the shared
project; follow the project's `README.md` and do not copy those values into the parent's list.

## Steps

1. **Fill this vault's list.** Copy `CLAUDE.local.example.md` to `CLAUDE.local.md` in the vault root. Fill in
   the Git Bash form of each checkout and tool that is on this machine. Add a variable for each project
   directory or executable the notes refer to, and leave the rest empty. Do not commit the filled file.
2. **Clone what is missing.** Clone each repository the list names into `SOURCE_REPOS`, or into the path its
   variable gives. If a repository is already on the machine, write its current path in the variable instead.
   The vault does not care where it lives.
3. **Check every filled path.** From the vault root in Git Bash:

   ```bash
   grep -E '^[A-Z][A-Z0-9_]*="[^"]+"' CLAUDE.local.md | while IFS= read -r line; do
     eval "$line"; name=${line%%=*}; p=${!name}
     [ -e "$p" ] && echo "ok   $name" || echo "MISSING $name -> $p"
   done
   ```

   Lines are read in order, so a path may build on one above it: `ACME_API="$SOURCE_REPOS/acme-api"`.

   Every filled path must print `ok`. A path that is only on another computer's list prints `MISSING` here:
   fix it or empty it.
4. **Set up shared projects separately.** For each shared project you work in, follow its `README.md`:
   copy its own `CLAUDE.local.example.md` to `CLAUDE.local.md` and set the owner and code path there.
5. **Nothing here is committed.** `CLAUDE.local.md` is ignored in this vault and in each shared project.
