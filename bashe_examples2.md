[Raw GClean Mini](#raw-gclean-mini)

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


