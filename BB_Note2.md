### Git Hook Script (`pre-pull`)

Create the pre-pull hook script in the `.git/hooks` directory.

```sh
#!/bin/bash

# Determine the location of the release script
release_script=$(find /staging/bin -name "release_idw")

if [ -z "$release_script" ]; then
  echo "Release script not found."
  exit 1
fi

# Determine the backup file path
backup_file="${release_script}.backup"

# Check if the backup file already exists
if [ -f "$backup_file" ]; then
  echo "Backup file already exists: $backup_file"
else
  # Create the backup file
  cp "$release_script" "$backup_file"
  echo "Backup file created: $backup_file"
fi
```

Make sure this script is executable:

```sh
chmod +x .git/hooks/pre-pull
```

### Modified Release Script (`release_idw`)

Update the `release_idw` script to handle the restoration of the backup and to include branch checking logic.

```sh
#!/bin/bash

# Function to restore the release script from backup if overwritten
restore_script_if_needed() {
  # Determine the location of the release script
  release_script=$(find /staging/bin -name "release_idw")
  backup_file="${release_script}.backup"

  if [ ! -f "$release_script" ]; then
    cp "$backup_file" "$release_script"
    echo "Release script has been restored from backup."
  fi
}

# Determine the current branch
current_branch=$(git rev-parse --abbrev-ref HEAD)

# Check if the branch starts with 'idw-'
if [[ $current_branch == idw-* ]]; then
  echo "On development branch $current_branch. You can edit the release script."
else
  echo "On branch $current_branch. Editing the release script is not allowed."
fi

# Restore the script if needed
restore_script_if_needed

# The rest of your release script logic goes here...
```

### Summary:

1. **Pre-Pull Hook**: 
    - Dynamically locates the `release_idw` script within `/staging/bin`.
    - Checks if a backup already exists and creates it only if it doesn't.

2. **Release Script Modification**: 
    - Restores the script if overwritten.
    - Allows editing only on branches that start with 'idw-'.

