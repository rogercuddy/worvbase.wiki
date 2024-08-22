[Log Lib](#loglib)  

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
