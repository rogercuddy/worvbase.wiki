[Convert Bytes](#convertbytes)  
[Edit remote akeys](#remotee)  
[IP from DNS](#ipfromdns)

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

