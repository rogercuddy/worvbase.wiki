


## CL-S4
```python
#!/usr/bin/env python3
import ast
import sys
from pathlib import Path
from datetime import datetime
from collections import defaultdict

class FunctionFinder(ast.NodeVisitor):
    def __init__(self, filepath):
        self.filepath = filepath
        self.results = []
    
    def visit_Call(self, node):
        # Direct function calls: func()
        if isinstance(node.func, ast.Name) and node.func.id in target_functions:
            self.results.append((self.filepath, node.lineno, node.func.id))
        # Method calls: obj.func()
        elif isinstance(node.func, ast.Attribute) and node.func.attr in target_functions:
            self.results.append((self.filepath, node.lineno, node.func.attr))
        self.generic_visit(node)

def load_functions_from_file(functions_file):
    """Load function names from a file, one per line."""
    try:
        with open(functions_file, 'r', encoding='utf-8') as f:
            functions = {line.strip() for line in f if line.strip() and not line.startswith('#')}
        return functions
    except FileNotFoundError:
        print(f"Error: Functions file '{functions_file}' not found.")
        sys.exit(1)
    except Exception as e:
        print(f"Error reading functions file: {e}")
        sys.exit(1)

def search_file(filepath):
    """Search for function calls in a single Python file."""
    try:
        with open(filepath, 'r', encoding='utf-8') as f:
            content = f.read()
        tree = ast.parse(content)
        finder = FunctionFinder(filepath)
        finder.visit(tree)
        return finder.results
    except SyntaxError:
        print(f"Warning: Syntax error in {filepath}, skipping...")
        return []
    except Exception as e:
        print(f"Warning: Error processing {filepath}: {e}")
        return []

def generate_html_report(results, search_path, functions_file, output_file="function_usage_report.html"):
    """Generate a nicely formatted HTML report."""
    
    # Organize results by function name
    function_usage = defaultdict(list)
    for filepath, lineno, funcname in results:
        function_usage[funcname].append((filepath, lineno))
    
    # Sort functions alphabetically
    sorted_functions = sorted(function_usage.keys())
    
    # Calculate statistics
    total_files_searched = len(list(Path(search_path).rglob('*.py')))
    total_usages = len(results)
    functions_found = len(function_usage)
    functions_not_found = len(target_functions) - functions_found
    
    html_content = f"""
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Function Usage Report</title>
    <style>
        body {{
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            line-height: 1.6;
            margin: 0;
            padding: 20px;
            background-color: #f5f5f5;
        }}
        .container {{
            max-width: 1200px;
            margin: 0 auto;
            background-color: white;
            padding: 30px;
            border-radius: 10px;
            box-shadow: 0 0 20px rgba(0,0,0,0.1);
        }}
        h1 {{
            color: #2c3e50;
            text-align: center;
            margin-bottom: 30px;
            border-bottom: 3px solid #3498db;
            padding-bottom: 10px;
        }}
        .summary {{
            background-color: #ecf0f1;
            padding: 20px;
            border-radius: 8px;
            margin-bottom: 30px;
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 15px;
        }}
        .stat-box {{
            background-color: white;
            padding: 15px;
            border-radius: 5px;
            text-align: center;
            box-shadow: 0 2px 5px rgba(0,0,0,0.1);
        }}
        .stat-number {{
            font-size: 2em;
            font-weight: bold;
            color: #3498db;
        }}
        .stat-label {{
            color: #7f8c8d;
            font-size: 0.9em;
        }}
        .function-section {{
            margin-bottom: 30px;
            border: 1px solid #ddd;
            border-radius: 8px;
            overflow: hidden;
        }}
        .function-header {{
            background-color: #3498db;
            color: white;
            padding: 15px;
            font-size: 1.2em;
            font-weight: bold;
        }}
        .usage-count {{
            background-color: #2980b9;
            color: white;
            padding: 5px 10px;
            border-radius: 15px;
            font-size: 0.9em;
            margin-left: 10px;
        }}
        .usage-list {{
            padding: 0;
            margin: 0;
            list-style: none;
        }}
        .usage-item {{
            padding: 12px 20px;
            border-bottom: 1px solid #ecf0f1;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }}
        .usage-item:last-child {{
            border-bottom: none;
        }}
        .usage-item:hover {{
            background-color: #f8f9fa;
        }}
        .file-path {{
            font-family: 'Courier New', monospace;
            color: #2c3e50;
            flex-grow: 1;
        }}
        .line-number {{
            background-color: #e74c3c;
            color: white;
            padding: 3px 8px;
            border-radius: 12px;
            font-size: 0.8em;
            font-weight: bold;
        }}
        .no-usage {{
            padding: 20px;
            text-align: center;
            color: #7f8c8d;
            font-style: italic;
        }}
        .not-found-section {{
            background-color: #fff3cd;
            border: 1px solid #ffeaa7;
            border-radius: 8px;
            padding: 20px;
            margin-top: 30px;
        }}
        .not-found-header {{
            color: #856404;
            font-weight: bold;
            margin-bottom: 10px;
        }}
        .not-found-list {{
            color: #856404;
            font-family: 'Courier New', monospace;
        }}
        .metadata {{
            margin-top: 30px;
            padding-top: 20px;
            border-top: 1px solid #ddd;
            color: #7f8c8d;
            font-size: 0.9em;
        }}
    </style>
</head>
<body>
    <div class="container">
        <h1>Function Usage Report</h1>
        
        <div class="summary">
            <div class="stat-box">
                <div class="stat-number">{total_usages}</div>
                <div class="stat-label">Total Usages</div>
            </div>
            <div class="stat-box">
                <div class="stat-number">{functions_found}</div>
                <div class="stat-label">Functions Found</div>
            </div>
            <div class="stat-box">
                <div class="stat-number">{total_files_searched}</div>
                <div class="stat-label">Files Searched</div>
            </div>
            <div class="stat-box">
                <div class="stat-number">{len(target_functions)}</div>
                <div class="stat-label">Functions Searched</div>
            </div>
        </div>
"""

    # Add sections for each function found
    for func_name in sorted_functions:
        usages = function_usage[func_name]
        usage_count = len(usages)
        
        html_content += f"""
        <div class="function-section">
            <div class="function-header">
                {func_name}
                <span class="usage-count">{usage_count} usage{'s' if usage_count != 1 else ''}</span>
            </div>
            <ul class="usage-list">
"""
        
        # Sort usages by file path, then by line number
        sorted_usages = sorted(usages, key=lambda x: (str(x[0]), x[1]))
        
        for filepath, lineno in sorted_usages:
            # Make path relative to search path for cleaner display
            try:
                rel_path = Path(filepath).relative_to(Path(search_path))
            except ValueError:
                rel_path = filepath
            
            html_content += f"""
                <li class="usage-item">
                    <span class="file-path">{rel_path}</span>
                    <span class="line-number">Line {lineno}</span>
                </li>
"""
        
        html_content += """
            </ul>
        </div>
"""

    # Add section for functions not found
    functions_not_found_list = sorted(target_functions - set(function_usage.keys()))
    if functions_not_found_list:
        html_content += f"""
        <div class="not-found-section">
            <div class="not-found-header">Functions Not Found ({len(functions_not_found_list)}):</div>
            <div class="not-found-list">
                {', '.join(functions_not_found_list)}
            </div>
        </div>
"""

    # Add metadata
    html_content += f"""
        <div class="metadata">
            <strong>Report Details:</strong><br>
            Generated: {datetime.now().strftime('%Y-%m-%d %H:%M:%S')}<br>
            Functions file: {functions_file}<br>
            Search path: {search_path}<br>
            Output file: {output_file}
        </div>
    </div>
</body>
</html>
"""

    # Write the HTML file
    try:
        with open(output_file, 'w', encoding='utf-8') as f:
            f.write(html_content)
        print(f"HTML report generated: {output_file}")
    except Exception as e:
        print(f"Error writing HTML report: {e}")

def main():
    if len(sys.argv) != 3:
        print("Usage: python script.py <functions_file> <search_path>")
        print("  functions_file: Text file containing function names (one per line)")
        print("  search_path: Directory to search for Python files")
        sys.exit(1)
    
    functions_file = sys.argv[1]
    search_path = sys.argv[2]
    
    # Validate inputs
    if not Path(functions_file).exists():
        print(f"Error: Functions file '{functions_file}' does not exist.")
        sys.exit(1)
    
    if not Path(search_path).exists():
        print(f"Error: Search path '{search_path}' does not exist.")
        sys.exit(1)
    
    if not Path(search_path).is_dir():
        print(f"Error: Search path '{search_path}' is not a directory.")
        sys.exit(1)
    
    # Load target functions
    global target_functions
    target_functions = load_functions_from_file(functions_file)
    
    if not target_functions:
        print("Error: No valid function names found in the functions file.")
        sys.exit(1)
    
    print(f"Loaded {len(target_functions)} function names from {functions_file}")
    print(f"Searching for Python files in {search_path}...")
    
    # Search for function usage
    search_path_obj = Path(search_path)
    all_results = []
    file_count = 0
    
    for py_file in search_path_obj.rglob('*.py'):
        file_count += 1
        results = search_file(py_file)
        all_results.extend(results)
        if file_count % 50 == 0:  # Progress indicator
            print(f"Processed {file_count} files...")
    
    print(f"Completed search of {file_count} Python files.")
    print(f"Found {len(all_results)} total function usages.")
    
    # Generate HTML report
    generate_html_report(all_results, search_path, functions_file)

if __name__ == "__main__":
    main()

```

