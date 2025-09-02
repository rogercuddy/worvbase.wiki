<div style="display: flex;">
  <div style="width: 45%; padding-right: 10px;">
  *CG - 5H*
Here’s a practical migration map for moving SQL*Plus-driven scripts to Python using oracledb (cx_Oracle successor) or SQLAlchemy. It catalogs the typical friction points, what to do about each, and shows concrete code recipes.

High-level migration choices
- Keep scripts mostly as-is and write a small “SQL*Plus-lite” runner in Python that implements the directives you actually use (DEFINE, ACCEPT, SPOOL, @ includes, WHENEVER SQLERROR, SERVEROUTPUT, EXEC, VARIABLE/PRINT, PROMPT, HOST).
- Rewrite scripts to be pure SQL/PL/SQL and move orchestration, parameterization, and formatting into Python code. This yields the cleanest long-term setup, but it’s more work up front.
- Hybrid: preprocess a few directives (e.g., &, SPOOL, @) and gradually refactor scripts to bind parameters and Python-controlled output.

Key issues and what to do about them

1) SQL*Plus-specific directives are not SQL
- Problem: SQL*Plus commands like SET, SPOOL, DEFINE/ACCEPT, VARIABLE/PRINT, PROMPT, WHENEVER, HOST, @/@@ includes, EXEC/EXECUTE, DESCRIBE, TTITLE/BTITLE, COLUMN FORMAT, BREAK/COMPUTE, MARKUP, AUTOTRACE, TIMING, etc., are client directives, not SQL/PLSQL. Python DB drivers don’t recognize them.
- Options:
  - Replace them with Python logic (preferred).
  - Implement a small parser/interpreter for the subset you need.
  - In the near term, you can still call SQL*Plus/SQLcl from Python for the parts that are hard to port; then reduce usage over time.

2) Statement splitting and the “/” terminator
- Problem: SQL*Plus submits PL/SQL blocks and certain DDLs with a lone slash on its own line to execute the current buffer. Python drivers don’t use “/” and can’t execute multiple statements in one execute call.
- Fix:
  - Split scripts into discrete statements (respecting quotes, PL/SQL blocks, comments).
  - Drop lone “/” lines; instead send the complete block “BEGIN … END;” or “CREATE TRIGGER …;” in one execute call.

3) Substitution variables (&, &&), SET DEFINE, ACCEPT/DEFINE
- Problem: SQL*Plus substitution variables are text substitution. Python drivers want bind variables (e.g., :owner).
- Fix:
  - Prefer converting &var to :var and pass values as binds from Python.
  - Keep a small preprocessor that:
    - Honors SET DEFINE ON/OFF.
    - Replaces &v or &&v with :v (&& persists like DEFINE).
    - Supports DEFINE v = value and ACCEPT v PROMPT '...' DEFAULT '...'.
- Security note: Avoid string substitution (which is what SQL*Plus does). Use binds to avoid SQL injection.

4) VARIABLE/PRINT and OUT binds
- Problem: SQL*Plus supports client-side bind variables (VARIABLE var NUMBER; EXEC proc(:var); PRINT var).
- Fix:
  - Use cursor variables in oracledb: var = cursor.var(oracledb.NUMBER); pass it as an out bind to PL/SQL.
  - SQLAlchemy supports outparam for Oracle.

5) DBMS_OUTPUT and SET SERVEROUTPUT ON
- Problem: SQL*Plus SET SERVEROUTPUT ON displays DBMS_OUTPUT.PUT_LINE text; Python won’t show it by default.
- Fix:
  - Use DBMS_OUTPUT package from Python: enable buffer and fetch lines after execution.

6) SPOOL, formatting (COLUMN, LINESIZE, PAGESIZE, TTITLE/BTITLE, BREAK/COMPUTE, MARKUP)
- Problem: Report formatting is a SQL*Plus concern.
- Fix:
  - Handle output in Python: write CSV/JSON/Parquet/HTML via csv, pandas, or tabulate. This is a cleaner separation and usually produces better outputs.
  - Implement SPOOL open/close in Python if you want to keep the directive.

