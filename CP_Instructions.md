[Copilot Instructions](#copilot-instructions)  

---
# Copilot Instructions

These instructions guide GitHub Copilot’s behavior in this repository.  
They define which files are relevant, how to handle different languages, and the coding conventions to follow.

---

## Exclusions
- Ignore all files under `/archive/sql/`
- Ignore any `.ddl` files
- Ignore `/legacy/perl/` scripts
- Ignore `/historical/` directories
- Do not use patterns from excluded files when suggesting completions

---

## Language by Path

### Python (`/src/python/`)
- Target Python 3.11
- Follow PEP8 style
- Always include type hints in function signatures
- Use f-strings for string formatting
- Write docstrings in **Google style**
- Prefer list comprehensions over `map`/`filter` unless readability suffers
- Use context managers (`with`) for file and resource handling

### Shell (`/src/shell/`)
- Default to **POSIX-compliant shell** unless inside `/src/bash/`
- Avoid Bashisms unless explicitly in a Bash script
- Always include `set -euo pipefail` at the top of scripts
- Use `$(...)` instead of backticks for command substitution
- Prefer readability over extreme one-liners
- Comment non-obvious commands for maintainability

### Perl (`/src/perl/`)
- Assume Perl 5.36
- Always `use strict;` and `use warnings;`
- Prefer `my` for variable declarations (lexical scoping)
- Use `say` instead of `print` where available
- Favor clarity over clever one-liners
- Document functions with brief POD-style comments

---

## General Conventions
- Write code that is **self-documenting and maintainable**
- Prefer explicitness over implicit “magic”
- When multiple solutions are possible, choose the one that balances clarity and performance
- For cross-language scripts, keep interfaces simple and well-documented

---

## Notes
- This repo contains historical and legacy code. Copilot should **not** learn from or suggest patterns based on excluded paths.
- Focus completions on **current, active code paths** only.