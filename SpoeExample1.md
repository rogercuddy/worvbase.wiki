Below is an updated design outline for your release system based on your clarifications. This outline includes the high-level flow, the operations needed, and pseudo code snippets where appropriate. Please review each section and let me know if further adjustments are needed.

---

## Overview

The release system will be driven by a single entry-point shell script that will:

1. **Determine the Environment & Branch:**  
   Use the `ENVIROMENT` environment variable (which will be one of `dev`, `qa`, `uat`, or `prod`) to map to the corresponding Bitbucket branch (e.g., `dev-release`).

2. **Prepare the Dedicated Staging Area:**  
   Use a separate and dedicated staging file system (which is present on every host) that mirrors the live file system layout—with extra areas for release scripts and backup/log storage.

3. **Repository Management:**  
   Clone (or update) the Bitbucket repository into the staging area. The repository has two main areas:
   - **Deployment files:** Files that will be deployed (copied or removed) in the live file system.
   - **Execution files:** Files meant to be executed directly from the staging area but not deployed to the live file system.

4. **Detect Changes via Git:**  
   Compare the current commit ID in the staging repository with the remote commit (or with the previously deployed commit) to determine which files have been added, modified, deleted, or renamed.

5. **File Operations:**  
   For each file change:
   - **Backup:** Before making any changes on the live system, backup the file into a timestamped backup directory under the staging area.
   - **Deploy or Remove:**  
     - **Added/Modified Files:** Copy the new file from staging to the live location.  
     - **Deleted Files:** Remove from the live system (after backing up).  
     - **Renamed Files:** Treat as both a deletion (old name) and an addition (new file).

6. **Post-Deployment Processing:**  
   - **Executable Check:** Scan the live file system for all files that contain a shebang (`#!`) and ensure they have executable permission.
   - **Report Generation:** Generate a detailed report of all actions taken (file operations, backups made, errors, and the commit details).

7. **Error Handling & Rollback:**  
   In the event of a release failure, a separate rollback script (or an integrated rollback routine) will use the backups to restore the live file system to its previous state.

8. **Concurrency Safeguard:**  
   The entry-point shell script checks for an existing instance (via a lock file or PID check) and prevents duplicate releases from running concurrently.

---

## High-Level Flow Diagram

Below is a conceptual flow:

```
[Start Release Script]
        │
        ▼
[Check for running instance]
        │   (exit if one exists)
        ▼
[Determine Environment from ENVIROMENT variable]
        │
        ▼
[Map environment to branch (e.g., prod -> prod-release)]
        │
        ▼
[Prepare staging directories]
        │   - Create timestamped backup and log directories under staging path
        ▼
[Clone/Update repository in staging area]
        │
        ▼
[Checkout the target branch and compare commit IDs]
        │
        ▼
[Determine diff (added, modified, deleted, renamed files)]
        │
        ▼
[Iterate over diff list and perform operations]
        │    ├── Backup existing files to backup directory
        │    ├── Deploy new/modified files to live system
        │    └── Remove deleted files from live system
        ▼
[Execute staging-area files (if they are in the execution area)]
        │
        ▼
[Post-Deployment: Set executable flag on live files with a shebang]
        │
        ▼
[Generate and store release report in log directory]
        │
        ▼
[Release Completed Successfully]
        │
        ▼
[Exit]
```

---

## Detailed Design Steps

### 1. Environment & Branch Determination

- **Read the Environment:**  
  Retrieve the value of the `ENVIROMENT` environment variable.  
- **Map to Branch:**  
  Assuming the branch naming convention is simply `<env>-release`, you can determine the branch like this:

  ```pseudo
  env_tier = getenv("ENVIROMENT")    // e.g., "prod"
  release_branch = env_tier + "-release"  // e.g., "prod-release"
  ```

### 2. Single Entry-Point and Concurrency Check

- **Lock File or PID Check:**  
  The release script should check if an instance is already running.

  ```pseudo
  lock_file = "/staging/releases/lockfile.pid"

  if exists(lock_file):
      exit("Release script already running.")

  write_pid(lock_file, current_process_id())
  ```

- **Cleanup Lock:**  
  At the end of the execution (and on error, after rollback), remove the lock file.

### 3. Prepare Staging Directories

- **Directory Setup:**  
  The staging area should have a similar structure to the live file system plus extra directories for scripts, backups, and logs.

  ```pseudo
  base_staging_path = "/staging/releases"
  repo_path = base_staging_path + "/repo"
  backups_path = base_staging_path + "/backups/" + current_timestamp()
  logs_path = base_staging_path + "/logs/" + current_timestamp()

  create_directory(repo_path)
  create_directory(backups_path)
  create_directory(logs_path)
  ```

### 4. Manage the Git Repository

- **Clone or Update:**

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
  Maintain a record of the last deployed commit ID in a state file, or query the current state from the repository if needed.

  ```pseudo
  previous_commit = read_previous_commit(repo_path)
  current_commit = get_current_commit_id(repo_path)

  if current_commit == previous_commit:
      log("No changes found. Release complete.", logs_path)
      exit()
  
  diff_files = get_git_diff(previous_commit, current_commit)
  ```

### 5. File Operations Based on Diff

For every file in the diff list, perform these actions:

