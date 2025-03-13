[Syntax Check AF](#syntax-check-af)  
[Aliases](#aliases)  
[Keep Alive Aliases](#keep-alive-aliases)  
[Vim force syntax](#vim-force-syntax-highlighting)  
[Bash Logging Library](#bash-logging-library)  
[IS Info](#is-info)  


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
