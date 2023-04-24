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
## panels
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
        // URLs to be loaded in the panels
        const urls = [
            'url1.html', 'url2.html', 'url3.html', 'url4.html', 'url5.html',
            'url6.html', 'url7.html', 'url8.html', 'url9.html', 'url10.html'
        ];

        const leftColumn = document.getElementById('left-column');
        const rightColumn = document.getElementById('right-column');

        // Create and add panels to the left and right columns
        for (let i = 0; i < urls.length; i++) {
            const panel = document.createElement('div');
            panel.className = 'easyui-panel';
            panel.style.height = 'calc(20% - 12px)';
            panel.style.marginBottom = '10px';
            panel.dataset.options = `fit:true, href:'${urls[i]}', contentStyle:'transform: scale(0.5);'`;

            if (i < urls.length / 2) {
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
