
```bash
#!/bin/bash

# Define the list of hostnames
hosts=("hostname1.example.com" "hostname2.example.com" "hostname3.example.com")

# Location of the shared SSH private key
privateKeyPath="/path/to/private/key"

# User ID to use for SSH
userID="yourUserID"

# Get the local host's name (modify this command if necessary to match your environment)
localHost=$(hostname -f)

# Initialize arrays to store the results
successfulConnections=()
failedConnections=()

# Test connectivity from one host to another
testConnectivity() {
    local sourceHost=$1
    local destHost=$2
    local user=$3
    local keyPath=$4

    if [ "$sourceHost" == "$localHost" ]; then
        # Direct SSH attempt from local to destination host
        echo "Attempting direct connection from $localHost to $destHost..."
        if ssh -i "$keyPath" -o BatchMode=yes -o ConnectTimeout=5 "$user@$destHost" echo "Connection to $destHost successful"; then
            successfulConnections+=("$sourceHost -> $destHost")
            echo "Successfully connected from $sourceHost to $destHost"
        else
            failedConnections+=("$sourceHost -> $destHost")
            echo "Failed to connect from $sourceHost to $destHost"
        fi
    else
        # SSH into sourceHost, then attempt SSH to destHost
        echo "Attempting connection from $sourceHost to $destHost via SSH..."
        if ssh -i "$keyPath" -o BatchMode=yes -o ConnectTimeout=5 "$user@$sourceHost" ssh -i "$keyPath" -o BatchMode=yes -o ConnectTimeout=5 "$user@$destHost" echo "Connection to $destHost successful"; then
            successfulConnections+=("$sourceHost -> $destHost")
            echo "Successfully connected from $sourceHost (via $localHost) to $destHost"
        else
            failedConnections+=("$sourceHost -> $destHost")
            echo "Failed to connect from $sourceHost (via $localHost) to $destHost"
        fi
    fi
}

# Main testing loop
for sourceHost in "${hosts[@]}"; do
    for destHost in "${hosts[@]}"; do
        if [ "$sourceHost" != "$destHost" ]; then
            testConnectivity "$sourceHost" "$destHost" "$userID" "$privateKeyPath"
        fi
    done
done

# Display the summary of results
echo -e "\nSummary of connections:"
echo "Successful connections:"
for connection in "${successfulConnections[@]}"; do
    echo "- $connection"
done

echo "Failed connections:"
for connection in "${failedConnections[@]}"; do
    echo "- $connection"
done


```


```sql
UPDATE your_table
SET your_column = REGEXP_REPLACE(your_column, '[^ -~]', '')
WHERE REGEXP_LIKE(your_column, '[^ -~]');
```
