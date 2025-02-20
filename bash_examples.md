[Syntax Check AF](#syntax-check-af)  
[Aliases](#aliases)  
[Keep Alive Aliases](#keep-alive-aliases)  
[Vim force syntax](#vim-force-syntax-highlighting)  


## Syntax Check AF
```bash
#!/bin/bash

validate_authorized_keys() {
    local file="$1"
    
    # Check file readability
    if [[ ! -r "$file" ]]; then
        echo "Error: Cannot read file $file"
        return 1
    fi

    # Regex patterns for authorized_keys validation
    local key_patterns=(
        # Basic SSH key patterns
        '^(ssh-rsa|ssh-ed25519|ecdsa-sha2-nistp256|ssh-dss|ssh-ecdsa)'
        # Base64 key validation
        '[A-Za-z0-9+/]+={0,2}$'
    )

    # Known valid options
    local valid_options=(
        "command="
        "from="
        "environment="
        "no-port-forwarding"
        "no-X11-forwarding"
        "no-agent-forwarding"
        "no-pty"
        "permitopen="
        "tunnel="
    )

    # Detailed line parsing and validation
    while IFS= read -r line; do
        # Skip empty lines and comments
        [[ -z "$line" || "$line" =~ ^\s*# ]] && continue

        # Validate key components
        local valid_line=0
        for pattern in "${key_patterns[@]}"; do
            if [[ "$line" =~ $pattern ]]; then
                valid_line=1
                break
            fi
        done

        # Check for invalid characters or suspicious patterns
        if [[ "$line" =~ [\(\)\{\}\;\&\|\`] ]]; then
            echo "WARNING: Potential shell injection in line: $line"
        fi

        # Validate options
        for option in "${valid_options[@]}"; do
            if [[ "$line" =~ $option ]]; then
                # Additional checks for specific options
                case "$option" in
                  "from=")
                        # Explicitly check for single * or other patterns
                        if ! [[ "$line" =~ from=((\*)|(\*|\?|[0-9\.]+|[0-9\.\*\?]+)) ]] && 
                           ! [[ "$line" =~ from=\* ]]; then
                            echo "Invalid 'from=' specification: $line"
                        fi
                        ;;
                    "command=")
                        # Basic command validation
                        if [[ "$line" =~ command=[[:space:]]*[\'\"]\; ]]; then
                            echo "Potential shell injection in command: $line"
                        fi
                        ;;
                esac
            fi
        done

        # Final validation status
        if [[ $valid_line -eq 0 ]]; then
            echo "INVALID KEY LINE: $line"
        fi
    done < "$file"
}

# Process multiple files
for file in "$@"; do
    echo "Validating $file:"
    validate_authorized_keys "$file"
done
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
