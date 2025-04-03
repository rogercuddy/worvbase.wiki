

```python

import git
import os
import shutil
import logging
import dataclasses
import enum
import datetime
from pathlib import Path
from typing import List, Optional, Tuple, Dict, DefaultDict
from collections import defaultdict
import html # For escaping in HTML generation

# --- Configuration ---
REPO_PATH = "/path/to/your/local/git/repository"  # <--- UPDATE THIS
MIRROR_PATH = "/path/to/your/mirror/directory"    # <--- UPDATE THIS
REMOTE_NAME = "origin"                             # Usually 'origin'
RELEASE_MANAGER_EMAIL = "release.manager@example.com" # <--- UPDATE THIS
LOG_FILE = "git_sync_v3.log"
LOG_LEVEL = logging.INFO

# --- Setup Logging ---
# (Ensure only one basicConfig call happens if running interactively multiple times)
# Check if handlers already exist for the root logger
if not logging.getLogger().hasHandlers():
    logging.basicConfig(
        level=LOG_LEVEL,
        format='%(asctime)s - %(levelname)s - %(message)s',
        handlers=[
            logging.FileHandler(LOG_FILE),
            logging.StreamHandler() # Also print logs to console
        ]
    )

# --- Dataclasses and Enums ---

class ChangeType(enum.Enum):
    """Enum representing the type of change in a git diff."""
    ADDED = 'A'
    DELETED = 'D'
    MODIFIED = 'M'
    RENAMED = 'R'
    TYPE_CHANGE = 'T' # Change in file type (e.g., file to symlink)
    UNKNOWN = 'X'     # For any other type not explicitly handled

@dataclasses.dataclass(frozen=True)
class FileChange:
    """Represents a single file change between two commits."""
    change_type: ChangeType
    old_path: Optional[Path]
    new_path: Optional[Path]

    @property
    def relevant_path(self) -> Path:
        """Returns the path most relevant for applying the change (usually the new path)."""
        # Ensure that either old_path or new_path is not None before accessing
        if self.change_type == ChangeType.DELETED:
            # Should always exist for DELETED, but check for safety
            if self.old_path:
                 return self.old_path
            else:
                 logging.error("FileChange object for DELETED is missing old_path.")
                 return Path("UnknownDeletedPath")
        elif self.new_path:
             return self.new_path # For ADDED, MODIFIED, RENAMED (target path)
        elif self.old_path: # Fallback for safety, though new_path should exist for M/R
             # This might happen for TypeChange if only old exists? Unlikely.
             logging.warning(f"FileChange object relying on old_path fallback for non-DELETE type: {self.change_type}")
             return self.old_path
        else:
             # This case should ideally not happen with valid diff data
             logging.error(f"FileChange object has neither old_path nor new_path: {self}")
             return Path("UnknownPath")


# Structure to hold commit info and its associated changes for reporting
# Using DefaultDict for convenience when grouping
CommitterChanges = DefaultDict[str, List[Tuple[git.Commit, List[FileChange]]]]

# --- Helper Functions ---

def get_repo(repo_path_str: str) -> Optional[git.Repo]:
    """Attempts to open the git repository."""
    try:
        repo = git.Repo(repo_path_str)
        logging.info(f"Successfully accessed repository at: {repo_path_str}")
        if repo.bare:
            logging.error(f"Repository at {repo_path_str} is bare. This script requires a working directory.")
            return None
        return repo
    except git.InvalidGitRepositoryError:
        logging.error(f"Error: Invalid Git repository path: {repo_path_str}")
        return None
    except Exception as e:
        logging.error(f"An unexpected error occurred while accessing the repository: {e}")
        return None

def parse_diff(diff_item: git.Diff) -> Optional[FileChange]:
    """Parses a git.Diff object into a FileChange dataclass."""
    try:
        change_type_enum = ChangeType(diff_item.change_type)
    except ValueError:
        logging.warning(f"Unknown change type '{diff_item.change_type}' encountered for path {diff_item.a_path or diff_item.b_path}. Marking as UNKNOWN.")
        change_type_enum = ChangeType.UNKNOWN

    old_path = Path(diff_item.a_path) if diff_item.a_path else None
    new_path = Path(diff_item.b_path) if diff_item.b_path else None

    # Basic validation (ensure required paths exist for change type)
    if change_type_enum == ChangeType.DELETED and not old_path:
        logging.error(f"Invalid DiffItem: Deleted change type ({change_type_enum}) but no old_path provided.")
        return None
    if change_type_enum == ChangeType.ADDED and not new_path:
        logging.error(f"Invalid DiffItem: Added change type ({change_type_enum}) but no new_path provided.")
        return None
    if change_type_enum == ChangeType.RENAMED and not (old_path and new_path):
         logging.error(f"Invalid DiffItem: Renamed change type ({change_type_enum}) but missing old_path or new_path.")
         return None
    # Allow Modified/TypeChange even if only one path exists, though typically both should
    if change_type_enum in (ChangeType.MODIFIED, ChangeType.TYPE_CHANGE) and not (old_path or new_path):
         logging.error(f"Invalid DiffItem: {change_type_enum} change type but missing both old_path and new_path.")
         return None

    return FileChange(
        change_type=change_type_enum,
        old_path=old_path,
        new_path=new_path
    )

def get_commit_changes(commit: git.Commit) -> List[FileChange]:
    """Gets the list of FileChange objects for a specific commit compared to its parent."""
    changes: List[FileChange] = []
    try:
        # Diff against the first parent. Handle initial commit (no parents).
        parent = commit.parents[0] if commit.parents else git.EMPTY_TREE
        diff_index = commit.diff(parent, create_patch=False) # No need for patch text here
        for diff_item in diff_index:
            parsed = parse_diff(diff_item)
            if parsed:
                changes.append(parsed)
    except Exception as e:
        logging.error(f"Error diffing commit {commit.hexsha[:7]} against parent: {e}")
    return changes


def check_remote_changes(repo: git.Repo, remote_name: str) -> Tuple[Optional[str], Optional[str], Optional[List[FileChange]], Optional[CommitterChanges]]:
    """
    Fetches, compares local/remote HEADs, calculates overall diff,
    and gathers per-committer changes for the commits that will be pulled.
    Returns: (local_sha, remote_sha, overall_diff_list, per_committer_changes_dict) or Nones on error.
    """
    local_sha: Optional[str] = None
    remote_sha: Optional[str] = None
    overall_diff: Optional[List[FileChange]] = None
    committer_changes_details: CommitterChanges = defaultdict(list) # Use defaultdict

    try:
        if repo.is_dirty(untracked_files=True):
            logging.warning("Repository has uncommitted changes or untracked files. Proceeding, but caution advised.")

        current_branch = repo.active_branch
        logging.info(f"Current active branch: {current_branch.name}")

        remote = repo.remotes[remote_name]
        logging.info(f"Fetching latest changes from remote '{remote_name}'...")
        remote.fetch()
        logging.info(f"Fetch completed for remote '{remote_name}'.")

        local_commit = repo.head.commit
        local_sha = local_commit.hexsha
        remote_tracking_branch = current_branch.tracking_branch()

        if not remote_tracking_branch:
             logging.error(f"Branch '{current_branch.name}' is not tracking a remote branch. Cannot compare.")
             return None, None, None, None # Cannot proceed without tracking info
        if not remote_tracking_branch.is_valid():
            logging.error(f"Remote tracking branch '{remote_tracking_branch.name}' for branch '{current_branch.name}' is not valid (may have been deleted on remote). Cannot compare.")
            return None, None, None, None # Cannot proceed

        remote_commit = remote_tracking_branch.commit
        remote_sha = remote_commit.hexsha

        logging.info(f"Local HEAD: {local_sha[:8]} ({local_commit.summary})")
        logging.info(f"Remote HEAD ({remote_tracking_branch.name}): {remote_sha[:8]} ({remote_commit.summary})")

        if local_commit == remote_commit:
            logging.info("Local repository is up-to-date with the remote.")
            return local_sha, remote_sha, [], defaultdict(list) # Return empty results

        # 1. Calculate overall diff for applying changes later
        logging.info("Calculating overall diff between local and remote HEADs...")
        overall_diff_index = local_commit.diff(remote_commit)
        overall_diff = []
        for diff_item in overall_diff_index:
             parsed = parse_diff(diff_item)
             if parsed:
                  overall_diff.append(parsed)

        # 2. Get commits between local and remote for reporting
        logging.info("Identifying commits between local and remote HEADs for reporting...")
        # Ensure commits are iterated in a sensible order (usually oldest first)
        commits_to_pull = list(repo.iter_commits(f'{local_sha}..{remote_sha}'))
        logging.info(f"Found {len(commits_to_pull)} commits to report on.")

        # 3. Group changes by committer for these commits
        for commit in commits_to_pull:
            try:
                # Use committer, could also use author (commit.author.email)
                committer_email = commit.committer.email
                if not committer_email:
                     committer_email = "UnknownEmail@example.com" # Fallback
                     logging.warning(f"Commit {commit.hexsha[:7]} has no committer email. Using fallback.")

                commit_specific_changes = get_commit_changes(commit)
                # Only add entry if commit actually introduced changes
                if commit_specific_changes:
                     committer_changes_details[committer_email].append((commit, commit_specific_changes))
                else:
                     logging.debug(f"Commit {commit.hexsha[:7]} by {committer_email} had no file changes vs parent.")


            except Exception as e:
                 logging.error(f"Error processing commit {commit.hexsha[:7]} for reporting: {e}")


        logging.info(f"Aggregated changes for {len(committer_changes_details)} committers.")
        return local_sha, remote_sha, overall_diff, committer_changes_details

    except git.GitCommandError as e:
        logging.error(f"A Git command failed: {e.command} - {e.stderr}")
        # Return whatever partial info might have been collected before the error
        return None, local_sha, overall_diff, committer_changes_details
    except Exception as e:
        # Use logging.exception to include stack trace for unexpected errors
        logging.exception(f"An unexpected error occurred during change check: {e}")
        # Return partial info
        return None, local_sha, overall_diff, committer_changes_details


def pull_changes(repo: git.Repo, remote_name: str, branch_name: str) -> bool:
    """Pulls changes from the specified remote for the current branch."""
    try:
        logging.info(f"Pulling changes from '{remote_name}/{branch_name}' into local repository...")
        remote = repo.remotes[remote_name]
        # Consider adding progress reporting here if needed for long pulls
        pull_info_list = remote.pull() # Pulls the current tracked branch by default

        # Log some info about the pull result
        if pull_info_list:
             # Example: Log flags of the first pull info item
             # flags = pull_info_list[0].flags
             # logging.debug(f"Pull flags: {flags}") # Flags can indicate fast-forward, merge, etc.
             pass # Add more detailed logging if needed
        else:
             logging.warning("Pull command did not return detailed info list.")


        logging.info(f"Successfully pulled changes from '{remote_name}/{branch_name}'.")
        logging.info(f"Local repository is now at commit: {repo.head.commit.hexsha[:8]}")
        return True
    except git.GitCommandError as e:
        logging.error(f"Error during pull from '{remote_name}': {e.stderr}")
        logging.error("Pull failed. This might be due to merge conflicts. Manual intervention required.")
        return False
    except Exception as e:
        logging.error(f"An unexpected error occurred during pull: {e}")
        return False

def apply_changes_to_mirror(changes: List[FileChange], repo_path_str: str, mirror_path_str: str) -> bool:
    """Applies the detected OVERALL changes to the mirror directory."""
    # This function operates on the overall diff list calculated between old local HEAD and remote HEAD
    mirror_root = Path(mirror_path_str)
    repo_root = Path(repo_path_str)

    if not mirror_root.exists():
        logging.info(f"Mirror directory '{mirror_root}' does not exist. Creating it.")
        try:
            mirror_root.mkdir(parents=True, exist_ok=True)
        except OSError as e:
            logging.error(f"Failed to create mirror directory '{mirror_root}': {e}")
            return False

    logging.info(f"Applying {len(changes)} overall changes to mirror directory: {mirror_root}")

    # --- Safety Check (basic) ---
    try:
        # Resolve paths to absolute paths to prevent issues with relative paths
        repo_resolved = repo_root.resolve(strict=True) # strict=True ensures it exists
        mirror_resolved = mirror_root.resolve(strict=False) # Allow mirror not to exist yet

        # Check if paths are identical or if one is a parent of the other
        if repo_resolved == mirror_resolved:
             logging.error(f"Safety Check Failed: Repository path and Mirror path are identical: '{repo_resolved}'. Aborting.")
             return False
        if mirror_resolved in repo_resolved.parents:
             logging.error(f"Safety Check Failed: Mirror path '{mirror_resolved}' is a parent of Repository path '{repo_resolved}'. Aborting.")
             return False
        if repo_resolved in mirror_resolved.parents:
             logging.error(f"Safety Check Failed: Repository path '{repo_resolved}' is a parent of Mirror path '{mirror_resolved}'. Aborting.")
             return False

    except FileNotFoundError:
         logging.error(f"Safety Check Failed: Repository path '{repo_root}' does not exist. Aborting.")
         return False
    except Exception as e: # Catch other potential resolution errors
        logging.error(f"Error resolving paths for safety check: {e}. Aborting.")
        return False

    apply_success = True # Track overall success
    try:
        for change in changes:
            # Determine source (in repo, after pull) and destination (in mirror) paths
            # relevant_path gives the path name, join with roots
            mirror_target_path: Optional[Path] = None
            repo_source_path: Optional[Path] = None
            mirror_old_path: Optional[Path] = None

            # Safely construct paths using the roots
            if change.new_path:
                 repo_source_path = repo_root / change.new_path
                 mirror_target_path = mirror_root / change.new_path
            if change.old_path:
                 mirror_old_path = mirror_root / change.old_path
                 # If it's a modification (not rename), repo source uses the *new* path name
                 if change.change_type == ChangeType.MODIFIED and not repo_source_path:
                     repo_source_path = repo_root / change.old_path # Should be same as new_path for MODIFIED

            # Get the primary target path for logging/action (prefer new path unless deleting)
            primary_mirror_path = mirror_target_path if change.change_type != ChangeType.DELETED else mirror_old_path

            if not primary_mirror_path:
                 logging.error(f"Could not determine target mirror path for change: {change}. Skipping.")
                 apply_success = False
                 continue

            try: # Add inner try/except to log specific file failures but continue
                if change.change_type == ChangeType.RENAMED:
                    # --- Handle Rename ---
                    if mirror_old_path:
                        logging.debug(f"[Rename] Deleting old path in mirror: {mirror_old_path}")
                        if mirror_old_path.is_file(): mirror_old_path.unlink(missing_ok=True)
                        elif mirror_old_path.is_dir(): shutil.rmtree(mirror_old_path, ignore_errors=True)
                        elif mirror_old_path.exists(): mirror_old_path.unlink(missing_ok=True) # Attempt unlink for other types

                    if mirror_target_path and repo_source_path:
                        logging.debug(f"[Rename] Adding new path to mirror: {mirror_target_path}")
                        if not repo_source_path.exists():
                            # This check uses the state *after* the pull
                            logging.warning(f"Source path {repo_source_path} for rename target not found in repo after pull. Skipping add part.")
                            continue # Don't mark as failure, maybe file was deleted again quickly
                        mirror_target_path.parent.mkdir(parents=True, exist_ok=True)
                        if repo_source_path.is_dir(): shutil.copytree(repo_source_path, mirror_target_path, dirs_exist_ok=True)
                        elif repo_source_path.is_file(): shutil.copy2(repo_source_path, mirror_target_path)
                        else: logging.warning(f"Source path {repo_source_path} for rename target not file/dir.")
                    elif not mirror_target_path: logging.warning(f"Missing target path for rename: {change}")
                    elif not repo_source_path: logging.warning(f"Missing source path for rename: {change}")

                elif change.change_type in (ChangeType.ADDED, ChangeType.MODIFIED, ChangeType.TYPE_CHANGE):
                    # --- Handle Add / Modify / TypeChange ---
                    action = "Adding" if change.change_type == ChangeType.ADDED else "Updating"
                    if not mirror_target_path or not repo_source_path:
                        logging.warning(f"[{action}] Missing target or source path for change: {change}. Skipping.")
                        continue # Don't mark as failure if paths are invalid in change object
                    logging.debug(f"[{action}] Mirror path: {mirror_target_path}")
                    if not repo_source_path.exists():
                        logging.warning(f"Source path {repo_source_path} not found in repo after pull. Skipping apply for this item.")
                        continue # File might have been deleted again after pull but before apply
                    mirror_target_path.parent.mkdir(parents=True, exist_ok=True)
                    # Perform the copy, handling potential conflicts (file/dir mismatch)
                    if repo_source_path.is_dir():
                        if mirror_target_path.exists() and mirror_target_path.is_file(): mirror_target_path.unlink() # Remove conflicting file
                        # For dir modifications, ensure clean state by removing old first
                        elif mirror_target_path.exists() and mirror_target_path.is_dir() and change.change_type == ChangeType.MODIFIED:
                            shutil.rmtree(mirror_target_path)
                        shutil.copytree(repo_source_path, mirror_target_path, dirs_exist_ok=True) # Needs Python 3.8+
                    elif repo_source_path.is_file():
                        if mirror_target_path.exists() and mirror_target_path.is_dir(): shutil.rmtree(mirror_target_path) # Remove conflicting dir
                        shutil.copy2(repo_source_path, mirror_target_path) # copy2 preserves metadata
                    else: logging.warning(f"Source {repo_source_path} is neither file nor directory.")

                elif change.change_type == ChangeType.DELETED:
                    # --- Handle Delete ---
                    if not mirror_old_path:
                        logging.warning(f"[Deleting] Missing old path for change: {change}. Skipping.")
                        continue # Don't mark as failure if path is invalid in change object
                    logging.debug(f"[Deleting] Mirror path: {mirror_old_path}")
                    if mirror_old_path.is_file(): mirror_old_path.unlink(missing_ok=True) # Allow deleting non-existent target
                    elif mirror_old_path.is_dir(): shutil.rmtree(mirror_old_path, ignore_errors=True) # ignore_errors more robust
                    elif mirror_old_path.exists(): mirror_old_path.unlink(missing_ok=True) # Attempt unlink for other types (e.g. symlinks)
                    # No need for 'else' log here, file not existing is success for delete

                elif change.change_type == ChangeType.UNKNOWN:
                    logging.warning(f"[Unknown Change Type] Skipping change for path: {primary_mirror_path}")

            except Exception as item_error:
                 # Log error specific to this file change
                 logging.error(f"Failed to apply change '{change}' to mirror path '{primary_mirror_path}': {item_error}")
                 apply_success = False # Mark overall operation as failed if any item fails

        if apply_success:
             logging.info("Finished applying changes to mirror directory.")
        else:
             # Logged specific errors above
             logging.error("Finished applying changes to mirror directory, but one or more errors occurred.")
        return apply_success

    except Exception as e:
        # Catch broader errors during the loop setup or path resolution
        logging.exception(f"An unexpected error occurred during the apply_changes_to_mirror process: {e}")
        return False


# --- Reporting Functions ---

def generate_committer_html(committer_email: str, commits_and_changes: List[Tuple[git.Commit, List[FileChange]]]) -> str:
    """Generates an HTML summary for a single committer."""
    # Using html.escape for all dynamic string insertions into HTML
    esc_email = html.escape(committer_email)
    html_content = f"""<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Git Sync Summary for {esc_email}</title>
    <style>
        body {{ font-family: sans-serif; line-height: 1.6; margin: 20px; }}
        h1, h2 {{ border-bottom: 1px solid #ccc; padding-bottom: 5px; color: #333; }}
        ul {{ list-style-type: none; padding-left: 0; }}
        li.commit-item {{ margin-bottom: 15px; border: 1px solid #eee; padding: 10px; border-radius: 4px; background-color: #f9f9f9; }}
        .commit-info {{ font-weight: bold; margin-bottom: 5px; color: #444; }}
        .commit-sha {{ font-family: monospace; font-size: 0.9em; color: #555; }}
        .change-list {{ margin-left: 20px; font-size: 0.9em; }}
        .change-item {{ margin-bottom: 3px; }}
        .change-type {{ font-weight: bold; display: inline-block; width: 20px; text-align: center; margin-right: 5px; border-radius: 3px; padding: 1px 3px;}}
        .change-type-A {{ color: white; background-color: green; }}
        .change-type-M {{ color: white; background-color: orange; }}
        .change-type-D {{ color: white; background-color: red; }}
        .change-type-R {{ color: white; background-color: blue; }}
        .change-type-T {{ color: white; background-color: purple; }}
        .change-path {{ font-family: monospace; color: #333; }}
    </style>
</head>
<body>
    <h1>Git Sync Summary</h1>
    <p>Date: {datetime.datetime.now().strftime('%Y-%m-%d %H:%M:%S')}</p>
    <h2>Commits by {esc_email}</h2>
    """

    if not commits_and_changes:
        html_content += "<p>No new commits found for this committer in this sync.</p>"
    else:
        html_content += "<ul>"
        # Sort commits by date, newest first for display
        sorted_commits = sorted(commits_and_changes, key=lambda item: item[0].committed_datetime, reverse=True)

        for commit, changes in sorted_commits:
            # Escape commit details
            commit_time = commit.committed_datetime.strftime('%Y-%m-%d %H:%M')
            commit_summary = html.escape(commit.summary)
            commit_sha_short = commit.hexsha[:7] # Already safe, no need to escape

            html_content += f"""
            <li class="commit-item">
                <div class="commit-info">
                    {commit_summary} (<span class="commit-sha">{commit_sha_short}</span>) - {commit_time}
                </div>
                <ul class="change-list">"""

            if not changes:
                 html_content += "<li class='change-item'>No file changes detected in this commit's diff.</li>"
            else:
                # Sort changes within commit alphabetically by relevant path
                sorted_changes = sorted(changes, key=lambda c: str(c.relevant_path))
                for change in sorted_changes:
                    change_type_char = change.change_type.value # e.g., 'A', 'M'
                    # Handle rename specifically for display
                    if change.change_type == ChangeType.RENAMED:
                        # Ensure paths exist before escaping
                        old_p = html.escape(str(change.old_path)) if change.old_path else "N/A"
                        new_p = html.escape(str(change.new_path)) if change.new_path else "N/A"
                        path_display = f"{old_p} -&gt; {new_p}" # Use HTML entity for arrow
                    else:
                        path_display = html.escape(str(change.relevant_path))

                    html_content += f"""
                    <li class="change-item">
                        <span class="change-type change-type-{change_type_char}"> {change_type_char} </span>
                        <span class="change-path">{path_display}</span>
                    </li>"""
            html_content += """
                </ul>
            </li>""" # End commit-item li
        html_content += "</ul>"

    html_content += """
</body>
</html>""" # Ensure final closing tags and no trailing quotes
    return html_content

def generate_manager_html(all_committers_data: CommitterChanges, repo_path: str, status_message: str) -> str:
    """Generates a comprehensive HTML summary for the release manager."""
    # Escape dynamic data
    esc_repo_path = html.escape(repo_path)
    esc_status = html.escape(status_message)
    html_content = f"""<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Overall Git Sync Summary</title>
    <style>
        /* (Using same styles as committer email for consistency) */
        body {{ font-family: sans-serif; line-height: 1.6; margin: 20px; }}
        h1, h2, h3 {{ border-bottom: 1px solid #ccc; padding-bottom: 5px; color: #333; }}
        ul {{ list-style-type: none; padding-left: 0; }}
        li.commit-item {{ margin-bottom: 15px; border: 1px solid #eee; padding: 10px; border-radius: 4px; background-color: #f9f9f9; }}
        .committer-section {{ margin-bottom: 25px; border-left: 3px solid #ddd; padding-left: 15px; }}
        .commit-info {{ font-weight: bold; margin-bottom: 5px; color: #444; }}
        .commit-sha {{ font-family: monospace; font-size: 0.9em; color: #555; }}
        .change-list {{ margin-left: 20px; font-size: 0.9em; }}
        .change-item {{ margin-bottom: 3px; }}
        .change-type {{ font-weight: bold; display: inline-block; width: 20px; text-align: center; margin-right: 5px; border-radius: 3px; padding: 1px 3px;}}
        .change-type-A {{ color: white; background-color: green; }}
        .change-type-M {{ color: white; background-color: orange; }}
        .change-type-D {{ color: white; background-color: red; }}
        .change-type-R {{ color: white; background-color: blue; }}
        .change-type-T {{ color: white; background-color: purple; }}
        .change-path {{ font-family: monospace; color: #333; }}
        .status {{ margin-top: 20px; padding: 10px; border: 1px solid #aaa; background-color: #eee; border-radius: 4px; font-weight: bold; }}
    </style>
</head>
<body>
    <h1>Overall Git Sync Summary</h1>
    <p>Repository: {esc_repo_path}</p>
    <p>Date: {datetime.datetime.now().strftime('%Y-%m-%d %H:%M:%S')}</p>
    <div class="status">Sync Status: {esc_status}</div>

    <h2>Changes by Committer</h2>
    """

    if not all_committers_data:
        html_content += "<p>No new commits found in this sync operation.</p>"
    else:
        # Sort committers by email for consistent order
        sorted_committers = sorted(all_committers_data.keys())

        for committer_email in sorted_committers:
            commits_and_changes = all_committers_data[committer_email]
            esc_email = html.escape(committer_email)
            html_content += f"""
            <div class="committer-section">
                <h3>Committer: {esc_email}</h3>
                <ul>""" # Start list for commits by this committer

            # Sort commits by date, newest first
            sorted_commits = sorted(commits_and_changes, key=lambda item: item[0].committed_datetime, reverse=True)

            for commit, changes in sorted_commits:
                # Escape commit details
                commit_time = commit.committed_datetime.strftime('%Y-%m-%d %H:%M')
                commit_summary = html.escape(commit.summary)
                commit_sha_short = commit.hexsha[:7] # Safe

                html_content += f"""
                <li class="commit-item">
                    <div class="commit-info">
                        {commit_summary} (<span class="commit-sha">{commit_sha_short}</span>) - {commit_time}
                    </div>
                    <ul class="change-list">""" # Start list for changes in this commit

                if not changes:
                    html_content += "<li class='change-item'>No file changes detected in this commit's diff.</li>"
                else:
                    # Sort changes within commit alphabetically
                    sorted_changes = sorted(changes, key=lambda c: str(c.relevant_path))
                    for change in sorted_changes:
                        change_type_char = change.change_type.value
                        if change.change_type == ChangeType.RENAMED:
                            old_p = html.escape(str(change.old_path)) if change.old_path else "N/A"
                            new_p = html.escape(str(change.new_path)) if change.new_path else "N/A"
                            path_display = f"{old_p} -&gt; {new_p}"
                        else:
                            path_display = html.escape(str(change.relevant_path))

                        html_content += f"""
                        <li class="change-item">
                            <span class="change-type change-type-{change_type_char}"> {change_type_char} </span>
                            <span class="change-path">{path_display}</span>
                        </li>""" # End change-item li
                html_content += """
                    </ul>
                </li>""" # End commit-item li
            html_content += """
                </ul>
            </div>""" # End committer-section div

    html_content += """
</body>
</html>""" # Ensure final closing tags
    return html_content

def send_email(recipient: str, subject: str, html_body: str):
    """Stub function to simulate sending an email. Prints details to log."""
    logging.info(f"--- EMAIL STUB ---")
    logging.info(f"To: {recipient}")
    logging.info(f"Subject: {subject}")
    # Log only the beginning of the body to avoid flooding logs
    logging.info(f"Body (HTML Start): {html_body[:500].replace(chr(10), ' ')}...")
    logging.info(f"--- END EMAIL STUB ---")
    # In a real scenario, replace the above with actual email sending code
    # using smtplib, requests (with an email API), etc.

# --- Main Execution ---

def main():
    logging.info("--- Starting Git Sync Script (v3 - Reporting) ---")
    sync_status_message = "Sync process started." # Initial status
    repo_name = "UnknownRepo" # Default repo name for reporting
    committer_data_for_report: CommitterChanges = defaultdict(list) # Ensure it's always defined

    repo = get_repo(REPO_PATH)
    if not repo:
        sync_status_message = "Failed: Could not access repository."
        # Try to get repo name from path even if access failed
        try: repo_name = Path(REPO_PATH).name
        except Exception: pass
        # Send manager email even on early failure if desired
        manager_html = generate_manager_html({}, REPO_PATH, sync_status_message)
        send_email(RELEASE_MANAGER_EMAIL, f"Failed Git Sync Report for {repo_name}", manager_html)
        return

    # Get repo name now that repo object exists
    try: repo_name = Path(repo.working_dir).name
    except Exception as e: logging.warning(f"Could not determine repository name from working dir: {e}")

    current_branch_name = repo.active_branch.name

    # 1. Check for remote changes, get overall diff, and get per-committer details
    local_sha, remote_sha, overall_changes, committer_data = check_remote_changes(repo, REMOTE_NAME)

    # Ensure committer_data_for_report gets populated even if check_remote_changes returns None for it
    if committer_data is not None:
         committer_data_for_report = committer_data

    # Handle errors during the check phase
    if local_sha is None or remote_sha is None or overall_changes is None:
        # Error should have been logged in check_remote_changes
        logging.error("Failed to check for remote changes properly. Aborting before pull/apply.")
        sync_status_message = "Failed: Error during remote change check (see logs for details)."
        # Send manager report about the failure
        manager_html = generate_manager_html(committer_data_for_report, REPO_PATH, sync_status_message)
        send_email(RELEASE_MANAGER_EMAIL, f"Failed Git Sync Report for {repo_name}", manager_html)
        return

    # Handle the "up-to-date" case
    if not overall_changes and local_sha == remote_sha:
        logging.info("Repository already up-to-date. No actions needed.")
        sync_status_message = "Completed: Repository already up-to-date."
        # Optionally send a "no changes" email to manager
        manager_html = generate_manager_html({}, REPO_PATH, sync_status_message) # Empty data
        send_email(RELEASE_MANAGER_EMAIL, f"Git Sync Report for {repo_name}: No Changes", manager_html)
        logging.info("--- Git Sync Script Finished ---")
        return

    # Log overall changes detected (summary)
    logging.info(f"Overall diff detected {len(overall_changes)} file changes between {local_sha[:7]} and {remote_sha[:7]}.")

    # 2. Generate and "Send" Reports (based on detected changes before pull)
    # Use committer_data_for_report which is guaranteed to be a dict
    if committer_data_for_report:
        logging.info("Generating and sending reports...")
        for committer_email, changes_list in committer_data_for_report.items():
            committer_html = generate_committer_html(committer_email, changes_list)
            subject = f"Git Sync Summary for {repo_name}"
            send_email(committer_email, subject, committer_html)

        # Determine status message based on whether detailed committer data was found
        if not committer_data: # Check original return value
             sync_status_message = f"Detected commit differences but failed to gather per-committer details. Preparing to pull and apply {len(overall_changes)} overall changes."
        else:
             sync_status_message = f"Detected {len(overall_changes)} changes across {len(committer_data_for_report)} committers. Preparing to pull and apply."

        manager_html = generate_manager_html(committer_data_for_report, REPO_PATH, sync_status_message)
        send_email(RELEASE_MANAGER_EMAIL, f"Git Sync Report for {repo_name}: Changes Detected", manager_html)
    else:
        # No committers found (e.g., only merge commits with no changes listed, or error during commit processing)
         sync_status_message = f"Detected commit differences ({local_sha[:7]}..{remote_sha[:7]}) resulting in {len(overall_changes)} overall file changes, but no specific committer details found. Preparing to pull and apply."
         manager_html = generate_manager_html({}, REPO_PATH, sync_status_message) # Empty data
         send_email(RELEASE_MANAGER_EMAIL, f"Git Sync Report for {repo_name}: Changes Detected (No Committer Detail)", manager_html)


    # 3. Pull the changes into the local repository
    if not pull_changes(repo, REMOTE_NAME, current_branch_name):
        logging.error("Pull operation failed. Mirror will not be updated.")
        sync_status_message = "Failed: Git pull operation failed (check logs for conflicts)."
        # Send updated status to manager
        manager_html = generate_manager_html(committer_data_for_report, REPO_PATH, sync_status_message)
        send_email(RELEASE_MANAGER_EMAIL, f"Failed Git Sync Report for {repo_name}: Pull Error", manager_html)
        return

    # Refresh repo object state after pull (optional but safer)
    try:
        # Re-open repo to ensure state is fresh after pull
        repo = git.Repo(REPO_PATH)
        if repo.is_dirty():
            logging.warning("Repository is dirty after pull (e.g., merge conflicts occurred). Mirror sync might be inconsistent.")
            # Update status message for final report, but don't send intermediate email unless desired
            sync_status_message = "Warning: Pull successful, but repository is dirty (merge conflicts?). Applying changes to mirror may be inconsistent."
            # Optionally notify manager again immediately
            # manager_html = generate_manager_html(committer_data_for_report, REPO_PATH, sync_status_message + " Proceeding with apply.")
            # send_email(RELEASE_MANAGER_EMAIL, f"Warning Git Sync Report for {repo_name}: Dirty Repo After Pull", manager_html)
        else:
             # Update status if repo is clean after pull
             sync_status_message = f"Pull successful. Applying {len(overall_changes)} changes to mirror."

    except Exception as e:
         logging.error(f"Failed to re-access repo after pull: {e}. Proceeding with potentially stale repo state.")
         sync_status_message = "Warning: Pull seemed successful, but failed to re-verify repo state. Proceeding with apply."


    # 4. Apply the previously calculated *overall* changes to the mirror directory
    apply_result = apply_changes_to_mirror(overall_changes, REPO_PATH, MIRROR_PATH)

    if not apply_result:
        logging.error("Failed to apply changes to the mirror directory.")
        # Use the status message potentially updated after pull check, and add apply failure info
        sync_status_message += " | Failed: Applying changes to mirror directory failed (check logs)."
        manager_html = generate_manager_html(committer_data_for_report, REPO_PATH, sync_status_message)
        send_email(RELEASE_MANAGER_EMAIL, f"Failed Git Sync Report for {repo_name}: Mirror Apply Error", manager_html)
    else:
        logging.info("Successfully applied changes to the mirror directory.")
        # Update status for final success message
        if "Warning: Pull successful, but repository is dirty" in sync_status_message:
             sync_status_message += f" | Completed: Successfully applied {len(overall_changes)} changes to mirror despite dirty repo state."
        else:
             sync_status_message = f"Completed: Successfully pulled and applied {len(overall_changes)} changes to mirror."

        # Send final success report to manager
        manager_html = generate_manager_html(committer_data_for_report, REPO_PATH, sync_status_message)
        send_email(RELEASE_MANAGER_EMAIL, f"Successful Git Sync Report for {repo_name}", manager_html)


    logging.info("--- Git Sync Script Finished ---")


if __name__ == "__main__":
    main()

```

