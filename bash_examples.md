[Syntax Check AF](#syntax-check-af)  
[Aliases](#aliases)  
[Keep Alive Aliases](#keep-alive-aliases)  
[Vim force syntax](#vim-force-syntax-highlighting)  


## Syntax Check AF
```bash
#!/bin/bash

# Function to validate a single authorized_keys line
validate_line() {
    local line="$1"
    local line_num="$2"
    local errors=0

    # Skip empty lines and comments
    [[ -z "$line" || "$line" =~ ^# ]] && return 0

    # Basic structure check
    if ! [[ "$line" =~ ^(([a-zA-Z0-9-]+=([^ "]|"[^"]*"))*[[:space:]]+)?(ssh-rsa|ssh-dss|ssh-ed25519|ecdsa-sha2-nistp[0-9]+)[[:space:]]+[A-Za-z0-9+/]+=*([[:space:]]+[^[:space:]]+)?$ ]]; then
        echo "Line $line_num: Invalid key format"
        errors=$((errors + 1))
    fi

    # Check for from= option syntax
    if [[ "$line" =~ from= ]]; then
        if ! [[ "$line" =~ from=\"([^\"]+)\" ]]; then
            echo "Line $line_num: Invalid from= syntax"
            errors=$((errors + 1))
        else
            # Extract from= pattern and validate hostname patterns
            local from_pattern
            from_pattern=$(echo "$line" | sed -n 's/.*from="\([^"]*\)".*/\1/p')
            IFS=',' read -ra patterns <<< "$from_pattern"
            for pattern in "${patterns[@]}"; do
                # Allow single * and ? as valid patterns
                if [[ "$pattern" == "*" || "$pattern" == "?" ]]; then
                    continue
                fi
                # Check for valid hostname patterns including wildcards
                if ! [[ "$pattern" =~ ^[a-zA-Z0-9.*?_/-]+$ ]]; then
                    echo "Line $line_num: Invalid hostname pattern in from= option: $pattern"
                    errors=$((errors + 1))
                fi
            done
        fi
    fi

    # Check for command= option syntax
    if [[ "$line" =~ command= ]]; then
        if ! [[ "$line" =~ command=\"([^\"]+)\" ]]; then
            echo "Line $line_num: Invalid command= syntax"
            errors=$((errors + 1))
        fi
    fi

    # Verify base64 encoded key
    local key_part
    key_part=$(echo "$line" | awk '{for(i=1;i<=NF;i++) if($i ~ /^[A-Za-z0-9+/]+=*$/) print $i}')
    if ! echo "$key_part" | base64 -d >/dev/null 2>&1; then
        echo "Line $line_num: Invalid base64 encoding in key"
        errors=$((errors + 1))
    fi

    return $errors
}

# Main script
if [ $# -ne 1 ]; then
    echo "Usage: $0 authorized_keys_file"
    exit 1
fi

auth_keys_file="$1"

if [ ! -f "$auth_keys_file" ]; then
    echo "Error: File $auth_keys_file does not exist"
    exit 1
fi

total_errors=0
line_num=0

while IFS= read -r line || [ -n "$line" ]; do
    line_num=$((line_num + 1))
    validate_line "$line" "$line_num"
    total_errors=$((total_errors + $?))
done < "$auth_keys_file"

if [ $total_errors -eq 0 ]; then
    echo "Validation successful: No errors found"
    exit 0
else
    echo "Validation failed: Found $total_errors error(s)"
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
