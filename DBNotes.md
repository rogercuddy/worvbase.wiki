[Threaded Example](#threaded-example)  
[Multiprocessing Example](#multiprocessing-example)  
[DB Multi with async 1](#db-multi-with-async-1)  
[DB Multi with async 2](#db-multi-with-async-2)  

## Threaded example
```python
# multithreaded_db_query.py

import threading
import oracledb
import queue
import time

# --- 1. Database Configuration ---
# Replace these with your actual Oracle database credentials.
# DSN (Data Source Name) format is typically 'hostname:port/service_name'
ORACLE_DSN = "your_hostname:1521/your_service_name"
ORACLE_USER = "your_username"
ORACLE_PASSWORD = "your_password"

# --- 2. Shared Resources ---
# These resources will be accessed by multiple threads, so they need to be
# managed carefully to prevent race conditions.

# A thread-safe queue to hold the jobs (the table names to be processed).
# Threads will pull items from this queue one by one.
job_queue = queue.Queue()

# A standard Python dictionary to store the final results.
# Format: {'OWNER.TABLE_NAME': max_insert_dtm}
results_dict = {}

# A lock to ensure that only one thread can write to the results_dict at a time.
# This prevents data corruption when two threads finish simultaneously.
dict_lock = threading.Lock()


# --- 3. The Worker Function (The heart of each thread) ---
def worker_fetch_max_date():
    """
    This is the function that each thread will execute.
    It will run in a loop, continuously pulling table names from the job_queue,
    querying the database, and storing the result until the queue is empty.
    """
    # Each thread needs its own database connection. Connections are not
    # thread-safe and should not be shared across threads.
    connection = None
    
    # The loop continues as long as there are items in the queue.
    while not job_queue.empty():
        try:
            # 1. Get a job from the queue.
            # The get_nowait() method grabs an item if one is immediately
            # available, otherwise, it raises an exception.
            table_name = job_queue.get_nowait()

            # 2. Establish a new database connection for this job.
            print(f"[Thread {threading.current_thread().name}] Connecting to DB for table: {table_name}")
            connection = oracledb.connect(
                user=ORACLE_USER,
                password=ORACLE_PASSWORD,
                dsn=ORACLE_DSN
            )
            cursor = connection.cursor()

            # 3. Prepare and execute the SQL query.
            # Using bind variables (e.g., :table_part) is not possible for table/column names.
            # So, we must carefully construct the SQL string. We split the name to be safe.
            owner, table = table_name.split('.')
            sql = f'SELECT MAX(insert_dtm) FROM "{owner}"."{table}"'
            print(f"[Thread {threading.current_thread().name}] Executing: {sql}")
            cursor.execute(sql)

            # 4. Fetch the single result.
            max_date = cursor.fetchone()[0]

            # 5. Store the result in the shared dictionary (thread-safe).
            # We must acquire the lock before modifying the shared dictionary.
            print(f"[Thread {threading.current_thread().name}] Locking dictionary to write result for {table_name}")
            with dict_lock:
                # This 'with' block ensures the lock is automatically released
                # even if an error occurs inside it.
                results_dict[table_name] = max_date
            print(f"[Thread {threading.current_thread().name}] Unlocked dictionary.")


        except queue.Empty:
            # This can happen if multiple threads check job_queue.empty() at the same
            # time and the last item is taken before this thread gets to it.
            # It's safe to just exit the loop.
            break
        
        except oracledb.DatabaseError as e:
            # Handle potential database errors (e.g., table not found, permissions issue).
            print(f"[Thread {threading.current_thread().name}] ERROR for {table_name}: {e}")
            # Store an error message in the results for this table.
            with dict_lock:
                results_dict[table_name] = f"Error: {e}"
                
        finally:
            # 6. Mark the task as done in the queue.
            # This is important for the main thread to know when all work is complete.
            job_queue.task_done()
            
            # 7. Close the database connection.
            # This is crucial to release database resources.
            if connection:
                connection.close()
                print(f"[Thread {threading.current_thread().name}] Connection closed for {table_name}")


# --- 4. Main Execution Block ---
if __name__ == "__main__":
    # The list of tables we need to process.
    tables_to_query = [
        "HR.EMPLOYEES",
        "SALES.TRANSACTIONS",
        "INVENTORY.PRODUCTS",
        "HR.DEPARTMENTS",
        "LOGGING.APP_LOGS",
        "INVENTORY.NON_EXISTENT_TABLE", # Example to show error handling
        "MARKETING.CAMPAIGNS",
    ]

    # Populate the job queue with all the table names.
    for table in tables_to_query:
        job_queue.put(table)

    print(f"--- Starting Database Query with 3 Threads ---")
    start_time = time.time()
    
    threads = []
    num_threads = 3 # You can adjust this based on your system and DB capacity

    # Create and start the worker threads.
    for i in range(num_threads):
        # We name the threads for easier debugging in the print statements.
        thread = threading.Thread(target=worker_fetch_max_date, name=f"Worker-{i+1}")
        thread.start()
        threads.append(thread)

    # The main thread will wait here until the queue is empty.
    # The queue becomes empty only after every item has had task_done() called on it.
    job_queue.join()

    # An extra wait to ensure all threads have fully completed their final steps.
    for thread in threads:
        thread.join()

    end_time = time.time()
    print("\n--- All threads have finished their work ---")
    
    # Print the final results from the dictionary.
    print("\n--- Final Results ---")
    for table, max_date in results_dict.items():
        print(f"{table:<30} | Max Insert DTM: {max_date}")
        
    print(f"\nTotal execution time: {end_time - start_time:.2f} seconds")
```


## Multiprocessing example
```python
# multiprocess_db_query.py

import multiprocessing
import oracledb
import queue  # We still need this to catch the 'queue.Empty' exception
import time
import os

# --- 1. Database Configuration ---
# Replace these with your actual Oracle database credentials.
ORACLE_DSN = "your_hostname:1521/your_service_name"
ORACLE_USER = "your_username"
ORACLE_PASSWORD = "your_password"

# --- 2. The Worker Function (The heart of each PROCESS) ---

def worker_fetch_max_date(job_queue, results_dict, dict_lock):
    """
    This is the function that each PROCESS will execute.
    It is passed the shared resources as arguments.
    It will loop, pull table names from the queue, query the database,
    and store the result until the queue is empty.
    """
    # Each PROCESS must create its own database connection *after* it starts.
    # Connection objects cannot be created in the parent and shared.
    connection = None
    
    # Get the name of this process for logging.
    process_name = multiprocessing.current_process().name
    
    while True:
        try:
            # 1. Get a job from the queue.
            # get_nowait() will raise queue.Empty if the queue is empty,
            # which we catch to signal this process can exit.
            table_name = job_queue.get_nowait()

        except queue.Empty:
            # The queue is empty, so this process's work is done.
            print(f"[{process_name}] Queue empty, process exiting.")
            break # Exit the while loop
        
        try:
            # 2. Establish a new database connection for this job.
            print(f"[{process_name}] Connecting to DB for table: {table_name}")
            connection = oracledb.connect(
                user=ORACLE_USER,
                password=ORACLE_PASSWORD,
                dsn=ORACLE_DSN
            )
            cursor = connection.cursor()

            # 3. Prepare and execute the SQL query.
            owner, table = table_name.split('.')
            sql = f'SELECT MAX(insert_dtm) FROM "{owner}"."{table}"'
            print(f"[{process_name}] Executing: {sql}")
            cursor.execute(sql)

            # 4. Fetch the single result.
            max_date = cursor.fetchone()[0]

            # 5. Store the result in the shared Manager dictionary.
            # We must acquire the process-safe lock before modifying.
            print(f"[{process_name}] Locking dictionary to write result for {table_name}")
            with dict_lock:
                # The Manager.dict is updated via the proxy.
                results_dict[table_name] = max_date
            print(f"[{process_name}] Unlocked dictionary.")

        except oracledb.DatabaseError as e:
            # Handle potential database errors.
            print(f"[{process_name}] ERROR for {table_name}: {e}")
            with dict_lock:
                results_dict[table_name] = f"Error: {e}"
                
        finally:
            # 6. Mark the task as done in the queue.
            # This is crucial for the main process's job_queue.join() to work.
            job_queue.task_done()
            
            # 7. Close the database connection.
            # This is crucial to release database resources.
            if connection:
                connection.close()
                print(f"[{process_name}] Connection closed for {table_name}")


# --- 3. Main Execution Block ---

# This guard is ESSENTIAL for multiprocessing to work correctly.
if __name__ == "__main__":
    
    # --- Create Shared Resources ---
    
    # 1. A Manager is needed to coordinate shared objects like dictionaries.
    manager = multiprocessing.Manager()
    
    # 2. A process-safe dictionary from the Manager.
    results_dict = manager.dict()
    
    # 3. A process-safe, joinable queue.
    job_queue = multiprocessing.JoinableQueue()
    
    # 4. A process-safe lock.
    dict_lock = multiprocessing.Lock()

    # The list of tables we need to process.
    tables_to_query = [
        "HR.EMPLOYEES",
        "SALES.TRANSACTIONS",
        "INVENTORY.PRODUCTS",
        "HR.DEPARTMENTS",
        "LOGGING.APP_LOGS",
        "INVENTORY.NON_EXISTENT_TABLE", # Example to show error handling
        "MARKETING.CAMPAIGNS",
    ]

    # Populate the job queue with all the table names.
    for table in tables_to_query:
        job_queue.put(table)

    print(f"--- Starting Database Query with 3 Processes ---")
    start_time = time.time()
    
    processes = []
    num_processes = 3 # You can adjust this

    # Create and start the worker processes.
    for i in range(num_processes):
        # We give each process a clear name for logging.
        process = multiprocessing.Process(
            target=worker_fetch_max_date,
            name=f"WorkerProcess-{i+1}",
            # Pass the shared resources as arguments to the worker function.
            args=(job_queue, results_dict, dict_lock)
        )
        process.start()
        processes.append(process)

    # The main process will wait here until the queue is empty
    # and all items have had task_done() called on them.
    print("\n[MainProcess] Waiting for all jobs to be completed by workers...")
    job_queue.join()

    # An extra wait to ensure all processes have fully terminated.
    for p in processes:
        p.join()

    end_time = time.time()
    print("\n--- All processes have finished their work ---")
    
    # Print the final results from the dictionary.
    print("\n--- Final Results ---")
    # We can iterate over the manager dict just like a normal one.
    for table, max_date in results_dict.items():
        print(f"{table:<30} | Max Insert DTM: {max_date}")
        
    print(f"\nTotal execution time: {end_time - start_time:.2f} seconds")
```

## DB multi with async 1
(CL-4.5)
### Multiprocessing + AsyncIO + OracleDB Teaching Example

```python
"""
Teaching Example: Multiprocessing + AsyncIO + OracleDB
=======================================================

This example demonstrates how to combine:
1. Multiprocessing - for parallel execution across CPU cores
2. AsyncIO - for concurrent I/O operations within each process
3. OracleDB - for database connectivity

Use Case: Find tables with recent data insertions
- Query metadata to find tables with 'insert_dtm' column
- Check max insert_dtm across multiple tables in parallel
- Filter results to only include tables updated in last 90 days
"""

import asyncio
import multiprocessing as mp
from multiprocessing import Queue, Manager
from datetime import datetime, timedelta
from typing import Dict, List, Tuple, Optional
import oracledb
import sys


# =============================================================================
# CONFIGURATION SECTION
# =============================================================================

class DatabaseConfig:
    """
    Centralized database configuration.
    In production, use environment variables or secure configuration management.
    """
    USERNAME = "your_username"
    PASSWORD = "your_password"
    DSN = "your_host:1521/your_service_name"  # host:port/service_name
    SCHEMA_OWNER = "YOUR_SCHEMA"  # Schema to analyze
    
    # Connection pool settings for async operations
    POOL_MIN = 2
    POOL_MAX = 4
    POOL_INCREMENT = 1


# =============================================================================
# STEP 1: INITIAL QUERY - Find tables with insert_dtm column
# =============================================================================

def get_tables_with_insert_dtm(owner: str) -> List[str]:
    """
    Query Oracle's ALL_TAB_COLS to find tables containing 'insert_dtm' column.
    
    This runs in the main process before spawning workers.
    
    Args:
        owner: Schema owner to search within
        
    Returns:
        List of table names in "OWNER.TABLE_NAME" format
        
    Technical Notes:
        - Uses synchronous connection (no asyncio needed for single query)
        - ALL_TAB_COLS is Oracle's metadata view
        - Filters for non-nested tables (TABLE_NAME IS NOT NULL)
    """
    print(f"\n{'='*70}")
    print(f"STEP 1: Querying metadata for tables with 'insert_dtm' column")
    print(f"Schema Owner: {owner}")
    print(f"{'='*70}\n")
    
    tables = []
    
    try:
        # Create a standard synchronous connection for this one-time query
        connection = oracledb.connect(
            user=DatabaseConfig.USERNAME,
            password=DatabaseConfig.PASSWORD,
            dsn=DatabaseConfig.DSN
        )
        
        cursor = connection.cursor()
        
        # Query to find all tables with insert_dtm column
        query = """
            SELECT DISTINCT 
                owner, 
                table_name
            FROM all_tab_cols
            WHERE owner = :owner
              AND column_name = 'INSERT_DTM'
              AND table_name IS NOT NULL
            ORDER BY owner, table_name
        """
        
        cursor.execute(query, owner=owner.upper())
        
        # Format results as "OWNER.TABLE_NAME"
        for row in cursor:
            table_full_name = f"{row[0]}.{row[1]}"
            tables.append(table_full_name)
            print(f"  Found: {table_full_name}")
        
        cursor.close()
        connection.close()
        
        print(f"\nTotal tables found: {len(tables)}\n")
        
    except oracledb.Error as e:
        print(f"Database error in get_tables_with_insert_dtm: {e}")
        sys.exit(1)
    
    return tables


# =============================================================================
# STEP 2: ASYNC QUERY FUNCTION - Check max insert_dtm for a single table
# =============================================================================

async def check_table_max_date(
    pool: oracledb.AsyncConnectionPool,
    table_name: str,
    process_id: int,
    task_id: int
) -> Tuple[str, Optional[datetime]]:
    """
    Asynchronously query the maximum insert_dtm for a given table.
    
    This function runs within an asyncio event loop in a worker process.
    
    Args:
        pool: Async connection pool for this process
        table_name: Full table name (OWNER.TABLE_NAME)
        process_id: ID of the process running this task
        task_id: ID of this specific async task (1-4)
        
    Returns:
        Tuple of (table_name, max_datetime) or (table_name, None) if empty/error
        
    Technical Notes:
        - Uses async/await for non-blocking I/O
        - Gets connection from pool (automatic management)
        - Handles empty tables gracefully
    """
    print(f"    [Process {process_id} | Task {task_id}] Checking {table_name}...")
    
    try:
        # Acquire async connection from the pool
        async with pool.acquire() as connection:
            async with connection.cursor() as cursor:
                # Query for maximum insert_dtm
                # Note: Using bind variable would be ideal, but table names 
                # can't be bound, so we validate the format instead
                if not table_name.replace('_', '').replace('.', '').isalnum():
                    raise ValueError(f"Invalid table name format: {table_name}")
                
                query = f"SELECT MAX(insert_dtm) FROM {table_name}"
                await cursor.execute(query)
                
                result = await cursor.fetchone()
                max_date = result[0] if result else None
                
                print(f"    [Process {process_id} | Task {task_id}] "
                      f"{table_name} -> {max_date}")
                
                return (table_name, max_date)
                
    except oracledb.Error as e:
        print(f"    [Process {process_id} | Task {task_id}] "
              f"Error querying {table_name}: {e}")
        return (table_name, None)


# =============================================================================
# STEP 3: ASYNC WORKER - Process multiple tables concurrently
# =============================================================================

async def async_worker(
    process_id: int,
    table_queue: Queue,
    results_dict: Dict,
    cutoff_date: datetime
):
    """
    Async worker that processes tables from queue with 4 concurrent queries.
    
    This is the main async function that runs in each worker process.
    It maintains 4 concurrent async tasks querying different tables.
    
    Args:
        process_id: Unique identifier for this process
        table_queue: Multiprocessing queue containing table names to process
        results_dict: Shared dictionary (via Manager) to store results
        cutoff_date: Only store results with max_date >= this date
        
    Technical Notes:
        - Creates its own async connection pool
        - Runs 4 concurrent tasks (asyncio.gather)
        - Filters results based on cutoff_date
        - Must properly close the pool when done
    """
    print(f"\n[Process {process_id}] Starting async worker")
    
    # Create async connection pool for this process
    # Each process gets its own pool to avoid connection sharing issues
    pool = oracledb.create_pool_async(
        user=DatabaseConfig.USERNAME,
        password=DatabaseConfig.PASSWORD,
        dsn=DatabaseConfig.DSN,
        min=DatabaseConfig.POOL_MIN,
        max=DatabaseConfig.POOL_MAX,
        increment=DatabaseConfig.POOL_INCREMENT
    )
    
    await pool.acquire()  # Initialize the pool
    
    try:
        while True:
            # Gather up to 4 tables to process concurrently
            batch = []
            for task_id in range(1, 5):  # Tasks 1-4
                try:
                    # Non-blocking get with timeout
                    table_name = table_queue.get(timeout=0.1)
                    batch.append((table_name, task_id))
                except:
                    # Queue is empty or timeout
                    break
            
            if not batch:
                # No more work to do
                break
            
            print(f"[Process {process_id}] Processing batch of {len(batch)} tables")
            
            # Execute all queries in this batch concurrently
            tasks = [
                check_table_max_date(pool, table_name, process_id, task_id)
                for table_name, task_id in batch
            ]
            
            # Wait for all concurrent queries to complete
            results = await asyncio.gather(*tasks, return_exceptions=True)
            
            # Process results and filter based on cutoff date
            for result in results:
                if isinstance(result, Exception):
                    print(f"[Process {process_id}] Task raised exception: {result}")
                    continue
                
                table_name, max_date = result
                
                # Apply business logic: only keep tables updated within 90 days
                if max_date is not None and max_date >= cutoff_date:
                    results_dict[table_name] = max_date
                    print(f"[Process {process_id}] ✓ Stored result for {table_name}")
                else:
                    reason = "No data" if max_date is None else "Too old"
                    print(f"[Process {process_id}] ✗ Discarded {table_name} ({reason})")
    
    finally:
        # Clean up: close the connection pool
        await pool.close()
        print(f"[Process {process_id}] Shutting down")


# =============================================================================
# STEP 4: PROCESS WRAPPER - Bridge between multiprocessing and asyncio
# =============================================================================

def process_worker(
    process_id: int,
    table_queue: Queue,
    results_dict: Dict,
    cutoff_date: datetime
):
    """
    Wrapper function to run async_worker in a separate process.
    
    This function is the target for multiprocessing.Process.
    It sets up an asyncio event loop and runs the async worker.
    
    Args:
        process_id: Unique identifier for this process
        table_queue: Multiprocessing queue containing table names
        results_dict: Shared dictionary for storing results
        cutoff_date: Date threshold for filtering results
        
    Technical Notes:
        - Each process gets its own event loop (can't share event loops)
        - asyncio.run() creates and cleans up the event loop
        - This bridges the gap between multiprocessing and asyncio
    """
    # Initialize the oracledb in thick mode if needed
    # oracledb.init_oracle_client(lib_dir="/path/to/instantclient")
    
    # Create a new event loop for this process and run the async worker
    asyncio.run(async_worker(process_id, table_queue, results_dict, cutoff_date))


# =============================================================================
# STEP 5: MAIN ORCHESTRATION
# =============================================================================

def main():
    """
    Main orchestration function that coordinates the entire workflow.
    
    Workflow:
        1. Query metadata to find tables with insert_dtm
        2. Populate a queue with table names
        3. Spawn 4 worker processes
        4. Each process runs 4 concurrent async queries
        5. Collect and display results
        
    Technical Notes:
        - Uses Manager for shared dictionary (process-safe)
        - Uses Queue for work distribution (process-safe, FIFO)
        - Waits for all processes to complete before displaying results
    """
    print("\n" + "="*70)
    print("MULTIPROCESSING + ASYNCIO + ORACLEDB DEMONSTRATION")
    print("="*70)
    
    # -------------------------------------------------------------------------
    # STEP 1: Get list of tables to analyze
    # -------------------------------------------------------------------------
    tables = get_tables_with_insert_dtm(DatabaseConfig.SCHEMA_OWNER)
    
    if not tables:
        print("No tables found with 'insert_dtm' column. Exiting.")
        return
    
    # -------------------------------------------------------------------------
    # STEP 2: Set up shared data structures
    # -------------------------------------------------------------------------
    print(f"\n{'='*70}")
    print(f"STEP 2: Setting up multiprocessing infrastructure")
    print(f"{'='*70}\n")
    
    # Manager provides process-safe shared objects
    manager = Manager()
    results_dict = manager.dict()  # Shared dictionary for results
    
    # Queue for distributing work to processes
    table_queue = Queue()
    
    # Populate queue with table names
    for table in tables:
        table_queue.put(table)
    
    print(f"Added {len(tables)} tables to processing queue")
    
    # Calculate cutoff date (90 days ago)
    cutoff_date = datetime.now() - timedelta(days=90)
    print(f"Cutoff date: {cutoff_date}")
    print(f"Tables with max(insert_dtm) < cutoff will be discarded")
    
    # -------------------------------------------------------------------------
    # STEP 3: Spawn worker processes
    # -------------------------------------------------------------------------
    print(f"\n{'='*70}")
    print(f"STEP 3: Spawning 4 worker processes")
    print(f"Each process will run 4 concurrent async queries")
    print(f"{'='*70}\n")
    
    processes = []
    num_processes = 4
    
    for i in range(num_processes):
        process = mp.Process(
            target=process_worker,
            args=(i + 1, table_queue, results_dict, cutoff_date)
        )
        process.start()
        processes.append(process)
        print(f"Started Process {i + 1} (PID: {process.pid})")
    
    # -------------------------------------------------------------------------
    # STEP 4: Wait for all processes to complete
    # -------------------------------------------------------------------------
    print(f"\n{'='*70}")
    print(f"STEP 4: Waiting for workers to complete...")
    print(f"{'='*70}\n")
    
    for i, process in enumerate(processes):
        process.join()  # Wait for process to finish
        print(f"Process {i + 1} completed")
    
    # -------------------------------------------------------------------------
    # STEP 5: Display results
    # -------------------------------------------------------------------------
    print(f"\n{'='*70}")
    print(f"STEP 5: FINAL RESULTS")
    print(f"{'='*70}\n")
    
    if results_dict:
        print(f"Found {len(results_dict)} tables with recent data:\n")
        
        # Sort by date (most recent first)
        sorted_results = sorted(
            results_dict.items(),
            key=lambda x: x[1],
            reverse=True
        )
        
        for table_name, max_date in sorted_results:
            days_ago = (datetime.now() - max_date).days
            print(f"  {table_name:50} | {max_date} ({days_ago} days ago)")
    else:
        print("No tables found with recent data (within 90 days)")
    
    print(f"\n{'='*70}")
    print(f"PROCESSING COMPLETE")
    print(f"{'='*70}\n")


# =============================================================================
# ENTRY POINT
# =============================================================================

if __name__ == "__main__":
    # Required for Windows compatibility with multiprocessing
    mp.freeze_support()
    
    main()
```

---

### Instructor Notes

### Overview
This example demonstrates the integration of three advanced Python concepts for efficient database operations. Use this to teach students when and how to combine parallel processing, concurrent I/O, and database connectivity.

### Key Learning Objectives

#### 1. **Understanding the Architecture**

**The Three-Layer Concurrency Model:**
```
Main Process
    ├── Process 1 (multiprocessing)
    │   ├── Async Task 1 (asyncio)
    │   ├── Async Task 2 (asyncio)
    │   ├── Async Task 3 (asyncio)
    │   └── Async Task 4 (asyncio)
    ├── Process 2 (multiprocessing)
    │   └── [4 async tasks]
    ├── Process 3 (multiprocessing)
    │   └── [4 async tasks]
    └── Process 4 (multiprocessing)
        └── [4 async tasks]
```

**Total Concurrency:** 4 processes × 4 async tasks = 16 simultaneous database queries

**Discussion Points:**
- Why not just use 16 threads? (Answer: Python GIL, true parallelism)
- Why not just use 16 processes? (Answer: Process overhead, memory usage)
- Why not just use 16 async tasks in one process? (Answer: Can't utilize multiple CPU cores)

#### 2. **When to Use Multiprocessing vs AsyncIO**

**Multiprocessing is for:**
- CPU-bound operations
- Bypassing the Global Interpreter Lock (GIL)
- True parallel execution across CPU cores
- Isolating failure domains

**AsyncIO is for:**
- I/O-bound operations (database queries, HTTP requests)
- Concurrent execution within a single thread
- Efficient resource usage (lower memory overhead than threads)
- Waiting on external resources

**In this example:**
- Multiprocessing: Enables parallel processing of table batches across cores
- AsyncIO: Enables concurrent database queries while waiting for I/O

#### 3. **Process-Safe Data Structures**

**Critical Concept:** Normal Python objects cannot be safely shared between processes.

**Manager.dict():**
```python
manager = Manager()
results_dict = manager.dict()  # Process-safe
```
- Provides synchronized access across processes
- Uses proxy objects and inter-process communication
- Slower than normal dict, but necessary for sharing

**Queue:**
```python
table_queue = Queue()  # Process-safe FIFO queue
```
- Thread and process-safe
- Blocks when empty (with timeout option)
- Ideal for work distribution pattern

**Common Student Mistakes:**
- Using regular `dict` or `list` (won't share between processes)
- Forgetting that changes to mutable objects need Manager
- Not considering the performance overhead of IPC (inter-process communication)

#### 4. **AsyncIO Event Loops**

**Key Principle:** Each process needs its own event loop.

**Why:**
```python
## In process_worker():
asyncio.run(async_worker(...))  # Creates NEW event loop
```
- Event loops are not thread/process-safe
- Cannot share an event loop between processes
- Each process is independent

**Teaching Moment:**
Show what happens if students try to share or reuse event loops - RuntimeError!

#### 5. **Database Connection Management**

**Connection Pool Per Process:**
```python
pool = oracledb.create_pool_async(
    min=2, max=4, increment=1
)
```

**Why separate pools?**
- Database connections cannot be shared between processes
- Each process needs its own connection resources
- Pool manages connection reuse efficiently within the process

**Best Practices:**
- Always close pools in `finally` blocks
- Use `async with` for automatic connection/cursor management
- Set appropriate pool sizes (not too large)

**Formula for Total Connections:**
```
Max Connections = num_processes × pool_max
In this example: 4 processes × 4 connections = 16 max connections
```

#### 6. **Error Handling in Concurrent Code**

**Multiple Failure Points:**

1. **Database errors:**
   ```python
   except oracledb.Error as e:
       # Handle gracefully, don't crash the worker
   ```

2. **Async task exceptions:**
   ```python
   results = await asyncio.gather(*tasks, return_exceptions=True)
   if isinstance(result, Exception):
       # Handle exception without stopping other tasks
   ```

3. **Queue timeout:**
   ```python
   table_name = table_queue.get(timeout=0.1)
   # Normal exception when queue is empty
   ```

**Teaching Point:** In concurrent code, one failure shouldn't cascade to others.

#### 7. **Performance Characteristics**

**Speedup Analysis:**

| Approach | Queries/Second | Speedup |
|----------|---------------|---------|
| Sequential | 1× | 1× |
| 4 Processes | ~4× | 4× |
| 4 Async in 1 Process | ~3-4× | 3-4× |
| 4 Processes × 4 Async | ~12-16× | 12-16× |

**Real-world factors:**
- Database server capacity
- Network latency
- Query complexity
- Connection overhead

**Discussion:** Diminishing returns at scale - adding more concurrency doesn't linearly increase speed.

#### 8. **Common Pitfalls and Solutions**

**Pitfall 1: Forgetting `if __name__ == "__main__"`:**
```python
if __name__ == "__main__":
    main()
```
- Required on Windows for multiprocessing
- Prevents infinite process spawning

**Pitfall 2: Not closing resources:**
```python
finally:
    await pool.close()  # Always clean up
```

**Pitfall 3: SQL Injection with dynamic table names:**
```python
## Validate table name format
if not table_name.replace('_', '').replace('.', '').isalnum():
    raise ValueError(f"Invalid table name")
```
- Cannot use bind variables for table names
- Must validate input format

**Pitfall 4: Shared state assumptions:**
- Processes don't share memory
- Changes to regular variables won't be visible
- Must use Manager objects

#### 9. **Scaling Considerations**

**Tuning Parameters:**

```python
num_processes = 4        # Based on CPU cores
async_tasks = 4          # Based on I/O wait time
pool_max = 4            # Based on database capacity
```

**How to tune:**
1. CPU-bound? Increase processes (up to CPU count)
2. I/O-bound? Increase async tasks
3. Database limits? Reduce pool size or processes
4. Memory constraints? Reduce processes

**Monitoring:**
- Watch database connection count
- Monitor CPU utilization
- Track query response times
- Measure overall throughput

#### 10. **Extensions and Variations**

**Challenge Students to Modify:**

1. **Add retry logic:**
   ```python
   for attempt in range(3):
       try:
           await cursor.execute(query)
           break
       except oracledb.Error:
           await asyncio.sleep(1)
   ```

2. **Add progress tracking:**
   ```python
   progress_counter = manager.Value('i', 0)  # Shared integer
   ```

3. **Implement graceful shutdown:**
   ```python
   signal.signal(signal.SIGINT, shutdown_handler)
   ```

4. **Add result validation:**
   ```python
   if max_date > datetime.now():
       # Future date - data error!
   ```

5. **Export results to file:**
   ```python
   import csv
   # Write results_dict to CSV
   ```

### Demonstration Flow

#### Part 1: Setup (5 minutes)
1. Explain the business problem
2. Show the architecture diagram
3. Discuss why we need both multiprocessing AND asyncio

#### Part 2: Code Walkthrough (20 minutes)
1. **Step 1:** Metadata query (synchronous, simple)
2. **Step 2:** Async query function (show async/await)
3. **Step 3:** Async worker (show concurrent execution)
4. **Step 4:** Process wrapper (bridge concept)
5. **Step 5:** Main orchestration (putting it together)

#### Part 3: Execution (10 minutes)
1. Run with small dataset
2. Show console output highlighting:
   - Process IDs
   - Concurrent execution
   - Results filtering
3. Discuss observed behavior

#### Part 4: Experiments (15 minutes)
1. **Experiment 1:** Change to 2 processes - observe timing
2. **Experiment 2:** Change to 8 async tasks - observe connections
3. **Experiment 3:** Introduce a slow query - show impact on batch
4. **Experiment 4:** Remove async (just multiprocessing) - compare performance

#### Part 5: Q&A and Discussion (10 minutes)

### Assessment Questions

**Conceptual:**
1. What would happen if we used threading instead of multiprocessing?
2. Why do we need `Manager.dict()` instead of a regular dictionary?
3. What is the maximum number of database connections this code could use?

**Practical:**
1. Modify the code to use 3 processes with 5 async tasks each
2. Add error handling to retry failed queries once
3. Change the filter to only include tables updated in the last 30 days

**Design:**
1. How would you modify this for 1000+ tables?
2. What if the database has connection limits?
3. How would you add real-time progress reporting?

### Additional Resources

**Documentation:**
- Python multiprocessing: https://docs.python.org/3/library/multiprocessing.html
- Python asyncio: https://docs.python.org/3/library/asyncio.html
- python-oracledb: https://python-oracledb.readthedocs.io/

**Related Topics:**
- Global Interpreter Lock (GIL)
- Process vs Thread vs Async
- Database connection pooling
- Synchronization primitives

### Common Student Questions

**Q: "Why not just use threads?"**
A: Python's GIL prevents true parallel execution in threads. For CPU-bound work or true parallelism, processes are necessary.

**Q: "Isn't this overkill for database queries?"**
A: For a few queries, yes. But for hundreds or thousands of tables, this pattern provides significant speedup.

**Q: "What if I have 100 processes?"**
A: Diminishing returns! Context switching overhead, memory usage, and database connection limits become bottlenecks.

**Q: "Can I use this pattern with other databases?"**
A: Absolutely! The pattern works with any async database library (asyncpg for PostgreSQL, aiomysql for MySQL, etc.).

**Q: "What about error handling?"**
A: In production, you'd want more robust error handling, logging, and potentially a dead-letter queue for failed tables.

This example balances real-world utility with educational value. Adjust the complexity based on your students' experience level!


## DB multi with async 2
(gk4)
Below is a complete, self-contained Python code example that demonstrates the use of multiprocessing and asyncio in conjunction with the `oracledb` library (the official Oracle Database driver for Python). This code is designed as a teaching example, so I've prioritized clarity with extensive comments, docstrings, and structured code. It assumes you have the `oracledb` library installed (e.g., via `pip install oracledb`). Note that this code uses placeholders for database connection details (e.g., DSN, username, password)—replace them with your actual Oracle Database credentials.

The code performs the following:
- Connects to an Oracle Database and queries the `ALL_TAB_COLS` system view to find all tables owned by a specified owner that contain a column named `INSERT_DTM` of type DATE.
- Stores qualified table names (in "owner.table_name" format) in a multiprocessing queue.
- Spawns 4 worker processes.
- Each worker process uses asyncio to concurrently query up to 4 tables at a time (pulling from the queue), fetching the maximum `INSERT_DTM` value from each.
- For each table, if the max `INSERT_DTM` is None or more than 90 days in the past, the result is discarded. Otherwise, it's stored in a shared dictionary (accessible from the main process).
- The main process waits for all workers to finish and prints the results.

This example highlights:
- Multiprocessing for parallelism across CPU cores.
- Asyncio for concurrency within each process (e.g., non-blocking I/O for database queries).
- Safe sharing of data between processes using `multiprocessing.Manager` and `Queue`.

```python
import multiprocessing
import asyncio
import oracledb
from datetime import datetime, timedelta
from typing import List, Optional

# Database connection placeholders (replace with your actual details)
DB_DSN = "your_dsn_here"  # e.g., "localhost/orclpdb"
DB_USERNAME = "your_username"
DB_PASSWORD = "your_password"
TARGET_OWNER = "your_target_owner"  # e.g., "HR" - the schema owner to filter tables for

def get_tables_with_insert_dtm(conn: oracledb.Connection, owner: str) -> List[str]:
    """
    Query ALL_TAB_COLS to find all tables owned by the given owner that have a DATE column named 'INSERT_DTM'.
    
    Args:
        conn: Synchronous Oracle DB connection.
        owner: The schema owner to filter for.
    
    Returns:
        List of qualified table names in "owner.table_name" format.
    """
    cursor = conn.cursor()
    query = """
    SELECT DISTINCT OWNER || '.' || TABLE_NAME AS QUALIFIED_TABLE
    FROM ALL_TAB_COLS
    WHERE OWNER = :owner
      AND COLUMN_NAME = 'INSERT_DTM'
      AND DATA_TYPE = 'DATE'
    ORDER BY TABLE_NAME
    """
    cursor.execute(query, owner=owner.upper())
    tables = [row[0] for row in cursor.fetchall()]
    cursor.close()
    return tables

async def fetch_max_insert_dtm(async_conn: oracledb.AsyncConnection, table: str) -> Optional[datetime]:
    """
    Asynchronously query the maximum INSERT_DTM from the given table.
    
    Args:
        async_conn: Asynchronous Oracle DB connection.
        table: Qualified table name (e.g., "OWNER.TABLE_NAME").
    
    Returns:
        The maximum INSERT_DTM as a datetime, or None if no rows or error.
    """
    async with async_conn.cursor() as cursor:
        try:
            await cursor.execute(f"SELECT MAX(INSERT_DTM) FROM {table}")
            result = await cursor.fetchone()
            return result[0] if result and result[0] else None
        except oracledb.Error as e:
            print(f"Error querying {table}: {e}")
            return None

async def process_tables_batch(async_conn: oracledb.AsyncConnection, tables: List[str], shared_dict: dict, cutoff_date: datetime):
    """
    Process a batch of tables asynchronously using asyncio.gather.
    
    Args:
        async_conn: Asynchronous Oracle DB connection.
        tables: List of up to 4 qualified table names.
        shared_dict: Shared dictionary to store results.
        cutoff_date: Date 90 days ago for filtering.
    """
    # Create a list of coroutines for concurrent execution
    tasks = [fetch_max_insert_dtm(async_conn, table) for table in tables]
    results = await asyncio.gather(*tasks, return_exceptions=True)
    
    for table, max_dtm in zip(tables, results):
        if isinstance(max_dtm, Exception):
            print(f"Exception processing {table}: {max_dtm}")
            continue
        if max_dtm is None or max_dtm < cutoff_date:
            # Discard if None or older than 90 days
            continue
        # Store in shared dict (thread/process-safe via Manager)
        shared_dict[table] = max_dtm

def worker(queue: multiprocessing.Queue, shared_dict: dict):
    """
    Worker function for each process. Uses asyncio to process tables in batches of 4 concurrently.
    
    Args:
        queue: Multiprocessing queue containing table names.
        shared_dict: Shared dictionary for storing qualified results.
    """
    # Each worker creates its own async connection
    async_conn = oracledb.connect_async(
        user=DB_USERNAME,
        password=DB_PASSWORD,
        dsn=DB_DSN
    )
    
    # Calculate cutoff date (90 days ago)
    cutoff_date = datetime.now() - timedelta(days=90)
    
    loop = asyncio.new_event_loop()
    asyncio.set_event_loop(loop)
    
    while not queue.empty():
        # Gather up to 4 tables for concurrent processing
        batch = []
        for _ in range(4):
            try:
                table = queue.get_nowait()
                batch.append(table)
            except multiprocessing.queues.Empty:
                break
        
        if batch:
            # Run the async batch processing
            loop.run_until_complete(process_tables_batch(async_conn, batch, shared_dict, cutoff_date))
    
    # Close the async connection
    loop.run_until_complete(async_conn.close())
    loop.close()

def main():
    """
    Main function: Set up queue, shared dict, query tables, spawn workers, and collect results.
    """
    # Step 1: Synchronous connection for initial query
    with oracledb.connect(user=DB_USERNAME, password=DB_PASSWORD, dsn=DB_DSN) as conn:
        tables = get_tables_with_insert_dtm(conn, TARGET_OWNER)
        print(f"Found {len(tables)} tables with INSERT_DTM column.")
    
    # Step 2: Set up multiprocessing components
    manager = multiprocessing.Manager()
    shared_dict = manager.dict()  # Shared dictionary for results
    queue = multiprocessing.Queue()
    
    # Populate the queue with table names
    for table in tables:
        queue.put(table)
    
    # Step 3: Spawn 4 worker processes
    processes = []
    for _ in range(4):
        p = multiprocessing.Process(target=worker, args=(queue, shared_dict))
        p.start()
        processes.append(p)
    
    # Step 4: Wait for all processes to finish
    for p in processes:
        p.join()
    
    # Step 5: Print results from shared dict
    print("\nTables with max INSERT_DTM within the last 90 days:")
    for table, max_dtm in shared_dict.items():
        print(f"{table}: {max_dtm}")

if __name__ == "__main__":
    main()
```

### Instructor Notes

These notes are designed to help an instructor present and explain the code during a lesson or workshop. They include key teaching points, potential discussion topics, common pitfalls, and extension ideas. Structure your presentation around the code's flow: setup, multiprocessing, asyncio integration, and results handling.

#### 1. **Introduction and Prerequisites (5-10 minutes)**
   - **Objective**: Explain the purpose of the code as a real-world example of combining multiprocessing (for CPU-bound parallelism) with asyncio (for I/O-bound concurrency) in database operations.
   - **Key Concepts to Cover**:
     - **Multiprocessing**: Python's `multiprocessing` module allows spawning OS-level processes to bypass the Global Interpreter Lock (GIL), ideal for parallel tasks.
     - **Asyncio**: Python's asynchronous I/O framework for handling concurrent operations (e.g., database queries) without blocking.
     - **oracledb**: Oracle's official Python driver; supports both synchronous and asynchronous modes. Emphasize that async mode is crucial for non-blocking queries.
     - **Why Combine Them?**: Multiprocessing handles multiple workers; asyncio allows each worker to juggle multiple queries efficiently (e.g., waiting on DB responses).
   - **Prerequisites for Students**:
     - Basic Python knowledge (functions, loops, imports).
     - Familiarity with databases (SQL queries).
     - Install `oracledb` and have access to an Oracle DB (use a free Oracle Autonomous Database for demos).
     - Warn: This code assumes Oracle DB access; test connections first.
   - **Discussion**: Ask students why parallelism (multiprocessing) and concurrency (asyncio) are useful for DB tasks. (Answer: DB queries are I/O-bound; multiple processes scale across cores.)

#### 2. **Code Walkthrough: Main Components (15-20 minutes)**
   - **Step 1: Initial Query (get_tables_with_insert_dtm)**:
     - Highlight the synchronous connection (`oracledb.connect`) for simplicity in the main process.
     - Explain the SQL query: Uses `ALL_TAB_COLS` (a system view) to metadata-scan tables. Discuss why metadata queries are efficient for filtering.
     - Teaching Point: Stress data types (e.g., `DATA_TYPE = 'DATE'`) to avoid mismatches.
   - **Step 2: Setting Up Multiprocessing (Queue and Manager)**:
     - `multiprocessing.Queue`: FIFO structure for task distribution; thread/process-safe.
     - `multiprocessing.Manager().dict()`: Creates a shared dictionary managed by a server process; safe for concurrent writes.
     - Pitfall: Explain why we can't use a regular dict (race conditions in multiprocessing).
   - **Step 3: Worker Function and Asyncio Integration**:
     - Each worker creates its own `oracledb.connect_async`—connections aren't shareable across processes.
     - `asyncio.new_event_loop()`: Needed because each process has its own event loop.
     - Batching: Pulls up to 4 tables, creates coroutines, and uses `asyncio.gather` for concurrent execution.
     - `fetch_max_insert_dtm`: Async function; uses `async with` for cursor management.
     - Filtering: Compares dates using `datetime` and `timedelta`; discard logic prevents storing irrelevant data.
     - Teaching Point: Demo how `gather` handles exceptions (`return_exceptions=True`) to avoid crashing the batch.
   - **Step 4: Main Function Flow**:
     - Spawns processes with `Process(target=worker, args=...)`.
     - Joins processes to ensure completion.
     - Prints from shared dict—show how data flows back to main.
   - **Error Handling**: Note basic try-except in async queries; discuss adding more robust logging.

#### 3. **Running and Demonstrating the Code (10-15 minutes)**
   - **Demo Setup**: Run the code with a sample DB. Pre-populate tables with `INSERT_DTM` columns and varying dates to show filtering.
   - **Expected Output**: List of tables and their max dates (only those within 90 days).
   - **Performance Discussion**: Time the code with/without asyncio (e.g., sequential queries in workers) to show speedup. Explain: Asyncio shines when queries have latency (e.g., remote DB).
   - **Common Pitfalls and Debugging**:
     - Connection errors: Invalid DSN/credentials—check with a simple sync query first.
     - Queue empty checks: Use `get_nowait()` to avoid blocking.
     - Date handling: Timezones can bite; use `datetime.now(tz=... )` if needed.
     - GIL Note: Asyncio doesn't bypass GIL, but combined with multiprocessing, it does for parallelism.
     - Windows vs. Unix: Multiprocessing behaves differently; test on target OS.

#### 4. **Advanced Topics and Extensions (10 minutes)**
   - **Scalability**: Discuss tuning (e.g., more processes based on CPU cores via `multiprocessing.cpu_count()`).
   - **Error Resilience**: Add retries in async functions using `asyncio.wait_for`.
   - **Alternatives**: Compare with `concurrent.futures` or threading (but explain why multiprocessing + asyncio fits DB workloads).
   - **Exercises for Students**:
     - Modify to handle non-DATE columns (e.g., TIMESTAMP).
     - Add logging to track per-process progress.
     - Extend to write results to a file instead of printing.
     - Challenge: Make the batch size configurable.
   - **Ethical/Practical Notes**: Remind that querying system views like `ALL_TAB_COLS` requires privileges; in production, use connection pools (oracledb supports async pools).

#### 5. **Wrap-Up and Q&A (5 minutes)**
   - **Key Takeaways**: This code teaches hybrid parallelism/concurrency, safe data sharing, and async DB interactions.
   - **Resources**: Link to oracledb docs (https://python-oracledb.readthedocs.io/), asyncio tutorial, and multiprocessing guide.
   - Encourage questions: "How would you adapt this for PostgreSQL?" or "What if tables are huge?"

This structure keeps the presentation engaging and under 60 minutes, with room for interactivity.

## DB multi with async 3
(gpt5h)
Below is a fully worked Python example that combines multiprocessing and asyncio with the oracledb driver. It:

- Finds all tables for a given owner that have a date/timestamp column named insert_dtm (via ALL_TAB_COLS).
- Pushes owner.table values into a multiprocessing queue.
- Spawns 4 processes; each process uses asyncio to run 4 concurrent queries against a per-process connection pool to fetch MAX(insert_dtm).
- Discards results where MAX(insert_dtm) is NULL or older than 90 days; otherwise stores them in a shared dictionary.
- Is designed as a teaching example with extensive comments.

You can adapt DSN/user/password and owner as needed.

```python
"""
Example: Multiprocessing + asyncio + oracledb

What this script does:
1) Queries ALL_TAB_COLS to discover all tables for a given OWNER that have a
   date/timestamp column named 'insert_dtm'.
2) Enqueues fully qualified table names OWNER.TABLE into a multiprocessing queue.
3) Spawns N_PROCESSES worker processes. Each process:
   - creates its own Oracle connection pool
   - runs an asyncio event loop
   - starts CONCURRENCY_PER_PROCESS consumer tasks (asyncio tasks)
   - concurrently pulls owner.table items via a local async queue
   - executes SELECT MAX(insert_dtm) for each table (using a threadpool to avoid
     blocking the event loop while using the synchronous oracledb API)
   - if MAX(insert_dtm) is not NULL and within 90 days, stores it in a shared dict
4) Prints consolidated results.

Notes:
- This example uses asyncio.to_thread / run_in_executor to make synchronous
  oracledb calls run concurrently without blocking the event loop.
- Each process has its own connection pool; connections are not shared across processes.
- Works with python-oracledb (thin mode) without Oracle Client; install with: pip install oracledb
"""

import asyncio
import logging
import multiprocessing as mp
import os
import threading
from concurrent.futures import ThreadPoolExecutor
from dataclasses import dataclass
from datetime import datetime, timedelta
from typing import List, Tuple

import oracledb  # pip install oracledb


## --------------- Configurable knobs ---------------

N_PROCESSES = 4                  # Number of worker processes
CONCURRENCY_PER_PROCESS = 4      # Number of concurrent queries per process (async tasks)
AGE_LIMIT_DAYS = 90              # Discard results older than this many days

## Set DB connection details via env vars for convenience
## Example:
##   export DB_USER=hr
##   export DB_PASSWORD=hr
##   export DB_DSN=localhost:1521/freepdb1
DB_USER = os.getenv("DB_USER", "hr")
DB_PASSWORD = os.getenv("DB_PASSWORD", "hr")
DB_DSN = os.getenv("DB_DSN", "localhost:1521/freepdb1")

## Owner whose tables we want to scan
TARGET_OWNER = os.getenv("DB_OWNER", "HR")


## --------------- Utility / helpers ---------------

@dataclass
class DbConfig:
    user: str
    password: str
    dsn: str


def setup_logging(proc_name: str = "main") -> None:
    """Set up basic logging format for clarity."""
    logging.basicConfig(
        level=logging.INFO,
        format=f"[%(asctime)s] [{proc_name}] %(levelname)s: %(message)s",
        datefmt="%H:%M:%S",
    )


def quote_ident(name: str) -> str:
    """
    Safely quote an Oracle identifier.
    This version assumes names do not contain quotes. Wrap in double quotes to
    avoid accidental reserved word clashes. It preserves case in the query.
    """
    if '"' in name:
        raise ValueError("Identifier contains a double-quote which is unsafe to quote directly.")
    return f'"{name}"'


def discover_tables_with_insert_dtm(db: DbConfig, owner: str) -> List[Tuple[str, str]]:
    """
    Query ALL_TAB_COLS to find (OWNER, TABLE_NAME) that have a column named 'insert_dtm'
    with a DATE/TIMESTAMP type. Owner match is exact (case-insensitive).
    """
    owner = owner.upper()
    sql = """
        SELECT owner, table_name
        FROM all_tab_cols
        WHERE owner = :owner
          AND UPPER(column_name) = 'INSERT_DTM'
          AND data_type IN ('DATE', 'TIMESTAMP', 'TIMESTAMP WITH TIME ZONE', 'TIMESTAMP WITH LOCAL TIME ZONE')
        GROUP BY owner, table_name
        ORDER BY owner, table_name
    """

    rows: List[Tuple[str, str]] = []
    conn = oracledb.connect(user=db.user, password=db.password, dsn=db.dsn)
    try:
        with conn.cursor() as cur:
            cur.execute(sql, owner=owner)
            rows = [(r[0], r[1]) for r in cur]
    finally:
        conn.close()

    return rows


def build_fqn(owner: str, table_name: str) -> str:
    """
    Build a fully qualified name "OWNER"."TABLE_NAME"
    Quoting avoids accidental conflicts with reserved words and ensures correctness if
    identifiers contain special characters (except double-quotes).
    """
    return f"{quote_ident(owner)}.{quote_ident(table_name)}"


def get_max_insert_dtm(pool: "oracledb.Pool", table_fqn: str):
    """
    Synchronous database function: return max insert_dtm from a specific table.
    Executed in a threadpool via asyncio.to_thread/run_in_executor.
    Returns datetime or None.
    """
    sql = f"SELECT MAX(insert_dtm) FROM {table_fqn}"
    conn = pool.acquire()  # acquisition is thread-safe
    try:
        with conn.cursor() as cur:
            cur.execute(sql)
            row = cur.fetchone()
            return row[0] if row else None
    finally:
        pool.release(conn)


## --------------- Worker process entry ---------------

def feeder_thread(mp_queue: "mp.Queue[str | None]", local_async_queue: "asyncio.Queue[str | None]",
                  loop: asyncio.AbstractEventLoop, per_process_concurrency: int):
    """
    Runs in a background thread inside each worker process.
    - Pulls items from the cross-process mp_queue (blocking)
    - Pushes them into a per-process asyncio.Queue so that asyncio tasks can await items
    - When a sentinel (None) is seen, puts (None) into the local queue 'per_process_concurrency' times
      so each consumer task exits cleanly, then returns.
    """
    while True:
        item = mp_queue.get()  # blocking, cross-process
        if item is None:
            # Propagate termination to all consumer tasks in this process
            for _ in range(per_process_concurrency):
                asyncio.run_coroutine_threadsafe(local_async_queue.put(None), loop)
            break
        else:
            asyncio.run_coroutine_threadsafe(local_async_queue.put(item), loop)


async def consumer_task(
    worker_id: int,
    local_q: "asyncio.Queue[str | None]",
    results: "dict",
    pool: "oracledb.Pool",
    age_limit_days: int,
    executor: ThreadPoolExecutor,
):
    """
    A single asyncio consumer task:
    - Pulls table FQNs from the local async queue
    - Executes SELECT MAX(insert_dtm) in a thread to avoid blocking the event loop
    - Applies the filter: keep only rows where max insert_dtm is not None and within age limit
    - Stores acceptable results into the shared Manager dict
    """
    threshold = datetime.now() - timedelta(days=age_limit_days)

    while True:
        table_fqn = await local_q.get()
        if table_fqn is None:
            break  # sentinel: no more work

        try:
            # Run blocking DB call in a thread
            max_dtm = await asyncio.get_running_loop().run_in_executor(
                executor, get_max_insert_dtm, pool, table_fqn
            )

            # Filter by age threshold
            if max_dtm is not None and max_dtm >= threshold:
                results[table_fqn] = max_dtm
                logging.info(f"[worker-{worker_id}] kept: {table_fqn} -> {max_dtm}")
            else:
                logging.info(f"[worker-{worker_id}] discarded: {table_fqn} -> {max_dtm}")

        except Exception as ex:
            logging.warning(f"[worker-{worker_id}] error querying {table_fqn}: {ex}")


def worker_process(
    proc_index: int,
    mp_queue: "mp.Queue[str | None]",
    results: "dict",
    db: DbConfig,
    per_process_concurrency: int,
    age_limit_days: int,
):
    """
    Entrypoint for each forked/spawned worker process.
    - Configures logging
    - Creates an oracledb pool (per-process)
    - Spins up an asyncio loop with:
      - one background 'feeder' thread bridging mp.Queue -> asyncio.Queue
      - N consumer tasks that perform DB work concurrently
    """
    setup_logging(proc_name=f"proc-{proc_index}")

    # Build a per-process connection pool sized for our concurrency
    pool = oracledb.create_pool(
        user=db.user,
        password=db.password,
        dsn=db.dsn,
        min=1,
        max=per_process_concurrency,
        increment=1,
    )

    async def run():
        loop = asyncio.get_running_loop()
        local_q: asyncio.Queue[str | None] = asyncio.Queue()

        # Background feeder thread pulls from cross-process queue and pushes into local async queue
        feeder = threading.Thread(
            target=feeder_thread,
            args=(mp_queue, local_q, loop, per_process_concurrency),
            daemon=True,
        )
        feeder.start()

        # Use a small thread pool for the blocking DB calls to bound concurrency
        with ThreadPoolExecutor(max_workers=per_process_concurrency) as executor:
            tasks = [
                asyncio.create_task(
                    consumer_task(
                        worker_id=(proc_index * 100 + i),
                        local_q=local_q,
                        results=results,
                        pool=pool,
                        age_limit_days=age_limit_days,
                        executor=executor,
                    )
                )
                for i in range(per_process_concurrency)
            ]

            await asyncio.gather(*tasks)

        feeder.join(timeout=5)

    try:
        asyncio.run(run())
    finally:
        try:
            pool.close()
        except Exception:
            pass


## --------------- Main script ---------------

def main():
    setup_logging("main")

    db = DbConfig(user=DB_USER, password=DB_PASSWORD, dsn=DB_DSN)
    owner = TARGET_OWNER.upper()

    logging.info(f"Discovering tables for owner {owner} that have an 'insert_dtm' column...")
    rows = discover_tables_with_insert_dtm(db, owner)

    if not rows:
        logging.info("No matching tables found. Exiting.")
        return

    tables = [build_fqn(owner=r[0], table_name=r[1]) for r in rows]
    logging.info(f"Discovered {len(tables)} tables.")

    # Shared structures across processes
    manager = mp.Manager()
    results = manager.dict()  # table_fqn -> datetime
    job_queue: mp.Queue[str | None] = mp.Queue()

    # Enqueue work
    for fqn in tables:
        job_queue.put(fqn)

    # Add sentinel None for each process so each worker knows when to exit
    for _ in range(N_PROCESSES):
        job_queue.put(None)

    # Spawn worker processes
    logging.info(f"Starting {N_PROCESSES} worker processes...")
    procs = []
    for i in range(N_PROCESSES):
        p = mp.Process(
            target=worker_process,
            args=(i, job_queue, results, db, CONCURRENCY_PER_PROCESS, AGE_LIMIT_DAYS),
        )
        p.start()
        procs.append(p)

    # Wait for workers to finish
    for p in procs:
        p.join()

    # Gather and print results
    logging.info("All workers finished.")
    final = dict(results)  # convert proxy to plain dict

    logging.info("Tables with recent insert_dtm (within 90 days):")
    for fqn, dtm in sorted(final.items()):
        print(f"{fqn}: {dtm}")

    logging.info(f"Kept {len(final)} tables out of {len(tables)} discovered.")


if __name__ == "__main__":
    # For cross-platform safety with multiprocessing + oracledb
    mp.set_start_method("spawn", force=True)
    main()
```

### Instructor notes

- How it’s split up
  - Discovery phase (main process): One straightforward connection queries ALL_TAB_COLS for candidate tables. This is intentionally single-threaded for clarity.
  - Work distribution: The main process fills a multiprocessing.Queue with "OWNER"."TABLE" strings. It also pushes one sentinel (None) per worker process.
  - Workers (processes): Each process creates its own oracledb connection pool sized to its concurrency level. It runs an asyncio event loop and creates multiple consumer tasks.
  - Async + threads: The script uses asyncio to schedule multiple consumer tasks in each process. Each task uses a small thread pool (ThreadPoolExecutor) to run synchronous oracledb calls concurrently without blocking the event loop.
  - Result sharing: Workers write acceptable results to a shared Manager().dict. The main process reads it at the end.

- Why multiprocessing and asyncio together?
  - Multiprocessing gives process-level isolation. Database connections and pools are often not safe to share across processes via fork. Creating pools per-process avoids state sharing issues and GIL limitations are irrelevant because DB I/O releases the GIL only partly and isolation is desirable.
  - Asyncio gives per-process scheduling of many I/O-bound operations. We still call a synchronous DB driver from threads via asyncio’s run_in_executor/to_thread so tasks don’t block the event loop.

- Why a per-process feeder thread?
  - mp.Queue.get() is blocking and not awaitable. We bridge it into an asyncio.Queue by running a tiny “feeder” thread that pulls from the multiprocessing queue and pushes into the local asyncio queue in a thread-safe way (using asyncio.run_coroutine_threadsafe).
  - Once the feeder sees the sentinel (None), it posts None into the local queue once per consumer task, ensuring each task shuts down cleanly without race conditions.

- Sentinel pattern details
  - The main process enqueues exactly N_PROCESSES sentinel values.
  - Each worker process will encounter exactly one sentinel eventually (no matter how many consumer tasks it runs internally). When seen, it posts CONCURRENCY_PER_PROCESS local sentinels for its own consumers and stops reading from the mp.Queue.
  - This guarantees graceful shutdown even with multiple consumers per process.

- Connection pool sizing
  - Per-process pool max equals per-process concurrency. That bounds the maximum concurrent DB sessions per process to the number of consumer tasks (which is easy to reason about).
  - You can oversubscribe tasks relative to pool size to let tasks queue on connections; for teaching clarity we keep them equal.

- Safety of dynamic SQL
  - We embed table names directly into the SQL because Oracle doesn’t allow binding identifiers. To reduce risk, table names come from the data dictionary and we double-quote them to avoid accidental reserved word conflicts. The quote_ident helper also rejects identifiers containing double quotes.
  - If you allow user-supplied identifiers, sanitize rigorously.

- Date handling
  - Oracle DATE and TIMESTAMP map to Python datetime.datetime. We compare to a Python threshold datetime (now - 90 days). Time zone considerations are ignored for simplicity; if insert_dtm is a TIMESTAMP WITH TIME ZONE, comparisons will still work with Python datetimes. In production, be explicit about time zones.

- oracledb async alternatives
  - python-oracledb has evolving async capabilities. This example sticks to the widely used synchronous API and uses threads to integrate with asyncio. If you adopt oracledb’s native async APIs in the future, you can remove the run_in_executor/to_thread usage and call the async methods directly.

- Performance tuning tips
  - Increase CONCURRENCY_PER_PROCESS if your DB can handle more parallel queries and your network latency is high.
  - Increase N_PROCESSES sparingly; each process creates its own pool and sessions.
  - Consider using a single process with higher asyncio concurrency if you don’t need process isolation.
  - Set appropriate session parameters (e.g., arraysize, prefetchrows) for larger queries; this demo uses a single-row aggregate, so defaults are fine.

- Error handling and robustness
  - Errors while querying a table are logged and the table is skipped. You might add retries for transient errors or permission issues.
  - If a process crashes, the main process will still block on join; add timeouts or a watchdog for production.

- Platform considerations
  - mp.set_start_method("spawn") ensures safe startup on macOS/Windows and avoids forking issues with open sockets/handles.
  - Always guard process entry with if __name__ == "__main__": when using multiprocessing on Windows.

- How to demo in class
  - Step 1: Show discovery SQL and print the list of tables found for a well-known schema (e.g., HR).
  - Step 2: Illustrate the queue with a handful of fake items.
  - Step 3: Start one worker process with concurrency=1; show sequential behavior and logs.
  - Step 4: Increase concurrency to 4 within one process; show interleaved logs from consumer tasks.
  - Step 5: Increase N_PROCESSES to 4; point out per-process log prefixes and independent pools.
  - Step 6: Temporarily make AGE_LIMIT_DAYS very large to keep all results, then revert to 90 and show filtering effect.

- What students should notice
  - The interplay of mp.Queue (process-safe) and asyncio.Queue (task-safe) via a feeder.
  - Why blocking I/O needs to run in threads when using asyncio with a sync driver.
  - How small, bounded thread pools within each process give predictable concurrency.
  - How shared Manager dicts can be updated safely from multiple processes.

## DB multi with async 4
(deep3.2-withthink)
```python
"""
Example: Parallel Database Query Processing with multiprocessing and asyncio

This example demonstrates how to combine multiprocessing and asyncio
to efficiently query multiple database tables in parallel.
"""

import asyncio
import multiprocessing as mp
from multiprocessing import Queue, Manager
from datetime import datetime, timedelta
import oracledb
from typing import Dict, Optional, List, Tuple
import logging

## Configure logging for better visibility
logging.basicConfig(level=logging.INFO, format='%(processName)s - %(message)s')
logger = logging.getLogger(__name__)

class DatabaseConfig:
    """Database configuration container"""
    def __init__(self, username: str, password: str, dsn: str):
        self.username = username
        self.password = password
        self.dsn = dsn

class TableProcessor:
    """
    Main controller class that coordinates multiprocessing and async operations
    """
    
    def __init__(self, db_config: DatabaseConfig, target_owner: str):
        self.db_config = db_config
        self.target_owner = target_owner
        self.table_queue = Queue()
        self.result_dict = Manager().dict()
        self.processes = []
        
    def discover_tables_with_date_column(self) -> None:
        """
        Query all_tab_cols to find tables belonging to target_owner 
        that have a column named 'insert_dtm'
        """
        try:
            # Synchronous connection for initial discovery
            with oracledb.connect(
                user=self.db_config.username,
                password=self.db_config.password,
                dsn=self.db_config.dsn
            ) as conn:
                with conn.cursor() as cursor:
                    query = """
                    SELECT owner, table_name 
                    FROM all_tab_cols 
                    WHERE owner = :owner 
                    AND column_name = 'INSERT_DTM'
                    """
                    cursor.execute(query, owner=self.target_owner.upper())
                    
                    tables_found = 0
                    for owner, table_name in cursor:
                        qualified_name = f"{owner}.{table_name}"
                        self.table_queue.put(qualified_name)
                        tables_found += 1
                        logger.info(f"Discovered table: {qualified_name}")
                    
                    logger.info(f"Total tables found: {tables_found}")
                    
        except oracledb.Error as e:
            logger.error(f"Error discovering tables: {e}")
            raise
        
        # Add sentinel values to signal processes to stop
        for _ in range(4):  # One for each process
            self.table_queue.put(None)
    
    def start_processing(self, num_processes: int = 4) -> None:
        """Start the multiprocessing workers"""
        logger.info(f"Starting {num_processes} worker processes")
        
        for i in range(num_processes):
            process = mp.Process(
                target=worker_process,
                args=(self.table_queue, self.result_dict, self.db_config),
                name=f"Worker-{i+1}"
            )
            self.processes.append(process)
            process.start()
    
    def wait_for_completion(self) -> None:
        """Wait for all worker processes to complete"""
        for process in self.processes:
            process.join()
        logger.info("All worker processes completed")
    
    def get_results(self) -> Dict[str, datetime]:
        """Retrieve the final results from shared dictionary"""
        return dict(self.result_dict)


async def process_single_table(pool: oracledb.AsyncConnectionPool, table_name: str) -> Optional[Tuple[str, datetime]]:
    """
    Async function to process a single table and return max insert_dtm
    
    Args:
        pool: Async connection pool
        table_name: Fully qualified table name to query
        
    Returns:
        Tuple of (table_name, max_date) or None if filtered out
    """
    try:
        async with pool.acquire() as connection:
            async with connection.cursor() as cursor:
                # Query for the maximum insert_dtm value
                query = f"SELECT MAX(insert_dtm) FROM {table_name}"
                await cursor.execute(query)
                result = await cursor.fetchone()
                
                max_date = result[0] if result else None
                
                # Filter criteria: discard None or dates older than 90 days
                if max_date is None:
                    logger.debug(f"Table {table_name}: No dates found")
                    return None
                
                ninety_days_ago = datetime.now() - timedelta(days=90)
                if max_date < ninety_days_ago:
                    logger.debug(f"Table {table_name}: Max date {max_date} is older than 90 days")
                    return None
                
                logger.info(f"Table {table_name}: Valid max date {max_date}")
                return (table_name, max_date)
                
    except oracledb.Error as e:
        logger.error(f"Error processing table {table_name}: {e}")
        return None


async def process_table_batch(pool: oracledb.AsyncConnectionPool, tables: List[str]) -> List[Optional[Tuple[str, datetime]]]:
    """
    Process multiple tables concurrently using asyncio
    
    Args:
        pool: Async connection pool
        tables: List of table names to process
        
    Returns:
        List of results (some may be None)
    """
    # Create tasks for all tables in the batch
    tasks = [process_single_table(pool, table) for table in tables]
    
    # Wait for all tasks to complete concurrently
    results = await asyncio.gather(*tasks, return_exceptions=True)
    
    # Handle any exceptions that occurred
    valid_results = []
    for result in results:
        if isinstance(result, Exception):
            logger.error(f"Task failed with exception: {result}")
        elif result is not None:
            valid_results.append(result)
    
    return valid_results


def worker_process(table_queue: Queue, result_dict: Dict, db_config: DatabaseConfig) -> None:
    """
    Worker process function - runs async event loop and processes tables from queue
    
    Args:
        table_queue: Multiprocessing queue containing table names
        result_dict: Shared dictionary for storing results
        db_config: Database connection configuration
    """
    
    async def async_worker() -> None:
        """Async worker that runs within the process"""
        # Create async connection pool for this process
        pool = await oracledb.create_pool_async(
            user=db_config.username,
            password=db_config.password,
            dsn=db_config.dsn,
            min=2,
            max=4  # Limit connections per process
        )
        
        try:
            while True:
                # Collect up to 4 tables to process concurrently
                batch_tables = []
                for _ in range(4):
                    if not table_queue.empty():
                        table_name = table_queue.get()
                        if table_name is None:  # Sentinel value
                            break
                        batch_tables.append(table_name)
                
                if not batch_tables:
                    break
                
                # Process the batch of tables concurrently
                logger.info(f"{mp.current_process().name} processing batch: {batch_tables}")
                batch_results = await process_table_batch(pool, batch_tables)
                
                # Store valid results in shared dictionary
                for result in batch_results:
                    if result:
                        table_name, max_date = result
                        result_dict[table_name] = max_date
                        
        finally:
            await pool.close()
    
    # Run the async worker in this process
    asyncio.run(async_worker())
    logger.info(f"{mp.current_process().name} finished processing")


def main():
    """Main execution function"""
    # Configuration - replace with your actual database credentials
    db_config = DatabaseConfig(
        username="your_username",
        password="your_password", 
        dsn="your_dsn"
    )
    
    target_owner = "YOUR_SCHEMA"  # Replace with target schema owner
    
    # Create processor instance
    processor = TableProcessor(db_config, target_owner)
    
    try:
        # Step 1: Discover tables with insert_dtm column
        logger.info("Step 1: Discovering tables with insert_dtm column")
        processor.discover_tables_with_date_column()
        
        # Step 2: Start worker processes
        logger.info("Step 2: Starting worker processes")
        processor.start_processing(num_processes=4)
        
        # Step 3: Wait for completion
        logger.info("Step 3: Waiting for worker completion")
        processor.wait_for_completion()
        
        # Step 4: Display results
        logger.info("Step 4: Processing complete. Results:")
        results = processor.get_results()
        
        if results:
            for table_name, max_date in results.items():
                print(f"Table: {table_name}, Max insert_dtm: {max_date}")
        else:
            print("No tables met the criteria")
            
    except Exception as e:
        logger.error(f"Main process error: {e}")


if __name__ == "__main__":
    # Required for multiprocessing on Windows and proper process spawning
    mp.freeze_support()
    main()
```

---

### Instructor Notes

#### Overview
This example demonstrates a sophisticated pattern combining **multiprocessing** for CPU-level parallelism and **asyncio** for I/O-level concurrency to efficiently process multiple database queries.

#### Key Concepts Breakdown

##### 1. Architecture Pattern
- **Multiprocessing**: Spawns multiple Python processes to utilize multiple CPU cores
- **Asyncio within processes**: Each process runs an async event loop to handle multiple concurrent database queries
- **Producer-Consumer**: Main process produces work (table names), worker processes consume and process

##### 2. Component Explanation

**DatabaseConfig Class**
- Encapsulates connection parameters
- Promotes clean configuration management

**TableProcessor Class** - Main Coordinator
- Manages the overall workflow
- Handles table discovery and result aggregation
- Coordinates between synchronous and asynchronous parts

**Worker Process Function**
- Each process runs its own async event loop
- Creates dedicated connection pool for the process
- Processes tables in batches of 4 (configurable)

**Async Functions**
- `process_single_table()`: Handles individual table queries
- `process_table_batch()`: Manages concurrent execution of multiple table queries

##### 3. Important Implementation Details

**Connection Management**
- Each process creates its own connection pool
- Async connections are acquired from the pool per query
- Proper resource cleanup with context managers

**Queue Management**
- Main process populates queue with table names
- Worker processes consume until encountering `None` sentinel values
- Thread-safe communication between processes

**Error Handling**
- Comprehensive exception handling at multiple levels
- Results are filtered for exceptions
- Graceful degradation when individual queries fail

##### 4. Performance Considerations

**Why Multiprocessing + Asyncio?**
- **Multiprocessing**: Bypasses Python GIL for true parallelism
- **Asyncio**: Efficient I/O concurrency within each process
- **Combined**: Maximizes both CPU and I/O utilization

**Connection Pool Sizing**
- Each process has its own pool (min=2, max=4)
- Prevents connection exhaustion while maintaining concurrency
- Adjust based on database capacity

##### 5. Teaching Points

**Synchronous vs Asynchronous**
- Compare with purely synchronous approach
- Discuss I/O-bound vs CPU-bound tasks
- Explain event loop concept

**Process Isolation**
- Each process has separate memory space
- Shared data requires special handling (Manager.dict)
- No shared database connections between processes

**Real-world Applications**
- Database maintenance tasks
- Data quality checks
- Parallel ETL processing
- Monitoring and alerting systems

##### 6. Potential Enhancements for Discussion

**Error Recovery**
- Retry mechanisms for failed queries
- Circuit breaker pattern for database issues

**Monitoring**
- Progress tracking
- Performance metrics collection
- Resource utilization monitoring

**Configuration**
- Environment-based configuration
- Database connection string best practices
- Pool size optimization

##### 7. Common Pitfalls to Highlight

**Database Connection Issues**
- Connection leaks in async code
- Pool exhaustion
- Proper cleanup in exception scenarios

**Multiprocessing Challenges**
- Pickling limitations
- Shared state management complexity
- Process startup overhead

**Async/Await Misuse**
- Blocking calls in async functions
- Proper task management
- Exception propagation in gather()

#### Demonstration Suggestions

1. **Step-by-step Execution**: Run with logging enabled to show process creation and table processing
2. **Performance Comparison**: Compare with single-process/single-query baseline
3. **Error Simulation**: Introduce database errors to show graceful handling
4. **Resource Monitoring**: Show CPU and memory usage during execution

This example provides a solid foundation for understanding advanced Python concurrency patterns in database operations.

