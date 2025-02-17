[Rel Flow](#relflow)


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

Below is a Mermaid diagram that visually represents the entire release process. Paste this code into a Mermaid-enabled environment to view the diagram:

```mermaid
flowchart TD
    A[Start Release Script]
    B[Check for running instance (lock file)]
    C{Instance running?}
    D[Exit Release Script]
    E[Create lock file]
    F[Read ENVIROMENT variable]
    G[Map environment to branch (e.g., "prod" → "prod-release")]
    H[Prepare staging directories<br/>(repo, backups, logs)]
    I[Clone/Update repository in staging area]
    J[Checkout target branch]
    K[Compare commit IDs]
    L{Changes detected?}
    M[Log "No changes", exit]
    N[Determine diff list<br/>(added, modified, deleted, renamed)]
    O[Process each file from diff]
    P[For Added files:<br/>- [Optional] Backup if exists<br/>- Copy new file<br/>- Log addition]
    Q[For Modified files:<br/>- Backup current live file<br/>- Copy new file<br/>- Capture diff<br/>- Log change with diff]
    R[For Deleted files:<br/>- Backup current live file<br/>- Delete file<br/>- Log deletion]
    S[For Renamed files:<br/>- Backup & delete old file<br/>- Copy new file<br/>- (Optional) Capture diff<br/>- Log rename]
    T[Process execution-only files<br/>(Execute from staging area)]
    U[Post-deployment:<br/>Scan live system for shebang<br/>Set executable permissions]
    V[Generate detailed release report<br/>(Include diffs for modifications)]
    W[Remove lock file]
    X[Exit Release Script Successfully]
    Y{Error detected during operations?}
    Z[Execute rollback:<br/>Restore backups]

    A --> B
    B --> C
    C -- Yes --> D
    C -- No --> E
    E --> F
    F --> G
    G --> H
    H --> I
    I --> J
    J --> K
    K --> L
    L -- No --> M
    L -- Yes --> N
    N --> O
    O -- File is "Added" --> P
    O -- File is "Modified" --> Q
    O -- File is "Deleted" --> R
    O -- File is "Renamed" --> S
    P --> Y
    Q --> Y
    R --> Y
    S --> Y
    Y -- Yes --> Z
    Y -- No --> T
    T --> U
    U --> V
    V --> W
    W --> X
```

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