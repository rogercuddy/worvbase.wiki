
## IdeaVIM stuff
### Bookmarks
```vim
" ============================
" Bookmark Management (IdeaVim)
" ============================

" Toggle simple bookmark on this line (no mnemonic)
nnoremap mm :action ToggleBookmark<CR>

" Toggle bookmark WITH mnemonic prompt (so you can set A–Z)
nnoremap mM :action ToggleBookmarkWithMnemonic<CR>

" Navigate bookmarks
nnoremap ]m :action GotoNextBookmark<CR>
nnoremap [m :action GotoPreviousBookmark<CR>

" List all bookmarks
nnoremap <leader>bl :action ShowBookmarks<CR>

" Clear all bookmarks
nnoremap <leader>bc :action DeleteAllBookmarks<CR>

" ============================
" Uppercase 'A = IDE bookmark A
" Lowercase 'a = Vim mark 'a
" ============================

nnoremap 'A :action GotoBookmarkA<CR>
nnoremap 'B :action GotoBookmarkB<CR>
nnoremap 'C :action GotoBookmarkC<CR>
nnoremap 'D :action GotoBookmarkD<CR>
nnoremap 'E :action GotoBookmarkE<CR>
nnoremap 'F :action GotoBookmarkF<CR>
nnoremap 'G :action GotoBookmarkG<CR>
nnoremap 'H :action GotoBookmarkH<CR>
nnoremap 'I :action GotoBookmarkI<CR>
nnoremap 'J :action GotoBookmarkJ<CR>
nnoremap 'K :action GotoBookmarkK<CR>
nnoremap 'L :action GotoBookmarkL<CR>
nnoremap 'M :action GotoBookmarkM<CR>
nnoremap 'N :action GotoBookmarkN<CR>
nnoremap 'O :action GotoBookmarkO<CR>
nnoremap 'P :action GotoBookmarkP<CR>
nnoremap 'Q :action GotoBookmarkQ<CR>
nnoremap 'R :action GotoBookmarkR<CR>
nnoremap 'S :action GotoBookmarkS<CR>
nnoremap 'T :action GotoBookmarkT<CR>
nnoremap 'U :action GotoBookmarkU<CR>
nnoremap 'V :action GotoBookmarkV<CR>
nnoremap 'W :action GotoBookmarkW<CR>
nnoremap 'X :action GotoBookmarkX<CR>
nnoremap 'Y :action GotoBookmarkY<CR>
nnoremap 'Z :action GotoBookmarkZ<CR>

```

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
