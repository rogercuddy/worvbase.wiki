```bash
#!/bin/bash

# Usage: ./key_fingerprint.sh /path/to/authorized_keys

# Check if the authorized_keys file path is provided
if [[ $# -ne 1 ]]; then
    echo "Usage: $0 /path/to/authorized_keys"
    exit 1
fi

AUTH_KEYS_FILE="$1"

# Check if the file exists and is readable
if [[ ! -f "$AUTH_KEYS_FILE" ]]; then
    echo "Error: File '$AUTH_KEYS_FILE' does not exist."
    exit 1
elif [[ ! -r "$AUTH_KEYS_FILE" ]]; then
    echo "Error: File '$AUTH_KEYS_FILE' is not readable."
    exit 1
fi

# Initialize line counter
line_num=0

# Read the authorized_keys file line by line
while IFS= read -r line || [[ -n "$line" ]]; do
    ((line_num++))
    
    # Trim leading and trailing whitespace
    line_trimmed="$(echo "$line" | sed 's/^[[:space:]]*//;s/[[:space:]]*$//')"

    # Skip empty lines and lines starting with #
    if [[ -z "$line_trimmed" || "$line_trimmed" == \#* ]]; then
        continue
    fi

    # Split the line into fields
    read -r -a fields <<< "$line_trimmed"

    # Initialize variables to store key type and key data
    key_type=""
    key_data=""
    
    # Iterate over the fields to find the key type and key data
    for ((i=0; i<${#fields[@]}; i++)); do
        field="${fields[i]}"
        
        # Check if the field is a key type
        if [[ "$field" =~ ^ssh-([a-zA-Z0-9]+)$ || "$field" =~ ^ecdsa-[a-zA-Z0-9]+$ ]]; then
            key_type="$field"
            # The next field should be the key data
            if (( i + 1 < ${#fields[@]} )); then
                key_data="${fields[i+1]}"
            fi
            break
        fi
    done

    # Check if both key type and key data were found
    if [[ -n "$key_type" && -n "$key_data" ]]; then
        # Create a temporary file to store the key
        tmpkey=$(mktemp)
        echo "$key_type $key_data" > "$tmpkey"
        
        # Extract the fingerprint using ssh-keygen
        # You can switch to SHA256 by adding -E sha256
        fingerprint=$(ssh-keygen -lf "$tmpkey" | awk '{print $2}')
        
        # Remove the temporary file
        rm -f "$tmpkey"
        
        # Output the line number and fingerprint
        echo "Line $line_num: $fingerprint"
    else
        echo "Line $line_num: Unable to parse key."
    fi

done < "$AUTH_KEYS_FILE"
```




