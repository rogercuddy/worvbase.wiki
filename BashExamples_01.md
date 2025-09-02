[Simple Tools](#simple-tools)  
[File Permission Functions](#file-permission-functions)  
[Fix python shebangs](#fix-python-shebangs)  
[Find dependencies](#find-dependencies)  
[Date Command Format Codes](#date-command-format-codes)  
[Setup Rel Backup Dirs](#setup-rel-backup-dirs)  
[Find sqlplus directives](#find-sqlplus-directives)  

## Simple Tools
### Count cmd occurence in history
```bash
# count cmd occurence in history
grep -v '^#' ~/.bash_history | awk '{print $1}' | sort | uniq -c | sort -nr
````
### Get directory of current executing script
```bash
SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
echo "This script is located in: $SCRIPT_DIR"
```
#### Get physcial path (resolves symlinks)
```bash
SCRIPT_DIR="$(dirname "$(realpath "${BASH_SOURCE[0]}")")"
```


## Find dependencies
```bash
#!/bin/bash

# Function: find_external_deps
# Usage: find_external_deps <python_install_dir>
#
# Description:
#   Scans a Python installation directory to find all external shared library
#   dependencies (.so files). It inspects the main python executable and all
#   .so files within the installation, and then filters the list to exclude
#   common system libraries and libraries already present in the package.
#
#   This script is the perfect tool to use before the "Bundle External Libraries"
#   step in the build guide to identify exactly which files you need to copy.
#
# Arguments:
#   python_install_dir: The root path of your Python installation (e.g., the
#                       './staging/opt/python-3.11' directory from the guide).
#
# Returns:
#   Prints a unique list of absolute paths to external shared libraries required
#   by the installation. Exits with status 1 on error.

find_external_deps() {
    local install_dir="$1"

    if [[ -z "$install_dir" ]]; then
        echo "Error: Installation directory argument is required." >&2
        return 1
    fi

    # Resolve to an absolute path to make filtering reliable
    install_dir=$(cd "$install_dir" && pwd)

    if [[ ! -d "$install_dir" ]]; then
        echo "Error: Directory '$install_dir' does not exist." >&2
        return 1
    fi

    echo "Scanning for dependencies in: $install_dir"

    # Find all executables and shared objects in the installation directory
    local files_to_check
    files_to_check=$(find "$install_dir" -type f \( -name "*.so" -o -name "*.so.*" -o -executable \))

    # Run ldd on all found files, collect the paths, and filter them
    ldd $files_to_check 2>/dev/null | \
        # Extract the library path (the 3rd field in lines containing '=>')
        awk '/=>/ {print $3}' | \
        # Filter out libraries that are inside our installation directory
        grep -v "^$install_dir" | \
        # Filter out common system libraries that we don't want to bundle
        grep -vE 'libc.so|libm.so|libdl.so|libpthread.so|ld-linux|linux-vdso' | \
        # Sort the list to make it unique
        sort -u
}


# --- Main Execution Block ---
# This allows the script to be run directly from the command line.
if [[ "${BASH_SOURCE[0]}" == "$0" ]]; then
    if [[ $# -ne 1 ]]; then
        echo "Usage: $0 <python_install_dir>"
        echo "Example: $0 ./staging/opt/python-3.11"
        exit 1
    fi

    echo "------------------------------------------------------------------"
    echo "The following external shared libraries are required:"
    echo "------------------------------------------------------------------"
    find_external_deps "$1"
    echo "------------------------------------------------------------------"
    echo "Consider bundling these files into your package's lib/ directory."
fi
```

### How to Use This Script

1.  Follow the `python_build_guide` up to the end of **Step 4 (Build and Install Python)**.
2.  Run this new script, pointing it at your staging directory:
    ```bash
    chmod +x ./find_dependencies.sh
    ./find_dependencies.sh ./staging/opt/python-3.11
    ```
3.  The script will output a list of paths, for example:
    ```
    /usr/lib/x86_64-linux-gnu/libreadline.so.8
    /usr/lib/x86_64-linux-gnu/libncursesw.so.6
    /usr/lib/x86_64-linux-gnu/libtinfo.so.6
    /usr/lib/x86_64-linux-gnu/libssl.so.3
    /usr/lib/x86_64-linux-gnu/libcrypto.so.3
    ...and so on
    ```
4.  You can then feed this list directly into a `cp` command to perform **Step 5 (Bundle External Libraries)** from the guide, but now for *all* dependencies:
    ```bash
    STAGED_LIB_DIR="./staging/opt/python-3.11/lib"
    ./find_dependencies.sh ./staging/opt/python-3.11 | xargs -I {} cp {} "$STAGED_LIB_DIR"
    ```
Of course. To get a complete list of all shared library dependencies (called shared objects or `.so` files on Linux, equivalent to Windows DLLs), you need to recursively check every binary and every shared object file inside your portable Python installation.

The `ldd` command is the right tool, but running it on every single file manually would be tedious. The script below automates this entire process for you. It will:
1.  Find all executables and shared libraries within your Python directory.
2.  Run `ldd` on each one.
3.  Aggregate all the results.
4.  Filter the list to show only the *external* libraries that you would need to bundle, excluding standard system libraries that shouldn't be moved.

This gives you a complete "shopping list" of libraries to copy into your `lib/` directory, just like you did for OpenSSL in the build guide.


```bash
#!/bin/bash

# Function: find_all_deps
# Usage: find_all_deps <python_install_dir>
#
# Description:
#   Recursively scans a directory (like a portable Python installation)
#   to find all external shared library (.so) dependencies.
#
#   It runs 'ldd' on every executable and shared object within the directory,
#   then filters the results to produce a clean, unique list of required
#   libraries that are NOT part of the installation itself and are not
#   fundamental system libraries (like libc, libpthread).
#
#   This is useful for identifying which libraries you need to bundle to
#   make an application truly portable.
#
# Arguments:
#   python_install_dir: The root path of your installation to scan.
#
# Returns:
#   Prints a unique list of external library paths, one per line.
#   Exits with status 1 on error.

find_all_deps() {
    local install_dir="$1"

    if [[ -z "$install_dir" ]]; then
        echo "Error: Installation directory argument is required." >&2
        return 1
    fi

    # Resolve to an absolute path to make filtering reliable
    install_dir=$(cd "$install_dir" && pwd)

    if [[ ! -d "$install_dir" ]]; then
        echo "Error: Directory '$install_dir' does not exist." >&2
        return 1
    fi

    echo "Scanning for all binaries and libraries in: $install_dir"
    echo "-------------------------------------------------------"

    # Find all files, run ldd on them, and process the output in a pipeline.
    # 2>/dev/null suppresses "not a dynamic executable" errors from ldd.
    find "$install_dir" -type f -exec ldd {} \; 2>/dev/null | \
        # 1. Look for lines indicating a library path
        grep '=>' | \
        # 2. Extract the full path of the library (the 3rd field)
        awk '{print $3}' | \
        # 3. Filter out libraries that are already inside our installation
        grep -v "^$install_dir" | \
        # 4. Sort the list and get unique entries
        sort -u | \
        # 5. Filter out fundamental system libraries that should not be bundled
        grep -vE 'libc.so|libpthread.so|libm.so|libdl.so|librt.so|ld-linux|linux-vdso'
}


# --- Main Execution Block ---
# This allows the script to be run directly from the command line.
if [[ "${BASH_SOURCE[0]}" == "$0" ]]; then
    if [[ $# -ne 1 ]]; then
        echo "Usage: $0 <python_install_dir>"
        echo "Example: $0 /opt/my-portable-python"
        exit 1
    fi

    find_all_deps "$1"
fi
```

## Fix python shebangs
```bash
#!/bin/bash

# Function: fix_python_shebangs
# Usage: fix_python_shebangs <python_install_dir>
#
# Description:
#   Scans the 'bin' directory of a relocated Python installation and
#   corrects the hardcoded shebang lines in scripts like 'pip', 'wheel',
#   'easy_install', etc. This makes them point to the python interpreter
#   in their new location.
#
#   This is a necessary post-relocation step for builds created with --prefix,
#   as the original prefix path is hardcoded into these scripts.
#
# Arguments:
#   python_install_dir: The root path of your relocated Python installation.
#
# Returns:
#   0 on success, 1 on error.

fix_python_shebangs() {
    local install_dir="$1"
    local error_count=0

    if [[ -z "$install_dir" ]]; then
        echo "Error: Installation directory argument is required." >&2
        return 1
    fi

    # Resolve to an absolute path
    install_dir=$(cd "$install_dir" && pwd)

    local bin_dir="$install_dir/bin"
    if [[ ! -d "$bin_dir" ]]; then
        echo "Error: 'bin' directory not found in '$install_dir'." >&2
        return 1
    fi

    local new_python_path="$bin_dir/python3.11" # Adjust version if needed
    if [[ ! -x "$new_python_path" ]]; then
        echo "Error: Python executable not found at '$new_python_path'." >&2
        return 1
    fi

    echo "Scanning for scripts in: $bin_dir"
    echo "Setting shebang to: #!$new_python_path"

    # Find all files in the bin directory, but exclude the python executable itself
    # and any symlinks to it to avoid processing them.
    find "$bin_dir" -type f | while IFS= read -r file; do
        # Skip the main python executable and its direct symlinks
        if [[ "$(basename "$file")" == "python"* ]]; then
            continue
        fi

        # Check if the first line is a shebang pointing to a python interpreter
        if head -n 1 "$file" | grep -q -E "^#!.*python.*$"; then
            echo "Fixing shebang in: $(basename "$file")"
            # Use sed to replace the first line with the new, correct shebang
            # The use of '|' as a delimiter avoids issues with '/' in paths.
            if ! sed -i.bak "1s|.*|#!$new_python_path|" "$file"; then
                echo "Error: Failed to fix shebang in '$file'" >&2
                ((error_count++))
            else
                # Remove the backup file on success
                rm -f "$file.bak"
            fi
        fi
    done

    if [[ $error_count -gt 0 ]]; then
        echo "Finished with $error_count errors."
        return 1
    fi

    echo "Shebang fix-up complete."
    return 0
}


# --- Example Usage ---
# Assume you have moved your Python installation to /opt/my-portable-python

# fix_python_shebangs "/opt/my-portable-python"

# --- Main Execution Block ---
# This allows the script to be run directly from the command line.
# The check prevents this block from running if the script is sourced.
if [[ "${BASH_SOURCE[0]}" == "$0" ]]; then
    # Check for the correct number of arguments
    if [[ $# -ne 1 ]]; then
        echo "Usage: $0 <python_install_dir>"
        echo "Example: $0 /opt/my-portable-python"
        exit 1
    fi

    # Call the main function, passing the first command-line argument
    fix_python_shebangs "$1"
fi

```

## File Permission Functions
```bash
#!/bin/bash
#
# A collection of Bash functions for managing file permissions and line endings.
# - set_file_permissions: Changes permissions based on file suffix.
# - set_shebang_executable: Makes scripts with shebangs executable.
# - convert_windows_to_unix_endings: Converts CRLF to LF line endings.
#

# --- Function 1: Set File Permissions by Suffix ---

# Function: set_file_permissions
# Usage: set_file_permissions <directory> <mode> <suffix1> <suffix2> ...
#   - directory: The target directory to search.
#   - mode: "writable" or "non-writable".
#   - suffixes: One or more file suffixes to match (case-insensitive).
#
# Description:
#   Sets permissions for files matching given suffixes within a directory.
#   - "writable": Sets ug=rw,o= (read/write for user/group, nothing for others).
#   - "non-writable": Removes write permission for all (a-w).
#   In both modes, execute permissions are preserved for files that are
#   already executable by using the 'X' mode with chmod.
#
# Returns:
#   The number of files for which permission changes failed. Exits with
#   status 1 on invalid input.
set_file_permissions() {
    local dir="$1"
    local mode="$2"
    shift 2
    local suffixes=("$@")
    local error_count=0

    if [[ "$mode" != "writable" && "$mode" != "non-writable" ]]; then
        echo "Error (set_file_permissions): Mode must be 'writable' or 'non-writable'." >&2
        return 1
    fi

    if [[ ! -d "$dir" ]]; then
        echo "Error (set_file_permissions): Directory '$dir' does not exist." >&2
        return 1
    fi

    if [[ ${#suffixes[@]} -eq 0 ]]; then
        echo "Warning (set_file_permissions): No suffixes provided. Nothing to do." >&2
        return 0
    fi

    local find_args=("find" "$dir" "-type" "f")
    find_args+=("\(")
    for suffix in "${suffixes[@]}"; do
        find_args+=("-iname" "*.$suffix" "-o")
    done
    unset 'find_args[${#find_args[@]}-1]'
    find_args+=("\)")

    local chmod_perms
    case "$mode" in
        "writable")
            chmod_perms="ug=rw,o=,a+X"
            ;;
        "non-writable")
            chmod_perms="a-w,a+X"
            ;;
    esac

    local file
    while IFS= read -r -d '' file; do
        if ! chmod "$chmod_perms" "$file"; then
            echo "Failed to set '$mode' permissions on: $file" >&2
            ((error_count++))
        fi
    done < <("${find_args[@]}" -print0)

    return "$error_count"
}


# --- Function 2: Set Shebang Files Executable ---

# Function: set_shebang_executable
# Usage: set_shebang_executable <directory>
#   - directory: The target directory to search recursively.
#
# Description:
#   Recursively finds all files within the given directory that start with a
#   shebang line (e.g., #!/bin/bash) and makes them executable for all users
#   (user, group, and others) by adding the execute permission (a+x).
#
# Returns:
#   The number of files for which permission changes failed. Exits with
#   status 1 on invalid input. Also prints a summary of actions to stdout.
set_shebang_executable() {
    local dir="$1"
    local changed_count=0
    local error_count=0

    if [[ -z "$dir" ]]; then
        echo "Error (set_shebang_executable): Directory argument is required." >&2
        return 1
    fi

    if [[ ! -d "$dir" ]]; then
        echo "Error (set_shebang_executable): Directory '$dir' does not exist." >&2
        return 1
    fi

    local file
    while IFS= read -r -d '' file; do
        local first_line
        read -r first_line < "$file"

        if [[ "$first_line" == "#!"* ]]; then
            echo "Found shebang in: $file. Setting executable..."
            if chmod a+x "$file"; then
                ((changed_count++))
            else
                echo "Failed to set executable permission on: $file" >&2
                ((error_count++))
            fi
        fi
    done < <(find "$dir" -type f -print0)

    echo "-----------------------------------------"
    echo "Shebang Scan Complete."
    echo "Files made executable: $changed_count"
    echo "Errors: $error_count"
    echo "-----------------------------------------"

    return "$error_count"
}


# --- Function 3: Convert Windows to Unix Line Endings ---

# Function: convert_windows_to_unix_endings
# Usage: convert_windows_to_unix_endings <directory>
#   - directory: The target directory to search recursively.
#
# Description:
#   Recursively finds all text files within the given directory that use
#   Windows-style line endings (CRLF or '\r\n') and converts them to
#   Unix-style line endings (LF or '\n'). It avoids modifying binary files.
#   It uses the 'dos2unix' command if available for efficiency, otherwise
#   it falls back to using 'sed'.
#
# Returns:
#   The number of files for which conversion failed. Exits with status 1
#   on invalid input or if no conversion tool is found. Also prints a
#   summary of actions to stdout.
convert_windows_to_unix_endings() {
    local dir="$1"
    local converted_count=0
    local error_count=0

    if [[ -z "$dir" ]]; then
        echo "Error (convert_windows_to_unix_endings): Directory argument is required." >&2
        return 1
    fi

    if [[ ! -d "$dir" ]]; then
        echo "Error (convert_windows_to_unix_endings): Directory '$dir' does not exist." >&2
        return 1
    fi

    local converter
    if command -v dos2unix &>/dev/null; then
        converter="dos2unix"
    elif command -v sed &>/dev/null; then
        converter="sed"
    else
        echo "Error (convert_windows_to_unix_endings): Neither 'dos2unix' nor 'sed' command found." >&2
        return 1
    fi
    echo "Using '$converter' for line ending conversion."

    local file
    while IFS= read -r -d '' file; do
        if [[ "$(file -b --mime-type "$file")" != text/* ]]; then
            continue
        fi

        if grep -q $'\r' "$file"; then
            echo "Windows line endings detected in: $file. Converting..."
            local success=0
            if [[ "$converter" == "dos2unix" ]]; then
                if dos2unix "$file" 2>/dev/null; then
                    success=1
                fi
            else # Fallback to sed
                if sed -i 's/\r$//' "$file"; then
                    success=1
                fi
            fi

            if [[ $success -eq 1 ]]; then
                ((converted_count++))
            else
                echo "Failed to convert file: $file" >&2
                ((error_count++))
            fi
        fi
    done < <(find "$dir" -type f -print0)

    echo "-----------------------------------------"
    echo "Line Ending Conversion Complete."
    echo "Files converted to Unix endings: $converted_count"
    echo "Errors: $error_count"
    echo "-----------------------------------------"

    return "$error_count"
}


################################################################################
#                                                                              #
#                            --- EXAMPLE USAGE ---                             #
#                                                                              #
#   To use these examples, uncomment the desired block and run this script.    #
#                                                                              #
################################################################################

# --- Example for set_file_permissions ---
# echo "--- Running Example for set_file_permissions ---"
# mkdir -p /tmp/test_perms
# touch /tmp/test_perms/file.txt /tmp/test_perms/file.log /tmp/test_perms/archive.zip
# chmod 777 /tmp/test_perms/*
# echo "Before:"
# ls -l /tmp/test_perms
# set_file_permissions "/tmp/test_perms" "writable" "txt" "log"
# echo "After:"
# ls -l /tmp/test_perms
# echo "------------------------------------------------"
# echo ""


# --- Example for set_shebang_executable ---
# echo "--- Running Example for set_shebang_executable ---"
# mkdir -p /tmp/test_shebang
# echo "#!/bin/bash" > /tmp/test_shebang/script1.sh
# echo "Just some text" > /tmp/test_shebang/textfile.txt
# echo "#!/usr/bin/env python3" > "/tmp/test_shebang/a script with spaces"
# chmod a-x /tmp/test_shebang/*
# echo "Before:"
# ls -l /tmp/test_shebang
# set_shebang_executable "/tmp/test_shebang"
# echo "After:"
# ls -l /tmp/test_shebang
# echo "------------------------------------------------"
# echo ""


# --- Example for convert_windows_to_unix_endings ---
# echo "--- Running Example for convert_windows_to_unix_endings ---"
# mkdir -p /tmp/test_endings
# printf "Hello\r\nWorld\r\n" > /tmp/test_endings/windows_file.txt
# printf "Hello\nWorld\n" > /tmp/test_endings/unix_file.txt
# printf "Mixed\r\nAnd\nNormal\n" > "/tmp/test_endings/a mixed file with spaces"
# echo "Before (file command output):"
# file /tmp/test_endings/*
# convert_windows_to_unix_endings "/tmp/test_endings"
# echo "After (file command output):"
# file /tmp/test_endings/*
# echo "------------------------------------------------"
# echo ""

```

## Date Command Format Codes
```markdown
| Code        | Meaning                          | Example                  |
| ----------- | -------------------------------- | ------------------------ |
| **%Y**      | Year (4-digit)                   | 2025                     |
| **%y**      | Year (2-digit)                   | 25                       |
| **%C**      | Century                          | 20                       |
| **%G**      | ISO 8601 year                    | 2025                     |
| **%g**      | ISO 8601 year (2-digit)          | 25                       |
| **%m**      | Month (01–12)                    | 08                       |
| **%B**      | Full month name                  | August                   |
| **%b** / %h | Abbrev. month                    | Aug                      |
| **%d**      | Day of month (01–31)             | 20                       |
| **%e**      | Day of month (space padded)      | 20                       |
| **%j**      | Day of year (001–366)            | 232                      |
| **%A**      | Full weekday name                | Wednesday                |
| **%a**      | Abbrev. weekday                  | Wed                      |
| **%u**      | Day of week (1–7, Mon=1)         | 3                        |
| **%w**      | Day of week (0–6, Sun=0)         | 3                        |
| **%U**      | Week number (Sun first)          | 33                       |
| **%W**      | Week number (Mon first)          | 34                       |
| **%V**      | ISO week number (Mon first)      | 34                       |
| **%H**      | Hour (00–23)                     | 13                       |
| **%k**      | Hour (0–23, space pad)           | 13                       |
| **%I**      | Hour (01–12)                     | 01                       |
| **%l**      | Hour (1–12, space pad)           | 1                        |
| **%M**      | Minute (00–59)                   | 45                       |
| **%S**      | Seconds (00–60, leap)            | 07                       |
| **%N**      | Nanoseconds                      | 123456789                |
| **%p**      | AM/PM                            | PM                       |
| **%P**      | am/pm (lowercase)                | pm                       |
| **%r**      | 12-hour clock (hh\:mm\:ss AM/PM) | 01:45:07 PM              |
| **%R**      | 24-hour hh\:mm                   | 13:45                    |
| **%T**      | 24-hour hh\:mm\:ss               | 13:45:07                 |
| **%X**      | Locale time                      | 13:45:07                 |
| **%Z**      | Time zone name                   | EDT                      |
| **%z**      | UTC offset (+hhmm)               | -0400                    |
| **%c**      | Locale date+time                 | Wed Aug 20 13:45:07 2025 |
| **%D**      | Date mm/dd/yy                    | 08/20/25                 |
| **%F**      | Date YYYY-MM-DD                  | 2025-08-20               |
| **%s**      | Epoch seconds                    | 1755711907               |
| **%x**      | Locale date                      | 08/20/25                 |
| **%%**      | Literal %                        | %                        |
| **%n**      | Newline                          | ⏎                        |
| **%t**      | Tab                              | ↹                        |

```

## Setup Rel Backup Dirs
```bash
#!/bin/bash

# A script to create a timestamped backup directory and manage 'latest' and 'previous' symlinks.

# --- Main Function ---
# This function contains the core logic for creating the backup and rotating symlinks.
# It returns 0 on success and 1 on failure.
create_backup_and_rotate_links() {
  local WORK_DIR="$1"

  # --- Pre-flight Checks ---

  # Check if the work directory argument was provided to the function.
  if [ -z "${WORK_DIR}" ]; then
    echo "Error: No work directory specified." >&2
    return 1
  fi

  # Check if the specified work directory exists and is a directory.
  if [ ! -d "${WORK_DIR}" ]; then
    echo "Error: Work directory '${WORK_DIR}' not found or is not a directory." >&2
    return 1
  fi

  echo "Starting backup process in: ${WORK_DIR}"

  # Use a subshell to change directory, so we don't affect the script's main environment.
  (
    cd "${WORK_DIR}" || return 1

    # 1. Create the new timestamped directory.
    # Format: Pre-release_Backup_YYYYMMDD_HHMMSS
    local TIMESTAMP
    TIMESTAMP=$(date +'%Y%m%d_%H%M%S')
    local NEW_DIR_NAME="Pre-release_Backup_${TIMESTAMP}"

    echo "Creating new backup directory: ${NEW_DIR_NAME}"
    mkdir -p "${NEW_DIR_NAME}"

    # 2. Manage the 'latest' and 'previous' symlinks.
    # Check if a 'latest' symlink already exists.
    if [ -L "latest" ]; then
      echo "'latest' symlink exists. Rotating links."
      
      # If 'previous' already exists, remove it first.
      if [ -L "previous" ]; then
        echo "Removing old 'previous' symlink."
        rm "previous"
      fi
      
      # Rename the current 'latest' to 'previous'.
      echo "Renaming 'latest' to 'previous'."
      mv "latest" "previous"
    else
      echo "'latest' symlink does not exist. No rotation needed."
    fi

    # 3. Create the new 'latest' symlink to point to our new directory.
    echo "Creating new 'latest' symlink pointing to ${NEW_DIR_NAME}"
    ln -s "${NEW_DIR_NAME}" "latest"

    echo "Backup process complete."
    echo "  latest -> $(readlink latest)"
    if [ -L "previous" ]; then
      echo "  previous -> $(readlink previous)"
    fi
  )
  
  # Return the exit status of the subshell
  return $?
}


# --- Script Entry Point ---

# Ensure a directory is provided as a command-line argument.
if [ -z "$1" ]; then
  echo "Usage: $0 <path_to_work_directory>"
  exit 1
fi

# Call the main function with the first command-line argument.
if create_backup_and_rotate_links "$1"; then
  echo "Operation completed successfully."
else
  echo "Operation failed."
  exit 1
fi

```

## Find sqlplus directives
```bash
#!/bin/bash

# List of common SQL*Plus directives (add more as needed)
DIRECTIVES="SET|SPOOL|WHENEVER|PROMPT|PAUSE|EXIT|START|@|@@|CONNECT"

# Root directory to search (default: current directory)
ROOT="${1:-.}"

# Recursively find .sql files and check for directives
find "$ROOT" -type f -iname '*.sql' | while read -r file; do
    if grep -Ei "^\s*($DIRECTIVES)\b" "$file" > /dev/null; then
        echo "SQL*Plus directive found in: $file"
    fi
done
```