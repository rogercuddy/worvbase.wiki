[Release Tool](#release-tool)  
[Generate Test FIles](#generate-test-files)  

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