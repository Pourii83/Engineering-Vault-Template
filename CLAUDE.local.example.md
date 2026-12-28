<!-- Template: copy to CLAUDE.local.md (not committed) on every machine and fill it in.
     CLAUDE.local.md is this vault's private list of local paths and tools. Notes name its variables and
     never an absolute path on one computer. Use Git Bash (POSIX) form: /c/Users/..., not C:\Users\...;
     leave a value empty when the project or the tool is not on this machine.
     Steps: 05 Skills/setup-machine.md. A shared project keeps its own CLAUDE.local.md; see share-project. -->

# Local — this machine

This machine's paths for this vault. It is not committed. A shared project is its own repository and keeps
its own `CLAUDE.local.md` next to its notes; this file belongs to the vault that owns it.

```bash
# ---- clone root (Git Bash form) ----
SOURCE_REPOS=""         # default home of code checkouts, e.g. /c/Users/<you>/source/repos

# ---- code checkouts ----
# Add one variable per checkout the vault's notes refer to. An empty variable means that project is not
# on this machine. Keep the name stable: notes and COMMANDS.md refer to the same variable.
# ACME_API=""           # Acme — HTTP API
# ACME_WEB=""           # Acme — web client

# ---- tools ----
# Executables or their folders, when a note calls a tool by variable.
# SQLCMD=""             # sqlcmd.exe
# FFMPEG=""             # folder holding ffmpeg and ffprobe
```

## Notes for this machine

Anything a session should know about this computer: ports already taken, where a local database or an
emulator runs, a known baseline error. It goes here, not in shared notes. A project that is not cloned yet
stays empty here until it is.
