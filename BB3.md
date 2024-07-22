[Library Functions](#libfuncs)  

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