# Setting Up the VSCode Terminal: A Complete Guide for Experienced Developers

[Settings TOC](#Terminal-Table-of-Contents )  
[Variables that can be used in tasks](#variables-that-can-be-used-in-tasks)  
[Tasks TOC](#vscode-tasks-table-of-contents)  
---

## Terminal Table of Contents

1. [Understanding VSCode's Integrated Terminal](#1-understanding-vscodes-integrated-terminal)
2. [Terminal Profiles and Shell Selection](#2-terminal-profiles-and-shell-selection)
3. [Core Terminal Settings](#3-core-terminal-settings)
4. [Shell Integration](#4-shell-integration)
5. [Python Virtual Environments and the Terminal](#5-python-virtual-environments-and-the-terminal)
6. [Directory-Based vs Workspace-File Projects](#6-directory-based-vs-workspace-file-projects)
7. [Environment Variables](#7-environment-variables)
8. [Extensions That Interact with the Terminal](#8-extensions-that-interact-with-the-terminal)
9. [Perl and Shell Script Projects](#9-perl-and-shell-script-projects)
10. [Tasks and Terminal Automation](#10-tasks-and-terminal-automation)
11. [Terminal Keybindings and Productivity](#11-terminal-keybindings-and-productivity)
12. [Troubleshooting Common Terminal Issues](#12-troubleshooting-common-terminal-issues)

---

## 1. Understanding VSCode's Integrated Terminal

VSCode's integrated terminal is not a cosmetic wrapper — it is a full PTY (pseudo-terminal) that runs your shell in a child process. For experienced developers accustomed to a standalone terminal emulator, there are important conceptual differences to internalize before configuring anything.

### Settings Hierarchy

VSCode applies settings at three levels, each overriding the previous:

- **User settings** (`~/.config/Code/User/settings.json` on Linux, `~/Library/Application Support/Code/User/settings.json` on macOS, `%APPDATA%\Code\User\settings.json` on Windows) — global defaults for all VSCode instances.
- **Workspace settings** (`.vscode/settings.json` inside your project folder, or the `settings` block of a `.code-workspace` file) — apply to a specific project and override user settings.
- **Folder settings** (only relevant in multi-root workspaces) — apply to a specific root folder within a multi-root workspace.

Understanding this hierarchy is critical because terminal behavior — shell choice, environment, `.venv` activation — is governed by settings at all three levels, and the wrong level of setting causes a lot of confusion.

### How the Terminal Spawns

When you open a new terminal (`Ctrl+`` ` or `Terminal > New Terminal`), VSCode:

1. Resolves the active terminal profile (shell binary + arguments + environment).
2. Spawns the shell process with the project folder as the working directory.
3. Injects shell integration scripts (if enabled) into the shell's startup sequence.
4. Runs any `env` overrides defined in your settings.

The terminal inherits VSCode's own process environment — which includes whatever environment variables were set when VSCode itself was launched. This is a common source of confusion and is covered in detail in [Section 7](#7-environment-variables).

### Opening and Managing Terminals

| Action | Shortcut |
|---|---|
| Toggle terminal panel | `` Ctrl+` `` |
| New terminal | `` Ctrl+Shift+` `` |
| Kill terminal | `Ctrl+Shift+P` → *Terminal: Kill the Active Terminal Instance* |
| Split terminal | `Ctrl+Shift+5` (or the split icon in the panel) |
| Move terminal to editor area | Right-click tab → *Move into Editor Area* |
| Rename terminal | Right-click tab → *Rename* |

Terminals can be moved out of the bottom panel and into editor groups, which is useful for large monitors where you want a terminal side-by-side with code.

---

## 2. Terminal Profiles and Shell Selection

VSCode uses **terminal profiles** to define how shells are launched. A profile is a named configuration specifying a shell path, arguments, icons, colors, and environment overrides.

### Viewing and Setting the Default Profile

Open the Command Palette (`Ctrl+Shift+P`) and run **Terminal: Select Default Profile**. This writes the `terminal.integrated.defaultProfile.<platform>` setting to your user settings.

Alternatively, set it directly in `settings.json`:

```json
{
  "terminal.integrated.defaultProfile.linux": "bash",
  "terminal.integrated.defaultProfile.osx": "zsh",
  "terminal.integrated.defaultProfile.windows": "Git Bash"
}
```

### Defining Custom Profiles

The `terminal.integrated.profiles.<platform>` key holds a dictionary of profile definitions. The platform keys are `linux`, `osx`, and `windows`.

```json
{
  "terminal.integrated.profiles.linux": {
    "bash": {
      "path": "/bin/bash",
      "args": ["--login"],
      "icon": "terminal-bash"
    },
    "zsh": {
      "path": "/bin/zsh",
      "args": ["-l"],
      "icon": "terminal"
    },
    "Python VENV": {
      "path": "/bin/bash",
      "args": ["--login"],
      "env": {
        "VIRTUAL_ENV_DISABLE_PROMPT": "1"
      },
      "icon": "snake"
    }
  }
}
```

On macOS, login shells are important because they source `/etc/profile` and `~/.bash_profile`/`~/.zprofile`, which is where tools like Homebrew, pyenv, and rbenv inject their `PATH` modifications. If your terminal opens and commands like `python3` or `perl` aren't found, a missing `--login` (or `-l`) flag is usually why.

```json
"terminal.integrated.profiles.osx": {
  "zsh-login": {
    "path": "/bin/zsh",
    "args": ["-l"],
    "icon": "terminal"
  }
}
```

### Inheritance vs. Explicit Shell Args

Be aware that `args` you specify **replace** the default arguments, not append to them. If you need both `--login` and a custom `--rcfile`, you must include both:

```json
"bash-custom": {
  "path": "/bin/bash",
  "args": ["--login", "--rcfile", "/home/user/.mybashrc"]
}
```

---

## 3. Core Terminal Settings

These are the settings with the most impact on day-to-day use. All live under the `terminal.integrated` namespace.

### Font and Rendering

```json
{
  "terminal.integrated.fontFamily": "'JetBrains Mono', 'Fira Code', monospace",
  "terminal.integrated.fontSize": 14,
  "terminal.integrated.lineHeight": 1.2,
  "terminal.integrated.letterSpacing": 0,
  "terminal.integrated.cursorStyle": "line",
  "terminal.integrated.cursorBlinking": true,
  "terminal.integrated.gpuAcceleration": "auto"
}
```

Set `gpuAcceleration` to `"canvas"` if you see rendering artifacts, or `"off"` if you're running over a remote connection where GPU acceleration causes problems.

### Scrollback and Performance

```json
{
  "terminal.integrated.scrollback": 10000,
  "terminal.integrated.fastScrollSensitivity": 5,
  "terminal.integrated.mouseWheelScrollSensitivity": 1
}
```

The default scrollback is 1000 lines, which is too low for many development workflows. 10,000 is a reasonable starting point.

### Behavior Settings

```json
{
  "terminal.integrated.confirmOnExit": "hasChildProcesses",
  "terminal.integrated.copyOnSelection": false,
  "terminal.integrated.rightClickBehavior": "selectWord",
  "terminal.integrated.altClickMovesCursor": true,
  "terminal.integrated.enableMultiLinePasteWarning": "auto",
  "terminal.integrated.persistentSessionReviveProcess": "onExitAndWindowClose",
  "terminal.integrated.tabs.enabled": true,
  "terminal.integrated.tabs.location": "right"
}
```

`persistentSessionReviveProcess` controls whether VSCode attempts to restore terminal sessions after a window restart, using its built-in terminal persistence. This can be useful but also surprising if you expect a clean slate on relaunch.

### Working Directory

```json
{
  "terminal.integrated.cwd": "${workspaceFolder}"
}
```

`${workspaceFolder}` is a VSCode variable that resolves to the root of the currently open folder. In multi-root workspaces it resolves to the first root. Other useful values: `${fileDirname}` (directory of the active file) or an absolute path.

---

## 4. Shell Integration

Shell integration is one of VSCode's most powerful and least-understood features. It works by injecting a small script into your shell's startup sequence that sends escape sequences to VSCode, enabling enhanced features.

### What Shell Integration Enables

- Command decorations (✓/✗ icons in the gutter showing whether a command succeeded or failed)
- Click-to-jump between previous commands in the terminal history
- The ability to run **Terminal: Run Recent Command** from the Command Palette
- Sticky scrolling (command output stays in view as you scroll)
- Better working directory tracking (VSCode knows where you `cd`'d to)
- The **Terminal: Go to Recent Directory** command

### Enabling Shell Integration

Shell integration is enabled by default in recent VSCode versions. Verify with:

```json
{
  "terminal.integrated.shellIntegration.enabled": true,
  "terminal.integrated.shellIntegration.decorationsEnabled": "both"
}
```

`decorationsEnabled` can be `"both"`, `"gutter"`, `"overviewRuler"`, or `"never"`.

### How the Injection Works

For `bash`, VSCode adds a `--init-file` argument pointing to a shell integration script. For `zsh` it prepends to `$ZDOTDIR`. This is done transparently, but it can conflict with custom shell configurations.

If you use a custom `--rcfile` or `--init-file` in your shell profile, shell integration injection may fail silently. In that case, manually source the script at the end of your rc file:

```bash
# At the bottom of ~/.bashrc
[[ "$TERM_PROGRAM" == "vscode" ]] && . "$(code --locate-shell-integration-path bash)"
```

```zsh
# At the bottom of ~/.zshrc
[[ "$TERM_PROGRAM" == "vscode" ]] && . "$(code --locate-shell-integration-path zsh)"
```

### Shell Integration with Virtual Environments

Shell integration plays a direct role in `.venv` management because VSCode uses it to track the current working directory and detect environment changes. If shell integration is broken, automatic `.venv` activation (described in the next section) may not work correctly.

---

## 5. Python Virtual Environments and the Terminal

This is where VSCode's configuration depth becomes most apparent. The terminal's interaction with Python virtual environments involves cooperation between the integrated terminal, the Python extension, and your project configuration.

### How VSCode Detects Virtual Environments

The Python extension scans for virtual environments in a set of known locations when a workspace is opened. The scan order is roughly:

1. A `.venv` directory at the workspace root
2. A `venv` directory at the workspace root
3. The `python.venvPath` setting (a global directory of named environments, such as `~/.virtualenvs`)
4. The `python.venvFolders` setting (additional directories to scan)
5. The `conda` environments (if Conda is on `PATH`)
6. The `pyenv` shims (if pyenv is configured)

The key setting that most developers need to customize is:

```json
{
  "python.venvPath": "~/.virtualenvs",
  "python.venvFolders": [
    "~/.pyenv/versions"
  ]
}
```

### Selecting the Python Interpreter

Use `Ctrl+Shift+P` → **Python: Select Interpreter** to choose the interpreter for the workspace. This writes to your workspace settings:

```json
// .vscode/settings.json
{
  "python.defaultInterpreterPath": "${workspaceFolder}/.venv/bin/python"
}
```

Using `${workspaceFolder}` instead of an absolute path makes the setting portable across machines — critical for shared repositories.

### Automatic Virtual Environment Activation in the Terminal

With the Python extension installed, when you open a new integrated terminal, VSCode can automatically activate the virtual environment associated with the selected interpreter. This is controlled by:

```json
{
  "python.terminal.activateEnvironment": true,
  "python.terminal.activateEnvInCurrentTerminal": false
}
```

`activateEnvironment` activates the environment in **new** terminals as they are created. `activateEnvInCurrentTerminal` also attempts activation in already-open terminals when you switch interpreters — useful but can be surprising behavior.

What actually happens under the hood: VSCode sends the activation command (`source .venv/bin/activate` or `.venv\Scripts\activate.bat` on Windows) to the terminal as if you had typed it. You will see this in the terminal output.

### Diagnosing Activation Problems

A common problem is that `python.terminal.activateEnvironment` is `true` but the environment isn't being activated. Work through this checklist:

**1. Verify interpreter selection.** Run `Ctrl+Shift+P` → **Python: Select Interpreter** and confirm a `.venv` interpreter is selected, not the system Python.

**2. Check shell integration.** Open a new terminal and look for the command decoration icons in the gutter. If they're absent, shell integration isn't working and activation may be unreliable.

**3. Look at the terminal startup.** When a new terminal opens, watch the first few lines. You should see something like:

```
source /home/user/myproject/.venv/bin/activate
(myproject) user@host:~/myproject$
```

If you see an error here (e.g., "No such file or directory"), your `python.defaultInterpreterPath` points to a non-existent interpreter.

**4. Check the execution policy (Windows only).** PowerShell's default execution policy may block the activation script. Fix it with:

```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

### Per-Project Interpreter Configuration

For a project with a `.venv` in its root directory, the recommended workspace settings are:

```json
// .vscode/settings.json
{
  "python.defaultInterpreterPath": "${workspaceFolder}/.venv/bin/python",
  "python.terminal.activateEnvironment": true,
  "terminal.integrated.cwd": "${workspaceFolder}"
}
```

Never commit an absolute interpreter path. The `${workspaceFolder}` variable ensures the path resolves correctly on any machine that checks out the repository.

### Using `python.envFile` for Environment Variables

For projects that use a `.env` file to hold environment variables (common with Django, FastAPI, etc.), the Python extension can load this file into the terminal environment:

```json
{
  "python.envFile": "${workspaceFolder}/.env"
}
```

This is different from the **dotenv** extension. The Python extension's `python.envFile` feeds into the debugging and test runner environments as well as the terminal, making it the right choice for Python projects.

Your `.env` file should be simple `KEY=VALUE` pairs:

```
DATABASE_URL=postgres://localhost:5432/mydb
DEBUG=true
SECRET_KEY=dev-only-secret
```

Do not use `export` — VSCode's parser doesn't handle that syntax.

### pyenv and the Terminal

If you manage Python versions with `pyenv`, ensure the pyenv shims directory is on `PATH` within VSCode's terminal. The most reliable way is to ensure your shell's profile (`.bash_profile`, `.zprofile`) contains the pyenv initialization, and that your terminal profile uses a login shell:

```bash
# ~/.bash_profile
export PYENV_ROOT="$HOME/.pyenv"
export PATH="$PYENV_ROOT/bin:$PATH"
eval "$(pyenv init --path)"
```

```bash
# ~/.bashrc
eval "$(pyenv init -)"
```

If VSCode's terminal finds `pyenv` but the Python extension's interpreter picker shows system Python instead of pyenv-managed versions, add the pyenv versions directory to the scan path:

```json
{
  "python.venvFolders": ["~/.pyenv/versions"]
}
```

### Poetry Projects

Poetry creates environments outside the project directory by default. For the Python extension to find them, either configure Poetry to create in-project environments:

```bash
poetry config virtualenvs.in-project true
```

This creates a `.venv` inside the project root, which VSCode detects automatically. Alternatively, tell Poetry to integrate with the active pyenv Python before creating environments, or point `python.venvPath` to Poetry's cache directory:

```json
{
  "python.venvPath": "~/.cache/pypoetry/virtualenvs"
}
```

---

## 6. Directory-Based vs Workspace-File Projects

VSCode supports two ways to define a project: opening a single folder (directory-based) or opening a `.code-workspace` file (workspace-file-based, also called a multi-root workspace). The terminal configuration differs meaningfully between these.

### Directory-Based Projects

When you open a folder directly (`File > Open Folder` or `code .` from the shell), VSCode is in single-folder mode. Settings are read from `.vscode/settings.json` inside that folder.

The terminal opens with `${workspaceFolder}` resolving to that folder. This is the simplest case and the recommended default for single-repository projects.

**Recommended `.vscode/settings.json` for a Python project:**

```json
{
  "python.defaultInterpreterPath": "${workspaceFolder}/.venv/bin/python",
  "python.terminal.activateEnvironment": true,
  "python.envFile": "${workspaceFolder}/.env",
  "terminal.integrated.cwd": "${workspaceFolder}",
  "terminal.integrated.defaultProfile.linux": "bash",
  "terminal.integrated.profiles.linux": {
    "bash": {
      "path": "/bin/bash",
      "args": ["--login"]
    }
  }
}
```

### `.code-workspace` File-Based Projects (Multi-Root Workspaces)

A `.code-workspace` file is a JSON file you open with `File > Open Workspace from File`. It can contain multiple root folders and a centralized `settings` block. This is useful for monorepos, projects that span multiple related directories, or when you want to share a workspace configuration without affecting the repository's `.vscode/settings.json`.

A workspace file has this structure:

```json
{
  "folders": [
    {
      "path": ".",
      "name": "Main Project"
    },
    {
      "path": "../shared-lib",
      "name": "Shared Library"
    },
    {
      "path": "../scripts",
      "name": "Scripts"
    }
  ],
  "settings": {
    "terminal.integrated.cwd": "${workspaceFolder:Main Project}",
    "python.defaultInterpreterPath": "${workspaceFolder:Main Project}/.venv/bin/python",
    "python.terminal.activateEnvironment": true
  },
  "extensions": {
    "recommendations": [
      "ms-python.python",
      "ms-python.vscode-pylance",
      "timonwong.shellcheck"
    ]
  }
}
```

### The `${workspaceFolder}` Variable in Multi-Root Workspaces

In a multi-root workspace, `${workspaceFolder}` becomes ambiguous. VSCode resolves it to the folder containing the currently active file. This can cause unexpected terminal behavior if you switch between files in different root folders.

To be explicit, use the named folder syntax: `${workspaceFolder:FolderName}`, where `FolderName` matches the `name` field in your `.code-workspace` file's `folders` array.

```json
{
  "settings": {
    "terminal.integrated.cwd": "${workspaceFolder:Main Project}",
    "python.defaultInterpreterPath": "${workspaceFolder:Main Project}/.venv/bin/python"
  }
}
```

### Per-Folder Settings in Multi-Root Workspaces

In a multi-root workspace, each folder can have its own `.vscode/settings.json`, and these are merged with the workspace-level settings (workspace settings take precedence over folder-level settings for most keys, but some keys like `python.defaultInterpreterPath` are folder-scoped).

The practical implication: if your multi-root workspace has two Python projects, each with its own `.venv`, put the interpreter path in each folder's `.vscode/settings.json`, not in the workspace-level `settings` block.

```
monorepo/
├── service-a/
│   ├── .venv/
│   └── .vscode/
│       └── settings.json   ← "python.defaultInterpreterPath": "${workspaceFolder}/.venv/bin/python"
├── service-b/
│   ├── .venv/
│   └── .vscode/
│       └── settings.json   ← "python.defaultInterpreterPath": "${workspaceFolder}/.venv/bin/python"
└── monorepo.code-workspace
```

### Terminal Behavior: New Terminal in Multi-Root Mode

When you run `Terminal: New Terminal` in multi-root mode, VSCode opens the terminal with its working directory set to the folder containing the currently active editor. If no editor is active, it falls back to the first folder listed in the workspace file. You can override this by setting `terminal.integrated.cwd` explicitly in the workspace settings, but this forces all new terminals to the same directory regardless of which file is active.

A pragmatic approach for multi-root workspaces: don't set `terminal.integrated.cwd` at the workspace level. Let VSCode use the context-aware default, and train yourself to `cd` where needed or use the "New Terminal in Active File's Directory" option (right-click in the Explorer).

---

## 7. Environment Variables

Getting environment variables right in VSCode's terminal is one of the more nuanced configuration areas, especially on macOS and Linux where GUI applications don't always inherit the same environment as a login shell.

### How the Terminal Inherits Variables

VSCode inherits its process environment from whatever launched it. If you launch VSCode from your desktop environment (a `.desktop` file or Dock icon), it gets a minimal GUI environment — not your shell's `PATH`-enriched interactive environment. If you launch it from an existing terminal session with `code .`, it inherits that terminal's full environment.

This is why many developers see missing commands in VSCode's terminal even though those commands work fine in a standalone terminal.

### The `env` Key in Terminal Profiles

Each terminal profile can include an `env` dictionary that is merged into the shell's environment:

```json
{
  "terminal.integrated.profiles.linux": {
    "bash": {
      "path": "/bin/bash",
      "args": ["--login"],
      "env": {
        "MY_CUSTOM_VAR": "some-value",
        "PYTHONDONTWRITEBYTECODE": "1"
      }
    }
  }
}
```

Set a variable to `null` to explicitly unset it (useful for unsetting variables inherited from the parent process):

```json
"env": {
  "UNWANTED_VAR": null
}
```

### The `terminal.integrated.env.<platform>` Setting

For environment variables that should apply to all terminal profiles, use the platform-specific env override:

```json
{
  "terminal.integrated.env.linux": {
    "EDITOR": "code --wait",
    "PYTHONSTARTUP": "${env:HOME}/.pythonstartup"
  },
  "terminal.integrated.env.osx": {
    "EDITOR": "code --wait"
  }
}
```

The `${env:VARNAME}` syntax resolves existing environment variable values at settings-load time — useful for extending `PATH` without hard-coding home directories:

```json
{
  "terminal.integrated.env.linux": {
    "PATH": "${env:HOME}/.local/bin:${env:PATH}"
  }
}
```

Be careful with `PATH` modifications here. Setting `PATH` in this block completely replaces the inherited `PATH` if you're not careful with `${env:PATH}`. Using a login shell (covered in Section 2) is usually a cleaner approach.

### The Correct Way to Set `PATH` for VSCode

Rather than fighting with VSCode's environment inheritance, set your `PATH` correctly in the shell startup files and use a login shell profile:

```bash
# ~/.bash_profile (or ~/.zprofile on macOS with zsh)
export PATH="$HOME/.local/bin:$HOME/.cargo/bin:/usr/local/bin:$PATH"
export PYENV_ROOT="$HOME/.pyenv"
export PATH="$PYENV_ROOT/bin:$PATH"
eval "$(pyenv init --path)"
```

```json
// settings.json
{
  "terminal.integrated.profiles.linux": {
    "bash": {
      "path": "/bin/bash",
      "args": ["--login"]
    }
  },
  "terminal.integrated.defaultProfile.linux": "bash"
}
```

This ensures that any terminal opened in VSCode sources the same startup files as your regular terminal, making the environments consistent.

---

## 8. Extensions That Interact with the Terminal

Several popular extensions inject behavior into the terminal or modify how the terminal interacts with your code. Understanding what each extension does helps you avoid configuration conflicts.

### Python Extension (`ms-python.python`)

This is the primary terminal-modifying extension for Python developers. Its terminal interactions include:

- **Automatic `.venv` activation** on terminal open (via `python.terminal.activateEnvironment`)
- **Injecting the `PYTHONPATH` variable** into the terminal environment based on your project structure
- **Running test commands** (pytest, unittest) in a new terminal instance
- **Providing the Python REPL** (`Ctrl+Shift+P` → *Python: Start REPL*)

The `PYTHONPATH` injection is worth understanding. The Python extension adds your workspace's source directories to `PYTHONPATH` in the terminal so that `import` statements work without a package install. The setting that controls this is:

```json
{
  "python.analysis.extraPaths": ["./src", "./lib"]
}
```

However, this primarily affects the language server (Pylance) and the debugger. For the terminal itself, you may need to explicitly set `PYTHONPATH`:

```json
{
  "terminal.integrated.env.linux": {
    "PYTHONPATH": "${workspaceFolder}/src"
  }
}
```

### Pylance (`ms-python.vscode-pylance`)

Pylance is the language server and does not directly inject into the terminal, but it reads the same interpreter setting. The key interaction is that Pylance's import resolution should match what the terminal would find. If you see Pylance reporting import errors for packages that are installed in your `.venv`, the issue is usually that Pylance is using a different interpreter than your terminal. Confirm both point to the same `.venv` via `Ctrl+Shift+P` → **Python: Select Interpreter**.

### GitLens (`eamodio.gitlens`)

GitLens doesn't inject into the terminal directly but it does open terminal commands for certain actions (like interactive rebase). These terminals use the default profile. Ensure your default profile has `git` on `PATH`.

### ShellCheck Extension (`timonwong.shellcheck`)

ShellCheck is a static analysis tool for shell scripts. The extension needs `shellcheck` on `PATH` in VSCode's extension host environment (not the terminal). Install it at the system level:

```bash
# Debian/Ubuntu
sudo apt install shellcheck

# macOS
brew install shellcheck

# Or via pip (less recommended)
pip install shellcheck-py
```

Configure the extension to use a specific binary if you have it in a non-standard location:

```json
{
  "shellcheck.executablePath": "/usr/local/bin/shellcheck",
  "shellcheck.run": "onSave",
  "shellcheck.enable": true
}
```

### Remote - SSH / Remote - WSL / Dev Containers

These Microsoft remote development extensions fundamentally change the terminal's context. When connected to a remote, the terminal runs on the **remote machine**, not your local machine. This means:

- All shell profiles, environment variables, and `.venv` paths must exist on the remote.
- Your local `settings.json` still applies to the UI, but terminal profiles are overridden to use the remote machine's shells.
- `.vscode/settings.json` in the repository is used on the remote, which is why portable paths (`${workspaceFolder}`) matter so much.

When connected via Remote - SSH, VSCode installs a small server on the remote host. The terminal is a shell on that host. Configure your remote shell startup files as you would for any server.

### GitHub Copilot

Copilot injects a terminal suggestion feature (in-terminal completions for shell commands). This can interfere with custom shell completions. If you find Copilot's suggestions competing with your shell's `tab` completions, adjust:

```json
{
  "github.copilot.editor.enableAutoCompletions": true,
  "terminal.integrated.suggest.enabled": false
}
```

The `terminal.integrated.suggest.enabled` setting controls VSCode's own built-in terminal completions feature, which is separate from Copilot but occupies the same keyspace.

### Task Runner Extensions

Extensions like **Task Explorer** and **NPM Scripts** add sidebar panels that run commands in new terminals. These terminals inherit the default profile. If you use these extensions, ensure your default profile has all needed tools on `PATH`.

### Extension Host Environment vs Terminal Environment

An important distinction: extensions run in the **extension host process**, which has the same environment as VSCode itself (inherited from the launcher). The terminal runs as a separate child process of the shell. This means:

- A tool that an extension calls directly (like `shellcheck`, `pylint`, `black`) needs to be accessible from the extension host's `PATH`.
- A tool you run manually in the terminal needs to be accessible from the shell's `PATH` (after startup files are sourced).
- These two environments can differ, especially on macOS.

If a formatter or linter fails with "command not found" in the VSCode status bar but works when you run it manually in the terminal, the tool is on your shell's `PATH` but not the extension host's `PATH`. The fix: launch VSCode from the terminal (`code .`) rather than from the GUI, or add the tool's directory to the system-wide `PATH`.

---

## 9. Perl and Shell Script Projects

### Shell (Bash) Projects

For projects consisting primarily of shell scripts, several configuration areas deserve attention.

**Setting the default shell for linting and execution:** VSCode doesn't have a dedicated Bash extension from a major vendor, but the combination of **ShellCheck** (static analysis) and **Bash Language Server** (`mads-hartmann.bash-ide-vscode`) provides a solid environment.

```json
{
  "bashIde.shellcheckPath": "shellcheck",
  "bashIde.shfmt.path": "shfmt",
  "bashIde.enableSourceErrorDiagnostics": true,
  "[shellscript]": {
    "editor.defaultFormatter": "mads-hartmann.bash-ide-vscode",
    "editor.formatOnSave": true
  }
}
```

Install `shfmt` for formatting:

```bash
# macOS
brew install shfmt

# Go (any platform)
go install mvdan.cc/sh/v3/cmd/shfmt@latest

# Or grab the binary from GitHub releases
```

**Running scripts from the terminal:** For shell scripts, the terminal is the primary execution environment. Configure a run shortcut using a task (see Section 10) or simply use the terminal directly. The shebang line in your scripts matters:

```bash
#!/usr/bin/env bash
```

Using `/usr/bin/env bash` rather than `/bin/bash` is more portable and is a good habit when your team may work across different Unix systems.

**ShellCheck directives in source:** For shell scripts that shellcheck flags with false positives, use inline directives rather than disabling the extension:

```bash
# shellcheck disable=SC2086
eval $SOME_COMMAND   # intentionally unquoted

# shellcheck source=./lib/utils.sh
source ./lib/utils.sh
```

### Perl Projects

Perl support in VSCode is provided by the **Perl Language Server** extension (`richterger.perl`).

**Installing the language server:**

```bash
cpan Perl::LanguageServer
# or
cpanm Perl::LanguageServer
```

**Configuration for the Perl extension:**

```json
{
  "perl.enable": true,
  "perl.perlCmd": "/usr/bin/perl",
  "perl.perlArgs": ["-Ilib"],
  "perl.sshAddr": "",
  "perl.debugAdapterPort": "13603",
  "[perl]": {
    "editor.tabSize": 4,
    "editor.insertSpaces": true
  }
}
```

**Perl in the terminal:** Perl projects often use `cpanm` or `carton` for dependency management. The equivalent of a Python `.venv` in Perl is a `local::lib` environment or a `local/` directory managed by Carton.

For Carton-based projects, activate the local library in the terminal by adding a workspace-specific terminal startup:

```json
{
  "terminal.integrated.env.linux": {
    "PERL5LIB": "${workspaceFolder}/local/lib/perl5",
    "PATH": "${workspaceFolder}/local/bin:${env:PATH}"
  }
}
```

Or source a setup script from the workspace's terminal profile:

```json
{
  "terminal.integrated.profiles.linux": {
    "perl-project": {
      "path": "/bin/bash",
      "args": ["--login", "--rcfile", "${workspaceFolder}/.vscode/perl-setup.sh"]
    }
  }
}
```

Where `.vscode/perl-setup.sh` might look like:

```bash
# .vscode/perl-setup.sh
source ~/.bashrc
eval "$(perl -I$HOME/perl5/lib/perl5 -Mlocal::lib)"
export PERL5LIB="${WORKSPACE_FOLDER}/local/lib/perl5:${PERL5LIB}"
export PATH="${WORKSPACE_FOLDER}/local/bin:${PATH}"
```

Note that `${workspaceFolder}` is a VSCode variable and is not available inside shell scripts — the environment variable in a shell script context would be `$WORKSPACE_FOLDER` which VSCode doesn't automatically set. An alternative approach is to use the `env` block in the profile to pass `WORKSPACE_FOLDER`:

```json
{
  "terminal.integrated.profiles.linux": {
    "perl-project": {
      "path": "/bin/bash",
      "args": ["--login"],
      "env": {
        "PERL5LIB": "${workspaceFolder}/local/lib/perl5",
        "PATH": "${workspaceFolder}/local/bin:${env:PATH}"
      }
    }
  }
}
```

---

## 10. Tasks and Terminal Automation

VSCode's task system lets you define commands that run in the integrated terminal, triggered by keyboard shortcut, from the Command Palette, or automatically on folder open.

### Anatomy of `tasks.json`

Tasks are defined in `.vscode/tasks.json`:

```json
{
  "version": "2.0.0",
  "tasks": [
    {
      "label": "Run Python Script",
      "type": "shell",
      "command": "${workspaceFolder}/.venv/bin/python",
      "args": ["${file}"],
      "group": "build",
      "presentation": {
        "echo": true,
        "reveal": "always",
        "focus": false,
        "panel": "shared",
        "showReuseMessage": false,
        "clear": true
      },
      "options": {
        "cwd": "${workspaceFolder}",
        "env": {
          "PYTHONPATH": "${workspaceFolder}/src"
        }
      }
    }
  ]
}
```

The `presentation` block controls how the terminal panel behaves:
- `panel: "shared"` reuses an existing terminal; `"new"` creates a new one each time; `"dedicated"` uses a terminal dedicated to this task.
- `clear: true` clears the terminal before each run.
- `reveal: "always"` brings the terminal panel into focus; `"silent"` only reveals on errors.

### Practical Task Examples

**Run pytest with the workspace `.venv`:**

```json
{
  "label": "pytest",
  "type": "shell",
  "command": "${workspaceFolder}/.venv/bin/pytest",
  "args": [
    "${workspaceFolder}/tests",
    "-v",
    "--tb=short"
  ],
  "group": {
    "kind": "test",
    "isDefault": true
  },
  "presentation": {
    "panel": "dedicated",
    "clear": true,
    "reveal": "always"
  },
  "problemMatcher": "$python"
}
```

**Run a bash linting task with ShellCheck:**

```json
{
  "label": "shellcheck all",
  "type": "shell",
  "command": "find ${workspaceFolder} -name '*.sh' -print0 | xargs -0 shellcheck",
  "group": "build",
  "presentation": {
    "panel": "shared",
    "reveal": "always",
    "clear": true
  }
}
```

**Activate .venv and run a script:**

```json
{
  "label": "activate and run",
  "type": "shell",
  "command": "source ${workspaceFolder}/.venv/bin/activate && python ${file}",
  "options": {
    "shell": {
      "executable": "/bin/bash",
      "args": ["-l", "-c"]
    }
  }
}
```

The `options.shell` override tells VSCode to use this specific shell to execute the command string, which is important when the command uses shell-specific syntax like `source`.

### Default Build and Test Tasks

Assign a task as the default build task to run it with `Ctrl+Shift+B`:

```json
{
  "label": "build",
  "type": "shell",
  "command": "make",
  "group": {
    "kind": "build",
    "isDefault": true
  }
}
```

And a default test task to run with `Ctrl+Shift+P` → **Tasks: Run Test Task**:

```json
{
  "group": {
    "kind": "test",
    "isDefault": true
  }
}
```

### Background Tasks and Problem Matchers

For file-watching tasks (e.g., `pytest --watch`, `webpack --watch`), configure as a background task with a problem matcher so VSCode knows when the task is "done" initializing:

```json
{
  "label": "pytest watch",
  "type": "shell",
  "command": "${workspaceFolder}/.venv/bin/ptw -- -v",
  "isBackground": true,
  "problemMatcher": {
    "owner": "python",
    "pattern": {
      "regexp": "^(FAILED|ERROR)\\s+(.+)::(.+)$",
      "file": 2,
      "message": 3
    },
    "background": {
      "activeOnStart": true,
      "beginsPattern": "^=+ test session starts =+$",
      "endsPattern": "^=+ (\\d+ passed|\\d+ failed)"
    }
  }
}
```

---

## 11. Terminal Keybindings and Productivity

### Default Terminal Keybindings

Familiarizing yourself with the default bindings saves significant time:

| Action | Shortcut |
|---|---|
| New terminal | `` Ctrl+Shift+` `` |
| Toggle terminal focus | `` Ctrl+` `` |
| Kill terminal | `Ctrl+Shift+P` → *Kill Terminal* |
| Split terminal | `Ctrl+Shift+5` |
| Navigate between terminal tabs | `Ctrl+PageUp` / `Ctrl+PageDown` |
| Scroll up / down | `Ctrl+Shift+Up` / `Ctrl+Shift+Down` |
| Scroll to top / bottom | `Ctrl+Home` / `Ctrl+End` |
| Clear terminal | `Ctrl+K` (when terminal has focus) |
| Send `Ctrl+C` | `Ctrl+C` (standard) |
| Run selected text in terminal | `Ctrl+Shift+P` → *Terminal: Run Selected Text in Active Terminal* |

### Custom Keybindings for Terminal Actions

Add these to your `keybindings.json` (`Ctrl+Shift+P` → **Preferences: Open Keyboard Shortcuts (JSON)**):

```json
[
  {
    "key": "ctrl+shift+t",
    "command": "workbench.action.terminal.new",
    "when": "terminalIsOpen"
  },
  {
    "key": "ctrl+alt+t",
    "command": "workbench.action.terminal.toggleTerminal"
  },
  {
    "key": "ctrl+shift+enter",
    "command": "workbench.action.terminal.runSelectedText",
    "when": "editorTextFocus"
  },
  {
    "key": "ctrl+shift+k",
    "command": "workbench.action.terminal.clear",
    "when": "terminalFocus"
  }
]
```

### Running Code from the Editor

Beyond tasks, you can send code directly from the editor to the terminal:

- **Run Selected Text** (`Ctrl+Shift+P` → *Terminal: Run Selected Text in Active Terminal*) — sends the highlighted text to the active terminal as if you typed it.
- **Run Active File in Terminal** — the Python extension adds this as a right-click option.
- **REPL workflows** — for Python, open a REPL with `Ctrl+Shift+P` → *Python: Start REPL*, then send selections to it with the **Jupyter** extension's "Run Selection in Interactive Window" feature, which provides a more notebook-like experience if desired.

### Terminal Sticky Scroll

A newer VSCode feature, sticky scroll in the terminal keeps the most recently run command visible at the top of the terminal viewport as you scroll through output:

```json
{
  "terminal.integrated.stickyScroll.enabled": true
}
```

This feature relies on shell integration being active.

---

## 12. Troubleshooting Common Terminal Issues

### "Command not found" for tools that work in a standalone terminal

**Diagnosis:** The shell's startup files aren't being sourced, usually because VSCode is opening a non-login, non-interactive shell.

**Fix:** Add `--login` (bash) or `-l` (zsh) to your terminal profile's `args`. On macOS especially, this is almost always necessary.

```json
{
  "terminal.integrated.profiles.osx": {
    "zsh": {
      "path": "/bin/zsh",
      "args": ["-l"]
    }
  }
}
```

### `.venv` is not being activated on terminal open

Work through this sequence:

1. Confirm the Python interpreter is correctly selected (`Ctrl+Shift+P` → **Python: Select Interpreter**) and shows the `.venv` interpreter.
2. Confirm `python.terminal.activateEnvironment` is `true`.
3. Open a new terminal (don't reuse an existing one) — activation only fires on terminal creation.
4. Check if shell integration is working (look for the command gutter decorations).
5. Check the Python extension output log: `Ctrl+Shift+P` → **Python: Show Output**.

### Shell integration is not activating

```json
{
  "terminal.integrated.shellIntegration.enabled": true
}
```

If still not working, check whether your shell's rc file exits early (common in some configurations):

```bash
# If this is at the top of your .bashrc, it will prevent shell integration injection
[ -z "$PS1" ] && return
```

Change the guard to be more specific:

```bash
# Only skip interactive setup for truly non-interactive shells
[[ $- != *i* ]] && return
```

### Terminal opens in the wrong directory

Check `terminal.integrated.cwd`. If it's not set, the terminal defaults to the workspace root. If it is set to a path that doesn't exist, the terminal falls back to the home directory with no warning.

```json
{
  "terminal.integrated.cwd": "${workspaceFolder}"
}
```

### Environment variables set in `settings.json` don't appear in the terminal

Remember that `terminal.integrated.env.<platform>` is merged with the shell's own environment. If the shell's startup files overwrite a variable you set in settings, your settings value will be overridden. Set the variable in the startup file instead, or set it after the shell init:

```json
{
  "terminal.integrated.profiles.linux": {
    "bash": {
      "path": "/bin/bash",
      "args": ["--login"],
      "env": {
        "MY_VAR": "value"
      }
    }
  }
}
```

Variables in the `env` block are set in the process environment **before** the shell starts. The shell's startup files can then read, use, or override them.

### Multiple Python interpreters being used inconsistently

In a multi-root workspace, each folder's interpreter is set independently. If you see inconsistent linting, test running, or terminal activation, check each folder's `.vscode/settings.json` to confirm they each specify the correct interpreter for their `.venv`.

### Tasks fail with "spawn /bin/bash ENOENT" or similar

The `shell.executable` in your task's options points to a non-existent shell binary. Either specify the full path or remove the `options.shell` override to use the default profile's shell.

### Performance: Terminal is slow or laggy

```json
{
  "terminal.integrated.gpuAcceleration": "canvas",
  "terminal.integrated.rendererType": "dom"
}
```

If the terminal is slow when connected to a remote (SSH or WSL), the latency is likely network-related rather than a VSCode configuration issue. For WSL, ensure you're using WSL 2 rather than WSL 1, as the I/O performance difference is significant.

---

## Appendix: Quick Reference — Complete Terminal Settings Snapshot

The following is a composite `settings.json` showing well-considered defaults for a Python-primary development environment. Apply what's relevant to your user settings and tune project-specific items in `.vscode/settings.json`.

```json
{
  // --- Shell Selection ---
  "terminal.integrated.defaultProfile.linux": "bash",
  "terminal.integrated.defaultProfile.osx": "zsh",

  // --- Terminal Profiles ---
  "terminal.integrated.profiles.linux": {
    "bash": {
      "path": "/bin/bash",
      "args": ["--login"],
      "icon": "terminal-bash"
    }
  },
  "terminal.integrated.profiles.osx": {
    "zsh": {
      "path": "/bin/zsh",
      "args": ["-l"],
      "icon": "terminal"
    }
  },

  // --- Appearance ---
  "terminal.integrated.fontFamily": "'JetBrains Mono', monospace",
  "terminal.integrated.fontSize": 14,
  "terminal.integrated.lineHeight": 1.2,
  "terminal.integrated.cursorStyle": "line",
  "terminal.integrated.cursorBlinking": true,
  "terminal.integrated.gpuAcceleration": "auto",

  // --- Behavior ---
  "terminal.integrated.scrollback": 10000,
  "terminal.integrated.confirmOnExit": "hasChildProcesses",
  "terminal.integrated.tabs.enabled": true,
  "terminal.integrated.tabs.location": "right",
  "terminal.integrated.persistentSessionReviveProcess": "onExitAndWindowClose",
  "terminal.integrated.cwd": "${workspaceFolder}",

  // --- Shell Integration ---
  "terminal.integrated.shellIntegration.enabled": true,
  "terminal.integrated.shellIntegration.decorationsEnabled": "both",
  "terminal.integrated.stickyScroll.enabled": true,

  // --- Python ---
  "python.terminal.activateEnvironment": true,
  "python.terminal.activateEnvInCurrentTerminal": false,
  "python.defaultInterpreterPath": "${workspaceFolder}/.venv/bin/python",
  "python.envFile": "${workspaceFolder}/.env"
}
```

## Guide to Tasks




## Variables that can be used in tasks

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

I hope this complete list helps you configure your VS Code tasks and debugger more effectively. Let me know if you have any other questions about using these variables!Here is a complete reference of all the predefined variables supported in VS Code for use in `tasks.json` and `launch.json` files:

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



---

## VSCode Tasks Table of Contents

1. [Understanding Tasks in VSCode](#1-understanding-tasks-in-vscode)
2. [The `tasks.json` File](#2-the-tasksjson-file)
3. [Task Types](#3-task-types)
4. [Complete Task Property Reference](#4-complete-task-property-reference)
5. [The `presentation` Block](#5-the-presentation-block)
6. [Shell Tasks In Depth](#6-shell-tasks-in-depth)
7. [Running Shell Scripts](#7-running-shell-scripts)
8. [Problem Matchers](#8-problem-matchers)
9. [Task Groups](#9-task-groups)
10. [Compound Tasks and Dependencies](#10-compound-tasks-and-dependencies)
11. [Input Variables](#11-input-variables)
12. [Background Tasks](#12-background-tasks)
13. [Run Options and Instance Control](#13-run-options-and-instance-control)
14. [Auto-Detected Tasks](#14-auto-detected-tasks)
15. [Multi-Root Workspace Tasks](#15-multi-root-workspace-tasks)
16. [Integrating Tasks with `launch.json`](#16-integrating-tasks-with-launchjson)
17. [VSCode Variables Cheat Sheet](#17-vscode-variables-cheat-sheet)
18. [Real-World Examples and Patterns](#18-real-world-examples-and-patterns)
19. [Troubleshooting](#19-troubleshooting)

---

## 1. Understanding Tasks in VSCode

A VSCode **task** is a named, configurable command that runs in the integrated terminal (or as a background process). Tasks exist to automate repetitive development operations — building, linting, testing, formatting, deploying — without leaving the editor.

For developers coming from other editors or IDE environments, VSCode tasks occupy the same conceptual space as Makefile targets, npm scripts, or Rake tasks. The key differences are that tasks are defined in JSON, deeply integrated with the editor's UI, and have first-class access to editor state through a rich set of substitution variables.

### Why Use Tasks Instead of Just Typing Commands?

The case for tasks over ad-hoc terminal commands becomes clear when you consider what tasks provide:

- **Reproducibility**: Tasks committed in `.vscode/tasks.json` mean every team member runs the same commands with the same flags and the same working directory.
- **Problem matching**: Tasks can parse command output and populate the Problems panel with clickable errors that jump directly to the offending source line.
- **Keyboard shortcuts**: Any task can be bound to a key, reducing context switches.
- **Dependency chains**: Tasks can declare other tasks as dependencies, enabling ordered pipelines.
- **Editor integration**: Tasks can be wired to the `preLaunchTask` hook in `launch.json`, so debugging automatically compiles or sets up the environment first.
- **Variable substitution**: Tasks receive live editor state — the current file path, the selected text, the current line number — without any shell scripting to discover those values.

### How Tasks Execute

Tasks of type `shell` run their command inside a shell process spawned by VSCode, using whichever terminal profile is configured as the default (or an explicitly specified shell). The output appears in a dedicated terminal panel. Tasks of type `process` bypass the shell and spawn the executable directly, which is faster and avoids shell quoting complications but sacrifices shell features like pipes, redirects, and glob expansion.

---

## 2. The `tasks.json` File

### Location

Tasks are defined in `.vscode/tasks.json` inside your project folder. In a `.code-workspace` multi-root setup, you can also place tasks inside the workspace file's `tasks` block (covered in [Section 15](#15-multi-root-workspace-tasks)).

The `.vscode/` directory should generally be committed to source control so that all contributors share the same task definitions. Keep secrets and machine-specific paths out of `tasks.json` by using environment variables and VSCode substitution variables rather than hard-coded values.

### Creating the File

The fastest way to create `tasks.json` is through the Command Palette:

`Ctrl+Shift+P` → **Tasks: Configure Task** → **Create tasks.json file from template**

VSCode will offer templates for common build systems (MSBuild, Maven, gulp, etc.). For shell and Python projects, choose **Others** to get a minimal starting template.

Alternatively, create `.vscode/tasks.json` by hand — there is no magic initialization required.

### Minimal Valid Structure

```json
{
  "version": "2.0.0",
  "tasks": []
}
```

The `"version": "2.0.0"` field is required and must be exactly this string. The older version `"0.1.0"` is deprecated and should not be used in new files.

### A First Complete Example

```json
{
  "version": "2.0.0",
  "tasks": [
    {
      "label": "say hello",
      "type": "shell",
      "command": "echo 'Hello from ${workspaceFolder}'",
      "presentation": {
        "reveal": "always",
        "panel": "shared"
      }
    }
  ]
}
```

Run this with `Ctrl+Shift+P` → **Tasks: Run Task** → **say hello**.

---

## 3. Task Types

The `type` property determines how VSCode executes the task's `command`.

### `shell`

The command string is passed to a shell for evaluation. This means you get full shell semantics: pipes, redirects, glob expansion, variable substitution, conditionals, and multi-statement commands joined with `&&`, `||`, or `;`.

```json
{
  "type": "shell",
  "command": "find . -name '*.py' | xargs pylint && echo 'Lint passed'"
}
```

The shell used is the configured default terminal profile, unless overridden with `options.shell`.

### `process`

The `command` value is treated as an executable path and executed directly, bypassing the shell. Arguments in the `args` array are passed to the process without shell interpretation.

```json
{
  "type": "process",
  "command": "/usr/bin/python3",
  "args": ["-m", "pytest", "${workspaceFolder}/tests", "-v"]
}
```

This is strictly safer for arguments containing spaces or special characters because there is no shell interpolation step. However, you cannot use pipes, redirects, or shell built-ins.

### `npm`, `grunt`, `gulp`, `jake`

These are task provider types supplied by extensions or VSCode itself for specific ecosystems. They auto-detect scripts from config files (`package.json`, `Gruntfile.js`, etc.) and create tasks from them. For Python and shell projects you will rarely use these, but understanding they exist helps when a colleague's project loads unexpected tasks.

---

## 4. Complete Task Property Reference

The following is a comprehensive reference for every property a task definition can contain.

### Top-Level Task Properties

| Property | Type | Required | Description |
|---|---|---|---|
| `label` | string | **yes** | The display name shown in menus and used by `dependsOn` references. Must be unique within the file. |
| `type` | string | **yes** | Execution type: `"shell"`, `"process"`, or a task provider type. |
| `command` | string | **yes** | The command to execute, or the path to the executable. |
| `args` | string[] | no | Array of arguments passed to the command. Preferred over embedding args in `command` for type `process`. Also valid for `shell` (appended after the command string). |
| `group` | string or object | no | Assigns the task to a group (`build`, `test`, `none`, `clean`). Use object form to set as default. |
| `presentation` | object | no | Controls terminal panel behavior. See [Section 5](#5-the-presentation-block). |
| `options` | object | no | Shell, environment, and working directory overrides. |
| `problemMatcher` | string, object, or array | no | Pattern(s) for parsing output into editor diagnostics. See [Section 8](#8-problem-matchers). |
| `dependsOn` | string or string[] | no | Labels of tasks that must complete before this task runs. |
| `dependsOrder` | string | no | `"parallel"` (default) or `"sequence"` — controls whether `dependsOn` tasks run together or in order. |
| `runOptions` | object | no | Controls re-run behavior, trigger conditions, and instance limits. See [Section 13](#13-run-options-and-instance-control). |
| `isBackground` | boolean | no | If `true`, signals that the task runs indefinitely (a watcher). Required for background task problem matchers. |
| `promptOnClose` | boolean | no | If `true`, prompts the user when closing VSCode while this background task is running. |
| `detail` | string | no | A secondary description shown in the task picker UI beneath the label. |

### The `options` Object

```json
{
  "options": {
    "cwd": "${workspaceFolder}/src",
    "env": {
      "MY_VAR": "some-value",
      "DEBUG": "true",
      "PATH": "${env:HOME}/.local/bin:${env:PATH}"
    },
    "shell": {
      "executable": "/bin/bash",
      "args": ["-l", "-c"]
    }
  }
}
```

`cwd` sets the working directory for the task's process. Defaults to `${workspaceFolder}`.

`env` is merged into the shell's environment. Values here override inherited environment variables. Set a value to `null` to explicitly unset an inherited variable.

`shell` overrides the shell used for this specific task, independent of the default terminal profile. The `executable` is the path to the shell binary. The `args` are the arguments passed to the shell before the command string — for bash and zsh, `["-c"]` passes the command as a string argument; `["-l", "-c"]` additionally sources the login startup files.

---

## 5. The `presentation` Block

The `presentation` object controls how the task uses the terminal panel. These settings have a large impact on workflow comfort.

```json
{
  "presentation": {
    "echo": true,
    "reveal": "always",
    "revealProblems": "onProblem",
    "focus": false,
    "panel": "shared",
    "showReuseMessage": false,
    "clear": true,
    "close": false,
    "group": "my-group"
  }
}
```

### `echo`

**Type:** `boolean` | **Default:** `true`

Whether VSCode prints the command being run into the terminal before executing it. Set to `false` for cleaner output, especially in multi-step compound tasks.

### `reveal`

**Type:** `"always" | "silent" | "never"` | **Default:** `"always"`

- `"always"` — the terminal panel is shown and brought to front whenever the task runs.
- `"silent"` — the panel is shown only if the task produces output that matches a problem matcher pattern; otherwise it stays hidden.
- `"never"` — the panel is never revealed automatically, even if the task fails. Useful for background utility tasks.

### `revealProblems`

**Type:** `"onProblem" | "never" | "always"` | **Default:** `"never"`

Controls whether the Problems panel (not the terminal panel) is revealed when the task produces diagnostics. Set to `"onProblem"` to automatically jump to the Problems panel when errors are detected.

### `focus`

**Type:** `boolean` | **Default:** `false`

Whether the terminal panel steals keyboard focus when revealed. `false` lets you start a task without losing focus on your editor. Set to `true` for interactive tasks where you need to provide input immediately.

### `panel`

**Type:** `"shared" | "dedicated" | "new"` | **Default:** `"shared"`

- `"shared"` — the task reuses an existing terminal panel; output from multiple tasks is interleaved. This is fine for one-shot commands.
- `"dedicated"` — VSCode maintains one terminal panel that is exclusively for this task. It is reused on subsequent runs but not shared with other tasks.
- `"new"` — a brand new terminal is created every time the task runs. Can accumulate many terminal instances over the course of a work session.

For most build and test tasks, `"dedicated"` combined with `"clear": true` provides the cleanest experience: you always see only the latest run's output in a consistent panel.

### `showReuseMessage`

**Type:** `boolean` | **Default:** `true`

Controls whether VSCode shows the message "Terminal will be reused by tasks, press any key to close it." at the bottom of a completed task's terminal. Set to `false` to suppress this message.

### `clear`

**Type:** `boolean` | **Default:** `false`

Whether to clear the terminal before each task run. Highly recommended for `"dedicated"` panel tasks to avoid confusion between runs.

### `close`

**Type:** `boolean` | **Default:** `false`

Whether to close the terminal automatically when the task exits successfully. Useful for very short utility tasks where you don't need to inspect output.

### `group` (presentation group)

**Type:** `string`

Groups task terminals under a shared panel heading in the terminal tabs list. Unrelated to the task execution group. This is purely a visual grouping for the terminal tabs UI.

---

## 6. Shell Tasks In Depth

Understanding how VSCode constructs and executes shell commands is essential for writing tasks that behave predictably.

### How the Command Is Assembled

For a `shell` type task, VSCode combines `command` and `args` into a single string and passes it to the shell. The assembly depends on the platform:

- On Unix, the shell is invoked as `sh -c "COMMAND ARGS"` (or the configured shell with its configured args).
- On Windows with PowerShell, the command is wrapped as `powershell -Command "COMMAND ARGS"`.

When you use the `args` array with a shell task, VSCode must quote arguments before passing them. The quoting strategy is controlled by:

```json
{
  "args": [
    { "value": "path/with spaces/file.py", "quoting": "strong" }
  ]
}
```

The `quoting` property for an argument can be:
- `"weak"` — wraps in double quotes (allows variable expansion inside the argument)
- `"strong"` — wraps in single quotes (no expansion; treated as a literal string)
- `"escape"` — escapes special characters with a backslash (or backtick on PowerShell)

When you pass plain strings in `args`, VSCode applies the shell's default quoting, which may not handle spaces correctly. For paths or arguments that may contain spaces, use the object form.

### Choosing Between `command` with Embedded Args vs Separate `args`

For `shell` tasks running complex pipelines, it's often cleaner to put everything in `command`:

```json
{
  "type": "shell",
  "command": "cd ${workspaceFolder}/src && source ../.venv/bin/activate && python -m pytest tests/ -v --tb=short 2>&1 | tee /tmp/test-output.log"
}
```

For `process` tasks, or for `shell` tasks with simple commands where you want clear argument separation:

```json
{
  "type": "process",
  "command": "${workspaceFolder}/.venv/bin/pytest",
  "args": [
    "${workspaceFolder}/tests",
    "-v",
    "--tb=short",
    "-k", "${input:testFilter}"
  ]
}
```

### Overriding the Shell for a Single Task

The default shell is determined by your terminal profile settings. You can override it per-task using `options.shell`. This is important when a task uses bash-specific syntax but your default profile is zsh (or vice versa), and critical on cross-platform projects:

```json
{
  "label": "bash-specific task",
  "type": "shell",
  "command": "source .venv/bin/activate && [[ -f .env ]] && set -a && source .env && set +a && python app.py",
  "options": {
    "shell": {
      "executable": "/bin/bash",
      "args": ["-l", "-c"]
    }
  }
}
```

The `args` array here becomes the flags passed to the shell before the command. For bash and zsh, `["-c"]` is the minimum required (the `-c` flag tells the shell that the next argument is the command string to execute). Adding `-l` sources login startup files, which is usually needed to ensure tools like `python`, `node`, `cargo`, etc., are on `PATH`.

### Multi-Line Commands

For complex tasks, embedding a long pipeline in a JSON string becomes hard to read. Use an array for the command to break across lines — VSCode joins the array elements with newlines before passing to the shell:

```json
{
  "label": "build and test",
  "type": "shell",
  "command": [
    "set -e",
    "echo '--- Building ---'",
    "make build",
    "echo '--- Running Tests ---'",
    "make test",
    "echo '--- Done ---'"
  ],
  "options": {
    "shell": {
      "executable": "/bin/bash",
      "args": ["-c"]
    }
  }
}
```

> **Note:** When `command` is an array, VSCode joins the elements with newlines and passes the result as a single string to `shell -c`. This only works correctly if your shell treats newlines as command separators (bash and zsh do). The `set -e` at the start ensures the whole block fails fast on the first error.

---

## 7. Running Shell Scripts

Running a shell script file from a task is one of the most common patterns, especially for build systems that predate VSCode or that need to be runnable both from the editor and from CI pipelines.

### Basic Script Execution

```json
{
  "label": "run deploy script",
  "type": "shell",
  "command": "${workspaceFolder}/scripts/deploy.sh",
  "options": {
    "cwd": "${workspaceFolder}"
  },
  "presentation": {
    "panel": "dedicated",
    "reveal": "always",
    "clear": true
  }
}
```

The script must be executable (`chmod +x scripts/deploy.sh`). If it may not be, invoke it explicitly through the shell:

```json
{
  "command": "/bin/bash ${workspaceFolder}/scripts/deploy.sh"
}
```

### Passing Arguments to Scripts

Arguments can reference VSCode variables, making tasks highly contextual:

```json
{
  "label": "process current file",
  "type": "shell",
  "command": "${workspaceFolder}/scripts/process.sh",
  "args": [
    "${file}",
    "--output-dir", "${fileDirname}/output",
    "--verbose"
  ],
  "options": {
    "shell": {
      "executable": "/bin/bash",
      "args": ["-l", "-c"]
    }
  }
}
```

Inside `process.sh`, `$1` receives the absolute path of the currently open file, and `$2` the `--output-dir` flag value.

### Passing the Workspace Folder to a Script

VSCode variables are not environment variables. Inside a script invoked by a task, `$workspaceFolder` will be empty unless you explicitly pass it. The cleanest approach is to pass it as an argument:

```json
{
  "label": "setup environment",
  "type": "shell",
  "command": "/bin/bash ${workspaceFolder}/scripts/setup.sh ${workspaceFolder}"
}
```

```bash
#!/usr/bin/env bash
# scripts/setup.sh
WORKSPACE_DIR="$1"
echo "Setting up in: ${WORKSPACE_DIR}"
python3 -m venv "${WORKSPACE_DIR}/.venv"
"${WORKSPACE_DIR}/.venv/bin/pip" install -r "${WORKSPACE_DIR}/requirements.txt"
```

Alternatively, set it as an environment variable via `options.env`:

```json
{
  "options": {
    "env": {
      "WORKSPACE_DIR": "${workspaceFolder}",
      "PROJECT_NAME": "${workspaceFolderBasename}"
    }
  }
}
```

### Script with Sourced Virtual Environment

A common pattern for Python projects: a task that activates the `.venv` and then runs a script, so the script has access to the project's installed packages:

```json
{
  "label": "run with venv",
  "type": "shell",
  "command": "source ${workspaceFolder}/.venv/bin/activate && ${workspaceFolder}/scripts/run.sh",
  "options": {
    "shell": {
      "executable": "/bin/bash",
      "args": ["-l", "-c"]
    },
    "cwd": "${workspaceFolder}"
  }
}
```

Or, more explicitly, by invoking the venv's Python directly — which avoids needing to `source activate` at all:

```json
{
  "label": "run python script",
  "type": "process",
  "command": "${workspaceFolder}/.venv/bin/python",
  "args": ["${workspaceFolder}/scripts/run.py"],
  "options": {
    "cwd": "${workspaceFolder}"
  }
}
```

### Using `#!/usr/bin/env` and Script Shebangs

When your task calls a script by path (not `bash script.sh`), the kernel reads the shebang line to determine the interpreter. This makes script portability the script's own concern rather than the task's:

```bash
#!/usr/bin/env bash       # Uses whatever bash is first on PATH
#!/usr/bin/env python3    # Uses whatever python3 is first on PATH
#!/usr/bin/env perl       # Uses whatever perl is first on PATH
```

For VSCode tasks that call such scripts, use the `process` type to avoid any shell quoting issues:

```json
{
  "label": "run perl migration",
  "type": "process",
  "command": "${workspaceFolder}/bin/migrate.pl",
  "args": ["--env", "development", "--dry-run"],
  "options": {
    "cwd": "${workspaceFolder}"
  }
}
```

### Collecting Script Output

To capture script output to a log file while also displaying it:

```json
{
  "label": "build with log",
  "type": "shell",
  "command": "${workspaceFolder}/scripts/build.sh 2>&1 | tee ${workspaceFolder}/build.log",
  "options": {
    "shell": {
      "executable": "/bin/bash",
      "args": ["-c"]
    }
  }
}
```

---

## 8. Problem Matchers

Problem matchers are patterns that VSCode uses to parse task terminal output and create entries in the **Problems** panel. A problem matcher turns raw compiler or linter output into clickable editor diagnostics — clicking an entry opens the relevant file at the exact line.

### Using a Built-In Problem Matcher

VSCode and its extensions ship with many pre-defined problem matchers. Reference them by name:

```json
{
  "label": "compile typescript",
  "type": "shell",
  "command": "tsc",
  "problemMatcher": "$tsc"
}
```

A selection of built-in problem matchers:

| Name | Tool |
|---|---|
| `$tsc` | TypeScript compiler |
| `$tsc-watch` | TypeScript compiler (watch mode) |
| `$eslint-stylish` | ESLint (stylish formatter) |
| `$eslint-compact` | ESLint (compact formatter) |
| `$go` | Go compiler |
| `$msCompile` | C# / MSBuild compiler |
| `$lessCompile` | Less CSS compiler |
| `$gulp-tsc` | Gulp TypeScript |
| `$python` | Python (generic) |
| `$jshint` | JSHint |
| `$jshint-stylish` | JSHint (stylish formatter) |

### Anatomy of a Custom Problem Matcher

For tools without a built-in matcher (pylint, shellcheck, custom scripts), define one:

```json
{
  "problemMatcher": {
    "owner": "python",
    "fileLocation": ["relative", "${workspaceFolder}"],
    "pattern": {
      "regexp": "^(.+):(\\d+):(\\d+):\\s+(warning|error|convention|refactor):\\s+(.+)$",
      "file": 1,
      "line": 2,
      "column": 3,
      "severity": 4,
      "message": 5
    }
  }
}
```

**`owner`** is a string identifier for the diagnostics category. Use a consistent name to group diagnostics together in the Problems panel. Setting it to `"python"` groups issues with other Python diagnostics.

**`fileLocation`** tells VSCode how to resolve file paths found in the output. Options are:
- `"absolute"` — paths in the output are already absolute.
- `["relative", "${workspaceFolder}"]` — paths are relative to the given base directory.
- `["autoDetect", "${workspaceFolder}"]` — VSCode tries absolute first, then falls back to relative.

**`pattern`** is the core of the matcher. The `regexp` field is a JavaScript-compatible regular expression. The numeric fields (`file`, `line`, `column`, `severity`, `message`, `code`, `endLine`, `endColumn`) are capture group indices (1-based).

### Multi-Line Problem Patterns

Some tools output errors spanning multiple lines. Use a `pattern` array where the first element matches the first line and the last element is used for repeated matching:

```json
{
  "problemMatcher": {
    "owner": "python",
    "fileLocation": ["relative", "${workspaceFolder}"],
    "pattern": [
      {
        "regexp": "^(.+)$",
        "message": 1
      },
      {
        "regexp": "^\\s+File \"(.+)\", line (\\d+)",
        "file": 1,
        "line": 2
      }
    ]
  }
}
```

### Problem Matcher for pylint

pylint's default output format:

```
src/mymodule.py:42:8: E0001 (syntax-error) Syntax error: ...
```

```json
{
  "problemMatcher": {
    "owner": "pylint",
    "fileLocation": ["relative", "${workspaceFolder}"],
    "severity": "warning",
    "pattern": {
      "regexp": "^([^:]+):(\\d+):(\\d+):\\s+([CRWEF]\\d+)\\s+\\((.+)\\)\\s+(.+)$",
      "file": 1,
      "line": 2,
      "column": 3,
      "code": 4,
      "message": 6
    }
  }
}
```

### Problem Matcher for ShellCheck

ShellCheck's `--format=gcc` output:

```
script.sh:14:5: warning: Double quote to prevent globbing ... [SC2086]
```

```json
{
  "problemMatcher": {
    "owner": "shellcheck",
    "fileLocation": ["relative", "${workspaceFolder}"],
    "pattern": {
      "regexp": "^([^:]+):(\\d+):(\\d+):\\s+(note|warning|error):\\s+(.+)$",
      "file": 1,
      "line": 2,
      "column": 3,
      "severity": 4,
      "message": 5
    }
  }
}
```

Task definition for the above:

```json
{
  "label": "shellcheck",
  "type": "shell",
  "command": "shellcheck --format=gcc ${file}",
  "problemMatcher": {
    "owner": "shellcheck",
    "fileLocation": ["relative", "${workspaceFolder}"],
    "pattern": {
      "regexp": "^([^:]+):(\\d+):(\\d+):\\s+(note|warning|error):\\s+(.+)$",
      "file": 1,
      "line": 2,
      "column": 3,
      "severity": 4,
      "message": 5
    }
  }
}
```

### Using Multiple Problem Matchers

A task can apply multiple matchers simultaneously, useful when a script calls several tools:

```json
{
  "problemMatcher": ["$pylint", "$eslint-stylish"]
}
```

Or mix built-in and custom:

```json
{
  "problemMatcher": [
    "$python",
    {
      "owner": "myCustomTool",
      "pattern": { ... }
    }
  ]
}
```

### Severity Mapping

The `severity` capture group value is mapped to VSCode severity levels. VSCode accepts the following strings (case-insensitive): `"error"`, `"warning"`, `"info"`, `"hint"`. If your tool uses non-standard severity names, transform the output in the task command before the problem matcher sees it:

```bash
mylinttool | sed 's/CRITICAL/error/g; s/WARN/warning/g'
```

---

## 9. Task Groups

Tasks can be assigned to named groups, which affects how they appear in certain UI flows and which keyboard shortcuts trigger them.

### Group Names

The valid group names are `"build"`, `"test"`, `"clean"`, and `"none"`.

```json
{
  "group": "build"
}
```

### Default Task in a Group

Marking a task as the default for its group means it runs when you use the group's keyboard shortcut without being asked to choose:

```json
{
  "group": {
    "kind": "build",
    "isDefault": true
  }
}
```

- `Ctrl+Shift+B` runs the default **build** task.
- `Ctrl+Shift+P` → **Tasks: Run Test Task** runs the default **test** task.

Only one task per group can be the default. If multiple tasks have `"isDefault": true` for the same group, VSCode will ask you to pick one to use as the default.

### Organizing Build and Test Tasks

A well-structured `tasks.json` for a Python project might use groups as follows:

```json
{
  "version": "2.0.0",
  "tasks": [
    {
      "label": "install dependencies",
      "type": "shell",
      "command": "${workspaceFolder}/.venv/bin/pip install -r requirements.txt",
      "group": "build"
    },
    {
      "label": "format code",
      "type": "shell",
      "command": "${workspaceFolder}/.venv/bin/black ${workspaceFolder}/src",
      "group": "build"
    },
    {
      "label": "lint",
      "type": "shell",
      "command": "${workspaceFolder}/.venv/bin/pylint ${workspaceFolder}/src",
      "group": {
        "kind": "build",
        "isDefault": true
      },
      "problemMatcher": { ... }
    },
    {
      "label": "run tests",
      "type": "shell",
      "command": "${workspaceFolder}/.venv/bin/pytest tests/ -v",
      "group": {
        "kind": "test",
        "isDefault": true
      }
    }
  ]
}
```

---

## 10. Compound Tasks and Dependencies

Real workflows rarely consist of single isolated commands. VSCode's `dependsOn` property and compound task patterns let you build pipelines directly in `tasks.json`.

### `dependsOn`

A task can declare one or more tasks that must complete before it runs:

```json
{
  "version": "2.0.0",
  "tasks": [
    {
      "label": "clean",
      "type": "shell",
      "command": "rm -rf ${workspaceFolder}/dist ${workspaceFolder}/__pycache__"
    },
    {
      "label": "build",
      "type": "shell",
      "command": "python setup.py build",
      "dependsOn": "clean"
    },
    {
      "label": "test",
      "type": "shell",
      "command": "${workspaceFolder}/.venv/bin/pytest tests/",
      "dependsOn": "build"
    },
    {
      "label": "CI pipeline",
      "dependsOn": ["clean", "build", "test"],
      "group": {
        "kind": "build",
        "isDefault": true
      }
    }
  ]
}
```

### `dependsOrder`

By default, all tasks listed in `dependsOn` run **in parallel**. To enforce a sequential order:

```json
{
  "label": "sequential pipeline",
  "dependsOn": ["clean", "install", "build", "test"],
  "dependsOrder": "sequence"
}
```

With `"sequence"`, VSCode waits for each dependency to complete successfully before starting the next. A failure in any step halts the chain.

> **Important:** A "compound task" is simply a task that has only `dependsOn` and no `command` of its own. It acts as an orchestrator. If it has `dependsOrder: "sequence"`, it is a sequential pipeline. If it has `dependsOrder: "parallel"` (the default), all named tasks start simultaneously.

### Parallel Fan-Out Pattern

Run multiple independent linting checks in parallel, then gather results:

```json
{
  "version": "2.0.0",
  "tasks": [
    {
      "label": "lint:python",
      "type": "shell",
      "command": "${workspaceFolder}/.venv/bin/pylint src/",
      "presentation": { "panel": "dedicated", "reveal": "silent" }
    },
    {
      "label": "lint:shell",
      "type": "shell",
      "command": "find ${workspaceFolder}/scripts -name '*.sh' | xargs shellcheck",
      "presentation": { "panel": "dedicated", "reveal": "silent" }
    },
    {
      "label": "lint:all",
      "dependsOn": ["lint:python", "lint:shell"],
      "dependsOrder": "parallel",
      "group": {
        "kind": "build",
        "isDefault": true
      },
      "presentation": { "reveal": "silent" }
    }
  ]
}
```

### Task Labels Must Be Unique

Labels are used as identifiers in `dependsOn`. Duplicate labels in the same `tasks.json` cause undefined behavior — VSCode may pick either task, or prompt you to disambiguate. In multi-root workspaces, prefix labels with the folder name to avoid collisions: `"label": "api: build"`, `"label": "frontend: build"`.

---

## 11. Input Variables

Input variables allow tasks to prompt the user for values at run time, parameterizing tasks without duplicating them.

Inputs are defined in a top-level `inputs` array alongside `tasks`:

```json
{
  "version": "2.0.0",
  "tasks": [...],
  "inputs": [...]
}
```

Referenced in tasks with `${input:inputId}`.

### `promptString` — Free-Text Input

Presents a text input box to the user:

```json
{
  "inputs": [
    {
      "id": "targetEnv",
      "type": "promptString",
      "description": "Target deployment environment",
      "default": "staging"
    }
  ]
}
```

```json
{
  "label": "deploy",
  "type": "shell",
  "command": "${workspaceFolder}/scripts/deploy.sh --env ${input:targetEnv}"
}
```

The `description` appears in the input box header. `default` pre-populates the input field — the user can accept it with Enter or override it.

**Passwords and secrets** — `promptString` supports `"password": true` to mask the input:

```json
{
  "id": "dbPassword",
  "type": "promptString",
  "description": "Database password",
  "password": true
}
```

### `pickString` — Dropdown Selection

Presents a quick-pick menu of predefined options:

```json
{
  "inputs": [
    {
      "id": "logLevel",
      "type": "pickString",
      "description": "Log level",
      "options": ["DEBUG", "INFO", "WARNING", "ERROR"],
      "default": "INFO"
    }
  ]
}
```

Options can be objects with separate labels and values:

```json
{
  "id": "buildTarget",
  "type": "pickString",
  "description": "Build target",
  "options": [
    { "label": "Development (fast, no optimizations)", "value": "dev" },
    { "label": "Staging (with asserts)", "value": "staging" },
    { "label": "Production (fully optimized)", "value": "prod" }
  ],
  "default": "dev"
}
```

### `command` — Dynamic Input from a VSCode Command

Executes any registered VSCode command and uses its return value as the input variable's value. This is the most powerful input type because it can invoke extension-contributed commands that present custom UI.

```json
{
  "id": "selectedFile",
  "type": "command",
  "command": "extension.pickFile",
  "args": {
    "rootFolder": "${workspaceFolder}",
    "include": "**/*.py"
  }
}
```

A practical built-in use: use `workbench.action.terminal.sendSequence` inputs, or use an extension like **Task Buttons** or **Command Variable** (`rioj7.command-variable`) that exposes additional commands specifically for input variables:

```json
{
  "id": "gitBranch",
  "type": "command",
  "command": "extension.commandvariable.shell.result",
  "args": {
    "command": "git rev-parse --abbrev-ref HEAD"
  }
}
```

### Combining Multiple Inputs

```json
{
  "version": "2.0.0",
  "tasks": [
    {
      "label": "run migration",
      "type": "shell",
      "command": "${workspaceFolder}/.venv/bin/python manage.py migrate --database ${input:dbTarget} ${input:migrationFlags}"
    }
  ],
  "inputs": [
    {
      "id": "dbTarget",
      "type": "pickString",
      "description": "Target database",
      "options": ["default", "analytics", "reporting"],
      "default": "default"
    },
    {
      "id": "migrationFlags",
      "type": "pickString",
      "description": "Migration flags",
      "options": [
        { "label": "Normal run", "value": "" },
        { "label": "Dry run (--run-syncdb)", "value": "--run-syncdb" },
        { "label": "Fake (--fake)", "value": "--fake" }
      ]
    }
  ]
}
```

---

## 12. Background Tasks

A background task is a long-running process that stays alive — file watchers, dev servers, test runners in watch mode. VSCode needs special handling for these to avoid treating them as "hung" foreground tasks.

### Marking a Task as Background

```json
{
  "isBackground": true
}
```

This tells VSCode not to wait for the task to exit before considering it "complete." Without this flag, any task that depends on a watcher will block forever.

### Background Task Problem Matchers

Background tasks need problem matchers with a `background` section that describes how to detect the "ready" state from the output:

```json
{
  "label": "pytest watch",
  "type": "shell",
  "command": "${workspaceFolder}/.venv/bin/ptw -- -v --tb=short",
  "isBackground": true,
  "problemMatcher": {
    "owner": "pytest",
    "fileLocation": ["relative", "${workspaceFolder}"],
    "pattern": {
      "regexp": "^FAILED (.+)::(.+)$",
      "file": 1,
      "message": 2
    },
    "background": {
      "activeOnStart": true,
      "beginsPattern": "^={5,} test session starts",
      "endsPattern": "^={5,} (\\d+ passed|\\d+ failed|\\d+ error)"
    }
  }
}
```

The `background` section:
- `activeOnStart` — if `true`, the task is considered to have already produced a "begins" signal when first started.
- `beginsPattern` — regex matching a line in the output that indicates a new cycle has started (the linter/watcher is processing).
- `endsPattern` — regex matching a line that indicates the current cycle is done. When this matches, VSCode refreshes the Problems panel.

### Serving and Watching Together (Compound Background Task)

```json
{
  "version": "2.0.0",
  "tasks": [
    {
      "label": "dev: api server",
      "type": "shell",
      "command": "${workspaceFolder}/.venv/bin/uvicorn app.main:app --reload --port 8000",
      "isBackground": true,
      "presentation": { "panel": "dedicated", "reveal": "silent" },
      "problemMatcher": {
        "owner": "uvicorn",
        "pattern": { "regexp": "^$" },
        "background": {
          "activeOnStart": true,
          "beginsPattern": "^INFO:.*Started reloader",
          "endsPattern": "^INFO:.*Application startup complete"
        }
      }
    },
    {
      "label": "dev: test watch",
      "type": "shell",
      "command": "${workspaceFolder}/.venv/bin/ptw -- -v",
      "isBackground": true,
      "presentation": { "panel": "dedicated", "reveal": "silent" }
    },
    {
      "label": "dev: start all",
      "dependsOn": ["dev: api server", "dev: test watch"],
      "dependsOrder": "parallel",
      "group": { "kind": "build", "isDefault": true }
    }
  ]
}
```

---

## 13. Run Options and Instance Control

The `runOptions` object controls task execution behavior beyond single-run invocation.

```json
{
  "runOptions": {
    "reevaluateOnRerun": true,
    "runOn": "folderOpen",
    "instanceLimit": 1
  }
}
```

### `reevaluateOnRerun`

**Type:** `boolean` | **Default:** `true`

When you use **Tasks: Rerun Last Task**, whether input variables and command variables are re-evaluated (prompting the user again) or the previous values are reused.

Set to `false` for tasks where re-prompting on rerun is annoying (e.g., a build task where you want to use the same target without being asked each time):

```json
{
  "runOptions": {
    "reevaluateOnRerun": false
  }
}
```

### `runOn`

**Type:** `"default" | "folderOpen"`

`"folderOpen"` causes the task to run automatically when the workspace folder is opened. This is useful for starting development servers or background watchers:

```json
{
  "label": "start dev server",
  "type": "shell",
  "command": "docker-compose up -d",
  "isBackground": true,
  "runOptions": {
    "runOn": "folderOpen"
  }
}
```

> **Warning:** VSCode will ask for permission the first time a `"folderOpen"` task is encountered and remembers your answer per workspace. If you want to revoke permission, use `Ctrl+Shift+P` → **Tasks: Manage Automatic Tasks in Folder**.

### `instanceLimit`

**Type:** `number` | **Default:** `1`

The maximum number of instances of this task that can run simultaneously. Setting to `2` or higher allows multiple instances, which is useful for tasks that operate on a specific file (like running a single test file) where you might want to kick off several in parallel.

For build and deploy tasks, leave at `1` (the default) to prevent accidental double-invocation.

---

## 14. Auto-Detected Tasks

VSCode's built-in task providers and extension-contributed providers scan your workspace for known build system files and auto-generate tasks from them. These tasks appear in the task picker alongside your manual `tasks.json` tasks.

### Auto-Detection Sources

| Build System | Config File | VSCode Behavior |
|---|---|---|
| npm | `package.json` | Auto-detects `scripts` section |
| Gulp | `gulpfile.js` | Auto-detects tasks via Gulp API |
| Grunt | `Gruntfile.js` | Auto-detects registered tasks |
| Jake | `Jakefile` | Auto-detects tasks |
| Make | `Makefile` | Detected by the **Makefile Tools** extension |

### Controlling Auto-Detection

Disable auto-detection globally to keep the task picker clean on projects that don't use a particular system:

```json
{
  "typescript.tsc.autoDetect": "off",
  "npm.autoDetect": "off",
  "gulp.autoDetect": "off",
  "grunt.autoDetect": "off"
}
```

Or selectively disable per workspace by putting these settings in `.vscode/settings.json`.

### Customizing Auto-Detected Tasks

You can override the presentation and problem matcher of auto-detected tasks without fully redefining them by adding a matching entry to `tasks.json`. Match by `label` (using the format VSCode uses for the auto-detected task):

```json
{
  "version": "2.0.0",
  "tasks": [
    {
      "type": "npm",
      "script": "build",
      "label": "npm: build",
      "presentation": {
        "panel": "dedicated",
        "clear": true
      },
      "group": {
        "kind": "build",
        "isDefault": true
      }
    }
  ]
}
```

---

## 15. Multi-Root Workspace Tasks

In a `.code-workspace` file, tasks can be defined at the workspace level (applying across all folders) or remain in each folder's `.vscode/tasks.json`.

### Workspace-Level Tasks

The `.code-workspace` file supports a `tasks` block:

```json
{
  "folders": [
    { "path": ".", "name": "Backend" },
    { "path": "../frontend", "name": "Frontend" }
  ],
  "tasks": {
    "version": "2.0.0",
    "tasks": [
      {
        "label": "start all",
        "dependsOn": [
          "Backend: run server",
          "Frontend: dev server"
        ],
        "dependsOrder": "parallel"
      }
    ]
  }
}
```

Workspace-level tasks cannot use `${workspaceFolder}` unambiguously — use `${workspaceFolder:Backend}` or `${workspaceFolder:Frontend}` with the exact name from the `folders` array.

### Folder-Scoped Tasks in Multi-Root Mode

Each root folder's `.vscode/tasks.json` still works independently. In the task picker, tasks from different folders are distinguished by a folder prefix in the label: `Backend: run tests`, `Frontend: build`.

When using `dependsOn` from a workspace-level task to reference a folder-level task, use the prefixed label: `"Backend: run tests"`.

### Avoiding Label Collisions

If two folders both define a task labeled `"build"`, VSCode will prefix them in the UI but they may still cause ambiguity in `dependsOn`. Adopt a naming convention within each folder's `tasks.json` that includes the service name:

```json
// backend/.vscode/tasks.json
{
  "label": "backend: build"
}
```

```json
// frontend/.vscode/tasks.json
{
  "label": "frontend: build"
}
```

---

## 16. Integrating Tasks with `launch.json`

Tasks integrate with the debugger through the `preLaunchTask` and `postDebugTask` fields in `launch.json` configurations.

### `preLaunchTask`

Runs a named task before the debugger starts. If the task fails (exits with a non-zero code), the debug session is aborted:

```json
// .vscode/launch.json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Debug Flask App",
      "type": "python",
      "request": "launch",
      "program": "${workspaceFolder}/app.py",
      "preLaunchTask": "install dependencies",
      "env": {
        "FLASK_ENV": "development"
      }
    }
  ]
}
```

The `"install dependencies"` task label must exactly match a label in `tasks.json`.

### `postDebugTask`

Runs after the debug session ends (regardless of whether it succeeded or was stopped manually):

```json
{
  "name": "Debug with cleanup",
  "type": "python",
  "request": "launch",
  "program": "${workspaceFolder}/main.py",
  "preLaunchTask": "start docker services",
  "postDebugTask": "stop docker services"
}
```

### Compile-Before-Debug Pattern

The most common use of `preLaunchTask` is ensuring code is compiled or prepared before debugging:

```json
// launch.json
{
  "preLaunchTask": "build"
}
```

```json
// tasks.json
{
  "label": "build",
  "type": "shell",
  "command": "python -m compileall ${workspaceFolder}/src",
  "group": {
    "kind": "build",
    "isDefault": true
  }
}
```

### Handling Task Errors Before Debug

If the `preLaunchTask` exits with a non-zero code, VSCode shows a dialog asking whether to debug anyway, abort, or show the task output. You can suppress this dialog and always abort on failure:

```json
// settings.json
{
  "debug.onTaskErrors": "abort"
}
```

Valid values: `"debugAnyway"`, `"showErrors"`, `"abort"`, `"prompt"`.

---

## 17. VSCode Variables Cheat Sheet

VSCode's variable substitution system is available in `tasks.json`, `launch.json`, `settings.json` (for some keys), and terminal profile definitions. Variables are resolved at task execution time, not when the file is parsed — meaning they reflect the editor's live state.

---

### Workspace and Folder Variables

| Variable | Description | Example Value |
|---|---|---|
| `${workspaceFolder}` | Absolute path of the root folder opened in VSCode. In multi-root workspaces, resolves to the folder of the currently active file. | `/home/user/myproject` |
| `${workspaceFolder:Name}` | Absolute path of the named root folder in a multi-root workspace. `Name` must match the `name` field in the `.code-workspace` file. | `/home/user/myproject` |
| `${workspaceFolderBasename}` | The last path component of `${workspaceFolder}` (i.e., the folder's name without the leading path). | `myproject` |

---

### File Variables

These variables reflect the currently active editor tab.

| Variable | Description | Example Value |
|---|---|---|
| `${file}` | Absolute path of the currently open file. | `/home/user/myproject/src/main.py` |
| `${fileWorkspaceFolder}` | The workspace folder that contains the currently open file. In multi-root workspaces, this may differ from `${workspaceFolder}`. | `/home/user/myproject` |
| `${relativeFile}` | Path of the open file relative to `${workspaceFolder}`. | `src/main.py` |
| `${relativeFileDirname}` | Directory of the open file relative to `${workspaceFolder}`. | `src` |
| `${fileBasename}` | The filename portion of the open file's path including extension. | `main.py` |
| `${fileBasenameNoExtension}` | The filename without the extension. | `main` |
| `${fileExtname}` | The file extension including the leading dot. | `.py` |
| `${fileDirname}` | Absolute path of the directory containing the open file. | `/home/user/myproject/src` |
| `${fileDirnameBasename}` | The name of the directory containing the open file (just the folder name, not the full path). | `src` |

---

### Editor State Variables

| Variable | Description | Example Value |
|---|---|---|
| `${lineNumber}` | The 1-based line number of the cursor in the active editor. | `42` |
| `${selectedText}` | The currently selected text in the active editor. If no text is selected, this is an empty string. Multi-line selections are collapsed to a single line. | `my_function` |
| `${columnNumber}` | The 1-based column number of the cursor. | `15` |

---

### Task and System Variables

| Variable | Description | Example Value |
|---|---|---|
| `${cwd}` | The working directory at the time VSCode was launched, not the task's `cwd`. This is usually the directory from which `code` was invoked. | `/home/user` |
| `${execPath}` | The absolute path to the VSCode executable binary. | `/usr/bin/code` |
| `${defaultBuildTask}` | The label of the task currently designated as the default build task. | `build` |
| `${pathSeparator}` | The OS-native path separator character. `/` on Unix, `\` on Windows. | `/` |
| `${/}` | Shorthand alias for `${pathSeparator}`. | `/` |

---

### Environment Variable Reference

| Syntax | Description | Example |
|---|---|---|
| `${env:VARNAME}` | Expands to the value of the named environment variable from the process environment at the time VSCode was launched. | `${env:HOME}` → `/home/user` |
| `${env:PATH}` | The inherited `PATH` variable. Useful for extending it in `options.env`. | `/usr/local/bin:/usr/bin:/bin` |
| `${env:USER}` | Current username. | `alice` |

> **Note:** `${env:VARNAME}` resolves from the VSCode process environment, not from the shell's interactive environment. Variables set in `~/.bashrc` but not `~/.bash_profile` may not be present here.

---

### Configuration Variable Reference

| Syntax | Description | Example |
|---|---|---|
| `${config:setting.name}` | Expands to the current value of a VSCode setting. The setting name uses dot notation. | `${config:python.defaultInterpreterPath}` |

Example use: reference the currently selected interpreter path without hard-coding it in the task:

```json
{
  "command": "${config:python.defaultInterpreterPath}",
  "args": ["-m", "pytest"]
}
```

---

### Command Variable Reference

| Syntax | Description |
|---|---|
| `${command:commandID}` | Executes a registered VSCode command synchronously and substitutes its return value. The command must return a string. |

Built-in commands useful in tasks:

| Command ID | Returns |
|---|---|
| `workbench.action.terminal.sendSequence` | N/A (used for side effects) |
| `editor.action.clipboardCopyAction` | N/A |
| `${command:pickFile}` | Path of a file chosen from a picker (if the command is registered by an extension) |

---

### Input Variable Reference

| Syntax | Description |
|---|---|
| `${input:inputId}` | Prompts the user using the input definition with matching `id` in the `inputs` array. See [Section 11](#11-input-variables). |

---

### Variable Nesting and Composition

Variables can be combined in a single string. They are not nestable (you cannot put a variable inside another variable's brackets), but they can be concatenated:

```json
{
  "command": "${workspaceFolder}/.venv/bin/python",
  "args": ["${fileDirname}/${fileBasenameNoExtension}_test.py"]
}
```

If the open file is `/home/user/myproject/src/utils.py`, this resolves to:
`/home/user/myproject/src/utils_test.py`

---

### Variable Transforms (Undocumented but Functional)

VSCode doesn't officially support variable transforms in `tasks.json` the way some other editors do, but you can achieve transform effects using the `command` variable type with shell commands via extensions like `rioj7.command-variable`:

```json
{
  "id": "uppercaseFilename",
  "type": "command",
  "command": "extension.commandvariable.transform",
  "args": {
    "text": "${fileBasenameNoExtension}",
    "find": "(.*)",
    "replace": "$1",
    "flags": ""
  }
}
```

---

## 18. Real-World Examples and Patterns

### Full Python Project `tasks.json`

```json
{
  "version": "2.0.0",
  "tasks": [
    {
      "label": "venv: create",
      "type": "shell",
      "command": "python3 -m venv ${workspaceFolder}/.venv",
      "presentation": {
        "reveal": "always",
        "panel": "shared",
        "clear": true
      }
    },
    {
      "label": "venv: install deps",
      "type": "shell",
      "command": "${workspaceFolder}/.venv/bin/pip install -r ${workspaceFolder}/requirements.txt",
      "dependsOn": "venv: create",
      "dependsOrder": "sequence",
      "presentation": {
        "reveal": "always",
        "panel": "dedicated",
        "clear": true
      }
    },
    {
      "label": "format: black",
      "type": "process",
      "command": "${workspaceFolder}/.venv/bin/black",
      "args": ["${workspaceFolder}/src", "--line-length", "100"],
      "group": "build",
      "presentation": {
        "panel": "dedicated",
        "reveal": "silent",
        "clear": true,
        "showReuseMessage": false
      }
    },
    {
      "label": "lint: pylint",
      "type": "process",
      "command": "${workspaceFolder}/.venv/bin/pylint",
      "args": ["${workspaceFolder}/src", "--output-format=parseable"],
      "group": "build",
      "problemMatcher": {
        "owner": "pylint",
        "fileLocation": ["relative", "${workspaceFolder}"],
        "pattern": {
          "regexp": "^([^:]+):(\\d+):(\\d+):\\s+(.+)$",
          "file": 1,
          "line": 2,
          "column": 3,
          "message": 4
        }
      },
      "presentation": {
        "panel": "dedicated",
        "reveal": "silent",
        "revealProblems": "onProblem",
        "clear": true
      }
    },
    {
      "label": "lint: all",
      "dependsOn": ["format: black", "lint: pylint"],
      "dependsOrder": "sequence",
      "group": {
        "kind": "build",
        "isDefault": true
      }
    },
    {
      "label": "test: run",
      "type": "process",
      "command": "${workspaceFolder}/.venv/bin/pytest",
      "args": [
        "${workspaceFolder}/tests",
        "-v",
        "--tb=short",
        "-k", "${input:testFilter}"
      ],
      "group": {
        "kind": "test",
        "isDefault": true
      },
      "presentation": {
        "panel": "dedicated",
        "reveal": "always",
        "clear": true,
        "showReuseMessage": false
      },
      "runOptions": {
        "reevaluateOnRerun": false
      }
    },
    {
      "label": "test: watch",
      "type": "shell",
      "command": "${workspaceFolder}/.venv/bin/ptw -- -v --tb=short",
      "isBackground": true,
      "presentation": {
        "panel": "dedicated",
        "reveal": "always",
        "clear": true
      },
      "problemMatcher": {
        "owner": "pytest",
        "pattern": {
          "regexp": "^FAILED (.+)::(.+) - (.+)$",
          "file": 1,
          "message": 3
        },
        "background": {
          "activeOnStart": true,
          "beginsPattern": "^={3,} test session starts",
          "endsPattern": "^={3,} \\d+ (passed|failed|error)"
        }
      }
    },
    {
      "label": "run: current file",
      "type": "process",
      "command": "${workspaceFolder}/.venv/bin/python",
      "args": ["${file}"],
      "presentation": {
        "panel": "dedicated",
        "reveal": "always",
        "clear": true,
        "showReuseMessage": false
      }
    },
    {
      "label": "run: with env",
      "type": "shell",
      "command": "set -a && source ${workspaceFolder}/.env && set +a && ${workspaceFolder}/.venv/bin/python ${file}",
      "options": {
        "shell": {
          "executable": "/bin/bash",
          "args": ["-l", "-c"]
        }
      },
      "presentation": {
        "panel": "dedicated",
        "reveal": "always",
        "clear": true
      }
    }
  ],
  "inputs": [
    {
      "id": "testFilter",
      "type": "promptString",
      "description": "pytest -k filter expression (leave empty to run all)",
      "default": ""
    }
  ]
}
```

### Shell Script Project `tasks.json`

```json
{
  "version": "2.0.0",
  "tasks": [
    {
      "label": "shellcheck: current file",
      "type": "shell",
      "command": "shellcheck --format=gcc --severity=${input:severity} ${file}",
      "problemMatcher": {
        "owner": "shellcheck",
        "fileLocation": ["relative", "${workspaceFolder}"],
        "pattern": {
          "regexp": "^([^:]+):(\\d+):(\\d+):\\s+(note|warning|error):\\s+(.+)$",
          "file": 1,
          "line": 2,
          "column": 3,
          "severity": 4,
          "message": 5
        }
      },
      "presentation": {
        "panel": "dedicated",
        "reveal": "silent",
        "revealProblems": "onProblem",
        "clear": true,
        "showReuseMessage": false
      },
      "group": {
        "kind": "build",
        "isDefault": true
      }
    },
    {
      "label": "shellcheck: all scripts",
      "type": "shell",
      "command": "find ${workspaceFolder} -name '*.sh' -not -path '*/.git/*' -print0 | xargs -0 shellcheck --format=gcc",
      "problemMatcher": {
        "owner": "shellcheck",
        "fileLocation": ["relative", "${workspaceFolder}"],
        "pattern": {
          "regexp": "^([^:]+):(\\d+):(\\d+):\\s+(note|warning|error):\\s+(.+)$",
          "file": 1,
          "line": 2,
          "column": 3,
          "severity": 4,
          "message": 5
        }
      },
      "presentation": {
        "panel": "dedicated",
        "reveal": "silent",
        "revealProblems": "onProblem",
        "clear": true
      }
    },
    {
      "label": "shfmt: format current file",
      "type": "shell",
      "command": "shfmt -w -i 2 -ci ${file}",
      "presentation": {
        "panel": "shared",
        "reveal": "silent",
        "showReuseMessage": false
      }
    },
    {
      "label": "run: current shell script",
      "type": "shell",
      "command": "/bin/bash ${file} ${input:scriptArgs}",
      "presentation": {
        "panel": "dedicated",
        "reveal": "always",
        "clear": true,
        "showReuseMessage": false
      }
    },
    {
      "label": "run: with dry-run check",
      "type": "shell",
      "command": "/bin/bash -n ${file} && echo 'Syntax OK' && /bin/bash ${file}",
      "options": {
        "shell": {
          "executable": "/bin/bash",
          "args": ["-c"]
        }
      },
      "presentation": {
        "panel": "dedicated",
        "reveal": "always",
        "clear": true
      }
    }
  ],
  "inputs": [
    {
      "id": "severity",
      "type": "pickString",
      "description": "Minimum severity to report",
      "options": ["style", "info", "warning", "error"],
      "default": "warning"
    },
    {
      "id": "scriptArgs",
      "type": "promptString",
      "description": "Arguments to pass to the script",
      "default": ""
    }
  ]
}
```

### Perl Project `tasks.json`

```json
{
  "version": "2.0.0",
  "tasks": [
    {
      "label": "perl: syntax check",
      "type": "shell",
      "command": "perl -wc -I${workspaceFolder}/lib ${file} 2>&1",
      "problemMatcher": {
        "owner": "perl",
        "fileLocation": ["relative", "${workspaceFolder}"],
        "pattern": {
          "regexp": "^(.+) at (.+) line (\\d+)",
          "message": 1,
          "file": 2,
          "line": 3
        }
      },
      "presentation": {
        "panel": "dedicated",
        "reveal": "silent",
        "revealProblems": "onProblem",
        "clear": true,
        "showReuseMessage": false
      },
      "group": {
        "kind": "build",
        "isDefault": true
      }
    },
    {
      "label": "perl: run current file",
      "type": "shell",
      "command": "perl -I${workspaceFolder}/lib ${file}",
      "presentation": {
        "panel": "dedicated",
        "reveal": "always",
        "clear": true
      }
    },
    {
      "label": "perl: run tests (prove)",
      "type": "shell",
      "command": "prove -l -v ${workspaceFolder}/t/",
      "options": {
        "cwd": "${workspaceFolder}",
        "env": {
          "PERL5LIB": "${workspaceFolder}/lib"
        }
      },
      "group": {
        "kind": "test",
        "isDefault": true
      },
      "problemMatcher": {
        "owner": "perl",
        "fileLocation": ["relative", "${workspaceFolder}"],
        "pattern": {
          "regexp": "^(.+) at (.+) line (\\d+)",
          "message": 1,
          "file": 2,
          "line": 3
        }
      },
      "presentation": {
        "panel": "dedicated",
        "reveal": "always",
        "clear": true
      }
    },
    {
      "label": "perl: perltidy current file",
      "type": "shell",
      "command": "perltidy -b ${file}",
      "presentation": {
        "panel": "shared",
        "reveal": "silent",
        "showReuseMessage": false
      }
    }
  ]
}
```

### Generic "Run Anything" Task with Input

A versatile task that accepts an arbitrary command, useful as a quick launcher:

```json
{
  "label": "run: ad-hoc command",
  "type": "shell",
  "command": "${input:command}",
  "options": {
    "cwd": "${workspaceFolder}",
    "shell": {
      "executable": "/bin/bash",
      "args": ["-l", "-c"]
    }
  },
  "presentation": {
    "panel": "new",
    "reveal": "always",
    "clear": true,
    "focus": true
  },
  "inputs": [
    {
      "id": "command",
      "type": "promptString",
      "description": "Shell command to run",
      "default": "echo hello"
    }
  ]
}
```

---

## 19. Troubleshooting

### Task does not appear in the task picker

- Confirm the JSON is valid. Use `Ctrl+Shift+P` → **Open User Settings (JSON)** and try opening `tasks.json` in the editor — VSCode will highlight JSON syntax errors.
- Check that `"version": "2.0.0"` is present at the top level.
- Ensure the task's `label` field exists and is a non-empty string.
- The task picker only shows tasks from the active workspace. If you have multiple folders open, confirm you've opened the right workspace.

### Task runs but the command is not found

The shell launched by the task may not have the tool on its `PATH`. Diagnose by adding a diagnostic step to the task command temporarily:

```json
{
  "command": "echo PATH=$PATH && which python3 && python3 --version"
}
```

If `python3` is missing, your shell profile isn't being sourced. Add `"args": ["-l", "-c"]` to your `options.shell` definition to force a login shell.

### Variables are empty or not resolved

Some variables require an active editor to resolve. `${file}`, `${lineNumber}`, `${selectedText}`, and similar variables are empty if no file is open in the editor when the task runs. Guard against this in scripts:

```bash
#!/usr/bin/env bash
if [[ -z "$1" ]]; then
  echo "Error: no file provided. Open a file in the editor before running this task."
  exit 1
fi
```

### `dependsOn` tasks run but the main task is skipped

If a dependency task exits with a non-zero status, the dependent task does not run. Check the dependency's terminal output. Use `set -e` in shell tasks to make failures explicit:

```json
{
  "command": "set -e && ./scripts/build.sh"
}
```

### Problem matcher is not creating diagnostics

The most common reasons are a miscounted capture group index or a regex that doesn't match the actual output format. Debug by:

1. Capturing raw output to a file: `command 2>&1 | tee /tmp/task-output.txt`
2. Testing the regex against that file in a regex tester (or `grep -P`)
3. Checking that `fileLocation` is correct — if the paths in the output are absolute, use `"absolute"` not `"relative"`

### `preLaunchTask` fails but debugging starts anyway

Check `"debug.onTaskErrors"` in your settings. If it's `"debugAnyway"`, debugging will proceed even after a failed task. Change it to `"abort"` or `"prompt"`:

```json
{
  "debug.onTaskErrors": "abort"
}
```

### Task output contains garbled escape sequences

Some tools emit ANSI color codes that VSCode's terminal renders correctly, but problem matchers see the raw bytes. Strip color codes before the matcher sees the output:

```bash
mycommand 2>&1 | sed 's/\x1b\[[0-9;]*m//g'
```

Or configure the tool to suppress color when not outputting to a terminal:

```json
{
  "command": "pylint --output-format=text src/"
}
```

### Background task never becomes "active"

If a task marked `"isBackground": true` is blocking dependent tasks forever, the `background.endsPattern` in the problem matcher isn't matching any output line. Add a catch-all `endsPattern` for debugging:

```json
"background": {
  "activeOnStart": true,
  "beginsPattern": ".",
  "endsPattern": "."
}
```

This immediately marks the task as active (every line matches), allowing dependent tasks to proceed. Once your task's actual output patterns are identified, replace with accurate regexes.

---

*This document reflects VSCode behavior as of version 1.89 (May 2025). Task API details and variable support continue to evolve — refer to the [VSCode Tasks documentation](https://code.visualstudio.com/docs/editor/tasks) for changes in newer versions.*

