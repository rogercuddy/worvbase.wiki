


- “Always assume the project uses virtual environments and relative imports, not sys.path hacks.”  
- “Prefer `pathlib.Path` over `os.path` for all filesystem operations.”  
- “Use type hints everywhere, including return types.”  
- “Use `logging` instead of print statements; configure a module‑level logger named after the file.”

- “When writing functions that touch external systems, wrap operations in try/except and raise custom exceptions.”  
- “Use `ValueError` for invalid arguments and `RuntimeError` for unexpected states.”  
- “Never swallow exceptions silently.”

- “Prefer dataclasses for structured data instead of bare dictionaries.”  
- “Use `Enum` for mode flags, states, and categories.”  
- “Use `NamedTuple` only when immutability is required.”

- “Use pytest, not unittest.”  
- “Use fixtures for setup, not class‑based tests.”  
- “Prefer parametrized tests for multiple input/output pairs.”  
- “Mock external services using pytest‑mock.”

- “Use Google‑style docstrings with Args, Returns, Raises.”  
- “Include a short example in docstrings for public functions in library files (files under lib/ ) ”  
- “Keep functions under 60 lines unless there is a really good reason not to; break into helpers when needed.”

- “Prefer list comprehensions over map/filter.”  
- “Prefer f‑strings over format().”  
- “Avoid clever one‑liners; clarity over brevity.”  
- “When generating examples, assume Python 3.11.”

# Python Coding Instructions for Copilot

- Use Python 3.12 features when appropriate.
- Always include type hints and Google-style docstrings.
- Prefer pathlib.Path for filesystem operations.
- Use dataclasses for structured data; use Enum for states/modes.
- Use logging instead of print.
- Use pytest with fixtures and parametrization for tests.
- Prefer clarity over cleverness; avoid unnecessary one-liners.
- Use f-strings for formatting.
- Handle errors explicitly; never swallow exceptions.
- Use async only when dealing with I/O-bound tasks.
- Never construct SQL queries via string concatenation.
