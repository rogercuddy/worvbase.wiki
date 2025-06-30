[Check Drops 1](#check-drops-1)  
[Check Drops 2](#check-drops-2)  


## Check Drops 1
```python
import re
import os

def check_oracle_ddl_drops(file_path):
    """
    Checks an Oracle SQL/DDL file to ensure that any 'DROP' statements are
    wrapped to prevent script failure if the object being dropped doesn't exist.

    A 'DROP' statement is considered safely wrapped if:
    1. It uses the 'IF EXISTS' clause (where supported by Oracle).
    2. OR, it is enclosed within an 'EXECUTE IMMEDIATE' statement, which is
       itself part of a PL/SQL 'BEGIN ... EXCEPTION ... END;' block.

    Args:
        file_path (str): The path to the Oracle SQL/DDL file.

    Returns:
        tuple: A tuple containing a report string and a list of unwrapped drops.
               The list contains tuples of (line_number, statement_text).
    """
    unwrapped_drops = []
    try:
        with open(file_path, 'r', encoding='utf-8') as f:
            content = f.read()
    except FileNotFoundError:
        return f"Error: File not found at '{file_path}'", []
    except Exception as e:
        return f"Error reading file '{file_path}': {e}", []

    # Step 1: Remove multi-line comments from the entire content first.
    # This helps prevent comments from interfering with regex matching across lines.
    content_no_multiline_comments = re.sub(r'/\*.*?\*/', '', content, flags=re.DOTALL)

    # Step 2: Define a regex pattern to find potential 'DROP' statements.
    # This pattern is designed to be broad, capturing various Oracle object types
    # and common optional clauses (like CASCADE CONSTRAINTS, PURGE, FORCE).
    # It also handles quoted and unquoted object names.
    # The (?:;|\Z) ensures it matches up to a semicolon or end of the file.
    drop_statement_pattern = re.compile(
        r'\bDROP\s+(?:TABLE|VIEW|INDEX|SEQUENCE|SYNONYM|TYPE|PACKAGE|PROCEDURE|FUNCTION|TRIGGER|MATERIALIZED\s+VIEW|DATABASE\s+LINK|CLUSTER|CONTEXT|DIRECTORY|EDITION|OUTLINE|PROFILE|ROLE|ROLLBACK\s+SEGMENT|TABLESPACE|USER)\s+("[^"]+"|[\w\.]+)\s*(?:CASCADE\s+CONSTRAINTS|PURGE|FORCE)?\s*(?:;|\Z)',
        re.IGNORECASE | re.DOTALL
    )

    # Step 3: Find all occurrences of potential 'DROP' statements in the cleaned content.
    # We use `finditer` to get the match object, which includes the span (start/end indices).
    for match in drop_statement_pattern.finditer(content_no_multiline_comments):
        drop_text_found = match.group(0)
        start_pos_in_cleaned = match.start()

        # Check 1: Is it wrapped with 'IF EXISTS'?
        if re.search(r'\bIF\s+EXISTS\b', drop_text_found, re.IGNORECASE):
            continue  # This drop is considered safely wrapped

        # Check 2: Is it wrapped within a PL/SQL BEGIN...EXCEPTION...END; block via EXECUTE IMMEDIATE?
        # To do this, we extract a 'context window' around the found 'DROP' statement.
        # This is a heuristic and might not catch all cases if blocks are extremely large.
        search_window_size = 2000  # Characters to look before and after the drop statement

        context_start = max(0, start_pos_in_cleaned - search_window_size)
        context_end = min(len(content_no_multiline_comments), match.end() + search_window_size)
        context_text = content_no_multiline_comments[context_start:context_end]

        # Remove single-line comments from the context for cleaner regex matching within the window.
        # This is done on the context because `content_no_multiline_comments` already handled multi-line.
        context_lines_no_single_comments = []
        for line in context_text.splitlines():
            context_lines_no_single_comments.append(line.split('--', 1)[0].strip())
        # Join lines with a single space to simplify regex matching across original line breaks
        cleaned_context_text = " ".join(context_lines_no_single_comments) 

        # Check if the 'DROP' statement is inside an 'EXECUTE IMMEDIATE' string within this context.
        # `re.escape` is used to treat the `drop_text_found` as a literal string in the regex.
        # The `(?:[^\\\'"]|\\.)*?` part allows for any characters inside the string, including escaped quotes.
        escaped_drop_text = re.escape(drop_text_found.strip())
        is_in_execute_immediate = re.search(
            r'\bEXECUTE\s+IMMEDIATE\s+[\'"](?:[^\\\'"]|\\.)*?' + escaped_drop_text + r'(?:[^\\\'"]|\\.)*?[\'"]',
            cleaned_context_text,
            re.IGNORECASE | re.DOTALL
        )

        if is_in_execute_immediate:
            # If it's in EXECUTE IMMEDIATE, check if the surrounding block has BEGIN and EXCEPTION.
            # This assumes BEGIN/EXCEPTION/END are within the `search_window_size` of the `DROP`.
            if re.search(r'\bBEGIN\b', cleaned_context_text, re.IGNORECASE) and \
               re.search(r'\bEXCEPTION\b', cleaned_context_text, re.IGNORECASE) and \
               re.search(r'\bEND\b', cleaned_context_text, re.IGNORECASE):
                continue  # This drop is considered safely wrapped
            # If it's in EXECUTE IMMEDIATE but the BEGIN/EXCEPTION/END pattern isn't found,
            # it will fall through and be flagged as unwrapped.

        # If we reach here, the 'DROP' statement is considered unwrapped.
        # Determine the original line number for reporting.
        # We find the start position of the matched `drop_text_found` in the original
        # `content` and then count newlines up to that position.
        original_match_in_full_content = re.search(re.escape(drop_text_found), content, re.IGNORECASE | re.DOTALL)
        if original_match_in_full_content:
            original_start_pos = original_match_in_full_content.start()
            line_num = content.count('\n', 0, original_start_pos) + 1
            unwrapped_drops.append((line_num, drop_text_found.strip()))
        else:
            # Fallback if for some reason the match isn't found in the original content (should not happen)
            unwrapped_drops.append(("Unknown Line", drop_text_found.strip()))

    if not unwrapped_drops:
        return "All 'DROP' statements appear to be safely wrapped or handled.", unwrapped_drops
    else:
        report = "The following 'DROP' statements appear to be unwrapped or not safely handled:\n"
        for line, statement in unwrapped_drops:
            report += f"  Line {line}: {statement}\n"
        report += "\nRecommendation: Wrap these statements in a PL/SQL block with an EXCEPTION handler (e.g., `BEGIN EXECUTE IMMEDIATE 'DROP ...'; EXCEPTION WHEN OTHERS THEN NULL; END;`) or use 'IF EXISTS' where supported for the specific object type."
        return report, unwrapped_drops

# --- Example Usage ---
if __name__ == "__main__":
    # Create a dummy SQL file for testing
    dummy_sql_content = """
-- This is a test DDL file

-- Safely wrapped table drop using IF EXISTS (Oracle 12c+)
DROP TABLE my_safe_table_if_exists IF EXISTS;

-- Unwrapped table drop - this should be flagged
DROP TABLE my_unwrapped_table;

-- Safely wrapped table drop using PL/SQL block
BEGIN
    EXECUTE IMMEDIATE 'DROP TABLE my_plsql_wrapped_table';
EXCEPTION
    WHEN OTHERS THEN
        -- ORA-00942: table or view does not exist
        IF SQLCODE = -942 THEN
            NULL; -- Ignore the error
        ELSE
            RAISE; -- Re-raise other exceptions
        END IF;
END;
/

-- Unwrapped index drop - this should be flagged
DROP INDEX my_unwrapped_index;

-- Another unwrapped table drop with comments
DROP TABLE another_unwrapped_table; -- inline comment

/*
This is a multi-line comment
that should be ignored.
*/
DROP VIEW my_unwrapped_view;

-- A procedure that contains a safe drop internally (should not be flagged)
CREATE OR REPLACE PROCEDURE cleanup_data AS
BEGIN
    DBMS_OUTPUT.PUT_LINE('Starting cleanup...');
    EXECUTE IMMEDIATE 'DROP TABLE temp_log_data';
EXCEPTION
    WHEN OERS THEN
        NULL; -- Suppress error if table doesn't exist
END;
/

-- A drop inside EXECUTE IMMEDIATE but without EXCEPTION block (should be flagged)
BEGIN
    EXECUTE IMMEDIATE 'DROP SEQUENCE my_seq_no_exception';
END;
/

-- A direct DDL inside a BEGIN block (Oracle syntax error, but should be flagged as unsafe by script)
BEGIN
    DROP TABLE my_invalid_plsql_drop;
EXCEPTION
    WHEN OTHERS THEN NULL;
END;
/
"""
    file_name = "test_ddl_script.sql"
    with open(file_name, "w", encoding="utf-8") as f:
        f.write(dummy_sql_content)

    print(f"Checking DDL file: '{file_name}'\n")
    report_message, flagged_drops = check_oracle_ddl_drops(file_name)
    print(report_message)

    # Clean up the dummy file
    if os.path.exists(file_name):
        os.remove(file_name)
```

## Check Drops 2
```python
import re
import argparse
from pathlib import Path
from typing import List, Tuple, Optional

class OracleDropChecker:
    def __init__(self):
        # Pattern to match DROP statements
        self.drop_pattern = re.compile(
            r'^\s*(DROP\s+(TABLE|VIEW|SEQUENCE|INDEX|SYNONYM|PROCEDURE|FUNCTION|PACKAGE|TRIGGER|TYPE|MATERIALIZED\s+VIEW|DATABASE\s+LINK)\s+[^;]+);?\s*$',
            re.IGNORECASE | re.MULTILINE
        )
        
        # Pattern to detect if a DROP is already wrapped in exception handling
        self.wrapped_pattern = re.compile(
            r'BEGIN\s+.*?EXECUTE\s+IMMEDIATE.*?EXCEPTION.*?END;',
            re.IGNORECASE | re.DOTALL
        )
        
    def is_drop_wrapped(self, content: str, drop_match: re.Match) -> bool:
        """Check if a DROP statement is already wrapped in exception handling."""
        drop_start = drop_match.start()
        drop_end = drop_match.end()
        
        # Look for wrapping block around this DROP statement
        # Search backwards for BEGIN and forwards for END
        search_start = max(0, drop_start - 500)
        search_end = min(len(content), drop_end + 500)
        search_content = content[search_start:search_end]
        
        # Check if this DROP is inside a BEGIN...END block with exception handling
        for wrapped in self.wrapped_pattern.finditer(search_content):
            wrapped_start = search_start + wrapped.start()
            wrapped_end = search_start + wrapped.end()
            if wrapped_start <= drop_start and drop_end <= wrapped_end:
                return True
        
        return False
    
    def extract_drop_info(self, drop_statement: str) -> Tuple[str, str]:
        """Extract object type and name from DROP statement."""
        match = re.match(
            r'^\s*DROP\s+(\w+(?:\s+\w+)?)\s+([^\s;]+)',
            drop_statement,
            re.IGNORECASE
        )
        if match:
            object_type = match.group(1).upper()
            object_name = match.group(2).strip()
            # Remove schema prefix if present for cleaner output
            if '.' in object_name:
                schema, name = object_name.split('.', 1)
                return object_type, object_name
            return object_type, object_name
        return "UNKNOWN", "UNKNOWN"
    
    def wrap_drop_statement(self, drop_statement: str) -> str:
        """Wrap a DROP statement with exception handling."""
        drop_statement = drop_statement.strip().rstrip(';')
        object_type, object_name = self.extract_drop_info(drop_statement)
        
        wrapped = f"""BEGIN
    EXECUTE IMMEDIATE '{drop_statement}';
EXCEPTION
    WHEN OTHERS THEN
        IF SQLCODE != -942 -- table or view does not exist
           AND SQLCODE != -2289 -- sequence does not exist
           AND SQLCODE != -1418 -- specified index does not exist
           AND SQLCODE != -1434 -- private synonym does not exist
           AND SQLCODE != -4043 -- object does not exist (procedures, functions, packages)
           AND SQLCODE != -4080 -- trigger does not exist
           AND SQLCODE != -2443 -- type does not exist
           AND SQLCODE != -12003 -- materialized view does not exist
           AND SQLCODE != -2024 -- database link does not exist
        THEN
            RAISE;
        END IF;
END;
/"""
        return wrapped
    
    def check_file(self, filepath: Path) -> List[Tuple[int, str, str]]:
        """Check a file for unwrapped DROP statements.
        
        Returns list of (line_number, drop_statement, issue_description)
        """
        issues = []
        
        with open(filepath, 'r', encoding='utf-8') as f:
            content = f.read()
        
        # Find all DROP statements
        for match in self.drop_pattern.finditer(content):
            drop_statement = match.group(0).strip()
            
            if not self.is_drop_wrapped(content, match):
                # Calculate line number
                line_num = content[:match.start()].count('\n') + 1
                object_type, object_name = self.extract_drop_info(drop_statement)
                issue = f"Unwrapped DROP {object_type} statement for '{object_name}'"
                issues.append((line_num, drop_statement, issue))
        
        return issues
    
    def fix_file(self, filepath: Path, output_path: Optional[Path] = None) -> int:
        """Fix unwrapped DROP statements in a file.
        
        Returns the number of statements fixed.
        """
        with open(filepath, 'r', encoding='utf-8') as f:
            content = f.read()
        
        original_content = content
        fixes_made = 0
        
        # Process drops in reverse order to maintain positions
        drops_to_fix = []
        for match in self.drop_pattern.finditer(content):
            if not self.is_drop_wrapped(content, match):
                drops_to_fix.append(match)
        
        # Apply fixes from end to start to preserve positions
        for match in reversed(drops_to_fix):
            drop_statement = match.group(0)
            wrapped_statement = self.wrap_drop_statement(drop_statement)
            
            # Replace the original statement with wrapped version
            content = content[:match.start()] + wrapped_statement + content[match.end():]
            fixes_made += 1
        
        # Write output
        if output_path is None:
            output_path = filepath
        
        if content != original_content:
            with open(output_path, 'w', encoding='utf-8') as f:
                f.write(content)
        
        return fixes_made


def main():
    parser = argparse.ArgumentParser(
        description='Check Oracle SQL/DDL files for unwrapped DROP statements'
    )
    parser.add_argument('file', type=Path, help='Path to SQL/DDL file to check')
    parser.add_argument('--fix', action='store_true', 
                       help='Fix unwrapped DROP statements by wrapping them')
    parser.add_argument('--output', '-o', type=Path, 
                       help='Output file for fixed SQL (default: overwrite input file)')
    parser.add_argument('--quiet', '-q', action='store_true',
                       help='Suppress detailed output')
    
    args = parser.parse_args()
    
    if not args.file.exists():
        print(f"Error: File '{args.file}' not found")
        return 1
    
    checker = OracleDropChecker()
    
    # Check the file
    issues = checker.check_file(args.file)
    
    if not issues:
        if not args.quiet:
            print(f"✓ All DROP statements in '{args.file}' are properly wrapped")
        return 0
    
    # Report issues
    if not args.quiet:
        print(f"Found {len(issues)} unwrapped DROP statement(s) in '{args.file}':\n")
        for line_num, drop_stmt, issue in issues:
            print(f"  Line {line_num}: {issue}")
            print(f"    Statement: {drop_stmt}")
            print()
    
    # Fix if requested
    if args.fix:
        output_path = args.output or args.file
        fixes_made = checker.fix_file(args.file, output_path)
        if not args.quiet:
            print(f"Fixed {fixes_made} unwrapped DROP statement(s)")
            if output_path != args.file:
                print(f"Output written to: {output_path}")
    else:
        if not args.quiet:
            print("Run with --fix to wrap these DROP statements automatically")
    
    return 1 if issues and not args.fix else 0


if __name__ == '__main__':
    exit(main())

```

