[Syntax Check AF](#syntax-check-af)  
[Aliases](#aliases)  
[Keep Alive Aliases](#keep-alive-aliases)  
[Vim force syntax](#vim-force-syntax-highlighting)  


## Syntax Check AF
```bash
#!/bin/bash

# Script to validate authorized_keys files
# Usage: ./validate_authorized_keys.sh <path_to_authorized_keys_file>

# Exit codes:
# 0 - Validation successful
# 1 - Validation failed
# 2 - File not found or invalid arguments

# Check if file is provided
if [ $# -ne 1 ]; then
    echo "Usage: $0 <authorized_keys_file>"
    exit 2
fi

KEY_FILE="$1"

# Check if file exists and is readable
if [ ! -f "$KEY_FILE" ] || [ ! -r "$KEY_FILE" ]; then
    echo "Error: File '$KEY_FILE' not found or not readable"
    exit 2
fi

# Initialize error counter
error_count=0
line_number=0

# Function to validate from= patterns
validate_from_pattern() {
    local pattern="$1"
    local line_num="$2"
    
    # Check if pattern is properly quoted
    if [[ ! "$pattern" =~ ^\".*\"$ ]]; then
        echo "Line $line_num: from= pattern must be double-quoted"
        return 1
    fi

    # Remove quotes for pattern validation
    pattern=${pattern#\"}
    pattern=${pattern%\"}

    # Split patterns by comma
    IFS=',' read -ra patterns <<< "$pattern"
    for p in "${patterns[@]}"; do
        # Skip empty patterns
        [ -z "$p" ] && continue

        # Handle negation (! prefix)
        if [[ "$p" =~ ^! ]]; then
            p=${p#!}
        fi

        # Check for valid pattern format
        # Allow:
        # - Hostnames (letters, numbers, dots, hyphens)
        # - IPs (IPv4 and IPv6)
        # - CIDR notation
        # - Wildcards (* and ?)
        
        # Remove valid characters and check what's left
        clean_pattern=$(echo "$p" | sed 's/[a-zA-Z0-9.-]//g' | \
                       sed 's/[0-9]\{1,3\}\.[0-9]\{1,3\}\.[0-9]\{1,3\}\.[0-9]\{1,3\}//g' | \
                       sed 's/[0-9a-fA-F:]\+//g' | \
                       sed 's/\/[0-9]\{1,2\}//g' | \
                       sed 's/[?*]//g')
        
        if [ -n "$clean_pattern" ]; then
            echo "Line $line_num: Invalid characters in from= pattern: '$p'"
            return 1
        fi
    done
    
    return 0
}

# Function to validate command=
validate_command() {
    local cmd="$1"
    local line_num="$2"
    
    # Check if command is properly quoted
    if [[ ! "$cmd" =~ ^\".*\"$ ]]; then
        echo "Line $line_num: command= must be double-quoted"
        return 1
    fi

    # Remove quotes and check if command is non-empty
    cmd=${cmd#\"}
    cmd=${cmd%\"}
    
    if [ -z "$cmd" ]; then
        echo "Line $line_num: command= cannot be empty"
        return 1
    fi
    
    return 0
}

# Function to validate SSH key
validate_ssh_key() {
    local key_type="$1"
    local key="$2"
    local line_num="$3"
    
    # Validate key type
    if ! [[ "$key_type" =~ ^(ssh-rsa|ssh-dss|ecdsa-sha2-nistp[0-9]+|ssh-ed25519)$ ]]; then
        echo "Line $line_num: Invalid key type: '$key_type'"
        return 1
    fi

    # Basic base64 validation for the key
    if ! echo "$key" | grep -qE '^[A-Za-z0-9+/=]+$'; then
        echo "Line $line_num: Invalid key format (not base64)"
        return 1
    fi
    
    return 0
}

# Process the file line by line
while IFS= read -r line || [ -n "$line" ]; do
    ((line_number++))
    
    # Skip empty lines and comments
    if [[ -z "$line" ]] || [[ "$line" =~ ^[[:space:]]*# ]]; then
        continue
    fi

    # Check for from= option
    if ! [[ "$line" =~ from=\"[^\"]*\" ]]; then
        echo "Line $line_number: Missing or invalid from= option"
        ((error_count++))
        continue
    fi
    from_option=$(echo "$line" | grep -oE 'from="[^"]*"')

    # Check for command= option
    if ! [[ "$line" =~ command=\"[^\"]*\" ]]; then
        echo "Line $line_number: Missing or invalid command= option"
        ((error_count++))
        continue
    fi
    command_option=$(echo "$line" | grep -oE 'command="[^"]*"')

    # Validate from= pattern
    if ! validate_from_pattern "$from_option" "$line_number"; then
        ((error_count++))
    fi

    # Validate command=
    if ! validate_command "$command_option" "$line_number"; then
        ((error_count++))
    fi

    # Extract key type and key (after options)
    # Remove all options before the key type
    key_part=$(echo "$line" | sed 's/.*\(ssh-rsa\|ssh-dss\|ecdsa-sha2-nistp[0-9]\+\|ssh-ed25519\) /\1 /')
    key_type=$(echo "$key_part" | awk '{print $1}')
    key=$(echo "$key_part" | awk '{print $2}')

    if [ -z "$key_type" ] || [ -z "$key" ]; then
        echo "Line $line_number: Missing or invalid SSH key"
        ((error_count++))
        continue
    fi

    # Validate SSH key
    if ! validate_ssh_key "$key_type" "$key" "$line_number"; then
        ((error_count++))
    fi

done < "$KEY_FILE"

# Print results
if [ $error_count -eq 0 ]; then
    echo "Validation successful: No errors found in $KEY_FILE"
    exit 0
else
    echo "Validation failed: Found $error_count error(s) in $KEY_FILE"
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
