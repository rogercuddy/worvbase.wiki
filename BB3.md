[Execute command](#executecommand)  
[Execute with retry](#executewithretry)  
[Check n Set perms 2](#checksetperms2)  
[Check n Set perms release](#checksetperms)  
[Source Check](#sourceCheck)  
[New Library Functions](#newlibfuncs)  
[Library Functions](#libfuncs)  

## ExecuteCommand
```bash
# Execute a command and capture its output and exit code
#
# This function executes a given command, captures its standard output and
# standard error, and returns the exit code. It also stores the captured
# output in a global variable for later use.
#
# Usage: execute_and_capture "command [args]"
#
# Arguments:
#   $1 - The command to execute, including any arguments
#
# Global variables:
#   function_output - Used to store the captured output of the command
#
# Returns:
#   The exit code of the executed command
#
# Side effects:
#   - Sets the global variable 'function_output' with the command's output
#   - Prints error messages to stderr if the command fails
#
# Example:
#   execute_and_capture "ls -l /nonexistent"
#   if [ $? -ne 0 ]; then
#       echo "Command failed"
#   else
#       echo "Command succeeded. Output:"
#       echo "$function_output"
#   fi
execute_and_capture() {
    local command="$1"
    local output
    local exit_code

    {
        read -r -d '' output
        exit_code=$?
    } < <(eval "$command" 2>&1)

    function_output="$output"

    if [ $exit_code -ne 0 ]; then
        echo "Error: Command '$command' failed with exit code $exit_code" >&2
        echo "Output:" >&2
        echo "$output" >&2
        return $exit_code
    else
        return 0
    fi
}
```

## ExecuteWithRetry
```bash
# Execute a command with retry and capture its output and exit code
#
# This function executes a given command, captures its standard output and
# standard error, and returns the exit code. It will retry the command a 
# specified number of times if it fails, with a configurable delay between attempts.
#
# Usage: execute_and_capture_with_retry "command [args]" [max_attempts] [sleep_seconds]
#
# Arguments:
#   $1 - The command to execute, including any arguments
#   $2 - (Optional) Maximum number of attempts (default: 3)
#   $3 - (Optional) Seconds to sleep between attempts (default: 5)
#
# Global variables:
#   function_output - Used to store the captured output of the command
#
# Returns:
#   The exit code of the executed command (0 if successful, non-zero if all attempts fail)
#
# Side effects:
#   - Sets the global variable 'function_output' with the command's output
#   - Prints error messages to stderr if the command fails
#   - Prints retry information to stderr when retrying
#
# Example:
#   execute_and_capture_with_retry "curl http://example.com" 5 10
#   if [ $? -eq 0 ]; then
#       echo "Command succeeded. Output:"
#       echo "$function_output"
#   else
#       echo "Command failed after all retry attempts"
#   fi
execute_and_capture_with_retry() {
    local command="$1"
    local max_attempts="${2:-3}"
    local sleep_seconds="${3:-5}"
    local output
    local exit_code
    local attempt=1

    while [ $attempt -le $max_attempts ]; do
        {
            read -r -d '' output
            exit_code=$?
        } < <(eval "$command" 2>&1)

        function_output="$output"

        if [ $exit_code -eq 0 ]; then
            return 0
        else
            echo "Attempt $attempt failed. Exit code: $exit_code" >&2
            echo "Output:" >&2
            echo "$output" >&2
            
            if [ $attempt -lt $max_attempts ]; then
                echo "Retrying in $sleep_seconds seconds..." >&2
                sleep $sleep_seconds
            fi
        fi

        ((attempt++))
    done

    echo "Error: Command '$command' failed after $max_attempts attempts" >&2
    return $exit_code
}
```

## CheckSetPerms2
```bash
###################
###############################
# Function: check_and_set_group_write_perms
# Description: Checks if the user has write permissions to a file and its directory.
#              If not, it uses SSH to set group write permissions as the file owner.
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
###############################
check_and_set_group_write_perms() {
  local file="$1"
  
  # Check if file exists
  if [[ ! -e "$file" ]]; then
    log_message "Error: File '$file' does not exist."
    return 1
  fi

  local owner=$(stat -c '%U' "$file")
  local is_directory=false

  # Check if it's a directory
  if [[ -d "$file" ]]; then
    is_directory=true
  fi

  if [[ ! -w "$file" ]]; then
    log_message "User $USER does not have write permissions to $file."

    if [[ ! -w "$(dirname "$file")" ]]; then
      log_message "User $USER also lacks write permissions to the parent directory."
      log_message "Requesting parent directory write permissions from owner..."
      if ssh "$owner" "chmod g+w '$(dirname "$file")'" ; then
        log_message "Successfully set group write permissions on parent directory."
      else
        log_message "Failed to set group write permissions on parent directory."
        return 1
      fi
    fi

    log_message "Requesting write permissions from owner..."
    local chmod_cmd="chmod g+w '$file'"
    if $is_directory ; then
      chmod_cmd="chmod g+w '$file' && find '$file' -type d -exec chmod g+wx {} +"
    fi
    if ssh "$owner" "$chmod_cmd" ; then
      log_message "Successfully set group write permissions on $file."
    else
      log_message "Failed to set group write permissions on $file."
      return 1
    fi
  else
    log_message "User $USER already has write permissions to $file."
  fi

  return 0
}
```

## CheckSetPerms
```bash
###################
###############################
# Function: check_and_set_group_write_perms
# Description: Checks if the user has write permissions to a file, including verifying directory permissions. 
#              If write permissions are lacking, it attempts to set group write permissions via ssh to the owner.
#
# Usage: check_and_set_group_write_perms <file_path>
#
# Arguments:
#   $1 - The path to the file to check and potentially modify permissions
#
# Assumptions:
#   - Script is run as a user who shares group membership with the file owner.
#   - Default SSH key allows passwordless access to the file owner's account on localhost.
#
# Output:
#   Prints messages indicating the status of permissions and actions taken.
#
# Example:
#   check_and_set_group_write_perms "/path/to/your/file.txt"
###############################
check_and_set_group_write_perms() {
  local file="$1"
  local owner=$(stat -c '%U' "$file")

  # Check if the user has write permissions to the file
  if ! [ -w "$file" ]; then
    echo "User $USER does not have write permissions to $file."

    # Check if the user can write to the directory
    if ! [ -w "$(dirname "$file")" ]; then
      echo "User $USER also lacks write permissions to the directory."
      echo "Requesting directory write permissions from owner..."
      # Use ssh to execute a command as the file owner to set group write permissions on the directory
      ssh "$owner" "chmod -R g+w \"$(dirname "$file")\""
    fi

    echo "Requesting file write permissions from owner..."
    # Use ssh to execute a command as the file owner to set group write permissions on the file
    ssh "$owner" "chmod g+w \"$file\""
  else
    echo "User $USER already has write permissions to $file."
  fi
}
```

## SourceCheck
```bash
# Check if the script is being sourced or executed
if [[ "${BASH_SOURCE[0]}" == "${0}" ]]; then
    echo "This script must be sourced, not executed."
    echo "Usage: source ${0}"
    exit 1
fi
```

## NewLibFuncs
```bash
#!/bin/bash

# Define log levels
DEBUG=0
INFO=1
WARNING=2
ERROR=3

# Default log level
LOG_LEVEL=$DEBUG

# Colors for terminal output
if tput setaf 1 &>/dev/null; then
    COLOR_DEBUG=$(tput setaf 2)    # Green
    COLOR_INFO=$(tput setaf 4)     # Blue
    COLOR_WARNING=$(tput setaf 3)  # Yellow
    COLOR_ERROR=$(tput setaf 1)    # Red
    COLOR_RESET=$(tput sgr0)
else
    COLOR_DEBUG=""
    COLOR_INFO=""
    COLOR_WARNING=""
    COLOR_ERROR=""
    COLOR_RESET=""
fi

# Default log file (can be changed using set_log_file function)
LOG_FILE=""

# Function to set log file
set_log_file() {
    LOG_FILE="$1"
}

# Function to log messages
log_message() {
    local log_level=$1
    shift
    local log_message="$@"

    local timestamp=$(date +"%Y-%m-%d %H:%M:%S")
    local color=""
    local level_string=""

    case $log_level in
        $DEBUG)
            color=$COLOR_DEBUG
            level_string="DEBUG"
            ;;
        $INFO)
            color=$COLOR_INFO
            level_string="INFO"
            ;;
        $WARNING)
            color=$COLOR_WARNING
            level_string="WARNING"
            ;;
        $ERROR)
            color=$COLOR_ERROR
            level_string="ERROR"
            ;;
        *)
            color=$COLOR_RESET
            level_string="UNKNOWN"
            ;;
    esac

    # Log to terminal with color if supported
    echo -e "${color}${timestamp} [${level_string}] ${log_message}${COLOR_RESET}"

    # Log to file without color
    if [ -n "$LOG_FILE" ]; then
        echo "${timestamp} [${level_string}] ${log_message}" >> "$LOG_FILE" 2>/dev/null || true
    fi
}

# Wrapper functions for different log levels
log_debug() {
    [ $LOG_LEVEL -le $DEBUG ] && log_message $DEBUG "$@"
}

log_info() {
    [ $LOG_LEVEL -le $INFO ] && log_message $INFO "$@"
}

log_warning() {
    [ $LOG_LEVEL -le $WARNING ] && log_message $WARNING "$@"
}

log_error() {
    log_message $ERROR "$@"
}

# Default log function (uses DEBUG level)
log() {
    log_debug "$@"
}

# Example usage:
# log "This is a default debug message"
# set_log_file "/path/to/logfile.log"
# log_debug "This is a debug message"
# log_info "This is an info message"
# log_warning "This is a warning message"
# log_error "This is an error message"

```


## LibFuncs
```bash
###############################
# Function: log_message
# Description: Logs a message with a timestamp to both stdout and a log file if specified.
#
# Usage: log_message <message>
#
# Arguments:
#   $1 - The message to be logged
#
# Environment Variables:
#   LOG_FILE - If set, specifies the file to which the message will be appended
#
# Output:
#   Prints the timestamped message to stdout
#   Appends the timestamped message to LOG_FILE if it exists
#
# Example:
#   log_message "Process started"
#   LOG_FILE="/var/log/myapp.log" log_message "Error occurred"
###############################
log_message() {
  local message="$1"
  local log_timestamp=$(date "+%Y-%m-%d %H:%M:%S")
  echo "[$log_timestamp] $message"
  [[ -n "${LOG_FILE}" ]] && echo "[$log_timestamp] $message" >> "${LOG_FILE}"
}

###############################
# Function: do_wait
# Description: Displays a simple progress indicator for a specified number of seconds.
#
# Usage: do_wait <seconds>
#
# Arguments:
#   $1 - The number of seconds to wait
#
# Output:
#   Prints a dot every second for the specified duration, then a newline
#
# Example:
#   do_wait 5  # Waits for 5 seconds, printing 5 dots
###############################
do_wait() {
  i=0
  while [[ $i -le $1 ]] ; do
    ((i++))
    printf '.'
    sleep 1
  done
  printf '\n'
  return
}

###############################
# Function: is_color_capable
# Description: Checks if the current terminal supports color output.
#
# Usage: is_color_capable
#
# Returns:
#   0 if the terminal supports color, 1 otherwise
#
# Example:
#   if is_color_capable; then
#     echo "This terminal supports color"
#   else
#     echo "This terminal does not support color"
#   fi
###############################
is_color_capable() {
  if [ -t 1 ] && [ -n "$TERM" ] && [ "$TERM" != "dumb" ] && command -v tput >/dev/null \
    && tput colors >/dev/null 2>&1; then
    return 0 # True, the terminal supports color
  else
    return 1 # False, the terminal does not support color
  fi
}

###############################


###############################
# Function: match_any
# Description: Checks if a given string matches any item in a list of strings.
# 
# Usage: match_any <string_to_match> <item1> <item2> ...
#
# Arguments:
#   $1 - The string to match
#   $2+ - List of items to match against
#
# Returns:
#   0 if a match is found, 1 otherwise
#
# Examples:
#   match_any "apple" "banana" "apple" "orange"  # Returns 0 (match found)
#   match_any "grape" "banana" "apple" "orange"  # Returns 1 (no match)
#   
#   fruits=("banana" "apple" "orange")
#   match_any "apple" "${fruits[@]}"  # Returns 0 (match found)
###############################
match_any() {
  local string="$1"
  shift
  local list=("$@")

  for item in "${list[@]}"; do
    if [[ "$string" == "$item" ]]; then
      return 0
    fi
  done

  return 1
}

###############################
# Function: convert_and_set_permissions
# Description: Converts Windows line endings to Unix line endings and sets
#              executable permissions for files with shebang lines in a directory.
#
# Usage: convert_and_set_permissions <directory_path>
#
# Arguments:
#   $1 - Path to the directory to process
#
# Returns:
#   0 on success, 1 if the provided path is not a directory
#
# Examples:
#   convert_and_set_permissions "/path/to/scripts"
#   convert_and_set_permissions "./my_project"
#   
#   # Process current directory
#   convert_and_set_permissions "."
###############################
convert_and_set_permissions() {
  local dir_path="$1"

  if [[ ! -d "$dir_path" ]]; then
    echo "The provided path is not a directory."
    return 1
  fi

  find "$dir_path" -type f | while read -r file; do
    # Convert Windows line endings to Unix line endings
    if file "$file" | grep -q "CRLF"; then
      sed -i 's/\r$//' "$file"
      echo "Converted line endings for $file"
    fi

    # Check for shebang line and set executable permissions if present
    if head -n 1 "$file" | grep -q "^#!"; then
      chmod ug+x "$file"
      echo "Set executable permissions for $file"
    fi
  done
}
```