7) Error handling: WHENEVER SQLERROR/OSERROR
- Problem: SQL*Plus supports WHENEVER SQLERROR EXIT … or CONTINUE.
- Fix:
  - Use try/except, map DatabaseError to exit codes, and roll back as needed.
  - Provide a per-script option to continue on error vs fail fast.

8) Transactions, autocommit, and DDL
- Problem: Defaults differ and scripts often rely on implicit behavior.
- Facts:
  - Oracle DDL commits implicitly before and after; DML does not.
  - oracledb and SQLAlchemy default to autocommit off; SQL*Plus default is also autocommit off unless you SET AUTOCOMMIT ON.
- Fix:
  - Be explicit: use connection.autocommit = True if you need it, or manage transactions with commit/rollback.
  - With SQLAlchemy 2.x, use engine.begin() for transactional blocks.

9) Semicolons, multiple statements, and SQLAlchemy
- Problem: Oracle drivers accept one statement at a time; semicolons aren’t required by the server (and may need to be stripped).
- Fix:
  - Strip trailing semicolons before sending a statement.
  - Execute one statement at a time.
  - SQLAlchemy text() is for single statements; you still need to split scripts.

10) @ and @@ includes, SQLPATH
- Problem: SQL*Plus resolves script includes with its own search path.
- Fix:
  - Implement a recursive include loader. Support a configurable search path (env var or CLI option).

11) DESCRIBE, PROMPT, HOST
- Problem: UI/console helpers.
- Fix:
  - DESCRIBE: use SQLAlchemy Inspector or query ALL_TAB_COLUMNS, ALL_ARGUMENTS, etc.
  - PROMPT: print().
  - HOST: subprocess.run().

12) NLS, dates, timestamps
- Problem: SQL*Plus session NLS settings drive string formatting.
- Fix:
  - Be explicit in SQL (TO_CHAR with format masks) or set ALTER SESSION NLS_* in Python on connect.
  - In Python, handle date/time as Python datetimes and format on output.

13) Character sets and Thin vs Thick mode
- Problem: SQL*Plus uses NLS_LANG; oracledb thin is UTF-8; thick uses Oracle Client settings.
- Fix:
  - Prefer thin mode unless you need thick-only features; set encodings as needed.

14) Security and credentials
- Problem: SQL*Plus often prompts for passwords.
- Fix:
  - Use environment variables, wallets, secure param stores; never hardcode secrets.
  - Provide a CLI that prompts (getpass) if not provided.

15) Performance: array DML, executemany
- Opportunity:
  - Use cursor.executemany() (or SQLAlchemy executemany via fast_executemany) for bulk DML to outperform SQL*Plus loops.

16) Edge behavior difference: EXPLAIN/AUTOTRACE/TIMING
- Fix:
  - Use EXPLAIN PLAN tables and DBMS_XPLAN.DISPLAY; use Python timers; consider SQL Monitor reports.

Recipes and examples

A) Minimal statement splitter (handles ; and PL/SQL “/” endings)
Note: production-grade splitting is tricky. For complex files consider sqlparse. This simple version covers most everyday cases.

```python
import re

def split_sqlplus_script(lines):
    buf = []
    in_plsql = False
    for raw in lines:
        line = raw.rstrip("\n")
        # Drop SQL*Plus comments-only control lines
        if re.match(r'^\s*(REM|--\s*@)\b', line, re.IGNORECASE):
            buf.append(line)  # keep REM as comment in case of &vars; or skip if you prefer
            continue

        # PL/SQL block detection heuristic
        if re.search(r'\b(BEGIN|DECLARE)\b', line, re.IGNORECASE):
            in_plsql = True

        # Lone slash ends PL/SQL block or DDL body
        if in_plsql and re.match(r'^\s*/\s*$', line):
            stmt = "\n".join(buf).strip()
            if stmt:
                yield stmt.rstrip(";")  # server doesn't need trailing ;
            buf = []
            in_plsql = False
            continue

        # Regular SQL; split on semicolon if not in PL/SQL
        if not in_plsql and ";" in line:
            parts = re.split(r';(?![^\'"]*["\'])', line)  # naive: split ; outside quotes
            # all but last part are complete statements
            for p in parts[:-1]:
                buf.append(p)
                stmt = "\n".join(buf).strip()
                if stmt:
                    yield stmt
                buf = []
            # last part may be start of next stmt
            rem = parts[-1]
            if rem.strip():
                buf.append(rem)
            continue

        buf.append(line)

    # flush remainder
    stmt = "\n".join(buf).strip()
    if stmt:
        yield stmt
```

