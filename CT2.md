[Replace in String](#replaceinstring)  
[Replace Strings](#replacestrings)  
[Compare Excel](#compareexcel)  
[Special Merge Dicts](#specialmergedicts)  
[Convert Bytes](#convertbytes)  
[Edit remote akeys](#remotee)  
[IP from DNS](#ipfromdns)  
[Ensure Fle Exists](#ensurefile)  
[Get CIDRS](#getcidrs)  
[Logging in tests](#testlogging)
[Find em](#findem)

## ReplaceInString
```python
def replace_keys_in_string(dict_in: dict, string_in: str) -> str:
    """
    Replaces occurrences of dictionary keys in the string with their corresponding values.

    Args:
        dict_in (dict): Dictionary with keys as substrings to find and values as substrings to replace.
        string_in (str): String to process.

    Returns:
        str: String with replacements made.

    Note:
        This function replaces all occurrences of each key in the string.
    """
    return reduce(lambda s, key: s.replace(key, dict_in[key]), dict_in, string_in)
```

## ReplaceStrings
```python
def replace_strings(string_list, replacement_dict):
    """
    Replaces occurrences of dictionary keys in each string of the string list with their corresponding values.

    Args:
        string_list (list of str): List of strings to process.
        replacement_dict (dict): Dictionary with keys as substrings to find and values as substrings to replace.

    Returns:
        list of str: List of strings with replacements made.

    Note:
        This function replaces all occurrences of each key in each string.
    """
    return [reduce(lambda s, key: s.replace(key, replacement_dict[key]), replacement_dict, string) for string in
            string_list]
```

## CompareExcel
```python
import pandas as pd 
  
#Reading two Excel Sheets 
  
sheet1 = pd.read_excel(r'Book1.xlsx') 
sheet2 = pd.read_excel(r'Book2.xlsx') 
  
# Iterating the Columns Names of both Sheets 
for i,j in zip(sheet1,sheet2): 
     
    # Creating empty lists to append the columns values     
    a,b =[],[] 
  
    # Iterating the columns values 
    for m, n in zip(sheet1[i],sheet2[j]): 
  
        # Appending values in lists 
        a.append(m) 
        b.append(n) 
  
    # Sorting the lists 
    a.sort() 
    b.sort() 
  
    # Iterating the list's values and comparing them 
    for m, n in zip(range(len(a)), range(len(b))): 
        if a[m] != b[n]: 
            print('Column name : \'{}\' and Row Number : {}'.format(i,m)) 
```


## SpecialMergeDicts
```python
def combine_dictionaries(*dicts):
    """
    Combine multiple dictionaries, giving precedence to the keys from the dictionaries
    that appear earlier in the arguments list.

    Args:
        *dicts: An unpacked tuple of dictionaries.

    Returns:
        A single dictionary with combined key-value pairs.
    """
    combined_dict = {}
    # Iterate in reverse order to ensure that the values from the first dictionary have precedence
    for d in reversed(dicts):
        combined_dict.update(d)
    return combined_dict


def replace_placeholders_with_values(input_string, *dicts):
    """
    Replaces placeholders in the input string with values from the combined dictionary.
    Placeholders are identified by a colon prefix. The combined dictionary is created
    by combining the given dictionaries and sorting by key length, longest to shortest.
    List values are converted to comma-separated strings.

    Args:
        input_string (str): The string containing placeholders to replace.
        *dicts: A variable number of dictionaries or a single list of dictionaries.

    Returns:
        str: The modified string with placeholders replaced by dictionary values.
    """
    # If a single list of dictionaries is provided, unpack it
    if len(dicts) == 1 and isinstance(dicts[0], list):
        dicts = dicts[0]

    # Combine the dictionaries
    combined_dict = combine_dictionaries(*dicts)

    # Sort the keys of the dictionary by length, longest to shortest
    sorted_keys = sorted(combined_dict.keys(), key=len, reverse=True)

    # Replace the placeholders in the string with values from the dictionary
    for key in sorted_keys:
        placeholder = f":{key}"
        if placeholder in input_string:
            # Convert list to comma-separated string if necessary
            value = combined_dict[key]
            if value is None:
                value = ''
            if isinstance(value, list):
                value = ', '.join(map(str, value))
            input_string = input_string.replace(placeholder, str(value))

    return input_string

import pytest
from replace_values import replace_placeholders_with_values


class TestReplacePlaceholdersWithValuesFinal:
    @pytest.fixture
    def sample_dicts_corrected(self):
        """
        Pytest fixture providing sample dictionaries for testing.
        """
        dict1 = {'long_key1': 123, 'key2': [1, 2, 3], 'k3': 'value3'}
        dict2 = {'long_key2': 456, 'key2': 'overwritten', 'k4': 'value4'}
        return [dict1, dict2]

    @pytest.fixture
    def sample_string(self):
        """
        Pytest fixture providing a sample string with placeholders for testing.
        """
        return 'This is a test string with :long_key1, :key2, :k3, and :k4.'

    def test_single_dictionary(self, sample_dicts_corrected, sample_string):
        """
        Test replacement with a single dictionary.
        """
        replaced_str = replace_placeholders_with_values(sample_string, sample_dicts_corrected[0])
        assert replaced_str == 'This is a test string with 123, 1, 2, 3, value3, and :k4.'

    def test_multiple_dictionaries(self, sample_dicts_corrected, sample_string):
        """
        Test replacement with multiple dictionaries and precedence of keys.
        """
        replaced_str = replace_placeholders_with_values(sample_string, sample_dicts_corrected)
        assert replaced_str == 'This is a test string with 123, 1, 2, 3, value3, and value4.'

    def test_no_placeholders(self, sample_dicts_corrected):
        """
        Test with a string that contains no placeholders.
        """
        input_str = 'This string has no placeholders.'
        replaced_str = replace_placeholders_with_values(input_str, sample_dicts_corrected)
        assert replaced_str == input_str

    def test_dict_with_no_matching_keys(self, sample_string):
        """
        Test with a dictionary that has no keys matching the placeholders in the string.
        """
        dict_no_match = {'unrelated_key': 'no match'}
        replaced_str = replace_placeholders_with_values(sample_string, dict_no_match)
        assert replaced_str == sample_string

    def test_non_string_values(self, sample_string):
        """
        Test that non-string values are converted to strings properly.
        """
        modified_sample_string = sample_string + '  :novalue_key'
        dict_with_non_string = {'long_key1': 987, 'key2': 456.789, 'k3': True, 'k4': None}
        replaced_str = replace_placeholders_with_values(modified_sample_string, dict_with_non_string)
        assert replaced_str == 'This is a test string with 987, 456.789, True, and .  :novalue_key'

    def test_sorting_by_key_length(self):
        """
        Test that dictionary keys are sorted by length correctly.
        """
        dict_with_varied_lengths = {'a': 1, 'longest_key': 'long', 'mid_size': 'medium'}
        replaced_str = replace_placeholders_with_values(':longest_key, :mid_size, :a', dict_with_varied_lengths)
        assert replaced_str == 'long, medium, 1'



```

## SuperFindem
```python
import paramiko
import sqlite3
from datetime import datetime

# Define hosts and paths to search
hosts = ["host1", "host2", "host3"]
search_paths = ["/path/to/search1", "/path/to/search2"]

# Create or connect to the SQLite database
db_file = "jar_scan_results.db"
conn = sqlite3.connect(db_file)
cursor = conn.cursor()

# Create the table if it doesn't exist
cursor.execute('''CREATE TABLE IF NOT EXISTS jar_scans (
                    host TEXT,
                    search_path TEXT,
                    jar_file TEXT,
                    scan_timestamp DATETIME DEFAULT CURRENT_TIMESTAMP,
                    PRIMARY KEY (host, search_path, jar_file)
                )''')
conn.commit()

# Function to run the remote script on a host and process the results
def run_remote_script(host, search_path):
    try:
        # Create the remote script content
        remote_script_content = f'''#!/bin/bash
search_path="{search_path}"
# Use 'find' to locate JAR files
jar_files=$(find "$search_path" -type f -name "*.jar")

# Print the list of JAR files
echo "$host,$search_path,$(basename "$jar_files")"
'''
        # Create a Paramiko SSH client
        ssh_client = paramiko.SSHClient()
        ssh_client.set_missing_host_key_policy(paramiko.AutoAddPolicy())

        # Replace these with your SSH credentials
        private_key_path = "/path/to/private-key"
        username = "user"

        # Connect to the remote host
        ssh_client.connect(hostname=host, username=username, key_filename=private_key_path)

        # Create a temporary remote script file
        remote_script_filename = "/tmp/remote_script.sh"
        with ssh_client.open_sftp().file(remote_script_filename, 'w') as remote_script_file:
            remote_script_file.write(remote_script_content)

        # Execute the remote script and capture the output
        stdin, stdout, stderr = ssh_client.exec_command(f'bash {remote_script_filename}')
        result = stdout.read().decode()

        # Close the SSH connection
        ssh_client.close()

        # Parse the result and insert into the database
        for line in result.strip().splitlines():
            host, path, jar_file = line.split(',')
            cursor.execute('''INSERT INTO jar_scans (host, search_path, jar_file) 
                              VALUES (?, ?, ?)''', (host, path, jar_file))
        conn.commit()

    except Exception as e:
        print(f"Error running remote script on {host}: {e}")

# Loop through hosts and search paths
for host in hosts:
    for search_path in search_paths:
        run_remote_script(host, search_path)

# Close the database connection when done
conn.close()

```

## FindEm
```bash
#!/bin/bash

# Define the array of filenames
declare -a file_names=("file1.txt" "file2.txt" "file3.txt")

# Build the find command arguments from the array
args=()
for name in "${file_names[@]}"; do
    args+=( -o -name "$name" )
done

# Remove the first -o
args=( "${args[@]:1}" )

# Run find
find /path/to/search -type f \( "${args[@]}" \)
```

## Convert Bytes
```python
def bytes_to_human_readable(n_bytes: int) -> str:
    """
    Convert the number of bytes to a human-readable string format.

    Args:
        n_bytes (int): The number of bytes.

    Returns:
        str: A human-readable string representing the size.

    Raises:
        ValueError: If the provided value for bytes is negative.
    """
    # Constants for unit conversions
    KB = 1024
    MB = KB * 1024
    GB = MB * 1024
    TB = GB * 1024
    PB = TB * 1024

    if n_bytes < 0:
        raise ValueError("Number of bytes must be non-negative.")

    if n_bytes < KB:
        return f"{n_bytes} B"
    elif n_bytes < MB:
        return f"{n_bytes / KB:.2f} KB"
    elif n_bytes < GB:
        return f"{n_bytes / MB:.2f} MB"
    elif n_bytes < TB:
        return f"{n_bytes / GB:.2f} GB"
    elif n_bytes < PB:
        return f"{n_bytes / TB:.2f} TB"
    else:
        return f"{n_bytes / PB:.2f} PB"

# Test the function
print(bytes_to_human_readable(1023))  # Should return "1023 B"
print(bytes_to_human_readable(2048))  # Should return "2.00 KB"
print(bytes_to_human_readable(2097152))  # Should return "2.00 MB"
print(bytes_to_human_readable(5368709120))  # Should return "5.00 GB"

# test cases
import pytest
from your_module import bytes_to_human_readable  # Replace 'your_module' with the actual module name

class TestBytesToHumanReadable:
    """Test cases for bytes_to_human_readable function."""

    @pytest.mark.parametrize("input_byte, expected_output", [
        (1023, "1023 B"),
        (2048, "2.00 KB"),
        (2097152, "2.00 MB"),
        (5368709120, "5.00 GB"),
        (10995116277760, "10.00 TB"),
        (11258999068426240, "10.00 PB")
    ])
    def test_conversion(self, input_byte, expected_output):
        """Test the byte-to-human-readable conversion."""
        assert bytes_to_human_readable(input_byte) == expected_output

    def test_negative_bytes(self):
        """Test the behavior when negative bytes are passed."""
        with pytest.raises(ValueError):
            bytes_to_human_readable(-1)
```

## RemoteE
```python
import os
import paramiko

def manage_authorized_keys(servers: list, user_ids: list, private_key_path="~/.ssh/mykey_rsa", dry_run=False):
    """
    Edit authorized_keys files on multiple servers for multiple users.

    Args:
        servers (list): List of server IPs or hostnames.
        user_ids (list): List of user IDs.
        private_key_path (str, optional): Path to the private SSH key. Defaults to "~/.ssh/mykey_rsa".
        dry_run (bool, optional): If True, print the modified files instead of uploading them. Defaults to False.

    Raises:
        Exception: Various exceptions can be raised based on SSH/SFTP connection issues.
    """
    # Resolving tilde in the private key path
    private_key_path = os.path.expanduser(private_key_path)

    # Create an SSH key object from a private key file
    mykey = paramiko.RSAKey(filename=private_key_path)

    for server in servers:
        for user_id in user_ids:
            # Create an SSH client instance
            ssh_client = paramiko.SSHClient()
            ssh_client.set_missing_host_key_policy(paramiko.AutoAddPolicy())
            
            # Connect to the server
            ssh_client.connect(hostname=server, username=user_id, pkey=mykey)

            # Create an SFTP client instance connected to the SSH client
            sftp_client = ssh_client.open_sftp()

            # Define file paths
            remote_file_path = f"/home/{user_id}/.ssh/authorized_keys"
            local_file_path = f"authorized_keys_{server}_{user_id}"

            # Download the file
            sftp_client.get(remote_file_path, local_file_path)

            # Edit the file locally
            modified_lines = []
            with open(local_file_path, "r+") as file:
                lines = file.readlines()
                file.seek(0)
                file.truncate()
                for index, line in enumerate(lines, 1):
                    new_line = f'command="/home/{user_id}/bin/record_usage {index}" {line}'
                    modified_lines.append(new_line)
                    file.write(new_line)

            # If dry_run is True, print the modified content to the console
            if dry_run:
                print(f"Modified content for {user_id}@{server}:\n{''.join(modified_lines)}")
            else:
                # Upload the edited file back to its original location
                sftp_client.put(local_file_path, remote_file_path)

                # Upload the edited file to /tmp
                sftp_client.put(local_file_path, f"/tmp/authorized_keys_{user_id}")

            # Close SFTP and SSH connections
            sftp_client.close()
            ssh_client.close()
```

## IPFromDNS
```python
from typing import List, Dict
import socket

def get_ips_from_dns(dns_names: List[str]) -> Dict[str, str]:
    """
    Retrieve the IP addresses for a list of DNS names.

    This function takes a list of DNS names and returns a dictionary mapping each
    DNS name to its corresponding IP address. If the DNS name cannot be resolved,
    the IP address will be set to None.

    Args:
        dns_names (List[str]): List of DNS names to resolve.

    Returns:
        Dict[str, str]: Dictionary mapping DNS names to IP addresses.

    Raises:
        ValueError: If the input is not a list.
    """
    if not isinstance(dns_names, list):
        raise ValueError("Input must be a list")

    ip_dict = {}
    for dns_name in dns_names:
        try:
            ip_address = socket.gethostbyname(dns_name)
            ip_dict[dns_name] = ip_address
        except socket.gaierror:
            ip_dict[dns_name] = None

    return ip_dict


import pytest
from unittest.mock import patch
from your_module import get_ips_from_dns  # Replace with your actual import

class TestGetIpsFromDns:
    """Test cases for the get_ips_from_dns function."""

    @patch('socket.gethostbyname')
    def test_valid_dns(self, mock_gethostbyname):
        """Test with valid DNS names."""
        mock_gethostbyname.side_effect = ["8.8.8.8", "8.8.4.4"]
        result = get_ips_from_dns(["google.com", "yahoo.com"])
        assert set(result.keys()) == {"google.com", "yahoo.com"}
        assert all(ip is not None for ip in result.values())

    @patch('socket.gethostbyname')
    def test_invalid_dns(self, mock_gethostbyname):
        """Test with invalid DNS names."""
        mock_gethostbyname.side_effect = socket.gaierror
        result = get_ips_from_dns(["invalid.name", "another.invalid"])
        assert set(result.keys()) == {"invalid.name", "another.invalid"}
        assert all(ip is None for ip in result.values())

    @patch('socket.gethostbyname')
    def test_mixed_dns(self, mock_gethostbyname):
        """Test with a mix of valid and invalid DNS names."""
        mock_gethostbyname.side_effect = ["8.8.8.8", socket.gaierror]
        result = get_ips_from_dns(["google.com", "invalid.name"])
        assert set(result.keys()) == {"google.com", "invalid.name"}
        assert result["google.com"] is not None
        assert result["invalid.name"] is None

    def test_empty_list(self):
        """Test with an empty list."""
        result = get_ips_from_dns([])
        assert result == {}

    def test_invalid_input_type(self):
        """Test with invalid input type."""
        with pytest.raises(ValueError):
            get_ips_from_dns("not_a_list")
```

## EnsureFile
```python
from pathlib import Path
from lib.random_utils import random_string

def ensure_file_with_content(file_path: str, length: int = None) -> None:
    """Ensure a file exists, creating and populating it if necessary.
    
    This function checks if a file exists at the specified path. If the file does
    not exist, it creates the file. If a length is specified, it writes a random
    string of that length to the file.

    Args:
        file_path (str): The path to the file.
        length (int, optional): The length of random content to write to the file.
            Defaults to None.

    Raises:
        FileNotFoundError: If the directory of the specified file path does not exist.
        PermissionError: If the permission to read, write or create the file is denied.
        ValueError: If the length is negative.
    """
    path = Path(file_path)
    dir_path = path.parent

    # Check if directory exists
    if not dir_path.exists():
        raise FileNotFoundError(f"The directory {dir_path} does not exist.")

    try:
        # Check if file exists
        if not path.exists():
            with path.open('w') as file:
                if length is not None:
                    if length < 0:
                        raise ValueError("Length cannot be negative.")
                    content = random_string(length)
                    file.write(content)
    except PermissionError as pe:
        raise PermissionError(f"Permission denied: {pe}")
    except Exception as e:
        raise Exception(f"An error occurred: {e}")

# test cases

import pytest
from file_handler import ensure_file_with_content
from lib.random_utils import random_string
from pathlib import Path
import os

class TestEnsureFileWithContent:
    """Test cases for the ensure_file_with_content function."""

    @pytest.fixture
    def temp_file_path(self, tmp_path):
        return tmp_path / "temp_file.txt"
    
    def test_file_creation(self, temp_file_path):
        """Test file is created if it does not exist."""
        ensure_file_with_content(temp_file_path)
        assert temp_file_path.exists()

    def test_random_string_write(self, temp_file_path):
        """Test random string is written if length is provided."""
        length = 10
        ensure_file_with_content(temp_file_path, length)
        with temp_file_path.open() as file:
            content = file.read()
        assert len(content) == length

    def test_negative_length(self, temp_file_path):
        """Test ValueError is raised if length is negative."""
        with pytest.raises(ValueError):
            ensure_file_with_content(temp_file_path, -5)

    def test_directory_not_found(self):
        """Test FileNotFoundError is raised if directory does not exist."""
        non_existent_dir = "/non/existent/directory/file.txt"
        with pytest.raises(FileNotFoundError):
            ensure_file_with_content(non_existent_dir)

    def test_permission_error(self, temp_file_path):
        """Test PermissionError is raised if file is not writable."""
        # Create a read-only file
        temp_file_path.touch(mode=0o444)  # read-only permissions
        with pytest.raises(PermissionError):
            ensure_file_with_content(temp_file_path, 10)
        os.chmod(temp_file_path, 0o644)  # reset to writable for cleanup

```
## GetCidrs
```python
import socket
from ipaddress import ip_network
from typing import List, Union

def resolve_dns_to_ip(dns_name: str) -> str:
    """Resolve a DNS name to an IP address."""
    try:
        ip_address = socket.gethostbyname(dns_name)
        return ip_address
    except socket.gaierror as e:
        raise ValueError(f"Failed to resolve DNS name {dns_name}: {e}")

def get_cidr_blocks(dns_names: List[str]) -> List[str]:
    """Generate a list of the fewest CIDR /24 ranges for the given DNS names.
    
    Args:
        dns_names (List[str]): A list of DNS names.
        
    Returns:
        List[str]: A list of unique CIDR /24 blocks.
    """
    ip_addresses = [resolve_dns_to_ip(dns_name) for dns_name in dns_names]
    # Convert IP addresses to /24 CIDR blocks
    cidr_blocks = {ip_network(f"{ip_address}/24", strict=False) for ip_address in ip_addresses}
    # Convert CIDR block objects to strings and sort the list
    sorted_cidr_blocks = sorted(str(block) for block in cidr_blocks)
    return sorted_cidr_blocks

# Example usage:
dns_names = ["example.com", "example.org"]
cidr_blocks = get_cidr_blocks(dns_names)
print(cidr_blocks)

```
## TestLogging
```python
# conftest.py
import logging
import sys
import pytest

@pytest.fixture(scope='function', autouse=True)
def configure_logging(request):
    """Configure logging to write to stderr with a specified format and log levels.
    This fixture is automatically used by pytest for each test function.
    """
    logger = logging.getLogger()
    handler = logging.StreamHandler(sys.stderr)
    formatter = logging.Formatter('%(asctime)s - %(name)s - %(levelname)s - %(message)s')
    handler.setFormatter(formatter)
    logger.addHandler(handler)
    
    # Set log level to DEBUG for more verbose output
    logger.setLevel(logging.DEBUG)
    
    # Cleanup after the test function has run
    def remove_handler():
        logger.removeHandler(handler)
    request.addfinalizer(remove_handler)


# test_logging.py
import logging
import pytest

logger = logging.getLogger(__name__)

class TestLogging:
    """Test class to demonstrate logging setup and usage."""

    def test_debug(self):
        """Debug level logging test."""
        logger.debug('Debug level log message.')
        assert 1 + 1 == 2

    def test_info(self):
        """Info level logging test."""
        logger.info('Info level log message.')
        assert 1 + 1 == 2

    def test_error(self):
        """Error level logging test."""
        try:
            raise ValueError('An example error.')
        except ValueError as e:
            logger.error(f'Error level log message: {e}')
            assert isinstance(e, ValueError)

```
