
## ShowColors
```bash
for i in {0..255}; do
    printf "\e[38;5;${i}m%3d" $i
    if (( $i == 15 )) || (( $i > 15 )) && (( ($i-15) % 6 == 0 )); then
        echo; echo
    fi
done
```

## ReleaseIDW
```bash
#!/bin/bash

# Load configuration
source /cdwapps/staging/bin/release_config.sh

# Logging setup
LOG_DIR="$LOG_PATH/$(date +'%Y/%m/%d')"
mkdir -p $LOG_DIR
LOG_FILE="$LOG_DIR/release_$(date +'%H%M%S').log"

exec > >(tee -i $LOG_FILE)
exec 2>&1

log_message() {
    local message="$1"
    echo "$(date +'%Y-%m-%d %H:%M:%S') - $message" >> $LOG_FILE
}

log_message "Release process started at $(date)"

# Dry-run check
DRY_RUN=false
if [[ "$1" == "--dry-run" ]]; then
    DRY_RUN=true
    log_message "Performing dry-run of the release process"
fi

# Error handling and retry mechanism
retry() {
    local n=1
    local max=5
    local delay=5
    while true; do
        "$@" && break || {
            if [[ $n -lt $max ]]; then
                ((n++))
                log_message "Command failed. Attempt $n/$max:"
                sleep $delay;
            else
                log_message "The command has failed after $n attempts."
                return 1
            fi
        }
    done
}

# Notification system
send_notification() {
    local status="$1"
    local message="$2"
    echo "$message" | mail -s "Deployment $status" $NOTIFICATION_EMAIL
}

# Environment setup
ENVIRONMENT=$(echo $ENVIRONMENT | tr '[:upper:]' '[:lower:]')
RELEASE_BRANCH="${ENVIRONMENT}-release"

retry cd $STAGING_PATH
retry git checkout $RELEASE_BRANCH
retry git pull origin $RELEASE_BRANCH

log_message "Checked out and pulled latest changes from branch $RELEASE_BRANCH"

# Release script update check
STAGING_SCRIPT="$BIN_PATH/${SCRIPT_NAME}"
CURRENT_SCRIPT="$BASE_PATH/bin/${SCRIPT_NAME}"

if [[ $(git diff --name-only HEAD@{1} HEAD | grep "$STAGING_SCRIPT") ]]; then
    cp $STAGING_SCRIPT $CURRENT_SCRIPT
    exec $CURRENT_SCRIPT
fi

# Pre-release script execution
if [[ -f $PRE_RELEASE_SCRIPT ]]; then
    if [[ "$DRY_RUN" != "true" ]]; then
        $PRE_RELEASE_SCRIPT
        if [[ $? -ne 0 ]]; then
            log_message "Pre-release script failed. Terminating release process."
            send_notification "Failed" "Pre-release script failed."
            exit 1
        fi
    else
        log_message "DRY-RUN: Would execute pre-release script"
    fi
fi

# Determine last successful deployment
if [[ -f $LAST_DEPLOY_FILE ]]; then
    LAST_COMMIT=$(cat $LAST_DEPLOY_FILE)
else
    LAST_COMMIT=$(git rev-list --max-parents=0 HEAD)  # First commit in the branch
fi

log_message "Last successful deployment commit: $LAST_COMMIT"

# File change detection
CHANGED_FILES=$(git diff --name-only $LAST_COMMIT HEAD | grep -v '/bin/' | grep -v '/java/')

# Backup changed files
BACKUP_DIR="$BACKUP_PATH/$(date +'%Y%m%d_%H%M%S')"
mkdir -p $BACKUP_DIR

for file in $CHANGED_FILES; do
    TARGET_DIR="$BACKUP_DIR/$(dirname $file)"
    mkdir -p $TARGET_DIR
    if [[ "$DRY_RUN" != "true" ]]; then
        cp "$LIB_PATH/$file" "$TARGET_DIR/"
        log_message "Backed up $LIB_PATH/$file to $TARGET_DIR/"
    else
        log_message "DRY-RUN: Would backup $LIB_PATH/$file to $TARGET_DIR/"
    fi
done

# Copying changed files
for file in $CHANGED_FILES; do
    TARGET_DIR="$LIB_PATH/$(dirname $file | sed 's#$STAGING_PATH/##')"
    mkdir -p $TARGET_DIR
    if [[ "$DRY_RUN" != "true" ]]; then
        cp "$STAGING_PATH/$file" "$TARGET_DIR/"
        log_message "Copied $STAGING_PATH/$file to $TARGET_DIR/"
    else
        log_message "DRY-RUN: Would copy $STAGING_PATH/$file to $TARGET_DIR/"
    fi
done

# Post-release script execution
if [[ -f $POST_RELEASE_SCRIPT ]]; then
    if [[ "$DRY_RUN" != "true" ]]; then
        $POST_RELEASE_SCRIPT
        if [[ $? -ne 0 ]]; then
            log_message "Post-release script failed. Release process completed with errors."
            send_notification "Completed with errors" "Post-release script failed."
        fi
    else
        log_message "DRY-RUN: Would execute post-release script"
    fi
fi

# Update last successful deployment
if [[ "$DRY_RUN" != "true" ]]; then
    CURRENT_COMMIT=$(git rev-parse HEAD)
    echo $CURRENT_COMMIT > $LAST_DEPLOY_FILE
    send_notification "Success" "Deployment completed successfully."
    log_message "Updated last successful deployment commit hash to $CURRENT_COMMIT"
else
    log_message "DRY-RUN: Would update last successful deployment commit hash"
fi

log_message "Release process completed at $(date)"
```

## RLConfig
```bash
# Configuration settings for the release script

# Base paths
BASE_PATH="/cdwapps"
STAGING_PATH="$BASE_PATH/staging"
LIB_PATH="$BASE_PATH/lib"
LOG_PATH="$BASE_PATH/logs/deployment"
BACKUP_PATH="$STAGING_PATH/backup"
BIN_PATH="$STAGING_PATH/bin"

# Notification email
NOTIFICATION_EMAIL="your_email@example.com"

# Pre-release and post-release scripts
PRE_RELEASE_SCRIPT="$BIN_PATH/pre_release"
POST_RELEASE_SCRIPT="$BIN_PATH/post_release"

# Last successful deployment file
LAST_DEPLOY_FILE="$STAGING_PATH/last_successful_deploy"

# Release script name
SCRIPT_NAME="release_cidw"

```

## ReleaseLibrary
```bash
match_any() {
  local string="$1"
  shift
  local list=("$@")

  for item in "${list[@]}"; do
    if [[ "$string" == "$item" ]]; then
      return 0
    fi
  done

  return 1
}

convert_and_set_permissions() {
  local dir_path="$1"

  if [[ ! -d "$dir_path" ]]; then
    echo "The provided path is not a directory."
    return 1
  fi

  find "$dir_path" -type f | while read -r file; do
    # Convert Windows line endings to Unix line endings
    if file "$file" | grep -q "CRLF"; then
      sed -i 's/\r$//' "$file"
      echo "Converted line endings for $file"
    fi

    # Check for shebang line and set executable permissions if present
    if head -n 1 "$file" | grep -q "^#!"; then
      chmod ug+x "$file"
      echo "Set executable permissions for $file"
    fi
  done
}

function is_color_capable() {
    if [ -t 1 ] && [ -n "$TERM" ] && [ "$TERM" != "dumb" ] && command -v tput >/dev/null && tput colors >/dev/null 2>&1; then
        return 0  # True, the terminal supports color
    else
        return 1  # False, the terminal does not support color
    fi
}

```