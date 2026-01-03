

## Selective diff
```python
#!/usr/bin/env python3
"""
workdir_diff.py

Compare a clean repo directory against a messy work directory and report:
  - MODIFIED: present in both but content differs
  - ADDED:    only in work directory
  - REMOVED:  only in repo directory

Defaults:
  - Include only .py and .sh
  - Exclude common junk/backup/temp/compiled/caches and "dated" filenames

Typical use:
  1) Generate report + rsync filelist
  2) mv WORK WORK.old
  3) Copy clean repo to WORK
  4) rsync files from WORK.old back into WORK (only ADDED+MODIFIED)

Python: 3.11+
"""

from __future__ import annotations

import argparse
import fnmatch
import hashlib
import json
import os
import re
import sys
from dataclasses import dataclass
from pathlib import Path
from typing import Dict, Iterable, List, Optional, Sequence, Set, Tuple


# --------- Defaults you can edit ---------
DEFAULT_REPO_PATH = "/path/to/clean/repo"
DEFAULT_WORK_PATH = "/path/to/shared/workdir"

DEFAULT_INCLUDE_EXTS = {".py", ".sh"}

# Directories to skip entirely (both sides)
DEFAULT_EXCLUDE_DIR_GLOBS = [
    ".git",
    ".svn",
    ".hg",
    "__pycache__",
    ".mypy_cache",
    ".pytest_cache",
    ".ruff_cache",
    ".tox",
    ".venv",
    "venv",
    ".idea",
    ".vscode",
    "node_modules",
    "dist",
    "build",
    "target",
    ".gradle",
    ".terraform",
    ".terragrunt-cache",
    ".eggs",
    "*.egg-info",
]

# File globs to exclude (both sides)
DEFAULT_EXCLUDE_FILE_GLOBS = [
    "*.pyc",
    "*.pyo",
    "*.pyd",
    "*.so",
    "*.o",
    "*.a",
    "*.obj",
    "*.dll",
    "*.dylib",
    "*.class",
    "*.jar",
    "*.war",
    "*.ear",
    "*.iml",
    "*.ipr",
    "*.iws",
    "*.swp",
    "*.swo",
    "*.tmp",
    "*.temp",
    "*.bak",
    "*.old",
    "*.orig",
    "*.rej",
    "*~",
    ".*.swp",
    ".DS_Store",
    "Thumbs.db",
    "Desktop.ini",
    "#*#",
    "._*",
]

# Regexes to exclude "dated" or auto-generated filename patterns.
# Examples it will exclude:
#   foo_20240131.log, foo-2024-01-31.txt, dump_2024-01-31_113045.sql, report20240131.csv
DEFAULT_EXCLUDE_REGEXES = [
    # YYYY-MM-DD (optionally followed by time)
    r".*\b(20\d{2})[-_](0[1-9]|1[0-2])[-_](0[1-9]|[12]\d|3[01])\b.*",
    # YYYYMMDD
    r".*\b(20\d{2})(0[1-9]|1[0-2])(0[1-9]|[12]\d|3[01])\b.*",
    # timestamps like 2024-01-31_113045 or 20240131-113045
    r".*\b(20\d{2})[-_]?(0[1-9]|1[0-2])[-_]?(0[1-9]|[12]\d|3[01])[-_T ]?([01]\d|2[0-3])[:_-]?[0-5]\d([:_-]?[0-5]\d)?\b.*",
]

DEFAULT_HASH_ALGO = "sha256"
HASH_CHUNK_SIZE = 1024 * 1024  # 1 MiB


# --------- Data structures ---------
@dataclass(frozen=True)
class FileRec:
    rel: str
    abs_path: Path
    size: int


# --------- Helpers ---------
def _split_csvish(values: Optional[Sequence[str]]) -> List[str]:
    if not values:
        return []
    out: List[str] = []
    for v in values:
        if v is None:
            continue
        parts = re.split(r"[,\s]+", v.strip())
        out.extend([p for p in parts if p])
    return out


def normalize_exts(ext_args: Optional[Sequence[str]]) -> Set[str]:
    exts = set()
    for item in _split_csvish(ext_args):
        item = item.strip()
        if not item:
            continue
        if not item.startswith("."):
            item = "." + item
        exts.add(item.lower())
    return exts


def compile_regexes(patterns: Sequence[str]) -> List[re.Pattern]:
    compiled = []
    for p in patterns:
        compiled.append(re.compile(p))
    return compiled


def hash_file(path: Path, algo: str) -> str:
    h = hashlib.new(algo)
    with path.open("rb") as f:
        while True:
            chunk = f.read(HASH_CHUNK_SIZE)
            if not chunk:
                break
            h.update(chunk)
    return h.hexdigest()


def relpath_posix(path: Path, root: Path) -> str:
    rel = path.relative_to(root)
    # Normalize to forward slashes so output is stable across platforms.
    return rel.as_posix()


def match_any_glob(name: str, globs: Sequence[str]) -> bool:
    for g in globs:
        if fnmatch.fnmatch(name, g):
            return True
    return False


def match_any_regex(text: str, regexes: Sequence[re.Pattern]) -> bool:
    for r in regexes:
        if r.match(text):
            return True
    return False


def should_skip_dir(dir_name: str, exclude_dir_globs: Sequence[str]) -> bool:
    return match_any_glob(dir_name, exclude_dir_globs)


def should_consider_file(
    rel_posix: str,
    file_name: str,
    include_exts: Set[str],
    include_globs: Sequence[str],
    exclude_file_globs: Sequence[str],
    exclude_regexes: Sequence[re.Pattern],
) -> bool:
    # exclude by file glob (name-based)
    if match_any_glob(file_name, exclude_file_globs):
        return False

    # exclude by regex (applied to full relative posix path)
    if match_any_regex(rel_posix, exclude_regexes):
        return False

    # include logic:
    #  - if include globs provided, OR them with extension rule
    if include_globs:
        if match_any_glob(rel_posix, include_globs) or match_any_glob(file_name, include_globs):
            return True

    # default include by extension
    ext = Path(file_name).suffix.lower()
    return ext in include_exts


def build_index(
    root: Path,
    include_exts: Set[str],
    include_globs: Sequence[str],
    exclude_dir_globs: Sequence[str],
    exclude_file_globs: Sequence[str],
    exclude_regexes: Sequence[re.Pattern],
    follow_symlinks: bool,
) -> Dict[str, FileRec]:
    index: Dict[str, FileRec] = {}

    for dirpath, dirnames, filenames in os.walk(root, followlinks=follow_symlinks):
        dpath = Path(dirpath)

        # Prune directories in-place to avoid walking into junk.
        pruned = []
        for dn in dirnames:
            if should_skip_dir(dn, exclude_dir_globs):
                pruned.append(dn)
        if pruned:
            dirnames[:] = [dn for dn in dirnames if dn not in pruned]

        for fn in filenames:
            p = dpath / fn
            try:
                if not p.is_file():
                    continue
                rel = relpath_posix(p, root)

                if not should_consider_file(
                    rel_posix=rel,
                    file_name=fn,
                    include_exts=include_exts,
                    include_globs=include_globs,
                    exclude_file_globs=exclude_file_globs,
                    exclude_regexes=exclude_regexes,
                ):
                    continue

                st = p.stat()
                index[rel] = FileRec(rel=rel, abs_path=p, size=st.st_size)
            except (OSError, PermissionError):
                # Skip unreadable entries but keep going.
                continue

    return index


def compare_indexes(
    repo_idx: Dict[str, FileRec],
    work_idx: Dict[str, FileRec],
    algo: str,
    quick: bool,
) -> Tuple[List[str], List[str], List[str]]:
    repo_set = set(repo_idx.keys())
    work_set = set(work_idx.keys())

    removed = sorted(repo_set - work_set)
    added = sorted(work_set - repo_set)

    common = sorted(repo_set & work_set)
    modified: List[str] = []

    # Compare content for common paths
    for rel in common:
        r = repo_idx[rel]
        w = work_idx[rel]

        # Quick mode: treat size difference as modified; equal size treated as "same"
        # (fast but can miss same-size edits).
        if quick:
            if r.size != w.size:
                modified.append(rel)
            continue

        # Normal mode: hash compare (accurate)
        if r.size != w.size:
            modified.append(rel)
            continue

        try:
            rh = hash_file(r.abs_path, algo)
            wh = hash_file(w.abs_path, algo)
            if rh != wh:
                modified.append(rel)
        except (OSError, PermissionError):
            # If we can't read one side, assume modified so it gets surfaced.
            modified.append(rel)

    return modified, added, removed


def write_text_report(
    out_path: Optional[Path],
    repo_root: Path,
    work_root: Path,
    include_exts: Set[str],
    include_globs: Sequence[str],
    excluded_summary: Dict[str, Sequence[str]],
    modified: Sequence[str],
    added: Sequence[str],
    removed: Sequence[str],
) -> None:
    lines: List[str] = []
    lines.append("WORKDIR DIFF REPORT")
    lines.append(f"Repo: {repo_root}")
    lines.append(f"Work: {work_root}")
    lines.append("")
    lines.append(f"Included extensions: {', '.join(sorted(include_exts)) if include_exts else '(none)'}")
    if include_globs:
        lines.append(f"Included globs: {', '.join(include_globs)}")
    lines.append("")

    lines.append("Exclusions (high level):")
    lines.append(f"  Exclude dir globs:  {', '.join(excluded_summary['exclude_dir_globs'])}")
    lines.append(f"  Exclude file globs: {', '.join(excluded_summary['exclude_file_globs'])}")
    lines.append(f"  Exclude regexes:    {len(excluded_summary['exclude_regexes'])} pattern(s)")
    lines.append("")

    def section(title: str, items: Sequence[str]) -> None:
        lines.append(f"{title} ({len(items)}):")
        for p in items:
            lines.append(f"  {p}")
        lines.append("")

    section("MODIFIED", modified)
    section("ADDED", added)
    section("REMOVED", removed)

    # "Copy candidates" = what devs likely need to bring forward
    copy_candidates = sorted(set(modified) | set(added))
    section("COPY_CANDIDATES (ADDED + MODIFIED)", copy_candidates)

    text = "\n".join(lines)
    if out_path:
        out_path.write_text(text, encoding="utf-8")
    else:
        print(text)


def write_json_report(
    out_path: Path,
    modified: Sequence[str],
    added: Sequence[str],
    removed: Sequence[str],
) -> None:
    payload = {
        "modified": list(modified),
        "added": list(added),
        "removed": list(removed),
        "copy_candidates": sorted(set(modified) | set(added)),
    }
    out_path.write_text(json.dumps(payload, indent=2), encoding="utf-8")


def write_rsync_filelist(
    out_path: Path,
    paths: Sequence[str],
    null_terminated: bool,
) -> None:
    out_path.parent.mkdir(parents=True, exist_ok=True)
    if null_terminated:
        with out_path.open("wb") as f:
            for p in paths:
                f.write(p.encode("utf-8", errors="surrogateescape") + b"\0")
    else:
        out_path.write_text("\n".join(paths) + ("\n" if paths else ""), encoding="utf-8")


# --------- CLI ---------
def parse_args(argv: Sequence[str]) -> argparse.Namespace:
    ap = argparse.ArgumentParser(
        description="Identify added/removed/modified files between a clean repo and a messy work directory (no detailed diffs)."
    )
    ap.add_argument("--repo", default=DEFAULT_REPO_PATH, help="Path to clean repo working tree")
    ap.add_argument("--work", default=DEFAULT_WORK_PATH, help="Path to shared/messy work directory")
    ap.add_argument(
        "--ext",
        action="append",
        help="Extensions to include (comma/space separated). Default: py,sh. Example: --ext py,sh,sql",
    )
    ap.add_argument(
        "--include-glob",
        action="append",
        default=[],
        help="Additional include glob(s) (repeatable). Example: --include-glob '*.sql' --include-glob 'configs/*.yml'",
    )
    ap.add_argument(
        "--exclude-dir-glob",
        action="append",
        default=[],
        help="Extra directory glob(s) to exclude (repeatable). Example: --exclude-dir-glob '.cache'",
    )
    ap.add_argument(
        "--exclude-file-glob",
        action="append",
        default=[],
        help="Extra file glob(s) to exclude (repeatable). Example: --exclude-file-glob '*.log'",
    )
    ap.add_argument(
        "--exclude-regex",
        action="append",
        default=[],
        help="Extra exclude regex pattern(s) (repeatable). Applied to relative POSIX paths.",
    )
    ap.add_argument(
        "--hash",
        default=DEFAULT_HASH_ALGO,
        help="Hash algorithm for content compare (default sha256). Any hashlib algo accepted (e.g., blake2b).",
    )
    ap.add_argument(
        "--quick",
        action="store_true",
        help="Fast mode: only size compare (can miss same-size edits). Default is accurate hashing.",
    )
    ap.add_argument(
        "--follow-symlinks",
        action="store_true",
        help="Follow symlinks while walking directories (default: no).",
    )
    ap.add_argument("--out", help="Write human-readable report to this path (default prints to stdout)")
    ap.add_argument("--json", dest="json_out", help="Write JSON report to this path")
    ap.add_argument(
        "--rsync-filelist",
        help="Write file list (COPY_CANDIDATES) suitable for rsync --files-from",
    )
    ap.add_argument(
        "--null",
        action="store_true",
        help="When used with --rsync-filelist, write NUL-terminated entries (use rsync --from0).",
    )
    return ap.parse_args(argv)


def main(argv: Sequence[str]) -> int:
    ns = parse_args(argv)
    repo_root = Path(ns.repo).expanduser().resolve()
    work_root = Path(ns.work).expanduser().resolve()

    if not repo_root.is_dir():
        print(f"ERROR: repo path is not a directory: {repo_root}", file=sys.stderr)
        return 2
    if not work_root.is_dir():
        print(f"ERROR: work path is not a directory: {work_root}", file=sys.stderr)
        return 2

    include_exts = normalize_exts(ns.ext)
    if not include_exts:
        include_exts = set(DEFAULT_INCLUDE_EXTS)

    exclude_dir_globs = DEFAULT_EXCLUDE_DIR_GLOBS + ns.exclude_dir_glob
    exclude_file_globs = DEFAULT_EXCLUDE_FILE_GLOBS + ns.exclude_file_glob
    exclude_regexes = compile_regexes(DEFAULT_EXCLUDE_REGEXES + ns.exclude_regex)

    # Build indexes
    repo_idx = build_index(
        root=repo_root,
        include_exts=include_exts,
        include_globs=ns.include_glob,
        exclude_dir_globs=exclude_dir_globs,
        exclude_file_globs=exclude_file_globs,
        exclude_regexes=exclude_regexes,
        follow_symlinks=ns.follow_symlinks,
    )
    work_idx = build_index(
        root=work_root,
        include_exts=include_exts,
        include_globs=ns.include_glob,
        exclude_dir_globs=exclude_dir_globs,
        exclude_file_globs=exclude_file_globs,
        exclude_regexes=exclude_regexes,
        follow_symlinks=ns.follow_symlinks,
    )

    modified, added, removed = compare_indexes(repo_idx, work_idx, algo=ns.hash, quick=ns.quick)

    excluded_summary = {
        "exclude_dir_globs": exclude_dir_globs,
        "exclude_file_globs": exclude_file_globs,
        "exclude_regexes": [r.pattern for r in exclude_regexes],
    }

    out_path = Path(ns.out).expanduser().resolve() if ns.out else None
    write_text_report(
        out_path=out_path,
        repo_root=repo_root,
        work_root=work_root,
        include_exts=include_exts,
        include_globs=ns.include_glob,
        excluded_summary=excluded_summary,
        modified=modified,
        added=added,
        removed=removed,
    )

    if ns.json_out:
        json_path = Path(ns.json_out).expanduser().resolve()
        write_json_report(json_path, modified, added, removed)

    if ns.rsync_filelist:
        # Only what devs likely need to carry forward
        copy_candidates = sorted(set(modified) | set(added))
        fl_path = Path(ns.rsync_filelist).expanduser().resolve()
        write_rsync_filelist(fl_path, copy_candidates, null_terminated=ns.null)

        # Print a suggested command (does not execute)
        old_dir = str(work_root) + ".old"
        print("Suggested rsync command after you rename the work directory and recreate it clean:")
        if ns.null:
            print(f"  rsync -av --from0 --files-from='{fl_path}' '{old_dir}/' '{work_root}/'")
        else:
            print(f"  rsync -av --files-from='{fl_path}' '{old_dir}/' '{work_root}/'")

    return 0


if __name__ == "__main__":
    raise SystemExit(main(sys.argv[1:]))
```


