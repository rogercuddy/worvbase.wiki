
```bash
#!/bin/bash

# Define base directory and log file
BASE_DIR="/cdwapps/CIDW/lib"
LOG_FILE="/cdwapps/CIDW/lib/file_operations.log"

# Function to log actions
log_action() {
    echo "$(date): $1" >> "$LOG_FILE"
}

# Function to create random files
create_files() {
    # Find directories under BASE_DIR
    directories=($(find "$BASE_DIR" -type d))

    # Select 5-10 random directories
    num_dirs=$(shuf -i 5-10 -n 1)
    selected_dirs=($(shuf -e "${directories[@]}" -n $num_dirs))

    for dir in "${selected_dirs[@]}"; do
        # Create 5-10 random .xzx files in each directory
        num_files=$(shuf -i 5-10 -n 1)
        for ((i=0; i<num_files; i++)); do
            file="$dir/test_file_$(date +%s%N).xzx"
            echo "Creating file: $file"

            # Add 10-20 lines of random content
            num_lines=$(shuf -i 10-20 -n 1)
            for ((j=0; j<num_lines; j++)); do
                echo "Random content line $j: $(head /dev/urandom | tr -dc A-Za-z0-9 | head -c 20)" >> "$file"
            done

            # Log the file creation
            log_action "Created file: $file with $num_lines lines"
        done
    done
}

# Function to modify random files
modify_files() {
    # Find all .xzx files under BASE_DIR
    files=($(find "$BASE_DIR" -type f -name "*.xzx"))

    # Select random files to modify
    num_files=$(shuf -i 1-${#files[@]} -n 1)
    selected_files=($(shuf -e "${files[@]}" -n $num_files))

    for file in "${selected_files[@]}"; do
        echo "Modifying file: $file"

        # Replace content with 10-20 new lines of random content
        num_lines=$(shuf -i 10-20 -n 1)
        : > "$file"  # Clear existing content
        for ((j=0; j<num_lines; j++)); do
            echo "Modified content line $j: $(head /dev/urandom | tr -dc A-Za-z0-9 | head -c 20)" >> "$file"
        done

        # Log the modification
        log_action "Modified file: $file with $num_lines new lines"
    done
}

# Function to delete random .xzx files
delete_files() {
    # Find all .xzx files under BASE_DIR
    files=($(find "$BASE_DIR" -type f -name "*.xzx"))

    for file in "${files[@]}"; do
        # Randomly decide whether to delete the file (50% chance)
        if (( RANDOM % 2 == 0 )); then
            echo "Deleting file: $file"
            rm "$file"
            # Log the deletion
            log_action "Deleted file: $file"
        fi
    done
}

# Function to clean all .xzx files
clean_files() {
    # Find all .xzx files under BASE_DIR
    files=($(find "$BASE_DIR" -type f -name "*.xzx"))

    for file in "${files[@]}"; do
        echo "Cleaning file: $file"
        rm "$file"
        # Log the deletion
        log_action "Cleaned file: $file"
    done
}

# Main script logic
if [[ "$1" == "create" ]]; then
    create_files
elif [[ "$1" == "modify" ]]; then
    modify_files
elif [[ "$1" == "delete" ]]; then
    delete_files
elif [[ "$1" == "clean" ]]; then
    clean_files
else
    echo "Usage: $0 {create|modify|delete|clean}"
    exit 1
fi
```