```bash
################################
# Function: check_and_set_group_write_perms
# Description: Checks if the user has write permissions to a file and its directory.
#              If not, it sets group write permissions:
#              - Directly if the current user is the file owner
#              - Using SSH to set permissions as the file owner if not
#
# Usage: check_and_set_group_write_perms <file_path>
#
# Arguments:
#   $1 - The full path to the file to check and potentially modify permissions
#
# Environment Variables:
#   USER - The current user running the script (automatically set by the system)
#
# Output:
#   Logs status messages using log_message function
#   Modifies file and/or directory permissions if necessary
#
# Assumptions:
#   - Script is run as user 'xyz'
#   - User 'xyz' has SSH access to the file owner's account on localhost using default private key
#   - User 'xyz' and the file owner share the same groups
#
# Example:
#   check_and_set_group_write_perms "/path/to/your/file.txt"
################################
# shellcheck disable=SC2029
check_and_set_group_write_perms() {
    local file="$1"
    # Check if file exists
    if [[ ! -e "$file" ]]; then
        log_error "Error: File '$file' does not exist."
        return 1
    fi
    
    local owner
    local is_directory=false
    owner=$(stat -c '%U' "$file")
    # Check if it's a directory
    if [[ -d "$file" ]]; then
        is_directory=true
    fi
    
    # Check if current user is the owner
    if [[ "$USER" == "$owner" ]]; then
        if [[ ! -w "$file" ]]; then
            log_debug "User $USER owns the file but doesn't have write permissions. Setting permissions directly."
            if $is_directory ; then
                chmod g+w "$file" && find "$file" -type d -exec chmod g+wx {} +
            else
                chmod g+w "$file"
            fi
            log_info "Successfully set group write permissions on $file."
        else
            log_debug "User $USER already has write permissions to $file."
        fi
    else
        # Existing logic for when the user is not the owner
        if [[ ! -w "$file" ]]; then
            log_debug "User $USER does not have write permissions to $file."
            if [[ ! -w "$(dirname "$file")" ]]; then
                log_info "User $USER also lacks write permissions to the parent directory."
                log_info "Requesting parent directory write permissions from owner..."
                if ssh "${owner}@localhost" "chmod g+w '$(dirname "$file")'" ; then
                    log_info "Successfully set group write permissions on parent directory."
                else
                    log_info "Failed to set group write permissions on parent directory."
                    return 1
                fi
            fi
            
            log_info "Requesting write permissions from owner..."
            local chmod_cmd="chmod g+w '$file'"
            if $is_directory ; then
                chmod_cmd="chmod g+w '$file' && find '$file' -type d -exec chmod g+wx {} +"
            fi
            if ssh "${owner}@localhost" "$chmod_cmd" ; then
                log_info "Successfully set group write permissions on $file."
            else
                log_error "Failed to set group write permissions on $file."
                return 1
            fi
        else
            log_debug "User $USER already has write permissions to $file."
        fi
    fi
    
    return 0
}
```



```text
Check Permissions:

After determining the file action (delete, update, copy), the system checks if the current user has the necessary write permissions.
If permissions are granted, the system proceeds with the file operation.
SSH to Owner (Set Permissions):

If the current user lacks permissions, the system attempts to SSH into the owner’s ID and set the necessary group-level write permissions.
Once permissions are set, the system retries the file operation (delete or update).
Handle Failures:

If any file operation fails (e.g., SSH fails or permissions can't be set), the process stops, logs the failure, and reports what was successfully completed up to that point.
Log Operations:

Every major step (permissions check, SSH operation, file handling) is logged.
Retry File Operation:

After setting permissions via SSH, the system retries the file operation (delete or update).
Finalize Release:

At the end of file handling, the system finalizes the release by checking shebang lines, setting executables, and removing write permissions as necessary.
Handle Process Failure:

If any operation fails, this use case logs the failure and stops the process.
Report Status:

A final report is generated, summarizing the success or failure of the entire process.
```