## Find stale 2
```bash
#!/usr/bin/env bash
# find_stale_abcd_branches.sh
# Lists remote branches containing "ABCD-" that:
#   * have been merged into the develop branch
#   * have had no commits for more than 180 days
#   * are remote-tracking branches (local-only branches are ignored)
# Optionally prints deletion commands when any single argument is supplied.

set -euo pipefail

AGE_THRESHOLD_DAYS=180
AGE_THRESHOLD_SECONDS=$((AGE_THRESHOLD_DAYS * 24 * 60 * 60))
REQUIRED_SUBSTRING="ABCD-"

if [[ $# -gt 1 ]]; then
  echo "Usage: $0 [show-delete-commands]" >&2
  exit 1
fi

SHOW_DELETE_COMMANDS=false
if [[ $# -eq 1 ]]; then
  SHOW_DELETE_COMMANDS=true
fi

if ! git rev-parse --is-inside-work-tree >/dev/null 2>&1; then
  echo "Error: this directory is not inside a Git repository." >&2
  exit 1
fi

repo_root="$(git rev-parse --show-toplevel)"
if [[ "$PWD" != "$repo_root" ]]; then
  echo "Error: please run this script from the repository root ($repo_root)." >&2
  exit 1
fi

# Prefer the 'origin' remote if it exists; otherwise fall back to the first remote.
DEFAULT_REMOTE="origin"
if git remote | grep -qx "$DEFAULT_REMOTE"; then
  REMOTE="$DEFAULT_REMOTE"
else
  REMOTE="$(git remote | head -n1)"
fi

# Allow the user to override the remote via TARGET_REMOTE, if desired.
REMOTE="${TARGET_REMOTE:-$REMOTE}"

if [[ -z "$REMOTE" ]]; then
  echo "Error: no Git remote is configured." >&2
  exit 1
fi

# Update remote-tracking branches so age calculations are accurate.
git fetch --prune "$REMOTE" >/dev/null

now_epoch="$(date +%s)"
found_any=false

# Iterate through remote branches merged into REMOTE/develop.
while IFS='|' read -r ref_short committer_name commit_epoch; do
  [[ -z "$ref_short" ]] && continue
  # Skip the symbolic HEAD reference (e.g., origin/HEAD).
  if [[ "$ref_short" == "$REMOTE/HEAD" ]]; then
    continue
  fi

  branch_name="${ref_short#"$REMOTE/"}"

  # Enforce the protected-branch rule: only consider names containing "ABCD-".
  if [[ "$branch_name" != *"$REQUIRED_SUBSTRING"* ]]; then
    continue
  fi

  age_seconds=$((now_epoch - commit_epoch))
  if (( age_seconds < AGE_THRESHOLD_SECONDS )); then
    continue
  fi

  age_days=$((age_seconds / 86400))
  found_any=true

  printf "Branch: %s\n" "$branch_name"
  printf "  Last committer: %s\n" "${committer_name:-Unknown}"
  printf "  Days since last commit: %d\n" "$age_days"

  if $SHOW_DELETE_COMMANDS; then
    # Print a command that deletes both local and remote copies; local deletion is tolerant of absence.
    printf "  Delete cmd: git branch -D '%s' 2>/dev/null || true; git push '%s' --delete '%s'\n" \
      "$branch_name" "$REMOTE" "$branch_name"
  fi

  printf "\n"
done < <(git for-each-ref \
          --merged "refs/remotes/$REMOTE/develop" \
          --format="%(refname:short)|%(committername)|%(committerdate:unix)" \
          "refs/remotes/$REMOTE")

if ! $found_any; then
  echo "No remote branches on '$REMOTE' matched the criteria."
fi

```

