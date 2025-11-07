
## Dedupe PATH

```bash 
# Clean up empty entries in PATH (double colons, leading/trailing colons)
PATH=$(echo "$PATH" | sed -e 's/^:*//' -e 's/:*$//' -e 's/::\+/:/g')
```

```bash
# Optionally remove duplicates:
dedup_path() {
    old_IFS="$IFS"
    IFS=:
    set -- $PATH
    IFS="$old_IFS"
    seen=""
    newpath=""
    for dir; do
        case ":$seen:" in
            *:"$dir":*) ;; # already in path, skip
            *) seen="$seen:$dir"; [ -z "$newpath" ] && newpath="$dir" || newpath="$newpath:$dir" ;;
        esac
    done
    PATH="$newpath"
}
dedup_path

export PATH
```

## Simple Generate Table Example
```python
def dict_to_html_table(title, data):
    html = '<table style="background-color: #e0e0e0; border-collapse: collapse; width: 100%;">\n'

    # Add title row
    html += '  <tr>\n'
    html += f'    <th colspan="2" style="padding: 10px; text-align: left; border: 1px solid #999; font-weight: bold;">{title}</th>\n'
    html += '  </tr>\n'

    # Add data rows
    for key, value in data.items():
        # Determine color for value based on content
        if 'success' in str(value).lower():
            value_color = 'green'
        elif 'failed' in str(value).lower():
            value_color = 'red'
        else:
            value_color = 'black'

        html += '  <tr>\n'
        html += f'    <td style="padding: 10px; border: 1px solid #999; color: black; font-weight: bold;">{key}</td>\n'
        html += f'    <td style="padding: 10px; border: 1px solid #999; color: {value_color};">{value}</td>\n'
        html += '  </tr>\n'

    html += '</table>'

    return html
```


## Log file permission fallback
                ┌───────────────────────┐
                │  Attempt primary log  │
                └───────────┬───────────┘
                            │
                ┌───────────▼───────────┐
                │   Success?            │
                └───────┬─────┬─────────┘
                        │YES  │NO (error)
                        │     │
                        │     ▼
                        │   ┌───────────────────────┐
                        │   │ Try numbered fallback │
                        │   │ (logfile.1, .2, ...) │
                        │   └───────────┬──────────┘
                        │               │
                        │   ┌───────────▼───────────┐
                        │   │ Success?              │
                        │   └───────┬─────┬─────────┘
                        │           │YES  │NO (all fail)
                        │           │     │
                        │           │     ▼
                        │           │   ┌───────────────────────┐
                        │           │   │ Try /tmp/app.log      │
                        │           │   └───────────┬───────────┘
                        │           │               │
                        │           │   ┌───────────▼───────────┐
                        │           │   │ Success?              │
                        │           │   └───────┬─────┬─────────┘
                        │           │           │YES  │NO
                        │           │           │     │
                        │           │           │     ▼
                        │           │           │   ┌───────────────┐
                        │           │           │   │ Write to      │
                        │           │           │   │ stderr        │
                        │           │           │   └───────────────┘
                        │           │           │
                        ▼           ▼           ▼
                     ┌───────┐   ┌───────┐   ┌───────┐
                     │ DONE  │   │ DONE  │   │ FAIL  │
                     └───────┘   └───────┘   └───────┘

```python
function write_log(message):
    try:
        write_to(primary_logfile, message)
        return SUCCESS
    except PermissionError:
        for n in 1..MAX_SUFFIX:
            alt_file = primary_logfile + "." + n
            try:
                write_to(alt_file, message)
                return SUCCESS
            except PermissionError:
                continue
        # If all alternates fail
        try:
            write_to("/tmp/app.log", message)
            return SUCCESS
        except:
            write_to_stderr("Logging failed: " + message)
            return FAILURE

```

### Purpose
Ensure logging is always possible, even if the preferred log file path is unavailable due to permission or filesystem errors.
Scope
Applies to all logging attempts within the application. Guarantees at least one writable log destination.

Process Flow
1. 	Primary Attempt
   *   Try writing to the configured log file.
   * 	If success → done.
* 	If failure due to permission or I/O error → proceed to fallback.
2. 	Secondary Attempt (Numbered File)
   * Generate a new filename by appending a numeric suffix (e.g., , , …).
   * Attempt to create/write.
   * If success → done.
   * If failure → proceed to tertiary fallback.
3. 	Tertiary Attempt ()
    * Attempt to create a log file in system temp directory  (e.g., /tmp ).
    * If success → done.
    * If failure → emit error to  as absolute last resort.
