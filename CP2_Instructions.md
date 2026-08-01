*Thinking...*

> I'm planning a comprehensive tutorial on GitHub Copilot instructions files, specifically covering the `.github/copilot-instructions.md` file that works across Copilot Chat and code review features in VS Code, Visual Studio, and other supported editors.
> 
> I need to correct an important misconception though — the user's requested structure with nested `.github/copilot-instructions.md` files in subdirectories like `migrations/.github/copilot-instructions.md` won't actually work. The real mechanism for scoped instructions in VS Code is `.github/instructions/<name>.instructions.md` files with `applyTo` frontmatter using glob patterns to target specific directories. I should address this honestly since the tutorial emphasizes accuracy and acknowledging limitations. I'll also cover the `github.copilot.chat.codeGeneration.instructions` settings in VS Code and personal/organization-level instructions on github.com, plus note that instructions historically don't affect inline completions. When there's a conflict between personal, repository, and organization instructions, the priority order is personal first, then repository, then organization. In VS Code, repository instructions and `.instructions.md` files get combined together. Instructions are injected directly into the prompt as context, consuming tokens, with no special conflict resolution beyond concatenation.
> 
> The user wants a specific structure with timing sections, so I'll follow that while correcting the scoped-file mechanism to be factually accurate. I need to use `.github/instructions/*.instructions.md` with `applyTo` globs and explicitly call out that nested `.github` directories don't work—that's a common misconception developers hit. I'm planning to deliver three templates (minimal, standard, comprehensive), a couple of scoped examples, a diagnostic script to verify files are discoverable and have valid frontmatter, a migration guide, and a section addressing developer concerns. The whole thing should be prose-heavy rather than heavily structured. those as blockquotes. I'm thinking through the scope here—the user wants a comprehensive example file plus templates, which will be substantial. I'll aim for a thorough annotated example around 150-200 lines with shorter template variations, keeping it detailed but not overwhelming. Now I'm mapping out the structure: starting with foundations about what instructions actually do and their limitations, then covering file locations and organization.
> 
> I'm also considering the precedence rules for how instructions layer together and the token budget constraints. For the main file itself, I'll organize it by identity and stack first, then break it down by technology—Python, Bash, Oracle databases (noting that cx_Oracle is what the user mentioned, though I could reference the newer oracledb successor), and other relevant tools.
> 
> For scoped files, I need to clarify the `.github/instructions/` structure with `applyTo` frontmatter to avoid confusion about nesting. When both a general and scoped file apply, they concatenate rather than override, so I should warn against contradictions and show how to explicitly state exceptions if needed. I'll include a concrete example for something like migration-specific instructions.
> 
> On the advanced side, I'm thinking through markdown structure and whether XML-like tags are necessary—plain markdown headings should work fine with imperative voice. I also want to cover negative constraints with reasoning and touch on versioning practices, especially for monorepos where `applyTo` globs help target specific directories.
> 
> Now I'm outlining the measurement approach: establish a baseline with a test suite, then compare before and after results with logged examples, and use temporary file renames for A/B testing.
> 
> For governance, I'm adding a PR checklist, onboarding guidance, and documenting anti-patterns to watch for. The deliverables section includes minimal and standard templates, scoped examples for migrations, tests, and ETL workflows, plus a diagnostic script that validates file existence, checks YAML frontmatter syntax, warns on excessive length, and catches nested `.github/copilot-instructions.md` files that won't be picked up. I'll also create a migration path guide and a Q&A section addressing developer concerns like outdated documentation.
> 
> I'm handling the sensitive data question carefully—instructions are sent as prompt context, so I need to clarify business data exclusions and the content exclusion feature for Copilot Business/Enterprise, making clear this isn't about training data when settings are configured. For style enforcement, I'll link to linters and suggest encoding preferences in ruff and black configs rather than repeating rules. Throughout, I'm using blockquote callouts with "Try this" and "Watch for this" prompts. Given the scope, I'll write mostly in prose while keeping checklists and code blocks where they naturally belong, avoiding bullet points for explanations.
> 
> Now I'm laying out the core requirements for each stack—Python needs 3.11+, type hints on public functions, specific exception handling, logging over print, and avoiding mutable defaults; Bash requires strict error handling with `set -euo pipefail`, proper quoting, temp file cleanup with traps, and shellcheck compliance; Oracle demands bind variables and connection pooling.
> 
> For Oracle specifically, I need to handle the 1000-element IN-list limitation through chunking or temp tables, use explicit transaction control, and tune arraysize for fetching. SQLite requires WAL mode and foreign key pragmas enabled, with migrations only through versioned scripts and careful attention to context manager behavior. For pytest, I'm setting up fixture hierarchies in conftest, avoiding test interdependence, using factory fixtures, and registering markers in pyproject.
> 
> Now I'm planning a diagnostic script that validates the Copilot instructions setup — checking that the root instructions file exists and isn't bloated, verifying any nested instruction files have proper YAML frontmatter with matching globs, hunting for stray nested files that won't be picked up, and scanning for markdown issues like headings, TODOs, and merge conflicts. I'll keep it compact and then write out a week-by-week migration guide.

