


## remote_utils
```python
# file: remote_host_operations.py

import paramiko
from pathlib import Path
import logging
from typing import Union, List

# Configure logging
logging.basicConfig(level=logging.INFO, format="%(asctime)s - %(levelname)s - %(message)s")

class RemoteHostManager:
    def __init__(self, host: str, user: str, key: Union[str, bytes, Path]):
        """
        Initialize the RemoteHostManager with host, user, and key.

        Args:
            host (str): Remote host address.
            user (str): Remote user.
            key (Union[str, bytes, Path]): RSA private key, key file path, or key as bytes.
        """
        self.host = host
        self.user = user
        self.key = self._load_key(key)
        self.ssh_client = None
        self.sftp_client = None

    def _load_key(self, key: Union[str, bytes, Path]) -> paramiko.RSAKey:
        """Load the RSA key from the provided input."""
        try:
            if isinstance(key, bytes):
                return paramiko.RSAKey.from_private_key_file(io.BytesIO(key))
            elif isinstance(key, Path) or (isinstance(key, str) and Path(key).exists()):
                with open(key, 'r') as key_file:
                    return paramiko.RSAKey.from_private_key(key_file)
            elif isinstance(key, str):
                return paramiko.RSAKey.from_private_key(io.StringIO(key))
            else:
                raise ValueError("Invalid key format provided.")
        except Exception as e:
            logging.error(f"Failed to load RSA key: {e}")
            raise

    def connect(self):
        """Establish an SSH connection to the remote host."""
        try:
            self.ssh_client = paramiko.SSHClient()
            self.ssh_client.set_missing_host_key_policy(paramiko.AutoAddPolicy())
            self.ssh_client.connect(
                hostname=self.host,
                username=self.user,
                pkey=self.key
            )
            self.sftp_client = self.ssh_client.open_sftp()
            logging.info(f"Connected to {self.host} as {self.user}")
        except Exception as e:
            logging.error(f"Failed to connect to {self.host}: {e}")
            raise

    def disconnect(self):
        """Close the SSH and SFTP connections."""
        try:
            if self.sftp_client:
                self.sftp_client.close()
            if self.ssh_client:
                self.ssh_client.close()
            logging.info("Disconnected from remote host.")
        except Exception as e:
            logging.error(f"Failed to disconnect: {e}")

    def execute_command(self, command: str) -> str:
        """
        Execute a command on the remote host.

        Args:
            command (str): The command to execute.

        Returns:
            str: Output of the command.
        """
        try:
            stdin, stdout, stderr = self.ssh_client.exec_command(command)
            stdout_result = stdout.read().decode()
            stderr_result = stderr.read().decode()
            if stderr_result:
                logging.error(f"Command error: {stderr_result}")
            logging.info(f"Executed command: {command}")
            return stdout_result
        except Exception as e:
            logging.error(f"Failed to execute command '{command}': {e}")
            raise

    def transfer_file_to_remote(self, local_path: str, remote_path: str):
        """Transfer a file to the remote host."""
        try:
            self.sftp_client.put(local_path, remote_path)
            logging.info(f"Transferred {local_path} to {remote_path}")
        except Exception as e:
            logging.error(f"Failed to transfer file to remote: {e}")
            raise

    def transfer_file_from_remote(self, remote_path: str, local_path: str):
        """Transfer a file from the remote host."""
        try:
            self.sftp_client.get(remote_path, local_path)
            logging.info(f"Transferred {remote_path} to {local_path}")
        except Exception as e:
            logging.error(f"Failed to transfer file from remote: {e}")
            raise

    def batch_transfer_files(self, file_pairs: List[tuple], direction: str = "to_remote"):
        """
        Perform batch file transfers.

        Args:
            file_pairs (List[tuple]): List of tuples containing (local_path, remote_path).
            direction (str): Direction of transfer, either "to_remote" or "from_remote".
        """
        try:
            for local_path, remote_path in file_pairs:
                if direction == "to_remote":
                    self.transfer_file_to_remote(local_path, remote_path)
                elif direction == "from_remote":
                    self.transfer_file_from_remote(remote_path, local_path)
                else:
                    logging.error("Invalid direction specified for batch transfer.")
                    raise ValueError("Invalid direction specified for batch transfer.")
        except Exception as e:
            logging.error(f"Batch file transfer failed: {e}")
            raise

    def batch_execute_commands(self, commands: List[str]) -> List[str]:
        """
        Execute a batch of commands on the remote host.

        Args:
            commands (List[str]): List of commands to execute.

        Returns:
            List[str]: Outputs of the commands.
        """
        results = []
        try:
            for command in commands:
                results.append(self.execute_command(command))
            return results
        except Exception as e:
            logging.error(f"Batch command execution failed: {e}")
            raise

```

