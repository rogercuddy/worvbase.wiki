[ssh get modules](#ssh-get-modules)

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