B) Ampersand substitution to binds (DEFINE/ACCEPT)
This turns &v/&&v into :v and returns a dict of values to bind. It skips ampersands inside single-quoted strings.

```python
import re

_amp = re.compile(r"&{1,2}([A-Za-z0-9_.$#]+)")  # name chars like SQL*Plus
_single_quoted = re.compile(r"'([^']|'')*'")

def substitute_ampersands(sql, defines, persist_defines):
    spans = []
    for m in _single_quoted.finditer(sql):
        spans.append((m.start(), m.end()))
    def in_quote(i):
        return any(a <= i < b for a, b in spans)

    new_sql = []
    i = 0
    while i < len(sql):
        m = _amp.search(sql, i)
        if not m:
            new_sql.append(sql[i:])
            break
        if in_quote(m.start()):
            new_sql.append(sql[i:m.end()])  # leave as-is inside quotes
            i = m.end()
            continue
        var = m.group(1)
        # If not defined, prompt or raise; here we raise for clarity
        if var not in defines:
            raise KeyError(f"Substitution variable &{var} not provided")
        new_sql.append(sql[i:m.start()])
        new_sql.append(f":{var}")
        # && persists DEFINE; & does not. We can detect count via m.group(0)
        if m.group(0).startswith("&&") and var in defines:
            persist_defines.add(var)
        i = m.end()
    return "".join(new_sql)
```

- Use this for each statement:
  - Track defines as a dict from CLI/env.
  - Persist DEFINE vars used with && (or handle DEFINE/UNDEFINE lines explicitly).
  - For ACCEPT, prompt in Python if missing.

C) oracledb execution with binds, DBMS_OUTPUT, error mapping, transactions

```python
import oracledb
import sys

def enable_dbms_output(cur, bufsize=1000000):
    cur.callproc("dbms_output.enable", [bufsize])

def fetch_dbms_output(cur):
    lines = []
    status = cur.var(oracledb.NUMBER)
    line = cur.var(oracledb.STRING)
    while True:
        cur.callproc("dbms_output.get_line", [line, status])
        if status.getvalue() != 0:
            break
        lines.append(line.getvalue())
    return lines

def run_statements(conn, statements, binds_map=None, show_dbms_output=False, continue_on_error=False):
    cur = conn.cursor()
    if show_dbms_output:
        enable_dbms_output(cur)
    for sql in statements:
        try:
            # Strip trailing semicolon for safety
            sql = sql.strip()
            if sql.endswith(";"):
                sql = sql[:-1]
            # Skip SQL*Plus-only commands that may have slipped through
            if re.match(r"^\s*(SET|SPOOL|PROMPT|COLUMN|TTITLE|BTITLE|PAUSE)\b", sql, re.I):
                continue
            cur.execute(sql, binds_map or {})
            if show_dbms_output:
                for l in fetch_dbms_output(cur):
                    print(l)
        except oracledb.DatabaseError as e:
            err = e.args[0]
            print(f"ERROR {err.code}: {err.message}", file=sys.stderr)
            if not continue_on_error:
                conn.rollback()
                sys.exit(err.code)
    conn.commit()
```

D) OUT binds / SQL*Plus VARIABLE/PRINT replacement

oracledb

```python
with conn.cursor() as cur:
    out_num = cur.var(oracledb.NUMBER)
    cur.execute("begin :res := my_pkg.compute_total(:p_id); end;", {"p_id": 42, "res": out_num})
    print("Result:", out_num.getvalue())
```

