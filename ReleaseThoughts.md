[Release Operations DSL](#release-operations-dsl-controlled-command-processor)  


# Release Operations DSL: Controlled Command Processor

## Overview

This document defines a domain-specific language (DSL) for release operations, designed to replace raw shell commands with controlled, auditable pseudo-commands. The processor that executes these commands provides safety checks, automatic backups, journaling, and rollback capability, protecting against developer error during pre-release and post-release operations.

---

## Core Principles

| Principle | Description |
|-----------|-------------|
| **Idempotency** | Running the same command file twice does not cause errors or duplicate work |
| **Dry-Run Mode** | Processor supports `--dry-run` flag to log intended actions without making changes |
| **Journaling** | Every action logged to release-specific manifest (e.g., `/var/log/releases/<version>.actions.log`) for auditing and automated rollback |
| **Path Binding** | All file/directory paths must be relative to defined `$RELEASE_ROOT` or `$TARGET_BASE`, with explicit allow-listing to prevent escaping into system directories unless authorized |

---

## Command Categories

1. [File Operations](#file-operations)
2. [Directory Operations](#directory-operations)
3. [Symlink Management](#symlink-management)
4. [Process & Service Management](#process--service-management)
5. [Permissions & Context](#permissions--context)
6. [Execution & Scripting](#execution--scripting)
7. [Pre/Post Hooks](#prepost-hooks)

---

## File Operations

These operations handle individual files and are the most common actions during release deployment.

### `COPY`

Deploy new files or overwrite existing ones.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `source` | string | Yes | Relative path in the release package |
| `destination` | string | Yes | Absolute or relative path on target |
| `owner` | string | No | `user:group` format |
| `mode` | string | No | e.g., `0644`, `0755` |

**Safety Checks:**
- **Backup before overwrite:** If destination exists, automatically back up to timestamped location (e.g., `$BACKUP_DIR/pre_release/`) and record backup path in journal
- **SELinux/ACL warning:** Warn if destination context will mismatch; optionally integrate with `restorecon`
- **No symlink following:** Use `cp -P` to never follow symlinks; fail if destination is symlink pointing outside authorized path unless explicitly allowed

---

### `MOVE`

Rename files or move them between directories.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `source` | string | Yes | Existing path |
| `destination` | string | Yes | New path |
| `overwrite` | boolean | No | Allow overwriting existing destination (default: false) |

**Safety Checks:**
- **Destination collision check:** If destination exists and `overwrite` is not true, fail
- **Same-filesystem check:** Log if source and destination are on different mount points—this changes `mv` from atomic rename to copy+delete
- **Rollback stub:** Record move so post-release rollback script can revert it

---

### `DELETE`

Remove obsolete files.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `path` | string | Yes | File to delete |
| `confirm_pattern` | string | No | Regex that file's basename must match (e.g., `.*\.old$`) |

**Safety Checks:**
- **Mandatory backup:** Never delete—move to timestamped staging area (e.g., `$BACKUP_DIR/deleted/`), log location
- **Confirm pattern enforcement:** If specified, fail unless filename matches pattern
- **Min-age check:** Optionally require file older than N minutes to prevent deleting just-created file

---

## Directory Operations

Directories carry additional risk due to recursion and scope.

### `CREATE_DIR`

Ensure a directory exists with correct permissions.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `path` | string | Yes | Directory path to create |
| `owner` | string | No | `user:group` format |
| `mode` | string | No | Permission mode (e.g., `0755`) |
| `parents` | boolean | No | Create parent directories as needed (default: false) |

**Safety Checks:**
- **Recursion limit:** If `parents` is true, limit depth to 10 levels
- **No root-owned paths unless authorized:** If destination is `/`, `/etc`, `/var`, etc., require signed-off override file

---

### `DELETE_DIR`

Remove an empty or non-empty directory.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `path` | string | Yes | Directory to delete |
| `recursive` | boolean | No | Delete contents and subdirectories (default: false) |
| `force` | boolean | No | Bypass size warnings; requires processor config approval |

**Safety Checks:**
- **Allow-list for recursive:** Processor config defines which mount points or base paths allow recursive deletes (e.g., `/app/releases/`, `/data/temp/`). Recursive delete outside these paths fails.
- **Non-empty check:** If not recursive, fail if directory contains items
- **Backup before recursive delete:** Create tarball of directory in `$BACKUP_DIR` before removal; log tarball location
- **Size warning:** If directory exceeds threshold (e.g., 1GB), require `force` flag and log high-severity alert

---

## Symlink Management

Symlink operations enable atomic release switching and zero-downtime deployments.

### `CREATE_SYMLINK`

Create or update a symlink.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `target` | string | Yes | Path the symlink points to |
| `link_name` | string | Yes | Symlink path to create/update |
| `allow_dangling` | boolean | No | Allow symlink to point to nonexistent target (default: false) |

**Safety Checks:**
- **Atomic update:** Use `ln -snf` to atomically replace
- **Target existence check:** Warn if target does not exist unless `allow_dangling` is true
- **Backup of replaced symlink:** If `link_name` exists as symlink, log old target for rollback

---

### `VERIFY_SYMLINK`

Non-action command to assert symlink state; useful for pre-release validation.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `link_name` | string | Yes | Symlink path to verify |
| `expected_target` | string | Yes | Expected target path |

**Safety Checks:** Processor exits with failure if symlink does not exist or points to unexpected target.

---

## Process & Service Management

Service control during release windows requires safety wrappers around system service managers.

### `SERVICE`

Control system services.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `name` | string | Yes | Service unit name |
| `action` | enum | Yes | `start`, `stop`, `restart`, `reload`, `status` |
| `timeout_sec` | integer | No | Maximum seconds to wait for action to complete (default: 60) |
| `depends_on` | list | No | Service names that must be acted upon first |

**Safety Checks:**
- **Timeout enforcement:** If service fails to stop/start within timeout, log failure and abort subsequent commands
- **Dependency awareness:** Process dependencies in declared order
- **Maintenance mode wrapper:** Optionally hit maintenance endpoint before stop and disable after start

---

### `WAIT`

Pause execution or wait for a condition.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `seconds` | integer | See note | Number of seconds to pause |
| `condition` | string | See note | Condition to wait for (e.g., `http://localhost:8080/health`) |

*Note: Exactly one of `seconds` or `condition` must be specified.*

**Safety Checks:**
- **Max wait time:** Enforce maximum 300 seconds (configurable) to prevent hung releases
- **Exponential backoff:** For health check conditions, retry with increasing delays
- **Failure threshold:** Abort after configurable number of failed checks

---

## Permissions & Context

Permission operations must be constrained to prevent accidental system-wide changes.

### `CHOWN` / `CHMOD`

Change file ownership or permissions.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `path` | string | Yes | Target file or directory |
| `recursive` | boolean | No | Apply recursively (default: false) |
| `owner` | string | For `CHOWN` | `user:group` format |
| `mode` | string | For `CHMOD` | Permission mode (e.g., `0755`) |

**Safety Checks:**
- **No recursion on system dirs:** Apply same allow-list as `DELETE_DIR` for recursive operations
- **Dangerous modes blocked:** Reject world-writable (`777`) unless explicitly configured per path
- **Ownership restrictions:** Prevent changing ownership to root unless explicitly authorized

---

### `SETFACL`

Apply fine-grained Access Control Lists (optional, for environments requiring ACLs).

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `path` | string | Yes | Target file or directory |
| `recursive` | boolean | No | Apply recursively (default: false) |
| `acl_spec` | string | Yes | ACL specification (e.g., `u:appuser:rx`) |

**Safety Checks:** Validate paths are within release-managed trees; log all ACL changes for audit.

---

## Execution & Scripting

Controlled execution of scripts and binaries with safety constraints.

### `RUN`

Execute a pre-vetted script or binary.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `command` | string | Yes | Full path to script or binary |
| `arguments` | list | No | List of argument strings |
| `timeout_sec` | integer | No | Maximum execution time (default: 60) |
| `env` | map | No | Environment variables to pass |
| `run_as` | string | No | User to execute as (must be pre-authorized) |

**Safety Checks:**
- **Command allow-list:** Processor config defines which directories contain trusted executables
- **Dedicated execution user:** Commands execute as non-root service account (e.g., `release_executor`) unless `run_as` is explicitly authorized
- **Output capture:** Stdout/stderr captured and logged; non-zero exit code fails the release step
- **No interactive commands:** All commands must be non-interactive

---

## Pre/Post Hooks

Orchestration concepts that organize commands into phases.

### Phase Structure

| Phase | Timing | Purpose |
|-------|--------|---------|
| `preflight` | Before any changes | Read-only validation; verify symlinks, disk space, service status |
| `pre_release` | After validation, before version switch | Create directories, copy files, stop services, enable maintenance mode |
| `release_switch` | Atomic cutover | Update symlinks, atomic version pointer changes |
| `post_release` | After switch, before cleanup | Warm caches, run migrations, restart services, disable maintenance mode |
| `cleanup` | Final phase | Remove old releases, purge backup files beyond retention |

---

## Example Command File (YAML)

```yaml
# release-commands.yaml
version: "1.0"
release_version: "v2.3.0"

preflight:
  - verify_symlink:
      link_name: /app/current
      expected_target: /app/releases/v2.2.9
  - run:
      command: /app/scripts/check_disk_space.sh
      timeout_sec: 30

pre_release:
  - create_dir:
      path: /app/releases/v2.3.0
      mode: "0755"
      owner: "appuser:appgroup"
  - copy:
      source: ./build/
      destination: /app/releases/v2.3.0/
      owner: "appuser:appgroup"
      mode: "0644"
  - service:
      name: app-maintenance-pages
      action: start
      timeout_sec: 30
  - service:
      name: app-backend
      action: stop
      depends_on:
        - app-worker

release_switch:
  - create_symlink:
      target: /app/releases/v2.3.0
      link_name: /app/current

post_release:
  - service:
      name: app-backend
      action: start
  - wait:
      condition: http://localhost:8080/health
  - service:
      name: app-maintenance-pages
      action: stop
  - run:
      command: /app/scripts/warm_cache.sh
      timeout_sec: 120
      env:
        CACHE_TYPE: redis

cleanup:
  - delete_dir:
      path: /app/releases/v2.2.8
      recursive: true
      # Allowed because /app/releases/* is in recursive delete allow-list
```

---

## Implementation Recommendations

### Processor Language
Implement the processor in a compiled language (Go or Rust) to produce static binaries with no runtime dependencies on target systems.

### Signature Verification
- Developers commit command files to version control
- Release pipeline signs files (e.g., with GPG) before transfer
- Processor verifies signature before execution to prevent tampering

### Permission System
Maintain a processor configuration file (`/etc/release-ops/allow-policies.yaml`) defining:

| Policy Type | Example |
|-------------|---------|
| Recursive delete paths | `/app/releases/*`, `/data/temp/*` |
| Executable directories | `/app/scripts/`, `/usr/local/release-tools/` |
| Authorized run-as users | `release_executor`, `appuser` |
| Dangerous mode overrides | `/app/logs/` with `777` allowed |

### Rollback Generation
The processor automatically generates a rollback script based on the journaled actions:
- Restore files from backup locations
- Revert symlinks to previous targets
- Restart services in correct order
- Delete newly created directories

### Logging Output
Format logs for compatibility with existing SDM logging:
```
[2026-03-22T10:30:15Z] [PRE_RELEASE] COPY source=./build/config/db.conf dest=/app/config/db.conf backup=/backups/pre_release/db.conf.20260322-103015
[2026-03-22T10:30:16Z] [RELEASE_SWITCH] CREATE_SYMLINK target=/app/releases/v2.3.0 link=/app/current old_target=/app/releases/v2.2.9
```

---

## Safety Summary

| Concern | Mitigation |
|---------|------------|
| Accidental deletion | Always move to backup; never permanent delete |
| Recursive damage | Allow-list for recursive operations on sensitive paths |
| Overwrite of active files | Automatic backup before overwrite |
| Escaped paths | Path binding to release root with allow-list overrides |
| Hung services | Timeouts on all service operations |
| Malicious commands | Signature verification, command allow-list, dedicated user |
| Unreviewed changes | Preflight phase with read-only validation |