## RU Tests
```python
# file: test_remote_host_manager.py

import pytest
from unittest.mock import patch, MagicMock, call
from pathlib import Path
from remote_host_operations import RemoteHostManager
import logging

MOCK_HOST = "example.com"
MOCK_USER = "testuser"
MOCK_KEY = "fake_key_content"

@pytest.fixture
def mock_rsa_key():
    with patch("paramiko.RSAKey") as mock_key:
        yield mock_key

@pytest.fixture
def mock_ssh_client():
    with patch("paramiko.SSHClient") as mock_client:
        yield mock_client

@pytest.fixture
def mock_remote_host_manager(mock_rsa_key, mock_ssh_client):
    manager = RemoteHostManager(MOCK_HOST, MOCK_USER, MOCK_KEY)
    manager.ssh_client = MagicMock()
    manager.sftp_client = MagicMock()
    return manager

@pytest.fixture
def mock_logging():
    with patch("logging.info") as mock_info, patch("logging.error") as mock_error:
        yield mock_info, mock_error

class TestEdgeCases:
    def test_invalid_key_format(self, mock_rsa_key):
        with pytest.raises(ValueError, match="Invalid key format provided."):
            RemoteHostManager(MOCK_HOST, MOCK_USER, key=12345)

    def test_unreachable_host(self, mock_ssh_client, mock_remote_host_manager, mock_logging):
        mock_ssh_client.return_value.connect.side_effect = Exception("Host unreachable")
        with pytest.raises(Exception, match="Host unreachable"):
            mock_remote_host_manager.connect()

        _, mock_error = mock_logging
        mock_error.assert_called_with(f"Failed to connect to {MOCK_HOST}: Host unreachable")

    def test_permission_denied_on_command(self, mock_remote_host_manager, mock_logging):
        command = "restricted_command"
        mock_stdout = MagicMock()
        mock_stderr = MagicMock()
        mock_stderr.read.return_value = b"Permission denied"
        mock_remote_host_manager.ssh_client.exec_command.return_value = (None, mock_stdout, mock_stderr)

        result = mock_remote_host_manager.execute_command(command)

        assert result == ""
        _, mock_error = mock_logging
        mock_error.assert_called_with("Command error: Permission denied")

    def test_file_not_found_during_transfer(self, mock_remote_host_manager, mock_logging):
        mock_remote_host_manager.sftp_client.put.side_effect = FileNotFoundError("File not found")
        with pytest.raises(FileNotFoundError, match="File not found"):
            mock_remote_host_manager.transfer_file_to_remote("/nonexistent/local/file", "/remote/file")

        _, mock_error = mock_logging
        mock_error.assert_called_with("Failed to transfer file to remote: File not found")

    def test_batch_transfer_with_invalid_direction(self, mock_remote_host_manager, mock_logging):
        file_pairs = [("/local/file1", "/remote/file1")]
        with pytest.raises(ValueError, match="Invalid direction specified for batch transfer."):
            mock_remote_host_manager.batch_transfer_files(file_pairs, direction="invalid_direction")

        _, mock_error = mock_logging
        mock_error.assert_called_with("Invalid direction specified for batch transfer.")

class TestLogging:
    def test_successful_connection_logging(self, mock_remote_host_manager, mock_logging):
        mock_remote_host_manager.connect()
        mock_info, _ = mock_logging
        mock_info.assert_called_with(f"Connected to {MOCK_HOST} as {MOCK_USER}")

    def test_successful_disconnection_logging(self, mock_remote_host_manager, mock_logging):
        mock_remote_host_manager.disconnect()
        mock_info, _ = mock_logging
        mock_info.assert_called_with("Disconnected from remote host.")

    def test_command_execution_logging(self, mock_remote_host_manager, mock_logging):
        command = "ls"
        mock_stdout = MagicMock()
        mock_stdout.read.return_value = b"file1\nfile2\n"
        mock_stderr = MagicMock()
        mock_stderr.read.return_value = b""
        mock_remote_host_manager.ssh_client.exec_command.return_value = (None, mock_stdout, mock_stderr)

        mock_remote_host_manager.execute_command(command)

        mock_info, _ = mock_logging
        mock_info.assert_called_with(f"Executed command: {command}")

    def test_file_transfer_logging(self, mock_remote_host_manager, mock_logging):
        local_path = "/local/file"
        remote_path = "/remote/file"
        mock_remote_host_manager.transfer_file_to_remote(local_path, remote_path)

        mock_info, _ = mock_logging
        mock_info.assert_called_with(f"Transferred {local_path} to {remote_path}")

    def test_batch_command_execution_logging(self, mock_remote_host_manager, mock_logging):
        commands = ["ls", "pwd"]
        mock_stdout = MagicMock()
        mock_stdout.read.side_effect = [b"file1\nfile2\n", b"/home/testuser\n"]
        mock_stderr = MagicMock()
        mock_stderr.read.return_value = b""

        mock_remote_host_manager.ssh_client.exec_command.side_effect = [
            (None, mock_stdout, mock_stderr),
            (None, mock_stdout, mock_stderr),
        ]

        mock_remote_host_manager.batch_execute_commands(commands)

        mock_info, _ = mock_logging
        calls = [call("Executed command: ls"), call("Executed command: pwd")]
        mock_info.assert_has_calls(calls, any_order=True)

```