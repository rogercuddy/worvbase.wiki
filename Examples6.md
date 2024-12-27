[Simple Line Processor](#simpler-line-processor)  
[Line Processor with history](#line-processor-with-history-navigation)  
[Remote Utils deprecated](#remote_utils)  
[Is file modified after](#is-file-modified-after)


## Simpler Line Processor
```python
class LineProcessor:
    def __init__(self, lines):
        self.lines = lines
        self.stack = []

    def process_line(self):
        if self.lines:
            line = self.lines.pop(0)
            self.stack.append(line)
            return line
        else:
            return None

    def go_back(self, num_lines):
        for _ in range(num_lines):
            if self.stack:
                line = self.stack.pop()
                self.lines.insert(0, line)

    def reset(self):
        while self.stack:
            line = self.stack.pop()
            self.lines.insert(0, line)

# Example usage:
lines = ["Line 1", "Line 2", "Line 3", "Line 4", "Line 5"]
processor = LineProcessor(lines)

# Process lines
while True:
    line = processor.process_line()
    if line is None:
        break
    print(line)

    # Go back 2 lines
    if len(processor.stack) == 4:
        processor.go_back(2)
        print("Going back 2 lines...")

    # Reset the processor
    if len(processor.stack) == 2:
        processor.reset()
        print("Resetting the processor...")

```

## Line Processor with history navigation
```python
from typing import List, Optional, Iterator
from collections import deque
from dataclasses import dataclass

@dataclass
class LinePosition:
    """Represents a position in the line processing sequence.
    
    Attributes:
        line_number: The current line number (0-based)
        content: The content of the current line
    """
    line_number: int
    content: str

class LineProcessor:
    """A text line processor with history navigation capabilities.
    
    This processor maintains a history of processed lines and allows backwards
    navigation while processing. This is useful for scenarios where context
    from previous lines is needed, such as log analysis or text parsing where
    multi-line patterns need to be matched.
    
    Attributes:
        _lines: The complete list of lines to process
        _current_pos: Current position in the line sequence (0-based)
        _history: Deque containing the processing history
        _history_size: Maximum size of the history buffer
    """
    
    def __init__(self, lines: List[str], history_size: Optional[int] = None) -> None:
        """Initialize the LineProcessor.
        
        Args:
            lines: List of text lines to process
            history_size: Maximum number of historical lines to maintain.
                If None, will keep all history.
        
        Raises:
            ValueError: If history_size is negative
        """
        if history_size is not None and history_size < 0:
            raise ValueError("History size must be non-negative")
            
        self._lines = lines
        self._current_pos = -1  # Start before first line
        self._history_size = history_size
        self._history: deque[LinePosition] = deque(
            maxlen=history_size if history_size else None
        )

    def current_position(self) -> Optional[LinePosition]:
        """Get the current line position.
        
        Returns:
            LinePosition object if within valid lines, None if at start or end
        """
        if 0 <= self._current_pos < len(self._lines):
            return LinePosition(self._current_pos, self._lines[self._current_pos])
        return None

    def move_back(self, steps: int = 1) -> Optional[LinePosition]:
        """Move backwards in the processing history.
        
        Args:
            steps: Number of steps to move back
            
        Returns:
            New line position after moving back, or None if at start
            
        Raises:
            ValueError: If steps is negative
            ValueError: If attempting to move back more steps than available in history
        """
        if steps < 0:
            raise ValueError("Steps must be non-negative")
            
        if steps > len(self._history):
            raise ValueError(
                f"Cannot move back {steps} steps, only {len(self._history)} "
                "positions in history"
            )
            
        for _ in range(steps):
            if self._history:
                self._current_pos = self._history.pop().line_number - 1
                
        return self.next_line()

    def next_line(self) -> Optional[LinePosition]:
        """Move to and return the next line in the sequence.
        
        Returns:
            LinePosition object for the next line, or None if at end
        """
        self._current_pos += 1
        current = self.current_position()
        
        if current:
            self._history.append(current)
            
        return current

    def __iter__(self) -> Iterator[LinePosition]:
        """Create an iterator over the lines.
        
        Returns:
            Iterator yielding LinePosition objects
        """
        while True:
            current = self.next_line()
            if not current:
                break
            yield current


# Example usage
def process_text() -> None:
    """Example showing how to use the LineProcessor."""
    text = [
        "Line 1: Start of text",
        "Line 2: Some content",
        "Line 3: FLAG - Important",
        "Line 4: Related to flag",
        "Line 5: More content",
    ]
    
    processor = LineProcessor(text, history_size=10)
    
    # Normal iteration
    print("Normal processing:")
    for pos in processor:
        print(f"Processing {pos.line_number}: {pos.content}")
        
        # Example: When we see a flag, go back one line for context
        if "FLAG" in pos.content:
            print("\nFound flag, getting previous line context...")
            prev_pos = processor.move_back(1)
            if prev_pos:
                print(f"Previous line was: {prev_pos.content}")
                
            # Continue processing from the flag line
            print("Continuing from flag line...\n")
            

if __name__ == "__main__":
    process_text()

```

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

## Is file modified after
```python
from pathlib import Path
import datetime
import time

def is_file_modified_after_timestamp(file_path, comparison_timestamp):
    """
    Check if a file's modification time is later than a given timestamp using pathlib.
    
    Args:
    file_path (Path or str): Path to the file
    comparison_timestamp (float or datetime): Timestamp to compare against
    
    Returns:
    bool: True if file is modified after the timestamp, False otherwise
    """
    # Convert to Path object if it's not already one
    path = Path(file_path)
    
    # Get the file's modification time using Path method
    file_mtime = path.stat().st_mtime
    
    # If comparison_timestamp is a datetime, convert it to timestamp
    if isinstance(comparison_timestamp, datetime.datetime):
        comparison_timestamp = comparison_timestamp.timestamp()
    
    # Compare modification time with the timestamp
    return file_mtime > comparison_timestamp
```
## Test is modified after
```python
@pytest.fixture
def temp_file():
    """
    Fixture to create a temporary file for testing
    """
    with tempfile.NamedTemporaryFile(delete=False) as temp:
        temp.write(b"Test content")
        temp.flush()
        yield temp.name
    
    # Cleanup
    try:
        os.unlink(temp.name)
    except:
        pass

@pytest.fixture
def older_timestamp():
    """
    Fixture to provide a timestamp from the past
    """
    return time.time() - 3600  # 1 hour ago

@pytest.fixture
def future_timestamp():
    """
    Fixture to provide a timestamp in the future
    """
    return time.time() + 3600  # 1 hour from now

def test_file_modified_after_past_timestamp(temp_file, older_timestamp):
    """
    Test that the file is considered modified when comparing against an older timestamp
    """
    assert is_file_modified_after_timestamp(temp_file, older_timestamp) == True

def test_file_modified_after_future_timestamp(temp_file, future_timestamp):
    """
    Test that the file is not considered modified when comparing against a future timestamp
    """
    assert is_file_modified_after_timestamp(temp_file, future_timestamp) == False

@pytest.mark.parametrize("timestamp_type", [
    "float",
    "datetime",
])
def test_different_timestamp_types(temp_file, timestamp_type):
    """
    Test the function works with different timestamp input types
    """
    if timestamp_type == "float":
        comparison_timestamp = time.time() - 3600
    else:
        comparison_timestamp = datetime.datetime.now() - datetime.timedelta(hours=1)
    
    assert is_file_modified_after_timestamp(temp_file, comparison_timestamp) == True

def test_modification_after_creating_file(temp_file):
    """
    Test file modification by writing to the file after initial creation
    """
    # Get initial timestamp
    initial_timestamp = time.time() - 1
    
    # Modify the file
    with open(temp_file, 'a') as f:
        f.write("Additional content")
    
    # Check if modification time is updated
    assert is_file_modified_after_timestamp(temp_file, initial_timestamp) == True

def test_nonexistent_file():
    """
    Test behavior when file does not exist
    """
    with pytest.raises(FileNotFoundError):
        is_file_modified_after_timestamp("/path/to/nonexistent/file.txt", time.time())

@pytest.mark.parametrize("comparison_input", [
    time.time(),
    datetime.datetime.now(),
    1704067200,  # Specific timestamp
])
def test_various_comparison_inputs(temp_file, comparison_input):
    """
    Test the function with various types of comparison timestamps
    """
    # Ensure the test passes with different input types
    result = is_file_modified_after_timestamp(temp_file, comparison_input)
    assert isinstance(result, bool)

def test_precise_timestamp_comparison(temp_file):
    """
    Test precise timestamp comparison
    """
    # Create a timestamp just before file creation
    just_before_creation = time.time() - 0.1
    
    # Verify the file modification is detected
    assert is_file_modified_after_timestamp(temp_file, just_before_creation) == True

# Optional: Performance test (can be skipped)
def test_performance(temp_file, benchmark):
    """
    Optional benchmark to check function performance
    Requires pytest-benchmark to be installed
    """
    result = benchmark(is_file_modified_after_timestamp, temp_file, time.time() - 3600)
    assert result is True
```
