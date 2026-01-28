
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
