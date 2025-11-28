

```python
"""Oracle table data copy library for environment synchronization.

This module provides classes and utilities for copying data between Oracle
databases across different environments (dev, qa, uat, prod). It supports
parallel processing, delta-based copying, and configurable batch sizes.
"""

import logging
import multiprocessing as mp
from typing import List, Tuple, Optional, Dict, Any
from dataclasses import dataclass
from datetime import datetime, timedelta
from contextlib import contextmanager
import oracledb


# Configure module logger
logger = logging.getLogger(__name__)


@dataclass
class CopyResult:
    """Results from a table copy operation.
    
    Attributes:
        schema: Schema name
        table: Table name
        success: Whether the copy succeeded
        rows_copied: Number of rows copied
        error_message: Error message if failed
        start_time: When the copy started
        end_time: When the copy completed
        source_max_date: Maximum date value in source
        target_max_date: Maximum date value in target (before copy)
    """
    schema: str
    table: str
    success: bool
    rows_copied: int = 0
    error_message: Optional[str] = None
    start_time: Optional[datetime] = None
    end_time: Optional[datetime] = None
    source_max_date: Optional[datetime] = None
    target_max_date: Optional[datetime] = None
    
    @property
    def duration(self) -> Optional[timedelta]:
        """Calculate operation duration."""
        if self.start_time and self.end_time:
            return self.end_time - self.start_time
        return None


def get_credentials(side: str, environment: str) -> Tuple[str, str, str]:
    """Stub function to retrieve database credentials.
    
    Args:
        side: Either 'src' or 'tgt' indicating source or target
        environment: Environment tier (dev, qa, uat, prod)
        
    Returns:
        Tuple of (dsn, user, password)
        
    Raises:
        ValueError: If side or environment is invalid
    """
    # TODO: Replace with actual credential retrieval logic
    valid_sides = {'src', 'tgt'}
    valid_envs = {'dev', 'qa', 'uat', 'prod'}
    
    if side not in valid_sides:
        raise ValueError(f"Invalid side: {side}. Must be one of {valid_sides}")
    if environment not in valid_envs:
        raise ValueError(f"Invalid environment: {environment}. Must be one of {valid_envs}")
    
    logger.debug(f"Getting credentials for {side} environment: {environment}")
    return (f"{environment}_dsn", f"{environment}_user", f"{environment}_password")


class TableDataCopier:
    """Manages parallel copying of table data between Oracle environments.
    
    This class handles delta-based data copying from source to target Oracle
    databases, supporting parallel processing and configurable parameters.
    
    Attributes:
        src_env: Source environment (dev, qa, uat, prod)
        tgt_env: Target environment (dev, qa, uat, prod)
        date_column: Column name for delta detection
        batch_size: Number of rows per batch
        max_workers: Maximum parallel workers
        do_commit: Whether to commit changes on target
    """
    
    def __init__(
        self,
        src_env: str = 'uat',
        tgt_env: str = 'dev',
        date_column: str = 'INSERT_DTM',
        batch_size: int = 1000,
        max_workers: int = 8,
        do_commit: bool = True
    ):
        """Initialize the TableDataCopier.
        
        Args:
            src_env: Source environment tier
            tgt_env: Target environment tier
            date_column: Default date column name for delta detection
            batch_size: Number of rows to copy per batch
            max_workers: Maximum number of parallel workers
            do_commit: Whether to commit target transactions
            
        Raises:
            ValueError: If parameters are invalid
        """
        valid_envs = {'dev', 'qa', 'uat', 'prod'}
        if src_env not in valid_envs:
            raise ValueError(f"Invalid src_env: {src_env}")
        if tgt_env not in valid_envs:
            raise ValueError(f"Invalid tgt_env: {tgt_env}")
        if batch_size < 1:
            raise ValueError(f"batch_size must be >= 1, got {batch_size}")
        if max_workers < 1:
            raise ValueError(f"max_workers must be >= 1, got {max_workers}")
            
        self.src_env = src_env
        self.tgt_env = tgt_env
        self.date_column = date_column
        self.batch_size = batch_size
        self.max_workers = max_workers
        self.do_commit = do_commit
        
        # Get credentials for both sides
        self.src_dsn, self.src_user, self.src_password = get_credentials('src', src_env)
        self.tgt_dsn, self.tgt_user, self.tgt_password = get_credentials('tgt', tgt_env)
        
        logger.info(
            f"Initialized TableDataCopier: {src_env} -> {tgt_env}, "
            f"batch_size={batch_size}, max_workers={max_workers}, "
            f"commit={do_commit}"
        )
    
    @contextmanager
    def _get_connection(self, side: str):
        """Context manager for database connections.
        
        Args:
            side: Either 'src' or 'tgt'
            
        Yields:
            oracledb.Connection object
            
        Raises:
            ValueError: If side is invalid
            oracledb.Error: If connection fails
        """
        if side == 'src':
            dsn, user, password = self.src_dsn, self.src_user, self.src_password
        elif side == 'tgt':
            dsn, user, password = self.tgt_dsn, self.tgt_user, self.tgt_password
        else:
            raise ValueError(f"Invalid side: {side}")
        
        logger.debug(f"Establishing {side} connection to {dsn}")
        conn = None
        try:
            conn = oracledb.connect(user=user, password=password, dsn=dsn)
            yield conn
        finally:
            if conn:
                logger.debug(f"Closing {side} connection")
                conn.close()
    
    def _parse_table_spec(self, table_spec: str) -> Tuple[str, str]:
        """Parse schema.table specification.
        
        Args:
            table_spec: Table specification in format 'schema.table'
            
        Returns:
            Tuple of (schema, table)
            
        Raises:
            ValueError: If table_spec format is invalid
        """
        parts = table_spec.split('.')
        if len(parts) != 2:
            raise ValueError(
                f"Invalid table specification: '{table_spec}'. "
                f"Must be in format 'schema.table'"
            )
        schema, table = parts
        if not schema or not table:
            raise ValueError(
                f"Invalid table specification: '{table_spec}'. "
                f"Schema and table cannot be empty"
            )
        return schema.strip().upper(), table.strip().upper()
    
    def _get_max_date(
        self,
        conn: oracledb.Connection,
        schema: str,
        table: str,
        date_column: str
    ) -> Optional[datetime]:
        """Get maximum date value from a table.
        
        Args:
            conn: Database connection
            schema: Schema name
            table: Table name
            date_column: Date column name
            
        Returns:
            Maximum date value or None if table is empty
            
        Raises:
            oracledb.Error: If query fails
        """
        query = f"""
            SELECT MAX({date_column})
            FROM {schema}.{table}
        """
        logger.debug(f"Executing: {query}")
        
        with conn.cursor() as cursor:
            cursor.execute(query)
            result = cursor.fetchone()
            max_date = result[0] if result else None
            
        logger.debug(f"{schema}.{table} max({date_column}) = {max_date}")
        return max_date
    
    def _fetch_data_batch(
        self,
        conn: oracledb.Connection,
        schema: str,
        table: str,
        date_column: str,
        min_date: Optional[datetime],
        max_date: Optional[datetime],
        offset: int,
        limit: int
    ) -> Tuple[List[Tuple], List[str]]:
        """Fetch a batch of data from source table.
        
        Args:
            conn: Database connection
            schema: Schema name
            table: Table name
            date_column: Date column name
            min_date: Minimum date (exclusive) or None for all
            max_date: Maximum date (inclusive) or None for no upper bound
            offset: Row offset for pagination
            limit: Maximum rows to fetch
            
        Returns:
            Tuple of (rows, column_names)
            
        Raises:
            oracledb.Error: If query fails
        """
        # Build WHERE clause for date filtering
        where_clauses = []
        bind_vars = {}
        
        if min_date is not None:
            where_clauses.append(f"{date_column} > :min_date")
            bind_vars['min_date'] = min_date
            
        if max_date is not None:
            where_clauses.append(f"{date_column} <= :max_date")
            bind_vars['max_date'] = max_date
        
        where_clause = " AND ".join(where_clauses) if where_clauses else "1=1"
        
        # Query with pagination
        query = f"""
            SELECT *
            FROM {schema}.{table}
            WHERE {where_clause}
            ORDER BY {date_column}
            OFFSET :offset ROWS
            FETCH NEXT :limit ROWS ONLY
        """
        bind_vars['offset'] = offset
        bind_vars['limit'] = limit
        
        logger.debug(f"Fetching batch: offset={offset}, limit={limit}")
        logger.debug(f"Query: {query}")
        logger.debug(f"Bind vars: {bind_vars}")
        
        with conn.cursor() as cursor:
            cursor.execute(query, bind_vars)
            rows = cursor.fetchall()
            # Get column names from cursor description
            column_names = [desc[0] for desc in cursor.description]
            
        logger.debug(f"Fetched {len(rows)} rows")
        return rows, column_names
    
    def _insert_data_batch(
        self,
        conn: oracledb.Connection,
        schema: str,
        table: str,
        column_names: List[str],
        rows: List[Tuple]
    ) -> int:
        """Insert a batch of data into target table.
        
        Args:
            conn: Database connection
            schema: Schema name
            table: Table name
            column_names: List of column names
            rows: List of row tuples
            
        Returns:
            Number of rows inserted
            
        Raises:
            oracledb.Error: If insert fails
        """
        if not rows:
            return 0
        
        # Build INSERT statement
        columns_clause = ", ".join(column_names)
        placeholders = ", ".join([f":{i+1}" for i in range(len(column_names))])
        
        insert_sql = f"""
            INSERT INTO {schema}.{table} ({columns_clause})
            VALUES ({placeholders})
        """
        
        logger.debug(f"Inserting {len(rows)} rows")
        logger.debug(f"Insert SQL: {insert_sql}")
        
        with conn.cursor() as cursor:
            cursor.executemany(insert_sql, rows)
            rows_inserted = cursor.rowcount
            
        logger.debug(f"Inserted {rows_inserted} rows")
        return rows_inserted
    
    def _copy_table_worker(
        self,
        table_spec: str,
        date_column: str,
        num_days: Optional[int]
    ) -> CopyResult:
        """Worker function to copy a single table.
        
        This function runs in a separate process and handles the complete
        copy operation for one table.
        
        Args:
            table_spec: Table specification in format 'schema.table'
            date_column: Date column name for delta detection
            num_days: Number of days to copy (positive from target max,
                     negative from source max, None for all delta)
            
        Returns:
            CopyResult object with operation details
        """
        result = CopyResult(schema="", table="", success=False)
        result.start_time = datetime.now()
        
        try:
            # Parse table specification
            schema, table = self._parse_table_spec(table_spec)
            result.schema = schema
            result.table = table
            
            logger.info(f"Starting copy for {schema}.{table}")
            
            # Establish connections (keep open for entire operation)
            with self._get_connection('src') as src_conn, \
                 self._get_connection('tgt') as tgt_conn:
                
                # Get max dates from both sides
                src_max_date = self._get_max_date(src_conn, schema, table, date_column)
                tgt_max_date = self._get_max_date(tgt_conn, schema, table, date_column)
                
                result.source_max_date = src_max_date
                result.target_max_date = tgt_max_date
                
                logger.info(
                    f"{schema}.{table}: src_max={src_max_date}, tgt_max={tgt_max_date}"
                )
                
                # Handle case where source has no data
                if src_max_date is None:
                    logger.info(f"{schema}.{table}: Source table is empty, nothing to copy")
                    result.success = True
                    result.end_time = datetime.now()
                    return result
                
                # Handle case where target has higher date than source
                if tgt_max_date is not None and tgt_max_date >= src_max_date:
                    logger.info(
                        f"{schema}.{table}: Target max date >= source max date, "
                        f"nothing to copy"
                    )
                    result.success = True
                    result.end_time = datetime.now()
                    return result
                
                # Determine date range to copy
                min_date = tgt_max_date  # Exclusive - copy data > this date
                max_date = None  # Inclusive - no upper bound by default
                
                if num_days is not None:
                    if num_days > 0:
                        # Positive: num_days from target max date
                        if tgt_max_date is not None:
                            max_date = tgt_max_date + timedelta(days=num_days)
                            logger.debug(
                                f"Copying {num_days} days from target max: "
                                f"{tgt_max_date} to {max_date}"
                            )
                        else:
                            # Target is empty, use source max minus num_days
                            max_date = src_max_date
                            min_date = src_max_date - timedelta(days=num_days)
                            logger.debug(
                                f"Target empty, copying last {num_days} days: "
                                f"{min_date} to {max_date}"
                            )
                    else:
                        # Negative: abs(num_days) back from source max
                        max_date = src_max_date
                        min_date_candidate = src_max_date + timedelta(days=num_days)
                        # Ensure we don't copy data already in target
                        if tgt_max_date is not None:
                            min_date = max(min_date_candidate, tgt_max_date)
                        else:
                            min_date = min_date_candidate
                        logger.debug(
                            f"Copying {abs(num_days)} days back from source max: "
                            f"{min_date} to {max_date}"
                        )
                    
                    # Ensure max_date doesn't exceed source max
                    if max_date is not None and max_date > src_max_date:
                        max_date = src_max_date
                        logger.debug(f"Adjusted max_date to source max: {max_date}")
                
                logger.info(
                    f"{schema}.{table}: Copying data where {date_column} > {min_date} "
                    f"and <= {max_date if max_date else 'unlimited'}"
                )
                
                # Copy data in batches
                total_rows_copied = 0
                offset = 0
                
                while True:
                    # Fetch batch from source
                    rows, column_names = self._fetch_data_batch(
                        src_conn, schema, table, date_column,
                        min_date, max_date, offset, self.batch_size
                    )
                    
                    if not rows:
                        logger.debug("No more rows to fetch")
                        break
                    
                    # Insert batch into target
                    rows_inserted = self._insert_data_batch(
                        tgt_conn, schema, table, column_names, rows
                    )
                    total_rows_copied += rows_inserted
                    
                    logger.debug(
                        f"{schema}.{table}: Copied batch {offset // self.batch_size + 1}, "
                        f"{rows_inserted} rows (total: {total_rows_copied})"
                    )
                    
                    # Check if we got fewer rows than batch size (end of data)
                    if len(rows) < self.batch_size:
                        logger.debug("Received partial batch, end of data")
                        break
                    
                    offset += self.batch_size
                
                # Commit or rollback based on configuration
                if self.do_commit:
                    tgt_conn.commit()
                    logger.info(
                        f"{schema}.{table}: Committed {total_rows_copied} rows"
                    )
                else:
                    tgt_conn.rollback()
                    logger.info(
                        f"{schema}.{table}: Rolled back {total_rows_copied} rows "
                        f"(do_commit=False)"
                    )
                
                result.rows_copied = total_rows_copied
                result.success = True
                
        except Exception as e:
            error_msg = f"Error copying {table_spec}: {str(e)}"
            logger.error(error_msg, exc_info=True)
            result.error_message = error_msg
            result.success = False
            
        finally:
            result.end_time = datetime.now()
            
        return result
    
    def copy_tables(
        self,
        tables: List[str] | str,
        date_column: Optional[str] = None,
        num_days: Optional[int] = None
    ) -> List[CopyResult]:
        """Copy data for one or more tables from source to target.
        
        Args:
            tables: Single table spec or list of table specs ('schema.table')
            date_column: Date column name (defaults to instance default)
            num_days: Number of days to copy:
                     - Positive: N days from target max date
                     - Negative: N days back from source max date
                     - None: Copy all delta data
                     
        Returns:
            List of CopyResult objects, one per table
            
        Raises:
            ValueError: If table specifications are invalid
        """
        # Normalize tables to list
        if isinstance(tables, str):
            table_list = [tables]
        else:
            table_list = list(tables)
        
        if not table_list:
            raise ValueError("No tables specified")
        
        # Use instance default date_column if not provided
        if date_column is None:
            date_column = self.date_column
        
        logger.info(
            f"Starting copy operation for {len(table_list)} table(s) "
            f"with date_column={date_column}, num_days={num_days}"
        )
        
        # Validate all table specs before starting
        for table_spec in table_list:
            self._parse_table_spec(table_spec)
        
        # Determine number of workers (up to max_workers, but not more than tables)
        num_workers = min(self.max_workers, len(table_list))
        
        logger.info(f"Using {num_workers} parallel workers")
        
        # Process tables in parallel using multiprocessing
        results = []
        
        if num_workers == 1:
            # Single worker - process sequentially (easier debugging)
            for table_spec in table_list:
                result = self._copy_table_worker(table_spec, date_column, num_days)
                results.append(result)
        else:
            # Multiple workers - parallel processing
            with mp.Pool(processes=num_workers) as pool:
                # Create tasks for each table
                tasks = [
                    (table_spec, date_column, num_days)
                    for table_spec in table_list
                ]
                
                # Execute in parallel using starmap
                results = pool.starmap(self._copy_table_worker, tasks)
        
        # Log summary
        successful = sum(1 for r in results if r.success)
        failed = len(results) - successful
        total_rows = sum(r.rows_copied for r in results if r.success)
        
        logger.info(
            f"Copy operation completed: {successful} succeeded, {failed} failed, "
            f"{total_rows} total rows copied"
        )
        
        return results


# Convenience function for simple use cases
def copy_table_data(
    tables: List[str] | str,
    src_env: str = 'uat',
    tgt_env: str = 'dev',
    date_column: str = 'INSERT_DTM',
    num_days: Optional[int] = None,
    batch_size: int = 1000,
    max_workers: int = 8,
    do_commit: bool = True
) -> List[CopyResult]:
    """Convenience function to copy table data between environments.
    
    Args:
        tables: Single table spec or list of table specs ('schema.table')
        src_env: Source environment (dev, qa, uat, prod)
        tgt_env: Target environment (dev, qa, uat, prod)
        date_column: Date column name for delta detection
        num_days: Number of days to copy (positive from target, negative from source)
        batch_size: Rows per batch
        max_workers: Maximum parallel workers
        do_commit: Whether to commit target transactions
        
    Returns:
        List of CopyResult objects
        
    Example:
        >>> results = copy_table_data(
        ...     tables=['MYSCHEMA.ORDERS', 'MYSCHEMA.CUSTOMERS'],
        ...     src_env='prod',
        ...     tgt_env='dev',
        ...     num_days=7
        ... )
        >>> for r in results:
        ...     print(f"{r.schema}.{r.table}: {r.rows_copied} rows")
    """
    copier = TableDataCopier(
        src_env=src_env,
        tgt_env=tgt_env,
        date_column=date_column,
        batch_size=batch_size,
        max_workers=max_workers,
        do_commit=do_commit
    )
    return copier.copy_tables(tables, date_column, num_days)
```

