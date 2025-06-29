[Rel Schema](#rel-schema)  
[Rel DB manager](#rel-db-manager)  
[Tag Strategy](#tag-strategy)  
[Python Integration](#python-integration)  
[Tagging Integration](#tagging-integration)  


## Rel Schema
```sql
-- Release Tracking Database Schema
-- SQLite3 compatible schema for tracking software releases

-- Standardized error codes and types for the release process
CREATE TABLE error_codes (
    error_code TEXT PRIMARY KEY,
    error_category TEXT NOT NULL
        CHECK (error_category IN ('git', 'filesystem', 'backup', 'deployment', 'validation', 'system')),
    error_description TEXT NOT NULL,
    is_retryable BOOLEAN NOT NULL DEFAULT 0,
    created_at TEXT NOT NULL DEFAULT (datetime('now'))
);

-- Insert standard error codes
INSERT INTO error_codes (error_code, error_category, error_description, is_retryable) VALUES
-- Git related errors
('GIT_PULL_FAILED', 'git', 'Failed to pull from remote repository', 1),
('GIT_CHECKOUT_FAILED', 'git', 'Failed to checkout release branch', 1),
('GIT_COMMIT_NOT_FOUND', 'git', 'Commit hash not found in repository', 0),
('GIT_MERGE_CONFLICT', 'git', 'Merge conflict detected during pull', 0),
('GIT_AUTHENTICATION_FAILED', 'git', 'Git authentication failed', 1),
('GIT_NETWORK_ERROR', 'git', 'Network error during git operation', 1),

-- Filesystem related errors
('FILE_NOT_FOUND', 'filesystem', 'Required file not found in commit', 0),
('FILE_PERMISSION_DENIED', 'filesystem', 'Permission denied accessing file', 1),
('FILE_COPY_FAILED', 'filesystem', 'Failed to copy file to destination', 1),
('FILE_DELETE_FAILED', 'filesystem', 'Failed to delete file', 1),
('FILE_RENAME_FAILED', 'filesystem', 'Failed to rename/move file', 1),
('DIRECTORY_CREATE_FAILED', 'filesystem', 'Failed to create directory', 1),
('DISK_SPACE_INSUFFICIENT', 'filesystem', 'Insufficient disk space', 0),
('FILE_LOCKED', 'filesystem', 'File is locked by another process', 1),

-- Backup related errors
('BACKUP_CREATE_FAILED', 'backup', 'Failed to create filesystem backup', 0),
('BACKUP_VERIFY_FAILED', 'backup', 'Backup verification failed', 0),
('BACKUP_RESTORE_FAILED', 'backup', 'Failed to restore from backup', 0),
('BACKUP_SPACE_INSUFFICIENT', 'backup', 'Insufficient space for backup', 0),

-- Deployment related errors
('DEPLOY_VALIDATION_FAILED', 'validation', 'Deployment validation checks failed', 0),
('SERVICE_START_FAILED', 'deployment', 'Failed to start service after deployment', 1),
('SERVICE_STOP_FAILED', 'deployment', 'Failed to stop service for deployment', 1),
('CONFIG_VALIDATION_FAILED', 'validation', 'Configuration file validation failed', 0),
('DEPENDENCY_CHECK_FAILED', 'validation', 'Dependency check failed', 0),

-- System related errors
('SYSTEM_RESOURCE_UNAVAILABLE', 'system', 'System resources unavailable', 1),
('TIMEOUT_EXCEEDED', 'system', 'Operation timeout exceeded', 1),
('UNEXPECTED_ERROR', 'system', 'Unexpected system error', 0),
('PROCESS_INTERRUPTED', 'system', 'Process was interrupted', 1);

-- Main releases table
CREATE TABLE releases (
    release_id INTEGER PRIMARY KEY AUTOINCREMENT,
    release_name TEXT NOT NULL UNIQUE,  -- YYYYmmDD_HHMMSS format
    release_version TEXT NOT NULL,      -- Same as name for your case
    target_environment TEXT,            -- dev, staging, prod, etc.
    release_branch TEXT NOT NULL,       -- Branch being released
    release_status TEXT NOT NULL DEFAULT 'initializing'
        CHECK (release_status IN ('initializing', 'backup_created', 'in_progress', 'completed', 'failed', 'restored')),
    start_timestamp TEXT NOT NULL,      -- ISO 8601 format
    end_timestamp TEXT,                 -- ISO 8601 format, NULL if in progress
    initiated_by TEXT NOT NULL,         -- Username who started the release
    release_notes TEXT,                 -- Optional release description
    backup_location TEXT,               -- Path to filesystem backup
    backup_size_bytes INTEGER,          -- Size of backup in bytes
    last_release_commit TEXT,           -- Last commit from previous release
    failure_point TEXT,                 -- Where the release failed (if applicable)
    restore_completed BOOLEAN DEFAULT 0, -- Whether restore was completed after failure
    created_at TEXT NOT NULL DEFAULT (datetime('now')),
    updated_at TEXT NOT NULL DEFAULT (datetime('now'))
);

-- Commits included in each release
CREATE TABLE release_commits (
    commit_id INTEGER PRIMARY KEY AUTOINCREMENT,
    release_id INTEGER NOT NULL,
    commit_hash TEXT NOT NULL,          -- Git commit SHA
    committer_name TEXT NOT NULL,
    committer_email TEXT NOT NULL,
    commit_timestamp TEXT NOT NULL,     -- ISO 8601 format
    commit_message TEXT,
    branch_name TEXT,
    is_merge_commit BOOLEAN NOT NULL DEFAULT 0,
    execution_order INTEGER,            -- Order in which commit was processed
    commit_status TEXT NOT NULL DEFAULT 'pending'
        CHECK (commit_status IN ('pending', 'processing', 'completed', 'failed', 'skipped')),
    created_at TEXT NOT NULL DEFAULT (datetime('now')),

    FOREIGN KEY (release_id) REFERENCES releases(release_id) ON DELETE CASCADE,
    UNIQUE(release_id, commit_hash)
);

-- File actions within each commit
CREATE TABLE file_actions (
    action_id INTEGER PRIMARY KEY AUTOINCREMENT,
    commit_id INTEGER NOT NULL,
    file_path TEXT NOT NULL,
    action_type TEXT NOT NULL
        CHECK (action_type IN ('added', 'modified', 'deleted', 'renamed', 'copied')),
    old_file_path TEXT,                 -- For renames/moves
    lines_added INTEGER DEFAULT 0,
    lines_deleted INTEGER DEFAULT 0,
    file_size_before INTEGER,           -- File size in bytes before change
    file_size_after INTEGER,            -- File size in bytes after change
    action_status TEXT NOT NULL DEFAULT 'pending'
        CHECK (action_status IN ('pending', 'processing', 'success', 'failed', 'skipped')),
    error_message TEXT,                 -- Error details if action failed
    error_code TEXT,                    -- Standardized error code
    retry_count INTEGER NOT NULL DEFAULT 0,
    execution_timestamp TEXT,           -- When this specific action was executed
    execution_duration_ms INTEGER,      -- How long the action took
    created_at TEXT NOT NULL DEFAULT (datetime('now')),

    FOREIGN KEY (commit_id) REFERENCES release_commits(commit_id) ON DELETE CASCADE,
    FOREIGN KEY (error_code) REFERENCES error_codes(error_code)
);

-- Release-level errors (for git pulls, backup creation, etc.)
CREATE TABLE release_errors (
    error_id INTEGER PRIMARY KEY AUTOINCREMENT,
    release_id INTEGER NOT NULL,
    error_code TEXT NOT NULL,
    error_message TEXT NOT NULL,
    error_timestamp TEXT NOT NULL DEFAULT (datetime('now')),
    retry_count INTEGER NOT NULL DEFAULT 0,
    resolved BOOLEAN NOT NULL DEFAULT 0,
    resolution_notes TEXT,

    FOREIGN KEY (release_id) REFERENCES releases(release_id) ON DELETE CASCADE,
    FOREIGN KEY (error_code) REFERENCES error_codes(error_code)
);
CREATE TABLE email_notifications (
    notification_id INTEGER PRIMARY KEY AUTOINCREMENT,
    release_id INTEGER NOT NULL,
    recipient_email TEXT NOT NULL,
    recipient_type TEXT NOT NULL
        CHECK (recipient_type IN ('committer', 'release_manager', 'stakeholder')),
    email_type TEXT NOT NULL
        CHECK (email_type IN ('individual_summary', 'release_summary', 'failure_alert', 'completion_notice')),
    email_status TEXT NOT NULL DEFAULT 'pending'
        CHECK (email_status IN ('pending', 'sent', 'failed', 'acknowledged')),
    sent_timestamp TEXT,
    acknowledged_timestamp TEXT,
    email_subject TEXT,
    email_body TEXT,
    error_message TEXT,                 -- If email sending failed
    created_at TEXT NOT NULL DEFAULT (datetime('now')),

    FOREIGN KEY (release_id) REFERENCES releases(release_id) ON DELETE CASCADE
);

-- Committer summary for efficient email generation
CREATE TABLE committer_summaries (
    summary_id INTEGER PRIMARY KEY AUTOINCREMENT,
    release_id INTEGER NOT NULL,
    committer_email TEXT NOT NULL,
    committer_name TEXT NOT NULL,
    total_commits INTEGER NOT NULL DEFAULT 0,
    total_files_changed INTEGER NOT NULL DEFAULT 0,
    total_lines_added INTEGER NOT NULL DEFAULT 0,
    total_lines_deleted INTEGER NOT NULL DEFAULT 0,
    successful_actions INTEGER NOT NULL DEFAULT 0,
    failed_actions INTEGER NOT NULL DEFAULT 0,
    first_commit_timestamp TEXT,
    last_commit_timestamp TEXT,
    created_at TEXT NOT NULL DEFAULT (datetime('now')),

    FOREIGN KEY (release_id) REFERENCES releases(release_id) ON DELETE CASCADE,
    UNIQUE(release_id, committer_email)
);

-- Indexes for performance
CREATE INDEX idx_releases_name ON releases(release_name);
CREATE INDEX idx_releases_status ON releases(release_status);
CREATE INDEX idx_releases_timestamp ON releases(start_timestamp);

CREATE INDEX idx_commits_release ON release_commits(release_id);
CREATE INDEX idx_commits_committer ON release_commits(committer_email);
CREATE INDEX idx_commits_hash ON release_commits(commit_hash);
CREATE INDEX idx_commits_status ON release_commits(commit_status);

CREATE INDEX idx_actions_commit ON file_actions(commit_id);
CREATE INDEX idx_actions_status ON file_actions(action_status);
CREATE INDEX idx_actions_file_path ON file_actions(file_path);

CREATE INDEX idx_notifications_release ON email_notifications(release_id);
CREATE INDEX idx_notifications_recipient ON email_notifications(recipient_email);
CREATE INDEX idx_notifications_status ON email_notifications(email_status);

CREATE INDEX idx_summaries_release ON committer_summaries(release_id);
CREATE INDEX idx_summaries_committer ON committer_summaries(committer_email);

-- Triggers to maintain data consistency

-- Update release timestamp on changes
CREATE TRIGGER update_release_timestamp
    AFTER UPDATE ON releases
    FOR EACH ROW
BEGIN
    UPDATE releases
    SET updated_at = datetime('now')
    WHERE release_id = NEW.release_id;
END;

-- Automatically update committer summaries when file actions change
CREATE TRIGGER update_committer_summary_on_action_change
    AFTER UPDATE OF action_status ON file_actions
    FOR EACH ROW
BEGIN
    -- Update the committer summary when action status changes
    INSERT OR REPLACE INTO committer_summaries (
        release_id, committer_email, committer_name,
        total_commits, total_files_changed, total_lines_added, total_lines_deleted,
        successful_actions, failed_actions, first_commit_timestamp, last_commit_timestamp
    )
    SELECT
        rc.release_id,
        rc.committer_email,
        rc.committer_name,
        COUNT(DISTINCT rc.commit_id) as total_commits,
        COUNT(fa.action_id) as total_files_changed,
        COALESCE(SUM(fa.lines_added), 0) as total_lines_added,
        COALESCE(SUM(fa.lines_deleted), 0) as total_lines_deleted,
        COUNT(CASE WHEN fa.action_status = 'success' THEN 1 END) as successful_actions,
        COUNT(CASE WHEN fa.action_status = 'failed' THEN 1 END) as failed_actions,
        MIN(rc.commit_timestamp) as first_commit_timestamp,
        MAX(rc.commit_timestamp) as last_commit_timestamp
    FROM release_commits rc
    JOIN file_actions fa ON rc.commit_id = fa.commit_id
    WHERE rc.committer_email = (
        SELECT committer_email
        FROM release_commits
        WHERE commit_id = NEW.commit_id
    )
    AND rc.release_id = (
        SELECT release_id
        FROM release_commits
        WHERE commit_id = NEW.commit_id
    )
    GROUP BY rc.release_id, rc.committer_email, rc.committer_name;
END;

-- Views for common queries

-- Release overview with statistics
CREATE VIEW release_overview AS
SELECT
    r.release_id,
    r.release_name,
    r.release_status,
    r.release_branch,
    r.start_timestamp,
    r.end_timestamp,
    r.initiated_by,
    r.backup_location,
    r.backup_size_bytes,
    r.failure_point,
    r.restore_completed,
    COUNT(DISTINCT rc.commit_id) as total_commits,
    COUNT(DISTINCT rc.committer_email) as unique_committers,
    COUNT(fa.action_id) as total_file_actions,
    COUNT(CASE WHEN fa.action_status = 'success' THEN 1 END) as successful_actions,
    COUNT(CASE WHEN fa.action_status = 'failed' THEN 1 END) as failed_actions,
    COALESCE(SUM(fa.lines_added), 0) as total_lines_added,
    COALESCE(SUM(fa.lines_deleted), 0) as total_lines_deleted,
    COUNT(DISTINCT re.error_id) as release_level_errors
FROM releases r
LEFT JOIN release_commits rc ON r.release_id = rc.release_id
LEFT JOIN file_actions fa ON rc.commit_id = fa.commit_id
LEFT JOIN release_errors re ON r.release_id = re.release_id
GROUP BY r.release_id, r.release_name, r.release_status, r.release_branch,
         r.start_timestamp, r.end_timestamp, r.initiated_by, r.backup_location,
         r.backup_size_bytes, r.failure_point, r.restore_completed;

-- Failed actions summary for troubleshooting
CREATE VIEW failed_actions_summary AS
SELECT
    r.release_name,
    rc.committer_email,
    rc.commit_hash,
    fa.file_path,
    fa.action_type,
    fa.error_code,
    ec.error_description,
    ec.error_category,
    ec.is_retryable,
    fa.error_message,
    fa.retry_count,
    fa.execution_timestamp
FROM releases r
JOIN release_commits rc ON r.release_id = rc.release_id
JOIN file_actions fa ON rc.commit_id = fa.commit_id
LEFT JOIN error_codes ec ON fa.error_code = ec.error_code
WHERE fa.action_status = 'failed'
ORDER BY r.release_name DESC, rc.committer_email, fa.execution_timestamp;

-- Release errors summary
CREATE VIEW release_errors_summary AS
SELECT
    r.release_name,
    r.release_status,
    re.error_code,
    ec.error_description,
    ec.error_category,
    ec.is_retryable,
    re.error_message,
    re.retry_count,
    re.resolved,
    re.error_timestamp
FROM releases r
JOIN release_errors re ON r.release_id = re.release_id
LEFT JOIN error_codes ec ON re.error_code = ec.error_code
ORDER BY r.release_name DESC, re.error_timestamp;

-- Committer activity across releases
CREATE VIEW committer_activity AS
SELECT
    rc.committer_email,
    rc.committer_name,
    COUNT(DISTINCT r.release_id) as releases_participated,
    COUNT(DISTINCT rc.commit_id) as total_commits,
    COUNT(fa.action_id) as total_file_actions,
    COALESCE(SUM(fa.lines_added), 0) as total_lines_added,
    COALESCE(SUM(fa.lines_deleted), 0) as total_lines_deleted,
    MIN(rc.commit_timestamp) as first_commit,
    MAX(rc.commit_timestamp) as latest_commit
FROM release_commits rc
JOIN releases r ON rc.release_id = r.release_id
LEFT JOIN file_actions fa ON rc.commit_id = fa.commit_id
GROUP BY rc.committer_email, rc.committer_name
ORDER BY total_commits DESC;
```

## Rel DB manager
```python
"""Release tracking database manager for software deployments.

This module provides database operations and email generation functionality
for tracking software releases, commits, and file actions.
"""

import sqlite3
import json
from datetime import datetime
from typing import Dict, List, Optional, Tuple, Any
from dataclasses import dataclass
from pathlib import Path


@dataclass
class CommitInfo:
    """Information about a commit in a release."""
    commit_hash: str
    committer_name: str
    committer_email: str
    commit_timestamp: str
    commit_message: str
    branch_name: str
    is_merge_commit: bool = False


@dataclass
class FileAction:
    """Information about a file action within a commit."""
    file_path: str
    action_type: str  # 'added', 'modified', 'deleted', 'renamed', 'copied'
    old_file_path: Optional[str] = None
    lines_added: int = 0
    lines_deleted: int = 0
    file_size_before: Optional[int] = None
    file_size_after: Optional[int] = None


@dataclass
class ReleaseInfo:
    """Information about a release."""
    release_name: str
    release_version: str
    target_environment: str
    release_branch: str
    initiated_by: str
    release_notes: Optional[str] = None


class ReleaseTracker:
    """Database manager for release tracking operations."""
    
    def __init__(self, db_path: str = "release_tracker.db"):
        """Initialize the release tracker.
        
        Args:
            db_path: Path to the SQLite database file.
        """
        self.db_path = db_path
        self._init_database()
    
    def _init_database(self) -> None:
        """Initialize the database with schema if it doesn't exist."""
        # Database initialization would use the schema from the artifact
        # This is a placeholder for the actual schema creation
        pass
    
    def create_release(self, release_info: ReleaseInfo) -> int:
        """Create a new release record.
        
        Args:
            release_info: Release information.
            
        Returns:
            The release ID of the created release.
            
        Raises:
            sqlite3.IntegrityError: If release name already exists.
        """
        with sqlite3.connect(self.db_path) as conn:
            cursor = conn.cursor()
            
            cursor.execute("""
                INSERT INTO releases (
                    release_name, release_version, target_environment,
                    release_branch, start_timestamp, initiated_by, release_notes
                ) VALUES (?, ?, ?, ?, ?, ?, ?)
            """, (
                release_info.release_name,
                release_info.release_version,
                release_info.target_environment,
                release_info.release_branch,
                datetime.now().isoformat(),
                release_info.initiated_by,
                release_info.release_notes
            ))
            
            return cursor.lastrowid
    
    def update_release_status(self, release_id: int, status: str, 
                            failure_point: Optional[str] = None) -> None:
        """Update the status of a release.
        
        Args:
            release_id: ID of the release to update.
            status: New status of the release.
            failure_point: Point where release failed (if applicable).
        """
        with sqlite3.connect(self.db_path) as conn:
            cursor = conn.cursor()
            
            end_timestamp = None
            if status in ('completed', 'failed', 'restored'):
                end_timestamp = datetime.now().isoformat()
            
            cursor.execute("""
                UPDATE releases 
                SET release_status = ?, end_timestamp = ?, failure_point = ?
                WHERE release_id = ?
            """, (status, end_timestamp, failure_point, release_id))
    
    def record_backup_info(self, release_id: int, backup_location: str, 
                          backup_size: int) -> None:
        """Record backup information for a release.
        
        Args:
            release_id: ID of the release.
            backup_location: Path to the backup.
            backup_size: Size of backup in bytes.
        """
        with sqlite3.connect(self.db_path) as conn:
            cursor = conn.cursor()
            
            cursor.execute("""
                UPDATE releases 
                SET backup_location = ?, backup_size_bytes = ?, release_status = 'backup_created'
                WHERE release_id = ?
            """, (backup_location, backup_size, release_id))
    
    def add_commit_to_release(self, release_id: int, commit_info: CommitInfo) -> int:
        """Add a commit to a release.
        
        Args:
            release_id: ID of the release.
            commit_info: Information about the commit.
            
        Returns:
            The commit ID of the added commit.
        """
        with sqlite3.connect(self.db_path) as conn:
            cursor = conn.cursor()
            
            cursor.execute("""
                INSERT INTO release_commits (
                    release_id, commit_hash, committer_name, committer_email,
                    commit_timestamp, commit_message, branch_name, is_merge_commit
                ) VALUES (?, ?, ?, ?, ?, ?, ?, ?)
            """, (
                release_id,
                commit_info.commit_hash,
                commit_info.committer_name,
                commit_info.committer_email,
                commit_info.commit_timestamp,
                commit_info.commit_message,
                commit_info.branch_name,
                commit_info.is_merge_commit
            ))
            
            return cursor.lastrowid
    
    def add_file_action(self, commit_id: int, file_action: FileAction) -> int:
        """Add a file action to a commit.
        
        Args:
            commit_id: ID of the commit.
            file_action: Information about the file action.
            
        Returns:
            The action ID of the added file action.
        """
        with sqlite3.connect(self.db_path) as conn:
            cursor = conn.cursor()
            
            cursor.execute("""
                INSERT INTO file_actions (
                    commit_id, file_path, action_type, old_file_path,
                    lines_added, lines_deleted, file_size_before, file_size_after
                ) VALUES (?, ?, ?, ?, ?, ?, ?, ?)
            """, (
                commit_id,
                file_action.file_path,
                file_action.action_type,
                file_action.old_file_path,
                file_action.lines_added,
                file_action.lines_deleted,
                file_action.file_size_before,
                file_action.file_size_after
            ))
            
            return cursor.lastrowid
    
    def update_file_action_status(self, action_id: int, status: str, 
                                 error_code: Optional[str] = None,
                                 error_message: Optional[str] = None,
                                 execution_duration_ms: Optional[int] = None) -> None:
        """Update the status of a file action.
        
        Args:
            action_id: ID of the file action.
            status: New status of the action.
            error_code: Error code if action failed.
            error_message: Error message if action failed.
            execution_duration_ms: Duration of execution in milliseconds.
        """
        with sqlite3.connect(self.db_path) as conn:
            cursor = conn.cursor()
            
            cursor.execute("""
                UPDATE file_actions 
                SET action_status = ?, error_code = ?, error_message = ?,
                    execution_timestamp = ?, execution_duration_ms = ?
                WHERE action_id = ?
            """, (
                status, error_code, error_message,
                datetime.now().isoformat(), execution_duration_ms, action_id
            ))
    
    def record_release_error(self, release_id: int, error_code: str, 
                           error_message: str) -> int:
        """Record a release-level error.
        
        Args:
            release_id: ID of the release.
            error_code: Standardized error code.
            error_message: Detailed error message.
            
        Returns:
            The error ID of the recorded error.
        """
        with sqlite3.connect(self.db_path) as conn:
            cursor = conn.cursor()
            
            cursor.execute("""
                INSERT INTO release_errors (release_id, error_code, error_message)
                VALUES (?, ?, ?)
            """, (release_id, error_code, error_message))
            
            return cursor.lastrowid
    
    def get_release_summary(self, release_id: int) -> Dict[str, Any]:
        """Get a comprehensive summary of a release.
        
        Args:
            release_id: ID of the release.
            
        Returns:
            Dictionary containing release summary information.
        """
        with sqlite3.connect(self.db_path) as conn:
            conn.row_factory = sqlite3.Row
            cursor = conn.cursor()
            
            cursor.execute("""
                SELECT * FROM release_overview WHERE release_id = ?
            """, (release_id,))
            
            result = cursor.fetchone()
            return dict(result) if result else {}
    
    def get_committer_summary(self, release_id: int, committer_email: str) -> Dict[str, Any]:
        """Get summary information for a specific committer in a release.
        
        Args:
            release_id: ID of the release.
            committer_email: Email of the committer.
            
        Returns:
            Dictionary containing committer summary information.
        """
        with sqlite3.connect(self.db_path) as conn:
            conn.row_factory = sqlite3.Row
            cursor = conn.cursor()
            
            cursor.execute("""
                SELECT * FROM committer_summaries 
                WHERE release_id = ? AND committer_email = ?
            """, (release_id, committer_email))
            
            result = cursor.fetchone()
            return dict(result) if result else {}
    
    def get_failed_actions(self, release_id: int) -> List[Dict[str, Any]]:
        """Get all failed actions for a release.
        
        Args:
            release_id: ID of the release.
            
        Returns:
            List of dictionaries containing failed action information.
        """
        with sqlite3.connect(self.db_path) as conn:
            conn.row_factory = sqlite3.Row
            cursor = conn.cursor()
            
            cursor.execute("""
                SELECT * FROM failed_actions_summary 
                WHERE release_name = (
                    SELECT release_name FROM releases WHERE release_id = ?
                )
            """, (release_id,))
            
            return [dict(row) for row in cursor.fetchall()]
    
    def get_release_errors(self, release_id: int) -> List[Dict[str, Any]]:
        """Get all release-level errors for a release.
        
        Args:
            release_id: ID of the release.
            
        Returns:
            List of dictionaries containing error information.
        """
        with sqlite3.connect(self.db_path) as conn:
            conn.row_factory = sqlite3.Row
            cursor = conn.cursor()
            
            cursor.execute("""
                SELECT * FROM release_errors_summary 
                WHERE release_name = (
                    SELECT release_name FROM releases WHERE release_id = ?
                )
            """, (release_id,))
            
            return [dict(row) for row in cursor.fetchall()]
    
    def get_unique_committers(self, release_id: int) -> List[str]:
        """Get list of unique committer emails for a release.
        
        Args:
            release_id: ID of the release.
            
        Returns:
            List of unique committer email addresses.
        """
        with sqlite3.connect(self.db_path) as conn:
            cursor = conn.cursor()
            
            cursor.execute("""
                SELECT DISTINCT committer_email FROM release_commits 
                WHERE release_id = ?
            """, (release_id,))
            
            return [row[0] for row in cursor.fetchall()]
    
    def record_email_notification(self, release_id: int, recipient_email: str,
                                 recipient_type: str, email_type: str,
                                 email_subject: str, email_body: str) -> int:
        """Record an email notification.
        
        Args:
            release_id: ID of the release.
            recipient_email: Email address of recipient.
            recipient_type: Type of recipient (committer, release_manager, etc.).
            email_type: Type of email (individual_summary, release_summary, etc.).
            email_subject: Subject of the email.
            email_body: Body content of the email.
            
        Returns:
            The notification ID of the recorded email.
        """
        with sqlite3.connect(self.db_path) as conn:
            cursor = conn.cursor()
            
            cursor.execute("""
                INSERT INTO email_notifications (
                    release_id, recipient_email, recipient_type, email_type,
                    email_subject, email_body
                ) VALUES (?, ?, ?, ?, ?, ?)
            """, (
                release_id, recipient_email, recipient_type, email_type,
                email_subject, email_body
            ))
            
            return cursor.lastrowid
    
    def update_email_status(self, notification_id: int, status: str,
                           error_message: Optional[str] = None) -> None:
        """Update the status of an email notification.
        
        Args:
            notification_id: ID of the notification.
            status: New status of the email.
            error_message: Error message if email sending failed.
        """
        with sqlite3.connect(self.db_path) as conn:
            cursor = conn.cursor()
            
            sent_timestamp = None
            if status == 'sent':
                sent_timestamp = datetime.now().isoformat()
            
            cursor.execute("""
                UPDATE email_notifications 
                SET email_status = ?, sent_timestamp = ?, error_message = ?
                WHERE notification_id = ?
            """, (status, sent_timestamp, error_message, notification_id))


class EmailGenerator:
    """Generates email content for release notifications."""
    
    def __init__(self, tracker: ReleaseTracker):
        """Initialize email generator.
        
        Args:
            tracker: ReleaseTracker instance for database operations.
        """
        self.tracker = tracker
    
    def generate_committer_email(self, release_id: int, committer_email: str) -> Tuple[str, str]:
        """Generate email content for a specific committer.
        
        Args:
            release_id: ID of the release.
            committer_email: Email of the committer.
            
        Returns:
            Tuple of (subject, body) for the email.
        """
        release_summary = self.tracker.get_release_summary(release_id)
        committer_summary = self.tracker.get_committer_summary(release_id, committer_email)
        
        if not release_summary or not committer_summary:
            return "", ""
        
        subject = f"Release {release_summary['release_name']} - Your Changes Summary"
        
        status_emoji = "✅" if release_summary['release_status'] == 'completed' else "❌"
        
        body = f"""
Hello {committer_summary['committer_name']},

{status_emoji} Release {release_summary['release_name']} Status: {release_summary['release_status'].upper()}

Your contributions to this release:
• {committer_summary['total_commits']} commits
• {committer_summary['total_files_changed']} files changed
• {committer_summary['total_lines_added']} lines added
• {committer_summary['total_lines_deleted']} lines deleted

Action Results:
• {committer_summary['successful_actions']} successful actions
• {committer_summary['failed_actions']} failed actions

Release Details:
• Started: {release_summary['start_timestamp']}
• Environment: {release_summary['target_environment']}
• Branch: {release_summary['release_branch']}
"""

        # Add failure details if there were any for this committer
        failed_actions = [action for action in self.tracker.get_failed_actions(release_id) 
                         if action['committer_email'] == committer_email]
        
        if failed_actions:
            body += "\n⚠️  Failed Actions for Your Commits:\n"
            for action in failed_actions:
                body += f"• {action['file_path']} ({action['action_type']}): {action['error_description']}\n"
        
        body += f"""
Best regards,
Release Management System
        """
        
        return subject, body.strip()
    
    def generate_release_manager_email(self, release_id: int, manager_email: str) -> Tuple[str, str]:
        """Generate comprehensive email for release manager.
        
        Args:
            release_id: ID of the release.
            manager_email: Email of the release manager.
            
        Returns:
            Tuple of (subject, body) for the email.
        """
        release_summary = self.tracker.get_release_summary(release_id)
        failed_actions = self.tracker.get_failed_actions(release_id)
        release_errors = self.tracker.get_release_errors(release_id)
        
        if not release_summary:
            return "", ""
        
        status_emoji = "✅" if release_summary['release_status'] == 'completed' else "❌"
        subject = f"Release {release_summary['release_name']} - Complete Summary"
        
        # Calculate success rate
        total_actions = release_summary['total_file_actions']
        success_rate = 0
        if total_actions > 0:
            success_rate = (release_summary['successful_actions'] / total_actions) * 100
        
        body = f"""
Release Manager Summary - {release_summary['release_name']}

{status_emoji} RELEASE STATUS: {release_summary['release_status'].upper()}

📊 OVERVIEW
• Release Name: {release_summary['release_name']}
• Environment: {release_summary['target_environment']}
• Branch: {release_summary['release_branch']}
• Initiated by: {release_summary['initiated_by']}
• Started: {release_summary['start_timestamp']}
• Completed: {release_summary['end_timestamp'] or 'In Progress'}

📈 STATISTICS
• Total Commits: {release_summary['total_commits']}
• Unique Committers: {release_summary['unique_committers']}
• Total File Actions: {release_summary['total_file_actions']}
• Success Rate: {success_rate:.1f}%
• Lines Added: {release_summary['total_lines_added']:,}
• Lines Deleted: {release_summary['total_lines_deleted']:,}

✅ SUCCESSFUL ACTIONS: {release_summary['successful_actions']}
❌ FAILED ACTIONS: {release_summary['failed_actions']}
"""

        # Add backup information
        if release_summary.get('backup_location'):
            backup_size_mb = release_summary['backup_size_bytes'] / (1024 * 1024)
            body += f"""
💾 BACKUP INFORMATION
• Location: {release_summary['backup_location']}
• Size: {backup_size_mb:.1f} MB
• Restore Status: {'Completed' if release_summary['restore_completed'] else 'Available'}
"""

        # Add failure details if any
        if release_summary['failure_point']:
            body += f"""
⚠️  FAILURE POINT: {release_summary['failure_point']}
"""

        # Add release-level errors
        if release_errors:
            body += "\n🚨 RELEASE-LEVEL ERRORS:\n"
            for error in release_errors:
                body += f"• {error['error_code']}: {error['error_description']}\n"
                if error['error_message']:
                    body += f"  Details: {error['error_message']}\n"

        # Add file action failures
        if failed_actions:
            body += "\n📋 FAILED FILE ACTIONS BY COMMITTER:\n"
            
            # Group by committer
            by_committer = {}
            for action in failed_actions:
                email = action['committer_email']
                if email not in by_committer:
                    by_committer[email] = []
                by_committer[email].append(action)
            
            for committer_email, actions in by_committer.items():
                body += f"\n{committer_email}:\n"
                for action in actions:
                    body += f"  • {action['file_path']} ({action['action_type']})\n"
                    body += f"    Error: {action['error_description']}\n"
                    if action['is_retryable']:
                        body += f"    Retries: {action['retry_count']} (Retryable)\n"

        body += """
Best regards,
Release Management System
        """
        
        return subject, body.strip()


def create_database_schema(db_path: str) -> None:
    """Create the database schema from scratch.
    
    Args:
        db_path: Path to the SQLite database file.
    """
    # Read the schema from the artifact and execute it
    # This would contain the full schema creation SQL
    schema_sql = """
    -- The complete schema from the artifact would go here
    -- This is a placeholder for the actual implementation
    """
    
    with sqlite3.connect(db_path) as conn:
        # Execute schema creation
        # conn.executescript(schema_sql)
        pass


# Example usage
if __name__ == "__main__":
    # Initialize the tracker
    tracker = ReleaseTracker("release_tracker.db")
    
    # Create a sample release
    release_info = ReleaseInfo(
        release_name="20250625_143000",
        release_version="20250625_143000",
        target_environment="production",
        release_branch="release/v2.1.0",
        initiated_by="rog_release_manager",
        release_notes="Quarterly feature release with bug fixes"
    )
    
    release_id = tracker.create_release(release_info)
    print(f"Created release with ID: {release_id}")
    
    # Record backup
    tracker.record_backup_info(release_id, "/backups/20250625_143000.tar.gz", 1073741824)
    
    # Add a commit
    commit_info = CommitInfo(
        commit_hash="abc123def456",
        committer_name="John Doe",
        committer_email="john.doe@company.com",
        commit_timestamp="2025-06-25T14:25:00",
        commit_message="Fix critical bug in payment processing",
        branch_name="feature/payment-fix"
    )
    
    commit_id = tracker.add_commit_to_release(release_id, commit_info)
    
    # Add file actions
    file_action = FileAction(
        file_path="src/payment/processor.py",
        action_type="modified",
        lines_added=15,
        lines_deleted=8,
        file_size_before=2048,
        file_size_after=2156
    )
    
    action_id = tracker.add_file_action(commit_id, file_action)
    
    # Update action status
    tracker.update_file_action_status(action_id, "success", execution_duration_ms=250)
    
    # Complete the release
    tracker.update_release_status(release_id, "completed")
    
    # Generate emails
    email_gen = EmailGenerator(tracker)
    
    # Generate committer email
    subject, body = email_gen.generate_committer_email(release_id, "john.doe@company.com")
    print(f"\nCommitter Email Subject: {subject}")
    print(f"Committer Email Body:\n{body}")
    
    # Generate manager email
    subject, body = email_gen.generate_release_manager_email(release_id, "rog@company.com")
    print(f"\nManager Email Subject: {subject}")
    print(f"Manager Email Body:\n{body}")

```

## Tag Strategy
# Git Tagging Strategy for Multi-Environment Releases

## Tag Naming Conventions

### 1. Environment Release Tags (Permanent)
**Format:** `{environment}-{YYYYMMDD}-{HHMMSS}`

**Examples:**
- `dev-20250625-143022`
- `qa-20250625-151045` 
- `uat-20250625-163012`
- `prod-20250625-180000`

**Usage:**
- Created automatically when each release completes
- Permanent tags that never move or get deleted
- Provides exact timestamp of when release occurred
- Enables tracking any commit back to its release history

### 2. Production Pointer Tags (Moving)
**Format:** Standard names that move to point to current states

**Tags:**
- `prod-current` → Points to the last completed production release
- `prod-previous` → Points to the release before the current one  
- `prod-next` → Points to the commit planned for next production release

**Usage:**
- Only used for production environment
- Moved automatically after each production release
- Provides easy reference points without memorizing timestamps
- Helps teams quickly identify release states

### 3. Hotfix Tags (When Applicable)
**Format:** `hotfix-{environment}-{YYYYMMDD}-{HHMMSS}`

**Examples:**
- `hotfix-prod-20250625-203015`
- `hotfix-uat-20250625-201200`

**Usage:**
- Used when releases skip environment lanes
- Maintains same timestamp format for consistency
- Clearly identifies emergency releases

## Tag Management Workflow

### Environment Releases (dev, qa, uat, prod)

```bash
# 1. After successful release completion
git tag {environment}-{timestamp} {commit_hash}
git push origin {environment}-{timestamp}

# 2. For production only - update pointer tags
git tag -f prod-previous prod-current     # Move previous to current
git tag -f prod-current {new_release_tag} # Move current to new release
git tag -f prod-next {next_planned_commit} # Update next planned
git push origin --tags --force
```

### Hotfix Releases

```bash
# Tag the hotfix
git tag hotfix-{environment}-{timestamp} {commit_hash}
git push origin hotfix-{environment}-{timestamp}

# If hotfix goes to production, also update pointer tags
git tag -f prod-previous prod-current
git tag -f prod-current hotfix-prod-{timestamp}
git push origin --tags --force
```

## Integration with Release Database

### Database Schema Addition
```sql
-- Add to existing releases table
ALTER TABLE releases ADD COLUMN git_tag TEXT;
ALTER TABLE releases ADD COLUMN is_hotfix BOOLEAN DEFAULT 0;

-- Index for tag lookups
CREATE INDEX idx_releases_tag ON releases(git_tag);
```

### Python Integration
```python
def create_release_tag(self, release_id: int, commit_hash: str, is_hotfix: bool = False) -> str:
    """Create and record git tag for release."""
    release = self.get_release(release_id)
    
    # Generate tag name
    prefix = "hotfix-" if is_hotfix else ""
    tag_name = f"{prefix}{release['target_environment']}-{release['release_name']}"
    
    # Create git tag
    subprocess.run(['git', 'tag', tag_name, commit_hash])
    subprocess.run(['git', 'push', 'origin', tag_name])
    
    # Update database
    with sqlite3.connect(self.db_path) as conn:
        conn.execute("UPDATE releases SET git_tag = ?, is_hotfix = ? WHERE release_id = ?",
                    (tag_name, is_hotfix, release_id))
    
    # Handle production pointer tags
    if release['target_environment'] == 'prod':
        self._update_prod_pointer_tags(tag_name)
    
    return tag_name

def _update_prod_pointer_tags(self, new_prod_tag: str):
    """Update production pointer tags after release."""
    # Move current to previous
    subprocess.run(['git', 'tag', '-f', 'prod-previous', 'prod-current'], 
                   capture_output=True)
    
    # Move new release to current  
    subprocess.run(['git', 'tag', '-f', 'prod-current', new_prod_tag])
    
    # Push updated tags
    subprocess.run(['git', 'push', 'origin', '--tags', '--force'])
```

## Query Examples

### Find Release History for a Commit
```bash
# Show all tags containing a specific commit
git tag --contains {commit_hash}

# Show which releases included a specific commit
git tag --contains {commit_hash} | grep -E "(dev|qa|uat|prod)-[0-9]"
```

### Find Commits Between Releases
```bash
# Commits between two production releases
git log prod-previous..prod-current --oneline

# Commits in next planned release
git log prod-current..prod-next --oneline
```

### Database Queries
```sql
-- Find all releases for a specific commit
SELECT r.*, rc.commit_hash 
FROM releases r
JOIN release_commits rc ON r.release_id = rc.release_id
WHERE rc.commit_hash = 'abc123def456';

-- Find release progression for commits
SELECT DISTINCT r.target_environment, r.git_tag, r.start_timestamp
FROM releases r
JOIN release_commits rc ON r.release_id = rc.release_id  
WHERE rc.commit_hash = 'abc123def456'
ORDER BY r.start_timestamp;
```

## Best Practices

### For Development Teams
1. **Never manually create release tags** - always automated through release process
2. **Use pointer tags for scripts**: Reference `prod-current` instead of specific timestamps
3. **Check tag history**: Use `git tag --contains` to verify commit release history
4. **Hotfix identification**: Hotfix tags clearly show emergency releases

### For Release Management
1. **Verify UAT precedence**: Before prod release, confirm commits exist in UAT tags
2. **Backup tag state**: Before moving pointer tags, ensure previous state is recorded
3. **Audit trail**: All tag operations logged in release database
4. **Cleanup policy**: Permanent tags never deleted, but document retention for very old tags

### Tag Verification Script
```bash
#!/bin/bash
# verify_commit_precedence.sh - Check if commit was released to UAT before prod

commit=$1
uat_tags=$(git tag --contains $commit | grep "uat-")
prod_tags=$(git tag --contains $commit | grep "prod-")

if [[ -n "$prod_tags" && -z "$uat_tags" ]]; then
    echo "ERROR: Commit $commit found in prod but not UAT!"
    exit 1
fi

echo "Commit $commit properly released through environments"
```

## Benefits of This Strategy

1. **Simple Format**: Easy timestamp-based naming that teams can understand
2. **Permanent History**: Every release permanently tagged and traceable
3. **Production Focus**: Special pointer tags only where needed (production)
4. **Hotfix Clarity**: Clear identification of emergency releases
5. **Database Integration**: Tags stored and queryable through release database
6. **Audit Compliance**: Complete trail of what was released when and by whom
7. **Automation Friendly**: Consistent format enables reliable scripting

This strategy provides the tracking you need while keeping complexity minimal for your teams.

## Tagging Integration
```python
"""Git tagging integration for release tracking system.

This module extends the release tracker with git tagging functionality
to permanently mark release states and manage production pointer tags.
"""

import subprocess
import sqlite3
import re
from typing import List, Dict, Optional, Tuple, Any
from datetime import datetime
from dataclasses import dataclass

from release_tracker import ReleaseTracker  # Assuming the previous module


@dataclass
class TagInfo:
    """Information about a git tag."""
    tag_name: str
    commit_hash: str
    tag_date: str
    is_hotfix: bool = False


class GitTagManager:
    """Manages git tagging operations for releases."""
    
    def __init__(self, repo_path: str = "."):
        """Initialize git tag manager.
        
        Args:
            repo_path: Path to the git repository.
        """
        self.repo_path = repo_path
    
    def create_tag(self, tag_name: str, commit_hash: str, message: Optional[str] = None) -> bool:
        """Create a git tag.
        
        Args:
            tag_name: Name of the tag to create.
            commit_hash: Commit hash to tag.
            message: Optional tag message.
            
        Returns:
            True if tag creation successful, False otherwise.
        """
        try:
            cmd = ['git', 'tag']
            if message:
                cmd.extend(['-a', tag_name, '-m', message, commit_hash])
            else:
                cmd.extend([tag_name, commit_hash])
            
            result = subprocess.run(cmd, cwd=self.repo_path, capture_output=True, text=True)
            return result.returncode == 0
        except Exception:
            return False
    
    def push_tag(self, tag_name: str) -> bool:
        """Push a tag to remote repository.
        
        Args:
            tag_name: Name of the tag to push.
            
        Returns:
            True if push successful, False otherwise.
        """
        try:
            result = subprocess.run(
                ['git', 'push', 'origin', tag_name],
                cwd=self.repo_path, capture_output=True, text=True
            )
            return result.returncode == 0
        except Exception:
            return False
    
    def move_tag(self, tag_name: str, new_commit_hash: str, force: bool = True) -> bool:
        """Move an existing tag to a new commit.
        
        Args:
            tag_name: Name of the tag to move.
            new_commit_hash: New commit hash for the tag.
            force: Whether to force the move.
            
        Returns:
            True if move successful, False otherwise.
        """
        try:
            cmd = ['git', 'tag']
            if force:
                cmd.append('-f')
            cmd.extend([tag_name, new_commit_hash])
            
            result = subprocess.run(cmd, cwd=self.repo_path, capture_output=True, text=True)
            return result.returncode == 0
        except Exception:
            return False
    
    def push_tags_force(self) -> bool:
        """Force push all tags to remote.
        
        Returns:
            True if push successful, False otherwise.
        """
        try:
            result = subprocess.run(
                ['git', 'push', 'origin', '--tags', '--force'],
                cwd=self.repo_path, capture_output=True, text=True
            )
            return result.returncode == 0
        except Exception:
            return False
    
    def get_tags_for_commit(self, commit_hash: str) -> List[str]:
        """Get all tags that contain a specific commit.
        
        Args:
            commit_hash: Commit hash to search for.
            
        Returns:
            List of tag names containing the commit.
        """
        try:
            result = subprocess.run(
                ['git', 'tag', '--contains', commit_hash],
                cwd=self.repo_path, capture_output=True, text=True
            )
            if result.returncode == 0:
                return [tag.strip() for tag in result.stdout.split('\n') if tag.strip()]
            return []
        except Exception:
            return []
    
    def get_commit_for_tag(self, tag_name: str) -> Optional[str]:
        """Get the commit hash for a specific tag.
        
        Args:
            tag_name: Name of the tag.
            
        Returns:
            Commit hash or None if tag doesn't exist.
        """
        try:
            result = subprocess.run(
                ['git', 'rev-list', '-n', '1', tag_name],
                cwd=self.repo_path, capture_output=True, text=True
            )
            if result.returncode == 0:
                return result.stdout.strip()
            return None
        except Exception:
            return None
    
    def verify_commit_environment_precedence(self, commit_hash: str, target_env: str) -> Tuple[bool, str]:
        """Verify that a commit has been released to prerequisite environments.
        
        Args:
            commit_hash: Commit hash to verify.
            target_env: Target environment for release.
            
        Returns:
            Tuple of (is_valid, error_message).
        """
        # Define environment precedence
        env_order = ['dev', 'qa', 'uat', 'prod']
        
        if target_env not in env_order:
            return False, f"Unknown environment: {target_env}"
        
        target_index = env_order.index(target_env)
        
        # For production, must have been in UAT
        if target_env == 'prod':
            tags = self.get_tags_for_commit(commit_hash)
            uat_tags = [tag for tag in tags if tag.startswith('uat-') or tag.startswith('hotfix-uat-')]
            
            if not uat_tags:
                return False, f"Commit {commit_hash} not found in any UAT release"
        
        return True, "Precedence verification passed"


class ReleaseTagManager:
    """Integrates git tagging with release tracking."""
    
    def __init__(self, tracker: ReleaseTracker, git_manager: GitTagManager):
        """Initialize release tag manager.
        
        Args:
            tracker: ReleaseTracker instance.
            git_manager: GitTagManager instance.
        """
        self.tracker = tracker
        self.git = git_manager
        self._update_schema()
    
    def _update_schema(self) -> None:
        """Update database schema to support tagging."""
        with sqlite3.connect(self.tracker.db_path) as conn:
            # Add tag-related columns if they don't exist
            try:
                conn.execute("ALTER TABLE releases ADD COLUMN git_tag TEXT")
            except sqlite3.OperationalError:
                pass  # Column already exists
            
            try:
                conn.execute("ALTER TABLE releases ADD COLUMN is_hotfix BOOLEAN DEFAULT 0")
            except sqlite3.OperationalError:
                pass  # Column already exists
            
            # Create index for tag lookups
            try:
                conn.execute("CREATE INDEX idx_releases_tag ON releases(git_tag)")
            except sqlite3.OperationalError:
                pass  # Index already exists
    
    def create_release_tag(self, release_id: int, commit_hash: str, 
                          is_hotfix: bool = False) -> Optional[str]:
        """Create and record git tag for a release.
        
        Args:
            release_id: ID of the release.
            commit_hash: Commit hash to tag.
            is_hotfix: Whether this is a hotfix release.
            
        Returns:
            Tag name if successful, None otherwise.
        """
        # Get release information
        release_summary = self.tracker.get_release_summary(release_id)
        if not release_summary:
            return None
        
        environment = release_summary['target_environment']
        release_name = release_summary['release_name']
        
        # Verify environment precedence for production
        if environment == 'prod' and not is_hotfix:
            is_valid, error_msg = self.git.verify_commit_environment_precedence(commit_hash, 'prod')
            if not is_valid:
                # Record the error
                self.tracker.record_release_error(release_id, 'DEPLOY_VALIDATION_FAILED', error_msg)
                return None
        
        # Generate tag name
        prefix = "hotfix-" if is_hotfix else ""
        tag_name = f"{prefix}{environment}-{release_name}"
        
        # Create git tag
        tag_message = f"Release {release_name} to {environment}"
        if is_hotfix:
            tag_message = f"Hotfix {tag_message}"
        
        if not self.git.create_tag(tag_name, commit_hash, tag_message):
            error_msg = f"Failed to create git tag {tag_name}"
            self.tracker.record_release_error(release_id, 'GIT_TAG_FAILED', error_msg)
            return None
        
        # Push tag to remote
        if not self.git.push_tag(tag_name):
            error_msg = f"Failed to push git tag {tag_name}"
            self.tracker.record_release_error(release_id, 'GIT_PUSH_FAILED', error_msg)
            return None
        
        # Update database
        with sqlite3.connect(self.tracker.db_path) as conn:
            conn.execute("""
                UPDATE releases 
                SET git_tag = ?, is_hotfix = ? 
                WHERE release_id = ?
            """, (tag_name, is_hotfix, release_id))
        
        # Handle production pointer tags
        if environment == 'prod':
            self._update_prod_pointer_tags(tag_name, commit_hash)
        
        return tag_name
    
    def _update_prod_pointer_tags(self, new_prod_tag: str, commit_hash: str) -> None:
        """Update production pointer tags after release.
        
        Args:
            new_prod_tag: Name of the new production release tag.
            commit_hash: Commit hash of the new release.
        """
        try:
            # Get current prod-current commit for moving to prod-previous
            current_commit = self.git.get_commit_for_tag('prod-current')
            
            if current_commit:
                # Move current to previous
                self.git.move_tag('prod-previous', current_commit, force=True)
            
            # Move new release to current
            self.git.move_tag('prod-current', commit_hash, force=True)
            
            # Push updated pointer tags
            self.git.push_tags_force()
            
        except Exception as e:
            # Log error but don't fail the release
            print(f"Warning: Failed to update production pointer tags: {e}")
    
    def set_next_prod_release(self, commit_hash: str) -> bool:
        """Set the next planned production release.
        
        Args:
            commit_hash: Commit hash planned for next production release.
            
        Returns:
            True if successful, False otherwise.
        """
        try:
            self.git.move_tag('prod-next', commit_hash, force=True)
            return self.git.push_tag('prod-next')
        except Exception:
            return False
    
    def get_release_by_tag(self, tag_name: str) -> Optional[Dict[str, Any]]:
        """Get release information by git tag.
        
        Args:
            tag_name: Git tag name.
            
        Returns:
            Release information dictionary or None.
        """
        with sqlite3.connect(self.tracker.db_path) as conn:
            conn.row_factory = sqlite3.Row
            cursor = conn.cursor()
            
            cursor.execute("""
                SELECT * FROM releases WHERE git_tag = ?
            """, (tag_name,))
            
            result = cursor.fetchone()
            return dict(result) if result else None
    
    def get_commit_release_history(self, commit_hash: str) -> List[Dict[str, Any]]:
        """Get all releases that included a specific commit.
        
        Args:
            commit_hash: Commit hash to search for.
            
        Returns:
            List of release information dictionaries.
        """
        with sqlite3.connect(self.tracker.db_path) as conn:
            conn.row_factory = sqlite3.Row
            cursor = conn.cursor()
            
            cursor.execute("""
                SELECT DISTINCT r.* FROM releases r
                JOIN release_commits rc ON r.release_id = rc.release_id
                WHERE rc.commit_hash = ?
                ORDER BY r.start_timestamp
            """, (commit_hash,))
            
            return [dict(row) for row in cursor.fetchall()]
    
    def get_commits_between_releases(self, from_tag: str, to_tag: str) -> List[str]:
        """Get commits between two release tags.
        
        Args:
            from_tag: Starting tag (exclusive).
            to_tag: Ending tag (inclusive).
            
        Returns:
            List of commit hashes between the tags.
        """
        try:
            result = subprocess.run(
                ['git', 'rev-list', f"{from_tag}..{to_tag}"],
                cwd=self.git.repo_path, capture_output=True, text=True
            )
            if result.returncode == 0:
                return [commit.strip() for commit in result.stdout.split('\n') if commit.strip()]
            return []
        except Exception:
            return []
    
    def validate_release_tags(self) -> List[Dict[str, str]]:
        """Validate all release tags for consistency.
        
        Returns:
            List of validation issues found.
        """
        issues = []
        
        with sqlite3.connect(self.tracker.db_path) as conn:
            conn.row_factory = sqlite3.Row
            cursor = conn.cursor()
            
            # Get all releases with tags
            cursor.execute("""
                SELECT release_id, git_tag, target_environment, release_name 
                FROM releases 
                WHERE git_tag IS NOT NULL
            """)
            
            for release in cursor.fetchall():
                tag_name = release['git_tag']
                
                # Check if tag exists in git
                commit = self.git.get_commit_for_tag(tag_name)
                if not commit:
                    issues.append({
                        'type': 'missing_tag',
                        'release_id': release['release_id'],
                        'tag_name': tag_name,
                        'description': f"Tag {tag_name} not found in git repository"
                    })
                    continue
                
                # Validate tag naming convention
                expected_pattern = rf"{release['target_environment']}-{release['release_name']}"
                if not (tag_name == expected_pattern or tag_name == f"hotfix-{expected_pattern}"):
                    issues.append({
                        'type': 'naming_mismatch',
                        'release_id': release['release_id'],
                        'tag_name': tag_name,
                        'expected': expected_pattern,
                        'description': f"Tag name doesn't match expected pattern"
                    })
        
        return issues


# Enhanced error codes for git operations
GIT_ERROR_CODES = [
    ('GIT_TAG_FAILED', 'git', 'Failed to create git tag', False),
    ('GIT_PUSH_FAILED', 'git', 'Failed to push git tag to remote', True),
    ('GIT_TAG_EXISTS', 'git', 'Git tag already exists', False),
    ('GIT_TAG_NOT_FOUND', 'git', 'Git tag not found', False),
    ('GIT_POINTER_TAG_FAILED', 'git', 'Failed to update production pointer tags', True),
]


def add_git_error_codes(db_path: str) -> None:
    """Add git-specific error codes to the database.
    
    Args:
        db_path: Path to the SQLite database.
    """
    with sqlite3.connect(db_path) as conn:
        for error_code, category, description, is_retryable in GIT_ERROR_CODES:
            conn.execute("""
                INSERT OR IGNORE INTO error_codes 
                (error_code, error_category, error_description, is_retryable)
                VALUES (?, ?, ?, ?)
            """, (error_code, category, description, is_retryable))


# Example usage
if __name__ == "__main__":
    # Initialize components
    tracker = ReleaseTracker("release_tracker.db")
    git_manager = GitTagManager(".")
    tag_manager = ReleaseTagManager(tracker, git_manager)
    
    # Add git error codes
    add_git_error_codes("release_tracker.db")
    
    # Example: Tag a completed release
    release_id = 1  # Assuming this exists
    commit_hash = "abc123def456"
    
    tag_name = tag_manager.create_release_tag(release_id, commit_hash)
    if tag_name:
        print(f"Successfully created tag: {tag_name}")
    else:
        print("Failed to create release tag")
    
    # Example: Set next production release
    next_commit = "def456ghi789"
    if tag_manager.set_next_prod_release(next_commit):
        print("Successfully set next production release")
    
    # Example: Get commit history
    history = tag_manager.get_commit_release_history(commit_hash)
    print(f"Commit {commit_hash} released in {len(history)} releases")
    
    # Example: Validate tags
    issues = tag_manager.validate_release_tags()
    if issues:
        print(f"Found {len(issues)} tag validation issues")
        for issue in issues:
            print(f"  - {issue['description']}")
    else:
        print("All release tags validated successfully")

```