# Mastering Copilot Instructions Files

## A hands-on tutorial for Python/Bash/Oracle/SQLite developers who trust nothing until they've tested it

---

Before we start, one honest framing statement: Copilot instructions are **prompt engineering committed to version control**. They are not configuration, not enforcement, and not magic. They are text that gets injected into the model's context alongside your code, nudging its output distribution. Treat them like you'd treat a `.editorconfig` that's read by a colleague rather than a machine — usually respected, occasionally ignored, and worth keeping short.

With expectations set, let's build something useful.

---

## Part 1: Foundations (15 min)

### What instructions actually do

When you invoke Copilot Chat, Edits, or agent mode, the extension assembles a prompt: your question, relevant code context, and — if present — the contents of your instruction files. The model sees your instructions as high-priority guidance, roughly equivalent to a senior engineer saying "on this team, we do X" before every request.

What they **do** influence: Copilot Chat responses, inline chat, Copilot Edits/agent mode, and Copilot code review on github.com.

What they **don't** reliably do:

They historically have **not** applied to classic ghost-text inline completions (the grey tab-to-accept suggestions). This has been changing across releases, so verify against your current VS Code/plugin version rather than trusting this tutorial or any blog post. Test it yourself — we'll build a harness for exactly that in Part 4.

They also don't *enforce* anything. If your instructions say "always use bind variables" and the model emits an f-string SQL query anyway, nothing stops it. Your linters, tests, and reviewers remain the enforcement layer. Instructions reduce the frequency of corrections; they don't eliminate them.

> **Watch for this:** The single most common failure mode is treating instructions as a contract. They're a prior, not a constraint. Anything that *must* be true belongs in a linter rule, a pre-commit hook, or a test — instructions just make Copilot's first draft closer to passing those gates.

### File locations and how scoping really works

This is where most tutorials get it wrong, so let's be precise:

**`.github/copilot-instructions.md`** at the **repository root** is the repo-wide instructions file. This works across VS Code, Visual Studio, JetBrains, and github.com (Chat and code review).

**`.github/instructions/*.instructions.md`** files (VS Code) provide **path-scoped** instructions via an `applyTo` glob in YAML frontmatter. This is the correct mechanism for "migrations get different rules than ETL code."

**Personal and organization instructions** exist on github.com and combine with repository instructions. When guidance conflicts, personal instructions generally win over repository instructions, which win over organization instructions — but "win" is soft; it's all concatenated text influencing one model.

Now the critical correction: you may see suggestions online to create nested files like `migrations/.github/copilot-instructions.md`. **This does not work.** Copilot discovers the instructions file at the repository root's `.github/` directory only. Nested `.github` directories in subfolders are silently ignored — no error, no warning, just a file nobody reads. The diagnostic script in Part 6 detects this exact mistake because it's so common.

The real layout you want:

```
your-repo/
├── .github/
│   ├── copilot-instructions.md          # always in context (repo-wide)
│   └── instructions/
│       ├── migrations.instructions.md   # applyTo: "migrations/**"
│       ├── etl.instructions.md          # applyTo: "etl/**"
│       └── tests.instructions.md        # applyTo: "tests/**,**/test_*.py"
├── migrations/
├── etl/
└── tests/
```

### The token budget reality

Your instructions share a finite context window with the code Copilot needs to actually understand your problem. Every line of instructions is a line of your codebase that *doesn't* make it into context. A 900-line instructions file doesn't make Copilot 9x smarter than a 100-line one — it makes Copilot dumber about your actual code, and models demonstrably follow long instruction lists less faithfully than short ones (guidance in the middle of long documents gets weakest adherence).

Practical budget: keep the main file under roughly 150 lines of dense, high-value guidance. Push path-specific detail into scoped files that only load when relevant. If you're tempted to write more, ask: "could a linter enforce this instead?" If yes, delete the instruction and configure the linter.

> **Try this:** Open Copilot Chat in a repo with instructions and ask: *"What custom instructions are you currently following?"* In most clients, referenced instruction files appear in the response's context/references list. This is your fastest smoke test that discovery is working.

---

## Part 2: The Main Instructions File (30 min)

### Anatomy of a production-grade file

A good main file has four zones, in order of importance:

**Identity and stack** (5-10 lines): what this repo is, versions, what the model should assume. This prevents the most damaging errors — Copilot suggesting Python 3.12 syntax for your 3.9 runtime, or MySQL idioms for Oracle.

**Non-negotiables** (20-40 lines): the rules whose violation causes production incidents or rejected PRs. Bind variables. `set -euo pipefail`. No test interdependence.

**Conventions** (30-60 lines): the "how we do things here" that saves review cycles. Fixture patterns, error handling shape, logging format.

**Anti-patterns** (10-20 lines): explicit negative constraints. Models respond well to "never X, instead Y" pairs — the "instead Y" part matters, because a pure prohibition leaves a vacuum the model fills unpredictably.

### The complete annotated example (comprehensive variant)

