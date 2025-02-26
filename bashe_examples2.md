[Raw GClean](#raw-gclean)
[TUI GClean CL](#tui-gclean-cl)
[TUI GCLean GRK](#tui-gclean-grk)

## Raw GClean
```bash
#!/bin/bash
#
# git-cleanup-finder.sh
#
# Find git branches older than 180 days, starting with 'CDDWB' and 
# merged to 'develop', then generate a script to delete them both
# locally and on the remote.

set -e

# Configuration
DAYS_OLD=180
BRANCH_PREFIX="CDDWB"
TARGET_BRANCH="develop"
CUTOFF_DATE=$(date -d "$DAYS_OLD days ago" +%s)
OUTPUT_SCRIPT="execute_branch_cleanup.sh"

# Colors for output
RED='\033[0;31m'
GREEN='\033[0;32m'
YELLOW='\033[0;33m'
NC='\033[0m' # No Color

# Check if we're in a git repository
if ! git rev-parse --is-inside-work-tree > /dev/null 2>&1; then
    echo -e "${RED}Error: Not in a git repository.${NC}"
    exit 1
fi

# Update remote information
echo -e "${YELLOW}Fetching latest information from remote...${NC}"
git fetch --prune

# Get current remote name
REMOTE=$(git remote | grep origin || echo "origin")
if [ -z "$REMOTE" ]; then
    echo -e "${YELLOW}Warning: No remote named 'origin' found, using first remote.${NC}"
    REMOTE=$(git remote | head -n 1)
    
    if [ -z "$REMOTE" ]; then
        echo -e "${RED}Error: No git remotes found.${NC}"
        exit 1
    fi
fi

echo -e "${GREEN}Using remote: $REMOTE${NC}"

# Initialize the output script
cat > "$OUTPUT_SCRIPT" << EOF
#!/bin/bash
#
# $OUTPUT_SCRIPT
#
# THIS SCRIPT WILL DELETE GIT BRANCHES!
# Generated on $(date)
#
# Branches to be deleted:
# - Older than $DAYS_OLD days
# - Starting with '$BRANCH_PREFIX'
# - Already merged into '$TARGET_BRANCH'
#

set -e

# Colors for output
RED='\033[0;31m'
GREEN='\033[0;32m'
YELLOW='\033[0;33m'
NC='\033[0m' # No Color

echo -e "\${YELLOW}Starting branch cleanup...${NC}"

EOF

chmod +x "$OUTPUT_SCRIPT"

# Function to check if branch is merged into target
is_merged() {
    local branch=$1
    # Check if branch is merged into target branch
    if git branch --merged "$TARGET_BRANCH" | grep -q "$branch"; then
        return 0 # True, branch is merged
    else
        return 1 # False, branch is not merged
    fi
}

echo -e "${YELLOW}Finding old branches matching criteria...${NC}"

# Track how many branches we've found
BRANCH_COUNT=0

# Process each local branch
for branch in $(git for-each-ref --format='%(refname:short) %(committerdate:unix)' refs/heads/ | sort); do
    # Split branch info into name and timestamp
    read -r branch_name timestamp <<< "$branch"
    
    # Skip if branch doesn't start with the prefix
    if [[ ! "$branch_name" =~ ^$BRANCH_PREFIX ]]; then
        continue
    fi
    
    # Skip if branch is not old enough
    if [ "$timestamp" -gt "$CUTOFF_DATE" ]; then
        continue
    fi
    
    # Skip if branch is not merged
    if ! is_merged "$branch_name"; then
        continue
    fi
    
    # Branch matches all criteria, add to the output script
    echo -e "${GREEN}Found branch to delete: $branch_name${NC}"
    echo "# Branch: $branch_name, last commit: $(date -d @$timestamp "+%Y-%m-%d")" >> "$OUTPUT_SCRIPT"
    echo "echo -e \"\${GREEN}Deleting branch: $branch_name\${NC}\"" >> "$OUTPUT_SCRIPT"
    echo "git branch -d $branch_name || git branch -D $branch_name" >> "$OUTPUT_SCRIPT"
    echo "git push $REMOTE --delete $branch_name" >> "$OUTPUT_SCRIPT"
    echo "" >> "$OUTPUT_SCRIPT"
    
    ((BRANCH_COUNT++))
done

# Process remote branches that don't exist locally
for branch in $(git for-each-ref --format='%(refname:short) %(committerdate:unix)' refs/remotes/$REMOTE/ | sort); do
    # Split branch info into name and timestamp
    read -r full_branch_name timestamp <<< "$branch"
    
    # Remove remote prefix to get the actual branch name
    branch_name=${full_branch_name#$REMOTE/}
    
    # Skip if it's not a branch (e.g., HEAD)
    if [ "$branch_name" = "HEAD" ]; then
        continue
    fi
    
    # Skip if branch exists locally (already processed)
    if git show-ref --verify --quiet refs/heads/"$branch_name"; then
        continue
    fi
    
    # Skip if branch doesn't start with the prefix
    if [[ ! "$branch_name" =~ ^$BRANCH_PREFIX ]]; then
        continue
    fi
    
    # Skip if branch is not old enough
    if [ "$timestamp" -gt "$CUTOFF_DATE" ]; then
        continue
    fi
    
    # For remote-only branches, we need to check if it's merged differently
    # Create a temporary local branch
    temp_branch="temp_check_$branch_name"
    git branch "$temp_branch" "$full_branch_name" > /dev/null 2>&1 || continue
    
    # Check if branch is merged
    if ! is_merged "$temp_branch"; then
        git branch -D "$temp_branch" > /dev/null 2>&1
        continue
    fi
    
    # Clean up temporary branch
    git branch -D "$temp_branch" > /dev/null 2>&1
    
    # Branch matches all criteria, add to the output script
    echo -e "${GREEN}Found remote-only branch to delete: $branch_name${NC}"
    echo "# Remote-only branch: $branch_name, last commit: $(date -d @$timestamp "+%Y-%m-%d")" >> "$OUTPUT_SCRIPT"
    echo "echo -e \"\${GREEN}Deleting remote branch: $branch_name\${NC}\"" >> "$OUTPUT_SCRIPT"
    echo "git push $REMOTE --delete $branch_name" >> "$OUTPUT_SCRIPT"
    echo "" >> "$OUTPUT_SCRIPT"
    
    ((BRANCH_COUNT++))
done

# Finalize the output script
cat >> "$OUTPUT_SCRIPT" << EOF
echo -e "\${GREEN}Branch cleanup completed!${NC}"
EOF

# Summary
if [ "$BRANCH_COUNT" -eq 0 ]; then
    echo -e "${YELLOW}No branches matching criteria were found.${NC}"
    rm "$OUTPUT_SCRIPT"
else
    echo -e "${GREEN}Found $BRANCH_COUNT branches matching criteria.${NC}"
    echo -e "${GREEN}Generated script: $OUTPUT_SCRIPT${NC}"
    echo -e "${YELLOW}Review the script before executing it.${NC}"
fi

exit 0
```

## TUI GClean Cl
```bash
#!/usr/bin/env python3
"""
Git Branch Cleanup TUI Application

A terminal UI for finding and cleaning up old git branches that have been merged.
Uses the Textual library to provide an interactive interface.
"""

import os
import subprocess
import time
from datetime import datetime, timedelta
from pathlib import Path
from tempfile import NamedTemporaryFile
from typing import List, Dict, Optional, Tuple, Any

from textual import on, work
from textual.app import App, ComposeResult
from textual.containers import Container, Horizontal, Vertical
from textual.widgets import (
    Button, Footer, Header, Static, Label, Input, DataTable, 
    ContentSwitcher, Rule, Log, LoadingIndicator
)
from textual.reactive import reactive
from textual.binding import Binding


class GitBranchInfo:
    """Represents information about a git branch."""
    
    def __init__(self, name: str, timestamp: int, is_remote_only: bool = False, remote: str = "origin"):
        """
        Initialize branch info.
        
        Args:
            name: Name of the branch
            timestamp: Unix timestamp of the last commit
            is_remote_only: Whether this branch exists only on the remote
            remote: Name of the remote repository
        """
        self.name = name
        self.timestamp = timestamp
        self.date = datetime.fromtimestamp(timestamp).strftime("%Y-%m-%d")
        self.is_remote_only = is_remote_only
        self.remote = remote
        
    def __str__(self) -> str:
        return f"{self.name} ({self.date})"


class ConfigPanel(Container):
    """Panel for configuring branch cleanup criteria."""
    
    def compose(self) -> ComposeResult:
        yield Static("Branch Cleanup Configuration", classes="title")
        yield Static("Set criteria for identifying branches to clean up:", classes="description")
        
        yield Horizontal(
            Label("Days Old:", classes="label"),
            Input(value="180", placeholder="e.g. 180", id="days_old"),
            classes="input-row"
        )
        
        yield Horizontal(
            Label("Branch Prefix:", classes="label"),
            Input(value="CDDWB", placeholder="e.g. CDDWB", id="branch_prefix"),
            classes="input-row"
        )
        
        yield Horizontal(
            Label("Target Branch:", classes="label"),
            Input(value="develop", placeholder="e.g. main, develop", id="target_branch"),
            classes="input-row"
        )
        
        yield Horizontal(
            Button("Find Branches", variant="primary", id="find_branches"),
            Button("Reset", variant="default", id="reset_config"),
            classes="buttons"
        )


class BranchListPanel(Container):
    """Panel for displaying and selecting branches to clean up."""
    
    def compose(self) -> ComposeResult:
        yield Static("Branches Matching Criteria", classes="title")
        yield DataTable(id="branch_table")
        yield Horizontal(
            Button("Generate Cleanup Script", variant="primary", id="generate_script", disabled=True),
            Button("Back", variant="default", id="back_to_config"),
            classes="buttons"
        )


class ScriptPanel(Container):
    """Panel for reviewing and executing the cleanup script."""
    
    def compose(self) -> ComposeResult:
        yield Static("Review Cleanup Script", classes="title")
        yield Static(id="script_content", classes="script")
        yield Log(id="execution_log", highlight=True, markup=True)
        yield Horizontal(
            Button("Execute Script", variant="error", id="execute_script"),
            Button("Back", variant="default", id="back_to_branches"),
            classes="buttons"
        )


class LoadingPanel(Container):
    """Panel displayed during long-running operations."""
    
    def compose(self) -> ComposeResult:
        yield Static("Working...", classes="title")
        yield LoadingIndicator()
        yield Static(id="loading_message", classes="description")


class GitCleanupApp(App):
    """Terminal UI application for git branch cleanup."""
    
    CSS = """
    Screen {
        background: $surface;
    }
    
    .title {
        dock: top;
        text-align: center;
        background: $boost;
        color: $text;
        width: 100%;
        padding: 1;
        margin-bottom: 1;
        text-style: bold;
    }
    
    .description {
        margin: 1 0;
    }
    
    .input-row {
        height: 3;
        margin-bottom: 1;
    }
    
    .label {
        width: 15;
        padding-top: 1;
    }
    
    .buttons {
        dock: bottom;
        width: 100%;
        height: 3;
        align-horizontal: right;
        margin-top: 1;
    }
    
    Button {
        margin-right: 1;
    }
    
    #branch_table {
        height: 1fr;
        min-height: 10;
    }
    
    .script {
        height: 60%;
        overflow-y: scroll;
        background: $surface-darken-1;
        padding: 1;
        border: solid $primary;
        color: $text;
    }
    
    #execution_log {
        height: 40%;
        margin-top: 1;
        margin-bottom: 1;
        border: solid $primary;
    }
    
    LoadingIndicator {
        margin-top: 2;
        margin-bottom: 2;
    }
    
    #loading_message {
        text-align: center;
    }
    """
    
    BINDINGS = [
        Binding("q", "quit", "Quit"),
        Binding("b", "go_back", "Back"),
        Binding("f", "find", "Find Branches", show=False),
        Binding("g", "generate", "Generate Script", show=False),
        Binding("e", "execute", "Execute Script", show=False),
    ]
    
    current_view = reactive("config")
    selected_branches = reactive([])
    cleanup_script = reactive("")
    
    def __init__(self):
        """Initialize the application."""
        super().__init__()
        self.branches: List[GitBranchInfo] = []
        self.selected_branch_indices: List[int] = []
        self.script_file: Optional[str] = None
        self.remote: str = "origin"
    
    def compose(self) -> ComposeResult:
        """Compose the application UI."""
        yield Header()
        
        with ContentSwitcher(initial="config", id="content_switcher"):
            yield ConfigPanel(id="config")
            yield BranchListPanel(id="branch_list")
            yield ScriptPanel(id="script_panel")
            yield LoadingPanel(id="loading_panel")
            
        yield Footer()
    
    def on_mount(self) -> None:
        """Handle application mount event."""
        # Check if we're in a git repository
        if not self._is_git_repo():
            self.notify("Not in a git repository!", severity="error")
            self.exit()
        
        # Setup the DataTable columns
        table = self.query_one("#branch_table", DataTable)
        table.add_columns("Select", "Branch", "Last Commit", "Type")
        
        # Get remote name
        self.remote = self._get_remote_name()
    
    @on(Button.Pressed, "#reset_config")
    def reset_config(self) -> None:
        """Reset configuration fields to defaults."""
        self.query_one("#days_old", Input).value = "180"
        self.query_one("#branch_prefix", Input).value = "CDDWB"
        self.query_one("#target_branch", Input).value = "develop"
    
    @on(Button.Pressed, "#find_branches")
    def find_branches_button(self) -> None:
        """Find branches based on configured criteria."""
        self.find_branches()
    
    @on(Button.Pressed, "#back_to_config") 
    def back_to_config(self) -> None:
        """Go back to the configuration panel."""
        self.current_view = "config"
        self.query_one("#content_switcher").current = "config"
    
    @on(Button.Pressed, "#back_to_branches")
    def back_to_branches(self) -> None:
        """Go back to the branch list panel."""
        self.current_view = "branch_list"
        self.query_one("#content_switcher").current = "branch_list"
    
    @on(Button.Pressed, "#generate_script")
    def generate_script_button(self) -> None:
        """Generate the cleanup script for selected branches."""
        self.generate_cleanup_script()
    
    @on(Button.Pressed, "#execute_script")
    def execute_script_button(self) -> None:
        """Execute the generated cleanup script."""
        self.execute_cleanup_script()
    
    @on(DataTable.RowSelected, "#branch_table")
    def handle_branch_selection(self, event: DataTable.RowSelected) -> None:
        """Handle branch selection in the data table."""
        # Toggle selection
        if event.row_key.value in self.selected_branch_indices:
            self.selected_branch_indices.remove(event.row_key.value)
            self.query_one("#branch_table").update_cell(event.row_key, 0, "☐")
        else:
            self.selected_branch_indices.append(event.row_key.value)
            self.query_one("#branch_table").update_cell(event.row_key, 0, "☑")
        
        # Enable/disable the generate button based on selection
        if self.selected_branch_indices:
            self.query_one("#generate_script", Button).disabled = False
        else:
            self.query_one("#generate_script", Button).disabled = True
    
    def action_go_back(self) -> None:
        """Handle the back action."""
        if self.current_view == "branch_list":
            self.back_to_config()
        elif self.current_view == "script_panel":
            self.back_to_branches()
    
    def action_find(self) -> None:
        """Handle the find action."""
        if self.current_view == "config":
            self.find_branches()
    
    def action_generate(self) -> None:
        """Handle the generate action."""
        if self.current_view == "branch_list" and self.selected_branch_indices:
            self.generate_cleanup_script()
    
    def action_execute(self) -> None:
        """Handle the execute action."""
        if self.current_view == "script_panel":
            self.execute_cleanup_script()
    
    @work(exclusive=True)
    async def find_branches(self) -> None:
        """
        Find branches matching the specified criteria.
        
        This is a worker method that runs in a separate thread.
        """
        self.current_view = "loading"
        self.query_one("#content_switcher").current = "loading_panel"
        self.query_one("#loading_message").update("Finding branches matching criteria...")
        
        days_old = int(self.query_one("#days_old", Input).value)
        branch_prefix = self.query_one("#branch_prefix", Input).value
        target_branch = self.query_one("#target_branch", Input).value
        
        try:
            # Update local information
            self._run_git_command(['fetch', '--prune'])
            
            # Calculate cutoff date
            cutoff_date = int((datetime.now() - timedelta(days=days_old)).timestamp())
            
            # Find branches
            self.branches = []
            
            # First, check local branches
            local_branches = self._find_matching_local_branches(
                branch_prefix, cutoff_date, target_branch
            )
            self.branches.extend(local_branches)
            
            # Then, check remote branches that don't exist locally
            remote_branches = self._find_matching_remote_branches(
                branch_prefix, cutoff_date, target_branch
            )
            self.branches.extend(remote_branches)
            
            # Update the table
            self._update_branch_table()
            
            # Switch view
            self.current_view = "branch_list"
            self.query_one("#content_switcher").current = "branch_list"
            
            if not self.branches:
                self.notify("No branches matching criteria were found.", severity="warning")
        
        except Exception as e:
            self.notify(f"Error finding branches: {str(e)}", severity="error")
            self.current_view = "config"
            self.query_one("#content_switcher").current = "config"
    
    def _update_branch_table(self) -> None:
        """Update the branch table with found branches."""
        table = self.query_one("#branch_table", DataTable)
        table.clear()
        
        self.selected_branch_indices = []
        
        for i, branch in enumerate(self.branches):
            branch_type = "Remote Only" if branch.is_remote_only else "Local & Remote"
            table.add_row("☐", branch.name, branch.date, branch_type, key=str(i))
    
    @work(exclusive=True)
    async def generate_cleanup_script(self) -> None:
        """
        Generate a script to clean up the selected branches.
        
        This is a worker method that runs in a separate thread.
        """
        self.current_view = "loading"
        self.query_one("#content_switcher").current = "loading_panel"
        self.query_one("#loading_message").update("Generating cleanup script...")
        
        try:
            # Get selected branches
            selected_branches = [self.branches[int(i)] for i in self.selected_branch_indices]
            
            # Create a temporary file for the script
            with NamedTemporaryFile(mode='w', suffix='.sh', delete=False) as script_file:
                self.script_file = script_file.name
                
                # Write script header
                script_file.write(f"""#!/bin/bash
#
# Git Branch Cleanup Script
# Generated on {datetime.now().strftime("%Y-%m-%d %H:%M:%S")}
#
# This script will delete the following branches:
#

set -e

# Colors for output
RED='\\033[0;31m'
GREEN='\\033[0;32m'
YELLOW='\\033[0;33m'
NC='\\033[0m' # No Color

echo -e "${{YELLOW}}Starting branch cleanup...{{NC}}"

""")
                
                # Write commands for each selected branch
                for branch in selected_branches:
                    script_file.write(f"# Branch: {branch.name}, last commit: {branch.date}\n")
                    script_file.write(f'echo -e "${{GREEN}}Processing: {branch.name}${{NC}}"\n')
                    
                    if not branch.is_remote_only:
                        script_file.write(f'git branch -d {branch.name} || git branch -D {branch.name}\n')
                    
                    script_file.write(f'git push {self.remote} --delete {branch.name}\n')
                    script_file.write("\n")
                
                # Write script footer
                script_file.write(f'echo -e "${{GREEN}}Branch cleanup completed!${{NC}}"\n')
            
            # Make the script executable
            os.chmod(self.script_file, 0o755)
            
            # Read script content
            with open(self.script_file, 'r') as f:
                self.cleanup_script = f.read()
            
            # Update script content display
            self.query_one("#script_content").update(self.cleanup_script)
            
            # Clear execution log
            self.query_one("#execution_log").clear()
            
            # Switch view
            self.current_view = "script_panel"
            self.query_one("#content_switcher").current = "script_panel"
        
        except Exception as e:
            self.notify(f"Error generating cleanup script: {str(e)}", severity="error")
            self.current_view = "branch_list"
            self.query_one("#content_switcher").current = "branch_list"
    
    @work(exclusive=True)
    async def execute_cleanup_script(self) -> None:
        """
        Execute the generated cleanup script.
        
        This is a worker method that runs in a separate thread.
        """
        if not self.script_file or not os.path.exists(self.script_file):
            self.notify("No script file available to execute.", severity="error")
            return
        
        log = self.query_one("#execution_log", Log)
        log.write("[bold green]Starting script execution...[/]")
        
        try:
            process = subprocess.Popen(
                [self.script_file],
                stdout=subprocess.PIPE,
                stderr=subprocess.PIPE,
                universal_newlines=True,
                bufsize=1
            )
            
            if process.stdout:
                for line in process.stdout:
                    # Remove ANSI color codes for the log
                    clean_line = self._remove_ansi_codes(line.strip())
                    if "error" in clean_line.lower():
                        log.write(f"[bold red]{clean_line}[/]")
                    elif "warning" in clean_line.lower():
                        log.write(f"[bold yellow]{clean_line}[/]")
                    elif "completed" in clean_line.lower():
                        log.write(f"[bold green]{clean_line}[/]")
                    else:
                        log.write(clean_line)
            
            exit_code = process.wait()
            
            if exit_code == 0:
                log.write("[bold green]Script execution completed successfully![/]")
                self.notify("Cleanup script executed successfully!", severity="information")
            else:
                if process.stderr:
                    for line in process.stderr:
                        log.write(f"[bold red]{line.strip()}[/]")
                log.write(f"[bold red]Script execution failed with exit code: {exit_code}[/]")
                self.notify(f"Script execution failed with exit code: {exit_code}", severity="error")
        
        except Exception as e:
            log.write(f"[bold red]Error executing script: {str(e)}[/]")
            self.notify(f"Error executing script: {str(e)}", severity="error")
    
    def _find_matching_local_branches(
        self, branch_prefix: str, cutoff_date: int, target_branch: str
    ) -> List[GitBranchInfo]:
        """
        Find local branches matching the specified criteria.
        
        Args:
            branch_prefix: Prefix that branch names must start with
            cutoff_date: Unix timestamp cutoff for branch age
            target_branch: Branch that others must be merged into
            
        Returns:
            List of matching branch info objects
        """
        matching_branches = []
        
        # Get all local branches with their last commit dates
        cmd = [
            'for-each-ref', 
            '--format=%(refname:short) %(committerdate:unix)', 
            'refs/heads/'
        ]
        output = self._run_git_command(cmd)
        
        # Get list of branches merged into target branch
        merged_branches = self._get_merged_branches(target_branch)
        
        # Process each branch
        for line in output.strip().split('\n'):
            if not line:
                continue
                
            parts = line.split()
            if len(parts) < 2:
                continue
                
            branch_name = parts[0]
            timestamp = int(parts[1])
            
            # Apply filters
            if not branch_name.startswith(branch_prefix):
                continue
                
            if timestamp > cutoff_date:
                continue
                
            if branch_name not in merged_branches:
                continue
                
            # Branch matches all criteria
            matching_branches.append(GitBranchInfo(branch_name, timestamp))
        
        return matching_branches
    
    def _find_matching_remote_branches(
        self, branch_prefix: str, cutoff_date: int, target_branch: str
    ) -> List[GitBranchInfo]:
        """
        Find remote branches matching the specified criteria.
        
        Args:
            branch_prefix: Prefix that branch names must start with
            cutoff_date: Unix timestamp cutoff for branch age
            target_branch: Branch that others must be merged into
            
        Returns:
            List of matching branch info objects
        """
        matching_branches = []
        
        # Get all remote branches with their last commit dates
        cmd = [
            'for-each-ref', 
            f'--format=%(refname:short) %(committerdate:unix)', 
            f'refs/remotes/{self.remote}/'
        ]
        output = self._run_git_command(cmd)
        
        # Process each branch
        for line in output.strip().split('\n'):
            if not line:
                continue
                
            parts = line.split()
            if len(parts) < 2:
                continue
                
            full_branch_name = parts[0]
            timestamp = int(parts[1])
            
            # Skip HEAD reference
            if full_branch_name.endswith('/HEAD'):
                continue
                
            # Remove remote prefix to get the actual branch name
            branch_name = full_branch_name.replace(f"{self.remote}/", "", 1)
            
            # Skip if branch exists locally (already processed)
            if self._branch_exists_locally(branch_name):
                continue
                
            # Apply filters
            if not branch_name.startswith(branch_prefix):
                continue
                
            if timestamp > cutoff_date:
                continue
                
            # For remote-only branches, check if merged using more complex logic
            if not self._is_remote_branch_merged(full_branch_name, target_branch):
                continue
                
            # Branch matches all criteria
            matching_branches.append(GitBranchInfo(
                branch_name, timestamp, is_remote_only=True, remote=self.remote
            ))
        
        return matching_branches
    
    def _get_merged_branches(self, target_branch: str) -> List[str]:
        """
        Get list of branches that are merged into the target branch.
        
        Args:
            target_branch: The branch to check for merges into
            
        Returns:
            List of branch names merged into target
        """
        output = self._run_git_command(['branch', '--merged', target_branch])
        branches = []
        
        for line in output.strip().split('\n'):
            branch = line.strip()
            # Remove the leading * if present (indicates current branch)
            if branch.startswith('* '):
                branch = branch[2:]
            if branch and branch != target_branch:
                branches.append(branch)
        
        return branches
    
    def _is_remote_branch_merged(self, remote_branch: str, target_branch: str) -> bool:
        """
        Check if a remote branch is merged into the target branch.
        
        Args:
            remote_branch: Full name of the remote branch
            target_branch: Target branch to check against
            
        Returns:
            True if the remote branch is merged, False otherwise
        """
        try:
            # Create a temporary branch name
            temp_name = f"temp_check_{int(time.time())}"
            
            # Create a temporary local branch pointing to the remote branch
            self._run_git_command(['branch', temp_name, remote_branch])
            
            # Check if this temp branch is merged into target
            output = self._run_git_command(['branch', '--merged', target_branch])
            
            # Clean up temporary branch
            self._run_git_command(['branch', '-D', temp_name])
            
            # Check if temp branch was in the merged list
            return temp_name in output
            
        except Exception:
            # If anything goes wrong, assume not merged
            return False
    
    def _branch_exists_locally(self, branch_name: str) -> bool:
        """
        Check if a branch exists locally.
        
        Args:
            branch_name: Name of the branch to check
            
        Returns:
            True if the branch exists locally, False otherwise
        """
        try:
            self._run_git_command(['show-ref', '--verify', f'refs/heads/{branch_name}'])
            return True
        except Exception:
            return False
    
    def _get_remote_name(self) -> str:
        """
        Get the name of the remote repository.
        
        Returns:
            Name of the remote (defaults to "origin")
        """
        try:
            output = self._run_git_command(['remote'])
            remotes = output.strip().split('\n')
            
            # Try to find "origin" first
            if "origin" in remotes:
                return "origin"
                
            # If no origin, use the first remote
            if remotes and remotes[0]:
                return remotes[0]
                
        except Exception:
            pass
            
        # Default to origin
        return "origin"
    
    def _is_git_repo(self) -> bool:
        """
        Check if the current directory is a git repository.
        
        Returns:
            True if in a git repo, False otherwise
        """
        try:
            self._run_git_command(['rev-parse', '--is-inside-work-tree'])
            return True
        except Exception:
            return False
    
    def _run_git_command(self, args: List[str]) -> str:
        """
        Run a git command and return its output.
        
        Args:
            args: Command arguments to pass to git
            
        Returns:
            Command output as string
            
        Raises:
            Exception: If the command fails
        """
        cmd = ['git'] + args
        result = subprocess.run(
            cmd, 
            capture_output=True, 
            text=True, 
            check=True
        )
        return result.stdout
    
    def _remove_ansi_codes(self, text: str) -> str:
        """
        Remove ANSI color codes from text.
        
        Args:
            text: Text with potential ANSI codes
            
        Returns:
            Text with ANSI codes removed
        """
        import re
        ansi_escape = re.compile(r'\x1B(?:[@-Z\\-_]|\[[0-?]*[ -/]*[@-~])')
        return ansi_escape.sub('', text)


if __name__ == "__main__":
    app = GitCleanupApp()
    app.run()
```

## TUI GClean GRK
```bash
from textual.app import App, ComposeResult
from textual.widgets import Header, Footer, Button, Static, Label, TextLog, DirectoryTree
from textual.containers import Container, Vertical, Horizontal
from textual.screen import ModalScreen
from textual import events
import subprocess
import os
import datetime
import time
from pathlib import Path

class ConfirmDialog(ModalScreen[bool]):
    """Modal dialog for confirmation"""
    def compose(self) -> ComposeResult:
        yield Container(
            Label("Are you sure you want to execute the cleanup script?", id="question"),
            Horizontal(
                Button("Yes", variant="error", id="yes"),
                Button("No", variant="primary", id="no"),
            ),
            id="dialog"
        )

    def on_button_pressed(self, event: Button.Pressed) -> None:
        if event.button.id == "yes":
            self.dismiss(True)
        else:
            self.dismiss(False)

class BranchCleanupApp(App):
    """Textual app for git branch cleanup"""
    
    CSS = """
    Screen {
        layout: horizontal;
        background: $background;
    }
    
    #left-pane {
        width: 50%;
        padding: 1;
    }
    
    #right-pane {
        width: 50%;
        padding: 1;
        layout: vertical;
    }
    
    TextLog {
        height: 70%;
        border: round $primary;
        margin: 1;
    }
    
    #script-view {
        height: 30%;
        border: round $secondary;
        margin: 1;
        overflow: auto;
    }
    
    Button {
        margin: 1;
    }
    
    #dialog {
        align: center middle;
        width: 40;
        height: 10;
        background: $surface;
        border: thick $primary;
    }
    
    #question {
        margin: 1;
        text-align: center;
    }
    
    Horizontal {
        align: center middle;
    }
    """

    BINDINGS = [
        ("q", "quit", "Quit"),
    ]

    def __init__(self):
        super().__init__()
        self.cleanup_script = "cleanup_branches.sh"
        self.days_threshold = 180
        self.branch_prefix = "CDDWB"
        self.target_branch = "develop"

    def compose(self) -> ComposeResult:
        """Create the UI layout"""
        yield Header(show_clock=True)
        
        with Container(id="left-pane"):
            yield Label(f"Branch Cleanup Tool", classes="title")
            yield Label(f"Looking for branches:")
            yield Label(f"- Starting with '{self.branch_prefix}'")
            yield Label(f"- Merged into '{self.target_branch}'")
            yield Label(f"- Older than {self.days_threshold} days")
            yield Button("Generate Cleanup Script", id="generate", variant="primary")
            yield Button("View Script", id="view", variant="default", disabled=True)
            yield Button("Execute Cleanup", id="execute", variant="error", disabled=True)
            yield TextLog(id="log")

        with Container(id="right-pane"):
            yield Label("Cleanup Script Contents", classes="title")
            yield Static(id="script-view")

        yield Footer()

    def on_mount(self) -> None:
        """Initialize the app"""
        self.query_one("#log").write("Welcome to Git Branch Cleanup Tool")
        self.check_git_repo()

    def check_git_repo(self) -> bool:
        """Check if we're in a git repository"""
        try:
            subprocess.run(["git", "rev-parse", "--git-dir"], 
                         check=True, capture_output=True)
            self.query_one("#log").write("✓ Git repository found")
            return True
        except subprocess.CalledProcessError:
            self.query_one("#log").write("✗ Error: Not in a git repository", level="error")
            self.query_one("#generate").disabled = True
            return False

    def on_button_pressed(self, event: Button.Pressed) -> None:
        """Handle button presses"""
        if event.button.id == "generate":
            self.generate_cleanup_script()
        elif event.button.id == "view":
            self.update_script_view()
        elif event.button.id == "execute":
            self.show_confirm_dialog()

    def generate_cleanup_script(self) -> None:
        """Generate the cleanup script"""
        log = self.query_one("#log")
        log.write("Starting branch cleanup script generation...")

        try:
            # Fetch all branches and prune
            subprocess.run(["git", "fetch", "--all", "--prune"], 
                         check=True, capture_output=True)
            log.write("✓ Fetched all branches and pruned")

            # Initialize cleanup script
            with open(self.cleanup_script, "w") as f:
                f.write("#!/bin/bash\n")
                f.write("# Generated cleanup script for old CDDWB branches\n")
                f.write(f"# Generated on: {datetime.datetime.now()}\n")
                f.write("set -e\n\n")

            # Get timestamps
            current_timestamp = int(time.time())
            threshold_timestamp = current_timestamp - (self.days_threshold * 86400)

            delete_count = 0
            # Get all remote branches
            result = subprocess.run(["git", "branch", "-r"], 
                                  capture_output=True, text=True, check=True)
            branches = [b.strip() for b in result.stdout.split("\n") 
                       if b.strip().startswith(f"origin/{self.branch_prefix}")]

            for branch in branches:
                branch = branch.replace("origin/", "")
                
                # Get last commit timestamp
                try:
                    cmd = ["git", "log", "-1", "--format=%ct", 
                          f"refs/remotes/origin/{branch}"]
                    timestamp = int(subprocess.run(cmd, capture_output=True, 
                                 text=True, check=True).stdout.strip())
                except subprocess.CalledProcessError:
                    log.write(f"Warning: Could not get timestamp for {branch}", 
                             level="warning")
                    continue

                # Check if merged into develop
                merged_cmd = ["git", "branch", "-r", "--merged", 
                            f"origin/{self.target_branch}"]
                merged_branches = subprocess.run(merged_cmd, capture_output=True, 
                                              text=True, check=True).stdout
                if f"origin/{branch}" in merged_branches:
                    if timestamp < threshold_timestamp:
                        log.write(f"Found branch to delete: {branch} "
                                f"(last commit: {datetime.datetime.fromtimestamp(timestamp)})")
                        
                        # Add deletion commands
                        with open(self.cleanup_script, "a") as f:
                            # Check if local branch exists
                            if subprocess.run(["git", "show-ref", "--quiet", "--verify", 
                                            f"refs/heads/{branch}"]).returncode == 0:
                                f.write(f"git branch -D '{branch}'\n")
                            f.write(f"git push origin --delete '{branch}'\n\n")
                        delete_count += 1

            # Make script executable
            os.chmod(self.cleanup_script, 0o755)
            
            if delete_count == 0:
                log.write("No branches found matching criteria", level="warning")
            else:
                log.write(f"✓ Generated cleanup script with {delete_count} branches to delete")
                self.query_one("#view").disabled = False
                self.query_one("#execute").disabled = False
                self.update_script_view()

        except subprocess.CalledProcessError as e:
            log.write(f"Error: {e}", level="error")

    def update_script_view(self) -> None:
        """Update the script view pane"""
        try:
            with open(self.cleanup_script, "r") as f:
                content = f.read()
            self.query_one("#script-view").update(content)
        except FileNotFoundError:
            self.query_one("#script-view").update("No script generated yet")

    def show_confirm_dialog(self) -> None:
        """Show confirmation dialog before execution"""
        self.push_screen(ConfirmDialog(), self.execute_cleanup)

    def execute_cleanup(self, confirmed: bool) -> None:
        """Execute the cleanup script if confirmed"""
        if not confirmed:
            return

        log = self.query_one("#log")
        log.write("Executing cleanup script...")

        try:
            process = subprocess.Popen(["./" + self.cleanup_script], 
                                    stdout=subprocess.PIPE, 
                                    stderr=subprocess.STDOUT, 
                                    text=True)
            
            while True:
                output = process.stdout.readline()
                if output == '' and process.poll() is not None:
                    break
                if output:
                    log.write(output.strip())
            
            if process.returncode == 0:
                log.write("✓ Cleanup completed successfully")
                self.query_one("#execute").disabled = True
                self.generate_cleanup_script()  # Refresh the script
            else:
                log.write("✗ Cleanup failed", level="error")

        except subprocess.CalledProcessError as e:
            log.write(f"Error during execution: {e}", level="error")

if __name__ == "__main__":
    app = BranchCleanupApp()
    app.run()
    
```