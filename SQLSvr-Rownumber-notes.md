```text
Check Permissions:

After determining the file action (delete, update, copy), the system checks if the current user has the necessary write permissions.
If permissions are granted, the system proceeds with the file operation.
SSH to Owner (Set Permissions):

If the current user lacks permissions, the system attempts to SSH into the owner’s ID and set the necessary group-level write permissions.
Once permissions are set, the system retries the file operation (delete or update).
Handle Failures:

If any file operation fails (e.g., SSH fails or permissions can't be set), the process stops, logs the failure, and reports what was successfully completed up to that point.
Log Operations:

Every major step (permissions check, SSH operation, file handling) is logged.
Retry File Operation:

After setting permissions via SSH, the system retries the file operation (delete or update).
Finalize Release:

At the end of file handling, the system finalizes the release by checking shebang lines, setting executables, and removing write permissions as necessary.
Handle Process Failure:

If any operation fails, this use case logs the failure and stops the process.
Report Status:

A final report is generated, summarizing the success or failure of the entire process.
```

```text
                    +--------------------------+
                    |          SDM             |
                    | (Initiates Release)      |
                    +-----------+--------------+
                                |
                                |
                                v
                    +-----------+--------------+
                    |      Initiate Release    |
                    |         Process          |
                    +-----------+--------------+
                                |
                                v
                    +-----------+--------------+
                    |      Determine Branch    |
                    |       (Environment)      |
                    +-----------+--------------+
                                |
                                v
                    +-----------+--------------+
                    | Compare Local and Remote |
                    |        Repository        |
                    +-----------+--------------+
                                |
                                v
+---------------------+  +---------------------+  +---------------------+
| Handle Deleted Files|  |Handle Modified Files|  |   Handle New Files   |
|    (Backup & Delete)|  |   (Backup & Update) |  |     (Copy File)      |
+-----------+---------+  +-----------+---------+  +-----------+---------+
            |                      |                       |
            v                      v                       v
   +--------+---------+    +-------+---------+     +-------+---------+
   |  Check Permissions |  | Check Permissions |   |  No Permission   |
   +--------+---------+    +-------+---------+     |       Needed     |
            |                      |               +------------------+
            v                      v                       |
+-----------+-----------+  +-------+-----------+           |
|   Permission Granted   |  |   Permission Granted |        |
|      (Current User)    |  |    (Current User)   |        |
+-----------+-----------+  +-------+-----------+           |
            |                      |                       |
            v                      v                       v
   +--------+---------+    +-------+---------+     +-------+---------+
   |   Delete File     |    |   Update File  |     |   Copy File      |
   |  (if permitted)   |    |  (if permitted)|     |   (New File)     |
   +--------+---------+    +-------+---------+     +-------+---------+
            |                      |                       |
            v                      v                       v
   +--------+---------+    +-------+---------+     +-------+---------+
   |  Log Operations  |    | Log Operations  |     | Log Operations  |
   +--------+---------+    +-------+---------+     +-------+---------+
            |                      |                       |
            +----------------------+-----------------------+
                                |
                                v
+-----------+--------------+    +-------------------------+
| Permission Denied (SSH)  |    |    Handle Failures      |
|  (Switch to Owner ID)    |    |   (Stop & Report)       |
+-----------+--------------+    |                         |
            |                   +-------------------------+
            v                               |
+-----------+--------------+                |
|  SSH to Owner (Set Perm) |                |
+-----------+--------------+                |
            |                               |
            v                               v
+-----------+--------------+        +-------+--------------+
|    Retry File Operation  |        |   Log Operations     |
|    (Delete or Update)    |        |                      |
+-----------+--------------+        +----------------------+
            |
            v
+-----------+--------------+
|    Finalize Release       |
|  (Shebang & Permissions)  |
+-----------+--------------+
            |
            v
+-----------+--------------+
|  Check for Shebang Lines  |
| (Set Executable if Found) |
+-----------+--------------+
            |
            v
+-----------+--------------+
|  Remove Write Permissions |
|  (Shell, Perl, Python)    |
+-----------+--------------+
            |
            v
+-----------+--------------+
|   Handle Process Failure  |
|    (Stop & Report)        |
+-----------+--------------+
            |
            v
+-----------+--------------+
|       Report Status       |
|  (Success or Failure)     |
+-----------+--------------+

```

########################
Updated High-Level Use Cases:
Initiate Release Process:

Actor: SDM
Description: SDM initiates the release process, which triggers the release script.
Determine Branch and Environment:

Actor: Release Script
Description: The script reads the ENVIRONMENT variable to determine which branch of the repository (dev, uat, prod) should be used for the release.
Compare Local and Remote Repositories:

Actor: Release Script
Description: The script compares the local and remote repository branches to determine the list of files that have been changed, deleted, or added.
Handle Deleted Files:

Actor: Release Script
Sub-use cases:
Check Local File Existence: Determines if the deleted file exists locally.
Set Write Permissions: Uses SSH to set group-level write permissions if necessary. If permissions cannot be modified, the process aborts, sends an email notification, and logs the error.
Backup and Delete File: Creates a backup of the file, then deletes the file after permissions are set.
Handle Modified Files:

Actor: Release Script
Sub-use cases:
Set Write Permissions: Uses SSH to set group-level write permissions if necessary. If permissions cannot be modified, the process aborts, sends an email notification, and logs the error.
Backup and Update File: Creates a backup of the file, then replaces the local version with the remote version.
Handle New Files:

Actor: Release Script
Description: Copies the new file from the remote repository to the local environment.
Finalize Permissions:

Actor: Release Script
Sub-use cases:
Check Shebang: Checks for a shebang line (#!) at the beginning of files and ensures the file is executable if present.
Set File Permissions: Sets all shell, Perl, and Python files to remove write permissions.
Error Handling:

Actor: Release Script
Description: If any error prevents the necessary operation (e.g., permission changes fail, file not found), the process will:
Log the error.
Send an email with the error message.
Abort further processing.
Logging and Backup:

Actor: Release Script
Sub-use cases:
Log Actions: Logs all actions throughout the process.
Create Backups: Creates backups of any files being modified or removed.






****
the ROW_NUMBER() function is often used in SQL Server to implement pagination. Here’s an example of how you can do it:

SQL

```sql
DECLARE @PageSize INT = 10, @PageNumber INT = 1;

WITH Results_RowNumber AS (
    SELECT ROW_NUMBER() OVER (ORDER BY [column name]) AS RowNum, *
    FROM [table name]
)
SELECT *
FROM Results_RowNumber
WHERE RowNum >= ((@PageNumber - 1) * @PageSize + 1) 
AND RowNum < (@PageNumber * @PageSize + 1)

```

@PageSize is the number of records per page, and @PageNumber is the current page number.
The WITH Results_RowNumber AS (...) clause creates a temporary result set where each record has a row number.
The SELECT * FROM Results_RowNumber WHERE RowNum >= ((@PageNumber - 1) * @PageSize + 1) AND RowNum < (@PageNumber * @PageSize + 1) statement selects only the records for the current page.
Please replace [column name] with the name of the column you want to sort by, and [table name] with the name of your table.

This query will return the records for the first page. To get the records for a different page, you can change the value of @PageNumber.