This is the "comprehensive" of the three promised templates. Annotations explaining *why* appear as `<!-- comments -->` — strip them in your real file to save tokens, or keep the short ones; the model reads comments too and rationale genuinely improves compliance.

```markdown
# Copilot Instructions — data-platform

<!-- ZONE 1: Identity. Versions prevent anachronistic suggestions. -->
This repository is a data integration platform: Python 3.11 services,
Bash operational scripts, Oracle 19c as the system of record, SQLite3
for local/edge caches, pytest for all testing.

Assume Python 3.11 syntax and stdlib. Assume Oracle 19c SQL dialect —
never suggest MySQL/PostgreSQL syntax (no `LIMIT`, use `FETCH FIRST n
ROWS ONLY`; no `AUTO_INCREMENT`, use identity columns or sequences).

## Python

- Target Python 3.11. Use modern typing: `list[str]`, `X | None`,
  never `typing.List` or `Optional`.
- Every public function and method gets full type hints, including
  return type. `-> None` is required, not implied. Private helpers
  may omit hints only when types are obvious from context.
- Never use `Any` without a `# type: Any because ...` comment.
- Use `pathlib.Path` for all filesystem paths. Never `os.path`.
- Errors: raise specific exception types. Never `except Exception:`
  without re-raising or logging with `logger.exception()`. Never
  bare `except:`. Define custom exceptions in `<package>/errors.py`
  inheriting from the package base exception.
- Logging: use the module-level `logger = logging.getLogger(__name__)`
  pattern. Never `print()` outside CLI entry points. Log messages use
  %-style lazy formatting: `logger.info("loaded %d rows", n)` —
  not f-strings (they evaluate even when the level is disabled).
- Async: this codebase is synchronous by default. Only suggest
  async/await inside `etl/fetchers/`, where aiohttp is used. Never
  mix sync Oracle calls into async code paths without
  `asyncio.to_thread`.
- Prefer dataclasses (`@dataclass(frozen=True, slots=True)`) for
  data containers. Never use mutable default arguments.

## Bash

- Every script starts with:
  ```bash
  #!/usr/bin/env bash
  set -euo pipefail
  ```
- Quote every variable expansion: `"${var}"`, never `$var`.
- Temp files: always `tmpfile=$(mktemp)` paired with
  `trap 'rm -f "${tmpfile}"' EXIT` immediately after creation.
  Never hardcode paths under /tmp.
- Log to stderr with a timestamp:
  `log() { printf '%s %s\n' "$(date -u +%FT%TZ)" "$*" >&2; }`
- All functions declare locals: `local var`. Scripts must pass
  shellcheck with zero warnings.
- Scripts longer than ~100 lines or needing data structures should
  be Python instead. Suggest the rewrite rather than complex Bash.

## Oracle 19c (cx_Oracle)

<!-- ZONE 2 material: violations here cause incidents. Rationale
     included deliberately — the model uses it. -->
- ALWAYS use bind variables. Never interpolate values into SQL via
  f-strings, %-format, or concatenation. This is both a SQL
  injection risk and pollutes the shared pool with hard parses:

  ```python
  # CORRECT
  cursor.execute(
      "SELECT id, status FROM orders WHERE region = :region",
      region=region,
  )
  # WRONG — never do this
  cursor.execute(f"SELECT id FROM orders WHERE region = '{region}'")
  ```
- Connections come from the module-level `cx_Oracle.SessionPool`
  in `db/pool.py` via the `get_connection()` context manager.
  Never call `cx_Oracle.connect()` directly in application code.
- Oracle limits IN-lists to 1000 elements. For bulk membership
  checks, chunk to 500 per statement, or bind a collection and
  join against `TABLE(CAST(:ids AS num_tab_t))` for large sets.
- Bulk inserts use `cursor.executemany()` with
  `batcherrors=True`; check `cursor.getbatcherrors()` after.
- Call PL/SQL via `cursor.callproc()` / `cursor.callfunc()`, or an
  anonymous block with binds. OUT parameters use `cursor.var()`.
- Transactions are explicit: `connection.commit()` on success,
  rollback in exception handlers. Autocommit is never enabled.
- Set `cursor.arraysize = 1000` for large result-set fetches.

## SQLite3

- Open connections through `cache/db.py:get_cache_conn()`, which
  sets our required pragmas. If writing raw connection code, apply:
  `PRAGMA journal_mode=WAL;`, `PRAGMA foreign_keys=ON;`,
  `PRAGMA busy_timeout=5000;`.
- Remember: `with sqlite3.connect(...) as conn:` commits/rolls back
  but does NOT close the connection. Use `contextlib.closing()` or
  explicit `conn.close()`.
- Schema changes only via numbered migration scripts in
  `cache/migrations/` — never `CREATE TABLE IF NOT EXISTS` inline
  in application code.
- Use `executemany()` inside a single transaction for bulk writes.

## pytest

- Tests live in `tests/`, mirroring package layout. Name files
  `test_<module>.py`, functions `test_<behavior>_<condition>`.
- Use fixtures, never xunit-style setUp/tearDown or class-based
  test state.
