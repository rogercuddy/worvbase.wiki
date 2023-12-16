[Execute CMD](#execcmd)  
[Execute CMD Tests](#exectest)  

## ExecCmd
```python
import subprocess
import logging

class CommandExecutionError(Exception):
    """ Custom exception for command execution errors. """
    def __init__(self, message, exit_code, stderr):
        super().__init__(message)
        self.exit_code = exit_code
        self.stderr = stderr

def execute_command(command, shell=False, raise_exception=True):
    """
    Execute a command in the shell and return its output, error, and exit code.

    Args:
        command (str or list): The command to execute.
        shell (bool): Whether to execute the command through the shell.
        raise_exception (bool): If True, raises an exception on command failure. Otherwise, suppresses it.

    Returns:
        tuple: A tuple containing the standard output, standard error, and exit code of the command.
    """
    if shell and isinstance(command, str):
        logging.warning("Executing a command in shell mode. Ensure your command is safe from injection attacks.")

    try:
        result = subprocess.run(command, stdout=subprocess.PIPE, stderr=subprocess.PIPE, text=True, shell=shell)
        result.check_returncode()
        return result.stdout, result.stderr, result.returncode
    except subprocess.CalledProcessError as e:
        if raise_exception:
            raise CommandExecutionError(f"Command failed with exit code {e.returncode}", e.returncode, e.stderr)
        else:
            return e.stdout, e.stderr, e.returncode

# Example usage
try:
    stdout, stderr, exit_code = execute_command(['ls', '-l'], shell=False, raise_exception=False)
    print(f"Output:\n{stdout}")
    if stderr:
        print(f"Errors:\n{stderr}")
    print(f"Exit Code: {exit_code}")
except CommandExecutionError as e:
    print(f"Error: {e}")
```

## ExecTest
```python
import pytest
from unittest.mock import patch, Mock
from your_module import execute_command, CommandExecutionError  # Replace 'your_module' with the name of your module

class TestExecuteCommand:
    """Test suite for the execute_command function."""

    @patch('your_module.subprocess.run')
    def test_successful_execution(self, mock_run):
        """Test successful command execution."""
        mock_run.return_value = Mock(stdout="test output", stderr="", returncode=0)
        stdout, stderr, exit_code = execute_command(['echo', 'hello'])
        assert stdout == "test output"
        assert stderr == ""
        assert exit_code == 0

    @patch('your_module.subprocess.run')
    def test_command_failure(self, mock_run):
        """Test command failure handling."""
        mock_run.return_value = Mock(stdout="", stderr="error", returncode=1)
        stdout, stderr, exit_code = execute_command(['false'], raise_exception=False)
        assert stderr == "error"
        assert exit_code == 1

    @patch('your_module.subprocess.run')
    def test_raise_exception_on_failure(self, mock_run):
        """Test raising an exception on command failure."""
        mock_run.side_effect = subprocess.CalledProcessError(1, ['false'], stderr="error")
        with pytest.raises(CommandExecutionError) as excinfo:
            execute_command(['false'])
        assert excinfo.value.exit_code == 1
        assert excinfo.value.stderr == "error"

    @patch('your_module.subprocess.run')
    def test_shell_parameter(self, mock_run):
        """Test the effect of the shell parameter."""
        execute_command("echo hello", shell=True)
        mock_run.assert_called_with("echo hello", stdout=subprocess.PIPE, stderr=subprocess.PIPE, text=True, shell=True)

    @patch('your_module.subprocess.run')
    def test_command_as_string(self, mock_run):
        """Test command input as a string."""
        execute_command("echo hello")
        mock_run.assert_called_with(["echo", "hello"], stdout=subprocess.PIPE, stderr=subprocess.PIPE, text=True, shell=False)

    @patch('your_module.subprocess.run')
    def test_command_as_list(self, mock_run):
        """Test command input as a list."""
        execute_command(["echo", "hello"])
        mock_run.assert_called_with(["echo", "hello"], stdout=subprocess.PIPE, stderr=subprocess.PIPE, text=True, shell=False)
```