## GK-4
```python
import ast
import os
import sys
from pathlib import Path
from collections import defaultdict
import html  # For escaping any special characters in paths/names

class FunctionCallVisitor(ast.NodeVisitor):
    def __init__(self, filename, target_functions):
        self.filename = filename
        self.target_functions = target_functions
        self.matches = []

    def visit_Call(self, node):
        func_name = None
        if isinstance(node.func, ast.Name) and node.func.id in self.target_functions:
            func_name = node.func.id  # Top-level function call, e.g., my_func()
        elif isinstance(node.func, ast.Attribute) and node.func.attr in self.target_functions:
            func_name = node.func.attr  # Method call, e.g., obj.my_func()
        
        if func_name:
            self.matches.append((self.filename, node.lineno, node.col_offset + 1, func_name))
        
        self.generic_visit(node)

def find_function_calls_in_file(filepath, target_functions):
    try:
        with open(filepath, 'r', encoding='utf-8') as f:
            tree = ast.parse(f.read(), filename=str(filepath))
    except Exception as e:
        print(f"Error parsing {filepath}: {e}", file=sys.stderr)
        return []
    
    visitor = FunctionCallVisitor(str(filepath), target_functions)
    visitor.visit(tree)
    return visitor.matches

def search_directory(root_path, target_functions):
    results = defaultdict(list)
    for pyfile in Path(root_path).rglob('*.py'):
        matches = find_function_calls_in_file(pyfile, target_functions)
        for match in matches:
            filepath, lineno, col, funcname = match
            results[funcname].append((filepath, lineno, col))
    return results

def generate_html_report(results, output_file='function_usage_report.html'):
    # Sort functions alphabetically
    sorted_functions = sorted(results.keys())
    
    html_content = """
    <!DOCTYPE html>
    <html lang="en">
    <head>
        <meta charset="UTF-8">
        <meta name="viewport" content="width=device-width, initial-scale=1.0">
        <title>Function Usage Report</title>
        <style>
            body { font-family: Arial, sans-serif; margin: 20px; }
            h1 { text-align: center; }
            h2 { color: #333; border-bottom: 1px solid #ccc; padding-bottom: 5px; }
            ul { list-style-type: none; padding: 0; }
            li { margin: 5px 0; padding: 5px; background-color: #f9f9f9; border-radius: 4px; }
            li:hover { background-color: #e9e9e9; }
            .no-usages { color: #888; font-style: italic; }
        </style>
    </head>
    <body>
        <h1>Function Usage Report</h1>
    """
    
    for funcname in sorted_functions:
        locations = results[funcname]
        # Sort locations by filepath, then lineno
        sorted_locations = sorted(locations, key=lambda x: (x[0], x[1]))
        
        html_content += f"<h2>{html.escape(funcname)}</h2>\n"
        if not sorted_locations:
            html_content += "<p class='no-usages'>No usages found.</p>\n"
        else:
            html_content += "<ul>\n"
            for filepath, lineno, col in sorted_locations:
                location_str = f"{html.escape(filepath)}:{lineno}:{col}"
                html_content += f"<li>{location_str}</li>\n"
            html_content += "</ul>\n"
    
    html_content += "</body></html>"
    
    with open(output_file, 'w', encoding='utf-8') as f:
        f.write(html_content)
    
    print(f"HTML report generated: {output_file}")

if __name__ == "__main__":
    if len(sys.argv) != 3:
        print("Usage: python find_function_usages.py /path/to/functions.txt /path/to/search")
        sys.exit(1)
    
    functions_file = sys.argv[1]
    root = sys.argv[2]
    
    # Read function names from file (one per line, strip whitespace)
    try:
        with open(functions_file, 'r', encoding='utf-8') as f:
            target_functions = set(line.strip() for line in f if line.strip())
    except Exception as e:
        print(f"Error reading functions file {functions_file}: {e}", file=sys.stderr)
        sys.exit(1)
    
    if not target_functions:
        print("No function names provided in the file.")
        sys.exit(1)
    
    results = search_directory(root, target_functions)
    generate_html_report(results)

```


## GPT5 high
### Design
Here’s a concrete design for a Python utility that scans a codebase and documents all cross-file dependencies and imports (excluding Python standard library). Please review and we can adjust before moving to implementation.

Overview
- Goal: Produce a complete, easy-to-read view of how modules in a project import each other (cross-file dependencies) and what third-party modules are imported.
- Excludes: All imports that resolve to Python’s standard library.
- Deliverables:
  - Machine-readable JSON with a precise dependency graph.
  - Human-friendly Markdown report with summaries, tables, and diagrams (Mermaid).
  - Optional Graphviz DOT export for tooling.

Scope and definitions
- Internal module: A Python file in the target project (module or package __init__.py).
- External dependency: Any imported top-level module not resolved to an internal module and not part of the Python standard library.
- Cross-file dependency: An internal module A importing internal module B, detected statically.
- Imports covered:
  - import x, import x.y
  - from x import y, from .x import y, from .. import z
  - if TYPE_CHECKING: imports (tagged as type-only)
  - Dynamic imports with string literals via importlib.import_module("__name__") or __import__.
- Files covered: .py (optionally .pyi via flag).

High-level architecture
1) Discovery
- Walk the project root and collect Python files.
- Identify package boundaries:
  - Recognize classic packages (directories containing __init__.py).
  - Optionally recognize namespace packages (PEP 420) without __init__.py.
- Derive fully qualified module names from paths relative to the chosen roots (supports src/ layout).

2) Parsing and collection
- Parse AST for each file and collect:
  - Normal imports, from-imports, relative imports.
  - Type-only imports under if typing.TYPE_CHECKING.
  - Dynamic imports with literal strings.
  - Keep raw import strings and resolved absolute module names.

3) Resolution and classification
- Resolve relative imports to absolute module names using the current module’s package.
- Map imported module names to internal files where possible:
  - Prefer exact module matches (e.g., package.sub.module).
  - Next, if from package import submodule and package.submodule is a real module, resolve to that; otherwise, treat as attribute import against package.
- Classify each imported name as:
  - internal (maps to a project module/file),
  - external-third-party,
  - standard-library (excluded from final outputs).
- Standard library detection (no imports executed):
  - If Python >= 3.10: use sys.stdlib_module_names plus sys.builtin_module_names.
  - Fallback: find_spec and compare origin path with sysconfig.get_paths()['stdlib']; treat 'built-in'/'frozen' as stdlib; include lib-dynload.
  - Always test top-level module name (first segment).

4) Graph building and analysis
- Build a directed graph of internal modules (nodes) with edges for:
  - normal imports
  - type-only imports
  - dynamic imports
- Compute:
  - Fan-in (incoming edges) and fan-out (outgoing edges).
  - Strongly connected components (cycles).
  - Orphans (internal modules with fan-in = 0).
- Aggregate external-third-party dependencies with the set of internal modules that import them.

5) Reporting
- JSON: complete graph and metadata.
- Markdown: readable report with summaries, tables, hotspots, and Mermaid diagrams.
- DOT: optional.