SQLAlchemy 2.x

```python
from sqlalchemy import create_engine, text, outparam, Integer

engine = create_engine("oracle+oracledb://user:pass@host:port/service_name")

with engine.begin() as conn:
    stmt = text("begin :o := my_pkg.compute_total(:p_id); end;")
    result = conn.execute(
        stmt.bindparams(text.bindparam("p_id", value=42), outparam("o", Integer))
    )
    o_val = result.out_parameters["o"]
    print("Result:", o_val)
```

E) Spooling query results to CSV (replacing SPOOL and SQL*Plus formatting)

```python
import csv

def query_to_csv(cur, sql, binds, csv_path):
    cur.execute(sql, binds)
    cols = [d[0] for d in cur.description]
    with open(csv_path, "w", newline="", encoding="utf-8") as f:
        w = csv.writer(f)
        w.writerow(cols)
        for row in cur:
            w.writerow(row)
```

F) WHENEVER SQLERROR EXIT/CONTINUE and exit codes

```python
import sys

def main():
    continue_on_error = False  # emulate WHENEVER SQLERROR CONTINUE if True
    try:
        with oracledb.connect(user=u, password=p, dsn=dsn) as conn:
            run_statements(conn, stmts, binds_map=binds, show_dbms_output=True,
                           continue_on_error=continue_on_error)
    except oracledb.DatabaseError as e:
        err = e.args[0]
        # Emulate WHENEVER SQLERROR EXIT SQL.SQLCODE ROLLBACK
        sys.exit(err.code)
```

G) @ and @@ includes with a simple search path

```python
from pathlib import Path

def resolve_include(name, cwd, search_paths):
    p = Path(name)
    if p.is_absolute() and p.exists():
        return p
    # Try relative to current script
    p2 = (cwd / name).resolve()
    if p2.exists():
        return p2
    # Try search paths
    for base in search_paths:
        p3 = (Path(base) / name).resolve()
        if p3.exists():
            return p3
    raise FileNotFoundError(name)

def load_script(path, search_paths):
    seen = set()
    def _load(p, cwd):
        if p in seen:
            return
        seen.add(p)
        for line in p.read_text(encoding="utf-8").splitlines():
            m = re.match(r'^\s*@@?\s+(.+)$', line)  # @ or @@
            if m:
                inc = m.group(1).strip()
                incp = resolve_include(inc, cwd, search_paths)
                yield from _load(incp, incp.parent)
            else:
                yield line
    p = Path(path).resolve()
    return list(_load(p, p.parent))
```

H) Replacing EXEC/EXECUTE shorthand
SQL*Plus lets you do EXEC my_pkg.proc(:p). Convert to anonymous blocks.

```python
def exec_shortcut(cur, call, binds=None):
    # call like "my_pkg.proc(:p1, :p2)"
    cur.execute(f"begin {call}; end;", binds or {})
```

I) DESCRIBE replacement
- With SQLAlchemy:

```python
from sqlalchemy import create_engine, inspect
engine = create_engine("oracle+oracledb://user:pass@dsn")
insp = inspect(engine)
print(insp.get_columns("EMP", schema="SCOTT"))
```

- Or pure SQL:

```sql
select column_id, column_name, data_type, data_length, nullable
from all_tab_columns
where owner = :owner and table_name = :table
order by column_id;
```

Practical migration plan

1) Inventory which SQL*Plus directives you actually use
- Common: &, DEFINE/ACCEPT, SPOOL, @ includes, PROMPT, WHENEVER SQLERROR, SERVEROUTPUT, EXEC/VARIABLE/PRINT.
- Less common and usually droppable: TTITLE/BTITLE, BREAK/COMPUTE, AUTOTRACE, MARKUP, COLUMN FORMAT.

2) Decide path
- If scripts are big and you need to run them soon: implement a “parser + executor” that handles your subset (examples above). Keep SQL/PLSQL statements unchanged, only strip semicolons and “/”.
- If you can refactor: convert &variables to binds, drop formatting directives, and write output/formatting in Python. This gives safer, testable code with clear separation.

