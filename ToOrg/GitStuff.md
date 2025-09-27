

## GK3 git proc
To achieve your goal of testing a release program by traversing commits on the `dev_release` branch, ensuring the working directory matches specific merge commits, and being able to return to the remote `HEAD`, you need a systematic approach using Git commands. Below is a detailed guide to help you manage the repository, traverse backwards to merge commits, ensure a clean working directory, and return to the remote `HEAD` when needed.

---

### Key Concepts and Assumptions
1. **Branch Structure**: You are working on the `dev_release` branch, which contains merge commits from other branches.
2. **Clean Working Directory**: The working directory and index (staging area) must match the state of the commit you are testing, meaning no uncommitted changes or "dirty" state.
3. **Merge Commits**: You want to test only at merge commits on the `dev_release` branch, as these represent points where changes from other branches were integrated.
4. **Remote Tracking**: The remote branch (e.g., `origin/dev_release`) represents the "real" `HEAD` you want to return to after testing.
5. **Repeatable Testing**: You need to move backwards to specific commits, test, and potentially move forward or reset to the remote `HEAD`.

---

### Step-by-Step Guide

#### 1. **Preparation: Ensure a Clean Starting Point**
Before starting, ensure your working directory and index are clean and that your local `dev_release` branch is up-to-date with the remote.

```bash
# Fetch the latest changes from the remote without merging
git fetch origin

# Checkout the dev_release branch
git checkout dev_release

# Ensure your local branch is up-to-date with the remote
git reset --hard origin/dev_release

# Verify the working directory is clean
git status
```
- `git fetch origin` updates your local copy of the remote branch without modifying your working directory.
- `git reset --hard origin/dev_release` ensures your local `dev_release` branch matches the remote, discarding any local changes.
- `git status` should show "Your branch is up to date with 'origin/dev_release'" and "nothing to commit, working tree clean."

#### 2. **Identify Merge Commits on `dev_release`**
To traverse backwards and test only at merge commits, you need to identify the merge commits on the `dev_release` branch. A merge commit is a commit with more than one parent.

Use the following command to list merge commits in reverse chronological order (newest first):

```bash
git log --merges --oneline
```
- `--merges` filters the log to show only merge commits.
- `--oneline` provides a compact output with the commit hash and message.

Example output:
```
abc1234 Merge branch 'feature-xyz' into 'dev_release'
def5678 Merge branch 'bugfix-abc' into 'dev_release'
ghi9012 Merge branch 'hotfix-123' into 'dev_release'
```

Each line represents a merge commit, with the commit hash (e.g., `abc1234`) being the identifier you can use to check out that commit.

#### 3. **Move to a Specific Merge Commit for Testing**
To test your release program at a specific merge commit, check out that commit in "detached HEAD" state. This ensures your working directory and index match the state of that commit, and it avoids modifying the `dev_release` branch pointer.

For example, to move to the merge commit `def5678`:

```bash
git checkout def5678
```
- This puts you in a "detached HEAD" state, meaning you are not on any branch. The working directory and index now match the state of the commit `def5678`.
- Verify the state with `git status`. It should show "HEAD detached at def5678" and "nothing to commit, working tree clean."

Now you can run your release program to process the changes starting from this commit.

#### 4. **Traverse Backwards to Older Merge Commits**
To move to the next older merge commit, you can use the commit hash from the `git log --merges --oneline` output. Alternatively, you can use Git's parent navigation to move backwards systematically.

Since merge commits have multiple parents, the first parent (`^1`) is the mainline (the `dev_release` branch), and the second parent (`^2`) is the branch that was merged in. To traverse backwards along the `dev_release` branch, use the first parent.

For example, if you are at commit `def5678` and want to move to the previous merge commit on `dev_release`:

```bash
# Find the first parent of the current commit
git checkout HEAD^1

# Check if the parent is a merge commit (has more than one parent)
git log --merges --oneline -1
```
- `HEAD^1` moves to the first parent of the current commit.
- `git log --merges --oneline -1` checks if the new commit is a merge commit. If it is not, repeat the process (`git checkout HEAD^1`) until you reach the next merge commit.

To automate moving backwards to the next merge commit, you can use a script or a Git alias. Here's an example of a Git alias to jump to the previous merge commit:

```bash
# Add this alias to your ~/.gitconfig file
[alias]
    prev-merge = "!git checkout $(git log --merges --oneline --reverse --ancestry-path HEAD^1..HEAD | head -n 1 | cut -d' ' -f1)"
```
- After adding the alias, you can run `git prev-merge` to jump to the previous merge commit on the `dev_release` branch.

#### 5. **Run Your Release Program**
At each merge commit, your working directory and index match the state of that commit. Run your release program to process the changes starting from the current commit and proceeding to the `HEAD` of the remote branch (`origin/dev_release`).

Your program will need to:
- Use Git commands (e.g., `git log`, `git diff`) to analyze the commit history and changes.
- Apply those changes to the real directory tree files in the working directory.

#### 6. **Return to the Remote HEAD**
After testing, you may want to return to the latest state of the remote `dev_release` branch (i.e., `origin/dev_release`). To do this:

```bash
# Return to the dev_release branch
git checkout dev_release

# Ensure it matches the remote
git reset --hard origin/dev_release
```
- `git checkout dev_release` moves you back to the `dev_release` branch from the detached HEAD state.
- `git reset --hard origin/dev_release` ensures your local branch matches the remote, discarding any local changes.

