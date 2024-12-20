[More Paramiko Examples](#more-paramiko-examples)

## More Paramiko Examples
```python
"""
SSH Client Module for remote operations with retry capabilities.

This module provides a robust interface for SSH operations including:
- Remote command execution
- File transfers
- Script deployment and execution
- Automatic retry with exponential backoff
"""

import logging
from dataclasses import dataclass
from enum import Enum, auto
from io import StringIO, TextIOWrapper
from pathlib import Path
import time
from typing import List, Optional, Union, Callable, NamedTuple, TypeVar, Generic

from paramiko import (RSAKey, ECDSAKey, Ed25519Key, SSHException, PKey, SSHClient,
                      PasswordRequiredException, AutoAddPolicy)

# Type variables for generics
T = TypeVar('T')

# Constants
DEFAULT_RETRY_DELAY: float = 5.0  # Initial delay in seconds for retries
DEFAULT_BACKOFF_FACTOR: float = 2.0  # Exponential backoff factor
DEFAULT_TIMEOUT: int = 10  # Default connection timeout in seconds


class TransferDirection(Enum):
    """Enumeration for file transfer directions."""
    PULL = auto()
    PUSH = auto()


class CommandResult(NamedTuple):
    """Result of a command execution."""
    exit_status: int
    stdout: str
    stderr: str


@dataclass
class TransferResult:
    """Result of a file transfer operation."""
    file_size: int
    transfer_speed: float
    duration: float


class RetryableError(Exception):
    """Base class for errors that should trigger a retry."""


class PermanentError(Exception):
    """Base class for errors that should not trigger a retry."""


class SSHKeyError(PermanentError):
    """Error raised for SSH key-related issues."""


class SSHConnectionError(RetryableError):
    """Error raised for SSH connection issues."""


class CommandExecutionError(RetryableError):
    """Error raised for command execution failures."""


@dataclass
class RetryConfig:
    """Configuration for retry behavior."""
    max_attempts: int = 3
    initial_delay: float = DEFAULT_RETRY_DELAY
    backoff_factor: float = DEFAULT_BACKOFF_FACTOR

    def get_delay(self, attempt: int) -> float:
        """Calculate delay for a given attempt."""
        return self.initial_delay * (self.backoff_factor ** (attempt - 1))


class Result(Generic[T]):
    """
    A result type that can represent either success or failure.

    This is similar to Rust's Result type, providing a way to handle
    errors without raising exceptions for expected error conditions.
    """

    def __init__(self, value: Optional[T] = None, error: Optional[Exception] = None):
        self._value = value
        self._error = error

    @property
    def is_ok(self) -> bool:
        """Check if the result represents success."""
        return self._error is None

    @property
    def is_err(self) -> bool:
        """Check if the result represents failure."""
        return self._error is not None

    def unwrap(self) -> T:
        """Get the value if success, raise the error if failure."""
        if self._error:
            raise self._error
        return self._value

    def unwrap_or(self, default: T) -> T:
        """Get the value if success, return default if failure."""
        if self._error:
            return default
        return self._value

    @classmethod
    def ok(cls, value: T) -> 'Result[T]':
        """Create a success result."""
        return cls(value=value)

    @classmethod
    def err(cls, error: Exception) -> 'Result[T]':
        """Create a failure result."""
        return cls(error=error)


class SSHKeyManager:
    """Handles SSH key loading and validation."""

    @staticmethod
    def load_key(key: Union[str, bytes, Path]) -> Result[PKey]:
        """
        Load an SSH private key from various input types.

        Args:
            key: The SSH key as either a file path, string content, or bytes

        Returns:
            Result containing either the loaded key or an error
        """
        try:
            if isinstance(key, (str, Path)):
                key_path = Path(key)
                if key_path.is_file():
                    return SSHKeyManager._load_from_file(key_path)
                return SSHKeyManager._load_from_string(str(key))
            elif isinstance(key, bytes):
                return SSHKeyManager._load_from_string(key.decode())
            else:
                return Result.err(SSHKeyError("Invalid key type"))
        except Exception as e:
            return Result.err(SSHKeyError(f"Failed to load key: {e}"))

    @staticmethod
    def _load_from_file(path: Path) -> Result[PKey]:
        """Load an SSH key from a file."""
        try:
            with open(path, 'r') as f:
                return SSHKeyManager._try_key_types(f)
        except Exception as e:
            return Result.err(SSHKeyError(f"Failed to read key file: {e}"))

    @staticmethod
    def _load_from_string(content: str) -> Result[PKey]:
        """Load an SSH key from a string."""
        try:
            with StringIO(content) as f:
                return SSHKeyManager._try_key_types(f)
        except Exception as e:
            return Result.err(SSHKeyError(f"Failed to load key from string: {e}"))

    @staticmethod
    def _try_key_types(key_file: Union[StringIO, TextIOWrapper]) -> Result[PKey]:
        """Try loading different types of SSH keys."""
        last_error = None
        key_types = (RSAKey, ECDSAKey, Ed25519Key)

        for key_class in key_types:
            try:
                key_file.seek(0)
                return Result.ok(key_class.from_private_key(key_file))
            except PasswordRequiredException as e:
                return Result.err(SSHKeyError("Encrypted keys are not supported"))
            except Exception as e:
                last_error = e

        return Result.err(SSHKeyError(
            f"Unsupported key type or corrupted key. Tried: {', '.join(k.__name__ for k in key_types)}"
        ))


class SSHClient:
    """
    A high-level SSH client for remote operations.

    This class provides a simplified interface for SSH operations with automatic
    retry capabilities and proper resource management.
    """

    def __init__(self, host: str, username: str, key: Union[str, bytes, Path],
                 retry_config: Optional[RetryConfig] = None,
                 timeout: int = DEFAULT_TIMEOUT):
        """
        Initialize the SSH client.

        Args:
            host: Remote host address
            username: SSH username
            key: SSH private key (path, string, or bytes)
            retry_config: Configuration for retry behavior
            timeout: Connection timeout in seconds
        """
        self.host = host
        self.username = username
        self.key_result = SSHKeyManager.load_key(key)
        if not self.key_result.is_ok:
            raise self.key_result.unwrap()

        self.timeout = timeout
        self.retry_config = retry_config or RetryConfig()
        self._client: Optional[SSHClient] = None

    def __enter__(self) -> 'SSHClient':
        """Context manager entry."""
        self.connect()
        return self

    def __exit__(self, exc_type, exc_val, exc_tb):
        """Context manager exit."""
        self.close()

    def connect(self) -> None:
        """Establish the SSH connection."""
        if self._client is not None:
            return

        self._client = SSHClient()
        self._client.set_missing_host_key_policy(AutoAddPolicy())

        try:
            self._client.connect(
                hostname=self.host,
                username=self.username,
                pkey=self.key_result.unwrap(),
                timeout=self.timeout
            )
        except Exception as e:
            self.close()
            raise SSHConnectionError(f"Failed to connect: {e}")

    def close(self) -> None:
        """Close the SSH connection."""
        if self._client:
            self._client.close()
            self._client = None

    @property
    def is_connected(self) -> bool:
        """Check if the client is connected."""
        return self._client is not None and self._client.get_transport() is not None

    def _ensure_connected(self) -> None:
        """Ensure the client is connected."""
        if not self.is_connected:
            self.connect()

    def execute_command(self, command: str) -> CommandResult:
        """
        Execute a single command on the remote host.

        Args:
            command: The command to execute

        Returns:
            CommandResult containing exit status and output
        """
        self._ensure_connected()

        try:
            stdin, stdout, stderr = self._client.exec_command(command)
            exit_status = stdout.channel.recv_exit_status()
            return CommandResult(
                exit_status=exit_status,
                stdout=stdout.read().decode().strip(),
                stderr=stderr.read().decode().strip()
            )
        except Exception as e:
            raise CommandExecutionError(f"Command execution failed: {e}")

    def execute_commands(self, commands: List[str]) -> List[CommandResult]:
        """
        Execute multiple commands in sequence.

        Args:
            commands: List of commands to execute

        Returns:
            List of CommandResults
        """
        results = []
        for cmd in commands:
            result = self.execute_command(cmd)
            results.append(result)
            if result.exit_status != 0:
                break
        return results

    def transfer_file(self, local_path: Union[str, Path], remote_path: str,
                      direction: TransferDirection) -> TransferResult:
        """
        Transfer a file between local and remote hosts.

        Args:
            local_path: Path on the local system
            remote_path: Path on the remote system
            direction: Transfer direction (PULL or PUSH)

        Returns:
            TransferResult containing transfer statistics
        """
        local_path = Path(local_path)
        self._ensure_connected()

        try:
            with self._client.open_sftp() as sftp:
                start_time = time.time()

                if direction == TransferDirection.PULL:
                    sftp.get(remote_path, str(local_path))
                    file_size = sftp.stat(remote_path).st_size
                else:
                    sftp.put(str(local_path), remote_path)
                    file_size = local_path.stat().st_size

                duration = time.time() - start_time
                speed = file_size / duration if duration > 0 else 0

                return TransferResult(
                    file_size=file_size,
                    transfer_speed=speed,
                    duration=duration
                )
        except Exception as e:
            raise SSHException(f"File transfer failed: {e}")


# Configure logging
logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s - %(levelname)s - %(message)s",
    handlers=[logging.StreamHandler()]
)
logger = logging.getLogger(__name__)


def retry_operation(operation: Callable[[], T],
                    config: RetryConfig,
                    error_types: tuple = (RetryableError,)) -> T:
    """
    Retry an operation with exponential backoff.

    Args:
        operation: Callable to retry
        config: Retry configuration
        error_types: Tuple of exception types to retry on

    Returns:
        Result of the operation

    Raises:
        Exception if all retries fail
    """
    last_error = None

    for attempt in range(1, config.max_attempts + 1):
        try:
            return operation()
        except error_types as e:
            last_error = e
            if attempt < config.max_attempts:
                delay = config.get_delay(attempt)
                logger.warning(f"Attempt {attempt} failed: {e}. Retrying in {delay:.1f}s...")
                time.sleep(delay)
            else:
                logger.error(f"All {config.max_attempts} attempts failed")
                raise last_error from None
        except Exception as e:
            logger.error(f"Permanent error occurred: {e}")
            raise


def main():
    """Example usage of the SSH client."""
    # Example configuration
    config = {
        'host': 'example.com',
        'username': 'user',
        'key_path': '/path/to/key',
        'remote_path': '/remote/path/file.txt',
        'local_path': '/local/path/file.txt'
    }

    retry_config = RetryConfig(
        max_attempts=3,
        initial_delay=5.0,
        backoff_factor=2.0
    )

    try:
        with SSHClient(config['host'], config['username'], config['key_path'],
                       retry_config=retry_config) as ssh:
            # Execute a command
            result = ssh.execute_command('ls -la')
            print(f"Command output: {result.stdout}")

            # Transfer a file
            transfer_result = ssh.transfer_file(
                config['local_path'],
                config['remote_path'],
                TransferDirection.PUSH
            )
            print(f"Transferred {transfer_result.file_size} bytes "
                  f"in {transfer_result.duration:.1f}s")

    except Exception as e:
        logger.error(f"Operation failed: {e}")


if __name__ == '__main__':
    main()


```

## Example Usages
```python
# execute remote command
from pathlib import Path
from your_module import SSHClient, CommandExecutionError

HOST = "example.com"
USERNAME = "user"
KEY_PATH = Path("/path/to/private_key")

try:
    with SSHClient(host=HOST, username=USERNAME, key=KEY_PATH) as ssh:
        # Single Command Execution
        command_result = ssh.execute_command("uname -a")
        print("Command Output:", command_result.stdout)

        # Multiple Command Execution
        commands = ["uptime", "df -h", "whoami"]
        results = ssh.execute_commands(commands)
        for idx, result in enumerate(results):
            print(f"Command {idx + 1}:")
            print("STDOUT:", result.stdout)
            print("STDERR:", result.stderr)
            print("Exit Code:", result.exit_status)

except CommandExecutionError as e:
    print(f"Failed to execute commands: {e}")

except Exception as e:
    print(f"Unexpected error: {e}")

```

```python
# push file
from pathlib import Path
from your_module import SSHClient, TransferDirection

HOST = "example.com"
USERNAME = "user"
KEY_PATH = Path("/path/to/private_key")
LOCAL_FILE_PATH = Path("/local/path/to/file.txt")
REMOTE_FILE_PATH = "/remote/path/to/file.txt"

try:
    with SSHClient(host=HOST, username=USERNAME, key=KEY_PATH) as ssh:
        transfer_result = ssh.transfer_file(
            local_path=LOCAL_FILE_PATH,
            remote_path=REMOTE_FILE_PATH,
            direction=TransferDirection.PUSH
        )
        print(f"Uploaded {transfer_result.file_size} bytes in {transfer_result.duration:.2f}s")
        print(f"Transfer speed: {transfer_result.transfer_speed:.2f} bytes/sec")

except Exception as e:
    print(f"File upload failed: {e}")

```

```python
# pull file
from pathlib import Path
from your_module import SSHClient, TransferDirection

HOST = "example.com"
USERNAME = "user"
KEY_PATH = Path("/path/to/private_key")
REMOTE_FILE_PATH = "/remote/path/to/file.txt"
LOCAL_FILE_PATH = Path("/local/path/to/file.txt")

try:
    with SSHClient(host=HOST, username=USERNAME, key=KEY_PATH) as ssh:
        transfer_result = ssh.transfer_file(
            local_path=LOCAL_FILE_PATH,
            remote_path=REMOTE_FILE_PATH,
            direction=TransferDirection.PULL
        )
        print(f"Downloaded {transfer_result.file_size} bytes in {transfer_result.duration:.2f}s")
        print(f"Transfer speed: {transfer_result.transfer_speed:.2f} bytes/sec")

except Exception as e:
    print(f"File download failed: {e}")

```
```python
# multiples
from pathlib import Path
from your_module import SSHClient, TransferDirection, CommandExecutionError

HOST = "example.com"
USERNAME = "user"
PRIVATE_KEY = Path("/path/to/private_key")
REMOTE_FILE_TO_DOWNLOAD = "/remote/path/to/download.txt"
LOCAL_FILE_TO_DOWNLOAD = Path("/local/path/download.txt")
LOCAL_FILE_TO_UPLOAD = Path("/local/path/upload.txt")
REMOTE_FILE_TO_UPLOAD = "/remote/path/to/upload.txt"

try:
    with SSHClient(host=HOST, username=USERNAME, key=PRIVATE_KEY) as ssh:
        # Execute a command to ensure connectivity
        print("Checking connectivity...")
        command_result = ssh.execute_command("echo 'Hello from remote'")
        print("Command Output:", command_result.stdout)

        # Download a file
        download_result = ssh.transfer_file(
            local_path=LOCAL_FILE_TO_DOWNLOAD,
            remote_path=REMOTE_FILE_TO_DOWNLOAD,
            direction=TransferDirection.PULL
        )
        print(f"Downloaded {download_result.file_size} bytes in {download_result.duration:.2f}s")

        # Upload a file
        upload_result = ssh.transfer_file(
            local_path=LOCAL_FILE_TO_UPLOAD,
            remote_path=REMOTE_FILE_TO_UPLOAD,
            direction=TransferDirection.PUSH
        )
        print(f"Uploaded {upload_result.file_size} bytes in {upload_result.duration:.2f}s")

except CommandExecutionError as e:
    print(f"Command execution failed: {e}")

except Exception as ex:
    print(f"Operation failed: {ex}")

```
