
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