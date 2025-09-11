

<div style="display: flex;">
  <div style="width: 45%; padding-right: 10px;">

## GPT5-H  
### Overview
Below is a practical, automatable scoring model to estimate the difficulty of converting a Bash script to Python. It produces a 0–100 score per script composed of:
- Core complexity (0–80): size, control-flow, text-processing, env usage, bash-isms, etc.
- Risk modifiers (0–20): dynamic/eval patterns, traps, locale/IFS, nondeterminism, cross-file coupling.

You can compute each metric via static analysis (AST if possible; heuristics otherwise). The thresholds are capped so size doesn’t swamp complexity.

TotalDifficulty = min(100, CoreComplexity + RiskModifiers)

Difficulty tiers: 0–19 trivial, 20–39 simple, 40–59 moderate, 60–79 hard, 80–100 very hard.

Core complexity (0–80)
1) Size and control flow (max 16)
- How to measure:
  - LOC = non-blank, non-comment lines.
  - Branching count B = count of: if + elif + case arms + for/while/until + occurrences of && and || outside quotes.
  - Max nesting depth D = maximum nested blocks/subshells ((...)), [[...]], { ... }, case/esac, ( ... ).
- Scoring:
  - LOC: 0/2/4/6 for ≤100 / 101–250 / 251–500 / >500.
  - Branching B: 0/2/4/6 for ≤10 / 11–25 / 26–50 / >50.
  - Nesting D: 0/2/3/4 for ≤2 / 3–4 / 5–6 / >6.

2) External commands and pipelines (max 18)
- How to measure:
  - Unique external commands U (exclude shell builtins and functions).
  - Total pipe count P (number of ‘|’ outside quotes).
  - GNU/non-POSIX options usage G (grep -P/-z, sed -E/-r/-z, find -printf/-regextype, sort -h/-V, xargs -P, etc.).
- Scoring:
  - U: 0/4/8/10 for ≤5 / 6–10 / 11–20 / >20.
  - P: 0/2/4/6 for ≤5 / 6–15 / 16–40 / >40.
  - G: 0/1/2 for none / some / many distinct.

3) Text-processing DSL complexity: sed/awk/regex (max 14)
- How to measure:
  - sed usage class:
    - Simple: one-liners with basic s/// only.
    - Medium: multiple -e/-f, addresses, in-place -i, extended regex.
    - Complex: hold space (H,h,G,g,x), labels/branches (:, b, t), multi-line (N, D, P).
  - awk usage class:
    - Simple: print/field extraction, -F, simple conditions.
    - Medium: multiple blocks, loops, arrays/maps, functions.
    - Complex: gawk-specific (PROCINFO, mktime, patsplit, FPAT/RS as regex), user functions, multi-file libs.
  - Regex features R across grep/sed/awk: extended (-E) vs PCRE (-P), backrefs, lookarounds (where detectable).
- Scoring:
  - sed: 0/2/4/6 for none / simple-only / medium / any complex present.
  - awk: 0/2/4/6 for none / simple-only / medium / any complex present.
  - R: 0/1/2 for basic/extended / PCRE or heavy backrefs/lookarounds.

4) Environment, sourcing, parameter expansion (max 12)
- How to measure:
  - Param expansion complexity: usage counts of ${var:-}, ${var:=}, ${var:?}, ${var:+}, ${var#,%}, ${var//pat/repl}, ${var:off:len}, case-modifiers (^, ~), nested expansions.
  - Sourcing count S: number of “. file”/“source file” (static) vs dynamic “source $(...)”.
  - Arrays/associative arrays/indirection presence: declare -a/-A, ${!name}, ${!prefix@}.
  - Env reference volume E: count of $VAR or ${VAR}.
- Scoring:
  - Param expansion: 0/1/3/5 for none / light (≤5) / moderate (6–20) / heavy (>20 or includes pattern removals/replacements/nested).
  - Sourcing: 0/1/2/3 for none / 1–2 static / 3–5 static / >5 static or any dynamic path.
  - Arrays & indirection: 0/1/2 for none / arrays / assoc arrays or ${!name}.
  - Env ref volume E: 0/1/2 for ≤20 / 21–60 / >60.

5) Bash-specific features and portability hazards (max 10)
- How to measure: presence of features below.
- Scoring (sum, cap at 10):
  - [[ ... =~ ... ]] regex: +2
  - Process substitution <() or >(): +3
  - Here-strings <<<: +1
  - extglob patterns or shopt -s extglob: +2
  - shopt settings changing globbing (nullglob, globstar, lastpipe): +1 each (cap +2)
  - mapfile/readarray: +2
  - declare -n (nameref): +2
  - coproc: +3
  - select loops: +1

6) Concurrency and job control (max 4)
- How to measure: background jobs (&), wait usage, jobs -p, xargs -P, GNU parallel, subshell fans.
- Scoring:
  - Any &: +1; if inside loops creating multiple concurrent jobs: +2 total for backgrounding.
  - wait/jobs/kill $!: +1
  - xargs -P or GNU parallel: +2
  - Cap at 4.

7) I/O forms and file descriptors (max 3)
- How to measure: heredocs, descriptor juggling, read -u, exec 3>, 2>&1, <> redirections.
- Scoring:
  - Heredoc(s): +1; if multiple or quoted/unquoted mix: +2 subtotal for heredocs.
  - FD juggling (>=3), read -u, complex redirections: +2
  - Cap at 3.

8) External systems and side effects (max 3)
- How to measure: ssh/scp/rsync, curl/wget APIs, DB CLIs (psql/mysql), cloud CLIs (aws/az/gcloud/kubectl), package managers (apt/yum).
- Scoring:
  - None: 0
  - One category: +1
  - Multiple categories or authenticated flows: +2
  - Interactive/stateful prompts (sudo -S, password reads): +1 (cap at 3)

Risk modifiers (0–20)
Additive “risk points” for things that disproportionately increase porting uncertainty.

A) Dynamic code/evaluation/indirection (max +8)
- eval present: +4 (≥3 eval uses: +6)
- Dynamic source path: source $(...), . "$(cmd)": +2
- Heavy indirection ${!name}, name references in declare/typeset: +2 (cap this section at +8)

B) Error-handling semantics (max +4)
- set -e, set -u, set -o pipefail present: +1
- PIPESTATUS used or relies on pipeline exit semantics with &&/|| chaining: +2
- trap ERR: +1

C) Locale/field-splitting sensitivity (max +3)
- IFS modified globally or locally in loops: +2
- Heavy text processing (DSL score ≥6) without explicit LC_ALL=C or consistent locale forcing: +1

D) Nondeterminism/timeouts/race-prone (max +3)
- sleep/retry loops/timeouts/timeout(1)/flock -w: +1
- Signal-driven flows (trap SIGCHLD/USR1/USR2), race-prone waits: +2

E) Cross-file coupling (max +2)
- Executes other local scripts (./foo.sh) or function libraries beyond environment files (≥2 distinct): +2 (else +1)

Implementation notes for an automated scorer
- Parse shell with an AST if possible:
  - Preferred: tree-sitter-bash or bashate/shellcheck’s parser to robustly count nodes (ifs, pipelines, command invocations).
