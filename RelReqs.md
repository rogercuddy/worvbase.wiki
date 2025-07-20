
[RelReqs](#relreqs)  


## RelReqs
Post-Deployment Validation Script Requirements

Objective:
Develop a Python-based tool that validates and enforces file integrity, permissions, and formatting in a deployed filesystem tree. Local operations should leverage the Fabric library (with Invoke) and the program must support running against remote filesystems over SSH.

Scope:
All files and directories under a specified root deployment directory, whether local or accessible via SSH.

Requirements:

Ownership Correction

Ensure every file and directory is owned by the specified user and group (configurable parameters).
Use Fabric’s run()/local() functions for any ownership-change commands (e.g., chown).
Permission Enforcement

Executable files (detected via shebang or file extension): set permissions to rwxrwxr-x (775).
Non-executable files: set permissions to rw-rw-r-- (664).
Strip any unintended SUID/SGID bits unless explicitly whitelisted.
Use Fabric’s chmod helper or invoke low-level run()/local() for permission changes.
Shebang Detection

Inspect the first line of text files for #! to classify executables.
Fall back to file extensions (.pl, .py, etc.) if needed.
Line Ending Verification & Conversion

Verify all text files use Unix line endings (LF).
Convert any CRLF endings to LF in-place, using Python’s I/O routines.
Integrity Checks

Compute and verify SHA-256 checksums against a provided manifest.
Optionally verify GPG signatures on artifacts if signature files are present.
Symbolic Link Validation

Detect and report broken or circular symlinks.
Optionally fix or remove links based on configuration.

Validate syntax of configuration files (.conf, .json, .yaml, .xml).
Run linters/formatters (flake8/black for Python, perlcritic for Perl) via Invoke tasks.
Remote Execution Support

Allow targeting remote hosts by accepting SSH connection parameters.
Fabric must be used for all SSH interactions and command execution on remote nodes.
Logging & Reporting

Emit a summary report of actions, errors, and warnings.
Provide both console output and optional JSON or YAML report files.
Extensibility & Testing
Code must be modular, with each check implemented as an independent function or Fabric task.
Include a comprehensive test suite (unit and integration) that mocks both local and remote operations.
Configuration Parameters:

root_directory: Local path or remote path (e.g., /var/www/app).
owner_user / owner_group: Desired ownership.
checksum_manifest: Path to SHA-256 manifest file.
whitelist_suid: Paths allowed to retain SUID/SGID bits.
enable_mac: Boolean to enable SELinux/AppArmor context restoration.
lint_config: Paths or rules for formatters.
hosts: SSH host definitions (hostname, port, user, key) for remote execution.
Deliverables:

Python source code with Fabric/Invoke integration and usage docs.
Example fabfile.py or equivalent module defining tasks.
Sample configuration file.
Test suite covering all validation rules and remote scenarios.
Usage Example:
