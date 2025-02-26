[Raw GClean](#raw-gclean)

## Raw GClean
```bash
#!/bin/bash
#
# git-cleanup-finder.sh
#
# Find git branches older than 180 days, starting with 'CDDWB' and 
# merged to 'develop', then generate a script to delete them both
# locally and on the remote.

set -e

# Configuration
DAYS_OLD=180
BRANCH_PREFIX="CDDWB"
TARGET_BRANCH="develop"
CUTOFF_DATE=$(date -d "$DAYS_OLD days ago" +%s)
OUTPUT_SCRIPT="execute_branch_cleanup.sh"

# Colors for output
RED='\033[0;31m'
GREEN='\033[0;32m'
YELLOW='\033[0;33m'
NC='\033[0m' # No Color

# Check if we're in a git repository
if ! git rev-parse --is-inside-work-tree > /dev/null 2>&1; then
    echo -e "${RED}Error: Not in a git repository.${NC}"
    exit 1
fi

# Update remote information
echo -e "${YELLOW}Fetching latest information from remote...${NC}"
git fetch --prune

# Get current remote name
REMOTE=$(git remote | grep origin || echo "origin")
if [ -z "$REMOTE" ]; then
    echo -e "${YELLOW}Warning: No remote named 'origin' found, using first remote.${NC}"
    REMOTE=$(git remote | head -n 1)
    
    if [ -z "$REMOTE" ]; then
        echo -e "${RED}Error: No git remotes found.${NC}"
        exit 1
    fi
fi

echo -e "${GREEN}Using remote: $REMOTE${NC}"

# Initialize the output script
cat > "$OUTPUT_SCRIPT" << EOF
#!/bin/bash
#
# $OUTPUT_SCRIPT
#
# THIS SCRIPT WILL DELETE GIT BRANCHES!
# Generated on $(date)
#
# Branches to be deleted:
# - Older than $DAYS_OLD days
# - Starting with '$BRANCH_PREFIX'
# - Already merged into '$TARGET_BRANCH'
#

set -e

# Colors for output
RED='\033[0;31m'
GREEN='\033[0;32m'
YELLOW='\033[0;33m'
NC='\033[0m' # No Color

echo -e "\${YELLOW}Starting branch cleanup...${NC}"

EOF

chmod +x "$OUTPUT_SCRIPT"

# Function to check if branch is merged into target
is_merged() {
    local branch=$1
    # Check if branch is merged into target branch
    if git branch --merged "$TARGET_BRANCH" | grep -q "\\b$branch\\b"; then
        return 0 # True, branch is merged
    else
        return 1 # False, branch is not merged
    fi
}

echo -e "${YELLOW}Finding old branches matching criteria...${NC}"

# Track how many branches we've found
BRANCH_COUNT=0

# Process each local branch
while read -r branch_name timestamp; do
    # Skip if branch doesn't start with the prefix
    if [[ ! "$branch_name" =~ ^$BRANCH_PREFIX ]]; then
        continue
    fi
    
    # Skip if branch is not old enough
    if [ "$timestamp" -gt "$CUTOFF_DATE" ]; then
        continue
    fi
    
    # Skip if branch is not merged
    if ! is_merged "$branch_name"; then
        continue
    fi
    
    # Branch matches all criteria, add to the output script
    echo -e "${GREEN}Found branch to delete: $branch_name${NC}"
    echo "# Branch: $branch_name, last commit: $(date -d @$timestamp "+%Y-%m-%d")" >> "$OUTPUT_SCRIPT"
    echo "echo -e \"\${GREEN}Deleting branch: $branch_name\${NC}\"" >> "$OUTPUT_SCRIPT"
    echo "git branch -d $branch_name || git branch -D $branch_name" >> "$OUTPUT_SCRIPT"
    echo "git push $REMOTE --delete $branch_name" >> "$OUTPUT_SCRIPT"
    echo "" >> "$OUTPUT_SCRIPT"
    
    ((BRANCH_COUNT++))
done < <(git for-each-ref --format='%(refname:short) %(authordate:unix)' refs/heads/)

# Process remote branches that don't exist locally
while read -r full_branch_name timestamp; do
    # Skip if it's not a branch (e.g., HEAD)
    if [[ "$full_branch_name" == *"/HEAD" ]]; then
        continue
    fi
    
    # Remove remote prefix to get the actual branch name
    branch_name=${full_branch_name#$REMOTE/}
    
    # Skip if branch exists locally (already processed)
    if git show-ref --verify --quiet refs/heads/"$branch_name"; then
        continue
    fi
    
    # Skip if branch doesn't start with the prefix
    if [[ ! "$branch_name" =~ ^$BRANCH_PREFIX ]]; then
        continue
    fi
    
    # Skip if branch is not old enough
    if [ "$timestamp" -gt "$CUTOFF_DATE" ]; then
        continue
    fi
    
    # For remote-only branches, we need to check if it's merged differently
    # Create a temporary local branch
    temp_branch="temp_check_$branch_name"
    git branch "$temp_branch" "$full_branch_name" > /dev/null 2>&1 || continue
    
    # Check if branch is merged
    merged=0
    if is_merged "$temp_branch"; then
        merged=1
    fi
    
    # Clean up temporary branch
    git branch -D "$temp_branch" > /dev/null 2>&1
    
    # Skip if not merged
    if [ $merged -eq 0 ]; then
        continue
    fi
    
    # Branch matches all criteria, add to the output script
    echo -e "${GREEN}Found remote-only branch to delete: $branch_name${NC}"
    echo "# Remote-only branch: $branch_name, last commit: $(date -d @$timestamp "+%Y-%m-%d")" >> "$OUTPUT_SCRIPT"
    echo "echo -e \"\${GREEN}Deleting remote branch: $branch_name\${NC}\"" >> "$OUTPUT_SCRIPT"
    echo "git push $REMOTE --delete $branch_name" >> "$OUTPUT_SCRIPT"
    echo "" >> "$OUTPUT_SCRIPT"
    
    ((BRANCH_COUNT++))
done < <(git for-each-ref --format='%(refname:short) %(authordate:unix)' refs/remotes/$REMOTE/)

# Finalize the output script
cat >> "$OUTPUT_SCRIPT" << EOF
echo -e "\${GREEN}Branch cleanup completed!${NC}"
EOF

# Summary
if [ "$BRANCH_COUNT" -eq 0 ]; then
    echo -e "${YELLOW}No branches matching criteria were found.${NC}"
    rm "$OUTPUT_SCRIPT"
else
    echo -e "${GREEN}Found $BRANCH_COUNT branches matching criteria.${NC}"
    echo -e "${GREEN}Generated script: $OUTPUT_SCRIPT${NC}"
    echo -e "${YELLOW}Review the script before executing it.${NC}"
fi

exit 0

```