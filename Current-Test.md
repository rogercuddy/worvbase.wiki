[random dict](#random-dict)  
[random csv](#random-csv)  
[ssh get modules](#ssh-get-modules)  
[ssh modules2](#SSH-Modules2)  
[chat panels](#chatpanels)  
[bard panels](#bardpanels)  
[encrypt utils](#encryption_utils)

```python
# test_db.py 

import cx_Oracle
import pytest

@pytest.fixture
def mock_cx_oracle_conn():
  mock_conn = pytest.Mock()
  mock_cursor = mock_conn.cursor.return_value
  mock_cursor.fetchall.return_value = [('John',), ('Jane',)]

  cx_Oracle.connect = lambda *_: mock_conn
  
  yield mock_conn
  
  cx_Oracle.connect = cx_Oracle.connect

def test_get_users(mock_cx_oracle_conn):

  from mymodule import get_users

  users = get_users()

  assert users == ['John', 'Jane']

  mock_cx_oracle_conn.cursor.assert_called_once()
  mock_cursor.execute.assert_called_with('SELECT username FROM users')
```


```python
import pytest
import cx_Oracle
from unittest.mock import Mock

@pytest.fixture
def mock_db_connection(mocker):
    mock = Mock(spec=cx_Oracle.Connection)
    mocker.patch('my_module.get_db_connection', return_value=mock)
    return mock

def test_my_function(mock_db_connection):
    mock_cursor = Mock(spec=cx_Oracle.Cursor)
    mock_cursor.execute.return_value = [('user1', 'email1'), ('user2', 'email2')]
    mock_db_connection.cursor.return_value = mock_cursor

    # Call your function that uses the database connection
    result = my_function()

    # Assert that the result is what you expected
    assert result == {'user1': 'email1', 'user2': 'email2'}
```


## encryption_utils
```python
import rsa
import base64
import os

# Default keys
DEFAULT_PRIVATE_KEY = 'YOUR_RSA_PRIVATE_KEY'
DEFAULT_PUBLIC_KEY = 'YOUR_RSA_PUBLIC_KEY'

class EncryptionUtil:
    """
    Utility class for RSA encryption and decryption.

    Attributes:
        public_key (rsa.PublicKey): The public key used for encryption.
        private_key (rsa.PrivateKey): The private key used for decryption.
    """

    def __init__(self, private_key=DEFAULT_PRIVATE_KEY, public_key=DEFAULT_PUBLIC_KEY):
        """
        Initialize an EncryptionUtil object with the provided keys.

        Args:
            private_key (str, optional): The private key used for decryption. It can be either the key itself or a filename.
            public_key (str, optional): The public key used for encryption. It can be either the key itself or a filename.
        """
        if os.path.isfile(private_key):
            with open(private_key, 'rb') as key_file:
                self.private_key = rsa.PrivateKey.load_pkcs1(key_file.read())
        else:
            self.private_key = rsa.PrivateKey.load_pkcs1(private_key)

        if os.path.isfile(public_key):
            with open(public_key, 'rb') as key_file:
                self.public_key = rsa.PublicKey.load_pkcs1(key_file.read())
        else:
            self.public_key = rsa.PublicKey.load_pkcs1(public_key)

    def encrypt(self, message: str, encode_base64: bool = False) -> bytes:
        """
        Encrypt a message using RSA encryption.

        Args:
            message (str): The message to encrypt.
            encode_base64 (bool): If True, return a base64-encoded encrypted message.

        Returns:
            bytes: The encrypted message.
        """
        encrypted_message = rsa.encrypt(message.encode(), self.public_key)
        if encode_base64:
            return base64.b64encode(encrypted_message)
        return encrypted_message

    def decrypt(self, encrypted_message) -> str:
        """
        Decrypt a message using RSA decryption.

        Args:
            encrypted_message (bytes or str): The encrypted message.

        Returns:
            str: The decrypted message.
        """
        if isinstance(encrypted_message, str):
            encrypted_message = base64.b64decode(encrypted_message)
        decrypted_message = rsa.decrypt(encrypted_message, self.private_key)
        return decrypted_message.decode()

```

## test_encryption_utils
```python
import pytest
from encryption_utils.encryption_util import EncryptionUtil, DEFAULT_PRIVATE_KEY, DEFAULT_PUBLIC_KEY

class TestEncryptionUtil:
    """
    Test cases for the EncryptionUtil class.
    """

    @pytest.fixture
    def encryption_util(self):
        return EncryptionUtil()

    @pytest.mark.parametrize("encode_base64", [True, False])
    def test_encrypt_decrypt(self, encryption_util, encode_base64):
        """
        Test case for the encrypt and decrypt methods.
        """
        original_message = "Test message"
        encrypted_message = encryption_util.encrypt(original_message, encode_base64)
        decrypted_message = encryption_util.decrypt(encrypted_message)
        assert decrypted_message == original_message

    def test_default_keys(self, encryption_util):
        """
        Test case for the default keys.
        """
        assert encryption_util.private_key.save_pkcs1() == DEFAULT_PRIVATE_KEY
        assert encryption_util.public_key.save_pkcs1() == DEFAULT_PUBLIC_KEY
```



## count AUTO
```python
import os
import sqlite3
import psutil
import schedule
import time
from datetime import datetime
from daemon import DaemonContext

def count_auto_processes():
    """
    Counts the number of running processes that contain the string 'AUTO' in their command line.
    The timestamp and count are stored in an SQLite database.
    """
    # Establish a connection to the SQLite database
    conn = sqlite3.connect('process_counts.db')
    cursor = conn.cursor()

    # Create the table if it does not exist
    cursor.execute("""
        CREATE TABLE IF NOT EXISTS process_counts (
            timestamp TEXT,
            count INTEGER
        )
    """)

    # Get the current count of 'AUTO' processes
    count = sum('AUTO' in ' '.join(p.cmdline()) for p in psutil.process_iter(['cmdline']))

    # Insert the count and the current timestamp into the database
    cursor.execute("""
        INSERT INTO process_counts (timestamp, count) VALUES (?, ?)
    """, (datetime.now().isoformat(), count))

    # Commit the transaction and close the connection
    conn.commit()
    conn.close()

def run_daemon():
    """
    Runs the process count task as a daemon process.
    """
    # Schedule the task to run every 3 seconds
    schedule.every(3).seconds.do(count_auto_processes)

    # Run the task in a daemon context
    with DaemonContext():
        while True:
            schedule.run_pending()
            time.sleep(1)

if __name__ == "__main__":
    run_daemon()
````

## git 90d
```bash
#!/bin/bash

# Fetch all the branches
git fetch origin

# Get all the branches that have been merged into 'develop'
merged_branches=$(git branch -r --merged origin/develop)

# Check each branch
for branch in $merged_branches; do
    # Get the date of the last commit in the branch
    last_commit_date=$(git show --format="%ci" $branch | head -n 1)

    # Check if the last commit date is older than 90 days
    if [[ $(date -d "$last_commit_date" +%s) -le $(date -d '90 days ago' +%s) ]]; then
        echo $branch
    fi
done
```

## immediate dir count
```bash
for dir in ./*/; do dir=${dir%*/}; echo -n "${dir##*/}: "; find "${dir}" -maxdepth 1 -type f | wc -l; done
```

## random dict
```python
import random
import string

def generate_random_value():
    value_type = random.choice(["string", "integer", "float"])

    if value_type == "string":
        # Generate a random string of length 5
        return ''.join(random.choices(string.ascii_letters, k=5))
    elif value_type == "integer":
        # Generate a random integer between 1 and 100
        return random.randint(1, 100)
    elif value_type == "float":
        # Generate a random float between 0 and 1
        return random.random()

def generate_random_dict(num_elements):
    random_dict = {}

    for i in range(num_elements):
        key = f"key_{i}"
        value = generate_random_value()
        random_dict[key] = value

    return random_dict

# Example usage
num_elements = 10
random_dict = generate_random_dict(num_elements)
print(random_dict)
```


## format list strings
```python
from typing import List

def format_list(lst: List[str], num_cols: int) -> str:
    rows = [lst[i:i+num_cols] for i in range(0, len(lst), num_cols)]
    max_lens = [max([len(str(row[i])) for row in rows if i < len(row)]) for i in range(num_cols)]
    return '\n'.join([' '.join([str(row[i]).ljust(max_lens[i]) for i in range(num_cols) if i < len(row)]) for row in rows])

lst = ['apple', 'banana', 'cherry', 'date', 'elderberry', 'fig', 'grape']
num_cols = 3
print(format_list(lst, num_cols))

def test_format_list():
    lst = ['apple', 'banana', 'cherry', 'date', 'elderberry', 'fig', 'grape']
    num_cols = 3
    expected_output = 'apple   banana  cherry \ndate    elderberry fig    \ngrape   '
    assert format_list(lst, num_cols) == expected_output

    lst = ['a', 'bb', 'ccc', 'dddd']
    num_cols = 2
    expected_output = 'a   bb \nccc dddd'
    assert format_list(lst, num_cols) == expected_output

    lst = ['a', 'bb', 'ccc', 'dddd']
    num_cols = 3
    expected_output = 'a   bb  ccc \ndddd   '
    assert format_list(lst, num_cols) == expected_output

```

## random csv
```python
import csv
import io
import random
import string


def generate_random_csv(rows=20, cols=10):
    # Create an in-memory file object
    file = io.StringIO()

    # Create a CSV writer object
    writer = csv.writer(file)

    # Define the column types
    column_types = ['string', 'int', 'float', 'exponential']

    # Write the header row
    writer.writerow(['Column ' + str(i) for i in range(1, 11)])

    # Write the data rows
    for i in range(rows):
        row = []
        for j in range(cols):
            column_type = column_types[j % len(column_types)]
            if column_type == 'string':
                row.append(''.join(random.choices(string.ascii_letters + string.digits, k=10)))
            elif column_type == 'int':
                row.append(random.randint(0, 100))
            elif column_type == 'float':
                row.append(round(random.uniform(0, 100), 2))
            elif column_type == 'exponential':
                row.append('{:.3e}'.format(random.uniform(.001, 1000)))
        writer.writerow(row)

    # Return the CSV data as a string
    return file.getvalue()


# Example usage
csv_data = generate_random_csv()
print(csv_data)
```


## SSH Modules2
```python
import paramiko
from pathlib import Path
import sys

# Configuration: Replace with your own servers, usernames, and key paths
servers = [
    {"host": "server1.example.com", "username": "user1", "key_path": "path/to/key1"},
    {"host": "server2.example.com", "username": "user2", "key_path": "path/to/key2"},
    {"host": "server3.example.com", "username": "user3", "key_path": "path/to/key3"},
]

def connect_and_get_modules(server):
    ssh = paramiko.SSHClient()
    ssh.set_missing_host_key_policy(paramiko.AutoAddPolicy())

    key = paramiko.RSAKey.from_private_key_file(server["key_path"])
    ssh.connect(server["host"], username=server["username"], pkey=key)

    stdin, stdout, stderr = ssh.exec_command("pip freeze")
    installed_modules = stdout.read().decode().strip().split("\n")
    ssh.close()

    return installed_modules

def parse_module_names(modules):
    return {module. Split("==")[0] for module in modules}

composite_modules = set()
server_modules = []

for server in servers:
    modules = connect_and_get_modules(server)
    module_names = parse_module_names(modules)

    server_modules.append(module_names)
    composite_modules.update(module_names)

print("Missing modules for each server:")
for i, server_module in enumerate(server_modules, 1):
    missing_modules = composite_modules - server_module
    print(f"Server {i}: {', '.join(missing_modules) if missing_modules else 'None'}")

print("\nBash script to install the composite list of modules:")
print("#!/bin/bash")
print("pip install \\")
for module in sorted(composite_modules):
    print(f"  {module} \\")
print("  --upgrade")
```


## SSH Get Modules
```python
# get installed modules
import paramiko
from typing import List, Dict

def get_python_modules(server: str, username: str, key_path: str) -> List[str]:
    ssh = paramiko.SSHClient()
    ssh.set_missing_host_key_policy(paramiko.AutoAddPolicy())

    with open(key_path, 'r') as key_file:
        private_key = paramiko.RSAKey.from_private_key(key_file)

    ssh.connect(server, username=username, pkey=private_key)

    stdin, stdout, stderr = ssh.exec_command("pip list --format=freeze")

    installed_modules = [line.split('==')[0] for line in stdout.read().decode().split('\n') if line]

    ssh.close()

    return installed_modules

def compare_installed_modules(server_modules: Dict[str, List[str]]) -> None:
    composite_list = list(set().union(*server_modules.values()))

    for server, modules in server_modules.items():
        missing_modules = [module for module in composite_list if module not in modules]
        if missing_modules:
            print(f"Server {server} is missing the following modules:")
            for module in missing_modules:
                print(f"  - {module}")
        else:
            print(f"Server {server} has all the modules.")
        print()

# Define your server information
servers = {
    "server1": {"address": "192.168.1.2", "username": "user1", "key_path": "path/to/key1"},
    "server2": {"address": "192.168.1.3", "username": "user2", "key_path": "path/to/key2"},
    "server3": {"address": "192.168.1.4", "username": "user3", "key_path": "path/to/key3"},
}

server_modules = {}

# Get the list of installed Python modules on each server
for server_name, server_info in servers.items():
    modules = get_python_modules(server_info['address'], server_info['username'], server_info['key_path'])
    server_modules[server_name] = modules

# Compare the installed modules on each server against the composite list
compare_installed_modules(server_modules)
```
## chatpanels
```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <title>jeasyui Layout Example</title>
    <link rel="stylesheet" type="text/css" href="https://www.jeasyui.com/easyui/themes/default/easyui.css">
    <link rel="stylesheet" type="text/css" href="https://www.jeasyui.com/easyui/themes/icon.css">
    <script type="text/javascript" src="https://www.jeasyui.com/easyui/jquery.min.js"></script>
    <script type="text/javascript" src="https://www.jeasyui.com/easyui/jquery.easyui.min.js"></script>
</head>
<body>
    <div class="easyui-layout" style="width:100%;height:100vh;">
        <div data-options="region:'north',split:false" style="height:50px;padding:10px;">Header</div>
        <div data-options="region:'center',border:false">
            <div class="easyui-layout" style="width:100%;height:100%;">
                <div data-options="region:'west',split:true" style="width:50%;">
                    <div id="left-column" style="width:100%;height:100%;">
                        <!-- Left column panels will be added dynamically -->
                    </div>
                </div>
                <div data-options="region:'center',border:false">
                    <div id="right-column" style="width:100%;height:100%;">
                        <!-- Right column panels will be added dynamically -->
                    </div>
                </div>
            </div>
        </div>
        <div data-options="region:'south',split:false" style="height:50px;padding:10px;">Footer</div>
    </div>

    <script>
        // Titles and URLs to be loaded in the panels
        const panelsData = [
            {title: 'Panel 1', url: 'url1.html'},
            {title: 'Panel 2', url: 'url2.html'},
            {title: 'Panel 3', url: 'url3.html'},
            {title: 'Panel 4', url: 'url4.html'},
            {title: 'Panel 5', url: 'url5.html'},
            {title: 'Panel 6', url: 'url6.html'},
            {title: 'Panel 7', url: 'url7.html'},
            {title: 'Panel 8', url: 'url8.html'},
            {title: 'Panel 9', url: 'url9.html'},
            {title: 'Panel 10', url: 'url10.html'}
        ];

        const leftColumn = document.getElementById('left-column');
        const rightColumn = document.getElementById('right-column');

        // Create and add panels to the left and right columns
        for (let i = 0; i < panelsData.length; i++) {
            const panel = document.createElement('div');
            panel.className = 'easyui-panel';
            panel.style.height = 'calc(20% - 12px)';
            panel.style.marginBottom = '10px';
            panel.dataset.options = `
            panel.dataset.options = `title:'${panelsData[i].title}', fit:true, href:'${panelsData[i].url}', contentStyle:'transform: scale(0.5); transform-origin: top left;'`;

            if (i < panelsData.length / 2) {
                leftColumn.appendChild(panel);
            } else {
                rightColumn.appendChild(panel);
            }
        }

        // Render the panels with jeasyui
        $(function () {
            $('.easyui-layout').layout();
            $('.easyui-panel').panel();
        });
    </script>
</body>
</html>

```
## bardpanels
```html
<!DOCTYPE html>
<html>
<head>
  <title>My Web Page</title>
  <link href="https://cdnjs.cloudflare.com/ajax/libs/jquery/3.6.0/jquery.min.js" rel="stylesheet">
  <link href="https://cdnjs.cloudflare.com/ajax/libs/easyui/1.4.4/themes/default/easyui.css" rel="stylesheet">
  <script src="https://cdnjs.cloudflare.com/ajax/libs/easyui/1.4.4/jquery.easyui.min.js"></script>
</head>
<body>
  <h1>My Web Page</h1>
  <div id="header"></div>
  <div id="body">
    <div id="panels">
      <div class="easyui-panel" title="Panel 1" href="https://www.google.com/" style="width:200px;height:100px;"></div>
      <div class="easyui-panel" title="Panel 2" href="https://www.yahoo.com/" style="width:200px;height:100px;"></div>
      <div class="easyui-panel" title="Panel 3" href="https://www.bing.com/" style="width:200px;height:100px;"></div>
      <div class="easyui-panel" title="Panel 4" href="https://www.duckduckgo.com/" style="width:200px;height:100px;"></div>
      <div class="easyui-panel" title="Panel 5" href="https://www.wikipedia.org/" style="width:200px;height:100px;"></div>
      <div class="easyui-panel" title="Panel 6" href="https://www.amazon.com/" style="width:200px;height:100px;"></div>
      <div class="easyui-panel" title="Panel 7" href="https://www.ebay.com/" style="width:200px;height:100px;"></div>
      <div class="easyui-panel" title="Panel 8" href="https://www.netflix.com/" style="width:200px;height:100px;"></div>
      <div class="easyui-panel" title="Panel 9" href="https://www.hulu.com/" style="width:200px;height:100px;"></div>
      <div class="easyui-panel" title="Panel 10" href="https://www.disneyplus.com/" style="width:200px;height:100px;"></div>
    </div>
  </div>
  <div id="footer"></div>
</body>
</html>

$(function() {
  // Load the content of the panels.
  $("#panels .easyui-panel").each(function() {
    var href = $(this).attr("href");
    $(this).load(href, function() {
      // Scale the loaded content to 50% of normal size.
      $(this).find("*").css("zoom", 0.5);
    });
  });
});

```

## sqlcombine
```sql
DECLARE
  v_sql VARCHAR2(32767);
  v_columns VARCHAR2(32767);
BEGIN
  -- Generate the column list dynamically
  SELECT LISTAGG(column_name, '||'' ''||') WITHIN GROUP (ORDER BY column_id)
    INTO v_columns
    FROM user_tab_cols
    WHERE table_name = 'YOUR_TABLE';

  -- Build the query using the dynamic column list
  v_sql := 'SELECT ' || v_columns || ' FROM YOUR_TABLE';

  -- Execute the query
  EXECUTE IMMEDIATE v_sql;
END;
```