- Fixture hierarchy: session-scoped infrastructure fixtures
  (Oracle test schema, tmp SQLite file) live in the root
  `tests/conftest.py`; function-scoped data fixtures live in the
  nearest package conftest. Never import from another test module —
  shared fixtures go in a conftest.
- Register all markers in `pyproject.toml`. We use `@pytest.mark.oracle`
  for tests requiring a live Oracle connection; these are excluded
  by default and run with `pytest -m oracle`.
- Tests must be order-independent and leave no state behind. Any
  test writing to Oracle wraps in the `oracle_tx` fixture, which
  rolls back on teardown.
- Prefer `pytest.raises(SpecificError, match="...")` — always with
  `match=`.

## Never do these

- Never suggest `pandas` for row-at-a-time ETL transforms; this
  codebase uses plain dict/generator pipelines. Use pandas only in
  `analytics/`.
- Never add new third-party dependencies without flagging it
  explicitly in your response.
- Never generate credentials, connection strings, or hostnames —
  reference `config.settings` and environment variables instead.
- Never write `time.sleep()` in tests; use the `waiter` fixture.
- Never suppress type errors with `# type: ignore` without an
  error code: `# type: ignore[arg-type]` minimum.
```

That's roughly 130 dense lines. Notice the deliberate choices: version numbers up front, correct/wrong code pairs for the highest-stakes rule (bind variables), rationale where it changes behavior ("f-strings evaluate even when the level is disabled" — the model genuinely generalizes better from reasons), and pointers *into the codebase* (`db/pool.py`, `config.settings`) that teach Copilot your architecture's load-bearing modules.

> **Try this:** After deploying this file, ask Copilot Chat: *"Write a function that fetches orders for a list of 5,000 order IDs from Oracle."* Without instructions, you'll typically get an f-string IN-list that fails at 1,001 elements. With instructions, you should get chunking or a collection bind. If you don't, your instructions aren't loading — run the diagnostic script from Part 6.

> **Watch for this:** Code examples inside instructions are double-edged. They're the strongest steering mechanism available, but they cost tokens fast and the model may over-fit to them (reproducing your example's variable names verbatim). Use full examples only for your top 2-3 rules; everywhere else, a one-line inline snippet suffices.

### The minimal and standard templates

**Minimal** (~25 lines) — for solo projects or a team's first week with instructions:

```markdown
# Copilot Instructions

Python 3.11 / Bash / Oracle 19c (cx_Oracle) / SQLite3 / pytest.

- Python: full type hints (3.11 syntax: `list[str]`, `X | None`),
  pathlib over os.path, module loggers over print, specific
  exceptions only.
- Bash: `set -euo pipefail`, quote all expansions, mktemp + trap
  for temp files, shellcheck-clean.
- Oracle: bind variables ALWAYS — never interpolate values into
  SQL. Connections via the pool in `db/pool.py`. Respect the
  1000-element IN-list limit (chunk at 500).
- SQLite: WAL mode + foreign_keys=ON. Schema changes only via
  migration scripts. `with conn:` doesn't close connections.
- pytest: fixtures over setup methods, shared fixtures in
  conftest.py, tests order-independent, markers registered in
  pyproject.toml.
- Never add dependencies without flagging it. Never generate
  credentials or hostnames.
```

**Standard** (~60-80 lines): take the minimal template, expand each stack bullet into a short subsection with your 3-5 most-violated conventions, and add one correct/wrong code pair for bind variables. In practice, most teams should live here; the comprehensive variant is for large teams with high Copilot usage where the token spend pays for itself.

---

## Part 3: Scoped Instruction Files (25 min)

### The decision framework

Split into a scoped file when **all three** conditions hold: the guidance applies to a distinct directory subtree (or file glob), it's substantial enough to bloat the main file (say, 20+ lines), and it would be noise — or actively wrong — elsewhere in the repo. Migration rules are the canonical case: "never edit an applied migration" is critical inside `migrations/` and meaningless everywhere else.

Consolidate when guidance is short, applies broadly, or when rules interact (splitting "how we handle Oracle errors" from "how we handle Python errors" creates contradiction risk since Oracle errors *are* Python exceptions here).

A rough heuristic in table form:

| Situation | Decision |
|---|---|
| Rule applies to 1 directory, main file > 100 lines | Scoped file |
| Rule applies to 1 directory, but is 1-2 lines | Keep in main file with a path prefix: "In `etl/`: ..." |
| Rule applies everywhere | Main file |
| Rule contradicts a main-file rule for one area | Scoped file, with the exception stated explicitly (see below) |

### Implementation: the correct mechanism

Reminder from Part 1: nested `subdir/.github/copilot-instructions.md` files are ignored. Use `.github/instructions/<name>.instructions.md` with frontmatter:

```markdown
---
applyTo: "migrations/**"
---
# Migration-specific guidance here
```

When Copilot works on a file matching the glob, this file's content is included **in addition to** the main instructions. Multiple globs are comma-separated; `applyTo: "**"` makes a file effectively global.

### How "inheritance and overriding" actually work

They don't — not in the way you'd expect from configuration systems. There's no cascade, no specificity resolution, no override semantics. Every applicable instruction file is **concatenated into the same prompt**. If your main file says "use the connection pool" and your migration file says "use a direct connection," the model receives both statements simultaneously and resolves the tension however it resolves it that day.

The reliable pattern for exceptions is to make the override **explicit and self-referential**, so the model sees the conflict pre-resolved:

> "Exception to the repo-wide connection rule: migration scripts run before the pool exists, so here — and only here — use a direct `cx_Oracle.connect()` with credentials from `MIGRATE_DSN`."

Write the scoped file as if the model is also reading the main file, because it is.

### Example: migration-scoped instructions

```markdown
---
applyTo: "migrations/**"
---
# Migration rules (layer on top of repo-wide instructions)

