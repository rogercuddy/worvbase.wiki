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

# Name of the deletion script to generate
DELETE_SCRIPT="delete_branches.sh"
echo "#!/bin/bash" > "$DELETE_SCRIPT"
echo "" >> "$DELETE_SCRIPT"
echo "# This script deletes the branches identified for cleanup." >> "$DELETE_SCRIPT"
echo "# To execute, run: bash $DELETE_SCRIPT" >> "$DELETE_SCRIPT"
echo "" >> "$DELETE_SCRIPT"

# Set the threshold to 180 days (in seconds)
THRESHOLD=$((180 * 24 * 3600))
NOW=$(date +%s)

echo -e "${YELLOW}Scanning for candidate branches...${NC}"

# Get all local branches merged into 'develop'
# The output of 'git branch --merged develop' may include a '*' for the current branch so we clean that up.
BRANCHES=$(git branch --merged develop | sed 's/*//g' | awk '{$1=$1};1')

found_any=0

for branch in $BRANCHES; do
    # Only consider branches starting with 'CDDWB'
    if [[ $branch == CDDWB* ]]; then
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