```text
                    +--------------------------+
                    |          SDM             |
                    | (Initiates Release)      |
                    +-----------+--------------+
                                |
                                |
                                v
                    +-----------+--------------+
                    |      Initiate Release    |
                    |         Process          |
                    +-----------+--------------+
                                |
                                v
                    +-----------+--------------+
                    |      Determine Branch    |
                    |       (Environment)      |
                    +-----------+--------------+
                                |
                                v
                    +-----------+--------------+
                    | Compare Local and Remote |
                    |        Repository        |
                    +-----------+--------------+
                                |
                                v
+---------------------+  +---------------------+  +---------------------+
| Handle Deleted Files|  |Handle Modified Files|  |   Handle New Files   |
|    (Backup & Delete)|  |   (Backup & Update) |  |     (Copy File)      |
+-----------+---------+  +-----------+---------+  +-----------+---------+
            |                      |                       |
            v                      v                       v
   +--------+---------+    +-------+---------+     +-------+---------+
   |  Check Permissions |  | Check Permissions |   |  No Permission   |
   +--------+---------+    +-------+---------+     |       Needed     |
            |                      |               +------------------+
            v                      v                       |
+-----------+-----------+  +-------+-----------+           |
|   Permission Granted   |  |   Permission Granted |        |
|      (Current User)    |  |    (Current User)   |        |
+-----------+-----------+  +-------+-----------+           |
            |                      |                       |
            v                      v                       v
   +--------+---------+    +-------+---------+     +-------+---------+
   |   Delete File     |    |   Update File  |     |   Copy File      |
   |  (if permitted)   |    |  (if permitted)|     |   (New File)     |
   +--------+---------+    +-------+---------+     +-------+---------+
            |                      |                       |
            v                      v                       v
   +--------+---------+    +-------+---------+     +-------+---------+
   |  Log Operations  |    | Log Operations  |     | Log Operations  |
   +--------+---------+    +-------+---------+     +-------+---------+
            |                      |                       |
            +----------------------+-----------------------+
                                |
                                v
+-----------+--------------+    +-------------------------+
| Permission Denied (SSH)  |    |    Handle Failures      |
|  (Switch to Owner ID)    |    |   (Stop & Report)       |
+-----------+--------------+    |                         |
            |                   +-------------------------+
            v                               |
+-----------+--------------+                |
|  SSH to Owner (Set Perm) |                |
+-----------+--------------+                |
            |                               |
            v                               v
+-----------+--------------+        +-------+--------------+
|    Retry File Operation  |        |   Log Operations     |
|    (Delete or Update)    |        |                      |
+-----------+--------------+        +----------------------+
            |
            v
+-----------+--------------+
|    Finalize Release       |
|  (Shebang & Permissions)  |
+-----------+--------------+
            |
            v
+-----------+--------------+
|  Check for Shebang Lines  |
| (Set Executable if Found) |
+-----------+--------------+
            |
            v
+-----------+--------------+
|  Remove Write Permissions |
|  (Shell, Perl, Python)    |
+-----------+--------------+
            |
            v
+-----------+--------------+
|   Handle Process Failure  |
|    (Stop & Report)        |
+-----------+--------------+
            |
            v
+-----------+--------------+
|       Report Status       |
|  (Success or Failure)     |
+-----------+--------------+

```

########################
Updated High-Level Use Cases:
Initiate Release Process:

Actor: SDM
Description: SDM initiates the release process, which triggers the release script.
Determine Branch and Environment:

Actor: Release Script
Description: The script reads the ENVIRONMENT variable to determine which branch of the repository (dev, uat, prod) should be used for the release.
Compare Local and Remote Repositories:

Actor: Release Script
Description: The script compares the local and remote repository branches to determine the list of files that have been changed, deleted, or added.
Handle Deleted Files:

Actor: Release Script
Sub-use cases:
Check Local File Existence: Determines if the deleted file exists locally.
Set Write Permissions: Uses SSH to set group-level write permissions if necessary. If permissions cannot be modified, the process aborts, sends an email notification, and logs the error.
Backup and Delete File: Creates a backup of the file, then deletes the file after permissions are set.
Handle Modified Files:

Actor: Release Script
Sub-use cases:
Set Write Permissions: Uses SSH to set group-level write permissions if necessary. If permissions cannot be modified, the process aborts, sends an email notification, and logs the error.
Backup and Update File: Creates a backup of the file, then replaces the local version with the remote version.
Handle New Files:

Actor: Release Script
Description: Copies the new file from the remote repository to the local environment.
Finalize Permissions:

Actor: Release Script
Sub-use cases:
Check Shebang: Checks for a shebang line (#!) at the beginning of files and ensures the file is executable if present.
Set File Permissions: Sets all shell, Perl, and Python files to remove write permissions.
Error Handling:

Actor: Release Script
Description: If any error prevents the necessary operation (e.g., permission changes fail, file not found), the process will:
Log the error.
Send an email with the error message.
Abort further processing.
Logging and Backup:

Actor: Release Script
Sub-use cases:
Log Actions: Logs all actions throughout the process.
Create Backups: Creates backups of any files being modified or removed.
