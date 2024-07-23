
## list_unchanged_jobs
```bash
#!/bin/bash

if [ $# -ne 1 ]; then
    echo "Usage: $0 <production_prefix>"
    exit 1
fi

PROD_PREFIX="$1"
OUTPUT_FILE="unchanged_jobs.txt"

# Get all jobs with the production prefix that are on hold or on ice
autorep -J "${PROD_PREFIX}*" -q > temp_jobs.txt

# Filter for jobs that are on hold or on ice
grep -E "(OH|OI)" temp_jobs.txt | awk '{print $1}' > "$OUTPUT_FILE"

# Clean up
rm temp_jobs.txt

echo "List of unchanged jobs saved to $OUTPUT_FILE"
```

## switch_to_contingency
```bash
#!/bin/bash

if [ $# -ne 3 ]; then
    echo "Usage: $0 <production_prefix> <contingency_prefix> <unchanged_jobs_file>"
    exit 1
fi

PROD_PREFIX="$1"
CONT_PREFIX="$2"
UNCHANGED_JOBS_FILE="$3"
PROD_HOLD_SCRIPT="put_prod_on_hold.sh"
CONT_OFF_HOLD_SCRIPT="take_cont_off_hold.sh"

# Function to execute sendevent with retries
execute_sendevent() {
    local cmd="$1"
    local max_attempts=5
    local attempt=1

    while [ $attempt -le $max_attempts ]; do
        if eval "$cmd"; then
            return 0
        else
            echo "Attempt $attempt failed. Retrying..."
            attempt=$((attempt + 1))
            sleep 2
        fi
    done

    echo "Failed after $max_attempts attempts: $cmd"
    return 1
}

# Generate script to put production jobs on hold
echo "#!/bin/bash" > "$PROD_HOLD_SCRIPT"
echo "" >> "$PROD_HOLD_SCRIPT"

autorep -J "${PROD_PREFIX}*" -q | grep -vE "(OH|OI)" | awk '{print $1}' | while read job; do
    if ! grep -q "$job" "$UNCHANGED_JOBS_FILE"; then
        echo "execute_sendevent \"sendevent -E JOB_ON_HOLD -J $job\"" >> "$PROD_HOLD_SCRIPT"
    fi
done

# Generate script to take contingency jobs off hold
echo "#!/bin/bash" > "$CONT_OFF_HOLD_SCRIPT"
echo "" >> "$CONT_OFF_HOLD_SCRIPT"

autorep -J "${CONT_PREFIX}*" -q | grep "OH" | awk '{print $1}' | while read job; do
    prod_job="${PROD_PREFIX}${job#$CONT_PREFIX}"
    if ! grep -q "$prod_job" "$UNCHANGED_JOBS_FILE"; then
        echo "execute_sendevent \"sendevent -E JOB_OFF_HOLD -J $job\"" >> "$CONT_OFF_HOLD_SCRIPT"
    fi
done

# Add the execute_sendevent function to both scripts
cat << EOF >> "$PROD_HOLD_SCRIPT"

execute_sendevent() {
    local cmd="\$1"
    local max_attempts=5
    local attempt=1

    while [ \$attempt -le \$max_attempts ]; do
        if eval "\$cmd"; then
            return 0
        else
            echo "Attempt \$attempt failed. Retrying..."
            attempt=\$((attempt + 1))
            sleep 2
        fi
    done

    echo "Failed after \$max_attempts attempts: \$cmd"
    return 1
}
EOF

cat << EOF >> "$CONT_OFF_HOLD_SCRIPT"

execute_sendevent() {
    local cmd="\$1"
    local max_attempts=5
    local attempt=1

    while [ \$attempt -le \$max_attempts ]; do
        if eval "\$cmd"; then
            return 0
        else
            echo "Attempt \$attempt failed. Retrying..."
            attempt=\$((attempt + 1))
            sleep 2
        fi
    done

    echo "Failed after \$max_attempts attempts: \$cmd"
    return 1
}
EOF

chmod +x "$PROD_HOLD_SCRIPT" "$CONT_OFF_HOLD_SCRIPT"

echo "Scripts generated: $PROD_HOLD_SCRIPT and $CONT_OFF_HOLD_SCRIPT"
```

## switch_to_production
```bash
#!/bin/bash

if [ $# -ne 3 ]; then
    echo "Usage: $0 <production_prefix> <contingency_prefix> <unchanged_jobs_file>"
    exit 1
fi

PROD_PREFIX="$1"
CONT_PREFIX="$2"
UNCHANGED_JOBS_FILE="$3"
PROD_OFF_HOLD_SCRIPT="take_prod_off_hold.sh"
CONT_HOLD_SCRIPT="put_cont_on_hold.sh"

# Function to execute sendevent with retries
execute_sendevent() {
    local cmd="$1"
    local max_attempts=5
    local attempt=1

    while [ $attempt -le $max_attempts ]; do
        if eval "$cmd"; then
            return 0
        else
            echo "Attempt $attempt failed. Retrying..."
            attempt=$((attempt + 1))
            sleep 2
        fi
    done

    echo "Failed after $max_attempts attempts: $cmd"
    return 1
}

# Generate script to take production jobs off hold
echo "#!/bin/bash" > "$PROD_OFF_HOLD_SCRIPT"
echo "" >> "$PROD_OFF_HOLD_SCRIPT"

autorep -J "${PROD_PREFIX}*" -q | grep "OH" | awk '{print $1}' | while read job; do
    if ! grep -q "$job" "$UNCHANGED_JOBS_FILE"; then
        echo "execute_sendevent \"sendevent -E JOB_OFF_HOLD -J $job\"" >> "$PROD_OFF_HOLD_SCRIPT"
    fi
done

# Generate script to put contingency jobs on hold
echo "#!/bin/bash" > "$CONT_HOLD_SCRIPT"
echo "" >> "$CONT_HOLD_SCRIPT"

autorep -J "${CONT_PREFIX}*" -q | grep -vE "(OH|OI)" | awk '{print $1}' | while read job; do
    prod_job="${PROD_PREFIX}${job#$CONT_PREFIX}"
    if ! grep -q "$prod_job" "$UNCHANGED_JOBS_FILE"; then
        echo "execute_sendevent \"sendevent -E JOB_ON_HOLD -J $job\"" >> "$CONT_HOLD_SCRIPT"
    fi
done

# Add the execute_sendevent function to both scripts
cat << EOF >> "$PROD_OFF_HOLD_SCRIPT"

execute_sendevent() {
    local cmd="\$1"
    local max_attempts=5
    local attempt=1

    while [ \$attempt -le \$max_attempts ]; do
        if eval "\$cmd"; then
            return 0
        else
            echo "Attempt \$attempt failed. Retrying..."
            attempt=\$((attempt + 1))
            sleep 2
        fi
    done

    echo "Failed after \$max_attempts attempts: \$cmd"
    return 1
}
EOF

cat << EOF >> "$CONT_HOLD_SCRIPT"

execute_sendevent() {
    local cmd="\$1"
    local max_attempts=5
    local attempt=1

    while [ \$attempt -le \$max_attempts ]; do
        if eval "\$cmd"; then
            return 0
        else
            echo "Attempt \$attempt failed. Retrying..."
            attempt=\$((attempt + 1))
            sleep 2
        fi
    done

    echo "Failed after \$max_attempts attempts: \$cmd"
    return 1
}
EOF

chmod +x "$PROD_OFF_HOLD_SCRIPT" "$CONT_HOLD_SCRIPT"

echo "Scripts generated: $PROD_OFF_HOLD_SCRIPT and $CONT_HOLD_SCRIPT"
```