```python
#!/usr/bin/env python3
"""Command-line interface for Oracle table data copying.

This CLI tool provides a command-line interface to the TableDataCopier library,
allowing users to copy data between Oracle database environments with configurable
parameters.
"""

import argparse
import logging
import sys
from typing import List, Optional
from pathlib import Path

from table_copier import TableDataCopier, CopyResult, copy_table_data


def setup_logging(log_level: str, log_file: Optional[str] = None) -> None:
    """Configure logging for the application.
    
    Args:
        log_level: Logging level (DEBUG, INFO, WARNING, ERROR, CRITICAL)
        log_file: Optional path to log file. If None, logs to console only.
    """
    numeric_level = getattr(logging, log_level.upper(), None)
    if not isinstance(numeric_level, int):
        raise ValueError(f'Invalid log level: {log_level}')
    
    # Create formatters
    console_formatter = logging.Formatter(
        '%(asctime)s - %(levelname)s - %(message)s',
        datefmt='%Y-%m-%d %H:%M:%S'
    )
    file_formatter = logging.Formatter(
        '%(asctime)s - %(name)s - %(levelname)s - %(funcName)s:%(lineno)d - %(message)s',
        datefmt='%Y-%m-%d %H:%M:%S'
    )
    
    # Configure root logger
    root_logger = logging.getLogger()
    root_logger.setLevel(numeric_level)
    
    # Remove any existing handlers
    root_logger.handlers.clear()
    
    # Console handler
    console_handler = logging.StreamHandler(sys.stdout)
    console_handler.setLevel(numeric_level)
    console_handler.setFormatter(console_formatter)
    root_logger.addHandler(console_handler)
    
    # File handler if specified
    if log_file:
        file_handler = logging.FileHandler(log_file)
        file_handler.setLevel(numeric_level)
        file_handler.setFormatter(file_formatter)
        root_logger.addHandler(file_handler)
        logging.info(f"Logging to file: {log_file}")


def parse_tables_from_file(file_path: str) -> List[str]:
    """Parse table specifications from a file.
    
    Args:
        file_path: Path to file containing table specs (one per line)
        
    Returns:
        List of table specifications
        
    Raises:
        FileNotFoundError: If file doesn't exist
        ValueError: If file is empty
    """
    path = Path(file_path)
    if not path.exists():
        raise FileNotFoundError(f"Table file not found: {file_path}")
    
    tables = []
    with path.open('r') as f:
        for line_num, line in enumerate(f, start=1):
            # Strip whitespace and skip empty lines and comments
            line = line.strip()
            if line and not line.startswith('#'):
                tables.append(line)
    
    if not tables:
        raise ValueError(f"No tables found in file: {file_path}")
    
    logging.info(f"Loaded {len(tables)} table(s) from {file_path}")
    return tables


def print_summary(results: List[CopyResult]) -> None:
    """Print a summary of copy operation results.
    
    Args:
        results: List of CopyResult objects
    """
    print("\n" + "=" * 80)
    print("COPY OPERATION SUMMARY")
    print("=" * 80)
    
    successful = [r for r in results if r.success]
    failed = [r for r in results if not r.success]
    
    print(f"\nTotal tables processed: {len(results)}")
    print(f"Successful: {len(successful)}")
    print(f"Failed: {len(failed)}")
    print(f"Total rows copied: {sum(r.rows_copied for r in successful)}")
    
    if successful:
        print("\n" + "-" * 80)
        print("SUCCESSFUL COPIES")
        print("-" * 80)
        print(f"{'Schema.Table':<40} {'Rows':<12} {'Duration':<15}")
        print("-" * 80)
        
        for result in successful:
            table_name = f"{result.schema}.{result.table}"
            duration_str = str(result.duration).split('.')[0] if result.duration else "N/A"
            print(f"{table_name:<40} {result.rows_copied:<12} {duration_str:<15}")
    
    if failed:
        print("\n" + "-" * 80)
        print("FAILED COPIES")
        print("-" * 80)
        
        for result in failed:
            table_name = f"{result.schema}.{result.table}"
            error = result.error_message or "Unknown error"
            print(f"\n{table_name}:")
            print(f"  Error: {error}")
    
    print("\n" + "=" * 80 + "\n")


def create_parser() -> argparse.ArgumentParser:
    """Create and configure the argument parser.
    
    Returns:
        Configured ArgumentParser instance
    """
    parser = argparse.ArgumentParser(
        description='Copy data between Oracle database environments',
        formatter_class=argparse.RawDescriptionHelpFormatter,
        epilog="""
Examples:
  # Copy a single table from UAT to DEV (defaults)
  %(prog)s --tables SCHEMA.TABLE1
  
  # Copy multiple tables
  %(prog)s --tables SCHEMA.TABLE1 SCHEMA.TABLE2 SCHEMA.TABLE3
  
  # Copy tables from a file
  %(prog)s --tables-file tables.txt
  
  # Copy from PROD to QA with custom settings
  %(prog)s --src-env prod --tgt-env qa --tables SCHEMA.TABLE1 --batch-size 5000
  
  # Copy last 7 days of data
  %(prog)s --tables SCHEMA.TABLE1 --num-days 7
  
  # Test run without committing
  %(prog)s --tables SCHEMA.TABLE1 --no-commit
  
  # Use custom date column and enable debug logging
  %(prog)s --tables SCHEMA.TABLE1 --date-column UPDATED_DTM --log-level DEBUG
        """
    )
    
    # Table specification (mutually exclusive group)
    table_group = parser.add_mutually_exclusive_group(required=True)
    table_group.add_argument(
        '-t', '--tables',
        nargs='+',
        metavar='SCHEMA.TABLE',
        help='One or more table specifications in format SCHEMA.TABLE'
    )
    table_group.add_argument(
        '-f', '--tables-file',
        metavar='FILE',
        help='File containing table specifications (one per line, # for comments)'
    )
    
    # Environment settings
    env_group = parser.add_argument_group('environment settings')
    env_group.add_argument(
        '--src-env',
        default='uat',
        choices=['dev', 'qa', 'uat', 'prod'],
        help='Source environment (default: uat)'
    )
    env_group.add_argument(
        '--tgt-env',
        default='dev',
        choices=['dev', 'qa', 'uat', 'prod'],
        help='Target environment (default: dev)'
    )
    
    # Copy settings
    copy_group = parser.add_argument_group('copy settings')
    copy_group.add_argument(
        '-d', '--date-column',
        default='INSERT_DTM',
        help='Date column name for delta detection (default: INSERT_DTM)'
    )
    copy_group.add_argument(
        '-n', '--num-days',
        type=int,
        metavar='N',
        help='Number of days to copy: positive from target max, negative from source max, omit for all delta'
    )
    copy_group.add_argument(
        '-b', '--batch-size',
        type=int,
        default=1000,
        metavar='SIZE',
        help='Number of rows per batch (default: 1000)'
    )
    copy_group.add_argument(
        '-w', '--max-workers',
        type=int,
        default=8,
        metavar='NUM',
        help='Maximum number of parallel workers (default: 8)'
    )
    copy_group.add_argument(
        '--no-commit',
        action='store_true',
        help='Do not commit changes (for testing)'
    )
    
    # Logging settings
    log_group = parser.add_argument_group('logging settings')
    log_group.add_argument(
        '--log-level',
        default='INFO',
        choices=['DEBUG', 'INFO', 'WARNING', 'ERROR', 'CRITICAL'],
        help='Logging level (default: INFO)'
    )
    log_group.add_argument(
        '--log-file',
        metavar='FILE',
        help='Log to specified file in addition to console'
    )
    
    # Output settings
    output_group = parser.add_argument_group('output settings')
    output_group.add_argument(
        '--quiet',
        action='store_true',
        help='Suppress summary output (errors still shown)'
    )
    output_group.add_argument(
        '--verbose',
        action='store_true',
        help='Show detailed per-table information during processing'
    )
    
    return parser


def validate_args(args: argparse.Namespace) -> None:
    """Validate command-line arguments.
    
    Args:
        args: Parsed arguments namespace
        
    Raises:
        ValueError: If arguments are invalid
    """
    if args.batch_size < 1:
        raise ValueError(f"batch-size must be >= 1, got {args.batch_size}")
    
    if args.max_workers < 1:
        raise ValueError(f"max-workers must be >= 1, got {args.max_workers}")
    
    if args.src_env == args.tgt_env:
        logging.warning(
            f"Source and target environments are the same ({args.src_env}). "
            f"This will copy data within the same environment."
        )


def main() -> int:
    """Main entry point for the CLI application.
    
    Returns:
        Exit code (0 for success, non-zero for failure)
    """
    parser = create_parser()
    args = parser.parse_args()
    
    # Setup logging first
    try:
        setup_logging(args.log_level, args.log_file)
    except (ValueError, IOError) as e:
        print(f"Error setting up logging: {e}", file=sys.stderr)
        return 1
    
    # Validate arguments
    try:
        validate_args(args)
    except ValueError as e:
        logging.error(f"Invalid arguments: {e}")
        return 1
    
    # Get table list
    try:
        if args.tables:
            tables = args.tables
        else:
            tables = parse_tables_from_file(args.tables_file)
    except (FileNotFoundError, ValueError) as e:
        logging.error(str(e))
        return 1
    
    # Log configuration
    logging.info(f"Source environment: {args.src_env}")
    logging.info(f"Target environment: {args.tgt_env}")
    logging.info(f"Date column: {args.date_column}")
    logging.info(f"Number of days: {args.num_days if args.num_days else 'all delta'}")
    logging.info(f"Batch size: {args.batch_size}")
    logging.info(f"Max workers: {args.max_workers}")
    logging.info(f"Commit changes: {not args.no_commit}")
    logging.info(f"Tables to copy: {len(tables)}")
    
    if args.verbose:
        for table in tables:
            logging.info(f"  - {table}")
    
    # Execute copy operation
    try:
        results = copy_table_data(
            tables=tables,
            src_env=args.src_env,
            tgt_env=args.tgt_env,
            date_column=args.date_column,
            num_days=args.num_days,
            batch_size=args.batch_size,
            max_workers=args.max_workers,
            do_commit=not args.no_commit
        )
    except Exception as e:
        logging.error(f"Copy operation failed: {e}", exc_info=True)
        return 1
    
    # Print summary unless quiet mode
    if not args.quiet:
        print_summary(results)
    
    # Determine exit code based on results
    failed_count = sum(1 for r in results if not r.success)
    if failed_count > 0:
        logging.error(f"Copy completed with {failed_count} failure(s)")
        return 1
    
    logging.info("Copy operation completed successfully")
    return 0


if __name__ == '__main__':
    sys.exit(main())
```
