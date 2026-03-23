
## IdeaVIM stuff

### Bookmarks

```vim
" ============================
" Bookmark Management (IdeaVim)
" ============================

" Toggle simple bookmark on this line (no mnemonic)
nnoremap mm :action ToggleBookmark<CR>

" Toggle bookmark WITH mnemonic prompt (so you can set A–Z)
nnoremap mM :action ToggleBookmarkWithMnemonic<CR>

" Navigate bookmarks
nnoremap ]m :action GotoNextBookmark<CR>
nnoremap [m :action GotoPreviousBookmark<CR>

" List all bookmarks
nnoremap <leader>bl :action ShowBookmarks<CR>

" Clear all bookmarks
nnoremap <leader>bc :action DeleteAllBookmarks<CR>

" ============================
" Uppercase 'A = IDE bookmark A
" Lowercase 'a = Vim mark 'a
" ============================

nnoremap 'A :action GotoBookmarkA<CR>
nnoremap 'B :action GotoBookmarkB<CR>
nnoremap 'C :action GotoBookmarkC<CR>
nnoremap 'D :action GotoBookmarkD<CR>
nnoremap 'E :action GotoBookmarkE<CR>
nnoremap 'F :action GotoBookmarkF<CR>
nnoremap 'G :action GotoBookmarkG<CR>
nnoremap 'H :action GotoBookmarkH<CR>
nnoremap 'I :action GotoBookmarkI<CR>
nnoremap 'J :action GotoBookmarkJ<CR>
nnoremap 'K :action GotoBookmarkK<CR>
nnoremap 'L :action GotoBookmarkL<CR>
nnoremap 'M :action GotoBookmarkM<CR>
nnoremap 'N :action GotoBookmarkN<CR>
nnoremap 'O :action GotoBookmarkO<CR>
nnoremap 'P :action GotoBookmarkP<CR>
nnoremap 'Q :action GotoBookmarkQ<CR>
nnoremap 'R :action GotoBookmarkR<CR>
nnoremap 'S :action GotoBookmarkS<CR>
nnoremap 'T :action GotoBookmarkT<CR>
nnoremap 'U :action GotoBookmarkU<CR>
nnoremap 'V :action GotoBookmarkV<CR>
nnoremap 'W :action GotoBookmarkW<CR>
nnoremap 'X :action GotoBookmarkX<CR>
nnoremap 'Y :action GotoBookmarkY<CR>
nnoremap 'Z :action GotoBookmarkZ<CR>

```

## Dedupe PATH

```bash 
# Clean up empty entries in PATH (double colons, leading/trailing colons)
PATH=$(echo "$PATH" | sed -e 's/^:*//' -e 's/:*$//' -e 's/::\+/:/g')
```

```bash
# Optionally remove duplicates:
dedup_path() {
    old_IFS="$IFS"
    IFS=:
    set -- $PATH
    IFS="$old_IFS"
    seen=""
    newpath=""
    for dir; do
        case ":$seen:" in
            *:"$dir":*) ;; # already in path, skip
            *) seen="$seen:$dir"; [ -z "$newpath" ] && newpath="$dir" || newpath="$newpath:$dir" ;;
        esac
    done
    PATH="$newpath"
}
dedup_path

export PATH
```

## Simple Generate Table Example

```python
def dict_to_html_table(title, data):
    html = '<table style="background-color: #e0e0e0; border-collapse: collapse; width: 100%;">\n'

    # Add title row
    html += '  <tr>\n'
    html += f'    <th colspan="2" style="padding: 10px; text-align: left; border: 1px solid #999; font-weight: bold;">{title}</th>\n'
    html += '  </tr>\n'

    # Add data rows
    for key, value in data.items():
        # Determine color for value based on content
        if 'success' in str(value).lower():
            value_color = 'green'
        elif 'failed' in str(value).lower():
            value_color = 'red'
        else:
            value_color = 'black'

        html += '  <tr>\n'
        html += f'    <td style="padding: 10px; border: 1px solid #999; color: black; font-weight: bold;">{key}</td>\n'
        html += f'    <td style="padding: 10px; border: 1px solid #999; color: {value_color};">{value}</td>\n'
        html += '  </tr>\n'

    html += '</table>'

    return html
```