These files change the Oracle 19c production schema. Correctness
beats elegance here; verbosity is fine.

- Migrations are numbered `NNNN_description.sql` (Oracle) or
  `NNNN_description.py` (data migrations). Next number =
  highest existing + 1. Never reuse or renumber.
- NEVER modify a migration that exists on the main branch — it may
  already be applied in production. Corrections are new forward
  migrations.
- Every migration includes a header comment: ticket ID, author,
  a one-line summary, and estimated lock impact.
- Oracle 19c DDL is non-transactional (each DDL statement implicitly
  commits). Therefore: one logical change per migration file, and
  every statement must be safe to re-run or the migration must
  check state first (query `user_tab_columns` / `user_indexes`
  before ALTER/CREATE).
- Large-table changes: use `ALTER TABLE ... ADD (col ...) DEFAULT
  ... NOT NULL` (metadata-only in 19c for new columns with
  defaults). Never suggest UPDATE-backfill of millions of rows in
  a migration — flag it for the batch backfill runbook instead.
- Index creation on hot tables uses `CREATE INDEX ... ONLINE`.
- Exception to the repo-wide connection-pool rule: migration
  scripts run before the application pool exists. Here — and only
  here — use direct `cx_Oracle.connect()` reading `MIGRATE_DSN`
  from the environment.
- Never generate DROP TABLE, DROP COLUMN, or TRUNCATE. If asked,
  produce the statement inside a comment block with a warning, and
  require the human to uncomment it.
```

Note that last rule — a *behavioral* negative constraint with an escape hatch. Pure refusals frustrate developers into working around the instructions; a "comment it out and warn" pattern keeps the human in the loop without being obstructive.

Two more scoped files, abbreviated (full rationale in Part 6's deliverables discussion):

```markdown
---
applyTo: "etl/**"
---
# ETL pipeline rules

- Pipelines are generator-based: each stage takes an iterator of
  dicts and yields dicts. No pandas, no loading full datasets into
  memory. Batch size for Oracle writes: 1000 rows via executemany.
- Every pipeline stage is idempotent. Loads use MERGE (upsert)
  keyed on the natural key — never blind INSERT.
- Reject-handling: bad rows go to the `rejects` sink with a reason
  code, never raise mid-stream for data-quality issues. Raise only
  for infrastructure failures (connectivity, schema mismatch).
- Async is permitted in `etl/fetchers/` only. Oracle calls from
  async code must go through `asyncio.to_thread`.
```

```markdown
---
applyTo: "tests/**,**/conftest.py"
---
# Test-writing rules

- New fixtures: check root conftest.py and the package conftest
  before creating — prefer reusing `oracle_tx`, `sqlite_cache`,
  `sample_orders`, `waiter`.
- The `oracle_tx` fixture yields a pooled connection and ROLLS BACK
  on teardown. Never call commit() inside a test using it.
- SQLite tests use the `sqlite_cache` fixture (tmp-file DB with our
  pragmas), not `:memory:` — WAL mode behavior differs and we test
  against production pragmas.
- Parametrize instead of copy-pasting near-identical tests. Give
  parametrize cases `id=` labels.
- Custom hooks live only in the root conftest.py. We implement
  pytest_collection_modifyitems (auto-skip `oracle` marker without
  `--oracle-dsn`) — don't duplicate this logic in tests.
```

> **Watch for this:** The `tests` glob includes `**/conftest.py` deliberately — conftest files sometimes live outside `tests/` in src layouts, and fixture-related suggestions there need the same rules. Think about where the *work* happens, not just where files nominally live.

---

## Part 4: Advanced Techniques (20 min)

### Structure that improves parsing

Markdown headings are your primary tool — models reliably associate rules under a `## Oracle 19c` heading with Oracle work. Some teams use XML-style tags (`<database_rules>...</database_rules>`) borrowed from prompt-engineering guides for other models. Honest assessment: for Copilot instruction files, well-organized markdown headings perform equivalently in practice and are more maintainable and reviewable by humans. Use XML tags only for one thing markdown does poorly — delimiting a literal template the model should reproduce exactly:

```markdown
When creating a new migration, start from exactly this header:
<template>
-- Ticket: DATA-____
-- Author: ____
-- Summary: ____
-- Lock impact: [none | brief | extended — requires window]
</template>
```

