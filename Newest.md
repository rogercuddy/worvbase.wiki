[ReleaseMe](##releaseme)  
[BBChange](#bbchange)  



## ReleaseMe
```bash
#!/bin/bash

# Check if ENVIRONMENT variable is set and valid
if [[ -z "$ENVIRONMENT" || ! "$ENVIRONMENT" =~ ^(qa|dev|uat|rt|prod)$ ]]; then
  echo "ENVIRONMENT variable is not set or invalid. Must be one of 'qa', 'dev', 'uat', 'rt', 'prod'."
  exit 1
fi

# Determine the branch name
BRANCH="${ENVIRONMENT}_release"

# Log file setup
TIMESTAMP=$(date "+%Y%m%d_%H%M%S")
LOG_FILE="/staging/deploy_logs/${ENVIRONMENT}_release_${TIMESTAMP}.log"
BACKUP_DIR="/apps_backup/${ENVIRONMENT}_${TIMESTAMP}"

# Function to log both to console and log file
log() {
  echo "$1" | tee -a "$LOG_FILE"
}

# Function to perform dry run
dry_run=false
if [[ "$1" == "--dry-run" ]]; then
  dry_run=true
  log "Performing dry run..."
fi

# Get current commit hash
cd /staging || { log "Failed to change directory to /staging"; exit 1; }
CURRENT_HASH=$(git rev-parse HEAD)
if [[ $? -ne 0 ]]; then
  log "Failed to get current commit hash"
  exit 1
fi

# Fetch remote changes
git fetch origin
if [[ $? -ne 0 ]]; then
  log "Failed to fetch from origin"
  exit 1
fi

# Compare with remote branch
CHANGED_FILES=$(git diff --name-status "$CURRENT_HASH" "origin/$BRANCH")
if [[ $? -ne 0 ]]; then
  log "Failed to get diff from remote branch"
  exit 1
fi

# Pull the branch from remote
git checkout "$BRANCH"
if [[ $? -ne 0 ]]; then
  log "Failed to checkout branch $BRANCH"
  exit 1
fi
git pull origin "$BRANCH"
if [[ $? -ne 0 ]]; then
  log "Failed to pull branch $BRANCH"
  exit 1
fi

log "Starting release process for $ENVIRONMENT at $TIMESTAMP"
log "Branch: $BRANCH"
log "Current commit hash: $CURRENT_HASH"
log "Changed files:"
log "$CHANGED_FILES"

# Backup existing files in /apps
mkdir -p "$BACKUP_DIR"
if [[ $? -ne 0 ]]; then
  log "Failed to create backup directory $BACKUP_DIR"
  exit 1
fi

log "Backing up existing files to $BACKUP_DIR"

# Update /apps directory based on changes
while read -r change; do
  action=$(echo "$change" | awk '{print $1}')
  file=$(echo "$change" | awk '{print $2}')
  apps_file="/apps/$file"
  staging_file="/staging/$file"
  backup_file="$BACKUP_DIR/$file"
  
  case $action in
    M|A)
      # Modified or Added files
      if [[ -f "$apps_file" ]]; then
        log "Backing up $apps_file to $backup_file"
        mkdir -p "$(dirname "$backup_file")"
        cp "$apps_file" "$backup_file"
        if [[ $? -ne 0 ]]; then
          log "Failed to backup $apps_file"
          exit 1
        fi
        
        log "Diff between $staging_file and $apps_file:"
        diff "$staging_file" "$apps_file" | tee -a "$LOG_FILE"
      fi
      
      if [[ "$dry_run" == false ]]; then
        mkdir -p "$(dirname "$apps_file")"
        cp "$staging_file" "$apps_file"
        if [[ $? -ne 0 ]]; then
          log "Failed to update $apps_file"
          exit 1
        fi
        log "Updated $apps_file"
      fi
      ;;
    D)
      # Deleted files
      if [[ "$dry_run" == false ]]; then
        rm "$apps_file"
        if [[ $? -ne 0 ]]; then
          log "Failed to delete $apps_file"
          exit 1
        fi
        log "Deleted $apps_file"
      fi
      ;;
    *)
      log "Unknown action $action for file $file"
      ;;
  esac
done <<< "$CHANGED_FILES"

log "Release process completed for $ENVIRONMENT at $(date "+%Y%m%d_%H%M%S")"

```


## BBChange

```bash
# Step 1: Clone the idw repository with sparse checkout
git clone --no-checkout https://bitbucket.org/youruser/idw.git idw_sparse
cd idw_sparse
git config core.sparseCheckout true
echo "idw/apps/lib/" >> .git/info/sparse-checkout
git checkout

# Step 2: Create a new branch for the subpath
git checkout -b lib_branch

# Step 3: Rewrite the repository to contain only the subpath
git filter-repo --path idw/apps/lib --path-rename idw/apps/lib/:/

# Step 4: Force Unix line endings
echo "* text eol=lf" > .gitattributes
git add .gitattributes
git commit -m "Add .gitattributes to enforce Unix line endings"

# Step 5: Add the second remote repository
git remote add nva-files https://bitbucket.org/youruser/nva-files.git

# Step 6: Push the new branch to the nva-files remote
git push nva-files lib_branch:main

# Step 7: Cleanup (Optional)
cd ..
rm -rf idw_sparse
```