CLI design
- Command: pyxref (working name)
- Arguments:
  - path: project root
  - --package-roots: one or more subdirs treated as import roots (e.g., src, lib); default = project root
  - --include/--exclude: glob patterns (e.g., "tests/**", "venv/**")
  - --namespace-packages: enable PEP 420 (default on)
  - --follow-symlinks: default off
  - --formats: markdown,json[,dot]
  - --out-dir: output directory
  - --max-mermaid-nodes: threshold for full graph; if exceeded, switch to per-package subgraphs
  - --include-pyi: include .pyi stubs
  - --show-type-imports: include type-only edges in visualizations
  - --show-dynamic-imports: include dynamic edges
- Exit codes:
  - 0 success
  - non-zero for fatal errors (parse errors are reported but do not abort unless configured)

Data model (JSON)
- Top-level
  - project_root
  - generated_at
  - python_version
  - config: CLI options used
  - nodes: list of modules
    - name: fully qualified module name (e.g., pkg.sub.mod)
    - path: relative filesystem path
    - is_package: bool
    - package_root: top-level package (e.g., pkg)
  - edges: list
    - from: module name
    - to: module name
    - kind: import | type | dynamic
    - via: raw import string (optional)
  - external_dependencies: list
    - name: top-level external module
    - imported_by: list of internal module names
    - occurrences: count
  - cycles: list of SCCs (each SCC is a list of module names)
  - stats:
    - num_modules
    - num_internal_edges
    - num_external_modules
    - num_cycles
    - top_fan_in: top N modules by fan-in
    - top_fan_out: top N modules by fan-out

Markdown report structure
- Title and summary
  - Project path, timestamp, Python version
  - Totals: internal modules, internal edges, external deps, cycles
- Hotspots
  - Top fan-in and fan-out lists (tables)
  - Orphans
- Cycles
  - Each cycle (SCC) listed with member modules
- External dependencies (excluding stdlib)
  - Table: name, used by count, sample modules
- Internal dependencies (by package)
  - For each top-level package: a table of modules and their internal imports
- Reverse dependencies (selected top modules only)
  - Modules with highest fan-in and who depends on them
- Graphs (Mermaid)
  - Overall graph (if size allows)
  - Per-package subgraphs when large
  - Legend explaining edge types (normal/type/dynamic)

Example Mermaid snippet (small projects)
graph TD
  pkg.a --> pkg.b
  pkg.a --> pkg.c
  pkg.b --> pkg.c
  classDef type stroke-dasharray: 4 2;
  classDef dyn stroke-dasharray: 2 2;
  pkg.types:::type --> pkg.core
  pkg.loader:::dyn --> pkg.plugins

Edge cases and decisions
- Relative imports:
  - from . import x resolves to sibling within current package.
  - from ..pkg import y resolves up one package.
- Ambiguous from-imports:
  - from X import Y first tries X.Y; if not present, treated as attribute import of X (record edge to X if internal).
- Star imports (from X import *):
  - Record dependency on X only.
- Type-only imports:
  - Captured if under if TYPE_CHECKING; optionally included in graph with dashed edges.
- Dynamic imports:
  - Only string literal module names are captured; non-literal expressions are summarized (counted as unknown dynamic import).
- Namespace packages:
  - Enabled by default (treat dirs as packages even without __init__.py).
- sys.path mutations:
  - Static assumptions based on file layout; cannot fully emulate runtime sys.path changes.
- Duplicate module names:
  - If two files map to the same fully qualified name, the last encountered path wins and a warning is reported.

Performance considerations
- Single pass AST parse per file.
- O(N + E) analyses; Tarjan’s SCC for cycles.
- Caching stdlib determination for top-level module names to avoid repeated spec lookups.
- Batched output; streaming logs for parse errors.

Quality gates and validation
- Unit tests:
  - Relative import resolution
  - Type-only imports
  - Dynamic literal imports
  - Stdlib exclusion across versions
  - Namespace packages vs classic packages
- Integration tests on:
  - Flat layout
  - src/ layout
  - Mixed packages
- Smoke-test on a medium-size OSS project to ensure scale.

No external runtime dependencies
- Implementation will use only the Python standard library.
- Output formats (Markdown, JSON, DOT) generated directly; Mermaid is plain text.

Open questions for you
- Layout:
  - Do you use a src/ layout (e.g., src/my_pkg/)? If so, should src be the default package root?
  - Any directories to exclude by default (e.g., venv, .venv, .git, build, dist, .mypy_cache, tests)?
- Scope:
  - Include .pyi stub files?
  - Include type-only imports in the main graphs by default?
- Output:
  - Do you want a single consolidated Markdown report, or also per-package reports?
  - Preference for Mermaid vs DOT as primary diagram format?
- Thresholds:
  - Max number of nodes before we automatically switch to per-package graphs?

If this design fits your expectations, I’ll proceed to implement the CLI and core analysis components accordingly.

### Implementation
```python
Awesome — I’ll implement the utility now with your preferences:
- Exclude any directory whose name contains “web” (case-insensitive).
- Do not include stub files (.pyi).
- Produce a single Markdown report.

Below is a self-contained CLI tool you can drop into your repo. It analyzes cross-file dependencies (internal imports) and lists third-party external imports (excluding Python standard library). It also generates a Mermaid diagram in the report for visualizing internal dependencies.

Copy this into a file named pyxref.py and run it as shown in the “Usage” section.

```python
#!/usr/bin/env python3
# pyxref.py
# Cross-file dependency analyzer (excludes stdlib; skips directories containing "web"; no .pyi)
from __future__ import annotations

import argparse
import ast
import os
import sys
import sysconfig
import importlib.util
from dataclasses import dataclass
from datetime import datetime
from pathlib import Path
from typing import Dict, List, Optional, Set, Tuple, Iterable, DefaultDict
from collections import defaultdict, Counter
import keyword

# -----------------------------
# Data models
# -----------------------------

@dataclass(frozen=True)
class ModuleNode:
    name: str              # fully-qualified module name, e.g. pkg.sub.mod OR pkg (namespace)
    path: str              # relative path; for namespace packages a descriptive marker
    is_package: bool       # True for __init__.py or synthetic namespace packages


@dataclass(frozen=True)
class Edge:
    src: str               # module name
    dst: str               # module name
    kind: str              # 'import' | 'type' | 'dynamic'


@dataclass
class UnresolvedImport:
    kind: str              # 'import' | 'type' | 'dynamic'
    import_type: str       # 'import' | 'from' | 'dynamic'
    module: Optional[str]  # for 'from': base module (may be None if relative only); for 'import': alias.name; for dynamic: the literal module string
    names: List[str]       # for 'from': names; for 'import': exactly one per record; for dynamic: []
    level: int             # from-import relative level (0=absolute), else 0
    raw: str               # human-readable form
    lineno: int
    col: int


# -----------------------------
# Standard library detection
# -----------------------------

class StdlibDetector:
    def __init__(self) -> None:
        self._cache: Dict[str, bool] = {}
        self._builtins: Set[str] = set(sys.builtin_module_names)
        self._stdlib_names: Set[str] = set()
        if hasattr(sys, "stdlib_module_names"):
            try:
                self._stdlib_names = set(sys.stdlib_module_names)  # Python 3.10+
            except Exception:
                self._stdlib_names = set()
        # Known stdlib root
        self._stdlib_dir = Path(sysconfig.get_paths()["stdlib"]).resolve()
        # dynload directory (native extensions shipped with Python)
        self._dynload_dir = self._stdlib_dir / "lib-dynload"

    def is_stdlib(self, top_level: str) -> bool:
        if top_level in self._cache:
            return self._cache[top_level]
        # obvious cases
        if top_level in self._builtins or top_level in self._stdlib_names:
            self._cache[top_level] = True
            return True

        # Try to locate the module spec
        try:
            spec = importlib.util.find_spec(top_level)
        except Exception:
            spec = None

        if spec is None:
            # Unknown module; treat as non-stdlib (likely third-party or not installed)
            self._cache[top_level] = False
            return False

        # built-in/frozen
        origin = getattr(spec, "origin", None)
        if origin in ("built-in", "frozen"):
            self._cache[top_level] = True
            return True

        candidate_paths: List[Path] = []
        if origin and isinstance(origin, str):
            candidate_paths.append(Path(origin))
        search_locations = getattr(spec, "submodule_search_locations", None)
        if search_locations:
            for loc in search_locations:
                candidate_paths.append(Path(loc))

        # If any candidate is inside stdlib_dir or dynload_dir, consider it stdlib
        for p in candidate_paths:
            try:
                rp = p.resolve()
            except Exception:
                continue
            if self._is_subpath(rp, self._stdlib_dir) or self._is_subpath(rp, self._dynload_dir):
                self._cache[top_level] = True
                return True

        self._cache[top_level] = False
        return False

    @staticmethod
    def _is_subpath(path: Path, root: Path) -> bool:
        try:
            path.relative_to(root)
            return True
        except ValueError:
            return False


