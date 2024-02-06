
```bash
#!/bin/bash

# Define the list of hostnames
hosts=("hostname1.example.com" "hostname2.example.com" "hostname3.example.com")

# Location of the shared SSH private key
privateKeyPath="/path/to/private/key"

# User ID to use for SSH
userID="yourUserID"

# Initialize arrays to store the results
successfulConnections=()
failedConnections=()

# Function to test connectivity from one host to all others
testConnectivityFromHost() {
    local sourceHost=$1
    local user=$2
    local keyPath=$3
    local -n _successfulConnections=$4
    local -n _failedConnections=$5

    for destHost in "${hosts[@]}"; do
        if [ "$sourceHost" != "$destHost" ]; then
            echo "Testing connection from $sourceHost to $destHost..."
            # Use SSH to run a nested SSH command from sourceHost to destHost
            if ssh -i "$keyPath" -o BatchMode=yes -o ConnectTimeout=5 "$user@$sourceHost" "ssh -i '$keyPath' -o BatchMode=yes -o ConnectTimeout=5 '$user@$destHost' echo 'Connection to $destHost successful'"; then
                # If the nested SSH command succeeds
                echo "Successfully connected from $sourceHost to $destHost"
                _successfulConnections+=("$sourceHost -> $destHost")
            else
                # If the nested SSH command fails
                echo "Failed to connect from $sourceHost to $destHost"
                _failedConnections+=("$sourceHost -> $destHost")
            fi
        fi
    done
}

# Main loop to initiate connectivity tests from each host
for sourceHost in "${hosts[@]}"; do
    testConnectivityFromHost "$sourceHost" "$userID" "$privateKeyPath" successfulConnections failedConnections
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
