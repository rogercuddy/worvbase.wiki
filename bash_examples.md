[Syntax Check AF](#syntax-check-af)  
[Aliases](#aliases)  
[Keep Alive Aliases](#keep-alive-aliases)  
[Vim force syntax](#vim-force-syntax-highlighting)  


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