# -----------------------------
# Utilities
# -----------------------------

def is_valid_identifier_segment(seg: str) -> bool:
    return seg.isidentifier() and not keyword.iskeyword(seg)

def relpath_str(path: Path, start: Path) -> str:
    try:
        return str(path.relative_to(start))
    except Exception:
        return str(path)

def module_name_from_path(root: Path, file: Path) -> Optional[Tuple[str, bool]]:
    """
    Derive module name from file path relative to a package root.
    Returns (module_name, is_package). Skips segments that are not valid identifiers.
    """
    rel = file.relative_to(root)
    if rel.suffix != ".py":
        return None
    parts = list(rel.parts)
    if parts[-1].endswith(".pyi"):  # defensive; we already skip .pyi elsewhere
        return None

    is_pkg = parts[-1] == "__init__.py"
    if is_pkg:
        segs = parts[:-1]  # package path
    else:
        segs = parts[:-1] + [parts[-1][:-3]]  # drop .py

    if not segs:
        # a top-level __init__.py -> represents the root package
        return None

    # All segments must be valid identifiers
    if not all(is_valid_identifier_segment(s) for s in segs):
        return None

    mod = ".".join(segs)
    return mod, is_pkg


def should_exclude_dir(dirname: str) -> bool:
    # Exclude any dir whose name contains 'web' (case-insensitive)
    return "web" in dirname.lower()


# -----------------------------
# AST Import Collector
# -----------------------------

class ImportCollector(ast.NodeVisitor):
    def __init__(self) -> None:
        self.imports: List[UnresolvedImport] = []
        self._type_stack: List[bool] = [False]

    def _in_type_ctx(self) -> bool:
        # If any True in the stack means we are inside a TYPE_CHECKING block
        return any(self._type_stack)

    def visit_If(self, node: ast.If) -> None:
        if self._is_type_checking_expr(node.test):
            self._type_stack.append(True)
            for stmt in node.body:
                self.visit(stmt)
            self._type_stack.pop()
            # Else branch executes at runtime; not type-only
            for stmt in node.orelse:
                self.visit(stmt)
        else:
            self.generic_visit(node)

    @staticmethod
    def _is_type_checking_expr(expr: ast.AST) -> bool:
        # Matches `if typing.TYPE_CHECKING:` or `if TYPE_CHECKING:`
        if isinstance(expr, ast.Name) and expr.id == "TYPE_CHECKING":
            return True
        if isinstance(expr, ast.Attribute) and isinstance(expr.value, ast.Name):
            return expr.value.id == "typing" and expr.attr == "TYPE_CHECKING"
        return False

    def visit_Import(self, node: ast.Import) -> None:
        kind = "type" if self._in_type_ctx() else "import"
        for alias in node.names:
            raw = f"import {alias.name}"
            self.imports.append(UnresolvedImport(
                kind=kind,
                import_type="import",
                module=alias.name,
                names=[alias.asname] if alias.asname else [],
                level=0,
                raw=raw,
                lineno=node.lineno,
                col=node.col_offset,
            ))

    def visit_ImportFrom(self, node: ast.ImportFrom) -> None:
        kind = "type" if self._in_type_ctx() else "import"
        base = node.module  # could be None (e.g., from . import x)
        level = node.level or 0
        for alias in node.names:
            nm = alias.name
            if nm == "*":
                raw = f"from {'.' * level + (base or '')} import *"
                self.imports.append(UnresolvedImport(
                    kind=kind,
                    import_type="from",
                    module=base,
                    names=["*"],
                    level=level,
                    raw=raw,
                    lineno=node.lineno,
                    col=node.col_offset,
                ))
            else:
                raw = f"from {'.' * level + (base or '')} import {nm}"
                self.imports.append(UnresolvedImport(
                    kind=kind,
                    import_type="from",
                    module=base,
                    names=[nm],
                    level=level,
                    raw=raw,
                    lineno=node.lineno,
                    col=node.col_offset,
                ))

    def visit_Call(self, node: ast.Call) -> None:
        # Detect dynamic imports with literal strings:
        # - importlib.import_module("pkg.mod")
        # - __import__("pkg.mod")
        target = None
        if isinstance(node.func, ast.Attribute):
            if isinstance(node.func.value, ast.Name) and node.func.value.id == "importlib" and node.func.attr == "import_module":
                if node.args and isinstance(node.args[0], ast.Constant) and isinstance(node.args[0].value, str):
                    target = node.args[0].value
        elif isinstance(node.func, ast.Name) and node.func.id == "__import__":
            if node.args and isinstance(node.args[0], ast.Constant) and isinstance(node.args[0].value, str):
                target = node.args[0].value

        if target:
            kind = "type" if self._in_type_ctx() else "dynamic"
            raw = f"(dynamic) {ast.get_source_segment(self._source, node) if hasattr(self, '_source') else target}"
            self.imports.append(UnresolvedImport(
                kind=kind,
                import_type="dynamic",
                module=target,
                names=[],
                level=0,
                raw=raw,
                lineno=node.lineno,
                col=node.col_offset,
            ))

        self.generic_visit(node)

    def collect(self, source: str) -> List[UnresolvedImport]:
        # Allow visit_Call to attempt to include source snippet in raw (best effort)
        self._source = source
        try:
            tree = ast.parse(source)
        except SyntaxError:
            # Return empty; caller can log parse issue
            return []
        self.visit(tree)
        return self.imports


# -----------------------------
# Analysis
# -----------------------------

@dataclass
class AnalysisResult:
    nodes: Dict[str, ModuleNode]
    edges_internal: Set[Edge]           # only internal edges
    externals: Dict[str, Set[str]]      # external third-party top-level -> set(importing module names)
    external_occurrences: Counter       # same keys; counts of occurrences
    parse_errors: List[Tuple[str, str]] # (path, error)
    stats: Dict[str, int]               # assorted counts


def discover_modules(project_root: Path, package_roots: List[Path], follow_symlinks: bool = False) -> Dict[str, ModuleNode]:
    nodes: Dict[str, ModuleNode] = {}

    # Ensure package roots exist; default to [project_root] if empty
    roots = package_roots or [project_root]

    for base in roots:
        base = base.resolve()
        if not base.exists():
            continue
        for dirpath, dirnames, filenames in os.walk(base, followlinks=follow_symlinks):
            # Exclude directories containing 'web' anywhere in the name (case-insensitive)
            dirnames[:] = [d for d in dirnames if not should_exclude_dir(d)]
            # Skip hidden directories
            dirnames[:] = [d for d in dirnames if not d.startswith(".")]

            dpath = Path(dirpath)
            for fn in filenames:
                if not fn.endswith(".py"):
                    continue
                if fn.endswith(".pyi"):  # skip stub files
                    continue
                # Compose file path
                fpath = dpath / fn
                # Derive module name relative to this base
                nm_is = module_name_from_path(base, fpath)
                if nm_is is None:
                    continue
                mod_name, is_pkg = nm_is
                # Store node; prefer first occurrence; warn on duplicates by replacing and noting path?
                rel = relpath_str(fpath, project_root)
                existing = nodes.get(mod_name)
                if existing and existing.path != rel:
                    # Duplicate module name (shadow); keep first, but note we could override
                    # For simplicity, keep first encountered
                    pass
                else:
                    nodes[mod_name] = ModuleNode(name=mod_name, path=rel, is_package=is_pkg)
    return nodes


def resolve_relative_base(current_mod: str) -> List[str]:
    """
    Return the package parts for the current module's package.
    For module 'pkg.sub.mod' -> ['pkg', 'sub']; for 'pkg.sub' (package) -> ['pkg', 'sub'].
    """
    parts = current_mod.split(".")
    if len(parts) == 1:
        return []  # top-level module; no parent package
    return parts[:-1]