3) Build a small runner
- CLI flags: --dsn/--user/--pass, --define owner=SCOTT, --continue-on-error, --spool FILE for next SELECT, --echo.
- Behavior: read script + includes, preprocess &/&& and DEFINE/ACCEPT, split statements, execute, handle DBMS_OUTPUT, handle spooling and SELECT output.

4) Migrate gradually
- Start with low-risk scripts (read-only reports).
- Add OUT bind support for stored procedures.
- Replace EXEC shorthand.
- For data loads, switch to executemany and CSV ingestion for performance.

5) SQLAlchemy or pure oracledb?
- Use oracledb if you primarily run raw SQL/PLSQL and want full control over binds, var types, array DML, LOB streaming.
- Use SQLAlchemy if you also want a model layer, migrations (Alembic), and cross-database abstractions. For running existing scripts, you’ll still do text() and per-statement execution, so the benefit is mostly in engine/pool and metadata.

Common gotchas checklist
- Strip lone “/” lines after PL/SQL/DDL bodies.
- Remove trailing semicolons before driver execute.
- Don’t rely on SQL*Plus formatting; do it in Python.
- Use binds instead of text substitution; treat & as a migration aid only.
- Manage transactions explicitly; don’t assume autocommit.
- Enable and fetch DBMS_OUTPUT explicitly.
- Be explicit about NLS formats or format in Python.
- Map errors to exit codes if you need SQL*Plus-like behavior.
- Use executemany for bulk DML.

If you share a small representative script, I can sketch a direct before/after (SQL*Plus -> Python + SQL/PLSQL) version tailored to your actual directives.
  </div>
  <div style="border-left: 1px solid #ccc; width: 45%; padding-left: 10px;">
  *GR-4*
Below, I'll address your query on migrating SQL scripts that contain SQL*Plus-specific directives to Python using either the `oracledb` library (the official Oracle Database driver for Python, formerly cx_Oracle) or SQLAlchemy (a SQL toolkit and ORM that can wrap oracledb or other drivers). This migration can be valuable for automation, integration with other Python tools, and better error handling, but it comes with challenges because SQL*Plus is a specialized Oracle client with its own scripting language extensions that aren't part of standard SQL.

I'll first catalog the key issues you might encounter, then provide suggestions for overcoming them, including code examples. These suggestions assume you're dealing with Oracle Database scripts and aim to preserve the original script's intent while making them executable via Python. Note that a full migration might require scripting a parser or converter tool to handle large numbers of scripts—tools like regular expressions or ANTLR could help automate this.

### Catalog of Issues in Migration

SQL*Plus scripts often mix standard SQL (e.g., SELECT, INSERT, CREATE) with SQL*Plus-specific directives, which Python libraries like oracledb or SQLAlchemy won't understand natively. Here's a breakdown of common issues:

1. **SQL*Plus Commands and Settings**:
   - Directives like `SET ECHO OFF`, `SET VERIFY OFF`, `SET FEEDBACK OFF`, `SET HEADING OFF`, or `SET PAGESIZE 0` control output formatting, echoing, and behavior. These aren't SQL and will cause errors if executed as-is.
   - Output-related commands like `SPOOL filename` (to capture output to a file) or `PROMPT message` (to display text) have no direct SQL equivalent.

2. **Variable Substitution and User Input**:
   - Substitution variables (e.g., `&var` or `&&var`) allow dynamic values. These are resolved at runtime in SQL*Plus but aren't supported in standard SQL execution.
   - `ACCEPT var PROMPT 'Enter value:'` prompts for user input, which Python would need to handle programmatically.
   - `DEFINE var = value` sets variables for use in scripts.

3. **Error Handling and Flow Control**:
   - `WHENEVER SQLERROR EXIT FAILURE` or `WHENEVER OSERROR EXIT` controls error behavior, exiting on failure. Python libraries throw exceptions instead, so you'd need to implement similar logic.
   - Conditional logic (e.g., based on SQL%ROWCOUNT) might be embedded in PL/SQL blocks, but SQL*Plus-specific exits or pauses aren't portable.

