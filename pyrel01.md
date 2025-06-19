

## 01
In a release system using git and a local staging directory where the release files get pulled to,
the goal is to have the process compare the current commit of the release branch and the head of the branch as it is on
the remote. It must then construct a list of file operations needed to make the real file system match the staging after
the remote head is pulled down. The order of how it does this doesn't matter whether it compares current against the 
remote or pulls then does the compare of previous local to current local. The program will be in python using the 
gitpython library. For this current question, consider the process and generate dataclasses for all the objects that 
you believe will be involved. In a follow-up then we will look at the process flow itself so keep it in context.


<div style="display: flex;">
  <div style="width: 45%; padding-right: 10px;">
CL-OP-4

```python
from dataclasses import dataclass, field
from typing import List, Optional, Dict, Set
from enum import Enum
from pathlib import Path
from datetime import datetime


class FileOperation(Enum):
    """Types of file operations needed to sync filesystem"""
    CREATE = "create"
    UPDATE = "update"
    DELETE = "delete"
    RENAME = "rename"
    CHMOD = "chmod"


class FileStatus(Enum):
    """Git file status types"""
    ADDED = "added"
    MODIFIED = "modified"
    DELETED = "deleted"
    RENAMED = "renamed"
    UNTRACKED = "untracked"
    UNCHANGED = "unchanged"


@dataclass
class GitCommit:
    """Represents a git commit"""
    sha: str
    message: str
    author: str
    timestamp: datetime
    parent_shas: List[str] = field(default_factory=list)


@dataclass
class GitFile:
    """Represents a file in git with its status"""
    path: Path
    status: FileStatus
    old_path: Optional[Path] = None  # For renames
    mode: Optional[int] = None  # File permissions
    content_hash: Optional[str] = None  # Git blob hash


@dataclass
class FileChange:
    """Represents a change between two commits"""
    file: GitFile
    old_commit_sha: str
    new_commit_sha: str
    diff_stats: Optional[Dict[str, int]] = None  # additions, deletions, etc.


@dataclass
class FileSystemOperation:
    """Represents an operation to perform on the filesystem"""
    operation: FileOperation
    source_path: Path
    target_path: Optional[Path] = None  # For renames
    mode: Optional[int] = None  # For chmod operations
    content: Optional[bytes] = None  # For create/update operations
    backup_path: Optional[Path] = None  # If backing up before operation


@dataclass
class ReleaseState:
    """Current state of the release system"""
    staging_directory: Path
    current_local_commit: GitCommit
    remote_head_commit: GitCommit
    branch_name: str
    remote_name: str = "origin"


@dataclass
class SyncPlan:
    """Complete plan for syncing staging directory with remote"""
    release_state: ReleaseState
    file_changes: List[FileChange]
    operations: List[FileSystemOperation]
    total_files_affected: int
    estimated_size_change: int = 0  # In bytes
    dry_run: bool = False


@dataclass
class SyncResult:
    """Result of executing a sync plan"""
    plan: SyncPlan
    successful_operations: List[FileSystemOperation]
    failed_operations: List[FileSystemOperation]
    errors: List[str] = field(default_factory=list)
    start_time: datetime = field(default_factory=datetime.now)
    end_time: Optional[datetime] = None
    rolled_back: bool = False


@dataclass
class FileComparison:
    """Result of comparing a file between commits or filesystem"""
    path: Path
    exists_in_source: bool
    exists_in_target: bool
    source_hash: Optional[str] = None
    target_hash: Optional[str] = None
    source_mode: Optional[int] = None
    target_mode: Optional[int] = None
    is_different: bool = False
    size_difference: int = 0


@dataclass
class RepositoryConfig:
    """Configuration for the git repository"""
    repo_path: Path
    staging_path: Path
    release_branch: str
    remote_name: str = "origin"
    exclude_patterns: List[str] = field(default_factory=list)
    preserve_paths: List[Path] = field(default_factory=list)  # Don't delete these
    backup_enabled: bool = True
    backup_directory: Optional[Path] = None
```
 </div>



<div style="border-left: 1px solid #ccc; width: 45%; padding-left: 10px;">
CP-03
Below is a first cut of the “data layer” for a tiny release-orchestrator that lives on top of Git + a local staging directory.  
Everything is expressed as Python 3.9+ dataclasses (with a couple of Enum helpers) and is intentionally implementation-agnostic; nothing in here performs any real Git work yet—that will come when we wire up the process flow in the next step.