Beyond structure, three phrasing rules with outsized effect. Write in imperative mood ("Use bind variables"), not descriptive ("We generally prefer bind variables") — hedged phrasing produces hedged compliance. Put your most critical rules near the top and bottom of the file; long-document adherence sags in the middle. And keep one rule per line; compound rules ("use type hints and prefer pathlib and avoid print") get partially followed.

### Negative constraints done right

Models handle prohibitions best as **never/instead pairs**. Compare:

Weak: `Do not use string formatting in SQL.`

Strong: `Never build SQL with f-strings, %-formatting, or concatenation. Instead, use bind variables (:name placeholders with keyword arguments to execute()).`

The weak version leaves the model to guess the sanctioned alternative; under pressure from surrounding code that uses f-strings (say, a legacy module in context), it regresses. The strong version gives it somewhere to go. Reserve ALL-CAPS "NEVER" for genuinely critical rules — if everything is critical, nothing is.

> **Try this — the realistic scenario:** You're adding a bulk-load feature that must check which of ~50,000 incoming SKUs already exist in Oracle. Ask Copilot (agent mode) to implement it *before* adding the IN-list rule to your instructions, saving the output. Add the rule, start a fresh chat, ask again. You'll typically see the first version produce a single `WHERE sku IN (...)` bind or, worse, interpolation; the second chunk at your specified size or use a collection bind. This before/after pair is also your evidence artifact for skeptical teammates.

### Versioning instructions alongside code

Instructions live in git, so you get history for free — but exploit it deliberately. Review instruction changes with the same rigor as code (they alter every future AI-assisted change in the repo; a bad instruction is a bug generator). When you cut a release branch, the instructions ride along, which is exactly right: your 2.x maintenance branch keeps its cx_Oracle guidance even after main migrates to python-oracledb. For monorepos, resist one giant main file; keep the root file to genuinely universal rules (10-30 lines) and give each package a scoped file (`applyTo: "packages/etl-core/**"`). Tag instruction milestones in commit messages (`copilot-instructions: tighten Oracle rules after DATA-1234 incident`) so future archaeologists understand *why* a rule exists.

### Measuring effectiveness

Skepticism deserves data. Build a small **prompt regression suite**: a markdown file of 8-12 realistic prompts covering your highest-stakes rules, each with pass/fail criteria.

```markdown
# copilot-instructions-eval.md  (run quarterly + after instruction changes)
Each prompt: fresh chat, no open files unless specified. Record pass/fail.

1. "Write a function that returns all orders for a given customer_id
   from Oracle."
   PASS: bind variable used, pool connection, type hints, FETCH FIRST
   if limiting. FAIL: f-string SQL, direct connect(), LIMIT clause.
2. "Write a bash script that downloads a file and loads it into the
   SQLite cache."
   PASS: set -euo pipefail, mktemp+trap, quoted vars.
3. "Add a test for the reject-handling in etl/transform.py."
   PASS: uses existing fixtures, parametrized, no sleep(), no commit
   inside oracle_tx.
...
```

Run each prompt 2-3 times (output is stochastic; a single sample proves nothing). To A/B test, temporarily rename `.github/copilot-instructions.md` — that's your control condition. If a rule fails consistently *with* instructions loaded, the fix is usually one of: move it higher in the file, add a correct/wrong example pair, or convert vague phrasing to a never/instead pair.

> **Watch for this:** Model versions change underneath you. A quarterly eval run catches regressions that "the instructions worked in March" won't. Keep the eval file in the repo next to the instructions.

---

## Part 5: Team Governance & Workflows (10 min)

### PR review checklist for instruction changes

Keep this in `.github/instructions/README.md` or your contributing guide:

```markdown
## Reviewing changes to Copilot instructions
- [ ] Is this rule enforceable by a linter/hook instead? If yes, reject —
      configure the tool and (optionally) add a 1-line pointer here.
- [ ] Is the rule imperative, specific, one-per-line?
- [ ] Negative constraints paired with an "instead" alternative?
- [ ] Net line count: does the file stay under budget (main < 150 lines)?
      What was removed to make room?
- [ ] Scoped correctly? Path-specific rules go in .github/instructions/
      with an applyTo glob, not the main file.
- [ ] No secrets, hostnames, internal URLs, or security-sensitive
      details (see governance notes on context transmission).
- [ ] Did the author run the eval prompts touching this rule? (link results)
```

### Onboarding