def resolve_from_target(current_mod: str, level: int, base: Optional[str]) -> Optional[str]:
    """
    Resolve the absolute module path for the 'from' base using current module and level.
    Returns an absolute module like 'pkg.sub' or None if cannot resolve (e.g., relative import from top-level).
    """
    pkg_parts = resolve_relative_base(current_mod)
    # For level=1, base = current package (no move up). For level=2, move up 1, etc.
    drop = max(0, level - 1)
    if drop > len(pkg_parts):
        return None
    base_parts = pkg_parts[: len(pkg_parts) - drop]
    if base:
        base_segs = base.split(".")
        # Ensure all base segments are identifiers; otherwise invalid
        if not all(is_valid_identifier_segment(s) for s in base_segs):
            return None
        base_parts = base_parts + base_segs
    if not base_parts:
        return None
    return ".".join(base_parts)


def analyze(project_root: Path, package_roots: List[Path], follow_symlinks: bool,
            include_type_edges: bool, include_dynamic_edges: bool) -> AnalysisResult:
    nodes = discover_modules(project_root, package_roots, follow_symlinks)
    node_names = set(nodes.keys())

    stdlib = StdlibDetector()

    edges_internal: Set[Edge] = set()
    externals: Dict[str, Set[str]] = defaultdict(set)
    external_occurrences: Counter = Counter()
    parse_errors: List[Tuple[str, str]] = []

    # Helper to ensure namespace package nodes when needed
    def ensure_namespace_node(pkg_name: str, importer_file_hint: Optional[Path] = None) -> None:
        if pkg_name in nodes:
            return
        # Only create if we actually have internal modules under this package
        has_descendant = any(m == pkg_name or m.startswith(pkg_name + ".") for m in node_names)
        if not has_descendant:
            return
        path_hint = "(namespace package)"
        if importer_file_hint:
            try:
                # Try to guess folder within project for label
                # e.g., /root/src/pkg/sub/file.py -> /root/src/pkg
                pp = importer_file_hint
                while pp != project_root and pp.name != pkg_name:
                    pp = pp.parent
                if pp.name == pkg_name:
                    path_hint = f"(namespace package at {relpath_str(pp, project_root)})"
            except Exception:
                pass
        nodes[pkg_name] = ModuleNode(name=pkg_name, path=path_hint, is_package=True)
        node_names.add(pkg_name)

    # For fast check: internal top-level names
    internal_top_levels = {n.split(".", 1)[0] for n in node_names}

    # Walk files and collect imports
    for mod_name, node in list(nodes.items()):
        fpath = project_root / node.path if node.path not in ("(namespace package)",) else None
        # Namespace package nodes do not have files to parse
        if fpath is None or not fpath.exists():
            continue

        try:
            source = fpath.read_text(encoding="utf-8")
        except Exception as e:
            parse_errors.append((node.path, f"IOError: {e}"))
            continue

        collector = ImportCollector()
        try:
            unresolved = collector.collect(source)
        except Exception as e:
            parse_errors.append((node.path, f"ParseError: {e}"))
            unresolved = []

        for imp in unresolved:
            kind = imp.kind
            if kind == "type" and not include_type_edges:
                # We'll still classify external deps but won't draw internal type edges
                pass

            def add_internal_edge(dst_mod: str) -> None:
                if kind == "type" and not include_type_edges:
                    return  # skip drawing type edges internally
                if kind == "dynamic" and not include_dynamic_edges:
                    return
                edges_internal.add(Edge(src=mod_name, dst=dst_mod, kind=kind))

            def add_external_dep(abs_mod: str) -> None:
                top = abs_mod.split(".", 1)[0]
                if top in internal_top_levels:
                    # Likely internal but unresolved to a file; if top is a namespace, register node
                    ensure_namespace_node(top, fpath)
                    add_internal_edge(top)
                    return
                if stdlib.is_stdlib(top):
                    # Exclude stdlib from external list
                    return
                externals[top].add(mod_name)
                external_occurrences[top] += 1

            if imp.import_type == "import":
                # import X (X can be 'a' or 'a.b')
                target = imp.module or ""
                candidates = [target]
                # Prefer exact match
                resolved = False
                for cand in candidates:
                    if cand in node_names:
                        add_internal_edge(cand)
                        resolved = True
                        break
                if not resolved:
                    # If importing top-level and it is a namespace package, synthesize
                    top = target.split(".", 1)[0] if target else ""
                    if top and (top in node_names or any(m.startswith(top + ".") for m in node_names)):
                        ensure_namespace_node(top, fpath)
                        if top in node_names:
                            add_internal_edge(top)
                            resolved = True
                if not resolved and target:
                    add_external_dep(target)

            elif imp.import_type == "from":
                # Resolve base
                abs_base = resolve_from_target(mod_name, imp.level, imp.module)
                if not abs_base:
                    # Unresolvable relative import from top-level or invalid segments; ignore safely
                    continue

                if imp.names == ["*"]:
                    # from X import *
                    if abs_base in node_names:
                        add_internal_edge(abs_base)
                    else:
                        # If base is a namespace package, synthesize
                        top = abs_base.split(".", 1)[0]
                        if top in internal_top_levels:
                            ensure_namespace_node(abs_base.split(".", 1)[0], fpath)
                            if abs_base in node_names:
                                add_internal_edge(abs_base)
                            else:
                                # try top-level package
                                ensure_namespace_node(top, fpath)
                                if top in node_names:
                                    add_internal_edge(top)
                        else:
                            add_external_dep(abs_base)
                    continue

                for nm in imp.names:
                    cand1 = f"{abs_base}.{nm}"      # prefer fully qualified submodule
                    cand2 = abs_base                # fallback to the base package/module

                    if cand1 in node_names:
                        add_internal_edge(cand1)
                    elif cand2 in node_names:
                        add_internal_edge(cand2)
                    else:
                        # Maybe namespace package
                        top = abs_base.split(".", 1)[0]
                        if top in internal_top_levels:
                            ensure_namespace_node(abs_base, fpath)
                            if abs_base in node_names:
                                add_internal_edge(abs_base)
                            else:
                                ensure_namespace_node(top, fpath)
                                if top in node_names:
                                    add_internal_edge(top)
                        else:
                            add_external_dep(cand1)

            elif imp.import_type == "dynamic":
                target = imp.module or ""
                # Only literal dynamic imports are here; try exact then external
                if target in node_names:
                    add_internal_edge(target)
                else:
                    # try top-level internal namespace
                    top = target.split(".", 1)[0] if target else ""
                    if top and (top in node_names or any(m.startswith(top + ".") for m in node_names)):
                        ensure_namespace_node(top, fpath)
                        if top in node_names:
                            add_internal_edge(top)
                    elif target:
                        add_external_dep(target)

    # Compute stats
    stats = {
        "num_modules": len(nodes),
        "num_internal_edges": len(edges_internal),
        "num_external_modules": len(externals),
        "num_parse_errors": len(parse_errors),
    }

    return AnalysisResult(
        nodes=nodes,
        edges_internal=edges_internal,
        externals=externals,
        external_occurrences=external_occurrences,
        parse_errors=parse_errors,
        stats=stats,
    )


# -----------------------------
# Graph analysis helpers
# -----------------------------

def build_adjacency(nodes: Dict[str, ModuleNode], edges: Iterable[Edge], include_kinds: Set[str]) -> Tuple[Dict[str, Set[str]], Dict[str, Set[str]]]:
    out_adj: Dict[str, Set[str]] = {n: set() for n in nodes.keys()}
    in_adj: Dict[str, Set[str]] = {n: set() for n in nodes.keys()}
    for e in edges:
        if e.kind not in include_kinds:
            continue
        if e.src in out_adj and e.dst in in_adj:
            out_adj[e.src].add(e.dst)
            in_adj[e.dst].add(e.src)
    return out_adj, in_adj


def tarjan_scc(nodes: List[str], out_adj: Dict[str, Set[str]]) -> List[List[str]]:
    """
    Tarjan's algorithm to find strongly connected components (cycles).
    Returns components; cycles are those with len > 1 or self-loop.
    """
    index = 0
    indices: Dict[str, int] = {}
    lowlink: Dict[str, int] = {}
    stack: List[str] = []
    on_stack: Set[str] = set()
    comps: List[List[str]] = []

    def strongconnect(v: str):
        nonlocal index
        indices[v] = index
        lowlink[v] = index
        index += 1
        stack.append(v)
        on_stack.add(v)

        for w in out_adj.get(v, []):
            if w not in indices:
                strongconnect(w)
                lowlink[v] = min(lowlink[v], lowlink[w])
            elif w in on_stack:
                lowlink[v] = min(lowlink[v], indices[w])

        # If v is a root node, pop the stack and generate an SCC
        if lowlink[v] == indices[v]:
            comp = []
            while True:
                w = stack.pop()
                on_stack.remove(w)
                comp.append(w)
                if w == v:
                    break
            comps.append(comp)

    for v in nodes:
        if v not in indices:
            strongconnect(v)
    return comps


