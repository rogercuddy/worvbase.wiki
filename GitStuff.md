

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