# Son-4.6 Setting Up the VSCode Terminal: A Complete Guide for Experienced Developers

---

## Table of Contents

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