def top_k(counter: Dict[str, int], k: int) -> List[Tuple[str, int]]:
    return sorted(counter.items(), key=lambda x: (-x[1], x[0]))[:k]


# -----------------------------
# Markdown report rendering
# -----------------------------

def render_markdown_report(
    project_root: Path,
    result: AnalysisResult,
    include_type_edges: bool,
    include_dynamic_edges: bool,
    max_mermaid_nodes: int,
) -> str:
    nodes = result.nodes
    edges = result.edges_internal

    # Build adjacency with selected kinds for graph and metrics
    include_kinds_for_graph: Set[str] = {"import"}
    if include_type_edges:
        include_kinds_for_graph.add("type")
    if include_dynamic_edges:
        include_kinds_for_graph.add("dynamic")

    out_adj, in_adj = build_adjacency(nodes, edges, include_kinds_for_graph)

    # Fan-in/out (using selected kinds)
    fan_in = {n: len(in_adj[n]) for n in nodes}
    fan_out = {n: len(out_adj[n]) for n in nodes}

    # Orphans (no incoming)
    orphans = sorted([n for n, deg in fan_in.items() if deg == 0])

    # Cycles (using normal+dynamic edges, not type-only by default)
    kinds_for_cycle = {"import", "dynamic"}
    out_adj_cycle, _ = build_adjacency(nodes, edges, kinds_for_cycle)
    comps = tarjan_scc(list(nodes.keys()), out_adj_cycle)
    cycles = [sorted(c) for c in comps if len(c) > 1 or (len(c) == 1 and list(out_adj_cycle.get(c[0], [])) == [c[0]])]

    # Stats summary
    num_modules = len(nodes)
    num_internal_edges = len([e for e in edges if e.kind in include_kinds_for_graph])
    num_external_modules = len(result.externals)
    num_cycles = len(cycles)

    # Group edges by package (top-level)
    def top_pkg(name: str) -> str:
        return name.split(".", 1)[0]

    # Mermaid graph builder
    def mermaid_graph_for_subset(sub_nodes: Set[str], sub_edges: Set[Edge]) -> str:
        lines = ["graph TD"]
        # Create readable node labels
        # We'll use IDs identical to module names; Mermaid generally tolerates dots.
        # Add edges
        for e in sorted(sub_edges, key=lambda x: (x.src, x.dst, x.kind)):
            if e.src not in sub_nodes or e.dst not in sub_nodes:
                continue
            if e.kind == "import":
                lines.append(f"  {e.src} --> {e.dst}")
            elif e.kind == "type":
                lines.append(f"  {e.src} -. type .-> {e.dst}")
            elif e.kind == "dynamic":
                lines.append(f"  {e.src} -. dynamic .-> {e.dst}")
        # Add a small legend
        lines.append("%% Legend: solid = import, dashed 'type' = type-only, dashed 'dynamic' = dynamic import")
        return "\n".join(lines)

    # Decide whether to render full graph or per-package
    selected_edges = {e for e in edges if e.kind in include_kinds_for_graph}
    mermaid_blocks: List[Tuple[str, str]] = []
    if num_modules <= max_mermaid_nodes:
        mermaid_blocks.append(("Overall dependency graph", mermaid_graph_for_subset(set(nodes.keys()), selected_edges)))
    else:
        # Per top-level package graphs
        packages: Dict[str, Set[str]] = defaultdict(set)
        for n in nodes:
            packages[top_pkg(n)].add(n)
        # For each package, include edges where both ends are in the package
        for pkg, pkg_nodes in sorted(packages.items()):
            sub_edges = {e for e in selected_edges if e.src in pkg_nodes and e.dst in pkg_nodes}
            # Skip empty graphs
            if not sub_edges:
                continue
            title = f"Package: {pkg}"
            mermaid_blocks.append((title, mermaid_graph_for_subset(pkg_nodes, sub_edges)))

    # Build tables
    top_fan_in = top_k(fan_in, 10)
    top_fan_out = top_k(fan_out, 10)

    # External deps table
    ext_rows = []
    for name in sorted(result.externals.keys()):
        used_by = sorted(result.externals[name])
        cnt = result.external_occurrences[name]
        sample = ", ".join(used_by[:5]) + (" ..." if len(used_by) > 5 else "")
        ext_rows.append((name, str(len(used_by)), str(cnt), sample))

    # Reverse dependencies for top fan-in modules
    rev_deps_sections: List[str] = []
    for mod, _deg in top_fan_in[:5]:
        deps = sorted(in_adj[mod])
        if not deps:
            continue
        rev_deps_sections.append(f"- {mod}\n  - used by: " + ", ".join(deps[:15]) + (" ..." if len(deps) > 15 else ""))

    # Internal dependencies by package (compact)
    pkg_sections: List[str] = []
    packages_list = defaultdict(list)
    for n in nodes:
        packages_list[top_pkg(n)].append(n)
    for pkg, mods in sorted(packages_list.items()):
        row_lines = []
        for m in sorted(mods):
            outs = sorted(out_adj[m])
            if outs:
                row_lines.append(f"  - {m} -> {', '.join(outs[:12])}{' ...' if len(outs) > 12 else ''}")
            else:
                row_lines.append(f"  - {m} -> (none)")
        pkg_section = f"### Package: {pkg}\n" + "\n".join(row_lines[:200])
        if len(row_lines) > 200:
            pkg_section += "\n  - ... (truncated)"
        pkg_sections.append(pkg_section)

    # Parse errors summary (if any)
    parse_err_section = ""
    if result.parse_errors:
        err_lines = []
        for path, err in result.parse_errors[:50]:
            err_lines.append(f"- {path}: {err}")
        parse_err_section = f"""
### Parse issues
The following files could not be parsed. The analysis continued, but imports in these files may be missing.

{chr(10).join(err_lines)}
"""
        if len(result.parse_errors) > 50:
            parse_err_section += "\n- ... (truncated)"

    # Compose markdown
    now = datetime.now().strftime("%Y-%m-%d %H:%M:%S")
    md: List[str] = []
    md.append(f"# Python Cross-File Dependency Report")
    md.append(f"- Project: `{project_root}`")
    md.append(f"- Generated: {now}")
    md.append(f"- Python: {sys.version.split()[0]}")
    md.append("")
    md.append("## Summary")
    md.append("")
    md.append("| Metric | Value |")
    md.append("|---|---:|")
    md.append(f"| Internal modules | {num_modules} |")
    md.append(f"| Internal edges | {num_internal_edges} |")
    md.append(f"| External third-party modules | {num_external_modules} |")
    md.append(f"| Cycles detected | {num_cycles} |")
    if result.stats.get("num_parse_errors", 0):
        md.append(f"| Files with parse issues | {result.stats['num_parse_errors']} |")
    md.append("")
    md.append("Note: Standard library imports are excluded. Directories with 'web' in their name are skipped. Stub files (.pyi) are not included.")

    md.append("\n## Hotspots")
    md.append("\nTop fan-in (most depended-on):")
    md.append("\n| Module | Fan-in |")
    md.append("|---|---:|")
    for name, cnt in top_fan_in:
        md.append(f"| {name} | {cnt} |")

    md.append("\nTop fan-out (most dependencies):")
    md.append("\n| Module | Fan-out |")
    md.append("|---|---:|")
    for name, cnt in top_fan_out:
        md.append(f"| {name} | {cnt} |")

    md.append("\n## Orphan modules")
    if orphans:
        md.append("\n" + ", ".join(orphans))
    else:
        md.append("\nNone")

    md.append("\n## Cycles")
    if cycles:
        for i, cyc in enumerate(sorted(cycles, key=lambda c: (len(c), c))):
            md.append(f"- Cycle {i+1} ({len(cyc)} modules): " + " -> ".join(cyc))
    else:
        md.append("\nNone")

    md.append("\n## External dependencies (third-party only)")
    if ext_rows:
        md.append("\n| Package | Used by (modules) | Import occurrences | Sample importers |")
        md.append("|---|---:|---:|---|")
        for row in ext_rows:
            md.append(f"| {row[0]} | {row[1]} | {row[2]} | {row[3]} |")
    else:
        md.append("\nNone")

    md.append("\n## Internal dependencies (by package)")
    md.append("\nThese lists show, for each module, which internal modules it imports.")
    md.append("\n" + "\n\n".join(pkg_sections))

    md.append("\n## Reverse dependencies (top modules)")
    if rev_deps_sections:
        md.append("\n" + "\n".join(rev_deps_sections))
    else:
        md.append("\nNone")

    md.append("\n## Dependency graph(s)")
    for title, graph in mermaid_blocks:
        md.append(f"\n### {title}\n")
        md.append("```mermaid")
        md.append(graph)
        md.append("```")

    if parse_err_section:
        md.append(parse_err_section)

    return "\n".join(md)


