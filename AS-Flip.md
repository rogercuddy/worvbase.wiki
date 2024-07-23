
## OHList
```bash
#!/bin/bash
# make OH/OI list
PROD_PREFIX="INTP_"
OUTPUT_DIR="./autosys_scripts"

mkdir -p $OUTPUT_DIR

# Switch to the production instance
PA4

# Get the list of all production jobs
ixautorep -J ${PROD_PREFIX}* > ${OUTPUT_DIR}/prod_jobs_status.txt

# Extract jobs on hold or on ice
awk '$5 ~ /OH|OI/ {print $1}' ${OUTPUT_DIR}/prod_jobs_status.txt > ${OUTPUT_DIR}/prod_jobs_on_hold_or_ice.txt

```

## GenerateCommandP2C
```bash
#!/bin/bash

PROD_PREFIX="INTP_"
CONT_PREFIX="INTC_"
OUTPUT_DIR="./autosys_scripts"
MAX_RETRIES=5

# Read the list of production jobs on hold or on ice
PROD_JOBS_ON_HOLD_OR_ICE=$(cat ${OUTPUT_DIR}/prod_jobs_on_hold_or_ice.txt)

# Create scripts for switching
PROD_TO_HOLD_SCRIPT="${OUTPUT_DIR}/put_prod_on_hold.sh"
CONT_TO_ACTIVE_SCRIPT="${OUTPUT_DIR}/release_cont_jobs.sh"
echo "#!/bin/bash" > $PROD_TO_HOLD_SCRIPT
echo "#!/bin/bash" > $CONT_TO_ACTIVE_SCRIPT

# Add instance switching commands
echo "PA4" >> $PROD_TO_HOLD_SCRIPT
echo "PA5" >> $CONT_TO_ACTIVE_SCRIPT

# Function to add retry logic
add_retry_logic() {
  local job=$1
  local event=$2
  local script=$3

  echo "RETRIES=0" >> $script
  echo "while [ \$RETRIES -lt $MAX_RETRIES ]; do" >> $script
  echo "  ixsendevent -E $event -J $job && break || ((RETRIES++))" >> $script
  echo "  sleep 1" >> $script
  echo "done" >> $script
}

# Read all production jobs and generate commands
while read -r line; do
  JOB_NAME=$(echo $line | awk '{print $1}')
  JOB_STATUS=$(echo $line | awk '{print $5}')
  
  # Check if the job is not on hold or on ice
  if [[ ! " $PROD_JOBS_ON_HOLD_OR_ICE " =~ " $JOB_NAME " ]]; then
    # Add command to put production job on hold
    add_retry_logic $JOB_NAME "JOB_ON_HOLD" $PROD_TO_HOLD_SCRIPT
    
    # Generate contingency job name
    CONT_JOB_NAME="${CONT_PREFIX}${JOB_NAME#$PROD_PREFIX}"
    
    # Add command to take contingency job off hold
    add_retry_logic $CONT_JOB_NAME "JOB_OFF_HOLD" $CONT_TO_ACTIVE_SCRIPT
  fi
done < ${OUTPUT_DIR}/prod_jobs_status.txt

chmod +x $PROD_TO_HOLD_SCRIPT
chmod +x $CONT_TO_ACTIVE_SCRIPT

```

## GenerateCommandsC2P
```bash
#!/bin/bash

PROD_PREFIX="INTP_"
CONT_PREFIX="INTC_"
OUTPUT_DIR="./autosys_scripts"
MAX_RETRIES=5

# Create scripts for switching back
PROD_TO_ACTIVE_SCRIPT="${OUTPUT_DIR}/release_prod_jobs.sh"
CONT_TO_HOLD_SCRIPT="${OUTPUT_DIR}/put_cont_on_hold.sh"
echo "#!/bin/bash" > $PROD_TO_ACTIVE_SCRIPT
echo "#!/bin/bash" > $CONT_TO_HOLD_SCRIPT

# Add instance switching commands
echo "PA4" >> $PROD_TO_ACTIVE_SCRIPT
echo "PA5" >> $CONT_TO_HOLD_SCRIPT

# Read the list of production jobs on hold or on ice
PROD_JOBS_ON_HOLD_OR_ICE=$(cat ${OUTPUT_DIR}/prod_jobs_on_hold_or_ice.txt)

# Read all production jobs and generate commands
while read -r line; do
  JOB_NAME=$(echo $line | awk '{print $1}')
  JOB_STATUS=$(echo $line | awk '{print $5}')
  
  # Check if the job is not on hold or on ice
  if [[ ! " $PROD_JOBS_ON_HOLD_OR_ICE " =~ " $JOB_NAME " ]]; then
    # Add command to take production job off hold
    add_retry_logic $JOB_NAME "JOB_OFF_HOLD" $PROD_TO_ACTIVE_SCRIPT
    
    # Generate contingency job name
    CONT_JOB_NAME="${CONT_PREFIX}${JOB_NAME#$PROD_PREFIX}"
    
    # Add command to put contingency job on hold
    add_retry_logic $CONT_JOB_NAME "JOB_ON_HOLD" $CONT_TO_HOLD_SCRIPT
  fi
done < ${OUTPUT_DIR}/prod_jobs_status.txt

chmod +x $PROD_TO_ACTIVE_SCRIPT
chmod +x $CONT_TO_HOLD_SCRIPT

```