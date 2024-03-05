[Multi Host Diff](#multihostdiff)  
[Minor Stuff](#minorstuff)  
[Flask Show Headers](#flaskshowheaders)  
[Expanded SQL Translator](#expandedsqltranslator)  
[Sqlite3UDF](#sqlite3udf)  
[SQL Transformer](#sqltransformer)  
[Execute CMD](#execcmd)  
[Execute CMD Tests](#exectest)  

## limites
```text
Concurrency and Parallelism:

parallelism: Specifies the maximum number of tasks that can be executed in parallel across all running DAGs in Airflow.
dag_concurrency: Sets the maximum number of task instances allowed to run concurrently within a single DAG in Airflow.
worker_concurrency: Defines the maximum number of tasks that can be executed concurrently by a single Celery worker.
Resource Allocation:

executor_memory: Allocates memory to the Airflow executor process.
worker_prefetch_multiplier: Determines the number of tasks that can be prefetched by a Celery worker process.
worker_max_tasks_per_child: Sets the maximum number of tasks a Celery worker process can execute before it is replaced with a new worker process.
Task Timeouts:

task_timeout: Defines the maximum time a task can run before it is marked as failed or killed.
dag_run_timeout: Specifies the maximum time a DAG run can execute before it is marked as failed or killed.
Resource Monitoring:

statsd_on: Enables integration with a StatsD server for monitoring Airflow and Celery metrics.
statsd_host, statsd_port: Specifies the host and port of the StatsD server.
```

## MultiHostDiff
```python
import os
import difflib
import paramiko
from scp import SCPClient
import itertools

# Retrieve SSH credentials from environment variables
username = os.getenv('USERNAME')
password = os.getenv('P4PSR')

# Define a function to generate the report in HTML format
def generate_report(files):
    # Create an HTML table structure for the report
    report = "<html><body><table><tr><th>Host 1</th><th>Host 2</th><th>Difference</th></tr>"

    # Iterate over each pair of hosts and generate the report
    for host1, host2 in files.keys():
        differences = difflib.HtmlDiff().make_table(files[(host1, host2)][host1], files[(host1, host2)][host2])
        report += f"<tr><td>{host1}</td><td>{host2}</td><td>{differences}</td></tr>"

    report += "</table></body></html>"
    return report

# Define a function to retrieve files from remote hosts
def retrieve_files(hosts, local_dir):
    files = {}

    # Iterate over each pair of hosts
    for host1, host2 in itertools.combinations(hosts, 2):
        files[(host1, host2)] = {}

        # Retrieve file from host1
        ssh = paramiko.SSHClient()
        ssh.set_missing_host_key_policy(paramiko.AutoAddPolicy())
        ssh.connect(hostname=host1, username=username, password=password)
        scp = SCPClient(ssh.get_transport())
        scp.get(remote_path='/path/to/file', local_path=f'{local_dir}/{host1}_file.txt')
        scp.close()
        ssh.close()

        # Retrieve file from host2
        ssh = paramiko.SSHClient()
        ssh.set_missing_host_key_policy(paramiko.AutoAddPolicy())
        ssh.connect(hostname=host2, username=username, password=password)
        scp = SCPClient(ssh.get_transport())
        scp.get(remote_path='/path/to/file', local_path=f'{local_dir}/{host2}_file.txt')
        scp.close()
        ssh.close()

        # Load file contents into memory
        with open(f'{local_dir}/{host1}_file.txt', 'r') as f:
            files[(host1, host2)][host1] = f.readlines()
        with open(f'{local_dir}/{host2}_file.txt', 'r') as f:
            files[(host1, host2)][host2] = f.readlines()

    return files

# Define a list of hosts
hosts = ['192.168.1.100', '192.168.1.101', '192.168.1.102', '192.168.1.103', '192.168.1.104', '192.168.1.105']

# Retrieve files from remote hosts
files = retrieve_files(hosts, '/path/to/local/directory')

# Generate the report in HTML format
report = generate_report(files)

# Print the report to the console
print(report)
```


## MinorStuff
```bash
git branch --merged develop | while read branch; do
    if [ "$(git log -1 --since='6 months ago' -s $branch)" = "" ]; then
        echo -n "$branch, "
        echo -n "Last commit date: $(git log -1 --format=%cd $branch), "
        echo "Last committer: $(git log -1 --format='%cn <%ce>' $branch)"
    fi
done

```

## FlaskShowHeaders
```python
from flask import Flask, request, jsonify

app = Flask(__name__)

@app.route('/', methods=['GET', 'POST'])
def index():
    # Capture headers
    headers = {key: value for key, value in request.headers.items()}
    
    # Capture parameters: query parameters for GET, form data for POST
    if request.method == 'POST':
        parameters = {key: request.form.get(key) for key in request.form.keys()}
    else: # for GET requests
        parameters = {key: request.args.get(key) for key in request.args.keys()}
    
    # Combine headers and parameters in a response
    response_data = {
        'headers': headers,
        'parameters': parameters
    }
    
    return jsonify(response_data)

if __name__ == '__main__':
    app.run(debug=True)
```

## ExpandedSQLTranslator
```python
import re
from functools import lru_cache

import re
from functools import lru_cache

class SQLXlator:
    """
    A class for translating SQL queries from one dialect to another,
    with a focus on Oracle to SQLite3 translations.

    Attributes:
        simple_replacements (dict): A dictionary for simple string replacements.
        regex_replacements (list): A list of tuples for regex-based replacements.
        custom_callbacks (list): A list of custom callback functions for complex translations.
    """

    def __init__(self):
        """
        Initializes the SQLXlator with default translation rules.
        """
        self.simple_replacements = {}
        self.regex_replacements = []
        self.custom_callbacks = []
        self.add_default_translations()

    def add_default_translations(self):
        """Adds default translation rules."""
        # Schema prefix change: schema.table to schema_table
        self.regex_replacements.append((r'(\w+)\.(\w+)', r'\1_\2'))

        # TO_DATE and TO_CHAR function translations
        self.add_regex_translation(r"TO_DATE\((.*?),\s*'(.*?)'\)",
                                   lambda m: "strftime('{}', {})".format(
                                       m.group(2).replace('YYYY', '%Y')
                                       .replace('MM', '%m')
                                       .replace('DD', '%d')
                                       .replace('HH', '%H')
                                       .replace('MI', '%M')
                                       .replace('SS', '%S'),
                                       m.group(1)))
        self.add_regex_translation(r"TO_CHAR\((.*?),\s*'(.*?)'\)",
                                   lambda m: "strftime('{}', {})".format(
                                       m.group(2).replace('YYYY', '%Y')
                                       .replace('MM', '%m')
                                       .replace('DD', '%d')
                                       .replace('HH', '%H')
                                       .replace('MI', '%M')
                                       .replace('SS', '%S'),
                                       m.group(1)))

    def add_simple_translation(self, oracle_str, sqlite_str):
        """
        Adds a simple string replacement rule.

        Args:
            oracle_str (str): The Oracle string for replacement.
            sqlite_str (str): The SQLite3 string replacement.
        """
        self.simple_replacements[oracle_str] = sqlite_str

    def add_regex_translation(self, pattern, replacement):
        """
        Adds a regex-based replacement rule.

        Args:
            pattern (str): The regex pattern for matching.
            replacement (str or callable): The replacement string or a callable that takes a match object and returns a string.
        """
        self.regex_replacements.append((pattern, replacement))

    def remove_simple_translation(self, oracle_str):
        """
        Removes a simple string replacement rule.

        Args:
            oracle_str (str): The Oracle string to remove from translations.
        """
        self.simple_replacements.pop(oracle_str, None)

    def remove_regex_translation(self, pattern):
        """
        Removes a regex-based replacement rule.

        Args:
            pattern (str): The regex pattern to remove from translations.
        """
        self.regex_replacements = [r for r in self.regex_replacements if r[0] != pattern]

    def add_custom_callback(self, callback):
        """
        Registers a custom callback function for complex translations.

        Args:
            callback (function): A callback function that takes an Oracle query string
                                 and returns a translated SQLite3 query string.
        """
        self.custom_callbacks.append(callback)

    @lru_cache(maxsize=100)
    def translate(self, oracle_query):
        """
        Translates an Oracle SQL query to SQLite3 SQL using defined rules.

        Args:
            oracle_query (str): The Oracle SQL query to be translated.

        Returns:
            str: The translated SQLite3 SQL query.
        """
        # Apply regex replacements first
        for pattern, replacement in self.regex_replacements:
            oracle_query = re.sub(pattern, replacement, oracle_query)

        # Apply simple replacements
        for oracle_str, sqlite_str in self.simple_replacements.items():
            oracle_query = oracle_query.replace(oracle_str, sqlite_str)

        # Apply custom callbacks
        for callback in self.custom_callbacks:
            oracle_query = callback(oracle_query)

        return oracle_query


```

## Sqlite3UDF
```python
import sqlite3
from datetime import datetime

def to_char(value, format_string):
    """
    Mimics Oracle's TO_CHAR function for date formatting in SQLite.

    Args:
        value: The value to be formatted, typically a date.
        format_string (str): The format string, in Oracle's date format syntax.

    Returns:
        str: The formatted string.
    """
    # Map Oracle date format elements to Python's datetime format codes
    format_mappings = {
        'YYYY': '%Y', 'YY': '%y', 
        'MM': '%m', 'DD': '%d',
        'HH24': '%H', 'HH': '%I', 'MI': '%M', 'SS': '%S',
        'AM': '%p', 'PM': '%p'
    }

    for oracle_format, python_format in format_mappings.items():
        format_string = format_string.replace(oracle_format, python_format)

    # Convert the value to a datetime object if it's not already one
    if not isinstance(value, datetime):
        value = datetime.strptime(value, '%Y-%m-%d %H:%M:%S')

    return value.strftime(format_string)

# Connect to your SQLite database
conn = sqlite3.connect('your_database.db')
cursor = conn.cursor()

# Register the function with SQLite
conn.create_function("TO_CHAR", 2, to_char)

# Now you can use TO_CHAR in your SQL queries
cursor.execute("SELECT TO_CHAR(some_date, 'YYYY-MM-DD HH24:MI:SS') FROM your_table")

# Fetch and process your query results...


import sqlite3
from datetime import datetime

def to_date(date_string, format_string):
    """
    Mimics Oracle's TO_DATE function in SQLite.

    Args:
        date_string (str): The date string to be converted.
        format_string (str): The Oracle date format string.

    Returns:
        str: The formatted date string.
    """
    # Map Oracle date format elements to Python's datetime format codes
    format_mappings = {
        'YYYY': '%Y', 'YY': '%y', 
        'MM': '%m', 'DD': '%d',
        'HH24': '%H', 'MI': '%M', 'SS': '%S'
    }

    for oracle_format, python_format in format_mappings.items():
        format_string = format_string.replace(oracle_format, python_format)

    return datetime.strptime(date_string, format_string).strftime('%Y-%m-%d %H:%M:%S')

# Connect to your SQLite database
conn = sqlite3.connect('your_database.db')
cursor = conn.cursor()

# Register the function with SQLite
conn.create_function("TO_DATE", 2, to_date)

# Now you can use TO_DATE in your SQL queries
cursor.execute("SELECT * FROM your_table WHERE some_date = TO_DATE('2021-01-01', 'YYYY-MM-DD')")

# Fetch and process your query results...
```


## SQLTransformer
```python
class SQLTransformer:
    """Class to transform SQL from Oracle to SQLite syntax.

    Attributes:
        replacements (dict): A dictionary holding Oracle to SQLite replacement pairs.
    """
    
    def __init__(self):
        """Initialize the SQLTransformer with an empty replacements dictionary."""
        self.replacements = {}

    def add_replacement(self, oracle_syntax, sqlite_syntax):
        """Add a replacement pair to the dictionary.

        Args:
            oracle_syntax (str): The Oracle-specific syntax to be replaced.
            sqlite_syntax (str): The corresponding SQLite syntax.

        Raises:
            ValueError: If either input is not a string.
        """
        if not isinstance(oracle_syntax, str) or not isinstance(sqlite_syntax, str):
            raise ValueError("Both oracle_syntax and sqlite_syntax must be strings")
        self.replacements[oracle_syntax] = sqlite_syntax

    def xlate_sql(self, sql):
        """Transforms the given SQL from Oracle to SQLite syntax using registered replacements.

        Args:
            sql (str): The SQL query to be transformed.

        Returns:
            str: The transformed SQL query.

        Raises:
            ValueError: If the input SQL is not a string.
        """
        if not isinstance(sql, str):
            raise ValueError("Input SQL must be a string")

        for oracle_syntax, sqlite_syntax in self.replacements.items():
            sql = sql.replace(oracle_syntax, sqlite_syntax)

        return sql

# Example pytest test cases (to be expanded as needed)
import pytest

class TestSQLTransformer:
    """Test suite for SQLTransformer."""

    def test_add_replacement(self):
        """Test the add_replacement method."""
        transformer = SQLTransformer()
        transformer.add_replacement("oracle_syntax", "sqlite_syntax")
        assert "oracle_syntax" in transformer.replacements

    def test_xlate_sql(self):
        """Test the xlate_sql method."""
        transformer = SQLTransformer()
        transformer.add_replacement("oracle_syntax", "sqlite_syntax")
        assert transformer.xlate_sql("SELECT * FROM oracle_syntax") == "SELECT * FROM sqlite_syntax"
```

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

