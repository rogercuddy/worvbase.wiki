# Alt-2 VscNotes3 (DS32)



## Integrated Terminal Table of Contents

1. [The Integrated Terminal: An Overview for Power Users](#1-the-integrated-terminal-an-overview-for-power-users)
    - [1.1 Opening the Terminal](#11-opening-the-terminal)
    - [1.2 Managing Multiple Terminals](#12-managing-multiple-terminals)
    - [1.3 Taming the Terminal UI](#13-taming-the-terminal-ui)

2. [Leveling Up with Terminal Profiles](#2-leveling-up-with-terminal-profiles)
    - [2.1 Adding and Customizing Profiles](#21-adding-and-customizing-profiles)

3. [The Core Link: Terminals and Virtual Environments](#3-the-core-link-terminals-and-virtual-environments)
    - [3.1 The Automation Settings](#31-the-automation-settings)
    - [3.2 Configuration Examples for Virtual Environments](#32-configuration-examples-for-virtual-environments)
    - [3.3 Using Interpreter Selection](#33-using-interpreter-selection)

4. [Mastering Workspace Settings for Terminal Consistency](#4-mastering-workspace-settings-for-terminal-consistency)
    - [4.1 Directory/Project-Based Projects (Single Folder)](#41-directoryproject-based-projects-single-folder)
    - [4.2 Multi-Root Workspace Files (`.code-workspace`)](#42-multi-root-workspace-files-code-workspace)

5. [Ensuring Extensions Interact Correctly with the Terminal](#5-ensuring-extensions-interact-correctly-with-the-terminal)
    - [5.1 Jupyter Extension](#51-jupyter-extension)
    - [5.2 Docker Extension](#52-docker-extension)
    - [5.3 Python & Pylance Extensions](#53-python--pylance-extensions)

6. [Beyond the Basics: Advanced Concepts](#6-beyond-the-basics-advanced-concepts)
    - [6.1 Remote Development (SSH, Containers, WSL)](#61-remote-development-ssh-containers-wsl)
    - [6.2 Shell Integration](#62-shell-integration)
    - [6.3 Environment Variables in Settings](#63-environment-variables-in-settings)
    - [6.4 The `tasks.json` System for Automation](#64-the-tasksjson-system-for-automation)

7. [Productivity-Boosting Terminal Tips and Tricks](#7-productivity-boosting-terminal-tips-and-tricks)

8. [Troubleshooting Common Terminal Issues](#8-troubleshooting-common-terminal-issues)

9. [A Terminal Configuration Checklist for New Projects](#9-a-terminal-configuration-checklist-for-new-projects)

## 1. The Integrated Terminal: An Overview for Power Users

The integrated terminal in VS Code is a full-featured command line interface that brings the power of your system's shell directly into your editor, removing the need for context switching. It supports a wide range of shells including PowerShell, Command Prompt, Bash, Zsh, and Fish, and is designed to be highly customizable and scriptable.

### 1.1 Opening the Terminal

The simplest way to open the terminal is via the keyboard shortcut:

- Windows/Linux: `Ctrl + `` `
- macOS: `Cmd + `` `

Alternatively, you can open it from the **View** menu (`View > Terminal`) or by using the Command Palette (`Ctrl+Shift+P` / `Cmd+Shift+P`) and running `View: Toggle Terminal`.

### 1.2 Managing Multiple Terminals

A key feature for complex development workflows is the ability to run several terminals at once. This is invaluable for tasks like running a development server in one terminal and a linter or test runner in another.

- **Creating a new terminal:** Click the plus button (`+`) in the terminal panel's top-right corner, or use the shortcut `Ctrl+Shift+`` ` (Windows/Linux) / `Cmd+Shift+`` ` (macOS). Each new terminal is a separate shell instance.
- **Navigating between terminals:** Click on the desired terminal's tab or use `Ctrl+PageUp` / `Ctrl+PageDown` (Windows/Linux) to cycle through them.
- **Renaming a terminal:** Double-click the terminal's tab label and type a new, descriptive name (e.g., "Dev Server", "Test Watcher"), or right-click the tab and select "Rename".
- **Closing a terminal:** Click the trash can icon on a terminal's tab or right-click the tab and select "Kill Terminal".
- **Splitting terminals:** To see multiple terminals at once, right-click a terminal tab and choose "Split" (or use the split icon in the panel). This creates a new pane that can be rearranged horizontally or vertically.

#### Quick Tip: Scripting Your Development Environment

If you find yourself opening the same set of terminals for every project (e.g., one for the server, one for a build watcher, and one for testing), consider scripting this process. While not extensive, you can create a "Terminal Task" through the VS Code Tasks system (via `tasks.json`) to launch multiple terminals with pre-defined commands in a single action, acting like a personal "pit crew" to get everything running at once.

### 1.3 Taming the Terminal UI

Beyond the basics, the terminal includes powerful UI enhancements:

- **Command Navigation**: Use `Ctrl+Up` / `Ctrl+Down` to navigate through your command history, jumping from one command to the next instead of line-by-line. You can also re-run a previous command by clicking the circular arrow icon that appears to its left. Additionally, `Ctrl+Alt+Up` / `Ctrl+Alt+Down` allows you to navigate between command prompts, moving the cursor to the start of each prompt for precise editing.
- **Smart Link Detection**: VS Code automatically detects file paths, URLs, and line-number references in the terminal output. By `Ctrl`-clicking (or `Cmd`-clicking on macOS) on a filename like `src/main.py:25`, VS Code will open the file and jump directly to the specified line.
- **Terminal IntelliSense**: Just as you get code completions in your editor, the terminal can now provide intelligent completions for shell commands, paths, and even Git commands as you type. This feature, known as Terminal Suggest, is a powerful time-saver.

---

## 2. Leveling Up with Terminal Profiles

Instead of being limited to one shell, terminal profiles allow you to define and instantly switch between multiple pre-configured shell environments. A single profile defines everything about a terminal session: which shell to use (`path`), any command-line arguments to pass (`args`), the starting directory (`cwd`), specific environment variables (`env`), and even its icon (`icon`). This is a powerful feature for developers who work across different operating systems, languages, or project types.

### 2.1 Adding and Customizing Profiles

You can add or customize profiles directly in your `settings.json` file. The configuration is placed under an OS-specific key:
- `terminal.integrated.profiles.windows` for Windows
- `terminal.integrated.profiles.linux` for Linux
- `terminal.integrated.profiles.osx` for macOS

Here is a detailed example showing several custom profiles:

```json
{
  "terminal.integrated.profiles.windows": {
    "PowerShell - NoProfile": {
      "source": "PowerShell",
      "args": ["-NoProfile"],
      "icon": "terminal-powershell"
    },
    "Personalised Git Bash": {
      "path": "C:\\Program Files\\Git\\bin\\bash.exe",
      "args": ["--login", "-i"],
      "icon": "terminal-bash",
      "cwd": "${workspaceFolder}"
    },
    "WSL: Ubuntu": {
      "path": "C:\\Windows\\System32\\wsl.exe",
      "args": ["-d", "Ubuntu"],
      "icon": "terminal-linux"
    },
    "Python Dev Environment": {
      "source": "PowerShell",
      "args": ["-NoExit", "-Command", "& {Write-Host 'Python Dev Environment Ready' -ForegroundColor Green}"],
      "env": {
        "PYTHON_ENV": "development",
        "DEBUG": "True"
      },
      "icon": "python"
    },
    "Python with Poetry": {
      "path": "cmd.exe",
      "args": ["/K", "poetry shell"],
      "icon": "python"
    }
  },
  "terminal.integrated.defaultProfile.windows": "Personalised Git Bash"
}
```

**Breaking down the configuration:**

- `source`: For well-known shells (PowerShell, Git Bash, etc.), you can use `source` instead of `path`. VS Code will automatically locate the executable.
- `path`: The explicit path to the shell executable. Use double backslashes (`\\`) for Windows paths.
- `args`: An array of command-line arguments to pass to the shell when it launches. `"--login"` ensures your full shell environment (`~/.bash_profile`, etc.) is loaded, and `"-i"` forces an interactive session.
- `cwd`: The starting **c**urrent **w**orking **d**irectory for the terminal. The variable `${workspaceFolder}` will automatically resolve to the path of your currently opened project folder. You can use `"cwd": "${fileDirname}"` to start the terminal in the directory of the currently active file.
- `env`: A dictionary of environment variables to be set *only* for that specific terminal profile.
- `icon`: The name of an icon from VS Code's built-in set to display on the terminal's tab.

Once you've defined profiles, you can set a default using the corresponding setting:

```json
{
    "terminal.integrated.defaultProfile.windows": "Personalised Git Bash"
}
```

**Pro Tip:** Always ensure the profile name you set (`"Personalised Git Bash"`) exactly matches a key defined in your profiles object. The name is case-sensitive, and mismatches are a common cause of configuration failure. Also, be aware that the older settings like `terminal.integrated.shell.windows` are deprecated. Remove them to avoid conflicts.

---

## 3. The Core Link: Terminals and Virtual Environments

One of the most critical aspects of integrating a terminal into a Python-based workflow is seamless interaction with projects' virtual environments (venvs). This is where VS Code truly shines, automating what is otherwise a manual and repetitive step.

### 3.1 The Automation Settings

The Python and Python Environments extensions provide the primary settings to control this behavior.

- `python.terminal.activateEnvironment` (default: `true`): This is the master switch for automatic activation. When `true`, any terminal you create after selecting a Python interpreter will automatically have its activate script run (e.g., `source .venv/bin/activate` on macOS/Linux or `.venv\Scripts\activate` on Windows).
- `python.terminal.activateEnvInCurrentTerminal`: If you change the selected interpreter for a project, this setting (when `true`) can also attempt to activate the new environment in any currently open terminal, though creating a new one is the most reliable method.
- `python.envFile`: This setting points to a `.env` file. Crucially, when `python.terminal.activateEnvironment` is `true`, **the environment variables from this `.env` file will also be loaded into your integrated terminal** alongside the venv activation.

For even more control, the newer **Python Environments** extension introduces `python-envs.terminal.autoActivationType`, which can be set to:

- `command` (default): Sends the activation command directly to the terminal. You will see the activation command run, which is explicit but can be noisy.
- `shellStartup`: Modifies your shell's startup script (like `.bashrc` on Linux/macOS or your PowerShell profile) so the environment is activated automatically whenever a terminal starts. This is cleaner, as there is no visible activation command, but it requires a one-time modification of your shell's configuration files.

### 3.2 Configuration Examples for Virtual Environments

**User Settings (Global Defaults)**
To ensure all new Python projects behave consistently, set these in your global `settings.json`:

```json
{
    "python.terminal.activateEnvironment": true,
    "python.terminal.activateEnvInCurrentTerminal": true,
    "python-envs.terminal.autoActivationType": "command",
    "python.defaultInterpreterPath": "${workspaceFolder}/.venv/Scripts/python.exe"
}
```

**Project-Specific Folder Settings (`.vscode/settings.json`)**
For a project that requires a specific or non-standard venv setup, override the global settings at the folder level. Creating a `.vscode` folder with a `settings.json` file allows you to commit and share these configurations with your team via version control. This example uses Poetry:

```json
{
    "python.defaultInterpreterPath": "${workspaceFolder}/.venv/Scripts/python.exe",
    "python.terminal.activateEnvironment": true,
    "python.terminal.activateEnvInCurrentTerminal": true,
    "terminal.integrated.defaultProfile.windows": "Command Prompt",  // or your shell of choice
    "terminal.integrated.profiles.windows": {
        "Command Prompt": {
            "path": "cmd.exe",
            "args": ["/K", "poetry shell"]
        }
    }
}
```

This configuration ensures that when you open a terminal for this specific project, VS Code attempts to use the Python interpreter from the `/.venv` folder and activates the appropriate Poetry environment by running `poetry shell`.

### 3.3 Using Interpreter Selection

The most straightforward way to ensure VS Code is using the correct environment is to select it explicitly:

1. Open the Command Palette (`Ctrl+Shift+P` / `Cmd+Shift+P`).
2. Run the command `Python: Select Interpreter`.
3. From the list, choose the one that points to the `python.exe` (Windows) or `python` (macOS/Linux) inside your desired virtual environment (e.g., `./venv/bin/python` or `.venv\Scripts\python.exe`).

Once you select an interpreter, VS Code automatically updates your project's `.vscode/settings.json` with the path, ensuring all editor features (IntelliSense, linting, testing, etc.) use that environment.

---

## 4. Mastering Workspace Settings for Terminal Consistency

VS Code has a hierarchical configuration system that allows you to control terminal behavior at three distinct levels. Understanding this hierarchy is essential for maintaining predictable behavior across projects.

- **User Settings (`~/path/to/user/settings.json`)**: These are your personal settings, applied globally to all VS Code instances. This is where you define your preferred default terminal profile, font settings, and global `python.terminal.activateEnvironment` preferences.
- **Workspace Folder Settings (`.vscode/settings.json`)**: When placed in a project's root directory, these settings apply only to that specific folder. They are ideal for sharing project-specific configurations (like the correct Python interpreter path) with your team via version control.
- **Workspace File Settings (`<your-workspace>.code-workspace`)**: This file defines a multi-root workspace, which can contain several top-level folders. The settings within this file affect the entire workspace and override user settings. They are **not** generally committed to a single project's repository but are shared amongst projects in the workspace.

**The Rule of Precedence: Workspace Folder > Workspace File > User Settings.** More specific configurations will override more general ones, but only for the settings they explicitly define.

### 4.1 Directory/Project-Based Projects (Single Folder)

For a single-folder project, your configurations should be split as follows:

- **Global (`settings.json`):** For your preferences that apply everywhere.
```json
{
    "terminal.integrated.defaultProfile.windows": "Personalised Git Bash",
    "terminal.integrated.fontSize": 13,
    "python.terminal.activateEnvironment": true
}
```
- **Project (`.vscode/settings.json`):** For settings specific to this project.
```json
{
    "python.defaultInterpreterPath": "${workspaceFolder}/venv/bin/python",
    "python.terminal.activateEnvironment": true,
    "python.envFile": "${workspaceFolder}/.env"
}
```

### 4.2 Multi-Root Workspace Files (`.code-workspace`)

Multi-root workspaces are a powerful feature for mono-repos or when you're working on several related projects simultaneously. A `.code-workspace` file defines the workspace layout and its shared settings.

**Example Structure and Configuration**

Let's say you have a mono-repo with the following structure:
```
mono-repo/
├── backend/
│   ├── .vscode/
│   │   └── settings.json   # back-end specific settings
│   └── ...
├── frontend/
│   ├── .vscode/
│   │   └── settings.json   # front-end specific settings
│   └── ...
└── work.code-workspace
```

The `work.code-workspace` file could look like this:

```json
{
    "folders": [
        { "name": "Backend API", "path": "backend" },
        { "name": "Frontend App", "path": "frontend" }
    ],
    "settings": {
        "terminal.integrated.cwd": "${workspaceFolder:Backend API}", // Default terminal location
        "terminal.integrated.defaultProfile.windows": "WSL: Ubuntu",
        "python.defaultInterpreterPath": "${workspaceFolder:Backend API}/venv/bin/python"
    },
    "extensions": {
        "recommendations": [
            "ms-python.python",
            "ms-python.vscode-pylance"
        ]
    }
}
```

Note the use of `${workspaceFolder:<folder-name>}`. This variable is used in workspace files to select the correct absolute path for a specific folder in your workspace. When creating a new terminal in a multi-root workspace, VS Code will prompt you to select which Workspace folder the terminal should be associated with, or you can create a terminal directly from a file's context menu to bind it automatically.

---

## 5. Ensuring Extensions Interact Correctly with the Terminal

Some VS Code extensions are designed to interact with or even "inject" commands into the integrated terminal. Failing to configure these correctly can lead to errors, security risks, or a broken environment.

### 5.1 Jupyter Extension

The **Jupyter extension (`ms-toolsai.jupyter`)** allows you to run and develop Jupyter notebooks natively within VS Code. It uses the terminal in the background to launch and manage Jupyter kernels. The extension's behavior can be configured via settings:

- `jupyter.jupyterServerType`: Set to `"local"` to use a local Jupyter server, which the extension will manage through the terminal.
- `jupyter.jupyterCommandLineArguments`: An array of arguments to pass to the Jupyter server when it is launched in the terminal.

### 5.2 Docker Extension

The **Docker extension (`ms-azuretools.vscode-docker`)** heavily utilizes the terminal to run `docker` and `docker-compose` commands. You can customize the shell it uses via:

- `docker.commands.composeUp`: Overrides the full command string used for `Compose Up`.
- `docker.commands.build`: Overrides the command string used for `Image Build`.
These settings allow you to pipe the output to other shell commands or include custom flags.

### 5.3 Python & Pylance Extensions

Beyond environment activation, the **Python (`ms-python.python`)** and **Pylance (`ms-python.vscode-pylance`)** extensions interact with the terminal to run Python scripts, linters, and test frameworks. They inherit the PATH and environment from the active terminal session. For the best integration:
- Ensure `python.terminal.activateEnvironment` is `true` to guarantee the correct Python interpreter and PATH are active when you run `python script.py` from the terminal.
- Use `python.terminal.launchArgs` to pass global arguments (like `-X dev`) to the Python interpreter every time it's invoked by the extension in the terminal.

---

## 6. Beyond the Basics: Advanced Concepts

### 6.1 Remote Development (SSH, Containers, WSL)

VS Code's Remote Development extensions allow you to use a container, a remote machine via SSH, or the Windows Subsystem for Linux (WSL) as your full-featured development environment. In this context, the integrated terminal connects directly to the remote machine's shell, and any extensions you have installed are automatically installed and run on the remote end.

This is the key point: **When you are in a remote window, all your terminal sessions are on the remote host.** This means:
- Your terminal runs on the remote machine. Any command you execute (e.g., `python`, `pip`, `git`) uses the remote's filesystem and environment, not your local one.
- The Python interpreter you select is from the remote machine.
- You can install extensions onto the remote host. The extensions panel will have a button that says "Install in SSH: <hostname>".

**Example Workflow:**
1. Install the **Remote - SSH (`ms-vscode-remote.remote-ssh`)** extension.
2. Open Command Palette (`Ctrl+Shift+P`) and run `Remote-SSH: Connect to Host`.
3. Enter your SSH connection string (e.g., `user@hostname`).
4. VS Code opens a new window. The bottom-left corner will show "SSH: hostname" to confirm the connection.
5. Open any folder on the remote machine. Any terminal you now create (`Ctrl+`` `) will be a bash/zsh session directly on the remote host, inheriting its environment, PATH, and Python installations.

### 6.2 Shell Integration

Shell Integration is a powerful feature that allows VS Code to understand what is happening inside your terminal. It tracks the current command, its output, the exit code, and the current working directory. This feature is the foundation for features like Command Navigation and run buttons next to past commands. It is enabled by default via `terminal.integrated.shellIntegration.enabled`. The Python extension also provides its own shell integration for smoother Python environment handling, controlled by `python.terminal.shellIntegration.enabled`. It's best to ensure this is always on.

### 6.3 Environment Variables in Settings

You can reference your system's environment variables dynamically within your `settings.json` files using the syntax `${env:YOUR_VARIABLE_NAME}`. This is essential for creating portable, cross-platform configurations. You can also provide a fallback default value with `${env:YOUR_VAR_NAME:DEFAULT_VALUE}`.

For example, to set the default terminal profile based on a system environment variable:
```json
{
    "terminal.integrated.defaultProfile.linux": "${env:MY_SHELL_PROFILE:bash}"
}
```

This is also useful for setting workspace-specific environment variables that only apply when that workspace is open. In your `.code-workspace` file or a folder's `settings.json`, you can use the `terminal.integrated.env.*` settings:

```json
{
    "terminal.integrated.env.linux": {
        "MY_PROJECT_KEY": "special_value",
        "PATH": "${env:PATH}:${workspaceFolder}/tools/bin"
    }
}
```

These variables will be added to the environment of every terminal launched within that scope.

### 6.4 The `tasks.json` System for Automation

While not strictly a "terminal" feature, VS Code's task system is its closest ally. Defined in a `.vscode/tasks.json` file, tasks allow you to run scripts and tools from within the editor, often in the integrated terminal.

**Example `tasks.json`:**
```json
{
    "version": "2.0.0",
    "tasks": [
        {
            "label": "Run Dev Server",
            "type": "shell",
            "command": "python manage.py runserver",
            "group": "build",
            "presentation": {
                "reveal": "always",
                "panel": "new"   // or "dedicated" to always reuse a specific terminal
            },
            "problemMatcher": []
        },
        {
            "label": "Run Tests",
            "type": "shell",
            "command": "pytest",
            "group": "test"
        }
    ]
}
```

You can then run these tasks via the Command Palette (`Tasks: Run Task`) or bind them to keyboard shortcuts. The `presentation` options control how the terminal behaves when the task is run, allowing you to create a dedicated, reusable terminal for your dev server.

---

## 7. Productivity-Boosting Terminal Tips and Tricks

- **Maximize/Move the Terminal Panel:** When you need more space, double-click the terminal panel's title bar to maximize it. You can also drag the entire panel to the left, right, or into a new window by clicking and dragging its title bar.
- **Focus on the Terminal without a Mouse:** Use `Ctrl+` ` (the same shortcut that opens it) to focus the terminal when it's already open. `Ctrl+PageUp/PageDown` cycles through terminal tabs.
- **Copy on Selection:** Enable `terminal.integrated.enableCopyOnSelection` (`true`). This will automatically copy any text you select in the terminal to your clipboard. To paste, use `Ctrl+Shift+V` (Windows/Linux) or `Cmd+V` (macOS).
- **Clear the Terminal Instantly:** Instead of typing `clear` or `cls`, use `Ctrl+K` to instantly clear the terminal's contents.
- **Create a Dedicated Terminal for a Task:** Rename a terminal tab to `Dev Server` and use it exclusively for that purpose. Renamed terminals persist even if you close and reopen the window.

---

## 8. Troubleshooting Common Terminal Issues

### Problem 1: The terminal shows `bash: python: command not found` even after activating a venv

- **Verify the activation command:** Run `which python` (macOS/Linux) or `where python` (Windows) to see which Python binary is being used.
- **Check `.vscode/settings.json`:** Ensure that `"python.defaultInterpreterPath"` points to the correct `python` binary inside your virtual environment folder.
- **Check for pyenv/Conda conflicts:** Other Python version managers can interfere. Open a new VS Code window and clear any existing terminal sessions to force a fresh environment load. You can also run the command `Python: Clear Cache and Reload` to reset the Python extension's cached data.

### Problem 2: The terminal opens but is blank/empty, without a prompt

- **Check for shell configuration errors:** The shell likely started and immediately crashed. Open an external terminal and run the shell you've configured (e.g., `bash --login -i`). If it crashes there, the issue is with your shell configuration files (`.bashrc`, `.zshrc`, `$profile`). For Git Bash, ensure it's using `"args": ["--login", "-i"]` in the terminal profile to avoid known `/dev/tty` issues.

### Problem 3: The terminal defaults to Command Prompt (cmd) even though I set it to Git Bash

- **Check the setting name:** The key must be `terminal.integrated.defaultProfile.windows`. The name `"Git Bash"` is case-sensitive and must exactly match the profile name. The deprecated `terminal.integrated.shell.windows` setting, if present, will force the use of cmd. Delete it entirely.
- **Check workspace override:** Open your `.vscode/settings.json` file. If it contains `"terminal.integrated.defaultProfile.windows"`, its value will override your global settings. Either delete it or ensure it matches your intent.
- **Test the profile:** In the terminal dropdown (the chevron icon next to `+`), try manually selecting "Git Bash". If it appears and works, but defaulting doesn't, the issue is likely a mismatch in the default profile name.

### Problem 4: My Python virtual environment is not automatically activated in a new terminal

- **Ensure the extension is installed and settings are correct:** The Python extension must be installed. Confirm that `"python.terminal.activateEnvironment": true` is set in your user or workspace settings.
- **Select the interpreter correctly:** Using `Python: Select Interpreter` to choose the venv is the primary trigger for auto-activation. Simply having a `.venv` folder is not enough on its own. Choosing the interpreter allows VS Code to store this preference in your project's settings, which the terminal activation process then reads.
- **Restart the terminal session:** Close the current terminal and open a new one (`Ctrl+`` `). Auto-activation only runs when a *new* terminal is created, not in existing ones.

---

## 9. A Terminal Configuration Checklist for New Projects

To ensure a consistent, efficient development environment, run through this checklist for each new project:

- [ ] **Select the Interpreter:** Immediately after opening the project, run `Python: Select Interpreter` and pick the correct virtual environment.
- [ ] **Verify Environment Activation:** Create a new terminal (`Ctrl+`` `) and check that the terminal prompt shows your venv name (e.g., `(.venv)`) and that `which python` points to the venv's binary.
- [ ] **Check Your Folders:** Ensure there is no `.vscode/settings.json` file with conflicting terminal or Python default settings that could override your global preferences.
- [ ] **Set a Default Terminal Profile (optional):** If you need a specific shell for this project (e.g., WSL), define the profile in the project's `.vscode/settings.json`.
- [ ] **Set Workspace Folder Environment Variables (optional):** If the project requires special environment variables, add them via `terminal.integrated.env.*` in `.vscode/settings.json`.
- [ ] **Test Key Extensions:** Run a simple task or test script to ensure extensions like Jupyter or Docker are working correctly and interacting with the intended terminal environment.

## Task Notes

### Variables that can be used

Here is a complete reference of all the predefined variables supported in VS Code for use in `tasks.json` and `launch.json` files:

| Variable | Description | Example Value* |
| :--- | :--- | :--- |
| **Workspace & File** | | |
| `${workspaceFolder}` | The path of the folder opened in VS Code | `/home/user/your-project` |
| `${workspaceFolderBasename}` | The name of the opened folder without any slashes | `your-project` |
| `${file}` | The current opened file | `/home/user/your-project/folder/file.ext` |
| `${fileWorkspaceFolder}` | The workspace folder path of the currently opened file | `/home/user/your-project` |
| `${relativeFile}` | The current opened file relative to `workspaceFolder` | `folder/file.ext` |
| `${relativeFileDirname}` | The current opened file's directory name relative to `workspaceFolder` | `folder` |
| `${fileBasename}` | The current opened file's basename (full name with extension) | `file.ext` |
| `${fileBasenameNoExtension}` | The current opened file's basename without the file extension | `file` |
| `${fileDirname}` | The current opened file's directory name (absolute path) | `/home/user/your-project/folder` |
| `${fileDirnameBasename}` | The current opened file's folder name | `folder` |
| `${fileExtname}` | The current opened file's extension | `.ext` |
| **Editor & System** | | |
| `${lineNumber}` | The current selected line number in the active file | `42` |
| `${columnNumber}` | The current selected column number in the active file | `12` |
| `${selectedText}` | The current selected text in the active file | `selected code` |
| `${cwd}` | The task runner's current working directory on startup | `/home/user` |
| `${execPath}` | The path to the running VS Code executable | `/usr/bin/code` |
| `${pathSeparator}` | Character used by the OS to separate file path components | `/` (macOS/Linux), `\` (Windows) |
| `${/}` | Shorthand for `${pathSeparator}` | `/` or `\` |
| `${userHome}` | Path of the user's home folder | `/home/user` |
| **Advanced & Custom** | | |
| `${env:<variableName>}` | Reference an environment variable | `${env:USERNAME}` |
| `${config:<settingName>}` | Reference a VS Code configuration setting | `${config:editor.fontSize}` |
| `${command:<commandID>}` | Execute a VS Code command and use its string result | `${command:extension.pickNodeProcess}` |
| `${input:<variableID>}` | Use an input variable defined in the `inputs` section | `${input:userPrompt}` |

*Example values assume a file located at `/home/user/your-project/folder/file.ext` with the workspace opened at `/home/user/your-project`.

### 🔍 How to Use These Variables

You can use these variables in your `tasks.json` and `launch.json` files. For example, to run a task on the currently open file:

```json
{
    "version": "2.0.0",
    "tasks": [
        {
            "label": "Process Current File",
            "type": "shell",
            "command": "python",
            "args": ["${file}"]
        }
    ]
}
```

### 💡 Pro Tips

- **IntelliSense Support**: Inside `tasks.json` or `launch.json`, start typing `${` and IntelliSense will show you all available variables.
- **Multi-root Workspaces**: In a multi-root workspace, you can scope variables to a specific folder using a colon, like `${workspaceFolder:Client}`.
- **Platform Portability**: Use `${pathSeparator}` or `${/}` instead of hardcoding `/` or `\` to make your configurations work across Windows, macOS, and Linux.

I hope this complete list helps you configure your VS Code tasks and debugger more effectively. Let me know if you have any other questions about using these variables!


