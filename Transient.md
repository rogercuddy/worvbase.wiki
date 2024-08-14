[Example 1](#example1)  
[Process Job List](#processjoblist)  


## Example1
```bash
#!/bin/bash

# Default values
DRY_RUN=""
DRY_RUN_MAX=100
DEBUG_MODE=""
LOG_LEVEL="$INFO"
LOG_FILE="/lfs/THUB_ARC_LOG.log"  # Default log file path

# Function to print usage information
print_usage() {
    echo "Usage: $0 [options]"
    echo "Options:"
    echo "  -d, --debug       Enable debug mode"
    echo "  -n, --dry-run     Perform a dry run"
    echo "  -m, --max NUM     Set maximum number of jobs for dry run (default: 100)"
    echo "  -l, --log-level LEVEL  Set log level (default: INFO)"
    echo "  -f, --log-file FILE    Set log file (default: /lfs/THUB_ARC_LOG.log)"
    echo "  -h, --help        Display this help message"
}

# Parse command-line arguments
while [[ $# -gt 0 ]]; do
    case $1 in
        -d|--debug)
            DEBUG_MODE=1
            shift
            ;;
        -n|--dry-run)
            DRY_RUN=1
            shift
            ;;
        -m|--max)
            DRY_RUN_MAX="$2"
            shift 2
            ;;
        -l|--log-level)
            LOG_LEVEL="$2"
            shift 2
            ;;
        -f|--log-file)
            LOG_FILE="$2"
            shift 2
            ;;
        -h|--help)
            print_usage
            exit 0
            ;;
        *)
            echo "Error: Unknown option $1"
            print_usage
            exit 1
            ;;
    esac
done

# Set up logging
source "./loglib.sh"
set_log_level "$LOG_LEVEL"
set_log_file "$LOG_FILE"

# Log the start of the script with parsed options
log_info "Starting script ${0}"
[[ -n "$DEBUG_MODE" ]] && log_debug "Debug mode enabled"
[[ -n "$DRY_RUN" ]] && log_debug "Dry run mode enabled (max: $DRY_RUN_MAX)"

# ... rest of your script ...

# Fixed usage of process_job_list (as in the original script)
process_job_list "intp.list" "hold" "INTP"
process_job_list "itap.list" "hold" "ITAP"
process_job_list "thin-pa5.lst" "hold" "THIN"
process_job_list "inact.list" "inactivate" "INACT"
```

## ProcessJobList
```bash
# Documentation for process_job_list function
#
# Purpose:
#   This function processes a list of jobs from a file, applying a specified action
#   (either putting jobs on hold or inactivating them) to each job in the list.
#
# Parameters:
#   $1 - file: The path to the file containing the list of jobs
#   $2 - action: The action to perform on the jobs ("hold" or "inactivate")
#   $3 - prefix: A prefix for logging purposes, typically representing the job type
#
# Behavior:
#   - Reads jobs from the specified file
#   - Applies the chosen action to each job
#   - Logs progress and any failures
#   - Respects DRY_RUN and DRY_RUN_MAX settings for testing
#   - Accumulates failed jobs in appropriate global variables
#
# Usage examples:
#   process_job_list "intp.list" "hold" "INTP"
#   process_job_list "inact.list" "inactivate" "INACT"
#
# Global variables used:
#   - onh_cmd: Command for putting a job on hold
#   - inact_cmd: Command for inactivating a job
#   - on_hold_failed_cnt: Counter for failed "on hold" operations
#   - inact_failed_cnt: Counter for failed "inactivate" operations
#   - on_hold_failed_list: List of jobs that failed to be put on hold
#   - inact_failed_list: List of jobs that failed to be inactivated
#   - DRY_RUN: Flag for dry run mode
#   - DRY_RUN_MAX: Maximum number of jobs to process in dry run mode

process_job_list() {
    local file="$1"
    local action="$2"
    local prefix="$3"
    local cmd
    local failed_cnt_var
    local failed_list_var

    log_info "Reading file $file"
    readarray -t job_array <"$file"
    local cnt=0

    # Set up variables based on the action type
    case "$action" in
        "hold")
            cmd="$onh_cmd"
            failed_cnt_var="on_hold_failed_cnt"
            failed_list_var="on_hold_failed_list"
            ;;
        "inactivate")
            cmd="$inact_cmd"
            failed_cnt_var="inact_failed_cnt"
            failed_list_var="inact_failed_list"
            ;;
        *)
            log_error "Invalid action: $action"
            return 1
            ;;
    esac

    # Process each job in the list
    for job in "${job_array[@]}"; do
        log_debug "${action^}ing: ${job}"
        
        # Attempt to execute the command for the job
        if ! execute_with_retry "${cmd} ${job}"; then
            ((${failed_cnt_var}++))
            log_warning "FAILED: ${cmd} ${job}"
            eval "${failed_list_var}+=(\"$job\")"
        fi
        
        ((cnt++))
        
        # Log progress every 20 jobs
        if ((cnt % 20 == 0)); then
            log_info "-\n|***********************\n|\t ${cnt} $prefix processed\n|***********************"
        fi
        
        # Break if we've reached the dry run limit
        if [[ -n $DRY_RUN && $cnt -ge $DRY_RUN_MAX ]]; then
            break
        fi
    done

    # Log completion of job processing
    log_info "\n|***********************\n|\t ${cnt} $prefix finished\n|***********************"

    # Additional logging for "hold" action
    if [[ "$action" == "hold" ]]; then
        if [[ ${#on_hold_failed_list[@]} -gt 0 ]]; then
            for failed in "${on_hold_failed_list[@]}"; do
                log_error "${failed} FAILED"
            done
        else
            log_info "${cnt} jobs put on hold for prefix $prefix"
        fi
    fi
}

# Usage examples:
process_job_list "intp.list" "hold" "INTP"
process_job_list "itap.list" "hold" "ITAP"
process_job_list "thin-pa5.lst" "hold" "THIN"
process_job_list "inact.list" "inactivate" "INACT"  # Example for inactivation

```