## Find stale
```bash
#!/usr/bin/env bash
set -euo pipefail

# stale-merged-jira-branches.sh
#
# Run from the root (or any subdir) of a git repo.
#
# Finds remote-tracking branches that:
#   - are merged into 'develop' (their tip is reachable from develop) [web:4]
#   - have last commit older than 180 days (default; configurable)
#   - contain the substring 'ABCD-' somewhere in the branch name (your JIRA format filter)
#
# Output for each matching branch (tab-separated):
#   <remote>/<branch>  <last_committer_name>  <age_in_days>
#
# If ANY single argument is provided, prints the git commands you can run to delete:
#   - the local branch (if it exists) and
#   - the remote branch (actual deletion on the server uses `git push <remote> --delete <branch>`) [web:28]

DAYS_OLD_THRESHOLD="${DAYS_OLD_THRESHOLD:-180}"
TARGET_BRANCH="${TARGET_BRANCH:-develop}"
JIRA_SUBSTRING="${JIRA_SUBSTRING:-ABCD-}"

# Determine remote:
# - Prefer the remote for current branch (branch.<name>.remote),
# - else origin if present,
# - else first configured remote.
REMOTE="$(
  git config --get "branch.$(git symbolic-ref --quiet --short HEAD 2>/dev/null || true).remote" 2>/dev/null || true
)"
if [[ -z "${REMOTE}" ]]; then
  if git remote get-url origin >/dev/null 2>&1; then
    REMOTE="origin"
  else
    REMOTE="$(git remote | head -n1 || true)"
  fi
fi
if [[ -z "${REMOTE}" ]]; then
  echo "ERROR: No git remote found." >&2
  exit 2
fi

# Update remote-tracking refs so "days since last commit" and merged-ness are current.
git fetch --prune "${REMOTE}" >/dev/null

# Resolve develop reference: prefer local develop, else remote-tracking <remote>/develop.
if git show-ref --verify --quiet "refs/heads/${TARGET_BRANCH}"; then
  TARGET_REF="${TARGET_BRANCH}"
elif git show-ref --verify --quiet "refs/remotes/${REMOTE}/${TARGET_BRANCH}"; then
  TARGET_REF="${REMOTE}/${TARGET_BRANCH}"
else
  echo "ERROR: Cannot find '${TARGET_BRANCH}' (neither local nor ${REMOTE}/${TARGET_BRANCH})." >&2
  exit 2
fi

PRINT_DELETE_CMDS=0
if [[ "${#}" -ge 1 ]]; then
  PRINT_DELETE_CMDS=1
fi

NOW_EPOCH="$(date +%s)"

# Enumerate remote-tracking branches whose tips are reachable from TARGET_REF. [web:4]
git branch -r --merged "${TARGET_REF}" \
  | sed 's/^[ *]*//' \
  | grep -E "^${REMOTE}/" \
  | grep -vE "^${REMOTE}/HEAD$" \
  | while IFS= read -r remote_branch; do

      # Only act on branches that contain the JIRA substring.
      # Example matches: origin/feature/ABCD-123-foo, origin/bugfix-ABCD-9, etc.
      if [[ "${remote_branch}" != *"${JIRA_SUBSTRING}"* ]]; then
        continue
      fi

      # Build the full ref name for for-each-ref.
      full_ref="refs/remotes/${remote_branch}"

      # Get committer name and committer date (unix epoch) for the branch tip. [web:12]
      IFS=$'\t' read -r committer_name commit_epoch < <(
        git for-each-ref --format=$'%(committername)\t%(committerdate:unix)' "${full_ref}"
      )

      # If for some reason parsing fails, skip.
      if [[ -z "${commit_epoch}" ]]; then
        continue
      fi

      age_days="$(( (NOW_EPOCH - commit_epoch) / 86400 ))"

      # Only include branches older than threshold.
      if (( age_days <= DAYS_OLD_THRESHOLD )); then
        continue
      fi

      branch_short="${remote_branch#${REMOTE}/}"

      if (( PRINT_DELETE_CMDS == 1 )); then
        # Local deletion is attempted but harmless if the branch doesn't exist locally.
        echo "git branch -D \"${branch_short}\" 2>/dev/null || true"
        # Remote deletion deletes the actual remote branch. [web:28]
        echo "git push \"${REMOTE}\" --delete \"${branch_short}\""
      else
        printf "%s\t%s\t%s\n" "${remote_branch}" "${committer_name}" "${age_days}"
      fi
    done
```



