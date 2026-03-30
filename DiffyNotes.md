# TOC

[Grky](#introduction)  
[Q3.5](#python-difflib-masterclass)  

## Grky

**Mastering Python's `difflib` Library**  
*A Clear, Comprehensive Self-Learning Lesson*

### Introduction

The `difflib` module in Python's standard library is one of the most practical and underrated tools available. It excels at **comparing sequences** (usually lines of text) and producing human-readable differences, similarity ratios, and rich HTML reports.

**Primary real-world uses:**

- Generating diffs for code reviews or config changes
- Building "what changed" reports in deployment/backup tools
- Fuzzy string matching ("Did you mean...?")
- Data reconciliation and migration validation
- Change detection in web scraping or monitoring
- Creating beautiful HTML diff reports for non-technical stakeholders

---

### 1. Simple Diff Functions (Most Common Starting Point)

These are the functions you'll use most often.

```python
import difflib
from pprint import pprint

old = """apple
banana
cherry
date""".splitlines(keepends=True)

new = """apple
blueberry
cherry
date
elderberry""".splitlines(keepends=True)

# 1. ndiff - most readable for humans
print("=== ndiff ===")
for line in difflib.ndiff(old, new):
    print(line.rstrip())

# 2. unified_diff - standard patch format (used by git)
print("\n=== unified_diff ===")
diff = difflib.unified_diff(
    old, new,
    fromfile='old.txt',
    tofile='new.txt',
    lineterm=''
)
print('\n'.join(diff))

# 3. context_diff - another classic format
print("\n=== context_diff ===")
diff = difflib.context_diff(old, new, fromfile='old', tofile='new')
print('\n'.join(diff))
```

**Best practice**: Use `lineterm=''` with `unified_diff` and `context_diff` to avoid double newlines.

---

### 2. The `Differ` Class

When you need more control or want to compare sequences that aren't text, use `Differ`.

```python
differ = difflib.Differ()

# Works on any sequence of hashable items
result = list(differ.compare(old, new))

for line in result:
    print(line.rstrip())
```

**Real-world tip**: You can subclass `Differ` and override `add`, `remove`, `change` methods if you want custom output formatting.

---

### 3. `SequenceMatcher` — The Heart of difflib

This is the most powerful and important class in the module.

```python
import difflib

a = "The quick brown fox jumps over the lazy dog"
b = "The quick brown fox leaps over the idle dog"

matcher = difflib.SequenceMatcher(None, a, b)   # None = no isjunk function

print(f"Similarity ratio: {matcher.ratio():.3f}")
print(f"Quick ratio:      {matcher.quick_ratio():.3f}")

# Get the actual operations needed to transform a -> b
print("\nOpcodes:")
for tag, i1, i2, j1, j2 in matcher.get_opcodes():
    print(f"  {tag:7} a[{i1}:{i2}] -> b[{j1}:{j2}]")
    if tag != 'equal':
        print(f"    {a[i1:i2]!r} -> {b[j1:j2]!r}")
```

**Understanding Opcodes:**

- `'equal'` — identical sections
- `'insert'` — content only in `b`
- `'delete'` — content only in `a`
- `'replace'` — content changed

---

### 4. Advanced `SequenceMatcher` Features

#### 4.1 Junk Filter (`isjunk`)

Very useful for ignoring whitespace, common boilerplate, or XML tags.

```python
def is_junk(s: str) -> bool:
    return s.strip() in ('', ' ', '\t', '# TODO')

matcher = difflib.SequenceMatcher(is_junk, old_text, new_text)
```

#### 4.2 Finding Longest Matching Block

```python
match = matcher.find_longest_match(0, len(a), 0, len(b))
print(f"Longest match: {match}")  # (start_a, start_b, length)
```

#### 4.3 Grouped Opcodes (Better for Display)

```python
for group in matcher.get_grouped_opcodes(n=3):  # n = context lines
    for tag, i1, i2, j1, j2 in group:
        print(f"{tag}: {i1}-{i2} -> {j1}-{j2}")
```

---

### 5. HTML Diffs with `HtmlDiff`

This is where `difflib` becomes magical for stakeholders.

```python
html_diff = difflib.HtmlDiff(tabsize=4, wrapcolumn=None)

# Full standalone HTML document
html = html_diff.make_file(
    old, new,
    fromdesc="Version 1.2.3",
    todesc="Version 1.2.4",
    context=False,      # False = full diff, True = only changed parts + context
    numlines=5          # lines of context when context=True
)

with open("diff_report.html", "w", encoding="utf-8") as f:
    f.write(html)
```

**Pro tip**: Use `make_table()` instead of `make_file()` when building composite reports (covered in the capstone).

---

### 6. Similarity Matching — `get_close_matches`

Extremely useful for user experience.

```python
import difflib

valid_commands = [
    'deploy', 'rollback', 'status', 'logs', 'restart', 
    'scale', 'config', 'secrets'
]

user_input = "deplog"

matches = difflib.get_close_matches(
    user_input, 
    valid_commands, 
    n=3,           # number of suggestions
    cutoff=0.6     # similarity threshold (0.0-1.0)
)

print(f"Did you mean: {matches}")
```

**Real-world uses:**

- Command-line typo correction
- Product search suggestions
- Mapping legacy column names to new schema
- Finding similar filenames

---

### 7. Other Useful Functions

- `difflib.restore(diff, which)` — extracts one side of a diff
- `difflib.IS_LINE_JUNK` and `difflib.IS_CHARACTER_JUNK` — built-in junk filters

---

### 8. Capstone Project: Recursive Filesystem Diff Tool

Here's a **production-quality** example that recursively compares two directory trees and produces a single, navigable HTML report.

```python
import difflib
from pathlib import Path
from typing import Dict
import sys
from datetime import datetime

def get_all_files(root: Path) -> Dict[str, Path]:
    """Return dict of relative_path -> absolute_path for all files."""
    files = {}
    for path in root.rglob("*"):
        if path.is_file():
            rel = str(path.relative_to(root))
            files[rel] = path
    return files


def is_text_file(path: Path, blocksize=1024) -> bool:
    """Simple heuristic to detect text files."""
    try:
        with open(path, 'rb') as f:
            block = f.read(blocksize)
        if not block:
            return True
        return not bool(block.translate(None, b'\t\n\r\x0c\x0b\x20-\x7e'))
    except Exception:
        return False


def build_composite_html_diff(dir1: str, dir2: str, output_html: str = "filesystem_diff.html"):
    """
    Recursively compare two directories and create a beautiful composite HTML report.
    """
    root1 = Path(dir1)
    root2 = Path(dir2)
    
    if not root1.exists() or not root2.exists():
        raise FileNotFoundError("Both directories must exist.")

    files1 = get_all_files(root1)
    files2 = get_all_files(root2)
    all_paths = sorted(set(files1.keys()) | set(files2.keys()))

    html_diff = difflib.HtmlDiff(wrapcolumn=80)
    sections = []
    summary = {"added": 0, "deleted": 0, "modified": 0, "unchanged": 0}

    sections.append(f"""
    <html>
    <head>
        <meta charset="utf-8">
        <title>Filesystem Diff Report - {datetime.now():%Y-%m-%d %H:%M}</title>
        <style>
            body {{ font-family: system-ui, sans-serif; margin: 20px; }}
            h1, h2 {{ color: #333; }}
            .summary {{ background: #f0f0f0; padding: 15px; border-radius: 8px; }}
            .file-header {{ margin-top: 30px; padding: 10px; background: #f8f8f8; border-left: 5px solid #2196F3; }}
        </style>
    </head>
    <body>
        <h1>Filesystem Comparison</h1>
        <div class="summary">
            <b>Comparing:</b><br>
            Left: {root1} <br>
            Right: {root2}
        </div>
        <h2>Summary</h2>
        <ul>
    """)

    for rel_path in all_paths:
        path1 = files1.get(rel_path)
        path2 = files2.get(rel_path)

        header = f'<div class="file-header"><h3>{rel_path}</h3></div>'

        if not path1:
            summary["added"] += 1
            sections.append(f"{header}<p style='color:green'><b>ADDED in right tree</b></p>")
            continue
        if not path2:
            summary["deleted"] += 1
            sections.append(f"{header}<p style='color:red'><b>DELETED from right tree</b></p>")
            continue

        # Both exist
        if path1.stat().st_size == path2.stat().st_size and path1.read_bytes() == path2.read_bytes():
            summary["unchanged"] += 1
            continue  # skip unchanged files in report

        summary["modified"] += 1

        if not is_text_file(path1) or not is_text_file(path2):
            sections.append(f"{header}<p><b>BINARY files differ</b></p>")
            continue

        try:
            text1 = path1.read_text(encoding='utf-8').splitlines(keepends=True)
            text2 = path2.read_text(encoding='utf-8').splitlines(keepends=True)

            table = html_diff.make_table(
                text1, text2,
                fromdesc=f"LEFT: {rel_path}",
                todesc=f"RIGHT: {rel_path}",
                context=True,
                numlines=3
            )
            sections.append(f"{header}{table}")
        except Exception as e:
            sections.append(f"{header}<p>Error reading file: {e}</p>")

    # Add summary and close HTML
    sections[1] += f"""
        <li>Added: {summary['added']}</li>
        <li>Deleted: {summary['deleted']}</li>
        <li>Modified: {summary['modified']}</li>
        <li>Unchanged: {summary['unchanged']}</li>
        </ul>
    """

    sections.append("</body></html>")

    with open(output_html, "w", encoding="utf-8") as f:
        f.write('\n'.join(sections))

    print(f"Report written to {output_html}")
    print(f"Summary: {summary}")


# Usage
if __name__ == "__main__":
    if len(sys.argv) > 2:
        build_composite_html_diff(sys.argv[1], sys.argv[2])
    else:
        print("Usage: python diff_tool.py <directory1> <directory2>")
```

---

### Final Advice for Maximizing Value

1. **Default to `HtmlDiff.make_table()`** when building reports — it's much more flexible than `make_file()`.
2. **Master `SequenceMatcher.get_opcodes()`** — this is the most powerful primitive.
3. **Always consider `isjunk`** for real data (logs, configs, HTML).
4. Combine `difflib` with `pathlib`, `filecmp`, and `dataclasses` for serious tooling.

You now have a complete mental model of the `difflib` library and can use it effectively in production systems.

Happy diffing!

## Q3.5

## Python difflib Masterclass  

**A Self-Learning Lesson for Experienced Programmers**

## 🎯 Lesson Objectives
By the end of this lesson, you will:
1. Understand the core algorithms and classes in `difflib`.
2. Know when to use each tool for real-world problems.
3. Master performance considerations and common pitfalls.
4. Build a production-grade recursive file system comparator with HTML reporting.

---

## 📚 1. Library Overview

**`difflib`** is a Python standard library module for comparing sequences (strings, lists, etc.). It implements the **Gestalt Pattern Matching** algorithm and provides utilities for generating human-readable deltas.

**Key Characteristics:**
- ✅ Pure Python, no dependencies
- ✅ Works on any hashable sequence
- ✅ Provides multiple output formats (unified, context, HTML, opcodes)
- ⚠️ **Performance Warning:** O(N*M) complexity in worst case. Not suitable for massive datasets without filtering.

---

## 🔧 2. SequenceMatcher: The Engine

`SequenceMatcher` is the core class that computes differences between two sequences.

```python
import difflib

# Compare two strings
s1 = "The quick brown fox jumps over the lazy dog"
s2 = "The quick brown cat leaps over the lazy dog"

matcher = difflib.SequenceMatcher(None, s1, s2)

# 1. Similarity Ratio (0.0 to 1.0)
#    Expensive operation; computes full match analysis
ratio = matcher.ratio()
print(f"Similarity: {ratio:.2%}")  # Output: ~89%

# 2. Quick Ratio (Upper bound estimate)
#    Much faster; useful for pre-filtering large datasets
quick = matcher.quick_ratio()
print(f"Quick Ratio: {quick:.2%}")

# 3. Opcodes: Machine-readable diff instructions
#    Returns list of tuples: (tag, i1, i2, j1, j2)
#    tag: 'replace', 'delete', 'insert', 'equal'
print("\nOpcodes:")
for tag, i1, i2, j1, j2 in matcher.get_opcodes():
    print(f"{tag:7} s1[{i1}:{i2}] -> s2[{j1}:{j2}]")
    if tag != 'equal':
        print(f"        '{s1[i1:i2]}' -> '{s2[j1:j2]}'")

# 4. Matching Blocks: List of longest matching subsequences
#    Useful for finding common substrings
print("\nMatching Blocks:")
for block in matcher.get_matching_blocks():
    if block.size > 0:
        print(f"Match at s1[{block.a}], s2[{block.b}], size={block.size}")
```

### 💡 Pro Tips for SequenceMatcher
- **`autojunk` Heuristic:** By default, `SequenceMatcher` treats frequent elements as "junk" to speed up comparison. This can cause **false negatives** in repetitive data. Disable with `SequenceMatcher(autojunk=False)`.
- **Junk Function:** Pass a function as first argument to ignore certain elements (e.g., whitespace):
  ```python
  matcher = difflib.SequenceMatcher(lambda x: x in " \t", s1, s2)
  ```

---

## 👁️ 3. Differ and ndiff: Human-Readable Diffs

For line-by-line comparison with visual indicators.

```python
from difflib import Differ, ndiff

text1 = "apple\nbanana\ncherry\n".splitlines(keepends=True)
text2 = "apple\nblueberry\ncherry\ndate\n".splitlines(keepends=True)

# Method 1: Using Differ class
differ = Differ()
diff = list(differ.compare(text1, text2))
print("Differ Output:")
print("".join(diff))

# Method 2: Using ndiff (convenience function)
# Adds '?' lines showing character-level differences
print("\nndiff Output:")
print("".join(ndiff(text1, text2)))
```

**Output Legend:**
- `- ` Line only in first sequence
- `+ ` Line only in second sequence
- `  ` Common line
- `? ` Character-level difference hint (only in ndiff)

---

## 📄 4. Unified and Context Diffs

Standard formats used in version control and patch tools.

```python
from difflib import unified_diff, context_diff

old_lines = ["line1\n", "line2\n", "line3\n"]
new_lines = ["line1\n", "line2 modified\n", "line3\n", "line4\n"]

# Unified Diff (git-style)
print("Unified Diff:")
print("".join(unified_diff(
    old_lines, 
    new_lines, 
    fromfile='old.txt', 
    tofile='new.txt',
    lineterm=''  # Prevent double newlines
)))

# Context Diff (older format, shows context around changes)
print("\nContext Diff:")
print("".join(context_diff(
    old_lines, 
    new_lines, 
    fromfile='old.txt', 
    tofile='new.txt'
)))
```

### 🌍 Real-World Use Cases
- **Patch Generation:** Create `.patch` files for distribution
- **Code Review Tools:** Display changes in web interfaces
- **Configuration Drift Detection:** Compare server configs over time
- **Audit Trails:** Log what changed in data records

---

## 🔍 5. Fuzzy Matching with `get_close_matches`

Find similar strings from a list of possibilities.

```python
from difflib import get_close_matches

options = ["config.json", "settings.yaml", "database.ini", "README.md"]
user_input = "config.jsn"  # Typo

# Find closest matches
matches = get_close_matches(
    user_input, 
    options, 
    n=3,           # Max number of matches to return
    cutoff=0.6     # Minimum similarity threshold (0.0 to 1.0)
)

print(f"Did you mean: {matches}")  # ['config.json']

# Common pattern: CLI "Did you mean?" feature
if matches:
    print(f"Error: '{user_input}' not found. Did you mean '{matches[0]}'?")
```

### 🎯 Use Cases
- **Spell Checkers:** Suggest corrections
- **CLI Tools:** Handle typos in commands/filenames
- **Data Cleaning:** Deduplicate similar entries
- **Search Fallback:** Find closest match when exact fails

---

## 🌐 6. HtmlDiff: Side-by-Side HTML Reports

Generate browser-viewable diffs.

```python
from difflib import HtmlDiff

html_diff = HtmlDiff()

old_text = "The quick brown fox\njumps over the lazy dog".splitlines()
new_text = "The quick brown cat\nleaps over the lazy dog\nand runs away".splitlines()

# Generate complete HTML file
html_report = html_diff.make_file(
    old_text, 
    new_text, 
    fromdesc='Original', 
    todesc='Modified',
    context=True,      # Show only changed lines with context
    numlines=3         # Context lines around changes
)

# Save to file
with open('diff_report.html', 'w') as f:
    f.write(html_report)

print("HTML report saved to diff_report.html")
```

### ⚙️ HtmlDiff Customization
- **`make_table()`**: Returns just the `<table>` element for embedding
- **`wrapcolumn`**: Wrap long lines at specified column
- **Custom CSS**: Override `_styles` attribute for branding

---

## ⚡ 7. Performance and Best Practices

### 🚨 Critical Performance Notes

```python
# BAD: Computing ratio for every pair in large dataset
# O(N² * M) complexity
for item1 in large_list1:
    for item2 in large_list2:
        if difflib.SequenceMatcher(None, item1, item2).ratio() > 0.8:
            # Match found
            pass

# GOOD: Pre-filter with quick_ratio or length check
for item1 in large_list1:
    for item2 in large_list2:
        # Fast rejection
        if abs(len(item1) - len(item2)) > 10:
            continue
        matcher = difflib.SequenceMatcher(None, item1, item2)
        if matcher.quick_ratio() < 0.8:
            continue
        if matcher.ratio() > 0.8:
            # Match found
            pass
```

### 📋 Best Practices Checklist
- [ ] Use `quick_ratio()` for pre-filtering before `ratio()`
- [ ] Disable `autojunk=False` for repetitive data
- [ ] Normalize inputs (lowercase, strip whitespace) before comparing
- [ ] For large files, compare line-by-line, not character-by-character
- [ ] Consider `difflib` alternatives (e.g., `rapidfuzz`) for performance-critical apps
- [ ] Handle binary files separately; `difflib` is text-oriented

---

## 🏆 8. Capstone Project: Recursive File Tree HTML Diff

This comprehensive example demonstrates:
- Recursive directory traversal
- Binary file detection
- Composite HTML report generation
- Summary statistics
- Individual file diffs with navigation

```python
#!/usr/bin/env python3
"""
Recursive File System Tree Comparator with HTML Report

This tool compares two directory trees and generates a comprehensive
HTML report showing:
- Files only in tree A or B
- Modified files with side-by-side diffs
- Summary statistics
- Navigation index

Usage:
    python tree_diff.py /path/to/tree1 /path/to/tree2 output_report.html
"""

import difflib
import os
import sys
from pathlib import Path
from datetime import datetime
from typing import Dict, List, Tuple, Optional
import html


class FileSystemDiffTool:
    """
    Compares two directory trees and generates HTML diff reports.
    """
    
    def __init__(self, tree1: Path, tree2: Path, output_dir: Path):
        """
        Initialize the diff tool.
        
        Args:
            tree1: Path to first directory tree
            tree2: Path to second directory tree
            output_dir: Directory where HTML reports will be saved
        """
        self.tree1 = tree1.resolve()
        self.tree2 = tree2.resolve()
        self.output_dir = output_dir.resolve()
        self.output_dir.mkdir(parents=True, exist_ok=True)
        
        # Results storage
        self.only_in_tree1: List[str] = []
        self.only_in_tree2: List[str] = []
        self.modified_files: Dict[str, Dict] = {}
        self.identical_files: List[str] = []
        
        # Configuration
        self.max_file_size = 10 * 1024 * 1024  # 10MB limit
        self.binary_extensions = {'.png', '.jpg', '.gif', '.pdf', '.zip', '.exe', '.bin'}
    
    def is_binary_file(self, filepath: Path) -> bool:
        """
        Detect if a file is binary by extension or content check.
        
        Returns True if file should be treated as binary.
        """
        # Check extension first (fast path)
        if filepath.suffix.lower() in self.binary_extensions:
            return True
        
        # Check for null bytes in first chunk
        try:
            with open(filepath, 'rb') as f:
                chunk = f.read(8192)
                return b'\x00' in chunk
        except (IOError, OSError):
            return True  # Treat unreadable as binary
    
    def scan_tree(self, root: Path) -> set:
        """
        Recursively scan directory tree and return set of relative paths.
        
        Returns:
            Set of relative file paths as strings
        """
        files = set()
        
        if not root.exists():
            return files
        
        for path in root.rglob('*'):
            if path.is_file():
                rel_path = path.relative_to(root)
                files.add(str(rel_path))
        
        return files
    
    def read_file_lines(self, filepath: Path) -> Optional[List[str]]:
        """
        Read file and return lines, handling encoding issues.
        
        Returns None if file cannot be read as text.
        """
        try:
            # Try UTF-8 first, fallback to latin-1
            try:
                with open(filepath, 'r', encoding='utf-8') as f:
                    return f.readlines()
            except UnicodeDecodeError:
                with open(filepath, 'r', encoding='latin-1') as f:
                    return f.readlines()
        except (IOError, OSError) as e:
            print(f"Warning: Cannot read {filepath}: {e}")
            return None
    
    def compare_files(self, rel_path: str) -> Dict:
        """
        Compare a single file between the two trees.
        
        Returns dictionary with comparison results.
        """
        path1 = self.tree1 / rel_path
        path2 = self.tree2 / rel_path
        
        result = {
            'path': rel_path,
            'status': 'unknown',
            'size1': path1.stat().st_size if path1.exists() else 0,
            'size2': path2.stat().st_size if path2.exists() else 0,
            'html_diff': None,
            'ratio': 0.0
        }
        
        # Check for binary files
        if self.is_binary_file(path1) or self.is_binary_file(path2):
            result['status'] = 'binary'
            if result['size1'] == result['size2']:
                # Quick byte comparison for same-size binaries
                try:
                    with open(path1, 'rb') as f1, open(path2, 'rb') as f2:
                        if f1.read() == f2.read():
                            result['status'] = 'identical'
                        else:
                            result['status'] = 'modified_binary'
                except:
                    result['status'] = 'modified_binary'
            else:
                result['status'] = 'modified_binary'
            return result
        
        # Read text files
        lines1 = self.read_file_lines(path1)
        lines2 = self.read_file_lines(path2)
        
        if lines1 is None or lines2 is None:
            result['status'] = 'read_error'
            return result
        
        # Check file size limit
        if result['size1'] > self.max_file_size or result['size2'] > self.max_file_size:
            result['status'] = 'too_large'
            return result
        
        # Quick identity check
        if lines1 == lines2:
            result['status'] = 'identical'
            result['ratio'] = 1.0
            return result
        
        # Compute diff
        matcher = difflib.SequenceMatcher(None, lines1, lines2)
        result['ratio'] = matcher.ratio()
        
        # Generate HTML diff
        html_diff = difflib.HtmlDiff(tabsize=4, wrapcolumn=80)
        result['html_diff'] = html_diff.make_file(
            lines1,
            lines2,
            fromdesc=f"{self.tree1.name}/{rel_path}",
            todesc=f"{self.tree2.name}/{rel_path}",
            context=True,
            numlines=3
        )
        
        result['status'] = 'modified'
        return result
    
    def compare_trees(self) -> None:
        """
        Main comparison logic: scan both trees and compare all files.
        """
        print(f"Scanning {self.tree1}...")
        files1 = self.scan_tree(self.tree1)
        
        print(f"Scanning {self.tree2}...")
        files2 = self.scan_tree(self.tree2)
        
        # Categorize files
        self.only_in_tree1 = sorted(files1 - files2)
        self.only_in_tree2 = sorted(files2 - files1)
        common_files = files1 & files2
        
        print(f"Comparing {len(common_files)} common files...")
        
        for rel_path in sorted(common_files):
            result = self.compare_files(rel_path)
            
            if result['status'] == 'identical':
                self.identical_files.append(rel_path)
            else:
                self.modified_files[rel_path] = result
            
            # Progress indicator
            if len(self.modified_files) % 10 == 0:
                print(f"  Processed {len(self.modified_files)} modified files...")
    
    def generate_index_html(self) -> str:
        """
        Generate the main index HTML with summary and navigation.
        """
        total_files = (len(self.only_in_tree1) + len(self.only_in_tree2) + 
                      len(self.modified_files) + len(self.identical_files))
        
        html_content = f"""<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <title>File Tree Diff Report</title>
    <style>
        body {{
            font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
            margin: 0;
            padding: 20px;
            background: #f5f5f5;
        }}
        .container {{
            max-width: 1200px;
            margin: 0 auto;
            background: white;
            padding: 30px;
            border-radius: 8px;
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
        }}
        h1 {{
            color: #333;
            border-bottom: 2px solid #007bff;
            padding-bottom: 10px;
        }}
        .summary {{
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 15px;
            margin: 20px 0;
        }}
        .stat-card {{
            background: #f8f9fa;
            padding: 15px;
            border-radius: 6px;
            border-left: 4px solid #007bff;
        }}
        .stat-card.modified {{ border-left-color: #ffc107; }}
        .stat-card.added {{ border-left-color: #28a745; }}
        .stat-card.removed {{ border-left-color: #dc3545; }}
        .stat-card.identical {{ border-left-color: #6c757d; }}
        .stat-value {{
            font-size: 24px;
            font-weight: bold;
            color: #333;
        }}
        .stat-label {{
            font-size: 14px;
            color: #666;
        }}
        .file-list {{
            margin: 20px 0;
        }}
        .file-list h3 {{
            background: #e9ecef;
            padding: 10px;
            margin: 0;
            border-radius: 4px;
        }}
        .file-list ul {{
            list-style: none;
            padding: 0;
            margin: 0;
        }}
        .file-list li {{
            padding: 8px 10px;
            border-bottom: 1px solid #eee;
        }}
        .file-list li:hover {{
            background: #f8f9fa;
        }}
        .file-link {{
            text-decoration: none;
            color: #007bff;
        }}
        .file-link:hover {{
            text-decoration: underline;
        }}
        .ratio {{
            float: right;
            color: #666;
            font-size: 14px;
        }}
        .binary {{
            color: #999;
            font-style: italic;
        }}
        .timestamp {{
            color: #999;
            font-size: 12px;
            margin-top: 20px;
        }}
    </style>
</head>
<body>
    <div class="container">
        <h1>📁 File Tree Diff Report</h1>
        
        <div class="summary">
            <div class="stat-card">
                <div class="stat-value">{total_files}</div>
                <div class="stat-label">Total Files</div>
            </div>
            <div class="stat-card modified">
                <div class="stat-value">{len(self.modified_files)}</div>
                <div class="stat-label">Modified</div>
            </div>
            <div class="stat-card added">
                <div class="stat-value">{len(self.only_in_tree2)}</div>
                <div class="stat-label">Only in {self.tree2.name}</div>
            </div>
            <div class="stat-card removed">
                <div class="stat-value">{len(self.only_in_tree1)}</div>
                <div class="stat-label">Only in {self.tree1.name}</div>
            </div>
            <div class="stat-card identical">
                <div class="stat-value">{len(self.identical_files)}</div>
                <div class="stat-label">Identical</div>
            </div>
        </div>
        
        <div class="file-list">
            <h3>📝 Modified Files ({len(self.modified_files)})</h3>
            <ul>
"""
        
        for path, result in self.modified_files.items():
            safe_path = self._sanitize_filename(path)
            if result['status'] == 'modified':
                ratio_pct = result['ratio'] * 100
                html_content += f'''
                <li>
                    <a href="diffs/{safe_path}.html" class="file-link">{html.escape(path)}</a>
                    <span class="ratio">Similarity: {ratio_pct:.1f}%</span>
                </li>'''
            elif result['status'] == 'modified_binary':
                html_content += f'''
                <li>
                    <span class="binary">{html.escape(path)} (Binary files differ)</span>
                    <span class="ratio">Size: {result['size1']} → {result['size2']} bytes</span>
                </li>'''
            else:
                html_content += f'''
                <li>
                    <span class="binary">{html.escape(path)} ({result['status']})</span>
                </li>'''
        
        html_content += """
            </ul>
        </div>
"""
        
        if self.only_in_tree2:
            html_content += f"""
        <div class="file-list">
            <h3>➕ Files Only in {self.tree2.name} ({len(self.only_in_tree2)})</h3>
            <ul>
"""
            for path in self.only_in_tree2:
                html_content += f'<li>{html.escape(path)}</li>\n'
            html_content += "    </ul>\n</div>\n"
        
        if self.only_in_tree1:
            html_content += f"""
        <div class="file-list">
            <h3>➖ Files Only in {self.tree1.name} ({len(self.only_in_tree1)})</h3>
            <ul>
"""
            for path in self.only_in_tree1:
                html_content += f'<li>{html.escape(path)}</li>\n'
            html_content += "    </ul>\n</div>\n"
        
        timestamp = datetime.now().strftime("%Y-%m-%d %H:%M:%S")
        html_content += f"""
        <div class="timestamp">
            Report generated: {timestamp}<br>
            Tree 1: {html.escape(str(self.tree1))}<br>
            Tree 2: {html.escape(str(self.tree2))}
        </div>
    </div>
</body>
</html>
"""
        return html_content
    
    def _sanitize_filename(self, path: str) -> str:
        """
        Convert file path to safe filename for HTML output.
        Replace path separators and special characters.
        """
        safe = path.replace('/', '_').replace('\\', '_')
        safe = safe.replace(' ', '_')
        return safe
    
    def save_reports(self) -> None:
        """
        Save all HTML reports to output directory.
        """
        # Create diffs subdirectory
        diffs_dir = self.output_dir / 'diffs'
        diffs_dir.mkdir(exist_ok=True)
        
        # Save individual diff files
        print("Saving individual diff files...")
        for path, result in self.modified_files.items():
            if result['html_diff']:
                safe_name = self._sanitize_filename(path)
                diff_file = diffs_dir / f"{safe_name}.html"
                
                # Ensure subdirectories exist
                diff_file.parent.mkdir(parents=True, exist_ok=True)
                
                with open(diff_file, 'w', encoding='utf-8') as f:
                    f.write(result['html_diff'])
        
        # Save index
        print("Saving index.html...")
        index_html = self.generate_index_html()
        index_file = self.output_dir / 'index.html'
        with open(index_file, 'w', encoding='utf-8') as f:
            f.write(index_html)
        
        print(f"\n✅ Report complete! Open: {index_file}")
    
    def run(self) -> None:
        """
        Execute the full comparison and report generation.
        """
        self.compare_trees()
        self.save_reports()


def create_sample_trees():
    """
    Helper function to create sample directory trees for testing.
    Run this to generate test data before running the diff tool.
    """
    import shutil
    
    # Clean up existing sample trees
    for d in ['sample_tree1', 'sample_tree2']:
        if Path(d).exists():
            shutil.rmtree(d)
    
    # Create tree1
    tree1 = Path('sample_tree1')
    tree1.mkdir()
    (tree1 / 'subdir').mkdir()
    
    (tree1 / 'file1.txt').write_text('Hello World\nThis is a test file.\nLine 3\n')
    (tree1 / 'file2.txt').write_text('Common content\nSame in both trees\n')
    (tree1 / 'subdir' / 'nested.txt').write_text('Nested file content\n')
    (tree1 / 'only_in_tree1.txt').write_text('This file only exists in tree1\n')
    
    # Create tree2 with modifications
    tree2 = Path('sample_tree2')
    tree2.mkdir()
    (tree2 / 'subdir').mkdir()
    
    (tree2 / 'file1.txt').write_text('Hello Universe\nThis is a modified test file.\nLine 3\nNew line added\n')
    (tree2 / 'file2.txt').write_text('Common content\nSame in both trees\n')
    (tree2 / 'subdir' / 'nested.txt').write_text('Nested file content\nModified line\n')
    (tree2 / 'only_in_tree2.txt').write_text('This file only exists in tree2\n')
    
    print("✅ Sample trees created: sample_tree1/ and sample_tree2/")
    print("Run: python tree_diff.py sample_tree1 sample_tree2 report_output")


def main():
    """
    Main entry point with argument parsing.
    """
    if len(sys.argv) == 2 and sys.argv[1] == '--create-samples':
        create_sample_trees()
        return
    
    if len(sys.argv) != 4:
        print("Usage:")
        print("  python tree_diff.py <tree1_path> <tree2_path> <output_dir>")
        print("  python tree_diff.py --create-samples")
        print("\nExample:")
        print("  python tree_diff.py --create-samples")
        print("  python tree_diff.py sample_tree1 sample_tree2 report_output")
        sys.exit(1)
    
    tree1 = Path(sys.argv[1])
    tree2 = Path(sys.argv[2])
    output_dir = Path(sys.argv[3])
    
    if not tree1.exists():
        print(f"Error: {tree1} does not exist")
        sys.exit(1)
    
    if not tree2.exists():
        print(f"Error: {tree2} does not exist")
        sys.exit(1)
    
    tool = FileSystemDiffTool(tree1, tree2, output_dir)
    tool.run()


if __name__ == '__main__':
    main()
```

### 🚀 Running the Capstone

```bash
# 1. Create sample directory trees for testing
python tree_diff.py --create-samples

# 2. Run the comparison
python tree_diff.py sample_tree1 sample_tree2 report_output

# 3. Open the report
open report_output/index.html  # macOS
# or
xdg-open report_output/index.html  # Linux
# or just open in browser
```

### 📊 Report Features
- **Summary Dashboard**: Statistics cards showing modified, added, removed, and identical files
- **Navigation Index**: Clickable links to individual file diffs
- **Similarity Scores**: Percentage similarity for each modified file
- **Side-by-Side Diffs**: Color-coded HTML diffs with context
- **Binary Detection**: Handles binary files gracefully
- **Responsive Design**: Works on desktop and mobile

---

## ✅ 9. Summary Checklist

After completing this lesson, you should be able to:

- [ ] Use `SequenceMatcher` for custom comparison logic
- [ ] Generate unified/context diffs for patch files
- [ ] Implement fuzzy matching with `get_close_matches`
- [ ] Create HTML diff reports with `HtmlDiff`
- [ ] Optimize performance with `quick_ratio()` and `autojunk`
- [ ] Handle edge cases (binary files, encoding, large files)
- [ ] Build production-grade diff tools like the capstone project

---

## 📖 Further Exploration

- **Alternative Libraries**: For performance-critical applications, explore:
  - `rapidfuzz`: Faster fuzzy matching (C++ backend)
  - `python-Levenshtein`: Optimized edit distance
  - `diff-match-patch`: Google's library with patch apply support

- **Advanced Patterns**:
  - Implement three-way merge using diff algorithms
  - Build incremental diff caches for large datasets
  - Create streaming diffs for very large files

---

**🎉 Congratulations!** You now have comprehensive knowledge of Python's `difflib` library and can apply it to real-world problems effectively. The capstone project provides a solid foundation for building your own diff tools and reports.

