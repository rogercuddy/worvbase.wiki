[Notes ](#notes)  
[ReleaseCopyFile](#releasecopyfile)  
[Diff Dirs](#diffdirs)  
[Can Write To File](#canwritetofile)  
[Simple Http Server Demo](#simplehttpserverdemo)  
[IsFileOwner](#isfileowner)  

```python
def read_file_with_fallback(file_path):
    encodings = ['utf-8', 'iso-8859-1', 'windows-1252', 'ascii', 'latin-1']
    
    for encoding in encodings:
        try:
            with open(file_path, 'r', encoding=encoding) as file:
                content = file.read()
            print(f"Successfully read the file using {encoding} encoding.")
            return content
        except UnicodeDecodeError:
            print(f"Failed to decode with {encoding}. Trying next encoding...")
    
    print("Failed to read the file with any of the specified encodings.")
    return None

# Example usage
file_path = 'path/to/your/file.txt'
file_content = read_file_with_fallback(file_path)

if file_content is not None:
    print("File content:")
    print(file_content)
else:
    print("Unable to read the file.")
```


## LatestCommit
```bash
#!/bin/bash

# Set the parent directory containing all your git repositories
PARENT_DIR="/path/to/your/common/directory"

# Navigate to the parent directory
cd "$PARENT_DIR" || { echo "Directory not found: $PARENT_DIR"; exit 1; }

# Initialize an array to store the results
declare -a results

# Loop through each subdirectory
for repo in */; do
    # Check if the directory is a git repository
    if [ -d "$repo/.git" ]; then
        # Navigate into the repository
        cd "$repo" || continue

        # Fetch updates (optional, uncomment if needed)
        # git fetch --all > /dev/null 2>&1

        # Get the latest commit across all branches
        latest_commit=$(git for-each-ref --sort=-committerdate refs/heads/ --format="%(refname:short) | %(committerdate:iso8601)" | head -n 1)
        
        # Extract branch name and commit date
        branch_name=$(echo "$latest_commit" | cut -d'|' -f1 | xargs)
        commit_date=$(echo "$latest_commit" | cut -d'|' -f2 | xargs)
        
        # Append the result to the array
        results+=("$(basename "$repo") | $commit_date | $branch_name")

        # Return to the parent directory
        cd "$PARENT_DIR" || exit
    fi
done

# Print the results in a table format
echo -e "Repository\t| Latest Commit Date     \t| Branch"
echo "--------------------------------------------------------------"
for line in "${results[@]}"; do
    echo -e "$line"
done

```


```text
1. Error Handling Patterns:
Result Type: Use a result type that encapsulates both success and failure states, often including an error code or message. This pattern is common in functional programming languages and can be implemented in languages like Rust or Swift.
Either Type: Similar to the Result type, using an Either type (or similar constructs) allows you to represent a value that can be either a success or an error, along with associated information.
2. State Machine Pattern:
Implement a state machine to represent various states of operation. Each state can have defined transitions based on known error codes, and you can handle unknown states separately.
3. Command Pattern:
The Command Pattern allows you to encapsulate requests as objects. You can define a command that includes a method for executing the action and a method for checking the result, which can include specific error handling based on known codes and a fallback for unknown codes.
4. Strategy Pattern:
Use different strategies for handling known error codes versus unknown ones. This allows for flexible handling and the ability to extend the error handling logic without modifying existing code.
Example Pseudocode:
Here’s a brief example that combines these concepts:
```

```python

Copy
class Response:
    def __init__(self, success, error_code=None):
        self.success = success
        self.error_code = error_code

def handle_response(response):
    if response.success:
        return "Operation succeeded!"
    elif response.error_code in known_error_codes:
        return f"Known error occurred: {response.error_code}"
    else:
        return "Unknown error occurred."

# Usage
response = Response(success=False, error_code="404")
print(handle_response(response))  # Known error

response = Response(success=False, error_code="999")
print(handle_response(response))  # Unknown error
```
```text
Key Takeaways:
Use structured error handling to differentiate between known and unknown error states.
Implement patterns that allow for flexibility and clarity in managing errors.
Ensure that your error handling strategy is well-documented and easy to maintain.
```

```bash
#!/bin/bash

# Description:
# This script lists all remote Git branches that have been merged into the 'develop' branch
# and have not had any commits in the last six months. For each such branch, it
# displays the last committer, branch name, and last commit date, sorted accordingly.

# Exit immediately if a command exits with a non-zero status
set -e

# Function to display usage information
usage() {
    echo "Usage: $0"
    echo "Ensure you're inside a Git repository and have access to the 'develop' branch."
    exit 1
}

# Check if inside a Git repository
if ! git rev-parse --is-inside-work-tree &> /dev/null; then
    echo "Error: This script must be run inside a Git repository."
    usage
fi

# Define the target branch and remote
TARGET_BRANCH="develop"
REMOTE_NAME="origin"

# Fetch the latest information from the remote repository
echo "Fetching latest branches from remote..."
git fetch --all --prune

# Verify that the target branch exists on the remote
if ! git show-ref --verify --quiet "refs/remotes/${REMOTE_NAME}/${TARGET_BRANCH}"; then
    echo "Error: Remote branch '${REMOTE_NAME}/${TARGET_BRANCH}' does not exist."
    exit 1
fi

# Calculate the epoch time for six months ago
six_months_ago_epoch=$(date -d "6 months ago" +%s)

# Retrieve all remote branches merged into the target branch, excluding the target branch itself
merged_branches=$(git branch -r --merged "${REMOTE_NAME}/${TARGET_BRANCH}" | \
    sed "s#^\s*${REMOTE_NAME}/##" | \
    grep -v "^${TARGET_BRANCH}$")

# Initialize an array to hold the output lines
output_lines=()

# Iterate over each merged branch
for branch in $merged_branches; do
    # Skip HEAD or other non-branch refs
    if [[ "$branch" == "HEAD" ]]; then
        continue
    fi

    # Get the last commit's committer name and commit date in ISO format
    commit_info=$(git log -1 --format="%cn|%ci" "${REMOTE_NAME}/${branch}")
    committer=$(echo "$commit_info" | cut -d'|' -f1)
    commit_date=$(echo "$commit_info" | cut -d'|' -f2)

    # Convert the commit date to epoch time for comparison
    commit_epoch=$(date -d "$commit_date" +%s)

    # Check if the last commit is older than six months
    if [ "$commit_epoch" -le "$six_months_ago_epoch" ]; then
        # Append the information to the output array
        output_lines+=("$committer\t$branch\t$commit_date")
    fi
done

# Check if there are any qualifying branches
if [ ${#output_lines[@]} -eq 0 ]; then
    echo "No remote branches have been merged into '${REMOTE_NAME}/${TARGET_BRANCH}' with last commit older than six months."
    exit 0
fi

# Sort the output by committer, branch name, then commit date
# Using sort's default lexicographical order
sorted_output=$(printf "%s\n" "${output_lines[@]}" | sort)

# Display the sorted output
echo -e "Committer\tBranch\tLast Commit Date"
echo -e "$sorted_output"

exit 0

```


```bash
#!/bin/bash

# move_junk_files.sh
# Description: Searches for junk files in a source directory and moves them to a target directory,
#              preserving the directory structure.

# Exit immediately if a command exits with a non-zero status
set -e

# Function to display usage information
usage() {
    echo "Usage: $0 SEARCH_DIR TARGET_DIR"
    echo "  SEARCH_DIR: Directory to search for junk files."
    echo "  TARGET_DIR: Directory where junk files will be moved."
    exit 1
}

# Check if the correct number of arguments is provided
if [ "$#" -ne 2 ]; then
    echo "Error: Invalid number of arguments."
    usage
fi

# Assign arguments to variables
SEARCH_DIR="$1"
TARGET_DIR="$2"

# Remove trailing slashes for consistency
SEARCH_DIR="${SEARCH_DIR%/}"
TARGET_DIR="${TARGET_DIR%/}"

# Check if SEARCH_DIR exists and is a directory
if [ ! -d "$SEARCH_DIR" ]; then
    echo "Error: SEARCH_DIR '$SEARCH_DIR' does not exist or is not a directory."
    exit 1
fi

# Create TARGET_DIR if it does not exist
if [ ! -d "$TARGET_DIR" ]; then
    echo "Creating TARGET_DIR '$TARGET_DIR'..."
    mkdir -p "$TARGET_DIR"
    if [ $? -ne 0 ]; then
        echo "Error: Failed to create TARGET_DIR '$TARGET_DIR'."
        exit 1
    fi
fi

# Inform the user about the operation
echo "Searching for junk files in '$SEARCH_DIR'..."
echo "Moving found junk files to '$TARGET_DIR'..."

# Execute the find command and process each found file
find "$SEARCH_DIR" \
    -type f \( \
        -name "*~" -o \
        -name "*.bak" -o \
        -name "*.bk" -o \
        -name "*.backup" -o \
        -name "*.bkup" -o \
        -name "*.tmp" -o \
        -name "*.temp" -o \
        -name "*.swp" -o \
        -name ".*.swp" -o \
        -name "*.swo" -o \
        -name ".*.swo" -o \
        -name "*.swn" -o \
        -name ".*.swn" -o \
        -name "*.swx" -o \
        -name ".*.swx" -o \
        -name "*.old" -o \
        -name "*.orig" -o \
        -name "*.BACKUP.*" -o \
        -name "*.BASE.*" -o \
        -name "*.LOCAL.*" -o \
        -name "*.REMOTE.*" -o \
        -name "*.pacnew" -o \
        -name "*.pacsave" -o \
        -name "core" -o \
        -name "*.stackdump" -o \
        -regex ".*\.[0-9]{8}" -o \
        -regex ".*\.[0-9]{6}" -o \
        -regex ".*\.[0-9]{4}-[0-9]{2}-[0-9]{2}" -o \
        -regex ".*\.[0-9]{2}-[0-9]{2}-[0-9]{4}" \
    \) -print0 | while IFS= read -r -d '' FILE; do
        # Compute the relative path of the file from SEARCH_DIR
        RELATIVE_PATH="${FILE#$SEARCH_DIR/}"

        # Determine the target file path
        TARGET_FILE="$TARGET_DIR/$RELATIVE_PATH"

        # Determine the target directory path
        TARGET_FILE_DIR="$(dirname "$TARGET_FILE")"

        # Create the target directory if it doesn't exist
        if [ ! -d "$TARGET_FILE_DIR" ]; then
            mkdir -p "$TARGET_FILE_DIR"
            if [ $? -ne 0 ]; then
                echo "Error: Failed to create directory '$TARGET_FILE_DIR'. Skipping file '$FILE'."
                continue
            fi
        fi

        # Move the file to the target directory
        mv "$FILE" "$TARGET_FILE"
        if [ $? -eq 0 ]; then
            echo "Moved: '$FILE' -> '$TARGET_FILE'"
        else
            echo "Error: Failed to move '$FILE' to '$TARGET_FILE'."
        fi
    done

echo "Junk files have been successfully moved to '$TARGET_DIR'."

exit 0

```

```bash
#!/bin/bash

# Usage: ./find_junk_files.sh <directory>

if [ $# -eq 0 ]; then
    echo "Usage: $0 <directory>"
    exit 1
fi

search_dir="$1"

# Find junk files
find "$search_dir" \
    -type f \( \
    -name "*~" -o \
    -name "*.bak" -o \
    -name "*.bk" -o \
    -name "*.backup" -o \
    -name "*.bkup" -o \
    -name "*.tmp" -o \
    -name "*.temp" -o \
    -name "*.swp" -o \
    -name ".*.swp" -o \
    -name "*.swo" -o \
    -name ".*.swo" -o \
    -name "*.swn" -o \
    -name ".*.swn" -o \
    -name "*.swx" -o \
    -name ".*.swx" -o \
    -name "*.old" -o \
    -name "*.orig" -o \
    -name "*.BACKUP.*" -o \
    -name "*.BASE.*" -o \
    -name "*.LOCAL.*" -o \
    -name "*.REMOTE.*" -o \
    -name "*.pacnew" -o \
    -name "*.pacsave" -o \
    -name "core" -o \
    -name "*.stackdump" -o \
    -regex ".*\.[0-9]{8}" -o \
    -regex ".*\.[0-9]{6}" -o \
    -regex ".*\.[0-9]{4}-[0-9]{2}-[0-9]{2}" -o \
    -regex ".*\.[0-9]{2}-[0-9]{2}-[0-9]{4}" \
    \) -print

echo "Search complete. These are potential junk files. Please review before deleting."
```

```bash
find /path/to/search -type f \( -name "*~" -o -name "*.bak" -o -name "*.bk" -o -name "*.backup" -o -name "*.bkup" -o -name "*.tmp" -o -name "*.temp" -o -name "*.swp" -o -name ".*.swp" -o -name "*.swo" -o -name ".*.swo" -o -name "*.swn" -o -name ".*.swn" -o -name "*.swx" -o -name ".*.swx" -o -name "*.old" -o -name "*.orig" -o -name "*.BACKUP.*" -o -name "*.BASE.*" -o -name "*.LOCAL.*" -o -name "*.REMOTE.*" -o -name "*.pacnew" -o -name "*.pacsave" -o -name "core" -o -name "*.stackdump" -o -regex ".*\.[0-9]{8}" -o -regex ".*\.[0-9]{6}" -o -regex ".*\.[0-9]{4}-[0-9]{2}-[0-9]{2}" -o -regex ".*\.[0-9]{2}-[0-9]{2}-[0-9]{4}" \) -print
```

## pytags
```vim
let g:tagbar_type_python = {
    \ 'ctagstype': 'python',
    \ 'kinds': [
        \ 'i:imports',
        \ 'c:classes',
        \ 'f:functions',
        \ 'm:members'
    \ ],
    \ 'sro': '.',
    \ 'kind2scope': {
        \ 'c': 'class',
        \ 'f': 'function'
    \ },
    \ 'sort': 0
}
```


## Notes
```bash
git config --global alias.lg "log --color --graph --pretty=format:'%Cred%h%Creset -%C(yellow)%d%Creset %s %Cgreen(%cr) %C(bold blue)<%an>%Creset' --abbrev-commit"

alias.br "branch --format='%(HEAD) %(color:yellow)%(refname:short)%(color:reset) - %(contents:subject) %(color:green)(%(committerdate:relative)) [%(authorname)]' --sort=-committerdate"
```

## ReleaseCopyFile
```bash
#!/bin/bash

# Function: copy_file
# Description:
#   Copies a file from source to target with necessary permissions handling.
#   Before copying, it checks if the file is writable, including directory permissions.
#   If needed, it changes permissions to allow the copy to work.
#   If the process ID is not the owner, it makes an SSH call to the owning ID on localhost
#   using the default key of the process ID to change permissions.
#   If the file contains a shebang line, it ensures it is marked executable for all.
#   Restores write permissions if they were changed but leaves the executable permission if it was set.
#
# Usage:
#   copy_file <source> <target>

copy_file() {
    local source="$1"
    local target="$2"

    # Associative array to store original permissions
    declare -A original_permissions
    # Array to keep track of paths where permissions were changed
    permissions_changed=()
    # Associative array to track if SSH was used for a path
    declare -A ssh_used
    executable_set=false

    # Check if source file exists and is readable
    if [[ ! -r "$source" ]]; then
        echo "Error: Source file '$source' is not readable."
        return 1
    fi

    # Check if we have write permission on the target
    if [[ -e "$target" ]]; then
        # Target file exists
        if [[ ! -w "$target" ]]; then
            adjust_permissions "$target"
        fi
    else
        # Target file doesn't exist
        target_dir=$(dirname "$target")
        if [[ ! -w "$target_dir" ]]; then
            adjust_permissions "$target_dir"
        fi
    fi

    # Copy the file
    if ! cp "$source" "$target"; then
        echo "Error: Failed to copy '$source' to '$target'."
        restore_permissions
        return 1
    fi

    # Check if the source file contains a shebang line
    shebang=$(head -n 1 "$source")
    if [[ "$shebang" == "#!"* ]]; then
        chmod a+x "$target"
        executable_set=true
    fi

    # Restore permissions if they were changed
    restore_permissions
}

# Function: adjust_permissions
# Description:
#   Adjusts permissions on a given path to allow writing.
#   If the current user is not the owner, it makes an SSH call to the owner to change permissions.
# Parameters:
#   $1 - Path to adjust permissions on
adjust_permissions() {
    local path="$1"
    # Save the original permissions
    original_permissions["$path"]=$(stat -c %a "$path")
    # Check if we are the owner
    if [[ "$(stat -c %u "$path")" -eq "$(id -u)" ]]; then
        # We are the owner, change permissions to allow writing
        chmod u+w "$path"
        ssh_used["$path"]=false
    else
        # We are not the owner, need to ssh to owner and change permissions
        owner_uid=$(stat -c %u "$path")
        owner_name=$(id -nu "$owner_uid")
        if ! ssh "$owner_name@localhost" chmod u+w "$path"; then
            echo "Error: Unable to adjust permissions on '$path' as user '$owner_name'."
            exit 1
        fi
        ssh_used["$path"]=true
    fi
    # Add path to permissions_changed array
    permissions_changed+=("$path")
}

# Function: restore_permissions
# Description:
#   Restores the original permissions on paths where they were changed.
restore_permissions() {
    for path in "${permissions_changed[@]}"; do
        orig_perms="${original_permissions[$path]}"
        if [[ "$path" == "$target" && "$executable_set" == "true" ]]; then
            # Restore original permissions plus executable bit
            new_perms=$(printf "%o" $(( 0$orig_perms | 0111 )))
        else
            new_perms="$orig_perms"
        fi

        if [[ "${ssh_used[$path]}" == "true" ]]; then
            # We need to restore permissions via SSH
            owner_uid=$(stat -c %u "$path")
            owner_name=$(id -nu "$owner_uid")
            if ! ssh "$owner_name@localhost" chmod "$new_perms" "$path"; then
                echo "Warning: Unable to restore permissions on '$path' as user '$owner_name'."
            fi
        else
            # Restore permissions directly
            chmod "$new_perms" "$path"
        fi
    done
}

# Example usage
# copy_file "/path/to/source" "/path/to/target"
```


## DiffDirs
```bash
#!/bin/bash

# Define the paths for real and staging
STAGING_LIB="/cdwapps/staging/lib"
STAGING_INI="/cdwapps/staging/ini"
REAL_LIB="/cdwapps/CIDW/lib"
REAL_INI="/cdwapps/CIDW/ini"

# Function to recursively diff two directories
compare_dirs() {
    local staging_dir=$1
    local real_dir=$2
    local log_file=$3

    echo "Comparing $staging_dir against $real_dir" | tee -a "$log_file"

    # Find files only in real (junk files)
    echo "Files only in the real path:" | tee -a "$log_file"
    rsync -rnv --delete --exclude '*.bak' --exclude '*.backup' --exclude '*.swp' --ignore-existing "$real_dir/" "$staging_dir/" | grep "^deleting " | sed 's/^deleting //' | tee -a "$log_file"

    # Find files only in staging (missing in real)
    echo "Files only in the staging path:" | tee -a "$log_file"
    rsync -rnv --exclude '*.bak' --exclude '*.backup' --exclude '*.swp' "$staging_dir/" "$real_dir/" | grep "^>" | sed 's/^>f.st...... //' | tee -a "$log_file"

    # Find files that exist in both but are different
    echo "Files that differ between real and staging:" | tee -a "$log_file"
    diff -qr "$staging_dir" "$real_dir" | grep "differ" | tee -a "$log_file"

    echo "Comparison complete for $staging_dir vs $real_dir" | tee -a "$log_file"
    echo "------------------------------------------" | tee -a "$log_file"
}

# Log file to store the output
LOG_FILE="staging_diff_report_$(date +%Y%m%d_%H%M%S).log"

# Perform the comparisons
compare_dirs "$STAGING_LIB" "$REAL_LIB" "$LOG_FILE"
compare_dirs "$STAGING_INI" "$REAL_INI" "$LOG_FILE"

```

***
## CanWriteToFile
```bash
# Function: can_write_to_file
# Description: Determines if the current user can write to a specified file.
#              This function handles cases where the file might not exist yet,
#              or where the file appears writable but the directory is read-only.
#
# Usage: can_write_to_file <file_path>
#
# Arguments:
#   $1 - The path to the file to check for write permission
#
# Returns:
#   0 - If the user can write to the file
#   1 - If the user cannot write to the file
#
# Example:
#   if can_write_to_file "/path/to/file.txt"; then
#       echo "File is writable"
#   else
#       echo "File is not writable"
#   fi
can_write_to_file() {
    local file_path="$1"
    local dir_path="$(dirname "$file_path")"
    local file_name="$(basename "$file_path")"

    # Check if the file exists
    if [ -e "$file_path" ]; then
        # File exists, check if it's writable
        [ -w "$file_path" ] && return 0
    else
        # File doesn't exist, check if we can create it
        # First, check if the directory is writable
        [ -w "$dir_path" ] || return 1
        
        # Try to create a temporary file
        if touch "$dir_path/.tmp_$$" 2>/dev/null; then
            rm "$dir_path/.tmp_$$"
            return 0
        else
            return 1
        fi
    fi

    # If we reached here, the file exists but is not writable
    return 1
}
```

## IsFileOwner
```bash
# Function: is_file_owner
# Description: Determines if the current user is the owner of the specified file.
#
# Usage: is_file_owner <file_path>
#
# Arguments:
#   $1 - The path to the file to check ownership
#
# Returns:
#   0 - If the current user is the owner of the file
#   1 - If the current user is not the owner of the file or if the file doesn't exist
#
# Example:
#   if is_file_owner "/path/to/file.txt"; then
#       echo "You are the owner of the file"
#   else
#       echo "You are not the owner of the file"
#   fi
is_file_owner() {
    local file_path="$1"

    # Check if the file exists
    if [ ! -e "$file_path" ]; then
        echo "Error: File does not exist" >&2
        return 1
    fi

    # Get the user ID of the current user
    local current_user_id=$(id -u)

    # Get the user ID of the file owner
    local file_owner_id=$(stat -c '%u' "$file_path")

    # Compare the user IDs
    if [ "$current_user_id" -eq "$file_owner_id" ]; then
        return 0
    else
        return 1
    fi
}

```


## SimpleHttpServerDemo
```python
import time
from http.server import BaseHTTPRequestHandler, HTTPServer

class TimeoutHandler(BaseHTTPRequestHandler):
    def do_GET(self):
        """
        Handles GET requests for two specific endpoints: `/timeout600` and `/timeout1800`.
        The `/timeout600` endpoint holds the connection for 650 seconds.
        The `/timeout1800` endpoint holds the connection for 1850 seconds.
        Any other URL will return a 404 response.
        """
        if self.path == '/timeout600':
            self.handle_timeout(650)
        elif self.path == '/timeout1800':
            self.handle_timeout(1850)
        else:
            self.send_response(404)
            self.send_header('Content-type', 'text/plain')
            self.end_headers()
            self.wfile.write(b'404 Not Found')

    def handle_timeout(self, delay: int):
        """
        Handles a timeout by holding the connection for a specified number of seconds before closing it.
        
        Args:
            delay (int): The number of seconds to hold the connection before closing it.
        """
        self.send_response(200)
        self.send_header('Content-type', 'text/plain')
        self.end_headers()
        self.wfile.write(f'Connection will close after {delay} seconds.\n'.encode())
        # Sleep for the specified delay
        time.sleep(delay)
        self.wfile.write(b'Connection closed.\n')

def run(server_class=HTTPServer, handler_class=TimeoutHandler, port=9001):
    """
    Runs the HTTP server on the specified port.
    
    Args:
        server_class: The server class to use, default is HTTPServer.
        handler_class: The request handler class to use, default is TimeoutHandler.
        port (int): The port to bind the server to.
    """
    server_address = ('', port)
    httpd = server_class(server_address, handler_class)
    print(f'Starting httpd on port {port}...')
    httpd.serve_forever()

if __name__ == "__main__":
    run()

```