## git lister
git for-each-ref --merged develop --format='%(committerdate:unix)|%(refname:short)|%(committername)|%(committerdate:short)' refs/heads/ | \
awk -F'|' -v now=$(date +%s) -v limit=$((180 * 86400)) \
'$2 != "develop" && (now - $1) > limit { printf "%-25s %-20s %s\n", $2, $3, $4 }'



## Git repo analyzer for year
```python
#!/usr/bin/env python3
"""Git repository statistics analyzer for current year.

Analyzes git commits for the current year and generates statistics
by author including commit counts and line changes.
"""

import argparse
import sys
from collections import defaultdict
from dataclasses import dataclass
from datetime import datetime
from pathlib import Path
from typing import Dict, List, Tuple

from git import Repo
from git.exc import GitCommandError, InvalidGitRepositoryError


@dataclass
class AuthorStats:
    """Statistics for a single author.
    
    Attributes:
        name: Canonical author name.
        commit_count: Number of commits by this author.
        lines_added: Total lines added across all commits.
        lines_deleted: Total lines deleted across all commits.
        lines_changed: Total lines changed (added + deleted).
        emails: Set of email addresses used by this author.
    """
    name: str
    commit_count: int = 0
    lines_added: int = 0
    lines_deleted: int = 0
    emails: set = None
    
    def __post_init__(self):
        """Initialize mutable default values."""
        if self.emails is None:
            self.emails = set()
    
    @property
    def lines_changed(self) -> int:
        """Calculate total lines changed."""
        return self.lines_added + self.lines_deleted


class AuthorNormalizer:
    """Normalizes author identities across multiple email addresses.
    
    Maps email addresses to canonical author names, consolidating
    statistics for authors who commit under different identities.
    """
    
    def __init__(self):
        """Initialize the normalizer with empty mappings."""
        # Map email -> canonical name
        self._email_to_name: Dict[str, str] = {}
        # Map canonical name -> set of emails
        self._name_to_emails: Dict[str, set] = defaultdict(set)
    
    def normalize(self, author_name: str, author_email: str) -> str:
        """Get canonical author name for given name/email pair.
        
        Args:
            author_name: Author name from commit.
            author_email: Author email from commit.
            
        Returns:
            Canonical author name to use for statistics.
        """
        email_lower = author_email.lower()
        
        # If we've seen this email before, return the canonical name
        if email_lower in self._email_to_name:
            canonical_name = self._email_to_name[email_lower]
            # Update the email set for this canonical name
            self._name_to_emails[canonical_name].add(email_lower)
            return canonical_name
        
        # Check if this name (case-insensitive) already exists
        # with a different email
        normalized_name = author_name.strip()
        for existing_name in self._name_to_emails.keys():
            if existing_name.lower() == normalized_name.lower():
                # Same person, different email - use existing canonical name
                self._email_to_name[email_lower] = existing_name
                self._name_to_emails[existing_name].add(email_lower)
                return existing_name
        
        # New author - register this name/email combination
        self._email_to_name[email_lower] = normalized_name
        self._name_to_emails[normalized_name].add(email_lower)
        return normalized_name
    
    def get_emails_for_author(self, canonical_name: str) -> set:
        """Get all email addresses used by an author.
        
        Args:
            canonical_name: Canonical author name.
            
        Returns:
            Set of email addresses used by this author.
        """
        return self._name_to_emails.get(canonical_name, set())


def get_year_start_timestamp(year: int) -> int:
    """Get Unix timestamp for start of given year.
    
    Args:
        year: Year to get start timestamp for.
        
    Returns:
        Unix timestamp for January 1st of the given year.
    """
    return int(datetime(year, 1, 1).timestamp())


def get_year_end_timestamp(year: int) -> int:
    """Get Unix timestamp for end of given year.
    
    Args:
        year: Year to get end timestamp for.
        
    Returns:
        Unix timestamp for December 31st 23:59:59 of the given year.
    """
    return int(datetime(year, 12, 31, 23, 59, 59).timestamp())


def analyze_repository(
    repo_path: Path,
    year: int,
    branch: str = "HEAD"
) -> Tuple[Dict[str, AuthorStats], AuthorNormalizer]:
    """Analyze git repository commits for specified year.
    
    Args:
        repo_path: Path to git repository.
        year: Year to analyze commits for.
        branch: Branch or ref to analyze (default: HEAD).
        
    Returns:
        Tuple of (statistics dictionary, author normalizer).
        
    Raises:
        InvalidGitRepositoryError: If path is not a valid git repository.
        GitCommandError: If git operations fail.
    """
    repo = Repo(repo_path)
    
    # Get timestamp boundaries for the year
    year_start = get_year_start_timestamp(year)
    year_end = get_year_end_timestamp(year)
    
    # Get commits for the specified year using --all to include all branches
    commits = list(repo.iter_commits(
        rev="--all",
        since=f"@{year_start}",
        until=f"@{year_end}",
        no_merges=True  # Exclude merge commits
    ))
    
    # Initialize author normalizer and statistics
    normalizer = AuthorNormalizer()
    author_stats: Dict[str, AuthorStats] = {}
    
    for commit in commits:
        # Normalize author identity
        canonical_name = normalizer.normalize(
            commit.author.name,
            commit.author.email
        )
        
        # Initialize author stats if first occurrence
        if canonical_name not in author_stats:
            author_stats[canonical_name] = AuthorStats(name=canonical_name)
        
        stats = author_stats[canonical_name]
        stats.commit_count += 1
        stats.emails.add(commit.author.email.lower())
        
        # Get diff statistics for this commit
        try:
            if len(commit.parents) == 0:
                # Initial commit - compare against empty tree
                diff = commit.diff(None, create_patch=True)
            else:
                # Normal commit - compare against first parent
                diff = commit.parents[0].diff(commit, create_patch=True)
            
            # Sum up insertions and deletions from all changed files
            for diff_item in diff:
                try:
                    # Use GitPython's built-in stats if available
                    # This is more reliable than parsing diff output
                    diff_stats = diff_item.diff.decode('utf-8', errors='ignore')
                    
                    # Count lines starting with + or - (excluding file markers)
                    lines = diff_stats.split('\n')
                    for line in lines:
                        if line.startswith('+') and not line.startswith('+++'):
                            stats.lines_added += 1
                        elif line.startswith('-') and not line.startswith('---'):
                            stats.lines_deleted += 1
                            
                except (AttributeError, UnicodeDecodeError):
                    # Binary files or decode errors - skip line counting
                    pass
                    
        except GitCommandError as e:
            # Handle cases where diff cannot be computed
            print(f"Warning: Could not compute diff for commit {commit.hexsha[:8]}: {e}", 
                  file=sys.stderr)
            continue
    
    return author_stats, normalizer


def print_statistics(
    stats: Dict[str, AuthorStats],
    normalizer: AuthorNormalizer,
    year: int,
    show_emails: bool = False
) -> None:
    """Print formatted statistics to stdout.
    
    Args:
        stats: Dictionary of author statistics.
        normalizer: Author normalizer with email mappings.
        year: Year being analyzed.
        show_emails: Whether to show email addresses for each author.
    """
    if not stats:
        print(f"No commits found for year {year}")
        return
    
    # Calculate totals
    total_commits = sum(s.commit_count for s in stats.values())
    total_added = sum(s.lines_added for s in stats.values())
    total_deleted = sum(s.lines_deleted for s in stats.values())
    total_changed = sum(s.lines_changed for s in stats.values())
    
    # Sort authors by commit count (descending)
    sorted_authors = sorted(
        stats.values(),
        key=lambda s: s.commit_count,
        reverse=True
    )
    
    # Print header
    print(f"\nGit Repository Statistics for {year}")
    print("=" * 80)
    print(f"\nTotal Commits: {total_commits}")
    print(f"Total Lines Added: {total_added:,}")
    print(f"Total Lines Deleted: {total_deleted:,}")
    print(f"Total Lines Changed: {total_changed:,}")
    print(f"\nUnique Authors: {len(stats)}")
    print("\n" + "=" * 80)
    print(f"{'Author':<30} {'Commits':>10} {'Added':>12} {'Deleted':>12} {'Changed':>12}")
    print("=" * 80)
    
    # Print per-author statistics
    for author_stat in sorted_authors:
        print(
            f"{author_stat.name:<30} "
            f"{author_stat.commit_count:>10} "
            f"{author_stat.lines_added:>12,} "
            f"{author_stat.lines_deleted:>12,} "
            f"{author_stat.lines_changed:>12,}"
        )
        
        # Optionally show email addresses for this author
        if show_emails and len(author_stat.emails) > 0:
            emails_str = ", ".join(sorted(author_stat.emails))
            print(f"  └─ Emails: {emails_str}")
    
    print("=" * 80)


def main() -> int:
    """Main entry point for the script.
    
    Returns:
        Exit code (0 for success, non-zero for failure).
    """
    parser = argparse.ArgumentParser(
        description="Analyze git repository statistics for current or specified year"
    )
    parser.add_argument(
        "repo_path",
        type=Path,
        nargs="?",
        default=Path.cwd(),
        help="Path to git repository (default: current directory)"
    )
    parser.add_argument(
        "-y", "--year",
        type=int,
        default=datetime.now().year,
        help="Year to analyze (default: current year)"
    )
    parser.add_argument(
        "-b", "--branch",
        type=str,
        default="HEAD",
        help="Branch to analyze (default: HEAD, uses --all internally)"
    )
    parser.add_argument(
        "--show-emails",
        action="store_true",
        help="Show email addresses used by each author"
    )
    
    args = parser.parse_args()
    
    try:
        # Analyze repository
        stats, normalizer = analyze_repository(
            repo_path=args.repo_path,
            year=args.year,
            branch=args.branch
        )
        
        # Print results
        print_statistics(stats, normalizer, args.year, args.show_emails)
        
        return 0
        
    except InvalidGitRepositoryError:
        print(f"Error: '{args.repo_path}' is not a valid git repository", file=sys.stderr)
        return 1
    except GitCommandError as e:
        print(f"Error: Git command failed: {e}", file=sys.stderr)
        return 1
    except Exception as e:
        print(f"Error: Unexpected error occurred: {e}", file=sys.stderr)
        return 1


if __name__ == "__main__":
    sys.exit(main())

```