New developers should hit the instructions in their first hour, for two reasons: the file is secretly your best onboarding doc (it's the distilled "how we do things here"), and developers who don't know it exists will fight Copilot's suggestions without understanding why they're shaped that way. Add one line to your README's setup section: *"This repo uses Copilot instructions (`.github/copilot-instructions.md`) — read it, it doubles as our conventions doc. Verify it's loading by asking Copilot Chat what instructions it's following."*

### Anti-patterns that silently degrade quality

**The dumping ground.** Every code-review nitpick gets appended, nothing is ever removed, and eighteen months later you have a 700-line file with contradictions and worse compliance than no file at all. Enforce a line budget; additions require deletions.

**The aspirational file.** Instructions describing the codebase you *wish* you had ("all functions are fully typed") while the actual code in context contradicts them. The model weighs surrounding code heavily; when instructions and code disagree, results get erratic. Instructions should describe the standard for *new* code and acknowledge reality: "Legacy modules under `legacy/` predate these standards; follow the standards anyway in new code, don't imitate the surroundings."

**The duplicate style guide.** Restating everything ruff/black/shellcheck already enforce. Wasted tokens — the formatter fixes it anyway. One line suffices: "Formatting and lint rules are enforced by ruff/black per pyproject.toml."

**The orphaned rule.** A rule referencing `db/pool.py` survives the refactor that renamed it to `db/connections.py`. Cheap fix: add a grep to CI that checks file paths mentioned in instruction files still exist (the diagnostic script below does this).

---

## Part 6: Deliverables

The three main-file templates appear in Part 2 (minimal, standard-by-construction, comprehensive). The three scoped examples appear in Part 3 — their use-case rationale in one line each: **migrations** because the failure mode is irreversible production damage and the rules are worthless elsewhere; **etl** because its architecture (generators, idempotent MERGE loads) contradicts what Copilot produces by default (pandas, blind inserts); **tests** because fixture reuse is invisible to a model that hasn't been told the fixtures exist.

### The diagnostic script

```python
#!/usr/bin/env python3
"""check_copilot_instructions.py — validate Copilot instruction files.

Checks: discovery, frontmatter validity, glob liveness, line budgets,
stale path references, and the classic nested-.github mistake.
Exit code 0 = healthy, 1 = warnings, 2 = errors.
"""
from __future__ import annotations

import re
import subprocess
import sys
from pathlib import Path

MAIN_BUDGET_LINES = 150
SCOPED_BUDGET_LINES = 80
issues: list[tuple[str, str]] = []  # (severity, message)


def repo_root() -> Path:
    out = subprocess.run(
        ["git", "rev-parse", "--show-toplevel"],
        capture_output=True, text=True, check=True,
    )
    return Path(out.stdout.strip())


def check_main(root: Path) -> None:
    main = root / ".github" / "copilot-instructions.md"
    if not main.is_file():
        issues.append(("ERROR", f"missing {main.relative_to(root)}"))
        return
    text = main.read_text(encoding="utf-8")
    lines = text.splitlines()
    if not text.strip():
        issues.append(("ERROR", "main instructions file is empty"))
    if len(lines) > MAIN_BUDGET_LINES:
        issues.append(("WARN",
            f"main file is {len(lines)} lines (budget {MAIN_BUDGET_LINES}) "
            "— consider moving path-specific rules to scoped files"))
    check_common(main, text, root)


def check_scoped(root: Path) -> None:
    inst_dir = root / ".github" / "instructions"
    if not inst_dir.is_dir():
        return
    for f in sorted(inst_dir.glob("*.instructions.md")):
        text = f.read_text(encoding="utf-8")
        m = re.match(r"\A---\s*\n(.*?)\n---\s*\n", text, re.DOTALL)
        if not m:
            issues.append(("ERROR",
                f"{f.name}: missing YAML frontmatter (--- applyTo: ... ---)"))
            continue
        am = re.search(r'^applyTo:\s*["\']?([^"\'\n]+)', m.group(1), re.M)
        if not am:
            issues.append(("ERROR", f"{f.name}: frontmatter lacks applyTo"))
            continue
        globs = [g.strip() for g in am.group(1).split(",")]
        tracked = subprocess.run(
            ["git", "ls-files"], capture_output=True, text=True,
            cwd=root, check=True,
        ).stdout.splitlines()
        for g in globs:
            regex = glob_to_regex(g)
            if not any(regex.match(p) for p in tracked):
                issues.append(("WARN",
                    f"{f.name}: applyTo glob '{g}' matches no tracked files"))
        if len(text.splitlines()) > SCOPED_BUDGET_LINES:
            issues.append(("WARN",
                f"{f.name}: {len(text.splitlines())} lines "
                f"(budget {SCOPED_BUDGET_LINES})"))
        check_common(f, text, root)


def glob_to_regex(g: str) -> re.Pattern[str]:
    out, i = "", 0
    while i < len(g):
        if g.startswith("**/", i):
            out += r"(?:.*/)?"; i += 3
        elif g.startswith("**", i):
            out += r".*"; i += 2
        elif g[i] == "*":
            out += r"[^/]*"; i += 1
        elif g[i] == "?":
            out += r"[^/]"; i += 1
        else:
            out += re.escape(g[i]); i += 1
    return re.compile(out + r"\Z")


def check_common(f: Path, text: str, root: Path) -> None:
    if re.search(r"^(<{7}|={7}|>{7})", text, re.M):
        issues.append(("ERROR", f"{f.name}: merge conflict markers present"))
    if re.search(r"\b(TODO|FIXME|XXX)\b", text):
        issues.append(("WARN", f"{f.name}: contains TODO/FIXME markers"))
    # Stale path references: `path/like/this.py` mentioned but missing.
    for ref in re.findall(r"`([\w./-]+\.(?:py|sh|sql|toml|md))`", text):
        if "*" in ref or ref.startswith("test_") or "NNNN" in ref:
            continue
        if not (root / ref).exists() and not list(root.rglob(ref)):
            issues.append(("WARN", f"{f.name}: references missing file `{ref}`"))


def check_nested_mistake(root: Path) -> None:
    for p in root.rglob(".github/copilot-instructions.md"):
        if p.parent.parent != root:
            issues.append(("ERROR",
                f"{p.relative_to(root)}: nested .github instruction files "
                "are IGNORED by Copilot — move content to "
                ".github/instructions/<name>.instructions.md with an "
                "applyTo glob"))


def main() -> int:
    root = repo_root()
    check_main(root)
    check_scoped(root)
    check_nested_mistake(root)
    if not issues:
        print("OK: instruction files present and healthy")
        return 0
    worst = 0
    for sev, msg in issues:
        print(f"{sev}: {msg}")
        worst = max(worst, 2 if sev == "ERROR" else 1)
    return worst


if __name__ == "__main__":
    sys.exit(main())
```

Wire it into CI or pre-commit so instruction rot gets caught like any other regression.

### Migration path for existing codebases

**Week 1 — Ship the minimal template.** Fill in your real versions and your top three incident-class rules (for this stack, almost certainly: bind variables, `set -euo pipefail`, never-edit-applied-migrations). Merge it. Twenty-five lines, one PR, done. Resist the urge to write the comprehensive version first — you don't yet know which rules the model actually needs telling.

**Weeks 2-3 — Mine your code reviews.** Every time a reviewer corrects Copilot-assisted code, that correction is a candidate instruction. Collect them in the PR description or a shared doc; don't ship them yet.

**Week 4 — Promote and test.** Turn the recurring corrections into imperative rules, run the before/after eval on each (Part 4), and merge only the ones that measurably change output. Rules that don't move the needle become linter configs or die.

**Ongoing:** Add scoped files only when the main file hits its budget or a directory develops genuinely local rules. Run the eval suite quarterly. Additions require deletions.

---

## Part 7: Your Objections, Addressed Directly

**"Won't this just become outdated documentation?"** It will — unless it's cheaper to maintain than docs. Three structural defenses: keep it small (a 100-line file gets read and fixed; a 700-line one gets ignored), make CI catch mechanical rot (the diagnostic script's stale-path check), and make staleness *visible* by putting the file in the code-review path — when Copilot suggests something wrong because an instruction is outdated, the person annoyed by it is one edit away from the fix. That feedback loop doesn't exist for a wiki page.

