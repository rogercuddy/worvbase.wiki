[Find ex1](#find-ex1)
[Syntax Check AF](#syntax-check-af)  
[Aliases](#aliases)  
[Keep Alive Aliases](#keep-alive-aliases)  
[Vim force syntax](#vim-force-syntax-highlighting)  
[Bash Logging Library](#bash-logging-library)  
[IS Info](#is-info)  
[Raw CL37TH](#raw-cl37th)  
[Raw GClean Mini](#raw-gclean-mini)  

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