4. **Script Inclusion and Modularization**:
   - `@script.sql` or `@@script.sql` includes and runs other scripts. This requires Python to read and execute multiple files in sequence.

5. **Host and OS Integration**:
   - `HOST command` or `!command` executes OS commands (e.g., `HOST echo "Starting..."`). Python can handle this natively, but it breaks the "pure SQL" flow.
   - Environment variable access (e.g., via `COLUMN` or substitution) might rely on SQL*Plus's environment.

6. **Output Formatting and Reporting**:
   - Commands like `COLUMN column_name FORMAT A20`, `BREAK ON column`, or `TTITLE 'Report Title'` format query results for readability. Python libraries return raw data (e.g., as lists or DataFrames), so formatting must be handled in code.
   - Large result sets or CLOB/BLOB handling might differ, especially with SQL*Plus's buffering.

7. **PL/SQL and Anonymous Blocks**:
   - SQL*Plus handles PL/SQL blocks with `/` as a terminator. In Python, you need to ensure blocks are executed correctly (e.g., via `BEGIN...END;`).
   - Bind variables (e.g., `:bind_var`) are supported in both, but SQL*Plus's substitution vars need conversion.

8. **Performance and Connection Management**:
   - SQL*Plus manages connections implicitly; in Python, you must handle connections, cursors, commits, and rollbacks explicitly.
   - Batch execution of multiple statements in a script might require splitting and executing them one by one, potentially affecting performance.

9. **Security and Compatibility**:
   - Scripts might assume SQL*Plus's security model (e.g., no injection protection for substitutions). Python requires careful parameterization to avoid SQL injection.
   - Version differences: oracledb/SQLAlchemy might not support very old Oracle features or SQL*Plus quirks.

10. **Scalability for Many Scripts**:
    - Manually converting hundreds of scripts is error-prone; automation is needed but adds complexity.

These issues can lead to scripts failing to execute, producing incorrect output, or losing functionality like user prompts.

### Suggestions to Overcome the Problems

The general approach is to:
- **Parse and Convert Scripts**: Strip out SQL*Plus directives and translate them into Python logic. Use Python's `re` module for simple parsing or build a more robust parser.
- **Execute Pure SQL**: Use oracledb for low-level control or SQLAlchemy for higher-level abstraction (e.g., easier connection pooling).
- **Mimic Behaviors**: Handle variables, inputs, outputs, and errors in Python code.
- **Test Iteratively**: Run scripts in a test environment and compare outputs with original SQL*Plus runs.

Install dependencies: `pip install oracledb` or `pip install sqlalchemy oracledb` (SQLAlchemy requires a driver like oracledb).

#### 1. Handling SQL*Plus Commands and Settings
   - **Suggestion**: Remove these from the script and implement equivalents in Python (e.g., suppress output echoing by not printing queries).
   - **Example** (Using oracledb to execute a script with SET commands removed):
     Original SQL*Plus script (`example.sql`):
     ```
     SET ECHO OFF
     SET VERIFY OFF
     SELECT * FROM employees;
     ```
     Python migration (strip SET lines and execute):
     ```python
     import oracledb

     def execute_script(connection, script_path):
         with open(script_path, 'r') as f:
             script = f.read()
             # Simple parse: remove SET lines
             lines = [line for line in script.splitlines() if not line.strip().upper().startswith('SET')]
             cleaned_script = '\n'.join(lines)

         cursor = connection.cursor()
         cursor.execute(cleaned_script)  # Assumes single statement; split for multi
         results = cursor.fetchall()
         # Mimic no echoing: don't print the query
         return results

     # Connection setup
     connection = oracledb.connect(user="youruser", password="yourpass", dsn="yourdsn")
     results = execute_script(connection, 'example.sql')
     print(results)  # Handle output in Python
     connection.close()
     ```