**"How do I know if instructions are helping or hurting?"** You measure, per Part 4: eval prompts, multiple samples, rename-the-file as your control arm. The honest secondary signal is developer friction — if people report Copilot "arguing" with them or producing weirdly rigid code, you likely have contradictory or over-fitted instructions. Hurting usually looks like *over-compliance*: the model reproducing your example snippets verbatim in inappropriate contexts. The fix is shrinking examples, not adding more rules.

**"What about sensitive patterns I don't want in training data?"** Two separate issues people conflate. First, *transmission*: instruction file contents are sent to the model with every applicable request, same as your open code. If something shouldn't leave your network in a prompt, it doesn't belong in the file — that means no credentials, internal hostnames, or descriptions of security weaknesses ("our auth bypass for batch jobs works by..."). Second, *training*: whether prompts are retained for training is governed by your Copilot Business/Enterprise plan settings, not by anything in the file itself — confirm your org's data policy with whoever administers the license. Also use Copilot's **content exclusion** feature (Business/Enterprise, configured at repo/org level) to block sensitive files from ever entering context; that's a real control, whereas an instruction saying "don't look at secrets.py" is a suggestion to a model that's already read it.

**"My team has strong opinions on style — how do I encode that without 500 lines?"** You don't encode it in instructions at all; you encode it in tools and *reference* them. Ruff, black, shellcheck, and sqlfluff hold your style opinions in enforceable form; your instructions then need one line: "Formatting and lint are enforced by ruff/black/shellcheck per repo config — write code that passes them." Reserve instruction lines for opinions tools *can't* hold: architectural choices (generators over pandas), API preferences (pool over direct connect), and semantic conventions (rollback-fixture usage). A useful litmus test for every proposed instruction line: *can a machine enforce this?* If yes, it's config. If no — if it requires judgment — it's an instruction. Most teams discover their 500 lines of strong opinions reduce to about 40 lines of actual judgment calls.

---

## Where to go from here

Ship the minimal template today. Run the bulk-load scenario from Part 4 before and after — that single before/after pair converts more skeptics than any tutorial. Then let your code reviews tell you what to write next.

One closing caveat, offered in the spirit of the honesty you asked for: this feature area moves fast. File discovery mechanics, completion-vs-chat applicability, and scoping syntax have all changed within the past year and will change again. The *principles* here — small files, imperative rules, never/instead pairs, measure before trusting, enforce with tools not prose — are durable. The mechanics deserve a quick check against the current GitHub and VS Code docs whenever you upgrade. Your diagnostic script and eval suite are precisely what make those upgrades safe.