## Log file permission fallback

                ┌───────────────────────┐
                │  Attempt primary log  │
                └───────────┬───────────┘
                            │
                ┌───────────▼───────────┐
                │   Success?            │
                └───────┬─────┬─────────┘
                        │YES  │NO (error)
                        │     │
                        │     ▼
                        │   ┌───────────────────────┐
                        │   │ Try numbered fallback │
                        │   │ (logfile.1, .2, ...) │
                        │   └───────────┬──────────┘
                        │               │
                        │   ┌───────────▼───────────┐
                        │   │ Success?              │
                        │   └───────┬─────┬─────────┘
                        │           │YES  │NO (all fail)
                        │           │     │
                        │           │     ▼
                        │           │   ┌───────────────────────┐
                        │           │   │ Try /tmp/app.log      │
                        │           │   └───────────┬───────────┘
                        │           │               │
                        │           │   ┌───────────▼───────────┐
                        │           │   │ Success?              │
                        │           │   └───────┬─────┬─────────┘
                        │           │           │YES  │NO
                        │           │           │     │
                        │           │           │     ▼
                        │           │           │   ┌───────────────┐
                        │           │           │   │ Write to      │
                        │           │           │   │ stderr        │
                        │           │           │   └───────────────┘
                        │           │           │
                        ▼           ▼           ▼
                     ┌───────┐   ┌───────┐   ┌───────┐
                     │ DONE  │   │ DONE  │   │ FAIL  │
                     └───────┘   └───────┘   └───────┘

```python
function write_log(message):
    try:
        write_to(primary_logfile, message)
        return SUCCESS
    except PermissionError:
        for n in 1..MAX_SUFFIX:
            alt_file = primary_logfile + "." + n
            try:
                write_to(alt_file, message)
                return SUCCESS
            except PermissionError:
                continue
        # If all alternates fail
        try:
            write_to("/tmp/app.log", message)
            return SUCCESS
        except:
            write_to_stderr("Logging failed: " + message)
            return FAILURE

```

### Purpose

Ensure logging is always possible, even if the preferred log file path is unavailable due to permission or filesystem errors.
Scope
Applies to all logging attempts within the application. Guarantees at least one writable log destination.

Process Flow

1. 	Primary Attempt
   *   Try writing to the configured log file.
   * 	If success → done.
* 	If failure due to permission or I/O error → proceed to fallback.
2. 	Secondary Attempt (Numbered File)
   * Generate a new filename by appending a numeric suffix (e.g., , , …).
   * Attempt to create/write.
   * If success → done.
   * If failure → proceed to tertiary fallback.
3. 	Tertiary Attempt ()
    * Attempt to create a log file in system temp directory  (e.g., /tmp ).
    * If success → done.
    * If failure → emit error to  as absolute last resort.

---


# Python's difflib Module: A Cheat Sheet Tutorial

## Overview

`difflib` is Python's built-in module for comparing sequences (especially strings) and producing human-readable differences. It provides tools for automatic text comparison, fuzzy matching, and generating unified/context diffs similar to command-line `diff` tools.

## Table of Contents