# -----------------------------
# CLI
# -----------------------------

def parse_args(argv: Optional[List[str]] = None) -> argparse.Namespace:
    p = argparse.ArgumentParser(
        description="Analyze cross-file dependencies in a Python project (excludes stdlib; skips 'web' dirs; no .pyi)."
    )
    p.add_argument("path", help="Path to the project root")
    p.add_argument("--out", default="dependency_report.md", help="Output Markdown file (default: dependency_report.md)")
    p.add_argument("--package-roots", nargs="*", default=None,
                   help="One or more subdirectories treated as import roots (e.g., src). Defaults to project root.")
    p.add_argument("--follow-symlinks", action="store_true", help="Follow symlinks during discovery")
    p.add_argument("--no-type-edges", action="store_true", help="Do not include type-only imports in graphs/edges")
    p.add_argument("--no-dynamic-edges", action="store_true", help="Do not include dynamic imports in graphs/edges")
    p.add_argument("--max-mermaid-nodes", type=int, default=80,
                   help="Max nodes for single overall graph; beyond that, render per-package graphs (default: 80)")
    return p.parse_args(argv)


def main(argv: Optional[List[str]] = None) -> int:
    args = parse_args(argv)
    project_root = Path(args.path).resolve()
    if not project_root.exists():
        print(f"Error: path does not exist: {project_root}", file=sys.stderr)
        return 2

    if args.package_roots:
        pkg_roots = [ (project_root / Path(r)).resolve() for r in args.package_roots ]
    else:
        pkg_roots = [project_root]

    include_type_edges = not args.no_type_edges
    include_dynamic_edges = not args.no_dynamic_edges

    result = analyze(
        project_root=project_root,
        package_roots=pkg_roots,
        follow_symlinks=args.follow_symlinks,
        include_type_edges=include_type_edges,
        include_dynamic_edges=include_dynamic_edges,
    )

    md = render_markdown_report(
        project_root=project_root,
        result=result,
        include_type_edges=include_type_edges,
        include_dynamic_edges=include_dynamic_edges,
        max_mermaid_nodes=args.max_mermaid_nodes,
    )

    out_path = Path(args.out)
    try:
        out_path.write_text(md, encoding="utf-8")
    except Exception as e:
        print(f"Error writing report: {e}", file=sys.stderr)
        return 3

    print(f"Wrote report: {out_path}")
    print(f"Modules: {result.stats['num_modules']}, "
          f"Internal edges: {result.stats['num_internal_edges']}, "
          f"3rd-party deps: {result.stats['num_external_modules']}, "
          f"Cycles: {len([1 for _ in md.splitlines() if _.startswith('- Cycle ')])}")
    return 0


if __name__ == "__main__":
    raise SystemExit(main())

```

Usage
- Basic:
  - python pyxref.py /path/to/project
  - Output: dependency_report.md in the current directory.

- With src/ layout:
  - python pyxref.py /path/to/project --package-roots src

- Options:
  - --out dependency_report.md: output file path
  - --follow-symlinks: follow symlinks during discovery
  - --no-type-edges: hide type-only edges in graphs
  - --no-dynamic-edges: hide dynamic edges in graphs
  - --max-mermaid-nodes 120: increase threshold before switching to per-package graphs

What’s included in the report
- Summary stats: modules scanned, internal edges, third-party dependencies, cycles, parse issues.
- Hotspots: top fan-in and fan-out modules.
- Orphans: internal modules with no incoming edges.
- Cycles: strongly connected components of the internal graph.
- External dependencies: third-party modules (stdlib excluded), with usage counts and sample importers.
- Internal dependencies by package: per-module lists of internal imports.
- Mermaid diagrams: overall or per-package visualizations (solid = normal imports, dashed edges labeled “type” or “dynamic”).

Notes and assumptions
- Excludes stdlib imports using Python’s stdlib detection (sys.stdlib_module_names when available, and origin path checks).
- Skips all directories whose name contains “web” (case-insensitive), anywhere in the path during traversal.
- Skips .pyi files entirely.
- Supports relative imports, type-only imports (under if TYPE_CHECKING), and simple dynamic imports with literal module strings.
- Namespace packages (PEP 420) are supported on demand: if code imports a top-level internal package without __init__.py, a synthetic package node is created to keep the dependency graph accurate.

If you want any tweaks (e.g., always grouping graphs by package, different thresholds, or adding a CSV/JSON export), I can adjust quickly.


## Kimi-K2
Design Proposal  
“Cross-File Dependency & Import Documenter” (CFDID)

1. Purpose  
Produce a single, human-readable report that lists, for every user-written Python module in a project, the other user-written modules it depends on (i.e. imports) and the modules that depend on it.  
Standard-library imports are ignored. Third-party packages are listed but clearly marked as external.

2. High-level Flow  

┌--------------┐     ┌----------------┐     ┌----------------┐     ┌-------------┐  
│ 1. Discover  │ --> │ 2. Parse AST   │ --> │ 3. Build Graph │ --> │ 4. Generate │  
│    *.py      │     │  (imports)     │     │   (deps only)  │     │   Report    │  
└--------------┘     └----------------┘     └----------------┘     └-------------┘

3. Detailed Steps  

3.1 Discover  
- Start at a configurable project root.  
- Recursively collect every *.py file.  
- Optional: respect .gitignore or an explicit ignore list.  

3.2 Parse AST  
- For each file:  
  – Read source once (encoding=utf-8, skip binary).  
  – Compile to AST.  
  – Walk top-level nodes:  
    * ast.Import → split dotted name, record top-level package.  
    * ast.ImportFrom → same, plus level (relative import).  
  – Resolve relative imports to absolute module name using the file’s package path.  
  – Tag each import as:  
    · internal (belongs to project)  
    · external (third-party)  
    · stdlib (discard)  

3.3 Build Graph  
- Nodes = project modules (relative file path “pkg/mod.py” or dotted name “pkg.mod”).  
- Edges = “A imports B”.  
- Store two maps:  
  – deps[A] = set([B, C …])   # what A needs  
  – rdeps[B] = set([A, D …])  # who needs B  

3.4 Generate Report  
- Output format: single self-contained HTML file (or Markdown if preferred).  
- Sections:  
  1. Index table: every module with quick counts (out-degree, in-degree).  
  2. Per-module detail block:  
     – File path  
     – Imports (grouped: internal, external)  
     – Imported-by (internal only)  
  3. Optional diagrams:  
     – SVG dependency graph (via graphviz dot if available, else skip).  
- Styling: light theme, monospace font, anchor links so any module can be reached with #pkg.mod.  
- Command-line options:  
  – --root PATH (default cwd)  
  – --out PATH (default deps.html)  
  – --format {html,md}  
  – --ignore-glob GLOB (repeatable)  

4. Data Structures (pseudo)  

ModuleID = str   # dotted name “pkg.sub.mod”  
ImportKind = Enum("internal", "external", "stdlib")  

class Import:  
    name: ModuleID  
    kind: ImportKind  
    alias: str | None  

class FileInfo:  
    file_path: Path  
    module_id: ModuleID  
    imports: list[Import]  

deps: dict[ModuleID, set[ModuleID]]   # internal only  
rdeps: dict[ModuleID, set[ModuleID]]  

5. Key Implementation Details  

- No dynamic imports: only static AST analysis.  
- Robust to syntax errors: log and skip bad files, continue.  
- Distinguish same-named local vs third-party:  
  – After name resolution, check if ModuleID maps to a discovered file; if yes → internal.  
- Caching: none (runtime <1 s for 500 files).  
- Testability: small functions (discover, parse, classify, build, render).  
- Packaging: single script cfdid.py, stdlib only, Python ≥3.8.

6. Deliverables  

1. cfdid.py – executable script.  
2. README – usage & examples.  
3. Example output (HTML fragment) for review.



```python
#!/usr/bin/env python3
"""
cfdid.py – Cross-File Dependency & Import Documenter
Usage:
    python cfdid.py [--root PATH] [--out PATH]
Produces a single Markdown report of internal cross-file imports.
Ignores:
  - standard-library modules
  - any directory whose name contains 'web' (case-insensitive)
  - stub files (*.pyi)
"""

