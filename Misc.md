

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