```python
# release_ds.py
from __future__ import annotations

import datetime as _dt
from dataclasses import dataclass, field
from enum import Enum
from pathlib import Path
from typing import List, Optional, Sequence

# -----------------------------------------------------------------------------
#  Enumerations
# -----------------------------------------------------------------------------

class ChangeType(str, Enum):
    """Type of change between two commits (git diff --name-status semantics)."""
    ADD     = "A"
    MODIFY  = "M"
    DELETE  = "D"
    RENAME  = "R"
    COPY    = "C"

class OperationType(str, Enum):
    """Concrete filesystem operation we’ll perform on the real target dir."""
    COPY   = "copy"     # rsync/overwrite or fresh copy
    DELETE = "delete"   # remove file/dir
    MKDIR  = "mkdir"    # create directory (when COPY won’t implicitly do it)
    RENAME = "rename"   # rare in deployment, but defined for completeness

# -----------------------------------------------------------------------------
#  Repository / Git abstractions
# -----------------------------------------------------------------------------

@dataclass(frozen=True)
class CommitRef:
    """Lightweight commit descriptor."""
    sha: str                     # full 40-char SHA
    short_sha: str               # 7-char abbrev for logs/UI
    summary: str                 # first line of commit message
    author: str
    committed_at: _dt.datetime

    @classmethod
    def from_gitpython(cls, commit) -> "CommitRef":
        """Convenience ctor from a gitpython Commit object (not implemented)."""
        return cls(
            sha=commit.hexsha,
            short_sha=commit.hexsha[:7],
            summary=commit.summary,
            author=commit.author.name,
            committed_at=_dt.datetime.fromtimestamp(commit.committed_date),
        )

@dataclass
class RepoConfig:
    """Static configuration for the repo we’re operating on."""
    repo_path: Path                  # .git root
    remote_name: str = "origin"
    branch_name: str = "release"     # branch to deploy from

@dataclass
class GitStateSnapshot:
    """
    A pair of commits representing 'local' and 'remote' states at a moment in
    time.  One of them could be None when not yet fetched.
    """
    local_head: Optional[CommitRef]
    remote_head: Optional[CommitRef]

# -----------------------------------------------------------------------------
#  Diff / Change representation
# -----------------------------------------------------------------------------

@dataclass(frozen=True)
class DiffEntry:
    """One path-level diff element between two commits."""
    path: Path                       # path relative to repo root
    change: ChangeType
    old_path: Optional[Path] = None  # set on renames
    is_dir: bool = False
    size_bytes: Optional[int] = None # can be handy for progress bars

@dataclass
class DiffSummary:
    """
    Full diff between the two commits we care about.
    (think: git diff --name-status <old> <new>)
    """
    from_commit: CommitRef
    to_commit: CommitRef
    entries: List[DiffEntry] = field(default_factory=list)

    # Helper properties
    def added(self)   -> List[DiffEntry]: return [e for e in self.entries if e.change == ChangeType.ADD]
    def modified(self)-> List[DiffEntry]: return [e for e in self.entries if e.change == ChangeType.MODIFY]
    def deleted(self) -> List[DiffEntry]: return [e for e in self.entries if e.change == ChangeType.DELETE]
    def renamed(self) -> List[DiffEntry]: return [e for e in self.entries if e.change == ChangeType.RENAME]

# -----------------------------------------------------------------------------
#  Runtime Contexts
# -----------------------------------------------------------------------------

@dataclass
class StagingContext:
    """
    Holds references to the staging working-tree *on disk* (the place we pull
    remote HEAD into before diffing against production files).
    """
    staging_root: Path            # e.g. /srv/staging/release_x
    current_commit: Optional[CommitRef] = None

@dataclass
class DeploymentContext:
    """
    Global context object passed around during the release run.
    """
    repo_cfg: RepoConfig
    staging: StagingContext
    production_root: Path         # the real directory we’re syncing to

# -----------------------------------------------------------------------------
#  Plan / Execution layer
# -----------------------------------------------------------------------------

@dataclass(frozen=True)
class FileOperation:
    """
    A single atomic file‐system operation that will bring production in sync
    with staging (or vice versa, depending on design).
    """
    op: OperationType
    src:  Optional[Path] = None   # for COPY/RENAME
    dest: Optional[Path] = None   # for COPY/RENAME
    target: Optional[Path] = None # for DELETE/MKDIR

    def pretty(self) -> str:
        if self.op == OperationType.COPY:
            return f"COPY  {self.src} -> {self.dest}"
        if self.op == OperationType.DELETE:
            return f"DELETE {self.target}"
        if self.op == OperationType.MKDIR:
            return f"MKDIR  {self.target}"
        if self.op == OperationType.RENAME:
            return f"RENAME {self.src} -> {self.dest}"
        return f"{self.op} ???"

@dataclass
class ReleasePlan:
    """
    The ordered list of FileOperation items derived from a DiffSummary (and
    maybe some additional policy-rules).  Executable by a separate engine.
    """
    from_commit: CommitRef
    to_commit: CommitRef
    operations: List[FileOperation]

    def summary(self) -> str:
        counts = {op_type: 0 for op_type in OperationType}
        for op in self.operations:
            counts[op.op] += 1
        return " | ".join(f"{op.value}:{counts[op]}" for op in OperationType)

@dataclass
class ReleaseResult:
    """
    Outcome of running a ReleasePlan.
    """
    plan: ReleasePlan
    started_at: _dt.datetime
    finished_at: _dt.datetime
    success: bool
    error: Optional[Exception] = None
    # Could add per-operation success/failure details, logs, etc.

# -----------------------------------------------------------------------------
# Handy composite structures for later process‐flow
# -----------------------------------------------------------------------------

@dataclass
class CompareAndPlanOutput:
    """
    Return type of the 'prepare' step we’ll design next:
        - Fetch remote, pull into staging,
        - Diff staging vs production,
        - Build ReleasePlan
    """
    git_state: GitStateSnapshot
    diff: DiffSummary
    plan: ReleasePlan
```

Key design thoughts / assumptions
---------------------------------
1. GitPyhton isn’t touched directly here; `CommitRef.from_gitpython()` is a placeholder that shields the rest of the app from GitPython’s heavy objects.
2. `DiffEntry` mirrors `git diff --name-status`, which maps neatly to `FileOperation` via a policy function you’ll write later.
3. The difference between `staging_root` and `production_root` is explicit in `DeploymentContext`, so we can easily support dry-runs, multiple environments, etc.
4. `ReleasePlan.operations` is intentionally ordered; even though you said order doesn’t matter, some ops (e.g., deleting a parent directory before copying children) can break things, so the planner may eventually sort them.
5. `ReleaseResult` gives us a place to persist run metadata, useful for rollbacks or audit logs.

These dataclasses should be more than enough structure to proceed to the next stage where we flesh out the control flow—fetching, diffing, building the plan, and finally executing it.


</div>