1. [Core Concepts](#core-concepts)
2. [Quick Reference](#quick-reference)
3. [Detailed Patterns](#detailed-patterns)
4. [Performance Considerations](#performance-considerations)
5. [Real-World Examples](#real-world-examples)

---

## Core Concepts

### The SequenceMatcher Class

At the heart of difflib is the `SequenceMatcher` class, which implements a flexible algorithm for comparing sequences of any hashable type.

```python
from difflib import SequenceMatcher

# Basic initialization
matcher = SequenceMatcher(None, "abcde", "abXde")
print(matcher.ratio())  # Similarity score (0.0 to 1.0)
# Output: 0.8
```

**Key Concepts:**
- **Autojunk**: Automatic detection of "junk" elements (default enabled)
- **Junk heuristic**: Filters out frequently occurring elements to improve performance
- **Matching blocks**: Non-overlapping matching subsequences
- **Opcodes**: Instructions to transform one sequence to another

---

## Quick Reference

| Operation | Method | Use Case |
|-----------|--------|----------|
| Similarity ratio | `SequenceMatcher.ratio()` | Quick similarity check |
| Get matching blocks | `SequenceMatcher.get_matching_blocks()` | Find common subsequences |
| Get transformation ops | `SequenceMatcher.get_opcodes()` | Generate edit instructions |
| Compare files | `difflib.unified_diff()` | Generate unified diff |
| Compare files | `difflib.context_diff()` | Generate context diff |
| Find close matches | `difflib.get_close_matches()` | Fuzzy string matching |
| HTML diff | `difflib.HtmlDiff()` | Visual diff in browser |
| Side-by-side diff | `difflib.ndiff()` | Line-by-line comparison |

---

## Detailed Patterns

### 1. Basic Sequence Comparison

```python
from difflib import SequenceMatcher

# Comparing strings
a = "The quick brown fox jumps"
b = "The quick brown dog jumps"

matcher = SequenceMatcher(None, a, b)

# Get similarity ratio
print(f"Similarity: {matcher.ratio():.2f}")  # Similarity: 0.86

# Find matching subsequences
for block in matcher.get_matching_blocks():
    print(f"Match: a[{block.a}:{block.a+block.size}] = b[{block.b}:{block.b+block.size}]")
# Output: Match: a[0:20] = b[0:20]
#         Match: a[26:31] = b[26:31]
#         Match: a[31:31] = b[31:31]  # Sentinels

# Get detailed transformation instructions
for tag, i1, i2, j1, j2 in matcher.get_opcodes():
    print(f"{tag:7} a[{i1}:{i2}] -> b[{j1}:{j2}]")
    if tag == 'replace':
        print(f"  Replace '{a[i1:i2]}' with '{b[j1:j2]}'")
    elif tag == 'delete':
        print(f"  Delete '{a[i1:i2]}'")
    elif tag == 'insert':
        print(f"  Insert '{b[j1:j2]}'")
    elif tag == 'equal':
        print(f"  Keep '{a[i1:i2]}'")
```

### 2. Opcode Tags Explained

| Tag | Meaning | Example |
|-----|---------|---------|
| `'replace'` | Replace a[i1:i2] with b[j1:j2] | "cat" → "dog" |
| `'delete'` | Delete a[i1:i2] | "abc" → "ac" (delete 'b') |
| `'insert'` | Insert b[j1:j2] | "ac" → "abc" (insert 'b') |
| `'equal'` | a[i1:i2] == b[j1:j2] | Unchanged text |

### 3. Customizing Junk Detection

```python
# Ignore spaces and punctuation when comparing
def is_junk(char):
    return char in (' ', '\t', '.', ',', '!', '?')

matcher = SequenceMatcher(is_junk, "Hello, world!", "Hello world")
print(f"With junk filtering: {matcher.ratio():.2f}")  # Higher ratio

# Disable autojunk for more accurate (but potentially slower) matching
matcher = SequenceMatcher(None, long_text1, long_text2, autojunk=False)
```

### 4. File and Line-by-Line Comparisons

```python
from difflib import unified_diff, context_diff

# Two versions of a file
file1 = """def hello(name):
    print(f"Hello, {name}!")
    return True
"""

file2 = """def greet(name):
    print(f"Greetings, {name}!")
    return True
"""

# Split into lines
lines1 = file1.splitlines(keepends=True)
lines2 = file2.splitlines(keepends=True)

# Generate unified diff (like git diff)
diff = unified_diff(
    lines1, lines2,
    fromfile='original.py',
    tofile='modified.py',
    n=3  # Context lines
)
print(''.join(diff))

# Generate context diff (older style)
context = context_diff(
    lines1, lines2,
    fromfile='original.py',
    tofile='modified.py',
    n=3
)
print(''.join(context))

# Ndiff - character-level diff of lines
from difflib import ndiff
for line in ndiff(lines1, lines2):
    print(line, end='')
# Output: 
# - def hello(name):
# ?      ^^^^
# + def greet(name):
# ?      ^^^^
# -     print(f"Hello, {name}!")
# ?               ^^^^^
# +     print(f"Greetings, {name}!")
# ?               ^^^^^^^^^
#       return True
```

### 5. Fuzzy String Matching

```python
from difflib import get_close_matches

# Find similar words in a list
word_list = ['apple', 'apricot', 'banana', 'grape', 'orange', 'pineapple']
matches = get_close_matches('appple', word_list, n=3, cutoff=0.7)
print(matches)  # ['apple', 'pineapple', 'apricot']

# Case sensitivity matters - normalize first
word_list_lower = [w.lower() for w in word_list]
matches = get_close_matches('APPLE'.lower(), word_list_lower, n=3)
print([word_list[word_list_lower.index(m)] for m in matches])

# Custom cutoff for stricter matching
exact_matches = get_close_matches('apple', word_list, cutoff=0.9)
```

### 6. HTML Diff Generation

```python
from difflib import HtmlDiff
import webbrowser
from tempfile import NamedTemporaryFile

# Create HTML diff
diff = HtmlDiff(tabsize=4, wrapcolumn=80)
html = diff.make_file(
    lines1, lines2,
    fromdesc='Original',
    todesc='Modified',
    context=True  # Show only lines with differences
)

# Save to temp file and open in browser
with NamedTemporaryFile('w', suffix='.html', delete=False) as f:
    f.write(html)
    webbrowser.open(f.name)
```

### 7. Custom SequenceMatcher Subclass

```python
from difflib import SequenceMatcher

class CaseInsensitiveMatcher(SequenceMatcher):
    """Case-insensitive sequence matcher"""
    
    def __init__(self, isjunk=None, a='', b='', autojunk=True):
        # Store original strings
        self.original_a = a
        self.original_b = b
        # Compare case-insensitive versions
        super().__init__(isjunk, a.lower(), b.lower(), autojunk)
    
    def get_original_matching_blocks(self):
        """Get matching blocks with original case preserved"""
        blocks = self.get_matching_blocks()
        # Map back to original indices (indices are the same since lengths match)
        return blocks

# Usage
matcher = CaseInsensitiveMatcher(None, "Hello World", "HELLO WORLD")
print(f"Case-insensitive ratio: {matcher.ratio():.2f}")  # 1.0
```

### 8. Diff Filtering and Highlighting

```python
def highlight_diffs(original, modified):
    """Return colored diff output (for terminal)"""
    from difflib import SequenceMatcher
    
    GREEN = '\033[92m'
    RED = '\033[91m'
    RESET = '\033[0m'
    
    result = []
    matcher = SequenceMatcher(None, original, modified)
    
    for tag, i1, i2, j1, j2 in matcher.get_opcodes():
        if tag == 'equal':
            result.append(original[i1:i2])
        elif tag == 'replace':
            result.append(f"{RED}{original[i1:i2]}{RESET}")
            result.append(f"{GREEN}{modified[j1:j2]}{RESET}")
        elif tag == 'delete':
            result.append(f"{RED}{original[i1:i2]}{RESET}")
        elif tag == 'insert':
            result.append(f"{GREEN}{modified[j1:j2]}{RESET}")
    
    return ''.join(result)

# Example
print(highlight_diffs("The quick brown fox", "The slow brown dog"))
```

### 9. Comparing Lists of Any Objects

```python
from difflib import SequenceMatcher

# Comparing lists of dictionaries
list1 = [
    {'id': 1, 'name': 'Alice'},
    {'id': 2, 'name': 'Bob'},
    {'id': 3, 'name': 'Charlie'}
]

list2 = [
    {'id': 1, 'name': 'Alice'},
    {'id': 4, 'name': 'David'},
    {'id': 3, 'name': 'Charlie'}
]

# Need a custom key function for comparison
def get_key(item):
    return item['id']

# Sort both lists by key for meaningful diff
list1_sorted = sorted(list1, key=get_key)
list2_sorted = sorted(list2, key=get_key)

matcher = SequenceMatcher(None, list1_sorted, list2_sorted, autojunk=False)
for tag, i1, i2, j1, j2 in matcher.get_opcodes():
    if tag == 'replace':
        print(f"Replace {list1_sorted[i1:i2]} with {list2_sorted[j1:j2]}")
    elif tag == 'insert':
        print(f"Insert {list2_sorted[j1:j2]}")
    elif tag == 'delete':
        print(f"Delete {list1_sorted[i1:i2]}")
```

---

## Performance Considerations

### Time Complexity

- **Best case**: O(n) for sequences with minimal differences
- **Average case**: O(n²) in worst-case scenarios
- **Space complexity**: O(n²) for storing match information

### Optimization Tips

```python
# 1. Use autojunk for long sequences with repetitive elements
matcher = SequenceMatcher(None, long_text1, long_text2, autojunk=True)

# 2. Set realistic cutoffs for get_close_matches
matches = get_close_matches('term', huge_list, cutoff=0.8)  # Higher cutoff = faster

# 3. Pre-filter candidates when possible
def smart_close_matches(word, candidates, cutoff=0.6):
    # Quick length-based pre-filtering
    len_range = (len(word) * cutoff, len(word) / cutoff)
    filtered = [c for c in candidates 
                if len_range[0] <= len(c) <= len_range[1]]
    return get_close_matches(word, filtered, cutoff=cutoff)

# 4. For large files, consider line-by-line processing
def compare_large_files(file1, file2, chunk_size=1000):
    with open(file1) as f1, open(file2) as f2:
        while True:
            chunk1 = [next(f1, None) for _ in range(chunk_size)]
            chunk2 = [next(f2, None) for _ in range(chunk_size)]
            chunk1 = [l for l in chunk1 if l is not None]
            chunk2 = [l for l in chunk2 if l is not None]
            
            if not chunk1 and not chunk2:
                break
                
            for line in unified_diff(chunk1, chunk2):
                yield line
```

---

## Real-World Examples

### 1. Configuration File Versioning System

```python
import json
from difflib import unified_diff
from datetime import datetime

class ConfigVersioner:
    def __init__(self, config_file):
        self.config_file = config_file
        self.versions = []
        self.load_history()
    
    def load_history(self):
        try:
            with open(f"{self.config_file}.history", 'r') as f:
                self.versions = json.load(f)
        except FileNotFoundError:
            pass
    
    def save_version(self, content, comment=""):
        version = {
            'timestamp': datetime.now().isoformat(),
            'content': content,
            'comment': comment
        }
        self.versions.append(version)
        self.persist_history()
    
    def diff_versions(self, idx1, idx2):
        if idx1 >= len(self.versions) or idx2 >= len(self.versions):
            raise IndexError("Version index out of range")
        
        v1_lines = self.versions[idx1]['content'].splitlines(True)
        v2_lines = self.versions[idx2]['content'].splitlines(True)
        
        diff = unified_diff(
            v1_lines, v2_lines,
            fromfile=f"Version {idx1}: {self.versions[idx1]['comment']}",
            tofile=f"Version {idx2}: {self.versions[idx2]['comment']}",
            n=3
        )
        
        return ''.join(diff)
    
    def find_similar_versions(self, content, cutoff=0.8):
        """Find versions similar to given content"""
        matches = []
        for i, version in enumerate(self.versions):
            matcher = SequenceMatcher(None, content, version['content'])
            ratio = matcher.ratio()
            if ratio >= cutoff:
                matches.append((i, ratio, version['comment']))
        
        return sorted(matches, key=lambda x: x[1], reverse=True)
    
    def persist_history(self):
        with open(f"{self.config_file}.history", 'w') as f:
            # Store only metadata, not full content for large files
            history = [{
                'timestamp': v['timestamp'],
                'comment': v['comment'],
                'size': len(v['content'])
            } for v in self.versions]
            json.dump(history, f, indent=2)
```

### 2. Intelligent Search with Typo Tolerance

```python
class FuzzySearchEngine:
    def __init__(self, documents):
        self.documents = documents
        self.index = self.build_index()
    
    def build_index(self):
        """Build word index with positions"""
        index = {}
        for doc_id, doc in enumerate(self.documents):
            words = doc.lower().split()
            for pos, word in enumerate(words):
                if word not in index:
                    index[word] = []
                index[word].append((doc_id, pos))
        return index
    
    def search(self, query, cutoff=0.8):
        """Search with typo tolerance"""
        results = []
        query_words = query.lower().split()
        
        for doc_id, doc in enumerate(self.documents):
            score = self.calculate_relevance(doc, query_words, cutoff)
            if score > 0:
                results.append((doc_id, score))
        
        return sorted(results, key=lambda x: x[1], reverse=True)
    
    def calculate_relevance(self, document, query_words, cutoff):
        """Calculate document relevance using fuzzy matching"""
        doc_words = document.lower().split()
        total_score = 0
        
        for q_word in query_words:
            # Find best matching word in document
            best_match = max(
                (SequenceMatcher(None, q_word, d_word).ratio() 
                 for d_word in doc_words),
                default=0
            )
            
            if best_match >= cutoff:
                total_score += best_match
        
        return total_score / len(query_words) if query_words else 0
    
    def suggest_corrections(self, misspelled_word, max_suggestions=5):
        """Suggest corrections for misspelled words"""
        candidates = list(self.index.keys())
        return get_close_matches(
            misspelled_word.lower(),
            candidates,
            n=max_suggestions,
            cutoff=0.6
        )
```

### 3. Git-Style Diff Viewer

```python
import os
from difflib import unified_diff
from datetime import datetime

class DiffViewer:
    COLORS = {
        'header': '\033[95m',
        'blue': '\033[94m',
        'green': '\033[92m',
        'red': '\033[91m',
        'reset': '\033[0m',
        'bold': '\033[1m'
    }
    
    @classmethod
    def colorize(cls, text, color):
        return f"{cls.COLORS[color]}{text}{cls.COLORS['reset']}"
    
    @classmethod
    def format_diff(cls, diff_lines):
        """Format diff with syntax highlighting"""
        formatted = []
        for line in diff_lines:
            if line.startswith('+++') or line.startswith('---'):
                formatted.append(cls.colorize(line, 'header'))
            elif line.startswith('@@'):
                formatted.append(cls.colorize(line, 'blue'))
            elif line.startswith('+'):
                formatted.append(cls.colorize(line, 'green'))
            elif line.startswith('-'):
                formatted.append(cls.colorize(line, 'red'))
            else:
                formatted.append(line)
        return formatted
    
    @classmethod
    def diff_files(cls, file1, file2, context=3):
        """Compare two files"""
        with open(file1, 'r') as f1, open(file2, 'r') as f2:
            lines1 = f1.readlines()
            lines2 = f2.readlines()
        
        diff = unified_diff(
            lines1, lines2,
            fromfile=os.path.basename(file1),
            tofile=os.path.basename(file2),
            n=context
        )
        
        return cls.format_diff(diff)
    
    @classmethod
    def diff_strings(cls, text1, text2, label1="Original", label2="Modified"):
        """Compare two strings"""
        lines1 = text1.splitlines(True)
        lines2 = text2.splitlines(True)
        
        diff = unified_diff(
            lines1, lines2,
            fromfile=label1,
            tofile=label2,
            n=3
        )
        
        return cls.format_diff(diff)
```

### 4. Database Record Change Tracker

```python
import json
from difflib import SequenceMatcher
from datetime import datetime

class RecordTracker:
    def __init__(self, record_id):
        self.record_id = record_id
        self.history = []
    
    def snapshot(self, data, user, reason=""):
        """Take a snapshot of current record state"""
        entry = {
            'timestamp': datetime.now().isoformat(),
            'user': user,
            'reason': reason,
            'data': data.copy()
        }
        self.history.append(entry)
    
    def compare_snapshots(self, idx1, idx2):
        """Compare two historical snapshots"""
        if idx1 >= len(self.history) or idx2 >= len(self.history):
            return None
        
        snap1 = self.history[idx1]['data']
        snap2 = self.history[idx2]['data']
        
        # Compare field by field
        differences = {}
        all_keys = set(snap1.keys()) | set(snap2.keys())
        
        for key in all_keys:
            val1 = snap1.get(key, None)
            val2 = snap2.get(key, None)
            
            if val1 != val2:
                if isinstance(val1, str) and isinstance(val2, str):
                    # Show similarity for string fields
                    matcher = SequenceMatcher(None, val1, val2)
                    differences[key] = {
                        'from': val1,
                        'to': val2,
                        'similarity': matcher.ratio()
                    }
                else:
                    differences[key] = {'from': val1, 'to': val2}
        
        return differences
    
    def get_audit_report(self):
        """Generate human-readable audit trail"""
        report = []
        for i in range(len(self.history) - 1):
            current = self.history[i]
            next_entry = self.history[i + 1]
            
            diff = self.compare_snapshots(i, i + 1)
            if diff:
                report.append({
                    'timestamp': next_entry['timestamp'],
                    'user': next_entry['user'],
                    'reason': next_entry['reason'],
                    'changes': diff
                })
        
        return report
```

---

## Common Pitfalls and Solutions

### 1. Whitespace Sensitivity

```python
# Problem: difflib treats whitespace as significant
text1 = "hello world"
text2 = "hello  world"  # Double space

print(SequenceMatcher(None, text1, text2).ratio())  # 0.909...

# Solution: Normalize whitespace
def normalize_whitespace(s):
    return ' '.join(s.split())

print(SequenceMatcher(None, 
      normalize_whitespace(text1), 
      normalize_whitespace(text2)).ratio())  # 1.0
```

### 2. Performance with Large Sequences

```python
# Problem: O(n²) complexity with large sequences
big_list1 = list(range(10000))
big_list2 = list(range(9990)) + [5000, 5001]

# This could be slow:
matcher = SequenceMatcher(None, big_list1, big_list2)

# Solution: Use quick_ratio() for approximate results
approx = matcher.quick_ratio()  # Faster but less accurate
real = matcher.ratio()  # Accurate but slower
```

### 3. Memory Issues with Huge Files

```python
# Problem: Loading entire files into memory
def bad_file_diff(file1, file2):
    with open(file1) as f1, open(file2) as f2:
        return list(unified_diff(f1.readlines(), f2.readlines()))

# Solution: Generator-based approach
def memory_efficient_diff(file1, file2, buffer_size=100):
    def read_lines(file, buffer):
        with open(file) as f:
            while True:
                chunk = [next(f, None) for _ in range(buffer)]
                chunk = [l for l in chunk if l is not None]
                if not chunk:
                    break
                yield chunk
    
    for chunk1, chunk2 in zip(read_lines(file1, buffer_size), 
                              read_lines(file2, buffer_size)):
        for line in unified_diff(chunk1, chunk2):
            yield line
```

---

## Best Practices Summary

1. **Use autojunk=True for long sequences** with repetitive elements
2. **Normalize input** (whitespace, case) when appropriate
3. **Set reasonable cutoffs** for fuzzy matching to improve performance
4. **Consider quick_ratio()** for approximate similarity checks
5. **Use generators for large files** to manage memory
6. **Leverage opcodes** for detailed transformation analysis
7. **Customize junk detection** to ignore irrelevant characters
8. **Test with real data** - synthetic tests may hide edge cases

## Quick API Reference

```python
# Most commonly used functions
SequenceMatcher(None, a, b).ratio()  # 0-1 similarity
get_close_matches(word, possibilities, n=3, cutoff=0.6)  # Fuzzy matches
unified_diff(a, b, fromfile='', tofile='')  # Git-style diff
context_diff(a, b, fromfile='', tofile='')  # Context diff
ndiff(a, b)  # Character-level diff
HtmlDiff().make_file(a, b)  # HTML diff output

# SequenceMatcher key methods
.ratio()  # Accurate similarity
.quick_ratio()  # Faster approximate similarity
.real_quick_ratio()  # Very fast upper bound
.get_matching_blocks()  # Common subsequences
.get_opcodes()  # Edit instructions
.find_longest_match(alo, ahi, blo, bhi)  # Longest common substring
```

This cheat sheet should give you a solid foundation for using difflib effectively in your Python projects. The module is particularly valuable for building diff tools, implementing fuzzy search, tracking changes, and any application requiring intelligent text comparison.