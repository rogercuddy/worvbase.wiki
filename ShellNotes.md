[Common Commands](#common-commands)  


# Common Commands
[find](#find)  
[find Multiple Suffixes](#find-multiple-suffixes)  
### * find *
- [GNU find manual](https://www.gnu.org/software/findutils/manual/html_mono/find.html)  
#### find multiple suffixes
##### Using Regex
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

#### Bash Array with GNU find
```bash
suffixes=("jpg" "png" "mp3")
for ext in "${suffixes[@]}"; do
  find /path/to/dir -type f -iname "*.$ext" -printf "%TY-%Tm-%Td %TH:%TM:%TS %p\n"
done

```

#### Using for loop
```bash
while read ext; do
  find /path/to/dir -type f -iname "*.$ext" -printf "%TY-%Tm-%Td %TH:%TM:%TS %p\n"
done < suffixes.txt
```

### Find only text files
```bash
find /path/to/dir -type f -exec sh -c 'file --mime-type "$1" | grep -q "text/" && chmod u+w "$1"' _ {} \;
```

### **How This Works:**

- `find /path/to/dir -type f` — finds all files recursively.
- `-exec sh -c ... _ {} \;` — for each file, runs the shell command with `{}` as `$1`.
- `file --mime-type "$1"` — prints the MIME type (e.g., `text/plain`).
- `grep -q "text/"` — only matches if the file is a text type.
- `chmod u+w "$1"` — sets user-writable **only if the file is text**.

---

#### **Alternative: Using xargs (more efficient for lots of files)**

```sh
find /path/to/dir -type f -print0 \
  | xargs -0 -I{} sh -c 'file --mime-type "{}" | grep -q "text/" && chmod u+w "{}"'
```

---

## **date**
- [GNU date manual](https://www.gnu.org/software/coreutils/manual/html_node/date-invocation.html)  

### date output codes
#### **General Date and Time Codes**

| Code | Meaning                        | Example Output      |
|------|--------------------------------|---------------------|
| `%Y` | Year (4 digits)                | 2025                |
| `%y` | Year (2 digits)                | 25                  |
| `%m` | Month (01-12)                  | 08                  |
| `%B` | Full month name                | August              |
| `%b` | Abbreviated month name         | Aug                 |
| `%d` | Day of month (01-31)           | 20                  |
| `%e` | Day of month, space-padded     | 20                  |
| `%A` | Full weekday name              | Wednesday           |
| `%a` | Abbreviated weekday name       | Wed                 |
| `%w` | Day of week (0=Sunday)         | 3                   |
| `%j` | Day of year (001-366)          | 233                 |

---

#### **Time Codes**

| Code | Meaning                        | Example Output      |
|------|--------------------------------|---------------------|
| `%H` | Hour (00-23)                   | 14                  |
| `%I` | Hour (01-12, AM/PM)            | 02                  |
| `%M` | Minute (00-59)                 | 30                  |
| `%S` | Second (00-60)                 | 07                  |
| `%N` | Nanoseconds                    | 123456789           |
| `%p` | AM/PM                          | PM                  |
| `%P` | am/pm                          | pm                  |
| `%s` | Seconds since epoch            | 1755763339          |

---

#### **Time Zone Codes**

| Code | Meaning                        | Example Output      |
|------|--------------------------------|---------------------|
| `%Z` | Time zone abbreviation         | UTC                 |
| `%z` | +hhmm numeric time zone        | +0000               |

---

#### **Combined/Composite Codes**

| Code | Meaning                        | Example Output      |
|------|--------------------------------|---------------------|
| `%F` | Full date (`%Y-%m-%d`)         | 2025-08-20          |
| `%D` | Date (`%m/%d/%y`)              | 08/20/25            |
| `%T` | Time (`%H:%M:%S`)              | 14:30:07            |
| `%R` | Time (`%H:%M`)                 | 14:30               |
| `%c` | Locale date and time           | Wed 20 Aug 2025 14:30:07 UTC |
| `%x` | Locale date                    | 08/20/25            |
| `%X` | Locale time                    | 14:30:07            |

---

#### **Literal Characters and Escapes**

| Code | Meaning                        | Example Output      |
|------|--------------------------------|---------------------|
| `%%` | A literal `%`                  | %                   |
| `\n` | Newline                        |                     |
| `\t` | Tab                            |                     |

---

#### **Example Usage**
```sh
date "+%Y-%m-%d %H:%M:%S"
# Output: 2025-08-20 14:30:07
```

---
