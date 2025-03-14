[Simple Line Processor](#simpler-line-processor)  
[Line Processor with history](#line-processor-with-history-navigation)  
[Remote Utils deprecated](#remote_utils)  
[Is file modified after](#is-file-modified-after)  
[Get unique temp path](#get-a-specific-tempdir)  
[Tests for unique temp path](#tests-for-specific-tempdir)  
[CSV Testing](#csv-testing)  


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

## Get a specific tempdir
```python
import os
import logging
from pathlib import Path
import tempfile
from typing import Optional, Union

# Configure logging
logging.basicConfig(
    level=logging.INFO, 
    format='%(asctime)s - %(name)s - %(levelname)s - %(message)s'
)
logger = logging.getLogger(__name__)

def get_unique_temp_path(
    name: str, 
    create_dir: bool = False, 
    base_dir: Optional[Union[str, Path]] = None
) -> str:
    """
    Generate a unique temporary path based on the given name.
    
    Args:
        name (str): Base name for the temporary path
        create_dir (bool, optional): Whether to create the directory. Defaults to False.
        base_dir (Optional[Union[str, Path]], optional): Base directory for temp path. 
                  Defaults to system temporary directory.
    
    Returns:
        str: Full path to a unique temporary directory
    
    Raises:
        ValueError: If name is empty or contains invalid path characters
        PermissionError: If there are insufficient permissions to create directory
        OSError: For other OS-related errors
    """
    # Validate input name
    if not name:
        raise ValueError("Name cannot be empty")
    
    # Validate name for path safety
    try:
        Path(name)
    except ValueError as e:
        raise ValueError(f"Invalid name for path: {e}")
    
    # Determine base directory
    try:
        if base_dir is None:
            base_temp_dir = Path(tempfile.gettempdir())
        else:
            base_temp_dir = Path(base_dir).resolve()
        
        # Ensure base directory exists
        if not base_temp_dir.exists():
            raise ValueError(f"Base directory does not exist: {base_temp_dir}")
        
        # Ensure base directory is writable
        if not os.access(base_temp_dir, os.W_OK):
            raise PermissionError(f"No write permission for directory: {base_temp_dir}")
    
    except (TypeError, ValueError) as e:
        logger.error(f"Error processing base directory: {e}")
        raise
    
    # Generate unique path
    counter: int = 0
    while True:
        try:
            # Create path with optional counter
            if counter == 0:
                full_path = base_temp_dir / name
            else:
                full_path = base_temp_dir / f"{name}_{counter}"
            
            # Check if path exists
            if not full_path.exists():
                # Optionally create directory
                if create_dir:
                    try:
                        full_path.mkdir(parents=True, exist_ok=False)
                        logger.info(f"Created directory: {full_path}")
                    except PermissionError:
                        logger.error(f"Permission denied when creating directory: {full_path}")
                        raise
                
                # Return as string
                return str(full_path)
            
            # Increment counter if path exists
            counter += 1
        
        except OSError as e:
            logger.error(f"OS error occurred: {e}")
            raise
        
        # Prevent infinite loop with reasonable limit
        if counter > 10000:
            raise RuntimeError(f"Could not generate unique path after {counter} attempts")

def main() -> None:
    """
    Demonstration of get_unique_temp_path function
    """
    try:
        # Standard system temp directory usage
        print("Standard temp dir path:")
        std_path = get_unique_temp_path("my_project")
        print(std_path)
        
        # Custom base directory
        custom_base_dir = "/tmp/custom_base"
        os.makedirs(custom_base_dir, exist_ok=True)
        
        print("\nCustom base directory path:")
        custom_path = get_unique_temp_path("my_project", base_dir=custom_base_dir)
        print(custom_path)
        
        # Create directory
        print("\nCreate directory:")
        created_path = get_unique_temp_path("my_project", create_dir=True)
        print(created_path)
        
    except Exception as e:
        logger.error(f"An error occurred: {e}", exc_info=True)

if __name__ == "__main__":
    main()

```
## Tests for specific tempdir
```python
import os
import tempfile
import pytest
from pathlib import Path
import logging

# Import the function to test
from your_module import get_unique_temp_path

class TestUniquePathGeneration:
    """
    Test suite for unique temporary path generation
    """
    
    @pytest.fixture
    def temp_base_dir(self, tmp_path):
        """
        Fixture to provide a temporary base directory for testing
        """
        return tmp_path

    def test_basic_path_generation(self, temp_base_dir):
        """
        Test basic path generation without directory creation
        """
        path = get_unique_temp_path("test_dir", base_dir=temp_base_dir)
        assert not Path(path).exists()
        assert Path(path).parent == temp_base_dir

    def test_path_creation_flag(self, temp_base_dir):
        """
        Test directory creation when flag is True
        """
        path = get_unique_temp_path("test_dir", create_dir=True, base_dir=temp_base_dir)
        assert Path(path).exists()
        assert Path(path).is_dir()

    def test_multiple_unique_paths(self, temp_base_dir):
        """
        Verify multiple calls generate unique paths
        """
        paths = [
            get_unique_temp_path("test_dir", base_dir=temp_base_dir) 
            for _ in range(5)
        ]
        
        # Ensure all paths are unique
        assert len(set(paths)) == 5

    @pytest.mark.parametrize("name", [
        "valid_dir",
        "snake_case_dir",
        "camelCaseDir",
        "dir-with-hyphen",
        "dir_with_underscore",
    ])
    def test_valid_directory_names(self, name, temp_base_dir):
        """
        Test various valid directory name formats
        """
        path = get_unique_temp_path(name, base_dir=temp_base_dir)
        assert name in str(path)

class TestErrorHandling:
    """
    Test suite for error handling scenarios
    """
    
    def test_empty_name_raises_error(self):
        """
        Verify empty name raises ValueError
        """
        with pytest.raises(ValueError, match="Name cannot be empty"):
            get_unique_temp_path("")

    @pytest.mark.parametrize("invalid_name", [
        "/absolute/path",
        "../relative/path",
        "path/with/slashes",
        r"windows\path"
    ])
    def test_invalid_path_names(self, invalid_name):
        """
        Test handling of invalid path names
        """
        with pytest.raises(ValueError, match="Invalid name for path"):
            get_unique_temp_path(invalid_name)

    def test_nonexistent_base_dir(self):
        """
        Test handling of nonexistent base directory
        """
        non_existent_dir = "/path/that/definitely/does/not/exist"
        with pytest.raises(ValueError, match="Base directory does not exist"):
            get_unique_temp_path("test_dir", base_dir=non_existent_dir)

class TestPermissionsAndAccessibility:
    """
    Test suite for permissions and directory accessibility
    """
    
    @pytest.fixture
    def readonly_dir(self, tmp_path):
        """
        Create a read-only directory
        """
        ro_dir = tmp_path / "readonly"
        ro_dir.mkdir()
        ro_dir.chmod(0o555)  # Read and execute permissions only
        return ro_dir

    def test_readonly_directory(self, readonly_dir):
        """
        Verify behavior with read-only directory
        """
        with pytest.raises(PermissionError):
            get_unique_temp_path("test_dir", create_dir=True, base_dir=readonly_dir)

class TestLoggingBehavior:
    """
    Test suite for logging behavior
    """
    
    def test_logging_on_directory_creation(self, caplog, temp_base_dir):
        """
        Verify logging occurs when directory is created
        """
        # Set logging level to capture INFO logs
        caplog.set_level(logging.INFO)
        
        path = get_unique_temp_path("test_dir", create_dir=True, base_dir=temp_base_dir)
        
        # Check log messages
        assert any("Created directory" in record.message for record in caplog.records)

class TestPerformanceAndEdgeCases:
    """
    Performance and edge case testing
    """
    
    def test_many_unique_paths(self, temp_base_dir, benchmark):
        """
        Benchmark path generation performance
        """
        def generate_paths():
            return get_unique_temp_path("performance_test", base_dir=temp_base_dir)
        
        result = benchmark(generate_paths)
        assert result is not None

    def test_extremely_long_name(self, temp_base_dir):
        """
        Test handling of very long directory names
        """
        long_name = "a" * 255  # Most filesystems have a max filename length
        path = get_unique_temp_path(long_name, base_dir=temp_base_dir)
        assert len(Path(path).name) <= 255

def test_system_temp_dir_default():
    """
    Test default behavior uses system temp directory
    """
    path = get_unique_temp_path("test_dir")
    system_temp = Path(tempfile.gettempdir())
    assert Path(path).parent == system_temp
```

## CSV Testing
1. Define Scope and Objectives
Primary Goal: Ensure that the loader correctly reads CSV files from diverse sources and reliably maps, converts, and loads the data into the database.
Key Aspects to Test:
File reading (handling different line endings, encodings, and delimiters)
Dynamic mapping generation based on the staging table schema
Data type conversion logic
Error handling and logging
Performance under various file sizes and conditions
2. Identify Test Cases and Variations
Construct a comprehensive test matrix that covers permutations across the following dimensions:

Line Endings:

Unix (LF), Windows (CRLF), and legacy systems (CR)
File Encodings:

UTF-8, ISO-8859-1 (Latin-1), CP1252, and potentially EBCDIC (for mainframe sources)
Delimiters/Separators:

Comma, Tab, Semicolon, and other possible characters
Data Variability:

Correct vs. malformed data (e.g., missing columns, extra columns, empty rows)
Special characters, quotes, and escape sequences
Schema and Mapping Considerations:

Ensure that CSV header names match the expected staging table columns
Verify that type conversion functions (e.g., string to int, string to date) are applied appropriately
3. Unit Testing
Objectives:
Isolate individual functions (parsing, mapping, conversion) and validate their behavior with controlled inputs.

CSV Parsing Function:

Create unit tests for reading files with different encodings, delimiters, and newline styles.
Assert that the parser extracts the correct headers and rows.
Mapping Generation:

Using a mock staging table schema, test that the mapping generator correctly determines the conversion function for each column.
Pseudo-code Example:
```python
def test_mapping_generator():
    # Define a mock staging table schema
    schema = {
        'col1': 'INTEGER',
        'col2': 'VARCHAR',
        'col3': 'DATE'
    }
    csv_header = ['col1', 'col2', 'col3']
    
    # Generate mapping based on the CSV header and schema
    mapping = generate_mapping(csv_header, schema)
    
    # Verify that each column has the correct conversion function
    assert mapping['col1'] == int
    assert mapping['col2'] == str
    assert mapping['col3'] == date_parse_function
```
4. Integration Testing
Objectives:
Test the end-to-end process from file reading to database insertion.

Simulate End-to-End Flow:

Prepare a suite of sample CSV files representing different sources (e.g., mainframe, Linux, Windows).
Execute the entire process (detect encoding, parse, map, convert, load).
After loading, query the database to verify that the data matches expected outcomes.
Database Schema Verification:

Confirm that the dynamically generated mapping aligns with the staging table’s column types.
Validate that the conversion logic has transformed the data correctly.
Pseudo-code Outline:
```python
def load_csv_to_db(file_path, schema):
    # Step 1: Detect file encoding and newline style.
    encoding = detect_encoding(file_path)
    newline = detect_newline(file_path)
    
    # Step 2: Read CSV file with the detected settings.
    csv_data = read_csv(file_path, encoding=encoding, newline=newline)
    
    # Step 3: Generate mapping based on the CSV headers and the staging table schema.
    mapping = generate_mapping(csv_data.headers, schema)
    
    # Step 4: Convert CSV rows using the mapping.
    converted_data = [apply_mapping(row, mapping) for row in csv_data.rows]
    
    # Step 5: Load the converted data into the database.
    load_data_to_database(converted_data)

```

5. Error and Exception Testing
Objectives:
Ensure the system gracefully handles unexpected conditions.

Malformed CSV Data:

Test how the loader deals with incomplete rows, extra delimiters, or rows with incorrect data types.
Conversion Errors:

Simulate cases where the conversion functions encounter invalid formats (e.g., non-numeric strings for an INTEGER column).
Verify that such errors are logged and that the process either skips the faulty row or stops with a clear error message.
Mapping Mismatches:

Create test cases where CSV headers do not match the staging table schema and validate that appropriate warnings or errors are raised.
6. Test Data Management
Sample CSV Files:
Develop a library of CSV files that include a variety of encodings, line endings, delimiters, and edge cases.
Automated Test Data Generation:
Consider creating scripts that can generate CSV files with randomized variations to simulate real-world scenarios.
7. Performance and Load Testing
Large File Processing:
Test the loader with very large CSV files to measure performance, memory usage, and processing time.
Scalability Tests:
Validate that the system can handle high volumes of files concurrently, especially in a production-like environment.
8. Automation and Continuous Integration
Testing Framework:
Use a testing framework such as pytest to automate the unit, integration, and performance tests.
CI Pipeline Integration:
Integrate your tests into your CI/CD pipeline to run them on each commit or build, ensuring ongoing reliability.
Environment Setup:
Automate database setup and teardown to ensure tests run in a controlled, isolated environment.
9. Documentation and Reporting
Test Cases Documentation:

Document each test case, including its objective, input conditions, expected outcomes, and any special setup.
Bug Tracking and Reporting:

Implement a system for tracking any issues found during testing and report them with detailed logs and test data references.
Result Summaries:

Generate reports that summarize test coverage, performance metrics, and error rates for continuous improvement.
