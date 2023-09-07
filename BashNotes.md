[Process AK file](#processak)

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