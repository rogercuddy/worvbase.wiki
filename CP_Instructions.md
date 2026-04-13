[Copilot Instructions](#copilot-instructions)  
[Second Version Note](#second-version-note)  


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


## Second Version Note

# Copilot instructions for this repository

## Project overview
This repository contains a Python application/library.
Optimize for clarity, correctness, and maintainability over cleverness.

## Python conventions
- Use Python 3.11-compatible code.
- Prefer idiomatic Python and the standard library when practical.
- Follow existing project patterns before introducing new abstractions.
- Keep functions small, focused, and easy to test.
- Use type hints when they improve readability.
- Prefer explicit code over implicit behavior.

## Code organization
- Keep business logic separate from I/O, transport, and framework code.
- Prefer pure functions where practical.
- Avoid unnecessary abstraction or overengineering.
- Match the existing directory structure and module layout.
- Reuse established naming, error-handling, and data-flow patterns in the repository.

## Testing
- Use pytest for all tests.
- Write tests for new behavior and regressions.
- Prefer behavior-focused tests over implementation-specific tests.
- Keep each test focused on one scenario or edge case.
- Use parameterized tests when multiple inputs should produce similar outcomes.
- Use fixtures for shared setup, reusable test data, and dependency injection.
- Keep fixtures small, explicit, and composable.
- Place shared fixtures in conftest.py when they are reused across multiple test files.

## Mocking and isolation
- Mock external systems in unit tests, including HTTP APIs, databases, queues, filesystem access, clocks, randomness, and environment variables.
- Do not make real network calls in unit tests.
- Mock the boundary, not the logic under test.
- Prefer pytest fixtures, unittest.mock, or pytest-mock for patching and assertions.
- Use fakes or in-memory substitutes when they are simpler and clearer than mocks.
- Keep tests deterministic and isolated from external dependencies.

## Reliability and error handling
- Handle expected failures explicitly.
- Raise clear exceptions with actionable messages.
- Avoid swallowing errors unless there is a documented reason.
- Prefer predictable behavior and stable interfaces.
- Preserve backward compatibility unless the task explicitly requires a breaking change.

## Documentation and maintenance
- Update docstrings and comments only when they add real value.
- Keep README or related documentation in sync when behavior changes.
- If a change affects public behavior, update or add tests in the same change.
- Do not introduce new dependencies unless they are clearly needed.

## Copilot guidance
- When generating code, choose the simplest correct solution.
- When generating tests, include fixtures and mocks as needed.
- When unsure about repo-specific conventions, follow existing code in the repository.
- Prefer small, reviewable changes that fit the current codebase.

