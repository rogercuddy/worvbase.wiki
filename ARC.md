[Prefix change machine](#prefixchangemachine)  
[Fixup](#fixup)  
[SubcommandsExample](#subcommadsexample)  
[SubcommandsTests](#subcommandstests)  
[BashRandomText](#bashrandomtext)  
[GeneratePlaceholderString](##generateplaceholderstring)  
[ContainerUtility1](##containerutility1)  
[FilterDictByList](##filterdictbylist)  

## PrefixChangeMachine
```bash
autorep -J ${PREFIX}* -q | grep "^insert_job" | awk '{print $2}' | while read jobname; do
    echo "update_job: $jobname"
    echo "machine: NEW_MACHINE_NAME"
    echo ""
done > update_machine.jil
```


## Fixup
```python
import re

def fixup_values(self, instr: str) -> str:
    """
    Fixup the string by removing perl code specifics

    Args:
        instr: (str) the string to fixup

    Returns: (str) the modified string
    """
    decrypt = 'decrypt(' in instr
    
    if decrypt:
        instr = re.sub(r'\bdecrypt\(|\s*\$key\)', '', instr)

    instr = re.sub(r'\[\\\]|\.\*|#.*$', '', instr)

    if re.match(r'^\s*$', instr):
        return instr

    return self.tenc_util.decrypt(instr) if decrypt else instr
```


## ContainerUtility1
```python
import pytest
import os
import tempfile
from unittest.mock import patch, mock_open
from lib.container_utils import ContainerChecker

class TestContainerChecker:
    """Test cases for the ContainerChecker class."""

    @pytest.fixture(autouse=True)
    def setup_and_teardown(self):
        """Setup and teardown for each test."""
        self.env_backup = os.environ.copy()
        yield
        os.environ = self.env_backup

    @patch('requests.get')
    def test_is_openshift_container_env_var(self, mock_get):
        """Test OpenShift container detection by environment variable."""
        os.environ['OPENSHIFT_NAMESPACE'] = 'test-namespace'
        assert ContainerChecker.is_openshift_container() is True
        del os.environ['OPENSHIFT_NAMESPACE']

    @patch('requests.get')
    def test_is_openshift_container_api(self, mock_get):
        """Test OpenShift container detection by API endpoint."""
        mock_get.return_value.status_code = 200
        assert ContainerChecker.is_openshift_container() is True
        mock_get.return_value.status_code = 404
        assert ContainerChecker.is_openshift_container() is False

    def test_is_generic_container(self):
        """Test generic container detection."""
        with tempfile.NamedTemporaryFile() as temp_file:
            ContainerChecker.CONTAINER_CLUES = [temp_file.name]
            assert ContainerChecker.is_generic_container() is True

    @patch('builtins.open', new_callable=mock_open, read_data='0::/docker/test')
    def test_is_cgroup_v2_container(self, mock_file):
        """Test cgroup v2 container detection."""
        assert ContainerChecker.is_cgroup_v2_container() is True

    def test_is_running_in_kubernetes(self):
        """Test Kubernetes environment detection."""
        os.environ['KUBERNETES_SERVICE_HOST'] = 'test-host'
        assert ContainerChecker.is_running_in_kubernetes() is True
        del os.environ['KUBERNETES_SERVICE_HOST']

    @patch('requests.get')
    @patch('builtins.open', new_callable=mock_open, read_data='0::/docker/test')
    def test_is_running_in_container(self, mock_file, mock_get):
        """Test aggregate container environment detection."""
        with tempfile.NamedTemporaryFile() as temp_file:
            ContainerChecker.CONTAINER_CLUES = [temp_file.name]

            os.environ['OPENSHIFT_NAMESPACE'] = 'test-namespace'
            assert ContainerChecker.is_running_in_container() is True
            del os.environ['OPENSHIFT_NAMESPACE']

            mock_get.return_value.status_code = 200
            assert ContainerChecker.is_running_in_container() is True
            mock_get.return_value.status_code = 404

            assert ContainerChecker.is_running_in_container() is True

            os.environ['KUBERNETES_SERVICE_HOST'] = 'test-host'
            assert ContainerChecker.is_running_in_container() is True
            del os.environ['KUBERNETES_SERVICE_HOST']


#!/usr/bin/env python3
import os
import pathlib
import requests
import re
from typing import List


class ContainerChecker:
    """
    A class to check if the code is running inside a container,
    specifically an OpenShift container or a generic container.
    """
    CONTAINER_CLUES: List[str] = [
        './dockerenv',
        '/run/.containerenv'
    ]

    OPENSHIFT_API_ENDPOINT: str = "https://openshift.default.svc/.well-known/oauth-authorization-server"

    @staticmethod
    def is_openshift_container() -> bool:
        """
        Check if the code is running in an OpenShift container.

        Returns:
            bool: True if running in OpenShift, False otherwise.
        """
        if 'OPENSHIFT_NAMESPACE' in os.environ:
            return True

        try:
            response = requests.get(ContainerChecker.OPENSHIFT_API_ENDPOINT)
            if response.status_code == 200:
                return True
        except requests.exceptions.RequestException:
            pass

        return False

    @staticmethod
    def is_generic_container() -> bool:
        """
        Check if the code is running in a generic container.

        Returns:
            bool: True if running in a generic container, False otherwise.
        """
        for path in ContainerChecker.CONTAINER_CLUES:
            if pathlib.Path(path).exists():
                return True

        if pathlib.Path('/proc/self/cgroup').exists():
            with open('/proc/self/cgroup', 'r') as f:
                lines = f.readlines()
                if any('docker' in line or 'kubepods' in line for line in lines):
                    return True

        return False

    @staticmethod
    def is_cgroup_v2_container() -> bool:
        """
        Check if the process is running in a container by inspecting cgroup v2.

        Returns:
            bool: True if running in a cgroup v2 container, False otherwise.
        """
        try:
            with open('/proc/1/cgroup', 'r') as f:
                if re.search(r'0::/docker', f.read()):
                    return True
        except FileNotFoundError:
            pass
        return False

    @staticmethod
    def is_running_in_kubernetes() -> bool:
        """
        Check if the process is running in a Kubernetes environment.

        Returns:
            bool: True if running in Kubernetes, False otherwise.
        """
        return 'KUBERNETES_SERVICE_HOST' in os.environ

    @staticmethod
    def is_running_in_container() -> bool:
        """
        Aggregate check for any container environment.

        Returns:
            bool: True if running in any container environment, False otherwise.
        """
        return (ContainerChecker.is_openshift_container() or
                ContainerChecker.is_generic_container() or
                ContainerChecker.is_cgroup_v2_container() or
                ContainerChecker.is_running_in_kubernetes())


if __name__ == '__main__':
    checker = ContainerChecker()
    if checker.is_openshift_container():
        print("Running on OpenShift")
    elif checker.is_generic_container():
        print("Running in a generic container")
    elif checker.is_cgroup_v2_container():
        print("Running in a cgroup v2 container")
    elif checker.is_running_in_kubernetes():
        print("Running in Kubernetes")
    else:
        print("Not running in a container")

```

## SubcommadsExample
```python
#!/usr/bin/env python3

import argparse
import sys

def encrypt_string(input_string: str) -> str:
    """Encrypts a given string.
    
    Args:
        input_string: The string to encrypt.
        
    Returns:
        The encrypted string (stub).
    """
    # Stub for encryption logic
    return f"encrypted({input_string})"

def encrypt_file(file_path: str) -> str:
    """Encrypts the contents of a given file.
    
    Args:
        file_path: The path to the file to encrypt.
        
    Returns:
        The encrypted content of the file (stub).
    """
    try:
        with open(file_path, 'r') as file:
            file_contents = file.read()
        return f"encrypted({file_contents})"
    except FileNotFoundError:
        return f"File {file_path} not found."

def decrypt_string(input_string: str) -> str:
    """Decrypts a given string.
    
    Args:
        input_string: The string to decrypt.
        
    Returns:
        The decrypted string (stub).
    """
    # Stub for decryption logic
    return f"decrypted({input_string})"

def decrypt_file(file_path: str) -> str:
    """Decrypts the contents of a given file.
    
    Args:
        file_path: The path to the file to decrypt.
        
    Returns:
        The decrypted content of the file (stub).
    """
    try:
        with open(file_path, 'r') as file:
            file_contents = file.read()
        return f"decrypted({file_contents})"
    except FileNotFoundError:
        return f"File {file_path} not found."

def main():
    parser = argparse.ArgumentParser(description="Encrypt or decrypt strings or files.")
    subparsers = parser.add_subparsers(dest="command", required=True, help="Subcommand to run")

    # Parser for the 'enc' subcommand
    parser_enc = subparsers.add_parser('enc', help="Encrypt a string or file")
    parser_enc.add_argument('input', type=str, help="String to encrypt or path to file to encrypt")
    parser_enc.add_argument('-f', '--file', action='store_true', help="Indicate that the input is a file")

    # Parser for the 'dec' subcommand
    parser_dec = subparsers.add_parser('dec', help="Decrypt a string or file")
    parser_dec.add_argument('input', type=str, help="String to decrypt or path to file to decrypt")
    parser_dec.add_argument('-f', '--file', action='store_true', help="Indicate that the input is a file")

    args = parser.parse_args()

    if args.command == 'enc':
        if args.file:
            result = encrypt_file(args.input)
            print(result)
        else:
            result = encrypt_string(args.input)
            print(result)
    elif args.command == 'dec':
        if args.file:
            result = decrypt_file(args.input)
            print(result)
        else:
            result = decrypt_string(args.input)
            print(result)
    else:
        parser.print_help()
        sys.exit(1)

if __name__ == "__main__":
    main()

```

## SubcommandsTests
```python
import pytest
import encdec

class TestEncDec:
    """Tests for the encdec.py script."""

    @pytest.fixture
    def sample_file(tmp_path):
        """Fixture to create a temporary sample file."""
        sample_file = tmp_path / "sample.txt"
        sample_file.write_text("Sample file content")
        return sample_file

    def test_encrypt_string(self):
        """Test encrypting a string."""
        result = encdec.encrypt_string("hello")
        assert result == "encrypted(hello)"

    def test_encrypt_file(self, sample_file):
        """Test encrypting a file."""
        result = encdec.encrypt_file(str(sample_file))
        assert result == "encrypted(Sample file content)"

    def test_encrypt_file_not_found(self):
        """Test encrypting a non-existent file."""
        result = encdec.encrypt_file("non_existent_file.txt")
        assert result == "File non_existent_file.txt not found."

    def test_decrypt_string(self):
        """Test decrypting a string."""
        result = encdec.decrypt_string("hello")
        assert result == "decrypted(hello)"

    def test_decrypt_file(self, sample_file):
        """Test decrypting a file."""
        result = encdec.decrypt_file(str(sample_file))
        assert result == "decrypted(Sample file content)"

    def test_decrypt_file_not_found(self):
        """Test decrypting a non-existent file."""
        result = encdec.decrypt_file("non_existent_file.txt")
        assert result == "File non_existent_file.txt not found."

    @pytest.mark.parametrize("command, input_arg, is_file, expected", [
        ("enc", "hello", False, "encrypted(hello)"),
        ("enc", "sample.txt", True, "encrypted(Sample file content)"),
        ("dec", "hello", False, "decrypted(hello)"),
        ("dec", "sample.txt", True, "decrypted(Sample file content)")
    ])
    def test_main(self, mocker, sample_file, command, input_arg, is_file, expected):
        """Test the main function with various arguments."""
        mocker.patch("sys.argv", ["encdec.py", command, input_arg] + (["-f"] if is_file else []))
        mocker.patch("builtins.print")
        if is_file:
            mocker.patch("encdec.open", mocker.mock_open(read_data="Sample file content"))

        encdec.main()

        print.assert_called_with(expected)
```

## BashRandomText
```bash
#!/bin/bash

# Function to generate random text
generate_random_text() {
  local length=$1
  tr -dc 'A-Za-z0-9' < /dev/urandom | head -c $length
}

# Create test files with random text
create_test_files() {
  local num_files=$1
  local lines_per_file=$2
  local chars_per_line=$3

  for ((i=1; i<=num_files; i++)); do
    local filename="test_file_$i.txt"
    > $filename
    for ((j=1; j<=lines_per_file; j++)); do
      generate_random_text $chars_per_line >> $filename
      echo >> $filename
    done
    echo "Created $filename"
  done
}

# Parameters: number of files, lines per file, characters per line
create_test_files 5 10 20

```


## GeneratePlaceholderString
```python

def generate_placeholder_string(values):
    """
    Generates a string of placeholders suitable for SQL queries and a dictionary 
    mapping these placeholders to their corresponding values.

    Args:
        values (list): A list of values for which placeholders are to be created.

    Returns:
        tuple: A tuple containing two elements:
            - A string with placeholders enclosed in parentheses.
            - A dictionary mapping each placeholder to its respective value.
            
    Example:
        >>> generate_placeholder_string([100, 200, 300])
        ('(:in_value1, :in_value2, :in_value3)', {':in_value1': 100, ':in_value2': 200, ':in_value3': 300})
    """
    placeholder_parts = []
    value_dict = {}
    
    for index, value in enumerate(values, start=1):
        placeholder = f":in_value{index}"
        placeholder_parts.append(placeholder)
        value_dict[placeholder] = value
    
    placeholders_string = f"({', '.join(placeholder_parts)})"
    
    return placeholders_string, value_dict

import pytest
from your_module import generate_placeholder_string  # Ensure to replace 'your_module' with the actual module name

class TestGeneratePlaceholderString:
    def test_typical_case(self):
        """Test the function with a typical list of integers."""
        values = [10, 20, 30]
        expected_string = "(:in_value1, :in_value2, :in_value3)"
        expected_dict = {':in_value1': 10, ':in_value2': 20, ':in_value3': 30}
        result_string, result_dict = generate_placeholder_string(values)
        assert result_string == expected_string
        assert result_dict == expected_dict
    
    def test_empty_list(self):
        """Test the function with an empty list."""
        values = []
        expected_string = "()"
        expected_dict = {}
        result_string, result_dict = generate_placeholder_string(values)
        assert result_string == expected_string
        assert result_dict == expected_dict
    
    def test_single_value(self):
        """Test the function with a single value."""
        values = [42]
        expected_string = "(:in_value1)"
        expected_dict = {':in_value1': 42}
        result_string, result_dict = generate_placeholder_string(values)
        assert result_string == expected_string
        assert result_dict == expected_dict
    
    def test_non_integer_values(self):
        """Test the function with a list of non-integer values."""
        values = ["apple", "banana"]
        expected_string = "(:in_value1, :in_value2)"
        expected_dict = {':in_value1': "apple", ':in_value2': "banana"}
        result_string, result_dict = generate_placeholder_string(values)
        assert result_string == expected_string
        assert result_dict == expected_dict

```

## FilterDictBylist
```python
def filter_dict_by_keys(input_dict, key_list):
    """
    Filters a dictionary to only contain keys that are present in a given list.

    Args:
        input_dict (dict): The dictionary to filter.
        key_list (list): The list of keys to retain in the dictionary.

    Returns:
        dict: A dictionary containing only the keys from input_dict that are present in key_list.
    """
    return {key: input_dict[key] for key in key_list if key in input_dict}
```

## TestFilter
```python
class TestFilterDictByKeys:
    """
    Test class for the function filter_dict_by_keys.
    """

    def test_with_matching_keys(self):
        """Test with keys that match the list completely."""
        input_dict = {'a': 1, 'b': 2, 'c': 3}
        key_list = ['a', 'b']
        expected_output = {'a': 1, 'b': 2}
        assert filter_dict_by_keys(input_dict, key_list) == expected_output

    def test_with_no_matching_keys(self):
        """Test with no keys matching the list."""
        input_dict = {'a': 1, 'b': 2, 'c': 3}
        key_list = ['x', 'y']
        expected_output = {}
        assert filter_dict_by_keys(input_dict, key_list) == expected_output

    def test_with_empty_dict(self):
        """Test with an empty dictionary."""
        input_dict = {}
        key_list = ['a', 'b']
        expected_output = {}
        assert filter_dict_by_keys(input_dict, key_list) == expected_output

    def test_with_empty_list(self):
        """Test with an empty list."""
        input_dict = {'a': 1, 'b': 2, 'c': 3}
        key_list = []
        expected_output = {}
        assert filter_dict_by_keys(input_dict, key_list) == expected_output

    def test_with_partial_match(self):
        """Test with only some keys matching the list."""
        input_dict = {'a': 1, 'b': 2, 'c': 3}
        key_list = ['b', 'c', 'd']
        expected_output = {'b': 2, 'c': 3}
        assert filter_dict_by_keys(input_dict, key_list) == expected_output
```

[ReleaseMe](#releaseme)  
[BBChange](#bbchange)  



## ReleaseMe
```bash
#!/bin/bash

# Check if ENVIRONMENT variable is set and valid
if [[ -z "$ENVIRONMENT" || ! "$ENVIRONMENT" =~ ^(qa|dev|uat|rt|prod)$ ]]; then
  echo "ENVIRONMENT variable is not set or invalid. Must be one of 'qa', 'dev', 'uat', 'rt', 'prod'."
  exit 1
fi

# Determine the branch name
BRANCH="${ENVIRONMENT}_release"

# Log file setup
TIMESTAMP=$(date "+%Y%m%d_%H%M%S")
LOG_FILE="/staging/deploy_logs/${ENVIRONMENT}_release_${TIMESTAMP}.log"
BACKUP_DIR="/apps_backup/${ENVIRONMENT}_${TIMESTAMP}"

# Function to log both to console and log file
log() {
  echo "$1" | tee -a "$LOG_FILE"
}

# Function to perform dry run
dry_run=false
if [[ "$1" == "--dry-run" ]]; then
  dry_run=true
  log "Performing dry run..."
fi

# Get current commit hash
cd /staging || { log "Failed to change directory to /staging"; exit 1; }
CURRENT_HASH=$(git rev-parse HEAD)
if [[ $? -ne 0 ]]; then
  log "Failed to get current commit hash"
  exit 1
fi

# Fetch remote changes
git fetch origin
if [[ $? -ne 0 ]]; then
  log "Failed to fetch from origin"
  exit 1
fi

# Compare with remote branch
CHANGED_FILES=$(git diff --name-status "$CURRENT_HASH" "origin/$BRANCH")
if [[ $? -ne 0 ]]; then
  log "Failed to get diff from remote branch"
  exit 1
fi

# Pull the branch from remote
git checkout "$BRANCH"
if [[ $? -ne 0 ]]; then
  log "Failed to checkout branch $BRANCH"
  exit 1
fi
git pull origin "$BRANCH"
if [[ $? -ne 0 ]]; then
  log "Failed to pull branch $BRANCH"
  exit 1
fi

log "Starting release process for $ENVIRONMENT at $TIMESTAMP"
log "Branch: $BRANCH"
log "Current commit hash: $CURRENT_HASH"
log "Changed files:"
log "$CHANGED_FILES"

# Backup existing files in /apps
mkdir -p "$BACKUP_DIR"
if [[ $? -ne 0 ]]; then
  log "Failed to create backup directory $BACKUP_DIR"
  exit 1
fi

log "Backing up existing files to $BACKUP_DIR"

# Update /apps directory based on changes
while read -r change; do
  action=$(echo "$change" | awk '{print $1}')
  file=$(echo "$change" | awk '{print $2}')
  apps_file="/apps/$file"
  staging_file="/staging/$file"
  backup_file="$BACKUP_DIR/$file"
  
  case $action in
    M|A)
      # Modified or Added files
      if [[ -f "$apps_file" ]]; then
        log "Backing up $apps_file to $backup_file"
        mkdir -p "$(dirname "$backup_file")"
        cp "$apps_file" "$backup_file"
        if [[ $? -ne 0 ]]; then
          log "Failed to backup $apps_file"
          exit 1
        fi
        
        log "Diff between $staging_file and $apps_file:"
        diff "$staging_file" "$apps_file" | tee -a "$LOG_FILE"
      fi
      
      if [[ "$dry_run" == false ]]; then
        mkdir -p "$(dirname "$apps_file")"
        cp "$staging_file" "$apps_file"
        if [[ $? -ne 0 ]]; then
          log "Failed to update $apps_file"
          exit 1
        fi
        log "Updated $apps_file"
      fi
      ;;
    D)
      # Deleted files
      if [[ "$dry_run" == false ]]; then
        rm "$apps_file"
        if [[ $? -ne 0 ]]; then
          log "Failed to delete $apps_file"
          exit 1
        fi
        log "Deleted $apps_file"
      fi
      ;;
    *)
      log "Unknown action $action for file $file"
      ;;
  esac
done <<< "$CHANGED_FILES"

log "Release process completed for $ENVIRONMENT at $(date "+%Y%m%d_%H%M%S")"

```


## BBChange

```bash
# Step 1: Clone the idw repository with sparse checkout
git clone --no-checkout https://bitbucket.org/youruser/idw.git idw_sparse
cd idw_sparse
git config core.sparseCheckout true
echo "idw/apps/lib/" >> .git/info/sparse-checkout
git checkout

# Step 2: Create a new branch for the subpath
git checkout -b lib_branch

# Step 3: Rewrite the repository to contain only the subpath
git filter-repo --path idw/apps/lib --path-rename idw/apps/lib/:/

# Step 4: Force Unix line endings
echo "* text eol=lf" > .gitattributes
git add .gitattributes
git commit -m "Add .gitattributes to enforce Unix line endings"

# Step 5: Add the second remote repository
git remote add nva-files https://bitbucket.org/youruser/nva-files.git

# Step 6: Push the new branch to the nva-files remote
git push nva-files lib_branch:main

# Step 7: Cleanup (Optional)
cd ..
rm -rf idw_sparse
```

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

[RecreateDirTree](#recreatedirtree)  
[Cleanup BB](#cleanupbb)  
[Cleanup 2](#cleanup2)  
[Process AK file](#processak)  
[Scratch](#scratch)  

## RecreateDirTree
```bash
#!/bin/bash

# Set the root directory to analyze
root_directory="/path/to/root"

# Set the output script file
output_script="recreate_directory_structure.sh"

# Function to generate the script command to create directories
generate_mkdir_command() {
    local dir_path=$1
    local indents=$2
    local tabs=$(printf "\t%.0s" $(seq 1 $indents))
    echo "${tabs}mkdir -p \"$dir_path\""
}

# Recursively analyze the directory tree and generate the script commands
analyze_directory() {
    local dir=$1
    local indents=$2

    # Generate the mkdir command for the current directory
    local mkdir_command=$(generate_mkdir_command "$dir" $indents)
    echo "$mkdir_command" >> "$output_script"

    # Analyze subdirectories recursively
    local subdirs=()
    while IFS= read -r -d '' subdir; do
        subdirs+=("$subdir")
    done < <(find "$dir" -mindepth 1 -type d -print0)

    for subdir in "${subdirs[@]}"; do
        analyze_directory "$subdir" $((indents + 1))
    done
}

# Clear the output script file
echo "#!/bin/bash" > "$output_script"
chmod +x "$output_script"

# Analyze the root directory and generate the script
analyze_directory "$root_directory" 0

```

## CleanupBB
```bash
#!/bin/bash

# Switch to the develop branch and make sure it's up to date
git checkout develop
git pull

# Fetch all remote branches
git fetch --all --prune

# Create a shell script to store delete commands
delete_script="delete_branches.sh"
echo "#!/bin/bash" > $delete_script
chmod +x $delete_script

# Find both local and remote branches that are already merged into develop
merged_branches=$(git for-each-ref --format '%(refname:short)' refs/heads/ refs/remotes/ | while read branch; do git merge-base --is-ancestor $branch develop && echo $branch; done)

# Filter out branches that have not had any new commits in the last 90 days
for branch in $merged_branches; do
  # Skip develop branch
  if [[ "$branch" == "develop" || "$branch" == "origin/develop" ]]; then
    continue
  fi
  
  # Get the date of the last commit in ISO 8601 format
  last_commit_date=$(git show -s --format="%ci" $branch)

  # Convert the last commit date to Unix timestamp
  last_commit_timestamp=$(date -j -f "%Y-%m-%d %H:%M:%S %z" "$last_commit_date" "+%s")

  # Get the current date in Unix timestamp
  current_timestamp=$(date +%s)

  # Calculate the age of the last commit in days
  age_in_days=$(( (current_timestamp - last_commit_timestamp) / 86400 ))

  if [ $age_in_days -ge 90 ]; then
    echo "Stale and merged branch: $branch"

    # Add remote branch delete command to script if it's a remote branch
    if [[ "$branch" == origin/* ]]; then
      remote_branch=${branch#origin/}
      echo "git push --delete origin $remote_branch" >> $delete_script
    fi

    # Add local branch delete command to script
    echo "git branch -d ${branch#origin/}" >> $delete_script
  fi
done

echo "Delete commands written to $delete_script. Review the script before executing."
```

## Cleanup2
```bash
#!/bin/bash

# Remote name, usually it's "origin"
REMOTE_NAME="origin"

# Branch to check against, usually it's "develop"
BASE_BRANCH="develop"

# Fetch the latest updates from the remote
git fetch $REMOTE_NAME

# Checkout to the base branch and ensure it's up-to-date
git checkout $BASE_BRANCH
git pull $REMOTE_NAME $BASE_BRANCH

# Function to fetch last committer and commit date
fetch_commit_details() {
  local branch="$1"
  git log -1 --pretty=format:"%cn|%cd" "$branch"
}

# List merged branches that haven't been updated in the last 6 months
git for-each-ref --sort=committerdate refs/remotes/ --format="%(committerdate:relative)|%(refname:short)" | \
  grep -E "months|years" | \
  awk -F'|' '$1 ~ /(6 months ago|[7-9][0-9]* months ago|[1-9][0-9]* years ago)/ {print $2}' | \
  grep "$REMOTE_NAME/" | \
  sed "s/$REMOTE_NAME\///" | \
  xargs -I {} git branch -r --merged $BASE_BRANCH | \
  grep -vE "^(HEAD|master|develop)$" | \
  sed "s/$REMOTE_NAME\///" | \
  while read -r branch; do
    details=$(fetch_commit_details "$REMOTE_NAME/$branch")
    echo "$branch | $details"
  done


```


## ProcessAK
```bash
#!/bin/bash

# File: process_authorized_keys.sh
# Description: Reads an SSH authorized_keys file and prefixes each line with a command
# Usage: ./process_authorized_keys.sh [path_to_authorized_keys_file]

# Check for file argument
if [ -z "$1" ]; then
  echo "Usage: $0 [path_to_authorized_keys_file]"
  exit 1
fi

# Check if the file exists
if [ ! -f "$1" ]; then
  echo "File not found: $1"
  exit 1
fi

# Initialize line counter
i=0

# Read the file line by line
while read -r line; do
  # Increment line counter
  ((i++))

  # Output the line with the prefix
  echo "command=\"/home/rcuddy/bin/record_key_usage.sh $i\" $line"
done < "$1"
```

## Scratch
```bash
git branch -r --sort=committerdate | while read branch; do
    last_commit_date=$(git log -1 --format="%cd" --date=iso-strict-local "$branch")
    last_committer=$(git log -1 --format="%cn" "$branch")
    six_months_ago=$(date -d "6 months ago" +"%Y-%m-%d")
    if [[ "$last_commit_date" < "$six_months_ago" ]]; then
        echo "${branch#origin/},$last_committer,$last_commit_date"
    fi
done
```

***
```bash
#!/bin/bash

six_months_ago=$(date -d "6 months ago" +"%Y-%m-%d")

git fetch --prune --quiet

echo "Branch,Last Committer,Last Commit Date"

for branch in $(git branch -r); do
    last_commit_date=$(git log -1 --before="$six_months_ago" --format="%ci" "$branch")
    last_committer=$(git log -1 --before="$six_months_ago" --format="%cn" "$branch")
    if [[ "$last_commit_date" ]]; then
        echo "${branch#origin/},$last_committer,$last_commit_date"
    fi
done
```

[SDShell](#sdshell)  
[Schema Dump](#schemadump)  
[AS Parse](#asparse)  
[Find High Chars](#findhighchars)  
[Misc 0](#misc0)  
[Compare Packages](#comparepackages)  

## SDShell
```bash
#!/bin/bash

# Set the Oracle connection string
connect_string="username/password@//host:port/service_name"

# Get the list of non-system schemas, excluding those starting with "NBK", "ZK", "NBS", or "ZS"
schemas=$(sqlplus -s "$connect_string" << EOF
SET PAGESIZE 0 FEEDBACK OFF VERIFY OFF HEADING OFF ECHO OFF
SELECT username FROM dba_users
WHERE username NOT IN ('SYS', 'SYSTEM', 'SYSMAN', 'DBSNMP', 'MGMT_VIEW', 'APEX_030200', 'APEX_PUBLIC_USER', 'FLOWS_FILES', 'MDSYS', 'OLAPSYS', 'ORACLE_OCM', 'ORDDATA', 'ORDPLUGINS', 'ORDSYS', 'OUTLN', 'OWBSYS', 'SI_INFORMTN_SCHEMA', 'SQLTXADMIN', 'SQLTXPLAIN', 'WMSYS', 'XDB', 'ANONYMOUS', 'APEX_040000', 'APEX_040200', 'APPQOSSYS', 'AUDSYS', 'CTXSYS', 'DVSYS', 'EXFSYS', 'GSMADMIN_INTERNAL', 'GSMCATUSER', 'GSMUSER', 'LBACSYS', 'OJVMSYS', 'SCOTT', 'SH', 'XS$NULL')
AND username NOT LIKE 'NBK%' AND username NOT LIKE 'ZK%' AND username NOT LIKE 'NBS%' AND username NOT LIKE 'ZS%';
EXIT;
EOF
)

# Loop through each schema
for schema in $schemas; do
  echo "Exporting objects for schema: $schema"

  # Create a directory for the schema if it doesn't exist
  mkdir -p "$schema"

  # Get the list of objects in the schema
  objects=$(sqlplus -s "$connect_string" << EOF
SET PAGESIZE 0 FEEDBACK OFF VERIFY OFF HEADING OFF ECHO OFF
SELECT DISTINCT object_type FROM dba_objects WHERE owner = '$schema';
EXIT;
EOF
)

  # Loop through each object type
  for object_type in $objects; do
    echo "  Exporting $object_type objects"

    # Get the list of objects of this type
    object_names=$(sqlplus -s "$connect_string" << EOF
SET PAGESIZE 0 FEEDBACK OFF VERIFY OFF HEADING OFF ECHO OFF
SELECT object_name FROM dba_objects WHERE owner = '$schema' AND object_type = '$object_type';
EXIT;
EOF
)

    # Loop through each object
    for object_name in $object_names; do
      echo "    Exporting $object_name"

      # Export the object DDL
      sqlplus -s "$connect_string" << EOF
SET PAGESIZE 0 FEEDBACK OFF VERIFY OFF HEADING OFF ECHO OFF LONG 100000
SPOOL $schema/$object_name.sql
SELECT dbms_metadata.get_ddl('$object_type', '$object_name', '$schema') FROM dual;
SPOOL OFF;
EXIT;
EOF
    done
  done
done

```

## SchemaDump
```python
import oracledb
import os

# Connection details (replace with your own)
connection_info = {
    "host": "your_hostname",
    "port": your_port,
    "service_name": "your_service_name",
    "user": "your_username",
    "password": "your_password"
}

# Exclude patterns
exclude_patterns = ["NBK%", "ZK%", "NBS%", "ZS%"]

# Connect to the Oracle database
connection = oracledb.connect(**connection_info)
cursor = connection.cursor()

# Get all non-system schemas
cursor.execute("SELECT username FROM all_users WHERE username NOT IN ('SYS', 'SYSTEM') ORDER BY username")
schemas = [row[0] for row in cursor.fetchall()]

# Export objects for each schema
for schema in schemas:
    # Check if the schema name matches any exclude pattern
    if any(schema.startswith(pattern[:-1]) for pattern in exclude_patterns):
        continue

    print(f"Exporting objects for schema: {schema}")

    # Create a directory for the schema if it doesn't exist
    schema_dir = os.path.join("exports", schema)
    os.makedirs(schema_dir, exist_ok=True)

    # Get all objects for the schema
    cursor.execute(f"SELECT object_type, object_name FROM all_objects WHERE owner = '{schema}' ORDER BY object_type, object_name")
    objects = cursor.fetchall()

    for object_type, object_name in objects:
        # Export the object as SQL/DDL
        print(f"Exporting {object_type}: {object_name}")
        cursor.execute(f"SELECT dbms_metadata.get_ddl('{object_type}', '{object_name}', '{schema}') FROM dual")
        sql_ddl = cursor.fetchone()[0]

        # Save the SQL/DDL to a file
        file_name = f"{schema}_{object_name}.sql"
        file_path = os.path.join(schema_dir, file_name)
        with open(file_path, "w") as file:
            file.write(sql_ddl)

# Close the cursor and connection
cursor.close()
connection.close()
```

## ASParse
```python
from dataclasses import dataclass, field
from datetime import datetime
from typing import List

def datetime_factory(datetime_str: str) -> datetime:
    """Parses a string into a datetime object using the given format."""
    return datetime.strptime(datetime_str, '%m/%d/%Y %H:%M:%S')

@dataclass
class JobStatus:
    job_name: str
    last_start: datetime = field(default_factory=lambda: datetime.now())
    last_end: datetime = field(default_factory=lambda: datetime.now())
    status: str = ""
    run_ntry: str = ""
    pri_xit: str = ""

    @staticmethod
    def from_string(line: str) -> 'JobStatus':
        parts = line.split()
        last_start_str = " ".join(parts[1:3])
        last_end_str = " ".join(parts[3:5])
        return JobStatus(
            job_name=parts[0],
            last_start=datetime_factory(last_start_str),
            last_end=datetime_factory(last_end_str),
            status=parts[5],
            run_ntry=parts[6],
            pri_xit=parts[7]
        )

def parse_autosys_output(output: str) -> List[JobStatus]:
    lines = output.strip().split("\n")
    jobs = []
    # Skip header and underline (first two lines)
    for line in lines[2:]:
        job = JobStatus.from_string(line)
        jobs.append(job)
    return jobs

# Example autosys output
autosys_output = """
Job Name                     Last Start           Last End             ST/Ex Run/Ntry Pri/Xit
____________________________ ____________________ ____________________ _____ ________ _______
Nightly_Download             05/21/2010 11:27:31  05/21/2010 11:27:33  SU    197/1    0      
Watch_4_file                 05/21/2010 11:27:32  05/21/2010 11:27:33  SU    197/1    0      
filter_data                  05/21/2010 11:27:32  05/21/2010 11:27:33  SU    197/1    0      
update_DBMS                  05/21/2010 11:27:32  05/21/2010 11:27:33  SU    197/1    0      
"""

# Parse the output
job_statuses = parse_autosys_output(autosys_output)

# Example: Print parsed data
for job in job_statuses:
    print(job)

```


## FindHighChars
```bash
#!/bin/bash

# Usage: ./script.sh /path/to/directory max_age_in_days

SEARCH_DIR=$1
MAX_AGE=$2

# Function to check and record non-ASCII characters in a file
check_and_record_non_ascii() {
    local file=$1
    if LC_ALL=C grep -P -n "[^\x00-\x7F]" "$file" > /dev/null; then
        echo "Non-ASCII characters found in $file:"
        LC_ALL=C grep -P -n "[^\x00-\x7F]" "$file" | cut -d: -f1 | uniq -c
    else
        echo "No non-ASCII characters found in $file."
    fi
}

export -f check_and_record_non_ascii

# Process files based on their type
process_file() {
    local file=$1
    case "$file" in
        *.bz2)
            # Temporary file for decompressed content
            temp_file=$(mktemp)
            # Decompress to temporary file
            bunzip2 -ck "$file" > "$temp_file"
            # Scan temporary file
            check_and_record_non_ascii "$temp_file"
            # Remove the temporary file
            rm "$temp_file"
            ;;
        *.csv|*.txt)
            # Directly scan the file
            check_and_record_non_ascii "$file"
            ;;
    esac
}

export -f process_file

# Find all specified file types within the max age and process them
find "$SEARCH_DIR" -type f \( -name "*.csv" -o -name "*.txt" -o -name "*.bz2" \) -mtime -$MAX_AGE | while read -r file; do
    process_file "$file"
done

echo "Processing complete."

```


## Misc0
```bash
#!/bin/bash

LOG_FILE="/var/log/daemon_operation.log"
SLEEP_DURATION=5
FLAG_FILE="/path/to/daemon_flag_file"

perform_operation() {
  echo "Operation performed at $(date)" >> "$LOG_FILE"
}

trap 'echo "Daemon script stopped at $(date)" | tee -a "$LOG_FILE"; exit 0' SIGINT SIGTERM

while true; do
  while [ ! -f "$FLAG_FILE" ]; do
    perform_operation
    if [ $? -ne 0 ]; then
      echo "An error occurred at $(date). Check the log file at $LOG_FILE for details." | tee -a "$LOG_FILE" >&2
    fi
    sleep $SLEEP_DURATION
  done
  sleep $SLEEP_DURATION
done


###########################################
rotate_log() {
  local log_file=$1
  local max_versions=5
  local version

  # Check if the log file exists
  if [ ! -f "$log_file" ]; then
    echo "Log file does not exist: $log_file"
    return 1
  fi

  # Rotate existing backup versions
  for ((version=max_versions-1; version>0; version--)); do
    if [ -f "${log_file}.${version}" ]; then
      mv "${log_file}.${version}" "${log_file}.$((version+1))"
    fi
  done

  # Rotate the current log file to .1
  if [ -f "$log_file" ]; then
    mv "$log_file" "${log_file}.1"
  fi

  # Create a new empty log file with the same name (optional)
  touch "$log_file"

  # Remove the oldest version if it exists
  if [ -f "${log_file}.${max_versions}" ]; then
    rm "${log_file}.${max_versions}"
  fi

  echo "Log rotation complete for: $log_file"
}


#######################################
#!/bin/bash

DAEMON_SCRIPT="/path/to/daemon_operation.sh"
FLAG_FILE="/path/to/daemon_flag_file"

check_daemon() {
  if [ -f "$FLAG_FILE" ]; then
    echo "Flag file detected. Will not start daemon script."
    return 0
  fi

  if ! pgrep -f "$DAEMON_SCRIPT" > /dev/null; then
    echo "Daemon script not running. Starting it..."
    nohup "$DAEMON_SCRIPT" > /dev/null 2>&1 &

    if [ $? -ne 0 ]; then
      echo "Failed to start the daemon script at $(date)." >&2
    else
      echo "Daemon script started successfully."
    fi
  else
    echo "Daemon script is already running."
  fi
}

check_daemon


```

## ComparePackages
```python
import paramiko
import logging
from datetime import datetime

# Setup logging
logging.basicConfig(level=logging.INFO, format='%(asctime)s - %(levelname)s - %(message)s')

hosts = ['host1', 'host2', 'host3']
userid = 'userid'
key_path = '/path/to/ssh/private/key'

# Function to establish SSH connection to a host
def ssh_connection(host):
    try:
        client = paramiko.SSHClient()
        client.load_system_host_keys()
        client.set_missing_host_key_policy(paramiko.AutoAddPolicy())
        client.connect(host, username=userid, key_filename=key_path)
        return client
    except Exception as e:
        logging.error(f"Failed to connect to {host}: {e}")
        return None

# Function to execute a command on the remote host
def execute_command(client, command):
    stdin, stdout, stderr = client.exec_command(command)
    return stdout.read().decode('utf-8').strip()

# Function to retrieve installed Python packages on a host
def get_python_packages(client):
    command = 'pip list --format=freeze'
    result = execute_command(client, command)
    packages = [tuple(p.split('==')) for p in result.split('\n') if '==' in p]
    return packages

# Function to generate the HTML report
def generate_report(common_packages, host_packages):
    html_report = '<html><body><h1>Python Package Report</h1>'

    host_package_differences = {}

    for host, packages in host_packages.items():
        missing_packages = [p for p in common_packages if p not in packages]
        extra_packages = [p for p in packages if p not in common_packages]

        host_package_differences[host] = {
            'missing': missing_packages,
            'extra': extra_packages
        }

    # Add common packages section to report
    html_report += '<h2>Common Packages</h2><ul>'
    for package in common_packages:
        html_report += f'<li>{package[0]} ({package[1]})</li>'
    html_report += '</ul>'

    # Add package differences section to report
    html_report += '<h2>Package Differences</h2>'
    for host, differences in host_package_differences.items():
        html_report += f'<h3>{host}</h3>'

        # Missing packages
        html_report += '<p style="color: red;">Missing Packages:</p><ul>'
        for package in differences['missing']:
            html_report += f'<li>{package[0]} ({package[1]})</li>'
        html_report += '</ul>'

        # Extra packages
        html_report += '<p style="color: green;">Extra Packages:</p><ul>'
        for package in differences['extra']:
            html_report += f'<li>{package[0]} ({package[1]})</li>'
        html_report += '</ul>'

    html_report += '</body></html>'
    return html_report

# Main function
def main():
    host_packages = {}

    # Connect to each host and retrieve installed Python packages
    for host in hosts:
        client = ssh_connection(host)
        if client:
            packages = get_python_packages(client)
            host_packages[host] = packages
            client.close()

    # Find common packages
    common_packages = set.intersection(*[set(p) for p in host_packages.values()])

    # Generate report
    report = generate_report(common_packages, host_packages)

    # Save report to /tmp directory
    report_filename = f'/tmp/packages_report_{datetime.now().strftime("%Y%m%d_%H%M%S")}.html'
    with open(report_filename, 'w') as f:
        f.write(report)

    logging.info(f"Report saved to: {report_filename}")

if __name__ == '__main__':
    main()

```


