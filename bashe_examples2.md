[DS: Convert VimWiki](#ds-convert-vimwiki)  
[Raw CL37TH](#raw-cl37th)  
[Raw GClean Mini](#raw-gclean-mini)  

## Convert VimWiki
```bash
#!/bin/bash

# Configuration
VIMWIKI_DIR="$HOME/vimwiki"  # Path to your Vimwiki directory
OUTPUT_DIR="./vimwiki_markdown"  # Output directory for Markdown files

# Create output directory
mkdir -p "$OUTPUT_DIR"

# Convert all .wiki files recursively
find "$VIMWIKI_DIR" -type f -name "*.wiki" | while read -r file; do
    # Step 1: Generate HTML using Vim's built-in Vimwiki converter
    vim -es -u ~/.vimrc -c "Vimwiki2HTML" -c "q" "$file"

    # Get paths for intermediate HTML and final Markdown
    html_file="${file%.wiki}.html"
    relative_path=$(realpath --relative-to="$VIMWIKI_DIR" "$file")
    output_path="$OUTPUT_DIR/${relative_path%.wiki}.md"
    
    # Create output subdirectories
    mkdir -p "$(dirname "$output_path")"

    # Step 2: Convert HTML to Markdown
    pandoc -f html -t markdown \
        --wrap=auto \
        --atx-headers \
        -o "$output_path" \
        "$html_file"

    # Cleanup intermediate HTML
    rm "$html_file"
    
    echo "Converted: ${relative_path} → ${relative_path%.wiki}.md"
done

echo "Conversion complete. Files saved to: $OUTPUT_DIR"

```

## Raw CL37TH
```bash
#!/bin/bash

# Colors for output
RED='\033[0;31m'
GREEN='\033[0;32m'
YELLOW='\033[0;33m'
BLUE='\033[0;34m'
PURPLE='\033[0;35m'
CYAN='\033[0;36m'
BOLD='\033[1m'
NC='\033[0m' # No Color

# Logging levels
LOG_LEVEL_VERBOSE=2
LOG_LEVEL_INFO=1
LOG_LEVEL=1  # Default to INFO

# Output file for the deletion script
DELETE_SCRIPT="delete_old_branches.sh"

# Default remote name
REMOTE="origin"

# Function to print usage information
usage() {
    echo -e "${BLUE}${BOLD}Usage: $0 [OPTIONS]${NC}"
    echo -e "${BLUE}Find remote git branches that match specific criteria and generate a script to delete them.${NC}"
    echo
    echo -e "${GREEN}${BOLD}Options:${NC}"
    echo -e "  -v, --verbose       Enable verbose logging"
    echo -e "  -r, --remote NAME   Specify the remote name (default: origin)"
    echo -e "  -h, --help          Display this help message"
    echo
    echo -e "${YELLOW}${BOLD}Criteria for branch deletion:${NC}"
    echo -e "  - Last commit was more than 6 months ago"
    echo -e "  - Branch was merged into 'develop'"
    echo -e "  - Branch name starts with 'BNAME-'"
    echo
    exit 1
}

# Function for logging messages
log_info() {
    if [ $LOG_LEVEL -ge $LOG_LEVEL_INFO ]; then
        echo -e "${GREEN}[INFO]${NC} $1"
    fi
}

log_verbose() {
    if [ $LOG_LEVEL -ge $LOG_LEVEL_VERBOSE ]; then
        echo -e "${CYAN}[VERBOSE]${NC} $1"
    fi
}

log_error() {
    echo -e "${RED}[ERROR]${NC} $1" >&2
}

log_warning() {
    echo -e "${YELLOW}[WARNING]${NC} $1"
}

log_success() {
    echo -e "${PURPLE}[SUCCESS]${NC} $1"
}

# Function to check if a command exists
command_exists() {
    command -v "$1" >/dev/null 2>&1
}

# Parse command-line arguments
while [[ $# -gt 0 ]]; do
    case "$1" in
        -v|--verbose)
            LOG_LEVEL=$LOG_LEVEL_VERBOSE
            shift
            ;;
        -r|--remote)
            REMOTE="$2"
            shift 2
            ;;
        -h|--help)
            usage
            ;;
        *)
            log_error "Unknown option: $1"
            usage
            ;;
    esac
done

# Check if we're in a git repository
if ! git rev-parse --is-inside-work-tree > /dev/null 2>&1; then
    log_error "Not a git repository! Please run this script inside a git repository."
    exit 1
fi

log_info "Starting branch analysis in the git repository..."
log_info "Using remote: $REMOTE"

# Fetch the latest information from the remote repository
log_verbose "Fetching latest information from remote $REMOTE..."
git fetch "$REMOTE" > /dev/null 2>&1
if [ $? -ne 0 ]; then
    log_error "Failed to fetch from remote '$REMOTE'. Please check the remote name and your network connection."
    exit 1
fi

# Calculate date 6 months ago
log_verbose "Calculating date 6 months ago..."

# Try different date command formats for better cross-platform compatibility
if command_exists gdate; then
    # If GNU date is installed as gdate (common on macOS with brew)
    six_months_ago=$(gdate -d "6 months ago" +%s 2>/dev/null)
    format_date() { gdate -d "@$1" "+%Y-%m-%d" 2>/dev/null; }
elif date -d "6 months ago" +%s >/dev/null 2>&1; then
    # GNU date (Linux)
    six_months_ago=$(date -d "6 months ago" +%s)
    format_date() { date -d "@$1" "+%Y-%m-%d"; }
elif date -v-6m +%s >/dev/null 2>&1; then
    # BSD date (macOS)
    six_months_ago=$(date -v-6m +%s)
    format_date() { date -r "$1" "+%Y-%m-%d"; }
else
    # Fallback to a less precise calculation
    log_warning "Could not use date command to calculate 6 months ago. Using approximation."
    current_timestamp=$(date +%s)
    # Approximately 6 months in seconds (15552000 = 180 days)
    six_months_ago=$((current_timestamp - 15552000))
    format_date() { date -r "$1" "+%Y-%m-%d" 2>/dev/null || date -d "@$1" "+%Y-%m-%d" 2>/dev/null || echo "unknown date"; }
fi

log_verbose "Date threshold (6 months ago): $(format_date $six_months_ago)"

# Create a unique timestamp for the script name
timestamp=$(date +%Y%m%d_%H%M%S)
DELETE_SCRIPT="delete_old_branches_${timestamp}.sh"

# Initialize the deletion script
cat > "$DELETE_SCRIPT" << EOL
#!/bin/bash

# Colors for output
RED='\033[0;31m'
GREEN='\033[0;32m'
YELLOW='\033[0;33m'
BLUE='\033[0;34m'
PURPLE='\033[0;35m'
CYAN='\033[0;36m'
BOLD='\033[1m'
NC='\033[0m' # No Color

# Logging levels
LOG_LEVEL_VERBOSE=2
LOG_LEVEL_INFO=1
LOG_LEVEL=1  # Default to INFO

# Default mode
DRY_RUN=false
REMOTE="$REMOTE"

# Function to print usage information
usage() {
    echo -e "\${BLUE}\${BOLD}Usage: \$0 [OPTIONS]\${NC}"
    echo -e "\${BLUE}Delete old branches as identified by the branch finder script.\${NC}"
    echo
    echo -e "\${GREEN}\${BOLD}Options:\${NC}"
    echo -e "  -v, --verbose       Enable verbose logging"
    echo -e "  -d, --dry-run       Show what would be deleted without actually deleting"
    echo -e "  -r, --remote NAME   Specify the remote name (default: $REMOTE)"
    echo -e "  -h, --help          Display this help message"
    echo
    exit 1
}

# Function for logging messages
log_info() {
    if [ \$LOG_LEVEL -ge \$LOG_LEVEL_INFO ]; then
        echo -e "\${GREEN}[INFO]\${NC} \$1"
    fi
}

log_verbose() {
    if [ \$LOG_LEVEL -ge \$LOG_LEVEL_VERBOSE ]; then
        echo -e "\${CYAN}[VERBOSE]\${NC} \$1"
    fi
}

log_error() {
    echo -e "\${RED}[ERROR]\${NC} \$1" >&2
}

log_warning() {
    echo -e "\${YELLOW}[WARNING]\${NC} \$1"
}

log_success() {
    echo -e "\${PURPLE}[SUCCESS]\${NC} \$1"
}

# Parse command-line arguments
while [[ \$# -gt 0 ]]; do
    case "\$1" in
        -v|--verbose)
            LOG_LEVEL=\$LOG_LEVEL_VERBOSE
            shift
            ;;
        -d|--dry-run)
            DRY_RUN=true
            shift
            ;;
        -r|--remote)
            REMOTE="\$2"
            shift 2
            ;;
        -h|--help)
            usage
            ;;
        *)
            log_error "Unknown option: \$1"
            usage
            ;;
    esac
done

# ASCII art header
echo -e "\${BLUE}\${BOLD}"
echo '===========================================#'
echo "         BRANCH CLEANUP UTILITY            "
echo '===========================================#'
echo -e "\${NC}"

log_info "Starting branch deletion process..."
log_info "Date: \$(date "+%Y-%m-%d %H:%M:%S")"
log_info "Remote: \$REMOTE"

if [ "\$DRY_RUN" = true ]; then
    log_warning "DRY RUN MODE: No branches will be deleted"
fi

# Check if we're in a git repository
if ! git rev-parse --is-inside-work-tree > /dev/null 2>&1; then
    log_error "Not a git repository! Please run this script inside a git repository."
    exit 1
fi

EOL

# Make the deletion script executable
chmod +x "$DELETE_SCRIPT"

# Find all remote branches starting with BNAME-
log_verbose "Finding remote branches that start with BNAME-..."
branches=$(git branch -r | grep "$REMOTE/BNAME-" | sed "s/$REMOTE\///")

# Counter for branches found
branches_found=0
branches_checked=0

log_info "Checking branches against deletion criteria..."
log_info "This may take some time depending on the number of branches..."

# Add a progress indicator
echo -e "${YELLOW}Progress: " >&2

# Process each branch
for branch in $branches; do
    ((branches_checked++))
    
    # Show progress (every 5 branches)
    if [ $((branches_checked % 5)) -eq 0 ]; then
        echo -n "." >&2
    fi
    
    log_verbose "Checking branch: $branch"
    
    # Get the timestamp of the last commit
    last_commit_timestamp=$(git log -1 --format=%at "$REMOTE/$branch" 2>/dev/null)
    
    if [ -z "$last_commit_timestamp" ]; then
        log_verbose "Could not get timestamp for branch: $branch. Skipping."
        continue
    fi
    
    # Format the last commit date for display
    last_commit_date=$(format_date $last_commit_timestamp)
    
    # Check if the last commit is older than 6 months
    if [ "$last_commit_timestamp" -lt "$six_months_ago" ]; then
        log_verbose "Branch $branch's last commit ($last_commit_date) is older than 6 months."
        
        # Check if the branch has been merged into develop
        if git branch --all --merged "$REMOTE/develop" | grep -q "$REMOTE/$branch"; then
            log_verbose "Branch $branch has been merged into develop."
            
            # Add command to delete the branch to the deletion script
            cat >> "$DELETE_SCRIPT" << EOL
# Branch: $branch (Last commit: $last_commit_date)
if [ "\$DRY_RUN" = true ]; then
    log_info "Would delete branch: $branch (Last commit: $last_commit_date)"
else
    log_info "Deleting branch: $branch (Last commit: $last_commit_date)..."
    git push \$REMOTE --delete $branch
    if [ \$? -eq 0 ]; then
        log_success "Branch $branch deleted successfully."
    else
        log_error "Failed to delete branch $branch."
    fi
fi

EOL
            
            log_info "Found branch to delete: $branch (Last commit: $last_commit_date)"
            ((branches_found++))
        else
            log_verbose "Branch $branch has not been merged into develop. Skipping."
        fi
    else
        log_verbose "Branch $branch's last commit ($last_commit_date) is less than 6 months old. Skipping."
    fi
done

# Complete the progress indicator
echo -e "${NC}" >&2

# Add footer to the deletion script
cat >> "$DELETE_SCRIPT" << EOL

# Summary
echo -e "\${YELLOW}\${BOLD}"
echo '===========================================#'
echo "             SUMMARY REPORT               "
echo '===========================================#'
echo -e "\${NC}"

if [ "\$DRY_RUN" = true ]; then
    log_warning "DRY RUN COMPLETE - No branches were actually deleted."
    log_info "Run without --dry-run to perform the actual deletion."
else
    log_success "Branch deletion process complete."
fi

log_info "Total branches processed: $branches_found"
log_info "End time: \$(date "+%Y-%m-%d %H:%M:%S")"
EOL

if [ "$branches_found" -eq 0 ]; then
    log_warning "No branches found matching the criteria."
else
    log_success "Found $branches_found branches to delete out of $branches_checked branches checked."
    log_success "Deletion script created: $DELETE_SCRIPT"
    echo
    echo -e "${GREEN}${BOLD}To delete the branches:${NC}"
    echo -e "  ./$DELETE_SCRIPT"
    echo
    echo -e "${YELLOW}${BOLD}To see what would be deleted without actually deleting:${NC}"
    echo -e "  ./$DELETE_SCRIPT --dry-run"
    echo
fi

log_info "Script completed at $(date "+%Y-%m-%d %H:%M:%S")"

exit 0
```

## Raw GClean Mini
```bash
#!/bin/bash

# Color definitions
RED="\033[0;31m"
GREEN="\033[0;32m"
YELLOW="\033[1;33m"
NC="\033[0m" # No Color

# Ensure we're inside a Git repository
if ! git rev-parse --is-inside-work-tree >/dev/null 2>&1; then
  echo -e "${RED}Error: Not inside a git repository.${NC}"
  exit 1
fi

# Determine the base branch (develop). Prefer local 'develop', fallback to 'origin/develop'
BASE_BRANCH="develop"
if ! git rev-parse --verify "$BASE_BRANCH" >/dev/null 2>&1; then
  if git rev-parse --verify "origin/$BASE_BRANCH" >/dev/null 2>&1; then
    BASE_BRANCH="origin/$BASE_BRANCH"
    echo -e "${YELLOW}Local branch 'develop' not found. Using remote branch 'origin/develop' as base.${NC}"
  else
    echo -e "${RED}Error: Neither local nor remote branch 'develop' found.${NC}"
    exit 1
  fi
fi

# Name of the deletion script to generate
DELETE_SCRIPT="delete_branches.sh"
{
  echo "#!/bin/bash"
  echo ""
  echo "# This script deletes the candidate branches identified for cleanup."
  echo "# To execute, run: bash $DELETE_SCRIPT"
  echo ""
} > "$DELETE_SCRIPT"

# Set the threshold: 180 days in seconds
THRESHOLD=$((180 * 24 * 3600))
NOW=$(date +%s)

echo -e "${YELLOW}Scanning for remote candidate branches merged into ${BASE_BRANCH}...${NC}"

# Use remote branch list merged into the base branch
REMOTE_BRANCHES=$(git branch -r --merged "$BASE_BRANCH")

found_any=0

# Iterate over each remote branch line
while IFS= read -r line; do
  # Trim any leading/trailing whitespace
  branch=$(echo "$line" | xargs)
  
  # Only consider branches on origin that start with 'CDDWB'
  if [[ "$branch" == origin/CDDWB* ]]; then
    # Get the last commit timestamp for the remote branch
    commit_date=$(git log -1 --format=%ct "$branch")
    age=$((NOW - commit_date))
    
    # Remove the "origin/" prefix for the local branch name
    local_branch="${branch#origin/}"
    
    if [ $age -ge $THRESHOLD ]; then
      echo -e "${GREEN}Candidate found: $local_branch (Last commit: $(date -d @$commit_date))${NC}"
      found_any=1
      echo "echo 'Deleting branch: $local_branch'" >> "$DELETE_SCRIPT"
      # If the local branch exists, delete it locally
      if git rev-parse --verify "$local_branch" >/dev/null 2>&1; then
        echo "git branch -d $local_branch" >> "$DELETE_SCRIPT"
      fi
      # Delete the remote branch
      echo "git push origin --delete $local_branch" >> "$DELETE_SCRIPT"
      echo "" >> "$DELETE_SCRIPT"
    else
      echo -e "${YELLOW}Skipping $local_branch: last commit within 180 days ($(date -d @$commit_date))${NC}"
    fi
  fi
done <<< "$REMOTE_BRANCHES"

if [ $found_any -eq 0 ]; then
  echo -e "${YELLOW}No candidate branches found meeting the criteria.${NC}"
  rm "$DELETE_SCRIPT"
else
  chmod +x "$DELETE_SCRIPT"
  echo -e "${GREEN}Deletion script generated: $DELETE_SCRIPT${NC}"
fi


```