- Command classification:
  - Builtins vs external: use “type -t” lists or a curated allowlist for builtins; otherwise assume external.
  - Tag commands by family: text (grep/sed/awk/jq/yq), filesystem (find/xargs), network (curl/wget/ssh), system (systemctl, apt/yum), DB (psql/mysql), cloud (aws/az/gcloud/kubectl).
- Count features via tokens:
  - Pipes | outside quotes, process substitutions <(, >(, here-strings <<<, heredocs <<, fd ops (exec [0-9]).
  - Parameter expansion patterns via regexes for ${...} with specific operators (:-, :=, :?, :+, #, %, //, ^, , ~, !}.
- Sourcing and cross-file:
  - Static source: source / . with literal paths.
  - Dynamic source: any command substitution in the path or parameter expansion with wildcard/glob.
- Regex complexity:
  - Detect grep -P; in sed/awk/grep patterns, look for backrefs (e.g., \1), lookarounds (?=, ?!) where applicable.
- Locale/IFS:
  - Detect IFS= assignments; detect LC_ALL/LC_CTYPE/LC_COLLATE exports.
- Concurrency:
  - Background operators &, wait usage, xargs -P, GNU parallel, subshells spawning many commands.

Calibration
- Run the scorer on 10–20 known scripts already ported. Adjust thresholds so the score correlates with observed effort (e.g., hours or story points).
- Lock weights, then only tweak via versioned config to keep estimates consistent.
- Optionally expose per-category subscores to explain estimates and identify hotspots to tackle first.

Quick example (illustrative)
- 320 LOC, B=28, D=4 → Size/flow ≈ LOC 4 + Branching 4 + Nesting 2 = 10/16
- Uses grep/sed/awk/find/xargs; total pipes ~18; GNU options present → External cmds ≈ 8 + 4 + 2 = 14/18
- sed has labels and multi-line; awk uses arrays and functions; grep -P → DSL ≈ 6 + 4 + 2 = 12/14
- Param expansion moderate with pattern removals; sources 3 static env files; arrays used; ~80 env refs → Env ≈ 3 + 2 + 1 + 2 = 8/12
- Bash-isms: [[ =~ ]], process substitution → 2 + 3 = 5/10
- Concurrency: background in a loop and wait → 2/4
- I/O/FD: heredocs and 2>&1 → 2/3
- External systems: curl + psql → 2/3
- Core ≈ 10+14+12+8+5+2+2+2 = 55/80
- Risks: eval present (+4), set -e/pipefail and PIPESTATUS (+3), IFS modified (+2), no LC_ALL with heavy text (+1), cross-file execs (+2) → +12/20
- Total ≈ 67 → hard

This gives you a consistent, explainable 0–100 difficulty score that’s automatable and easy to calibrate. If you want, I can sketch the data extractors for each metric next.

### P2
Great—let’s turn the scoring model into something you can actually run. Below is a pragmatic blueprint plus a Python MVP that computes the metrics and score from Bash source files. It’s designed to be “good enough” on day one, then upgradeable (e.g., to tree-sitter-bash) for higher fidelity.

Overview
- Architecture:
  - Extractors: scan a script for signals (size, flow, sed/awk usage, env complexity, bash-isms, concurrency, etc.).
  - Scorer: map raw counts to the weights we defined previously and produce a 0–100 score.
  - CLI: run on files/dirs, output JSON per script, optionally dump per-category breakdown.
- Implementation stance:
  - Default: fast, pure-Python heuristics with minimal deps.
  - Optional: try bashlex; if present, use it for better control-flow/command detection.
  - Future: optional tree-sitter-bash plugin for near-AST accuracy.

Heuristic extractors (what we measure and how)
- Preprocessing
  - Count LOC = non-blank, non-comment lines. Ignore lines that are only comments or whitespace. Preserve here-doc lines for heredoc detection but don’t count them towards LOC.
  - Build a “sanitized” copy that strips comments and quoted strings to reduce false positives for tokens like |, &&, ||.
  - Keep a copy with quotes intact to inspect sed/awk/grep regex complexity.

- Size and control flow
  - Branching B: count if, elif, case arms (pattern ) lines), for/while/until, occurrences of && and ||.
  - Nesting D: approximate with a push/pop counter on tokens: if/fi, do/done, { / }, ( / ), case/esac, [[/]], ((/)).

- External commands and pipelines
  - U: unique external commands. Heuristic: first word of each command not a shell builtin/function; absolute/relative paths are assumed external. Skip variable assignments (FOO=bar cmd).
  - P: number of | minus occurrences of ||. Ignore ones inside quotes.
  - G: detect “GNU-ish” options:
    - grep -P/-z; sed -E/-r/-z/-i; find -printf/-regextype; sort -h/-V; xargs -P; comm -z; tr -d '\0'; etc.

- Text-processing DSL complexity
  - sed: classify by presence of hold space ops (H,h,G,g,x), labels/branches (:, b, t), multiline (N, D, P), -e/-f, address ranges. Look inside quotes following sed invocations where possible.
  - awk: classify by loops, arrays, functions, gawk-specific symbols (PROCINFO, FPAT, patsplit, mktime, strftime). Inspect -F, BEGIN/END blocks, function keywords.
  - Regex R: grep -P, heavy backrefs (\1, \2), lookarounds (?=, ?!), ERE vs PCRE.

- Environment, sourcing, parameter expansion
  - Param expansion: ${var:-}, ${var:=}, ${var:?}, ${var:+}, #, %, //, ^, , ~, offsets ${var:off:len}, nested ${!name}, case modifiers.
  - Sourcing: source/. with static path vs dynamic path (uses $, $(...), backticks).
  - Arrays/assoc/indirection: declare -a/-A, arr=(...), ${!prefix@}, declare -n.
  - Env reference volume E: count $VAR and ${VAR}. (This includes locals; still useful as a proxy.)

- Bash-specific and portability hazards
  - [[ ... =~ ... ]], process substitution <() or >(), here-strings <<<, extglob (?( ) +( ) *( ) @( ) !( )) or shopt -s extglob, shopt toggles (nullglob, globstar, lastpipe), mapfile/readarray, declare -n, coproc, select.

- Concurrency
  - &: background jobs, especially inside loops.
  - wait/jobs/kill $!, xargs -P, GNU parallel.

- I/O and file descriptors
  - Heredocs (<<, <<-), here-strings (<<<), fd juggling (exec 3>, 2>&1, read -u, <>).

- External systems and side effects
  - ssh/scp/rsync; curl/wget; DB CLIs (psql/mysql/sqlplus); cloud (aws/az/gcloud/kubectl); package managers; interactive sudo -S.

- Risk modifiers
  - Dynamic eval/indirection: eval, dynamic source paths, ${!name}/declare -n.
  - Error semantics: set -e/-u/-o pipefail; PIPESTATUS; trap ERR.
  - Locale/IFS: IFS modifications; no LC_ALL=C while doing heavy text processing.
  - Nondeterminism: sleep/timeouts/flock -w; signal-driven flows.
  - Cross-file coupling: invokes other scripts in repo or function libraries.

Reference Python MVP (no external deps required)
- Tries bashlex if available to improve command splitting; falls back to regex heuristics.
- Produces a JSON-like dict with:
  - total, core, risk
  - per-category subscores and raw counts for transparency.

Code
```python
#!/usr/bin/env python3
from __future__ import annotations
import argparse
import json
import os
import re
from dataclasses import dataclass, asdict
from typing import List, Dict, Set, Tuple, Optional

try:
    import bashlex  # optional, used if present
    HAS_BASHLEX = True
except Exception:
    HAS_BASHLEX = False

BUILTINS: Set[str] = {
    # Bash builtins (POSIX + bash)
    'alias','bg','bind','break','builtin','caller','cd','command','compgen','complete','compopt',
    'continue','declare','dirs','disown','echo','enable','eval','exec','exit','export','false','fc',
    'fg','getopts','hash','help','history','jobs','kill','let','local','logout','mapfile','readarray',
    'popd','printf','pushd','pwd','read','readonly','return','set','shift','shopt','source','.',
    'suspend','test','true','type','typeset','ulimit','umask','unalias','unexport','unset','wait',
    # reserved words / keywords
    'if','then','else','elif','fi','case','esac','for','select','while','until','do','done','time',
    'coproc','function','[{','{','}','[[','']]','[',']','((',')','))',
}

GNUISH_OPTIONS = {
    'grep': re.compile(r'\bgrep\b[^\n]*\s-(?:[^-\s]*[PzZ]|E)', re.IGNORECASE),
    'sed': re.compile(r'\bsed\b[^\n]*\s-(?:[^-\s]*[EirzR])', re.IGNORECASE),
    'find': re.compile(r'\bfind\b[^\n]*\s-(?:printf|regextype)\b', re.IGNORECASE),
    'sort': re.compile(r'\bsort\b[^\n]*\s-(?:h|V)\b', re.IGNORECASE),
    'xargs': re.compile(r'\bxargs\b[^\n]*\s-.(?:P)\b', re.IGNORECASE),
}

EXTERNAL_SYSTEMS_PATTERNS = {
    'net': re.compile(r'\b(ssh|scp|sftp|rsync|curl|wget)\b'),
    'db': re.compile(r'\b(psql|mysql|mysqldump|sqlplus|sqlite3)\b'),
    'cloud': re.compile(r'\b(aws|az|gcloud|kubectl|helm)\b'),
    'pkg': re.compile(r'\b(apt(-get)?|yum|dnf|zypper|apk)\b'),
    'system': re.compile(r'\b(systemctl|service)\b'),
}

PCRE_REGEX = re.compile(r'(\(\?[:=!<])|\\\d')  # lookarounds or backrefs signal complexity

@dataclass
class SizeFlow:
    loc: int
    branching: int
    nesting: int
    score: int

@dataclass
class ExternalCmds:
    unique_external: int
    pipes: int
    gnuish: int
    score: int

@dataclass
class DSL:
    sed_class: int  # 0 none, 1 simple, 2 medium, 3 complex
    awk_class: int  # 0 none, 1 simple, 2 medium, 3 complex
    regex_r: int    # 0 basic/extended, 1 PCRE/backrefs/lookarounds (we map to 0/1/2 below)
    score: int

@dataclass
class Env:
    param_exp: int
    sourcing: int
    arrays_indirect: int
    env_ref_volume: int
    score: int

@dataclass
class Bashisms:
    points: int

@dataclass
class Concurrency:
    points: int

@dataclass
class IOFD:
    points: int

@dataclass
class ExternalSystems:
    points: int

@dataclass
class Risks:
    dynamic_eval_indirection: int
    error_semantics: int
    locale_ifs: int
    nondeterminism: int
    cross_file: int
    score: int

@dataclass
class ScoreBreakdown:
    size_flow: SizeFlow
    external_cmds: ExternalCmds
    dsl: DSL
    env: Env
    bashisms: Bashisms
    concurrency: Concurrency
    io_fd: IOFD
    external_systems: ExternalSystems
    risks: Risks
    core_score: int
    total: int
    tier: str

def read_text(path: str) -> str:
    with open(path, 'r', encoding='utf-8', errors='ignore') as f:
        return f.read()

def strip_heredocs(text: str) -> Tuple[str, int]:
    # Return text with heredoc bodies blanked, and count
    lines = text.splitlines()
    out = []
    i = 0
    heredoc_count = 0
    heredoc_re = re.compile(r'<<-?\s*(["\']?)([A-Za-z0-9_]+)\1')
    while i < len(lines):
        line = lines[i]
        m = heredoc_re.search(line)
        if not m:
            out.append(line)
            i += 1
            continue
        terminator = m.group(2)
        strip_tabs = line.find('<<-') != -1
        heredoc_count += 1
        out.append(re.sub(r'<<-?\s*(["\']?)'+re.escape(terminator)+r'\1.*', f'<< {terminator}', line))
        i += 1
        # consume until terminator on its own line (allow leading tabs if <<-)
        while i < len(lines):
            l = lines[i]
            test = l.lstrip('\t') if strip_tabs else l
            if test.strip() == terminator:
                out.append(terminator)  # keep terminator marker
                i += 1
                break
            else:
                out.append('')  # blank body
                i += 1
    return '\n'.join(out), heredoc_count

def strip_comments(text: str) -> str:
    # Remove comments that are not in strings. Simple heuristic: split by lines, track quotes per line.
    out = []
    for line in text.splitlines():
        s = []
        i, n = 0, len(line)
        in_s = in_d = in_backtick = False
        while i < n:
            ch = line[i]
            if ch == "'" and not in_d and not in_backtick:
                in_s = not in_s
                s.append(' ')
            elif ch == '"' and not in_s and not in_backtick:
                in_d = not in_d
                s.append(' ')
            elif ch == '`' and not in_s and not in_d:
                in_backtick = not in_backtick
                s.append(' ')
            elif ch == '#' and not in_s and not in_d and not in_backtick:
                break  # comment starts
            else:
                s.append(ch if not (in_s or in_d or in_backtick) else ' ')
            i += 1
        out.append(''.join(s))
    return '\n'.join(out)

def strip_strings(text: str) -> str:
    # Remove contents of single/double/backtick strings; keep structure
    out = []
    for line in text.splitlines():
        s = []
        i, n = 0, len(line)
        in_s = in_d = in_backtick = False
        while i < n:
            ch = line[i]
            if ch == "'" and not in_d and not in_backtick:
                in_s = not in_s
                s.append(' ')
            elif ch == '"' and not in_s and not in_backtick:
                in_d = not in_d
                s.append(' ')
            elif ch == '`' and not in_s and not in_d:
                in_backtick = not in_backtick
                s.append(' ')
            else:
                s.append(' ' if (in_s or in_d or in_backtick) else ch)
            i += 1
        out.append(''.join(s))
    return '\n'.join(out)

def count_loc(text: str) -> int:
    loc = 0
    for line in text.splitlines():
        stripped = line.strip()
        if not stripped:
            continue
        if stripped.startswith('#'):
            continue
        loc += 1
    return loc

def count_branching_and_logical(sanitized: str) -> Tuple[int, int]:
    # branching tokens + &&/||
    branching = 0
    branching += len(re.findall(r'\b(if|elif|for|while|until|case)\b', sanitized))
    # count case arms: pattern) is a crude proxy
    branching += len(re.findall(r'^[ \t]*[^#\n].*\)[ \t]*(;|#|$)', sanitized, flags=re.MULTILINE))
    logical = len(re.findall(r'(^|[^|])\|\|', sanitized)) + len(re.findall(r'&&', sanitized))
    return branching + logical, logical

def estimate_nesting(sanitized: str) -> int:
    # heuristic nesting depth counter
    tokens = re.findall(r'\b(if|fi|do|done|case|esac|while|until|for)\b|[{()}]|\[\[|\]\]|\(\(|\)\)', sanitized)
    depth = 0
    maxd = 0
    for t in tokens:
        tok = ''.join(t)
        if tok in ('if', 'do', 'case', 'while', 'until', 'for', '{', '(', '[[', '(('):
            depth += 1
            maxd = max(maxd, depth)
        elif tok in ('fi', 'done', 'esac', '}', ')', ']]', '))'):
            depth = max(0, depth - 1)
    return maxd

ASSIGN_RE = re.compile(r'^[A-Za-z_][A-Za-z0-9_]*\+?=')

def split_simple_commands(sanitized: str) -> List[str]:
    # Split by command separators ;, |, &&, ||, \n. Ignore within parenthesis/braces heuristically by depth.
    parts = []
    current = []
    depth = 0
    for line in sanitized.splitlines():
        i = 0
        while i < len(line):
            ch = line[i]
            nxt = line[i+1] if i+1 < len(line) else ''
            if ch in '({':
                depth += 1
                current.append(ch)
                i += 1
                continue
            if ch in ')}' and depth > 0:
                depth -= 1
                current.append(ch)
                i += 1
                continue
            # separators only at top depth
            if depth == 0 and ch == ';':
                parts.append(''.join(current).strip())
                current = []
                i += 1
                continue
            if depth == 0 and ch == '|' and nxt != '|':
                parts.append(''.join(current).strip())
                current = []
                i += 1
                continue
            if depth == 0 and ch == '&' and nxt == '&':
                parts.append(''.join(current).strip())
                current = []
                i += 2
                continue
            if depth == 0 and ch == '|' and nxt == '|':
                parts.append(''.join(current).strip())
                current = []
                i += 2
                continue
            current.append(ch)
            i += 1
        parts.append(''.join(current).strip())
        current = []
    return [p for p in parts if p]

FUNC_DEF_RE = re.compile(r'^\s*([A-Za-z_][A-Za-z0-9_]*)\s*\(\s*\)\s*\{')

def detect_function_defs(text: str) -> Set[str]:
    names = set()
    for m in FUNC_DEF_RE.finditer(text):
        names.add(m.group(1))
    # function keyword form
    for m in re.finditer(r'\bfunction\s+([A-Za-z_][A-Za-z0-9_]*)\s*\{', text):
        names.add(m.group(1))
    return names

def first_command_word(cmd: str) -> Optional[str]:
    # skip leading assignments and redirections
    words = [w for w in re.split(r'\s+', cmd) if w]
    i = 0
    while i < len(words):
        w = words[i]
        if ASSIGN_RE.match(w) or re.match(r'^\d?>&?\d?$|^<<?-?$', w) or w in ('time',):
            i += 1
            continue
        return w
    return None

def is_external(cmd: str, functions: Set[str]) -> bool:
    if not cmd:
        return False
    if '/' in cmd:
        return True  # path => external
    low = cmd.lower()
    if low in BUILTINS or low in functions or low in ('[', '[[', ']]', '((', '))'):
        return False
    return True

def count_pipes(sanitized: str) -> int:
    total = sanitized.count('|')
    disj = sanitized.count('||')
    return max(0, total - 2*disj)  # '||' counted twice above

def detect_gnuish(text: str) -> int:
    score = 0
    seen = set()
    for name, rgx in GNUISH_OPTIONS.items():
        if rgx.search(text):
            seen.add(name)
    if not seen:
        return 0
    return 1 if len(seen) <= 2 else 2

def classify_sed(text: str) -> int:
    # 0 none, 1 simple s/// one-liners, 2 medium (-e/-f/addresses/-E), 3 complex (H,h,G,g,x, labels, N,D,P)
    if not re.search(r'\bsed\b', text):
        return 0
    hits = re.findall(r'\bsed\b[^\n]*', text)
    complex_ops = re.compile(r'(?<!\\)\b[HhGgx]|(?<!\\)\b[NDPT]|(^|[^\\]):|(?<!\\)\b[bt]\b')
    med_ops = re.compile(r'\s-(e|f|E|r|i)\b|/\s*[^/]+/|^[0-9,]+[p,d]')
    simple_sub = re.compile(r'\bsed\b[^\n]*\bs?/(.*)/(.*)/')
    has_complex = any(complex_ops.search(h) for h in hits)
    if has_complex:
        return 3
    has_med = any(med_ops.search(h) for h in hits)
    if has_med:
        return 2
    has_simple = any(simple_sub.search(h) for h in hits)
    return 1 if has_simple else 2  # default to medium if ambiguous sed present

def classify_awk(text: str) -> int:
    if not re.search(r'\bawk\b', text):
        return 0
    lines = re.findall(r'\bawk\b[^\n]*', text)
    simple = False
    medium = False
    complex_ = False
    for l in lines:
        if re.search(r'\b-F\b', l) or re.search(r'\bprint\b', l):
            simple = True
        if re.search(r'\b(for|while|if)\b', l) or re.search(r'\b[A-Za-z_][A-Za-z0-9_]*\[[^\]]+\]', l) or re.search(r'\bfunction\b', l):
            medium = True
        if re.search(r'\b(PROCINFO|FPAT|RS=|patsplit|mktime|strftime)\b', l):
            complex_ = True
    return 3 if complex_ else 2 if medium else 1

def detect_regex_complexity(text: str) -> int:
    # 0/1/2 score contribution: 0 basic, 1 extended, 2 PCRE/backrefs/lookarounds
    pcre = re.search(r'\bgrep\b[^\n]*\s-(?:[^-\s]*P)\b', text) or PCRE_REGEX.search(text)
    if pcre:
        return 2
    extended = re.search(r'\bgrep\b[^\n]*\s-(?:[^-\s]*E)\b', text) or re.search(r'\bsed\b[^\n]*\s-(?:E|r)\b', text)
    return 1 if extended else 0

def detect_param_expansion(text: str) -> int:
    # count + classify
    exps = re.findall(r'\$\{[^}]+\}', text)
    if not exps:
        return 0
    count = len(exps)
    heavy = 0
    for e in exps:
        if any(op in e for op in (':-', ':=', ':?', ':+', '#', '##', '%', '%%', '//', ':', '^', ',', '~', '!',)):
            heavy += 1
    if count <= 5 and heavy <= 2:
        return 1
    if count <= 20:
        return 3
    return 5  # heavy

def detect_sourcing(text: str) -> int:
    static = len(re.findall(r'(^|\s)(source|\.)\s+([./A-Za-z0-9_\-]+)', text))
    dynamic = len(re.findall(r'(^|\s)(source|\.)\s+[^;\n#]*[\$\(`]', text))
    if static == 0 and dynamic == 0:
        return 0
    if dynamic > 0 or static > 5:
        return 3
    if static >= 3:
        return 2
    return 1

def detect_arrays_indirection(text: str) -> int:
    points = 0
    if re.search(r'\bdeclare\s+-a\b|\b[A-Za-z_][A-Za-z0-9_]*\s*\(\s*.*\s*\)', text):
        points = max(points, 1)
    if re.search(r'\bdeclare\s+-A\b|\$\{![^}]+\}', text):
        points = max(points, 2)
    if re.search(r'\bdeclare\s+-n\b', text):
        points = max(points, 2)
    return points

def count_env_refs(text: str) -> int:
    count1 = len(re.findall(r'(?<!\\)\$\{[^}]+\}', text))
    count2 = len(re.findall(r'(?<!\\)\$[A-Za-z_][A-Za-z0-9_]*', text))
    return count1 + count2

def detect_bashisms(text: str) -> int:
    points = 0
    if re.search(r'\[\[.*=~.*\]\]', text, flags=re.DOTALL):
        points += 2
    if re.search(r'<\(|>\(', text):
        points += 3
    if '<<<' in text:
        points += 1
    # extglob via shopt or patterns
    if re.search(r'\bshopt\b[^\n]*\bextglob\b', text) or re.search(r'[\s/][?+*@!]\([^)]+\)', text):
        points += 2
    shopt_toggles = len(re.findall(r'\bshopt\b[^\n]*(nullglob|globstar|lastpipe)', text))
    points += min(2, shopt_toggles)
    if re.search(r'\b(mapfile|readarray)\b', text):
        points += 2
    if re.search(r'\bdeclare\s+-n\b', text):
        points += 2
    if re.search(r'\bcoproc\b', text):
        points += 3
    if re.search(r'\bselect\b', text):
        points += 1
    return min(points, 10)

def detect_concurrency(text: str, sanitized: str) -> int:
    points = 0
    bg = len(re.findall(r'(?m)&\s*(#.*)?$', sanitized))
    if bg > 0:
        points += 1
        if bg > 2:
            points = max(points, 2)
    if re.search(r'\b(wait|jobs|kill)\b', text):
        points += 1
    if re.search(r'\bxargs\b[^\n]*\s-.\bP\b', text) or re.search(r'\bparallel\b', text):
        points += 2
    return min(points, 4)

def detect_io_fd(text: str) -> int:
    points = 0
    heredocs = 1 if re.search(r'<<-?', text) else 0
    if heredocs:
        points += 1
        if len(re.findall(r'<<-?', text)) > 1:
            points = max(points, 2)
    if re.search(r'\bexec\s+[0-9]?>', text) or re.search(r'[0-9]>&[0-9]', text) or re.search(r'\bread\b[^\n]*\s-u\s*[0-9]', text) or re.search(r'\s<>', text):
        points += 2
    return min(points, 3)

def detect_external_systems(text: str) -> int:
    cats = 0
    for _, rgx in EXTERNAL_SYSTEMS_PATTERNS.items():
        if rgx.search(text):
            cats += 1
    interactive = 1 if re.search(r'\bsudo\b[^\n]*\s-S\b', text) else 0
    if cats == 0:
        return 0
    return min(3, (1 if cats == 1 else 2) + interactive)

def detect_risks(text: str, sanitized: str, dsl_score: int) -> Risks:
    # A) Dynamic eval/indirection
    A = 0
    evals = len(re.findall(r'\beval\b', text))
    if evals >= 3:
        A += 6
    elif evals > 0:
        A += 4
    if re.search(r'(^|\s)(source|\.)\s+[^;\n#]*[\$\(`]', text):
        A += 2
    if re.search(r'\$\{![^}]+\}|\bdeclare\s+-n\b', text):
        A += 2
    A = min(A, 8)
    # B) Error-handling semantics
    B = 0
    if re.search(r'\bset\b[^\n]*(?:\s+-[^\n]*[eu]|-o\s+(errexit|nounset|pipefail))', text):
        B += 1
    if re.search(r'\bPIPESTATUS\b', text) or re.search(r'(\|\||&&)', sanitized):
        B += 2
    if re.search(r'\btrap\b[^\n]*\bERR\b', text):
        B += 1
    B = min(B, 4)
    # C) Locale/IFS
    C = 0
    if re.search(r'\bIFS\s*=', text):
        C += 2
    if dsl_score >= 6 and not re.search(r'\bLC_ALL\s*=\s*C\b', text):
        C += 1
    C = min(C, 3)
    # D) Nondeterminism
    D = 0
    if re.search(r'\b(sleep|timeout|flock)\b', text):
        D += 1
    if re.search(r'\btrap\b[^\n]*\b(SIG[A-Z0-9]+|USR1|USR2|CHLD)\b', text):
        D += 2
    D = min(D, 3)
    # E) Cross-file coupling
    E = 0
    execs = len(re.findall(r'(^|\s)(\./[^\s;]+|bash\s+\./[^\s;]+|sh\s+\./[^\s;]+)', text))
    if execs >= 2:
        E = 2
    elif execs == 1:
        E = 1
    return Risks(A, B, C, D, E, A + B + C + D + E)

def map_size_flow(loc: int, branching: int, nesting: int) -> int:
    loc_score = 0 if loc <= 100 else 2 if loc <= 250 else 4 if loc <= 500 else 6
    br_score = 0 if branching <= 10 else 2 if branching <= 25 else 4 if branching <= 50 else 6
    nest_score = 0 if nesting <= 2 else 2 if nesting <= 4 else 3 if nesting <= 6 else 4
    return loc_score + br_score + nest_score  # max 16

def map_external_cmds(U: int, P: int, G: int) -> int:
    u_score = 0 if U <= 5 else 4 if U <= 10 else 8 if U <= 20 else 10
    p_score = 0 if P <= 5 else 2 if P <= 15 else 4 if P <= 40 else 6
    g_score = G  # already 0/1/2
    return u_score + p_score + g_score  # max 18

def map_dsl(sed_cls: int, awk_cls: int, regex_r: int) -> int:
    sed_score = [0, 2, 4, 6][sed_cls]
    awk_score = [0, 2, 4, 6][awk_cls]
    r_score = 0 if regex_r == 0 else 1 if regex_r == 1 else 2
    return sed_score + awk_score + r_score  # max 14

def map_env(param_exp: int, sourcing: int, arrays_indirect: int, env_ref_volume: int) -> int:
    env_score = 0
    env_score += param_exp  # 0/1/3/5 already mapped inside
    env_score += sourcing    # 0..3
    env_score += arrays_indirect  # 0..2
    # volume E: 0/1/2
    env_score += 0 if env_ref_volume <= 20 else 1 if env_ref_volume <= 60 else 2
    return env_score  # max 12

def tier_from_total(total: int) -> str:
    if total < 20: return "trivial"
    if total < 40: return "simple"
    if total < 60: return "moderate"
    if total < 80: return "hard"
    return "very hard"

def score_script_text(text: str, path: str = "<mem>") -> ScoreBreakdown:
    # preserve original for DSL/regex; sanitize for structure counts
    text_no_heredoc, heredoc_count = strip_heredocs(text)
    no_comments = strip_comments(text_no_heredoc)
    sanitized = strip_strings(no_comments)
    loc = count_loc(no_comments)
    branching_plus_logic, _ = count_branching_and_logical(sanitized)
    nesting = estimate_nesting(sanitized)

    # commands
    functions = detect_function_defs(text)
    cmds = split_simple_commands(sanitized)
    first_words = [first_command_word(c) for c in cmds]
    external_cmds_set: Set[str] = set()
    for w in first_words:
        if w and is_external(w, functions):
            external_cmds_set.add(w)
    U = len(external_cmds_set)
    P = count_pipes(sanitized)
    G = detect_gnuish(text)

    sed_cls = classify_sed(text)
    awk_cls = classify_awk(text)
    regex_r = detect_regex_complexity(text)

    param_exp = detect_param_expansion(text)
    sourcing = detect_sourcing(text)
    arrays_indirect = detect_arrays_indirection(text)
    env_refs = count_env_refs(text)

    bashism_points = detect_bashisms(text)
    concurrency_points = detect_concurrency(text, sanitized)
    io_fd_points = detect_io_fd(text)
    ext_systems_points = detect_external_systems(text)

    size_flow_score = map_size_flow(loc, branching_plus_logic, nesting)
    external_cmds_score = map_external_cmds(U, P, G)
    dsl_score = map_dsl(sed_cls, awk_cls, regex_r)
    env_score = map_env(param_exp, sourcing, arrays_indirect, env_refs)

    core_components = [
        size_flow_score, external_cmds_score, dsl_score,
        env_score, bashism_points, concurrency_points, io_fd_points, ext_systems_points
    ]
    core_score = sum(core_components)
    risks = detect_risks(text, sanitized, dsl_score)
    total = min(100, core_score + risks.score)

    return ScoreBreakdown(
        size_flow=SizeFlow(loc, branching_plus_logic, nesting, size_flow_score),
        external_cmds=ExternalCmds(U, P, G, external_cmds_score),
        dsl=DSL(sed_cls, awk_cls, regex_r, dsl_score),
        env=Env(param_exp, sourcing, arrays_indirect, env_refs, env_score),
        bashisms=Bashisms(bashism_points),
        concurrency=Concurrency(concurrency_points),
        io_fd=IOFD(io_fd_points),
        external_systems=ExternalSystems(ext_systems_points),
        risks=risks,
        core_score=core_score,
        total=total,
        tier=tier_from_total(total),
    )

def score_path(path: str) -> Dict:
    text = read_text(path)
    result = score_script_text(text, path)
    d = asdict(result)
    d['path'] = path
    return d

def main():
    ap = argparse.ArgumentParser(description="Bash→Python porting difficulty scorer")
    ap.add_argument("paths", nargs="+", help="Script files or directories")
    ap.add_argument("--json", action="store_true", help="Output JSON lines")
    ap.add_argument("--summary", action="store_true", help="Print concise summary")
    args = ap.parse_args()

    files = []
    for p in args.paths:
        if os.path.isdir(p):
            for root, _, fnames in os.walk(p):
                for f in fnames:
                    if f.endswith((".sh", "")):
                        files.append(os.path.join(root, f))
        else:
            files.append(p)

    results = [score_path(f) for f in files]
    if args.json:
        for r in results:
            print(json.dumps(r, indent=2))
    else:
        for r in results:
            if args.summary:
                print(f"{r['path']}: total={r['total']} tier={r['tier']} core={r['core_score']} risk={r['risks']['score']}")
            else:
                print(json.dumps(r, indent=2))

if __name__ == "__main__":
    main()
```

How to use
- Save as scorer.py.
- Run:
  - python3 scorer.py path/to/script.sh --summary
  - python3 scorer.py ./scripts --json > scores.json
- Output includes:
  - total (0–100), tier, core_score, risks.score, and per-category subscores with raw counts for explainability.

Notes, assumptions, and upgrades
- The heuristics are conservative and designed to avoid obvious false positives (string/comment stripping).
- sed/awk classification is approximate when scripts are multi-line or passed via -f files. For high accuracy:
  - Parse argument vectors with a shell AST (tree-sitter-bash) so you can capture sed/awk program bodies even when quoted/continued.
- Unique external commands U:
  - Heuristic skips builtins and function names; still may misclassify shell functions loaded via source. An optional step is to pre-load sourced files (static paths only) and add their function names to the set.
- Locale/IFS risk:
  - Currently only checks presence of IFS= and lack of LC_ALL=C when DSL is heavy.
- Cross-file coupling:
  - Only finds obvious ./foo.sh or bash ./foo.sh. Can be extended to detect exec of sibling scripts by path joins like "$(dirname "$0")/foo.sh".
- Optional parser integration:
  - If you want deeper accuracy, I can wire this to tree-sitter-bash with Python bindings and replace most of the regex splitting with actual AST node counts.

Calibration plan (quick)
- Run on a known set (10–20 scripts you’ve already ported).
- Compare total to observed effort (hours/story points).
- Adjust threshold breakpoints (LOC, branching buckets, DSL class mappings) in one place and lock via versioned config.
- Keep the per-category breakdown—this is gold for planning which hotspots need decomposition prior to porting.


  </div>
  <div style="border-left: 1px solid #ccc; width: 45%; padding-left: 10px;">
## Gem 2.5

### Guiding Philosophy

Our goal is to create a numerical score that represents the *effort* required for conversion, not just the script's complexity in a vacuum. The core principle is to differentiate between:

1.  **Direct Translation:** Tasks that have a near one-to-one mapping in Python (e.g., `cp file1 file2` -> `shutil.copy(file1, file2)`). These are low-effort.
2.  **Logic Re-implementation:** Tasks where the shell command/idiom has no direct Python equivalent, requiring the engineer to re-implement the logic from scratch (e.g., a complex `sed` script becomes a Python function with string manipulation or regex). These are medium-effort.
3.  **Paradigm Shift:** Tasks where the fundamental shell-based approach (e.g., long pipe chains, `find | xargs`) is inefficient or un-pythonic, requiring a complete redesign using Python's strengths (e.g., `os.walk`, generators, data structures). These are high-effort.

### The Scoring Formula

The final difficulty score for a script will be a weighted sum of various metrics:

`Total Score = (Base Score) + Σ(Metric Count * Weight)`

The **Base Score** can be a function of the file size or line count to provide a starting point. For instance, `Base Score = Lines of Code / 10`.

---

### Weighting System Breakdown

Here are the categories, specific metrics, suggested weights, and the rationale behind them. The weights are on a scale of 1 (trivial) to 10 (very complex).

#### Category 1: Intrinsic Script Complexity (The "Bash" part)

These metrics measure the complexity of the shell scripting logic itself, independent of the external tools it calls.

| Metric                        | Detection Method                               | Weight | Rationale                                                                                                                                                             |
| ----------------------------- | ---------------------------------------------- | ------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Lines of Code (LOC)**       | `wc -l` (ignoring comments/blanks)             | **N/A**| Used for the **Base Score**. It's a foundational, albeit crude, measure of size. A 1000-line script is almost always more work than a 10-line one.                        |
| **Function Definitions**      | `grep -cE '^[[:space:]]*\w+\(\)'`              | **2**  | Each function is a unit of work that needs to be converted, tested, and potentially refactored into a class method or standalone Python function.                  |
| **Control Flow Blocks**       | Count `if`, `case`, `for`, `while` statements  | **3**  | Represents the core logic. While Python has equivalents, translating the conditions (e.g., `[[ -f $file ]]`) and logic requires careful work. `case` statements can be clunky to convert. |
| **Control Flow Nesting Depth**| Static analysis of `if/for/while` nesting      | **+1 / level** | Nested logic is exponentially harder to read, understand, and debug. A score modifier for depth > 2 is critical.                                                          |
| **Sourcing Other Scripts**    | `grep -cE '^\.|\bsource\b'`                     | **8**  | High risk. This introduces hidden dependencies and shared state. The converter must now understand the context from *another* file, which may also need conversion. |
| **Advanced Bash Features**    | `grep -cE 'coproc|select|trap'`                | **9**  | These indicate sophisticated process control or signal handling. Replicating `trap` logic for cleanup requires careful use of `try...finally` or `atexit` in Python. |

#### Category 2: External Command Invocation (The "Tooling" part)

This is the heart of the problem. We'll categorize commands by the effort required to replace them.

| Metric (Command Family)       | Detection Method                               | Weight | Rationale (Effort Type)                                                                                                                                                       |
| ----------------------------- | ---------------------------------------------- | ------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Simple/Direct Mapping**     | `grep -cE '\b(ls|cat|echo|cp|mv|rm|mkdir|date|sleep|pwd|touch)\b'` | **1**  | **Direct Translation.** These have obvious, one-line equivalents in Python's standard library (`os`, `shutil`, `time`).                                              |
| **Data Manipulation (Simple)**| `grep -cE '\b(sort|uniq|wc|head|tail|tr|cut)\b'` | **4**  | **Logic Re-implementation.** Python can do all this, but it's not a single command. `cut -d',' -f2` becomes file reading, looping, splitting, and indexing.     |
| **Pattern Matching**          | `grep -cE '\bgrep\b'`                           | **3-6**| **Logic Re-implementation.** A simple `grep "pattern" file` is a 3. A complex `grep -oP '[...]'` with lookarounds is a 6. The weight should scale with regex complexity. |
| **Stream Editing**            | `grep -cE '\bsed\b'`                            | **5-9**| **Paradigm Shift.** A simple `sed 's/foo/bar/'` is a 5. A multi-command `sed` script using the hold space is a 9. It's a mini-program that must be re-engineered in Python. |
| **Text Processing Language**  | `grep -cE '\bawk\b'`                            | **6-10**| **Paradigm Shift.** The motherlode of complexity. `awk` is a complete language. Even a simple `awk '{print $1}'` requires re-implementation (a 6). A multi-line `awk` script is a full-blown program conversion (a 10). |
| **File System Traversal**     | `grep -cE '\bfind\b'`                           | **7**  | **Paradigm Shift.** `find` has a massive number of predicates. Translating a `find` command is not about `subprocess`; it's about re-writing it with `os.walk` and Python logic. |
| **Process Pipelining**        | `grep -cE '\bxargs\b'`                          | **8**  | **Paradigm Shift.** Often used with `find`, `xargs` implies batch processing on a stream of inputs. This requires a completely different approach in Python, possibly using `multiprocessing`. |
| **Remote/Archive Operations** | `grep -cE '\b(ssh|scp|rsync|tar|gzip)\b'`        | **5**  | **Logic Re-implementation.** These often become calls to libraries like `paramiko` or `fabric` (for ssh) or `tarfile`/`gzip` (for archives). The logic is different, but libraries exist. |


#### Category 3: Data Flow & I/O (The "Plumbing" part)

This measures how data moves through the script, which is fundamentally different between shell and Python.

| Metric                  | Detection Method                               | Weight | Rationale                                                                                                                                                                   |
| ----------------------- | ---------------------------------------------- | ------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Pipes**               | Count `|` characters outside of quotes/`$(...)` | **5**  | **Paradigm Shift.** Each pipe in a chain (`cmd1 | cmd2 | cmd3`) adds significant complexity. This is the essence of shell scripting and must be completely re-thought in Python, usually by merging all the logic into a single Python process. |
| **Redirections**        | Count `>` `>>` `<` `2>&1` etc.                  | **2**  | **Logic Re-implementation.** Requires careful handling of file descriptors and `subprocess` `stdout`/`stderr` arguments in Python. It's not hard, but it's meticulous.         |
| **Process Substitution**| `grep -cE '<(\(|\)('`                            | **9**  | **Paradigm Shift.** This is an advanced feature that is very difficult to replicate. It requires using named pipes (`os.mkfifo`) or temporary files and managing concurrent processes. |
| **Here Documents**      | `grep -cE '<<'`                                | **3**  | **Logic Re-implementation.** Usually straightforward to convert to a multi-line string in Python, but can be complex if it contains command substitutions.                     |

#### Category 4: Environment & Configuration (The "State" part)

This category addresses the script's reliance on its external environment, a major source of hidden complexity.

| Metric                              | Detection Method                               | Weight | Rationale                                                                                                                                                                |
| ----------------------------------- | ---------------------------------------------- | ------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Unique Environment Vars Used**    | `grep -oE '\$[A-Za-z0-9_]+' \| sort -u \| wc -l` | **2**  | Each variable is a piece of external state that the new Python script must ingest, probably via `os.environ`, a config file, or command-line arguments (`argparse`).  |
| **Per-Job Environment File Sourcing** | Grep for known `source env_file` patterns.     | **7**  | High risk. This makes the script's behavior non-deterministic without knowing *which* env file was used. The Python solution needs a robust configuration management strategy. |
| **Advanced Parameter Expansions**   | `grep -cE '\$\{[^}]*[:-?=%#]'`                  | **4**  | **Logic Re-implementation.** ` ${VAR:-default}` or `${VAR#prefix}` is embedded logic. Each instance needs to be replaced with Python code (e.g., `os.getenv('VAR', 'default')`, `var.lstrip('prefix')`). |
| **`export` Command Usage**          | `grep -cE '^\s*export\b'`                      | **3**  | Indicates the script is modifying the environment for subprocesses. This state management needs to be tracked and replicated if child processes are still required.        |

### Example Walkthrough

Let's score a small, hypothetical script:

```bash
#!/bin/bash
# process_logs.sh

source /etc/app/default.env
source $JOB_ENV_FILE # Per-job settings

LOG_DIR=${1:-/var/log/app}
PATTERN=$(grep -i 'error' $REFERENCE_FILE | head -n 1)

find $LOG_DIR -name "*.log" -mtime -1 | \
  xargs grep -l "$PATTERN" | \
  while read -r file; do
    echo "Processing $file"
    sed -i.bak 's/CRITICAL/FATAL/g' "$file"
  done
```

**Scoring Breakdown:**

1.  **Base Score:** ~12 lines -> **Base Score ≈ 1**
2.  **Category 1: Intrinsic**
    *   `while` loop: 1 * 3 = **3**
3.  **Category 2: External Commands**
    *   `grep`: 2 instances * 4 (avg weight) = **8**
    *   `head`: 1 instance * 4 = **4**
    *   `find`: 1 instance * 7 = **7**
    *   `xargs`: 1 instance * 8 = **8**
    *   `sed`: 1 instance * 6 (fairly simple) = **6**
    *   `echo`: 1 instance * 1 = **1**
4.  **Category 3: Data Flow**
    *   Pipes: 2 * 5 = **10**
5.  **Category 4: Environment**
    *   `source`: 2 instances * 8 (one is a known high-risk pattern) = **16**
    *   Advanced Parameter Expansion (`${1:-...}`): 1 * 4 = **4**
    *   Unique Env Vars (`$JOB_ENV_FILE`, `$REFERENCE_FILE`, `$1`): 3 * 2 = **6**

**Total Score:** 1 + 3 + (8+4+7+8+6+1) + 10 + (16+4+6) = **74**

This score, compared to a script that just copies a few files (which might score a 5), immediately flags it as a high-effort conversion task involving paradigm shifts (`find | xargs`), complex environment dependencies, and multiple logic re-implementations.

### Next Steps for Automation

The "Detection Method" column is key for the next phase. The automated tool will:
1.  Parse each script.
2.  Run these `grep` or more sophisticated AST (Abstract Syntax Tree) parsing commands to get counts for each metric.
3.  Apply the weights and sum them up to produce the final score.
4.  The weights themselves should be configurable, as we may find after converting the first 10 scripts that `awk` is even harder than we thought, and we can tune the model accordingly.
 
### P2
Excellent. Let's build upon that foundation. The weighting system provides the "what" and the "why." Now we need to focus on the "how"—how to implement this system, integrate it into the project workflow, and handle the inevitable nuances.

This next phase covers the implementation of the analysis tool, the project management strategy derived from its output, and the human factors that an automated tool can't capture.

---

### Phase 2: Implementation Strategy & Project Integration

#### 1. Building the Automated Analyzer Tool

The weighting system is only as good as the tool that implements it. This tool, let's call it `script_analyzer.py`, will be the engine of our estimation process.

**Technology Stack:**
*   **Language:** Python, naturally. It's the target language, and its text processing and regex capabilities are first-class.
*   **Parsing Strategy - A Hybrid Approach:**
    *   **Regex-based (Initial Pass):** For simple token counting (`grep`, `sed`, `|`, `>`), Python's `re` module is sufficient, fast, and easy to implement. This will cover 80% of our metrics.
    *   **AST-based (Advanced Analysis):** For complex metrics like nesting depth, function boundaries, and distinguishing pipes from logical ORs, a simple regex is brittle. We should use a proper shell script parser. A library like `tree-sitter` with a grammar for Bash is an industry-standard choice. This elevates the tool from a simple "counter" to a true static analyzer.
*   **Input:** The tool should accept a list of script paths or a directory to scan.
*   **Output:** The output must be structured and machine-readable. JSON is the ideal format.

**Example JSON Output for a Script:**

```json
{
  "script_path": "./scripts/process_logs.sh",
  "total_score": 74,
  "metrics": {
    "base_score": 1.2,
    "lines_of_code": 12,
    "control_flow_blocks": 1,
    "command_grep": 2,
    "command_head": 1,
    "command_find": 1,
    "command_xargs": 1,
    "command_sed": 1,
    "command_echo": 1,
    "flow_pipes": 2,
    "env_sourcing": 2,
    "env_param_expansion": 1,
    "env_vars_unique": 3
  },
  "flags": [
    "HIGH_RISK_XARGS",
    "HIGH_RISK_FIND",
    "ENV_DEPENDENCY_JOB_FILE"
  ]
}
```
Notice the addition of `flags`. These are human-readable tags triggered by high-weight metrics, making reports easier to scan.

#### 2. Calibrating the Weights - The Feedback Loop

No weighting system is perfect on day one. We must treat it as a predictive model that needs to be trained.

**Calibration Phase:**
1.  **Initial Scan:** Run the analyzer on all scripts to get a baseline score distribution.
2.  **Select a Pilot Batch:** Choose 5-10 scripts with a diverse range of scores (a few low, a few medium, a couple high).
3.  **Convert and Time:** Assign these to experienced engineers and have them *meticulously* track the actual time-to-completion (including understanding, coding, testing, and documentation).
4.  **Analyze the Delta:** Compare the predicted scores to the actual effort.
    *   *Did that `awk` script take twice as long as we thought?* -> Increase the `awk` weight.
    *   *Was converting all those `cut` commands surprisingly trivial?* -> Decrease the `cut` weight.
5.  **Adjust and Repeat:** Refine the weights in the analyzer's configuration. After the next batch of conversions, re-evaluate. After 2-3 cycles, the model will become remarkably accurate.

#### 3. Integrating Scores into the Project Workflow

The scores are not just numbers; they are actionable project management tools.

**A. T-Shirt Sizing & Task Bucketing:**
Translate raw scores into familiar "T-shirt sizes" to make planning conversations easier.

*   **Score 1-10 (S - Small):** Trivial conversion. Likely a 1:1 mapping. Can be batched together. Good for new team members.
*   **Score 11-30 (M - Medium):** Requires some logic re-implementation. Standard developer task.
*   **Score 31-70 (L - Large):** Involves a paradigm shift (`find|xargs`, complex `sed`). Requires a senior developer. Must include a dedicated design/approach discussion before coding.
*   **Score 71+ (XL - Extra Large / Epic):** Highly complex, multiple paradigm shifts, heavy dependencies. These are mini-projects. They require an architectural review, a detailed conversion plan, and possibly pair programming.

**B. Prioritization Strategy:**
The scores allow us to be strategic about the order of conversion.

*   **Quick Wins (Low-hanging fruit):** Convert all 'S' and 'M' scripts first. This builds momentum, clears out a large volume of scripts quickly, and allows the team to establish patterns and a shared Python utility library.
*   **De-risking (Tackle the Giants):** Prioritize a few 'XL' scripts early on. These often contain the core, complex business logic. Solving them proves the viability of the project, uncovers hidden architectural challenges, and prevents nasty surprises late in the timeline.
*   **Dependency-driven:** Use the `source` metric to map a dependency graph. Prioritize converting scripts that are dependencies for many other scripts.

**C. Velocity and Forecasting:**
Once calibrated, these scores become equivalent to "story points" in an Agile framework.

*   **Sprint Planning:** The team can commit to converting a certain number of "points" per sprint.
*   **Predictability:** After a few sprints, you can calculate the team's average velocity (e.g., "we convert ~150 points per sprint"). This allows you to forecast a realistic project completion date by dividing the total score of all remaining scripts by the team's velocity.

#### 4. The Human Element: What the Analyzer Can't See

An automated tool is a powerful assistant, not a replacement for engineering judgment. We must account for qualitative factors.

**A. The Business Logic Blind Spot:**
The analyzer can't distinguish between a script that archives a trivial log file and one that processes critical financial transactions.
*   **Action:** A manual review pass is required. A subject-matter expert (SME) or the original script author should add a "Criticality" score (e.g., Low, Medium, High, Business-Critical) to each script. This score acts as a multiplier on the final difficulty. A simple but business-critical script should be treated with the same care as a complex one.

**B. The "Undeclared" Dependencies:**
The script might rely on a specific version of a command-line tool, a custom binary in `/usr/local/bin`, or data in a hardcoded `/tmp` path.
*   **Action:** The conversion process for *every* script must include a "Dependency Discovery" step. The engineer is responsible for identifying and documenting these implicit dependencies. This information feeds into building a robust Python environment with proper package management.

**C. The Architectural Decision:**
The most important question is: **"Should we do a direct port, or should we re-architect?"**
*   A high-scoring script (`XL`) is often a symptom of a process that is poorly suited to a shell environment. A direct, line-by-line conversion would be a mistake, resulting in an un-pythonic, hard-to-maintain mess (`subprocess` hell).
*   **Action:** For any script scoring above a defined threshold (e.g., 70), a mandatory "Architectural Review" meeting must be held. The goal is not to discuss *how* to convert the script, but *if* it should be converted as-is. The outcome might be to replace the entire script with a call to a new microservice, a database query, or a message queue worker. The score from our tool becomes the trigger for this vital strategic conversation.

### P2


    </div>
</div>