- **General File Operation Pseudocode:**

  ```pseudo
  for each file in diff_files:
      source_path = repo_path + "/" + file.relative_path
      live_path = "/live_base" + "/" + file.relative_path

      if file.status == "A":  // Added
          if exists(live_path):
              backup(live_path, backups_path)
          copy_file(source_path, live_path)
          log("Added: " + file.relative_path, logs_path)

      else if file.status == "M":  // Modified
          backup(live_path, backups_path)
          copy_file(source_path, live_path)
          log("Modified: " + file.relative_path, logs_path)

      else if file.status == "D":  // Deleted
          if exists(live_path):
              backup(live_path, backups_path)
              delete_file(live_path)
              log("Deleted: " + file.relative_path, logs_path)

      else if file.status == "R":  // Renamed
          // file.old_path and file.new_path are provided
          old_live_path = "/live_base" + "/" + file.old_path
          new_live_path = "/live_base" + "/" + file.new_path
          if exists(old_live_path):
              backup(old_live_path, backups_path)
              delete_file(old_live_path)
              log("Removed old file: " + file.old_path, logs_path)
          copy_file(repo_path + "/" + file.new_path, new_live_path)
          log("Added renamed file: " + file.new_path, logs_path)
  ```

> **Note:**  
> The deployment part only covers files that are to be deployed to the live file system. Files in the _execution area_ should be handled separately. They are simply executed in the staging environment.

### 6. Execution-Only Files

- **Execution Area:**  
  These files are in a dedicated directory (for example, `/staging/releases/repo/execution`). They are never copied to the live file system. Instead, they are executed directly.

  ```pseudo
  execution_files = list_directory(repo_path + "/execution")
  for each exec_file in execution_files:
      // Optionally, check if the file is valid and/or has a shebang
      execute_file(exec_file)
      log("Executed file: " + exec_file.relative_path, logs_path)
  ```

### 7. Post-Deployment Processing for Executable Permissions

- **Scan and Set Executable Permissions:**  
  Once deployment is complete, traverse the live file system (or at least directories where executable scripts reside) and check for files starting with a shebang.

  ```pseudo
  files_in_live = traverse_directory("/live_base")
  for each file in files_in_live:
      first_line = read_first_line(file)
      if first_line starts with "#!":
          if not is_executable(file):
              set_executable(file)
              log("Set executable: " + file.relative_path, logs_path)
  ```

### 8. Report Generation

- **Compile Report:**  
  The report should include:
  - The previous and current commit IDs.
  - Summary of file operations (number of adds, modifies, deletions, renames).
  - Any errors encountered.
  - List of backup files.
  
  ```pseudo
  report = generate_report(previous_commit, current_commit, diff_files, logs_path)
  write_file(logs_path + "/release_report.txt", report)
  ```

### 9. Error Handling & Rollback

- **Error Detection:**  
  Wrap critical file operations within try-catch blocks.

  ```pseudo
  try:
      perform_file_operations(diff_files)
  catch error:
      log("Error encountered: " + error.message, logs_path)
      execute_rollback(backups_path, live_base)
      log("Rollback completed due to error.", logs_path)
      exit_with_code(1)
  ```

- **Rollback Script:**  
  A dedicated script (or function) reads from the last created backup directory and restores affected live files.

### 10. Cleanup & Exit

- **Cleanup:**  
  Remove the lock file on successful completion or after a rollback.
- **Exit:**  
  Exit the script logging the final status.

---

## Final Considerations

1. **Environment Variable Usage:**  
   Since the `ENVIROMENT` variable is available, it simplifies branch mapping, and you can enforce a naming convention (`${ENVIROMENT}-release`) to determine the target branch.  

2. **Separation of Execution Files:**  
   Ensure that the repository clearly separates execution-only files from deployable files (e.g., a distinct sub-directory). This avoids confusion during copy operations.

3. **Single Point Entry & Locking:**  
   The shell script’s locking mechanism (via a file or PID check) is central to avoiding concurrent executions given that multiple teams may trigger releases.

4. **Testing and Safety:**  
   It might be useful to implement a “dry run” mode where the operations are logged but not executed. This can be particularly helpful when testing the rollback procedure.

---

This design should meet your requirements for isolating the staging and live file systems, handling file differences based on git diff, managing backup and rollback, executing specific files directly from the staging area, and ensuring that executable scripts in the live area have proper permissions after deployment.

Let me know if you’d like additional details on any particular component or further refinement before moving to code implementation.


## 1
#!/bin/bash
#
# lib_logging.sh
#
# This library provides logging functions for recording information,
# warnings, errors, and debug messages.
#
# Functions:
#   log_info  - Logs an informational message.
#   log_warn  - Logs a warning message.
#   log_error - Logs an error message (written to stderr).
#   log_debug - Logs a debug message if DEBUG mode is enabled.
#

# Log an informational message.
function log_info() {
    local message="$1"
    echo "$(date '+%Y-%m-%d %H:%M:%S') [INFO] ${message}" | tee -a "$LOG_FILE"
}

# Log a warning message.
function log_warn() {
    local message="$1"
    echo "$(date '+%Y-%m-%d %H:%M:%S') [WARN] ${message}" | tee -a "$LOG_FILE"
}

# Log an error message to stderr.
function log_error() {
    local message="$1"
    echo "$(date '+%Y-%m-%d %H:%M:%S') [ERROR] ${message}" | tee -a "$LOG_FILE" >&2
}

# Log a debug message if DEBUG is set to "true".
function log_debug() {
    local message="$1"
    if [ "$DEBUG" = "true" ]; then
        echo "$(date '+%Y-%m-%d %H:%M:%S') [DEBUG] ${message}" | tee -a "$LOG_FILE"
    fi
}
