[Bash Test Conditions Cheat Sheet](#bash-test-conditions-cheat-sheet)  
[Bash Environment Variables Testing Crash Course](#bash-environment-variables-testing-crash-course)  
[Bash functions crash course](#bash-functions-crash-course)  
[Bash Functions Crash Course 2](#bash-functions-crash-course-2)  
[Bash Crash Course: Essential Concepts & Best Practices](#bash-crash-course-essential-concepts-and-best-practices)  


# Bash Test Conditions Cheat Sheet

## File Tests
```
[ -a FILE ]      # File exists (deprecated, use -e)
[ -e FILE ]      # File exists
[ -f FILE ]      # Regular file
[ -d FILE ]      # Directory exists
[ -h FILE ]      # Symbolic link
[ -L FILE ]      # Same as -h (symbolic link)
[ -r FILE ]      # Readable
[ -w FILE ]      # Writable
[ -x FILE ]      # Executable or searchable (directory)
[ -s FILE ]      # File exists and has size > 0
[ -O FILE ]      # Owned by effective UID
[ -G FILE ]      # Owned by effective GID
[ -N FILE ]      # Modified since last read
```

## String Tests
```
[ -z STRING ]    # String is empty (zero length)
[ -n STRING ]    # String is NOT empty
[ STRING1 = STRING2 ]    # Equal strings
[ STRING1 != STRING2 ]   # Not equal
[ STRING1 < STRING2 ]    # Less than (alphabetical)
[ STRING1 > STRING2 ]    # Greater than (alphabetical)
[ STRING =~ REGEX ]      # Regex match (bash only)
```

## Integer Tests
```
[ NUM1 -eq NUM2 ]    # Equal
[ NUM1 -ne NUM2 ]    # Not equal
[ NUM1 -lt NUM2 ]    # Less than
[ NUM1 -le NUM2 ]    # Less than or equal
[ NUM1 -gt NUM2 ]    # Greater than
[ NUM1 -ge NUM2 ]    # Greater or equal
```

## File Type Tests
```
[ -b FILE ]      # Block device
[ -c FILE ]      # Character device
[ -p FILE ]      # Named pipe (FIFO)
[ -S FILE ]      # Socket
[ -k FILE ]      # Sticky bit set
```

## File Comparison
```
[ FILE1 -nt FILE2 ]    # Newer than
[ FILE1 -ot FILE2 ]    # Older than
[ FILE1 -ef FILE2 ]    # Same device and inode (hard links)
```

## File Permission Tests
```
[ -u FILE ]      # SUID bit set
[ -g FILE ]      # SGID bit set
[ -k FILE ]      # Sticky bit set
[ -G FILE ]      # Owned by effective GID
[ -O FILE ]      # Owned by effective UID
```

## Compound Tests
```
[ COND1 -a COND2 ]    # AND (old style)
[ COND1 -o COND2 ]    # OR (old style)
[[ COND1 && COND2 ]]   # AND (modern)
[[ COND1 || COND2 ]]   # OR (modern)
[ ! EXPR ]            # NOT
```

## Arithmetic Tests
```
(( a == b ))     # Equal
(( a != b ))     # Not equal
(( a < b ))      # Less than
(( a <= b ))     # Less than or equal
(( a > b ))      # Greater than
(( a >= b ))     # Greater or equal
(( a && b ))     # Logical AND
(( a || b ))     # Logical OR
(( !a ))         # Logical NOT
```

## String Pattern Matching
```
[[ $var == pattern ]]      # Pattern matching
[[ $var =~ regex ]]       # Regex match (stores in BASH_REMATCH)
[[ $var == *glob* ]]      # Wildcard pattern
[[ $var = *"substring"* ]] # Substring match
```

## File Descriptor Tests
```
[ -t FD ]        # FD is open and refers to terminal
[ -p FD ]        # Named pipe (FIFO)
```

## Advanced String Tests
```
[[ $var ]]          # String is non-empty (like -n)
[[ ! $var ]]        # String is empty (like -z)
[[ $var1 == $var2 ]] # String equality
[[ $var1 != $var2 ]] # String inequality
[[ $var1 < $var2 ]]  # Lexicographic comparison
```

## File Time Tests
```
[ FILE1 -nt FILE2 ]    # FILE1 newer than FILE2
[ FILE1 -ot FILE2 ]    # FILE1 older than FILE2
```

## Common Combinations
```
# File exists and is readable
[ -f FILE ] && [ -r FILE ]

# Directory exists and is writable
[ -d DIR ] && [ -w DIR ]

# Check if variable is integer
[[ $var =~ ^[0-9]+$ ]]

# Check if file exists and is not empty
[ -s FILE ]

# Check if executable exists in PATH
type -p command >/dev/null

# Check if running as root
[ $(id -u) -eq 0 ]
```

## Tips:
- Use `[[ ... ]]` for bash (more features, no word splitting)
- Use `[ ... ]` or `test` for POSIX/sh compatibility
- Quote variables: `"$var"` to prevent word splitting
- Use `(( ))` for arithmetic, `[[ ]]` for strings and files

## Quick Reference Examples:
```bash
# File exists and is readable
if [ -r "$file" ]; then ...

# String is not empty and not just whitespace
if [[ -n "${var// }" ]]; then ...

# Check if number
if [[ $var =~ ^[0-9]+$ ]]; then ...

# Check if command succeeded
if command -v program > /dev/null; then ...

# Check if running as root
if [ "$EUID" -eq 0 ]; then ...
```

# Bash Environment Variables Testing Crash Course

## **1. Basic Syntax: `[ ]` vs `[[ ]]` vs `test`**

```bash
# Three equivalent ways:
[ -z "$VAR" ]        # Old POSIX style
test -z "$VAR"       # test command style
[[ -z "$VAR" ]]      # Bash-specific (recommended)
```

**Use `[[ ]]`** for Bash scripts - it's safer and more powerful.

## **2. Check if Variable is EMPTY or UNSET**

### **Empty vs Unset:**
```bash
VAR=""               # Empty string (set but empty)
unset VAR            # Variable doesn't exist
```

### **Check if EMPTY or UNSET:**
```bash
# Check if variable is empty OR unset
if [[ -z "${VAR}" ]]; then
    echo "VAR is empty or unset"
fi

# Alternative: check if variable is empty string
if [[ "${VAR}" = "" ]]; then
    echo "VAR is empty string"
fi
```

### **Check if NOT EMPTY:**
```bash
if [[ -n "${VAR}" ]]; then
    echo "VAR is NOT empty"
fi
```

## **3. Check if Variable is SET (Exists)**

```bash
# Check if variable is SET (even if empty)
if [[ -v VAR ]]; then
    echo "VAR is set (may be empty)"
fi

# Check if variable is UNSET (doesn't exist)
if [[ ! -v VAR ]]; then
    echo "VAR is not set"
fi

# Alternative for older Bash (<4.2)
if [ -z "${VAR+x}" ]; then
    echo "VAR is unset"
fi
```

## **4. String Comparisons**

### **Equal to string:**
```bash
if [[ "$VAR" == "hello" ]]; then
    echo "VAR equals 'hello'"
fi

# Case insensitive match
if [[ "${VAR,,}" == "hello" ]]; then
    echo "VAR equals 'hello' (case insensitive)"
fi

# With regex (Bash 3.2+)
if [[ "$VAR" =~ ^[0-9]+$ ]]; then
    echo "VAR contains only digits"
fi
```

### **Not equal to string:**
```bash
if [[ "$VAR" != "hello" ]]; then
    echo "VAR is NOT 'hello'"
fi
```

### **Contains substring:**
```bash
if [[ "$VAR" == *"substring"* ]]; then
    echo "VAR contains 'substring'"
fi

# Alternative with regex
if [[ "$VAR" =~ substring ]]; then
    echo "VAR contains 'substring'"
fi
```

### **Starts/Ends with:**
```bash
if [[ "$VAR" == prefix* ]]; then
    echo "VAR starts with 'prefix'"
fi

if [[ "$VAR" == *suffix ]]; then
    echo "VAR ends with 'suffix'"
fi
```

## **5. Numeric Comparisons**

**Use `(( ))` for arithmetic comparisons:**

```bash
# Check if equal to number
if (( VAR == 42 )); then
    echo "VAR equals 42"
fi

# Check if not equal
if (( VAR != 42 )); then
    echo "VAR is NOT 42"
fi

# Greater than / Less than
if (( VAR > 10 )); then
    echo "VAR > 10"
fi

if (( VAR < 10 )); then
    echo "VAR < 10"
fi

if (( VAR >= 10 && VAR <= 20 )); then
    echo "VAR between 10 and 20"
fi
```

## **6. Boolean/Flag Variables**

```bash
# Common pattern for flags
DEBUG=false
if [[ "$DEBUG" == "true" ]]; then
    echo "Debug mode enabled"
fi

# Check for any non-empty value as "true"
if [[ -n "$VERBOSE" ]]; then
    echo "Verbose mode"
fi
```

## **7. Array Variables**

```bash
# Check if array is empty
ARR=()
if [[ ${#ARR[@]} -eq 0 ]]; then
    echo "Array is empty"
fi

# Check if array has elements
if [[ ${#ARR[@]} -gt 0 ]]; then
    echo "Array has ${#ARR[@]} elements"
fi

# Check if specific index exists
if [[ -v ARR[0] ]]; then
    echo "First array element exists"
fi
```

## **8. Default Values & Fallbacks**

```bash
# Use default if variable is empty/unset
echo "${VAR:-default}"        # Output: default if VAR empty/unset
echo "${VAR-default}"         # Output: default only if VAR unset

# Assign default if empty
: "${VAR:=default}"           # Set VAR to default if empty/unset

# Error if empty
: "${VAR:?Variable is required}"  # Exit with error if empty/unset

# Alternative value if NOT empty
echo "${VAR:+alternative}"    # Output: alternative if VAR NOT empty
```

## **9. Complete Reference Table**

| Test | Syntax | Description |
|------|--------|-------------|
| **Empty** | `[[ -z "$VAR" ]]` | True if VAR is empty string or unset |
| **Not Empty** | `[[ -n "$VAR" ]]` | True if VAR has content |
| **Set (exists)** | `[[ -v VAR ]]` | True if VAR is defined (even if empty) |
| **Equal string** | `[[ "$VAR" == "text" ]]` | String equality |
| **Not equal string** | `[[ "$VAR" != "text" ]]` | String inequality |
| **Regex match** | `[[ "$VAR" =~ pattern ]]` | Regex match |
| **Equal number** | `(( VAR == 42 ))` | Numeric equality |
| **Greater than** | `(( VAR > 10 ))` | Numeric comparison |
| **Contains** | `[[ "$VAR" == *"sub"* ]]` | Substring check |
| **Starts with** | `[[ "$VAR" == "prefix"* ]]` | Prefix check |
| **Ends with** | `[[ "$VAR" == *"suffix" ]]` | Suffix check |

## **10. Common Patterns & Examples**

### **Example 1: Validate required variables**
```bash
#!/bin/bash
# validate_vars.sh

REQUIRED_VARS=("DB_HOST" "DB_USER" "DB_PASS")

for var in "${REQUIRED_VARS[@]}"; do
    if [[ -z "${!var}" ]]; then
        echo "ERROR: $var is required but not set"
        exit 1
    fi
done

echo "All required variables are set"
```

### **Example 2: Configuration with defaults**
```bash
#!/bin/bash
# config_with_defaults.sh

# Set defaults if not provided
: "${PORT:=8080}"
: "${HOST:=localhost}"
: "${DEBUG:=false}"

echo "Configuration:"
echo "  Port: $PORT"
echo "  Host: $HOST"
echo "  Debug: $DEBUG"

# Validate numeric port
if (( PORT < 1 || PORT > 65535 )); then
    echo "ERROR: Port must be between 1 and 65535"
    exit 1
fi

# Validate host format
if [[ ! "$HOST" =~ ^[a-zA-Z0-9.-]+$ ]]; then
    echo "ERROR: Invalid hostname format"
    exit 1
fi
```

### **Example 3: Command-line flag processing**
```bash
#!/bin/bash
# flag_processing.sh

VERBOSE=false
FORCE=false
COUNT=1

# Parse arguments
while [[ $# -gt 0 ]]; do
    case "$1" in
        -v|--verbose)
            VERBOSE=true
            shift
            ;;
        -f|--force)
            FORCE=true
            shift
            ;;
        -c|--count)
            if [[ -n "$2" ]] && [[ "$2" =~ ^[0-9]+$ ]]; then
                COUNT="$2"
                shift 2
            else
                echo "ERROR: --count requires a number"
                exit 1
            fi
            ;;
        *)
            echo "Unknown option: $1"
            exit 1
            ;;
    esac
done

# Use the variables
if [[ "$VERBOSE" == "true" ]]; then
    echo "Verbose mode enabled"
fi

if (( COUNT > 10 )); then
    echo "Warning: Count is high ($COUNT)"
fi
```

### **Example 4: Environment-specific logic**
```bash
#!/bin/bash
# env_specific.sh

# Check environment
if [[ -z "$ENVIRONMENT" ]]; then
    ENVIRONMENT="development"
fi

case "$ENVIRONMENT" in
    production)
        echo "Running in PRODUCTION mode"
        LOG_LEVEL="ERROR"
        ;;
    staging)
        echo "Running in STAGING mode"
        LOG_LEVEL="WARN"
        ;;
    development|"")
        echo "Running in DEVELOPMENT mode"
        LOG_LEVEL="DEBUG"
        ;;
    *)
        echo "ERROR: Unknown environment: $ENVIRONMENT"
        exit 1
        ;;
esac

# Ensure LOG_LEVEL is valid
VALID_LEVELS=("DEBUG" "INFO" "WARN" "ERROR" "FATAL")
if [[ ! " ${VALID_LEVELS[*]} " =~ " ${LOG_LEVEL} " ]]; then
    echo "ERROR: Invalid log level: $LOG_LEVEL"
    exit 1
fi
```

### **Example 5: File paths from environment**
```bash
#!/bin/bash
# file_path_check.sh

# Check if path exists and is readable
if [[ -n "$CONFIG_FILE" ]]; then
    if [[ ! -f "$CONFIG_FILE" ]]; then
        echo "ERROR: Config file not found: $CONFIG_FILE"
        exit 1
    fi
    
    if [[ ! -r "$CONFIG_FILE" ]]; then
        echo "ERROR: Cannot read config file: $CONFIG_FILE"
        exit 1
    fi
else
    echo "WARNING: CONFIG_FILE not set, using default"
    CONFIG_FILE="/etc/app/default.conf"
fi

# Check if directory exists and is writable
if [[ -n "$LOG_DIR" ]]; then
    if [[ ! -d "$LOG_DIR" ]]; then
        echo "Creating log directory: $LOG_DIR"
        mkdir -p "$LOG_DIR"
    fi
    
    if [[ ! -w "$LOG_DIR" ]]; then
        echo "ERROR: Cannot write to log directory: $LOG_DIR"
        exit 1
    fi
fi
```

## **11. Pitfalls & Best Practices**

### **ALWAYS quote variables in `[ ]` tests:**
```bash
# WRONG: Fails if VAR has spaces
[ -z $VAR ]

# RIGHT: Always quote
[ -z "$VAR" ]

# With [[ ]], quoting is less critical but still good practice
[[ -z "$VAR" ]]
```

### **Check multiple conditions:**
```bash
# AND condition
if [[ -n "$VAR" ]] && [[ "$VAR" != "test" ]]; then
    echo "VAR is set and not 'test'"
fi

# OR condition
if [[ -z "$VAR" ]] || [[ "$VAR" == "default" ]]; then
    echo "VAR is empty or 'default'"
fi
```

### **Use `(( ))` for arithmetic, not `[[ ]]`:**
```bash
# WRONG: String comparison for numbers
if [[ "$VAR" -eq 42 ]]; then  # Works but not ideal

# BETTER: Use arithmetic context
if (( VAR == 42 )); then
```

### **Test for "truthy" values:**
```bash
# Check for any "true-like" value
if [[ "$ENABLE_FEATURE" =~ ^(1|true|yes|on|enabled)$ ]]; then
    echo "Feature enabled"
fi
```

## **12. Quick Reference Cheat Sheet**

```bash
# Copy-paste ready tests
isEmpty() { [[ -z "${1}" ]]; }
isSet() { [[ -v "${1}" ]]; }
isNumber() { [[ "${1}" =~ ^[0-9]+$ ]]; }
isEqual() { [[ "${1}" == "${2}" ]]; }
isGreater() { (( ${1} > ${2} )); }
isFile() { [[ -f "${1}" ]]; }
isDir() { [[ -d "${1}" ]]; }
```

**Remember:** `[[ ]]` is Bash-specific, `[ ]` is POSIX-compatible. Use `[[ ]]` for Bash scripts, `[ ]` for maximum portability (e.g., `/bin/sh` scripts).

# Bash functions crash course

## Basic Function Syntax

### Basic Function Definition
```bash
# Method 1: Using function keyword
function function_name {
    # commands
}

# Method 2: Compact form
function_name() {
    # commands
}
```

### Example: Basic Function
```bash
# Define function
greet() {
    echo "Hello, $1!"
}

# Call function
greet "Alice"  # Output: Hello, Alice!
```

## Function Parameters

### Accessing Arguments
```bash
# $1, $2, etc. for positional parameters
# $@ for all arguments, $# for argument count
show_args() {
    echo "First arg: $1"
    echo "All args: $@"
    echo "Total args: $#"
}
```

## Return Values

### Using Return Codes
```bash
check_file() {
    if [ -f "$1" ]; then
        return 0  # Success
    else
        return 1  # Failure
    fi
}

# Check return value
if check_file "myfile.txt"; then
    echo "File exists"
fi
```

### Returning Values via Echo
```bash
get_timestamp() {
    echo $(date +%s)
}

# Capture output
ts=$(get_timestamp)
```

## Variable Scope

### Local Variables
```bash
myfunc() {
    local var1="local"  # Local to function
    global_var="global"   # Global variable
    echo $var1
}
```

## Advanced Examples

### 1. Function with Default Parameters
```bash
greet() {
    local name=${1:-"Guest"}
    local greeting=${2:-"Hello"}
    echo "$greeting, $name!"
}
greet            # Hello, Guest!
greet "Alice"    # Hello, Alice!
greet "Bob" "Hi" # Hi, Bob!
```

### 2. Function That Returns Array
```bash
get_users() {
    # Simulate returning multiple values
    echo "alice" "bob" "charlie"
}

# Read into array
users=($(get_users))
echo "First user: ${users[0]}"  # alice
```

### 3. Error Handling
```bash
# Function with error handling
safe_rm() {
    if [ ! -f "$1" ]; then
        echo "Error: File not found: $1" >&2
        return 1
    fi
    rm "$1"
}
```

### 4. Recursive Function
```bash
factorial() {
    local n=$1
    if [ $n -le 1 ]; then
        echo 1
    else
        local prev=$(factorial $((n-1)))
        echo $((n * prev))
    fi
}
```

## Best Practices

### 1. Function Declaration Order
```bash
# Define functions at the top of script
# or in a separate functions.sh file

# Good practice: main() pattern
main() {
    local option=$1
    case $option in
        start) start_service ;;
        stop) stop_service ;;
        *) echo "Invalid option" ;;
    esac
}

# Call main with script arguments
main "$@"
```

### 2. Input Validation
```bash
validate_input() {
    if [[ -z "$1" ]]; then
        echo "Error: Argument required" >&2
        return 1
    fi
}
```

### 3. Using Local Variables
```bash
calculate() {
    local result  # Always declare local variables
    local input=$1
    
    result=$((input * 2))
    echo $result
}
```

## Advanced Patterns

### 1. Function that returns array
```bash
get_files() {
    local files=()
    for file in "$@"; do
        if [ -f "$file" ]; then
            files+=("$file")
        fi
    done
    echo "${files[@]}"
}
```

### 2. Function with Options
```bash
process() {
    local verbose=false
    local input=""
    
    while getopts ":v" opt; do
        case $opt in
            v) verbose=true ;;
            \?) echo "Invalid option" >&2 ;;
        esac
    done
    shift $((OPTIND-1))
    
    echo "Processing: $1"
}
```

## Common Patterns

### 1. Function that Returns Success/Failure
```bash
file_exists() {
    [ -f "$1" ] && return 0 || return 1
}

if file_exists "myfile.txt"; then
    echo "File exists"
fi
```

### 2. Function with Default Arguments
```bash
connect() {
    local host=${1:-localhost}
    local port=${2:-8080}
    echo "Connecting to $host:$port"
}
```

### 3. Logging Function
```bash
log() {
    local level=$1
    shift
    local message="$@"
    echo "[$(date)] [$level] $message"
}

log "INFO" "Process started"
log "ERROR" "Something went wrong"
```

## Best Practices Summary

1. **Always use `local` for function-scoped variables**
2. **Use `return` only for exit codes (0 for success, non-zero for errors)**
3. **Use `echo` to return data from functions**
4. **Validate inputs at function start**
5. **Use descriptive function names**
6. **Document with comments for complex functions**

## Example: Complete Function Library

```bash
#!/bin/bash

# Logging function
log() {
    echo "$(date +%Y-%m-%d\ %H:%M:%S) - $1"
}

# Error handling
die() {
    echo "ERROR: $1" >&2
    exit 1
}

# Main function (common pattern)
main() {
    local action=${1:-help}
    
    case "$action" in
        start) start_service ;;
        stop) stop_service ;;
        *) show_help ;;
    esac
}

# Start the script
main "$@"
```

## Key Takeaways:
1. Functions must be defined before they're called
2. Variables are global by default; use `local` keyword for local scope
3. Use `return` for exit status, `echo` for returning data
4. Functions can be recursive
5. All variables are global unless declared with `local`
6. Use `shift` to handle multiple arguments
7. Always validate and sanitize inputs
8. Use `set -euo pipefail` for better error handling


# Bash Functions Crash Course 2

## Basic Function Syntax

### Basic Function Definition
```bash
# Method 1: Using function keyword
function function_name {
    # commands
}

# Method 2: Compact form
function_name() {
    # commands
}
```

### Example: Basic Function
```bash
# Define function
greet() {
    echo "Hello, $1!"
}

# Call function
greet "Alice"  # Output: Hello, Alice!
```

## Function Parameters

### Accessing Arguments
```bash
# $1, $2, etc. for positional parameters
# $@ for all arguments, $# for argument count
show_args() {
    echo "First arg: $1"
    echo "All args: $@"
    echo "Total args: $#"
}
```

## Return Values

### Using Return Codes
```bash
check_file() {
    if [ -f "$1" ]; then
        return 0  # Success
    else
        return 1  # Failure
    fi
}

# Check return value
if check_file "myfile.txt"; then
    echo "File exists"
fi
```

### Returning Values via Echo
```bash
get_timestamp() {
    echo $(date +%s)
}

# Capture output
ts=$(get_timestamp)
```

## Variable Scope

### Local Variables
```bash
myfunc() {
    local var1="local"  # Local to function
    global_var="global"   # Global variable
    echo $var1
}
```

## Advanced Examples

### 1. Function with Default Parameters
```bash
greet() {
    local name=${1:-"Guest"}
    local greeting=${2:-"Hello"}
    echo "$greeting, $name!"
}
greet            # Hello, Guest!
greet "Alice"    # Hello, Alice!
greet "Bob" "Hi" # Hi, Bob!
```

### 2. Function That Returns Array
```bash
get_users() {
    # Simulate returning multiple values
    echo "alice" "bob" "charlie"
}

# Read into array
users=($(get_users))
echo "First user: ${users[0]}"  # alice
```

### 3. Error Handling
```bash
# Function with error handling
safe_rm() {
    if [ ! -f "$1" ]; then
        echo "Error: File not found: $1" >&2
        return 1
    fi
    rm "$1"
}
```

### 4. Recursive Function
```bash
factorial() {
    local n=$1
    if [ $n -le 1 ]; then
        echo 1
    else
        local prev=$(factorial $((n-1)))
        echo $((n * prev))
    fi
}
```

## Best Practices

### 1. Function Declaration Order
```bash
# Define functions at the top of script
# or in a separate functions.sh file

# Good practice: main() pattern
main() {
    local option=$1
    case $option in
        start) start_service ;;
        stop) stop_service ;;
        *) echo "Invalid option" ;;
    esac
}

# Call main with script arguments
main "$@"
```

### 2. Input Validation
```bash
validate_input() {
    if [[ -z "$1" ]]; then
        echo "Error: Argument required" >&2
        return 1
    fi
}
```

### 3. Using Local Variables
```bash
calculate() {
    local result  # Always declare local variables
    local input=$1
    
    result=$((input * 2))
    echo $result
}
```

## Advanced Patterns

### 1. Function that returns array
```bash
get_files() {
    local files=()
    for file in "$@"; do
        if [ -f "$file" ]; then
            files+=("$file")
        fi
    done
    echo "${files[@]}"
}
```

### 2. Function with Options
```bash
process() {
    local verbose=false
    local input=""
    
    while getopts ":v" opt; do
        case $opt in
            v) verbose=true ;;
            \?) echo "Invalid option" >&2 ;;
        esac
    done
    shift $((OPTIND-1))
    
    echo "Processing: $1"
}
```

## Common Patterns

### 1. Function that Returns Success/Failure
```bash
file_exists() {
    [ -f "$1" ] && return 0 || return 1
}

if file_exists "myfile.txt"; then
    echo "File exists"
fi
```

### 2. Function with Default Arguments
```bash
connect() {
    local host=${1:-localhost}
    local port=${2:-8080}
    echo "Connecting to $host:$port"
}
```

### 3. Logging Function
```bash
log() {
    local level=$1
    shift
    local message="$@"
    echo "[$(date)] [$level] $message"
}

log "INFO" "Process started"
log "ERROR" "Something went wrong"
```

## Best Practices Summary

1. **Always use `local` for function-scoped variables**
2. **Use `return` only for exit codes (0 for success, non-zero for errors)**
3. **Use `echo` to return data from functions**
4. **Validate inputs at function start**
5. **Use descriptive function names**
6. **Document with comments for complex functions**

## Example: Complete Function Library

```bash
#!/bin/bash

# Logging function
log() {
    echo "$(date +%Y-%m-%d\ %H:%M:%S) - $1"
}

# Error handling
die() {
    echo "ERROR: $1" >&2
    exit 1
}

# Main function (common pattern)
main() {
    local action=${1:-help}
    
    case "$action" in
        start) start_service ;;
        stop) stop_service ;;
        *) show_help ;;
    esac
}

# Start the script
main "$@"
```

## Key Takeaways:
1. Functions must be defined before they're called
2. Variables are global by default; use `local` keyword for local scope
3. Use `return` for exit status, `echo` for returning data
4. Functions can be recursive
5. All variables are global unless declared with `local`
6. Use `shift` to handle multiple arguments
7. Always validate and sanitize inputs
8. Use `set -euo pipefail` for better error handling

This covers the essentials of Bash functions. Practice with small scripts to build confidence!

# Bash Crash Course: Essential Concepts and Best Practices

## 1. **Quoting and Variable Expansion**
```bash
# Always quote variables with double quotes
name="John Doe"
echo "$name"      # Good
echo $name        # Bad - word splitting issues

# Use curly braces for variable boundaries
file="file.txt"
cp "$file" "${file}.bak"  # Prevents "file.txt.bak" confusion

# Use ${var:-default} for default values
echo ${NAME:-Guest}  # Guest if NAME not set
```

## 2. **Exit Codes and Error Handling**
```bash
# Check if last command succeeded
if command; then
    echo "Success"
else
    echo "Failed with exit code $?"
fi

# Use set -e to exit on error
set -e  # Exit on first error
set -o pipefail  # Catch pipe failures
set -u  # Error on undefined variables
set -x  # Debug mode (comment out for production)

# Better: trap errors
trap 'echo "Error on line $LINENO" >&2' ERR
```

## 3. **String Manipulation**
```bash
# String length
str="hello"
echo ${#str}  # 5

# Substrings
${str:0:3}    # First 3 chars
${str: -3}     # Last 3 chars
${str/old/new} # Replace first occurrence
${str//old/new} # Replace all

# Case conversion
str="hello"
${str^}  # Hello (first char uppercase)
${str^^}  # HELLO (all uppercase)
${str,,}  # hello (all lowercase)
```

## 4. **Arrays**
```bash
# Regular arrays
fruits=("apple" "banana" "cherry")
fruits+=("date")  # Add element
echo ${fruits[0]}  # apple
echo ${#fruits[@]}  # Array length
echo ${fruits[@]}   # All elements

# Iterate
for fruit in "${fruits[@]}"; do
    echo "$fruit"
done

# Associative arrays (bash 4+)
declare -A user
user[name]="Alice"
user[age]=30
```

## 5. **Process Substitution**
```bash
# Compare two files
diff <(sort file1.txt) <(sort file2.txt)

# Process substitution
while read -r line; do
    echo "Processing: $line"
done  <(find . -name "*.txt")
```

## 6. **Signal Handling and Traps**
```bash
cleanup() {
    echo "Cleaning up..."
    rm -f /tmp/tempfile
}

trap cleanup EXIT  # Cleanup on exit
trap 'echo Interrupted; exit 1' INT  # Handle Ctrl+C
trap 'echo "Error on line $LINENO"' ERR
```

## 7. **Process Management**
```bash
# Run in background
sleep 10 &
bg_pid=$!

# Wait for process
wait $bg_pid
echo "Process $bg_pid completed with code $?"

# Run with timeout
timeout 5s long_running_command
```

## 8. **Debugging and Logging**
```bash
# Debug mode
set -x  # Trace execution
set -v  # Verbose
set -n  # Syntax check only

# Better logging
log() {
    echo "[$(date +'%Y-%m-%d %H:%M:%S')] $*" >> /var/log/myscript.log
}
```

## 9. **Input Validation and Sanitization**
```bash
# Validate numeric input
if [[ ! $input =~ ^[0-9]+$ ]]; then
    echo "Numbers only!" >&2
    exit 1
fi

# Check for required arguments
if [ $# -lt 2 ]; then
    echo "Usage: $0 <file> <count>" >&2
    exit 1
fi
```

## 10. **Security Best Practices**
```bash
# Never do this:
rm -rf "$DIR/$FILE"  # Risk of command injection

# Do this instead:
rm -rf "${DIR}/${FILE}"  # Quoted variables

# Use mktemp for temp files
tempfile=$(mktemp /tmp/myapp.XXXXXX)
trap "rm -f '$tempfile'" EXIT

# Validate file paths
if [[ "$file" != "${file#/}" ]]; then
    echo "Absolute path required"
    exit 1
fi
```

## 11. **Arrays and Lists**
```bash
# Splitting strings into arrays
IFS=',' read -ra arr << "a,b,c,d"
echo "${arr[1]}"  # b

# Globbing with arrays
files=(*.txt)
echo "Found ${#files[@]} text files"
```

## 12. **Arithmetic and Math**
```bash
# Integer arithmetic
(( result = 5 + 3 ))
(( count++ ))
(( count++ ))

# Floating point (requires bc or awk)
echo "scale=2; 5/3" | bc -l

# Random numbers
echo $RANDOM  # 0-32767
echo $((RANDOM % 100))  # 0-99
```

## 13. **File and Directory Operations**
```bash
# Safe file reading
while IFS= read -r line || [[ -n "$line" ]]; do
    echo "Processing: $line"
done < input.txt

# Find and process
find . -name "*.txt" -exec grep -l "pattern" {} \;

# Safe directory navigation
cd "$(dirname "$0")"  # Go to script directory
```

## 14. **Command Substitution Best Practices**
```bash
# Use $() instead of backticks
files=$(ls -1)  # Good
files=`ls -1`    # Avoid (harder to read, nesting issues)

# Capture stderr too
output=$(some_command 2>&1)

# Process substitution with while
while IFS= read -r line; do
    process "$line"
done  <(some_command)
```

## 15. **Error Handling Patterns**
```bash
# Retry logic
for i in {1..3}; do
    if command; then
        break
    fi
    sleep 1
done

# Check for required commands
for cmd in awk sed grep; do
    if ! command -v "$cmd" &> /dev/null; then
        echo "$cmd is required" >&2
        exit 1
    fi
done
```

## 16. **Performance Tips**
```bash
# Use shell builtins when possible
[[ -z "$var" ]]  # Faster than [ -z "$var" ]

# Avoid subshells in loops
# Slow:
for i in $(seq 1000); do echo $i; done
# Fast:
for i in {1..1000}; do echo $i; done

# Use here strings for simple commands
grep "pattern" << "$var"
```

## 17. **Useful One-Liners**
```bash
# Remove duplicate lines
sort file.txt | uniq

# Count unique values
cut -d, -f2 file.csv | sort | uniq -c

# Monitor file changes
tail -f /var/log/syslog

# Find largest files
find . -type f -exec du -h {} + | sort -rh | head -10
```

## Key Principles:
1. **Fail fast** - Validate early, exit on error
2. **Quoting is not optional** - Always quote variables
3. **Test boundary conditions** - Empty strings, spaces, newlines
4. **Use shellcheck** - `shellcheck yourscript.sh`
5. **Document edge cases** - Handle all inputs
6. **Use functions** - Keep them small and focused
7. **Log everything** - Debugging is easier with logs
8. **Test with `set -eu`** - Catch errors early

Remember: Simple, readable, and testable code beats clever one-liners every time.

