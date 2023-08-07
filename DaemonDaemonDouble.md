
```python
import schedule
import paramiko
import random

class HostDaemon(Daemon):
    def __init__(self, host_name, *args, **kwargs):
        super().__init__(*args, **kwargs)
        self.host_name = host_name
        self.other_hosts = [h for h in ["host1", "host2", "host3"] if h != self.host_name]

    def check_other_hosts(self):
        """
        Check other hosts to ensure the process is running, and restart if necessary.
        """
        # SSH credentials (you would typically load these from a secure location)
        ssh_user = "username"
        ssh_key_path = "/path/to/private_key.pem"
        
        for host in self.other_hosts:
            ssh_client = paramiko.SSHClient()
            ssh_client.load_system_host_keys()
            ssh_client.set_missing_host_key_policy(paramiko.AutoAddPolicy())
            
            try:
                # Connect to the host
                ssh_client.connect(host, username=ssh_user, key_filename=ssh_key_path)
                # Check if the process is running (replace with your specific command)
                _, stdout, _ = ssh_client.exec_command("pgrep -f your_process_name")
                if not stdout.read():
                    # Restart the process if not running (replace with your specific command)
                    ssh_client.exec_command("command_to_restart_process")
            except Exception as e:
                logging.error(f"Error connecting to {host}: {e}")
            finally:
                ssh_client.close()

    def every_minute(self):
        """
        Routine to be executed every minute.
        """
        # Your code here
        pass

    def every_5_minutes(self):
        """
        Routine to be executed every 5 minutes.
        """
        # Your code here
        pass

    def run(self):
        """
        Overrides the run method to include scheduled tasks.
        """
        # Schedule the routines
        schedule.every(3).minutes.do(self.check_other_hosts).tag("check_hosts")
        schedule.every(60).seconds.do(self.every_minute).tag("every_minute")
        schedule.every(5).minutes.do(self.every_5_minutes).tag("every_5_minutes")

        while True:
            # Wait for the next scheduled task
            schedule.run_pending()
            time.sleep(1)

# Example usage for host1
host_daemon = HostDaemon("host1", pidfile="/path/to/pidfile.pid")
host_daemon.start()

```

```python
import psutil

def is_process_running(process_name):
    """
    Check if a process with the given name is running.

    Args:
        process_name (str): The name of the process to check.

    Returns:
        bool: True if the process is running, False otherwise.
    """
    try:
        # Iterate over all running processes
        for process in psutil.process_iter(attrs=['name']):
            # Check if process name matches
            if process_name in process.info['name']:
                return True
        return False
    except Exception as e:
        logging.error(f"Error checking process: {e}")
        return False

# Example usage
if is_process_running('testprocess1'):
    print('Process is running')
else:
    print('Process is not running')

```


```python
import psutil
import pytest

# Assuming the function is_process_running is defined in a module named my_module
from my_module import is_process_running

class TestIsProcessRunning:
    """
    Test cases for the is_process_running function.
    """

    def test_process_running(self, monkeypatch):
        """
        Test case for when the process is running.
        """
        # Mocking the process_iter function to return a process named 'testprocess1'
        def mock_process_iter(attrs=None):
            class Process:
                info = {'name': 'testprocess1'}
            yield Process()
        
        monkeypatch.setattr(psutil, 'process_iter', mock_process_iter)
        
        assert is_process_running('testprocess1') == True

    def test_process_not_running(self, monkeypatch):
        """
        Test case for when the process is not running.
        """
        # Mocking the process_iter function to return a process with a different name
        def mock_process_iter(attrs=None):
            class Process:
                info = {'name': 'otherprocess'}
            yield Process()

        monkeypatch.setattr(psutil, 'process_iter', mock_process_iter)
        
        assert is_process_running('testprocess1') == False

    def test_empty_process_list(self, monkeypatch):
        """
        Test case for when no processes are running.
        """
        # Mocking the process_iter function to return an empty iterator
        def mock_process_iter(attrs=None):
            return iter([])

        monkeypatch.setattr(psutil, 'process_iter', mock_process_iter)
        
        assert is_process_running('testprocess1') == False

```

