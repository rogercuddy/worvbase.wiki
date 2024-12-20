[OK Python Header](#ok-python-header)  
[Examination Code](#examination-code)  
[Equalizer script](#equalizer-script)  
[Paramiko Examples](#paramiko-examples)


## OK Python Header
```python
# library type file,pe
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""
Library Name: My Python Library
Description: Brief description of what the library does.

Author: Your Name
Email: your.email@example.com
Date Created: YYYY-MM-DD
Last Modified: YYYY-MM-DD
Version: 1.0.0

Change Log:
    YYYY-MM-DD - Version 1.0.0 - Initial release.
    YYYY-MM-DD - Version 1.1.0 - Added new class X.
    YYYY-MM-DD - Version 1.2.0 - Improved function Y.

To-Do:
    - Implement class Z.
    - Optimize performance of method A.
    - Add unit tests for function B.

Usage:
    import my_library


"""

# Import necessary modules
import sys
import os

# Define your classes and functions here

class MyClass:
    """
    Description of MyClass.
    """
    def __init__(self):
        pass

    def my_method(self):
        """
        Description of my_method.
        """
        pass

def my_function():
    """
    Description of my_function.
    """
    pass

# End of library code


# Program type file
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""
Program Name: My Python Program
Description: Brief description of what the program does.

Author: Your Name
Email: your.email@example.com
Date Created: YYYY-MM-DD
Last Modified: YYYY-MM-DD
Version: 1.0.0

Change Log:
    YYYY-MM-DD - Version 1.0.0 - Initial release.
    YYYY-MM-DD - Version 1.1.0 - Added new feature X.
    YYYY-MM-DD - Version 1.2.0 - Fixed bug Y.

To-Do:
    - Implement feature Z.
    - Optimize performance of function A.
    - Add unit tests for module B.

Usage:
    python my_program.py [options]

License:
    This program is licensed under the MIT License.
"""

import sys
import os

# Your program code starts here

def main():
    # Main function code
    pass

if __name__ == "__main__":
    main()

```

## Examination Code
```python
import subprocess
import json
import paramiko
from collections import defaultdict

# Configuration
HOSTS = ['host1', 'host2', 'host3']
USER = 'default_user'
LOG_FILE = 'package_sync_log.txt'

# Function to retrieve installed pip packages on a remote host
def get_pip_packages(host):
    try:
        ssh = paramiko.SSHClient()
        ssh.set_missing_host_key_policy(paramiko.AutoAddPolicy())
        ssh.connect(hostname=host, username=USER)

        stdin, stdout, stderr = ssh.exec_command('pip list --format=json')
        output = stdout.read().decode()
        error = stderr.read().decode()
        
        ssh.close()

        if error:
            raise Exception(f"Error retrieving packages from {host}: {error}")

        return json.loads(output)

    except Exception as e:
        with open(LOG_FILE, 'a') as log:
            log.write(f"Failed to retrieve packages from {host}: {e}\n")
        return None

# Compare packages across hosts
def analyze_packages(host_packages):
    all_packages = defaultdict(set)
    package_versions = defaultdict(lambda: defaultdict(set))

    for host, packages in host_packages.items():
        if packages is None:
            continue
        for pkg in packages:
            name, version = pkg['name'], pkg['version']
            all_packages[name].add(host)
            package_versions[name][host] = version

    common_packages = {pkg for pkg, hosts in all_packages.items() if len(hosts) == len(HOSTS)}
    missing_packages = {pkg for pkg, hosts in all_packages.items() if len(hosts) < len(HOSTS)}

    return common_packages, missing_packages, package_versions

# Identify missing packages per host
def packages_to_install(missing_packages, package_versions):
    packages_to_sync = {}

    for pkg in missing_packages:
        highest_version = max(package_versions[pkg].values(), key=lambda v: tuple(map(int, v.split('.'))))
        for host in HOSTS:
            if pkg not in package_versions[pkg] or package_versions[pkg][host] != highest_version:
                packages_to_sync.setdefault(host, []).append((pkg, highest_version))

    return packages_to_sync

# Main execution
if __name__ == '__main__':
    host_packages = {}

    for host in HOSTS:
        host_packages[host] = get_pip_packages(host)

    common_packages, missing_packages, package_versions = analyze_packages(host_packages)
    packages_to_sync = packages_to_install(missing_packages, package_versions)

    # Print results
    print("Packages installed on all hosts:")
    print(sorted(common_packages))

    print("\nPackages not installed on all hosts:")
    print(sorted(missing_packages))

    print("\nPackages to be installed per host to synchronize:")
    for host, packages in packages_to_sync.items():
        print(f"{host}:")
        for pkg, version in packages:
            print(f"  {pkg}=={version}")

    # Log unreachable hosts or failures
    with open(LOG_FILE, 'a') as log:
        log.write("\nExecution complete.\n")

```

## Equalizer Script
```bash
#!/bin/bash

# Configuration
HOSTS=("host1" "host2" "host3")
USER="default_user"
SYNC_FILE="packages_to_sync.json"
LOG_FILE="sync_log.txt"

# Function to install packages on a remote host
install_packages() {
    local host=$1
    local package_list=$2

    echo "Connecting to $host to install packages..." | tee -a "$LOG_FILE"

    ssh "$USER@$host" <<EOF
    pip install $package_list
EOF

    if [ $? -ne 0 ]; then
        echo "Failed to install packages on $host" | tee -a "$LOG_FILE"
    else
        echo "Successfully installed packages on $host" | tee -a "$LOG_FILE"
    fi
}

# Main execution
if [ ! -f "$SYNC_FILE" ]; then
    echo "Sync file $SYNC_FILE not found. Please generate it with the Python script." | tee -a "$LOG_FILE"
    exit 1
fi

# Read sync data from file
while read -r line; do
    host=$(echo "$line" | jq -r '.host')
    packages=$(echo "$line" | jq -r '.packages | join(" ")')

    if [ -n "$packages" ]; then
        install_packages "$host" "$packages"
    fi

done < <(jq -c '.[]' "$SYNC_FILE")

echo "Package synchronization complete." | tee -a "$LOG_FILE"

```

## Paramiko Examples
```python
import paramiko
import logging
from io import StringIO
import os
import time
from typing import List, Tuple, Union, Optional, Callable
from paramiko import RSAKey, ECDSAKey, Ed25519Key
from paramiko.ssh_exception import SSHException
import socket
import sys
from concurrent.futures import ThreadPoolExecutor, as_completed

# Constants
DEFAULT_RETRY_DELAY = 5
DEFAULT_BACKOFF_FACTOR = 2.0

# Configure logging
logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s - %(levelname)s - %(message)s",
    handlers=[logging.StreamHandler(sys.stdout)],
)
logger = logging.getLogger(__name__)

SSHKeyType = Union[str, bytes]


def load_ssh_key(key: SSHKeyType) -> paramiko.PKey:
    """
    Load an SSH private key from a file path, string, or bytes.

    :param key: SSH private key as a file path, string, or bytes.
    :return: Paramiko PKey object.
    :raises ValueError: If the key type is invalid or unsupported.
    :raises SSHException: If the key is encrypted or corrupted.
    """
    if isinstance(key, str):
        if os.path.isfile(key):
            logger.debug("Key is a file path. Reading key from file.")
            with open(key, "r") as key_file:
                return paramiko.RSAKey.from_private_key(key_file)
        logger.debug("Key is a string. Treating as raw key.")
        key_buffer = StringIO(key)
    elif isinstance(key, bytes):
        logger.debug("Key is bytes. Decoding and treating as raw key.")
        key_buffer = StringIO(key.decode())
    else:
        raise ValueError("Invalid key type. Must be file path, string, or bytes.")

    # Attempt to load different key types
    for key_class in (RSAKey, ECDSAKey, Ed25519Key):
        try:
            return key_class.from_private_key(key_buffer)
        except paramiko.PasswordRequiredException:
            logger.error("Encrypted key is not supported in this implementation.")
            raise
        except paramiko.SSHException:
            key_buffer.seek(0)  # Reset the buffer and try the next key type

    raise ValueError("Unsupported key type or corrupted key.")


def establish_ssh_connection(user: str, host: str, key: SSHKeyType, timeout: int = 10) -> paramiko.SSHClient:
    """
    Establish an SSH connection using Paramiko.

    :param user: Username for the remote host.
    :param host: Hostname or IP address of the remote host.
    :param key: SSH private key as a file path, string, or bytes.
    :param timeout: Connection timeout in seconds.
    :return: Established SSHClient object.
    :raises SSHException, socket.error: If the connection fails.
    """
    try:
        pkey = load_ssh_key(key)
        logger.debug(f"Connecting to {host} as {user}.")
        ssh = paramiko.SSHClient()
        ssh.set_missing_host_key_policy(paramiko.AutoAddPolicy())
        ssh.connect(hostname=host, username=user, pkey=pkey, timeout=timeout)
        logger.debug("SSH connection established.")
        return ssh
    except (SSHException, socket.error) as e:
        logger.error(f"SSH connection failed: {e}")
        raise


def transfer_file_with_sftp(
        ssh: paramiko.SSHClient, local_path: str, remote_path: str, direction: str = "pull"
) -> Tuple[int, float]:
    """
    Transfer a file using SFTP.

    :param ssh: Established SSHClient object.
    :param local_path: Local file path.
    :param remote_path: Remote file path.
    :param direction: "pull" to download, "push" to upload.
    :return: Tuple containing file size and transfer speed (bytes/sec).
    :raises FileNotFoundError, SSHException: If transfer fails.
    """
    try:
        with ssh.open_sftp() as sftp:
            logger.debug(f"SFTP session started for {direction}.")
            start_time = time.time()
            if direction == "pull":
                sftp.get(remote_path, local_path)
            elif direction == "push":
                sftp.put(local_path, remote_path)
            else:
                raise ValueError("Invalid direction. Use 'pull' or 'push'.")
            end_time = time.time()

        file_size = os.path.getsize(local_path if direction == "pull" else local_path)
        elapsed_time = end_time - start_time
        speed = file_size / elapsed_time if elapsed_time > 0 else 0
        logger.debug(
            f"Transfer completed. Size: {file_size} bytes, Time: {elapsed_time:.2f} sec, Speed: {speed:.2f} bytes/sec."
        )
        return file_size, speed

    except FileNotFoundError as e:
        logger.error(f"File not found: {e}")
        raise
    except SSHException as e:
        logger.error(f"SFTP error: {e}")
        raise


def retry_with_backoff(
        action: Callable[[], None], retries: int = 3, backoff_factor: float = DEFAULT_BACKOFF_FACTOR
) -> None:
    """
    Retry an action with exponential backoff.

    :param action: A callable representing the action to retry.
    :param retries: Number of retry attempts.
    :param backoff_factor: Multiplier for exponential backoff.
    :raises Exception: Re-raises the last exception if all retries fail.
    """
    for attempt in range(1, retries + 1):
        try:
            action()
            return
        except Exception as e:
            logger.error(f"Attempt {attempt} failed: {e}")
            if attempt < retries:
                sleep_time = DEFAULT_RETRY_DELAY * (backoff_factor ** (attempt - 1))
                logger.info(f"Retrying in {sleep_time} seconds...")
                time.sleep(sleep_time)
            else:
                logger.critical("All retries failed. Critical error.")
                raise


def validate_paths(local_path: str, remote_path: str, direction: str) -> None:
    """
    Validate local and remote paths.

    :param local_path: Path on the local machine.
    :param remote_path: Path on the remote machine.
    :param direction: "pull" or "push".
    :raises ValueError, FileNotFoundError: If validations fail.
    """
    if not local_path or not remote_path:
        raise ValueError("Local and remote paths must be provided.")
    if direction not in ("pull", "push"):
        raise ValueError("Direction must be either 'pull' or 'push'.")
    if direction == "pull":
        local_dir = os.path.dirname(local_path)
        if local_dir and not os.path.isdir(local_dir):
            raise FileNotFoundError(f"Local directory does not exist: {local_dir}")
    elif direction == "push":
        if not os.path.isfile(local_path):
            raise FileNotFoundError(f"Local file does not exist: {local_path}")


def pull_file_from_remote(user: str, host: str, key: SSHKeyType, remote_path: str, local_path: str) -> None:
    """
    Pull a file from a remote host using SSH.

    :param user: Username for the remote host.
    :param host: Hostname or IP address of the remote host.
    :param key: SSH private key as a file path, string, or bytes.
    :param remote_path: Path to the file on the remote host.
    :param local_path: Path to save the file locally.
    :raises Exception: If all retry attempts fail.
    """

    def action():
        validate_paths(local_path, remote_path, direction="pull")
        with establish_ssh_connection(user, host, key) as ssh:
            file_size, speed = transfer_file_with_sftp(ssh, local_path, remote_path, direction="pull")
            logger.info(
                f"File pulled successfully to {local_path}. "
                f"Size: {file_size} bytes, Speed: {speed:.2f} bytes/sec."
            )

    retry_with_backoff(action)


def push_file_to_remote(user: str, host: str, key: SSHKeyType, local_path: str, remote_path: str) -> None:
    """
    Push a file to a remote host using SSH.

    :param user: Username for the remote host.
    :param host: Hostname or IP address of the remote host.
    :param key: SSH private key as a file path, string, or bytes.
    :param local_path: Path to the file locally.
    :param remote_path: Path to save the file on the remote host.
    :raises Exception: If all retry attempts fail.
    """

    def action():
        validate_paths(local_path, remote_path, direction="push")
        with establish_ssh_connection(user, host, key) as ssh:
            file_size, speed = transfer_file_with_sftp(ssh, local_path, remote_path, direction="push")
            logger.info(
                f"File pushed successfully to {remote_path}. "
                f"Size: {file_size} bytes, Speed: {speed:.2f} bytes/sec."
            )

    retry_with_backoff(action)


def batch_transfer(
        files: List[Tuple[str, str]],
        user: str,
        host: str,
        key: SSHKeyType,
        direction: str = "pull",
        retries: int = 3,
        backoff_factor: float = DEFAULT_BACKOFF_FACTOR
) -> None:
    """
    Perform batch file transfers.

    :param files: List of (local_path, remote_path) tuples.
    :param user: Username for the remote host.
    :param host: Hostname or IP address of the remote host.
    :param key: SSH private key as a file path, string, or bytes.
    :param direction: "pull" for pulling files, "push" for pushing files.
    :param retries: Number of retry attempts per file.
    :param backoff_factor: Multiplier for exponential backoff.
    :raises Exception: If batch transfer fails.
    """
    def action():
        with establish_ssh_connection(user, host, key) as ssh:
            for index, (local_path, remote_path) in enumerate(files, start=1):
                logger.info(f"Processing file {index} of {len(files)}.")
                try:
                    validate_paths(local_path, remote_path, direction=direction)
                    file_size, speed = transfer_file_with_sftp(ssh, local_path, remote_path, direction=direction)
                    action_str = "pulled" if direction == "pull" else "pushed"
                    logger.info(
                        f"File {action_str} successfully: {local_path if direction == 'pull' else remote_path}. "
                        f"Size: {file_size} bytes, Speed: {speed:.2f} bytes/sec."
                    )
                except Exception as e:
                    logger.error(f"Failed to transfer {local_path} <-> {remote_path}: {e}")
                    raise

    retry_with_backoff(action, retries=retries, backoff_factor=backoff_factor)


def batch_transfer_parallel(
        files: List[Tuple[str, str]],
        user: str,
        host: str,
        key: SSHKeyType,
        direction: str = "pull",
        retries: int = 3,
        backoff_factor: float = DEFAULT_BACKOFF_FACTOR,
        max_workers: int = 5
) -> None:
    """
    Perform batch file transfers in parallel.

    :param files: List of (local_path, remote_path) tuples.
    :param user: Username for the remote host.
    :param host: Hostname or IP address of the remote host.
    :param key: SSH private key as a file path, string, or bytes.
    :param direction: "pull" for pulling files, "push" for pushing files.
    :param retries: Number of retry attempts per file.
    :param backoff_factor: Multiplier for exponential backoff.
    :param max_workers: Maximum number of parallel threads.
    :raises Exception: If any file transfer fails after retries.
    """
    def transfer_single_file(local_path: str, remote_path: str) -> None:
        action = lambda: (
            pull_file_from_remote(user, host, key, remote_path, local_path)
            if direction == "pull"
            else push_file_to_remote(user, host, key, local_path, remote_path)
        )
        retry_with_backoff(action, retries=retries, backoff_factor=backoff_factor)

    with ThreadPoolExecutor(max_workers=max_workers) as executor:
        future_to_file = {
            executor.submit(transfer_single_file, local, remote): (local, remote)
            for local, remote in files
        }
        for future in as_completed(future_to_file):
            local, remote = future_to_file[future]
            try:
                future.result()
                logger.info(f"Successfully transferred: {local} <-> {remote}")
            except Exception as e:
                logger.error(f"Failed to transfer {local} <-> {remote}: {e}")
                # Depending on requirements, you might choose to continue or halt
                # For this example, we'll continue transferring other files
                continue


# Example usage
if __name__ == "__main__":
    remote_user = "username"
    remote_host = "example.com"
    private_key = "/path/to/private-key"  # Can also be a raw key string or bytes
    remote_file_path = "/path/to/remote/file.txt"
    local_file_path = "/path/to/local/file.txt"

    # Pull file example
    try:
        pull_file_from_remote(remote_user, remote_host, private_key, remote_file_path, local_file_path)
    except Exception as e:
        logger.error(f"Failed to pull file: {e}")

    # Push file example
    try:
        push_file_to_remote(remote_user, remote_host, private_key, local_file_path, remote_file_path)
    except Exception as e:
        logger.error(f"Failed to push file: {e}")

    # Batch transfer example
    files_to_transfer = [
        ("/path/to/local/file1.txt", "/path/to/remote/file1.txt"),
        ("/path/to/local/file2.txt", "/path/to/remote/file2.txt")
    ]
    try:
        batch_transfer(files_to_transfer, remote_user, remote_host, private_key, direction="pull")
    except Exception as e:
        logger.error(f"Failed to perform batch transfer: {e}")

    # Parallel batch transfer example
    try:
        batch_transfer_parallel(files_to_transfer, remote_user, remote_host, private_key, direction="push", max_workers=10)
    except Exception as e:
        logger.error(f"Failed to perform parallel batch transfer: {e}")


```
## Tests5
```python
# unit tests
# tests/test_file_transfer.py

import pytest
from unittest.mock import MagicMock, call
from io import StringIO
import paramiko
import socket

# Import the functions from your main module
from file_transfer import (
    load_ssh_key,
    establish_ssh_connection,
    transfer_file_with_sftp,
    retry_with_backoff,
    validate_paths,
    pull_file_from_remote,
    push_file_to_remote,
    batch_transfer,
    batch_transfer_parallel,
)

# ------------------------
# Fixtures
# ------------------------

@pytest.fixture
def mock_isfile(mocker):
    """Fixture to mock os.path.isfile."""
    return mocker.patch('file_transfer.os.path.isfile')

@pytest.fixture
def mock_isdir(mocker):
    """Fixture to mock os.path.isdir."""
    return mocker.patch('file_transfer.os.path.isdir')

@pytest.fixture
def mock_getsize(mocker):
    """Fixture to mock os.path.getsize."""
    return mocker.patch('file_transfer.os.path.getsize')

@pytest.fixture
def mock_open_file(mocker):
    """Fixture to mock the built-in open function."""
    return mocker.patch('builtins.open', mocker.mock_open(read_data="fake_rsa_key_data"))

@pytest.fixture
def mock_paramiko_rsa_from_private_key(mocker):
    """Fixture to mock paramiko.RSAKey.from_private_key."""
    return mocker.patch('paramiko.RSAKey.from_private_key')

@pytest.fixture
def mock_paramiko_ecdsa_from_private_key(mocker):
    """Fixture to mock paramiko.ECDSAKey.from_private_key."""
    return mocker.patch('paramiko.ECDSAKey.from_private_key')

@pytest.fixture
def mock_paramiko_ed25519_from_private_key(mocker):
    """Fixture to mock paramiko.Ed25519Key.from_private_key."""
    return mocker.patch('paramiko.Ed25519Key.from_private_key')

@pytest.fixture
def mock_paramiko_ssh_client_class(mocker):
    """Fixture to mock paramiko.SSHClient."""
    return mocker.patch('paramiko.SSHClient')

@pytest.fixture
def mock_time_sleep(mocker):
    """Fixture to mock time.sleep."""
    return mocker.patch('file_transfer.time.sleep', return_value=None)

@pytest.fixture
def mock_threadpool_executor(mocker):
    """Fixture to mock ThreadPoolExecutor."""
    return mocker.patch('file_transfer.ThreadPoolExecutor')

# ------------------------
# Test Classes
# ------------------------

class TestLoadSSHKey:
    """Test suite for the load_ssh_key function."""

    @pytest.mark.parametrize("key_input, is_file, expected_calls", [
        ("/path/to/private-key", True, [call("/path/to/private-key", "r")]),
        ("fake_ecdsa_key_string", False, []),
        (b"fake_ed25519_key_bytes", False, []),
    ])
    def test_load_ssh_key_various_inputs(
        self, 
        mocker, 
        mock_isfile, 
        mock_paramiko_rsa_from_private_key, 
        mock_paramiko_ecdsa_from_private_key, 
        mock_paramiko_ed25519_from_private_key, 
        mock_open_file,
        key_input, 
        is_file, 
        expected_calls
    ):
        """
        Test loading SSH keys from various input types.

        Args:
            mocker: Pytest mocker fixture.
            mock_isfile: Mock for os.path.isfile.
            mock_paramiko_rsa_from_private_key: Mock for paramiko.RSAKey.from_private_key.
            mock_paramiko_ecdsa_from_private_key: Mock for paramiko.ECDSAKey.from_private_key.
            mock_paramiko_ed25519_from_private_key: Mock for paramiko.Ed25519Key.from_private_key.
            mock_open_file: Mock for the open function.
            key_input (str or bytes): The input key to be loaded.
            is_file (bool): Indicates if the key_input is a file path.
            expected_calls (list): Expected calls to the open function.
        """
        # Arrange
        mock_isfile.return_value = is_file

        if is_file:
            expected_pkey = MagicMock(spec=paramiko.PKey)
            mock_paramiko_rsa_from_private_key.return_value = expected_pkey
        elif isinstance(key_input, str):
            expected_pkey = MagicMock(spec=paramiko.PKey)
            mock_paramiko_ecdsa_from_private_key.return_value = expected_pkey
        elif isinstance(key_input, bytes):
            expected_pkey = MagicMock(spec=paramiko.PKey)
            mock_paramiko_ed25519_from_private_key.return_value = expected_pkey

        # Act
        pkey = load_ssh_key(key_input)

        # Assert
        mock_isfile.assert_called_with(key_input)
        if is_file:
            mock_open_file.assert_called_with(key_input, "r")
            mock_paramiko_rsa_from_private_key.assert_called()
            assert pkey == expected_pkey
        elif isinstance(key_input, str):
            mock_paramiko_ecdsa_from_private_key.assert_called()
            assert pkey == expected_pkey
        elif isinstance(key_input, bytes):
            mock_paramiko_ed25519_from_private_key.assert_called()
            assert pkey == expected_pkey

    def test_load_ssh_key_invalid_type(self):
        """
        Test that loading an SSH key with an invalid type raises a ValueError.
        """
        # Arrange
        key_input = 12345  # Invalid type

        # Act & Assert
        with pytest.raises(ValueError):
            load_ssh_key(key_input)

    def test_load_ssh_key_encrypted_key(
        self, 
        mocker, 
        mock_isfile, 
        mock_paramiko_rsa_from_private_key, 
        mock_open_file
    ):
        """
        Test that loading an encrypted SSH key raises a PasswordRequiredException.
        """
        # Arrange
        mock_isfile.return_value = True
        key_input = "/path/to/encrypted-private-key"
        mock_paramiko_rsa_from_private_key.side_effect = paramiko.PasswordRequiredException("Password required")

        # Act & Assert
        with pytest.raises(paramiko.PasswordRequiredException):
            load_ssh_key(key_input)


class TestEstablishSSHConnection:
    """Test suite for the establish_ssh_connection function."""

    def test_establish_ssh_connection_success(
        self, 
        mocker, 
        mock_load_ssh_key, 
        mock_paramiko_ssh_client_class
    ):
        """
        Test that establishing an SSH connection successfully returns an SSHClient object.

        Args:
            mocker: Pytest mocker fixture.
            mock_load_ssh_key: Mock for load_ssh_key.
            mock_paramiko_ssh_client_class: Mock for paramiko.SSHClient.
        """
        # Arrange
        user = "test_user"
        host = "test_host"
        key = "fake_key"
        mock_pkey = MagicMock(spec=paramiko.PKey)
        mock_load_ssh_key.return_value = mock_pkey

        mock_ssh_client = MagicMock(spec=paramiko.SSHClient)
        mock_paramiko_ssh_client_class.return_value = mock_ssh_client

        # Act
        ssh_client = establish_ssh_connection(user, host, key)

        # Assert
        mock_load_ssh_key.assert_called_with(key)
        mock_paramiko_ssh_client_class.assert_called_once()
        mock_ssh_client.set_missing_host_key_policy.assert_called_with(paramiko.AutoAddPolicy())
        mock_ssh_client.connect.assert_called_with(
            hostname=host,
            username=user,
            pkey=mock_pkey,
            timeout=10
        )
        assert ssh_client == mock_ssh_client

    def test_establish_ssh_connection_failure(
        self, 
        mocker, 
        mock_load_ssh_key, 
        mock_paramiko_ssh_client_class
    ):
        """
        Test that establishing an SSH connection raises an SSHException on failure.

        Args:
            mocker: Pytest mocker fixture.
            mock_load_ssh_key: Mock for load_ssh_key.
            mock_paramiko_ssh_client_class: Mock for paramiko.SSHClient.
        """
        # Arrange
        user = "test_user"
        host = "test_host"
        key = "fake_key"
        mock_pkey = MagicMock(spec=paramiko.PKey)
        mock_load_ssh_key.return_value = mock_pkey

        mock_ssh_client = MagicMock(spec=paramiko.SSHClient)
        mock_paramiko_ssh_client_class.return_value = mock_ssh_client
        mock_ssh_client.connect.side_effect = paramiko.SSHException("Connection failed")

        # Act & Assert
        with pytest.raises(paramiko.SSHException):
            establish_ssh_connection(user, host, key)

        mock_load_ssh_key.assert_called_with(key)
        mock_paramiko_ssh_client_class.assert_called_once()
        mock_ssh_client.set_missing_host_key_policy.assert_called_with(paramiko.AutoAddPolicy())
        mock_ssh_client.connect.assert_called_with(
            hostname=host,
            username=user,
            pkey=mock_pkey,
            timeout=10
        )

    def test_establish_ssh_connection_socket_error(
        self, 
        mocker, 
        mock_load_ssh_key, 
        mock_paramiko_ssh_client_class
    ):
        """
        Test that establishing an SSH connection raises a socket.error on network failure.

        Args:
            mocker: Pytest mocker fixture.
            mock_load_ssh_key: Mock for load_ssh_key.
            mock_paramiko_ssh_client_class: Mock for paramiko.SSHClient.
        """
        # Arrange
        user = "test_user"
        host = "test_host"
        key = "fake_key"
        mock_pkey = MagicMock(spec=paramiko.PKey)
        mock_load_ssh_key.return_value = mock_pkey

        mock_ssh_client = MagicMock(spec=paramiko.SSHClient)
        mock_paramiko_ssh_client_class.return_value = mock_ssh_client
        mock_ssh_client.connect.side_effect = socket.error("Socket error")

        # Act & Assert
        with pytest.raises(socket.error):
            establish_ssh_connection(user, host, key)

        mock_load_ssh_key.assert_called_with(key)
        mock_paramiko_ssh_client_class.assert_called_once()
        mock_ssh_client.set_missing_host_key_policy.assert_called_with(paramiko.AutoAddPolicy())
        mock_ssh_client.connect.assert_called_with(
            hostname=host,
            username=user,
            pkey=mock_pkey,
            timeout=10
        )


class TestTransferFileWithSFTP:
    """Test suite for the transfer_file_with_sftp function."""

    def test_transfer_file_with_sftp_pull_success(
        self, 
        mocker, 
        mock_getsize
    ):
        """
        Test successful file pulling using SFTP.

        Args:
            mocker: Pytest mocker fixture.
            mock_getsize: Mock for os.path.getsize.
        """
        # Arrange
        mock_getsize.return_value = 1024
        mock_sftp = MagicMock()
        mock_sftp.get.return_value = None
        mock_ssh = MagicMock()
        mock_ssh.open_sftp.return_value.__enter__.return_value = mock_sftp

        local_path = "/local/path/file.txt"
        remote_path = "/remote/path/file.txt"

        # Act
        file_size, speed = transfer_file_with_sftp(mock_ssh, local_path, remote_path, direction="pull")

        # Assert
        mock_ssh.open_sftp.assert_called_once()
        mock_sftp.get.assert_called_with(remote_path, local_path)
        mock_getsize.assert_called_with(local_path)
        assert file_size == 1024
        assert speed > 0

    def test_transfer_file_with_sftp_push_success(
        self, 
        mocker, 
        mock_getsize
    ):
        """
        Test successful file pushing using SFTP.

        Args:
            mocker: Pytest mocker fixture.
            mock_getsize: Mock for os.path.getsize.
        """
        # Arrange
        mock_getsize.return_value = 2048
        mock_sftp = MagicMock()
        mock_sftp.put.return_value = None
        mock_ssh = MagicMock()
        mock_ssh.open_sftp.return_value.__enter__.return_value = mock_sftp

        local_path = "/local/path/file.txt"
        remote_path = "/remote/path/file.txt"

        # Act
        file_size, speed = transfer_file_with_sftp(mock_ssh, local_path, remote_path, direction="push")

        # Assert
        mock_ssh.open_sftp.assert_called_once()
        mock_sftp.put.assert_called_with(local_path, remote_path)
        mock_getsize.assert_called_with(local_path)
        assert file_size == 2048
        assert speed > 0

    def test_transfer_file_with_sftp_invalid_direction(
        self, 
        mocker, 
        mock_getsize
    ):
        """
        Test that an invalid transfer direction raises a ValueError.

        Args:
            mocker: Pytest mocker fixture.
            mock_getsize: Mock for os.path.getsize.
        """
        # Arrange
        mock_ssh = MagicMock()
        local_path = "/local/path/file.txt"
        remote_path = "/remote/path/file.txt"

        # Act & Assert
        with pytest.raises(ValueError):
            transfer_file_with_sftp(mock_ssh, local_path, remote_path, direction="invalid")

    def test_transfer_file_with_sftp_file_not_found(
        self, 
        mocker, 
        mock_getsize
    ):
        """
        Test that attempting to pull a nonexistent remote file raises a FileNotFoundError.

        Args:
            mocker: Pytest mocker fixture.
            mock_getsize: Mock for os.path.getsize.
        """
        # Arrange
        mock_sftp = MagicMock()
        mock_sftp.get.side_effect = FileNotFoundError("Remote file not found")
        mock_ssh = MagicMock()
        mock_ssh.open_sftp.return_value.__enter__.return_value = mock_sftp

        local_path = "/local/path/file.txt"
        remote_path = "/remote/path/file.txt"

        # Act & Assert
        with pytest.raises(FileNotFoundError):
            transfer_file_with_sftp(mock_ssh, local_path, remote_path, direction="pull")

        mock_sftp.get.assert_called_with(remote_path, local_path)

    def test_transfer_file_with_sftp_sftp_error(
        self, 
        mocker, 
        mock_getsize
    ):
        """
        Test that SFTP errors during file transfer raise an SSHException.

        Args:
            mocker: Pytest mocker fixture.
            mock_getsize: Mock for os.path.getsize.
        """
        # Arrange
        mock_sftp = MagicMock()
        mock_sftp.put.side_effect = paramiko.SSHException("SFTP error")
        mock_ssh = MagicMock()
        mock_ssh.open_sftp.return_value.__enter__.return_value = mock_sftp

        local_path = "/local/path/file.txt"
        remote_path = "/remote/path/file.txt"

        # Act & Assert
        with pytest.raises(paramiko.SSHException):
            transfer_file_with_sftp(mock_ssh, local_path, remote_path, direction="push")

        mock_sftp.put.assert_called_with(local_path, remote_path)


class TestRetryWithBackoff:
    """Test suite for the retry_with_backoff function."""

    def test_retry_with_backoff_success_first_try(
        self, 
        mocker, 
        mock_time_sleep
    ):
        """
        Test that the action succeeds on the first attempt without retries.

        Args:
            mocker: Pytest mocker fixture.
            mock_time_sleep: Mock for time.sleep.
        """
        # Arrange
        mock_action = MagicMock()

        # Act
        retry_with_backoff(mock_action, retries=3, backoff_factor=2)

        # Assert
        mock_action.assert_called_once()
        mock_time_sleep.assert_not_called()

    def test_retry_with_backoff_success_after_retries(
        self, 
        mocker, 
        mock_time_sleep
    ):
        """
        Test that the action succeeds after initial failed attempts.

        Args:
            mocker: Pytest mocker fixture.
            mock_time_sleep: Mock for time.sleep.
        """
        # Arrange
        mock_action = MagicMock(side_effect=[Exception("Fail"), Exception("Fail"), None])

        # Act
        retry_with_backoff(mock_action, retries=3, backoff_factor=2)

        # Assert
        assert mock_action.call_count == 3
        expected_sleep_calls = [call(5 * (2 ** 0)), call(5 * (2 ** 1))]
        mock_time_sleep.assert_has_calls(expected_sleep_calls)

    def test_retry_with_backoff_all_retries_fail(
        self, 
        mocker, 
        mock_time_sleep
    ):
        """
        Test that the action raises an exception after all retry attempts fail.

        Args:
            mocker: Pytest mocker fixture.
            mock_time_sleep: Mock for time.sleep.
        """
        # Arrange
        mock_action = MagicMock(side_effect=Exception("Fail all"))

        # Act & Assert
        with pytest.raises(Exception):
            retry_with_backoff(mock_action, retries=3, backoff_factor=2)

        assert mock_action.call_count == 3
        expected_sleep_calls = [call(5 * (2 ** 0)), call(5 * (2 ** 1))]
        mock_time_sleep.assert_has_calls(expected_sleep_calls)


class TestValidatePaths:
    """Test suite for the validate_paths function."""

    @pytest.mark.parametrize("direction, local_path, remote_path, is_valid", [
        ("pull", "/local/path/file.txt", "/remote/path/file.txt", True),
        ("push", "/local/path/file.txt", "/remote/path/file.txt", True),
    ])
    def test_validate_paths_valid(
        self, 
        mocker, 
        mock_isdir, 
        mock_isfile, 
        direction, 
        local_path, 
        remote_path, 
        is_valid
    ):
        """
        Test that validate_paths passes with valid inputs for both pull and push operations.

        Args:
            mocker: Pytest mocker fixture.
            mock_isdir: Mock for os.path.isdir.
            mock_isfile: Mock for os.path.isfile.
            direction (str): The direction of transfer, either "pull" or "push".
            local_path (str): The local file path.
            remote_path (str): The remote file path.
            is_valid (bool): Indicates if the paths are valid.
        """
        # Arrange
        if direction == "pull":
            mock_isdir.return_value = True
        elif direction == "push":
            mock_isfile.return_value = True

        # Act & Assert
        try:
            validate_paths(local_path, remote_path, direction)
        except Exception as e:
            pytest.fail(f"validate_paths raised an exception unexpectedly: {e}")

        if direction == "pull":
            mock_isdir.assert_called_with("/local/path")
        elif direction == "push":
            mock_isfile.assert_called_with(local_path)

    def test_validate_paths_invalid_direction(self):
        """
        Test that an invalid transfer direction raises a ValueError.

        Args:
            mocker: Pytest mocker fixture.
        """
        # Arrange
        local_path = "/local/path/file.txt"
        remote_path = "/remote/path/file.txt"
        direction = "invalid"

        # Act & Assert
        with pytest.raises(ValueError):
            validate_paths(local_path, remote_path, direction)

    def test_validate_paths_missing_paths(self):
        """
        Test that missing local and remote paths raise a ValueError.

        Args:
            mocker: Pytest mocker fixture.
        """
        # Arrange
        direction = "pull"

        # Act & Assert
        with pytest.raises(ValueError):
            validate_paths("", "", direction)

    def test_validate_paths_pull_nonexistent_directory(
        self, 
        mocker, 
        mock_isdir
    ):
        """
        Test that pulling a file to a nonexistent local directory raises a FileNotFoundError.

        Args:
            mocker: Pytest mocker fixture.
            mock_isdir: Mock for os.path.isdir.
        """
        # Arrange
        mock_isdir.return_value = False
        local_path = "/nonexistent/path/file.txt"
        remote_path = "/remote/path/file.txt"
        direction = "pull"

        # Act & Assert
        with pytest.raises(FileNotFoundError):
            validate_paths(local_path, remote_path, direction)

        mock_isdir.assert_called_with("/nonexistent/path")

    def test_validate_paths_push_nonexistent_file(
        self, 
        mocker, 
        mock_isfile
    ):
        """
        Test that pushing a nonexistent local file raises a FileNotFoundError.

        Args:
            mocker: Pytest mocker fixture.
            mock_isfile: Mock for os.path.isfile.
        """
        # Arrange
        mock_isfile.return_value = False
        local_path = "/nonexistent/path/file.txt"
        remote_path = "/remote/path/file.txt"
        direction = "push"

        # Act & Assert
        with pytest.raises(FileNotFoundError):
            validate_paths(local_path, remote_path, direction)

        mock_isfile.assert_called_with(local_path)


class TestPullFileFromRemote:
    """Test suite for the pull_file_from_remote function."""

    def test_pull_file_from_remote_success(
        self, 
        mocker, 
        mock_retry_with_backoff, 
        mocker
    ):
        """
        Test that pulling a file successfully invokes the retry mechanism.

        Args:
            mocker: Pytest mocker fixture.
            mock_retry_with_backoff: Mock for retry_with_backoff.
        """
        # Arrange
        user = "test_user"
        host = "test_host"
        key = "fake_key"
        remote_path = "/remote/path/file.txt"
        local_path = "/local/path/file.txt"

        # Act
        pull_file_from_remote(user, host, key, remote_path, local_path)

        # Assert
        mock_retry_with_backoff.assert_called_once()
        action = mock_retry_with_backoff.call_args[0][0]
        assert callable(action)

    def test_pull_file_from_remote_failure(
        self, 
        mocker, 
        mock_retry_with_backoff
    ):
        """
        Test that pulling a file raises an exception when all retries fail.

        Args:
            mocker: Pytest mocker fixture.
            mock_retry_with_backoff: Mock for retry_with_backoff.
        """
        # Arrange
        user = "test_user"
        host = "test_host"
        key = "fake_key"
        remote_path = "/remote/path/file.txt"
        local_path = "/local/path/file.txt"
        mock_retry_with_backoff.side_effect = Exception("Retry failed")

        # Act & Assert
        with pytest.raises(Exception):
            pull_file_from_remote(user, host, key, remote_path, local_path)

        mock_retry_with_backoff.assert_called_once()


class TestPushFileToRemote:
    """Test suite for the push_file_to_remote function."""

    def test_push_file_to_remote_success(
        self, 
        mocker, 
        mock_retry_with_backoff
    ):
        """
        Test that pushing a file successfully invokes the retry mechanism.

        Args:
            mocker: Pytest mocker fixture.
            mock_retry_with_backoff: Mock for retry_with_backoff.
        """
        # Arrange
        user = "test_user"
        host = "test_host"
        key = "fake_key"
        local_path = "/local/path/file.txt"
        remote_path = "/remote/path/file.txt"

        # Act
        push_file_to_remote(user, host, key, local_path, remote_path)

        # Assert
        mock_retry_with_backoff.assert_called_once()
        action = mock_retry_with_backoff.call_args[0][0]
        assert callable(action)

    def test_push_file_to_remote_failure(
        self, 
        mocker, 
        mock_retry_with_backoff
    ):
        """
        Test that pushing a file raises an exception when all retries fail.

        Args:
            mocker: Pytest mocker fixture.
            mock_retry_with_backoff: Mock for retry_with_backoff.
        """
        # Arrange
        user = "test_user"
        host = "test_host"
        key = "fake_key"
        local_path = "/local/path/file.txt"
        remote_path = "/remote/path/file.txt"
        mock_retry_with_backoff.side_effect = Exception("Retry failed")

        # Act & Assert
        with pytest.raises(Exception):
            push_file_to_remote(user, host, key, local_path, remote_path)

        mock_retry_with_backoff.assert_called_once()


class TestBatchTransfer:
    """Test suite for the batch_transfer function."""

    def test_batch_transfer_success(
        self, 
        mocker, 
        mock_retry_with_backoff
    ):
        """
        Test that batch transfers successfully invoke the retry mechanism.

        Args:
            mocker: Pytest mocker fixture.
            mock_retry_with_backoff: Mock for retry_with_backoff.
        """
        # Arrange
        files = [
            ("/local/path/file1.txt", "/remote/path/file1.txt"),
            ("/local/path/file2.txt", "/remote/path/file2.txt")
        ]
        user = "test_user"
        host = "test_host"
        key = "fake_key"
        direction = "pull"

        # Act
        batch_transfer(files, user, host, key, direction=direction)

        # Assert
        mock_retry_with_backoff.assert_called_once()
        action = mock_retry_with_backoff.call_args[0][0]
        assert callable(action)

    def test_batch_transfer_failure(
        self, 
        mocker, 
        mock_retry_with_backoff
    ):
        """
        Test that batch transfers raise an exception when all retries fail.

        Args:
            mocker: Pytest mocker fixture.
            mock_retry_with_backoff: Mock for retry_with_backoff.
        """
        # Arrange
        files = [
            ("/local/path/file1.txt", "/remote/path/file1.txt"),
            ("/local/path/file2.txt", "/remote/path/file2.txt")
        ]
        user = "test_user"
        host = "test_host"
        key = "fake_key"
        direction = "push"
        mock_retry_with_backoff.side_effect = Exception("Batch transfer failed")

        # Act & Assert
        with pytest.raises(Exception):
            batch_transfer(files, user, host, key, direction=direction)

        mock_retry_with_backoff.assert_called_once()


class TestBatchTransferParallel:
    """Test suite for the batch_transfer_parallel function."""

    def test_batch_transfer_parallel_success(
        self, 
        mocker, 
        mock_retry_with_backoff, 
        mock_threadpool_executor
    ):
        """
        Test that parallel batch transfers successfully invoke the retry mechanism for each file.

        Args:
            mocker: Pytest mocker fixture.
            mock_retry_with_backoff: Mock for retry_with_backoff.
            mock_threadpool_executor: Mock for ThreadPoolExecutor.
        """
        # Arrange
        files = [
            ("/local/path/file1.txt", "/remote/path/file1.txt"),
            ("/local/path/file2.txt", "/remote/path/file2.txt")
        ]
        user = "test_user"
        host = "test_host"
        key = "fake_key"
        direction = "pull"
        max_workers = 2

        mock_executor = MagicMock()
        mock_threadpool_executor.return_value.__enter__.return_value = mock_executor
        mock_future = MagicMock()
        mock_executor.submit.return_value = mock_future
        mock_future.result.return_value = None

        # Act
        batch_transfer_parallel(files, user, host, key, direction=direction, max_workers=max_workers)

        # Assert
        mock_threadpool_executor.assert_called_with(max_workers=max_workers)
        assert mock_executor.submit.call_count == len(files)
        for local, remote in files:
            mock_executor.submit.assert_any_call(
                MagicMock(),  # The transfer_single_file callable
                local,
                remote
            )
        assert mock_future.result.call_count == len(files)

    def test_batch_transfer_parallel_partial_failure(
        self, 
        mocker, 
        mock_retry_with_backoff, 
        mock_threadpool_executor
    ):
        """
        Test that parallel batch transfers handle partial failures correctly.

        Args:
            mocker: Pytest mocker fixture.
            mock_retry_with_backoff: Mock for retry_with_backoff.
            mock_threadpool_executor: Mock for ThreadPoolExecutor.
        """
        # Arrange
        files = [
            ("/local/path/file1.txt", "/remote/path/file1.txt"),
            ("/local/path/file2.txt", "/remote/path/file2.txt")
        ]
        user = "test_user"
        host = "test_host"
        key = "fake_key"
        direction = "push"
        max_workers = 2

        mock_executor = MagicMock()
        mock_threadpool_executor.return_value.__enter__.return_value = mock_executor

        # Mock first future to succeed, second to fail
        mock_future1 = MagicMock()
        mock_future1.result.return_value = None
        mock_future2 = MagicMock()
        mock_future2.result.side_effect = Exception("Transfer failed")
        mock_executor.submit.side_effect = [mock_future1, mock_future2]

        # Act
        batch_transfer_parallel(files, user, host, key, direction=direction, max_workers=max_workers)

        # Assert
        mock_threadpool_executor.assert_called_with(max_workers=max_workers)
        assert mock_executor.submit.call_count == len(files)
        assert mock_future1.result.call_count == 1
        assert mock_future2.result.call_count == 1

```