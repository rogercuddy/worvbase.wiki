[Library Functions](#libfuncs)  

## LibFuncs
```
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