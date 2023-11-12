[RecreateDirTree](#recreatedirtree)  
[Cleanup BB](#cleanupbb)  
[Cleanup 2](#cleanup2)  
[Process AK file](#processak)  
[Scratch](#scratch)  

## RecreateDirTree
```bash
#!/bin/bash

# Set the root directory to analyze
root_directory="/path/to/root"

# Set the output script file
output_script="recreate_directory_structure.sh"

# Function to generate the script command to create directories
generate_mkdir_command() {
    local dir_path=$1
    local indents=$2
    local tabs=$(printf "\t%.0s" $(seq 1 $indents))
    echo "${tabs}mkdir -p \"$dir_path\""
}

# Recursively analyze the directory tree and generate the script commands
analyze_directory() {
    local dir=$1
    local indents=$2

    # Generate the mkdir command for the current directory
    local mkdir_command=$(generate_mkdir_command "$dir" $indents)
    echo "$mkdir_command" >> "$output_script"

    # Analyze subdirectories recursively
    local subdirs=()
    while IFS= read -r -d '' subdir; do
        subdirs+=("$subdir")
    done < <(find "$dir" -mindepth 1 -type d -print0)

    for subdir in "${subdirs[@]}"; do
        analyze_directory "$subdir" $((indents + 1))
    done
}

# Clear the output script file
echo "#!/bin/bash" > "$output_script"
chmod +x "$output_script"

# Analyze the root directory and generate the script
analyze_directory "$root_directory" 0

```

## CleanupBB
```bash
#!/bin/bash

# Switch to the develop branch and make sure it's up to date
git checkout develop
git pull

# Fetch all remote branches
git fetch --all --prune

# Create a shell script to store delete commands
delete_script="delete_branches.sh"
echo "#!/bin/bash" > $delete_script
chmod +x $delete_script

# Find both local and remote branches that are already merged into develop
merged_branches=$(git for-each-ref --format '%(refname:short)' refs/heads/ refs/remotes/ | while read branch; do git merge-base --is-ancestor $branch develop && echo $branch; done)

# Filter out branches that have not had any new commits in the last 90 days
for branch in $merged_branches; do
  # Skip develop branch
  if [[ "$branch" == "develop" || "$branch" == "origin/develop" ]]; then
    continue
  fi
  
  # Get the date of the last commit in ISO 8601 format
  last_commit_date=$(git show -s --format="%ci" $branch)

  # Convert the last commit date to Unix timestamp
  last_commit_timestamp=$(date -j -f "%Y-%m-%d %H:%M:%S %z" "$last_commit_date" "+%s")

  # Get the current date in Unix timestamp
  current_timestamp=$(date +%s)

  # Calculate the age of the last commit in days
  age_in_days=$(( (current_timestamp - last_commit_timestamp) / 86400 ))

  if [ $age_in_days -ge 90 ]; then
    echo "Stale and merged branch: $branch"

    # Add remote branch delete command to script if it's a remote branch
    if [[ "$branch" == origin/* ]]; then
      remote_branch=${branch#origin/}
      echo "git push --delete origin $remote_branch" >> $delete_script
    fi

    # Add local branch delete command to script
    echo "git branch -d ${branch#origin/}" >> $delete_script
  fi
done

echo "Delete commands written to $delete_script. Review the script before executing."
```

## Cleanup2
```bash
#!/bin/bash

# Remote name, usually it's "origin"
REMOTE_NAME="origin"

# Branch to check against, usually it's "develop"
BASE_BRANCH="develop"

# Fetch the latest updates from the remote
git fetch $REMOTE_NAME

# Checkout to the base branch and ensure it's up-to-date
git checkout $BASE_BRANCH
git pull $REMOTE_NAME $BASE_BRANCH

# Function to fetch last committer and commit date
fetch_commit_details() {
  local branch="$1"
  git log -1 --pretty=format:"%cn|%cd" "$branch"
}

# List merged branches that haven't been updated in the last 6 months
git for-each-ref --sort=committerdate refs/remotes/ --format="%(committerdate:relative)|%(refname:short)" | \
  grep -E "months|years" | \
  awk -F'|' '$1 ~ /(6 months ago|[7-9][0-9]* months ago|[1-9][0-9]* years ago)/ {print $2}' | \
  grep "$REMOTE_NAME/" | \
  sed "s/$REMOTE_NAME\///" | \
  xargs -I {} git branch -r --merged $BASE_BRANCH | \
  grep -vE "^(HEAD|master|develop)$" | \
  sed "s/$REMOTE_NAME\///" | \
  while read -r branch; do
    details=$(fetch_commit_details "$REMOTE_NAME/$branch")
    echo "$branch | $details"
  done


```


## ProcessAK
```bash
#!/bin/bash

# File: process_authorized_keys.sh
# Description: Reads an SSH authorized_keys file and prefixes each line with a command
# Usage: ./process_authorized_keys.sh [path_to_authorized_keys_file]

# Check for file argument
if [ -z "$1" ]; then
  echo "Usage: $0 [path_to_authorized_keys_file]"
  exit 1
fi

# Check if the file exists
if [ ! -f "$1" ]; then
  echo "File not found: $1"
  exit 1
fi

# Initialize line counter
i=0

# Read the file line by line
while read -r line; do
  # Increment line counter
  ((i++))

  # Output the line with the prefix
  echo "command=\"/home/rcuddy/bin/record_key_usage.sh $i\" $line"
done < "$1"
```

## Scratch
```bash
git branch -r --sort=committerdate | while read branch; do
    last_commit_date=$(git log -1 --format="%cd" --date=iso-strict-local "$branch")
    last_committer=$(git log -1 --format="%cn" "$branch")
    six_months_ago=$(date -d "6 months ago" +"%Y-%m-%d")
    if [[ "$last_commit_date" < "$six_months_ago" ]]; then
        echo "${branch#origin/},$last_committer,$last_commit_date"
    fi
done
```

***
```bash
#!/bin/bash

six_months_ago=$(date -d "6 months ago" +"%Y-%m-%d")

git fetch --prune --quiet

echo "Branch,Last Committer,Last Commit Date"

for branch in $(git branch -r); do
    last_commit_date=$(git log -1 --before="$six_months_ago" --format="%ci" "$branch")
    last_committer=$(git log -1 --before="$six_months_ago" --format="%cn" "$branch")
    if [[ "$last_commit_date" ]]; then
        echo "${branch#origin/},$last_committer,$last_commit_date"
    fi
done
```