from __future__ import annotations

import argparse
import ast
import os
import sys
from collections import defaultdict
from pathlib import Path
from typing import Dict, List, Set, Tuple

STD_LIB_MODULES = {
    # top-level names only – enough for quick filtering
    "builtins", "sys", "os", "re", "json", "math", "random", "datetime",
    "collections", "itertools", "functools", "operator", " pathlib",
    "typing", "abc", "argparse", "subprocess", "io", "gzip", "zipfile",
    "http", "urllib", "ftplib", "smtplib", "email", "csv", "sqlite3",
    "threading", "multiprocessing", "concurrent", "asyncio", "socket",
    "ssl", "hashlib", "hmac", "secrets", "uuid", "base64", "binascii",
    "enum", "inspect", "traceback", "logging", "time", "calendar",
    "locale", "gettext", "copy", "pickle", "shelve", "dbm", "xml",
    "html", "html.parser", "xmlrpc", "configparser", "fileinput",
    "linecache", "token", "keyword", "ast", "dis", "codeop", "code",
    "py_compile", "compileall", "importlib", "pkgutil", "modulefinder",
    "runpy", "importlib_metadata", "ensurepip", "venv", "zipapp",
    "distutils", "ensurepip", "lib2to3", "site", "stat", "shutil",
    "glob", "fnmatch", "filecmp", "tempfile", "tty", "pydoc",
    "doctest", "unittest", "test", "turtledemo", "idlelib", "tkinter",
    "turtle", "matplotlib", "pytest", "numpy", "pandas"
}


class ImportInfo:
    __slots__ = ("module", "alias", "kind")

    def __init__(self, module: str, alias: str | None, kind: str):
        self.module = module
        self.alias = alias
        self.kind = kind  # 'internal' | 'external' | 'stdlib'


def discover_python_files(root: Path) -> List[Path]:
    """Return list of *.py files, excluding:
        - directories with 'web' in name (any case)
        - stub files (*.pyi)
    """
    files: List[Path] = []
    for dirpath, dirnames, filenames in os.walk(root):
        # Filter directories in-place so os.walk skips them
        dirnames[:] = [
            d for d in dirnames
            if "web" not in d.lower()
        ]
        for fname in filenames:
            if fname.endswith(".py") and not fname.endswith(".pyi"):
                files.append(Path(dirpath) / fname)
    return files


def module_name_from_path(file_path: Path, project_root: Path) -> str:
    """Convert file path to dotted module name relative to project root."""
    try:
        relative = file_path.relative_to(project_root)
    except ValueError:
        relative = file_path  # outside root – fallback
    parts = list(relative.parts[:-1]) + [relative.stem]
    return ".".join(parts)


def resolve_relative_import(
    level: int, import_name: str | None, package_parts: List[str]
) -> str:
    """Turn 'from ..foo import bar' into absolute dotted module name."""
    if level == 0:
        base: List[str] = []
    else:
        base = package_parts[:-level]
    if import_name:
        base.append(import_name)
    return ".".join(base)


def classify_import(
    dotted_name: str, internal_modules: Set[str]
) -> str:
    top = dotted_name.split(".")[0]
    if top in STD_LIB_MODULES:
        return "stdlib"
    if dotted_name in internal_modules or top in internal_modules:
        return "internal"
    return "external"


def parse_imports(file_path: Path, project_root: Path) -> Tuple[str, List[ImportInfo]]:
    """Return (module_id, list[ImportInfo]) for a single file."""
    module_id = module_name_from_path(file_path, project_root)
    source = file_path.read_text(encoding="utf-8", errors="ignore")
    tree = ast.parse(source, filename=str(file_path))

    package_parts = module_id.split(".")[:-1]  # for relative import resolution
    imports: List[ImportInfo] = []

    for node in ast.walk(tree):
        if isinstance(node, ast.Import):
            for alias in node.names:
                mod = alias.name
                kind = classify_import(mod, internal_modules)
                imports.append(ImportInfo(mod, alias.asname, kind))

        elif isinstance(node, ast.ImportFrom):
            if node.module is None and node.level == 0:
                continue  # 'from . import' handled below
            level = node.level or 0
            mod = node.module or ""
            abs_mod = resolve_relative_import(level, mod, package_parts)
            kind = classify_import(abs_mod, internal_modules)
            imports.append(ImportInfo(abs_mod, None, kind))

    return module_id, imports


def build_dependency_maps(
    all_modules: Dict[str, List[ImportInfo]]
) -> Tuple[Dict[str, Set[str]], Dict[str, Set[str]]]:
    """Return (deps, rdeps) for internal modules only."""
    deps: Dict[str, Set[str]] = defaultdict(set)
    rdeps: Dict[str, Set[str]] = defaultdict(set)

    for mod, imports in all_modules.items():
        for imp in imports:
            if imp.kind == "internal" and imp.module != mod:
                deps[mod].add(imp.module)
                rdeps[imp.module].add(mod)

    return deps, rdeps


def render_markdown(
    all_modules: Dict[str, List[ImportInfo]],
    deps: Dict[str, Set[str]],
    rdeps: Dict[str, Set[str]],
    project_root: Path,
) -> str:
    lines: List[str] = []
    lines.append("# Cross-File Dependency Report\n")
    lines.append(f"Project root: `{project_root.resolve()}`  ")
    lines.append(f"Total modules: {len(all_modules)}\n")

    # Summary table
    lines.append("## Module Index\n")
    lines.append("| Module | Imports (internal) | Imported by |")
    lines.append("|--------|--------------------|-------------|")
    for mod in sorted(all_modules):
        ic = len(deps.get(mod, []))
        rc = len(rdeps.get(mod, []))
        lines.append(f"| `{mod}` | {ic} | {rc} |")
    lines.append("")

    # Per-module detail
    lines.append("## Per-Module Details\n")
    for mod in sorted(all_modules):
        lines.append(f"### `{mod}`")
        file_path = mod.replace(".", os.sep) + ".py"
        lines.append(f"- File: `{file_path}`")

        # Imports
        int_imp = [imp.module for imp in all_modules[mod] if imp.kind == "internal"]
        ext_imp = [imp.module for imp in all_modules[mod] if imp.kind == "external"]
        if int_imp:
            lines.append("- Imports (internal):")
            for m in sorted(set(int_imp)):
                lines.append(f"  - `{m}`")
        if ext_imp:
            lines.append("- Imports (external):")
            for m in sorted(set(ext_imp)):
                lines.append(f"  - `{m}`")

        # Imported by
        if mod in rdeps and rdeps[mod]:
            lines.append("- Imported by:")
            for m in sorted(rdeps[mod]):
                lines.append(f"  - `{m}`")
        lines.append("")

    return "\n".join(lines)


def main(argv: List[str] | None = None) -> None:
    parser = argparse.ArgumentParser(description="Document internal cross-file Python imports.")
    parser.add_argument("--root", type=Path, default=Path.cwd(), help="project root directory")
    parser.add_argument("--out", type=Path, default=Path("dependencies.md"), help="output Markdown file")
    args = parser.parse_args(argv)

    root: Path = args.root.resolve()
    if not root.is_dir():
        sys.exit(f"Root directory does not exist: {root}")

    py_files = discover_python_files(root)
    if not py_files:
        sys.exit("No Python files found (after exclusions).")

    # First pass: collect all internal module names
    internal_modules: Set[str] = set()
    for fp in py_files:
        internal_modules.add(module_name_from_path(fp, root))

    # Second pass: parse imports
    all_modules: Dict[str, List[ImportInfo]] = {}
    for fp in py_files:
        mod_id, imports = parse_imports(fp, root)
        all_modules[mod_id] = imports

    deps, rdeps = build_dependency_maps(all_modules)

    markdown = render_markdown(all_modules, deps, rdeps, root)
    args.out.write_text(markdown, encoding="utf-8")
    print(f"Report written to {args.out}")


if __name__ == "__main__":
    main()
```
