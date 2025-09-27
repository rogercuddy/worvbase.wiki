[Common Commands](#common-commands)  


# Common Commands
[find](#find)  
[find Multiple Suffixes](#find-multiple-suffixes)  
## * find *
### find multiple suffixes
#### Using Regex
```bash
# Search in the current directory (.) for files (-type f)
# matching the extended regex (-regextype posix-extended -regex ...)
find . -type f -regextype posix-extended -regex '.*\.(log|txt|md)$'
```
Let's break down the regular expression '.*\.(log|txt|md)$':
- .* : Matches any character (.) zero or more times (*). This is necessary because -regex matches against the entire path (e.g., ./src/app.txt), not just the filename.
- . : Matches a literal dot (.). The backslash escapes the dot, which is a special character in regex.
- (log|txt|md) : This is a group that matches either log, txt, or md. The pipe | acts as an "OR".
- $ : This is an anchor that asserts the position at the end of the string. This ensures we are matching suffixes and not files like my.log.bak.
- '...' : The single quotes prevent the shell from interpreting the special characters in the regex pattern.

#### Conventional
```bash
# Find files whose name ends in .log, OR .txt, OR .md
find . -type f \( -name "*.log" -o -name "*.txt" -o -name "*.md" \)
```
- -name "*.log": Finds files ending with .log. The * is a glob (wildcard) that matches any sequence of characters.
- -o: The logical "OR" operator.
- \( ... \): Groups the -name expressions together. The backslashes are required to escape the parentheses from the shell.

***