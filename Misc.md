[Trans Final](#transfinal)  
[Transient](#transient)  
[Set X Shebang](#setxshebang)  
[Find profile](#findprofile)  
[Shell Fragments 1](#shellfragments1)  
[Example Story/AC](#example1)  
[Map Vim Font Size ](#vimfontsize)  
[Bash script header](#bashscriptheader)  
[Git Util block 1](#gitutil1)  
[Log Lib](#loglib)  

```text

I had the pleasure of working with John for the past two years, where he consistently demonstrated exceptional technical expertise and adaptability. John spearheaded the migration of a complex Perl codebase to Python and revamped a J2EE application using Flask and JavaScript. He also designed and implemented a test suite with full multiprocessor support, reducing the run time for large codebase tests from multiple hours to less than 15 minutes. His work on integrating the code with our database, ensuring seamless data extracts to various downstream systems, was particularly impressive. John's ability to communicate complex technical topics with team members at all levels, along with his quick mastery of new technologies and mentorship of junior engineers, made him an invaluable member of both the Prometheans and Novatores teams.
```

## TransFinal
```bash
#!/bin/bash

# Function to handle modified files
handle_modified() {
    local apps_file="$1"
    local staging_file="$2"
    local backup_file="$3"

    if [[ ! -f "$apps_file" ]]; then
        log_debug "$apps_file is new so will skip doing a diff"
        return
    fi

    if [[ "$apps_file" == *"release_cidw"* || "$apps_file" == *"CIDW/bin"* || "$apps_file" == *"Jenkinsfile"* ]]; then
        log_debug "Not copying $apps_file because it wouldn't make sense"
        return
    fi

    check_and_set_group_write_perms "$apps_file"

    log_debug "Backing up $apps_file to $backup_file"
    mkdir -p "$(dirname "$backup_file")"
    if ! cp "$apps_file" "$backup_file"; then
        log_debug "Failed to backup $apps_file"
        exit 1
    fi

    log_debug "Diff between $staging_file and $apps_file:"
    diff "$staging_file" "$apps_file" | tee -a "$LOG_FILE"

    if [[ "$DRY_RUN" == false ]]; then
        mkdir -p "$(dirname "$apps_file")"
        check_and_set_group_write_perms "$apps_file"
        if ! cp "$staging_file" "$apps_file"; then
            log_error "Failed to update $apps_file"
            exit 1
        fi
        #TODO:Fixthis convert_and_set_permissions "$apps_file"
        log_info "Updated $apps_file"
    fi
}

# Function to handle added files
handle_added() {
    local apps_file="$1"
    local staging_file="$2"

    if [[ "$DRY_RUN" == false ]]; then
        mkdir -p "$(dirname "$apps_file")"
        check_and_set_group_write_perms "$apps_file"
        if ! cp "$staging_file" "$apps_file"; then
            log_error "Failed to add $apps_file"
            exit 1
        fi
        #TODO:Fixthis convert_and_set_permissions "$apps_file"
        log_info "Added $apps_file"
    fi
}

# Function to handle deleted files
handle_deleted() {
    local apps_file="$1"

    if [[ "$DRY_RUN" == false ]]; then
        check_and_set_group_write_perms "$apps_file"
        if ! rm "$apps_file"; then
            log_error "Failed to delete $apps_file"
            exit 1
        fi
        log_debug "Deleted $apps_file"
    fi
}

# Function to handle renamed files
handle_renamed() {
    local apps_file="$1"
    local staging_file="$2"
    local old_file="$3"

    local old_apps_file="/cdwapps/CIDW/$old_file"

    if [[ "$DRY_RUN" == false ]]; then
        check_and_set_group_write_perms "$old_apps_file"
        if ! mv "$old_apps_file" "$apps_file"; then
            log_error "Failed to rename $old_apps_file to $apps_file"
            exit 1
        fi
        log_info "Renamed $old_apps_file to $apps_file"
        # Apply any modifications to the renamed file
        if ! cp "$staging_file" "$apps_file"; then
            log_error "Failed to update renamed file $apps_file"
            exit 1
        fi
        #TODO:Fixthis convert_and_set_permissions "$apps_file"
    fi
}

# Function to handle copied files
handle_copied() {
    local apps_file="$1"
    local staging_file="$2"

    if [[ "$DRY_RUN" == false ]]; then
        mkdir -p "$(dirname "$apps_file")"
        check_and_set_group_write_perms "$apps_file"
        if ! cp "$staging_file" "$apps_file"; then
            log_error "Failed to copy $apps_file"
            exit 1
        fi
        #TODO:Fixthis convert_and_set_permissions "$apps_file"
        log_info "Copied $apps_file"
    fi
}

# Function to handle type-changed files
handle_type_changed() {
    local apps_file="$1"
    local staging_file="$2"

    if [[ "$DRY_RUN" == false ]]; then
        check_and_set_group_write_perms "$apps_file"
        if ! rm -f "$apps_file" && cp -P "$staging_file" "$apps_file"; then
            log_error "Failed to update type-changed file $apps_file"
            exit 1
        fi
        #TODO:Fixthis convert_and_set_permissions "$apps_file"
        log_info "Updated type-changed file $apps_file"
    fi
}

# Function to handle unmerged files
handle_unmerged() {
    local apps_file="$1"

    log_error "Unmerged file detected: $apps_file"
    log_error "Please resolve conflicts manually and run the script again."
    exit 1
}

# Main loop to process changes
while read -r change; do
    action=$(echo "$change" | awk '{print $1}')
    file=$(echo "$change" | awk '{print $2}')
    apps_file="/cdwapps/CIDW/$file"
    staging_file="/cdwapps/staging/$file"
    backup_file="$BACKUP_DIR/$file"

    case $action in
        M) handle_modified "$apps_file" "$staging_file" "$backup_file" ;;
        A) handle_added "$apps_file" "$staging_file" ;;
        D) handle_deleted "$apps_file" ;;
        R) 
            old_file=$(echo "$change" | awk '{print $3}')
            handle_renamed "$apps_file" "$staging_file" "$old_file" 
            ;;
        C) handle_copied "$apps_file" "$staging_file" ;;
        T) handle_type_changed "$apps_file" "$staging_file" ;;
        U) handle_unmerged "$apps_file" ;;
        *) log_debug "Unknown action $action for file $file" ;;
    esac
done <<< "$CHANGED_FILES"

```

## Transient
```bash
# Update /apps directory based on changes
while read -r change; do
    action=$(echo "$change" | awk '{print $1}')
    file=$(echo "$change" | awk '{print $2}')
    apps_file="/cdwapps/CIDW/$file"
    staging_file="/cdwapps/staging/$file"
    backup_file="$BACKUP_DIR/$file"

    case $action in
        M)
            # Modified files
            if [[ -f "$apps_file" ]]; then
                if [[ "$apps_file" == *"release_cidw"* || "$apps_file" == *"CIDW/bin"* || "$apps_file" == *"Jenkinsfile"* ]]; then
                    log_debug "Not copying $apps_file because it wouldn't make sense"
                    break
                fi
                check_and_set_group_write_perms "$apps_file"
                if [[ -f "$apps_file" ]]; then
                    log_debug "Backing up $apps_file to $backup_file"
                    mkdir -p "$(dirname "$backup_file")"
                    if ! cp "$apps_file" "$backup_file"; then
                        log_debug "Failed to backup $apps_file"
                        exit 1
                    fi
                fi
                if [[ -f "$apps_file" ]]; then
                    log_debug "Diff between $staging_file and $apps_file:"
                    diff "$staging_file" "$apps_file" | tee -a "$LOG_FILE"
                else
                    log_debug "$apps_file is new so will skip doing a diff"
                fi
                if [[ "$DRY_RUN" == false ]]; then
                    mkdir -p "$(dirname "$apps_file")"
                    check_and_set_group_write_perms "$apps_file"
                    if ! cp "$staging_file" "$apps_file"; then
                        log_error "Failed to update $apps_file"
                        exit 1
                    fi
                    #TODO:Fixthis convert_and_set_permissions "$apps_file"
                    log_info "Updated $apps_file"
                fi
            fi
            ;;
        A)
            # Added files
            if [[ "$DRY_RUN" == false ]]; then
                mkdir -p "$(dirname "$apps_file")"
                check_and_set_group_write_perms "$apps_file"
                if ! cp "$staging_file" "$apps_file"; then
                    log_error "Failed to add $apps_file"
                    exit 1
                fi
                #TODO:Fixthis convert_and_set_permissions "$apps_file"
                log_info "Added $apps_file"
            fi
            ;;
        D)
            # Deleted files
            if [[ "$DRY_RUN" == false ]]; then
                check_and_set_group_write_perms "$apps_file"
                if ! rm "$apps_file"; then
                    log_error "Failed to delete $apps_file"
                    exit 1
                fi
                log_debug "Deleted $apps_file"
            fi
            ;;
        R)
            # Renamed files
            old_file=$(echo "$change" | awk '{print $3}')
            old_apps_file="/cdwapps/CIDW/$old_file"
            if [[ "$DRY_RUN" == false ]]; then
                check_and_set_group_write_perms "$old_apps_file"
                if ! mv "$old_apps_file" "$apps_file"; then
                    log_error "Failed to rename $old_apps_file to $apps_file"
                    exit 1
                fi
                log_info "Renamed $old_apps_file to $apps_file"
                # Apply any modifications to the renamed file
                if ! cp "$staging_file" "$apps_file"; then
                    log_error "Failed to update renamed file $apps_file"
                    exit 1
                fi
                #TODO:Fixthis convert_and_set_permissions "$apps_file"
            fi
            ;;
        C)
            # Copied files
            if [[ "$DRY_RUN" == false ]]; then
                mkdir -p "$(dirname "$apps_file")"
                check_and_set_group_write_perms "$apps_file"
                if ! cp "$staging_file" "$apps_file"; then
                    log_error "Failed to copy $apps_file"
                    exit 1
                fi
                #TODO:Fixthis convert_and_set_permissions "$apps_file"
                log_info "Copied $apps_file"
            fi
            ;;
        T)
            # Type-changed files
            if [[ "$DRY_RUN" == false ]]; then
                check_and_set_group_write_perms "$apps_file"
                if ! rm -f "$apps_file" && cp -P "$staging_file" "$apps_file"; then
                    log_error "Failed to update type-changed file $apps_file"
                    exit 1
                fi
                #TODO:Fixthis convert_and_set_permissions "$apps_file"
                log_info "Updated type-changed file $apps_file"
            fi
            ;;
        U)
            # Unmerged files
            log_error "Unmerged file detected: $apps_file"
            log_error "Please resolve conflicts manually and run the script again."
            exit 1
            ;;
        *)
            log_debug "Unknown action $action for file $file"
            ;;
    esac
done <<< "$CHANGED_FILES"
```


## SetXShebang
```bash
#!/bin/bash

# Function: set_executable_for_shebang
# Description: Iterates over files in a given directory, converts Windows line endings to Unix,
#              and sets executable permissions for files with a shebang.
# Arguments:
#   $1 - Directory path to process
# Usage: set_executable_for_shebang "/path/to/directory"

set_executable_for_shebang() {
    local dir="$1"
    local no_permission=()
    local converted_files=()

    # Check if the provided path is a valid directory
    if [ ! -d "$dir" ]; then
        echo "Error: '$dir' is not a valid directory."
        return 1
    fi

    # Iterate over all files in the directory and subdirectories
    while IFS= read -r -d '' file; do
        if [ -f "$file" ]; then
            # Check for Windows line endings
            if file "$file" | grep -q "CRLF line terminators"; then
                if sed -i 's/\r$//' "$file" 2>/dev/null; then
                    converted_files+=("$file")
                else
                    no_permission+=("$file (line ending conversion failed)")
                fi
            fi

            # Check for shebang and set executable permission
            if head -n1 "$file" | grep -q '^#!'; then
                if ! chmod +x "$file" 2>/dev/null; then
                    no_permission+=("$file (chmod failed)")
                fi
            fi
        fi
    done < <(find "$dir" -type f -print0)

    # Report files converted from Windows to Unix line endings
    if [ ${#converted_files[@]} -gt 0 ]; then
        echo "The following files were converted from Windows to Unix line endings:"
        printf '%s\n' "${converted_files[@]}"
    fi

    # Report files with permission issues
    if [ ${#no_permission[@]} -gt 0 ]; then
        echo "The following files had permission issues:"
        printf '%s\n' "${no_permission[@]}"
    fi
}

# Usage example:
# set_executable_for_shebang "/path/to/directory"

# test function
#!/bin/bash

# Script: create_test_files.sh
# Description: Creates a set of test files for the set_executable_for_shebang function.
#              This script generates various file types with different attributes
#              (shebangs, line endings, permissions) in a test directory.
# Usage: sudo ./create_test_files.sh

# Create test directory
test_dir="TestShebangFunc"
mkdir -p "$test_dir"

# Function: create_file
# Description: Creates a file with specific content and line ending
# Arguments:
#   $1 - Filename
#   $2 - File content
#   $3 - Line ending type ("windows" or "unix")
create_file() {
    local filename="$1"
    local content="$2"
    local line_ending="$3"

    if [ "$line_ending" = "windows" ]; then
        echo -en "$content\r\n" > "$filename"
    else
        echo -n "$content" > "$filename"
    fi
}

# Change to the test directory
cd "$test_dir"

# Create test files

# 1. File with shebang, Unix line endings
create_file "unix_shebang.sh" "#!/bin/bash\necho 'Hello, World!'" "unix"

# 2. File with shebang, Windows line endings
create_file "windows_shebang.sh" "#!/bin/bash\r\necho 'Hello, World!'" "windows"

# 3. File without shebang, Unix line endings
create_file "unix_no_shebang.txt" "This is a regular file." "unix"

# 4. File without shebang, Windows line endings
create_file "windows_no_shebang.txt" "This is a regular file with Windows line endings." "windows"

# 5. Empty file
touch "empty_file.txt"

# 6. File with shebang, mixed line endings
create_file "mixed_line_endings.sh" "#!/bin/bash\necho 'Line 1'\r\necho 'Line 2'" "unix"

# 7. File with non-standard shebang
create_file "python_script.py" "#!/usr/bin/env python3\nprint('Hello from Python!')" "unix"

# 8. File with shebang, no execute permission
create_file "no_exec_perm.sh" "#!/bin/bash\necho 'No execute permission'" "unix"
chmod -x "no_exec_perm.sh"

# 9. File with shebang, no write permission (root ownership required)
create_file "no_write_perm.sh" "#!/bin/bash\necho 'No write permission'" "unix"
sudo chown root:root "no_write_perm.sh"
sudo chmod 544 "no_write_perm.sh"

# 10. Symbolic link to a file with shebang
ln -s "unix_shebang.sh" "symlink_to_shebang.sh"

# Display results
echo "Test files created in $test_dir"
ls -l
file *

```

## FindProfile
```bash
# Function: load_profile
# Description: Attempts to load a profile file from various predefined locations.
#              It sets up environment variables and handles different OS types.
#
# Usage: load_profile [script_path]
#
# Parameters:
#   script_path (optional): Path to the script. If not provided, defaults to $0.
#
# Returns:
#   0 if a profile is successfully loaded
#   1 if no profile could be found or if there was an error sourcing the profile
#
# Global variables set:
#   ENVIRONMENT: Set to "dev" if not on Linux
#   IS_WINDOWS: Set to "true" if not on Linux
#   PROFILE_PATH: Set to the path of the successfully loaded profile
#
# Note: This function assumes it's being called from the main script, not a sourced library.
load_profile() {
    # Setup path variables for use later
    # $0 refers to the main script path, not this library file if sourced
    local full_path="${1:-$0}"
    local dir_path=$(dirname "$full_path")
    local script_name=$(basename "$full_path")

    # Ensure USER is set, default to "cdw35002" if not
    [[ -z "${USER}" ]] && export USER="cdw35002" && echo "Had to set the USER to ${USER}"

    # Determine OS type
    local os_type=$(uname -s)
    if [[ "${os_type}" != "Linux" ]]; then
        ENVIRONMENT="dev"
        IS_WINDOWS="true"
    fi

    # Define profile paths based on OS type
    local profile_paths=()
    if [[ "$IS_WINDOWS" == "true" ]]; then
        profile_paths=(
            "${dir_path}/.profile"
            "${dir_path}/../.profile"
            "${dir_path}/lib/.profile"
        )
    else
        profile_paths=(
            "/home/${USER}/.profile"
            "/cdapps/CDW/lib/profile/.profile"
            "${dir_path}/.profile"
            "${dir_path}/../ini/.profile"
            "${dir_path}/../.profile"
            "${dir_path}/lib/.profile"
        )
    fi

    # Attempt to find and source a profile file
    local PROFILE_PATH=""
    for profile_path in "${profile_paths[@]}"; do
        echo "Checking for profile at: ${profile_path}"
        if [[ -f "${profile_path}" ]]; then
            echo "Found a profile at ${profile_path}"
            # Disable shellcheck warning for sourcing dynamic file
            # shellcheck disable=SC1090
            if ! source "${profile_path}"; then
                echo "ERROR: could not source ${profile_path}"
                return 1
            else
                echo -e "\tProfile loaded from ${profile_path}\n"
                PROFILE_PATH="${profile_path}"
                break
            fi
        else
            echo -e "\t${profile_path} not found\n"
        fi
    done

    # Check if a profile was successfully loaded
    if [[ -z "$PROFILE_PATH" ]]; then
        echo "ERROR: Could not find a profile at any location"
        return 1
    fi

    # Profile successfully loaded
    return 0
}

```

## ShellFragments1
```bash
# Function to find and source a .profile file
source_profile() {
    # Array of possible profile paths
    local profiles=(
        "/home/${USER}/.profile"
        "/cdwapps/CDW/lib/profile/.profile"
        "${dir_path}/.profile"
    )

    # Iterate over the array and source the first existing profile
    for profile_path in "${profiles[@]}"; do
        if [[ -f "$profile_path" ]]; then
            # shellcheck disable=SC1090
            source "$profile_path"
            echo "Sourced profile from $profile_path"
            return 0
        fi
    done

    # Check for Windows-specific profile sourcing
    if [[ -n "$IS_WINDOWS" ]]; then
        # shellcheck disable=SC1091
        source "${dir_path}/.profile"
        echo "Sourced profile from script dir ${dir_path}"
        return 0
    fi

    # If no profiles are found, exit with an error
    echo "Could not find a profile to source. Will fail process!"
    exit 1
}

# Setup path variables for use later
full_path=$(realpath "$0")
dir_path=$(dirname "$full_path")
script_name=$(basename "$full_path")

# Call the function to source the profile
source_profile

```

## Example1
```
give an example of a story for an engineer to verify that a production file deployment matches the expected state againt bitbucket version

User Story for Verifying Production Deployment
User Story
Title: Verify Production Deployment

As an engineer, I want to verify that the production file deployment matches the expected state against the Bitbucket version, so that I can ensure the integrity and consistency of the deployed application.

Acceptance Criteria
Given that the application is deployed in the production environment,
When I compare the deployed files with the Bitbucket repository,
Then the files in production should match the latest committed version in Bitbucket.
Steps to Verify
Access Production Environment: Log in to the production server where the application is deployed.
Clone Bitbucket Repository: Clone the relevant branch of the Bitbucket repository to a local directory.
Compare Files: Use a file comparison tool to compare the files in the production directory with the files in the cloned Bitbucket repository.
Identify Differences: Identify any differences between the two sets of files.
Resolve Issues: If there are discrepancies, investigate and resolve them to ensure the production environment matches the expected state.
```

## VimFontSize
```vim
" Increase font size
nnoremap <C-=> :call AdjustFontSize(1)<CR>

" Decrease font size
nnoremap <C--> :call AdjustFontSize(-1)<CR>

" Reset font size to default
nnoremap <C-0> :call ResetFontSize()<CR>

" Function to adjust font size
function! AdjustFontSize(delta)
    let l:current_font = &guifont
    " Extract the current font size
    let l:current_size = matchstr(l:current_font, '\d\+')
    " Compute the new font size
    let l:new_size = l:current_size + a:delta
    " Replace the old font size with the new one
    let &guifont = substitute(l:current_font, '\d\+', l:new_size, '')
endfunction

" Function to reset font size to default
function! ResetFontSize()
    " Set the guifont to a default size, e.g., 12
    let &guifont = substitute(&guifont, '\d\+', '12', '')
endfunction

```


## BashScriptHeader
```bash
#!/bin/bash

# =====================================================
# File:        backup_script.sh
# Description: Performs automated backups of specified directories
# Author:      Jane Doe <jane.doe@example.com>
# Date:        2024-08-23
# Version:     1.2.3
# =====================================================

# Usage: ./backup_script.sh [OPTIONS] SOURCE_DIR DEST_DIR
#
# Options:
#   -c, --compress    Compress the backup using gzip
#   -e, --exclude     Specify files or directories to exclude (comma-separated)
#   -h, --help        Display this help message and exit
#
# Examples:
#   ./backup_script.sh /home/user /mnt/backup
#   ./backup_script.sh -c -e "*.log,temp" /var/www /mnt/backup

# Dependencies:
#   - rsync (v3.1.0 or later)
#   - gzip (optional, for compression)

# Exit codes:
#   0 - Successful execution
#   1 - Invalid arguments
#   2 - Source directory not found
#   3 - Destination directory not writable

# Changelog:
# v1.2.3 (2024-08-23) - Added exclusion option
# v1.2.2 (2024-07-15) - Fixed compression bug
# v1.2.1 (2024-06-30) - Improved error handling

# TODO:
# - Add support for incremental backups
# - Implement email notifications on completion

# Configure script behavior
set -o errexit   # Exit on error
set -o pipefail  # Exit if any command in a pipeline fails
set -o nounset   # Exit if undefined variable is used

# Main script logic begins here
# ...

```

## GitUtil1
```bash
#!/bin/bash
#===============================================================================
#
#          FILE: git_pull_with_retry.sh
#
#   DESCRIPTION: This script attempts to pull the latest changes from a remote
#                Git branch. If the pull fails due to local changes, it stashes
#                the changes, retries the pull, and optionally re-applies the
#                stashed changes if the retry is successful.
#
#       OPTIONS: Requires the branch name to be specified as an argument.
#  REQUIREMENTS: Git must be installed and configured with the appropriate
#                remote origin set up.
#         NOTES: Ensure that the working directory is clean if you do not want
#                the stash pop to be applied automatically after a successful pull.
#       VERSION: 1.0
#       CREATED: 08/22/2024
#      REVISION: ---
#      AUTHOR: Your Name (YourEmail@example.com)
#
#===============================================================================

# Function to perform a git pull
# Usage: git_pull "$branch"
# Arguments:
#   $1 - The name of the branch to pull
# Outputs:
#   Captures any error message from the git pull command and returns it
# Returns:
#   0 if the pull is successful, 1 otherwise
git_pull() {
    local branch=$1
    local error
    if ! error=$(git pull origin "$branch" 2>&1); then
        echo "$error"
        return 1
    fi
    return 0
}

# Function to stash changes
# Usage: stash_changes
# This function stashes any local changes (including untracked files)
# and logs the details of the stashed changes.
stash_changes() {
    git stash --include-untracked > /dev/null
    local stash_message
    stash_message=$(git stash list -1)
    log_info "Stashed Changes: ${stash_message}"
}

# Main function to perform a pull with retry logic
# Usage: perform_pull_with_retry "$branch"
# Arguments:
#   $1 - The name of the branch to pull
# This function attempts to pull from the specified branch. If the pull fails due
# to local changes, it stashes the changes and retries the pull. If the pull is
# successful after stashing, it optionally re-applies the stashed changes.
perform_pull_with_retry() {
    local branch=$1
    local error_message

    # First attempt to pull
    if ! error_message=$(git_pull "$branch"); then
        log_error "Failed to pull branch ${branch}\n\t${error_message}"
        log_info "Checking for local changes to stash..."

        # Only stash if there are local changes
        if git diff --quiet && git diff --cached --quiet; then
            log_info "No changes to stash. Exiting."
            exit 1
        fi

        log_info "Stashing changes and retrying pull..."
        stash_changes

        # Retry the pull
        if ! error_message=$(git_pull "$branch"); then
            log_error "git pull still failed after stashing: ${error_message}"
            exit 1
        fi

        log_info "Pull successful after stashing. Reapplying stash..."
        git stash pop > /dev/null
    else
        log_info "Pull successful on first attempt."
    fi
}

# Execute the function with the desired branch
# Ensure that the branch variable is set and passed to the function
if [[ -z "$BRANCH" ]]; then
    log_error "No branch specified. Please set the BRANCH variable."
    exit 1
fi

```

## LogLib
```bash
#!/bin/bash
#===============================================================================
#
#          FILE: logging_lib.sh
#
#   DESCRIPTION: This script provides a simple logging framework for bash scripts.
#                It supports multiple log levels, terminal color output, and 
#                logging to a file.
#
#       OPTIONS: Requires no special options; modify the default log level 
#                and log file name as necessary.
#  REQUIREMENTS: Bash version 4 or later, 'tput' command for terminal colors.
#         NOTES: Ensure the log file is writable if logging to a file.
#       VERSION: 1.0
#       CREATED: 08/22/2024
#      REVISION: ---
#      AUTHOR: Your Name (YourEmail@example.com)
#===============================================================================

#===============================================================================
#                               CONSTANTS
#===============================================================================

# Define log levels
DEBUG=0         # Debug level (verbose)
INFO=1          # Information level (normal)
WARNING=2       # Warning level (potential issues)
ERROR=3         # Error level (critical issues)

# Default log level
DEFAULT_LOG_LEVEL=$INFO

# Default log file name
DEFAULT_LOG_FILE_NAME="default_log_name.log"

#===============================================================================
#                               CONFIGURATION
#===============================================================================

# Set the initial log level and log file
LOG_LEVEL=${LOG_LEVEL:-$DEFAULT_LOG_LEVEL}
LOG_FILE=${LOG_FILE:-$DEFAULT_LOG_FILE_NAME}

# Colors for terminal output
# Check if the terminal supports colors
if tput setaf 1 &>/dev/null; then
    COLOR_DEBUG=$(tput setaf 10)    # Green color for DEBUG level
    COLOR_INFO=$(tput setaf 14)     # Blue color for INFO level
    COLOR_WARNING=$(tput setaf 11)  # Yellow color for WARNING level
    COLOR_ERROR=$(tput setaf 9)     # Red color for ERROR level
    COLOR_RESET=$(tput sgr0)        # Reset color to terminal default
else
    # If colors are not supported, set all color variables to empty
    COLOR_DEBUG=""
    COLOR_INFO=""
    COLOR_WARNING=""
    COLOR_ERROR=""
    COLOR_RESET=""
fi

#===============================================================================
#                              HELPER FUNCTIONS
#===============================================================================

# Function to set log file
# Usage: set_log_file "/path/to/logfile.log"
# This function allows you to dynamically change the log file during script execution.
set_log_file() {
    LOG_FILE="$1"
}

# Function to set log level
# Usage: set_log_level $WARNING
# This function allows you to dynamically change the log level during script execution.
set_log_level() {
    LOG_LEVEL="$1"
}

#===============================================================================
#                            LOGGING FUNCTIONS
#===============================================================================

# Function to log messages with various levels
# Usage: log_message $INFO "This is an informational message."
# This function handles logging to both the terminal and a log file, with color-coded output for terminal logs.
log_message() {
    local log_level=$1    # Log level of the message
    shift                 # Shift arguments to process the message
    local log_message="$*" # Remaining arguments form the log message
    local timestamp       # Timestamp of the log message
    timestamp=$(date +"%Y-%m-%d %H:%M:%S")
    local color=""        # Variable to hold color based on log level
    local level_string="" # String representation of the log level

    # Determine the color and level string based on the log level
    case $log_level in
        "$DEBUG")
            color=$COLOR_DEBUG
            level_string="DEBUG"
            ;;
        "$INFO")
            color=$COLOR_INFO
            level_string="INFO"
            ;;
        "$WARNING")
            color=$COLOR_WARNING
            level_string="WARNING"
            ;;
        "$ERROR")
            color=$COLOR_ERROR
            level_string="ERROR"
            ;;
        *)
            color=$COLOR_RESET
            level_string="UNKNOWN"
            echo -e "${color}${timestamp} [${level_string}] Invalid log level: ${log_level} - ${log_message}${COLOR_RESET}"
            return 1  # Exit the function with an error status
            ;;
    esac

    # Log to terminal with color if supported
    echo -e "${color}${timestamp} [${level_string}] ${log_message}${COLOR_RESET}"

    # Log to file without color
    if [[ -n "$LOG_FILE" && -w "$LOG_FILE" ]]; then
        # Ensure that the directory for the log file exists
        mkdir -p "$(dirname "$LOG_FILE")"
        echo "${timestamp} [${level_string}] ${log_message}" >> "$LOG_FILE" 2>/dev/null || true
    fi
}

# Wrapper functions for different log levels
# These functions simplify logging by automatically setting the log level.

# Function to log debug messages
# Usage: log_debug "Debugging details"
log_debug() {
    [ "$LOG_LEVEL" -le $DEBUG ] && log_message $DEBUG "$1"
}

# Function to log informational messages
# Usage: log_info "Informational message"
log_info() {
    [ "$LOG_LEVEL" -le $INFO ] && log_message $INFO "$@"
}

# Function to log warning messages
# Usage: log_warning "Warning message"
log_warning() {
    [ "$LOG_LEVEL" -le $WARNING ] && log_message $WARNING "$@"
}

# Function to log error messages
# Usage: log_error "Error message"
log_error() {
    log_message $ERROR "$@"
}

# Default log function (uses DEBUG level)
# Usage: log "General log message"
# This function defaults to using the DEBUG level for general logging.
log() {
    log_debug "$@"
}

#===============================================================================
#                          SOURCE MARKER VARIABLE
#===============================================================================

# Marker variable to indicate that the log library has been sourced
# This variable can be checked by other scripts to ensure the log library is loaded.
export LOGLIB_SOURCED="true"


```

```bash
#!/bin/bash

# Define paths
STAGING_PATH="/cdwapps/staging/lib"
LOG_PATH="/cdwapps/staging/logs"
FILE_RECORD="${LOG_PATH}/created_files.txt"
CHANGE_LOG="${LOG_PATH}/change_log.txt"

# Ensure log directory exists
mkdir -p "$LOG_PATH"

# Function to generate random content
generate_content() {
    local lines=$((RANDOM % 5 + 1))
    for ((i=0; i<lines; i++)); do
        echo "Random line $i: $RANDOM"
    done
}

# Function to create a new file
create_file() {
    local dir=$(find "$STAGING_PATH" -type d | shuf -n 1)
    local filename="${dir}/newfile_$(date +%s)_$RANDOM.xzx"
    generate_content > "$filename"
    echo "$filename" >> "$FILE_RECORD"
    echo "Created: $filename"
}

# Function to modify an existing file
modify_file() {
    local file=$(shuf -n 1 "$FILE_RECORD")
    if [[ -f "$file" ]]; then
        generate_content >> "$file"
        echo "Modified: $file"
    fi
}

# Function to remove a file
remove_file() {
    local file=$(shuf -n 1 "$FILE_RECORD")
    if [[ -f "$file" ]]; then
        rm "$file"
        sed -i "\|^$file$|d" "$FILE_RECORD"
        echo "Removed: $file"
    fi
}

# Main execution
echo "Changes made on $(date)" | tee -a "$CHANGE_LOG"

# Create new files
num_create=$((RANDOM % 3 + 3))
for ((i=0; i<num_create; i++)); do
    create_file | tee -a "$CHANGE_LOG"
done

# Modify files
num_modify=$((RANDOM % 3 + 3))
for ((i=0; i<num_modify; i++)); do
    modify_file | tee -a "$CHANGE_LOG"
done

# Remove files
num_remove=$((RANDOM % 2 + 1))
for ((i=0; i<num_remove; i++)); do
    remove_file | tee -a "$CHANGE_LOG"
done

echo "Script completed. Check $CHANGE_LOG for details."

```