```python
class DummyDaemon(Daemon):
    """
    A Daemon subclass that sleeps for a specified duration when it's started.

    This class is intended to be used for testing the Daemon class.
    """

    def __init__(self, pidfile, sleep_duration=1, **kwargs):
        """
        Initialize the DummyDaemon object.

        Args:
            pidfile (str): The path to the file where the daemon process ID should be written.
            sleep_duration (float, optional): The duration (in seconds) that the daemon should sleep when it's started. Defaults to 1.
            **kwargs: Additional keyword arguments to pass to the Daemon constructor.
        """
        super().__init__(pidfile, **kwargs)
        self.sleep_duration = sleep_duration

    def run(self):
        """
        Sleep for the specified duration.

        This method is called when the daemon is started.
        """
        time.sleep(self.sleep_duration)
```

```python
import os
import sys
import signal
import time
import logging

class Daemon:
    """
    Base class for creating Unix daemon processes.

    The Daemon class encapsulates the common functionality needed to create,
    start, stop, and check the status of a Unix daemon process.
    """

    def __init__(self, pidfile, *, stdin='/dev/null', stdout='/dev/null', stderr='/dev/null'):
        """
        Initialize the Daemon object.

        Args:
            pidfile (str): The path to the file where the daemon process ID should be written.
            stdin (str, optional): The file to which the standard input stream should be redirected. Defaults to '/dev/null'.
            stdout (str, optional): The file to which the standard output stream should be redirected. Defaults to '/dev/null'.
            stderr (str, optional): The file to which the standard error stream should be redirected. Defaults to '/dev/null'.
        """
        self.pidfile = pidfile
        self.stdin = stdin
        self.stdout = stdout
        self.stderr = stderr

    def _fork(self):
        """
        Create a child process.

        Creates a child process using os.fork() and exits the parent process.

        Raises:
            RuntimeError: If the fork operation fails.
        """
        try:
            pid = os.fork()
            if pid > 0:
                # Exit from parent process
                sys.exit(0)
        except OSError as e:
            raise RuntimeError(f"Fork failed: {e}")

    def daemonize(self):
        """
        Turn the current process into a daemon.

        The process is first forked to create a child process and the parent process is exited.
        The child process becomes the leader of a new session and a new process group,
        and detaches from the terminal (becoming a daemon).
        The daemon redirects standard input, output, and error streams to the specified files.
        The process ID of the daemon is written to a file for later use.

        Raises:
            RuntimeError: If the fork operation fails or if the PID file cannot be written.
        """
        self._fork()

        # Change working directory
        os.chdir('/')
        # Change file mode mask
        os.umask(0)
        # Create a new session for the child process
        os.setsid()

        # Fork again to ensure the process is no longer a group leader
        self._fork()

        # Redirect standard file descriptors
        with open(self.stdin, 'r') as f:
            os.dup2(f.fileno(), sys.stdin.fileno())
        with open(self.stdout, 'a+') as f:
            os.dup2(f.fileno(), sys.stdout.fileno())
        with open(self.stderr, 'a+', 0) as f:
            os.dup2(f.fileno(), sys.stderr.fileno())

        # Write the daemon process ID to the PID file
        pid = str(os.getpid())
        try:
            with open(self.pidfile, 'w+') as f:
                f.write(f"{pid}\n")
        except Exception as e:
            raise RuntimeError(f"Failed to write PID file: {e}")

    def start(self):
        """
        Start the daemon process.

        If the daemon is already running (based on the PID file), a RuntimeError is raised.
        Otherwise, the current process is turned into a daemon and the run() method is called.

        Raises:
            RuntimeError: If the daemon is already running or if the daemonization process fails.
        """
        try:
            # Check if the daemon process is already running
            with open(self.pidfile, 'r') as f:
                pid = int(f.read().strip())
            os.kill(pid, 0)
            raise RuntimeError("Process already running")
        except FileNotFoundError:
            pass
        except ProcessLookupError:
            pass

        self.daemonize()
        self.run()

    def stop(self, remove_pidfile=True):
        """
        Stop the daemon process.

        The daemon process ID is read from the PID file and a SIGTERM signal is sent to the process.
        The method then waits until the process has terminated.
        If the remove_pidfile argument is True (the default), the PID file is removed.

        Raises:
            RuntimeError: If the daemon process is not running or if the PID file cannot be removed.
        """
        try:
            # Get the daemon process ID from the PID file
            with open(self.pidfile, 'r') as f:
                pid = int(f.read().strip())
            os.kill(pid, signal.SIGTERM)
            while True:
                os.kill(pid, 0)
                time.sleep(0.1)
        except FileNotFoundError:
            raise RuntimeError("Process not running")
        except ProcessLookupError:
            if remove_pidfile:
                try:
                    os.remove(self.pidfile)
                except FileNotFoundError:
                    pass
                except Exception as e:
                    raise RuntimeError(f"Failed to remove PID file: {e}")

    def restart(self):
        """
        Restart the daemon process.

        The daemon process is first stopped using the stop() method,
        and then started again using the start() method.

        Raises:
            RuntimeError: If the stop or start operations fail.
        """
        self.stop()
        self.start()

    def is_alive(self):
        """
        Check if the daemon process is running.

        The daemon process is considered running if its process ID can be read from the PID file
        and a signal can be sent to the process using os.kill() with a signal of 0.

        Returns:
            bool: True if the daemon process is running, False otherwise.
        """
        try:
            with open(self.pidfile, 'r') as f:
                pid = int(f.read().strip())
            os.kill(pid, 0)
            return True
        except (FileNotFoundError, ProcessLookupError):
            return False

    def run(self):
        """
        Method to be overridden in subclasses.

        This method should contain the main logic of the daemon and is called when the daemon is started.
        The method is called after the process has been daemonized.

        Raises:
            NotImplementedError: If the method is not overridden in a subclass.
        """
        raise NotImplementedError
```