#### 7. **Repeat Testing**
To repeat testing at different merge commits, simply:
1. Use `git log --merges --oneline` to identify the merge commit you want to test.
2. Check out that commit with `git checkout <commit-hash>`.
3. Run your release program.
4. Return to the remote `HEAD` with `git checkout dev_release && git reset --hard origin/dev_release`.

#### 8. **Optional: Use a Temporary Branch for Testing**
If you want to avoid the detached HEAD state and keep track of your testing progress, you can create a temporary branch at each merge commit. This approach is useful if your release program modifies the working directory and you want to commit or stash those changes during testing.

For example, to test at commit `def5678` using a temporary branch:

```bash
# Create and checkout a temporary branch at the merge commit
git checkout -b temp-testing def5678

# Run your release program

# When done, return to dev_release and delete the temporary branch
git checkout dev_release
git branch -D temp-testing
```
- `git checkout -b temp-testing def5678` creates a new branch named `temp-testing` at the merge commit.
- `git branch -D temp-testing` deletes the temporary branch after testing.

#### 9. **Handle Dirty Working Directory**
If your release program modifies the working directory or index, you need to ensure the repository is clean before moving to another commit. Use the following commands to clean up:

```bash
# Discard all uncommitted changes in the working directory and index
git reset --hard

# Remove any untracked files or directories
git clean -fd
```
- `git reset --hard` discards all changes in the working directory and index, resetting them to match the current commit.
- `git clean -fd` removes untracked files and directories (`-f` forces the operation, `-d` includes directories).

Run these commands before checking out a new commit to ensure a clean state.

#### 10. **Automate the Process (Optional)**
If you need to test at multiple merge commits systematically, you can write a script to automate the process. Here's an example Bash script to traverse backwards through merge commits, run your release program, and clean up:

```bash
#!/bin/bash

# Ensure the working directory is clean
git reset --hard
git clean -fd

# Get the list of merge commits in reverse chronological order
merge_commits=$(git log --merges --oneline | awk '{print $1}')

# Loop through each merge commit
for commit in $merge_commits; do
    echo "Testing at merge commit: $commit"
    
    # Checkout the merge commit
    git checkout $commit
    
    # Run your release program (replace with your actual command)
    ./your-release-program
    
    # Clean up any changes made by the program
    git reset --hard
    git clean -fd
done

# Return to the remote HEAD
git checkout dev_release
git reset --hard origin/dev_release
```
- Save this script as `test-release.sh`, make it executable (`chmod +x test-release.sh`), and run it (`./test-release.sh`).
- Replace `./your-release-program` with the actual command to run your release program.

---

### Additional Tips
1. **Backup Your Work**: If your release program modifies the working directory, consider backing up the repository or working in a clone to avoid accidental data loss.
2. **Use `git worktree` for Parallel Testing**: If you need to test multiple commits simultaneously, consider using `git worktree` to create additional working directories for different commits.
3. **Debugging Merge Commits**: To inspect the parents of a merge commit, use `git show <commit-hash>` or `git log --parents --oneline -1 <commit-hash>`.
4. **Avoid Force Pushes**: Since you are only testing, avoid force-pushing to the remote (`origin/dev_release`) to prevent disrupting other developers.

---

### Summary of Commands
Here’s a quick reference for the key Git commands you’ll use:

| Task                          | Command                                      |
|-------------------------------|----------------------------------------------|
| Update local repo             | `git fetch origin`                          |
| Checkout `dev_release`        | `git checkout dev_release`                  |
| Sync with remote              | `git reset --hard origin/dev_release`       |
| List merge commits            | `git log --merges --oneline`                |
| Checkout a merge commit       | `git checkout <commit-hash>`                |
| Move to previous merge commit | `git checkout HEAD^1` (repeat as needed)    |
| Clean working directory       | `git reset --hard && git clean -fd`         |
| Return to remote `HEAD`       | `git checkout dev_release && git reset --hard origin/dev_release` |

---

By following this guide, you can systematically traverse backwards through merge commits on the `dev_release` branch, test your release program, and return to the remote `HEAD` as needed, all while ensuring a clean working directory.


## CLS 37 git proc
To test your release program by moving between different commits in your git history, here's how to manage the repository:

### Moving to specific commits for testing

```bash
# Check out a specific commit (will put you in detached HEAD state)
git checkout <commit-hash>
```

### Finding merge commits to test against

```bash
# List all merge commits in your dev_release branch
git log --merges dev_release

# To see a more compact view with just commit hashes and messages
git log --merges --oneline dev_release
```

### Ensuring a clean working directory

```bash
# Before checking out a different commit, ensure your directory is clean
git status

# If you have changes you want to temporarily save
git stash

# If you have changes you want to discard
git reset --hard
```

### Returning to the latest state

```bash
# To return to the current HEAD of dev_release
git checkout dev_release

# To ensure you're synced with remote
git fetch origin
git checkout dev_release
git reset --hard origin/dev_release
```

### Testing workflow example

```bash
# 1. Make sure you're starting from a clean state
git checkout dev_release
git pull
git reset --hard origin/dev_release

# 2. Find a merge commit to test
git log --merges --oneline dev_release

# 3. Check out that commit
git checkout abc1234

# 4. Run your tests

# 5. Return to current HEAD when done
git checkout dev_release
```

Would you like me to explain any part of this workflow in more detail?
