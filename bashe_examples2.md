[Raw GClean Mini](#raw-gclean-mini)

## Raw GClean Mini
```bash
#!/bin/bash

# Color definitions
RED="\033[0;31m"
GREEN="\033[0;32m"
YELLOW="\033[1;33m"
NC="\033[0m" # No Color

# Ensure we are inside a Git repository
if ! git rev-parse --is-inside-work-tree > /dev/null 2>&1; then
    echo -e "${RED}Error: Not inside a git repository.${NC}"
    exit 1
fi

# Determine the base branch (develop) to compare against.
BASE_BRANCH="develop"
if ! git rev-parse --verify "$BASE_BRANCH" > /dev/null 2>&1; then
    # If not found locally, try origin/develop
    if git rev-parse --verify "origin/$BASE_BRANCH" > /dev/null 2>&1; then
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
  echo "# This script deletes the branches identified for cleanup."
  echo "# To execute, run: bash $DELETE_SCRIPT"
  echo ""
} > "$DELETE_SCRIPT"

# Set the threshold to 180 days (in seconds)
THRESHOLD=$((180 * 24 * 3600))
NOW=$(date +%s)

echo -e "${YELLOW}Scanning for candidate branches (merged into ${BASE_BRANCH})...${NC}"

# Iterate over all local branches.
BRANCHES=$(git branch | sed 's/*//g' | awk '{$1=$1};1')

found_any=0

for branch in $BRANCHES; do
    # Only consider branches starting with 'CDDWB'
    if [[ $branch == CDDWB* ]]; then
        # Check if the branch is merged into the base branch using git merge-base --is-ancestor.
        # This is more reliable than relying on git branch --merged when develop is not checked out.
        if git merge-base --is-ancestor "$branch" "$BASE_BRANCH" 2>/dev/null; then
            # Get the last commit timestamp of the branch (in epoch seconds)
            commit_date=$(git log -1 --format=%ct "$branch")
            age=$((NOW - commit_date))
            if [ $age -ge $THRESHOLD ]; then
                echo -e "${GREEN}Candidate found: $branch (Last commit: $(date -d @$commit_date))${NC}"
                found_any=1
                echo "echo 'Deleting branch: $branch'" >> "$DELETE_SCRIPT"
                echo "git branch -d $branch" >> "$DELETE_SCRIPT"
                echo "git push origin --delete $branch" >> "$DELETE_SCRIPT"
                echo "" >> "$DELETE_SCRIPT"
            else
                echo -e "${YELLOW}Skipping $branch: last commit within 180 days ($(date -d @$commit_date))${NC}"
            fi
        else
            echo -e "${YELLOW}Skipping $branch: not merged into ${BASE_BRANCH}.${NC}"
        fi
    fi
done

if [ $found_any -eq 0 ]; then
    echo -e "${YELLOW}No candidate branches found meeting the criteria.${NC}"
    rm "$DELETE_SCRIPT"
else
    chmod +x "$DELETE_SCRIPT"
    echo -e "${GREEN}Deletion script generated: $DELETE_SCRIPT${NC}"
fi

```


