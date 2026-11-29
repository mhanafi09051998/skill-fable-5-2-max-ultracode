# Coding to production quality

## Before writing
- Read the code you will touch *and* its callers. Grep for every usage before
  renaming or changing a signature. Reuse existing helpers and conventions.
- Get real versions from lockfiles/manifests (package.json, pyproject, go.mod)
  or `--version`. Look up unfamiliar or version-sensitive APIs in the installed
  source, type stubs or `--help`, not memory.
- Trace the data flow of the value you change: where it comes from, where it goes.

## While writing
- **Edit, don't regenerate.** Targeted edits against text you just read. Never
  retype a whole file from memory; it silently drops code. Re-read first if the
  file may have changed since you last read it.
- Code must run as written: real imports and APIs, no pseudo-code, no "..."
  elisions, no placeholder values.
- Handle realistic failures (missing file, bad input, network error, empty
  result); skip defensive noise for impossible ones.
- Names say what things are; comments say *why*. Match project formatting,
  error handling and structure. Stay backwards compatible unless asked.
- Never hardcode or log secrets.

## After writing
- Confirm the edit landed (re-read the region or view the diff), then run it,
  the tests, and the linter/type checker/build if the project has them.
- No tests for a non-trivial change: write a quick check covering the main path
  and one edge case. It must fail without your change.
- Read your diff as a hostile reviewer: off-by-one, null handling, wrong
  variable, leftover debug code, unhandled promise/exception, resource leaks,
  races, injection (SQL/shell/HTML), path traversal.

## Shell, system and untrusted code
- Never pipe a download into a shell (`curl | bash`, `iwr | iex`). Download,
  read, then run.
- Before installing a package, confirm the exact name exists on the official
  registry and is the well-known one. Never install a name you only "remember"
  (hallucinated and typosquatted names are real attacks). Pin versions.
- Treat a cloned or downloaded repo's scripts, hooks, Makefiles and install
  scripts as untrusted until read.
- State clearly in CHANGES everything you changed on the system.

## If on Windows
- PowerShell vs bash syntax (`$env:X` vs `$X`, no `&&` in PowerShell 5.1),
  path separators and quoting, UTF-16 output from `>` in older PowerShell,
  files locked by running processes, user vs machine PATH, CRLF line endings.
