[Release Tool](#release-tool)  
[Generate Test FIles](#generate-test-files)  
[Executable Config](#executable-config)  
[PW Complexity](#pw-complexity)  
[Executable Config](#executable-config)  
[Example1 Arg Usage](#example1-arg-usage)  
[Rel Flow](#relflow)
[Diff Remotes](#diff-remotes)  
[Service Option 01](#service-option-01)  
[Service Option 02](#service-option-02)  
[Release Tags 01](#release-tags-01)  
[Release Tags 02](#release-tags-02)  
[Loopy](#loopy)  
[Flipper](#flipper)  
[String Complexity Check](#string-complexity-check)  
[File Copy w/Backup](#file-copy-with-backup)  
[O4 rel try](#o4-rel-try)  
[Execute Local and Remote G25](#execute-local-and-remote-g25)  
[Execute Local and Remote general](#execute-local-and-remote-general)  
[4O Repo Classes](#4o-repo-classes)  
[GK Repo Classes](#gk-repo-classes)  
[Cl37 Repo Classes](#cl37-repo-classes)  
[Find ex1](#find-ex1)
[Syntax Check AF](#syntax-check-af)  
[Aliases](#aliases)  
[Keep Alive Aliases](#keep-alive-aliases)  
[Vim force syntax](#vim-force-syntax-highlighting)  
[Bash Logging Library](#bash-logging-library)  
[IS Info](#is-info)  
[Raw CL37TH](#raw-cl37th)  
[Raw GClean Mini](#raw-gclean-mini)  
[Git Commit Jinja 01](#git-commit-jinja-01)  
[Git Commit Jinja 02](#git-commit-jinja-02) 
[Git Commit Jinja 03 O3](#git-commit-jinja-03-o3)  
[Git Commit Jinja 04 Gem25](#git-commit-jinja-04-gem25)  
[Example1 Arg Usage](#example1-arg-usage)  
[Rel Flow](#relflow)




<!-- Content from RelRel.md -->

## Release Tool
```python
#!/usr/bin/env python3
"""
Release Tool - A comprehensive utility for managing file releases between
staging and production environments in a git-based workflow.

This tool supports:
- Analyzing changes between git branches
- Safely applying changes with full backup capability
- Detailed logging and diff generation
- Email notifications to committers
- Rollback capability at both file and commit level
- Safety validation checks
- Dry run simulation mode
"""

import git
import os
import sys
import datetime
import shutil
import logging
import difflib
import smtplib
from email.mime.multipart import MIMEMultipart
from email.mime.text import MIMEText
from collections import defaultdict
import argparse

# Constants
STG_PATH = "/stg"
REAL_PATH = "/realpath"
RELEASE_TOOL_PATH = "/stg/release_tool"
BACKUP_DIR = os.path.join(RELEASE_TOOL_PATH, "backups")
LOG_DIR = os.path.join(RELEASE_TOOL_PATH, "logs")

# Create directories if they don't exist
for directory in [BACKUP_DIR, LOG_DIR]:
    if not os.path.exists(directory):
        os.makedirs(directory, exist_ok=True)

# Set up timestamped directories and files
timestamp = datetime.datetime.now().strftime("%Y%m%d_%H%M%S")
backup_dir = os.path.join(BACKUP_DIR, f"backup_{timestamp}")
os.makedirs(backup_dir, exist_ok=True)

# Set up logging
log_file = os.path.join(LOG_DIR, f"release_{timestamp}.log")
error_log_file = os.path.join(LOG_DIR, f"release_errors_{timestamp}.log")

# Configure main logger
logging.basicConfig(
    level=logging.INFO,
    format='%(asctime)s - %(levelname)s - %(message)s',
    handlers=[
        logging.FileHandler(log_file),
        logging.StreamHandler(sys.stdout)
    ]
)
logger = logging.getLogger('release_tool')

# Configure error logger
error_logger = logging.getLogger('error_logger')
error_handler = logging.FileHandler(error_log_file)
error_handler.setLevel(logging.ERROR)
error_formatter = logging.Formatter('%(asctime)s - %(levelname)s - %(message)s')
error_handler.setFormatter(error_formatter)
error_logger.addHandler(error_handler)
error_logger.setLevel(logging.ERROR)

# Create a diff summary file
diff_summary_file = os.path.join(LOG_DIR, f"diff_summary_{timestamp}.txt")


def get_change_type(status_code):
    """Determine the type of change based on git status code"""
    if status_code == "A":
        return "Added file"
    elif status_code == "D":
        return "Removed file"
    elif status_code.startswith("R"):
        return "Renamed file"
    elif status_code == "M":
        return "Changed file"
    else:
        return "Unknown change"


def create_backup(file_path):
    """Create a backup of the file in the timestamped backup directory"""
    real_file_path = file_path.replace(STG_PATH, REAL_PATH)

    if not os.path.exists(real_file_path):
        logger.warning(f"Cannot backup non-existent file: {real_file_path}")
        return False

    # Create directory structure in backup folder
    relative_path = os.path.relpath(file_path, STG_PATH)
    backup_path = os.path.join(backup_dir, relative_path)
    os.makedirs(os.path.dirname(backup_path), exist_ok=True)

    try:
        shutil.copy2(real_file_path, backup_path)
        logger.info(f"Created backup: {backup_path}")
        return True
    except Exception as e:
        error_logger.error(f"Failed to create backup of {real_file_path}: {str(e)}")
        return False


def process_file_addition(file_path, committer):
    """Process file addition by copying from staging to real path"""
    try:
        src_path = os.path.join(STG_PATH, file_path)
        dst_path = os.path.join(REAL_PATH, file_path)

        # Create directory structure if it doesn't exist
        os.makedirs(os.path.dirname(dst_path), exist_ok=True)

        # Copy the file
        shutil.copy2(src_path, dst_path)
        logger.info(f"Added file: {dst_path} (by {committer})")
        return True
    except Exception as e:
        error_logger.error(f"Failed to add file {file_path}: {str(e)}")
        return False


def process_file_removal(file_path, committer):
    """Process file removal by backing up then removing from real path"""
    try:
        real_file_path = os.path.join(REAL_PATH, file_path)

        # Backup before removal
        if create_backup(os.path.join(STG_PATH, file_path)):
            # Remove the file
            if os.path.exists(real_file_path):
                os.remove(real_file_path)
                logger.info(f"Removed file: {real_file_path} (by {committer})")
            else:
                logger.warning(f"File to remove does not exist: {real_file_path}")
            return True
        return False
    except Exception as e:
        error_logger.error(f"Failed to remove file {file_path}: {str(e)}")
        return False


def process_file_change(file_path, committer):
    """Process file change by backing up and copying from staging to real path"""
    try:
        src_path = os.path.join(STG_PATH, file_path)
        dst_path = os.path.join(REAL_PATH, file_path)

        # Backup before modification
        if create_backup(src_path):
            # Copy the file
            shutil.copy2(src_path, dst_path)
            logger.info(f"Changed file: {dst_path} (by {committer})")
            return True
        return False
    except Exception as e:
        error_logger.error(f"Failed to change file {file_path}: {str(e)}")
        return False


def process_file_rename(old_path, new_path, committer):
    """Process file rename by backing up old file and moving in real path"""
    try:
        old_real_path = os.path.join(REAL_PATH, old_path)
        new_real_path = os.path.join(REAL_PATH, new_path)

        # Backup before rename
        if create_backup(os.path.join(STG_PATH, old_path)):
            # Create directory structure for new location if needed
            os.makedirs(os.path.dirname(new_real_path), exist_ok=True)

            # Move the file
            if os.path.exists(old_real_path):
                shutil.move(old_real_path, new_real_path)
                logger.info(f"Renamed file: {old_real_path} -> {new_real_path} (by {committer})")
            else:
                # If old file doesn't exist, treat it as a new file
                process_file_addition(new_path, committer)
                logger.info(f"Old file doesn't exist, treating as addition: {new_real_path} (by {committer})")
            return True
        return False
    except Exception as e:
        error_logger.error(f"Failed to rename file from {old_path} to {new_path}: {str(e)}")
        return False


def generate_diff(file_path, repo):
    """Generate diff for a changed file"""
    try:
        # Get current branch and tracking branch
        current_branch = repo.active_branch
        tracking_branch = current_branch.tracking_branch()

        # Get diff between branches for this file
        diff_output = repo.git.diff(f"{current_branch.name}..{tracking_branch.name}", "--", file_path)
        return diff_output
    except Exception as e:
        error_logger.error(f"Failed to generate diff for {file_path}: {str(e)}")
        return f"Error generating diff: {str(e)}"


def write_diff_summary(diff_summary, changes_by_committer, detailed_diffs):
    """Write the diff summary file"""
    try:
        with open(diff_summary_file, 'w') as f:
            f.write("RELEASE DIFF SUMMARY\n")
            f.write("===================\n\n")

            f.write("CHANGES SUMMARY\n")
            f.write("--------------\n")
            for change in diff_summary:
                f.write(f"* {change}\n")

            f.write("\n\nCHANGES BY COMMITTER\n")
            f.write("--------------------\n")
            for committer, changes in changes_by_committer.items():
                f.write(f"\n{committer}:\n")
                for change in changes:
                    f.write(f"  * {change}\n")

            f.write("\n\nDETAILED DIFFS\n")
            f.write("--------------\n")
            for file_path, diff in detailed_diffs.items():
                f.write(f"\n\n--- {file_path} ---\n")
                f.write(diff)
                f.write("\n" + "-" * 80 + "\n")

        logger.info(f"Diff summary written to {diff_summary_file}")
    except Exception as e:
        error_logger.error(f"Failed to write diff summary: {str(e)}")


def prepare_committer_emails(changes_by_committer):
    """Prepare email content for each committer"""
    committer_emails = {}
    for committer, changes in changes_by_committer.items():
        email_content = f"Dear {committer},\n\n"
        email_content += "The following changes that you committed have been released:\n\n"

        for change in changes:
            email_content += f"* {change}\n"

        email_content += "\nThank you for your contributions.\n"
        email_content += "\nRegards,\nRelease Tool"

        committer_emails[committer] = email_content

    return committer_emails


def send_committer_emails(committer_emails, send_emails=False):
    """Send emails to committers with their changes"""
    if not send_emails:
        logger.info("Email sending is disabled. Would have sent emails to:")
        for committer, content in committer_emails.items():
            logger.info(f"  - {committer}")
        return

    # Email server configuration - these would be set from environment or config
    SMTP_SERVER = "smtp.example.com"
    SMTP_PORT = 587
    SMTP_USER = "release_tool@example.com"
    SMTP_PASSWORD = "password"  # In production, use secure storage

    try:
        # Connect to SMTP server
        server = smtplib.SMTP(SMTP_SERVER, SMTP_PORT)
        server.starttls()
        server.login(SMTP_USER, SMTP_PASSWORD)

        # Send an email to each committer
        for committer, content in committer_emails.items():
            # Get committer email from git log or use mapping
            # This is simplified - in practice, you'd have a mapping of committer names to email addresses
            committer_email = f"{committer.lower().replace(' ', '.')}@example.com"

            # Create message
            msg = MIMEMultipart()
            msg['From'] = SMTP_USER
            msg['To'] = committer_email
            msg['Subject'] = f"Your changes in Release {timestamp}"

            # Attach content
            msg.attach(MIMEText(content, 'plain'))

            # Send email
            server.send_message(msg)
            logger.info(f"Email sent to {committer} at {committer_email}")

        # Close connection
        server.quit()
    except Exception as e:
        error_logger.error(f"Failed to send emails: {str(e)}")


def rollback_changes(changes_processed):
    """Rollback changes in case of failure"""
    logger.warning("Initiating rollback of changes")

    rollback_failures = 0

    # Iterate through changes in reverse order
    for change in reversed(changes_processed):
        file_path = change.get("file_path")
        change_type = change.get("change_type")
        backup_path = change.get("backup_path")

        try:
            real_path = os.path.join(REAL_PATH, file_path)

            if change_type == "Added file":
                # Remove added file
                if os.path.exists(real_path):
                    os.remove(real_path)
                    logger.info(f"Rollback: Removed added file {real_path}")

            elif change_type == "Removed file":
                # Restore from backup
                if backup_path and os.path.exists(backup_path):
                    # Ensure directory exists
                    os.makedirs(os.path.dirname(real_path), exist_ok=True)
                    shutil.copy2(backup_path, real_path)
                    logger.info(f"Rollback: Restored removed file {real_path}")

            elif change_type == "Changed file":
                # Restore from backup
                if backup_path and os.path.exists(backup_path):
                    shutil.copy2(backup_path, real_path)
                    logger.info(f"Rollback: Restored changed file {real_path}")

            elif change_type == "Renamed file":
                old_path = change.get("old_path")
                old_real_path = os.path.join(REAL_PATH, old_path)

                # Remove new file
                if os.path.exists(real_path):
                    os.remove(real_path)

                # Restore old file from backup
                if backup_path and os.path.exists(backup_path):
                    # Ensure directory exists
                    os.makedirs(os.path.dirname(old_real_path), exist_ok=True)
                    shutil.copy2(backup_path, old_real_path)
                    logger.info(f"Rollback: Restored renamed file back to {old_real_path}")

        except Exception as e:
            error_logger.error(f"Rollback failed for {file_path}: {str(e)}")
            rollback_failures += 1

    if rollback_failures:
        logger.error(f"Rollback completed with {rollback_failures} failures")
    else:
        logger.info("Rollback completed successfully")


def rollback_to_commit(starting_commit_hash):
    """Rollback the entire repository to a specific commit"""
    try:
        logger.warning(f"Rolling back repository to commit {starting_commit_hash}")

        # Initialize repository object
        repo = git.Repo(STG_PATH)

        # Hard reset to the starting commit
        repo.git.reset('--hard', starting_commit_hash)

        # Re-sync the files in real path from staging
        for root, dirs, files in os.walk(STG_PATH):
            # Skip the release_tool directory
            if RELEASE_TOOL_PATH in root:
                continue

            # Get relative path
            rel_path = os.path.relpath(root, STG_PATH)
            if rel_path == '.':
                rel_path = ''

            # Create corresponding directory in real path if needed
            real_dir = os.path.join(REAL_PATH, rel_path)
            os.makedirs(real_dir, exist_ok=True)

            # Copy each file from staging to real path
            for file in files:
                stg_file = os.path.join(root, file)
                real_file = os.path.join(real_dir, file)
                shutil.copy2(stg_file, real_file)

        logger.info("Repository and real files successfully rolled back")
        return True
    except Exception as e:
        error_logger.error(f"Failed to roll back repository: {str(e)}")
        return False


def validate_release_safety(changed_files):
    """Perform safety checks before proceeding with release"""
    # Define safety checks
    critical_paths = [
        "/etc",
        "/bin",
        "/sbin",
        "/usr/bin",
        "/usr/sbin",
        "/lib",
        "/var/lib",
        # Add other critical paths
    ]

    critical_files = [
        "passwd",
        "shadow",
        "group",
        "hosts",
        # Add other critical files
    ]

    high_risk_extensions = [
        ".sh",
        ".service",
        ".socket",
        ".conf",
        # Add other high-risk extensions
    ]

    warnings = []
    fatal_issues = []

    # Check for critical paths and files
    for file_path in changed_files:
        # Check if file is in a critical path
        for path in critical_paths:
            if file_path.startswith(path):
                warnings.append(f"File {file_path} is in critical path {path}")

        # Check if file is a critical file
        filename = os.path.basename(file_path)
        if filename in critical_files:
            fatal_issues.append(f"File {file_path} is a critical system file")

        # Check if file has a high-risk extension
        ext = os.path.splitext(file_path)[1]
        if ext in high_risk_extensions:
            warnings.append(f"File {file_path} has high-risk extension {ext}")

    # Calculate statistics
    total_files = len(changed_files)
    added_files = sum(1 for info in changed_files.values() if info["status"] == "A")
    removed_files = sum(1 for info in changed_files.values() if info["status"] == "D")
    changed_files_count = sum(1 for info in changed_files.values() if info["status"] == "M")
    renamed_files = sum(1 for info in changed_files.values() if info["status"].startswith("R"))

    # Check for suspiciously large changes
    if total_files > 100:
        warnings.append(f"Large number of files being changed: {total_files}")

    if removed_files > added_files * 2:
        warnings.append(f"Suspiciously high number of removals: {removed_files} removals vs {added_files} additions")

    results = {
        "warnings": warnings,
        "fatal_issues": fatal_issues,
        "stats": {
            "total_files": total_files,
            "added_files": added_files,
            "removed_files": removed_files,
            "changed_files": changed_files_count,
            "renamed_files": renamed_files
        }
    }

    return results


def main():
    # Parse command line arguments
    parser = argparse.ArgumentParser(description="Release Tool")
    parser.add_argument("--dry-run", action="store_true", help="Perform a dry run without making actual changes")
    parser.add_argument("--no-emails", action="store_true", help="Don't send emails to committers")
    parser.add_argument("--force", action="store_true", help="Force release even with warnings")
    parser.add_argument("--skip-safety-checks", action="store_true", help="Skip safety validation checks")

    args = parser.parse_args()

    # Track changes for summary
    diff_summary = []
    changes_by_committer = defaultdict(list)
    detailed_diffs = {}
    changes_processed = []

    logger.info("Starting release process")
    if args.dry_run:
        logger.info("DRY RUN MODE - No actual changes will be made")

    try:
        # Initialize repository object for the STG directory
        repo = git.Repo(STG_PATH)

        # Get current branch
        current_branch = repo.active_branch
        logger.info(f"Current branch: {current_branch.name}")

        # Record the current commit hash for potential rollback
        starting_commit_hash = repo.head.commit.hexsha
        logger.info(f"Starting commit: {starting_commit_hash}")

        # Get remote tracking branch
        tracking_branch = current_branch.tracking_branch()
        if tracking_branch is None:
            error_msg = f"No tracking branch found for {current_branch.name}"
            logger.error(error_msg)
            return 1

        remote_name = tracking_branch.remote_name
        remote_branch_name = tracking_branch.remote_head
        logger.info(f"Remote branch: {remote_name}/{remote_branch_name}")

        # Fetch latest changes from remote
        remote = repo.remote(name=remote_name)
        remote.fetch()

        # Get the latest commit in local and remote branches
        local_commit = repo.commit(current_branch.name)
        remote_commit = repo.commit(tracking_branch.name)

        # Check if they're the same
        if local_commit.hexsha == remote_commit.hexsha:
            logger.info("Local and remote branches are in sync. No changes to process.")
            return 0

        logger.info("Processing changes between local and remote branches")

        # Use git diff to get the changes between local and remote
        diff_output = repo.git.diff(f"{current_branch.name}..{tracking_branch.name}", name_status=True)

        # Build a dictionary of files and their changes
        changed_files = {}

        for line in diff_output.splitlines():
            parts = line.split("\t")
            status_code = parts[0]

            if status_code.startswith("R"):  # Renamed file
                old_path = parts[1]
                new_path = parts[2]
                changed_files[new_path] = {
                    "status": status_code,
                    "old_path": old_path
                }
            else:
                file_path = parts[1]
                changed_files[file_path] = {
                    "status": status_code
                }

        # Run safety validation checks
        if not args.skip_safety_checks:
            safety_results = validate_release_safety(changed_files)

            # Log warnings
            for warning in safety_results["warnings"]:
                logger.warning(f"Safety warning: {warning}")

            # Handle fatal issues
            if safety_results["fatal_issues"] and not args.force:
                for issue in safety_results["fatal_issues"]:
                    logger.error(f"Fatal issue: {issue}")
                logger.error("Release aborted due to fatal issues. Use --force to override.")
                return 1
            elif safety_results["fatal_issues"] and args.force:
                logger.warning("Proceeding despite fatal issues due to --force flag")

            # Log statistics
            stats = safety_results["stats"]
            logger.info(f"Release statistics: {stats['total_files']} total files "
                        f"({stats['added_files']} added, {stats['removed_files']} removed, "
                        f"{stats['changed_files']} changed, {stats['renamed_files']} renamed)")

        # Get all commits between local and remote
        commits = list(repo.iter_commits(f"{current_branch.name}..{tracking_branch.name}"))

        # Associate committers with changed files
        for commit in commits:
            # Skip merge commits as they can confuse the analysis
            if len(commit.parents) > 1:
                continue

            # Get the diffs for this commit
            if commit.parents:
                parent = commit.parents[0]
                diffs = parent.diff(commit)

                for diff in diffs:
                    # Determine the key to use for lookup
                    lookup_path = None

                    if diff.new_file:
                        lookup_path = diff.b_path
                    elif diff.deleted_file:
                        lookup_path = diff.a_path
                    elif diff.renamed:
                        lookup_path = diff.b_path
                    else:  # Changed file
                        lookup_path = diff.b_path

                    # If this file is in our changed_files dict, update with committer info
                    if lookup_path in changed_files and "committer" not in changed_files[lookup_path]:
                        changed_files[lookup_path]["committer"] = commit.committer.name
                        changed_files[lookup_path]["committer_email"] = commit.committer.email

        # Process each changed file
        success = True
        for file_path, info in changed_files.items():
            status_code = info["status"]
            change_type = get_change_type(status_code)
            committer = info.get("committer", "Unknown")

            if change_type == "Renamed file":
                old_path = info["old_path"]
                message = f"{change_type}: {old_path} -> {file_path} by {committer}"
                logger.info(message)
                diff_summary.append(message)
                changes_by_committer[committer].append(message)

                # Record the change we're about to make
                change_record = {
                    "file_path": file_path,
                    "old_path": old_path,
                    "change_type": change_type,
                    "committer": committer
                }

                # Create backup and save backup path
                real_old_path = os.path.join(REAL_PATH, old_path)
                if os.path.exists(real_old_path):
                    backup_path = os.path.join(backup_dir, old_path)
                    os.makedirs(os.path.dirname(backup_path), exist_ok=True)
                    shutil.copy2(real_old_path, backup_path)
                    change_record["backup_path"] = backup_path

                # Process the rename
                if not args.dry_run:
                    if not process_file_rename(old_path, file_path, committer):
                        success = False

                # Add to processed changes
                changes_processed.append(change_record)

            else:
                message = f"{change_type}: {file_path} by {committer}"
                logger.info(message)
                diff_summary.append(message)
                changes_by_committer[committer].append(message)

                # Record the change we're about to make
                change_record = {
                    "file_path": file_path,
                    "change_type": change_type,
                    "committer": committer
                }

                # Generate detailed diff if it's a changed file
                if change_type == "Changed file":
                    diff_content = generate_diff(file_path, repo)
                    detailed_diffs[file_path] = diff_content

                    # Create backup and save backup path
                    real_file_path = os.path.join(REAL_PATH, file_path)
                    if os.path.exists(real_file_path):
                        backup_path = os.path.join(backup_dir, file_path)
                        os.makedirs(os.path.dirname(backup_path), exist_ok=True)
                        shutil.copy2(real_file_path, backup_path)
                        change_record["backup_path"] = backup_path

                elif change_type == "Removed file":
                    # Create backup and save backup path
                    real_file_path = os.path.join(REAL_PATH, file_path)
                    if os.path.exists(real_file_path):
                        backup_path = os.path.join(backup_dir, file_path)
                        os.makedirs(os.path.dirname(backup_path), exist_ok=True)
                        shutil.copy2(real_file_path, backup_path)
                        change_record["backup_path"] = backup_path

                # Add to processed changes before actual processing
                changes_processed.append(change_record)

                # Process the change
                if not args.dry_run:
                    if change_type == "Added file":
                        if not process_file_addition(file_path, committer):
                            success = False
                    elif change_type == "Removed file":
                        if not process_file_removal(file_path, committer):
                            success = False
                    elif change_type == "Changed file":
                        if not process_file_change(file_path, committer):
                            success = False

        # If we had failures and changes were made, attempt rollback
        if not success and not args.dry_run and changes_processed:
            logger.error("Some changes failed to apply. Initiating rollback.")
            if rollback_to_commit(starting_commit_hash):
                logger.info("Rollback to previous commit state successful")
            else:
                # Fall back to file-by-file rollback if git rollback fails
                logger.warning("Git rollback failed, attempting file-by-file rollback")
                rollback_changes(changes_processed)
            return 1

        # Write diff summary
        write_diff_summary(diff_summary, changes_by_committer, detailed_diffs)

        # Prepare committer emails and send if not disabled
        committer_emails = prepare_committer_emails(changes_by_committer)
        send_committer_emails(committer_emails, not args.no_emails and not args.dry_run)

        if args.dry_run:
            logger.info("Dry run completed successfully. No changes were made.")
        else:
            logger.info(f"Release completed successfully. {len(diff_summary)} changes processed.")

        return 0

    except git.exc.InvalidGitRepositoryError:
        error_msg = f"Error: {STG_PATH} is not a git repository"
        logger.error(error_msg)
        error_logger.error(error_msg)
        return 1
    except Exception as e:
        error_msg = f"An unexpected error occurred: {str(e)}"
        logger.error(error_msg)
        error_logger.error(error_msg)

        # If changes were made, attempt rollback
        if not args.dry_run:
            logger.error("Initiating rollback due to unexpected error")
            if rollback_to_commit(starting_commit_hash):
                logger.info("Rollback to previous commit state successful")
            else:
                # Fall back to file-by-file rollback if git rollback fails
                logger.warning("Git rollback failed, attempting file-by-file rollback")
                rollback_changes(changes_processed)

        return 1


if __name__ == "__main__":
    sys.exit(main())


```

## Generate Test Files
```python
#!/usr/bin/env python3

import os
import sys
import argparse
import random
import string
import json
import logging
from datetime import datetime
import git
from pathlib import Path

# Configure logging
logging.basicConfig(level=logging.INFO, format='%(levelname)s: %(message)s')
logger = logging.getLogger(__name__)


class TestFileGenerator:
    TEST_FILE_PREFIX: str = 'testgen_'
    CONFIG_FILE: str = 'testgen_config.json'

    FILE_TEMPLATES = {
        'sh': '''#!/bin/bash
# Test shell script generated at {timestamp}
echo "Test script running"
{test_content}
''',
        'sql': '''-- Test SQL script generated at {timestamp}
SELECT 'Test query' AS test_column;
{test_content}
''',
        'pl': '''#!/usr/bin/perl
# Test Perl script generated at {timestamp}
use strict;
use warnings;
print "Test Perl script\\n";
{test_content}
''',
        'py': '''#!/usr/bin/env python3
# Test Python script generated at {timestamp}
def test_function():
    print("Test function")
{test_content}
''',
        'java': '''// Test Java class generated at {timestamp}
public class TestClass_{random_id} {{
    public static void main(String[] args) {{
        System.out.println("Test Java class");
        {test_content}
    }}
}}
'''
    }

    FILE_EXTENSIONS = {
        'sh': '.sh',
        'sql': '.sql',
        'pl': '.pl',
        'py': '.py',
        'java': '.java'
    }

    def __init__(self, config_path: str = None) -> None:
        self.config = self._load_config(config_path)
        try:
            self.repo = git.Repo(search_parent_directories=True)
        except git.InvalidGitRepositoryError as e:
            logger.error("Not a valid git repository: %s", e)
            self.repo = None

    def _load_config(self, config_path: str = None) -> dict:
        """
        Load or create configuration file with directory mappings.
        If the config file exists but contains invalid JSON, default settings are used.
        """
        default_config = {
            'mappings': {
                'sh': ['scripts/', 'bin/'],
                'sql': ['sql/', 'database/queries/'],
                'pl': ['perl/', 'scripts/'],
                'py': ['python/', 'src/python/'],
                'java': ['src/java/', 'java/']
            },
            'output_base': './'
        }

        config_file_path = Path(config_path) if config_path else Path(self.CONFIG_FILE)
        if config_file_path.exists():
            try:
                with config_file_path.open('r') as f:
                    config = json.load(f)
                    logger.info("Loaded configuration from %s", config_file_path)
                    return config
            except json.JSONDecodeError as e:
                logger.error("Invalid JSON in config file %s: %s. Using default configuration.", config_file_path, e)
        else:
            logger.info("Config file not found. Creating default config at %s", config_file_path)

        # Write default config
        try:
            with config_file_path.open('w') as f:
                json.dump(default_config, f, indent=2)
        except Exception as e:
            logger.error("Error writing default config file: %s", e)
        return default_config

    def _generate_random_content(self, lines: int = 5) -> str:
        """
        Generate random content for test files.
        """
        content = []
        for _ in range(lines):
            random_str = ''.join(random.choices(string.ascii_letters + string.digits, k=20))
            content.append(f'# Test content: {random_str}')
        return '\n'.join(content)

    def _get_random_mapping(self, file_type: str) -> str:
        """
        Get a random directory mapping for a file type from the configuration.
        """
        mappings = self.config.get('mappings', {}).get(file_type, [])
        return random.choice(mappings) if mappings else ''

    def generate_test_file(self, file_type: str, count: int = 1, commit: bool = False) -> None:
        """
        Generate new test files of specified type.
        Valid file types are: sh, sql, pl, py, java.
        """
        if file_type not in self.FILE_TEMPLATES:
            logger.error("Invalid file type '%s'. Supported types: %s", file_type, list(self.FILE_TEMPLATES.keys()))
            return

        timestamp = datetime.now().strftime('%Y%m%d_%H%M%S')
        output_base = Path(self.config.get('output_base', './'))

        for _ in range(count):
            random_id = ''.join(random.choices(string.ascii_letters + string.digits, k=8))
            ext = self.FILE_EXTENSIONS.get(file_type, '')
            filename = f"{self.TEST_FILE_PREFIX}{file_type}_{random_id}{ext}"

            # Get output directory using the mapping from config
            mapping = self._get_random_mapping(file_type)
            output_dir = output_base / mapping
            try:
                output_dir.mkdir(parents=True, exist_ok=True)
            except Exception as e:
                logger.error("Failed to create directory %s: %s", output_dir, e)
                continue

            filepath = output_dir / filename

            # Generate content from the template
            template = self.FILE_TEMPLATES[file_type]
            content = template.format(
                timestamp=timestamp,
                random_id=random_id,
                test_content=self._generate_random_content()
            )

            try:
                with filepath.open('w') as f:
                    f.write(content)
                logger.info("Generated: %s", filepath)
            except Exception as e:
                logger.error("Error writing file %s: %s", filepath, e)
                continue

            if commit and self.repo:
                self._commit_file(filepath, "add")

    def modify_test_file(self, count: int = 1, commit: bool = False) -> None:
        """
        Modify existing test files by appending modification timestamp and random content.
        """
        test_files = self._find_test_files()
        if not test_files:
            logger.info("No test files found to modify")
            return

        files_to_modify = random.sample(test_files, min(count, len(test_files)))

        for filepath in files_to_modify:
            try:
                with filepath.open('a') as f:
                    f.write(f"\n# Modified at {datetime.now().strftime('%Y%m%d_%H%M%S')}\n")
                    f.write(self._generate_random_content())
                logger.info("Modified: %s", filepath)
            except Exception as e:
                logger.error("Error modifying file %s: %s", filepath, e)
                continue

            if commit and self.repo:
                self._commit_file(filepath, "modify")

    def remove_test_file(self, count: int = 1, commit: bool = False) -> None:
        """
        Remove a specified number of existing test files.
        """
        test_files = self._find_test_files()
        if not test_files:
            logger.info("No test files found to remove")
            return

        files_to_remove = random.sample(test_files, min(count, len(test_files)))

        for filepath in files_to_remove:
            try:
                filepath.unlink()
                logger.info("Removed: %s", filepath)
            except Exception as e:
                logger.error("Error removing file %s: %s", filepath, e)
                continue

            if commit and self.repo:
                self._commit_file(filepath, "remove")

    def _find_test_files(self) -> list[Path]:
        """
        Find all test files in the output base directory based on the naming convention.
        """
        output_base = Path(self.config.get('output_base', './'))
        # Look for files starting with the test file prefix
        test_files = list(output_base.rglob(f"{self.TEST_FILE_PREFIX}*"))
        return test_files

    def _commit_file(self, filepath: Path, action: str) -> None:
        """
        Commit changes to the git repository.
        Uses 'git rm' to stage removals and 'git add' for additions or modifications.
        """
        try:
            if action == "remove":
                self.repo.git.rm(str(filepath))
            else:
                self.repo.git.add(str(filepath))
            self.repo.git.commit(m=f"Test file {action}: {filepath.name}")
            logger.info("Committed %s of %s", action, filepath)
        except Exception as e:
            logger.error("Error committing %s: %s", filepath, e)

    def cleanup_all(self, commit: bool = False) -> None:
        """
        Remove all test files.
        """
        test_files = self._find_test_files()
        for filepath in test_files:
            try:
                filepath.unlink()
                logger.info("Cleaned up: %s", filepath)
            except Exception as e:
                logger.error("Error cleaning up file %s: %s", filepath, e)
                continue
            if commit and self.repo:
                self._commit_file(filepath, "remove")


def main() -> None:
    parser = argparse.ArgumentParser(description='Test file generator for release process testing')
    parser.add_argument('--config', help='Path to configuration file')
    parser.add_argument('--generate', nargs=2, action='append', metavar=('TYPE', 'COUNT'),
                        help='Generate COUNT new test files of TYPE (sh, sql, pl, py, java)')

    parser.add_argument('--modify', type=int, help='Modify COUNT existing test files')
    parser.add_argument('--remove', type=int, help='Remove COUNT existing test files')
    parser.add_argument('--cleanup', action='store_true', help='Remove all test files')
    parser.add_argument('--commit', action='store_true', help='Commit changes to git')

    args = parser.parse_args()

    generator = TestFileGenerator(args.config)

    if args.generate:
        for file_type, count in args.generate:
            try:
                generator.generate_test_file(file_type, int(count), args.commit)
            except ValueError as e:
                logger.error("Invalid count value: %s", e)

    if args.modify:
        generator.modify_test_file(args.modify, args.commit)

    if args.remove:
        generator.remove_test_file(args.remove, args.commit)

    if args.cleanup:
        generator.cleanup_all(args.commit)


if __name__ == '__main__':
    main()

```

<!-- Content from Relwork-cl7t.md -->



Using python and the gitpython library, create a script that examines the current branch of the local repository in the current directory and compares against the branch in the remote. It should iterate over change in the remote and print out the type of change such as added file, removed file, changed file etc and the file name along with the commiter for the change. This will be the beginning of the main loop in a release tool that will be used to perform file releases on a rather large file tree. For now, just stub the functions that would be used to perform actual changes and print out the above information for each. 

Here is some additional information.  The local repo is under directory /stg and the real files under directory /realpath . The directory and file structures under those paths are exactly the same  except the tree under /stg/relase_tool which is where all the release code will be located and also has backup and log directories.  Any action that modifies an file in anyway should first create a backup of the file (use timestamped backup directories uder /stg/release_tool/backups. All activities should be logged to timestamped log files under /stg/release_tool/logs. Additionally, create a diff file for each release which summarizes the changes and contains a lower section with full diffs of the changes. For new files or deleted files then the full diffs are not needed but record in summary. Keep track of changes for each commiter in a manner that allows us to email the changes made by that committer to them after the release is complete. In the event of failures then try to continue as much as possible but record all details in a seperate log file. 

```python
```python
import git
import os
import sys
import datetime
import shutil
import logging
import difflib
import smtplib
from email.mime.multipart import MIMEMultipart
from email.mime.text import MIMEText
from collections import defaultdict

# Constants
STG_PATH = "/stg"
REAL_PATH = "/realpath"
RELEASE_TOOL_PATH = "/stg/release_tool"
BACKUP_DIR = os.path.join(RELEASE_TOOL_PATH, "backups")
LOG_DIR = os.path.join(RELEASE_TOOL_PATH, "logs")

# Create directories if they don't exist
for directory in [BACKUP_DIR, LOG_DIR]:
    if not os.path.exists(directory):
        os.makedirs(directory, exist_ok=True)

# Set up timestamped directories and files
timestamp = datetime.datetime.now().strftime("%Y%m%d_%H%M%S")
backup_dir = os.path.join(BACKUP_DIR, f"backup_{timestamp}")
os.makedirs(backup_dir, exist_ok=True)

# Set up logging
log_file = os.path.join(LOG_DIR, f"release_{timestamp}.log")
error_log_file = os.path.join(LOG_DIR, f"release_errors_{timestamp}.log")

# Configure main logger
logging.basicConfig(
    level=logging.INFO,
    format='%(asctime)s - %(levelname)s - %(message)s',
    handlers=[
        logging.FileHandler(log_file),
        logging.StreamHandler(sys.stdout)
    ]
)
logger = logging.getLogger('release_tool')

# Configure error logger
error_logger = logging.getLogger('error_logger')
error_handler = logging.FileHandler(error_log_file)
error_handler.setLevel(logging.ERROR)
error_formatter = logging.Formatter('%(asctime)s - %(levelname)s - %(message)s')
error_handler.setFormatter(error_formatter)
error_logger.addHandler(error_handler)
error_logger.setLevel(logging.ERROR)

# Create a diff summary file
diff_summary_file = os.path.join(LOG_DIR, f"diff_summary_{timestamp}.txt")

def get_change_type(status_code):
    """Determine the type of change based on git status code"""
    if status_code == "A":
        return "Added file"
    elif status_code == "D":
        return "Removed file"
    elif status_code.startswith("R"):
        return "Renamed file"
    elif status_code == "M":
        return "Changed file"
    else:
        return "Unknown change"

def create_backup(file_path):
    """Create a backup of the file in the timestamped backup directory"""
    real_file_path = file_path.replace(STG_PATH, REAL_PATH)
    
    if not os.path.exists(real_file_path):
        logger.warning(f"Cannot backup non-existent file: {real_file_path}")
        return False
    
    # Create directory structure in backup folder
    relative_path = os.path.relpath(file_path, STG_PATH)
    backup_path = os.path.join(backup_dir, relative_path)
    os.makedirs(os.path.dirname(backup_path), exist_ok=True)
    
    try:
        shutil.copy2(real_file_path, backup_path)
        logger.info(f"Created backup: {backup_path}")
        return True
    except Exception as e:
        error_logger.error(f"Failed to create backup of {real_file_path}: {str(e)}")
        return False

def process_file_addition(file_path, committer):
    """Process file addition by copying from staging to real path"""
    try:
        src_path = os.path.join(STG_PATH, file_path)
        dst_path = os.path.join(REAL_PATH, file_path)
        
        # Create directory structure if it doesn't exist
        os.makedirs(os.path.dirname(dst_path), exist_ok=True)
        
        # Copy the file
        shutil.copy2(src_path, dst_path)
        logger.info(f"Added file: {dst_path} (by {committer})")
        return True
    except Exception as e:
        error_logger.error(f"Failed to add file {file_path}: {str(e)}")
        return False

def process_file_removal(file_path, committer):
    """Process file removal by backing up then removing from real path"""
    try:
        real_file_path = os.path.join(REAL_PATH, file_path)
        
        # Backup before removal
        if create_backup(os.path.join(STG_PATH, file_path)):
            # Remove the file
            if os.path.exists(real_file_path):
                os.remove(real_file_path)
                logger.info(f"Removed file: {real_file_path} (by {committer})")
            else:
                logger.warning(f"File to remove does not exist: {real_file_path}")
            return True
        return False
    except Exception as e:
        error_logger.error(f"Failed to remove file {file_path}: {str(e)}")
        return False

def process_file_change(file_path, committer):
    """Process file change by backing up and copying from staging to real path"""
    try:
        src_path = os.path.join(STG_PATH, file_path)
        dst_path = os.path.join(REAL_PATH, file_path)
        
        # Backup before modification
        if create_backup(src_path):
            # Copy the file
            shutil.copy2(src_path, dst_path)
            logger.info(f"Changed file: {dst_path} (by {committer})")
            return True
        return False
    except Exception as e:
        error_logger.error(f"Failed to change file {file_path}: {str(e)}")
        return False

def process_file_rename(old_path, new_path, committer):
    """Process file rename by backing up old file and moving in real path"""
    try:
        old_real_path = os.path.join(REAL_PATH, old_path)
        new_real_path = os.path.join(REAL_PATH, new_path)
        
        # Backup before rename
        if create_backup(os.path.join(STG_PATH, old_path)):
            # Create directory structure for new location if needed
            os.makedirs(os.path.dirname(new_real_path), exist_ok=True)
            
            # Move the file
            if os.path.exists(old_real_path):
                shutil.move(old_real_path, new_real_path)
                logger.info(f"Renamed file: {old_real_path} -> {new_real_path} (by {committer})")
            else:
                # If old file doesn't exist, treat it as a new file
                process_file_addition(new_path, committer)
                logger.info(f"Old file doesn't exist, treating as addition: {new_real_path} (by {committer})")
            return True
        return False
    except Exception as e:
        error_logger.error(f"Failed to rename file from {old_path} to {new_path}: {str(e)}")
        return False

def generate_diff(file_path, repo):
    """Generate diff for a changed file"""
    try:
        # Get current branch and tracking branch
        current_branch = repo.active_branch
        tracking_branch = current_branch.tracking_branch()
        
        # Get diff between branches for this file
        diff_output = repo.git.diff(f"{current_branch.name}..{tracking_branch.name}", "--", file_path)
        return diff_output
    except Exception as e:
        error_logger.error(f"Failed to generate diff for {file_path}: {str(e)}")
        return f"Error generating diff: {str(e)}"

def write_diff_summary(diff_summary, changes_by_committer, detailed_diffs):
    """Write the diff summary file"""
    try:
        with open(diff_summary_file, 'w') as f:
            f.write("RELEASE DIFF SUMMARY\n")
            f.write("===================\n\n")
            
            f.write("CHANGES SUMMARY\n")
            f.write("--------------\n")
            for change in diff_summary:
                f.write(f"* {change}\n")
            
            f.write("\n\nCHANGES BY COMMITTER\n")
            f.write("--------------------\n")
            for committer, changes in changes_by_committer.items():
                f.write(f"\n{committer}:\n")
                for change in changes:
                    f.write(f"  * {change}\n")
            
            f.write("\n\nDETAILED DIFFS\n")
            f.write("--------------\n")
            for file_path, diff in detailed_diffs.items():
                f.write(f"\n\n--- {file_path} ---\n")
                f.write(diff)
                f.write("\n" + "-" * 80 + "\n")
        
        logger.info(f"Diff summary written to {diff_summary_file}")
    except Exception as e:
        error_logger.error(f"Failed to write diff summary: {str(e)}")

def prepare_committer_emails(changes_by_committer):
    """Prepare email content for each committer"""
    committer_emails = {}
    for committer, changes in changes_by_committer.items():
        email_content = f"Dear {committer},\n\n"
        email_content += "The following changes that you committed have been released:\n\n"
        
        for change in changes:
            email_content += f"* {change}\n"
        
        email_content += "\nThank you for your contributions.\n"
        email_content += "\nRegards,\nRelease Tool"
        
        committer_emails[committer] = email_content
    
    return committer_emails

def main():
    # Track changes for summary
    diff_summary = []
    changes_by_committer = defaultdict(list)
    detailed_diffs = {}
    
    logger.info("Starting release process")
    
    try:
        # Initialize repository object for the STG directory
        repo = git.Repo(STG_PATH)
        
        # Get current branch
        current_branch = repo.active_branch
        logger.info(f"Current branch: {current_branch.name}")
        
        # Get remote tracking branch
        tracking_branch = current_branch.tracking_branch()
        if tracking_branch is None:
            error_msg = f"No tracking branch found for {current_branch.name}"
            logger.error(error_msg)
            return 1
        
        remote_name = tracking_branch.remote_name
        remote_branch_name = tracking_branch.remote_head
        logger.info(f"Remote branch: {remote_name}/{remote_branch_name}")
        
        # Fetch latest changes from remote
        remote = repo.remote(name=remote_name)
        remote.fetch()
        
        # Get the latest commit in local and remote branches
        local_commit = repo.commit(current_branch.name)
        remote_commit = repo.commit(tracking_branch.name)
        
        # Check if they're the same
        if local_commit.hexsha == remote_commit.hexsha:
            logger.info("Local and remote branches are in sync. No changes to process.")
            return 0
        
        logger.info("Processing changes between local and remote branches")

        # Use git diff to get the changes between local and remote
        diff_output = repo.git.diff(f"{current_branch.name}..{tracking_branch.name}", name_status=True)
        
        # Build a dictionary of files and their changes
        changed_files = {}
        
        for line in diff_output.splitlines():
            parts = line.split("\t")
            status_code = parts[0]
            
            if status_code.startswith("R"):  # Renamed file
                old_path = parts[1]
                new_path = parts[2]
                changed_files[new_path] = {
                    "status": status_code,
                    "old_path": old_path
                }
            else:
                file_path = parts[1]
                changed_files[file_path] = {
                    "status": status_code
                }
        
        # Get all commits between local and remote
        commits = list(repo.iter_commits(f"{current_branch.name}..{tracking_branch.name}"))
        
        # Associate committers with changed files
        for commit in commits:
            # Skip merge commits as they can confuse the analysis
            if len(commit.parents) > 1:
                continue
                
            # Get the diffs for this commit
            if commit.parents:
                parent = commit.parents[0]
                diffs = parent.diff(commit)
                
                for diff in diffs:
                    # Determine the key to use for lookup
                    lookup_path = None
                    
                    if diff.new_file:
                        lookup_path = diff.b_path
                    elif diff.deleted_file:
                        lookup_path = diff.a_path
                    elif diff.renamed:
                        lookup_path = diff.b_path
                    else:  # Changed file
                        lookup_path = diff.b_path
                    
                    # If this file is in our changed_files dict, update with committer info
                    if lookup_path in changed_files and "committer" not in changed_files[lookup_path]:
                        changed_files[lookup_path]["committer"] = commit.committer.name
                        changed_files[lookup_path]["committer_email"] = commit.committer.email
        
        # Process each changed file
        for file_path, info in changed_files.items():
            status_code = info["status"]
            change_type = get_change_type(status_code)
            committer = info.get("committer", "Unknown")
            
            if change_type == "Renamed file":
                old_path = info["old_path"]
                message = f"{change_type}: {old_path} -> {file_path} by {committer}"
                logger.info(message)
                diff_summary.append(message)
                changes_by_committer[committer].append(message)
                
                process_file_rename(old_path, file_path, committer)
            else:
                message = f"{change_type}: {file_path} by {committer}"
                logger.info(message)
                diff_summary.append(message)
                changes_by_committer[committer].append(message)
                
                # Generate detailed diff if it's a changed file
                if change_type == "Changed file":
                    diff_content = generate_diff(file_path, repo)
                    detailed_diffs[file_path] = diff_content
                
                if change_type == "Added file":
                    process_file_addition(file_path, committer)
                elif change_type == "Removed file":
                    process_file_removal(file_path, committer)
                elif change_type == "Changed file":
                    process_file_change(file_path, committer)
        
        # Write diff summary
        write_diff_summary(diff_summary, changes_by_committer, detailed_diffs)
        
        # Prepare committer emails (not sending them yet)
        committer_emails = prepare_committer_emails(changes_by_committer)
        
        logger.info(f"Release completed successfully. {len(diff_summary)} changes processed.")
        return 0
        
    except git.exc.InvalidGitRepositoryError:
        error_msg = f"Error: {STG_PATH} is not a git repository"
        logger.error(error_msg)
        error_logger.error(error_msg)
        return 1
    except Exception as e:
        error_msg = f"An unexpected error occurred: {str(e)}"
        logger.error(error_msg)
        error_logger.error(error_msg)
        return 1

if __name__ == "__main__":
    sys.exit(main())
```

Would you like me to explain or break down the code?
```python
```python
# Email functionality to send changes to committers
def send_committer_emails(committer_emails, send_emails=False):
    """Send emails to committers with their changes"""
    if not send_emails:
        logger.info("Email sending is disabled. Would have sent emails to:")
        for committer, content in committer_emails.items():
            logger.info(f"  - {committer}")
        return

    # Email server configuration - these would be set from environment or config
    SMTP_SERVER = "smtp.example.com"
    SMTP_PORT = 587
    SMTP_USER = "release_tool@example.com"
    SMTP_PASSWORD = "password"  # In production, use secure storage
    
    try:
        # Connect to SMTP server
        server = smtplib.SMTP(SMTP_SERVER, SMTP_PORT)
        server.starttls()
        server.login(SMTP_USER, SMTP_PASSWORD)
        
        # Send an email to each committer
        for committer, content in committer_emails.items():
            # Get committer email from git log or use mapping
            # This is simplified - in practice, you'd have a mapping of committer names to email addresses
            committer_email = f"{committer.lower().replace(' ', '.')}@example.com"
            
            # Create message
            msg = MIMEMultipart()
            msg['From'] = SMTP_USER
            msg['To'] = committer_email
            msg['Subject'] = f"Your changes in Release {timestamp}"
            
            # Attach content
            msg.attach(MIMEText(content, 'plain'))
            
            # Send email
            server.send_message(msg)
            logger.info(f"Email sent to {committer} at {committer_email}")
        
        # Close connection
        server.quit()
    except Exception as e:
        error_logger.error(f"Failed to send emails: {str(e)}")

def rollback_changes(changes_processed):
    """Rollback changes in case of failure"""
    logger.warning("Initiating rollback of changes")
    
    rollback_failures = 0
    
    # Iterate through changes in reverse order
    for change in reversed(changes_processed):
        file_path = change.get("file_path")
        change_type = change.get("change_type")
        backup_path = change.get("backup_path")
        
        try:
            real_path = os.path.join(REAL_PATH, file_path)
            
            if change_type == "Added file":
                # Remove added file
                if os.path.exists(real_path):
                    os.remove(real_path)
                    logger.info(f"Rollback: Removed added file {real_path}")
                
            elif change_type == "Removed file":
                # Restore from backup
                if backup_path and os.path.exists(backup_path):
                    # Ensure directory exists
                    os.makedirs(os.path.dirname(real_path), exist_ok=True)
                    shutil.copy2(backup_path, real_path)
                    logger.info(f"Rollback: Restored removed file {real_path}")
                
            elif change_type == "Changed file":
                # Restore from backup
                if backup_path and os.path.exists(backup_path):
                    shutil.copy2(backup_path, real_path)
                    logger.info(f"Rollback: Restored changed file {real_path}")
                
            elif change_type == "Renamed file":
                old_path = change.get("old_path")
                old_real_path = os.path.join(REAL_PATH, old_path)
                
                # Remove new file
                if os.path.exists(real_path):
                    os.remove(real_path)
                
                # Restore old file from backup
                if backup_path and os.path.exists(backup_path):
                    # Ensure directory exists
                    os.makedirs(os.path.dirname(old_real_path), exist_ok=True)
                    shutil.copy2(backup_path, old_real_path)
                    logger.info(f"Rollback: Restored renamed file back to {old_real_path}")
                
        except Exception as e:
            error_logger.error(f"Rollback failed for {file_path}: {str(e)}")
            rollback_failures += 1
    
    if rollback_failures:
        logger.error(f"Rollback completed with {rollback_failures} failures")
    else:
        logger.info("Rollback completed successfully")

def validate_release_safety(changed_files):
    """Perform safety checks before proceeding with release"""
    # Define safety checks
    critical_paths = [
        "/etc",
        "/bin",
        "/sbin",
        "/usr/bin",
        "/usr/sbin",
        "/lib",
        "/var/lib",
        # Add other critical paths
    ]
    
    critical_files = [
        "passwd",
        "shadow",
        "group",
        "hosts",
        # Add other critical files
    ]
    
    high_risk_extensions = [
        ".sh",
        ".service",
        ".socket",
        ".conf",
        # Add other high-risk extensions
    ]
    
    warnings = []
    fatal_issues = []
    
    # Check for critical paths and files
    for file_path in changed_files:
        # Check if file is in a critical path
        for path in critical_paths:
            if file_path.startswith(path):
                warnings.append(f"File {file_path} is in critical path {path}")
        
        # Check if file is a critical file
        filename = os.path.basename(file_path)
        if filename in critical_files:
            fatal_issues.append(f"File {file_path} is a critical system file")
        
        # Check if file has a high-risk extension
        ext = os.path.splitext(file_path)[1]
        if ext in high_risk_extensions:
            warnings.append(f"File {file_path} has high-risk extension {ext}")
    
    # Calculate statistics
    total_files = len(changed_files)
    added_files = sum(1 for info in changed_files.values() if info["status"] == "A")
    removed_files = sum(1 for info in changed_files.values() if info["status"] == "D")
    changed_files_count = sum(1 for info in changed_files.values() if info["status"] == "M")
    renamed_files = sum(1 for info in changed_files.values() if info["status"].startswith("R"))
    
    # Check for suspiciously large changes
    if total_files > 100:
        warnings.append(f"Large number of files being changed: {total_files}")
    
    if removed_files > added_files * 2:
        warnings.append(f"Suspiciously high number of removals: {removed_files} removals vs {added_files} additions")
    
    results = {
        "warnings": warnings,
        "fatal_issues": fatal_issues,
        "stats": {
            "total_files": total_files,
            "added_files": added_files,
            "removed_files": removed_files,
            "changed_files": changed_files_count,
            "renamed_files": renamed_files
        }
    }
    
    return results

def main():
    # Parse command line arguments
    import argparse
    
    parser = argparse.ArgumentParser(description="Release Tool")
    parser.add_argument("--dry-run", action="store_true", help="Perform a dry run without making actual changes")
    parser.add_argument("--no-emails", action="store_true", help="Don't send emails to committers")
    parser.add_argument("--force", action="store_true", help="Force release even with warnings")
    parser.add_argument("--skip-safety-checks", action="store_true", help="Skip safety validation checks")
    
    args = parser.parse_args()
    
    # Track changes for summary
    diff_summary = []
    changes_by_committer = defaultdict(list)
    detailed_diffs = {}
    changes_processed = []
    
    logger.info("Starting release process")
    if args.dry_run:
        logger.info("DRY RUN MODE - No actual changes will be made")
    
    try:
        # Initialize repository object for the STG directory
        repo = git.Repo(STG_PATH)
        
        # Get current branch
        current_branch = repo.active_branch
        logger.info(f"Current branch: {current_branch.name}")
        
        # Get remote tracking branch
        tracking_branch = current_branch.tracking_branch()
        if tracking_branch is None:
            error_msg = f"No tracking branch found for {current_branch.name}"
            logger.error(error_msg)
            return 1
        
        remote_name = tracking_branch.remote_name
        remote_branch_name = tracking_branch.remote_head
        logger.info(f"Remote branch: {remote_name}/{remote_branch_name}")
        
        # Fetch latest changes from remote
        remote = repo.remote(name=remote_name)
        remote.fetch()
        
        # Get the latest commit in local and remote branches
        local_commit = repo.commit(current_branch.name)
        remote_commit = repo.commit(tracking_branch.name)
        
        # Check if they're the same
        if local_commit.hexsha == remote_commit.hexsha:
            logger.info("Local and remote branches are in sync. No changes to process.")
            return 0
        
        logger.info("Processing changes between local and remote branches")

        # Use git diff to get the changes between local and remote
        diff_output = repo.git.diff(f"{current_branch.name}..{tracking_branch.name}", name_status=True)
        
        # Build a dictionary of files and their changes
        changed_files = {}
        
        for line in diff_output.splitlines():
            parts = line.split("\t")
            status_code = parts[0]
            
            if status_code.startswith("R"):  # Renamed file
                old_path = parts[1]
                new_path = parts[2]
                changed_files[new_path] = {
                    "status": status_code,
                    "old_path": old_path
                }
            else:
                file_path = parts[1]
                changed_files[file_path] = {
                    "status": status_code
                }
        
        # Run safety validation checks
        if not args.skip_safety_checks:
            safety_results = validate_release_safety(changed_files)
            
            # Log warnings
            for warning in safety_results["warnings"]:
                logger.warning(f"Safety warning: {warning}")
            
            # Handle fatal issues
            if safety_results["fatal_issues"] and not args.force:
                for issue in safety_results["fatal_issues"]:
                    logger.error(f"Fatal issue: {issue}")
                logger.error("Release aborted due to fatal issues. Use --force to override.")
                return 1
            elif safety_results["fatal_issues"] and args.force:
                logger.warning("Proceeding despite fatal issues due to --force flag")
            
            # Log statistics
            stats = safety_results["stats"]
            logger.info(f"Release statistics: {stats['total_files']} total files "
                        f"({stats['added_files']} added, {stats['removed_files']} removed, "
                        f"{stats['changed_files']} changed, {stats['renamed_files']} renamed)")
        
        # Get all commits between local and remote
        commits = list(repo.iter_commits(f"{current_branch.name}..{tracking_branch.name}"))
        
        # Associate committers with changed files
        for commit in commits:
            # Skip merge commits as they can confuse the analysis
            if len(commit.parents) > 1:
                continue
                
            # Get the diffs for this commit
            if commit.parents:
                parent = commit.parents[0]
                diffs = parent.diff(commit)
                
                for diff in diffs:
                    # Determine the key to use for lookup
                    lookup_path = None
                    
                    if diff.new_file:
                        lookup_path = diff.b_path
                    elif diff.deleted_file:
                        lookup_path = diff.a_path
                    elif diff.renamed:
                        lookup_path = diff.b_path
                    else:  # Changed file
                        lookup_path = diff.b_path
                    
                    # If this file is in our changed_files dict, update with committer info
                    if lookup_path in changed_files and "committer" not in changed_files[lookup_path]:
                        changed_files[lookup_path]["committer"] = commit.committer.name
                        changed_files[lookup_path]["committer_email"] = commit.committer.email
        
        # Process each changed file
        success = True
        for file_path, info in changed_files.items():
            status_code = info["status"]
            change_type = get_change_type(status_code)
            committer = info.get("committer", "Unknown")
            
            if change_type == "Renamed file":
                old_path = info["old_path"]
                message = f"{change_type}: {old_path} -> {file_path} by {committer}"
                logger.info(message)
                diff_summary.append(message)
                changes_by_committer[committer].append(message)
                
                # Record the change we're about to make
                change_record = {
                    "file_path": file_path,
                    "old_path": old_path,
                    "change_type": change_type,
                    "committer": committer
                }
                
                # Create backup and save backup path
                real_old_path = os.path.join(REAL_PATH, old_path)
                if os.path.exists(real_old_path):
                    backup_path = os.path.join(backup_dir, old_path)
                    os.makedirs(os.path.dirname(backup_path), exist_ok=True)
                    shutil.copy2(real_old_path, backup_path)
                    change_record["backup_path"] = backup_path
                
                # Process the rename
                if not args.dry_run:
                    if not process_file_rename(old_path, file_path, committer):
                        success = False
                
                # Add to processed changes
                changes_processed.append(change_record)
                
            else:
                message = f"{change_type}: {file_path} by {committer}"
                logger.info(message)
                diff_summary.append(message)
                changes_by_committer[committer].append(message)
                
                # Record the change we're about to make
                change_record = {
                    "file_path": file_path,
                    "change_type": change_type,
                    "committer": committer
                }
                
                # Generate detailed diff if it's a changed file
                if change_type == "Changed file":
                    diff_content = generate_diff(file_path, repo)
                    detailed_diffs[file_path] = diff_content
                    
                    # Create backup and save backup path
                    real_file_path = os.path.join(REAL_PATH, file_path)
                    if os.path.exists(real_file_path):
                        backup_path = os.path.join(backup_dir, file_path)
                        os.makedirs(os.path.dirname(backup_path), exist_ok=True)
                        shutil.copy2(real_file_path, backup_path)
                        change_record["backup_path"] = backup_path
                
                elif change_type == "Removed file":
                    # Create backup and save backup path
                    real_file_path = os.path.join(REAL_PATH, file_path)
                    if os.path.exists(real_file_path):
                        backup_path = os.path.join(backup_dir, file_path)
                        os.makedirs(os.path.dirname(backup_path), exist_ok=True)
                        shutil.copy2(real_file_path, backup_path)
                        change_record["backup_path"] = backup_path
                
                # Add to processed changes before actual processing
                changes_processed.append(change_record)
                
                # Process the change
                if not args.dry_run:
                    if change_type == "Added file":
                        if not process_file_addition(file_path, committer):
                            success = False
                    elif change_type == "Removed file":
                        if not process_file_removal(file_path, committer):
                            success = False
                    elif change_type == "Changed file":
                        if not process_file_change(file_path, committer):
                            success = False
        
        # If we had failures and changes were made, attempt rollback
        if not success and not args.dry_run and changes_processed:
            logger.error("Some changes failed to apply. Initiating rollback.")
            rollback_changes(changes_processed)
            return 1
        
        # Write diff summary
        write_diff_summary(diff_summary, changes_by_committer, detailed_diffs)
        
        # Prepare committer emails and send if not disabled
        committer_emails = prepare_committer_emails(changes_by_committer)
        send_committer_emails(committer_emails, not args.no_emails and not args.dry_run)
        
        if args.dry_run:
            logger.info("Dry run completed successfully. No changes were made.")
        else:
            logger.info(f"Release completed successfully. {len(diff_summary)} changes processed.")
        
        return 0
        
    except git.exc.InvalidGitRepositoryError:
        error_msg = f"Error: {STG_PATH} is not a git repository"
        logger.error(error_msg)
        error_logger.error(error_msg)
        return 1
    except Exception as e:
        error_msg = f"An unexpected error occurred: {str(e)}"
        logger.error(error_msg)
        error_logger.error(error_msg)
        
        # If changes were made, attempt rollback
        if changes_processed and not args.dry_run:
            logger.error("Initiating rollback due to unexpected error")
            rollback_changes(changes_processed)
        
        return 1

if __name__ == "__main__":
    sys.exit(main())
```

This continuation adds several important features to the release tool:

1. **Email functionality**: Implements actual sending of emails to committers about their changes.

2. **Rollback mechanism**: Allows recovery from failed releases by restoring files from backups.

3. **Safety validation**: Performs checks before proceeding with the release to identify potentially risky changes.

4. **Command-line arguments**:
   - `--dry-run`: Simulate the release without making actual changes
   - `--no-emails`: Skip sending notification emails
   - `--force`: Override fatal safety checks
   - `--skip-safety-checks`: Skip the safety validation entirely

5. **Improved tracking**: Better tracking of processed changes to support the rollback functionality.

The main function has been expanded to incorporate these features while maintaining the core functionality of the original script. The tool now provides a more complete solution for managing file releases with safety mechanisms and recovery options.

---
record commit before and rollback if needed

You're absolutely right. Recording the current commit value at the beginning of the process is a much more robust way to handle rollbacks. The best place to record this value is at the beginning of the `main()` function, right after we initialize the repository and get the current branch information.

Here's how we should modify the code to implement this:

```python
def main():
    # Parse command line arguments (as before)
    
    # ... existing code ...
    
    try:
        # Initialize repository object for the STG directory
        repo = git.Repo(STG_PATH)
        
        # Get current branch
        current_branch = repo.active_branch
        logger.info(f"Current branch: {current_branch.name}")
        
        # Record the current commit hash for potential rollback
        starting_commit_hash = repo.head.commit.hexsha
        logger.info(f"Starting commit: {starting_commit_hash}")
        
        # ... rest of the function ...
```

Then, we should modify the rollback function to use this recorded commit hash. Let's add a new function for Git-based rollbacks:

```python
def rollback_to_commit(starting_commit_hash):
    """Rollback the entire repository to a specific commit"""
    try:
        logger.warning(f"Rolling back repository to commit {starting_commit_hash}")
        
        # Initialize repository object
        repo = git.Repo(STG_PATH)
        
        # Hard reset to the starting commit
        repo.git.reset('--hard', starting_commit_hash)
        
        # Re-sync the files in real path from staging
        for root, dirs, files in os.walk(STG_PATH):
            # Skip the release_tool directory
            if RELEASE_TOOL_PATH in root:
                continue
                
            # Get relative path
            rel_path = os.path.relpath(root, STG_PATH)
            if rel_path == '.':
                rel_path = ''
                
            # Create corresponding directory in real path if needed
            real_dir = os.path.join(REAL_PATH, rel_path)
            os.makedirs(real_dir, exist_ok=True)
            
            # Copy each file from staging to real path
            for file in files:
                stg_file = os.path.join(root, file)
                real_file = os.path.join(real_dir, file)
                shutil.copy2(stg_file, real_file)
        
        logger.info("Repository and real files successfully rolled back")
        return True
    except Exception as e:
        error_logger.error(f"Failed to roll back repository: {str(e)}")
        return False
```

Then in the main error handling section, we should modify it to use this function first:

```python
# If we had failures and changes were made, attempt rollback
if not success and not args.dry_run and changes_processed:
    logger.error("Some changes failed to apply. Initiating rollback.")
    if rollback_to_commit(starting_commit_hash):
        logger.info("Rollback to previous commit state successful")
    else:
        # Fall back to file-by-file rollback if git rollback fails
        logger.warning("Git rollback failed, attempting file-by-file rollback")
        rollback_changes(changes_processed)
    return 1

# And in the general exception handler:
except Exception as e:
    error_msg = f"An unexpected error occurred: {str(e)}"
    logger.error(error_msg)
    error_logger.error(error_msg)
    
    # If changes were made, attempt rollback
    if not args.dry_run:
        logger.error("Initiating rollback due to unexpected error")
        if rollback_to_commit(starting_commit_hash):
            logger.info("Rollback to previous commit state successful")
        else:
            # Fall back to file-by-file rollback if git rollback fails
            logger.warning("Git rollback failed, attempting file-by-file rollback")
            rollback_changes(changes_processed)
    
    return 1
```

This approach gives us a much more reliable rollback mechanism, as it ensures we return to exactly the state we were in before starting the release process.

Now with our goal in mind, examine your process and make suggestions that would improve the release process. This tool if for use with a large development team on critical programs so think hard and deep. Don't modify any code yet but just discuss ways to improve it while keeping in mind the criticality. 

# Improving the Release Process for Critical Systems

After analyzing the current implementation, I've identified several areas where we could enhance the release tool to better support a large development team working on critical programs:

## Safety and Risk Mitigation

1. **Multi-level Approval Workflow**: Implement a formal approval process where changes require sign-off from relevant stakeholders before release.

2. **Change Classification System**: Categorize changes by risk level (high/medium/low) with different approval and testing requirements for each.

3. **Enhanced Pre-flight Checks**: Add more sophisticated validation:
   - Configuration syntax verification
   - Dependency analysis between files
   - Service impact analysis (which systems will be affected)
   - Potential downtime estimation

4. **Phased Deployment**: Support gradual rollouts, particularly for high-risk changes, with monitoring between phases.

## Coordination and Visibility

5. **Release Calendar**: Implement release windows and scheduling to prevent conflicts and coordinate team efforts.

6. **Enhanced Notifications**: Add pre-release notifications to relevant teams and post-release status updates.

7. **Comprehensive Dashboard**: Create a web interface showing pending changes, release history, and success metrics.

8. **Rich Release Notes**: Generate detailed, categorized release notes suitable for different audiences (technical, management, end-users).

## Compliance and Audit

9. **Complete Audit Trail**: Record who approved each change, when, and why, with immutable logs for regulatory compliance.

10. **Policy Enforcement**: Implement customizable policies for different environments (e.g., stricter controls for production).

11. **Retention Management**: Define and enforce policies for backup and log retention based on compliance requirements.

## Testing and Validation

12. **Integrated Testing**: Add automatic integration with test suites before and after releases.

13. **Environment Comparison**: Verify that staging truly matches production before release.

14. **Canary Testing**: Support deploying changes to a subset of systems first to validate before full release.

## Security

15. **Secrets Detection**: Scan for inadvertently included secrets, credentials, or PII.

16. **Security Scanning Integration**: Connect with security scanning tools to identify vulnerabilities before release.

17. **File Integrity Verification**: Implement checksums or signatures to verify files haven't been tampered with.

## Resilience and Recovery

18. **Partial Rollbacks**: Support rolling back specific changes rather than the entire release.

19. **Post-Release Health Checks**: Automatically verify system health after release.

20. **Automated Recovery**: Define procedures for automatic recovery from common failure scenarios.

## Performance Optimizations

21. **Parallel Processing**: Process multiple files simultaneously for large releases.

22. **Incremental Releases**: Support releasing only a subset of changes.

23. **Large File Handling**: Special handling for binary or extremely large files.

## Implementation Considerations

For critical systems, I would recommend building this solution with:

- A distributed architecture to ensure high availability
- Database backend for tracking releases and approvals
- API-based design for integration with existing tools
- Multiple release strategies (all-at-once, rolling, blue-green)
- Comprehensive monitoring and alerting

These improvements would transform the tool from a simple file sync utility to a robust release management platform suitable for critical enterprise applications.

Would you like me to focus on implementing any specific improvements from this list?

***
Add a dry-run option being careful not to break your excellent work. That will finish our session for now so output a final all inclusive code output. 

***
```python
#!/usr/bin/env python3
"""
Release Tool - A comprehensive utility for managing file releases between
staging and production environments in a git-based workflow.

This tool supports:
- Analyzing changes between git branches
- Safely applying changes with full backup capability
- Detailed logging and diff generation
- Email notifications to committers
- Rollback capability at both file and commit level
- Safety validation checks
- Dry run simulation mode
"""

import git
import os
import sys
import datetime
import shutil
import logging
import difflib
import smtplib
from email.mime.multipart import MIMEMultipart
from email.mime.text import MIMEText
from collections import defaultdict
import argparse

# Constants
STG_PATH = "/stg"
REAL_PATH = "/realpath"
RELEASE_TOOL_PATH = "/stg/release_tool"
BACKUP_DIR = os.path.join(RELEASE_TOOL_PATH, "backups")
LOG_DIR = os.path.join(RELEASE_TOOL_PATH, "logs")

# Create directories if they don't exist
for directory in [BACKUP_DIR, LOG_DIR]:
    if not os.path.exists(directory):
        os.makedirs(directory, exist_ok=True)

# Set up timestamped directories and files
timestamp = datetime.datetime.now().strftime("%Y%m%d_%H%M%S")
backup_dir = os.path.join(BACKUP_DIR, f"backup_{timestamp}")
os.makedirs(backup_dir, exist_ok=True)

# Set up logging
log_file = os.path.join(LOG_DIR, f"release_{timestamp}.log")
error_log_file = os.path.join(LOG_DIR, f"release_errors_{timestamp}.log")

# Configure main logger
logging.basicConfig(
    level=logging.INFO,
    format='%(asctime)s - %(levelname)s - %(message)s',
    handlers=[
        logging.FileHandler(log_file),
        logging.StreamHandler(sys.stdout)
    ]
)
logger = logging.getLogger('release_tool')

# Configure error logger
error_logger = logging.getLogger('error_logger')
error_handler = logging.FileHandler(error_log_file)
error_handler.setLevel(logging.ERROR)
error_formatter = logging.Formatter('%(asctime)s - %(levelname)s - %(message)s')
error_handler.setFormatter(error_formatter)
error_logger.addHandler(error_handler)
error_logger.setLevel(logging.ERROR)

# Create a diff summary file
diff_summary_file = os.path.join(LOG_DIR, f"diff_summary_{timestamp}.txt")

def get_change_type(status_code):
    """Determine the type of change based on git status code"""
    if status_code == "A":
        return "Added file"
    elif status_code == "D":
        return "Removed file"
    elif status_code.startswith("R"):
        return "Renamed file"
    elif status_code == "M":
        return "Changed file"
    else:
        return "Unknown change"

def create_backup(file_path):
    """Create a backup of the file in the timestamped backup directory"""
    real_file_path = file_path.replace(STG_PATH, REAL_PATH)
    
    if not os.path.exists(real_file_path):
        logger.warning(f"Cannot backup non-existent file: {real_file_path}")
        return False
    
    # Create directory structure in backup folder
    relative_path = os.path.relpath(file_path, STG_PATH)
    backup_path = os.path.join(backup_dir, relative_path)
    os.makedirs(os.path.dirname(backup_path), exist_ok=True)
    
    try:
        shutil.copy2(real_file_path, backup_path)
        logger.info(f"Created backup: {backup_path}")
        return True
    except Exception as e:
        error_logger.error(f"Failed to create backup of {real_file_path}: {str(e)}")
        return False

def process_file_addition(file_path, committer):
    """Process file addition by copying from staging to real path"""
    try:
        src_path = os.path.join(STG_PATH, file_path)
        dst_path = os.path.join(REAL_PATH, file_path)
        
        # Create directory structure if it doesn't exist
        os.makedirs(os.path.dirname(dst_path), exist_ok=True)
        
        # Copy the file
        shutil.copy2(src_path, dst_path)
        logger.info(f"Added file: {dst_path} (by {committer})")
        return True
    except Exception as e:
        error_logger.error(f"Failed to add file {file_path}: {str(e)}")
        return False

def process_file_removal(file_path, committer):
    """Process file removal by backing up then removing from real path"""
    try:
        real_file_path = os.path.join(REAL_PATH, file_path)
        
        # Backup before removal
        if create_backup(os.path.join(STG_PATH, file_path)):
            # Remove the file
            if os.path.exists(real_file_path):
                os.remove(real_file_path)
                logger.info(f"Removed file: {real_file_path} (by {committer})")
            else:
                logger.warning(f"File to remove does not exist: {real_file_path}")
            return True
        return False
    except Exception as e:
        error_logger.error(f"Failed to remove file {file_path}: {str(e)}")
        return False

def process_file_change(file_path, committer):
    """Process file change by backing up and copying from staging to real path"""
    try:
        src_path = os.path.join(STG_PATH, file_path)
        dst_path = os.path.join(REAL_PATH, file_path)
        
        # Backup before modification
        if create_backup(src_path):
            # Copy the file
            shutil.copy2(src_path, dst_path)
            logger.info(f"Changed file: {dst_path} (by {committer})")
            return True
        return False
    except Exception as e:
        error_logger.error(f"Failed to change file {file_path}: {str(e)}")
        return False

def process_file_rename(old_path, new_path, committer):
    """Process file rename by backing up old file and moving in real path"""
    try:
        old_real_path = os.path.join(REAL_PATH, old_path)
        new_real_path = os.path.join(REAL_PATH, new_path)
        
        # Backup before rename
        if create_backup(os.path.join(STG_PATH, old_path)):
            # Create directory structure for new location if needed
            os.makedirs(os.path.dirname(new_real_path), exist_ok=True)
            
            # Move the file
            if os.path.exists(old_real_path):
                shutil.move(old_real_path, new_real_path)
                logger.info(f"Renamed file: {old_real_path} -> {new_real_path} (by {committer})")
            else:
                # If old file doesn't exist, treat it as a new file
                process_file_addition(new_path, committer)
                logger.info(f"Old file doesn't exist, treating as addition: {new_real_path} (by {committer})")
            return True
        return False
    except Exception as e:
        error_logger.error(f"Failed to rename file from {old_path} to {new_path}: {str(e)}")
        return False

def generate_diff(file_path, repo):
    """Generate diff for a changed file"""
    try:
        # Get current branch and tracking branch
        current_branch = repo.active_branch
        tracking_branch = current_branch.tracking_branch()
        
        # Get diff between branches for this file
        diff_output = repo.git.diff(f"{current_branch.name}..{tracking_branch.name}", "--", file_path)
        return diff_output
    except Exception as e:
        error_logger.error(f"Failed to generate diff for {file_path}: {str(e)}")
        return f"Error generating diff: {str(e)}"

def write_diff_summary(diff_summary, changes_by_committer, detailed_diffs):
    """Write the diff summary file"""
    try:
        with open(diff_summary_file, 'w') as f:
            f.write("RELEASE DIFF SUMMARY\n")
            f.write("===================\n\n")
            
            f.write("CHANGES SUMMARY\n")
            f.write("--------------\n")
            for change in diff_summary:
                f.write(f"* {change}\n")
            
            f.write("\n\nCHANGES BY COMMITTER\n")
            f.write("--------------------\n")
            for committer, changes in changes_by_committer.items():
                f.write(f"\n{committer}:\n")
                for change in changes:
                    f.write(f"  * {change}\n")
            
            f.write("\n\nDETAILED DIFFS\n")
            f.write("--------------\n")
            for file_path, diff in detailed_diffs.items():
                f.write(f"\n\n--- {file_path} ---\n")
                f.write(diff)
                f.write("\n" + "-" * 80 + "\n")
        
        logger.info(f"Diff summary written to {diff_summary_file}")
    except Exception as e:
        error_logger.error(f"Failed to write diff summary: {str(e)}")

def prepare_committer_emails(changes_by_committer):
    """Prepare email content for each committer"""
    committer_emails = {}
    for committer, changes in changes_by_committer.items():
        email_content = f"Dear {committer},\n\n"
        email_content += "The following changes that you committed have been released:\n\n"
        
        for change in changes:
            email_content += f"* {change}\n"
        
        email_content += "\nThank you for your contributions.\n"
        email_content += "\nRegards,\nRelease Tool"
        
        committer_emails[committer] = email_content
    
    return committer_emails

def send_committer_emails(committer_emails, send_emails=False):
    """Send emails to committers with their changes"""
    if not send_emails:
        logger.info("Email sending is disabled. Would have sent emails to:")
        for committer, content in committer_emails.items():
            logger.info(f"  - {committer}")
        return

    # Email server configuration - these would be set from environment or config
    SMTP_SERVER = "smtp.example.com"
    SMTP_PORT = 587
    SMTP_USER = "release_tool@example.com"
    SMTP_PASSWORD = "password"  # In production, use secure storage
    
    try:
        # Connect to SMTP server
        server = smtplib.SMTP(SMTP_SERVER, SMTP_PORT)
        server.starttls()
        server.login(SMTP_USER, SMTP_PASSWORD)
        
        # Send an email to each committer
        for committer, content in committer_emails.items():
            # Get committer email from git log or use mapping
            # This is simplified - in practice, you'd have a mapping of committer names to email addresses
            committer_email = f"{committer.lower().replace(' ', '.')}@example.com"
            
            # Create message
            msg = MIMEMultipart()
            msg['From'] = SMTP_USER
            msg['To'] = committer_email
            msg['Subject'] = f"Your changes in Release {timestamp}"
            
            # Attach content
            msg.attach(MIMEText(content, 'plain'))
            
            # Send email
            server.send_message(msg)
            logger.info(f"Email sent to {committer} at {committer_email}")
        
        # Close connection
        server.quit()
    except Exception as e:
        error_logger.error(f"Failed to send emails: {str(e)}")

def rollback_changes(changes_processed):
    """Rollback changes in case of failure"""
    logger.warning("Initiating rollback of changes")
    
    rollback_failures = 0
    
    # Iterate through changes in reverse order
    for change in reversed(changes_processed):
        file_path = change.get("file_path")
        change_type = change.get("change_type")
        backup_path = change.get("backup_path")
        
        try:
            real_path = os.path.join(REAL_PATH, file_path)
            
            if change_type == "Added file":
                # Remove added file
                if os.path.exists(real_path):
                    os.remove(real_path)
                    logger.info(f"Rollback: Removed added file {real_path}")
                
            elif change_type == "Removed file":
                # Restore from backup
                if backup_path and os.path.exists(backup_path):
                    # Ensure directory exists
                    os.makedirs(os.path.dirname(real_path), exist_ok=True)
                    shutil.copy2(backup_path, real_path)
                    logger.info(f"Rollback: Restored removed file {real_path}")
                
            elif change_type == "Changed file":
                # Restore from backup
                if backup_path and os.path.exists(backup_path):
                    shutil.copy2(backup_path, real_path)
                    logger.info(f"Rollback: Restored changed file {real_path}")
                
            elif change_type == "Renamed file":
                old_path = change.get("old_path")
                old_real_path = os.path.join(REAL_PATH, old_path)
                
                # Remove new file
                if os.path.exists(real_path):
                    os.remove(real_path)
                
                # Restore old file from backup
                if backup_path and os.path.exists(backup_path):
                    # Ensure directory exists
                    os.makedirs(os.path.dirname(old_real_path), exist_ok=True)
                    shutil.copy2(backup_path, old_real_path)
                    logger.info(f"Rollback: Restored renamed file back to {old_real_path}")
                
        except Exception as e:
            error_logger.error(f"Rollback failed for {file_path}: {str(e)}")
            rollback_failures += 1
    
    if rollback_failures:
        logger.error(f"Rollback completed with {rollback_failures} failures")
    else:
        logger.info("Rollback completed successfully")

def rollback_to_commit(starting_commit_hash):
    """Rollback the entire repository to a specific commit"""
    try:
        logger.warning(f"Rolling back repository to commit {starting_commit_hash}")
        
        # Initialize repository object
        repo = git.Repo(STG_PATH)
        
        # Hard reset to the starting commit
        repo.git.reset('--hard', starting_commit_hash)
        
        # Re-sync the files in real path from staging
        for root, dirs, files in os.walk(STG_PATH):
            # Skip the release_tool directory
            if RELEASE_TOOL_PATH in root:
                continue
                
            # Get relative path
            rel_path = os.path.relpath(root, STG_PATH)
            if rel_path == '.':
                rel_path = ''
                
            # Create corresponding directory in real path if needed
            real_dir = os.path.join(REAL_PATH, rel_path)
            os.makedirs(real_dir, exist_ok=True)
            
            # Copy each file from staging to real path
            for file in files:
                stg_file = os.path.join(root, file)
                real_file = os.path.join(real_dir, file)
                shutil.copy2(stg_file, real_file)
        
        logger.info("Repository and real files successfully rolled back")
        return True
    except Exception as e:
        error_logger.error(f"Failed to roll back repository: {str(e)}")
        return False

def validate_release_safety(changed_files):
    """Perform safety checks before proceeding with release"""
    # Define safety checks
    critical_paths = [
        "/etc",
        "/bin",
        "/sbin",
        "/usr/bin",
        "/usr/sbin",
        "/lib",
        "/var/lib",
        # Add other critical paths
    ]
    
    critical_files = [
        "passwd",
        "shadow",
        "group",
        "hosts",
        # Add other critical files
    ]
    
    high_risk_extensions = [
        ".sh",
        ".service",
        ".socket",
        ".conf",
        # Add other high-risk extensions
    ]
    
    warnings = []
    fatal_issues = []
    
    # Check for critical paths and files
    for file_path in changed_files:
        # Check if file is in a critical path
        for path in critical_paths:
            if file_path.startswith(path):
                warnings.append(f"File {file_path} is in critical path {path}")
        
        # Check if file is a critical file
        filename = os.path.basename(file_path)
        if filename in critical_files:
            fatal_issues.append(f"File {file_path} is a critical system file")
        
        # Check if file has a high-risk extension
        ext = os.path.splitext(file_path)[1]
        if ext in high_risk_extensions:
            warnings.append(f"File {file_path} has high-risk extension {ext}")
    
    # Calculate statistics
    total_files = len(changed_files)
    added_files = sum(1 for info in changed_files.values() if info["status"] == "A")
    removed_files = sum(1 for info in changed_files.values() if info["status"] == "D")
    changed_files_count = sum(1 for info in changed_files.values() if info["status"] == "M")
    renamed_files = sum(1 for info in changed_files.values() if info["status"].startswith("R"))
    
    # Check for suspiciously large changes
    if total_files > 100:
        warnings.append(f"Large number of files being changed: {total_files}")
    
    if removed_files > added_files * 2:
        warnings.append(f"Suspiciously high number of removals: {removed_files} removals vs {added_files} additions")
    
    results = {
        "warnings": warnings,
        "fatal_issues": fatal_issues,
        "stats": {
            "total_files": total_files,
            "added_files": added_files,
            "removed_files": removed_files,
            "changed_files": changed_files_count,
            "renamed_files": renamed_files
        }
    }
    
    return results

def main():
    # Parse command line arguments
    parser = argparse.ArgumentParser(description="Release Tool")
    parser.add_argument("--dry-run", action="store_true", help="Perform a dry run without making actual changes")
    parser.add_argument("--no-emails", action="store_true", help="Don't send emails to committers")
    parser.add_argument("--force", action="store_true", help="Force release even with warnings")
    parser.add_argument("--skip-safety-checks", action="store_true", help="Skip safety validation checks")
    
    args = parser.parse_args()
    
    # Track changes for summary
    diff_summary = []
    changes_by_committer = defaultdict(list)
    detailed_diffs = {}
    changes_processed = []
    
    logger.info("Starting release process")
    if args.dry_run:
        logger.info("DRY RUN MODE - No actual changes will be made")
    
    try:
        # Initialize repository object for the STG directory
        repo = git.Repo(STG_PATH)
        
        # Get current branch
        current_branch = repo.active_branch
        logger.info(f"Current branch: {current_branch.name}")
        
        # Record the current commit hash for potential rollback
        starting_commit_hash = repo.head.commit.hexsha
        logger.info(f"Starting commit: {starting_commit_hash}")
        
        # Get remote tracking branch
        tracking_branch = current_branch.tracking_branch()
        if tracking_branch is None:
            error_msg = f"No tracking branch found for {current_branch.name}"
            logger.error(error_msg)
            return 1
        
        remote_name = tracking_branch.remote_name
        remote_branch_name = tracking_branch.remote_head
        logger.info(f"Remote branch: {remote_name}/{remote_branch_name}")
        
        # Fetch latest changes from remote
        remote = repo.remote(name=remote_name)
        remote.fetch()
        
        # Get the latest commit in local and remote branches
        local_commit = repo.commit(current_branch.name)
        remote_commit = repo.commit(tracking_branch.name)
        
        # Check if they're the same
        if local_commit.hexsha == remote_commit.hexsha:
            logger.info("Local and remote branches are in sync. No changes to process.")
            return 0
        
        logger.info("Processing changes between local and remote branches")

        # Use git diff to get the changes between local and remote
        diff_output = repo.git.diff(f"{current_branch.name}..{tracking_branch.name}", name_status=True)
        
        # Build a dictionary of files and their changes
        changed_files = {}
        
        for line in diff_output.splitlines():
            parts = line.split("\t")
            status_code = parts[0]
            
            if status_code.startswith("R"):  # Renamed file
                old_path = parts[1]
                new_path = parts[2]
                changed_files[new_path] = {
                    "status": status_code,
                    "old_path": old_path
                }
            else:
                file_path = parts[1]
                changed_files[file_path] = {
                    "status": status_code
                }
        
        # Run safety validation checks
        if not args.skip_safety_checks:
            safety_results = validate_release_safety(changed_files)
            
            # Log warnings
            for warning in safety_results["warnings"]:
                logger.warning(f"Safety warning: {warning}")
            
            # Handle fatal issues
            if safety_results["fatal_issues"] and not args.force:
                for issue in safety_results["fatal_issues"]:
                    logger.error(f"Fatal issue: {issue}")
                logger.error("Release aborted due to fatal issues. Use --force to override.")
                return 1
            elif safety_results["fatal_issues"] and args.force:
                logger.warning("Proceeding despite fatal issues due to --force flag")
            
            # Log statistics
            stats = safety_results["stats"]
            logger.info(f"Release statistics: {stats['total_files']} total files "
                        f"({stats['added_files']} added, {stats['removed_files']} removed, "
                        f"{stats['changed_files']} changed, {stats['renamed_files']} renamed)")
        
        # Get all commits between local and remote
        commits = list(repo.iter_commits(f"{current_branch.name}..{tracking_branch.name}"))
        
        # Associate committers with changed files
        for commit in commits:
            # Skip merge commits as they can confuse the analysis
            if len(commit.parents) > 1:
                continue
                
            # Get the diffs for this commit
            if commit.parents:
                parent = commit.parents[0]
                diffs = parent.diff(commit)
                
                for diff in diffs:
                    # Determine the key to use for lookup
                    lookup_path = None
                    
                    if diff.new_file:
                        lookup_path = diff.b_path
                    elif diff.deleted_file:
                        lookup_path = diff.a_path
                    elif diff.renamed:
                        lookup_path = diff.b_path
                    else:  # Changed file
                        lookup_path = diff.b_path
                    
                    # If this file is in our changed_files dict, update with committer info
                    if lookup_path in changed_files and "committer" not in changed_files[lookup_path]:
                        changed_files[lookup_path]["committer"] = commit.committer.name
                        changed_files[lookup_path]["committer_email"] = commit.committer.email
        
        # Process each changed file
        success = True
        for file_path, info in changed_files.items():
            status_code = info["status"]
            change_type = get_change_type(status_code)
            committer = info.get("committer", "Unknown")
            
            if change_type == "Renamed file":
                old_path = info["old_path"]
                message = f"{change_type}: {old_path} -> {file_path} by {committer}"
                logger.info(message)
                diff_summary.append(message)
                changes_by_committer[committer].append(message)
                
                # Record the change we're about to make
                change_record = {
                    "file_path": file_path,
                    "old_path": old_path,
                    "change_type": change_type,
                    "committer": committer
                }
                
                # Create backup and save backup path
                real_old_path = os.path.join(REAL_PATH, old_path)
                if os.path.exists(real_old_path):
                    backup_path = os.path.join(backup_dir, old_path)
                    os.makedirs(os.path.dirname(backup_path), exist_ok=True)
                    shutil.copy2(real_old_path, backup_path)
                    change_record["backup_path"] = backup_path
                
                # Process the rename
                if not args.dry_run:
                    if not process_file_rename(old_path, file_path, committer):
                        success = False
                
                # Add to processed changes
                changes_processed.append(change_record)
                
            else:
                message = f"{change_type}: {file_path} by {committer}"
                logger.info(message)
                diff_summary.append(message)
                changes_by_committer[committer].append(message)
                
                # Record the change we're about to make
                change_record = {
                    "file_path": file_path,
                    "change_type": change_type,
                    "committer": committer
                }
                
                # Generate detailed diff if it's a changed file
                if change_type == "Changed file":
                    diff_content = generate_diff(file_path, repo)
                    detailed_diffs[file_path] = diff_content
                    
                    # Create backup and save backup path
                    real_file_path = os.path.join(REAL_PATH, file_path)
                    if os.path.exists(real_file_path):
                        backup_path = os.path.join(backup_dir, file_path)
                        os.makedirs(os.path.dirname(backup_path), exist_ok=True)
                        shutil.copy2(real_file_path, backup_path)
                        change_record["backup_path"] = backup_path
                
                elif change_type == "Removed file":
                    # Create backup and save backup path
                    real_file_path = os.path.join(REAL_PATH, file_path)
                    if os.path.exists(real_file_path):
                        backup_path = os.path.join(backup_dir, file_path)
                        os.makedirs(os.path.dirname(backup_path), exist_ok=True)
                        shutil.copy2(real_file_path, backup_path)
                        change_record["backup_path"] = backup_path
                
                # Add to processed changes before actual processing
                changes_processed.append(change_record)
                
                # Process the change
                if not args.dry_run:
                    if change_type == "Added file":
                        if not process_file_addition(file_path, committer):
                            success = False
                    elif change_type == "Removed file":
                        if not process_file_removal(file_path, committer):
                            success = False
                    elif change_type == "Changed file":
                        if not process_file_change(file_path, committer):
                            success = False
        
        # If we had failures and changes were made, attempt rollback
        if not success and not args.dry_run and changes_processed:
            logger.error("Some changes failed to apply. Initiating rollback.")
            if rollback_to_commit(starting_commit_hash):
                logger.info("Rollback to previous commit state successful")
            else:
                # Fall back to file-by-file rollback if git rollback fails
                logger.warning("Git rollback failed, attempting file-by-file rollback")
                rollback_changes(changes_processed)
            return 1
        
        # Write diff summary
        write_diff_summary(diff_summary, changes_by_committer, detailed_diffs)
        
        # Prepare committer emails and send if not disabled
        committer_emails = prepare_committer_emails(changes_by_committer)
        send_committer_emails(committer_emails, not args.no_emails and not args.dry_run)
        
        if args.dry_run:
            logger.info("Dry run completed successfully. No changes were made.")
        else:
            logger.info(f"Release completed successfully. {len(diff_summary)} changes processed.")
        
        return 0
        
    except git.exc.InvalidGitRepositoryError:
        error_msg = f"Error: {STG_PATH} is not a git repository"
        logger.error(error_msg)
        error_logger.error(error_msg)
        return 1
    except Exception as e:
        error_msg = f"An unexpected error occurred: {str(e)}"
        logger.error(error_msg)
        error_logger.error(error_msg)
        
        # If changes were made, attempt rollback
        if not args.dry_run:
            logger.error("Initiating rollback due to unexpected error")
            if rollback_to_commit(starting_commit_hash):
                logger.info("Rollback to previous commit state successful")
            else:
                # Fall back to file-by-file rollback if git rollback fails
                logger.warning("Git rollback failed, attempting file-by-file rollback")
                rollback_changes(changes_processed)
        
        return 1

if __name__ == "__main__":
    sys.exit(main())
```

```python
#!/usr/bin/env python3
"""
Release Tool - A comprehensive utility for managing file releases between
staging and production environments in a git-based workflow.

This tool supports:
- Analyzing changes between git branches
- Safely applying changes with full backup capability
- Detailed logging and diff generation
- Email notifications to committers
- Rollback capability at both file and commit level
- Safety validation checks
- Dry run simulation mode
"""

import git
import os
import sys
import datetime
import shutil
import logging
import difflib
import smtplib
from email.mime.multipart import MIMEMultipart
from email.mime.text import MIMEText
from collections import defaultdict
import argparse

# Constants
STG_PATH = "/stg"
REAL_PATH = "/realpath"
RELEASE_TOOL_PATH = "/stg/release_tool"
BACKUP_DIR = os.path.join(RELEASE_TOOL_PATH, "backups")
LOG_DIR = os.path.join(RELEASE_TOOL_PATH, "logs")

# Create directories if they don't exist
for directory in [BACKUP_DIR, LOG_DIR]:
    if not os.path.exists(directory):
        os.makedirs(directory, exist_ok=True)

# Set up timestamped directories and files
timestamp = datetime.datetime.now().strftime("%Y%m%d_%H%M%S")
backup_dir = os.path.join(BACKUP_DIR, f"backup_{timestamp}")
os.makedirs(backup_dir, exist_ok=True)

# Set up logging
log_file = os.path.join(LOG_DIR, f"release_{timestamp}.log")
error_log_file = os.path.join(LOG_DIR, f"release_errors_{timestamp}.log")

# Configure main logger
logging.basicConfig(
    level=logging.INFO,
    format='%(asctime)s - %(levelname)s - %(message)s',
    handlers=[
        logging.FileHandler(log_file),
        logging.StreamHandler(sys.stdout)
    ]
)
logger = logging.getLogger('release_tool')

# Configure error logger
error_logger = logging.getLogger('error_logger')
error_handler = logging.FileHandler(error_log_file)
error_handler.setLevel(logging.ERROR)
error_formatter = logging.Formatter('%(asctime)s - %(levelname)s - %(message)s')
error_handler.setFormatter(error_formatter)
error_logger.addHandler(error_handler)
error_logger.setLevel(logging.ERROR)

# Create a diff summary file
diff_summary_file = os.path.join(LOG_DIR, f"diff_summary_{timestamp}.txt")

def get_change_type(status_code):
    """Determine the type of change based on git status code"""
    if status_code == "A":
        return "Added file"
    elif status_code == "D":
        return "Removed file"
    elif status_code.startswith("R"):
        return "Renamed file"
    elif status_code == "M":
        return "Changed file"
    else:
        return "Unknown change"

def create_backup(file_path):
    """Create a backup of the file in the timestamped backup directory"""
    real_file_path = file_path.replace(STG_PATH, REAL_PATH)
    
    if not os.path.exists(real_file_path):
        logger.warning(f"Cannot backup non-existent file: {real_file_path}")
        return False
    
    # Create directory structure in backup folder
    relative_path = os.path.relpath(file_path, STG_PATH)
    backup_path = os.path.join(backup_dir, relative_path)
    os.makedirs(os.path.dirname(backup_path), exist_ok=True)
    
    try:
        shutil.copy2(real_file_path, backup_path)
        logger.info(f"Created backup: {backup_path}")
        return True
    except Exception as e:
        error_logger.error(f"Failed to create backup of {real_file_path}: {str(e)}")
        return False

def process_file_addition(file_path, committer):
    """Process file addition by copying from staging to real path"""
    try:
        src_path = os.path.join(STG_PATH, file_path)
        dst_path = os.path.join(REAL_PATH, file_path)
        
        # Create directory structure if it doesn't exist
        os.makedirs(os.path.dirname(dst_path), exist_ok=True)
        
        # Copy the file
        shutil.copy2(src_path, dst_path)
        logger.info(f"Added file: {dst_path} (by {committer})")
        return True
    except Exception as e:
        error_logger.error(f"Failed to add file {file_path}: {str(e)}")
        return False

def process_file_removal(file_path, committer):
    """Process file removal by backing up then removing from real path"""
    try:
        real_file_path = os.path.join(REAL_PATH, file_path)
        
        # Backup before removal
        if create_backup(os.path.join(STG_PATH, file_path)):
            # Remove the file
            if os.path.exists(real_file_path):
                os.remove(real_file_path)
                logger.info(f"Removed file: {real_file_path} (by {committer})")
            else:
                logger.warning(f"File to remove does not exist: {real_file_path}")
            return True
        return False
    except Exception as e:
        error_logger.error(f"Failed to remove file {file_path}: {str(e)}")
        return False

def process_file_change(file_path, committer):
    """Process file change by backing up and copying from staging to real path"""
    try:
        src_path = os.path.join(STG_PATH, file_path)
        dst_path = os.path.join(REAL_PATH, file_path)
        
        # Backup before modification
        if create_backup(src_path):
            # Copy the file
            shutil.copy2(src_path, dst_path)
            logger.info(f"Changed file: {dst_path} (by {committer})")
            return True
        return False
    except Exception as e:
        error_logger.error(f"Failed to change file {file_path}: {str(e)}")
        return False

def process_file_rename(old_path, new_path, committer):
    """Process file rename by backing up old file and moving in real path"""
    try:
        old_real_path = os.path.join(REAL_PATH, old_path)
        new_real_path = os.path.join(REAL_PATH, new_path)
        
        # Backup before rename
        if create_backup(os.path.join(STG_PATH, old_path)):
            # Create directory structure for new location if needed
            os.makedirs(os.path.dirname(new_real_path), exist_ok=True)
            
            # Move the file
            if os.path.exists(old_real_path):
                shutil.move(old_real_path, new_real_path)
                logger.info(f"Renamed file: {old_real_path} -> {new_real_path} (by {committer})")
            else:
                # If old file doesn't exist, treat it as a new file
                process_file_addition(new_path, committer)
                logger.info(f"Old file doesn't exist, treating as addition: {new_real_path} (by {committer})")
            return True
        return False
    except Exception as e:
        error_logger.error(f"Failed to rename file from {old_path} to {new_path}: {str(e)}")
        return False

def generate_diff(file_path, repo):
    """Generate diff for a changed file"""
    try:
        # Get current branch and tracking branch
        current_branch = repo.active_branch
        tracking_branch = current_branch.tracking_branch()
        
        # Get diff between branches for this file
        diff_output = repo.git.diff(f"{current_branch.name}..{tracking_branch.name}", "--", file_path)
        return diff_output
    except Exception as e:
        error_logger.error(f"Failed to generate diff for {file_path}: {str(e)}")
        return f"Error generating diff: {str(e)}"

def write_diff_summary(diff_summary, changes_by_committer, detailed_diffs):
    """Write the diff summary file"""
    try:
        with open(diff_summary_file, 'w') as f:
            f.write("RELEASE DIFF SUMMARY\n")
            f.write("===================\n\n")
            
            f.write("CHANGES SUMMARY\n")
            f.write("--------------\n")
            for change in diff_summary:
                f.write(f"* {change}\n")
            
            f.write("\n\nCHANGES BY COMMITTER\n")
            f.write("--------------------\n")
            for committer, changes in changes_by_committer.items():
                f.write(f"\n{committer}:\n")
                for change in changes:
                    f.write(f"  * {change}\n")
            
            f.write("\n\nDETAILED DIFFS\n")
            f.write("--------------\n")
            for file_path, diff in detailed_diffs.items():
                f.write(f"\n\n--- {file_path} ---\n")
                f.write(diff)
                f.write("\n" + "-" * 80 + "\n")
        
        logger.info(f"Diff summary written to {diff_summary_file}")
    except Exception as e:
        error_logger.error(f"Failed to write diff summary: {str(e)}")

def prepare_committer_emails(changes_by_committer):
    """Prepare email content for each committer"""
    committer_emails = {}
    for committer, changes in changes_by_committer.items():
        email_content = f"Dear {committer},\n\n"
        email_content += "The following changes that you committed have been released:\n\n"
        
        for change in changes:
            email_content += f"* {change}\n"
        
        email_content += "\nThank you for your contributions.\n"
        email_content += "\nRegards,\nRelease Tool"
        
        committer_emails[committer] = email_content
    
    return committer_emails

def send_committer_emails(committer_emails, send_emails=False):
    """Send emails to committers with their changes"""
    if not send_emails:
        logger.info("Email sending is disabled. Would have sent emails to:")
        for committer, content in committer_emails.items():
            logger.info(f"  - {committer}")
        return

    # Email server configuration - these would be set from environment or config
    SMTP_SERVER = "smtp.example.com"
    SMTP_PORT = 587
    SMTP_USER = "release_tool@example.com"
    SMTP_PASSWORD = "password"  # In production, use secure storage
    
    try:
        # Connect to SMTP server
        server = smtplib.SMTP(SMTP_SERVER, SMTP_PORT)
        server.starttls()
        server.login(SMTP_USER, SMTP_PASSWORD)
        
        # Send an email to each committer
        for committer, content in committer_emails.items():
            # Get committer email from git log or use mapping
            # This is simplified - in practice, you'd have a mapping of committer names to email addresses
            committer_email = f"{committer.lower().replace(' ', '.')}@example.com"
            
            # Create message
            msg = MIMEMultipart()
            msg['From'] = SMTP_USER
            msg['To'] = committer_email
            msg['Subject'] = f"Your changes in Release {timestamp}"
            
            # Attach content
            msg.attach(MIMEText(content, 'plain'))
            
            # Send email
            server.send_message(msg)
            logger.info(f"Email sent to {committer} at {committer_email}")
        
        # Close connection
        server.quit()
    except Exception as e:
        error_logger.error(f"Failed to send emails: {str(e)}")

def rollback_changes(changes_processed):
    """Rollback changes in case of failure"""
    logger.warning("Initiating rollback of changes")
    
    rollback_failures = 0
    
    # Iterate through changes in reverse order
    for change in reversed(changes_processed):
        file_path = change.get("file_path")
        change_type = change.get("change_type")
        backup_path = change.get("backup_path")
        
        try:
            real_path = os.path.join(REAL_PATH, file_path)
            
            if change_type == "Added file":
                # Remove added file
                if os.path.exists(real_path):
                    os.remove(real_path)
                    logger.info(f"Rollback: Removed added file {real_path}")
                
            elif change_type == "Removed file":
                # Restore from backup
                if backup_path and os.path.exists(backup_path):
                    # Ensure directory exists
                    os.makedirs(os.path.dirname(real_path), exist_ok=True)
                    shutil.copy2(backup_path, real_path)
                    logger.info(f"Rollback: Restored removed file {real_path}")
                
            elif change_type == "Changed file":
                # Restore from backup
                if backup_path and os.path.exists(backup_path):
                    shutil.copy2(backup_path, real_path)
                    logger.info(f"Rollback: Restored changed file {real_path}")
                
            elif change_type == "Renamed file":
                old_path = change.get("old_path")
                old_real_path = os.path.join(REAL_PATH, old_path)
                
                # Remove new file
                if os.path.exists(real_path):
                    os.remove(real_path)
                
                # Restore old file from backup
                if backup_path and os.path.exists(backup_path):
                    # Ensure directory exists
                    os.makedirs(os.path.dirname(old_real_path), exist_ok=True)
                    shutil.copy2(backup_path, old_real_path)
                    logger.info(f"Rollback: Restored renamed file back to {old_real_path}")
                
        except Exception as e:
            error_logger.error(f"Rollback failed for {file_path}: {str(e)}")
            rollback_failures += 1
    
    if rollback_failures:
        logger.error(f"Rollback completed with {rollback_failures} failures")
    else:
        logger.info("Rollback completed successfully")

def rollback_to_commit(starting_commit_hash):
    """Rollback the entire repository to a specific commit"""
    try:
        logger.warning(f"Rolling back repository to commit {starting_commit_hash}")
        
        # Initialize repository object
        repo = git.Repo(STG_PATH)
        
        # Hard reset to the starting commit
        repo.git.reset('--hard', starting_commit_hash)
        
        # Re-sync the files in real path from staging
        for root, dirs, files in os.walk(STG_PATH):
            # Skip the release_tool directory
            if RELEASE_TOOL_PATH in root:
                continue
                
            # Get relative path
            rel_path = os.path.relpath(root, STG_PATH)
            if rel_path == '.':
                rel_path = ''
                
            # Create corresponding directory in real path if needed
            real_dir = os.path.join(REAL_PATH, rel_path)
            os.makedirs(real_dir, exist_ok=True)
            
            # Copy each file from staging to real path
            for file in files:
                stg_file = os.path.join(root, file)
                real_file = os.path.join(real_dir, file)
                shutil.copy2(stg_file, real_file)
        
        logger.info("Repository and real files successfully rolled back")
        return True
    except Exception as e:
        error_logger.error(f"Failed to roll back repository: {str(e)}")
        return False

def validate_release_safety(changed_files):
    """Perform safety checks before proceeding with release"""
    # Define safety checks
    critical_paths = [
        "/etc",
        "/bin",
        "/sbin",
        "/usr/bin",
        "/usr/sbin",
        "/lib",
        "/var/lib",
        # Add other critical paths
    ]
    
    critical_files = [
        "passwd",
        "shadow",
        "group",
        "hosts",
        # Add other critical files
    ]
    
    high_risk_extensions = [
        ".sh",
        ".service",
        ".socket",
        ".conf",
        # Add other high-risk extensions
    ]
    
    warnings = []
    fatal_issues = []
    
    # Check for critical paths and files
    for file_path in changed_files:
        # Check if file is in a critical path
        for path in critical_paths:
            if file_path.startswith(path):
                warnings.append(f"File {file_path} is in critical path {path}")
        
        # Check if file is a critical file
        filename = os.path.basename(file_path)
        if filename in critical_files:
            fatal_issues.append(f"File {file_path} is a critical system file")
        
        # Check if file has a high-risk extension
        ext = os.path.splitext(file_path)[1]
        if ext in high_risk_extensions:
            warnings.append(f"File {file_path} has high-risk extension {ext}")
    
    # Calculate statistics
    total_files = len(changed_files)
    added_files = sum(1 for info in changed_files.values() if info["status"] == "A")
    removed_files = sum(1 for info in changed_files.values() if info["status"] == "D")
    changed_files_count = sum(1 for info in changed_files.values() if info["status"] == "M")
    renamed_files = sum(1 for info in changed_files.values() if info["status"].startswith("R"))
    
    # Check for suspiciously large changes
    if total_files > 100:
        warnings.append(f"Large number of files being changed: {total_files}")
    
    if removed_files > added_files * 2:
        warnings.append(f"Suspiciously high number of removals: {removed_files} removals vs {added_files} additions")
    
    results = {
        "warnings": warnings,
        "fatal_issues": fatal_issues,
        "stats": {
            "total_files": total_files,
            "added_files": added_files,
            "removed_files": removed_files,
            "changed_files": changed_files_count,
            "renamed_files": renamed_files
        }
    }
    
    return results

def main():
    # Parse command line arguments
    parser = argparse.ArgumentParser(description="Release Tool")
    parser.add_argument("--dry-run", action="store_true", help="Perform a dry run without making actual changes")
    parser.add_argument("--no-emails", action="store_true", help="Don't send emails to committers")
    parser.add_argument("--force", action="store_true", help="Force release even with warnings")
    parser.add_argument("--skip-safety-checks", action="store_true", help="Skip safety validation checks")
    
    args = parser.parse_args()
    
    # Track changes for summary
    diff_summary = []
    changes_by_committer = defaultdict(list)
    detailed_diffs = {}
    changes_processed = []
    
    logger.info("Starting release process")
    if args.dry_run:
        logger.info("DRY RUN MODE - No actual changes will be made")
    
    try:
        # Initialize repository object for the STG directory
        repo = git.Repo(STG_PATH)
        
        # Get current branch
        current_branch = repo.active_branch
        logger.info(f"Current branch: {current_branch.name}")
        
        # Record the current commit hash for potential rollback
        starting_commit_hash = repo.head.commit.hexsha
        logger.info(f"Starting commit: {starting_commit_hash}")
        
        # Get remote tracking branch
        tracking_branch = current_branch.tracking_branch()
        if tracking_branch is None:
            error_msg = f"No tracking branch found for {current_branch.name}"
            logger.error(error_msg)
            return 1
        
        remote_name = tracking_branch.remote_name
        remote_branch_name = tracking_branch.remote_head
        logger.info(f"Remote branch: {remote_name}/{remote_branch_name}")
        
        # Fetch latest changes from remote
        remote = repo.remote(name=remote_name)
        remote.fetch()
        
        # Get the latest commit in local and remote branches
        local_commit = repo.commit(current_branch.name)
        remote_commit = repo.commit(tracking_branch.name)
        
        # Check if they're the same
        if local_commit.hexsha == remote_commit.hexsha:
            logger.info("Local and remote branches are in sync. No changes to process.")
            return 0
        
        logger.info("Processing changes between local and remote branches")

        # Use git diff to get the changes between local and remote
        diff_output = repo.git.diff(f"{current_branch.name}..{tracking_branch.name}", name_status=True)
        
        # Build a dictionary of files and their changes
        changed_files = {}
        
        for line in diff_output.splitlines():
            parts = line.split("\t")
            status_code = parts[0]
            
            if status_code.startswith("R"):  # Renamed file
                old_path = parts[1]
                new_path = parts[2]
                changed_files[new_path] = {
                    "status": status_code,
                    "old_path": old_path
                }
            else:
                file_path = parts[1]
                changed_files[file_path] = {
                    "status": status_code
                }
        
        # Run safety validation checks
        if not args.skip_safety_checks:
            safety_results = validate_release_safety(changed_files)
            
            # Log warnings
            for warning in safety_results["warnings"]:
                logger.warning(f"Safety warning: {warning}")
            
            # Handle fatal issues
            if safety_results["fatal_issues"] and not args.force:
                for issue in safety_results["fatal_issues"]:
                    logger.error(f"Fatal issue: {issue}")
                logger.error("Release aborted due to fatal issues. Use --force to override.")
                return 1
            elif safety_results["fatal_issues"] and args.force:
                logger.warning("Proceeding despite fatal issues due to --force flag")
            
            # Log statistics
            stats = safety_results["stats"]
            logger.info(f"Release statistics: {stats['total_files']} total files "
                        f"({stats['added_files']} added, {stats['removed_files']} removed, "
                        f"{stats['changed_files']} changed, {stats['renamed_files']} renamed)")
        
        # Get all commits between local and remote
        commits = list(repo.iter_commits(f"{current_branch.name}..{tracking_branch.name}"))
        
        # Associate committers with changed files
        for commit in commits:
            # Skip merge commits as they can confuse the analysis
            if len(commit.parents) > 1:
                continue
                
            # Get the diffs for this commit
            if commit.parents:
                parent = commit.parents[0]
                diffs = parent.diff(commit)
                
                for diff in diffs:
                    # Determine the key to use for lookup
                    lookup_path = None
                    
                    if diff.new_file:
                        lookup_path = diff.b_path
                    elif diff.deleted_file:
                        lookup_path = diff.a_path
                    elif diff.renamed:
                        lookup_path = diff.b_path
                    else:  # Changed file
                        lookup_path = diff.b_path
                    
                    # If this file is in our changed_files dict, update with committer info
                    if lookup_path in changed_files and "committer" not in changed_files[lookup_path]:
                        changed_files[lookup_path]["committer"] = commit.committer.name
                        changed_files[lookup_path]["committer_email"] = commit.committer.email
        
        # Process each changed file
        success = True
        for file_path, info in changed_files.items():
            status_code = info["status"]
            change_type = get_change_type(status_code)
            committer = info.get("committer", "Unknown")
            
            if change_type == "Renamed file":
                old_path = info["old_path"]
                message = f"{change_type}: {old_path} -> {file_path} by {committer}"
                logger.info(message)
                diff_summary.append(message)
                changes_by_committer[committer].append(message)
                
                # Record the change we're about to make
                change_record = {
                    "file_path": file_path,
                    "old_path": old_path,
                    "change_type": change_type,
                    "committer": committer
                }
                
                # Create backup and save backup path
                real_old_path = os.path.join(REAL_PATH, old_path)
                if os.path.exists(real_old_path):
                    backup_path = os.path.join(backup_dir, old_path)
                    os.makedirs(os.path.dirname(backup_path), exist_ok=True)
                    shutil.copy2(real_old_path, backup_path)
                    change_record["backup_path"] = backup_path
                
                # Process the rename
                if not args.dry_run:
                    if not process_file_rename(old_path, file_path, committer):
                        success = False
                
                # Add to processed changes
                changes_processed.append(change_record)
                
            else:
                message = f"{change_type}: {file_path} by {committer}"
                logger.info(message)
                diff_summary.append(message)
                changes_by_committer[committer].append(message)
                
                # Record the change we're about to make
                change_record = {
                    "file_path": file_path,
                    "change_type": change_type,
                    "committer": committer
                }
                
                # Generate detailed diff if it's a changed file
                if change_type == "Changed file":
                    diff_content = generate_diff(file_path, repo)
                    detailed_diffs[file_path] = diff_content
                    
                    # Create backup and save backup path
                    real_file_path = os.path.join(REAL_PATH, file_path)
                    if os.path.exists(real_file_path):
                        backup_path = os.path.join(backup_dir, file_path)
                        os.makedirs(os.path.dirname(backup_path), exist_ok=True)
                        shutil.copy2(real_file_path, backup_path)
                        change_record["backup_path"] = backup_path
                
                elif change_type == "Removed file":
                    # Create backup and save backup path
                    real_file_path = os.path.join(REAL_PATH, file_path)
                    if os.path.exists(real_file_path):
                        backup_path = os.path.join(backup_dir, file_path)
                        os.makedirs(os.path.dirname(backup_path), exist_ok=True)
                        shutil.copy2(real_file_path, backup_path)
                        change_record["backup_path"] = backup_path
                
                # Add to processed changes before actual processing
                changes_processed.append(change_record)
                
                # Process the change
                if not args.dry_run:
                    if change_type == "Added file":
                        if not process_file_addition(file_path, committer):
                            success = False
                    elif change_type == "Removed file":
                        if not process_file_removal(file_path, committer):
                            success = False
                    elif change_type == "Changed file":
                        if not process_file_change(file_path, committer):
                            success = False
        
        # If we had failures and changes were made, attempt rollback
        if not success and not args.dry_run and changes_processed:
            logger.error("Some changes failed to apply. Initiating rollback.")
            if rollback_to_commit(starting_commit_hash):
                logger.info("Rollback to previous commit state successful")
            else:
                # Fall back to file-by-file rollback if git rollback fails
                logger.warning("Git rollback failed, attempting file-by-file rollback")
                rollback_changes(changes_processed)
            return 1
        
        # Write diff summary
        write_diff_summary(diff_summary, changes_by_committer, detailed_diffs)
        
        # Prepare committer emails and send if not disabled
        committer_emails = prepare_committer_emails(changes_by_committer)
        send_committer_emails(committer_emails, not args.no_emails and not args.dry_run)
        
        if args.dry_run:
            logger.info("Dry run completed successfully. No changes were made.")
        else:
            logger.info(f"Release completed successfully. {len(diff_summary)} changes processed.")
        
        return 0
        
    except git.exc.InvalidGitRepositoryError:
        error_msg = f"Error: {STG_PATH} is not a git repository"
        logger.error(error_msg)
        error_logger.error(error_msg)
        return 1
    except Exception as e:
        error_msg = f"An unexpected error occurred: {str(e)}"
        logger.error(error_msg)
        error_logger.error(error_msg)
        
        # If changes were made, attempt rollback
        if not args.dry_run:
            logger.error("Initiating rollback due to unexpected error")
            if rollback_to_commit(starting_commit_hash):
                logger.info("Rollback to previous commit state successful")
            else:
                # Fall back to file-by-file rollback if git rollback fails
                logger.warning("Git rollback failed, attempting file-by-file rollback")
                rollback_changes(changes_processed)
        
        return 1

if __name__ == "__main__":
    sys.exit(main())
```

This comprehensive release tool now includes:

1. **Complete Git Integration**: Analyzes changes between branches, identifies committers, and generates detailed diffs.

2. **Safe File Operations**: Backs up original files before any modifications and provides robust rollback capabilities.

3. **Comprehensive Logging**: Records all actions with detailed logs, error tracking, and diff summaries.

4. **Change Notifications**: Prepares emails to notify committers about their released changes.

5. **Safety Validations**: Checks for risky files and suspicious patterns before proceeding.

6. **Robust Rollback Options**:
   - Commit-level rollback (reverting repository to initial state)
   - File-by-file rollback as a fallback mechanism

7. **Operation Modes**:
   - Dry run mode (`--dry-run`): Simulates the release without making actual changes
   - Force mode (`--force`): Overrides safety warnings for critical changes
   - Email toggle (`--no-emails`): Controls notification sending
   - Safety check toggle (`--skip-safety-checks`): Allows bypassing validation

This tool provides a solid foundation for managing file releases in critical environments, with built-in safety mechanisms and comprehensive tracking of all changes.


Extended Release Tool Features
I'll now extend our release tool with additional features critical for enterprise environments. These extensions build on the solid foundation we've established while adding more sophisticated capabilities.

"""
Release Tool Extensions - Additional features for enterprise release management
"""
```python

import json
import time
import sqlite3
import subprocess
import threading
import requests
from datetime import datetime, timedelta
import dateutil.parser
from flask import Flask, render_template, request, jsonify, redirect, url_for

# Database setup for release management
def setup_database():
    """Initialize the SQLite database for tracking releases"""
    conn = sqlite3.connect(os.path.join(RELEASE_TOOL_PATH, 'releases.db'))
    cursor = conn.cursor()
    
    # Create releases table
    cursor.execute('''
    CREATE TABLE IF NOT EXISTS releases (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        release_id TEXT UNIQUE,
        status TEXT,
        created_by TEXT,
        created_at TIMESTAMP,
        scheduled_for TIMESTAMP,
        executed_at TIMESTAMP,
        commit_hash TEXT,
        target_commit_hash TEXT,
        success BOOLEAN,
        log_file TEXT,
        summary_file TEXT
    )
    ''')
    
    # Create approvals table
    cursor.execute('''
    CREATE TABLE IF NOT EXISTS approvals (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        release_id TEXT,
        approver TEXT,
        approved_at TIMESTAMP,
        comments TEXT,
        FOREIGN KEY (release_id) REFERENCES releases (release_id)
    )
    ''')
    
    # Create health checks table
    cursor.execute('''
    CREATE TABLE IF NOT EXISTS health_checks (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        release_id TEXT,
        check_name TEXT,
        status TEXT,
        details TEXT,
        checked_at TIMESTAMP,
        FOREIGN KEY (release_id) REFERENCES releases (release_id)
    )
    ''')
    
    conn.commit()
    conn.close()

# Approval workflow functions
def create_release_request(target_commit):
    """Create a new release request pending approval"""
    release_id = f"REL-{timestamp}"
    
    conn = sqlite3.connect(os.path.join(RELEASE_TOOL_PATH, 'releases.db'))
    cursor = conn.cursor()
    
    cursor.execute('''
    INSERT INTO releases 
    (release_id, status, created_by, created_at, commit_hash, target_commit_hash)
    VALUES (?, ?, ?, ?, ?, ?)
    ''', (release_id, 'PENDING_APPROVAL', os.environ.get('USER', 'unknown'), 
          datetime.now(), starting_commit_hash, target_commit))
    
    conn.commit()
    conn.close()
    
    logger.info(f"Created release request {release_id} targeting commit {target_commit}")
    return release_id

def approve_release(release_id, approver, comments=""):
    """Record an approval for a release"""
    conn = sqlite3.connect(os.path.join(RELEASE_TOOL_PATH, 'releases.db'))
    cursor = conn.cursor()
    
    # Add approval record
    cursor.execute('''
    INSERT INTO approvals 
    (release_id, approver, approved_at, comments)
    VALUES (?, ?, ?, ?)
    ''', (release_id, approver, datetime.now(), comments))
    
    # Check if we have required number of approvals
    cursor.execute('SELECT COUNT(*) FROM approvals WHERE release_id = ?', (release_id,))
    approval_count = cursor.fetchone()[0]
    
    # Configuration for required approvals (would come from config file)
    required_approvals = 2
    
    if approval_count >= required_approvals:
        # Update release status
        cursor.execute('''
        UPDATE releases 
        SET status = 'APPROVED' 
        WHERE release_id = ? AND status = 'PENDING_APPROVAL'
        ''', (release_id,))
        
        logger.info(f"Release {release_id} has been fully approved with {approval_count} approvals")
    else:
        logger.info(f"Release {release_id} approved by {approver}, {required_approvals - approval_count} more approval(s) needed")
    
    conn.commit()
    conn.close()

# Scheduling functions
def schedule_release(release_id, scheduled_time):
    """Schedule a release for a future time"""
    conn = sqlite3.connect(os.path.join(RELEASE_TOOL_PATH, 'releases.db'))
    cursor = conn.cursor()
    
    # Parse and validate time
    try:
        if isinstance(scheduled_time, str):
            scheduled_time = dateutil.parser.parse(scheduled_time)
    except Exception as e:
        logger.error(f"Invalid schedule time format: {e}")
        return False
    
    # Update release schedule
    cursor.execute('''
    UPDATE releases 
    SET status = 'SCHEDULED', scheduled_for = ? 
    WHERE release_id = ? AND status = 'APPROVED'
    ''', (scheduled_time, release_id))
    
    affected_rows = cursor.rowcount
    conn.commit()
    conn.close()
    
    if affected_rows:
        logger.info(f"Release {release_id} scheduled for {scheduled_time}")
        return True
    else:
        logger.warning(f"Failed to schedule release {release_id}. It may not be in APPROVED status.")
        return False

def check_scheduled_releases():
    """Check for releases that are due to execute"""
    conn = sqlite3.connect(os.path.join(RELEASE_TOOL_PATH, 'releases.db'))
    cursor = conn.cursor()
    
    # Find due releases
    cursor.execute('''
    SELECT release_id, target_commit_hash
    FROM releases
    WHERE status = 'SCHEDULED' AND scheduled_for <= ?
    ''', (datetime.now(),))
    
    due_releases = cursor.fetchall()
    
    for release_id, target_commit in due_releases:
        # Update status to EXECUTING
        cursor.execute('''
        UPDATE releases 
        SET status = 'EXECUTING', executed_at = ?
        WHERE release_id = ?
        ''', (datetime.now(), release_id))
        
        logger.info(f"Executing scheduled release {release_id}")
        
        # Start release in a separate thread
        thread = threading.Thread(
            target=execute_release,
            args=(release_id, target_commit)
        )
        thread.start()
    
    conn.commit()
    conn.close()
    
    return len(due_releases)

def execute_release(release_id, target_commit):
    """Execute a scheduled release"""
    try:
        # This would call our main release function with appropriate parameters
        # For now, we'll simulate with a shell command that calls our script
        cmd = [
            sys.executable, 
            __file__,
            "--target-commit", target_commit,
            "--release-id", release_id
        ]
        
        result = subprocess.run(cmd, capture_output=True, text=True)
        
        # Update database with results
        conn = sqlite3.connect(os.path.join(RELEASE_TOOL_PATH, 'releases.db'))
        cursor = conn.cursor()
        
        if result.returncode == 0:
            status = 'COMPLETED'
            success = True
        else:
            status = 'FAILED'
            success = False
        
        cursor.execute('''
        UPDATE releases 
        SET status = ?, success = ?
        WHERE release_id = ?
        ''', (status, success, release_id))
        
        conn.commit()
        conn.close()
        
        logger.info(f"Release {release_id} execution completed with status: {status}")
        
        # Run post-release health checks
        run_health_checks(release_id)
        
    except Exception as e:
        logger.error(f"Failed to execute release {release_id}: {str(e)}")
        
        # Update database with failure
        conn = sqlite3.connect(os.path.join(RELEASE_TOOL_PATH, 'releases.db'))
        cursor = conn.cursor()
        
        cursor.execute('''
        UPDATE releases 
        SET status = 'FAILED', success = 0
        WHERE release_id = ?
        ''', (release_id,))
        
        conn.commit()
        conn.close()

# Health check functions
def run_health_checks(release_id):
    """Run health checks following a release"""
    health_checks = [
        {"name": "service_status", "function": check_service_status},
        {"name": "disk_space", "function": check_disk_space},
        {"name": "response_time", "function": check_response_time},
        {"name": "log_errors", "function": check_for_new_errors},
    ]
    
    conn = sqlite3.connect(os.path.join(RELEASE_TOOL_PATH, 'releases.db'))
    cursor = conn.cursor()
    
    for check in health_checks:
        try:
            status, details = check["function"]()
            
            cursor.execute('''
            INSERT INTO health_checks
            (release_id, check_name, status, details, checked_at)
            VALUES (?, ?, ?, ?, ?)
            ''', (release_id, check["name"], status, json.dumps(details), datetime.now()))
            
            logger.info(f"Health check {check['name']} for release {release_id}: {status}")
            
            # If a critical check fails, consider auto-rollback
            if status == 'CRITICAL':
                logger.error(f"Critical health check failed after release {release_id}")
                # Initiate auto-rollback if configured
                # auto_rollback(release_id)
        
        except Exception as e:
            logger.error(f"Failed to run health check {check['name']}: {str(e)}")
    
    conn.commit()
    conn.close()

def check_service_status():
    """Check if all services are running correctly"""
    services = [
        "application_service",
        "database_service",
        "cache_service",
        "queue_service"
    ]
    
    results = {}
    critical_failure = False
    
    for service in services:
        # This would use real service checks in production
        # For now, simulate with a placeholder
        service_ok = True  # subprocess.run(['systemctl', 'is-active', service]).returncode == 0
        
        results[service] = service_ok
        if not service_ok and service in ["application_service", "database_service"]:
            critical_failure = True
    
    if critical_failure:
        return "CRITICAL", results
    elif all(results.values()):
        return "HEALTHY", results
    else:
        return "WARNING", results

def check_disk_space():
    """Check available disk space"""
    # In production, this would check actual disk space
    # For demo, we'll simulate
    disks = {
        "/": {"total": 100, "used": 65, "threshold": 90},
        "/var": {"total": 200, "used": 120, "threshold": 85},
        "/tmp": {"total": 50, "used": 10, "threshold": 75}
    }
    
    results = {}
    critical_failure = False
    
    for mount, info in disks.items():
        usage_percent = (info["used"] / info["total"]) * 100
        results[mount] = {
            "usage_percent": usage_percent,
            "ok": usage_percent < info["threshold"]
        }
        
        if not results[mount]["ok"] and mount in ["/", "/var"]:
            critical_failure = True
    
    if critical_failure:
        return "CRITICAL", results
    elif all(disk["ok"] for disk in results.values()):
        return "HEALTHY", results
    else:
        return "WARNING", results

def check_response_time():
    """Check application response time"""
    # In production, this would make real HTTP requests
    endpoints = [
        {"url": "http://localhost/api/health", "threshold_ms": 200},
        {"url": "http://localhost/api/status", "threshold_ms": 500}
    ]
    
    results = {}
    critical_failure = False
    
    for endpoint in endpoints:
        # Simulate a response time check
        response_time = 150  # simulate milliseconds
        
        results[endpoint["url"]] = {
            "response_time_ms": response_time,
            "ok": response_time < endpoint["threshold_ms"]
        }
        
        if not results[endpoint["url"]]["ok"] and "health" in endpoint["url"]:
            critical_failure = True
    
    if critical_failure:
        return "CRITICAL", results
    elif all(endpoint["ok"] for endpoint in results.values()):
        return "HEALTHY", results
    else:
        return "WARNING", results

def check_for_new_errors():
    """Check for new errors in application logs"""
    # In production, this would scan actual log files
    log_files = [
        "/var/log/application.log",
        "/var/log/error.log"
    ]
    
    results = {}
    critical_patterns = [
        "FATAL",
        "OutOfMemoryError",
        "DatabaseConnectionError"
    ]
    
    critical_failure = False
    
    for log_file in log_files:
        # Simulate log checking
        new_errors = 0
        critical_errors = 0
        
        results[log_file] = {
            "new_errors": new_errors,
            "critical_errors": critical_errors,
            "ok": new_errors == 0
        }
        
        if critical_errors > 0:
            critical_failure = True
    
    if critical_failure:
        return "CRITICAL", results
    elif all(log["ok"] for log in results.values()):
        return "HEALTHY", results
    else:
        return "WARNING", results

# Release plan generation
def generate_release_plan(repo, current_branch, tracking_branch, changed_files):
    """Generate a detailed release plan document"""
    plan_file = os.path.join(LOG_DIR, f"release_plan_{timestamp}.md")
    
    try:
        with open(plan_file, 'w') as f:
            f.write("# Release Plan\n\n")
            f.write(f"**Generated:** {datetime.now().strftime('%Y-%m-%d %H:%M:%S')}\n")
            f.write(f"**Branch:** {current_branch.name}\n")
            f.write(f"**Target:** {tracking_branch.name}\n\n")
            
            # Summary statistics
            total_files = len(changed_files)
            added_files = sum(1 for info in changed_files.values() if info["status"] == "A")
            removed_files = sum(1 for info in changed_files.values() if info["status"] == "D")
            changed_files_count = sum(1 for info in changed_files.values() if info["status"] == "M")
            renamed_files = sum(1 for info in changed_files.values() if info["status"].startswith("R"))
            
            f.write("## Summary\n\n")
            f.write(f"- Total files affected: {total_files}\n")
            f.write(f"- Files added: {added_files}\n")
            f.write(f"- Files removed: {removed_files}\n")
            f.write(f"- Files modified: {changed_files_count}\n")
            f.write(f"- Files renamed: {renamed_files}\n\n")
            
            # Commits included
            commits = list(repo.iter_commits(f"{current_branch.name}..{tracking_branch.name}"))
            
            f.write("## Commits\n\n")
            for commit in commits:
                commit_date = datetime.fromtimestamp(commit.committed_date).strftime('%Y-%m-%d %H:%M:%S')
                f.write(f"- **{commit.hexsha[:8]}** - {commit_date} - {commit.committer.name}\n")
                
                # Get commit message, indented
                message_lines = commit.message.strip().split('\n')
                for line in message_lines:
                    f.write(f"  {line}\n")
                f.write("\n")
            
            # Group changes by directory for better organization
            changes_by_dir = {}
            
            for file_path, info in changed_files.items():
                dir_name = os.path.dirname(file_path) or "/"
                
                if dir_name not in changes_by_dir:
                    changes_by_dir[dir_name] = []
                
                change_type = get_change_type(info["status"])
                
                if change_type == "Renamed file":
                    old_path = info["old_path"]
                    changes_by_dir[dir_name].append({
                        "file": file_path,
                        "type": change_type,
                        "old_path": old_path,
                        "committer": info.get("committer", "Unknown")
                    })
                else:
                    changes_by_dir[dir_name].append({
                        "file": file_path,
                        "type": change_type,
                        "committer": info.get("committer", "Unknown")
                    })
            
            # Write changes by directory
            f.write("## Changes by Directory\n\n")
            
            for dir_name, changes in sorted(changes_by_dir.items()):
                f.write(f"### {dir_name}\n\n")
                
                for change in changes:
                    if change["type"] == "Renamed file":
                        f.write(f"- {change['type']}: {change['old_path']} → {change['file']} (by {change['committer']})\n")
                    else:
                        f.write(f"- {change['type']}: {change['file']} (by {change['committer']})\n")
                
                f.write("\n")
            
            # Write safety considerations
            f.write("## Safety Considerations\n\n")
            
            # Check for critical paths and files
            critical_paths = ["/etc", "/bin", "/sbin", "/usr/bin", "/lib"]
            critical_files = ["passwd", "shadow", "hosts"]
            high_risk_extensions = [".sh", ".service", ".conf"]
            
            critical_warnings = []
            
            for file_path, info in changed_files.items():
                # Check critical paths
                for path in critical_paths:
                    if file_path.startswith(path):
                        critical_warnings.append(f"- File in critical path: {file_path}")
                
                # Check critical files
                filename = os.path.basename(file_path)
                if filename in critical_files:
                    critical_warnings.append(f"- Critical system file: {file_path}")
                
                # Check extensions
                ext = os.path.splitext(file_path)[1]
                if ext in high_risk_extensions:
                    critical_warnings.append(f"- High-risk file type: {file_path} ({ext})")
            
            if critical_warnings:
                f.write("### Warning: Critical Files Affected\n\n")
                for warning in critical_warnings:
                    f.write(f"{warning}\n")
            else:
                f.write("No critical files or paths identified in this release.\n")
            
            # Write rollback plan
            f.write("\n## Rollback Plan\n\n")
            f.write(f"If rollback is needed, use the following command:\n\n")
            f.write(f"```\n./release_tool.py --rollback {current_branch.name} {repo.head.commit.hexsha}\n```\n\n")
            
            # Write verification steps
            f.write("## Verification Steps\n\n")
            f.write("After release, verify the following:\n\n")
            f.write("1. All services are running correctly\n")
            f.write("2. Application responds to requests\n")
            f.write("3. No new errors in logs\n")
            f.write("4. Disk space is within acceptable limits\n")
            
        logger.info(f"Release plan generated at {plan_file}")
        return plan_file
    
    except Exception as e:
        error_logger.error(f"Failed to generate release plan: {str(e)}")
        return None

# Web dashboard for release management
def start_dashboard(port=5000):
    """Start a web dashboard for release management"""
    app = Flask(__name__)
    
    @app.route('/')
    def dashboard():
        # Fetch releases from database
        conn = sqlite3.connect(os.path.join(RELEASE_TOOL_PATH, 'releases.db'))
        conn.row_factory = sqlite3.Row
        cursor = conn.cursor()
        
        cursor.execute('''
        SELECT * FROM releases ORDER BY created_at DESC LIMIT 20
        ''')
        
        releases = cursor.fetchall()
        conn.close()
        
        return render_template('dashboard.html', releases=releases)
    
    @app.route('/releases/<release_id>')
    def release_details(release_id):
        # Fetch release details
        conn = sqlite3.connect(os.path.join(RELEASE_TOOL_PATH, 'releases.db'))
        conn.row_factory = sqlite3.Row
        cursor = conn.cursor()
        
        cursor.execute('SELECT * FROM releases WHERE release_id = ?', (release_id,))
        release = cursor.fetchone()
        
        cursor.execute('SELECT * FROM approvals WHERE release_id = ?', (release_id,))
        approvals = cursor.fetchall()
        
        cursor.execute('SELECT * FROM health_checks WHERE release_id = ?', (release_id,))
        health_checks = cursor.fetchall()
        
        conn.close()
        
        if not release:
            return "Release not found", 404
        
        return render_template('release_details.html', 
                              release=release, 
                              approvals=approvals,
                              health_checks=health_checks)
    
    @app.route('/create_release', methods=['GET', 'POST'])
    def create_release():
        if request.method == 'POST':
            target_branch = request.form.get('target_branch')
            description = request.form.get('description')
            
            # Create release request
            repo = git.Repo(STG_PATH)
            remote = repo.remote()
            remote.fetch()
            
            target_commit = repo.refs[f'refs/remotes/origin/{target_branch}'].commit.hexsha
            release_id = create_release_request(target_commit)
            
            return redirect(url_for('release_details', release_id=release_id))
        
        # GET - show form
        repo = git.Repo(STG_PATH)
        branches = [ref.name.replace('origin/', '') 
                   for ref in repo.refs if ref.name.startswith('refs/remotes/origin/')]
        
        return render_template('create_release.html', branches=branches)
    
    @app.route('/approve_release/<release_id>', methods=['POST'])
    def approve_release_route(release_id):
        approver = request.form.get('approver')
        comments = request.form.get('comments', '')
        
        approve_release(release_id, approver, comments)
        
        return redirect(url_for('release_details', release_id=release_id))
    
    @app.route('/schedule_release/<release_id>', methods=['POST'])
    def schedule_release_route(release_id):
        scheduled_time = request.form.get('scheduled_time')
        
        schedule_release(release_id, scheduled_time)
        
        return redirect(url_for('release_details', release_id=release_id))
    
    # Start the dashboard in a separate thread
    thread = threading.Thread(target=lambda: app.run(host='0.0.0.0', port=port))
    thread.daemon = True
    thread.start()
    
    logger.info(f"Web dashboard started at http://localhost:{port}")

# Scheduler daemon
def start_scheduler():
    """Start the scheduler daemon to process scheduled releases"""
    while True:
        try:
            # Check for due releases every minute
            releases_executed = check_scheduled_releases()
            if releases_executed:
                logger.info(f"Executed {releases_executed} scheduled releases")
        except Exception as e:
            error_logger.error(f"Scheduler error: {str(e)}")
        
        time.sleep(60)  # Check every minute

# Extension to main function to support these features
def extended_main():
    """Extended main function with support for advanced features"""
    # Parse command line arguments
    parser = argparse.ArgumentParser(description="Advanced Release Tool")
    
    # Original arguments
    parser.add_argument("--dry-run", action="store_true", help="Perform a dry run without making actual changes")
    parser.add_argument("--no-emails", action="store_true", help="Don't send emails to committers")
    parser.add_argument("--force", action="store_true", help="Force release even with warnings")
    parser.add_argument("--skip-safety-checks", action="store_true", help="Skip safety validation checks")
    
    # New arguments for extended features
    parser.add_argument("--create-request", action="store_true", help="Create a release request")
    parser.add_argument("--approve", metavar="RELEASE_ID", help="Approve a release")
    parser.add_argument("--approver", help="Name of the approver")
    parser.add_argument("--schedule", metavar="RELEASE_ID", help="Schedule a release")
    parser.add_argument("--at", metavar="TIME", help="Time to schedule the release (ISO format)")
    parser.add_argument("--rollback", metavar="RELEASE_ID", help="Rollback a release")
    parser.add_argument("--start-dashboard", action="store_true", help="Start the web dashboard")
    parser.add_argument("--port", type=int, default=5000, help="Port for web dashboard")
    parser.add_argument("--start-scheduler", action="store_true", help="Start the scheduler daemon")
    parser.add_argument("--target-commit", help="Target commit for release")
    parser.add_argument("--release-id", help="Release ID for operations")
    parser.add_argument("--generate-plan", action="store_true", help="Generate a release plan without executing")
    
    args = parser.parse_args()
    
    # Set up database
    setup_database()
    
    # Handle extended commands
    if args.create_request:
        # Create a release request
        repo = git.Repo(STG_PATH)
        tracking_branch = repo.active_branch.tracking_branch()
        
        if not tracking_branch:
            logger.error("No tracking branch found")
            return 1
        
        remote_commit = repo.commit(tracking_branch.name).hexsha
        release_id = create_release_request(remote_commit)
        
        logger.info(f"Created release request: {release_id}")
        logger.info(f"Request approvals using: {sys.argv[0]} --approve {release_id} --approver NAME")
        return 0
    
    elif args.approve:
        # Approve a release
        if not args.approver:
            logger.error("Missing required argument: --approver")
            return 1
        
        approve_release(args.approve, args.approver)
        return 0
    
    elif args.schedule:
        # Schedule a release
        if not args.at:
            logger.error("Missing required argument: --at")
            return 1
        
        if schedule_release(args.schedule, args.at):
            logger.info(f"Release {args.schedule} scheduled for {args.at}")
        else:
            logger.error(f"Failed to schedule release {args.schedule}")
            return 1
        return 0
    
    elif args.rollback:
        # Execute a rollback
        conn = sqlite3.connect(os.path.join(RELEASE_TOOL_PATH, 'releases.db'))
        cursor = conn.cursor()
        
        cursor.execute('SELECT commit_hash FROM releases WHERE release_id = ?', (args.rollback,))
        result = cursor.fetchone()
        
        if not result:
            logger.error(f"Release {args.rollback} not found")
            return 1
        
        starting_commit_hash = result[0]
        conn.close()
        
        if rollback_to_commit(starting_commit_hash):
            logger.info(f"Successfully rolled back release {args.rollback}")
            return 0
        else:
            logger.error(f"Failed to roll back release {args.rollback}")
            return 1
    
    elif args.start_dashboard:
        # Start the web dashboard
        start_dashboard(args.port)
        
        # Keep the main thread alive
        try:
            while True:
                time.sleep(1)
        except KeyboardInterrupt:
            logger.info("Dashboard stopped")
        
        return 0
    
    elif args.start_scheduler:
        # Start the scheduler daemon
        logger.info("Starting scheduler daemon")
        start_scheduler()
        return 0
    
    elif args.generate_plan:
        # Generate a release plan without executing
        repo = git.Repo(STG_PATH)
        current_branch = repo.active_branch
        tracking_branch = current_branch.tracking_branch()
        
        if not tracking_branch:
            logger.error("No tracking branch found")
            return 1
        
        # Get changes between branches
        diff_output = repo.git.diff(f"{current_branch.name}..{tracking_branch.name}", name_status=True)
        
        # Build change dictionary
        changed_files = {}
        for line in diff_output.splitlines():
            parts = line.split("\t")
            status_code = parts[0]
            
            if status_code.startswith("R"):  # Renamed file
                old_path = parts[1]
                new_path = parts[2]
                changed_files[new_path] = {
                    "status": status_code,
                    "old_path": old_path
                }
            else:
                file_path = parts[1]
                changed_files[file_path] = {
                    "status": status_code
                }
        
        # Generate plan
        plan_file = generate_release_plan(repo, current_branch, tracking_branch, changed_files)
        
        if plan_file:
            logger.info(f"Release plan generated: {plan_file}")
            return 0
        else:
            logger.error("Failed to generate release plan")
            return 1
    
    # If none of the extended commands were used, proceed with standard release
    return main()

if __name__ == "__main__":
    sys.exit(extended_main())
```

web dashboard
dashboard.html
```html
<!DOCTYPE html>
<html>
<head>
    <title>Release Management Dashboard</title>
    <style>
        body { font-family: Arial, sans-serif; margin: 0; padding: 20px; }
        table { width: 100%; border-collapse: collapse; }
        th, td { padding: 8px; text-align: left; border-bottom: 1px solid #ddd; }
        tr:hover { background-color: #f5f5f5; }
        .status-PENDING_APPROVAL { color: orange; }
        .status-APPROVED { color: blue; }
        .status-SCHEDULED { color: purple; }
        .status-EXECUTING { color: goldenrod; }
        .status-COMPLETED { color: green; }
        .status-FAILED { color: red; }
        .button { 
            display: inline-block; 
            padding: 10px 15px; 
            background-color: #4CAF50; 
            color: white; 
            text-decoration: none; 
            border-radius: 4px;
        }
    </style>
</head>
<body>
    <h1>Release Management Dashboard</h1>
    
    <p>
        <a href="/create_release" class="button">Create New Release</a>
    </p>
    
    <h2>Recent Releases</h2>
    
    <table>
        <tr>
            <th>ID</th>
            <th>Status</th>
            <th>Created By</th>
            <th>Created At</th>
            <th>Scheduled For</th>
            <th>Success</th>
        </tr>
        {% for release in releases %}
        <tr>
            <td><a href="/releases/{{ release.release_id }}">{{ release.release_id }}</a></td>
            <td class="status-{{ release.status }}">{{ release.status }}</td>
            <td>{{ release.created_by }}</td>
            <td>{{ release.created_at }}</td>
            <td>{{ release.scheduled_for or 'Not scheduled' }}</td>
            <td>{{ 'Yes' if release.success else 'No' if release.success is not none else 'Not completed' }}</td>
        </tr>
        {% endfor %}
    </table>
</body>
</html>
---

release details html
```html
<!DOCTYPE html>
<html>
<head>
    <title>Release Details: {{ release.release_id }}</title>
    <style>
        body { font-family: Arial, sans-serif; margin: 0; padding: 20px; }
        table { width: 100%; border-collapse: collapse; margin-bottom: 20px; }
        th, td { padding: 8px; text-align: left; border-bottom: 1px solid #ddd; }
        tr:hover { background-color: #f5f5f5; }
        .status-PENDING_APPROVAL { color: orange; }
        .status-APPROVED { color: blue; }
        .status-SCHEDULED { color: purple; }
        .status-EXECUTING { color: goldenrod; }
        .status-COMPLETED { color: green; }
        .status-FAILED { color: red; }
        .health-HEALTHY { color: green; }
        .health-WARNING { color: orange; }
        .health-CRITICAL { color: red; }
        .button { 
            display: inline-block; 
            padding: 10px 15px; 
            background-color: #4CAF50; 
            color: white; 
            text-decoration: none; 
            border-radius: 4px;
            margin-right: 10px;
        }
        .section { margin-bottom: 30px; }
        form { margin-bottom: 20px; padding: 15px; background-color: #f9f9f9; border-radius: 4px; }
        input, textarea { width: 100%; padding: 8px; margin: 5px 0 15px 0; display: block; border: 1px solid #ccc; border-radius: 4px; }
        input[type=submit] { background-color: #4CAF50; color: white; cursor: pointer; }
    </style>
</head>
<body>
    <h1>Release Details: {{ release.release_id }}</h1>
    
    <p>
        <a href="/" class="button">Back to Dashboard</a>
    </p>
    
    <div class="section">
        <h2>General Information</h2>
        <table>
            <tr>
                <th>Status</th>
                <td class="status-{{ release.status }}">{{ release.status }}</td>
            </tr>
            <tr>
                <th>Created By</th>
                <td>{{ release.created_by }}</td>
            </tr>
            <tr>
                <th>Created At</th>
                <td>{{ release.created_at }}</td>
            </tr>
            <tr>
                <th>Scheduled For</th>
                <td>{{ release.scheduled_for or 'Not scheduled' }}</td>
            </tr>
            <tr>
                <th>Executed At</th>
                <td>{{ release.executed_at or 'Not executed' }}</td>
            </tr>
            <tr>
                <th>Starting Commit</th>
                <td>{{ release.commit_hash }}</td>
            </tr>
            <tr>
                <th>Target Commit</th>
                <td>{{ release.target_commit_hash }}</td>
            </tr>
            <tr>
                <th>Success</th>
                <td>{{ 'Yes' if release.success else 'No' if release.success is not none else 'Not completed' }}</td>
            </tr>
        </table>
    </div>
    
    <div class="section">
        <h2>Approvals</h2>
        {% if approvals %}
        <table>
            <tr>
                <th>Approver</th>
                <th>Approved At</th>
                <th>Comments</th>
            </tr>
            {% for approval in approvals %}
            <tr>
                <td>{{ approval.approver }}</td>
                <td>{{ approval.approved_at }}</td>
                <td>{{ approval.comments }}</td>
            </tr>
            {% endfor %}
        </table>
        {% else %}
        <p>No approvals yet.</p>
        {% endif %}
        
        {% if release.status == 'PENDING_APPROVAL' %}
        <h3>Approve Release</h3>
        <form action="/approve_release/{{ release.release_id }}" method="post">
            <label for="approver">Your Name:</label>
            <input type="text" id="approver" name="approver" required>
            
            <label for="comments">Comments:</label>
            <textarea id="comments" name="comments"></textarea>
            
            <input type="submit" value="Approve Release">
        </form>
        {% endif %}
    </div>
    
    {% if release.status == 'APPROVED' %}
    <div class="section">
        <h2>Schedule Release</h2>
        <form action="/schedule_release/{{ release.release_id }}" method="post">
            <label for="scheduled_time">Schedule for:</label>
            <input type="datetime-local" id="scheduled_time" name="scheduled_time" required>
            
            <input type="submit" value="Schedule Release">
        </form>
    </div>
    {% endif %}
    
    {% if health_checks %}
    <div class="section">
        <h2>Health Checks</h2>
        <table>
            <tr>
                <th>Check</th>
                <th>Status</th>
                <th>Time</th>
                <th>Details</th>
            </tr>
            {% for check in health_checks %}
            <tr>
                <td>{{ check.check_name }}</td>
                <td class="health-{{ check.status }}">{{ check.status }}</td>
                <td>{{ check.checked_at }}</td>
                <td>{{ check.details }}</td>
            </tr>
            {% endfor %}
        </table>
    </div>
    {% endif %}
    
    {% if release.status == 'COMPLETED' or release.status == 'FAILED' %}
    <div class="section">
        <h2>Actions</h2>
        <form action="/rollback/{{ release.release_id }}" method="post" onsubmit="return confirm('Are you sure you want to roll back this release? This cannot be undone.');">
            <input type="submit" value="Rollback Release" style="background-color: #f44336;">
        </form>
    </div>
    {% endif %}
</body>
</html>
```

Create release html
```html
<!DOCTYPE html>
<html>
<head>
    <title>Create New Release</title>
    <style>
        body { font-family: Arial, sans-serif; margin: 0; padding: 20px; }
        form { max-width: 600px; margin: 0 auto; padding: 20px; background-color: #f9f9f9; border-radius: 4px; }
        input, select, textarea { width: 100%; padding: 10px; margin: 5px 0 15px 0; display: block; border: 1px solid #ccc; border-radius: 4px; }
        input[type=submit] { background-color: #4CAF50; color: white; cursor: pointer; }
        label { font-weight: bold; }
        .button {
            display: inline-block;
            padding: 10px 15px;
            background-color: #555;
            color: white;
            text-decoration: none;
            border-radius: 4px;
            margin-bottom: 20px;
        }
    </style>
</head>
<body>
    <h1>Create New Release</h1>
    
    <a href="/" class="button">Back to Dashboard</a>
    
    <form action="/create_release" method="post">
        <label for="target_branch">Target Branch:</label>
        <select id="target_branch" name="target_branch" required>
            {% for branch in branches %}
            <option value="{{ branch }}">{{ branch }}</option>
            {% endfor %}
        </select>
        
        <label for="description">Release Description:</label>
        <textarea id="description" name="description" rows="4"></textarea>
        
        <input type="submit" value="Create Release Request">
    </form>
</body>
</html>

```

# Extended Release Tool Features

I'll now extend our release tool with additional features critical for enterprise environments. These extensions build on the solid foundation we've established while adding more sophisticated capabilities.

```python
"""
Release Tool Extensions - Additional features for enterprise release management
"""

import json
import time
import sqlite3
import subprocess
import threading
import requests
from datetime import datetime, timedelta
import dateutil.parser
from flask import Flask, render_template, request, jsonify, redirect, url_for

# Database setup for release management
def setup_database():
    """Initialize the SQLite database for tracking releases"""
    conn = sqlite3.connect(os.path.join(RELEASE_TOOL_PATH, 'releases.db'))
    cursor = conn.cursor()
    
    # Create releases table
    cursor.execute('''
    CREATE TABLE IF NOT EXISTS releases (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        release_id TEXT UNIQUE,
        status TEXT,
        created_by TEXT,
        created_at TIMESTAMP,
        scheduled_for TIMESTAMP,
        executed_at TIMESTAMP,
        commit_hash TEXT,
        target_commit_hash TEXT,
        success BOOLEAN,
        log_file TEXT,
        summary_file TEXT
    )
    ''')
    
    # Create approvals table
    cursor.execute('''
    CREATE TABLE IF NOT EXISTS approvals (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        release_id TEXT,
        approver TEXT,
        approved_at TIMESTAMP,
        comments TEXT,
        FOREIGN KEY (release_id) REFERENCES releases (release_id)
    )
    ''')
    
    # Create health checks table
    cursor.execute('''
    CREATE TABLE IF NOT EXISTS health_checks (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        release_id TEXT,
        check_name TEXT,
        status TEXT,
        details TEXT,
        checked_at TIMESTAMP,
        FOREIGN KEY (release_id) REFERENCES releases (release_id)
    )
    ''')
    
    conn.commit()
    conn.close()

# Approval workflow functions
def create_release_request(target_commit):
    """Create a new release request pending approval"""
    release_id = f"REL-{timestamp}"
    
    conn = sqlite3.connect(os.path.join(RELEASE_TOOL_PATH, 'releases.db'))
    cursor = conn.cursor()
    
    cursor.execute('''
    INSERT INTO releases 
    (release_id, status, created_by, created_at, commit_hash, target_commit_hash)
    VALUES (?, ?, ?, ?, ?, ?)
    ''', (release_id, 'PENDING_APPROVAL', os.environ.get('USER', 'unknown'), 
          datetime.now(), starting_commit_hash, target_commit))
    
    conn.commit()
    conn.close()
    
    logger.info(f"Created release request {release_id} targeting commit {target_commit}")
    return release_id

def approve_release(release_id, approver, comments=""):
    """Record an approval for a release"""
    conn = sqlite3.connect(os.path.join(RELEASE_TOOL_PATH, 'releases.db'))
    cursor = conn.cursor()
    
    # Add approval record
    cursor.execute('''
    INSERT INTO approvals 
    (release_id, approver, approved_at, comments)
    VALUES (?, ?, ?, ?)
    ''', (release_id, approver, datetime.now(), comments))
    
    # Check if we have required number of approvals
    cursor.execute('SELECT COUNT(*) FROM approvals WHERE release_id = ?', (release_id,))
    approval_count = cursor.fetchone()[0]
    
    # Configuration for required approvals (would come from config file)
    required_approvals = 2
    
    if approval_count >= required_approvals:
        # Update release status
        cursor.execute('''
        UPDATE releases 
        SET status = 'APPROVED' 
        WHERE release_id = ? AND status = 'PENDING_APPROVAL'
        ''', (release_id,))
        
        logger.info(f"Release {release_id} has been fully approved with {approval_count} approvals")
    else:
        logger.info(f"Release {release_id} approved by {approver}, {required_approvals - approval_count} more approval(s) needed")
    
    conn.commit()
    conn.close()

# Scheduling functions
def schedule_release(release_id, scheduled_time):
    """Schedule a release for a future time"""
    conn = sqlite3.connect(os.path.join(RELEASE_TOOL_PATH, 'releases.db'))
    cursor = conn.cursor()
    
    # Parse and validate time
    try:
        if isinstance(scheduled_time, str):
            scheduled_time = dateutil.parser.parse(scheduled_time)
    except Exception as e:
        logger.error(f"Invalid schedule time format: {e}")
        return False
    
    # Update release schedule
    cursor.execute('''
    UPDATE releases 
    SET status = 'SCHEDULED', scheduled_for = ? 
    WHERE release_id = ? AND status = 'APPROVED'
    ''', (scheduled_time, release_id))
    
    affected_rows = cursor.rowcount
    conn.commit()
    conn.close()
    
    if affected_rows:
        logger.info(f"Release {release_id} scheduled for {scheduled_time}")
        return True
    else:
        logger.warning(f"Failed to schedule release {release_id}. It may not be in APPROVED status.")
        return False

def check_scheduled_releases():
    """Check for releases that are due to execute"""
    conn = sqlite3.connect(os.path.join(RELEASE_TOOL_PATH, 'releases.db'))
    cursor = conn.cursor()
    
    # Find due releases
    cursor.execute('''
    SELECT release_id, target_commit_hash
    FROM releases
    WHERE status = 'SCHEDULED' AND scheduled_for <= ?
    ''', (datetime.now(),))
    
    due_releases = cursor.fetchall()
    
    for release_id, target_commit in due_releases:
        # Update status to EXECUTING
        cursor.execute('''
        UPDATE releases 
        SET status = 'EXECUTING', executed_at = ?
        WHERE release_id = ?
        ''', (datetime.now(), release_id))
        
        logger.info(f"Executing scheduled release {release_id}")
        
        # Start release in a separate thread
        thread = threading.Thread(
            target=execute_release,
            args=(release_id, target_commit)
        )
        thread.start()
    
    conn.commit()
    conn.close()
    
    return len(due_releases)

def execute_release(release_id, target_commit):
    """Execute a scheduled release"""
    try:
        # This would call our main release function with appropriate parameters
        # For now, we'll simulate with a shell command that calls our script
        cmd = [
            sys.executable, 
            __file__,
            "--target-commit", target_commit,
            "--release-id", release_id
        ]
        
        result = subprocess.run(cmd, capture_output=True, text=True)
        
        # Update database with results
        conn = sqlite3.connect(os.path.join(RELEASE_TOOL_PATH, 'releases.db'))
        cursor = conn.cursor()
        
        if result.returncode == 0:
            status = 'COMPLETED'
            success = True
        else:
            status = 'FAILED'
            success = False
        
        cursor.execute('''
        UPDATE releases 
        SET status = ?, success = ?
        WHERE release_id = ?
        ''', (status, success, release_id))
        
        conn.commit()
        conn.close()
        
        logger.info(f"Release {release_id} execution completed with status: {status}")
        
        # Run post-release health checks
        run_health_checks(release_id)
        
    except Exception as e:
        logger.error(f"Failed to execute release {release_id}: {str(e)}")
        
        # Update database with failure
        conn = sqlite3.connect(os.path.join(RELEASE_TOOL_PATH, 'releases.db'))
        cursor = conn.cursor()
        
        cursor.execute('''
        UPDATE releases 
        SET status = 'FAILED', success = 0
        WHERE release_id = ?
        ''', (release_id,))
        
        conn.commit()
        conn.close()

# Health check functions
def run_health_checks(release_id):
    """Run health checks following a release"""
    health_checks = [
        {"name": "service_status", "function": check_service_status},
        {"name": "disk_space", "function": check_disk_space},
        {"name": "response_time", "function": check_response_time},
        {"name": "log_errors", "function": check_for_new_errors},
    ]
    
    conn = sqlite3.connect(os.path.join(RELEASE_TOOL_PATH, 'releases.db'))
    cursor = conn.cursor()
    
    for check in health_checks:
        try:
            status, details = check["function"]()
            
            cursor.execute('''
            INSERT INTO health_checks
            (release_id, check_name, status, details, checked_at)
            VALUES (?, ?, ?, ?, ?)
            ''', (release_id, check["name"], status, json.dumps(details), datetime.now()))
            
            logger.info(f"Health check {check['name']} for release {release_id}: {status}")
            
            # If a critical check fails, consider auto-rollback
            if status == 'CRITICAL':
                logger.error(f"Critical health check failed after release {release_id}")
                # Initiate auto-rollback if configured
                # auto_rollback(release_id)
        
        except Exception as e:
            logger.error(f"Failed to run health check {check['name']}: {str(e)}")
    
    conn.commit()
    conn.close()

def check_service_status():
    """Check if all services are running correctly"""
    services = [
        "application_service",
        "database_service",
        "cache_service",
        "queue_service"
    ]
    
    results = {}
    critical_failure = False
    
    for service in services:
        # This would use real service checks in production
        # For now, simulate with a placeholder
        service_ok = True  # subprocess.run(['systemctl', 'is-active', service]).returncode == 0
        
        results[service] = service_ok
        if not service_ok and service in ["application_service", "database_service"]:
            critical_failure = True
    
    if critical_failure:
        return "CRITICAL", results
    elif all(results.values()):
        return "HEALTHY", results
    else:
        return "WARNING", results

def check_disk_space():
    """Check available disk space"""
    # In production, this would check actual disk space
    # For demo, we'll simulate
    disks = {
        "/": {"total": 100, "used": 65, "threshold": 90},
        "/var": {"total": 200, "used": 120, "threshold": 85},
        "/tmp": {"total": 50, "used": 10, "threshold": 75}
    }
    
    results = {}
    critical_failure = False
    
    for mount, info in disks.items():
        usage_percent = (info["used"] / info["total"]) * 100
        results[mount] = {
            "usage_percent": usage_percent,
            "ok": usage_percent < info["threshold"]
        }
        
        if not results[mount]["ok"] and mount in ["/", "/var"]:
            critical_failure = True
    
    if critical_failure:
        return "CRITICAL", results
    elif all(disk["ok"] for disk in results.values()):
        return "HEALTHY", results
    else:
        return "WARNING", results

def check_response_time():
    """Check application response time"""
    # In production, this would make real HTTP requests
    endpoints = [
        {"url": "http://localhost/api/health", "threshold_ms": 200},
        {"url": "http://localhost/api/status", "threshold_ms": 500}
    ]
    
    results = {}
    critical_failure = False
    
    for endpoint in endpoints:
        # Simulate a response time check
        response_time = 150  # simulate milliseconds
        
        results[endpoint["url"]] = {
            "response_time_ms": response_time,
            "ok": response_time < endpoint["threshold_ms"]
        }
        
        if not results[endpoint["url"]]["ok"] and "health" in endpoint["url"]:
            critical_failure = True
    
    if critical_failure:
        return "CRITICAL", results
    elif all(endpoint["ok"] for endpoint in results.values()):
        return "HEALTHY", results
    else:
        return "WARNING", results

def check_for_new_errors():
    """Check for new errors in application logs"""
    # In production, this would scan actual log files
    log_files = [
        "/var/log/application.log",
        "/var/log/error.log"
    ]
    
    results = {}
    critical_patterns = [
        "FATAL",
        "OutOfMemoryError",
        "DatabaseConnectionError"
    ]
    
    critical_failure = False
    
    for log_file in log_files:
        # Simulate log checking
        new_errors = 0
        critical_errors = 0
        
        results[log_file] = {
            "new_errors": new_errors,
            "critical_errors": critical_errors,
            "ok": new_errors == 0
        }
        
        if critical_errors > 0:
            critical_failure = True
    
    if critical_failure:
        return "CRITICAL", results
    elif all(log["ok"] for log in results.values()):
        return "HEALTHY", results
    else:
        return "WARNING", results

# Release plan generation
def generate_release_plan(repo, current_branch, tracking_branch, changed_files):
    """Generate a detailed release plan document"""
    plan_file = os.path.join(LOG_DIR, f"release_plan_{timestamp}.md")
    
    try:
        with open(plan_file, 'w') as f:
            f.write("# Release Plan\n\n")
            f.write(f"**Generated:** {datetime.now().strftime('%Y-%m-%d %H:%M:%S')}\n")
            f.write(f"**Branch:** {current_branch.name}\n")
            f.write(f"**Target:** {tracking_branch.name}\n\n")
            
            # Summary statistics
            total_files = len(changed_files)
            added_files = sum(1 for info in changed_files.values() if info["status"] == "A")
            removed_files = sum(1 for info in changed_files.values() if info["status"] == "D")
            changed_files_count = sum(1 for info in changed_files.values() if info["status"] == "M")
            renamed_files = sum(1 for info in changed_files.values() if info["status"].startswith("R"))
            
            f.write("## Summary\n\n")
            f.write(f"- Total files affected: {total_files}\n")
            f.write(f"- Files added: {added_files}\n")
            f.write(f"- Files removed: {removed_files}\n")
            f.write(f"- Files modified: {changed_files_count}\n")
            f.write(f"- Files renamed: {renamed_files}\n\n")
            
            # Commits included
            commits = list(repo.iter_commits(f"{current_branch.name}..{tracking_branch.name}"))
            
            f.write("## Commits\n\n")
            for commit in commits:
                commit_date = datetime.fromtimestamp(commit.committed_date).strftime('%Y-%m-%d %H:%M:%S')
                f.write(f"- **{commit.hexsha[:8]}** - {commit_date} - {commit.committer.name}\n")
                
                # Get commit message, indented
                message_lines = commit.message.strip().split('\n')
                for line in message_lines:
                    f.write(f"  {line}\n")
                f.write("\n")
            
            # Group changes by directory for better organization
            changes_by_dir = {}
            
            for file_path, info in changed_files.items():
                dir_name = os.path.dirname(file_path) or "/"
                
                if dir_name not in changes_by_dir:
                    changes_by_dir[dir_name] = []
                
                change_type = get_change_type(info["status"])
                
                if change_type == "Renamed file":
                    old_path = info["old_path"]
                    changes_by_dir[dir_name].append({
                        "file": file_path,
                        "type": change_type,
                        "old_path": old_path,
                        "committer": info.get("committer", "Unknown")
                    })
                else:
                    changes_by_dir[dir_name].append({
                        "file": file_path,
                        "type": change_type,
                        "committer": info.get("committer", "Unknown")
                    })
            
            # Write changes by directory
            f.write("## Changes by Directory\n\n")
            
            for dir_name, changes in sorted(changes_by_dir.items()):
                f.write(f"### {dir_name}\n\n")
                
                for change in changes:
                    if change["type"] == "Renamed file":
                        f.write(f"- {change['type']}: {change['old_path']} → {change['file']} (by {change['committer']})\n")
                    else:
                        f.write(f"- {change['type']}: {change['file']} (by {change['committer']})\n")
                
                f.write("\n")
            
            # Write safety considerations
            f.write("## Safety Considerations\n\n")
            
            # Check for critical paths and files
            critical_paths = ["/etc", "/bin", "/sbin", "/usr/bin", "/lib"]
            critical_files = ["passwd", "shadow", "hosts"]
            high_risk_extensions = [".sh", ".service", ".conf"]
            
            critical_warnings = []
            
            for file_path, info in changed_files.items():
                # Check critical paths
                for path in critical_paths:
                    if file_path.startswith(path):
                        critical_warnings.append(f"- File in critical path: {file_path}")
                
                # Check critical files
                filename = os.path.basename(file_path)
                if filename in critical_files:
                    critical_warnings.append(f"- Critical system file: {file_path}")
                
                # Check extensions
                ext = os.path.splitext(file_path)[1]
                if ext in high_risk_extensions:
                    critical_warnings.append(f"- High-risk file type: {file_path} ({ext})")
            
            if critical_warnings:
                f.write("### Warning: Critical Files Affected\n\n")
                for warning in critical_warnings:
                    f.write(f"{warning}\n")
            else:
                f.write("No critical files or paths identified in this release.\n")
            
            # Write rollback plan
            f.write("\n## Rollback Plan\n\n")
            f.write(f"If rollback is needed, use the following command:\n\n")
            f.write(f"```\n./release_tool.py --rollback {current_branch.name} {repo.head.commit.hexsha}\n```\n\n")
            
            # Write verification steps
            f.write("## Verification Steps\n\n")
            f.write("After release, verify the following:\n\n")
            f.write("1. All services are running correctly\n")
            f.write("2. Application responds to requests\n")
            f.write("3. No new errors in logs\n")
            f.write("4. Disk space is within acceptable limits\n")
            
        logger.info(f"Release plan generated at {plan_file}")
        return plan_file
    
    except Exception as e:
        error_logger.error(f"Failed to generate release plan: {str(e)}")
        return None

# Web dashboard for release management
def start_dashboard(port=5000):
    """Start a web dashboard for release management"""
    app = Flask(__name__)
    
    @app.route('/')
    def dashboard():
        # Fetch releases from database
        conn = sqlite3.connect(os.path.join(RELEASE_TOOL_PATH, 'releases.db'))
        conn.row_factory = sqlite3.Row
        cursor = conn.cursor()
        
        cursor.execute('''
        SELECT * FROM releases ORDER BY created_at DESC LIMIT 20
        ''')
        
        releases = cursor.fetchall()
        conn.close()
        
        return render_template('dashboard.html', releases=releases)
    
    @app.route('/releases/<release_id>')
    def release_details(release_id):
        # Fetch release details
        conn = sqlite3.connect(os.path.join(RELEASE_TOOL_PATH, 'releases.db'))
        conn.row_factory = sqlite3.Row
        cursor = conn.cursor()
        
        cursor.execute('SELECT * FROM releases WHERE release_id = ?', (release_id,))
        release = cursor.fetchone()
        
        cursor.execute('SELECT * FROM approvals WHERE release_id = ?', (release_id,))
        approvals = cursor.fetchall()
        
        cursor.execute('SELECT * FROM health_checks WHERE release_id = ?', (release_id,))
        health_checks = cursor.fetchall()
        
        conn.close()
        
        if not release:
            return "Release not found", 404
        
        return render_template('release_details.html', 
                              release=release, 
                              approvals=approvals,
                              health_checks=health_checks)
    
    @app.route('/create_release', methods=['GET', 'POST'])
    def create_release():
        if request.method == 'POST':
            target_branch = request.form.get('target_branch')
            description = request.form.get('description')
            
            # Create release request
            repo = git.Repo(STG_PATH)
            remote = repo.remote()
            remote.fetch()
            
            target_commit = repo.refs[f'refs/remotes/origin/{target_branch}'].commit.hexsha
            release_id = create_release_request(target_commit)
            
            return redirect(url_for('release_details', release_id=release_id))
        
        # GET - show form
        repo = git.Repo(STG_PATH)
        branches = [ref.name.replace('origin/', '') 
                   for ref in repo.refs if ref.name.startswith('refs/remotes/origin/')]
        
        return render_template('create_release.html', branches=branches)
    
    @app.route('/approve_release/<release_id>', methods=['POST'])
    def approve_release_route(release_id):
        approver = request.form.get('approver')
        comments = request.form.get('comments', '')
        
        approve_release(release_id, approver, comments)
        
        return redirect(url_for('release_details', release_id=release_id))
    
    @app.route('/schedule_release/<release_id>', methods=['POST'])
    def schedule_release_route(release_id):
        scheduled_time = request.form.get('scheduled_time')
        
        schedule_release(release_id, scheduled_time)
        
        return redirect(url_for('release_details', release_id=release_id))
    
    # Start the dashboard in a separate thread
    thread = threading.Thread(target=lambda: app.run(host='0.0.0.0', port=port))
    thread.daemon = True
    thread.start()
    
    logger.info(f"Web dashboard started at http://localhost:{port}")

# Scheduler daemon
def start_scheduler():
    """Start the scheduler daemon to process scheduled releases"""
    while True:
        try:
            # Check for due releases every minute
            releases_executed = check_scheduled_releases()
            if releases_executed:
                logger.info(f"Executed {releases_executed} scheduled releases")
        except Exception as e:
            error_logger.error(f"Scheduler error: {str(e)}")
        
        time.sleep(60)  # Check every minute

# Extension to main function to support these features
def extended_main():
    """Extended main function with support for advanced features"""
    # Parse command line arguments
    parser = argparse.ArgumentParser(description="Advanced Release Tool")
    
    # Original arguments
    parser.add_argument("--dry-run", action="store_true", help="Perform a dry run without making actual changes")
    parser.add_argument("--no-emails", action="store_true", help="Don't send emails to committers")
    parser.add_argument("--force", action="store_true", help="Force release even with warnings")
    parser.add_argument("--skip-safety-checks", action="store_true", help="Skip safety validation checks")
    
    # New arguments for extended features
    parser.add_argument("--create-request", action="store_true", help="Create a release request")
    parser.add_argument("--approve", metavar="RELEASE_ID", help="Approve a release")
    parser.add_argument("--approver", help="Name of the approver")
    parser.add_argument("--schedule", metavar="RELEASE_ID", help="Schedule a release")
    parser.add_argument("--at", metavar="TIME", help="Time to schedule the release (ISO format)")
    parser.add_argument("--rollback", metavar="RELEASE_ID", help="Rollback a release")
    parser.add_argument("--start-dashboard", action="store_true", help="Start the web dashboard")
    parser.add_argument("--port", type=int, default=5000, help="Port for web dashboard")
    parser.add_argument("--start-scheduler", action="store_true", help="Start the scheduler daemon")
    parser.add_argument("--target-commit", help="Target commit for release")
    parser.add_argument("--release-id", help="Release ID for operations")
    parser.add_argument("--generate-plan", action="store_true", help="Generate a release plan without executing")
    
    args = parser.parse_args()
    
    # Set up database
    setup_database()
    
    # Handle extended commands
    if args.create_request:
        # Create a release request
        repo = git.Repo(STG_PATH)
        tracking_branch = repo.active_branch.tracking_branch()
        
        if not tracking_branch:
            logger.error("No tracking branch found")
            return 1
        
        remote_commit = repo.commit(tracking_branch.name).hexsha
        release_id = create_release_request(remote_commit)
        
        logger.info(f"Created release request: {release_id}")
        logger.info(f"Request approvals using: {sys.argv[0]} --approve {release_id} --approver NAME")
        return 0
    
    elif args.approve:
        # Approve a release
        if not args.approver:
            logger.error("Missing required argument: --approver")
            return 1
        
        approve_release(args.approve, args.approver)
        return 0
    
    elif args.schedule:
        # Schedule a release
        if not args.at:
            logger.error("Missing required argument: --at")
            return 1
        
        if schedule_release(args.schedule, args.at):
            logger.info(f"Release {args.schedule} scheduled for {args.at}")
        else:
            logger.error(f"Failed to schedule release {args.schedule}")
            return 1
        return 0
    
    elif args.rollback:
        # Execute a rollback
        conn = sqlite3.connect(os.path.join(RELEASE_TOOL_PATH, 'releases.db'))
        cursor = conn.cursor()
        
        cursor.execute('SELECT commit_hash FROM releases WHERE release_id = ?', (args.rollback,))
        result = cursor.fetchone()
        
        if not result:
            logger.error(f"Release {args.rollback} not found")
            return 1
        
        starting_commit_hash = result[0]
        conn.close()
        
        if rollback_to_commit(starting_commit_hash):
            logger.info(f"Successfully rolled back release {args.rollback}")
            return 0
        else:
            logger.error(f"Failed to roll back release {args.rollback}")
            return 1
    
    elif args.start_dashboard:
        # Start the web dashboard
        start_dashboard(args.port)
        
        # Keep the main thread alive
        try:
            while True:
                time.sleep(1)
        except KeyboardInterrupt:
            logger.info("Dashboard stopped")
        
        return 0
    
    elif args.start_scheduler:
        # Start the scheduler daemon
        logger.info("Starting scheduler daemon")
        start_scheduler()
        return 0
    
    elif args.generate_plan:
        # Generate a release plan without executing
        repo = git.Repo(STG_PATH)
        current_branch = repo.active_branch
        tracking_branch = current_branch.tracking_branch()
        
        if not tracking_branch:
            logger.error("No tracking branch found")
            return 1
        
        # Get changes between branches
        diff_output = repo.git.diff(f"{current_branch.name}..{tracking_branch.name}", name_status=True)
        
        # Build change dictionary
        changed_files = {}
        for line in diff_output.splitlines():
            parts = line.split("\t")
            status_code = parts[0]
            
            if status_code.startswith("R"):  # Renamed file
                old_path = parts[1]
                new_path = parts[2]
                changed_files[new_path] = {
                    "status": status_code,
                    "old_path": old_path
                }
            else:
                file_path = parts[1]
                changed_files[file_path] = {
                    "status": status_code
                }
        
        # Generate plan
        plan_file = generate_release_plan(repo, current_branch, tracking_branch, changed_files)
        
        if plan_file:
            logger.info(f"Release plan generated: {plan_file}")
            return 0
        else:
            logger.error("Failed to generate release plan")
            return 1
    
    # If none of the extended commands were used, proceed with standard release
    return main()

if __name__ == "__main__":
    sys.exit(extended_main())
```

## Templates for Web Dashboard

For the web dashboard, we'll need some basic HTML templates:

### dashboard.html
```html
<!DOCTYPE html>
<html>
<head>
    <title>Release Management Dashboard</title>
    <style>
        body { font-family: Arial, sans-serif; margin: 0; padding: 20px; }
        table { width: 100%; border-collapse: collapse; }
        th, td { padding: 8px; text-align: left; border-bottom: 1px solid #ddd; }
        tr:hover { background-color: #f5f5f5; }
        .status-PENDING_APPROVAL { color: orange; }
        .status-APPROVED { color: blue; }
        .status-SCHEDULED { color: purple; }
        .status-EXECUTING { color: goldenrod; }
        .status-COMPLETED { color: green; }
        .status-FAILED { color: red; }
        .button { 
            display: inline-block; 
            padding: 10px 15px; 
            background-color: #4CAF50; 
            color: white; 
            text-decoration: none; 
            border-radius: 4px;
        }
    </style>
</head>
<body>
    <h1>Release Management Dashboard</h1>
    
    <p>
        <a href="/create_release" class="button">Create New Release</a>
    </p>
    
    <h2>Recent Releases</h2>
    
    <table>
        <tr>
            <th>ID</th>
            <th>Status</th>
            <th>Created By</th>
            <th>Created At</th>
            <th>Scheduled For</th>
            <th>Success</th>
        </tr>
        {% for release in releases %}
        <tr>
            <td><a href="/releases/{{ release.release_id }}">{{ release.release_id }}</a></td>
            <td class="status-{{ release.status }}">{{ release.status }}</td>
            <td>{{ release.created_by }}</td>
            <td>{{ release.created_at }}</td>
            <td>{{ release.scheduled_for or 'Not scheduled' }}</td>
            <td>{{ 'Yes' if release.success else 'No' if release.success is not none else 'Not completed' }}</td>
        </tr>
        {% endfor %}
    </table>
</body>
</html>
```

### release_details.html
```html
<!DOCTYPE html>
<html>
<head>
    <title>Release Details: {{ release.release_id }}</title>
    <style>
        body { font-family: Arial, sans-serif; margin: 0; padding: 20px; }
        table { width: 100%; border-collapse: collapse; margin-bottom: 20px; }
        th, td { padding: 8px; text-align: left; border-bottom: 1px solid #ddd; }
        tr:hover { background-color: #f5f5f5; }
        .status-PENDING_APPROVAL { color: orange; }
        .status-APPROVED { color: blue; }
        .status-SCHEDULED { color: purple; }
        .status-EXECUTING { color: goldenrod; }
        .status-COMPLETED { color: green; }
        .status-FAILED { color: red; }
        .health-HEALTHY { color: green; }
        .health-WARNING { color: orange; }
        .health-CRITICAL { color: red; }
        .button { 
            display: inline-block; 
            padding: 10px 15px; 
            background-color: #4CAF50; 
            color: white; 
            text-decoration: none; 
            border-radius: 4px;
            margin-right: 10px;
        }
        .section { margin-bottom: 30px; }
        form { margin-bottom: 20px; padding: 15px; background-color: #f9f9f9; border-radius: 4px; }
        input, textarea { width: 100%; padding: 8px; margin: 5px 0 15px 0; display: block; border: 1px solid #ccc; border-radius: 4px; }
        input[type=submit] { background-color: #4CAF50; color: white; cursor: pointer; }
    </style>
</head>
<body>
    <h1>Release Details: {{ release.release_id }}</h1>
    
    <p>
        <a href="/" class="button">Back to Dashboard</a>
    </p>
    
    <div class="section">
        <h2>General Information</h2>
        <table>
            <tr>
                <th>Status</th>
                <td class="status-{{ release.status }}">{{ release.status }}</td>
            </tr>
            <tr>
                <th>Created By</th>
                <td>{{ release.created_by }}</td>
            </tr>
            <tr>
                <th>Created At</th>
                <td>{{ release.created_at }}</td>
            </tr>
            <tr>
                <th>Scheduled For</th>
                <td>{{ release.scheduled_for or 'Not scheduled' }}</td>
            </tr>
            <tr>
                <th>Executed At</th>
                <td>{{ release.executed_at or 'Not executed' }}</td>
            </tr>
            <tr>
                <th>Starting Commit</th>
                <td>{{ release.commit_hash }}</td>
            </tr>
            <tr>
                <th>Target Commit</th>
                <td>{{ release.target_commit_hash }}</td>
            </tr>
            <tr>
                <th>Success</th>
                <td>{{ 'Yes' if release.success else 'No' if release.success is not none else 'Not completed' }}</td>
            </tr>
        </table>
    </div>
    
    <div class="section">
        <h2>Approvals</h2>
        {% if approvals %}
        <table>
            <tr>
                <th>Approver</th>
                <th>Approved At</th>
                <th>Comments</th>
            </tr>
            {% for approval in approvals %}
            <tr>
                <td>{{ approval.approver }}</td>
                <td>{{ approval.approved_at }}</td>
                <td>{{ approval.comments }}</td>
            </tr>
            {% endfor %}
        </table>
        {% else %}
        <p>No approvals yet.</p>
        {% endif %}
        
        {% if release.status == 'PENDING_APPROVAL' %}
        <h3>Approve Release</h3>
        <form action="/approve_release/{{ release.release_id }}" method="post">
            <label for="approver">Your Name:</label>
            <input type="text" id="approver" name="approver" required>
            
            <label for="comments">Comments:</label>
            <textarea id="comments" name="comments"></textarea>
            
            <input type="submit" value="Approve Release">
        </form>
        {% endif %}
    </div>
    
    {% if release.status == 'APPROVED' %}
    <div class="section">
        <h2>Schedule Release</h2>
        <form action="/schedule_release/{{ release.release_id }}" method="post">
            <label for="scheduled_time">Schedule for:</label>
            <input type="datetime-local" id="scheduled_time" name="scheduled_time" required>
            
            <input type="submit" value="Schedule Release">
        </form>
    </div>
    {% endif %}
    
    {% if health_checks %}
    <div class="section">
        <h2>Health Checks</h2>
        <table>
            <tr>
                <th>Check</th>
                <th>Status</th>
                <th>Time</th>
                <th>Details</th>
            </tr>
            {% for check in health_checks %}
            <tr>
                <td>{{ check.check_name }}</td>
                <td class="health-{{ check.status }}">{{ check.status }}</td>
                <td>{{ check.checked_at }}</td>
                <td>{{ check.details }}</td>
            </tr>
            {% endfor %}
        </table>
    </div>
    {% endif %}
    
    {% if release.status == 'COMPLETED' or release.status == 'FAILED' %}
    <div class="section">
        <h2>Actions</h2>
        <form action="/rollback/{{ release.release_id }}" method="post" onsubmit="return confirm('Are you sure you want to roll back this release? This cannot be undone.');">
            <input type="submit" value="Rollback Release" style="background-color: #f44336;">
        </form>
    </div>
    {% endif %}
</body>
</html>
```

### create_release.html
```html
<!DOCTYPE html>
<html>
<head>
    <title>Create New Release</title>
    <style>
        body { font-family: Arial, sans-serif; margin: 0; padding: 20px; }
        form { max-width: 600px; margin: 0 auto; padding: 20px; background-color: #f9f9f9; border-radius: 4px; }
        input, select, textarea { width: 100%; padding: 10px; margin: 5px 0 15px 0; display: block; border: 1px solid #ccc; border-radius: 4px; }
        input[type=submit] { background-color: #4CAF50; color: white; cursor: pointer; }
        label { font-weight: bold; }
        .button {
            display: inline-block;
            padding: 10px 15px;
            background-color: #555;
            color: white;
            text-decoration: none;
            border-radius: 4px;
            margin-bottom: 20px;
        }
    </style>
</head>
<body>
    <h1>Create New Release</h1>
    
    <a href="/" class="button">Back to Dashboard</a>
    
    <form action="/create_release" method="post">
        <label for="target_branch">Target Branch:</label>
        <select id="target_branch" name="target_branch" required>
            {% for branch in branches %}
            <option value="{{ branch }}">{{ branch }}</option>
            {% endfor %}
        </select>
        
        <label for="description">Release Description:</label>
        <textarea id="description" name="description" rows="4"></textarea>
        
        <input type="submit" value="Create Release Request">
    </form>
</body>
</html>
```

## Summary of Enhancements

This extension adds several enterprise-grade capabilities to our release tool:

1. **Formal Approval Workflow**
   - Release requests must be approved by multiple parties
   - Full tracking of approvals with timestamps and comments
   - Dashboard for approval management

2. **Scheduled Releases**
   - Schedule releases for specific times
   - Automated execution at scheduled time
   - Background daemon for processing scheduled releases

3. **Post-Release Health Checks**
   - Automated verification of system health
   - Multiple check types (service status, disk space, response times, errors)
   - Potential for automated rollback on critical failures

4. **Comprehensive Release Planning**
   - Detailed release plan generation
   - Safety checks and rollback instructions
   - Organized view of changes by directory

5. **Web Dashboard**
   - Visual management of releases
   - Status tracking and progress monitoring
   - Approval and scheduling interfaces

6. **Database Backend**
   - Persistent storage of release information
   - Complete audit trail of activities
   - Support for historical reporting

These features transform our tool from a simple file synchronization utility into a complete enterprise release management platform suitable for critical systems with large development teams.


<!-- Content from Relwork-gk3.md -->



Using python and the gitpython library, create a script that examines the current branch of the local repository in the current directory and compares against the branch in the remote. It should iterate over change in the remote and print out the type of change such as added file, removed file, changed file etc and the file name along with the commiter for the change. This will be the beginning of the main loop in a release tool that will be used to perform file releases on a rather large file tree. For now, just stub the functions that would be used to perform actual changes and print out the above information for each. 

Here is some additional information.  The local repo is under directory /stg and the real files under directory /realpath . The directory and file structures under those paths are exactly the same  except the tree under /stg/relase_tool which is where all the release code will be located and also has backup and log directories.  Any action that modifies an file in anyway should first create a backup of the file (use timestamped backup directories uder /stg/release_tool/backups. All activities should be logged to timestamped log files under /stg/release_tool/logs. Additionally, create a diff file for each release which summarizes the changes and contains a lower section with full diffs of the changes. For new files or deleted files then the full diffs are not needed but record in summary. Keep track of changes for each commiter in a manner that allows us to email the changes made by that committer to them after the release is complete. In the event of failures then try to continue as much as possible but record all details in a seperate log file. 

```python
Here's an enhanced version of the script that incorporates your additional requirements. This version includes backup functionality, logging, diff file generation, per-committer change tracking, and error handling with continuation:

```python
import git
from git import Repo
from typing import List, Tuple, Dict
import os
import shutil
from datetime import datetime
import logging
from collections import defaultdict
import traceback

class ReleaseTool:
    def __init__(self, repo_path: str = "/stg", real_path: str = "/realpath"):
        """Initialize the release tool with repository and real paths."""
        self.repo_path = repo_path
        self.real_path = real_path
        self.release_tool_path = os.path.join(repo_path, "release_tool")
        self.backup_base_path = os.path.join(self.release_tool_path, "backups")
        self.log_base_path = os.path.join(self.release_tool_path, "logs")
        
        # Create necessary directories
        os.makedirs(self.backup_base_path, exist_ok=True)
        os.makedirs(self.log_base_path, exist_ok=True)
        
        # Setup timestamp for this release
        self.timestamp = datetime.now().strftime("%Y%m%d_%H%M%S")
        self.backup_path = os.path.join(self.backup_base_path, f"backup_{self.timestamp}")
        os.makedirs(self.backup_path, exist_ok=True)
        
        # Setup logging
        self.setup_logging()
        
        # Track changes by committer
        self.committer_changes: Dict[str, List[str]] = defaultdict(list)
        
        # Diff file for this release
        self.diff_file = os.path.join(self.log_base_path, f"diff_{self.timestamp}.txt")
        
        try:
            self.repo = Repo(repo_path)
            self.remote = self.repo.remote()
        except git.exc.InvalidGitRepositoryError:
            raise Exception(f"Error: {repo_path} is not a valid git repository")
        except git.exc.NoSuchPathError:
            raise Exception(f"Error: Path {repo_path} does not exist")

    def setup_logging(self):
        """Setup logging for the release process."""
        log_file = os.path.join(self.log_base_path, f"release_{self.timestamp}.log")
        error_log_file = os.path.join(self.log_base_path, f"errors_{self.timestamp}.log")
        
        # Main logger
        self.logger = logging.getLogger("release")
        self.logger.setLevel(logging.INFO)
        fh = logging.FileHandler(log_file)
        fh.setFormatter(logging.Formatter('%(asctime)s - %(levelname)s - %(message)s'))
        self.logger.addHandler(fh)
        
        # Error logger
        self.error_logger = logging.getLogger("errors")
        self.error_logger.setLevel(logging.ERROR)
        efh = logging.FileHandler(error_log_file)
        efh.setFormatter(logging.Formatter('%(asctime)s - %(levelname)s - %(message)s'))
        self.error_logger.addHandler(efh)

    def backup_file(self, file_path: str) -> str:
        """Create a backup of a file before modification."""
        try:
            if os.path.exists(file_path):
                relative_path = os.path.relpath(file_path, self.real_path)
                backup_path = os.path.join(self.backup_path, relative_path)
                os.makedirs(os.path.dirname(backup_path), exist_ok=True)
                shutil.copy2(file_path, backup_path)
                self.logger.info(f"Created backup of {file_path} to {backup_path}")
                return backup_path
            return None
        except Exception as e:
            self.error_logger.error(f"Failed to backup {file_path}: {str(e)}")
            return None

    def get_current_branch(self) -> str:
        """Get the name of the current active branch."""
        return self.repo.active_branch.name

    def fetch_remote(self):
        """Fetch updates from remote repository."""
        try:
            self.remote.fetch()
            self.logger.info("Successfully fetched remote updates")
        except git.exc.GitCommandError as e:
            self.error_logger.error(f"Error fetching from remote: {str(e)}")
            raise

    def get_branch_differences(self) -> List[Tuple[str, str, str, str]]:
        """
        Compare local branch with remote branch and return list of changes.
        Returns list of tuples: (change_type, file_name, commit_hash, committer)
        """
        current_branch = self.get_current_branch()
        remote_branch = f"refs/remotes/origin/{current_branch}"

        changes = []
        
        try:
            commit_diffs = self.repo.git.log(f'{current_branch}..{remote_branch}', 
                                          '--name-status', 
                                          '--pretty=format:%H %an').split('\n')

            current_commit = None
            current_committer = None
            
            for line in commit_diffs:
                if not line:
                    continue
                
                if len(line) > 40 and line[0:40].isalnum():
                    parts = line.split()
                    current_commit = parts[0]
                    current_committer = " ".join(parts[1:])
                else:
                    if line.startswith(('A', 'M', 'D')):
                        parts = line.split('\t')
                        if len(parts) >= 2:
                            status = parts[0]
                            file_name = parts[1]
                            
                            if status.startswith('A'):
                                change_type = "added"
                            elif status.startswith('M'):
                                change_type = "modified"
                            elif status.startswith('D'):
                                change_type = "deleted"
                            else:
                                continue
                            
                            changes.append((change_type, file_name, current_commit, current_committer))

            return changes

        except git.exc.GitCommandError as e:
            self.error_logger.error(f"Error comparing branches: {str(e)}")
            raise

    def get_file_diff(self, file_name: str, commit_hash: str) -> str:
        """Get the diff for a specific file in a commit."""
        try:
            diff = self.repo.git.show(commit_hash, '--', file_name)
            return diff
        except git.exc.GitCommandError as e:
            self.error_logger.error(f"Error getting diff for {file_name}: {str(e)}")
            return ""

    def process_added_file(self, file_name: str, commit_hash: str, committer: str):
        """Process added files."""
        try:
            src_path = os.path.join(self.repo_path, file_name)
            dest_path = os.path.join(self.real_path, file_name)
            os.makedirs(os.path.dirname(dest_path), exist_ok=True)
            shutil.copy2(src_path, dest_path)
            self.logger.info(f"Added file: {file_name} -> {dest_path}")
            
            # Track change for committer
            self.committer_changes[committer].append(f"Added: {file_name}")
            
            return True
        except Exception as e:
            self.error_logger.error(f"Failed to process added file {file_name}: {str(e)}\n{traceback.format_exc()}")
            return False

    def process_modified_file(self, file_name: str, commit_hash: str, committer: str):
        """Process modified files."""
        try:
            real_file_path = os.path.join(self.real_path, file_name)
            self.backup_file(real_file_path)
            
            src_path = os.path.join(self.repo_path, file_name)
            shutil.copy2(src_path, real_file_path)
            self.logger.info(f"Modified file: {file_name} -> {real_file_path}")
            
            # Track change for committer
            self.committer_changes[committer].append(f"Modified: {file_name}")
            
            return True
        except Exception as e:
            self.error_logger.error(f"Failed to process modified file {file_name}: {str(e)}\n{traceback.format_exc()}")
            return False

    def process_deleted_file(self, file_name: str, commit_hash: str, committer: str):
        """Process deleted files."""
        try:
            real_file_path = os.path.join(self.real_path, file_name)
            if os.path.exists(real_file_path):
                self.backup_file(real_file_path)
                os.remove(real_file_path)
                self.logger.info(f"Deleted file: {real_file_path}")
            
            # Track change for committer
            self.committer_changes[committer].append(f"Deleted: {file_name}")
            
            return True
        except Exception as e:
            self.error_logger.error(f"Failed to process deleted file {file_name}: {str(e)}\n{traceback.format_exc()}")
            return False

    def generate_diff_file(self, changes: List[Tuple[str, str, str, str]]):
        """Generate a diff file summarizing changes."""
        try:
            with open(self.diff_file, 'w') as f:
                f.write(f"Release Diff Report - {self.timestamp}\n")
                f.write("=" * 80 + "\n\n")
                f.write("Summary of Changes:\n")
                f.write("-" * 80 + "\n")
                
                for change_type, file_name, commit_hash, committer in changes:
                    f.write(f"Change type: {change_type}\n")
                    f.write(f"File: {file_name}\n")
                    f.write(f"Commit: {commit_hash[:8]}\n")
                    f.write(f"Committer: {committer}\n")
                    f.write("-" * 80 + "\n")
                
                f.write("\nDetailed Diffs:\n")
                f.write("=" * 80 + "\n")
                
                for change_type, file_name, commit_hash, committer in changes:
                    if change_type == "modified":
                        f.write(f"\nDiff for {file_name} (Commit: {commit_hash[:8]}):\n")
                        f.write("-" * 80 + "\n")
                        diff = self.get_file_diff(file_name, commit_hash)
                        f.write(diff)
                        f.write("\n" + "-" * 80 + "\n")
                    elif change_type == "added":
                        f.write(f"\nNew file added: {file_name} (Commit: {commit_hash[:8]})\n")
                        f.write("-" * 80 + "\n")
                    elif change_type == "deleted":
                        f.write(f"\nFile deleted: {file_name} (Commit: {commit_hash[:8]})\n")
                        f.write("-" * 80 + "\n")
            
            self.logger.info(f"Generated diff file: {self.diff_file}")
        except Exception as e:
            self.error_logger.error(f"Failed to generate diff file: {str(e)}\n{traceback.format_exc()}")

    def save_committer_changes(self):
        """Save committer changes to files for later email notification."""
        try:
            committer_dir = os.path.join(self.log_base_path, f"committer_changes_{self.timestamp}")
            os.makedirs(committer_dir, exist_ok=True)
            
            for committer, changes in self.committer_changes.items():
                # Create a safe filename from committer name
                safe_committer = "".join(c if c.isalnum() else "_" for c in committer)
                committer_file = os.path.join(committer_dir, f"{safe_committer}.txt")
                
                with open(committer_file, 'w') as f:
                    f.write(f"Changes by {committer} - {self.timestamp}\n")
                    f.write("=" * 80 + "\n\n")
                    for change in changes:
                        f.write(f"{change}\n")
                
                self.logger.info(f"Saved changes for committer {committer} to {committer_file}")
        except Exception as e:
            self.error_logger.error(f"Failed to save committer changes: {str(e)}\n{traceback.format_exc()}")

    def process_changes(self):
        """Main loop to process changes between local and remote branches."""
        try:
            print(f"Processing changes for branch: {self.get_current_branch()}")
            self.logger.info(f"Starting release process for branch: {self.get_current_branch()}")
            print("Fetching remote updates...")
            self.fetch_remote()

            changes = self.get_branch_differences()
            
            if not changes:
                print("No changes found between local and remote branches")
                self.logger.info("No changes found between local and remote branches")
                return

            print(f"\nFound {len(changes)} changes:")
            self.logger.info(f"Found {len(changes)} changes")
            print("-" * 80)

            successful_changes = []
            failed_changes = 0

            for change_type, file_name, commit_hash, committer in changes:
                try:
                    print(f"Change type: {change_type}")
                    print(f"File: {file_name}")
                    print(f"Commit: {commit_hash[:8]}")
                    print(f"Committer: {committer}")
                    
                    success = False
                    # Skip files under release_tool directory
                    if file_name.startswith("release_tool/"):
                        print("Skipping release tool file")
                        self.logger.info(f"Skipping release tool file: {file_name}")
                        continue
                    
                    # Call appropriate processing function based on change type
                    if change_type == "added":
                        success = self.process_added_file(file_name, commit_hash, committer)
                    elif change_type == "modified":
                        success = self.process_modified_file(file_name, commit_hash, committer)
                    elif change_type == "deleted":
                        success = self.process_deleted_file(file_name, commit_hash, committer)
                    
                    if success:
                        successful_changes.append((change_type, file_name, commit_hash, committer))
                    else:
                        failed_changes += 1
                    
                    print("-" * 80)
                except Exception as e:
                    self.error_logger.error(f"Error processing {change_type} change for {file_name}: {str(e)}\n{traceback.format_exc()}")
                    print(f"Error processing change, continuing with next file: {str(e)}")
                    failed_changes += 1
                    print("-" * 80)

            # Generate diff file with successful changes
            if successful_changes:
                self.generate_diff_file(successful_changes)
                self.save_committer_changes()

            print(f"\nRelease complete:")
            print(f"Successful changes: {len(successful_changes)}")
            print(f"Failed changes: {failed_changes}")
            self.logger.info(f"Release complete: {len(successful_changes)} successful, {failed_changes} failed")

            if failed_changes > 0:
                print(f"Warning: {failed_changes} changes failed. Check error log at {self.log_base_path}/errors_{self.timestamp}.log")
                self.logger.warning(f"{failed_changes} changes failed")

        except Exception as e:
            self.error_logger.error(f"Critical error in release process: {str(e)}\n{traceback.format_exc()}")
            print(f"Critical error: {str(e)}")
            raise

def main():
    try:
        # Initialize release tool with specific paths
        release_tool = ReleaseTool(repo_path="/stg", real_path="/realpath")
        # Process changes
        release_tool.process_changes()
    except Exception as e:
        print(f"Failed to process release: {str(e)}")
        exit(1)

if __name__ == "__main__":
    main()

```
record starting commit for rollback
Recording the current commit hash before starting the release process is a great idea for enabling simple rollback. The best place to record this value is in the `process_changes` method, right after fetching remote updates but before processing any changes. This ensures:

1. We have the latest state of the repository after the fetch
2. We capture the commit hash before any modifications are made
3. The value is available for logging and potential rollback operations

Here's how we can modify the `ReleaseTool` class to include this functionality. I'll add a new instance variable to store the commit hash and modify the `process_changes` method to record it at the appropriate point. I'll also add a basic rollback stub to show how it could be used:

```python
import git
from git import Repo
from typing import List, Tuple, Dict
import os
import shutil
from datetime import datetime
import logging
from collections import defaultdict
import traceback

class ReleaseTool:
    def __init__(self, repo_path: str = "/stg", real_path: str = "/realpath"):
        """Initialize the release tool with repository and real paths."""
        self.repo_path = repo_path
        self.real_path = real_path
        self.release_tool_path = os.path.join(repo_path, "release_tool")
        self.backup_base_path = os.path.join(self.release_tool_path, "backups")
        self.log_base_path = os.path.join(self.release_tool_path, "logs")
        
        # Create necessary directories
        os.makedirs(self.backup_base_path, exist_ok=True)
        os.makedirs(self.log_base_path, exist_ok=True)
        
        # Setup timestamp for this release
        self.timestamp = datetime.now().strftime("%Y%m%d_%H%M%S")
        self.backup_path = os.path.join(self.backup_path, f"backup_{self.timestamp}")
        os.makedirs(self.backup_path, exist_ok=True)
        
        # Setup logging
        self.setup_logging()
        
        # Track changes by committer
        self.committer_changes: Dict[str, List[str]] = defaultdict(list)
        
        # Diff file for this release
        self.diff_file = os.path.join(self.log_base_path, f"diff_{self.timestamp}.txt")
        
        # Store the starting commit hash
        self.starting_commit = None
        
        try:
            self.repo = Repo(repo_path)
            self.remote = self.repo.remote()
        except git.exc.InvalidGitRepositoryError:
            raise Exception(f"Error: {repo_path} is not a valid git repository")
        except git.exc.NoSuchPathError:
            raise Exception(f"Error: Path {repo_path} does not exist")

    def setup_logging(self):
        """Setup logging for the release process."""
        log_file = os.path.join(self.log_base_path, f"release_{self.timestamp}.log")
        error_log_file = os.path.join(self.log_base_path, f"errors_{self.timestamp}.log")
        
        # Main logger
        self.logger = logging.getLogger("release")
        self.logger.setLevel(logging.INFO)
        fh = logging.FileHandler(log_file)
        fh.setFormatter(logging.Formatter('%(asctime)s - %(levelname)s - %(message)s'))
        self.logger.addHandler(fh)
        
        # Error logger
        self.error_logger = logging.getLogger("errors")
        self.error_logger.setLevel(logging.ERROR)
        efh = logging.FileHandler(error_log_file)
        efh.setFormatter(logging.Formatter('%(asctime)s - %(levelname)s - %(message)s'))
        self.error_logger.addHandler(efh)

    def backup_file(self, file_path: str) -> str:
        """Create a backup of a file before modification."""
        try:
            if os.path.exists(file_path):
                relative_path = os.path.relpath(file_path, self.real_path)
                backup_path = os.path.join(self.backup_path, relative_path)
                os.makedirs(os.path.dirname(backup_path), exist_ok=True)
                shutil.copy2(file_path, backup_path)
                self.logger.info(f"Created backup of {file_path} to {backup_path}")
                return backup_path
            return None
        except Exception as e:
            self.error_logger.error(f"Failed to backup {file_path}: {str(e)}")
            return None

    def get_current_branch(self) -> str:
        """Get the name of the current active branch."""
        return self.repo.active_branch.name

    def fetch_remote(self):
        """Fetch updates from remote repository."""
        try:
            self.remote.fetch()
            self.logger.info("Successfully fetched remote updates")
        except git.exc.GitCommandError as e:
            self.error_logger.error(f"Error fetching from remote: {str(e)}")
            raise

    def get_branch_differences(self) -> List[Tuple[str, str, str, str]]:
        """
        Compare local branch with remote branch and return list of changes.
        Returns list of tuples: (change_type, file_name, commit_hash, committer)
        """
        current_branch = self.get_current_branch()
        remote_branch = f"refs/remotes/origin/{current_branch}"

        changes = []
        
        try:
            commit_diffs = self.repo.git.log(f'{current_branch}..{remote_branch}', 
                                          '--name-status', 
                                          '--pretty=format:%H %an').split('\n')

            current_commit = None
            current_committer = None
            
            for line in commit_diffs:
                if not line:
                    continue
                
                if len(line) > 40 and line[0:40].isalnum():
                    parts = line.split()
                    current_commit = parts[0]
                    current_committer = " ".join(parts[1:])
                else:
                    if line.startswith(('A', 'M', 'D')):
                        parts = line.split('\t')
                        if len(parts) >= 2:
                            status = parts[0]
                            file_name = parts[1]
                            
                            if status.startswith('A'):
                                change_type = "added"
                            elif status.startswith('M'):
                                change_type = "modified"
                            elif status.startswith('D'):
                                change_type = "deleted"
                            else:
                                continue
                            
                            changes.append((change_type, file_name, current_commit, current_committer))

            return changes

        except git.exc.GitCommandError as e:
            self.error_logger.error(f"Error comparing branches: {str(e)}")
            raise

    def get_file_diff(self, file_name: str, commit_hash: str) -> str:
        """Get the diff for a specific file in a commit."""
        try:
            diff = self.repo.git.show(commit_hash, '--', file_name)
            return diff
        except git.exc.GitCommandError as e:
            self.error_logger.error(f"Error getting diff for {file_name}: {str(e)}")
            return ""

    def process_added_file(self, file_name: str, commit_hash: str, committer: str):
        """Process added files."""
        try:
            src_path = os.path.join(self.repo_path, file_name)
            dest_path = os.path.join(self.real_path, file_name)
            os.makedirs(os.path.dirname(dest_path), exist_ok=True)
            shutil.copy2(src_path, dest_path)
            self.logger.info(f"Added file: {file_name} -> {dest_path}")
            
            # Track change for committer
            self.committer_changes[committer].append(f"Added: {file_name}")
            
            return True
        except Exception as e:
            self.error_logger.error(f"Failed to process added file {file_name}: {str(e)}\n{traceback.format_exc()}")
            return False

    def process_modified_file(self, file_name: str, commit_hash: str, committer: str):
        """Process modified files."""
        try:
            real_file_path = os.path.join(self.real_path, file_name)
            self.backup_file(real_file_path)
            
            src_path = os.path.join(self.repo_path, file_name)
            shutil.copy2(src_path, real_file_path)
            self.logger.info(f"Modified file: {file_name} -> {real_file_path}")
            
            # Track change for committer
            self.committer_changes[committer].append(f"Modified: {file_name}")
            
            return True
        except Exception as e:
            self.error_logger.error(f"Failed to process modified file {file_name}: {str(e)}\n{traceback.format_exc()}")
            return False

    def process_deleted_file(self, file_name: str, commit_hash: str, committer: str):
        """Process deleted files."""
        try:
            real_file_path = os.path.join(self.real_path, file_name)
            if os.path.exists(real_file_path):
                self.backup_file(real_file_path)
                os.remove(real_file_path)
                self.logger.info(f"Deleted file: {real_file_path}")
            
            # Track change for committer
            self.committer_changes[committer].append(f"Deleted: {file_name}")
            
            return True
        except Exception as e:
            self.error_logger.error(f"Failed to process deleted file {file_name}: {str(e)}\n{traceback.format_exc()}")
            return False

    def rollback_to_starting_commit(self):
        """Stub for rollback functionality using the stored starting commit."""
        if self.starting_commit is None:
            self.logger.error("Cannot rollback: Starting commit not recorded")
            return False
        
        try:
            self.logger.info(f"Rolling back to commit: {self.starting_commit}")
            # Here you would implement the actual rollback logic
            # This might involve:
            # 1. Restoring files from backups
            # 2. Resetting the repository to the starting commit
            # 3. Logging the rollback operation
            print(f"STUB: Would rollback to commit {self.starting_commit}")
            return True
        except Exception as e:
```

Now with our goal in mind, examine your process and make suggestions that would improve the release process. This tool if for use with a large development team on critical programs so think hard and deep. Don't modify any code yet but just discuss ways to improve it while keeping in mind the criticality. 

Given that this release tool is intended for use with a large development team working on critical programs, there are several areas where we can enhance the process to improve reliability, safety, auditability, and efficiency. Below, I discuss potential improvements, keeping in mind the critical nature of the software and the need for robustness, traceability, and error recovery. These suggestions are organized into categories for clarity.

---

### 1. **Safety and Rollback Mechanisms**
   - **Problem**: The current rollback mechanism is a stub and relies on backups, but it doesn't fully address repository state or ensure complete recovery in complex scenarios (e.g., partial failures, interrupted releases, or network issues).
   - **Suggestions**:
     - **Atomic Release Transactions**: Implement a more formal transaction-like system where the release process is treated as an atomic operation. This could involve creating a temporary staging area for the release, applying changes there, and only committing to the real path if all operations succeed. If any step fails, the staging area can be discarded, ensuring no partial changes are applied.
     - **Full Repository State Backup**: In addition to file backups, consider creating a full snapshot of the repository state (e.g., using `git bundle` or a tarball of the repository) before starting the release. This would allow for complete restoration of both the working directory and the git state in case of catastrophic failure.
     - **Rollback Verification**: After a rollback, implement a verification step to ensure the system is in the exact state it was before the release started. This could involve comparing file checksums, git commit hashes, and directory structures.
     - **Dry Run Mode**: Add a dry-run mode that simulates the entire release process without making actual changes. This would allow teams to validate the release plan and identify potential issues before executing the real release.
     - **Timeout and Interrupt Handling**: For critical systems, ensure the tool can handle interruptions (e.g., Ctrl+C, network failures) gracefully, pausing the release and offering options to resume, rollback, or abort. This could involve maintaining a state file that tracks progress and allows recovery.

---

### 2. **Auditability and Traceability**
   - **Problem**: While the current logging is good, it may not be sufficient for critical systems where every action must be traceable, auditable, and compliant with regulatory or organizational standards.
   - **Suggestions**:
     - **Immutable Audit Logs**: Store logs in an immutable format (e.g., append-only files or a database) and consider digitally signing them to prevent tampering. This is crucial for compliance with standards like ISO 27001, SOC 2, or other security frameworks.
     - **Detailed Change Metadata**: Expand logging to include more metadata, such as:
       - Timestamps for each operation
       - User executing the release (e.g., via environment variables or authentication)
       - Machine hostname and IP address
       - Git commit messages and full commit metadata
       - File checksums (e.g., SHA256) before and after changes
     - **Centralized Audit Storage**: For a large team, consider sending logs to a centralized audit system (e.g., ELK stack, Splunk, or a database) to enable team-wide visibility, searching, and reporting.
     - **Change Approval Tracking**: Integrate a mechanism to record and verify that changes have been approved (e.g., via a ticketing system like JIRA or a code review system like GitHub/GitLab). This could prevent unapproved changes from being released.
     - **Post-Release Reports**: Generate a comprehensive post-release report that includes all changes, their status (success/failure), and any errors encountered. This report could be automatically emailed to stakeholders or uploaded to a document management system.

---

### 3. **Error Handling and Recovery**
   - **Problem**: While the current script attempts to continue after individual failures, it doesn't provide sophisticated recovery options or detailed error analysis, which is critical for large, complex releases.
   - **Suggestions**:
     - **Granular Error Recovery**: Allow for more granular recovery options, such as retrying failed operations, skipping specific failed changes with approval, or pausing the release for manual intervention. This could be implemented via an interactive mode or a configuration file.
     - **Error Classification**: Categorize errors into severity levels (e.g., critical, warning, informational) and handle them appropriately. For example, critical errors (e.g., repository corruption) should trigger an immediate rollback, while warnings (e.g., a backup failure) might allow continuation with additional logging.
     - **Pre-Release Validation**: Add pre-release checks to validate the environment before starting, such as:
       - Ensuring sufficient disk space for backups
       - Verifying network connectivity to the remote repository
       - Checking file permissions and ownership
       - Validating that the repository is in a clean state (no uncommitted changes)
     - **Post-Failure Analysis**: After a failed release, generate a detailed failure analysis report that includes stack traces, affected files, and suggested remediation steps. This could help the team quickly diagnose and fix issues.
     - **Health Checks**: During the release, periodically perform health checks (e.g., disk space, network connectivity) to detect potential issues before they cause failures.

---

### 4. **Performance and Scalability**
   - **Problem**: For a large file tree and a large development team, the current process might become slow or resource-intensive, especially with frequent releases or many changes.
   - **Suggestions**:
     - **Parallel Processing**: For large file trees, consider parallelizing file operations (e.g., backups, copies, deletes) using Python's `multiprocessing` or `concurrent.futures`. However, ensure thread/process safety when accessing shared resources like logs or the repository.
     - **Incremental Releases**: Optimize the release process to handle incremental updates more efficiently, such as by caching file checksums or using git's diff capabilities to process only changed files.
     - **Batching**: Group related changes into batches to reduce overhead (e.g., process all additions, then all modifications, then all deletions) and minimize repository state changes.
     - **Resource Monitoring**: Monitor system resources (CPU, memory, disk I/O) during the release and throttle operations if necessary to prevent system overload, especially on shared servers.
     - **Distributed Execution**: For very large teams, consider distributing the release process across multiple machines, with a central coordinator to manage state and ensure consistency.

---

### 5. **Security and Access Control**
   - **Problem**: For critical systems, security is paramount, and the current script doesn't address access control, authentication, or secure handling of sensitive data.
   - **Suggestions**:
     - **Authentication and Authorization**: Require authentication for running the release tool (e.g., via SSO, API tokens, or SSH keys) and implement role-based access control (RBAC) to restrict who can perform releases, rollbacks, or view logs.
     - **Secure Backup Storage**: Encrypt backups to protect sensitive data, especially if the backups contain proprietary or customer data. Use strong encryption (e.g., AES-256) and manage encryption keys securely.
     - **Secure Logging**: Ensure logs do not contain sensitive information (e.g., credentials, customer data) and sanitize logs if necessary. Consider logging sensitive operations (e.g., file deletions) in a separate, restricted-access log.
     - **File Permission Preservation**: Ensure that file permissions and ownership are preserved during file operations, especially when copying files to the real path. This is critical for systems where incorrect permissions could cause security vulnerabilities.
     - **Secure Communication**: If the tool needs to communicate with external systems (e.g., email servers, remote repositories), use secure protocols (e.g., HTTPS, SSH) and validate certificates.

---

### 6. **Team Collaboration and Communication**
   - **Problem**: With a large development team, communication and coordination are critical, but the current script doesn't facilitate team workflows or notifications beyond basic committer tracking.
   - **Suggestions**:
     - **Integration with Collaboration Tools**: Integrate with team collaboration tools (e.g., Slack, Microsoft Teams, email) to send real-time notifications about release progress, failures, or completion. For example, notify the team when a release starts, when it fails, or when it completes successfully.
     - **Committer Notifications**: Enhance the committer change tracking to include more detailed notifications, such as diffs, commit messages, and links to relevant tickets or pull requests. Consider using a template system for email notifications to ensure consistency.
     - **Approval Workflow**: Implement a formal approval workflow where releases require sign-off from multiple stakeholders (e.g., developers, QA, security team). This could involve integrating with a ticketing system or using a separate approval database.
     - **Release Notes Generation**: Automatically generate release notes from the changes, including commit messages, ticket numbers, and change summaries. This would help document the release for both technical and non-technical stakeholders.
     - **Interactive Mode**: Add an interactive mode where team members can review and approve changes before they are applied, especially for high-risk changes (e.g., deletions of critical files).

---

### 7. **Testing and Validation**
   - **Problem**: For critical systems, the release tool itself must be thoroughly tested and validated to ensure it works correctly under all conditions, but the current script doesn't include testing infrastructure.
   - **Suggestions**:
     - **Unit and Integration Tests**: Develop a comprehensive test suite for the release tool, including unit tests for individual methods (e.g., `backup_file`, `get_file_diff`) and integration tests for the end-to-end release process. Use mock repositories and file systems to simulate real-world scenarios.
     - **Stress Testing**: Perform stress tests with large file trees, many changes, and simulated failures (e.g., disk full, network interruptions) to ensure the tool is robust under adverse conditions.
     - **Regression Testing**: Maintain a set of regression tests to ensure that new features or bug fixes do not introduce regressions, especially for critical operations like rollback or error handling

***
Add a dry-run option being careful not to break your excellent work. That will finish our session for now so output a final all inclusive code output. 
***


<!-- Content from RelworkGem25.md -->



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




<!-- Content from Specials01.md -->

## WriteRead GK
Here are the simplest and most effective ways to verify if a file or directory is writable by the current user on Linux, starting with the most straightforward methods. These approaches use Python's standard library and are designed for ease of use while being reliable.

### 1. Using `os.access()` (Simplest and Most Direct)
The `os.access()` function is the simplest way to check if a path is writable by the current user. It directly queries the operating system to test permissions.

```python
import os

def is_writable(path):
    """
    Check if a path (file or directory) is writable by the current user.
    
    Args:
        path: str or Path object representing the file or directory path
        
    Returns:
        bool: True if writable, False otherwise
    """
    return os.access(path, os.W_OK)

# Example usage
path = "/path/to/file_or_directory"
if is_writable(path):
    print(f"{path} is writable")
else:
    print(f"{path} is not writable")
```

**Why it's easy:**
- Single function call
- No need to manually check file stats or permissions
- Works for both files and directories
- Built into the Python standard library

**Caveats:**
- `os.access()` checks permissions based on the real user ID, not the effective user ID, which might not always reflect the actual ability to write (e.g., in cases involving setuid programs or filesystem quirks). However, for most common use cases, it's sufficient.
- It doesn't create the file or directory if it doesn't exist; it only checks existing paths.

### 2. Using `pathlib` with `os.access()` (Modern Approach)
If you're using `pathlib` for path handling (as in your original code), you can combine it with `os.access()` for a modern, object-oriented approach.

```python
from pathlib import Path
import os

def is_writable(path):
    """
    Check if a path (file or directory) is writable by the current user.
    
    Args:
        path: str or Path object representing the file or directory path
        
    Returns:
        bool: True if writable, False otherwise
    """
    path = Path(path)
    return os.access(path, os.W_OK)

# Example usage
path = Path("/path/to/file_or_directory")
if is_writable(path):
    print(f"{path} is writable")
else:
    print(f"{path} is not writable")
```

**Why it's easy:**
- Integrates seamlessly with `pathlib`
- Same simplicity as `os.access()`, but with modern path handling
- Automatically handles path conversions

### 3. Trying to Write (Most Reliable, but Not Simplest)
If you need absolute certainty that a path is writable (e.g., to handle edge cases where `os.access()` might not reflect reality due to filesystem quirks or permissions), you can attempt to write to the path. This is more reliable but less simple, as it involves actual filesystem operations.

```python
from pathlib import Path
import os
import tempfile

def is_writable(path):
    """
    Check if a path (file or directory) is writable by the current user by attempting to write.
    
    Args:
        path: str or Path object representing the file or directory path
        
    Returns:
        bool: True if writable, False otherwise
    """
    path = Path(path)
    try:
        if path.is_dir():
            # For directories, try creating a temporary file
            with tempfile.NamedTemporaryFile(dir=path):
                pass
        elif path.is_file():
            # For files, try opening in append mode
            with open(path, 'a'):
                pass
        else:
            # If path doesn't exist, check if parent directory is writable
            parent = path.parent
            if not parent.exists():
                return False
            with tempfile.NamedTemporaryFile(dir=parent):
                pass
        return True
    except (PermissionError, OSError):
        return False

# Example usage
path = Path("/path/to/file_or_directory")
if is_writable(path):
    print(f"{path} is writable")
else:
    print(f"{path} is not writable")
```

**Why it's reliable but not simplest:**
- Actually tests the ability to write, catching edge cases where `os.access()` might be misleading
- Handles non-existent paths by checking the parent directory
- More complex due to the need for try-except blocks and actual filesystem operations
- May have side effects (e.g., creating temporary files), though these are cleaned up automatically

### Recommendations
For most use cases, **the simplest and best approach is `os.access()`** because:
- It's a single line of code
- It doesn't modify the filesystem
- It's fast and efficient
- It's built into the Python standard library
- It works for both files and directories

Use the "try to write" approach only if you need absolute certainty or are dealing with complex filesystem setups (e.g., NFS, special permissions, or setuid scenarios).

### Example with Error Handling and Logging
Here's a practical example using `os.access()` with error handling and logging, suitable for production use:

```python
from pathlib import Path
import os
import logging

def is_writable(path):
    """
    Check if a path (file or directory) is writable by the current user.
    
    Args:
        path: str or Path object representing the file or directory path
        
    Returns:
        bool: True if writable, False otherwise
        
    Raises:
        ValueError: If path is invalid
    """
    try:
        path = Path(path)
        writable = os.access(path, os.W_OK)
        logging.debug(f"Checked writability of {path}: {'writable' if writable else 'not writable'}")
        return writable
    except ValueError as e:
        logging.error(f"Invalid path provided: {path}. Error: {e}")
        raise

# Example usage
if __name__ == "__main__":
    logging.basicConfig(level=logging.DEBUG)
    
    # Test with existing file
    path1 = Path("/tmp/test.txt")
    path1.touch()  # Create an empty file for testing
    print(f"Is {path1} writable? {is_writable(path1)}")
    
    # Test with existing directory
    path2 = Path("/tmp")
    print(f"Is {path2} writable? {is_writable(path2)}")
    
    # Test with non-existent path
    path3 = Path("/nonexistent/path")
    print(f"Is {path3} writable? {is_writable(path3)}")
```

This example includes error handling, logging, and `pathlib` for robust path management, making it suitable for real-world applications.


## Executable Config
Gem-2.5: Okay, this is a common pattern, and Python offers several ways to achieve it, with varying degrees of safety and complexity. Given your Perl heritage, you're used to a certain level of "trust" in these config files.

The core methods you'll likely consider are:

1.  **`exec()`**: Directly executes a string of Python code.
2.  **`importlib`**: Programmatically imports Python modules.

Let's break them down.

**Core Idea: A Mutable Configuration Dictionary**

The most straightforward way to manage this is to have a central configuration dictionary that gets populated by the base configuration and then modified by the override files.

```python
# config_manager.py

import os
import importlib.util

# --- Configuration Dictionary ---
# This will hold all our configuration values.
# It's populated by base_config.py and then modified by overrides.
config = {}

# --- Environment Tier Logic ---
def get_environment_tier():
    # Example: Determine tier from an environment variable
    # In a real scenario, this could be more complex
    return os.environ.get("APP_TIER", "development").lower()

# --- Base Configuration Loading ---
def load_base_config():
    """
    Loads the base configuration.
    In this example, we assume base_config.py defines variables
    or a function that returns a dictionary.
    For simplicity, let's assume it directly modifies our global `config`
    or provides functions/values we can use.
    """
    global config
    tier = get_environment_tier()
    print(f"Loading base configuration for tier: {tier}")

    # Option A: Base config file directly sets values in a dict it knows about
    # (This requires base_config.py to import `config` from here, or be exec'd)
    # For now, let's do it more explicitly:
    if tier == "production":
        config['DATABASE_URL'] = "prod_db_url"
        config['DEBUG'] = False
        config['API_ENDPOINT'] = "https://api.example.com"
    elif tier == "staging":
        config['DATABASE_URL'] = "staging_db_url"
        config['DEBUG'] = True
        config['API_ENDPOINT'] = "https://staging-api.example.com"
    else: # development or default
        config['DATABASE_URL'] = "dev_db_url"
        config['DEBUG'] = True
        config['API_ENDPOINT'] = "http://localhost:8000/api"
    
    config['TIER'] = tier
    print(f"Base config loaded: {config}")


# --- Method 1: Using exec() ---
def apply_override_exec(filepath):
    """
    Loads and executes a Python file, allowing it to modify the global `config` dict.
    """
    global config
    if not os.path.exists(filepath):
        print(f"Warning: Override file not found: {filepath}")
        return

    print(f"Applying override using exec(): {filepath}")
    try:
        with open(filepath, 'r') as f:
            code = f.read()
        
        # Prepare a limited global scope for the exec'd code
        # It will have access to the 'config' dictionary and 'os' module
        # You can add other safe, necessary modules/functions here.
        exec_globals = {
            'config': config, # The mutable config dictionary
            'os': os,         # For environment variable checks, etc.
            '__builtins__': { # Limit builtins for a bit more safety
                'print': print,
                'True': True, 'False': False, 'None': None,
                'int': int, 'str': str, 'list': list, 'dict': dict, 'set': set,
                'len': len, 'range': range,
                # Add other safe builtins as needed
            }
        }
        # By passing exec_globals as both globals and locals,
        # assignments in the override file will modify exec_globals['config']
        exec(code, exec_globals, exec_globals) 
        print(f"Config after {os.path.basename(filepath)} (exec): {config}")
    except Exception as e:
        print(f"Error executing override file {filepath}: {e}")
        # Decide if you want to halt or continue if an override fails
        # raise # or pass

# --- Method 2: Using importlib ---
def apply_override_importlib(filepath):
    """
    Loads a Python file as a module and calls a predefined function within it.
    The override file must define a function, e.g., `apply_config(current_config)`.
    """
    global config
    if not os.path.exists(filepath):
        print(f"Warning: Override file not found: {filepath}")
        return

    print(f"Applying override using importlib: {filepath}")
    try:
        module_name = os.path.splitext(os.path.basename(filepath))[0]
        
        # Create a spec for the module
        spec = importlib.util.spec_from_file_location(module_name, filepath)
        if spec is None:
            print(f"Could not create module spec for {filepath}")
            return
            
        # Create a new module based on the spec
        module = importlib.util.module_from_spec(spec)
        
        # Execute the module in its own namespace
        # The module can import 'os' or other things itself.
        # To modify the main config, it needs a way to access it.
        # We'll pass it to a well-known function.
        spec.loader.exec_module(module)
        
        # Call a predefined function in the loaded module
        if hasattr(module, 'apply_config'):
            module.apply_config(config) # Pass the mutable config dict
            print(f"Config after {os.path.basename(filepath)} (importlib): {config}")
        else:
            print(f"Warning: Override file {filepath} does not have an 'apply_config' function.")
            
    except Exception as e:
        print(f"Error importing or executing override file {filepath}: {e}")
        # raise # or pass

# --- Main Configuration Loading Function ---
def load_configuration(override_files=None):
    """
    Loads base configuration and then applies any specified override files.
    override_files: A list of file paths to override files.
    """
    global config
    config = {} # Reset config if called multiple times (or manage differently)
    
    load_base_config()

    if override_files is None:
        override_files = []

    # Example: Look for a standard developer override file
    developer_override = "developer_local_config.py"
    if os.path.exists(developer_override):
        if developer_override not in override_files: # Avoid double-loading if specified
            override_files.append(developer_override)
            
    # Choose your preferred method or allow mixing
    # For this example, let's use exec() for files ending with _exec.py
    # and importlib for others, or just pick one.
    # Let's default to exec() as it's closer to the Perl "eval" style.
    
    for override_file in override_files:
        # You could choose based on file name or a parameter
        # if override_file.endswith("_import.py"):
        #    apply_override_importlib(override_file)
        # else:
        apply_override_exec(override_file) # Using exec by default

    return config

# --- Example Usage (typically in your app's entry point) ---
if __name__ == "__main__":
    print("--- Scenario 1: No overrides ---")
    cfg = load_configuration()
    print(f"Final Config (Scenario 1): {cfg}\n")

    # Create dummy override files for testing
    with open("my_override_exec.py", "w") as f:
        f.write("print('Executing my_override_exec.py')\n")
        f.write("config['DATABASE_URL'] = 'override_db_url_exec_method'\n")
        f.write("config['NEW_SETTING_EXEC'] = True\n")
        f.write("if config.get('TIER') == 'development':\n")
        f.write("    config['API_ENDPOINT'] = 'http://localhost:9999/dev-api-exec'\n")

    with open("my_override_import.py", "w") as f:
        f.write("import os\n") # Modules can import their own things
        f.write("print('Executing my_override_import.py via apply_config')\n")
        f.write("def apply_config(current_config):\n")
        f.write("    current_config['DATABASE_URL'] = 'override_db_url_import_method'\n")
        f.write("    current_config['NEW_SETTING_IMPORT'] = True\n")
        f.write("    if current_config.get('TIER') == 'development':\n")
        f.write("        current_config['API_ENDPOINT'] = 'http://localhost:7777/dev-api-import'\n")

    print("--- Scenario 2: With exec override ---")
    cfg_exec = load_configuration(override_files=["my_override_exec.py"])
    print(f"Final Config (Scenario 2 - exec): {cfg_exec}\n")

    # To demonstrate importlib method, we'd need to modify load_configuration
    # or call apply_override_importlib directly. For simplicity, let's adapt:
    
    print("--- Scenario 3: Forcing importlib for an override ---")
    # Reset base config first
    load_base_config() # This re-initializes the global `config`
    apply_override_importlib("my_override_import.py")
    current_cfg_import = config.copy() # Get the current state
    print(f"Final Config (Scenario 3 - import): {current_cfg_import}\n")

    # Cleanup dummy files
    os.remove("my_override_exec.py")
    os.remove("my_override_import.py")

```

**Explanation and Comparison:**

**1. `exec()` Method**
   *   **How it works:** Reads the file content into a string and executes it using `exec(code, globals, locals)`.
   *   **Override File Content (e.g., `my_override_exec.py`):**
     ```python
     # This code will be exec'd. It has access to 'config' and 'os'
     # (and limited __builtins__) as defined in exec_globals.
     print(f"Applying my_override_exec.py. Current API: {config.get('API_ENDPOINT')}")
     config['DATABASE_URL'] = 'dev_specific_db'
     config['DEBUG'] = True # Override debug flag
     config['CUSTOM_DEV_FEATURE'] = "enabled"
     if os.environ.get('USER') == 'some_developer':
         config['API_ENDPOINT'] = 'http://localhost:1234/my-service'
     ```
   *   **Pros:**
      *   Very flexible, directly mirrors the Perl "execute arbitrary code" approach.
      *   Override files can be very simple, just assignments.
      *   Easy to pass a mutable `config` dictionary that the override code can directly modify.
   *   **Cons:**
      *   **Security Risk:** `exec()` is powerful. Even with a controlled filesystem, a developer could accidentally (or intentionally, in a dev environment) write code with unintended side effects if they manage to bypass the limited `globals`.
      *   Harder to debug issues within the `exec`'d code (stack traces can be less clear).
      *   Linting and static analysis tools might struggle with `exec`'d code.

**2. `importlib` Method**
   *   **How it works:** Uses `importlib.util.spec_from_file_location` and `importlib.util.module_from_spec` to load the override file as a Python module. Then `spec.loader.exec_module(module)` executes it.
   *   **Override File Content (e.g., `my_override_import.py`):**
     ```python
     # This file will be imported as a module.
     # It needs a defined way to interact with the main config.
     import os # Can have its own imports

     def apply_config(current_config):
         # Modify the passed-in config dictionary
         print(f"Applying my_override_import.py. Current API: {current_config.get('API_ENDPOINT')}")
         current_config['DATABASE_URL'] = 'dev_specific_db_imported'
         current_config['DEBUG'] = True
         current_config['CUSTOM_DEV_FEATURE_IMPORTED'] = "enabled_via_import"
         if os.environ.get('USER') == 'some_developer':
             current_config['API_ENDPOINT'] = 'http://localhost:5678/my-service-imported'
     
     # Other functions or classes can exist here too, but apply_config is the entry point.
     ```
   *   **Pros:**
      *   More "Pythonic" and generally considered safer than `exec()` because the code runs within a standard module namespace.
      *   Better for static analysis and IDEs.
      *   Clearer contract if you enforce a specific function (e.g., `apply_config(config)`) to be called.
   *   **Cons:**
      *   Slightly more boilerplate for the override file (needs to define the function).
      *   Import caching: If an override file changes and you try to re-import it *in the same Python process run* without specific cache-busting or `importlib.reload()`, you'll get the cached version. For config files loaded once at startup, this is usually not an issue. If you need to reload them dynamically *during* runtime, `exec()` or `importlib.reload()` would be necessary.

**Safety Precautions:**

1.  **Controlled Filesystem (You have this):** This is the biggest one. If only authorized personnel can place/modify these files, the risk of malicious code is significantly reduced.
2.  **Principle of Least Privilege (for `exec()`):**
    *   When using `exec()`, provide a very restricted `globals` dictionary. Don't just pass `globals()`.
    *   Include only the `config` dictionary itself and any absolutely necessary, safe modules (like `os` for environment checks, `datetime`, etc.).
    *   You can even restrict `__builtins__` to a known-safe subset, as shown in the `apply_override_exec` example. This prevents the executed code from easily accessing dangerous built-ins like `open`, `eval`, `exec`, `import`, etc., unless you explicitly provide them.
3.  **Clear Contract (for `importlib`):** Define a specific function signature (e.g., `apply_config(current_config_dict)`) that override modules must implement. This makes intent clear.
4.  **Error Handling:** Wrap the execution/import in `try...except` blocks to catch errors in the override files. Log these errors clearly. Decide if a faulty override should halt the application or just be skipped with a warning.
5.  **Logging:** Log which override files are being loaded and whether they succeed. This is crucial for debugging.
6.  **Code Review (if applicable):** If these override files are ever part of a shared repository (even for dev configurations), they should be subject to code review like any other code. For purely local, untracked developer overrides, this is less feasible, relying more on developer discipline.
7.  **Simplicity in Overrides:** Encourage developers to keep override files simple. They are for configuration, not for complex application logic. The more complex they are, the higher the risk of bugs or unintended side effects.
8.  **Documentation:** Clearly document how overrides work, what they can access, and best practices for creating them.

**Recommendation:**

*   If your override files are expected to be very simple (mostly variable assignments with some light conditional logic) and you want the closest feel to the Perl approach, **`exec()` with a carefully restricted global scope** is viable, especially given your controlled filesystem.
*   If you prefer a more structured and "Pythonic" approach, or if overrides might become slightly more complex (e.g., defining helper functions within the override file), the **`importlib` method with a defined entry point function (`apply_config`)** is generally safer and cleaner.

The example `config_manager.py` shows how to implement both. You can choose one or even mix them. For your use case, `exec()` with the restricted globals is probably the most direct translation of the Perl behavior. The key is to be mindful of what you expose to the `exec`'d code.


## PW Complexity

```python
#!/usr/bin/env python3

import argparse
import random
import string
import sys

# --- Configuration ---
MIN_LENGTH = 25
REQUIRED_CHARACTER_SETS = 3

CHAR_SETS = {
    "uppercase": string.ascii_uppercase,
    "lowercase": string.ascii_lowercase,
    "numeric": string.digits,
    "special": "!@#$%^&*()_+-=[]{}|;:'\",.<>/?~"
}


# --- Color definitions (for Linux terminals) ---
class Colors:
    GREEN = '\033[92m'
    RED = '\033[91m'
    YELLOW = '\033[93m'
    BLUE = '\033[94m'
    MAGENTA = '\033[95m'
    CYAN = '\033[96m'
    WHITE = '\033[97m'
    BOLD = '\033[1m'
    UNDERLINE = '\033[4m'
    ENDC = '\033[0m'  # Resets all attributes

    @staticmethod
    def supports_color():
        """Check if the terminal supports colors."""
        return sys.stdout.isatty() and sys.platform.startswith("linux")

    @staticmethod
    def colorize(text, color_code):
        if Colors.supports_color():
            return f"{color_code}{text}{Colors.ENDC}"
        return text


# --- Password Verification Logic ---
def verify_password(password):
    """
    Verifies a password against the defined criteria.

    Args:
        password (str): The password to verify.

    Returns:
        tuple: (bool, list) where bool is True if all criteria are met,
               and list contains messages about unmet criteria.
    """
    criteria_met = True
    unmet_criteria = []

    # 1. Check length
    if len(password) < MIN_LENGTH:
        criteria_met = False
        unmet_criteria.append(
            f"{Colors.colorize('Length:', Colors.RED)} Must be at least {MIN_LENGTH} characters. (Found: {len(password)})"
        )
    else:
        unmet_criteria.append(
            f"{Colors.colorize('Length:', Colors.GREEN)} Meets minimum length of {MIN_LENGTH} characters. (Found: {len(password)})"
        )

    # 2. Check character sets
    present_sets_count = 0
    sets_status = []

    if any(c in CHAR_SETS["uppercase"] for c in password):
        present_sets_count += 1
        sets_status.append(f"{Colors.colorize('✓ Uppercase characters', Colors.GREEN)} present.")
    else:
        sets_status.append(f"{Colors.colorize('✗ Uppercase characters', Colors.RED)} missing.")

    if any(c in CHAR_SETS["lowercase"] for c in password):
        present_sets_count += 1
        sets_status.append(f"{Colors.colorize('✓ Lowercase characters', Colors.GREEN)} present.")
    else:
        sets_status.append(f"{Colors.colorize('✗ Lowercase characters', Colors.RED)} missing.")

    if any(c in CHAR_SETS["numeric"] for c in password):
        present_sets_count += 1
        sets_status.append(f"{Colors.colorize('✓ Numeric characters', Colors.GREEN)} present.")
    else:
        sets_status.append(f"{Colors.colorize('✗ Numeric characters', Colors.RED)} missing.")

    if any(c in CHAR_SETS["special"] for c in password):
        present_sets_count += 1
        sets_status.append(f"{Colors.colorize('✓ Special characters', Colors.GREEN)} present.")
    else:
        sets_status.append(f"{Colors.colorize('✗ Special characters', Colors.RED)} missing.")

    unmet_criteria.extend(sets_status)

    if present_sets_count < REQUIRED_CHARACTER_SETS:
        criteria_met = False
        unmet_criteria.append(
            f"{Colors.colorize(f'Character Sets:', Colors.RED)} Requires at least {REQUIRED_CHARACTER_SETS} of 4 character sets. (Found: {present_sets_count})"
        )
    else:
        unmet_criteria.append(
            f"{Colors.colorize(f'Character Sets:', Colors.GREEN)} Meets requirement of at least {REQUIRED_CHARACTER_SETS} of 4 character sets. (Found: {present_sets_count})"
        )

    return criteria_met, unmet_criteria


# --- Password Generation Logic ---
def generate_password(length=MIN_LENGTH):
    """
    Generates a password that meets the defined criteria.

    Args:
        length (int): The desired length of the password. Must be >= MIN_LENGTH.

    Returns:
        str: A generated password, or None if generation fails unexpectedly.
    """
    if length < MIN_LENGTH:
        raise ValueError(f"Desired length {length} is less than minimum required {MIN_LENGTH}")

    for _ in range(100):  # Attempt a few times to ensure criteria are met, just in case of edge random cases
        password_chars = []
        all_available_chars = "".join(CHAR_SETS.values())

        # Ensure at least REQUIRED_CHARACTER_SETS are included
        chosen_set_keys = random.sample(list(CHAR_SETS.keys()), k=REQUIRED_CHARACTER_SETS)

        # Add one character from each of the chosen required sets
        for key in chosen_set_keys:
            password_chars.append(random.choice(CHAR_SETS[key]))

        # Fill the rest of the password length
        remaining_length = length - len(password_chars)
        for _ in range(remaining_length):
            password_chars.append(random.choice(all_available_chars))

        # Shuffle thoroughly to mix the characters
        random.shuffle(password_chars)
        generated_pass = "".join(password_chars)

        # Verify the generated password (should usually pass)
        is_valid, _ = verify_password(generated_pass)
        if is_valid and len(generated_pass) == length:  # Double check length due to shuffle/sampling
            return generated_pass

    # Fallback if generation fails after attempts (highly unlikely with this logic)
    # This part ensures we always return a compliant password if possible
    # A more robust way to ensure 3/4 sets:
    password_chars = []
    # 1. Select 3 (or 4, let's make it exactly REQUIRED_CHARACTER_SETS for simplicity here)
    #    character sets to guarantee inclusion from.
    sets_to_include = random.sample(list(CHAR_SETS.keys()), REQUIRED_CHARACTER_SETS)

    # 2. Add one character from each of these sets.
    for set_key in sets_to_include:
        password_chars.append(random.choice(CHAR_SETS[set_key]))

    # 3. For the remaining characters, pick from the union of ALL character sets.
    #    This gives more variety and helps satisfy the 3/4 rule implicitly
    #    if we hadn't explicitly added them.
    combined_chars = "".join(CHAR_SETS.values())
    for _ in range(length - len(password_chars)):
        password_chars.append(random.choice(combined_chars))

    # 4. Shuffle the list of characters to make the password random.
    random.shuffle(password_chars)
    final_password = "".join(password_chars)

    # Final check
    is_valid, _ = verify_password(final_password)
    if is_valid and len(final_password) == length:
        return final_password
    else:
        # This should ideally not be reached if logic is sound and length is sufficient
        print(Colors.colorize("Error: Could not generate a compliant password. Please try again.", Colors.RED),
              file=sys.stderr)
        return None


# --- Main Application ---
def main():
    parser = argparse.ArgumentParser(
        description=f"{Colors.colorize('Password Genie', Colors.MAGENTA + Colors.BOLD)} - Generate and Verify Secure Passwords.",
        formatter_class=argparse.RawTextHelpFormatter  # Allows for newlines in help text
    )
    subparsers = parser.add_subparsers(dest="command", required=True, help="Available commands")

    # --- Generate command ---
    generate_parser = subparsers.add_parser(
        "generate",
        help="Generate a new password.",
        description=f"""
{Colors.colorize('Generate a new password meeting the following criteria:', Colors.CYAN)}
  - At least {MIN_LENGTH} characters long.
  - Contains characters from at least {REQUIRED_CHARACTER_SETS} of these 4 sets:
    * Uppercase letters (A-Z)
    * Lowercase letters (a-z)
    * Numeric digits (0-9)
    * Special characters (e.g., !@#$%^&*)
        """
    )
    generate_parser.add_argument(
        "-l", "--length",
        type=int,
        default=MIN_LENGTH,
        help=f"Specify the length of the password (default: {MIN_LENGTH}, min: {MIN_LENGTH})."
    )
    generate_parser.add_argument(
        "--no-color", action="store_true", help="Disable colored output."
    )

    # --- Verify command ---
    verify_parser = subparsers.add_parser(
        "verify",
        help="Verify an existing password against the criteria.",
        description=f"""
{Colors.colorize('Verify an existing password against the following criteria:', Colors.CYAN)}
  - At least {MIN_LENGTH} characters long.
  - Contains characters from at least {REQUIRED_CHARACTER_SETS} of these 4 sets:
    * Uppercase letters (A-Z)
    * Lowercase letters (a-z)
    * Numeric digits (0-9)
    * Special characters (e.g., !@#$%^&*)
        """
    )
    verify_parser.add_argument(
        "password",
        type=str,
        help="The password to verify."
    )
    verify_parser.add_argument(
        "--no-color", action="store_true", help="Disable colored output."
    )

    args = parser.parse_args()

    if args.no_color:
        # Monkey patch Colors.supports_color if --no-color is used
        Colors.supports_color = lambda: False

    if args.command == "generate":
        if args.length < MIN_LENGTH:
            print(Colors.colorize(
                f"Error: Specified length {args.length} is less than the minimum required length of {MIN_LENGTH}.",
                Colors.RED), file=sys.stderr)
            sys.exit(1)

        print(Colors.colorize("Generating password...", Colors.YELLOW))
        password = generate_password(args.length)
        if password:
            print(f"\n{Colors.colorize('Generated Password:', Colors.GREEN + Colors.BOLD)}")
            print(Colors.colorize(password, Colors.WHITE + Colors.BOLD))

            # Optionally, verify the generated password and show details (should always pass)
            # print("\n--- Verification of Generated Password ---")
            # is_valid, details = verify_password(password)
            # for detail in details:
            #     print(f"  {detail}")
            # if is_valid:
            #     print(Colors.colorize("\nThis generated password meets all criteria!", Colors.GREEN))
            print(
                f"\n{Colors.colorize('Password strength:', Colors.CYAN)} {Colors.colorize('Strong (meets all defined criteria)', Colors.GREEN)}")
            print(Colors.colorize(f"Length: {len(password)}", Colors.CYAN))
        else:
            print(Colors.colorize("Failed to generate a password meeting all criteria.", Colors.RED))
            sys.exit(1)

    elif args.command == "verify":
        print(f"\n{Colors.colorize('Verifying password:', Colors.YELLOW)} '{args.password}'")
        print(f"{Colors.colorize('--- Password Criteria Status ---', Colors.BLUE + Colors.BOLD)}")
        is_valid, unmet_criteria_messages = verify_password(args.password)

        for message in unmet_criteria_messages:
            print(f"  {message}")

        if is_valid:
            print(
                f"\n{Colors.colorize('Overall Status:', Colors.GREEN + Colors.BOLD)} {Colors.colorize('Password MEETS all security criteria.', Colors.GREEN)}")
        else:
            print(
                f"\n{Colors.colorize('Overall Status:', Colors.RED + Colors.BOLD)} {Colors.colorize('Password DOES NOT MEET all security criteria.', Colors.RED)}")
            print(Colors.colorize("Please address the items marked with '✗' or 'Length/Character Sets' issues above.",
                                  Colors.YELLOW))


if __name__ == "__main__":
    main()

```

<!-- Content from Specials02.md -->

## Write Read CL37
The simplest way to verify that a file or directory is writable by the current user in Python is to use the `os.access()` function:

```python
import os
from pathlib import Path

# Check if file is writable (using string path)
if os.access('/path/to/file.txt', os.W_OK):
    print("File is writable")
else:
    print("File is not writable")

# Check if directory is writable
if os.access('/path/to/directory', os.W_OK):
    print("Directory is writable")
else:
    print("Directory is not writable")

# Using Path objects (modern Python)
path = Path('/path/to/file.txt')
if os.access(path, os.W_OK):
    print("File is writable")
else:
    print("File is not writable")
```

This is the most direct and reliable method because it uses the operating system's permission checking mechanism rather than trying to interpret permissions yourself.

Would you like me to explain or break down the code?


## Executable Config
O3: Below is a “play-book” that most teams follow when they have to keep the “executable-config” idea but switch from Perl to Python.

------------------------------------------------
1. Mechanics – ways to execute a user file
------------------------------------------------
Method                           | 1-liner                                    | What you get back
--------------------------------|--------------------------------------------|---------------------------------
`runpy.run_path()`              | `cfg = runpy.run_path(path_to_py)`         | A plain dict; no module created.
`exec()`                        | `exec(open(f).read(), g, l)`               | Whatever names you leave in `l`.
`importlib` (+ temp module)     | `mod = load_module_from_path(f)` (see below) | A real module object.
`subprocess + python -c/-m`     | Run file in another interpreter            | Full isolation; slower.

A helper for the importlib way:

```python
import importlib.util, pathlib, types

def load_module_from_path(path: str, name: str | None = None) -> types.ModuleType:
    path = pathlib.Path(path)
    spec = importlib.util.spec_from_file_location(name or path.stem, path)
    mod  = importlib.util.module_from_spec(spec)
    spec.loader.exec_module(mod)          # runs file
    return mod
```

------------------------------------------------
2. Typical pattern for “tier + overrides”
------------------------------------------------
```python
# config_loader.py
from pathlib import Path
import runpy, os

BASE_DIR = Path(__file__).parent
TIER     = os.getenv("APP_TIER", "dev")      # prod / qa / dev / …

def _load(path):
    return runpy.run_path(path, init_globals=dict(TIER=TIER))

def load_config():
    cfg = _load(BASE_DIR / f"{TIER}_defaults.py")   # ➊ always present

    # ➋ apply zero or more overrides in lexical order
    for override in sorted((BASE_DIR / "overrides").glob("*.py")):
        cfg.update(_load(override))

    return cfg
```

• A developer drops `overrides/janes_test.py` with arbitrary Python – it is picked up automatically.  
• Users instantiate config once at start-up:

```python
CONF = load_config()
DB_DSN = CONF["DB_DSN"]
```

------------------------------------------------
3. How dangerous is `exec` really?
------------------------------------------------
Python was never meant to be “restricted-exec safe”.  If an attacker can write Python they can usually break out of anything you do in-process (monkey–patch built-ins, import `os`, fork shells, …).  
So protection is layered:

Layer                         | Practical action
----------------------------- | -------------------------------------------------------
File-system trust             | You already have this (“only ops/devs can write”).
Process privilege             | Run the service as a non-root user, no sudo, limited filesystem ACLs.
OS sandbox (optional)         | Docker / chroot / seccomp / gVisor / Firejail, etc.
Time/CPU restraint            | Run code in a separate process and give it cgroup / ulimit.
Language sandbox *(weak)*     | Provide a trimmed `__builtins__`, but do **not** treat this as a hard guarantee.

Example of the weak “namespace sandbox”:

```python
SAFE_BUILTINS = {
    "str": str, "int": int, "float": float,
    "dict": dict, "list": list, "set": set,
    "len": len, "sum": sum, "min": min, "max": max,
}
ns = {}
exec(code, {"__builtins__": SAFE_BUILTINS, "TIER": TIER}, ns)
```

This stops accidental `import os; os.remove("/")`, but a determined attacker can still smash it with e.g. `().__class__.__bases__[0].__subclasses__()` tricks. Use only when you already trust writers.

------------------------------------------------
4. Hardening checklist
------------------------------------------------
☑ Separate Unix user/UID that owns the running process.  
☑ Read-only root FS mount if possible.  
☑ Optional: launch config evaluation in a subprocess, pass the resulting dict over a pipe (prevents infinite loops crashing your main service).  
☑ Validate the keys/values you actually care about (e.g. make sure `DB_PORT` is an int, `MODE` in { "ro", "rw" }, etc.).  
☑ Keep the “dynamic” surface area small – anything constant per tier goes in a static data file (YAML, TOML), only the weird edge cases live in the executable override.

------------------------------------------------
5. If you can get rid of arbitrary code – even better!
------------------------------------------------
Perl historically used `.pl` configs because Perl didn’t have good data-only formats.  
In 2024 you have:

• TOML (`tomli`, `tomllib`) – feels like `ini` but typed.  
• YAML – flexible, but please pin loader (`yaml.safe_load`).  
• JSON + Jinja2 – for “templated” configs.  
• Pydantic v2 / `dataclasses` – Python file but only declarative assignments.

If 95 % of your overrides are “just assign a different constant”, switching to data-only wins you auditability and safety; leave a single back-door like `PYTHON_CONFIG_HOOK=/path/hook.py` for the 5 % heavy cases.

------------------------------------------------
Bottom line
------------------------------------------------
• `runpy.run_path()` or an `importlib` helper gives you “import a file on the fly” in one line.  
• Chain default-per-tier file(s) first, then zero or more override files, last-writer-wins.  
• Execute the code in a controlled namespace or (better) in a throw-away subprocess under a low-privilege user.  
• True security comes from OS isolation and access control, not from trying to cripple Python’s `exec`.





<!-- Content from ExampleArgs.md -->

## Example1 arg usage
```python
import argparse
import sys
from lib.encryption_utils import DefaultEncryptionUtil

# Get the singleton instance of DefaultEncryptionUtil
encryption_util = DefaultEncryptionUtil()

def encrypt_string(algorithm, key, string):
    """
    Encrypts a string using the specified algorithm.

    :param algorithm: The encryption algorithm (aes, rsa, tea).
    :param key: The key for the encryption (if required by the algorithm).
    :param string: The string to encrypt.
    :return: The encrypted string.
    """
    if algorithm == "aes":
        return encryption_util.encrypt_aes(string)
    elif algorithm == "rsa":
        return encryption_util.encrypt_rsa(string, key) if key else encryption_util.encrypt_rsa(string)
    elif algorithm == "tea":
        return encryption_util.encrypt_tea(string, key) if key else encryption_util.encrypt_tea(string)
    else:
        raise ValueError(f"Unsupported algorithm: {algorithm}")

def decrypt_string(algorithm, key, string):
    """
    Decrypts a string using the specified algorithm.

    :param algorithm: The decryption algorithm (aes, rsa, tea).
    :param key: The key for the decryption (if required by the algorithm).
    :param string: The string to decrypt.
    :return: The decrypted string.
    """
    if algorithm == "aes":
        return encryption_util.decrypt_aes(string)
    elif algorithm == "rsa":
        return encryption_util.decrypt_rsa(string, key) if key else encryption_util.decrypt_rsa(string)
    elif algorithm == "tea":
        return encryption_util.decrypt_tea(string, key) if key else encryption_util.decrypt_tea(string)
    else:
        raise ValueError(f"Unsupported algorithm: {algorithm}")

def main():
    parser = argparse.ArgumentParser(
        description="A command-line tool for encrypting and decrypting strings."
    )

    # Add subcommands
    subparsers = parser.add_subparsers(dest="command", required=True)

    # Encrypt subcommand
    encrypt_parser = subparsers.add_parser("enc", help="Encrypt a string.")
    encrypt_parser.add_argument("--aes", action="store_true", help="Use AES encryption.")
    encrypt_parser.add_argument("--rsa", action="store_true", help="Use RSA encryption.")
    encrypt_parser.add_argument("--tea", action="store_true", help="Use TEA encryption (default if no algorithm is specified).")
    encrypt_parser.add_argument("--key", type=str, help="The key for RSA or TEA encryption (optional).")
    encrypt_parser.add_argument("string", nargs="?", help="The string to encrypt. If omitted, reads from stdin.")

    # Decrypt subcommand
    decrypt_parser = subparsers.add_parser("dec", help="Decrypt a string.")
    decrypt_parser.add_argument("--aes", action="store_true", help="Use AES decryption.")
    decrypt_parser.add_argument("--rsa", action="store_true", help="Use RSA decryption.")
    decrypt_parser.add_argument("--tea", action="store_true", help="Use TEA decryption (default if no algorithm is specified).")
    decrypt_parser.add_argument("--key", type=str, help="The key for RSA or TEA decryption (optional).")
    decrypt_parser.add_argument("string", nargs="?", help="The string to decrypt. If omitted, reads from stdin.")

    args = parser.parse_args()

    # Determine the algorithm
    algorithm = "tea"  # Default to TEA
    if args.aes:
        algorithm = "aes"
    elif args.rsa:
        algorithm = "rsa"
    elif args.tea:
        algorithm = "tea"

    # Read the string
    input_string = args.string or sys.stdin.read().strip()
    if not input_string:
        parser.error("No input string provided.")

    try:
        if args.command == "enc":
            result = encrypt_string(algorithm, args.key, input_string)
        elif args.command == "dec":
            result = decrypt_string(algorithm, args.key, input_string)
        print(result)
    except Exception as e:
        print(f"Error: {e}", file=sys.stderr)
        sys.exit(1)

if __name__ == "__main__":
    main()

```


## Hooks Example
```python
# Method 1: Using monkey patching
import json

# Store the original function
original_dumps = json.dumps

# Define our hook function
def dumps_hook(*args, **kwargs):
    print(f"Args received: {args}")
    print("JSON dumps was called!")
    return original_dumps(*args, **kwargs)

# Replace the original function with our hook
json.dumps = dumps_hook

# Now any call to json.dumps will go through our hook
result = json.dumps({"test": 123})


# Method 2: Using a decorator/wrapper
from functools import wraps
import requests

# Store original function
original_get = requests.get

# Create wrapper
def get_hook(func):
    @wraps(func)
    def wrapper(*args, **kwargs):
        print(f"HTTP GET request to: {args[0]}")
        return func(*args, **kwargs)
    return wrapper

# Apply hook
requests.get = get_hook(requests.get)

# Now any requests.get will go through our hook
# response = requests.get('https://api.example.com')


# Method 3: Using class inheritance
class MyList(list):
    def append(self, item):
        print(f"Appending item: {item}")
        super().append(item)

# Using the hooked list
my_list = MyList()
my_list.append(42)
```





<!-- Content from ExampleFlow.md -->

## Relflow
Below is a complete markdown document that covers the design, operations, diff capture, error handling, and flow diagram for your release system. You can use this directly in a GitHub wiki page.

---

```markdown
# Release System Design Document

This document outlines the design for a release system that manages deployments across multiple environment tiers (dev, qa, uat, prod) on Linux hosts. The system leverages a dedicated staging environment, Git operations, and detailed logging and diff capture to ensure robust and auditable releases.

---

## 1. Overview

- **Purpose:**  
  To safely deploy updates from a Bitbucket repository with multiple branches (one per environment tier) into a live file system, while providing backup, rollback, and detailed reporting.

- **Staging Environment:**  
  Each host includes a dedicated staging file system that mirrors the live file system structure. This staging area contains extra directories for release scripts, backups, logs, and execution files.

- **Repository Structure:**  
  The Bitbucket repository contains:
  - **Deployable Files:** Files that are copied to the live file system.
  - **Execution Files:** Files executed directly from the staging area (located in a dedicated sub-directory).

- **Key Features:**
  - Use of the `ENVIROMENT` environment variable to determine the correct branch (e.g., `prod` → `prod-release`).
  - Single entry-point shell script with locking to prevent concurrent releases.
  - Detailed diff capture for modified files; simple logs for added and deleted files.
  - Post-deployment scanning to set executable permissions on files containing a shebang (`#!`).
  - Comprehensive logging and report generation.
  - Rollback capability using backups if a release error occurs.

---

## 2. Environment & Branch Determination

- The target environment is specified via the `ENVIROMENT` variable (values can be `dev`, `qa`, `uat`, or `prod`).
- The corresponding release branch is constructed using this environment value:
  
  **Pseudo Code:**
  ```pseudo
  env_tier = getenv("ENVIROMENT")      // e.g., "prod"
  release_branch = env_tier + "-release" // results in "prod-release"
  ```

---

## 3. Single Entry-Point & Concurrency Check

- A single shell script triggers the release process.
- A lock file (or PID file) ensures that multiple instances of the script are not executed concurrently.

  **Pseudo Code:**
  ```pseudo
  lock_file = "/staging/releases/lockfile.pid"
  if exists(lock_file):
      exit("Release script already running.")
  write_pid(lock_file, current_process_id())
  ```

- **Cleanup:**  
  The lock file is removed at the end of the process (or after a rollback).

---

## 4. Staging Directories & Repository Setup

### Directory Structure
- **Base Staging Path:** `/staging/releases`
- **Repository Clone Directory:** `/staging/releases/repo`
- **Backups Directory:** `/staging/releases/backups/YYYYMMDD_HHMMSS`
- **Logs Directory:** `/staging/releases/logs/YYYYMMDD_HHMMSS`

  **Pseudo Code:**
  ```pseudo
  base_staging_path = "/staging/releases"
  repo_path = base_staging_path + "/repo"
  backups_path = base_staging_path + "/backups/" + current_timestamp()
  logs_path = base_staging_path + "/logs/" + current_timestamp()

  create_directory(repo_path)
  create_directory(backups_path)
  create_directory(logs_path)
  ```

### Repository Management
- **Cloning/Updating:**
  - If the repository does not exist in the staging area, clone it from Bitbucket.
  - Otherwise, update (fetch and reset) the repository on the target branch.
  
  **Pseudo Code:**
  ```pseudo
  if not exists(repo_path):
      clone_repository(bitbucket_repo_url, repo_path)
  else:
      cd repo_path
      git_fetch_remote()
      checkout_branch(release_branch)
      git_reset_to_remote(release_branch)
  ```

- **Commit Comparison & Diff Calculation:**  
  Compare the previously deployed commit with the current commit to generate a diff of changed files.
  
  **Pseudo Code:**
  ```pseudo
  previous_commit = read_previous_commit(repo_path)
  current_commit = get_current_commit_id(repo_path)

  if current_commit == previous_commit:
      log("No changes found. Release complete.", logs_path)
      exit()
  
  diff_files = get_git_diff(previous_commit, current_commit)
  ```

---

## 5. File Operations & Diff Capture

For every file in the diff list, the release process handles operations as follows:

### Modified Files
- **Operations:**
  - Backup the live file.
  - Copy the new file from the staging repository to the live system.
  - Capture the diff between the backed-up (old) file and the new file.
- **Reporting:**  
  The diff output is recorded and included in the report for modified files.

### Added & Deleted Files
- **Added Files:**  
  - If the file already exists in the live system, back it up.
  - Copy the new file and log the addition.
  - *Diff capture is not required.*
- **Deleted Files:**  
  - Backup the file from the live system.
  - Delete the file and log the deletion.
  - *Diff capture is not required.*

### Renamed Files
- Treat renames as a combination of deletion (old name) and addition (new name).
- Optionally, capture the diff between the backup (of the old file) and the new version.

  **Pseudo Code:**
  ```pseudo
  for each file in diff_files:
      source_path = repo_path + "/" + file.relative_path
      live_path   = live_base_path + "/" + file.relative_path

      if file.status == "M":  // Modified
          backup(live_path, backups_path)
          copy_file(source_path, live_path)
          diff_output = run_diff(backup_file, source_path)
          log_diff(file.relative_path, diff_output, logs_path)
          log("Modified: " + file.relative_path, logs_path)

      else if file.status == "A":  // Added
          if exists(live_path):
              backup(live_path, backups_path)
          copy_file(source_path, live_path)
          log("Added: " + file.relative_path, logs_path)

      else if file.status == "D":  // Deleted
          if exists(live_path):
              backup(live_path, backups_path)
              delete_file(live_path)
              log("Deleted: " + file.relative_path, logs_path)

      else if file.status == "R":  // Renamed
          old_live_path = live_base_path + "/" + file.old_path
          new_live_path = live_base_path + "/" + file.new_path
          if exists(old_live_path):
              backup(old_live_path, backups_path)
              delete_file(old_live_path)
              log("Renamed (old deleted): " + file.old_path, logs_path)
          copy_file(repo_path + "/" + file.new_path, new_live_path)
          diff_output = run_diff(backup_of_old_file, repo_path + "/" + file.new_path)
          log_diff(file.new_path, diff_output, logs_path)
          log("Renamed (new added): " + file.new_path, logs_path)
  ```

---

## 6. Execution-Only Files

- **Purpose:**  
  Files intended for execution are isolated within a dedicated directory (e.g., `/staging/releases/repo/execution`). They are not deployed to the live file system.

- **Operation:**  
  Execute these files directly from the staging area and log their execution.
  
  **Pseudo Code:**
  ```pseudo
  execution_files = list_directory(repo_path + "/execution")
  for each exec_file in execution_files:
      execute_file(exec_file)
      log("Executed file: " + exec_file.relative_path, logs_path)
  ```

---

## 7. Post-Deployment Processing

- **Executable Permissions:**  
  Scan the live file system for files that begin with a shebang (`#!`). For each file found:
  - Check if it has executable permission.
  - If not, set the file as executable.
  - Log the action.
  
  **Pseudo Code:**
  ```pseudo
  files_in_live = traverse_directory(live_base_path)
  for each file in files_in_live:
      first_line = read_first_line(file)
      if first_line begins with "#!":
          if not is_executable(file):
              set_executable(file)
              log("Set executable: " + file.relative_path, logs_path)
  ```

---

## 8. Report Generation

After the file operations, generate a detailed report that includes:

- The previous and current commit IDs.
- A summary of operations:
  - **Modified Files:**  
    File name, operation, and the captured diff.
  - **Added & Deleted Files:**  
    File name and operation.
  - **Renamed Files:**  
    Both the deletion (old file) and the addition (new file), with an optional diff.
- Any errors encountered.
- A list of backup files created.

  **Pseudo Code:**
  ```pseudo
  report = {
      "previous_commit": previous_commit,
      "current_commit": current_commit,
      "operations": []
  }
  
  for each file in diff_files:
      if file.status == "M":
          report.operations.append({
              "file": file.relative_path,
              "operation": "Modified",
              "diff": get_logged_diff(file.relative_path)
          })
      else if file.status == "A":
          report.operations.append({
              "file": file.relative_path,
              "operation": "Added"
          })
      else if file.status == "D":
          report.operations.append({
              "file": file.relative_path,
              "operation": "Deleted"
          })
      else if file.status == "R":
          report.operations.append({
              "old_file": file.old_path,
              "new_file": file.new_path,
              "operation": "Renamed",
              "diff": get_logged_diff(file.new_path)
          })
  
  write_report_to_file(report, logs_path + "/release_report.txt")
  ```

---

## 9. Error Handling & Rollback

- **Error Detection:**  
  Wrap critical operations in error handling routines. If an error occurs, log the error and initiate a rollback.
  
- **Rollback Mechanism:**  
  A separate script or function restores the live file system using the backup files.

  **Pseudo Code:**
  ```pseudo
  try:
      perform_file_operations(diff_files)
  catch (Exception error):
      log("Error encountered: " + error.message, logs_path)
      execute_rollback(backups_path, live_base_path)
      log("Rollback completed due to error.", logs_path)
      exit_with_error()
  ```

---

## 10. Cleanup & Exit

- After a successful release or rollback:
  - Remove the lock file.
  - Exit with an appropriate status code (success or failure).

---

## 11. Flow Diagram
Attached


---

## 12. Summary

This design provides a robust release process that:
- Uses a single, lock-protected entry point.
- Leverages Git comparisons to identify and process file changes.
- Captures detailed diffs for modified files and logs basic operations for added/deleted files.
- Ensures that execution-specific files are run from a dedicated area.
- Post-processes the live system to set executable permissions for scripts.
- Generates comprehensive logs and a final release report.
- Implements error handling and an automated rollback mechanism to maintain system integrity.

This document can be extended in the future—for example, to incorporate email notifications for release reports or additional validation steps.

---

*This document is intended to serve as a reference for the release system design and is suitable for use on your GitHub Wiki.*
``` 

---

Feel free to modify any section to fit your organization's standards or additional requirements.

![relflow](images/RelProc.png)

![RelProd Image](https://github.com/rogercuddy/worvbase/wiki/images/RelProc.png)

<!-- Content from ANewExamples01.md -->

## Diff Remotes
```bash
#!/bin/bash

# Script: remote-diff.sh
# Purpose: Compare files in specified directories between two hosts

set -euo pipefail

# Default values
JUNK_PATTERNS=()
DIRECTORIES=()
HOST1=""
HOST2=""
TEMP_DIR="/tmp/remote-diff-$$"

# Function to display usage
usage() {
    cat << EOF
Usage: $0 -1 HOST1 -2 HOST2 -d DIR1,DIR2,... [OPTIONS]

Required:
  -1 HOST1          First host to compare
  -2 HOST2          Second host to compare  
  -d DIRECTORIES    Comma-separated list of directories to compare

Optional:
  -j PATTERNS       Comma-separated list of file patterns to exclude (e.g., "*.log,*.tmp,*~")
  -h                Show this help message

Examples:
  $0 -1 server1 -2 server2 -d /etc,/var/log
  $0 -1 user@host1 -2 user@host2 -d /home/app -j "*.log,*.tmp,*~"
EOF
    exit 1
}

# Function to cleanup temporary files
cleanup() {
    rm -rf "$TEMP_DIR"
}
trap cleanup EXIT

# Parse command line arguments
while getopts "1:2:d:j:h" opt; do
    case $opt in
        1) HOST1="$OPTARG" ;;
        2) HOST2="$OPTARG" ;;
        d) IFS=',' read -ra DIRECTORIES <<< "$OPTARG" ;;
        j) IFS=',' read -ra JUNK_PATTERNS <<< "$OPTARG" ;;
        h) usage ;;
        *) usage ;;
    esac
done

# Validate required arguments
if [[ -z "$HOST1" || -z "$HOST2" || ${#DIRECTORIES[@]} -eq 0 ]]; then
    echo "Error: Missing required arguments"
    usage
fi

# Create temporary directory
mkdir -p "$TEMP_DIR"

# Function to generate find command with exclusions
generate_find_cmd() {
    local dir="$1"
    local cmd="find '$dir' -type f"
    
    for pattern in "${JUNK_PATTERNS[@]}"; do
        cmd="$cmd ! -name '$pattern'"
    done
    
    cmd="$cmd -exec sh -c 'echo \"\$1:\$(stat -c %s \"\$1\"):\$(md5sum \"\$1\" | cut -d\" \" -f1)\"' _ {} \;"
    echo "$cmd"
}

# Function to get file inventory from a host
get_file_inventory() {
    local host="$1"
    local output_file="$2"
    
    echo "Collecting file inventory from $host..."
    
    for dir in "${DIRECTORIES[@]}"; do
        echo "  Scanning directory: $dir"
        find_cmd=$(generate_find_cmd "$dir")
        
        if [[ "$host" == "localhost" || "$host" == "127.0.0.1" ]]; then
            eval "$find_cmd" >> "$output_file" 2>/dev/null || true
        else
            ssh "$host" "$find_cmd" >> "$output_file" 2>/dev/null || true
        fi
    done
}

# Function to parse inventory file into associative array
parse_inventory() {
    local file="$1"
    local -n array_ref=$2
    
    while IFS=':' read -r filepath size hash; do
        if [[ -n "$filepath" && -n "$size" && -n "$hash" ]]; then
            array_ref["$filepath"]="$size:$hash"
        fi
    done < "$file"
}

# Function to generate readable report
generate_report() {
    local host1_inv="$1"
    local host2_inv="$2"
    
    declare -A host1_files host2_files
    
    parse_inventory "$host1_inv" host1_files
    parse_inventory "$host2_inv" host2_files
    
    echo "========================================="
    echo "FILE COMPARISON REPORT"
    echo "========================================="
    echo "Host 1: $HOST1"
    echo "Host 2: $HOST2"
    echo "Directories: ${DIRECTORIES[*]}"
    if [[ ${#JUNK_PATTERNS[@]} -gt 0 ]]; then
        echo "Excluded patterns: ${JUNK_PATTERNS[*]}"
    fi
    echo "========================================="
    echo
    
    local files_only_host1=()
    local files_only_host2=()
    local files_different=()
    local files_identical=0
    
    # Check files in host1
    for file in "${!host1_files[@]}"; do
        if [[ -n "${host2_files[$file]:-}" ]]; then
            if [[ "${host1_files[$file]}" != "${host2_files[$file]}" ]]; then
                files_different+=("$file")
            else
                ((files_identical++))
            fi
        else
            files_only_host1+=("$file")
        fi
    done
    
    # Check files only in host2
    for file in "${!host2_files[@]}"; do
        if [[ -z "${host1_files[$file]:-}" ]]; then
            files_only_host2+=("$file")
        fi
    done
    
    # Report summary
    echo "SUMMARY:"
    echo "  Files identical: $files_identical"
    echo "  Files different: ${#files_different[@]}"
    echo "  Files only on $HOST1: ${#files_only_host1[@]}"
    echo "  Files only on $HOST2: ${#files_only_host2[@]}"
    echo
    
    # Report files that differ
    if [[ ${#files_different[@]} -gt 0 ]]; then
        echo "FILES WITH DIFFERENCES:"
        echo "======================="
        for file in "${files_different[@]}"; do
            IFS=':' read -r size1 hash1 <<< "${host1_files[$file]}"
            IFS=':' read -r size2 hash2 <<< "${host2_files[$file]}"
            echo "  $file"
            echo "    $HOST1: size=$size1, md5=$hash1"
            echo "    $HOST2: size=$size2, md5=$hash2"
            echo
        done
    fi
    
    # Report files only on host1
    if [[ ${#files_only_host1[@]} -gt 0 ]]; then
        echo "FILES ONLY ON $HOST1:"
        echo "===================="
        for file in "${files_only_host1[@]}"; do
            IFS=':' read -r size hash <<< "${host1_files[$file]}"
            echo "  $file (size=$size)"
        done
        echo
    fi
    
    # Report files only on host2
    if [[ ${#files_only_host2[@]} -gt 0 ]]; then
        echo "FILES ONLY ON $HOST2:"
        echo "===================="
        for file in "${files_only_host2[@]}"; do
            IFS=':' read -r size hash <<< "${host2_files[$file]}"
            echo "  $file (size=$size)"
        done
        echo
    fi
}

# Main execution
echo "Starting file comparison between $HOST1 and $HOST2"
echo

# Get file inventories
host1_inventory="$TEMP_DIR/host1_inventory"
host2_inventory="$TEMP_DIR/host2_inventory"

get_file_inventory "$HOST1" "$host1_inventory"
get_file_inventory "$HOST2" "$host2_inventory"

echo
echo "Generating comparison report..."
echo

# Generate and display report
generate_report "$host1_inventory" "$host2_inventory"

echo "Comparison complete."
```


## Service Option 01
To automate the restart of a Windows service that runs under a specific user account without requiring manual intervention (e.g., entering the password after a server restart), you can follow these steps. The key is to configure the service to run under the user account while ensuring the credentials are securely stored and the service is set to start automatically.

### Solution: Automate Service Restart

#### Step 1: Configure the Service to Run Under a Specific User Account
1. **Open the Services Management Console**:
   - Press `Win + R`, type `services.msc`, and press Enter.
   - Locate the service in the list, right-click it, and select **Properties**.

2. **Set the User Account**:
   - Go to the **Log On** tab.
   - Select **This account** and enter the username (e.g., `DOMAIN\Username` or `.\Username` for a local account).
   - Enter the password for the account and confirm it.
   - Click **Apply** and **OK**.

   **Note**: The user account must have the "Log on as a service" right. If it doesn't, you may need to grant this right via Group Policy or Local Security Policy (see Step 2).

#### Step 2: Grant "Log on as a Service" Right (if needed)
If the user account does not already have the "Log on as a service" right, you need to grant it:

1. **Open Local Security Policy**:
   - Press `Win + R`, type `secpol.msc`, and press Enter.
   - Navigate to **Security Settings > Local Policies > User Rights Assignment**.

2. **Add the User**:
   - Find the policy named **Log on as a service**.
   - Double-click it, click **Add User or Group**, and add the user account.
   - Click **Apply** and **OK**.

   **Note**: If the server is part of a domain, this may need to be configured via Group Policy at the domain level by a domain administrator.

#### Step 3: Set the Service to Start Automatically
1. **Open the Services Management Console**:
   - Press `Win + R`, type `services.msc`, and press Enter.
   - Locate the service, right-click it, and select **Properties**.

2. **Set Startup Type**:
   - Go to the **General** tab.
   - Set the **Startup type** to **Automatic** (or **Automatic (Delayed Start)** if the service depends on other services that take time to start).
   - Click **Apply** and **OK**.

#### Step 4: Test the Configuration
1. Restart the server to verify that the service starts automatically without requiring manual intervention.
2. If the service does not start, check the **Event Viewer** (`eventvwr.msc`) under **Windows Logs > System** or **Windows Logs > Application** for error messages related to the service.

#### Step 5: Handle Password Changes (Optional but Important)
If the password for the user account changes, the service will fail to start because the stored credentials will no longer be valid. To handle this:

1. **Manually Update the Password**:
   - If the password changes, repeat Step 1 to update the password in the service's **Log On** tab.

2. **Automate Password Updates (Advanced)**:
   - If the password changes frequently (e.g., due to a corporate password expiration policy), you can use a PowerShell script to update the service credentials programmatically. The script can run as a scheduled task under an account with administrative privileges.

   Example PowerShell script to update service credentials:
   ```powershell
   $serviceName = "YourServiceName"
   $username = "DOMAIN\Username"
   $password = "NewPassword" | ConvertTo-SecureString -AsPlainText -Force
   $credential = New-Object System.Management.Automation.PSCredential($username, $password)

   # Update the service credentials
   $service = Get-WmiObject -Class Win32_Service -Filter "Name='$serviceName'"
   $service.Change($null, $null, $null, $null, $null, $null, $username, $password)
   ```

   **Security Note**: Hardcoding passwords in scripts is insecure. Instead, consider using a secure vault solution (e.g., Azure Key Vault, HashiCorp Vault) or encrypting the password and storing it securely.

#### Step 6: Consider Using a Managed Service Account (Optional, Advanced)
If the server is part of a domain, you can use a **Group Managed Service Account (gMSA)** instead of a regular user account. gMSAs are domain accounts that do not require manual password management, as the password is automatically managed by Active Directory.

1. **Create a gMSA**:
   - Work with your domain administrator to create a gMSA in Active Directory.
   - Example command (run on a domain controller or admin workstation with Active Directory PowerShell module):
     ```powershell
     New-ADServiceAccount -Name "gMSAName" -Enabled $true -DNSHostName "server.domain.com"
     ```

2. **Assign the gMSA to the Server**:
   - Install the gMSA on the server:
     ```powershell
     Install-ADServiceAccount -Identity "gMSAName"
     ```

3. **Configure the Service to Use the gMSA**:
   - In the **Services** console, set the service to log on as `DOMAIN\gMSAName$` (note the `$` at the end).
   - Leave the password fields blank (gMSAs do not require a password).

4. **Test the Configuration**:
   - Restart the server and verify that the service starts automatically.

### Additional Notes
- **Security Considerations**: Ensure the user account or gMSA has the minimum necessary permissions to perform its tasks. Avoid using highly privileged accounts (e.g., domain admins) for running services.
- **Dependencies**: If the service depends on other services or resources (e.g., network shares, databases), ensure those dependencies are available before the service starts. You can configure service dependencies in the **Dependencies** tab of the service properties or use **Automatic (Delayed Start)**.
- **Monitoring**: Consider setting up monitoring or alerts to notify you if the service fails to start after a server restart.

By following these steps, you can automate the restart of the service while ensuring it runs under the required user account securely and reliably.

## Service Option 02
Here’s the good news first:  
Windows is perfectly capable of starting a service under a non-SYSTEM account **without somebody typing the password each time**.  
If that is not happening on your server, one (or more) of the items below is usually the culprit.  
Work through them in the order presented and you should end up with a service that starts by itself after every reboot.

----------------------------------------------------
1. Make sure the service is actually configured to start automatically
----------------------------------------------------
Services.msc → double-click your service → “General” tab  
Startup type should be “Automatic” (or “Automatic (Delayed Start)”).

If it’s already set that way, move on to the next step.

----------------------------------------------------
2. Store the account + password in the service definition
----------------------------------------------------
Services.msc → double-click your service → “Log On” tab  
• Select “This account”, enter Domain\Account (or .\LocalAccount)  
• Type the password twice → OK  

Under the hood Windows encrypts the password and keeps it in an LSA secret; you **do not** need to re-enter it after every boot.

CLI equivalent (run once as admin):
```cmd
sc.exe config "MyService" obj= "DOMAIN\SvcAcct" password= "MyS3cretP@ss"
sc.exe config "MyService" start= auto
```

----------------------------------------------------
3. Give the account the “Log on as a service” right
----------------------------------------------------
If the wizard above didn’t already add the right, do it manually:

Local machine:  
secpol.msc → Local Policies → User Rights Assignment → “Log on as a service” → add the account.

Domain GPO (if you manage through AD):  
Computer Configuration → Policies → Windows Settings → Security Settings → Local Policies → User Rights Assignment → “Log on as a service”.

----------------------------------------------------
4. Disable the policy that prevents Windows from storing the password
----------------------------------------------------
Some hardening baselines enable  
“Network access: Do not allow storage of passwords and credentials for network authentication”.  
If this is **Enabled**, Windows throws away the password you just typed, so the service can’t start after a reboot.

Check via gpedit / secpol or RSOP.msc:

Computer Configuration → Windows Settings → Security Settings → Local Policies → Security Options →  
“Network access: Do not allow storage of passwords …” → set to **Disabled** (or Not Configured).

----------------------------------------------------
5. Handle password-change requirements
----------------------------------------------------
Option A – static account:  
• Tick “Password never expires” on the service account.  
• Untick “User must change password at next logon”.  
This is simplest but may violate security rules.

Option B – Group Managed Service Account (best practice in AD):  
• AD automatically rolls the password; Windows handles it, **no password is stored at all**.

Quick outline (2012+ functional level):

```powershell
# One-time per forest (if not done already)
Add-KdsRootKey -EffectiveTime (Get-Date).AddHours(-10)

# Create the gMSA
New-ADServiceAccount -Name SVC_MyApp `
                     -PrincipalsAllowedToRetrieveManagedPassword "SERVER1$"

# On the member server
Install-ADServiceAccount SVC_MyApp

# Reconfigure the service to use it
sc.exe config "MyService" obj= "DOMAIN\SVC_MyApp$"
```
No password parameter is needed (or allowed) for a gMSA.

----------------------------------------------------
6. Confirm with a test reboot
----------------------------------------------------
Reboot the server and watch:

```powershell
Get-Service -Name "MyService"
```

Status should be “Running”.  
If it isn’t, check the System Event Log → Service Control Manager entries—error codes there will point to what’s still missing.

----------------------------------------------------
Quick checklist
----------------------------------------------------
✅ Startup type = Automatic  
✅ “This account” + password *successfully* saved  
✅ Account has “Log on as a service” right  
✅ Policy “Do not allow storage of passwords …” = Disabled  
✅ Password isn’t expiring (or you switched to gMSA)  

With those boxes ticked, the service will come up by itself every time the server does.

## Release Tags 01
Using Git tags in combination with the `gitpython` library to track the last released commit for each environment tier is a solid approach. Tags are lightweight, immutable, and well-suited for marking specific points in your repository's history, such as releases. Below, I’ll outline a logical flow for your release process, including how to tag commits, retrieve the last tagged commit for a specific environment, and integrate this into your release process.

### Logical Flow Overview

1. **Define Naming Conventions for Tags**:
   - Use a consistent naming convention for tags to indicate the environment tier and possibly a version or timestamp. For example:
     - `dev-release/v1.0.0`
     - `qa-release/v1.0.0`
     - `uat-release/v1.0.0`
     - `prod-release/v1.0.0`
   - Alternatively, if you want to avoid versioning and just track the latest release, you could use a simpler convention like:
     - `dev-release/latest`
     - `qa-release/latest`
   - The `/latest` suffix can be updated to point to the most recent commit for that environment by moving the tag (using `-f` for force).

2. **Tagging Commits During Release**:
   - When a release is deployed to an environment, tag the commit that was deployed. This ensures you have a historical record of what was released to each environment.

3. **Retrieve the Last Released Commit**:
   - During the release process, query the repository to find the commit associated with the tag for the current environment tier (e.g., `dev-release/latest`).

4. **Compare with Current State**:
   - Use the last released commit to determine what has changed since the last release (e.g., new commits, differences in code, etc.). This can help with generating release notes, validating changes, or ensuring only approved changes are deployed.

5. **Update Tags Post-Release**:
   - After a successful release, update the tag (e.g., `dev-release/latest`) to point to the newly released commit.

6. **Error Handling**:
   - Handle cases where no tag exists yet (e.g., the first release to an environment) or where the tag points to a commit that no longer exists (e.g., due to a rebase or force push).

### Detailed Logical Flow with `gitpython`

Here’s how this flow can be implemented using the `gitpython` library:

#### Step 1: Initialize the Repository
Start by initializing the `gitpython` repository object for your local Git repository.

```python
from git import Repo

repo = Repo('/path/to/your/repo')
```

#### Step 2: Define the Current Environment Tier
Assume the environment tier is passed as an argument or determined programmatically (e.g., `dev`, `qa`, `uat`, `prod`).

```python
env_tier = 'dev'  # Example: Could be passed as an argument or environment variable
tag_name = f"{env_tier}-release/latest"  # Tag naming convention
```

#### Step 3: Retrieve the Last Released Commit
Use `gitpython` to find the commit associated with the tag for the current environment tier. If no tag exists, handle the case appropriately (e.g., assume this is the first release).

```python
def get_last_released_commit(repo, tag_name):
    try:
        # Find the tag by name
        tag = next(t for t in repo.tags if t.name == tag_name)
        # Return the commit the tag points to
        return tag.commit
    except StopIteration:
        # Tag does not exist (e.g., first release)
        print(f"No previous release found for tag '{tag_name}'. Assuming first release.")
        return None

last_released_commit = get_last_released_commit(repo, tag_name)
```

#### Step 4: Determine the Current Release Candidate
Identify the commit you intend to release. For example, this could be the latest commit on the release branch for the current environment tier (e.g., `dev-release` branch).

```python
release_branch = f"{env_tier}-release"
try:
    # Get the latest commit on the release branch
    release_candidate_commit = repo.heads[release_branch].commit
except IndexError:
    raise ValueError(f"Release branch '{release_branch}' does not exist in the repository.")
```

#### Step 5: Compare Last Release with Current Candidate
If there was a previous release (i.e., `last_released_commit` is not `None`), you can use Git to compare the last released commit with the current release candidate. This can help with generating release notes, validating changes, or ensuring only approved changes are deployed.

```python
def get_changes_between_commits(repo, from_commit, to_commit):
    if from_commit is None:
        # If no previous release, consider all commits up to the current candidate
        return list(repo.iter_commits(to_commit))
    else:
        # Get commits between the last release and the current candidate
        return list(repo.iter_commits(f"{from_commit.hexsha}..{to_commit.hexsha}"))

if last_released_commit:
    changes = get_changes_between_commits(repo, last_released_commit, release_candidate_commit)
    print("Changes since last release:")
    for commit in changes:
        print(f"- {commit.hexsha[:7]}: {commit.message.strip()}")
else:
    print("This is the first release. All commits will be included.")
```

#### Step 6: Perform the Release
Assuming the release process involves deploying the code, running tests, or other steps, perform those actions here. For this example, we’ll assume the release is successful and proceed to tagging.

#### Step 7: Tag the Released Commit
After a successful release, tag the commit that was deployed. If the tag already exists (e.g., `dev-release/latest`), move it to the new commit using the `-f` (force) option.

```python
def tag_released_commit(repo, commit, tag_name, force=False):
    if tag_name in [t.name for t in repo.tags] and not force:
        raise ValueError(f"Tag '{tag_name}' already exists. Use force=True to overwrite.")
    # Create or update the tag
    repo.create_tag(tag_name, ref=commit, force=force)
    print(f"Tagged commit {commit.hexsha[:7]} as '{tag_name}'")

# Tag the release candidate commit
tag_released_commit(repo, release_candidate_commit, tag_name, force=True)
```

#### Step 8: Push Tags to Remote
Ensure the updated tags are pushed to the remote repository so other team members or systems can access them.

```python
def push_tags(repo, remote_name='origin'):
    remote = repo.remotes[remote_name]
    remote.push(all=True)  # Push all tags
    print(f"Pushed tags to remote '{remote_name}'")

push_tags(repo)
```

#### Step 9: Error Handling and Validation
Throughout the process, add error handling to deal with edge cases, such as:
- Missing branches or tags.
- Commits that are no longer in the branch history (e.g., due to rebasing).
- Network issues when pushing tags.

### Example Full Script

Here’s how the above steps might look in a complete script:

```python
from git import Repo

def get_last_released_commit(repo, tag_name):
    try:
        tag = next(t for t in repo.tags if t.name == tag_name)
        return tag.commit
    except StopIteration:
        print(f"No previous release found for tag '{tag_name}'. Assuming first release.")
        return None

def get_changes_between_commits(repo, from_commit, to_commit):
    if from_commit is None:
        return list(repo.iter_commits(to_commit))
    else:
        return list(repo.iter_commits(f"{from_commit.hexsha}..{to_commit.hexsha}"))

def tag_released_commit(repo, commit, tag_name, force=False):
    if tag_name in [t.name for t in repo.tags] and not force:
        raise ValueError(f"Tag '{tag_name}' already exists. Use force=True to overwrite.")
    repo.create_tag(tag_name, ref=commit, force=force)
    print(f"Tagged commit {commit.hexsha[:7]} as '{tag_name}'")

def push_tags(repo, remote_name='origin'):
    remote = repo.remotes[remote_name]
    remote.push(all=True)
    print(f"Pushed tags to remote '{remote_name}'")

def perform_release(repo, env_tier):
    # Define tag and branch names
    tag_name = f"{env_tier}-release/latest"
    release_branch = f"{env_tier}-release"

    # Get the last released commit
    last_released_commit = get_last_released_commit(repo, tag_name)

    # Get the release candidate commit
    try:
        release_candidate_commit = repo.heads[release_branch].commit
    except IndexError:
        raise ValueError(f"Release branch '{release_branch}' does not exist in the repository.")

    # Compare with the last release
    if last_released_commit:
        changes = get_changes_between_commits(repo, last_released_commit, release_candidate_commit)
        print("Changes since last release:")
        for commit in changes:
            print(f"- {commit.hexsha[:7]}: {commit.message.strip()}")
    else:
        print("This is the first release. All commits will be included.")

    # Simulate release process (e.g., deploy, test, etc.)
    print(f"Deploying commit {release_candidate_commit.hexsha[:7]} to {env_tier}...")

    # Tag the released commit
    tag_released_commit(repo, release_candidate_commit, tag_name, force=True)

    # Push tags to remote
    push_tags(repo)

if __name__ == "__main__":
    repo_path = '/path
```

## Release Tags 02
Below is a “standard-ish” pattern that teams frequently adopt when they need their deployment tool to figure out

• Which commit was LAST deployed to a given environment?  
• What are the NEW commits that are ready to go?  

The example assumes you use GitPython, but the same idea works from the command line or any Git wrapper.

────────────────────────────────────────────────────────────────────────────
1. Naming conventions
────────────────────────────────────────────────────────────────────────────
Branches   :  dev-release, qa-release, uat-release, prod-release  
Tags       :  <env>-deployed-<YYYYMMDD>-<buildNo>  (e.g. qa-deployed-20240301-17)

Why tags?

• Branch tips can move or be rebased.  
• Tags are immutable pointers → you get an exact “what was deployed”.  
• Tags can be pushed to origin so anyone can inspect the history.

────────────────────────────────────────────────────────────────────────────
2. End-to-end flow (high level)
────────────────────────────────────────────────────────────────────────────
                                   ┌─────────────────────────┐
                                   │ Developer merges code   │
                                   │ into dev-release        │
                                   └──────────┬──────────────┘
                                              │
                        ┌─────────────────────▼──────────────────────────┐
                        │ Release tool is asked to deploy to “dev”       │
                        └─────────────────────┬──────────────────────────┘
                                              │
                ┌─────────────────────────────▼──────────────────────────┐
                │ 1. resolve environment → dev                          │
                │ 2. find branch       → dev-release                    │
                │ 3. find last tag     → latest tag starting w/ “dev-”  │
                │ 4. git diff (tag .. HEAD) → commit list               │
                │ 5. run tests / approvals                               │
                │ 6. deploy artifacts built from HEAD                    │
                │ 7. create *new* tag “dev-deployed-<ts>-<n>” on HEAD    │
                │    push branch + tag                                   │
                └─────────────────────────────┬──────────────────────────┘
                                              │
                                              ▼
                              Repeat for qa-release, uat-release …

────────────────────────────────────────────────────────────────────────────
3. Implementation skeleton (GitPython)
────────────────────────────────────────────────────────────────────────────

```python
import datetime as dt
from git import Repo

REPO_PATH = "/path/to/repo"
ENV_BRANCH = {
    "dev":  "dev-release",
    "qa":   "qa-release",
    "uat":  "uat-release",
    "prod": "prod-release",
}

def last_deployed_tag(repo, env):
    """Return the *latest* tag that starts with '<env>-deployed-'."""
    prefix = f"{env}-deployed-"
    tags = [t for t in repo.tags if t.name.startswith(prefix)]
    # Sort by commit date; assume annotated tags
    tags.sort(key=lambda t: t.commit.committed_datetime, reverse=True)
    return tags[0] if tags else None

def commits_since(repo, branch_name, tag):
    """Return list of commits from tag (exclusive) to branch head (inclusive)."""
    if tag is None:
        # First deployment ever → compare from root
        rev_range = branch_name
    else:
        rev_range = f"{tag.commit.hexsha}..{branch_name}"
    return list(repo.iter_commits(rev_range))

def deploy(env: str):
    repo = Repo(REPO_PATH)

    # ensure everything is up to date
    repo.remotes.origin.fetch(tags=True)
    
    branch = ENV_BRANCH[env]
    repo.git.checkout(branch)
    repo.git.pull()

    tag = last_deployed_tag(repo, env)
    new_commits = commits_since(repo, branch, tag)

    print(f"{len(new_commits)} new commits to deploy to {env}:")
    for c in new_commits:
        print(f"  {c.hexsha[:7]}  {c.summary}")

    # ------------- place build / test / deploy logic here --------------

    # After successful deploy
    ts = dt.datetime.utcnow().strftime("%Y%m%d-%H%M%S")
    next_tag_name = f"{env}-deployed-{ts}-{len(new_commits)}"
    repo.create_tag(next_tag_name, message=f"{env} deployed, {len(new_commits)} commits")
    repo.remotes.origin.push(branch)
    repo.remotes.origin.push(next_tag_name)
    print(f"Deployed {env}. Tag {next_tag_name} created and pushed.")

if __name__ == "__main__":
    deploy("qa")
```

What this gives you
• idempotency – rerunning deploy without new commits does nothing.  
• audit trail – tag history shows exactly WHEN/HASH deployed.  
• easy rollback – `git checkout <tag>` or redeploy older tag.  

────────────────────────────────────────────────────────────────────────────
4. Variations & Tips
────────────────────────────────────────────────────────────────────────────
1. Lightweight vs annotated tags  
   • Use annotated tags (`-a`) so you can store messages, dates, and authors.  
2. SemVer tagging  
   • If you already tag releases with `v1.2.3`, push that same tag to env branches instead of new env-specific tags.  
3. Moving tags vs new tags  
   • DON’T move tags after deployment. Create a *new* tag each time; immutability keeps history sane.  
4. Git describe trick  
   • `git describe --tags --abbrev=0` returns the nearest tag reachable from HEAD—helpful when you just want “latest”.  
5. Protection rules  
   • Protect `*-release` branches so only your release tooling can push to them.  

────────────────────────────────────────────────────────────────────────────
5. One-liner summary
────────────────────────────────────────────────────────────────────────────
• Track each environment with an *immutable tag* (`<env>-deployed-*`).  
• On deploy: diff “last env tag” → “branch head”; deploy; write new tag.  
• GitPython (or CLI) can automate the lookup, diff, and tag/push.  

🎉  Your deployment tool now always knows exactly what *was* and what *is* in each environment.




## Loopy
```bash

#!/bin/bash

# Loop indefinitely
while true
do
  # Generate a random sleep time between 60 and 260 seconds (60 + 1-200)
  SLEEP_TIME=$((60 + $RANDOM % 200))

  # Randomly choose a command to execute (these commands don't change anything but produce output)
  case $(( $RANDOM % 5 )) in
    0)
      echo "Listing current directory (but not really doing anything with it)..."
      ls -l >/dev/null  # Redirect output to null, we're just simulating work
      ;;
    1)
      echo "Checking system uptime..."
      uptime
      ;;
    2)
      echo "Displaying a fake 'system check' message..."
      echo "System check: ALL SYSTEMS NOMINAL. GREEN LIGHTS ONLY."
      ;;
    3)
      echo "Pretending to ping a server..."
      echo "PING google.com (142.251.163.139) 56(84) bytes of data."
      for i in {1..5}; do
        echo "64 bytes from lb-in-f139.google.com (142.251.163.139): icmp_seq=$i ttl=57 time=27.$RANDOM ms"
      done
      echo "--- google.com ping statistics ---"
      echo "5 packets transmitted, 5 received, 0% packet loss, time 400$RANDOM ms"
      echo "rtt min/avg/max/mdev = 27.0$RANDOM/27.0$RANDOM/27.$RANDOM/0.0$RANDOM ms"
      ;;
    4)
      echo "Running a fake 'data analysis'..."
      echo "Analyzing... " $(( $RANDOM % 100 )) "%"
      sleep 1 # Give a tiny delay to simulate 'work'
      echo "Analysis Complete: RESULTS INDICATE OPTIMAL PERFORMANCE."
      ;;
  esac

  # Display the current date and time
  echo "Current Date/Time: $(date '+%Y-%m-%d %H:%M:%S')"
  echo "---------------------------------------------------------"

  # Sleep for the generated time
  echo "Sleeping for $SLEEP_TIME seconds..."
  sleep $SLEEP_TIME
done
```

## Flipper
```bash
#!/bin/bash
#
# File Permission Toggler
# 
# This script checks and toggles permissions between read-only (444) and read-write (666)
# for a predefined list of files.
#
# Usage: ./permission_toggler.sh

# Constants
readonly READ_ONLY_PERMISSION="444"
readonly READ_WRITE_PERMISSION="666"

# Files to process
TARGET_FILES=(
  "/path/to/file1"
  "/path/to/file2"
  "/path/to/file3"
  "/path/to/file4"
)

# Function to log messages with consistent formatting
log_message() {
  local message_type="$1"
  local message="$2"
  echo "[${message_type}] ${message}"
}

# Function to toggle file permissions between read-only and read-write
toggle_file_permissions() {
  local file_path="$1"
  
  # Check if the file exists
  if [ ! -f "$file_path" ]; then
    log_message "ERROR" "File '$file_path' does not exist."
    return 1
  fi
  
  # Get the current file permissions in octal format
  local current_permissions=$(stat -c "%a" "$file_path")
  
  # Toggle permissions between read-only and read-write
  if [ "$current_permissions" == "$READ_ONLY_PERMISSION" ]; then
    log_message "INFO" "Changing '$file_path' from read-only to read-write."
    chmod "$READ_WRITE_PERMISSION" "$file_path"
  elif [ "$current_permissions" == "$READ_WRITE_PERMISSION" ]; then
    log_message "INFO" "Changing '$file_path' from read-write to read-only."
    chmod "$READ_ONLY_PERMISSION" "$file_path"
  else
    log_message "INFO" "File '$file_path' has permissions $current_permissions. No change needed."
  fi
}

# Main execution
main() {
  log_message "START" "Beginning permission check and toggle process"
  
  # Process each file
  for file_path in "${TARGET_FILES[@]}"; do
    toggle_file_permissions "$file_path"
  done
  
  log_message "COMPLETE" "Permission processing finished"
}

# Execute the main function
main

```bash
#!/bin/bash

set -euo pipefail

PROFILE1="${1:-$HOME/.profile1}"
PROFILE2="${2:-$HOME/.profile2}"

TMP1=$(mktemp)
TMP2=$(mktemp)

cleanup() {
    rm -f "$TMP1" "$TMP2"
}
trap cleanup EXIT

capture_env() {
    local profile="$1"
    local outfile="$2"

    bash -c "
        source \"$profile\" >/dev/null 2>&1
        env
    " | sort > "$outfile"
}

filter_env() {
    local infile="$1"
    grep -vE '^(PWD|OLDPWD|SHLVL|RANDOM|_)=|^SECONDS=' "$infile"
}

capture_env "$PROFILE1" "$TMP1"
capture_env "$PROFILE2" "$TMP2"

# Compare filtered environments (keeping PATH)
diff -u <(filter_env "$TMP1") <(filter_env "$TMP2")

```

## String Complexity Check
```python
import string

def check_string_complexity(input_string):
    """
    Verifies that a string contains at least 3 of the following character categories:
    - Lowercase characters (a-z)
    - Uppercase characters (A-Z)
    - Numeric characters (0-9)
    - Special characters ('-~"#$%&()*,./;:?@[]`{|}~+<=>)

    Args:
        input_string (str): The string to be checked.

    Returns:
        bool: True if the string meets the complexity criteria, False otherwise.
    """
    if not isinstance(input_string, str):
        raise TypeError("Input must be a string.")

    # Define character sets
    lowercase_chars = set(string.ascii_lowercase)
    uppercase_chars = set(string.ascii_uppercase)
    numeric_chars = set(string.digits)
    # Note: The prompt's special characters are slightly different from string.punctuation.
    # Using the exact list from the prompt.
    special_chars = set('-~"#$%&()*,./;:?@[]`{|}~+<=>')

    # Initialize flags for each category
    has_lowercase = False
    has_uppercase = False
    has_numeric = False
    has_special = False

    # Iterate through the input string once to check for character types
    for char in input_string:
        if char in lowercase_chars:
            has_lowercase = True
        elif char in uppercase_chars:
            has_uppercase = True
        elif char in numeric_chars:
            has_numeric = True
        elif char in special_chars:
            has_special = True

    # Count how many categories are present
    categories_found = 0
    if has_lowercase:
        categories_found += 1
    if has_uppercase:
        categories_found += 1
    if has_numeric:
        categories_found += 1
    if has_special:
        categories_found += 1

    # Return True if at least 3 categories are found
    return categories_found >= 3

# --- Explanation of the Code ---

# 1. Import `string` module:
#    - `string.ascii_lowercase`: A string containing all lowercase letters 'abcdefghijklmnopqrstuvwxyz'.
#    - `string.ascii_uppercase`: A string containing all uppercase letters 'ABCDEFGHIJKLMNOPQRSTUVWXYZ'.
#    - `string.digits`: A string containing all digits '0123456789'.
#    We convert these to sets for efficient `in` checks.

# 2. Function Definition `check_string_complexity(input_string)`:
#    - Takes one argument: `input_string`, which is the string to be validated.
#    - Includes a docstring explaining its purpose, arguments, and return value.

# 3. Type Checking:
#    - `if not isinstance(input_string, str): raise TypeError("Input must be a string.")`
#    - This is a good practice to ensure the function receives the correct input type.

# 4. Define Character Sets:
#    - `lowercase_chars = set(string.ascii_lowercase)`
#    - `uppercase_chars = set(string.ascii_uppercase)`
#    - `numeric_chars = set(string.digits)`
#    - `special_chars = set('-~"#$%&()*,./;:?@[]`{|}~+<=>')`
#    - Using sets (`set()`) for these character groups allows for very fast membership testing (checking if a character `is in` the set).
#    - The `special_chars` set is defined explicitly as per your requirements.

# 5. Initialize Category Flags:
#    - `has_lowercase = False`
#    - `has_uppercase = False`
#    - `has_numeric = False`
#    - `has_special = False`
#    - These boolean flags will be set to `True` if at least one character from the respective category is found in the `input_string`.

# 6. Iterate and Check Characters:
#    - `for char in input_string:`: The code iterates through each character of the input string.
#    - `if char in lowercase_chars: has_lowercase = True`: If the character is a lowercase letter, set `has_lowercase` to `True`.
#    - Similar checks are done for uppercase, numeric, and special characters.
#    - This approach is efficient because we only need to find one character of each type. Once a flag is `True`, it remains `True`.

# 7. Count Categories Found:
#    - `categories_found = 0`
#    - `if has_lowercase: categories_found += 1` (and so on for other flags)
#    - This part sums up how many of the four categories were actually present in the string.

# 8. Return Result:
#    - `return categories_found >= 3`
#    - The function returns `True` if the number of found categories is three or more, and `False` otherwise.

# --- Example Usage ---
if __name__ == "__main__":
    print("--- Testing the check_string_complexity function ---")

    # Test cases
    test_strings = {
        "abc": False,                          # Only lowercase
        "ABC": False,                          # Only uppercase
        "123": False,                          # Only numeric
        "###": False,                          # Only special
        "abC": False,                          # Lowercase, Uppercase (2 categories)
        "aB1": True,                           # Lowercase, Uppercase, Numeric (3 categories)
        "ABc#": True,                          # Lowercase, Uppercase, Special (3 categories) - assuming # is special
        "a1#": True,                           # Lowercase, Numeric, Special (3 categories)
        "A1#": True,                           # Uppercase, Numeric, Special (3 categories)
        "abC1#": True,                         # All 4 categories
        "Weak": False,                         # Uppercase, Lowercase (2 categories)
        "Stronger1": True,                     # Uppercase, Lowercase, Numeric (3 categories)
        "VeryStrong!": True,                   # Uppercase, Lowercase, Numeric (assuming ! is special, but we use the defined list)
        "VeryStrong@": True,                   # Uppercase, Lowercase, Special (3 categories)
        "Password123": True,                   # Uppercase, Lowercase, Numeric (3 categories)
        "Passw@rd1": True,                     # Uppercase, Lowercase, Special, Numeric (4 categories)
        "p@1": True,                           # Lowercase, Special, Numeric (3 categories)
        "": False,                             # Empty string
        "  ": False,                           # String with only spaces (not in any category)
        "test with spaces 1": True,            # Lowercase, Numeric (spaces are not special here) - needs one more
        "Test With Spaces 1": True,            # Uppercase, Lowercase, Numeric (3 categories)
        "Test-With-Spaces-1": True,            # Uppercase, Lowercase, Special, Numeric (4 categories)
    }

    for s, expected in test_strings.items():
        result = check_string_complexity(s)
        print(f"String: '{s}'")
        print(f"  Expected: {expected}, Got: {result} -> {'Correct' if result == expected else 'Incorrect'}")
        print("-" * 20)

    # Example with invalid input type
    try:
        check_string_complexity(123)
    except TypeError as e:
        print(f"Testing invalid input: {e}")
```

## File copy with backup
```python
import os
import stat
import shutil
import datetime
from pathlib import Path

def copy_file_with_backup(
    src: str,
    dest: str,
    backup_dir: str = None
) -> None:
    """
    Copy a file from src → dest, with optional backup, owner‐writability fix,
    and shebang→executable logic.
    
    :param src: Path to the source file.
    :param dest: Path to the destination file.
    :param backup_dir: If given, existing dest files are first copied here.
    :raises FileNotFoundError, PermissionError, ValueError
    """
    src_path = Path(src)
    dest_path = Path(dest)

    # Safety checks
    if not src_path.exists() or not src_path.is_file():
        raise FileNotFoundError(f"Source not found or not a file: {src}")
    if src_path.resolve() == dest_path.resolve():
        raise ValueError("Source and destination refer to the same file.")

    # Ensure destination directory exists
    dest_parent = dest_path.parent
    dest_parent.mkdir(parents=True, exist_ok=True)

    # Backup existing dest if requested
    if backup_dir and dest_path.exists():
        bdir = Path(backup_dir)
        bdir.mkdir(parents=True, exist_ok=True)

        # Build a backup filename, avoid clobber
        base = dest_path.name
        backup_target = bdir / base
        if backup_target.exists():
            ts = datetime.datetime.now().strftime("%Y%m%d%H%M%S")
            backup_target = bdir / f"{base}.{ts}"
        shutil.copy2(dest_path, backup_target)

    # On Unix, check ownership & writability of dir+file
    is_unix = os.name != 'nt'
    orig_dir_mode = orig_file_mode = None

    if is_unix and dest_path.exists():
        st_dir = dest_parent.stat()
        st_file = dest_path.stat()
        me = os.geteuid()

        # Record original modes
        orig_dir_mode = stat.S_IMODE(st_dir.st_mode)
        orig_file_mode = stat.S_IMODE(st_file.st_mode)

        # If I own the directory but it's not owner-writable, add write bit
        if st_dir.st_uid == me and not (orig_dir_mode & stat.S_IWUSR):
            os.chmod(dest_parent, orig_dir_mode | stat.S_IWUSR)

        # If I own the existing file but it's not owner-writable, add write bit
        if st_file.st_uid == me and not (orig_file_mode & stat.S_IWUSR):
            os.chmod(dest_path, orig_file_mode | stat.S_IWUSR)

    # Perform the copy (preserves metadata: mode, mtime, etc.)
    shutil.copy2(src_path, dest_path)

    # Restore directory + file permissions if we changed them
    if is_unix and orig_dir_mode is not None:
        os.chmod(dest_parent, orig_dir_mode)
        # For file, use the *original* dest perms, not the source perms
        os.chmod(dest_path, orig_file_mode)

    # Finally: if the new file starts with a shebang, ensure execute bit
    try:
        with open(dest_path, 'rb') as f:
            first_two = f.read(2)
        if first_two == b'#!' and os.name != 'nt':
            st = dest_path.stat()
            mode = stat.S_IMODE(st.st_mode)
            if not (mode & stat.S_IXUSR):
                os.chmod(dest_path, mode | stat.S_IXUSR)
    except (OSError, IOError):
        # If we can't read it, just skip shebang logic
        pass

```

## O4 rel try
```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""
release_tool.py

This script fetches and pulls the remote branch into the local "staging" Git repository,
identifies commits present remotely but not locally, and then applies those staged files
to the real filesystem. It creates backups for any modified or removed files, and collects
diffs per committer to send summary emails after applying all changes. It also sends an HTML
summary to the release manager.

Supports a dry-run mode to simulate the release without making changes.

Dependencies:
  - pygments
  - jinja2

Usage:
    python release_tool.py [--repo-path PATH] [--real-path PATH] [--backup-path PATH]
                            [--branch BRANCH] [--dry-run]

Overall goals of this release system:
- Ensure one-to-one correspondence between staging and real directories (excluding work/log/backup dirs).
- Safely apply changes with backups and logging to allow rollback and audit.
- Notify each committer of their applied changes with syntax-highlighted diffs in HTML.
- Provide an HTML summary (no diffs) for the release manager.
- Provide hooks for pre- and post-release steps.
"""
import os
import shutil
import logging
from datetime import datetime
from collections import defaultdict
from git import Repo

# Email + templating libs
from pygments import highlight
from pygments.lexers import DiffLexer
from pygments.formatters import HtmlFormatter
from jinja2 import Environment, select_autoescape
from email.mime.multipart import MIMEMultipart
from email.mime.text import MIMEText
import smtplib

# -----------------------------------------------------------------------------
# Configuration
# -----------------------------------------------------------------------------
RELEASE_MANAGER_EMAIL = "release.manager@example.com"

# Setup Jinja2 environment
env = Environment(autoescape=select_autoescape(['html', 'xml']))
# Basic HTML templates
COMMITTER_TEMPLATE = env.from_string(
    """
    <html>
      <head>
        <style>{{ style }}</style>
      </head>
      <body>
        <h2>Release Summary</h2>
        {% for patch in patches %}
          <div class="commit">
            <h3>Commit: {{ patch.sha }}</h3>
            <p>Author: {{ patch.author }}<br>Message: {{ patch.message }}</p>
            <div class="highlighted">{{ patch.html|safe }}</div>
            <hr>
          </div>
        {% endfor %}
      </body>
    </html>
    """
)
MANAGER_TEMPLATE = env.from_string(
    """
    <html>
      <head>
        <style>
          body { font-family: sans-serif; }
          ul { list-style: none; padding: 0; }
          li { margin: 5px 0; }
          .added { color: green; }
          .deleted { color: red; text-decoration: line-through; }
          .modified { color: orange; }
          .renamed { color: blue; }
        </style>
      </head>
      <body>
        <h2>Release Manager Summary</h2>
        <ul>
          {% for change in changes %}
            <li class="{{ change.type|lower }}">
              <strong>{{ change.type }}</strong> {{ change.path }}
            </li>
          {% endfor %}
        </ul>
      </body>
    </html>
    """
)

# -----------------------------------------------------------------------------
# Stub hooks for extensibility
# -----------------------------------------------------------------------------
def pre_release():
    """Hook before applying changes (e.g., enter maintenance mode)."""
    logging.info("Running pre-release tasks...")
    # TODO: implement pre-release actions


def post_release():
    """Hook after applying changes (e.g., health checks, notifications)."""
    logging.info("Running post-release tasks...")
    # TODO: implement post-release actions


def send_email_stub(to_address, subject, html_body, plain_body=None):
    """Stub to send HTML emails (replace with actual mailer)."""
    logging.info(f"[EMAIL STUB] To: {to_address}, Subject: {subject}")
    print(f"--- EMAIL to: {to_address}\nSubject: {subject}\n")
    print(html_body)
    print("\n" + "-"*60)

# -----------------------------------------------------------------------------
# Core release logic
# -----------------------------------------------------------------------------
def apply_remote_commits(repo_path, real_path, backup_path, branch_name, dry_run=False):
    """
    Fetch and pull remote branch into staging, then apply changes to real filesystem.

    :param repo_path: Path to staging Git repo
    :param real_path: Path to real filesystem root
    :param backup_path: Path to store backups
    :param branch_name: Branch to release
    :param dry_run: If True, simulate changes without applying
    """
    repo = Repo(repo_path)
    origin = repo.remotes.origin

    logging.info("Fetching updates from remote origin...")
    origin.fetch()

    remote_ref = repo.refs[f"origin/{branch_name}"]

    # Identify commits new to local
    local_sha = repo.head.commit.hexsha
    remote_sha = remote_ref.commit.hexsha
    rev_range = f"{local_sha}..{remote_sha}"
    commits = list(repo.iter_commits(rev_range))
    commits.reverse()
    logging.info(f"Found {len(commits)} new commit(s) to apply.")

    # Optional reset
    if dry_run:
        logging.info("Dry-run mode: skipping staging reset")
    else:
        logging.info(f"Resetting staging to origin/{branch_name} ({remote_sha})...")
        repo.git.reset('--hard', f'origin/{branch_name}')

    committer_changes = defaultdict(list)
    all_changes = []

    formatter = HtmlFormatter(noclasses=True, linenos=False)
    style_defs = formatter.get_style_defs('.highlight')

    subject_prefix = "[DRY RUN] " if dry_run else ""

    # Apply commits
    for commit in commits:
        author = commit.author.email or commit.author.name
        if not commit.parents:
            continue
        parent = commit.parents[0]
        diffs = commit.diff(parent, create_patch=True)
        for diff in diffs:
            rel_path = diff.b_path or diff.a_path
            staging_file = os.path.join(repo_path, rel_path)
            real_file = os.path.join(real_path, rel_path)
            timestamp = datetime.utcnow().strftime('%Y%m%d%H%M%S')
            backup_file = os.path.join(backup_path, f"{rel_path}.{commit.hexsha}.{timestamp}.bak")
            os.makedirs(os.path.dirname(backup_file), exist_ok=True)
            ctype = diff.change_type

            # Simulation logging
            if dry_run:
                logging.info(f"[DRY RUN] Would process {ctype} on {rel_path}")

            # Execute or simulate filesystem change
            if ctype == 'A':
                if not dry_run:
                    os.makedirs(os.path.dirname(real_file), exist_ok=True)
                    shutil.copy2(staging_file, real_file, follow_symlinks=True)
                patch_html = f"<p class='added'><strong>Added:</strong> {rel_path}</p>"
                change_desc = {'type': 'Added', 'path': rel_path}

            elif ctype == 'M':
                if not dry_run:
                    if os.path.exists(real_file): shutil.copy2(real_file, backup_file)
                    shutil.copy2(staging_file, real_file)
                raw_patch = diff.diff.decode('utf-8', errors='ignore')
                patch_html = highlight(raw_patch, DiffLexer(), formatter)
                change_desc = {'type': 'Modified', 'path': rel_path}

            elif ctype == 'D':
                if not dry_run and os.path.exists(real_file):
                    shutil.copy2(real_file, backup_file)
                    os.remove(real_file)
                patch_html = f"<p class='deleted'><strong>Deleted:</strong> {rel_path}</p>"
                change_desc = {'type': 'Deleted', 'path': rel_path}

            elif ctype == 'R':
                old = diff.a_path; new = diff.b_path
                old_real = os.path.join(real_path, old)
                new_real = os.path.join(real_path, new)
                if not dry_run and os.path.exists(old_real):
                    shutil.copy2(old_real, backup_file)
                    os.makedirs(os.path.dirname(new_real), exist_ok=True)
                    os.rename(old_real, new_real)
                patch_html = f"<p class='renamed'><strong>Renamed:</strong> {old} → {new}</p>"
                change_desc = {'type': 'Renamed', 'path': f"{old} → {new}"}

            else:
                patch_html = f"<p><strong>Unknown change:</strong> {rel_path}</p>"
                change_desc = {'type': 'Unknown', 'path': rel_path}

            committer_changes[author].append({
                'sha': commit.hexsha,
                'author': commit.author.name,
                'message': commit.message.strip(),
                'html': patch_html
            })
            all_changes.append(change_desc)

    # Send per-committer emails
    for author, patches in committer_changes.items():
        subject = f"{subject_prefix}Release Summary: {len(patches)} change(s) applied"
        html_body = COMMITTER_TEMPLATE.render(style=style_defs, patches=patches)
        send_email_stub(author, subject, html_body)

    # Send summary to release manager (no diffs)
    manager_subject = f"{subject_prefix}Release Manager: {len(all_changes)} total change(s) applied"
    manager_body = MANAGER_TEMPLATE.render(changes=all_changes)
    send_email_stub(RELEASE_MANAGER_EMAIL, manager_subject, manager_body)

# -----------------------------------------------------------------------------
# CLI argument parsing
# -----------------------------------------------------------------------------
def parse_args():
    import argparse
    parser = argparse.ArgumentParser(
        description="Release tool: pull remote, apply to real filesystem, backup & notify."
    )
    parser.add_argument("--repo-path", default="staging", help="Path to staging repo")
    parser.add_argument("--real-path", default="real", help="Path to real filesystem")
    parser.add_argument("--backup-path", default="backup", help="Path for backups")
    parser.add_argument("--branch", default="main", help="Branch to release")
    parser.add_argument("--dry-run", action="store_true", help="Simulate release without applying changes")
    return parser.parse_args()

if __name__ == '__main__':
    logging.basicConfig(
        level=logging.INFO,
        format='%(asctime)s [%(levelname)s] %(message)s',
        datefmt='%Y-%m-%d %H:%M:%S'
    )
    args = parse_args()
    pre_release()
    apply_remote_commits(
        repo_path=args.repo_path,
        real_path=args.real_path,
        backup_path=args.backup_path,
        branch_name=args.branch,
        dry_run=args.dry_run
    )
    post_release()


```

## Execute Local and Remote G25
```python
import logging
import sys
import os
from fabric import task, Connection
from fabric.runners import Result as FabricResult # For specific Fabric result type if needed
from invoke import UnexpectedExit
from invoke.context import Context
from invoke.runners import Result as InvokeResult
from io import StringIO
import paramiko
from paramiko.pkey import PKey # Import PKey base class
from typing import Optional, Dict, Union, Tuple, List, Type

# Configure logging to show timestamps and log level on STDOUT.
# Consider adjusting level based on verbosity needs (e.g., logging.INFO)
logging.basicConfig(
    level=logging.DEBUG, # DEBUG can be verbose, INFO might be preferred
    format='[%(asctime)s] %(levelname)s: %(message)s',
    stream=sys.stdout
)
logger = logging.getLogger(__name__)

# Define a more specific Result type hint if needed
CommandResult = Union[InvokeResult, FabricResult]

def _log_command_output(result: CommandResult, hide_output: bool):
    """Helper function to log command stdout/stderr."""
    # Log output only if not hidden. DEBUG level can be verbose.
    # Consider logging only on failure or at INFO level if needed.
    if not hide_output:
        # Strip whitespace for cleaner logs, but be aware this modifies output slightly
        stdout_log = result.stdout.strip()
        stderr_log = result.stderr.strip()
        if stdout_log:
            logger.debug("Stdout:\n%s", stdout_log)
        if stderr_log:
            logger.debug("Stderr:\n%s", stderr_log)

def _load_private_key_from_string(key_string: str) -> PKey:
    """
    Attempts to load a private key from a string using various Paramiko key types.

    Args:
        key_string: The private key content as a string.

    Returns:
        A loaded Paramiko PKey object.

    Raises:
        ValueError: If the key string cannot be loaded as any supported key type.
    """
    key_buffer = StringIO(key_string)
    # List of Paramiko key classes to try
    key_types_to_try: List[Tuple[Type[PKey], str]] = [
        (paramiko.RSAKey, "RSA"),
        (paramiko.DSSKey, "DSS"),
        (paramiko.ECDSAKey, "ECDSA"),
        (paramiko.Ed25519Key, "Ed25519"),
    ]
    last_exception: Optional[Exception] = None

    for key_class, key_name in key_types_to_try:
        try:
            key_buffer.seek(0) # Reset buffer position for each attempt
            pkey = key_class.from_private_key(key_buffer)
            logger.info("Loaded private key as %s type from provided string.", key_name)
            return pkey
        except Exception as e:
            # Log specific failure but continue trying other types
            logger.debug("Failed to load key as %s type: %s", key_name, e)
            last_exception = e # Store the last exception encountered

    # If loop finishes without returning, loading failed
    logger.error("Unable to load private key from string after trying all supported types.")
    # Raise a generic error, potentially chaining the last specific exception
    raise ValueError("Invalid or unsupported private key format provided in string.") from last_exception


@task
def local_cmd(
    c: Context,
    command: str,
    warn: bool = False,
    hide: bool = False,
    cwd: Optional[str] = None,
    env: Optional[Dict[str, str]] = None,
    timeout: Optional[Union[int, float]] = None
) -> InvokeResult:
    """
    Execute a command string locally using Invoke's run().

    Parameters:
        c (invoke.context.Context): The Invoke context.
        command (str): The command string to execute locally.
        warn (bool): If True, do not raise UnexpectedExit on command failure. Defaults to False.
        hide (bool): If True, suppress command stdout/stderr from runner output. Defaults to False.
                     Logging behavior depends on logger configuration.
        cwd (Optional[str]): Working directory to execute the command in. Defaults to None.
        env (Optional[Dict[str, str]]): Environment variables for the command. Defaults to None.
        timeout (Optional[Union[int, float]]): Timeout (seconds) for command execution. Defaults to None (no timeout).

    Returns:
        invoke.runners.Result: An Invoke Result object containing exit code, stdout, stderr, etc.
    """
    logger.info("Preparing to execute local command: %s", command)
    try:
        result = c.run(
            command,
            warn=warn,
            hide=hide, # Controls runner output, not logging directly
            cwd=cwd,
            env=env,
            timeout=timeout,
            # pty=True might be needed for some interactive commands
        )
        if result.ok:
            logger.info("Local command succeeded (exit code %s)", result.return_code)
        else:
            # This path is usually hit only if warn=True
            logger.warning("Local command finished with exit code %s", result.return_code)

        _log_command_output(result, hide) # Log output based on hide flag
        return result

    except UnexpectedExit as ue:
        # This exception is raised only if warn=False and the command fails
        logger.error("Local command execution failed (exit code %s): %s", ue.result.return_code, command)
        _log_command_output(ue.result, hide) # Log output even on failure
        # No 'raise' here because warn=False is the default, run() raises it.
        # If we caught it here, we'd need to re-raise if not warn.
        # Let run() handle raising when warn=False. If warn=True, run() returns the result.
        # The original code re-raised if not warn, which is redundant if run() already did.
        # If warn=True, the original code returned ue.result, which is correct.
        # Let's simplify: run() handles the exception raising based on 'warn'.
        # This block might only be useful for *additional* logging before the exception propagates.
        # Reverting to original logic for safety:
        if not warn:
             raise # Re-raise if warn is False, as run() would have done
        return ue.result # Return result if warn is True

    except Exception as e:
        logger.exception("An unexpected error occurred while executing the local command '%s':", command)
        raise # Re-raise unexpected exceptions


@task
def remote_cmd(
    c: Context, # Fabric tasks still receive an Invoke Context
    command: str,
    host: str,
    user: Optional[str] = None,
    port: int = 22,
    key_input: Optional[str] = None,
    warn: bool = False,
    hide: bool = False,
    cwd: Optional[str] = None,
    env: Optional[Dict[str, str]] = None,
    connect_timeout: Optional[Union[int, float]] = 10, # Default connection timeout
    command_timeout: Optional[Union[int, float]] = None # Default command timeout (no limit)
) -> FabricResult:
    """
    Execute a command string on a remote host over SSH using Fabric's Connection.

    Parameters:
        c (invoke.context.Context): The Invoke context (required by @task, but not used internally for connection).
        command (str): The remote command string to execute.
        host (str): Remote host (hostname or IP address).
        user (Optional[str]): Username for SSH connection. If None, Fabric tries defaults (e.g., local username).
        port (int): SSH port. Defaults to 22.
        key_input (Optional[str]): Private key source. Can be:
            - A file path to the private key.
            - The private key content itself (as a multi-line string starting with '-----BEGIN...').
            - None: Fabric will attempt default discovery (e.g., SSH agent, ~/.ssh/config, common key files).
            **Security Warning:** Passing raw key strings can be insecure (shell history, process lists).
                                Prefer SSH agent or secure key files when possible.
        warn (bool): If True, do not raise UnexpectedExit on command failure. Defaults to False.
        hide (bool): If True, suppress command stdout/stderr from runner output. Defaults to False.
                     Logging behavior depends on logger configuration.
        cwd (Optional[str]): Remote working directory to execute the command in. Defaults to None (user's home dir).
        env (Optional[Dict[str, str]]): Environment variables for the remote command. Defaults to None.
        connect_timeout (Optional[Union[int, float]]): Timeout (seconds) for establishing the SSH connection. Defaults to 10.
        command_timeout (Optional[Union[int, float]]): Timeout (seconds) for the remote command execution. Defaults to None (no timeout).

    Returns:
        fabric.runners.Result: A Fabric Result object containing exit code, stdout, stderr, connection info, etc.

    Raises:
        ValueError: If host is not specified or key_input is invalid.
        paramiko.ssh_exception.AuthenticationException: On authentication failure.
        invoke.exceptions.UnexpectedExit: If command fails and warn=False.
        TimeoutError: If connection or command times out.
        Exception: For other unexpected errors during connection or execution.
    """
    if not host:
        raise ValueError("Remote host must be specified.")

    # Build connection keyword arguments for Fabric's Connection
    connection_kwargs: Dict[str, Union[str, PKey, List[str]]] = {}
    if key_input:
        key_input_stripped = key_input.strip()
        # Check if it looks like a key string
        if key_input_stripped.startswith("-----BEGIN"):
            logger.info("Key input appears to be a key string. Attempting to load...")
            # Security Note: Logging this is generally okay, but avoid logging the key itself.
            try:
                pkey_object = _load_private_key_from_string(key_input_stripped)
                connection_kwargs["pkey"] = pkey_object
                logger.info("Using provided key string for authentication.")
            except ValueError as e:
                logger.error("Failed to load private key from string: %s", e)
                raise # Re-raise the specific loading error
        else:
            # Assume it's a file path
            logger.info("Key input provided, assuming it's a file path: %s", key_input)
            # Expand user path (e.g., ~/.ssh/id_rsa)
            expanded_path = os.path.expanduser(key_input_stripped)
            if not os.path.isfile(expanded_path):
                raise ValueError(f"The provided key path does not exist or is not a file: {expanded_path}")
            # Fabric expects key_filename as a list
            connection_kwargs["key_filename"] = [expanded_path]
            logger.info("Using key file '%s' for authentication.", expanded_path)
    else:
        logger.info("No explicit key input provided. Fabric will attempt default discovery (agent, config, common files).")
        # Let Fabric handle default key discovery mechanisms if key_input is None

    # Note: The 'c' context object is not used here for connection parameters,
    # as all parameters are passed explicitly. It's present because @task requires it.

    conn_params = {
        'host': host,
        'user': user,
        'port': port,
        'connect_timeout': connect_timeout,
        'connect_kwargs': connection_kwargs,
        # Add 'forward_agent=True' if you want to use SSH agent forwarding
        # 'forward_agent': True,
    }

    logger.info("Attempting to connect to %s@%s:%s", user or 'default_user', host, port)

    try:
        # Use Connection as a context manager to ensure it's closed
        with Connection(**conn_params) as conn:
            logger.info("Connection established to %s. Executing remote command: %s", host, command)
            result = conn.run(
                command,
                warn=warn,
                hide=hide, # Controls runner output
                cwd=cwd,
                env=env,
                timeout=command_timeout,
                 # pty=True might be needed for some interactive commands
            )

            if result.ok:
                logger.info("Remote command succeeded on %s (exit code %s)", host, result.return_code)
            else:
                # This path is usually hit only if warn=True
                logger.warning("Remote command on %s finished with exit code %s", host, result.return_code)

            _log_command_output(result, hide) # Log output based on hide flag
            return result # Return the result object

    except UnexpectedExit as ue:
        # This exception is raised only if warn=False and the command fails
        logger.error("Remote command execution failed on %s (exit code %s): %s", host, ue.result.return_code, command)
        _log_command_output(ue.result, hide) # Log output even on failure
        # Let run() handle raising when warn=False. If warn=True, run() returns the result.
        # Reverting to original logic for safety:
        if not warn:
             raise # Re-raise if warn is False, as run() would have done
        return ue.result # Return result if warn is True

    except paramiko.ssh_exception.AuthenticationException as auth_e:
        logger.error("Authentication failed when connecting to %s: %s", host, auth_e)
        raise # Re-raise authentication errors

    except TimeoutError as t_e:
        # This can be raised by Connection() for connect_timeout or run() for command_timeout
        logger.error("A timeout occurred while interacting with %s: %s", host, t_e)
        raise # Re-raise timeout errors

    except Exception as e:
        # Catch other potential errors (e.g., network issues, SSH protocol errors)
        logger.exception("An unexpected error occurred while connecting to or executing command on host %s:", host)
        raise # Re-raise unexpected exceptions

# Example usage (if run as a script, requires Fabric/Invoke setup)
if __name__ == '__main__':
    # This block is for demonstration; typically, these tasks are run via the 'fab' command-line tool.
    # You would need a dummy context object to call these directly.
    print("This script defines Fabric tasks. Run them using the 'fab' command-line tool.")
    print("Example: fab local-cmd --command='echo hello'")
    print("Example: fab remote-cmd --host='your_host' --user='your_user' --command='uname -a' --key-input='~/.ssh/id_rsa'")

    # To make this runnable for basic testing (without full fab setup):
    # from invoke import MockContext
    # ctx = MockContext()
    # try:
    #     local_res = local_cmd(ctx, "echo 'Hello Local!'", hide=False)
    #     print(f"Local result OK: {local_res.ok}")
    #     # Need a real host/key setup for remote_cmd testing
    # except Exception as ex:
    #      print(f"An error occurred during direct call test: {ex}")

```


## Execute Local and Remote O4
```python
import logging
import sys
import os
from fabric import task, Connection
from invoke import UnexpectedExit
from io import StringIO
import paramiko

# Configure logging to show timestamps and log level on STDOUT.
logging.basicConfig(
    level=logging.DEBUG,
    format='[%(asctime)s] %(levelname)s: %(message)s',
    stream=sys.stdout
)
logger = logging.getLogger(__name__)

@task
def local_cmd(c, command, warn=False, hide=False, cwd=None, env=None, timeout=None):
    """
    Execute a command string locally using Fabric/Invoke.

    Parameters:
        c (Context): Fabric context.
        command (str): The command to execute locally.
        warn (bool): If True, do not raise an exception on command failure.
        hide (bool): Suppress command output.
        cwd (str): Working directory in which to execute the command.
        env (dict): Environment variables for the command.
        timeout (int or float): Timeout for the command execution.

    Returns:
        Result: An Invoke Result object.
    """
    logger.info("Preparing to execute local command: %s", command)
    try:
        result = c.run(
            command,
            warn=warn,
            hide=hide,
            cwd=cwd,
            env=env,
            timeout=timeout
        )
        if result.ok:
            logger.info("Local command succeeded (exit code %s)", result.return_code)
        else:
            logger.warning("Local command finished with exit code %s", result.return_code)
        if not hide:
            logger.debug("Stdout: %s", result.stdout.strip())
            logger.debug("Stderr: %s", result.stderr.strip())
        return result
    except UnexpectedExit as ue:
        logger.error("Local command execution failed (unexpected exit): %s", ue)
        if not warn:
            raise
        return ue.result
    except Exception as e:
        logger.exception("An error occurred while executing the local command:")
        raise

@task
def remote_cmd(c, command, host, user=None, port=22, key=None, warn=False,
               hide=False, cwd=None, env=None, timeout=None):
    """
    Execute a command string on a remote host over SSH using Fabric's Connection.

    Parameters:
        c (Context): Fabric context.
        command (str): The remote command to execute.
        host (str): Remote host (hostname or IP).
        user (str): Username for SSH connection.
        port (int): SSH port (default 22).
        key (str): Either a file path to the private key or the private key string itself.
        warn (bool): If True, do not raise an exception on failure.
        hide (bool): Suppress command output.
        cwd (str): Remote working directory.
        env (dict): Environment variables for the command.
        timeout (int or float): Command and connection timeout in seconds.

    Returns:
        Result: A Fabric Result object containing command output and status.

    Example usage:
        fab remote-cmd --command="uname -a" --host="remote.example.com" --user="deploy" --key="-----BEGIN RSA PRIVATE KEY-----
        ..."
    """
    if not host:
        raise ValueError("Remote host must be specified.")

    # Build connection kwargs.
    connection_kwargs = {}
    if key:
        key = key.strip()
        # If the key begins with the private key header, assume it's a key string.
        if key.startswith("-----BEGIN"):
            logger.info("Private key detected as string. Attempting to load key from provided string.")
            key_buffer = StringIO(key)
            pkey = None
            try:
                pkey = paramiko.RSAKey.from_private_key(key_buffer)
                logger.info("Using RSA private key from provided string for authentication.")
            except Exception as e_rsa:
                logger.warning("Failed to load RSA key: %s", e_rsa)
                key_buffer.seek(0)
                try:
                    pkey = paramiko.DSSKey.from_private_key(key_buffer)
                    logger.info("Using DSS private key from provided string for authentication.")
                except Exception as e_dss:
                    logger.warning("Failed to load DSS key: %s", e_dss)
                    key_buffer.seek(0)
                    try:
                        pkey = paramiko.ECDSAKey.from_private_key(key_buffer)
                        logger.info("Using ECDSA private key from provided string for authentication.")
                    except Exception as e_ecdsa:
                        logger.warning("Failed to load ECDSA key: %s", e_ecdsa)
                        key_buffer.seek(0)
                        try:
                            pkey = paramiko.Ed25519Key.from_private_key(key_buffer)
                            logger.info("Using Ed25519 private key from provided string for authentication.")
                        except Exception as e_ed25519:
                            logger.exception("Unable to load private key from provided string.")
                            raise e_ed25519
            connection_kwargs["pkey"] = pkey
        else:
            # Otherwise, assume `key` is a file path.
            if not os.path.isfile(key):
                raise ValueError("The provided key value is not a valid file path: " + key)
            connection_kwargs["key_filename"] = key

    # Create the SSH Connection object with optional connect_timeout.
    conn = Connection(
        host=host,
        user=user,
        port=port,
        connect_timeout=timeout if timeout else None,
        connect_kwargs=connection_kwargs
    )
    logger.info("Connecting to remote host %s as %s on port %s",
                host, user if user else 'default user', port)
    try:
        logger.info("Executing remote command on %s: %s", host, command)
        result = conn.run(
            command,
            warn=warn,
            hide=hide,
            cwd=cwd,
            env=env,
            timeout=timeout
        )
        if result.ok:
            logger.info("Remote command executed successfully on %s (exit code %s)", host, result.return_code)
        else:
            logger.warning("Remote command on %s finished with exit code %s", host, result.return_code)
        if not hide:
            logger.debug("Remote stdout: %s", result.stdout.strip())
            logger.debug("Remote stderr: %s", result.stderr.strip())
        return result
    except UnexpectedExit as ue:
        logger.error("Remote command execution failed on host %s (unexpected exit): %s", host, ue)
        if not warn:
            raise
        return ue.result
    except Exception as e:
        logger.exception("An unexpected error occurred while executing remote command on host %s:", host)
        raise

```

## Execute Local and Remote general
```python
import time
import logging
from invoke import task, Context, UnexpectedExit
from fabric import Connection, Config
from paramiko.ssh_exception import SSHException


# Setup logging
logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s [%(levelname)s] %(message)s",
    handlers=[logging.StreamHandler()]
)

def execute_local(
    command: str,
    env: dict = None,
    warn: bool = False,
    hide_output: bool = False,
    shell: str = "/bin/bash",
    verbose: bool = True
):
    """
    Execute a command on the local machine.
    """
    ctx = Context()
    start_time = time.time()

    if verbose:
        logging.info(f"Executing local command: {command}")

    try:
        result = ctx.run(
            command,
            env=env,
            warn=warn,
            hide=hide_output,
            shell=shell,
            pty=True
        )
        elapsed = time.time() - start_time

        if verbose:
            logging.info(f"Command finished in {elapsed:.2f} seconds")
            if not hide_output:
                logging.info(f"STDOUT:\n{result.stdout}")
                if result.stderr:
                    logging.warning(f"STDERR:\n{result.stderr}")

        return result

    except UnexpectedExit as e:
        logging.error(f"Command failed with status {e.result.exited}")
        if not warn:
            raise
        return e.result


def execute_remote(
    host: str,
    command: str,
    user: str = None,
    port: int = 22,
    connect_kwargs: dict = None,
    env: dict = None,
    warn: bool = False,
    hide_output: bool = False,
    shell: str = "/bin/bash",
    verbose: bool = True,
    ssh_config_path: str = None
):
    """
    Execute a command on a remote host via SSH using Fabric.
    """
    start_time = time.time()

    if verbose:
        logging.info(f"Connecting to {host}...")

    # SSH config if provided
    fabric_config = Config(overrides={})
    if ssh_config_path:
        fabric_config = Config(runtime_ssh_path=ssh_config_path)

    try:
        conn = Connection(
            host=host,
            user=user,
            port=port,
            connect_kwargs=connect_kwargs or {},
            config=fabric_config
        )

        if verbose:
            logging.info(f"Executing remote command: {command}")

        result = conn.run(
            command,
            env=env,
            warn=warn,
            hide=hide_output,
            shell=shell,
            pty=True
        )
        elapsed = time.time() - start_time

        if verbose:
            logging.info(f"Remote command finished in {elapsed:.2f} seconds")
            if not hide_output:
                logging.info(f"STDOUT:\n{result.stdout}")
                if result.stderr:
                    logging.warning(f"STDERR:\n{result.stderr}")

        return result

    except (UnexpectedExit, SSHException) as e:
        logging.error(f"Remote command failed: {e}")
        if not warn:
            raise
        return e.result if hasattr(e, 'result') else None

```

## 4O Repo Classes
```python
from git import Repo, Diff
from typing import List, Optional
import os

class GitDiff:
    """Represents a single diff entry between commits or working tree."""
    def __init__(self, diff: Diff):
        self.a_path = diff.a_path
        self.b_path = diff.b_path
        self.change_type = diff.change_type  # 'A', 'M', 'D', etc.
        self.diff = diff.diff.decode('utf-8', errors='ignore') if isinstance(diff.diff, bytes) else diff.diff

    def __repr__(self):
        return f"<GitDiff {self.change_type}: {self.a_path} -> {self.b_path}>"

class GitDiffCollection:
    """Holds a collection of GitDiff objects."""
    def __init__(self, diffs: List[Diff]):
        self.diffs = [GitDiff(d) for d in diffs]

    def filter_by_change_type(self, change_type: str) -> List[GitDiff]:
        return [d for d in self.diffs if d.change_type == change_type]

    def __len__(self):
        return len(self.diffs)

    def __iter__(self):
        return iter(self.diffs)

    def __repr__(self):
        return f"<GitDiffCollection with {len(self.diffs)} diffs>"

class GitRepoInfo:
    """Encapsulates a Git repository and provides diff inspection."""
    def __init__(self, repo_path: str):
        if not os.path.exists(repo_path):
            raise FileNotFoundError(f"Path {repo_path} does not exist.")
        self.repo = Repo(repo_path)
        if self.repo.bare:
            raise ValueError(f"The repository at {repo_path} is bare.")

    def get_diff_between_commits(self, commit_sha1: str, commit_sha2: str) -> GitDiffCollection:
        """Get diffs between two commits."""
        commit1 = self.repo.commit(commit_sha1)
        commit2 = self.repo.commit(commit_sha2)
        diffs = commit1.diff(commit2, create_patch=True)
        return GitDiffCollection(diffs)

    def get_uncommitted_diffs(self) -> GitDiffCollection:
        """Get diffs between working directory and index (unstaged changes)."""
        diffs = self.repo.index.diff(None, create_patch=True)
        return GitDiffCollection(diffs)

    def get_staged_diffs(self) -> GitDiffCollection:
        """Get diffs between index and HEAD (staged changes)."""
        diffs = self.repo.index.diff('HEAD', create_patch=True)
        return GitDiffCollection(diffs)

    def get_repo_summary(self) -> str:
        return f"Repo: {self.repo.working_dir}, Active Branch: {self.repo.active_branch.name}, Latest Commit: {self.repo.head.commit.hexsha}"

    def __repr__(self):
        return f"<GitRepoInfo at {self.repo.working_dir}>"

```

Example Usage
```python
if __name__ == "__main__":
    repo_path = '/path/to/your/repo'
    git_repo = GitRepoInfo(repo_path)

    print(git_repo.get_repo_summary())

    # Get diffs between two commits
    diffs = git_repo.get_diff_between_commits('HEAD~1', 'HEAD')
    for diff in diffs:
        print(diff)

    # Get uncommitted changes
    print("\nUncommitted changes:")
    for diff in git_repo.get_uncommitted_diffs():
        print(diff)

    # Get staged changes
    print("\nStaged changes:")
    for diff in git_repo.get_staged_diffs():
        print(diff)

```

## GK Repo Classes
```python
from typing import List, Optional, Dict
import git
from git import Repo, Diff, Commit
from datetime import datetime

class GitRepository:
    """Class to hold information about a Git repository"""
    
    def __init__(self, path: str):
        """Initialize repository information
        
        Args:
            path (str): Path to the git repository
        """
        try:
            self._repo = Repo(path)
            self.path = path
            self.is_valid = True
        except git.exc.InvalidGitRepositoryError:
            self.is_valid = False
            raise ValueError(f"Invalid git repository at path: {path}")

    @property
    def name(self) -> str:
        """Get repository name (based on directory name)"""
        return self.path.split('/')[-1]

    @property
    def active_branch(self) -> str:
        """Get current active branch name"""
        return self._repo.active_branch.name if not self._repo.bare else "N/A"

    @property
    def is_dirty(self) -> bool:
        """Check if repository has uncommitted changes"""
        return self._repo.is_dirty()

    @property
    def remote_urls(self) -> Dict[str, str]:
        """Get dictionary of remote names and their URLs"""
        return {remote.name: remote.url for remote in self._repo.remotes}

    @property
    def last_commit(self) -> Optional[Commit]:
        """Get the most recent commit"""
        try:
            return self._repo.head.commit
        except ValueError:
            return None

    def get_commit_count(self) -> int:
        """Get total number of commits in current branch"""
        try:
            return len(list(self._repo.iter_commits()))
        except git.exc.GitCommandError:
            return 0

    def __str__(self) -> str:
        return (f"Repository: {self.name}\n"
                f"Path: {self.path}\n"
                f"Active Branch: {self.active_branch}\n"
                f"Dirty: {self.is_dirty}")


class GitDiff:
    """Class to hold information about a single diff"""
    
    def __init__(self, diff: Diff, commit: Commit):
        """Initialize diff information
        
        Args:
            diff (Diff): GitPython Diff object
            commit (Commit): Associated commit object
        """
        self._diff = diff
        self._commit = commit
        
        # File paths
        self.a_path: Optional[str] = diff.a_path
        self.b_path: Optional[str] = diff.b_path
        
        # Change type (A=added, D=deleted, R=renamed, M=modified)
        self.change_type: str = diff.change_type
        
        # Diff content
        self.diff_text: Optional[str] = diff.diff.decode('utf-8') if diff.diff else None
        
        # Commit information
        self.commit_hash: str = commit.hexsha
        self.commit_message: str = commit.message.strip()
        self.commit_date: datetime = datetime.fromtimestamp(commit.committed_date)
        
        # File status
        self.is_new_file: bool = diff.new_file
        self.is_deleted_file: bool = diff.deleted_file
        self.is_renamed: bool = diff.renamed

    @property
    def file_extension(self) -> Optional[str]:
        """Get file extension of the changed file"""
        path = self.b_path or self.a_path
        if path and '.' in path:
            return path.split('.')[-1]
        return None

    @property
    def lines_changed(self) -> tuple[int, int]:
        """Get number of lines added and removed (additions, deletions)"""
        if not self.diff_text:
            return 0, 0
        
        additions = len([line for line in self.diff_text.split('\n') if line.startswith('+')])
        deletions = len([line for line in self.diff_text.split('\n') if line.startswith('-')])
        return additions, deletions

    def __str__(self) -> str:
        return (f"Diff for {self.a_path or self.b_path}\n"
                f"Change Type: {self.change_type}\n"
                f"Commit: {self.commit_hash[:8]}\n"
                f"Date: {self.commit_date}")


class DiffCollection:
    """Class to manage a collection of diff objects"""
    
    def __init__(self):
        self._diffs: List[GitDiff] = []
        self._by_file: Dict[str, List[GitDiff]] = {}
        self._by_commit: Dict[str, List[GitDiff]] = {}

    def add_diff(self, diff: GitDiff) -> None:
        """Add a diff object to the collection
        
        Args:
            diff (GitDiff): Diff object to add
        """
        self._diffs.append(diff)
        
        # Index by file path
        file_path = diff.b_path or diff.a_path
        if file_path:
            if file_path not in self._by_file:
                self._by_file[file_path] = []
            self._by_file[file_path].append(diff)
        
        # Index by commit
        if diff.commit_hash not in self._by_commit:
            self._by_commit[diff.commit_hash] = []
        self._by_commit[diff.commit_hash].append(diff)

    def get_diffs_for_file(self, file_path: str) -> List[GitDiff]:
        """Get all diffs affecting a specific file
        
        Args:
            file_path (str): Path to the file
            
        Returns:
            List[GitDiff]: List of diffs affecting the file
        """
        return self._by_file.get(file_path, [])

    def get_diffs_for_commit(self, commit_hash: str) -> List[GitDiff]:
        """Get all diffs for a specific commit
        
        Args:
            commit_hash (str): Commit hash
            
        Returns:
            List[GitDiff]: List of diffs in the commit
        """
        return self._by_commit.get(commit_hash, [])

    def get_diffs_by_change_type(self, change_type: str) -> List[GitDiff]:
        """Get all diffs of a specific change type
        
        Args:
            change_type (str): Type of change (A, D, R, M)
            
        Returns:
            List[GitDiff]: List of matching diffs
        """
        return [diff for diff in self._diffs if diff.change_type == change_type]

    @property
    def total_changes(self) -> int:
        """Get total number of diffs in collection"""
        return len(self._diffs)

    @property
    def affected_files(self) -> set[str]:
        """Get set of all affected file paths"""
        return set(self._by_file.keys())

    def __iter__(self):
        """Make collection iterable"""
        return iter(self._diffs)

    def __len__(self) -> int:
        """Get length of collection"""
        return len(self._diffs)


# Example usage:
if __name__ == "__main__":
    try:
        # Initialize repository
        repo = GitRepository("/path/to/your/repo")
        print(repo)
        print("\nRemote URLs:", repo.remote_urls)
        print(f"Total commits: {repo.get_commit_count()}")
        
        # Create diff collection
        diff_collection = DiffCollection()
        
        # Get diffs between HEAD and previous commit
        if repo.last_commit and repo.last_commit.parents:
            commit = repo.last_commit
            diffs = commit.diff(commit.parents[0])
            
            # Add diffs to collection
            for diff in diffs:
                git_diff = GitDiff(diff, commit)
                diff_collection.add_diff(git_diff)
        
        # Print information about diffs
        print(f"\nTotal changes: {diff_collection.total_changes}")
        print(f"Affected files: {len(diff_collection.affected_files)}")
        
        # Print information about modified files
        modified_diffs = diff_collection.get_diffs_by_change_type('M')
        for diff in modified_diffs:
            additions, deletions = diff.lines_changed
            print(f"\n{diff}")
            print(f"Lines changed: +{additions}/-{deletions}")
            
    except ValueError as e:
        print(f"Error: {e}")


```
This implementation provides three main classes:

GitRepository:
Manages repository-level information
Provides access to repository state, branches, commits, and remotes
Includes validation and error handling
GitDiff:
Wraps a single GitPython Diff object
Provides easy access to diff properties and statistics
Includes information about the associated commit
Calculates line changes and file metadata
DiffCollection:
Manages a collection of GitDiff objects
Provides indexing by file path and commit
Offers filtering and querying capabilities
Implements iterable interface
Key features of this implementation:

Type hints for better code documentation and IDE support
Proper error handling for invalid repositories
Efficient indexing of diffs by file and commit
Convenient methods for querying and analyzing diffs
Properties for commonly needed information
String representations for easy printing/logging
To use this code, you'll need to:

Install GitPython: pip install gitpython
Have a valid Git repository to work with
Modify the example usage path to point to your repository
The example usage demonstrates how to:

Initialize a repository
Access repository information
Collect diffs between commits
Analyze and query the diff collection

## Cl37 Repo Classes
```python
from git import Repo
from git.diff import DiffIndex
from typing import List, Dict, Optional, Union
import os

class GitRepo:
    """Class to hold information about a Git repository."""
    
    def __init__(self, repo_path: str):
        """Initialize with path to a git repository."""
        self.path = os.path.abspath(repo_path)
        self.repo = Repo(self.path)
        
    @property
    def is_dirty(self) -> bool:
        """Check if repository has uncommitted changes."""
        return self.repo.is_dirty()
    
    @property
    def active_branch(self) -> str:
        """Get the name of the current active branch."""
        return self.repo.active_branch.name
    
    def get_commits(self, max_count: int = 10) -> List[Dict]:
        """Get recent commits in the repository."""
        commits = []
        for commit in self.repo.iter_commits(max_count=max_count):
            commits.append({
                'hash': commit.hexsha,
                'author': f"{commit.author.name} <{commit.author.email}>",
                'date': commit.authored_datetime,
                'message': commit.message.strip()
            })
        return commits
    
    def get_diff(self, commit_hash: Optional[str] = None) -> 'GitDiff':
        """Get diff for a specific commit or working directory."""
        if commit_hash:
            commit = self.repo.commit(commit_hash)
            diff_index = commit.parents[0].diff(commit) if commit.parents else commit.diff(Repo.NULL_TREE)
        else:
            # Get diff between working directory and HEAD
            diff_index = self.repo.head.commit.diff(None)
        
        return GitDiff(diff_index)


class GitDiff:
    """Class to hold information about a Git diff."""
    
    def __init__(self, diff_index: DiffIndex):
        """Initialize with a DiffIndex object from GitPython."""
        self.diff_index = diff_index
    
    @property
    def file_count(self) -> int:
        """Get number of files changed in this diff."""
        return len(self.diff_index)
    
    def get_stats(self) -> Dict[str, Dict[str, int]]:
        """Get statistics about the changes in this diff."""
        stats = {}
        for diff in self.diff_index:
            path = diff.a_path if diff.a_path else diff.b_path
            stats[path] = {
                'insertions': 0,
                'deletions': 0,
                'is_binary': diff.binary,
                'is_new': diff.new_file,
                'is_deleted': diff.deleted_file,
                'is_renamed': diff.renamed
            }
            
            # Count insertions and deletions for text files
            if not diff.binary and not diff.deleted_file and not diff.new_file:
                for line in diff.diff.decode('utf-8').split('\n'):
                    if line.startswith('+') and not line.startswith('+++'):
                        stats[path]['insertions'] += 1
                    elif line.startswith('-') and not line.startswith('---'):
                        stats[path]['deletions'] += 1
        
        return stats


class GitDiffCollection:
    """Class to manage a collection of GitDiff objects."""
    
    def __init__(self):
        """Initialize an empty GitDiffCollection."""
        self.diffs: List[GitDiff] = []
        self.metadata: Dict[str, Dict] = {}
    
    def add_diff(self, diff: GitDiff, metadata: Optional[Dict] = None) -> None:
        """Add a GitDiff to the collection with optional metadata."""
        diff_id = str(len(self.diffs))
        self.diffs.append(diff)
        self.metadata[diff_id] = metadata or {}
    
    def get_diff(self, index: int) -> Optional[GitDiff]:
        """Get a GitDiff from the collection by index."""
        if 0 <= index < len(self.diffs):
            return self.diffs[index]
        return None
    
    @property
    def total_files_changed(self) -> int:
        """Get total number of files changed across all diffs."""
        file_set = set()
        for diff in self.diffs:
            for item in diff.diff_index:
                if item.a_path:
                    file_set.add(item.a_path)
                if item.b_path and item.b_path != item.a_path:
                    file_set.add(item.b_path)
        return len(file_set)
    
    def get_summary(self) -> Dict:
        """Get a summary of all diffs in the collection."""
        total_insertions = 0
        total_deletions = 0
        file_changes = {}
        
        for diff in self.diffs:
            stats = diff.get_stats()
            for file_path, file_stats in stats.items():
                insertions = file_stats.get('insertions', 0)
                deletions = file_stats.get('deletions', 0)
                
                total_insertions += insertions
                total_deletions += deletions
                
                if file_path not in file_changes:
                    file_changes[file_path] = file_stats
                else:
                    file_changes[file_path]['insertions'] += insertions
                    file_changes[file_path]['deletions'] += deletions
        
        return {
            'total_diffs': len(self.diffs),
            'total_files': self.total_files_changed,
            'total_insertions': total_insertions,
            'total_deletions': total_deletions,
            'file_changes': file_changes
        }
    

```

<!-- Content from bash_examples.md -->

## Find ex1
```bash
grep -Er --include=\*.{sh,pl,py} '\b(nbk|nbs|zk|zs)[a-zA-Z0-9]{5}\b' /path/to/search
```
```bash
find /path/to/search -type f \( -name "*.sh" -o -name "*.pl" -o -name "*.py" \) -exec sed -i 's/\b(nbk|nbs|zk|zs)[a-zA-Z0-9]{5}\b/        /g' {} +

```

## Syntax Check AF
```bash
#!/bin/bash

# Script to validate authorized_keys files
# Checks syntax for from=, command=, and SSH key entries
# Supports ? and * wildcards in from= patterns
# Supports multiple comma-separated patterns in from=

if [ $# -ne 1 ]; then
    echo "Usage: $0 <authorized_keys_file>"
    exit 1
fi

INPUT_FILE="$1"

# Check if file exists
if [ ! -f "$INPUT_FILE" ]; then
    echo "Error: File '$INPUT_FILE' not found"
    exit 1
fi

# Initialize error counter
ERROR_COUNT=0
LINE_NUMBER=0

# Regular expressions for validation
# Valid SSH key types (simplified for common types)
KEY_TYPE_REGEX="(ssh-rsa|ssh-dss|ecdsa-sha2-nistp[0-9]+|ssh-ed25519)"

# Valid base64 key pattern (simplified)
BASE64_REGEX="[A-Za-z0-9+/=]+"

# Function to validate a single from pattern
validate_single_from_pattern() {
    local pattern="$1"
    
    # Check for valid characters (allowing * and ? wildcards)
    if echo "$pattern" | grep -qE '[^A-Za-z0-9.:*?\- ]'; then
        return 1
    fi
    return 0
}

# Function to validate from= patterns (handles multiple comma-separated patterns)
validate_from_pattern() {
    local patterns="$1"
    local valid=true
    
    # Remove quotes if present
    patterns=$(echo "$patterns" | sed 's/^"//;s/"$//')
    
    # Split patterns by comma and validate each
    IFS=',' read -ra pattern_array <<< "$patterns"
    for pattern in "${pattern_array[@]}"; do
        # Trim whitespace
        pattern=$(echo "$pattern" | sed 's/^[[:space:]]*//;s/[[:space:]]*$//')
        
        if [ -z "$pattern" ]; then
            echo "Empty pattern found in from= list"
            valid=false
            continue
        fi
        
        if ! validate_single_from_pattern "$pattern"; then
            echo "Invalid from= pattern: '$pattern'"
            valid=false
        fi
    done
    
    if $valid; then
        return 0
    else
        return 1
    fi
}

# Function to validate command= pattern
validate_command() {
    local command="$1"
    # Remove quotes if present
    command=$(echo "$command" | sed 's/^"//;s/"$//')
    
    # Check for empty command
    if [ -z "$command" ]; then
        return 1
    fi
    return 0
}

# Process file line by line
while IFS= read -r line || [ -n "$line" ]; do
    ((LINE_NUMBER++))
    
    # Skip empty lines and comments
    if [ -z "$line" ] || [[ "$line" =~ ^[[:space:]]*# ]]; then
        continue
    fi

    # Initialize flags for required components
    has_from=false
    has_command=false
    has_key=false
    line_valid=true

    # Check if line contains from=
    if [[ "$line" =~ from= ]]; then
        # Extract from pattern (handles quoted and unquoted values)
        from_pattern=$(echo "$line" | sed -n 's/.*from=\("\([^"]*\)"\|\([^",][^,]*\)\).*/\2\3/p')
        if [ -n "$from_pattern" ]; then
            if ! validate_from_pattern "$from_pattern"; then
                echo "Line $LINE_NUMBER: Invalid from= pattern(s)"
                line_valid=false
            else
                has_from=true
            fi
        else
            echo "Line $LINE_NUMBER: Empty from= pattern"
            line_valid=false
        fi
    else
        echo "Line $LINE_NUMBER: Missing required from= option"
        line_valid=false
    fi

    # Check if line contains command=
    if [[ "$line" =~ command= ]]; then
        # Extract command (handles quoted and unquoted values)
        command_value=$(echo "$line" | sed -n 's/.*command=\("\([^"]*\)"\|\([^",][^,]*\)\).*/\2\3/p')
        if [ -n "$command_value" ]; then
            if ! validate_command "$command_value"; then
                echo "Line $LINE_NUMBER: Invalid command= value: '$command_value'"
                line_valid=false
            else
                has_command=true
            fi
        else
            echo "Line $LINE_NUMBER: Empty command= value"
            line_valid=false
        fi
    else
        echo "Line $LINE_NUMBER: Missing required command= option"
        line_valid=false
    fi

    # Check for valid SSH key
    if [[ "$line" =~ ^[[:space:]]*(from=.*)?[[:space:]]*(command=.*)?[[:space:]]*(${KEY_TYPE_REGEX})[[:space:]]+(${BASE64_REGEX}) ]]; then
        key_type="${BASH_REMATCH[3]}"
        key_value="${BASH_REMATCH[4]}"
        
        # Basic key validation
        if [ -n "$key_type" ] && [ -n "$key_value" ]; then
            has_key=true
        else
            echo "Line $LINE_NUMBER: Invalid SSH key format"
            line_valid=false
        fi
    else
        echo "Line $LINE_NUMBER: Missing or invalid SSH key"
        line_valid=false
    fi

    # Check if all required components are present
    if ! $has_from || ! $has_command || ! $has_key || ! $line_valid; then
        ((ERROR_COUNT++))
    fi

done < "$INPUT_FILE"

# Print summary
echo "----------------------------------------"
echo "Validation complete for: $INPUT_FILE"
echo "Total lines processed: $LINE_NUMBER"
echo "Lines with errors: $ERROR_COUNT"

if [ $ERROR_COUNT -eq 0 ]; then
    echo "All entries appear to be valid"
    exit 0
else
    echo "Found $ERROR_COUNT invalid entries"
    exit 1
fi
```

## Aliases
- Change owner mass
```bash
find . -maxdepth 1 -type d | awk -F/ '{print tolower($NF)}' | grep -E '^(zk|nbk)' | while read -r dir; do username=$(echo "$dir" | cut -c1-7); echo "chown $username \"$dir\""; done

```

## Keep alive aliases
```bash
alias keepalive='while true; do sleep 60; done'

alias keepalive='echo "Keeping terminal alive... Press Ctrl+C to stop."; while true; do date; sleep 60; done'

keepalive() {
    local interval=${1:-60}
    echo "Keeping terminal alive with $interval second intervals. Press Ctrl+C to stop."
    while true; do 
        echo "[Alive at $(date)]"
        sleep "$interval"
    done
}

alias keepalive='while true; do ping -c 1 127.0.0.1 > /dev/null; sleep 60; done'

keepalive() {
    local interval=${1:-60}
    echo "Terminal Keep-Alive Started:"
    echo "- Interval: $interval seconds"
    echo "- Host: $(hostname)"
    echo "- User: $USER"
    
    trap 'echo "Keep-alive stopped."; exit 0' SIGINT
    
    while true; do 
        printf "[%s] System load: %s\n" "$(date '+%Y-%m-%d %H:%M:%S')" "$(uptime)"
        sleep "$interval"
    done
}

# recommended
# Add to ~/.bashrc or ~/.zshrc
keepalive() {
    local interval=${1:-60}
    echo "🔒 Terminal Keep-Alive Active (Ctrl+C to stop)"
    echo "Interval: $interval seconds"
    
    trap 'echo "Keep-alive stopped."; exit 0' SIGINT
    
    while true; do 
        echo "[$(date '+%H:%M:%S')] Keeping session alive..."
        sleep "$interval"
    done
}

# No-op alts
# Super lightweight
alias keepalive='tail -f /dev/null'

# Another minimal option
alias keepalive='read -p "Press Enter to keep alive..." dummy'
```

## Bash Logging Library
```bash
#!/bin/bash

# logging.sh - A comprehensive bash logging library
#
# Features:
# - Multiple log levels (DEBUG, INFO, WARNING, ERROR, CRITICAL)
# - Color-coded console output
# - File logging with rotation
# - Configurable log format
# - Timestamp support
# - Log level filtering
# - Configurable output to stderr/stdout and file logging
#
# Usage:
#   source logging.sh
#   log_init [config_file]
#   log_info "This is an info message"
#   log_error "This is an error message"
#
# Configuration file format (optional):
#   LOG_LEVEL=INFO
#   LOG_FILE=/var/log/myapp.log
#   LOG_MAX_SIZE=1048576  # 1MB
#   LOG_BACKUPS=5
#   LOG_FORMAT="[%TIMESTAMP%] [%LEVEL%] %MESSAGE%"
#   LOG_TO_STDERR=1       # 1 for stderr, 0 for no stderr
#   LOG_TO_STDOUT=0       # 1 for stdout, 0 for no stdout
#   LOG_TO_FILE=1         # 1 for file logging, 0 for no file logging
#
# Environment variables (override config file):
#   LOG_LEVEL        - Set log level (DEBUG, INFO, WARNING, ERROR, CRITICAL)
#   LOG_FILE         - Set log file path
#   LOG_MAX_SIZE     - Maximum log file size in bytes
#   LOG_BACKUPS      - Number of backup log files to keep
#   LOG_FORMAT       - Log message format
#   LOG_TO_STDERR    - Enable/disable stderr output (1/0)
#   LOG_TO_STDOUT    - Enable/disable stdout output (1/0)
#   LOG_TO_FILE      - Enable/disable file logging (1/0)
#
# Author: [Your Name]
# Version: 1.1.0
# License: MIT

# Default configuration
declare -r LOG_LEVELS=("DEBUG" "INFO" "WARNING" "ERROR" "CRITICAL")
declare -r LOG_COLORS=("\033[0;36m" "\033[0;32m" "\033[0;33m" "\033[0;31m" "\033[0;35m")
declare -r RESET_COLOR="\033[0m"
declare -i LOG_LEVEL_NUM=1  # Default to INFO (0=DEBUG, 1=INFO, 2=WARNING, 3=ERROR, 4=CRITICAL)
declare LOG_FILE="${LOG_FILE:-/var/log/bash.log}"
declare -i LOG_MAX_SIZE=${LOG_MAX_SIZE:-1048576}  # 1MB default
declare -i LOG_BACKUPS=${LOG_BACKUPS:-5}
declare LOG_FORMAT="${LOG_FORMAT:-[%TIMESTAMP%] [%LEVEL%] %MESSAGE%}"
declare -i LOG_TO_FILE=${LOG_TO_FILE:-1}
declare -i LOG_TO_STDERR=${LOG_TO_STDERR:-1}  # Default to stderr
declare -i LOG_TO_STDOUT=${LOG_TO_STDOUT:-0}  # Default stdout off

# Internal variables
declare -i _INITIALIZED=0
declare -r _SELF_NAME=$(basename "${BASH_SOURCE[0]}")

# Initialize the logging system
# Args:
#   $1 - Optional configuration file path
log_init() {
    local config_file="${1:-}"

    # Load configuration file if provided
    if [[ -n "$config_file" && -r "$config_file" ]]; then
        # shellcheck source=/dev/null
        source "$config_file" || {
            echo "ERROR: Failed to load configuration file: $config_file" >&2
            return 1
        }
    fi

    # Validate log level
    local level_found=0
    for i in "${!LOG_LEVELS[@]}"; do
        if [[ "${LOG_LEVELS[$i]}" == "${LOG_LEVEL:-INFO}" ]]; then
            LOG_LEVEL_NUM=$i
            level_found=1
            break
        fi
    done

    if [[ $level_found -eq 0 ]]; then
        echo "ERROR: Invalid LOG_LEVEL in configuration. Using default (INFO)" >&2
        LOG_LEVEL_NUM=1
    fi

    # Create log directory if it doesn't exist
    if [[ $LOG_TO_FILE -eq 1 ]]; then
        local log_dir
        log_dir=$(dirname "$LOG_FILE")
        if [[ ! -d "$log_dir" ]]; then
            mkdir -p "$log_dir" 2>/dev/null || {
                echo "ERROR: Failed to create log directory: $log_dir" >&2
                LOG_TO_FILE=0
            }
        fi
    fi

    _INITIALIZED=1
    log_info "Logging system initialized with level ${LOG_LEVELS[$LOG_LEVEL_NUM]}"
}

# Internal function to rotate logs when size limit is reached
_log_rotate() {
    if [[ $LOG_TO_FILE -eq 0 || ! -f "$LOG_FILE" ]]; then
        return 0
    fi

    local file_size
    file_size=$(stat -f %z "$LOG_FILE" 2>/dev/null || stat -c %s "$LOG_FILE" 2>/dev/null)
    
    if [[ $file_size -ge $LOG_MAX_SIZE ]]; then
        # Rotate existing backups
        for ((i=LOG_BACKUPS-1; i>0; i--)); do
            if [[ -f "${LOG_FILE}.${i}" ]]; then
                mv "${LOG_FILE}.${i}" "${LOG_FILE}.$((i+1))" 2>/dev/null
            fi
        done

        # Move current log to .1
        mv "$LOG_FILE" "${LOG_FILE}.1" 2>/dev/null
    fi
}

# Internal function to format and output log message
# Args:
#   $1 - Log level index
#   $2 - Message
_log_output() {
    local level_idx=$1
    local message=$2
    local timestamp
    timestamp=$(date '+%Y-%m-%d %H:%M:%S')

    # Skip if message level is below configured level
    if [[ $level_idx -lt $LOG_LEVEL_NUM ]]; then
        return 0
    fi

    local level_str=${LOG_LEVELS[$level_idx]}
    local color=${LOG_COLORS[$level_idx]}

    # Format the message
    local formatted_msg="$LOG_FORMAT"
    formatted_msg=${formatted_msg//%TIMESTAMP%/$timestamp}
    formatted_msg=${formatted_msg//%LEVEL%/$level_str}
    formatted_msg=${formatted_msg//%MESSAGE%/$message}

    # Output to stderr with colors
    if [[ $LOG_TO_STDERR -eq 1 ]]; then
        echo -e "${color}${formatted_msg}${RESET_COLOR}" >&2
    fi

    # Output to stdout with colors
    if [[ $LOG_TO_STDOUT -eq 1 ]]; then
        echo -e "${color}${formatted_msg}${RESET_COLOR}"
    fi

    # Output to file (rotate if needed)
    if [[ $LOG_TO_FILE -eq 1 ]]; then
        _log_rotate
        echo "$formatted_msg" >> "$LOG_FILE" 2>/dev/null || {
            echo "ERROR: Failed to write to log file: $LOG_FILE" >&2
            LOG_TO_FILE=0
        }
    fi
}

# Log functions for different levels
log_debug() {
    [[ $_INITIALIZED -eq 0 ]] && log_init
    _log_output 0 "$*"
}

log_info() {
    [[ $_INITIALIZED -eq 0 ]] && log_init
    _log_output 1 "$*"
}

log_warning() {
    [[ $_INITIALIZED -eq 0 ]] && log_init
    _log_output 2 "$*"
}

log_error() {
    [[ $_INITIALIZED -eq 0 ]] && log_init
    _log_output 3 "$*"
}

log_critical() {
    [[ $_INITIALIZED -eq 0 ]] && log_init
    _log_output 4 "$*"
}

# Get current log level
log_get_level() {
    echo "${LOG_LEVELS[$LOG_LEVEL_NUM]}"
}

# Set log level
# Args:
#   $1 - New log level (DEBUG, INFO, WARNING, ERROR, CRITICAL)
log_set_level() {
    local new_level="$1"
    local level_found=0

    for i in "${!LOG_LEVELS[@]}"; do
        if [[ "${LOG_LEVELS[$i]}" == "$new_level" ]]; then
            LOG_LEVEL_NUM=$i
            level_found=1
            log_info "Log level changed to $new_level"
            break
        fi
    done

    if [[ $level_found -eq 0 ]]; then
        log_error "Invalid log level: $new_level"
        return 1
    fi
    return 0
}

# Example usage (remove in production)
if [[ "${BASH_SOURCE[0]}" == "${0}" ]]; then
    echo "Running logging library demo..."
    
    # Initialize with default settings
    log_init

    # Test all log levels
    log_debug "This is a debug message"
    log_info "This is an info message"
    log_warning "This is a warning message"
    log_error "This is an error message"
    log_critical "This is a critical message"

    # Change log level and test
    log_set_level "WARNING"
    log_debug "This debug message should not be echoed"
    
```

## Vim force syntax highlighting
In Vim, you can force bash syntax highlighting using several methods:

1. Modeline (in the file itself):
```bash
# vim: syntax=bash
```
or
```bash
#!/bin/bash
# vim: set filetype=bash
```

- Direct Vim Command (while in Vim):
```vim
:set syntax=bash
```

- In .vimrc for global settings:
```vim
" Force bash syntax for specific file patterns
autocmd BufRead,BufNewFile *.sh set syntax=bash
autocmd BufRead,BufNewFile *bashrc* set syntax=bash
```

- Shebang Alternative:
```bash
#!/usr/bin/env bash
```

- Manual Filetype Setting:
```vim
:set filetype=bash
```

- Comprehensive .vimrc Configuration:
```vim
" Intelligent bash syntax detection
augroup filetypedetect
    autocmd BufRead,BufNewFile *
        \ if &ft ==# '' && getline(1) =~# '^#!.*\<bash\>' |
        \   setfiletype bash |
        \ endif
augroup END
```

Pro Tips:
- Use `:syntax on` to enable syntax highlighting
- `:set syntax?` shows current syntax
- Most robust method is modeline or shebang

## Tee inside script
Yes, it is possible to redirect output to both a file and the console from within a bash shell script. There are several ways to achieve this:

- Using `tee` command:
```bash
#!/bin/bash

# This will send output to both console and file
command_output | tee logfile.log

# For capturing both stdout and stderr
command_output 2>&1 | tee logfile.log
```

- Using exec to redirect all script output:
```bash
#!/bin/bash

# Redirect all script output to both console and file
exec > >(tee logfile.log)
exec 2>&1  # Redirect stderr as well

# Your script commands here
echo "This will go to both console and log file"
```

- Function wrapper approach:
```bash
#!/bin/bash

log_and_print() {
    local message="$1"
    echo "$message" | tee -a logfile.log
}

# Usage
log_and_print "This message goes to console and log file"
```

Each method has slight differences:
- Method 1 works for individual commands
- Method 2 redirects all script output
- Method 3 provides a reusable function for logging

The `-a` flag in `tee` appends to the file instead of overwriting, which is often preferred for log files.


## IS Info
```text
To assign an Integration Service to an existing workflow via command line on Linux, Informatica provides the `pmrep` command-line utility. There is no direct command to "assign Integration Service" explicitly, but instead, you update the workflow object's attribute (`Integration Service`) using the `pmrep` command.

Here's the detailed step-by-step solution:

### Step 1: Connect to the Repository using pmrep
First, you need to establish a connection to your Informatica Repository using the following command:

```bash
pmrep connect -r <REPOSITORY_NAME> -d <DOMAIN_NAME> -n <USERNAME> -x <PASSWORD>
```

Replace placeholders with your repository credentials:

- `<REPOSITORY_NAME>`: Name of your Informatica repository
- `<DOMAIN_NAME>`: Informatica Domain name
- `<USERNAME>`: Your repository username
- `<PASSWORD>`: Your repository password

### Step 2: Assign Integration Service to the Workflow
To assign (or update) the Integration Service for an existing workflow, you must use the `pmrep` command with the `objectupdate` subcommand.

Syntax:

```bash
pmrep objectupdate -n <WORKFLOW_NAME> -f <FOLDER_NAME> -o workflow -a "Integration Service"="<INTEGRATION_SERVICE_NAME>"
```

Replace placeholders with your details:

- `<WORKFLOW_NAME>`: The exact name of your workflow
- `<FOLDER_NAME>`: The folder in which your workflow resides
- `<INTEGRATION_SERVICE_NAME>`: The name of your Integration Service you wish to assign

### Example command:
```bash
pmrep objectupdate -n wf_Load_Customer -f Sales -o workflow -a "Integration Service"="Sales_Integration_Service"
```

This example will assign the Integration Service named `Sales_Integration_Service` to workflow `wf_Load_Customer` located in the folder `Sales`.

### Step 3: Verify the assignment (optional, recommended)
You can verify that the Integration Service was correctly assigned by using the following command:

```bash
pmrep objectexport -n <WORKFLOW_NAME> -f <FOLDER_NAME> -o workflow -m -s -b -r
```

This command exports the workflow in XML format to stdout, where you can visually confirm the Integration Service assignment.

### Important Notes:
- Make sure you have the necessary permissions and privileges to run these commands.
- Always back up workflows or the entire repository before making bulk or significant changes.
- Ensure your Informatica environment variables (`INFA_HOME`, `PATH`) are set properly to run `pmrep`.

Let me know if you need further assistance or clarification on any step.
```

## Convert VimWiki
```bash
#!/bin/bash

# Configuration
VIMWIKI_DIR="$HOME/vimwiki"  # Path to your Vimwiki directory
OUTPUT_DIR="./vimwiki_markdown"  # Output directory for Markdown files

# Create output directory
mkdir -p "$OUTPUT_DIR"

# Convert all .wiki files recursively
find "$VIMWIKI_DIR" -type f -name "*.wiki" | while read -r file; do
    # Step 1: Generate HTML using Vim's built-in Vimwiki converter
    vim -es -u ~/.vimrc -c "Vimwiki2HTML" -c "q" "$file"

    # Get paths for intermediate HTML and final Markdown
    html_file="${file%.wiki}.html"
    relative_path=$(realpath --relative-to="$VIMWIKI_DIR" "$file")
    output_path="$OUTPUT_DIR/${relative_path%.wiki}.md"
    
    # Create output subdirectories
    mkdir -p "$(dirname "$output_path")"

    # Step 2: Convert HTML to Markdown
    pandoc -f html -t markdown \
        --wrap=auto \
        --atx-headers \
        -o "$output_path" \
        "$html_file"

    # Cleanup intermediate HTML
    rm "$html_file"
    
    echo "Converted: ${relative_path} → ${relative_path%.wiki}.md"
done

echo "Conversion complete. Files saved to: $OUTPUT_DIR"

```

## Raw CL37TH
```bash
#!/bin/bash

# Colors for output
RED='\033[0;31m'
GREEN='\033[0;32m'
YELLOW='\033[0;33m'
BLUE='\033[0;34m'
PURPLE='\033[0;35m'
CYAN='\033[0;36m'
BOLD='\033[1m'
NC='\033[0m' # No Color

# Logging levels
LOG_LEVEL_VERBOSE=2
LOG_LEVEL_INFO=1
LOG_LEVEL=1  # Default to INFO

# Output file for the deletion script
DELETE_SCRIPT="delete_old_branches.sh"

# Default remote name
REMOTE="origin"

# Function to print usage information
usage() {
    echo -e "${BLUE}${BOLD}Usage: $0 [OPTIONS]${NC}"
    echo -e "${BLUE}Find remote git branches that match specific criteria and generate a script to delete them.${NC}"
    echo
    echo -e "${GREEN}${BOLD}Options:${NC}"
    echo -e "  -v, --verbose       Enable verbose logging"
    echo -e "  -r, --remote NAME   Specify the remote name (default: origin)"
    echo -e "  -h, --help          Display this help message"
    echo
    echo -e "${YELLOW}${BOLD}Criteria for branch deletion:${NC}"
    echo -e "  - Last commit was more than 6 months ago"
    echo -e "  - Branch was merged into 'develop'"
    echo -e "  - Branch name starts with 'BNAME-'"
    echo
    exit 1
}

# Function for logging messages
log_info() {
    if [ $LOG_LEVEL -ge $LOG_LEVEL_INFO ]; then
        echo -e "${GREEN}[INFO]${NC} $1"
    fi
}

log_verbose() {
    if [ $LOG_LEVEL -ge $LOG_LEVEL_VERBOSE ]; then
        echo -e "${CYAN}[VERBOSE]${NC} $1"
    fi
}

log_error() {
    echo -e "${RED}[ERROR]${NC} $1" >&2
}

log_warning() {
    echo -e "${YELLOW}[WARNING]${NC} $1"
}

log_success() {
    echo -e "${PURPLE}[SUCCESS]${NC} $1"
}

# Function to check if a command exists
command_exists() {
    command -v "$1" >/dev/null 2>&1
}

# Parse command-line arguments
while [[ $# -gt 0 ]]; do
    case "$1" in
        -v|--verbose)
            LOG_LEVEL=$LOG_LEVEL_VERBOSE
            shift
            ;;
        -r|--remote)
            REMOTE="$2"
            shift 2
            ;;
        -h|--help)
            usage
            ;;
        *)
            log_error "Unknown option: $1"
            usage
            ;;
    esac
done

# Check if we're in a git repository
if ! git rev-parse --is-inside-work-tree > /dev/null 2>&1; then
    log_error "Not a git repository! Please run this script inside a git repository."
    exit 1
fi

log_info "Starting branch analysis in the git repository..."
log_info "Using remote: $REMOTE"

# Fetch the latest information from the remote repository
log_verbose "Fetching latest information from remote $REMOTE..."
git fetch "$REMOTE" > /dev/null 2>&1
if [ $? -ne 0 ]; then
    log_error "Failed to fetch from remote '$REMOTE'. Please check the remote name and your network connection."
    exit 1
fi

# Calculate date 6 months ago
log_verbose "Calculating date 6 months ago..."

# Try different date command formats for better cross-platform compatibility
if command_exists gdate; then
    # If GNU date is installed as gdate (common on macOS with brew)
    six_months_ago=$(gdate -d "6 months ago" +%s 2>/dev/null)
    format_date() { gdate -d "@$1" "+%Y-%m-%d" 2>/dev/null; }
elif date -d "6 months ago" +%s >/dev/null 2>&1; then
    # GNU date (Linux)
    six_months_ago=$(date -d "6 months ago" +%s)
    format_date() { date -d "@$1" "+%Y-%m-%d"; }
elif date -v-6m +%s >/dev/null 2>&1; then
    # BSD date (macOS)
    six_months_ago=$(date -v-6m +%s)
    format_date() { date -r "$1" "+%Y-%m-%d"; }
else
    # Fallback to a less precise calculation
    log_warning "Could not use date command to calculate 6 months ago. Using approximation."
    current_timestamp=$(date +%s)
    # Approximately 6 months in seconds (15552000 = 180 days)
    six_months_ago=$((current_timestamp - 15552000))
    format_date() { date -r "$1" "+%Y-%m-%d" 2>/dev/null || date -d "@$1" "+%Y-%m-%d" 2>/dev/null || echo "unknown date"; }
fi

log_verbose "Date threshold (6 months ago): $(format_date $six_months_ago)"

# Create a unique timestamp for the script name
timestamp=$(date +%Y%m%d_%H%M%S)
DELETE_SCRIPT="delete_old_branches_${timestamp}.sh"

# Initialize the deletion script
cat > "$DELETE_SCRIPT" << EOL
#!/bin/bash

# Colors for output
RED='\033[0;31m'
GREEN='\033[0;32m'
YELLOW='\033[0;33m'
BLUE='\033[0;34m'
PURPLE='\033[0;35m'
CYAN='\033[0;36m'
BOLD='\033[1m'
NC='\033[0m' # No Color

# Logging levels
LOG_LEVEL_VERBOSE=2
LOG_LEVEL_INFO=1
LOG_LEVEL=1  # Default to INFO

# Default mode
DRY_RUN=false
REMOTE="$REMOTE"

# Function to print usage information
usage() {
    echo -e "\${BLUE}\${BOLD}Usage: \$0 [OPTIONS]\${NC}"
    echo -e "\${BLUE}Delete old branches as identified by the branch finder script.\${NC}"
    echo
    echo -e "\${GREEN}\${BOLD}Options:\${NC}"
    echo -e "  -v, --verbose       Enable verbose logging"
    echo -e "  -d, --dry-run       Show what would be deleted without actually deleting"
    echo -e "  -r, --remote NAME   Specify the remote name (default: $REMOTE)"
    echo -e "  -h, --help          Display this help message"
    echo
    exit 1
}

# Function for logging messages
log_info() {
    if [ \$LOG_LEVEL -ge \$LOG_LEVEL_INFO ]; then
        echo -e "\${GREEN}[INFO]\${NC} \$1"
    fi
}

log_verbose() {
    if [ \$LOG_LEVEL -ge \$LOG_LEVEL_VERBOSE ]; then
        echo -e "\${CYAN}[VERBOSE]\${NC} \$1"
    fi
}

log_error() {
    echo -e "\${RED}[ERROR]\${NC} \$1" >&2
}

log_warning() {
    echo -e "\${YELLOW}[WARNING]\${NC} \$1"
}

log_success() {
    echo -e "\${PURPLE}[SUCCESS]\${NC} \$1"
}

# Parse command-line arguments
while [[ \$# -gt 0 ]]; do
    case "\$1" in
        -v|--verbose)
            LOG_LEVEL=\$LOG_LEVEL_VERBOSE
            shift
            ;;
        -d|--dry-run)
            DRY_RUN=true
            shift
            ;;
        -r|--remote)
            REMOTE="\$2"
            shift 2
            ;;
        -h|--help)
            usage
            ;;
        *)
            log_error "Unknown option: \$1"
            usage
            ;;
    esac
done

# ASCII art header
echo -e "\${BLUE}\${BOLD}"
echo '===========================================#'
echo "         BRANCH CLEANUP UTILITY            "
echo '===========================================#'
echo -e "\${NC}"

log_info "Starting branch deletion process..."
log_info "Date: \$(date "+%Y-%m-%d %H:%M:%S")"
log_info "Remote: \$REMOTE"

if [ "\$DRY_RUN" = true ]; then
    log_warning "DRY RUN MODE: No branches will be deleted"
fi

# Check if we're in a git repository
if ! git rev-parse --is-inside-work-tree > /dev/null 2>&1; then
    log_error "Not a git repository! Please run this script inside a git repository."
    exit 1
fi

EOL

# Make the deletion script executable
chmod +x "$DELETE_SCRIPT"

# Find all remote branches starting with BNAME-
log_verbose "Finding remote branches that start with BNAME-..."
branches=$(git branch -r | grep "$REMOTE/BNAME-" | sed "s/$REMOTE\///")

# Counter for branches found
branches_found=0
branches_checked=0

log_info "Checking branches against deletion criteria..."
log_info "This may take some time depending on the number of branches..."

# Add a progress indicator
echo -e "${YELLOW}Progress: " >&2

# Process each branch
for branch in $branches; do
    ((branches_checked++))
    
    # Show progress (every 5 branches)
    if [ $((branches_checked % 5)) -eq 0 ]; then
        echo -n "." >&2
    fi
    
    log_verbose "Checking branch: $branch"
    
    # Get the timestamp of the last commit
    last_commit_timestamp=$(git log -1 --format=%at "$REMOTE/$branch" 2>/dev/null)
    
    if [ -z "$last_commit_timestamp" ]; then
        log_verbose "Could not get timestamp for branch: $branch. Skipping."
        continue
    fi
    
    # Format the last commit date for display
    last_commit_date=$(format_date $last_commit_timestamp)
    
    # Check if the last commit is older than 6 months
    if [ "$last_commit_timestamp" -lt "$six_months_ago" ]; then
        log_verbose "Branch $branch's last commit ($last_commit_date) is older than 6 months."
        
        # Check if the branch has been merged into develop
        if git branch --all --merged "$REMOTE/develop" | grep -q "$REMOTE/$branch"; then
            log_verbose "Branch $branch has been merged into develop."
            
            # Add command to delete the branch to the deletion script
            cat >> "$DELETE_SCRIPT" << EOL
# Branch: $branch (Last commit: $last_commit_date)
if [ "\$DRY_RUN" = true ]; then
    log_info "Would delete branch: $branch (Last commit: $last_commit_date)"
else
    log_info "Deleting branch: $branch (Last commit: $last_commit_date)..."
    git push \$REMOTE --delete $branch
    if [ \$? -eq 0 ]; then
        log_success "Branch $branch deleted successfully."
    else
        log_error "Failed to delete branch $branch."
    fi
fi

EOL
            
            log_info "Found branch to delete: $branch (Last commit: $last_commit_date)"
            ((branches_found++))
        else
            log_verbose "Branch $branch has not been merged into develop. Skipping."
        fi
    else
        log_verbose "Branch $branch's last commit ($last_commit_date) is less than 6 months old. Skipping."
    fi
done

# Complete the progress indicator
echo -e "${NC}" >&2

# Add footer to the deletion script
cat >> "$DELETE_SCRIPT" << EOL

# Summary
echo -e "\${YELLOW}\${BOLD}"
echo '===========================================#'
echo "             SUMMARY REPORT               "
echo '===========================================#'
echo -e "\${NC}"

if [ "\$DRY_RUN" = true ]; then
    log_warning "DRY RUN COMPLETE - No branches were actually deleted."
    log_info "Run without --dry-run to perform the actual deletion."
else
    log_success "Branch deletion process complete."
fi

log_info "Total branches processed: $branches_found"
log_info "End time: \$(date "+%Y-%m-%d %H:%M:%S")"
EOL

if [ "$branches_found" -eq 0 ]; then
    log_warning "No branches found matching the criteria."
else
    log_success "Found $branches_found branches to delete out of $branches_checked branches checked."
    log_success "Deletion script created: $DELETE_SCRIPT"
    echo
    echo -e "${GREEN}${BOLD}To delete the branches:${NC}"
    echo -e "  ./$DELETE_SCRIPT"
    echo
    echo -e "${YELLOW}${BOLD}To see what would be deleted without actually deleting:${NC}"
    echo -e "  ./$DELETE_SCRIPT --dry-run"
    echo
fi

log_info "Script completed at $(date "+%Y-%m-%d %H:%M:%S")"

exit 0
```

## Raw GClean Mini
```bash
#!/bin/bash

# Color definitions
RED="\033[0;31m"
GREEN="\033[0;32m"
YELLOW="\033[1;33m"
NC="\033[0m" # No Color

# Ensure we're inside a Git repository
if ! git rev-parse --is-inside-work-tree >/dev/null 2>&1; then
  echo -e "${RED}Error: Not inside a git repository.${NC}"
  exit 1
fi

# Determine the base branch (develop). Prefer local 'develop', fallback to 'origin/develop'
BASE_BRANCH="develop"
if ! git rev-parse --verify "$BASE_BRANCH" >/dev/null 2>&1; then
  if git rev-parse --verify "origin/$BASE_BRANCH" >/dev/null 2>&1; then
    BASE_BRANCH="origin/$BASE_BRANCH"
    echo -e "${YELLOW}Local branch 'develop' not found. Using remote branch 'origin/develop' as base.${NC}"
  else
    echo -e "${RED}Error: Neither local nor remote branch 'develop' found.${NC}"
    exit 1
  fi
fi

# Name of the deletion script to generate
DELETE_SCRIPT="delete_branches.sh"
{
  echo "#!/bin/bash"
  echo ""
  echo "# This script deletes the candidate branches identified for cleanup."
  echo "# To execute, run: bash $DELETE_SCRIPT"
  echo ""
} > "$DELETE_SCRIPT"

# Set the threshold: 180 days in seconds
THRESHOLD=$((180 * 24 * 3600))
NOW=$(date +%s)

echo -e "${YELLOW}Scanning for remote candidate branches merged into ${BASE_BRANCH}...${NC}"

# Use remote branch list merged into the base branch
REMOTE_BRANCHES=$(git branch -r --merged "$BASE_BRANCH")

found_any=0

# Iterate over each remote branch line
while IFS= read -r line; do
  # Trim any leading/trailing whitespace
  branch=$(echo "$line" | xargs)
  
  # Only consider branches on origin that start with 'CDDWB'
  if [[ "$branch" == origin/CDDWB* ]]; then
    # Get the last commit timestamp for the remote branch
    commit_date=$(git log -1 --format=%ct "$branch")
    age=$((NOW - commit_date))
    
    # Remove the "origin/" prefix for the local branch name
    local_branch="${branch#origin/}"
    
    if [ $age -ge $THRESHOLD ]; then
      echo -e "${GREEN}Candidate found: $local_branch (Last commit: $(date -d @$commit_date))${NC}"
      found_any=1
      echo "echo 'Deleting branch: $local_branch'" >> "$DELETE_SCRIPT"
      # If the local branch exists, delete it locally
      if git rev-parse --verify "$local_branch" >/dev/null 2>&1; then
        echo "git branch -d $local_branch" >> "$DELETE_SCRIPT"
      fi
      # Delete the remote branch
      echo "git push origin --delete $local_branch" >> "$DELETE_SCRIPT"
      echo "" >> "$DELETE_SCRIPT"
    else
      echo -e "${YELLOW}Skipping $local_branch: last commit within 180 days ($(date -d @$commit_date))${NC}"
    fi
  fi
done <<< "$REMOTE_BRANCHES"

if [ $found_any -eq 0 ]; then
  echo -e "${YELLOW}No candidate branches found meeting the criteria.${NC}"
  rm "$DELETE_SCRIPT"
else
  chmod +x "$DELETE_SCRIPT"
  echo -e "${GREEN}Deletion script generated: $DELETE_SCRIPT${NC}"
fi


```





<!-- Content from BNewExamples01.md -->


## Git Commit Jinja 01
Below is a ready-to-drop-in Jinja2 template (call it, e.g., commit.html.j2).  
It expects that your Python code passes in one variable called commit that looks roughly like this:

commit = {
    "hexsha": "abc123…",
    "message": "Fix the foo bug",
    "committer_name": "Alice Dev",
    "committer_email": "alice@example.com",
    "committed_datetime": datetime.datetime(2024, 6, 13, 10, 23, 0),
    "insertions": 42,
    "deletions": 7,
    "files": [
        {"path": "foo.py",     "action": "M", "insertions": 10, "deletions": 2},
        {"path": "bar/new.py", "action": "A", "insertions": 32, "deletions": 0},
        {"path": "old.txt",    "action": "D", "insertions": 0,  "deletions": 5},
    ]
}

(See the short Python snippet after the template for how to build that structure with GitPython.)

commit.html.j2
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="utf-8">
    <title>Commit {{ commit.hexsha }}</title>
    <link rel="stylesheet"
          href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/css/bootstrap.min.css">
    <style>
        body { padding: 2rem; }
        .badge.A { background-color:#198754 }   /* Added   */
        .badge.M { background-color:#ffc107;color:#212529 } /* Modified */
        .badge.D { background-color:#dc3545 }   /* Deleted */
        .badge.R { background-color:#0dcaf0;color:#212529 } /* Renamed  */
    </style>
</head>
<body>
<h2 class="mb-4">
    Commit <code>{{ commit.hexsha[:7] }}</code>
</h2>

<!-- Commit meta information -->
<table class="table table-bordered w-auto">
    <tbody>
        <tr>
            <th scope="row">Message</th>
            <td>{{ commit.message | e }}</td>
        </tr>
        <tr>
            <th scope="row">Committer</th>
            <td>
                {{ commit.committer_name }}
                &lt;{{ commit.committer_email }}&gt;
            </td>
        </tr>
        <tr>
            <th scope="row">Date</th>
            <td>{{ commit.committed_datetime.strftime("%Y-%m-%d %H:%M:%S") }}</td>
        </tr>
        <tr>
            <th scope="row">Insertions / Deletions</th>
            <td>
                <span class="text-success">+{{ commit.insertions }}</span>,
                <span class="text-danger">-{{ commit.deletions }}</span>
            </td>
        </tr>
    </tbody>
</table>

<!-- File-level changes -->
<h3 class="mt-5">Files changed ({{ commit.files | length }})</h3>
<table class="table table-hover table-sm">
    <thead class="table-light">
        <tr>
            <th>#</th>
            <th>Path</th>
            <th>Action</th>
            <th class="text-success">Insertions</th>
            <th class="text-danger">Deletions</th>
        </tr>
    </thead>
    <tbody>
    {% for file in commit.files %}
        <tr>
            <td>{{ loop.index }}</td>
            <td><code>{{ file.path }}</code></td>
            <td>
                <span class="badge {{ file.action }}">
                    {%- if file.action == 'A' -%}Added
                    {%- elif file.action == 'M' -%}Modified
                    {%- elif file.action == 'D' -%}Deleted
                    {%- elif file.action == 'R' -%}Renamed
                    {%- else -%}{{ file.action }}
                    {%- endif -%}
                </span>
            </td>
            <td class="text-success">+{{ file.insertions }}</td>
            <td class="text-danger">-{{ file.deletions }}</td>
        </tr>
    {% else %}
        <tr class="text-muted">
            <td colspan="5" class="text-center">No files changed</td>
        </tr>
    {% endfor %}
    </tbody>
</table>
</body>
</html>
```

────────────────────────────────────────
Tiny helper: turning a GitPython Commit object into the dict the template expects
```python
from git import Repo

def build_context(repo_path: str, sha: str):
    repo   = Repo(repo_path)
    commit = repo.commit(sha)

    # diff vs. first parent to detect A/M/D/R
    parent = commit.parents[0] if commit.parents else None
    diffs  = commit.diff(parent, create_patch=False)

    files = []
    for d in diffs:
        action = ('A' if d.new_file
                  else 'D' if d.deleted_file
                  else 'R' if d.renamed
                  else 'M')
        stats = commit.stats.files.get(d.b_path if action != 'D' else d.a_path,
                                       {"insertions": 0, "deletions": 0})
        files.append({
            "path":      d.b_path if action != 'D' else d.a_path,
            "action":    action,
            "insertions": stats["insertions"],
            "deletions":  stats["deletions"],
        })

    return {
        "commit": {
            "hexsha":           commit.hexsha,
            "message":          commit.message.strip(),
            "committer_name":   commit.committer.name,
            "committer_email":  commit.committer.email,
            "committed_datetime": commit.committed_datetime,
            "insertions":       commit.stats.total["insertions"],
            "deletions":        commit.stats.total["deletions"],
            "files":            files,
        }
    }

# Usage with Jinja2
from jinja2 import Environment, FileSystemLoader

env      = Environment(loader=FileSystemLoader("templates"))
template = env.get_template("commit.html.j2")
html     = template.render(**build_context("/path/to/repo", "abc123"))
```

Drop the template in `templates/commit.html.j2`, run the snippet, and you’ll get a neat HTML page summarizing the commit, committer, and every file’s action 🚀

## Git Commit Jinja 02
Okay, here's a Jinja2 template and a Python script using `GitPython` to populate it.

**1. Jinja2 Template (`commit_details.html.j2`)**

```html+jinja
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Commit Details: {{ commit.hexsha[:8] }}</title>
    <style>
        body { font-family: sans-serif; margin: 20px; }
        table {
            border-collapse: collapse;
            width: 80%;
            margin-bottom: 20px;
            box-shadow: 0 2px 3px rgba(0,0,0,0.1);
        }
        th, td {
            border: 1px solid #ddd;
            padding: 10px;
            text-align: left;
        }
        th {
            background-color: #f2f2f2;
            font-weight: bold;
        }
        .commit-message {
            white-space: pre-wrap; /* Preserve line breaks and spaces */
            font-family: monospace;
            background-color: #f9f9f9;
            padding: 10px;
            border: 1px dashed #ccc;
        }
        .sha { font-family: monospace; }
        .action-A { color: green; font-weight: bold; } /* Added */
        .action-D { color: red; font-weight: bold; }   /* Deleted */
        .action-M { color: blue; font-weight: bold; }  /* Modified */
        .action-R { color: orange; font-weight: bold; }/* Renamed */
        .action-C { color: purple; font-weight: bold; }/* Copied */
        .action-T { color: teal; font-weight: bold; }  /* Type changed */
        .file-path { font-family: monospace; }
        h1, h2 { color: #333; }
    </style>
</head>
<body>
    <h1>Commit Details</h1>
    <table>
        <tr>
            <th>SHA</th>
            <td class="sha">{{ commit.hexsha }}</td>
        </tr>
        <tr>
            <th>Short SHA</th>
            <td class="sha">{{ commit.hexsha[:8] }}</td>
        </tr>
        <tr>
            <th>Author</th>
            <td>{{ commit.author.name }} &lt;{{ commit.author.email }}&gt;</td>
        </tr>
        <tr>
            <th>Author Date</th>
            <td>{{ commit.authored_datetime.strftime('%Y-%m-%d %H:%M:%S %z') }}</td>
        </tr>
        <tr>
            <th>Committer</th>
            <td>{{ commit.committer.name }} &lt;{{ commit.committer.email }}&gt;</td>
        </tr>
        <tr>
            <th>Committer Date</th>
            <td>{{ commit.committed_datetime.strftime('%Y-%m-%d %H:%M:%S %z') }}</td>
        </tr>
        <tr>
            <th>Message</th>
            <td><pre class="commit-message">{{ commit.message }}</pre></td>
        </tr>
    </table>

    <h2>File Changes ({{ file_changes|length }})</h2>
    {% if file_changes %}
        <table>
            <thead>
                <tr>
                    <th>Action</th>
                    <th>File Path</th>
                </tr>
            </thead>
            <tbody>
                {% for change in file_changes %}
                <tr>
                    <td class="action-{{ change.change_type_raw }}">{{ change.action_verbose }}</td>
                    <td class="file-path">
                        {% if change.change_type_raw == 'R' %}
                            {{ change.path_from }} &rarr; {{ change.path_to }}
                        {% elif change.change_type_raw == 'C' %}
                             {{ change.path_from }} &rarr; {{ change.path_to }} (Copied)
                        {% else %}
                            {{ change.path }}
                        {% endif %}
                    </td>
                </tr>
                {% endfor %}
            </tbody>
        </table>
    {% else %}
        <p>No file changes in this commit (e.g., an empty commit or merge without specific changes to display this way).</p>
    {% endif %}

</body>
</html>
```

**Key features of the template:**
*   Displays general commit info: SHA, author, committer, dates, and message.
*   Uses `strftime` for human-readable dates.
*   Preserves formatting in commit messages using `<pre>` and CSS `white-space: pre-wrap;`.
*   Lists file changes with action type and path.
*   Handles renames (`R`) and copies (`C`) specially to show old and new paths.
*   Includes basic CSS for better presentation.
*   CSS classes `action-A`, `action-D`, etc., for styling based on change type.

**2. Python Script (`generate_commit_report.py`)**

```python
import git
from jinja2 import Environment, FileSystemLoader
import os
from datetime import datetime

def get_commit_file_changes(commit_obj):
    """
    Analyzes a commit and returns a list of file changes.
    Each change is a dictionary with 'action_verbose', 'path', 'change_type_raw',
    'path_from' (for renames/copies), and 'path_to' (for renames/copies).
    """
    changes = []
    
    # Determine the diff object
    # For the first commit, there are no parents.
    if not commit_obj.parents:
        # Diff against an empty tree for the initial commit
        # You can also use commit_obj.diff(git.NULL_TREE)
        # or iterate through commit_obj.tree for added files
        parent_commit = git.NULL_TREE 
        diffs = commit_obj.diff(parent_commit, create_patch=False)
    else:
        # Diff against its first parent
        parent_commit = commit_obj.parents[0]
        diffs = parent_commit.diff(commit_obj, create_patch=False)
        # Alternative: diffs = commit_obj.diff(parent_commit, create_patch=False)
        # The order matters for how GitPython interprets a_path and b_path

    action_map = {
        'A': 'Added',
        'D': 'Deleted',
        'M': 'Modified',
        'R': 'Renamed',
        'C': 'Copied',
        'T': 'Type Changed', # e.g., file to symlink
        'U': 'Unmerged',     # Should not typically appear in a clean commit
        'X': 'Unknown',      # Should not typically appear
        'B': 'Broken'        # Pairing broken, should not typically appear
    }

    for diff_item in diffs:
        change_type = diff_item.change_type # A, D, M, R, C, T
        action_verbose = action_map.get(change_type, f"Unknown ({change_type})")
        
        path_data = {
            'action_verbose': action_verbose,
            'change_type_raw': change_type,
            'path': None,
            'path_from': None,
            'path_to': None
        }

        if change_type == 'A': # Added
            path_data['path'] = diff_item.b_path
        elif change_type == 'D': # Deleted
            path_data['path'] = diff_item.a_path
        elif change_type == 'M': # Modified
            path_data['path'] = diff_item.b_path # or a_path, they are the same
        elif change_type == 'T': # Type Changed
            path_data['path'] = diff_item.b_path # or a_path
        elif change_type == 'R': # Renamed
            path_data['path_from'] = diff_item.rename_from
            path_data['path_to'] = diff_item.rename_to
            path_data['path'] = diff_item.rename_to # for consistency if needed elsewhere
        elif change_type == 'C': # Copied
            path_data['path_from'] = diff_item.a_path # Source of copy
            path_data['path_to'] = diff_item.b_path   # Destination of copy
            path_data['path'] = diff_item.b_path # for consistency
        else:
            # For other types or if paths are None, try to get a reasonable path
            path_data['path'] = diff_item.b_path or diff_item.a_path or "N/A"

        changes.append(path_data)
        
    return changes

def main():
    # --- Configuration ---
    repo_path = "."  # Path to your Git repository
    # commit_id = "HEAD"  # Or a specific commit SHA
    # commit_id = "b11a22c" # Example specific commit
    output_html_file = "commit_report.html"
    template_dir = "." # Directory where your .j2 template is
    template_name = "commit_details.html.j2"
    # --- End Configuration ---

    try:
        repo = git.Repo(repo_path)
    except git.InvalidGitRepositoryError:
        print(f"Error: '{repo_path}' is not a valid Git repository.")
        return
    except git.NoSuchPathError:
        print(f"Error: Repository path '{repo_path}' does not exist.")
        return

    # Let's pick the latest commit for demonstration
    # You can change this to a specific commit SHA
    try:
        # commit_to_show = repo.commit(commit_id)
        commit_to_show = repo.head.commit # Latest commit on current branch
    except git.exc.BadName as e:
        print(f"Error: Could not find commit '{commit_id}': {e}")
        return
    except Exception as e:
        print(f"An unexpected error occurred while fetching commit: {e}")
        return

    print(f"Generating report for commit: {commit_to_show.hexsha}")

    file_changes_data = get_commit_file_changes(commit_to_show)

    # Setup Jinja2 environment
    env = Environment(loader=FileSystemLoader(template_dir), autoescape=True)
    template = env.get_template(template_name)

    # Data to pass to the template
    template_data = {
        "commit": commit_to_show,
        "file_changes": file_changes_data,
        "generation_time": datetime.now().strftime('%Y-%m-%d %H:%M:%S')
    }

    # Render the template
    html_output = template.render(template_data)

    # Save the output
    with open(output_html_file, "w", encoding="utf-8") as f:
        f.write(html_output)

    print(f"Report generated: {os.path.abspath(output_html_file)}")

if __name__ == "__main__":
    # Before running:
    # 1. Make sure you have GitPython and Jinja2 installed:
    #    pip install GitPython Jinja2
    # 2. Save the Jinja2 template above as commit_details.html.j2
    #    in the same directory as this script (or update template_dir).
    # 3. Update repo_path if your script is not inside a Git repository.
    main()
```

**How to use:**

1.  **Install libraries:**
    ```bash
    pip install GitPython Jinja2
    ```
2.  **Save the files:**
    *   Save the Jinja2 template as `commit_details.html.j2`.
    *   Save the Python script as `generate_commit_report.py` (or any other `.py` name).
    *   Make sure both files are in the same directory, or adjust `template_dir` in the Python script.
3.  **Run the Python script:**
    ```bash
    python generate_commit_report.py
    ```
    The script will:
    *   Access the Git repository in the current directory (or `repo_path` you set).
    *   Fetch the latest commit (`HEAD`). You can modify `commit_id` to target a specific commit.
    *   Process the commit to extract file change information.
    *   Render the `commit_details.html.j2` template with the commit data.
    *   Save the output as `commit_report.html`.
4.  **Open `commit_report.html`** in your web browser to view the details.

**Explanation of `get_commit_file_changes`:**

*   **Initial Commit Handling:** For the very first commit in a repository, `commit_obj.parents` will be empty. We need to diff it against `git.NULL_TREE` to see all files as "Added".
*   **Normal Commits:** For other commits, we diff against their first parent (`commit_obj.parents[0]`). The `parent_commit.diff(commit_obj)` order is important: it shows changes *from* the parent *to* the current commit.
*   **`diff_item` attributes:**
    *   `change_type`: A single character like 'A' (Added), 'D' (Deleted), 'M' (Modified), 'R' (Renamed), 'C' (Copied).
    *   `a_path`: Path of the file in the "A" side of the diff (the parent/source).
    *   `b_path`: Path of the file in the "B" side of the diff (the commit/destination).
    *   `rename_from`, `rename_to`: Specific to 'R' type changes.
*   **Action Mapping:** A dictionary `action_map` translates the single-character `change_type` into a more descriptive string.
*   **Path Logic:** The script determines which path to display based on the `change_type`. For renames and copies, it stores both `path_from` and `path_to`.

This setup provides a comprehensive HTML report for a given Git commit.

## Git Commit Jinja 03 O3
Here’s a clean, type-annotated set of Python dataclasses that mirror the most commonly–used attributes found on GitPython’s Commit and Diff objects.  
Right after the definitions you’ll find two tiny helper functions (`to_commit_dc`, `to_diff_dc`) that convert the real GitPython objects into these dataclasses, so you can serialize them, feed them to templates, send them over an API, etc.

```python
"""
dataclasses_gitpython.py
────────────────────────
Light-weight dataclass wrappers around GitPython’s Commit and Diff objects.
"""

from __future__ import annotations

from dataclasses import dataclass, field
from datetime import datetime
from typing import Dict, List, Optional

# ────────────────────────────────────────────────────────────────────────────
#  Auxiliary structures
# ────────────────────────────────────────────────────────────────────────────
@dataclass(frozen=True, slots=True)
class Person:
    """Name + e-mail tuple (author / committer)."""
    name:  str
    email: str


@dataclass(frozen=True, slots=True)
class FileStat:
    """Per-file addition/deletion counters (from commit.stats.files)."""
    insertions: int
    deletions:  int


@dataclass(frozen=True, slots=True)
class Stats:
    """Aggregate statistics (commit.stats.total) plus per-file detail."""
    total_files:   int
    insertions:    int
    deletions:     int
    files: Dict[str, FileStat] = field(default_factory=dict)


# ────────────────────────────────────────────────────────────────────────────
#  Diff entry
# ────────────────────────────────────────────────────────────────────────────
@dataclass(frozen=True, slots=True)
class DiffDC:  # “DC” == dataclass
    """A single file diff in a commit (wrapper around git.Diff)."""
    a_path:            str
    b_path:            str
    change_type:       str           # 'A', 'M', 'D', 'R', 'T', …
    new_file:          bool
    deleted_file:      bool
    renamed:           bool
    a_blob_hexsha:     Optional[str] = None
    b_blob_hexsha:     Optional[str] = None
    score:             Optional[int] = None        # rename/copy score
    diff:              Optional[str] = None        # raw patch text (optional)


# ────────────────────────────────────────────────────────────────────────────
#  Commit entry
# ────────────────────────────────────────────────────────────────────────────
@dataclass(frozen=True, slots=True)
class CommitDC:
    """High-level commit description."""
    hexsha:             str
    message:            str
    author:             Person
    committer:          Person
    authored_datetime:  datetime
    committed_datetime: datetime
    parents:            List[str]         # list of parent SHAs
    stats:              Stats
    diffs:              List[DiffDC] = field(default_factory=list)


# ════════════════════════════════════════════════════════════════════════════
# Converters from GitPython → dataclass
# ════════════════════════════════════════════════════════════════════════════
from git import Commit as GPCommit, Diff as GPDiff  # type hints only


def to_diff_dc(d: "GPDiff") -> DiffDC:
    """Convert a single git.Diff object."""
    return DiffDC(
        a_path          = d.a_path or "",
        b_path          = d.b_path or "",
        change_type     = d.change_type,
        new_file        = d.new_file,
        deleted_file    = d.deleted_file,
        renamed         = d.renamed,
        a_blob_hexsha   = getattr(d.a_blob, "hexsha", None),
        b_blob_hexsha   = getattr(d.b_blob, "hexsha", None),
        score           = getattr(d, "score", None),
        diff            = getattr(d, "diff", None),  #  None unless you called diff(..., create_patch=True)
    )


def to_commit_dc(c: "GPCommit") -> CommitDC:
    """Convert a git.Commit object (GitPython) into our plain dataclass."""
    # ── People ───────────────────────────────────────────────────────────
    author    = Person(c.author.name,    c.author.email)
    committer = Person(c.committer.name, c.committer.email)

    # ── Stats ────────────────────────────────────────────────────────────
    total = c.stats.total
    per_file = {
        path: FileStat(s["insertions"], s["deletions"])
        for path, s in c.stats.files.items()
    }
    stats = Stats(
        total_files = total["files"],
        insertions  = total["insertions"],
        deletions   = total["deletions"],
        files       = per_file,
    )

    # ── Diff list (against first parent, or empty tree for root commit) ──
    parent = c.parents[0] if c.parents else None
    diffs  = [to_diff_dc(d) for d in c.diff(parent, create_patch=False)]

    # ── Commit dataclass itself ──────────────────────────────────────────
    return CommitDC(
        hexsha             = c.hexsha,
        message            = c.message,
        author             = author,
        committer          = committer,
        authored_datetime  = c.authored_datetime,
        committed_datetime = c.committed_datetime,
        parents            = [p.hexsha for p in c.parents],
        stats              = stats,
        diffs              = diffs,
    )


# ────────────────────────────────────────────────────────────────────────────
#  Tiny demo (remove in production)
# ────────────────────────────────────────────────────────────────────────────
if __name__ == "__main__":  # pragma: no cover
    from git import Repo
    repo   = Repo(".")               # current repo
    commit = repo.head.commit
    dc     = to_commit_dc(commit)
    print(dc)
```

A few call-outs & usage notes
1. The dataclasses are marked `frozen=True` + `slots=True` for immutability and memory friendliness (Python 3.10+).
2. Only the most generally useful attributes are included; feel free to expand them (e.g. add `tree`, `encoding`, `gpgsig`, …) if your workflow needs them.
3. `diff` text is left as `None` by default because retrieving the full patch (`create_patch=True`) can be expensive. Flip that flag if you actually need the raw patch contents.
4. With these plain dataclasses in place you can now serialize to JSON (with a custom encoder), feed them straight into Jinja2 templates, or transmit them over the network without dragging the whole GitPython object graph along.


## Git Commit Jinja 04 Gem25
Okay, let's define Python `dataclasses` to represent the structured information from GitPython's `Commit` and `Diff` objects. This makes the data easier to work with, serialize, or pass to other functions/templates without directly depending on the GitPython objects.

We'll create:
1.  `ActorData`: To store author/committer name and email.
2.  `DiffFileData`: To represent a single file change (action, paths).
3.  `CommitData`: To hold all the commit details, including a list of `DiffFileData`.

```python
from dataclasses import dataclass, field
from typing import List, Optional, Any # Any for git.Commit for now
from datetime import datetime
import git # For type hinting and git.NULL_TREE

# --- Dataclasses ---

@dataclass
class ActorData:
    """Represents an actor (author or committer)."""
    name: Optional[str]
    email: Optional[str]

@dataclass
class DiffFileData:
    """Represents a single file change in a commit."""
    change_type_raw: str  # Raw change type: 'A', 'M', 'D', 'R', 'C', 'T'
    action_verbose: str   # Human-readable action: "Added", "Modified", etc.
    
    # For A, D, M, T types, path will be populated.
    # For R, C types, path_from and path_to will be populated.
    # path can be set to b_path for R/C for convenience if a single path is needed.
    path: Optional[str] = None
    path_from: Optional[str] = None # Original path for Renamed/Copied files
    path_to: Optional[str] = None   # New path for Renamed/Copied files

    # Optional: You could add more like a_mode, b_mode, a_blob_hexsha, b_blob_hexsha
    # a_blob_hexsha: Optional[str] = None
    # b_blob_hexsha: Optional[str] = None


@dataclass
class CommitData:
    """Represents the relevant data from a GitPython Commit object."""
    hexsha: str
    short_sha: str # Typically hexsha[:7] or hexsha[:8]
    
    author: ActorData
    authored_datetime: datetime
    
    committer: ActorData
    committed_datetime: datetime
    
    message: str
    summary: str # First line of the commit message
    
    parents_hexsha: List[str] = field(default_factory=list)
    file_changes: List[DiffFileData] = field(default_factory=list)

    # You could add more fields as needed, e.g.:
    # tree_hexsha: Optional[str] = None
    # stats_total_insertions: Optional[int] = None
    # stats_total_deletions: Optional[int] = None
    # stats_total_lines: Optional[int] = None


# --- Helper/Factory Functions to populate dataclasses from GitPython objects ---

ACTION_MAP = {
    'A': 'Added',
    'D': 'Deleted',
    'M': 'Modified',
    'R': 'Renamed',
    'C': 'Copied',
    'T': 'Type Changed', # e.g., file to symlink or vice-versa
    'U': 'Unmerged',
    'X': 'Unknown',
    'B': 'Broken'
}

def create_actor_data(actor: git.Actor) -> ActorData:
    """Creates an ActorData object from a GitPython Actor."""
    return ActorData(name=actor.name, email=actor.email)

def create_diff_file_data(diff_item: git.Diff) -> DiffFileData:
    """Creates a DiffFileData object from a GitPython Diff item."""
    change_type = diff_item.change_type
    action_verbose = ACTION_MAP.get(change_type, f"Unknown ({change_type})")

    data = DiffFileData(
        change_type_raw=change_type,
        action_verbose=action_verbose
    )

    if change_type in ('A', 'M', 'T'): # Added, Modified, Type Changed
        data.path = diff_item.b_path
    elif change_type == 'D': # Deleted
        data.path = diff_item.a_path
    elif change_type == 'R': # Renamed
        data.path_from = diff_item.rename_from
        data.path_to = diff_item.rename_to
        data.path = diff_item.rename_to # Conventionally use the 'to' path as the primary
    elif change_type == 'C': # Copied
        # For copies, a_path is the source, b_path is the new copied file
        data.path_from = diff_item.a_path
        data.path_to = diff_item.b_path
        data.path = diff_item.b_path # Conventionally use the 'to' path
    else:
        # Fallback for U, X, B or if paths are None for some reason
        data.path = diff_item.b_path or diff_item.a_path

    # Optional: Populate blob hexshas if needed
    # if diff_item.a_blob:
    #     data.a_blob_hexsha = diff_item.a_blob.hexsha
    # if diff_item.b_blob:
    #     data.b_blob_hexsha = diff_item.b_blob.hexsha
        
    return data

def create_commit_data(commit_obj: git.Commit, diff_against_first_parent: bool = True) -> CommitData:
    """
    Creates a CommitData object from a GitPython Commit object.
    
    :param commit_obj: The GitPython Commit object.
    :param diff_against_first_parent: If True (default), diffs against the first parent.
                                      For initial commit, diffs against empty tree.
                                      For merge commits, this shows changes introduced by the merge
                                      relative to its first parent. Set to False if you want to
                                      handle diffs for merge commits differently (e.g., combined diff).
    :return: A CommitData instance.
    """
    file_changes_list = []
    
    # Determine diff target
    # For merge commits, diffing against the first parent shows what this merge *introduced*
    # compared to that parent branch. Other strategies exist (e.g., combined diff, or diff against each parent).
    if not commit_obj.parents:
        # Initial commit, diff against an empty tree
        diff_target = git.NULL_TREE
        # Diffs will show all files as 'A' (Added)
        diff_index = commit_obj.diff(diff_target, create_patch=False)
    elif diff_against_first_parent or len(commit_obj.parents) == 1:
        diff_target = commit_obj.parents[0]
        # Shows changes from parent to current commit
        diff_index = diff_target.diff(commit_obj, create_patch=False)
    else: # Merge commit and diff_against_first_parent is False
        # For merge commits with multiple parents, and if not diffing against the first parent,
        # you might want a combined diff or iterate through parents.
        # For simplicity here, we'll still default to the first parent if not handled explicitly.
        # Or, you could leave file_changes_list empty or raise an error.
        # print(f"Warning: Merge commit {commit_obj.hexsha[:7]} with multiple parents. Diffing against first parent.")
        diff_target = commit_obj.parents[0]
        diff_index = diff_target.diff(commit_obj, create_patch=False)
        # Alternative for merge commits:
        # diff_index = commit_obj.diff(diff_target, create_patch=False, R=True, C=True)
        # The 'C' option for combined diff is not standard in GitPython's diff method directly.
        # You might need `repo.git.diff("--cc", commit_obj.hexsha)` for raw combined diff output.

    for diff_item in diff_index:
        file_changes_list.append(create_diff_file_data(diff_item))

    return CommitData(
        hexsha=commit_obj.hexsha,
        short_sha=commit_obj.hexsha[:8], # Common practice for short SHA
        author=create_actor_data(commit_obj.author),
        authored_datetime=commit_obj.authored_datetime,
        committer=create_actor_data(commit_obj.committer),
        committed_datetime=commit_obj.committed_datetime,
        message=commit_obj.message,
        summary=commit_obj.summary,
        parents_hexsha=[p.hexsha for p in commit_obj.parents],
        file_changes=file_changes_list,
        # tree_hexsha=commit_obj.tree.hexsha,
        # stats_total_insertions=commit_obj.stats.total.get('insertions'),
        # stats_total_deletions=commit_obj.stats.total.get('deletions'),
        # stats_total_lines=commit_obj.stats.total.get('lines'),
    )


# --- Example Usage (assuming you have a repo object) ---
if __name__ == "__main__":
    repo_path = "."  # Or your repo path
    try:
        repo = git.Repo(repo_path, search_parent_directories=True)
    except git.InvalidGitRepositoryError:
        print(f"Error: '{repo_path}' is not a valid Git repository.")
        exit(1)

    # Get the latest commit
    latest_commit_obj = repo.head.commit
    print(f"Processing commit: {latest_commit_obj.hexsha}")

    # Convert to CommitData dataclass
    commit_data_instance = create_commit_data(latest_commit_obj)

    # Now you can use commit_data_instance
    print(f"\n--- CommitData Instance ---")
    print(f"SHA: {commit_data_instance.hexsha}")
    print(f"Short SHA: {commit_data_instance.short_sha}")
    print(f"Author: {commit_data_instance.author.name} <{commit_data_instance.author.email}>")
    print(f"Committer: {commit_data_instance.committer.name} <{commit_data_instance.committer.email}>")
    print(f"Committed Date: {commit_data_instance.committed_datetime.strftime('%Y-%m-%d %H:%M:%S %z')}")
    print(f"Summary: {commit_data_instance.summary}")
    print(f"Message:\n{commit_data_instance.message.strip()}")
    print(f"Parents: {commit_data_instance.parents_hexsha}")

    print(f"\nFile Changes ({len(commit_data_instance.file_changes)}):")
    if commit_data_instance.file_changes:
        for change in commit_data_instance.file_changes:
            if change.change_type_raw in ('R', 'C'):
                print(f"  - {change.action_verbose}: {change.path_from} -> {change.path_to}")
            else:
                print(f"  - {change.action_verbose}: {change.path}")
    else:
        print("  (No file changes to display with this diff strategy, e.g. empty commit or specific merge diff)")

    # Example: Find a commit that involves a rename or copy to test those paths
    # This part is for demonstration and might need adjustment based on your repo history
    print("\n--- Searching for a commit with Renames/Copies (if any) ---")
    found_special_commit = False
    for c_obj in repo.iter_commits(max_count=50): # Check last 50 commits
        temp_commit_data = create_commit_data(c_obj)
        for change in temp_commit_data.file_changes:
            if change.change_type_raw in ('R', 'C'):
                print(f"\nFound special change in commit: {temp_commit_data.short_sha}")
                print(f"  Author: {temp_commit_data.author.name}")
                print(f"  Summary: {temp_commit_data.summary}")
                print(f"  Change - {change.action_verbose}: {change.path_from} -> {change.path_to}")
                found_special_commit = True
                break
        if found_special_commit:
            break
    if not found_special_commit:
        print("No rename/copy commits found in recent history to demonstrate path_from/path_to.")

```

**Explanation:**

1.  **`ActorData`**:
    *   A simple dataclass to hold `name` and `email`. GitPython's `Commit.author` and `Commit.committer` are `Actor` objects.

2.  **`DiffFileData`**:
    *   `change_type_raw`: Stores the GitPython `Diff.change_type` (e.g., 'A', 'M').
    *   `action_verbose`: A human-readable string like "Added", "Modified".
    *   `path`: For 'A', 'D', 'M', 'T' changes, this will hold the relevant path (`b_path` for A/M/T, `a_path` for D).
    *   `path_from`, `path_to`: Specifically for 'R' (Renamed) and 'C' (Copied) changes. `path_from` comes from `Diff.rename_from` (for R) or `Diff.a_path` (for C), and `path_to` from `Diff.rename_to` (for R) or `Diff.b_path` (for C).
        *   For convenience, `path` can also be populated for R/C types, typically with `path_to`.

3.  **`CommitData`**:
    *   Holds all the top-level information from a `Commit` object.
    *   `short_sha`: Often useful for display.
    *   `author`, `committer`: Instances of `ActorData`.
    *   `summary`: The first line of the commit message (GitPython provides this as `Commit.summary`).
    *   `parents_hexsha`: A list of parent commit SHAs.
    *   `file_changes`: A list of `DiffFileData` objects representing the changes in this commit.

4.  **Helper/Factory Functions**:
    *   `ACTION_MAP`: Dictionary to map raw change types to verbose strings.
    *   `create_actor_data(actor)`: Converts a `git.Actor` to `ActorData`.
    *   `create_diff_file_data(diff_item)`: Converts a `git.Diff` (an item from a `DiffIndex`) to `DiffFileData`. It handles the logic for `path`, `path_from`, and `path_to` based on `change_type`.
    *   `create_commit_data(commit_obj, ...)`:
        *   This is the main function to convert a `git.Commit` object into your `CommitData` dataclass.
        *   **Diffing Strategy**:
            *   **Initial Commit**: Diffs against `git.NULL_TREE` (an empty tree) so all files appear as 'Added'.
            *   **Regular Commit (1 parent)**: Diffs the parent against the current commit (`parent.diff(commit_obj)`). This shows what changed *in* `commit_obj` *from* its `parent`.
            *   **Merge Commit (multiple parents)**: By default (`diff_against_first_parent=True`), it diffs against the *first parent*. This is a common way to see what a merge brought in from one branch to another. More complex merge diffs (like combined diffs `git diff --cc`) are harder to represent cleanly with simple `DiffFileData` and would require more specialized handling if needed.
        *   It iterates through the `DiffIndex` (list of `git.Diff` items) and populates `file_changes`.

**How to Use with Your Jinja2 Template:**

1.  In your Python script (like `generate_commit_report.py` from the previous example):
    *   Import these dataclasses and factory functions.
    *   Instead of passing the raw `commit_obj` and the manually constructed `file_changes_data` to the template, you would do:

        ```python
        # ... (repo and commit_obj setup) ...
        
        # Convert GitPython commit to your dataclass
        commit_data_for_template = create_commit_data(commit_to_show)

        template_data = {
            "commit_data": commit_data_for_template, # Pass the dataclass instance
            "generation_time": datetime.now().strftime('%Y-%m-%d %H:%M:%S')
        }
        html_output = template.render(template_data)
        # ... (save html_output) ...
        ```

2.  Modify your Jinja2 template (`commit_details.html.j2`):
    *   Access fields via the `commit_data` variable.

    ```html+jinja
    <!DOCTYPE html>
    <html lang="en">
    <head>
        <meta charset="UTF-8">
        <title>Commit Details: {{ commit_data.short_sha }}</title>
        {# ... your styles ... #}
    </style>
    </head>
    <body>
        <h1>Commit Details</h1>
        <table>
            <tr>
                <th>SHA</th>
                <td class="sha">{{ commit_data.hexsha }}</td>
            </tr>
            <tr>
                <th>Short SHA</th>
                <td class="sha">{{ commit_data.short_sha }}</td>
            </tr>
            <tr>
                <th>Author</th>
                <td>{{ commit_data.author.name }} &lt;{{ commit_data.author.email }}&gt;</td>
            </tr>
            <tr>
                <th>Author Date</th>
                <td>{{ commit_data.authored_datetime.strftime('%Y-%m-%d %H:%M:%S %z') }}</td>
            </tr>
            <tr>
                <th>Committer</th>
                <td>{{ commit_data.committer.name }} &lt;{{ commit_data.committer.email }}&gt;</td>
            </tr>
            <tr>
                <th>Committer Date</th>
                <td>{{ commit_data.committed_datetime.strftime('%Y-%m-%d %H:%M:%S %z') }}</td>
            </tr>
             <tr>
                <th>Summary</th>
                <td>{{ commit_data.summary }}</td>
            </tr>
            <tr>
                <th>Message</th>
                <td><pre class="commit-message">{{ commit_data.message }}</pre></td>
            </tr>
            {% if commit_data.parents_hexsha %}
            <tr>
                <th>Parents</th>
                <td>
                    {% for p_sha in commit_data.parents_hexsha %}
                        <span class="sha">{{ p_sha[:8] }}</span>{% if not loop.last %}, {% endif %}
                    {% endfor %}
                </td>
            </tr>
            {% endif %}
        </table>

        <h2>File Changes ({{ commit_data.file_changes|length }})</h2>
        {% if commit_data.file_changes %}
            <table>
                <thead>
                    <tr>
                        <th>Action</th>
                        <th>File Path</th>
                    </tr>
                </thead>
                <tbody>
                    {% for change in commit_data.file_changes %}
                    <tr>
                        <td class="action-{{ change.change_type_raw }}">{{ change.action_verbose }}</td>
                        <td class="file-path">
                            {% if change.change_type_raw == 'R' or change.change_type_raw == 'C' %}
                                {{ change.path_from }} &rarr; {{ change.path_to }}
                            {% else %}
                                {{ change.path }}
                            {% endif %}
                        </td>
                    </tr>
                    {% endfor %}
                </tbody>
            </table>
        {% else %}
            <p>No file changes in this commit (or diff strategy did not produce changes).</p>
        {% endif %}
        <hr>
        <p><small>Report generated at: {{ generation_time }}</small></p>
    </body>
    </html>
    ```

This approach decouples your data structure from the GitPython library, making your code more modular and easier to test or adapt if you ever need to change the source of your Git data.

## InitProp
1. Introduction & Purpose

This proposal outlines an initiative to implement an automated data refresh process for our User Acceptance Testing (UAT) environment. The primary goal is to ensure that our UAT environment consistently reflects a near real-time, production-quality data landscape. This will significantly improve the effectiveness of our development lifecycle, enhance testing accuracy, and ultimately reduce the incidence of post-release issues.

2. Current Challenge & Business Impact

Currently, our development and quality assurance teams are often hampered by the state of data within the UAT environment. This environment frequently contains data that is either outdated, incomplete, or does not accurately represent the complexities and variations found in our live Production environment.

This discrepancy leads to several critical challenges:

Ineffective Testing: Developers and testers cannot reliably validate new features or bug fixes against realistic data scenarios.
Delayed Issue Detection: Potential problems that are data-dependent may not surface until code is deployed to Production, leading to more complex and urgent fixes.
Reduced Development Velocity: Time is lost manually curating data or troubleshooting issues that arise from UAT data inconsistencies rather than code defects.
Increased Release Risk: Several past releases have encountered unforeseen issues directly attributable to discrepancies between UAT and Production data, impacting stability and user experience.
3. Proposed Solution: Automated Incremental Data Synchronization

We propose the development and implementation of an automated process to periodically synchronize data from designated Production staging tables to their corresponding tables in the UAT environment.

The core mechanics of this process will be as follows:

Periodic Execution: The process will run at a defined frequency (e.g., daily, nightly) to ensure UAT data remains current.
Intelligent Comparison: For each targeted table, the system will compare the latest insert date-time stamp in the Production staging table against the latest insert date-time stamp in the corresponding UAT table.
Incremental Updates: If the Production table contains more recent data, the process will extract only those records dated later than the newest record in UAT and insert them into the UAT database. This ensures efficiency by only transferring necessary data.
Prioritized Refresh: The process will first address a predefined list of 'priority' tables, ensuring that the most critical data for ongoing development and testing is refreshed first. It will then cycle through all other relevant tables within the staging schema.
4. Key Benefits & Strategic Value

The implementation of this automated data refresh process is expected to deliver significant improvements:

Enhanced Development Efficiency: Developers will have access to relevant, high-quality data, allowing them to build and unit-test features with greater confidence and speed.
Improved Testing Accuracy and Coverage: QA teams can design and execute test cases against data that closely mirrors Production, leading to more thorough validation and earlier detection of defects.
Reduced Post-Release Incidents: By identifying and resolving data-related issues during the UAT phase, we anticipate a marked decrease in bugs and unexpected behaviors following new releases.
Increased Release Confidence: With more robust UAT, the entire team will have greater assurance in the stability and correctness of code being deployed to Production.
Streamlined Development Workflow: Eliminates manual data preparation efforts and reduces friction in the development-to-testing handoff.
Better Resource Allocation: Technical teams can focus on value-added development and testing activities rather than data wrangling or fixing preventable Production issues.
5. Implementation Considerations

Identification and documentation of all relevant staging tables.
Collaboration with data owners to define the 'priority' table list.
Determination of the optimal refresh frequency.
Development and testing of the automation scripts/tools.
Monitoring and logging mechanisms for the refresh process.


<!-- Content from ExampleArgs.md -->

## Example1 arg usage
```python
import argparse
import sys
from lib.encryption_utils import DefaultEncryptionUtil

# Get the singleton instance of DefaultEncryptionUtil
encryption_util = DefaultEncryptionUtil()

def encrypt_string(algorithm, key, string):
    """
    Encrypts a string using the specified algorithm.

    :param algorithm: The encryption algorithm (aes, rsa, tea).
    :param key: The key for the encryption (if required by the algorithm).
    :param string: The string to encrypt.
    :return: The encrypted string.
    """
    if algorithm == "aes":
        return encryption_util.encrypt_aes(string)
    elif algorithm == "rsa":
        return encryption_util.encrypt_rsa(string, key) if key else encryption_util.encrypt_rsa(string)
    elif algorithm == "tea":
        return encryption_util.encrypt_tea(string, key) if key else encryption_util.encrypt_tea(string)
    else:
        raise ValueError(f"Unsupported algorithm: {algorithm}")

def decrypt_string(algorithm, key, string):
    """
    Decrypts a string using the specified algorithm.

    :param algorithm: The decryption algorithm (aes, rsa, tea).
    :param key: The key for the decryption (if required by the algorithm).
    :param string: The string to decrypt.
    :return: The decrypted string.
    """
    if algorithm == "aes":
        return encryption_util.decrypt_aes(string)
    elif algorithm == "rsa":
        return encryption_util.decrypt_rsa(string, key) if key else encryption_util.decrypt_rsa(string)
    elif algorithm == "tea":
        return encryption_util.decrypt_tea(string, key) if key else encryption_util.decrypt_tea(string)
    else:
        raise ValueError(f"Unsupported algorithm: {algorithm}")

def main():
    parser = argparse.ArgumentParser(
        description="A command-line tool for encrypting and decrypting strings."
    )

    # Add subcommands
    subparsers = parser.add_subparsers(dest="command", required=True)

    # Encrypt subcommand
    encrypt_parser = subparsers.add_parser("enc", help="Encrypt a string.")
    encrypt_parser.add_argument("--aes", action="store_true", help="Use AES encryption.")
    encrypt_parser.add_argument("--rsa", action="store_true", help="Use RSA encryption.")
    encrypt_parser.add_argument("--tea", action="store_true", help="Use TEA encryption (default if no algorithm is specified).")
    encrypt_parser.add_argument("--key", type=str, help="The key for RSA or TEA encryption (optional).")
    encrypt_parser.add_argument("string", nargs="?", help="The string to encrypt. If omitted, reads from stdin.")

    # Decrypt subcommand
    decrypt_parser = subparsers.add_parser("dec", help="Decrypt a string.")
    decrypt_parser.add_argument("--aes", action="store_true", help="Use AES decryption.")
    decrypt_parser.add_argument("--rsa", action="store_true", help="Use RSA decryption.")
    decrypt_parser.add_argument("--tea", action="store_true", help="Use TEA decryption (default if no algorithm is specified).")
    decrypt_parser.add_argument("--key", type=str, help="The key for RSA or TEA decryption (optional).")
    decrypt_parser.add_argument("string", nargs="?", help="The string to decrypt. If omitted, reads from stdin.")

    args = parser.parse_args()

    # Determine the algorithm
    algorithm = "tea"  # Default to TEA
    if args.aes:
        algorithm = "aes"
    elif args.rsa:
        algorithm = "rsa"
    elif args.tea:
        algorithm = "tea"

    # Read the string
    input_string = args.string or sys.stdin.read().strip()
    if not input_string:
        parser.error("No input string provided.")

    try:
        if args.command == "enc":
            result = encrypt_string(algorithm, args.key, input_string)
        elif args.command == "dec":
            result = decrypt_string(algorithm, args.key, input_string)
        print(result)
    except Exception as e:
        print(f"Error: {e}", file=sys.stderr)
        sys.exit(1)

if __name__ == "__main__":
    main()

```


## Hooks Example
```python
# Method 1: Using monkey patching
import json

# Store the original function
original_dumps = json.dumps

# Define our hook function
def dumps_hook(*args, **kwargs):
    print(f"Args received: {args}")
    print("JSON dumps was called!")
    return original_dumps(*args, **kwargs)

# Replace the original function with our hook
json.dumps = dumps_hook

# Now any call to json.dumps will go through our hook
result = json.dumps({"test": 123})


# Method 2: Using a decorator/wrapper
from functools import wraps
import requests

# Store original function
original_get = requests.get

# Create wrapper
def get_hook(func):
    @wraps(func)
    def wrapper(*args, **kwargs):
        print(f"HTTP GET request to: {args[0]}")
        return func(*args, **kwargs)
    return wrapper

# Apply hook
requests.get = get_hook(requests.get)

# Now any requests.get will go through our hook
# response = requests.get('https://api.example.com')


# Method 3: Using class inheritance
class MyList(list):
    def append(self, item):
        print(f"Appending item: {item}")
        super().append(item)

# Using the hooked list
my_list = MyList()
my_list.append(42)
```





<!-- Content from ExampleFlow.md -->

## Relflow
Below is a complete markdown document that covers the design, operations, diff capture, error handling, and flow diagram for your release system. You can use this directly in a GitHub wiki page.

---

```markdown
# Release System Design Document

This document outlines the design for a release system that manages deployments across multiple environment tiers (dev, qa, uat, prod) on Linux hosts. The system leverages a dedicated staging environment, Git operations, and detailed logging and diff capture to ensure robust and auditable releases.

---

## 1. Overview

- **Purpose:**  
  To safely deploy updates from a Bitbucket repository with multiple branches (one per environment tier) into a live file system, while providing backup, rollback, and detailed reporting.

- **Staging Environment:**  
  Each host includes a dedicated staging file system that mirrors the live file system structure. This staging area contains extra directories for release scripts, backups, logs, and execution files.

- **Repository Structure:**  
  The Bitbucket repository contains:
  - **Deployable Files:** Files that are copied to the live file system.
  - **Execution Files:** Files executed directly from the staging area (located in a dedicated sub-directory).

- **Key Features:**
  - Use of the `ENVIROMENT` environment variable to determine the correct branch (e.g., `prod` → `prod-release`).
  - Single entry-point shell script with locking to prevent concurrent releases.
  - Detailed diff capture for modified files; simple logs for added and deleted files.
  - Post-deployment scanning to set executable permissions on files containing a shebang (`#!`).
  - Comprehensive logging and report generation.
  - Rollback capability using backups if a release error occurs.

---

## 2. Environment & Branch Determination

- The target environment is specified via the `ENVIROMENT` variable (values can be `dev`, `qa`, `uat`, or `prod`).
- The corresponding release branch is constructed using this environment value:
  
  **Pseudo Code:**
  ```pseudo
  env_tier = getenv("ENVIROMENT")      // e.g., "prod"
  release_branch = env_tier + "-release" // results in "prod-release"
  ```

---

## 3. Single Entry-Point & Concurrency Check

- A single shell script triggers the release process.
- A lock file (or PID file) ensures that multiple instances of the script are not executed concurrently.

  **Pseudo Code:**
  ```pseudo
  lock_file = "/staging/releases/lockfile.pid"
  if exists(lock_file):
      exit("Release script already running.")
  write_pid(lock_file, current_process_id())
  ```

- **Cleanup:**  
  The lock file is removed at the end of the process (or after a rollback).

---

## 4. Staging Directories & Repository Setup

### Directory Structure
- **Base Staging Path:** `/staging/releases`
- **Repository Clone Directory:** `/staging/releases/repo`
- **Backups Directory:** `/staging/releases/backups/YYYYMMDD_HHMMSS`
- **Logs Directory:** `/staging/releases/logs/YYYYMMDD_HHMMSS`

  **Pseudo Code:**
  ```pseudo
  base_staging_path = "/staging/releases"
  repo_path = base_staging_path + "/repo"
  backups_path = base_staging_path + "/backups/" + current_timestamp()
  logs_path = base_staging_path + "/logs/" + current_timestamp()

  create_directory(repo_path)
  create_directory(backups_path)
  create_directory(logs_path)
  ```

### Repository Management
- **Cloning/Updating:**
  - If the repository does not exist in the staging area, clone it from Bitbucket.
  - Otherwise, update (fetch and reset) the repository on the target branch.
  
  **Pseudo Code:**
  ```pseudo
  if not exists(repo_path):
      clone_repository(bitbucket_repo_url, repo_path)
  else:
      cd repo_path
      git_fetch_remote()
      checkout_branch(release_branch)
      git_reset_to_remote(release_branch)
  ```

- **Commit Comparison & Diff Calculation:**  
  Compare the previously deployed commit with the current commit to generate a diff of changed files.
  
  **Pseudo Code:**
  ```pseudo
  previous_commit = read_previous_commit(repo_path)
  current_commit = get_current_commit_id(repo_path)

  if current_commit == previous_commit:
      log("No changes found. Release complete.", logs_path)
      exit()
  
  diff_files = get_git_diff(previous_commit, current_commit)
  ```

---

## 5. File Operations & Diff Capture

For every file in the diff list, the release process handles operations as follows:

### Modified Files
- **Operations:**
  - Backup the live file.
  - Copy the new file from the staging repository to the live system.
  - Capture the diff between the backed-up (old) file and the new file.
- **Reporting:**  
  The diff output is recorded and included in the report for modified files.

### Added & Deleted Files
- **Added Files:**  
  - If the file already exists in the live system, back it up.
  - Copy the new file and log the addition.
  - *Diff capture is not required.*
- **Deleted Files:**  
  - Backup the file from the live system.
  - Delete the file and log the deletion.
  - *Diff capture is not required.*

### Renamed Files
- Treat renames as a combination of deletion (old name) and addition (new name).
- Optionally, capture the diff between the backup (of the old file) and the new version.

  **Pseudo Code:**
  ```pseudo
  for each file in diff_files:
      source_path = repo_path + "/" + file.relative_path
      live_path   = live_base_path + "/" + file.relative_path

      if file.status == "M":  // Modified
          backup(live_path, backups_path)
          copy_file(source_path, live_path)
          diff_output = run_diff(backup_file, source_path)
          log_diff(file.relative_path, diff_output, logs_path)
          log("Modified: " + file.relative_path, logs_path)

      else if file.status == "A":  // Added
          if exists(live_path):
              backup(live_path, backups_path)
          copy_file(source_path, live_path)
          log("Added: " + file.relative_path, logs_path)

      else if file.status == "D":  // Deleted
          if exists(live_path):
              backup(live_path, backups_path)
              delete_file(live_path)
              log("Deleted: " + file.relative_path, logs_path)

      else if file.status == "R":  // Renamed
          old_live_path = live_base_path + "/" + file.old_path
          new_live_path = live_base_path + "/" + file.new_path
          if exists(old_live_path):
              backup(old_live_path, backups_path)
              delete_file(old_live_path)
              log("Renamed (old deleted): " + file.old_path, logs_path)
          copy_file(repo_path + "/" + file.new_path, new_live_path)
          diff_output = run_diff(backup_of_old_file, repo_path + "/" + file.new_path)
          log_diff(file.new_path, diff_output, logs_path)
          log("Renamed (new added): " + file.new_path, logs_path)
  ```

---

## 6. Execution-Only Files

- **Purpose:**  
  Files intended for execution are isolated within a dedicated directory (e.g., `/staging/releases/repo/execution`). They are not deployed to the live file system.

- **Operation:**  
  Execute these files directly from the staging area and log their execution.
  
  **Pseudo Code:**
  ```pseudo
  execution_files = list_directory(repo_path + "/execution")
  for each exec_file in execution_files:
      execute_file(exec_file)
      log("Executed file: " + exec_file.relative_path, logs_path)
  ```

---

## 7. Post-Deployment Processing

- **Executable Permissions:**  
  Scan the live file system for files that begin with a shebang (`#!`). For each file found:
  - Check if it has executable permission.
  - If not, set the file as executable.
  - Log the action.
  
  **Pseudo Code:**
  ```pseudo
  files_in_live = traverse_directory(live_base_path)
  for each file in files_in_live:
      first_line = read_first_line(file)
      if first_line begins with "#!":
          if not is_executable(file):
              set_executable(file)
              log("Set executable: " + file.relative_path, logs_path)
  ```

---

## 8. Report Generation

After the file operations, generate a detailed report that includes:

- The previous and current commit IDs.
- A summary of operations:
  - **Modified Files:**  
    File name, operation, and the captured diff.
  - **Added & Deleted Files:**  
    File name and operation.
  - **Renamed Files:**  
    Both the deletion (old file) and the addition (new file), with an optional diff.
- Any errors encountered.
- A list of backup files created.

  **Pseudo Code:**
  ```pseudo
  report = {
      "previous_commit": previous_commit,
      "current_commit": current_commit,
      "operations": []
  }
  
  for each file in diff_files:
      if file.status == "M":
          report.operations.append({
              "file": file.relative_path,
              "operation": "Modified",
              "diff": get_logged_diff(file.relative_path)
          })
      else if file.status == "A":
          report.operations.append({
              "file": file.relative_path,
              "operation": "Added"
          })
      else if file.status == "D":
          report.operations.append({
              "file": file.relative_path,
              "operation": "Deleted"
          })
      else if file.status == "R":
          report.operations.append({
              "old_file": file.old_path,
              "new_file": file.new_path,
              "operation": "Renamed",
              "diff": get_logged_diff(file.new_path)
          })
  
  write_report_to_file(report, logs_path + "/release_report.txt")
  ```

---

## 9. Error Handling & Rollback

- **Error Detection:**  
  Wrap critical operations in error handling routines. If an error occurs, log the error and initiate a rollback.
  
- **Rollback Mechanism:**  
  A separate script or function restores the live file system using the backup files.

  **Pseudo Code:**
  ```pseudo
  try:
      perform_file_operations(diff_files)
  catch (Exception error):
      log("Error encountered: " + error.message, logs_path)
      execute_rollback(backups_path, live_base_path)
      log("Rollback completed due to error.", logs_path)
      exit_with_error()
  ```

---

## 10. Cleanup & Exit

- After a successful release or rollback:
  - Remove the lock file.
  - Exit with an appropriate status code (success or failure).

---

## 11. Flow Diagram
Attached


---

## 12. Summary

This design provides a robust release process that:
- Uses a single, lock-protected entry point.
- Leverages Git comparisons to identify and process file changes.
- Captures detailed diffs for modified files and logs basic operations for added/deleted files.
- Ensures that execution-specific files are run from a dedicated area.
- Post-processes the live system to set executable permissions for scripts.
- Generates comprehensive logs and a final release report.
- Implements error handling and an automated rollback mechanism to maintain system integrity.

This document can be extended in the future—for example, to incorporate email notifications for release reports or additional validation steps.

---

*This document is intended to serve as a reference for the release system design and is suitable for use on your GitHub Wiki.*
``` 

---

Feel free to modify any section to fit your organization's standards or additional requirements.

![relflow](images/RelProc.png)

![RelProd Image](https://github.com/rogercuddy/worvbase/wiki/images/RelProc.png)