#### 2. Variable Substitution and User Input
   - **Suggestion**: Replace `&var` with Python string formatting or bind variables. For `ACCEPT`, use `input()` for prompts. For `DEFINE`, set Python variables.
   - **Example** (Using SQLAlchemy for input and substitution):
     Original:
     ```
     ACCEPT emp_id PROMPT 'Enter employee ID: '
     SELECT * FROM employees WHERE id = &emp_id;
     ```
     Python (prompt in code, use bind vars):
     ```python
     from sqlalchemy import create_engine, text

     engine = create_engine('oracle+oracledb://youruser:yourpass@yourdsn')
     with engine.connect() as conn:
         emp_id = input('Enter employee ID: ')  # Mimics ACCEPT
         query = text("SELECT * FROM employees WHERE id = :emp_id")  # Bind to avoid injection
         result = conn.execute(query, {"emp_id": emp_id})
         print(result.fetchall())
     ```

#### 3. Error Handling and Flow Control
   - **Suggestion**: Use try-except blocks to catch exceptions and mimic `WHENEVER`. For exits, use `sys.exit()`.
   - **Example** (oracledb with error handling):
     ```python
     import oracledb
     import sys

     connection = oracledb.connect(user="youruser", password="yourpass", dsn="yourdsn")
     cursor = connection.cursor()
     try:
         cursor.execute("SELECT * FROM non_existent_table")  # Will fail
     except oracledb.DatabaseError as e:
         print(f"Error: {e}")
         sys.exit(1)  # Mimics WHENEVER SQLERROR EXIT FAILURE
     finally:
         connection.close()
     ```

#### 4. Script Inclusion
   - **Suggestion**: Recursively read and concatenate included scripts in Python.
   - **Example** (Simple recursive loader with oracledb):
     ```python
     import re

     def load_script(file_path):
         with open(file_path, 'r') as f:
             content = f.read()
         # Find @includes
         includes = re.findall(r'@\s*(\S+)', content)
         for inc in includes:
             inc_content = load_script(inc)  # Recursive
             content = content.replace(f'@{inc}', inc_content)
         return content

     # Then execute as in previous examples
     ```

#### 5. Output Formatting and Spooling
   - **Suggestion**: Use Python's `pandas` for formatting (e.g., to DataFrame) and write to files. Mimic `SPOOL` with file I/O.
   - **Example** (SQLAlchemy with spooling):
     ```python
     from sqlalchemy import create_engine, text
     import pandas as pd

     engine = create_engine('oracle+oracledb://youruser:yourpass@yourdsn')
     with engine.connect() as conn, open('output.txt', 'w') as spool_file:  # Mimics SPOOL
         result = conn.execute(text("SELECT * FROM employees"))
         df = pd.DataFrame(result.fetchall(), columns=result.keys())
         spool_file.write(df.to_string())  # Formatted output
         # Mimic COLUMN FORMAT: df['name'] = df['name'].apply(lambda x: f"{x:<20}")
     ```

#### 6. Host Commands and OS Integration
   - **Suggestion**: Use `subprocess` to run OS commands.
   - **Example**:
     Original: `HOST echo "Done"`
     Python:
     ```python
     import subprocess
     subprocess.run(['echo', 'Done'])
     ```

#### Additional Tips for Large-Scale Migration
- **Automation Tool**: Build a Python script that parses all your SQL files, removes/replaces directives using regex (e.g., `re.sub(r'^SET .*$', '', script, flags=re.MULTILINE)`), and generates Python wrappers.
- **Hybrid Approach**: For complex scripts, keep them as-is and call SQL*Plus from Python via `subprocess` (e.g., `subprocess.run(['sqlplus', 'user/pass@dsn', '@script.sql'])`), but this doesn't fully migrate to Python.
- **Testing**: Use Oracle's `DBMS_OUTPUT` for debugging PL/SQL in Python. Compare outputs with `diff` tools.
- **Performance**: For batch scripts, use oracledb's `executemany()` or SQLAlchemy's bulk operations.
- **Resources**: Check Oracle's oracledb docs for bind vars and PL/SQL execution. SQLAlchemy's `text()` is great for raw SQL.

If your scripts have specific patterns or examples, provide more details for tailored advice!
  </div>