```python
import pytest
import os
import signal
import time
from daemon import Daemon, DummyDaemon  # assuming your file is named daemon.py

class TestDaemon:
    """
    Test class for the Daemon base class.

    This class contains test methods that exercise the methods of the Daemon base class.
    It uses a DummyDaemon object, which is a subclass of Daemon that sleeps for a specified duration when it's started.
    """

    @pytest.fixture(scope="function")
    def pidfile(self, tmp_path):
        """
        Pytest fixture that provides a temporary file for the daemon process ID.

        Returns:
            str: The path to the temporary file.
        """
        return str(tmp_path / "daemon.pid")

    @pytest.fixture(scope="function")
    def daemon(self, pidfile):
        """
        Pytest fixture that provides a DummyDaemon object.

        The DummyDaemon object is initialized with the temporary PID file provided by the pidfile fixture.

        Returns:
            DummyDaemon: The DummyDaemon object.
        """
        return DummyDaemon(pidfile)

    def test_start_and_stop(self, daemon):
        """
        Test that the daemon can be started and stopped.

        The test asserts that the daemon is not running before it's started,
        is running after it's started, and is not running after it's stopped.
        """
        assert not daemon.is_alive()
        daemon.start()
        time.sleep(0.1)  # give some time for the daemon to start
        assert daemon.is_alive()
        daemon.stop()
        assert not daemon.is_alive()

    def test_already_running(self, daemon):
        """
        Test that a RuntimeError is raised when trying to start a daemon that's already running.
        """
        daemon.start()
        time.sleep(0.1)  # give some time for the daemon to start
        with pytest.raises(RuntimeError, match="Process already running"):
            daemon.start()
        daemon.stop()

    def test_not_running(self, daemon):
        """
        Test that a RuntimeError is raised when trying to stop a daemon that's not running.
        """
        with pytest.raises(RuntimeError, match="Process not running"):
            daemon.stop()

    def test_restart(self, daemon):
        """
        Test that the daemon can be restarted.

        The test asserts that the daemon is running after it's started,
        and is still running after it's restarted.
        """
        daemon.start()
        time.sleep(0.1)  # give some time for the daemon to start
        daemon.restart()
        time.sleep(0.1)  # give some time for the daemon to start
        assert daemon.is_alive()
        daemon.stop()

    def test_is_alive(self, daemon):
        """
        Test that the is_alive() method correctly reports the status of the daemon.

        The test asserts that is_alive() returns False when the daemon is not running,
        and True when the daemon is running.
        """
        assert not daemon.is_alive()
        daemon.start()
        time.sleep(0.1)  # give some time for the daemon to start
        assert daemon.is_alive()
        daemon.stop()
        assert not daemon.is_alive()

    def test_run_not_implemented(self, pidfile):
        """
        Test that a NotImplementedError is raised when trying to start a daemon that doesn't override the run() method.

        The test creates a Daemon object (which doesn't override the run() method) and asserts that a NotImplementedError
        is raised when the start() method is called.
        """
        daemon = Daemon(pidfile)
        with pytest.raises(NotImplementedError):
            daemon.start()
```
