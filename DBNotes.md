[Threaded Example](#threaded-example)  
[Multiprocessing Example](#multiprocessing-example)  
[DB Multi with async 1](#db-multi-with-async-1)  
[Part 2](#part-2)  
[Part 3](#part-3)  
[Part 4](#part-4)  
[Part 5](#part-5)  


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


## Part 2
Below is the modified code with configurable batch size for data pulling and pushing. The default is set to 5000 rows, and can be configured via command-line argument or by changing the constant.

```python
import multiprocessing
import asyncio
import oracledb
from datetime import datetime, timedelta
from typing import List, Optional, Tuple, Dict
import logging
import argparse

## Configure logging for better visibility during execution
logging.basicConfig(
    level=logging.INFO,
    format='%(asctime)s - %(processName)s - %(levelname)s - %(message)s'
)

## ============================================================================
## DATABASE CONNECTION CREDENTIALS
## ============================================================================
## First database (source) - where we query for tables and pull data FROM
DB1_DSN = "source_dsn_here"  # e.g., "localhost/orclpdb1"
DB1_USERNAME = "source_username"
DB1_PASSWORD = "source_password"
TARGET_OWNER = "your_target_owner"  # e.g., "HR"

## Second database (target) - where we push data TO
DB2_DSN = "target_dsn_here"  # e.g., "remote_host/orclpdb2"
DB2_USERNAME = "target_username"
DB2_PASSWORD = "target_password"

## ============================================================================
## CONFIGURATION CONSTANTS
## ============================================================================
## Number of concurrent async operations per worker process
ASYNC_BATCH_SIZE = 4

## Default batch size for fetching from source and inserting to target
## This controls memory usage and commit frequency
DEFAULT_DATA_BATCH_SIZE = 5000

## Number of worker processes to spawn
NUM_WORKERS = 4

## ============================================================================
## STEP 1: INITIAL TABLE DISCOVERY (FIRST DATABASE)
## ============================================================================

def get_tables_with_insert_dtm(conn: oracledb.Connection, owner: str) -> List[str]:
    """
    Query ALL_TAB_COLS in the first database to find all tables owned by the 
    given owner that have a DATE column named 'INSERT_DTM'.
    
    Args:
        conn: Synchronous Oracle DB connection to the first database.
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
    logging.info(f"Found {len(tables)} tables with INSERT_DTM in first database")
    return tables

## ============================================================================
## STEP 2: ASYNC FUNCTIONS FOR QUERYING MAX INSERT_DTM
## ============================================================================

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
            logging.error(f"Error querying max INSERT_DTM from {table}: {e}")
            return None

async def check_table_exists(async_conn: oracledb.AsyncConnection, owner: str, table_name: str) -> bool:
    """
    Check if a table exists in the database and has an INSERT_DTM column.
    
    Args:
        async_conn: Asynchronous Oracle DB connection.
        owner: Schema owner.
        table_name: Table name (without owner prefix).
    
    Returns:
        True if table exists with INSERT_DTM column, False otherwise.
    """
    async with async_conn.cursor() as cursor:
        try:
            query = """
            SELECT COUNT(*)
            FROM ALL_TAB_COLS
            WHERE OWNER = :owner
              AND TABLE_NAME = :table_name
              AND COLUMN_NAME = 'INSERT_DTM'
              AND DATA_TYPE = 'DATE'
            """
            await cursor.execute(query, owner=owner.upper(), table_name=table_name.upper())
            result = await cursor.fetchone()
            return result[0] > 0 if result else False
        except oracledb.Error as e:
            logging.error(f"Error checking table existence {owner}.{table_name}: {e}")
            return False

## ============================================================================
## STEP 3: GET TABLE COLUMN METADATA
## ============================================================================

async def get_table_columns(async_conn: oracledb.AsyncConnection, owner: str, table_name: str) -> List[str]:
    """
    Get the list of column names for a table in proper order.
    
    Args:
        async_conn: Asynchronous Oracle DB connection.
        owner: Schema owner.
        table_name: Table name.
    
    Returns:
        List of column names in order.
    """
    async with async_conn.cursor() as cursor:
        try:
            query = """
            SELECT COLUMN_NAME
            FROM ALL_TAB_COLS
            WHERE OWNER = :owner
              AND TABLE_NAME = :table_name
            ORDER BY COLUMN_ID
            """
            await cursor.execute(query, owner=owner.upper(), table_name=table_name.upper())
            result = await cursor.fetchall()
            return [row[0] for row in result] if result else []
        except oracledb.Error as e:
            logging.error(f"Error getting columns for {owner}.{table_name}: {e}")
            return []

## ============================================================================
## STEP 4: DATA SYNCHRONIZATION LOGIC WITH BATCHING
## ============================================================================

async def sync_table_data(
    source_conn: oracledb.AsyncConnection,
    target_conn: oracledb.AsyncConnection,
    table: str,
    source_max_dtm: datetime,
    target_max_dtm: Optional[datetime],
    batch_size: int
) -> int:
    """
    Synchronize data from source to target database for a specific table using batching.
    Fetches and inserts data in configurable batch sizes to manage memory and commit frequency.
    
    Args:
        source_conn: Async connection to source (first) database.
        target_conn: Async connection to target (second) database.
        table: Qualified table name (e.g., "OWNER.TABLE_NAME").
        source_max_dtm: Maximum INSERT_DTM from source database.
        target_max_dtm: Maximum INSERT_DTM from target database (or None).
        batch_size: Number of rows to fetch and insert per batch.
    
    Returns:
        Total number of rows copied.
    """
    owner, table_name = table.split('.')
    
    # Get column list from source (assumes same schema in both databases)
    columns = await get_table_columns(source_conn, owner, table_name)
    if not columns:
        logging.warning(f"No columns found for {table}, skipping sync")
        return 0
    
    # Prepare column lists for SQL
    column_list = ', '.join(columns)
    param_placeholders = ', '.join([f':{i+1}' for i in range(len(columns))])
    
    # Determine the cutoff date for fetching from source
    # If target has no data, use 90 days ago; otherwise use target's max
    if target_max_dtm is None:
        cutoff_date = datetime.now() - timedelta(days=90)
    else:
        cutoff_date = target_max_dtm
    
    total_rows_inserted = 0
    
    try:
        # ====================================================================
        # FETCH AND INSERT IN BATCHES
        # ====================================================================
        # Open cursor on source database for fetching
        source_cursor = await source_conn.cursor()
        
        # Configure cursor array size for efficient fetching
        source_cursor.arraysize = batch_size
        
        fetch_query = f"""
        SELECT {column_list}
        FROM {table}
        WHERE INSERT_DTM > :cutoff_date
        ORDER BY INSERT_DTM
        """
        
        await source_cursor.execute(fetch_query, cutoff_date=cutoff_date)
        
        # Prepare insert statement for target
        insert_query = f"""
        INSERT INTO {table} ({column_list})
        VALUES ({param_placeholders})
        """
        
        # Open cursor on target database for inserting
        target_cursor = await target_conn.cursor()
        
        # Process data in batches
        batch_number = 0
        while True:
            # Fetch a batch of rows from source
            rows_batch = await source_cursor.fetchmany(batch_size)
            
            # If no more rows, we're done
            if not rows_batch:
                break
            
            batch_number += 1
            rows_in_batch = len(rows_batch)
            
            logging.debug(f"{table}: Processing batch {batch_number} with {rows_in_batch} rows")
            
            # Insert the batch into target database
            await target_cursor.executemany(insert_query, rows_batch)
            
            # Commit after each batch (for large tables, this provides checkpointing)
            await target_conn.commit()
            
            total_rows_inserted += rows_in_batch
            
            # Log progress for large syncs
            if batch_number % 10 == 0:  # Every 10 batches
                logging.info(f"{table}: Synced {total_rows_inserted} rows so far...")
        
        # Close cursors
        await source_cursor.close()
        await target_cursor.close()
        
        if total_rows_inserted > 0:
            logging.info(f"{table}: Successfully copied {total_rows_inserted} rows from source to target")
        else:
            logging.info(f"{table}: No new records to sync")
        
        return total_rows_inserted
        
    except oracledb.Error as e:
        logging.error(f"Error syncing data for {table}: {e}")
        # Rollback on error to maintain data integrity
        try:
            await target_conn.rollback()
            logging.info(f"{table}: Rolled back transaction due to error")
        except Exception as rollback_error:
            logging.error(f"{table}: Error during rollback: {rollback_error}")
        return 0
    except Exception as e:
        logging.error(f"Unexpected error syncing {table}: {e}")
        try:
            await target_conn.rollback()
        except:
            pass
        return 0

## ============================================================================
## STEP 5: PROCESS SINGLE TABLE (COMPARE AND SYNC IF NEEDED)
## ============================================================================

async def process_single_table(
    source_conn: oracledb.AsyncConnection,
    target_conn: oracledb.AsyncConnection,
    table: str,
    cutoff_date: datetime,
    batch_size: int,
    shared_dict: dict
):
    """
    Process a single table: check both databases, compare dates, and sync if needed.
    
    Args:
        source_conn: Async connection to source database.
        target_conn: Async connection to target database.
        table: Qualified table name.
        cutoff_date: Date 90 days ago for initial filtering.
        batch_size: Number of rows to process per batch.
        shared_dict: Shared dictionary to store sync results.
    """
    owner, table_name = table.split('.')
    
    # Check if table exists in target database
    target_exists = await check_table_exists(target_conn, owner, table_name)
    if not target_exists:
        logging.info(f"{table}: Does not exist in target database, skipping")
        return
    
    # Get max INSERT_DTM from both databases concurrently
    source_max_task = fetch_max_insert_dtm(source_conn, table)
    target_max_task = fetch_max_insert_dtm(target_conn, table)
    source_max_dtm, target_max_dtm = await asyncio.gather(source_max_task, target_max_task)
    
    # Filter based on source max date (must be within 90 days and not None)
    if source_max_dtm is None or source_max_dtm < cutoff_date:
        logging.info(f"{table}: Source max date is None or too old, skipping")
        return
    
    # Compare dates and decide if sync is needed
    if target_max_dtm is None:
        logging.info(f"{table}: Target table is empty, will sync data")
        needs_sync = True
    elif target_max_dtm < source_max_dtm:
        logging.info(f"{table}: Target is behind (target: {target_max_dtm}, source: {source_max_dtm}), will sync")
        needs_sync = True
    else:
        logging.info(f"{table}: Target is up-to-date (target: {target_max_dtm}, source: {source_max_dtm})")
        needs_sync = False
    
    # Perform sync if needed
    if needs_sync:
        rows_synced = await sync_table_data(
            source_conn, 
            target_conn, 
            table, 
            source_max_dtm, 
            target_max_dtm,
            batch_size
        )
        shared_dict[table] = {
            'source_max': source_max_dtm,
            'target_max_before': target_max_dtm,
            'rows_synced': rows_synced
        }

## ============================================================================
## STEP 6: WORKER PROCESS WITH ASYNCIO BATCHING
## ============================================================================

async def process_tables_batch(
    source_conn: oracledb.AsyncConnection,
    target_conn: oracledb.AsyncConnection,
    tables: List[str],
    cutoff_date: datetime,
    batch_size: int,
    shared_dict: dict
):
    """
    Process a batch of tables concurrently using asyncio.gather.
    
    Args:
        source_conn: Async connection to source database.
        target_conn: Async connection to target database.
        tables: List of up to ASYNC_BATCH_SIZE qualified table names.
        cutoff_date: Date 90 days ago for filtering.
        batch_size: Number of rows to process per batch in data sync.
        shared_dict: Shared dictionary to store results.
    """
    tasks = [
        process_single_table(source_conn, target_conn, table, cutoff_date, batch_size, shared_dict)
        for table in tables
    ]
    await asyncio.gather(*tasks, return_exceptions=True)

def worker(queue: multiprocessing.Queue, shared_dict: dict, batch_size: int):
    """
    Worker function for each process. Connects to both databases and uses asyncio 
    to process tables in batches concurrently.
    
    Args:
        queue: Multiprocessing queue containing table names.
        shared_dict: Shared dictionary for storing sync results.
        batch_size: Number of rows to fetch/insert per batch.
    """
    logging.info(f"Worker starting with batch size {batch_size}")
    
    # Create event loop for this process
    loop = asyncio.new_event_loop()
    asyncio.set_event_loop(loop)
    
    # Create async connections to both databases
    try:
        source_conn = loop.run_until_complete(
            oracledb.connect_async(
                user=DB1_USERNAME,
                password=DB1_PASSWORD,
                dsn=DB1_DSN
            )
        )
        target_conn = loop.run_until_complete(
            oracledb.connect_async(
                user=DB2_USERNAME,
                password=DB2_PASSWORD,
                dsn=DB2_DSN
            )
        )
    except oracledb.Error as e:
        logging.error(f"Worker failed to connect to databases: {e}")
        loop.close()
        return
    
    # Calculate cutoff date (90 days ago)
    cutoff_date = datetime.now() - timedelta(days=90)
    
    # Process tables from queue in batches
    while not queue.empty():
        # Gather up to ASYNC_BATCH_SIZE tables for concurrent processing
        batch = []
        for _ in range(ASYNC_BATCH_SIZE):
            try:
                table = queue.get_nowait()
                batch.append(table)
            except:  # Queue is empty
                break
        
        if batch:
            logging.info(f"Processing batch of {len(batch)} tables")
            # Run the async batch processing
            loop.run_until_complete(
                process_tables_batch(source_conn, target_conn, batch, cutoff_date, batch_size, shared_dict)
            )
    
    # Clean up connections
    loop.run_until_complete(source_conn.close())
    loop.run_until_complete(target_conn.close())
    loop.close()
    logging.info("Worker finished")

## ============================================================================
## STEP 7: COMMAND-LINE ARGUMENT PARSING
## ============================================================================

def parse_arguments():
    """
    Parse command-line arguments for configuration.
    
    Returns:
        Namespace object with parsed arguments.
    """
    parser = argparse.ArgumentParser(
        description='Synchronize Oracle database tables based on INSERT_DTM column',
        formatter_class=argparse.ArgumentDefaultsHelpFormatter
    )
    
    parser.add_argument(
        '--batch-size',
        type=int,
        default=DEFAULT_DATA_BATCH_SIZE,
        help='Number of rows to fetch and insert per batch'
    )
    
    parser.add_argument(
        '--workers',
        type=int,
        default=NUM_WORKERS,
        help='Number of worker processes to spawn'
    )
    
    parser.add_argument(
        '--async-batch',
        type=int,
        default=ASYNC_BATCH_SIZE,
        help='Number of concurrent table operations per worker'
    )
    
    parser.add_argument(
        '--verbose',
        action='store_true',
        help='Enable verbose (DEBUG level) logging'
    )
    
    return parser.parse_args()

## ============================================================================
## STEP 8: MAIN FUNCTION
## ============================================================================

def main():
    """
    Main function: 
    1. Parse command-line arguments
    2. Query first database for tables with INSERT_DTM
    3. Set up multiprocessing infrastructure
    4. Spawn workers to compare and sync data between databases
    5. Collect and display results
    """
    # Parse command-line arguments
    args = parse_arguments()
    
    # Set logging level based on verbose flag
    if args.verbose:
        logging.getLogger().setLevel(logging.DEBUG)
    
    logging.info("=" * 80)
    logging.info("STARTING DATABASE SYNCHRONIZATION")
    logging.info("=" * 80)
    logging.info(f"Configuration:")
    logging.info(f"  - Batch size: {args.batch_size} rows")
    logging.info(f"  - Worker processes: {args.workers}")
    logging.info(f"  - Async batch size: {args.async_batch} tables per worker")
    logging.info("=" * 80)
    
    # Step 1: Connect to first database and get list of tables
    logging.info("Connecting to source database to discover tables...")
    try:
        with oracledb.connect(user=DB1_USERNAME, password=DB1_PASSWORD, dsn=DB1_DSN) as conn:
            tables = get_tables_with_insert_dtm(conn, TARGET_OWNER)
    except oracledb.Error as e:
        logging.error(f"Failed to connect to source database: {e}")
        return
    
    if not tables:
        logging.warning("No tables found matching criteria. Exiting.")
        return
    
    # Step 2: Set up multiprocessing components
    logging.info("Setting up multiprocessing infrastructure...")
    manager = multiprocessing.Manager()
    shared_dict = manager.dict()  # Shared dictionary for results
    queue = multiprocessing.Queue()
    
    # Populate the queue with table names
    for table in tables:
        queue.put(table)
    
    # Step 3: Spawn worker processes
    logging.info(f"Spawning {args.workers} worker processes...")
    processes = []
    for _ in range(args.workers):
        p = multiprocessing.Process(target=worker, args=(queue, shared_dict, args.batch_size))
        p.start()
        processes.append(p)
    
    # Step 4: Wait for all processes to finish
    logging.info("Waiting for workers to complete...")
    for p in processes:
        p.join()
    
    # Step 5: Display results
    logging.info("=" * 80)
    logging.info("SYNCHRONIZATION COMPLETE - RESULTS")
    logging.info("=" * 80)
    
    total_rows_synced = 0
    if shared_dict:
        for table, result in sorted(shared_dict.items()):
            logging.info(f"\nTable: {table}")
            logging.info(f"  Source max INSERT_DTM: {result['source_max']}")
            logging.info(f"  Target max INSERT_DTM (before): {result['target_max_before']}")
            logging.info(f"  Rows synchronized: {result['rows_synced']}")
            total_rows_synced += result['rows_synced']
        
        logging.info("")
        logging.info("=" * 80)
        logging.info(f"SUMMARY: {len(shared_dict)} tables synced, {total_rows_synced} total rows copied")
    else:
        logging.info("No tables required synchronization.")
    
    logging.info("=" * 80)
    logging.info("PROCESS COMPLETE")
    logging.info("=" * 80)

if __name__ == "__main__":
    main()
```

---

### Enhanced Instructor Notes - Batching Strategy

These additional instructor notes focus on the batching implementation and its importance for production systems.

---

#### **Section A: Understanding Batch Processing (10-15 minutes)**

##### **1. Why Batching Matters**

**The Problem Without Batching:**
```python
## Original approach - fetches ALL rows into memory
rows = await cursor.fetchall()  # Could be millions of rows!
await target_cursor.executemany(insert_query, rows)
```

**Issues:**
- **Memory Overflow**: A table with 10 million rows × 1KB per row = ~10GB in memory
- **Long Transactions**: Single commit at end; if it fails, all work is lost
- **Network Saturation**: Large result sets can overwhelm network buffers
- **Blocking**: Other operations wait while massive transfer completes

**The Solution - Batching:**
```python
## New approach - fetch and insert in chunks
while True:
    rows_batch = await cursor.fetchmany(batch_size)  # 5000 rows at a time
    if not rows_batch:
        break
    await target_cursor.executemany(insert_query, rows_batch)
    await target_conn.commit()  # Commit each batch
```

**Benefits:**
- **Constant Memory**: Memory usage bounded by batch_size, not table size
- **Incremental Progress**: Each batch is committed; partial success possible
- **Better Resource Utilization**: Smaller network packets, better flow control
- **Checkpoint Recovery**: Can resume from last committed batch if failure occurs

**Visual Aid** (draw on whiteboard):
```
Without Batching:
[Source DB] ========== ALL 1M ROWS =========> [Memory] => [Target DB]
                     (10GB in memory!)

With Batching (5000 rows):
[Source DB] =5K=> [Mem] => [Target]
            =5K=> [Mem] => [Target]  (commit)
            =5K=> [Mem] => [Target]  (commit)
            ... 200 times ...
            =5K=> [Mem] => [Target]  (commit)
```

---

##### **2. Batch Size Selection**

**Teaching Discussion**: "How do we choose the right batch size?"

**Factors to Consider:**

| Factor | Small Batch (e.g., 100) | Large Batch (e.g., 50,000) |
|--------|-------------------------|----------------------------|
| Memory Usage | Low | High |
| Commit Overhead | High (many commits) | Low (few commits) |
| Network Efficiency | Poor (many round trips) | Good (fewer round trips) |
| Recovery Granularity | Fine (lose little on failure) | Coarse (lose more on failure) |
| Progress Visibility | Frequent updates | Infrequent updates |

**Rule of Thumb:**
- **Small tables (<10K rows)**: Batch size doesn't matter much, can use larger
- **Medium tables (10K-1M rows)**: 1,000-10,000 rows
- **Large tables (>1M rows)**: 5,000-20,000 rows
- **Very wide tables (many columns)**: Smaller batch (memory per row is high)
- **Network-constrained**: Larger batch (fewer round trips)

**Default Choice: 5000**
- Balances all factors reasonably
- ~5-50MB per batch for typical rows (1-10KB each)
- Manageable transaction size
- Good progress visibility

**Demonstrate Configuration:**
```bash
## Use default (5000)
python sync_databases.py

## Small batches for memory-constrained environment
python sync_databases.py --batch-size 1000

## Large batches for high-bandwidth, reliable network
python sync_databases.py --batch-size 20000
```

---

##### **3. Code Walkthrough: Batching Implementation**

**Step-by-Step Analysis of `sync_table_data`:**

**Step 1: Configure Cursor Array Size**
```python
source_cursor.arraysize = batch_size
```

**What This Does:**
- Sets internal buffer size for Oracle client library
- When you `fetchmany(n)`, Oracle pre-fetches up to `arraysize` rows
- Reduces round trips between Python and Oracle

**Teaching Point**: This is an optimization. Without it, `fetchmany(5000)` might make 5000 individual fetches. With it, Oracle fetches in bulk.

**Step 2: Execute Query**
```python
await source_cursor.execute(fetch_query, cutoff_date=cutoff_date)
```

**Note**: Query execution doesn't fetch data yet—just prepares the result set.

**Step 3: Batch Loop**
```python
while True:
    rows_batch = await source_cursor.fetchmany(batch_size)
    if not rows_batch:
        break  # No more data
```

**Key Points:**
- `fetchmany(n)` returns up to `n` rows (might be fewer on last batch)
- Returns empty list when no more data
- Non-blocking (async) - other operations can run while waiting

**Step 4: Insert Batch**
```python
await target_cursor.executemany(insert_query, rows_batch)
```

**How `executemany` Works:**
- Takes list of parameter tuples: `[(val1, val2, ...), (val1, val2, ...), ...]`
- Sends all to database in one network call
- Database processes them efficiently (often in a single operation)

**Performance Note**: `executemany` with 5000 rows is 100x+ faster than 5000 individual `execute` calls.

**Step 5: Commit Each Batch**
```python
await target_conn.commit()
```

**Trade-offs:**
- **Pro**: Progress is saved; failure only loses current batch
- **Pro**: Releases locks on target database
- **Con**: More commit overhead than single commit
- **Con**: Data visible to other transactions incrementally (might be pro or con)

**Alternative Strategy** (discuss with students):
```python
## Commit every N batches instead of every batch
batch_counter = 0
while True:
    rows_batch = await source_cursor.fetchmany(batch_size)
    if not rows_batch:
        break
    await target_cursor.executemany(insert_query, rows_batch)
    batch_counter += 1
    if batch_counter % 5 == 0:  # Commit every 5 batches
        await target_conn.commit()

## Final commit for remaining batches
await target_conn.commit()
```

**Step 6: Progress Logging**
```python
if batch_number % 10 == 0:
    logging.info(f"{table}: Synced {total_rows_inserted} rows so far...")
```

**Purpose**: For large tables, gives visibility into progress. User knows it's working, not hung.

**Tuning**: Log every 10 batches = every 50,000 rows (with default batch size). Adjust as needed.

---

##### **4. Memory Analysis Exercise**

**Interactive Calculation** (do with students):

**Scenario**: Syncing a table with 2 million rows, each row ~2KB

**Question 1**: Without batching, how much memory?
- **Answer**: 2,000,000 rows × 2KB = 4GB
- **Problem**: Most systems can't allocate 4GB for one table

**Question 2**: With batch_size=5000, how much memory?
- **Answer**: 5,000 rows × 2KB = 10MB
- **Conclusion**: Manageable on any system

**Question 3**: How many batches needed?
- **Answer**: 2,000,000 / 5,000 = 400 batches

**Question 4**: If each batch takes 2 seconds (network + insert), how long total?
- **Answer**: 400 × 2s = 800s ≈ 13 minutes

**Question 5**: What if we use batch_size=10,000 instead?
- **Batches**: 2,000,000 / 10,000 = 200 batches
- **Time**: 200 × 2s = 400s ≈ 7 minutes (faster!)
- **Memory**: 10,000 × 2KB = 20MB (still fine)

**Lesson**: Larger batches = fewer batches = less overhead = faster, but watch memory!

---

#### **Section B: Command-Line Interface (5 minutes)**

**New Feature: Configurable Parameters**

```python
def parse_arguments():
    parser = argparse.ArgumentParser(...)
    parser.add_argument('--batch-size', type=int, default=5000, ...)
    parser.add_argument('--workers', type=int, default=4, ...)
    parser.add_argument('--async-batch', type=int, default=4, ...)
    parser.add_argument('--verbose', action='store_true', ...)
    return parser.parse_args()
```

**Teaching Points:**

**1. Why Command-Line Arguments?**
- Don't need to edit code to change settings
- Can script with different parameters for different scenarios
- Can be called from schedulers (cron, Airflow, etc.)

**2. Using argparse**
- Standard Python library for CLI parsing
- Provides automatic help (`--help`)
- Type validation (`type=int` ensures numeric input)
- Defaults make all arguments optional

**3. Demonstration**
```bash
## See help
python sync_databases.py --help

## Use defaults
python sync_databases.py

## Custom batch size
python sync_databases.py --batch-size 10000

## More workers for faster processing
python sync_databases.py --workers 8

## Debug mode
python sync_databases.py --verbose

## Combine multiple options
python sync_databases.py --batch-size 2000 --workers 2 --verbose
```

**4. Access in Code**
```python
args = parse_arguments()
## Pass to worker
p = multiprocessing.Process(target=worker, args=(queue, shared_dict, args.batch_size))
```

---

#### **Section C: Error Handling and Rollback (10 minutes)**

**Enhanced Error Handling in Batched Processing:**

```python
try:
    # ... batch processing ...
    await target_cursor.executemany(insert_query, rows_batch)
    await target_conn.commit()
    total_rows_inserted += rows_in_batch
except oracledb.Error as e:
    logging.error(f"Error syncing data for {table}: {e}")
    await target_conn.rollback()
    return 0  # Return what was successfully inserted before error
```

**Discussion Points:**

**1. Transaction Boundaries**
- Each batch is a transaction
- If batch 10 fails, batches 1-9 are already committed (safe)
- Current batch (10) is rolled back
- Batches 11+ are not attempted

**2. Partial Success Handling**

**Question**: "What if we want to retry failed batches?"

**Answer**: Track progress externally:
```python
## Enhanced version with retry
for batch_number in range(num_batches):
    for attempt in range(3):  # 3 retries
        try:
            rows_batch = await source_cursor.fetchmany(batch_size)
            await target_cursor.executemany(insert_query, rows_batch)
            await target_conn.commit()
            break  # Success, exit retry loop
        except oracledb.Error as e:
            if attempt == 2:  # Last attempt
                logging.error(f"Batch {batch_number} failed after 3 attempts")
                raise
            logging.warning(f"Batch {batch_number} failed, retrying...")
            await asyncio.sleep(2 ** attempt)  # Exponential backoff
```

**3. Idempotency Consideration**

**Problem**: If sync is run twice, will it insert duplicates?
- **Current implementation**: YES (uses INSERT, not MERGE)

**Solution**: Use MERGE or track last_sync_time
```python
## Option 1: MERGE statement
merge_query = f"""
MERGE INTO {table} tgt
USING (SELECT ... FROM source_table) src
ON (tgt.primary_key = src.primary_key)
WHEN MATCHED THEN UPDATE SET ...
WHEN NOT MATCHED THEN INSERT ...
"""

## Option 2: Track last sync
## Store max INSERT_DTM synced in control table
## Next run: WHERE INSERT_DTM > last_synced_dtm
```

---

#### **Section D: Performance Tuning and Monitoring (10 minutes)**

**1. Monitoring Batch Progress**

**Current Implementation:**
```python
if batch_number % 10 == 0:
    logging.info(f"{table}: Synced {total_rows_inserted} rows so far...")
```

**Enhancement - Add Timing:**
```python
import time

start_time = time.time()
batch_start = time.time()

while True:
    rows_batch = await source_cursor.fetchmany(batch_size)
    if not rows_batch:
        break
    
    await target_cursor.executemany(insert_query, rows_batch)
    await target_conn.commit()
    
    batch_time = time.time() - batch_start
    total_rows_inserted += len(rows_batch)
    
    if batch_number % 10 == 0:
        elapsed = time.time() - start_time
        rate = total_rows_inserted / elapsed
        logging.info(f"{table}: {total_rows_inserted} rows in {elapsed:.1f}s ({rate:.0f} rows/sec)")
    
    batch_start = time.time()
```

**2. Identifying Bottlenecks**

**Teach students to ask:**
- Is fetch from source slow? (Network latency, source DB load)
- Is insert to target slow? (Network latency, target DB load, indexes)
- Is processing slow? (Data transformation, Python overhead)

**Diagnostic Approach:**
```python
## Add timing for each phase
fetch_time = 0
insert_time = 0
commit_time = 0

while True:
    t0 = time.time()
    rows_batch = await source_cursor.fetchmany(batch_size)
    fetch_time += time.time() - t0
    
    if not rows_batch:
        break
    
    t0 = time.time()
    await target_cursor.executemany(insert_query, rows_batch)
    insert_time += time.time() - t0
    
    t0 = time.time()
    await target_conn.commit()
    commit_time += time.time() - t0

logging.info(f"Timing: fetch={fetch_time:.1f}s, insert={insert_time:.1f}s, commit={commit_time:.1f}s")
```

**Common Findings:**
- **Fetch dominates**: Source DB is slow or far away → increase batch size
- **Insert dominates**: Target has many indexes → consider disabling/rebuilding
- **Commit dominates**: Many small batches → increase batch size or commit less frequently

**3. Optimizing Based on Table Size**

**Adaptive Batch Sizing:**
```python
async def determine_optimal_batch_size(conn, table):
    """Estimate optimal batch size based on table size and row width."""
    # Get row count
    cursor = await conn.cursor()
    await cursor.execute(f"SELECT COUNT(*) FROM {table}")
    row_count = (await cursor.fetchone())[0]
    
    # Get average row size (Oracle-specific)
    await cursor.execute(f"SELECT AVG_ROW_LEN FROM USER_TABLES WHERE TABLE_NAME = '{table_name}'")
    avg_row_len = (await cursor.fetchone())[0] or 100  # Default if not available
    
    # Target 10MB per batch
    target_batch_bytes = 10 * 1024 * 1024
    optimal_batch = max(1000, min(50000, target_batch_bytes // avg_row_len))
    
    return optimal_batch
```

---

#### **Section E: Real-World Scenarios and Case Studies (5 minutes)**

**Scenario 1: Daily Incremental Sync**
```bash
## Run nightly via cron
0 2 * * * /usr/bin/python3 /opt/sync/sync_databases.py --batch-size 10000 --workers 8
```
- Large batch size OK (off-peak hours)
- More workers for faster completion

**Scenario 2: Real-Time Sync (Run Every 5 Minutes)**
```bash
*/5 * * * * /usr/bin/python3 /opt/sync/sync_databases.py --batch-size 1000 --workers 2
```
- Smaller batch size (less impact on live systems)
- Fewer workers (less resource contention)

**Scenario 3: Initial Bulk Load**
```bash
## One-time massive sync
python sync_databases.py --batch-size 50000 --workers 16
```
- Maximum batch size (speed priority)
- Maximum workers (all available cores)

**Scenario 4: Memory-Constrained Server**
```bash
python sync_databases.py --batch-size 500 --workers 2
```
- Minimal memory footprint
- Few workers to avoid overloading

---

#### **Section F: Student Exercises - Batching Edition**

**Beginner:**
1. Run the script with different batch sizes (100, 1000, 10000, 50000) and time each. Plot results.
2. Add a counter to show total batches processed across all tables
3. Modify logging to show percentage complete for each table

**Intermediate:**
4. Implement adaptive batch sizing based on table row count
5. Add a `--dry-run` mode that estimates time based on row counts (doesn't actually sync)
6. Create a CSV report of sync statistics (table, rows_synced, duration, avg_rate)
7. Implement "commit every N batches" instead of every batch

**Advanced:**
8. Add batch-level retry with exponential backoff
9. Implement resume capability: store last successfully synced INSERT_DTM per table, resume from there
10. Create a monitoring dashboard (using Flask) that shows real-time progress
11. Optimize: use Oracle Direct Path Insert (hint: `cursor.setinputsizes()`)

**Challenge:**
12. Implement parallel batching: multiple workers on SAME large table (partition by ROWID ranges)

---

#### **Section G: Common Issues and Solutions**

**Issue 1: "Batch size too large, memory error"**
- **Symptom**: Python MemoryError or OS kills process
- **Solution**: Reduce batch size via `--batch-size 1000`
- **Prevention**: Monitor memory usage, set limits based on available RAM

**Issue 2: "Syncing very slowly"**
- **Symptom**: Low rows/sec rate
- **Debug**: Check fetch vs insert vs commit timing
- **Solutions**: 
  - Increase batch size
  - Increase workers
  - Check network latency
  - Check database load

**Issue 3: "Commit failing with 'snapshot too old'"**
- **Symptom**: Oracle ORA-01555 error
- **Cause**: Long-running query, source data changed
- **Solution**: Increase UNDO retention on source, or use flashback query

**Issue 4: "Duplicate key errors on retry"**
- **Symptom**: ORA-00001 after re-running sync
- **Cause**: Previous run partially succeeded
- **Solution**: Use MERGE instead of INSERT, or track last synced timestamp

---

This enhanced version with batching provides a more production-ready example that can handle real-world table sizes efficiently while teaching critical concepts about memory management, transaction boundaries, and performance optimization.

## Part 3

### Detailed Explanation of Two-Database Synchronization Changes

#### Overview of Architectural Changes

The transformation from a single-database monitoring system to a dual-database synchronization system required fundamental changes at every level of the architecture. Below is a comprehensive explanation of all modifications.

---

#### 1. CONNECTION ARCHITECTURE CHANGES

##### Original (Single Database):
```python
### Workers only connected to ONE database
def worker(queue, shared_dict):
    async_conn = oracledb.connect_async(
        user=DB_USERNAME,
        password=DB_PASSWORD,
        dsn=DB_DSN
    )
```

##### Modified (Dual Database):
```python
### Workers now connect to TWO databases
def worker(queue, shared_dict, batch_size):
    source_conn = loop.run_until_complete(
        oracledb.connect_async(
            user=DB1_USERNAME,  # Source credentials
            password=DB1_PASSWORD,
            dsn=DB1_DSN
        )
    )
    target_conn = loop.run_until_complete(
        oracledb.connect_async(
            user=DB2_USERNAME,  # Target credentials
            password=DB2_PASSWORD,
            dsn=DB2_DSN
        )
    )
```

##### Why This Change:
- **Dual Connection Requirement**: To synchronize between databases, each worker must maintain simultaneous connections to both
- **Independent Credentials**: Each database may have different authentication (different users, passwords, connection strings)
- **Separate Event Loops**: Both connections share the same event loop within a worker process, enabling concurrent operations across databases
- **Resource Implications**: Memory footprint doubles (two connection pools), network bandwidth doubles (two active connections per worker)

##### Connection Management Details:

**Process-Level Isolation:**
```
Main Process: No database connections (only initial discovery)
  |
  ├── Worker 1: Source Conn #1 + Target Conn #1
  ├── Worker 2: Source Conn #2 + Target Conn #2  
  ├── Worker 3: Source Conn #3 + Target Conn #3
  └── Worker 4: Source Conn #4 + Target Conn #4
```

**Why Not Share Connections?**
- Database connections are not process-safe (cannot be pickled/passed between processes)
- Each process needs its own independent connections
- Total connections: 2 × NUM_WORKERS (8 connections with 4 workers)

**Connection Lifecycle:**
1. Worker starts → Create both connections
2. Process tables → Use both connections concurrently
3. Worker finishes → Close both connections gracefully

---

#### 2. DATA FLOW TRANSFORMATION

##### Original Flow (Single Database - Read Only):
```
[Source DB]
    ↓
  Query max(INSERT_DTM)
    ↓
  Filter (>90 days?)
    ↓
  Store in shared_dict
```

##### New Flow (Dual Database - Read + Write):
```
[Source DB]                    [Target DB]
    ↓                              ↓
  Query max(INSERT_DTM)      Query max(INSERT_DTM)
    ↓                              ↓
    └──────── Compare ─────────────┘
               ↓
         Decision Logic
         ├── Skip (target up-to-date)
         └── Sync (target behind)
               ↓
        [Source DB] ──fetch rows──> [Memory]
                                       ↓
                              [Target DB] ←─insert rows
```

##### Key Changes in Data Flow:

**1. Bidirectional Queries:**
```python
### Concurrent queries to both databases
source_max_task = fetch_max_insert_dtm(source_conn, table)
target_max_task = fetch_max_insert_dtm(target_conn, table)
source_max_dtm, target_max_dtm = await asyncio.gather(source_max_task, target_max_task)
```

**Why Concurrent?**
- Running sequentially would double the time
- `asyncio.gather()` executes both queries simultaneously
- While waiting for source DB, target DB query proceeds
- Total time = max(source_query_time, target_query_time) instead of sum

**2. Data Movement Pipeline:**
```python
### NEW: Actual data transfer between databases
async def sync_table_data(source_conn, target_conn, table, ...):
    # Step 1: Fetch from source
    await source_cursor.execute(f"SELECT * FROM {table} WHERE INSERT_DTM > :cutoff")
    rows_batch = await source_cursor.fetchmany(batch_size)
    
    # Step 2: Insert to target
    await target_cursor.executemany(insert_query, rows_batch)
    await target_conn.commit()
```

**Data Path Details:**
1. **Source DB**: Data lives in database storage
2. **Oracle Client**: Fetches data over network (SQL*Net protocol)
3. **Python Memory**: Holds batch in list of tuples
4. **Oracle Client**: Sends data to target over network
5. **Target DB**: Receives and commits data

---

#### 3. NEW FUNCTIONS FOR TWO-DATABASE OPERATIONS

##### Function 1: `check_table_exists()`

**Purpose:** Verify that a table discovered in the source also exists in the target

**Why Needed:**
- Source and target schemas may differ
- Source might have tables that target doesn't have
- Prevents errors when trying to sync to non-existent tables

**Implementation:**
```python
async def check_table_exists(async_conn: oracledb.AsyncConnection, owner: str, table_name: str) -> bool:
    """
    Check if a table exists in the database and has an INSERT_DTM column.
    """
    query = """
    SELECT COUNT(*)
    FROM ALL_TAB_COLS
    WHERE OWNER = :owner
      AND TABLE_NAME = :table_name
      AND COLUMN_NAME = 'INSERT_DTM'
      AND DATA_TYPE = 'DATE'
    """
    await cursor.execute(query, owner=owner.upper(), table_name=table_name.upper())
    result = await cursor.fetchone()
    return result[0] > 0 if result else False
```

**Decision Logic:**
```python
target_exists = await check_table_exists(target_conn, owner, table_name)
if not target_exists:
    logging.info(f"{table}: Does not exist in target database, skipping")
    return  # Skip this table entirely
```

**Edge Cases Handled:**
- Table exists but no INSERT_DTM column → Returns False
- Table doesn't exist at all → Returns False
- Column exists but wrong data type (e.g., VARCHAR2) → Returns False

---

##### Function 2: `get_table_columns()`

**Purpose:** Dynamically discover column structure for building INSERT statements

**Why Needed:**
- We don't know the table schema at design time
- Each table has different columns
- Must construct INSERT statements dynamically
- Column order matters for INSERT VALUES

**Implementation:**
```python
async def get_table_columns(async_conn, owner, table_name):
    """
    Get the list of column names for a table in proper order.
    """
    query = """
    SELECT COLUMN_NAME
    FROM ALL_TAB_COLS
    WHERE OWNER = :owner
      AND TABLE_NAME = :table_name
    ORDER BY COLUMN_ID  -- CRITICAL: Preserves column order
    """
    await cursor.execute(query, owner=owner.upper(), table_name=table_name.upper())
    result = await cursor.fetchall()
    return [row[0] for row in result]
```

**How It's Used:**
```python
columns = await get_table_columns(source_conn, owner, table_name)
### Returns: ['ID', 'NAME', 'INSERT_DTM', 'STATUS']

### Build SQL components
column_list = ', '.join(columns)
### Result: "ID, NAME, INSERT_DTM, STATUS"

param_placeholders = ', '.join([f':{i+1}' for i in range(len(columns))])
### Result: ":1, :2, :3, :4"

### Final INSERT statement
insert_query = f"INSERT INTO {table} ({column_list}) VALUES ({param_placeholders})"
### Result: "INSERT INTO OWNER.TABLE (ID, NAME, INSERT_DTM, STATUS) VALUES (:1, :2, :3, :4)"
```

**Why ORDER BY COLUMN_ID is Critical:**
```python
### If columns are out of order, data goes to wrong columns!
### Correct order: ID, NAME, INSERT_DTM
### Wrong order:   NAME, ID, INSERT_DTM

### Fetched row: (123, 'Alice', '2024-01-01')
### With correct order: ID=123, NAME='Alice', INSERT_DTM='2024-01-01' ✓
### With wrong order:   NAME=123, ID='Alice', INSERT_DTM='2024-01-01' ✗ (Error!)
```

**Assumption and Risk:**
- Assumes source and target have identical schemas
- If columns differ, INSERT will fail
- Enhancement needed: Compare columns from both databases

---

##### Function 3: `sync_table_data()` - The Core Synchronization Engine

This is the most complex new function. Let's break it down completely.

**Function Signature:**
```python
async def sync_table_data(
    source_conn: oracledb.AsyncConnection,  # Read from here
    target_conn: oracledb.AsyncConnection,  # Write to here
    table: str,                              # Which table to sync
    source_max_dtm: datetime,                # Latest date in source
    target_max_dtm: Optional[datetime],      # Latest date in target (or None)
    batch_size: int                          # Rows per batch
) -> int:                                    # Returns rows copied
```

**Step-by-Step Execution:**

###### **Phase 1: Metadata Discovery**
```python
owner, table_name = table.split('.')  # "HR.EMPLOYEES" → "HR", "EMPLOYEES"
columns = await get_table_columns(source_conn, owner, table_name)
### Returns: ['EMP_ID', 'NAME', 'DEPT', 'SALARY', 'INSERT_DTM']

if not columns:
    logging.warning(f"No columns found for {table}, skipping sync")
    return 0
```

**Why This Matters:**
- Can't build INSERT without knowing columns
- Validates table actually has columns (not a view with issues, etc.)

###### **Phase 2: Determine Cutoff Date**
```python
if target_max_dtm is None:
    # Target is empty, sync last 90 days from source
    cutoff_date = datetime.now() - timedelta(days=90)
else:
    # Target has data, sync only newer records
    cutoff_date = target_max_dtm
```

**Decision Logic Explanation:**

**Scenario A: Target Table is Empty (target_max_dtm = None)**
```
Source:  [Records from 2020-01-01 to 2024-01-15]
Target:  [Empty]
Cutoff:  2024-01-15 - 90 days = 2023-10-17
Action:  Copy all records from 2023-10-17 to 2024-01-15
```

**Why not copy all historical data?**
- Could be millions of old records
- 90-day window balances completeness vs. performance
- Configurable in production (could be parameter)

**Scenario B: Target Has Data (target_max_dtm = 2024-01-01)**
```
Source:  [Max INSERT_DTM = 2024-01-15]
Target:  [Max INSERT_DTM = 2024-01-01]
Cutoff:  2024-01-01
Action:  Copy records from 2024-01-01 to 2024-01-15
```

**Incremental Sync Pattern:**
- Only copy records newer than target's latest
- Efficient: No duplicate data transferred
- Idempotent: Can re-run safely (no duplicates if INSERT_DTM is unique)

###### **Phase 3: Construct SQL Statements**
```python
column_list = ', '.join(columns)
### "EMP_ID, NAME, DEPT, SALARY, INSERT_DTM"

param_placeholders = ', '.join([f':{i+1}' for i in range(len(columns))])
### ":1, :2, :3, :4, :5"

fetch_query = f"""
SELECT {column_list}
FROM {table}
WHERE INSERT_DTM > :cutoff_date
ORDER BY INSERT_DTM
"""

insert_query = f"""
INSERT INTO {table} ({column_list})
VALUES ({param_placeholders})
"""
```

**SQL Injection Safety:**
- Table name comes from `ALL_TAB_COLS` (system view), not user input → Safe
- Column names come from `ALL_TAB_COLS` → Safe
- Cutoff date uses bind variable (`:cutoff_date`) → Safe

**Why ORDER BY INSERT_DTM?**
- Ensures chronological insertion
- Helps with debugging (can see progress)
- If sync fails mid-way, can resume from last timestamp

###### **Phase 4: Batched Data Transfer**

**Setup:**
```python
source_cursor = await source_conn.cursor()
source_cursor.arraysize = batch_size  # Optimize fetch buffer
await source_cursor.execute(fetch_query, cutoff_date=cutoff_date)

target_cursor = await target_conn.cursor()
```

**The Batch Loop:**
```python
total_rows_inserted = 0
batch_number = 0

while True:
    # PULL from source
    rows_batch = await source_cursor.fetchmany(batch_size)
    
    if not rows_batch:
        break  # No more data
    
    batch_number += 1
    rows_in_batch = len(rows_batch)
    
    # PUSH to target
    await target_cursor.executemany(insert_query, rows_batch)
    
    # COMMIT (checkpoint)
    await target_conn.commit()
    
    total_rows_inserted += rows_in_batch
    
    # Progress logging
    if batch_number % 10 == 0:
        logging.info(f"{table}: Synced {total_rows_inserted} rows so far...")
```

**Detailed Batch Execution Example:**

Assume table has 12,000 rows with `batch_size=5000`:

**Iteration 1:**
```python
rows_batch = await source_cursor.fetchmany(5000)
### Returns 5000 rows: [(1, 'Alice', ...), (2, 'Bob', ...), ...]
await target_cursor.executemany(insert_query, rows_batch)
### Inserts 5000 rows in one operation
await target_conn.commit()
### Commits: 5000 rows now permanent in target
total_rows_inserted = 5000
```

**Iteration 2:**
```python
rows_batch = await source_cursor.fetchmany(5000)
### Returns next 5000 rows
await target_cursor.executemany(insert_query, rows_batch)
await target_conn.commit()
total_rows_inserted = 10000
logging.info(f"{table}: Synced 10000 rows so far...")  # Progress log
```

**Iteration 3:**
```python
rows_batch = await source_cursor.fetchmany(5000)
### Returns only 2000 rows (last batch)
await target_cursor.executemany(insert_query, rows_batch)
await target_conn.commit()
total_rows_inserted = 12000
```

**Iteration 4:**
```python
rows_batch = await source_cursor.fetchmany(5000)
### Returns empty list []
if not rows_batch:
    break  # Exit loop
```

**Memory Profile During Batch Loop:**
```
Batch 1: Fetch 5000 → Memory: 5000 rows → Insert → Commit → Memory: 0 rows
Batch 2: Fetch 5000 → Memory: 5000 rows → Insert → Commit → Memory: 0 rows
Batch 3: Fetch 2000 → Memory: 2000 rows → Insert → Commit → Memory: 0 rows
```
Peak memory: Only 5000 rows, not all 12,000!

###### **Phase 5: Error Handling**
```python
except oracledb.Error as e:
    logging.error(f"Error syncing data for {table}: {e}")
    await target_conn.rollback()
    logging.info(f"{table}: Rolled back transaction due to error")
    return 0  # Return 0 rows (or return total_rows_inserted if you want partial count)
```

**Error Scenarios:**

**Scenario 1: Network Failure During Fetch**
```
Batch 1: Success (5000 rows committed)
Batch 2: Success (5000 rows committed)
Batch 3: Network error during fetchmany()
Result: Exception raised, rollback called
Final state: 10,000 rows in target (Batches 1-2 preserved)
```

**Scenario 2: Constraint Violation During Insert**
```
Batch 1: Success (5000 rows committed)
Batch 2: ORA-00001 (duplicate key on row 3,456)
Result: Exception raised, Batch 2 rolled back
Final state: 5,000 rows in target (Batch 1 preserved)
```

**Why Batch Commits are Crucial:**
- Without: Entire sync would fail, 0 rows inserted
- With: Partial progress saved (all completed batches)

###### **Phase 6: Cleanup and Return**
```python
await source_cursor.close()
await target_cursor.close()

if total_rows_inserted > 0:
    logging.info(f"{table}: Successfully copied {total_rows_inserted} rows")
else:
    logging.info(f"{table}: No new records to sync")

return total_rows_inserted
```

---

#### 4. MODIFIED ORCHESTRATION FUNCTIONS

##### `process_single_table()` - Complete Rewrite

**Original Function:**
```python
async def process_single_table(async_conn, table, cutoff_date, shared_dict):
    # Single connection
    max_dtm = await fetch_max_insert_dtm(async_conn, table)
    if max_dtm and max_dtm >= cutoff_date:
        shared_dict[table] = max_dtm
```

**New Function:**
```python
async def process_single_table(
    source_conn,      # NEW: Two connections
    target_conn, 
    table, 
    cutoff_date, 
    batch_size,       # NEW: Batch configuration
    shared_dict
):
    owner, table_name = table.split('.')
    
    # STEP 1: Check target existence (NEW)
    target_exists = await check_table_exists(target_conn, owner, table_name)
    if not target_exists:
        return
    
    # STEP 2: Get max dates from BOTH databases (CHANGED)
    source_max_task = fetch_max_insert_dtm(source_conn, table)
    target_max_task = fetch_max_insert_dtm(target_conn, table)
    source_max_dtm, target_max_dtm = await asyncio.gather(source_max_task, target_max_task)
    
    # STEP 3: Filter source (same as before)
    if source_max_dtm is None or source_max_dtm < cutoff_date:
        return
    
    # STEP 4: Compare and decide (NEW)
    if target_max_dtm is None:
        needs_sync = True
    elif target_max_dtm < source_max_dtm:
        needs_sync = True
    else:
        needs_sync = False
    
    # STEP 5: Sync data if needed (NEW)
    if needs_sync:
        rows_synced = await sync_table_data(
            source_conn, target_conn, table, 
            source_max_dtm, target_max_dtm, batch_size
        )
        shared_dict[table] = {
            'source_max': source_max_dtm,
            'target_max_before': target_max_dtm,
            'rows_synced': rows_synced
        }
```

**Key Changes:**

1. **Dual Connection Parameters**: Function now requires both connections
2. **Existence Check**: New prerequisite before any sync attempt
3. **Concurrent Max Queries**: Uses `gather()` for parallelism
4. **Comparison Logic**: Determines if sync needed
5. **Data Movement**: Actually syncs data (not just metadata)
6. **Enhanced Result Structure**: Stores before/after state and row count

---

##### `process_tables_batch()` - Signature Change

**Original:**
```python
async def process_tables_batch(async_conn, tables, shared_dict, cutoff_date):
    tasks = [process_single_table(async_conn, table, cutoff_date, shared_dict) 
             for table in tables]
```

**Modified:**
```python
async def process_tables_batch(
    source_conn,    # Two connections
    target_conn, 
    tables, 
    cutoff_date, 
    batch_size,     # New parameter
    shared_dict
):
    tasks = [
        process_single_table(source_conn, target_conn, table, cutoff_date, batch_size, shared_dict)
        for table in tables
    ]
```

**Why This Matters:**
- All async operations within batch now have access to both connections
- Batch size is propagated to data sync operations
- Maintains concurrent execution (still uses `gather()`)

---

##### `worker()` - Major Restructuring

**Original Worker:**
```python
def worker(queue, shared_dict):
    # Create ONE connection
    async_conn = oracledb.connect_async(...)
    
    while not queue.empty():
        batch = []
        for _ in range(4):
            batch.append(queue.get_nowait())
        
        loop.run_until_complete(
            process_tables_batch(async_conn, batch, shared_dict, cutoff_date)
        )
    
    loop.run_until_complete(async_conn.close())
```

**Modified Worker:**
```python
def worker(queue, shared_dict, batch_size):  # New parameter
    # Create TWO connections
    source_conn = loop.run_until_complete(
        oracledb.connect_async(user=DB1_USERNAME, ...)
    )
    target_conn = loop.run_until_complete(
        oracledb.connect_async(user=DB2_USERNAME, ...)
    )
    
    while not queue.empty():
        batch = []
        for _ in range(ASYNC_BATCH_SIZE):
            batch.append(queue.get_nowait())
        
        loop.run_until_complete(
            process_tables_batch(
                source_conn,    # Both connections passed
                target_conn, 
                batch, 
                cutoff_date, 
                batch_size,     # Batch size passed
                shared_dict
            )
        )
    
    # Close BOTH connections
    loop.run_until_complete(source_conn.close())
    loop.run_until_complete(target_conn.close())
```

**Changes Summary:**
1. Dual connection setup at worker start
2. Batch size parameter received and passed through
3. Both connections passed to processing functions
4. Both connections closed at worker end

---

#### 5. SHARED STATE STRUCTURE CHANGES

##### Original Shared Dictionary:
```python
shared_dict[table] = max_dtm
### Example: {'HR.EMPLOYEES': datetime(2024, 1, 15, 10, 30, 0)}
```

**Simple structure:** Just stores the max date

##### Modified Shared Dictionary:
```python
shared_dict[table] = {
    'source_max': source_max_dtm,
    'target_max_before': target_max_dtm,
    'rows_synced': rows_synced
}
### Example:
### {
###   'HR.EMPLOYEES': {
###       'source_max': datetime(2024, 1, 15, 10, 30, 0),
###       'target_max_before': datetime(2024, 1, 10, 8, 15, 0),
###       'rows_synced': 1547
###   }
### }
```

**Why More Complex?**
- **Audit Trail**: Shows before/after state
- **Verification**: Can confirm sync worked (compare dates)
- **Metrics**: Track how much data moved
- **Debugging**: If something looks wrong, have context

**Alternative Structure (Even More Detailed):**
```python
shared_dict[table] = {
    'source_max': source_max_dtm,
    'target_max_before': target_max_dtm,
    'target_max_after': new_target_max,  # Could re-query after sync
    'rows_synced': rows_synced,
    'duration_seconds': elapsed_time,
    'sync_timestamp': datetime.now(),
    'status': 'success' | 'partial' | 'failed'
}
```

---

#### 6. PROCESS SPAWNING AND PARAMETER PASSING

##### Original:
```python
processes = []
for _ in range(4):
    p = multiprocessing.Process(
        target=worker, 
        args=(queue, shared_dict)
    )
    p.start()
    processes.append(p)
```

##### Modified:
```python
processes = []
for _ in range(args.workers):  # Configurable worker count
    p = multiprocessing.Process(
        target=worker, 
        args=(queue, shared_dict, args.batch_size)  # Batch size passed
    )
    p.start()
    processes.append(p)
```

**Changes:**
1. Worker count now configurable (from command-line args)
2. Batch size parameter added to args tuple
3. Each worker receives its own copy of batch_size value

**Multiprocessing Internals:**
```python
### When process starts, Python pickles the arguments:
pickled_args = pickle.dumps((queue, shared_dict, args.batch_size))

### New process unpickles them:
queue, shared_dict, batch_size = pickle.loads(pickled_args)

### Each process has its own copy of batch_size (an integer)
### But queue and shared_dict are proxies to manager objects (shared)
```

---

#### 7. MAIN FUNCTION EVOLUTION

##### Key Changes in `main()`:

**1. Command-Line Argument Parsing (NEW):**
```python
args = parse_arguments()

logging.info(f"Configuration:")
logging.info(f"  - Batch size: {args.batch_size} rows")
logging.info(f"  - Worker processes: {args.workers}")
logging.info(f"  - Async batch size: {args.async_batch} tables per worker")
```

**2. Results Display Enhancement:**

**Original:**
```python
for table, max_dtm in shared_dict.items():
    print(f"{table}: {max_dtm}")
```

**Modified:**
```python
total_rows_synced = 0
for table, result in sorted(shared_dict.items()):
    logging.info(f"\nTable: {table}")
    logging.info(f"  Source max INSERT_DTM: {result['source_max']}")
    logging.info(f"  Target max INSERT_DTM (before): {result['target_max_before']}")
    logging.info(f"  Rows synchronized: {result['rows_synced']}")
    total_rows_synced += result['rows_synced']

logging.info(f"SUMMARY: {len(shared_dict)} tables synced, {total_rows_synced} total rows copied")
```

**Benefits:**
- Shows comprehensive sync details
- Calculates aggregate metrics
- Sorted output (easier to read)
- Professional logging format

---

#### 8. TRANSACTION AND CONSISTENCY CONSIDERATIONS

##### Transaction Boundaries:

**Original (Single DB):**
- No writes, so no transactions
- Read-only queries (no commit needed)

**Modified (Dual DB):**
- **Source**: Read-only (no transactions needed)
- **Target**: Write operations (transactions critical)

**Transaction Strategy:**
```python
### Each batch is a separate transaction
while True:
    rows_batch = await source_cursor.fetchmany(batch_size)
    if not rows_batch:
        break
    
    # Transaction starts implicitly
    await target_cursor.executemany(insert_query, rows_batch)
    
    # Commit transaction (makes changes permanent)
    await target_conn.commit()
```

**What If We Committed Only at the End?**
```python
### DON'T DO THIS for large tables:
while True:
    rows_batch = await source_cursor.fetchmany(batch_size)
    await target_cursor.executemany(insert_query, rows_batch)
    # No commit here

await target_conn.commit()  # Single commit at end
```

**Problems:**
1. **Memory**: Oracle keeps undo/redo for entire transaction (could be GB)
2. **Lock Duration**: Locks held for entire sync (blocks other operations)
3. **Rollback Risk**: If error at end, lose ALL work
4. **UNDO Segment**: May exceed space ("snapshot too old" error)

**Per-Batch Commits Solve:**
- ✓ Constant memory usage
- ✓ Short lock duration
- ✓ Incremental progress (partial success possible)
- ✓ Manageable undo segments

---

#### 9. CONSISTENCY AND ISOLATION CONCERNS

##### Read Consistency:

**Question**: What if source data changes during sync?

**Example Scenario:**
```
Time T0: Begin sync, execute query: SELECT * WHERE INSERT_DTM > '2024-01-01'
Time T1: Source table receives new inserts with INSERT_DTM = '2024-01-10'
Time T2: Fetch batch 10 from cursor
Time T3: More inserts happen in source
Time T4: Fetch batch 11 from cursor
```

**What Happens?**
- Oracle provides **read-consistent view** (snapshot isolation)
- Cursor sees data as it existed at T0 (query execution time)
- New inserts at T1 and T3 are NOT seen by this cursor
- Next sync will pick them up (they'll have INSERT_DTM > source_max_dtm from this run)

**This is GOOD:**
- Consistent snapshot prevents anomalies
- No risk of seeing partial updates
- Incremental sync pattern handles new data on next run

##### Write Consistency:

**Question**: What if two workers try to sync same table?

**Answer**: They won't, due to queue design:
```python
### Worker A
table = queue.get_nowait()  # Gets "HR.EMPLOYEES"

### Worker B
table = queue.get_nowait()  # Gets "HR.DEPARTMENTS" (different table)
```

Each table appears in queue only once, so only one worker processes it.

**But what if we ran two instances of the script simultaneously?**
- Both would try to sync same tables
- **Risk**: Duplicate inserts (if using INSERT)
- **Solution**: Use MERGE or SELECT before INSERT, or use locking table

---

#### 10. PERFORMANCE IMPLICATIONS

##### Comparison: Single DB vs Dual DB

**Single DB Version:**
- 4 workers × 1 connection = 4 database connections
- Operations: Read only (SELECT queries)
- Network: One-way (DB → Python)
- CPU: Minimal (just comparing dates)
- Memory: Negligible (only metadata)

**Dual DB Version:**
- 4 workers × 2 connections = 8 database connections
- Operations: Read (SELECT) + Write (INSERT)
- Network: Bidirectional (Source→Python, Python→Target)
- CPU: Higher (data serialization/deserialization)
- Memory: batch_size × row_size × workers

**Resource Usage Example:**

Assume 4 workers, batch_size=5000, average row size=1KB:

```
Memory per worker = 5000 rows × 1KB × 2 (source + target buffers)
                  = 10MB per worker
                  
Total memory      = 10MB × 4 workers = 40MB
                  + Python overhead + connection overhead
                  ≈ 100MB total
```

**Network Bandwidth:**
```
If syncing 100,000 rows/minute at 1KB/row:
= 100MB/minute
= 1.67MB/second
= 13.3 Mbps

Split across 4 workers = ~3.3 Mbps per worker
```

**Database Load:**
- **Source DB**: 4 concurrent SELECT cursors (light load)
- **Target DB**: 4 concurrent INSERT operations (heavier - indexes, constraints, logging)

---

#### 11. ERROR HANDLING ENHANCEMENTS

##### New Error Scenarios:

**1. Second Database Unavailable:**
```python
try:
    target_conn = loop.run_until_complete(
        oracledb.connect_async(user=DB2_USERNAME, ...)
    )
except oracledb.Error as e:
    logging.error(f"Worker failed to connect to target database: {e}")
    # Close source connection
    loop.run_until_complete(source_conn.close())
    loop.close()
    return
```

**Why Both Connections Required:**
- Can't sync with only source connection
- Must fail gracefully if target unreachable
- Clean up source connection to avoid leaks

**2. Schema Mismatch:**
```python
columns = await get_table_columns(source_conn, owner, table_name)
if not columns:
    logging.warning(f"No columns found for {table}, skipping sync")
    return 0
```

Handles:
- Table exists but is empty definition (corrupted metadata)
- Insufficient privileges to read metadata
- Table dropped between discovery and sync

**3. Data Constraint Violations:**
```python
except oracledb.Error as e:
    if 'ORA-00001' in str(e):  # Unique constraint
        logging.error(f"Duplicate key error in {table}")
    elif 'ORA-02291' in str(e):  # Foreign key violation
        logging.error(f"Referential integrity error in {table}")
    else:
        logging.error(f"Database error in {table}: {e}")
    
    await target_conn.rollback()
    return 0
```

---

#### 12. CONFIGURATION MANAGEMENT

##### Original Configuration:
```python
### Hardcoded constants
DB_DSN = "..."
DB_USERNAME = "..."
DB_PASSWORD = "..."
```

##### Modified Configuration:
```python
### Two sets of credentials
DB1_DSN = "source_dsn_here"
DB1_USERNAME = "source_username"
DB1_PASSWORD = "source_password"

DB2_DSN = "target_dsn_here"
DB2_USERNAME = "target_username"
DB2_PASSWORD = "target_password"

### Plus command-line configurability
args = parse_arguments()
batch_size = args.batch_size
num_workers = args.workers
```

**Production Enhancement:**
```python
### Use environment variables
import os

DB1_DSN = os.getenv('SOURCE_DB_DSN')
DB1_USERNAME = os.getenv('SOURCE_DB_USER')
DB1_PASSWORD = os.getenv('SOURCE_DB_PASSWORD')

DB2_DSN = os.getenv('TARGET_DB_DSN')
DB2_USERNAME = os.getenv('TARGET_DB_USER')
DB2_PASSWORD = os.getenv('TARGET_DB_PASSWORD')

if not all([DB1_DSN, DB1_USERNAME, DB1_PASSWORD, DB2_DSN, DB2_USERNAME, DB2_PASSWORD]):
    raise ValueError("Missing required database credentials in environment")
```

---

#### SUMMARY OF ALL CHANGES

| Aspect | Original | Modified | Reason |
|--------|----------|----------|--------|
| **Connections** | 1 per worker | 2 per worker | Need access to both databases |
| **Operations** | Read only | Read + Write | Must transfer data |
| **Functions Added** | - | `check_table_exists()`, `get_table_columns()`, `sync_table_data()` | Support two-DB operations |
| **Data Flow** | One-way (DB→Memory) | Bidirectional (Source→Memory→Target) | Data synchronization |
| **Transactions** | None | Per-batch commits | Ensure data persistence |
| **Memory Usage** | Minimal | batch_size × row_size | Hold data during transfer |
| **Results** | Simple (date) | Complex (before/after/count) | Audit trail |
| **Configuration** | Hardcoded | CLI arguments | Flexibility |
| **Error Handling** | Basic | Comprehensive | More failure modes |
| **Complexity** | Low | Medium-High | More moving parts |

This transformation demonstrates how a simple monitoring tool can evolve into a robust data synchronization system while maintaining the core async/multiprocessing architecture.

MAIN PROCESS:
├─ T0:  Parse command-line arguments
│       batch_size=5000, workers=4
├─ T1:  Connect to DB1 (synchronous)
├─ T2:  Query ALL_TAB_COLS → Get table list
│       Example: ['HR.EMPLOYEES', 'HR.DEPARTMENTS', 'HR.JOBS']
├─ T3:  Close DB1 connection
├─ T4:  Create Manager, Queue, SharedDict
├─ T5:  Populate Queue with 3 tables
├─ T6:  Spawn Worker 1, 2, 3, 4 with batch_size parameter
└─ T7:  Wait for all workers (join)

WORKER 1:
├─ T8:   Create event loop
├─ T9:   Connect to DB1 (async) - SOURCE
├─ T10:  Connect to DB2 (async) - TARGET
├─ T11:  Pull batch from queue → ['HR.EMPLOYEES']
│
├─ T12:  ── Process HR.EMPLOYEES ──
│   ├─ T12.1: Check target existence
│   │         Query DB2: SELECT COUNT(*) FROM ALL_TAB_COLS 
│   │                    WHERE OWNER='HR' AND TABLE_NAME='EMPLOYEES'
│   │         Result: 1 (exists)
│   │
│   ├─ T12.2: Get max dates CONCURRENTLY (asyncio.gather)
│   │   ├─ Task A → DB1: SELECT MAX(INSERT_DTM) FROM HR.EMPLOYEES
│   │   │           Result: 2024-01-15 10:30:00
│   │   └─ Task B → DB2: SELECT MAX(INSERT_DTM) FROM HR.EMPLOYEES
│   │               Result: 2024-01-10 08:15:00
│   │   Both complete in parallel → ~same time as one query
│   │
│   ├─ T12.3: Filter source
│   │         2024-01-15 >= (now - 90 days)? YES → Continue
│   │
│   ├─ T12.4: Compare dates
│   │         Source: 2024-01-15 > Target: 2024-01-10 → NEEDS SYNC
│   │
│   ├─ T12.5: Get column metadata
│   │         Query DB1: SELECT COLUMN_NAME FROM ALL_TAB_COLS...
│   │         Result: ['EMP_ID', 'NAME', 'DEPT', 'SALARY', 'INSERT_DTM']
│   │
│   ├─ T12.6: ── BEGIN DATA SYNC ──
│   │   │
│   │   ├─ Setup cursors
│   │   │  Source cursor: SELECT EMP_ID, NAME, ... FROM HR.EMPLOYEES
│   │   │                WHERE INSERT_DTM > '2024-01-10'
│   │   │  Target cursor: Prepared for INSERT
│   │   │
│   │   ├─ BATCH 1 (rows 1-5000)
│   │   │  ├─ Fetch from DB1: 5000 rows
│   │   │  │  Data: [(1, 'Alice', 'Sales', 75000, '2024-01-11'), ...]
│   │   │  │  Memory: ~5MB (1KB/row × 5000)
│   │   │  ├─ Insert into DB2: executemany(5000 rows)
│   │   │  └─ Commit to DB2
│   │   │     Result: 5000 rows permanent in target
│   │   │
│   │   ├─ BATCH 2 (rows 5001-10000)
│   │   │  ├─ Fetch from DB1: 5000 rows
│   │   │  ├─ Insert into DB2: executemany(5000 rows)
│   │   │  └─ Commit to DB2
│   │   │     Log: "HR.EMPLOYEES: Synced 10000 rows so far..."
│   │   │
│   │   ├─ BATCH 3 (rows 10001-11547) - FINAL BATCH
│   │   │  ├─ Fetch from DB1: 1547 rows
│   │   │  ├─ Insert into DB2: executemany(1547 rows)
│   │   │  └─ Commit to DB2
│   │   │     Total: 11,547 rows synced
│   │   │
│   │   ├─ BATCH 4 (attempt)
│   │   │  └─ Fetch from DB1: 0 rows → Exit loop
│   │   │
│   │   └─ Close cursors
│   │
│   └─ T12.7: Store result
│             shared_dict['HR.EMPLOYEES'] = {
│                 'source_max': 2024-01-15 10:30:00,
│                 'target_max_before': 2024-01-10 08:15:00,
│                 'rows_synced': 11547
│             }
│
├─ T13:  Pull batch from queue → empty
├─ T14:  Close DB1 connection
├─ T15:  Close DB2 connection
└─ T16:  Exit

WORKER 2:
├─ T8:   Create event loop
├─ T9:   Connect to DB1 (async)
├─ T10:  Connect to DB2 (async)
├─ T11:  Pull batch from queue → ['HR.DEPARTMENTS']
│
├─ T12:  ── Process HR.DEPARTMENTS ──
│   ├─ T12.1: Check target existence → EXISTS
│   ├─ T12.2: Get max dates concurrently
│   │         DB1: 2023-10-01, DB2: 2023-10-01
│   ├─ T12.3: Filter source
│   │         2023-10-01 < (now - 90 days) → SKIP (too old)
│   └─ T12.4: No sync performed
│
├─ T13:  Pull batch from queue → empty
├─ T14:  Close DB1 connection
├─ T15:  Close DB2 connection
└─ T16:  Exit

WORKER 3:
├─ Similar process for HR.JOBS...

WORKER 4:
├─ T8-T10: Setup connections
├─ T11:    Pull from queue → empty (all tables taken by other workers)
├─ T12:    Close connections
└─ T13:    Exit (no work done)

MAIN PROCESS (continued):
├─ T17: All workers finished
├─ T18: Print detailed results
│       Output:
│       ┌─────────────────────────────────────────────────────────
│       │ Table: HR.EMPLOYEES
│       │   Source max INSERT_DTM: 2024-01-15 10:30:00
│       │   Target max INSERT_DTM (before): 2024-01-10 08:15:00
│       │   Rows synchronized: 11547
│       │
│       │ SUMMARY: 1 tables synced, 11547 total rows copied
│       └─────────────────────────────────────────────────────────
└─ T19: Exit

Total Time: ~30-120 seconds (depends on data volume)
Operations: 
  - 3 table existence checks
  - 6 MAX queries (3 tables × 2 databases)
  - 1 column metadata query
  - 3 batch cycles (1547 rows ÷ 5000 batch size)
  - 3 commits
Network: Significant (11,547 rows transferred)
  - 
## Part 4
## Detailed Explanation of Two-Database Synchronization Changes (Continued)

### 13. EXECUTION FLOW COMPARISON: SINGLE vs DUAL DATABASE

Let's trace the complete execution flow for both versions to understand the transformation at a granular level.

#### Original Single-Database Flow:

```
MAIN PROCESS:
├─ T0: Connect to DB1 (synchronous)
├─ T1: Query ALL_TAB_COLS → Get table list
│      Example: ['HR.EMPLOYEES', 'HR.DEPARTMENTS', 'HR.JOBS']
├─ T2: Close DB1 connection
├─ T3: Create Manager, Queue, SharedDict
├─ T4: Populate Queue with 3 tables
├─ T5: Spawn Worker 1, 2, 3, 4
└─ T6: Wait for all workers (join)

WORKER 1:
├─ T7:  Create event loop
├─ T8:  Connect to DB1 (async)
├─ T9:  Pull batch from queue → ['HR.EMPLOYEES']
├─ T10: Query: SELECT MAX(INSERT_DTM) FROM HR.EMPLOYEES
│       Result: 2024-01-15 10:30:00
├─ T11: Compare: 2024-01-15 >= (now - 90 days)? YES
├─ T12: Store in shared_dict: {'HR.EMPLOYEES': 2024-01-15 10:30:00}
├─ T13: Pull batch from queue → empty
├─ T14: Close DB1 connection
└─ T15: Exit

WORKER 2:
├─ T7:  Create event loop
├─ T8:  Connect to DB1 (async)
├─ T9:  Pull batch from queue → ['HR.DEPARTMENTS']
├─ T10: Query: SELECT MAX(INSERT_DTM) FROM HR.DEPARTMENTS
│       Result: 2023-10-01 08:00:00
├─ T11: Compare: 2023-10-01 >= (now - 90 days)? NO
├─ T12: Discard (don't store)
├─ T13: Pull batch from queue → empty
├─ T14: Close DB1 connection
└─ T15: Exit

WORKER 3 & 4:
└─ Similar pattern for HR.JOBS and any remaining tables

MAIN PROCESS (continued):
├─ T16: All workers finished
├─ T17: Print shared_dict contents
│       Output: "HR.EMPLOYEES: 2024-01-15 10:30:00"
└─ T18: Exit

Total Time: ~2-5 seconds for 3 small tables
Operations: 3 SELECT queries total
Network: Minimal (just metadata)
```

#### Modified Dual-Database Flow:

```
MAIN PROCESS:
├─ T0:  Parse command-line arguments
│       batch_size=5000, workers=4
├─ T1:  Connect to DB1 (synchronous)
├─ T2:  Query ALL_TAB_COLS → Get table list
│       Example: ['HR.EMPLOYEES', 'HR.DEPARTMENTS', 'HR.JOBS']
├─ T3:  Close DB1 connection
├─ T4:  Create Manager, Queue, SharedDict
├─ T5:  Populate Queue with 3 tables
├─ T6:  Spawn Worker 1, 2, 3, 4 with batch_size parameter
└─ T7:  Wait for all workers (join)

WORKER 1:
├─ T8:   Create event loop
├─ T9:   Connect to DB1 (async) - SOURCE
├─ T10:  Connect to DB2 (async) - TARGET
├─ T11:  Pull batch from queue → ['HR.EMPLOYEES']
│
├─ T12:  ── Process HR.EMPLOYEES ──
│   ├─ T12.1: Check target existence
│   │         Query DB2: SELECT COUNT(*) FROM ALL_TAB_COLS 
│   │                    WHERE OWNER='HR' AND TABLE_NAME='EMPLOYEES'
│   │         Result: 1 (exists)
│   │
│   ├─ T12.2: Get max dates CONCURRENTLY (asyncio.gather)
│   │   ├─ Task A → DB1: SELECT MAX(INSERT_DTM) FROM HR.EMPLOYEES
│   │   │           Result: 2024-01-15 10:30:00
│   │   └─ Task B → DB2: SELECT MAX(INSERT_DTM) FROM HR.EMPLOYEES
│   │               Result: 2024-01-10 08:15:00
│   │   Both complete in parallel → ~same time as one query
│   │
│   ├─ T12.3: Filter source
│   │         2024-01-15 >= (now - 90 days)? YES → Continue
│   │
│   ├─ T12.4: Compare dates
│   │         Source: 2024-01-15 > Target: 2024-01-10 → NEEDS SYNC
│   │
│   ├─ T12.5: Get column metadata
│   │         Query DB1: SELECT COLUMN_NAME FROM ALL_TAB_COLS...
│   │         Result: ['EMP_ID', 'NAME', 'DEPT', 'SALARY', 'INSERT_DTM']
│   │
│   ├─ T12.6: ── BEGIN DATA SYNC ──
│   │   │
│   │   ├─ Setup cursors
│   │   │  Source cursor: SELECT EMP_ID, NAME, ... FROM HR.EMPLOYEES
│   │   │                WHERE INSERT_DTM > '2024-01-10'
│   │   │  Target cursor: Prepared for INSERT
│   │   │
│   │   ├─ BATCH 1 (rows 1-5000)
│   │   │  ├─ Fetch from DB1: 5000 rows
│   │   │  │  Data: [(1, 'Alice', 'Sales', 75000, '2024-01-11'), ...]
│   │   │  │  Memory: ~5MB (1KB/row × 5000)
│   │   │  ├─ Insert into DB2: executemany(5000 rows)
│   │   │  └─ Commit to DB2
│   │   │     Result: 5000 rows permanent in target
│   │   │
│   │   ├─ BATCH 2 (rows 5001-10000)
│   │   │  ├─ Fetch from DB1: 5000 rows
│   │   │  ├─ Insert into DB2: executemany(5000 rows)
│   │   │  └─ Commit to DB2
│   │   │     Log: "HR.EMPLOYEES: Synced 10000 rows so far..."
│   │   │
│   │   ├─ BATCH 3 (rows 10001-11547) - FINAL BATCH
│   │   │  ├─ Fetch from DB1: 1547 rows
│   │   │  ├─ Insert into DB2: executemany(1547 rows)
│   │   │  └─ Commit to DB2
│   │   │     Total: 11,547 rows synced
│   │   │
│   │   ├─ BATCH 4 (attempt)
│   │   │  └─ Fetch from DB1: 0 rows → Exit loop
│   │   │
│   │   └─ Close cursors
│   │
│   └─ T12.7: Store result
│             shared_dict['HR.EMPLOYEES'] = {
│                 'source_max': 2024-01-15 10:30:00,
│                 'target_max_before': 2024-01-10 08:15:00,
│                 'rows_synced': 11547
│             }
│
├─ T13:  Pull batch from queue → empty
├─ T14:  Close DB1 connection
├─ T15:  Close DB2 connection
└─ T16:  Exit

WORKER 2:
├─ T8:   Create event loop
├─ T9:   Connect to DB1 (async)
├─ T10:  Connect to DB2 (async)
├─ T11:  Pull batch from queue → ['HR.DEPARTMENTS']
│
├─ T12:  ── Process HR.DEPARTMENTS ──
│   ├─ T12.1: Check target existence → EXISTS
│   ├─ T12.2: Get max dates concurrently
│   │         DB1: 2023-10-01, DB2: 2023-10-01
│   ├─ T12.3: Filter source
│   │         2023-10-01 < (now - 90 days) → SKIP (too old)
│   └─ T12.4: No sync performed
│
├─ T13:  Pull batch from queue → empty
├─ T14:  Close DB1 connection
├─ T15:  Close DB2 connection
└─ T16:  Exit

WORKER 3:
├─ Similar process for HR.JOBS...

WORKER 4:
├─ T8-T10: Setup connections
├─ T11:    Pull from queue → empty (all tables taken by other workers)
├─ T12:    Close connections
└─ T13:    Exit (no work done)

MAIN PROCESS (continued):
├─ T17: All workers finished
├─ T18: Print detailed results
│       Output:
│       ┌─────────────────────────────────────────────────────────
│       │ Table: HR.EMPLOYEES
│       │   Source max INSERT_DTM: 2024-01-15 10:30:00
│       │   Target max INSERT_DTM (before): 2024-01-10 08:15:00
│       │   Rows synchronized: 11547
│       │
│       │ SUMMARY: 1 tables synced, 11547 total rows copied
│       └─────────────────────────────────────────────────────────
└─ T19: Exit

Total Time: ~30-120 seconds (depends on data volume)
Operations: 
  - 3 table existence checks
  - 6 MAX queries (3 tables × 2 databases)
  - 1 column metadata query
  - 3 batch cycles (1547 rows ÷ 5000 batch size)
  - 3 commits
Network: Significant (11,547 rows transferred)
```

#### Key Timing Differences:

**Original:** 
- Most time: Waiting for MAX queries (sequential)
- Minimal: No data transfer
- **Total: ~2-5 seconds**

**Modified:**
- Most time: Data transfer (11,547 rows)
- Significant: Multiple query types
- **Total: ~30-120 seconds** (depends on network and data volume)

#### Parallelism Analysis:

**Within a Single Table (asyncio):**
```
Without gather:
├─ Query DB1 MAX: 0.5s
└─ Query DB2 MAX: 0.5s
   Total: 1.0s (sequential)

With gather:
├─ Query DB1 MAX: 0.5s ┐
└─ Query DB2 MAX: 0.5s ┘ → Both run concurrently
   Total: 0.5s (parallel)
```

**Across Tables (multiprocessing):**
```
Single worker:
├─ Process EMPLOYEES: 60s
├─ Process DEPARTMENTS: 20s
└─ Process JOBS: 30s
   Total: 110s (sequential)

Four workers:
├─ Worker 1: EMPLOYEES (60s)
├─ Worker 2: DEPARTMENTS (20s) ┐
└─ Worker 3: JOBS (30s)        ┘ → Run concurrently
   Total: 60s (longest table)
```

**Combined Speedup:**
- Sequential (no parallelism): ~111s
- Asyncio only (single process): ~110s (minimal gain)
- Multiprocessing only: ~60s (2× speedup)
- **Both combined: ~60s with better resource utilization**

---

### 14. EDGE CASES AND CORNER CASES

#### Edge Case 1: Empty Tables

**Scenario:** Source table has 0 rows

```python
## In sync_table_data()
await source_cursor.execute(fetch_query, cutoff_date=cutoff_date)
rows_batch = await source_cursor.fetchmany(batch_size)

if not rows_batch:
    # First batch is empty → no data to sync
    logging.info(f"{table}: No new records to sync")
    return 0
```

**Result:** Gracefully handles empty tables, logs appropriately, no errors

---

#### Edge Case 2: Identical Max Dates

**Scenario:** Source and target both have `max(INSERT_DTM) = 2024-01-15`

```python
elif target_max_dtm < source_max_dtm:
    needs_sync = True
else:
    # This branch: target_max_dtm >= source_max_dtm
    logging.info(f"{table}: Target is up-to-date")
    needs_sync = False
```

**Result:** No sync performed (correct - no new data)

**Potential Issue:** What if there's a new row with same timestamp?
```
Source: [..., (100, 'Alice', '2024-01-15 10:30:00')]
Target: [..., (99, 'Zoe', '2024-01-15 10:30:00')]

Row 100 exists in source but not target, but both have same max timestamp
```

**Current Behavior:** Row 100 won't be synced (misses it)

**Solution:**
```python
## Use >= instead of > to include matching timestamps
fetch_query = f"""
SELECT {column_list}
FROM {table}
WHERE INSERT_DTM >= :cutoff_date  -- Changed from >
ORDER BY INSERT_DTM
"""
```

**Trade-off:** May sync some duplicate rows if they have identical timestamps

**Better Solution:** Use composite key
```python
## Track last synced (INSERT_DTM, PRIMARY_KEY)
WHERE INSERT_DTM > :cutoff_date 
   OR (INSERT_DTM = :cutoff_date AND PRIMARY_KEY > :last_pk)
```

---

#### Edge Case 3: Table Exists in Target but Empty

**Scenario:** Target table created but has 0 rows

```python
target_max_dtm = await fetch_max_insert_dtm(target_conn, table)
## Returns: None (no rows)

if target_max_dtm is None:
    logging.info(f"{table}: Target table is empty, will sync data")
    needs_sync = True
    cutoff_date = datetime.now() - timedelta(days=90)
```

**Result:** Syncs last 90 days from source (correct initial population)

---

#### Edge Case 4: Table Dropped from Target During Sync

**Scenario:** Table exists at check time, but gets dropped before sync

```python
## T1: Check existence
target_exists = await check_table_exists(...)  # Returns True

## T2: DBA drops table in target
## DROP TABLE HR.EMPLOYEES;

## T3: Try to sync
await target_cursor.executemany(insert_query, rows_batch)
## Raises: ORA-00942: table or view does not exist
```

**Current Handling:**
```python
except oracledb.Error as e:
    logging.error(f"Error syncing data for {table}: {e}")
    await target_conn.rollback()
    return 0
```

**Result:** Error logged, returns 0, moves to next table

**Enhancement:**
```python
except oracledb.Error as e:
    if 'ORA-00942' in str(e):
        logging.error(f"{table}: Table no longer exists in target")
    else:
        logging.error(f"Error syncing {table}: {e}")
    await target_conn.rollback()
    return 0
```

---

#### Edge Case 5: Source Table is Very Large

**Scenario:** Table has 100 million rows, sync would take hours

**Current Behavior:** Will process all 100M rows (might be undesirable)

**Detection Strategy:**
```python
async def estimate_sync_size(source_conn, table, cutoff_date):
    """Estimate how many rows will be synced."""
    async with source_conn.cursor() as cursor:
        await cursor.execute(
            f"SELECT COUNT(*) FROM {table} WHERE INSERT_DTM > :cutoff_date",
            cutoff_date=cutoff_date
        )
        result = await cursor.fetchone()
        return result[0] if result else 0

## In process_single_table():
estimated_rows = await estimate_sync_size(source_conn, table, cutoff_date)
if estimated_rows > 10_000_000:  # 10 million threshold
    logging.warning(f"{table}: {estimated_rows} rows to sync - skipping (too large)")
    return
```

**Alternative:** Batch by date ranges
```python
## Instead of syncing all at once, sync day-by-day
current_date = cutoff_date
while current_date < source_max_dtm:
    next_date = current_date + timedelta(days=1)
    # Sync only records from current_date to next_date
    await sync_date_range(source_conn, target_conn, table, current_date, next_date)
    current_date = next_date
```

---

#### Edge Case 6: Schema Mismatch Between Databases

**Scenario:** Tables have different columns

```
Source: EMP_ID, NAME, DEPARTMENT, SALARY, INSERT_DTM
Target: EMP_ID, NAME, DEPT_CODE, INSERT_DTM  (missing SALARY, different DEPARTMENT)
```

**Current Behavior:** Gets columns from source only
```python
columns = await get_table_columns(source_conn, owner, table_name)
## Returns: ['EMP_ID', 'NAME', 'DEPARTMENT', 'SALARY', 'INSERT_DTM']

insert_query = f"INSERT INTO {table} ({column_list}) VALUES (...)"
## Tries: INSERT INTO HR.EMPLOYEES (EMP_ID, NAME, DEPARTMENT, SALARY, INSERT_DTM) VALUES (...)
## Error: ORA-00904: "DEPARTMENT": invalid identifier
```

**Enhancement:** Compare schemas
```python
source_cols = await get_table_columns(source_conn, owner, table_name)
target_cols = await get_table_columns(target_conn, owner, table_name)

## Find common columns
common_cols = set(source_cols) & set(target_cols)
if not common_cols:
    logging.error(f"{table}: No common columns between source and target")
    return 0

if set(source_cols) != set(target_cols):
    logging.warning(f"{table}: Schema mismatch, syncing only common columns: {common_cols}")
    columns = [col for col in source_cols if col in common_cols]
else:
    columns = source_cols
```

---

#### Edge Case 7: Network Interruption During Large Batch

**Scenario:** Network fails while transferring 5000-row batch

```python
## Batch 5 in progress
rows_batch = await source_cursor.fetchmany(5000)  # Succeeds
await target_cursor.executemany(insert_query, rows_batch)  # Network fails here
## Raises: oracledb.Error: DPI-1080: connection was closed by ORA-03113
```

**Current Handling:**
```python
except oracledb.Error as e:
    logging.error(f"Error syncing data for {table}: {e}")
    await target_conn.rollback()  # May fail if connection dead
    return 0  # Returns 0, but actually synced batches 1-4
```

**Issue:** Function returns 0, but batches 1-4 are actually committed

**Better Tracking:**
```python
total_rows_inserted = 0

try:
    while True:
        rows_batch = await source_cursor.fetchmany(batch_size)
        if not rows_batch:
            break
        
        await target_cursor.executemany(insert_query, rows_batch)
        await target_conn.commit()
        
        total_rows_inserted += len(rows_batch)  # Track BEFORE next batch
        
except oracledb.Error as e:
    logging.error(f"Error after inserting {total_rows_inserted} rows: {e}")
    try:
        await target_conn.rollback()
    except:
        pass
    return total_rows_inserted  # Return what actually succeeded
```

---

#### Edge Case 8: Time Zone Differences

**Scenario:** Source and target databases in different time zones

```
Source DB (UTC):    2024-01-15 10:30:00
Target DB (PST):    2024-01-15 02:30:00 (same moment, different representation)
```

**Current Behavior:** Python `datetime` objects are timezone-naive
```python
source_max_dtm = result[0]  # datetime(2024, 1, 15, 10, 30, 0) - no tzinfo
target_max_dtm = result[0]  # datetime(2024, 1, 15, 2, 30, 0) - no tzinfo

## Comparison:
target_max_dtm < source_max_dtm  # 02:30 < 10:30 → True (but wrong!)
```

**Issue:** Interprets as target being 8 hours behind when it's actually in sync

**Solution:** Normalize to UTC
```python
from datetime import timezone

async def fetch_max_insert_dtm_utc(async_conn, table):
    async with async_conn.cursor() as cursor:
        await cursor.execute(
            f"SELECT MAX(INSERT_DTM) AT TIME ZONE 'UTC' FROM {table}"
        )
        result = await cursor.fetchone()
        if result and result[0]:
            # Ensure UTC timezone aware
            dt = result[0]
            if dt.tzinfo is None:
                dt = dt.replace(tzinfo=timezone.utc)
            return dt
        return None
```

---

#### Edge Case 9: Concurrent Inserts to Target

**Scenario:** Another process is also inserting into target table

```
T1: Our sync queries: SELECT MAX(INSERT_DTM) → 2024-01-10
T2: Other process inserts: INSERT ... VALUES (..., '2024-01-12')
T3: Our sync inserts: INSERT ... VALUES (..., '2024-01-11')
```

**Result:** Target now has interleaved data (fine, but max is out of order)

**Is This a Problem?**
- Usually NO: Data integrity maintained
- Could be YES if you're tracking "last synced" timestamp

**Mitigation:** Use exclusive lock during sync
```python
## Before sync
await target_cursor.execute(f"LOCK TABLE {table} IN EXCLUSIVE MODE NOWAIT")

## Perform sync
...

## Lock released on commit
await target_conn.commit()
```

**Trade-off:** Blocks other operations on target table during sync

---

#### Edge Case 10: Circular Dependencies Between Tables

**Scenario:** Foreign key relationships

```sql
-- Table A has FK to Table B
-- Table B has FK to Table A (circular)

CREATE TABLE A (id NUMBER PRIMARY KEY, b_id REFERENCES B(id), insert_dtm DATE);
CREATE TABLE B (id NUMBER PRIMARY KEY, a_id REFERENCES A(id), insert_dtm DATE);
```

**Problem:** Can't insert into A without B existing, can't insert into B without A

**Current Behavior:** One will fail with foreign key violation

**Solutions:**

1. **Disable constraints during sync:**
```python
await target_cursor.execute(f"ALTER TABLE {table} DISABLE CONSTRAINT ALL")
## Perform sync
await target_cursor.execute(f"ALTER TABLE {table} ENABLE CONSTRAINT ALL")
```

2. **Sync in dependency order:**
```python
def get_table_dependencies(conn):
    """Query foreign keys to determine dependency order."""
    # Complex query to analyze FK relationships
    # Return tables in topologically sorted order
    pass

## In main():
tables = get_tables_with_insert_dtm(conn, TARGET_OWNER)
sorted_tables = get_table_dependencies(conn)  # Dependency order
```

3. **Use DEFERRABLE constraints:**
```sql
-- At table creation
CREATE TABLE A (
    id NUMBER PRIMARY KEY,
    b_id NUMBER,
    CONSTRAINT fk_a_b FOREIGN KEY (b_id) REFERENCES B(id) DEFERRABLE INITIALLY DEFERRED
);
```

```python
## In sync
await target_conn.execute("SET CONSTRAINTS ALL DEFERRED")
## Perform all syncs
await target_conn.commit()  # Constraints checked here
```

---

### 15. PERFORMANCE OPTIMIZATION STRATEGIES

#### Optimization 1: Connection Pooling

**Current:** Each worker creates 2 connections
**Problem:** Connection creation overhead (~100-500ms per connection)

**Solution:** Use async connection pools
```python
## At module level (before worker function)
source_pool = None
target_pool = None

async def init_pools():
    global source_pool, target_pool
    source_pool = await oracledb.create_pool_async(
        user=DB1_USERNAME,
        password=DB1_PASSWORD,
        dsn=DB1_DSN,
        min=4,  # Minimum connections
        max=10,  # Maximum connections
        increment=1
    )
    target_pool = await oracledb.create_pool_async(
        user=DB2_USERNAME,
        password=DB2_PASSWORD,
        dsn=DB2_DSN,
        min=4,
        max=10,
        increment=1
    )

def worker(queue, shared_dict, batch_size):
    loop = asyncio.new_event_loop()
    asyncio.set_event_loop(loop)
    
    # Initialize pools (once, shared by all workers)
    if source_pool is None:
        loop.run_until_complete(init_pools())
    
    # Acquire connections from pool
    source_conn = loop.run_until_complete(source_pool.acquire())
    target_conn = loop.run_until_complete(target_pool.acquire())
    
    # ... process tables ...
    
    # Release back to pool (not close)
    loop.run_until_complete(source_pool.release(source_conn))
    loop.run_until_complete(target_pool.release(target_conn))
```

**Benefits:**
- Reuses connections (faster)
- Handles connection failures (auto-reconnect)
- Connection health checks

---

#### Optimization 2: Parallel Column Metadata Fetching

**Current:** Fetches columns sequentially for each table
```python
columns = await get_table_columns(source_conn, owner, table_name)
## Takes ~50ms per table
```

**Problem:** For 100 tables, that's 5 seconds just for metadata

**Solution:** Fetch all at once in main process
```python
def get_all_table_columns(conn, tables):
    """Fetch columns for all tables in one query."""
    cursor = conn.cursor()
    
    # Build IN clause with all table names
    table_names = [t.split('.')[1] for t in tables]
    placeholders = ','.join([f":t{i}" for i in range(len(table_names))])
    
    query = f"""
    SELECT TABLE_NAME, COLUMN_NAME, COLUMN_ID
    FROM ALL_TAB_COLS
    WHERE OWNER = :owner
      AND TABLE_NAME IN ({placeholders})
    ORDER BY TABLE_NAME, COLUMN_ID
    """
    
    params = {'owner': tables[0].split('.')[0]}
    for i, tname in enumerate(table_names):
        params[f't{i}'] = tname
    
    cursor.execute(query, **params)
    
    # Organize by table
    columns_by_table = {}
    for table_name, column_name, column_id in cursor.fetchall():
        if table_name not in columns_by_table:
            columns_by_table[table_name] = []
        columns_by_table[table_name].append(column_name)
    
    cursor.close()
    return columns_by_table

## In main():
with oracledb.connect(...) as conn:
    tables = get_tables_with_insert_dtm(conn, TARGET_OWNER)
    all_columns = get_all_table_columns(conn, tables)  # One query

## Pass to workers via shared dict
manager = multiprocessing.Manager()
shared_columns = manager.dict(all_columns)

## In worker:
columns = shared_columns.get(table_name)
```

**Speedup:** 100 queries → 1 query (100× faster for metadata)

---

#### Optimization 3: Bulk Binding for Large Batches

**Current:** Uses default binding
```python
await target_cursor.executemany(insert_query, rows_batch)
```

**Enhancement:** Use `setinputsizes()` for better performance
```python
## Prepare type information
column_types = [oracledb.NUMBER, oracledb.STRING, oracledb.STRING, 
                oracledb.NUMBER, oracledb.TIMESTAMP]

target_cursor.setinputsizes(*column_types)
await target_cursor.executemany(insert_query, rows_batch)
```

**Why?** Oracle can optimize memory allocation when it knows types upfront

**Even Better:** Direct path insert (bypasses redo logs)
```python
## Note: May not be available in all oracledb versions
target_cursor.arraysize = batch_size
await target_cursor.executemany(insert_query, rows_batch)
```

---

#### Optimization 4: Compress Data in Transit

**For wide tables with text columns:**
```python
import pickle
import zlib

## Compress batch before sending
compressed = zlib.compress(pickle.dumps(rows_batch))
## Send compressed data
## Decompress on other side
rows_batch = pickle.loads(zlib.decompress(compressed))
```

**Note:** This is hypothetical - actual implementation would need custom protocol

**Realistic Approach:** Use Oracle's network compression
```python
## In connection string
dsn = f"(DESCRIPTION=(ADDRESS=(PROTOCOL=TCP)(HOST=...)(PORT=1521))"
      f"(CONNECT_DATA=(SERVICE_NAME=...))"
      f"(COMPRESSION=ON))"
```

---

#### Optimization 5: Partition Large Tables

**For very large tables, process in parallel by partition:**
```python
async def sync_table_partitioned(source_conn, target_conn, table, partitions):
    """
    Sync a table in parallel across multiple partitions.
    
    partitions: List of (start_id, end_id) ranges
    Example: [(1, 1000000), (1000001, 2000000), ...]
    """
    tasks = []
    for start_id, end_id in partitions:
        task = sync_partition(source_conn, target_conn, table, start_id, end_id)
        tasks.append(task)
    
    results = await asyncio.gather(*tasks)
    return sum(results)

async def sync_partition(source_conn, target_conn, table, start_id, end_id):
    """Sync a specific ID range."""
    fetch_query = f"""
    SELECT * FROM {table}
    WHERE id BETWEEN :start_id AND :end_id
      AND INSERT_DTM > :cutoff_date
    """
    # ... similar to sync_table_data but with ID range filter
```

**Use Case:** Table with 100M rows
- Sequential: 100M rows in one stream (~hours)
- Partitioned (10 ranges): 10 parallel streams of 10M rows (~10× faster)

---

### 16. MONITORING AND OBSERVABILITY

#### Adding Metrics Collection

```python
import time
from dataclasses import dataclass
from typing import Dict, List

@dataclass
class SyncMetrics:
    """Metrics for a single table sync operation."""
    table_name: str
    start_time: float
    end_time: float
    rows_synced: int
    batches_processed: int
    errors: List[str]
    
    @property
    def duration(self) -> float:
        return self.end_time - self.start_time
    
    @property
    def rows_per_second(self) -> float:
        if self.duration == 0:
            return 0
        return self.rows_synced / self.duration

## Enhanced sync_table_data with metrics:
async def sync_table_data_with_metrics(
    source_conn, target_conn, table, source_max_dtm, target_max_dtm, batch_size
) -> SyncMetrics:
    """Sync table and return detailed metrics."""
    
    metrics = SyncMetrics(
        table_name=table,
        start_time=time.time(),
        end_time=0,
        rows_synced=0,
        batches_processed=0,
        errors=[]
    )
    
    try:
        # ... existing sync logic ...
        while True:
            rows_batch = await source_cursor.fetchmany(batch_size)
            if not rows_batch:
                break
            
            await target_cursor.executemany(insert_query, rows_batch)
            await target_conn.commit()
            
            metrics.rows_synced += len(rows_batch)
            metrics.batches_processed += 1
            
    except Exception as e:
        metrics.errors.append(str(e))
    finally:
        metrics.end_time = time.time()
    
    return metrics

## Aggregate metrics across all tables:
def print_metrics_summary(all_metrics: List[SyncMetrics]):
    """Print comprehensive metrics summary."""
    total_rows = sum(m.rows_synced for m in all_metrics)
    total_time = sum(m.duration for m in all_metrics)
    total_batches = sum(m.batches_processed for m in all_metrics)
    
    print("\n" + "="*80)
    print("PERFORMANCE METRICS")
    print("="*80)
    print(f"Total tables synced: {len(all_metrics)}")
    print(f"Total rows synced: {total_rows:,}")
    print(f"Total batches: {total_batches:,}")
    print(f"Total time: {total_time:.2f} seconds")
    print(f"Average rate: {total_rows/total_time:.0f} rows/second")
    print()
    
    print("Per-table breakdown:")
    print(f"{'Table':<30} {'Rows':>10} {'Time (s)':>10} {'Rate (r/s)':>12}")
    print("-"*80)
    for m in sorted(all_metrics, key=lambda x: x.duration, reverse=True):
        print(f"{m.table_name:<30} {m.rows_synced:>10,} {m.duration:>10.2f} {m.rows_per_second:>12.0f}")
    
    if any(m.errors for m in all_metrics):
        print("\nErrors:")
        for m in all_metrics:
            if m.errors:
                print(f"{m.table_name}: {', '.join(m.errors)}")
```

#### Integration with External Monitoring Systems

**Prometheus Metrics:**
```python
from prometheus_client import Counter, Histogram, Gauge, start_http_server

## Define metrics
sync_rows_total = Counter('db_sync_rows_total', 'Total rows synced', ['table'])
sync_duration_seconds = Histogram('db_sync_duration_seconds', 'Sync duration', ['table'])
sync_errors_total = Counter('db_sync_errors_total', 'Total sync errors', ['table'])
sync_in_progress = Gauge('db_sync_in_progress', 'Syncs currently in progress')

## In sync_table_data:
sync_in_progress.inc()
start_time = time.time()

try:
    # ... sync logic ...
    sync_rows_total.labels(table=table).inc(total_rows_inserted)
finally:
    duration = time.time() - start_time
    sync_duration_seconds.labels(table=table).observe(duration)
    sync_in_progress.dec()

## Start metrics server
## start_http_server(8000)  # Metrics available at http://localhost:8000/metrics
```

**CloudWatch/DataDog:**
```python
import boto3

cloudwatch = boto3.client('cloudwatch')

def publish_metrics(table, rows_synced, duration):
    cloudwatch.put_metric_data(
        Namespace='DatabaseSync',
        MetricData=[
            {
                'MetricName': 'RowsSynced',
                'Value': rows_synced,
                'Unit': 'Count',
                'Dimensions': [{'Name': 'Table', 'Value': table}]
            },
            {
                'MetricName': 'SyncDuration',
                'Value': duration,
                'Unit': 'Seconds',
                'Dimensions': [{'Name': 'Table', 'Value': table}]
            }
        ]
    )
```

---

### 17. TESTING STRATEGIES

#### Unit Tests

```python
import unittest
from unittest.mock import Mock, AsyncMock, patch
import asyncio

class TestSyncFunctions(unittest.TestCase):
    
    def setUp(self):
        self.loop = asyncio.new_event_loop()
        asyncio.set_event_loop(self.loop)
    
    def tearDown(self):
        self.loop.close()
    
    def test_check_table_exists_returns_true_when_exists(self):
        """Test that check_table_exists returns True for existing table."""
        # Mock connection and cursor
        mock_conn = AsyncMock()
        mock_cursor = AsyncMock()
        mock_cursor.__aenter__.return_value = mock_cursor
        mock_cursor.fetchone.return_value = (1,)  # COUNT(*) = 1
        mock_conn.cursor.return_value = mock_cursor
        
        # Run test
        result = self.loop.run_until_complete(
            check_table_exists(mock_conn, 'HR', 'EMPLOYEES')
        )
        
        # Assert
        self.assertTrue(result)
        mock_cursor.execute.assert_called_once()
    
    def test_check_table_exists_returns_false_when_not_exists(self):
        """Test that check_table_exists returns False for non-existent table."""
        mock_conn = AsyncMock()
        mock_cursor = AsyncMock()
        mock_cursor.__aenter__.return_value = mock_cursor
        mock_cursor.fetchone.return_value = (0,)  # COUNT(*) = 0
        mock_conn.cursor.return_value = mock_cursor
        
        result = self.loop.run_until_complete(
            check_table_exists(mock_conn, 'HR', 'NONEXISTENT')
        )
        
        self.assertFalse(result)
    
    def test_fetch_max_insert_dtm_returns_datetime(self):
        """Test fetching max INSERT_DTM returns datetime object."""
        mock_conn = AsyncMock()
        mock_cursor = AsyncMock()
        mock_cursor.__aenter__.return_value = mock_cursor
        expected_date = datetime(2024, 1, 15, 10, 30, 0)
        mock_cursor.fetchone.return_value = (expected_date,)
        mock_conn.cursor.return_value = mock_cursor
        
        result = self.loop.run_until_complete(
            fetch_max_insert_dtm(mock_conn, 'HR.EMPLOYEES')
        )
        
        self.assertEqual(result, expected_date)
    
    def test_fetch_max_insert_dtm_returns_none_for_empty_table(self):
        """Test fetching max INSERT_DTM from empty table returns None."""
        mock_conn = AsyncMock()
        mock_cursor = AsyncMock()
        mock_cursor.__aenter__.return_value = mock_cursor
        mock_cursor.fetchone.return_value = (None,)
        mock_conn.cursor.return_value = mock_cursor
        
        result = self.loop.run_until_complete(
            fetch_max_insert_dtm(mock_conn, 'HR.EMPLOYEES')
        )
        
        self.assertIsNone(result)

if __name__ == '__main__':
    unittest.main()
```

#### Integration Tests

```python
class TestDatabaseSync(unittest.TestCase):
    """Integration tests requiring actual test databases."""
    
    @classmethod
    def setUpClass(cls):
        """Set up test databases and tables."""
        # Connect to test databases
        cls.source_conn = oracledb.connect(user='test_user1', ...)
        cls.target_conn = oracledb.connect(user='test_user2', ...)
        
        # Create test tables
        with cls.source_conn.cursor() as cursor:
            cursor.execute("""
                CREATE TABLE test_sync (
                    id NUMBER PRIMARY KEY,
                    name VARCHAR2(100),
                    insert_dtm DATE
                )
            """)
            # Insert test data
            cursor.execute("""
                INSERT INTO test_sync VALUES (1, 'Alice', SYSDATE - 5)
            """)
            cursor.execute("""
                INSERT INTO test_sync VALUES (2, 'Bob', SYSDATE - 1)
            """)
            cls.source_conn.commit()
        
        with cls.target_conn.cursor() as cursor:
            cursor.execute("""
                CREATE TABLE test_sync (
                    id NUMBER PRIMARY KEY,
                    name VARCHAR2(100),
                    insert_dtm DATE
                )
            """)
            cls.target_conn.commit()
    
    @classmethod
    def tearDownClass(cls):
        """Clean up test databases."""
        with cls.source_conn.cursor() as cursor:
            cursor.execute("DROP TABLE test_sync")
        with cls.target_conn.cursor() as cursor:
            cursor.execute("DROP TABLE test_sync")
        cls.source_conn.close()
        cls.target_conn.close()
    
    def test_full_sync_workflow(self):
        """Test complete sync from empty target."""
        loop = asyncio.new_event_loop()
        
        # Create async connections
        source_async = loop.run_until_complete(
            oracledb.connect_async(user='test_user1', ...)
        )
        target_async = loop.run_until_complete(
            oracledb.connect_async(user='test_user2', ...)
        )
        
        # Run sync
        rows_synced = loop.run_until_complete(
            sync_table_data(
                source_async, target_async, 'TEST_USER.TEST_SYNC',
                datetime.now(), None, 1000
            )
        )
        
        # Verify
        self.assertEqual(rows_synced, 2)
        
        # Check target has data
        with self.target_conn.cursor() as cursor:
            cursor.execute("SELECT COUNT(*) FROM test_sync")
            count = cursor.fetchone()[0]
            self.assertEqual(count, 2)
        
        loop.run_until_complete(source_async.close())
        loop.run_until_complete(target_async.close())
        loop.close()
```

---

This continued explanation covers additional critical aspects of the two-database synchronization system. Would you like me to continue with more topics such as security, deployment strategies, or disaster recovery scenarios?

## Part 5
Below is the complete modified code with all print statements replaced with logging, and multiprocessing-safe logging configured using `QueueHandler` and `QueueListener`:

```python
import multiprocessing
import asyncio
import oracledb
from datetime import datetime, timedelta
from typing import List, Optional, Tuple, Dict
import logging
import logging.handlers
import argparse
import queue

## ============================================================================
## MULTIPROCESSING-SAFE LOGGING CONFIGURATION
## ============================================================================

def setup_logging(verbose: bool = False):
    """
    Set up logging configuration that works safely with multiprocessing.
    
    Args:
        verbose: If True, set logging level to DEBUG
    
    Returns:
        Tuple of (queue, listener) for multiprocessing-safe logging
    """
    # Create a queue for logging
    log_queue = multiprocessing.Queue(-1)
    
    # Configure the root logger for the main process
    root_logger = logging.getLogger()
    root_logger.setLevel(logging.DEBUG if verbose else logging.INFO)
    
    # Create console handler with formatting
    console_handler = logging.StreamHandler()
    console_handler.setLevel(logging.DEBUG if verbose else logging.INFO)
    formatter = logging.Formatter(
        '%(asctime)s - %(processName)-12s - %(levelname)-8s - %(message)s',
        datefmt='%Y-%m-%d %H:%M:%S'
    )
    console_handler.setFormatter(formatter)
    
    # Create file handler for persistent logs
    file_handler = logging.FileHandler('db_sync.log', mode='a')
    file_handler.setLevel(logging.DEBUG if verbose else logging.INFO)
    file_handler.setFormatter(formatter)
    
    # Create a QueueListener to handle logs from all processes
    listener = logging.handlers.QueueListener(
        log_queue, 
        console_handler, 
        file_handler,
        respect_handler_level=True
    )
    listener.start()
    
    return log_queue, listener

def configure_worker_logging(log_queue):
    """
    Configure logging for worker processes to use the queue.
    
    Args:
        log_queue: The multiprocessing queue for logging
    """
    # Remove any existing handlers
    root_logger = logging.getLogger()
    for handler in root_logger.handlers[:]:
        root_logger.removeHandler(handler)
    
    # Add queue handler
    queue_handler = logging.handlers.QueueHandler(log_queue)
    root_logger.addHandler(queue_handler)
    root_logger.setLevel(logging.DEBUG)

## ============================================================================
## DATABASE CONNECTION CREDENTIALS
## ============================================================================
## First database (source) - where we query for tables and pull data FROM
DB1_DSN = "source_dsn_here"  # e.g., "localhost/orclpdb1"
DB1_USERNAME = "source_username"
DB1_PASSWORD = "source_password"
TARGET_OWNER = "your_target_owner"  # e.g., "HR"

## Second database (target) - where we push data TO
DB2_DSN = "target_dsn_here"  # e.g., "remote_host/orclpdb2"
DB2_USERNAME = "target_username"
DB2_PASSWORD = "target_password"

## ============================================================================
## CONFIGURATION CONSTANTS
## ============================================================================
## Number of concurrent async operations per worker process
ASYNC_BATCH_SIZE = 4

## Default batch size for fetching from source and inserting to target
## This controls memory usage and commit frequency
DEFAULT_DATA_BATCH_SIZE = 5000

## Number of worker processes to spawn
NUM_WORKERS = 4

## ============================================================================
## STEP 1: INITIAL TABLE DISCOVERY (FIRST DATABASE)
## ============================================================================

def get_tables_with_insert_dtm(conn: oracledb.Connection, owner: str) -> List[str]:
    """
    Query ALL_TAB_COLS in the first database to find all tables owned by the 
    given owner that have a DATE column named 'INSERT_DTM'.
    
    Args:
        conn: Synchronous Oracle DB connection to the first database.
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
    logging.info(f"Found {len(tables)} tables with INSERT_DTM in first database")
    return tables

## ============================================================================
## STEP 2: ASYNC FUNCTIONS FOR QUERYING MAX INSERT_DTM
## ============================================================================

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
            logging.error(f"Error querying max INSERT_DTM from {table}: {e}")
            return None

async def check_table_exists(async_conn: oracledb.AsyncConnection, owner: str, table_name: str) -> bool:
    """
    Check if a table exists in the database and has an INSERT_DTM column.
    
    Args:
        async_conn: Asynchronous Oracle DB connection.
        owner: Schema owner.
        table_name: Table name (without owner prefix).
    
    Returns:
        True if table exists with INSERT_DTM column, False otherwise.
    """
    async with async_conn.cursor() as cursor:
        try:
            query = """
            SELECT COUNT(*)
            FROM ALL_TAB_COLS
            WHERE OWNER = :owner
              AND TABLE_NAME = :table_name
              AND COLUMN_NAME = 'INSERT_DTM'
              AND DATA_TYPE = 'DATE'
            """
            await cursor.execute(query, owner=owner.upper(), table_name=table_name.upper())
            result = await cursor.fetchone()
            return result[0] > 0 if result else False
        except oracledb.Error as e:
            logging.error(f"Error checking table existence {owner}.{table_name}: {e}")
            return False

## ============================================================================
## STEP 3: GET TABLE COLUMN METADATA
## ============================================================================

async def get_table_columns(async_conn: oracledb.AsyncConnection, owner: str, table_name: str) -> List[str]:
    """
    Get the list of column names for a table in proper order.
    
    Args:
        async_conn: Asynchronous Oracle DB connection.
        owner: Schema owner.
        table_name: Table name.
    
    Returns:
        List of column names in order.
    """
    async with async_conn.cursor() as cursor:
        try:
            query = """
            SELECT COLUMN_NAME
            FROM ALL_TAB_COLS
            WHERE OWNER = :owner
              AND TABLE_NAME = :table_name
            ORDER BY COLUMN_ID
            """
            await cursor.execute(query, owner=owner.upper(), table_name=table_name.upper())
            result = await cursor.fetchall()
            return [row[0] for row in result] if result else []
        except oracledb.Error as e:
            logging.error(f"Error getting columns for {owner}.{table_name}: {e}")
            return []

## ============================================================================
## STEP 4: DATA SYNCHRONIZATION LOGIC WITH BATCHING
## ============================================================================

async def sync_table_data(
    source_conn: oracledb.AsyncConnection,
    target_conn: oracledb.AsyncConnection,
    table: str,
    source_max_dtm: datetime,
    target_max_dtm: Optional[datetime],
    batch_size: int
) -> int:
    """
    Synchronize data from source to target database for a specific table using batching.
    Fetches and inserts data in configurable batch sizes to manage memory and commit frequency.
    
    Args:
        source_conn: Async connection to source (first) database.
        target_conn: Async connection to target (second) database.
        table: Qualified table name (e.g., "OWNER.TABLE_NAME").
        source_max_dtm: Maximum INSERT_DTM from source database.
        target_max_dtm: Maximum INSERT_DTM from target database (or None).
        batch_size: Number of rows to fetch and insert per batch.
    
    Returns:
        Total number of rows copied.
    """
    owner, table_name = table.split('.')
    
    # Get column list from source (assumes same schema in both databases)
    columns = await get_table_columns(source_conn, owner, table_name)
    if not columns:
        logging.warning(f"No columns found for {table}, skipping sync")
        return 0
    
    # Prepare column lists for SQL
    column_list = ', '.join(columns)
    param_placeholders = ', '.join([f':{i+1}' for i in range(len(columns))])
    
    # Determine the cutoff date for fetching from source
    # If target has no data, use 90 days ago; otherwise use target's max
    if target_max_dtm is None:
        cutoff_date = datetime.now() - timedelta(days=90)
    else:
        cutoff_date = target_max_dtm
    
    total_rows_inserted = 0
    
    try:
        # ====================================================================
        # FETCH AND INSERT IN BATCHES
        # ====================================================================
        # Open cursor on source database for fetching
        source_cursor = await source_conn.cursor()
        
        # Configure cursor array size for efficient fetching
        source_cursor.arraysize = batch_size
        
        fetch_query = f"""
        SELECT {column_list}
        FROM {table}
        WHERE INSERT_DTM > :cutoff_date
        ORDER BY INSERT_DTM
        """
        
        await source_cursor.execute(fetch_query, cutoff_date=cutoff_date)
        
        # Prepare insert statement for target
        insert_query = f"""
        INSERT INTO {table} ({column_list})
        VALUES ({param_placeholders})
        """
        
        # Open cursor on target database for inserting
        target_cursor = await target_conn.cursor()
        
        # Process data in batches
        batch_number = 0
        while True:
            # Fetch a batch of rows from source
            rows_batch = await source_cursor.fetchmany(batch_size)
            
            # If no more rows, we're done
            if not rows_batch:
                break
            
            batch_number += 1
            rows_in_batch = len(rows_batch)
            
            logging.debug(f"{table}: Processing batch {batch_number} with {rows_in_batch} rows")
            
            # Insert the batch into target database
            await target_cursor.executemany(insert_query, rows_batch)
            
            # Commit after each batch (for large tables, this provides checkpointing)
            await target_conn.commit()
            
            total_rows_inserted += rows_in_batch
            
            # Log progress for large syncs
            if batch_number % 10 == 0:  # Every 10 batches
                logging.info(f"{table}: Synced {total_rows_inserted} rows so far...")
        
        # Close cursors
        await source_cursor.close()
        await target_cursor.close()
        
        if total_rows_inserted > 0:
            logging.info(f"{table}: Successfully copied {total_rows_inserted} rows from source to target")
        else:
            logging.info(f"{table}: No new records to sync")
        
        return total_rows_inserted
        
    except oracledb.Error as e:
        logging.error(f"Error syncing data for {table}: {e}")
        # Rollback on error to maintain data integrity
        try:
            await target_conn.rollback()
            logging.info(f"{table}: Rolled back transaction due to error")
        except Exception as rollback_error:
            logging.error(f"{table}: Error during rollback: {rollback_error}")
        return 0
    except Exception as e:
        logging.error(f"Unexpected error syncing {table}: {e}")
        try:
            await target_conn.rollback()
        except:
            pass
        return 0

## ============================================================================
## STEP 5: PROCESS SINGLE TABLE (COMPARE AND SYNC IF NEEDED)
## ============================================================================

async def process_single_table(
    source_conn: oracledb.AsyncConnection,
    target_conn: oracledb.AsyncConnection,
    table: str,
    cutoff_date: datetime,
    batch_size: int,
    shared_dict: dict
):
    """
    Process a single table: check both databases, compare dates, and sync if needed.
    
    Args:
        source_conn: Async connection to source database.
        target_conn: Async connection to target database.
        table: Qualified table name.
        cutoff_date: Date 90 days ago for initial filtering.
        batch_size: Number of rows to process per batch.
        shared_dict: Shared dictionary to store sync results.
    """
    owner, table_name = table.split('.')
    
    # Check if table exists in target database
    target_exists = await check_table_exists(target_conn, owner, table_name)
    if not target_exists:
        logging.info(f"{table}: Does not exist in target database, skipping")
        return
    
    # Get max INSERT_DTM from both databases concurrently
    source_max_task = fetch_max_insert_dtm(source_conn, table)
    target_max_task = fetch_max_insert_dtm(target_conn, table)
    source_max_dtm, target_max_dtm = await asyncio.gather(source_max_task, target_max_task)
    
    # Filter based on source max date (must be within 90 days and not None)
    if source_max_dtm is None or source_max_dtm < cutoff_date:
        logging.info(f"{table}: Source max date is None or too old, skipping")
        return
    
    # Compare dates and decide if sync is needed
    if target_max_dtm is None:
        logging.info(f"{table}: Target table is empty, will sync data")
        needs_sync = True
    elif target_max_dtm < source_max_dtm:
        logging.info(f"{table}: Target is behind (target: {target_max_dtm}, source: {source_max_dtm}), will sync")
        needs_sync = True
    else:
        logging.info(f"{table}: Target is up-to-date (target: {target_max_dtm}, source: {source_max_dtm})")
        needs_sync = False
    
    # Perform sync if needed
    if needs_sync:
        rows_synced = await sync_table_data(
            source_conn, 
            target_conn, 
            table, 
            source_max_dtm, 
            target_max_dtm,
            batch_size
        )
        shared_dict[table] = {
            'source_max': source_max_dtm,
            'target_max_before': target_max_dtm,
            'rows_synced': rows_synced
        }

## ============================================================================
## STEP 6: WORKER PROCESS WITH ASYNCIO BATCHING
## ============================================================================

async def process_tables_batch(
    source_conn: oracledb.AsyncConnection,
    target_conn: oracledb.AsyncConnection,
    tables: List[str],
    cutoff_date: datetime,
    batch_size: int,
    shared_dict: dict
):
    """
    Process a batch of tables concurrently using asyncio.gather.
    
    Args:
        source_conn: Async connection to source database.
        target_conn: Async connection to target database.
        tables: List of up to ASYNC_BATCH_SIZE qualified table names.
        cutoff_date: Date 90 days ago for filtering.
        batch_size: Number of rows to process per batch in data sync.
        shared_dict: Shared dictionary to store results.
    """
    tasks = [
        process_single_table(source_conn, target_conn, table, cutoff_date, batch_size, shared_dict)
        for table in tables
    ]
    await asyncio.gather(*tasks, return_exceptions=True)

def worker(queue: multiprocessing.Queue, shared_dict: dict, batch_size: int, log_queue):
    """
    Worker function for each process. Connects to both databases and uses asyncio 
    to process tables in batches concurrently.
    
    Args:
        queue: Multiprocessing queue containing table names.
        shared_dict: Shared dictionary for storing sync results.
        batch_size: Number of rows to fetch/insert per batch.
        log_queue: Queue for multiprocessing-safe logging.
    """
    # Configure logging for this worker process
    configure_worker_logging(log_queue)
    
    logging.info(f"Worker starting with batch size {batch_size}")
    
    # Create event loop for this process
    loop = asyncio.new_event_loop()
    asyncio.set_event_loop(loop)
    
    # Create async connections to both databases
    try:
        source_conn = loop.run_until_complete(
            oracledb.connect_async(
                user=DB1_USERNAME,
                password=DB1_PASSWORD,
                dsn=DB1_DSN
            )
        )
        target_conn = loop.run_until_complete(
            oracledb.connect_async(
                user=DB2_USERNAME,
                password=DB2_PASSWORD,
                dsn=DB2_DSN
            )
        )
    except oracledb.Error as e:
        logging.error(f"Worker failed to connect to databases: {e}")
        loop.close()
        return
    
    # Calculate cutoff date (90 days ago)
    cutoff_date = datetime.now() - timedelta(days=90)
    
    # Process tables from queue in batches
    while not queue.empty():
        # Gather up to ASYNC_BATCH_SIZE tables for concurrent processing
        batch = []
        for _ in range(ASYNC_BATCH_SIZE):
            try:
                table = queue.get_nowait()
                batch.append(table)
            except:  # Queue is empty
                break
        
        if batch:
            logging.info(f"Processing batch of {len(batch)} tables")
            # Run the async batch processing
            loop.run_until_complete(
                process_tables_batch(source_conn, target_conn, batch, cutoff_date, batch_size, shared_dict)
            )
    
    # Clean up connections
    loop.run_until_complete(source_conn.close())
    loop.run_until_complete(target_conn.close())
    loop.close()
    logging.info("Worker finished")

## ============================================================================
## STEP 7: COMMAND-LINE ARGUMENT PARSING
## ============================================================================

def parse_arguments():
    """
    Parse command-line arguments for configuration.
    
    Returns:
        Namespace object with parsed arguments.
    """
    parser = argparse.ArgumentParser(
        description='Synchronize Oracle database tables based on INSERT_DTM column',
        formatter_class=argparse.ArgumentDefaultsHelpFormatter
    )
    
    parser.add_argument(
        '--batch-size',
        type=int,
        default=DEFAULT_DATA_BATCH_SIZE,
        help='Number of rows to fetch and insert per batch'
    )
    
    parser.add_argument(
        '--workers',
        type=int,
        default=NUM_WORKERS,
        help='Number of worker processes to spawn'
    )
    
    parser.add_argument(
        '--async-batch',
        type=int,
        default=ASYNC_BATCH_SIZE,
        help='Number of concurrent table operations per worker'
    )
    
    parser.add_argument(
        '--verbose',
        action='store_true',
        help='Enable verbose (DEBUG level) logging'
    )
    
    return parser.parse_args()

## ============================================================================
## STEP 8: MAIN FUNCTION
## ============================================================================

def main():
    """
    Main function: 
    1. Parse command-line arguments
    2. Query first database for tables with INSERT_DTM
    3. Set up multiprocessing infrastructure
    4. Spawn workers to compare and sync data between databases
    5. Collect and display results
    """
    # Parse command-line arguments
    args = parse_arguments()
    
    # Set up multiprocessing-safe logging
    log_queue, log_listener = setup_logging(args.verbose)
    
    # Configure logging for main process
    configure_worker_logging(log_queue)
    
    logging.info("=" * 80)
    logging.info("STARTING DATABASE SYNCHRONIZATION")
    logging.info("=" * 80)
    logging.info("Configuration:")
    logging.info(f"  - Batch size: {args.batch_size} rows")
    logging.info(f"  - Worker processes: {args.workers}")
    logging.info(f"  - Async batch size: {args.async_batch} tables per worker")
    logging.info("=" * 80)
    
    # Step 1: Connect to first database and get list of tables
    logging.info("Connecting to source database to discover tables...")
    try:
        with oracledb.connect(user=DB1_USERNAME, password=DB1_PASSWORD, dsn=DB1_DSN) as conn:
            tables = get_tables_with_insert_dtm(conn, TARGET_OWNER)
    except oracledb.Error as e:
        logging.error(f"Failed to connect to source database: {e}")
        log_listener.stop()
        return
    
    if not tables:
        logging.warning("No tables found matching criteria. Exiting.")
        log_listener.stop()
        return
    
    # Step 2: Set up multiprocessing components
    logging.info("Setting up multiprocessing infrastructure...")
    manager = multiprocessing.Manager()
    shared_dict = manager.dict()  # Shared dictionary for results
    queue = multiprocessing.Queue()
    
    # Populate the queue with table names
    for table in tables:
        queue.put(table)
    
    # Step 3: Spawn worker processes
    logging.info(f"Spawning {args.workers} worker processes...")
    processes = []
    for _ in range(args.workers):
        p = multiprocessing.Process(
            target=worker, 
            args=(queue, shared_dict, args.batch_size, log_queue)
        )
        p.start()
        processes.append(p)
    
    # Step 4: Wait for all processes to finish
    logging.info("Waiting for workers to complete...")
    for p in processes:
        p.join()
    
    # Step 5: Display results
    logging.info("=" * 80)
    logging.info("SYNCHRONIZATION COMPLETE - RESULTS")
    logging.info("=" * 80)
    
    total_rows_synced = 0
    if shared_dict:
        for table, result in sorted(shared_dict.items()):
            logging.info("")
            logging.info(f"Table: {table}")
            logging.info(f"  Source max INSERT_DTM: {result['source_max']}")
            logging.info(f"  Target max INSERT_DTM (before): {result['target_max_before']}")
            logging.info(f"  Rows synchronized: {result['rows_synced']}")
            total_rows_synced += result['rows_synced']
        
        logging.info("")
        logging.info("=" * 80)
        logging.info(f"SUMMARY: {len(shared_dict)} tables synced, {total_rows_synced} total rows copied")
    else:
        logging.info("No tables required synchronization.")
    
    logging.info("=" * 80)
    logging.info("PROCESS COMPLETE")
    logging.info("=" * 80)
    
    # Stop the logging listener
    log_listener.stop()

if __name__ == "__main__":
    main()
```

---

### Enhanced Instructor Notes - Multiprocessing-Safe Logging

#### **Section: Understanding Logging with Multiprocessing (15 minutes)**

##### **1. The Problem with Standard Logging in Multiprocessing**

**Standard Logging Behavior:**
```python
## This LOOKS fine but has problems with multiprocessing
logging.basicConfig(
    level=logging.INFO,
    format='%(asctime)s - %(processName)s - %(message)s',
    handlers=[logging.FileHandler('app.log'), logging.StreamHandler()]
)
```

**What Goes Wrong:**

**Problem 1: Race Conditions**
```
Process 1: Opens file 'app.log', seeks to end, writes "Message A"
Process 2: Opens file 'app.log', seeks to end, writes "Message B"
Process 1: Closes file
Process 2: Closes file

Result: Corrupted or interleaved log entries
Example: "Proc Messess 1: age AMessa"
```

**Problem 2: Lost Messages**
- Each process has its own memory space
- Handlers configured in main process don't exist in worker processes
- Messages logged in workers may go nowhere

**Problem 3: File Locking Issues**
- On Windows, file handlers can lock files
- Multiple processes trying to write cause access errors

**Demonstration Setup:**
```python
## BAD EXAMPLE - DO NOT USE
import multiprocessing
import logging

def worker_bad(number):
    # This won't work as expected
    logging.info(f"Worker {number} starting")
    for i in range(100):
        logging.info(f"Worker {number}: Message {i}")

if __name__ == '__main__':
    logging.basicConfig(level=logging.INFO, filename='bad.log')
    
    processes = []
    for i in range(4):
        p = multiprocessing.Process(target=worker_bad, args=(i,))
        p.start()
        processes.append(p)
    
    for p in processes:
        p.join()
    
    # Check bad.log - you'll see missing or corrupted messages
```

---

##### **2. The Solution: QueueHandler and QueueListener**

**Architecture:**
```
┌─────────────────────────────────────────────────────────────┐
│ Main Process                                                │
│                                                             │
│  ┌──────────────────────────────────────────┐              │
│  │ QueueListener                            │              │
│  │  - Runs in separate thread               │              │
│  │  - Pulls log records from queue          │              │
│  │  - Dispatches to actual handlers         │              │
│  │    (ConsoleHandler, FileHandler)         │              │
│  └──────────────────────────────────────────┘              │
│                      ▲                                      │
│                      │ (thread-safe queue operations)      │
│                      │                                      │
│  ┌──────────────────────────────────────────┐              │
│  │ Multiprocessing Queue                    │              │
│  │  (Shared across all processes)           │              │
│  └──────────────────────────────────────────┘              │
│           ▲              ▲              ▲                   │
└───────────┼──────────────┼──────────────┼───────────────────┘
            │              │              │
    ┌───────┴────┐  ┌──────┴─────┐  ┌────┴──────┐
    │ Worker 1   │  │ Worker 2   │  │ Worker 3  │
    │            │  │            │  │           │
    │ ┌────────┐ │  │ ┌────────┐ │  │ ┌────────┐│
    │ │ Queue  │ │  │ │ Queue  │ │  │ │ Queue  ││
    │ │Handler │ │  │ │Handler │ │  │ │Handler ││
    │ └────────┘ │  │ └────────┘ │  │ └────────┘│
    └────────────┘  └────────────┘  └───────────┘
```

**Key Components:**

**1. Multiprocessing Queue:**
```python
log_queue = multiprocessing.Queue(-1)  # -1 = unlimited size
```
- Process-safe (uses locks and pipes internally)
- Shared across all processes
- Thread-safe operations (put, get)

**2. QueueListener (Main Process):**
```python
listener = logging.handlers.QueueListener(
    log_queue,           # Source of log records
    console_handler,     # Where to send them (handler 1)
    file_handler,        # Where to send them (handler 2)
    respect_handler_level=True  # Honor each handler's level
)
listener.start()  # Starts background thread
```

**What It Does:**
- Runs in a background thread in the main process
- Continuously pulls `LogRecord` objects from queue
- Dispatches each record to all configured handlers
- Handles formatting, filtering, and actual I/O

**3. QueueHandler (Worker Processes):**
```python
def configure_worker_logging(log_queue):
    root_logger = logging.getLogger()
    
    # Remove default handlers
    for handler in root_logger.handlers[:]:
        root_logger.removeHandler(handler)
    
    # Add queue handler
    queue_handler = logging.handlers.QueueHandler(log_queue)
    root_logger.addHandler(queue_handler)
```

**What It Does:**
- Serializes `LogRecord` objects
- Puts them on the queue (non-blocking)
- Returns immediately (no I/O in worker)

---

##### **3. Step-by-Step Code Explanation**

**Step 1: Setup in Main Process**

```python
def setup_logging(verbose: bool = False):
    """
    Set up logging configuration that works safely with multiprocessing.
    """
    # Create queue that will be shared with workers
    log_queue = multiprocessing.Queue(-1)
    
    # Configure root logger
    root_logger = logging.getLogger()
    root_logger.setLevel(logging.DEBUG if verbose else logging.INFO)
    
    # Create handlers (only in main process)
    console_handler = logging.StreamHandler()
    console_handler.setLevel(logging.DEBUG if verbose else logging.INFO)
    
    formatter = logging.Formatter(
        '%(asctime)s - %(processName)-12s - %(levelname)-8s - %(message)s',
        datefmt='%Y-%m-%d %H:%M:%S'
    )
    console_handler.setFormatter(formatter)
    
    # File handler for persistent logs
    file_handler = logging.FileHandler('db_sync.log', mode='a')
    file_handler.setLevel(logging.DEBUG if verbose else logging.INFO)
    file_handler.setFormatter(formatter)
    
    # Create listener (runs in background thread)
    listener = logging.handlers.QueueListener(
        log_queue, 
        console_handler, 
        file_handler,
        respect_handler_level=True
    )
    listener.start()
    
    return log_queue, listener
```

**Teaching Points:**
- `log_queue` is created in main, passed to workers
- Handlers are created only once (in main process)
- Listener starts a thread that waits for log records
- Function returns both queue and listener (need listener reference to stop it later)

**Step 2: Configure Workers**

```python
def configure_worker_logging(log_queue):
    """
    Configure logging for worker processes to use the queue.
    """
    # Get root logger
    root_logger = logging.getLogger()
    
    # Remove any existing handlers (important!)
    for handler in root_logger.handlers[:]:
        root_logger.removeHandler(handler)
    
    # Add ONLY the queue handler
    queue_handler = logging.handlers.QueueHandler(log_queue)
    root_logger.addHandler(queue_handler)
    root_logger.setLevel(logging.DEBUG)
```

**Why Remove Existing Handlers?**
```python
## Without removal:
## Worker inherits handlers from before fork (on Linux)
## These handlers might not work correctly or cause duplicates

## Example of problem:
Worker logs "Message" → Goes to queue (QueueHandler)
                      → Also goes to console (inherited StreamHandler)
                      → Later, listener also sends to console
Result: Message appears twice or causes error
```

**Teaching Moment:** Explain fork behavior on Unix vs spawn on Windows
- Unix: Child process is copy of parent (has all handlers)
- Windows: Child process is fresh (no handlers by default)
- Always remove handlers for cross-platform consistency

**Step 3: Using in Worker**

```python
def worker(queue, shared_dict, batch_size, log_queue):
    """Worker function - note the log_queue parameter."""
    
    # First thing: configure logging
    configure_worker_logging(log_queue)
    
    # Now all logging calls work correctly
    logging.info("Worker starting")
    logging.debug(f"Batch size: {batch_size}")
    
    try:
        # ... do work ...
        logging.info("Processing complete")
    except Exception as e:
        logging.error(f"Worker failed: {e}", exc_info=True)
```

**Key Points:**
- `log_queue` passed as parameter to worker
- Configure logging FIRST (before any log calls)
- All standard `logging.*()` calls work normally
- Records automatically sent to queue → listener → handlers

**Step 4: Cleanup in Main**

```python
def main():
    # Setup logging
    log_queue, log_listener = setup_logging(args.verbose)
    
    # Configure main process to also use queue
    configure_worker_logging(log_queue)
    
    logging.info("Starting application")
    
    # ... spawn workers, do work ...
    
    # Wait for workers to finish
    for p in processes:
        p.join()
    
    # Stop listener (important!)
    log_listener.stop()
```

**Why `listener.stop()` is Important:**
```python
## Listener runs in background thread
## If not stopped, thread keeps running after main exits
## Can cause:
## - Program hangs (waiting for thread)
## - Lost log messages (thread killed mid-write)
## - Resource leaks

## Good practice:
try:
    # ... main logic ...
finally:
    log_listener.stop()  # Always stop, even on error
```

---

##### **4. Logging Flow Example**

**Trace a Log Message:**

```python
## In Worker 2:
logging.info("Processing table HR.EMPLOYEES")

## What happens:
## 1. logging.info() creates a LogRecord object
##    LogRecord(
##        name='root',
##        level=20,  # INFO
##        pathname='sync.py',
##        lineno=123,
##        msg='Processing table HR.EMPLOYEES',
##        args=(),
##        exc_info=None,
##        func='worker',
##        processName='Process-2'
##    )

## 2. Root logger passes record to QueueHandler

## 3. QueueHandler serializes record and puts on queue
log_queue.put_nowait(record)  # Non-blocking

## 4. QueueListener (in main process thread) pulls from queue
record = log_queue.get()  # Blocking, waits for records

## 5. Listener passes record to each handler:
##    a) ConsoleHandler:
##       - Formats: "2024-01-15 10:30:45 - Process-2 - INFO - Processing table HR.EMPLOYEES"
##       - Writes to sys.stderr
##    b) FileHandler:
##       - Formats: "2024-01-15 10:30:45 - Process-2 - INFO - Processing table HR.EMPLOYEES"
##       - Writes to db_sync.log

## 6. Message appears on console and in file (safely!)
```

**Timeline:**
```
T0: Worker 2 calls logging.info()
T0+1ms: Record created and queued
T0+1ms: logging.info() returns (fast! no I/O in worker)

T0+2ms: Listener pulls record from queue
T0+5ms: Console output written
T0+10ms: File output written
```

**Key Insight:** Worker doesn't wait for I/O, continues working immediately

---

##### **5. Advanced Features**

**Feature 1: Process Name in Logs**

```python
formatter = logging.Formatter(
    '%(asctime)s - %(processName)-12s - %(levelname)-8s - %(message)s'
)
##                ^^^^^^^^^^^^
##                Shows which process logged the message
```

**Output:**
```
2024-01-15 10:30:45 - MainProcess  - INFO     - Spawning workers
2024-01-15 10:30:46 - Process-1    - INFO     - Worker starting
2024-01-15 10:30:46 - Process-2    - INFO     - Worker starting
2024-01-15 10:30:47 - Process-1    - INFO     - Processing HR.EMPLOYEES
2024-01-15 10:30:47 - Process-2    - INFO     - Processing HR.DEPARTMENTS
```

**Teaching Point:** Very useful for debugging multiprocessing issues

**Feature 2: Different Log Levels per Handler**

```python
console_handler.setLevel(logging.INFO)  # Console: INFO and above
file_handler.setLevel(logging.DEBUG)    # File: DEBUG and above

## Result:
logging.debug("Detailed info")  # Only in file
logging.info("General info")    # In both console and file
```

**Use Case:** Verbose logs in file, clean output on console

**Feature 3: Exception Logging**

```python
try:
    # ... some operation ...
    result = 1 / 0
except Exception as e:
    # exc_info=True includes full traceback
    logging.error(f"Operation failed: {e}", exc_info=True)
```

**Output in Log:**
```
2024-01-15 10:30:45 - Process-1 - ERROR - Operation failed: division by zero
Traceback (most recent call last):
  File "sync.py", line 123, in sync_table_data
    result = 1 / 0
ZeroDivisionError: division by zero
```

**Feature 4: Structured Logging with Extra Fields**

```python
logging.info(
    "Table sync complete",
    extra={
        'table': 'HR.EMPLOYEES',
        'rows': 1234,
        'duration': 5.67
    }
)

## With custom formatter:
formatter = logging.Formatter(
    '%(asctime)s - %(message)s [table=%(table)s rows=%(rows)d duration=%(duration).2fs]'
)

## Output:
## 2024-01-15 10:30:45 - Table sync complete [table=HR.EMPLOYEES rows=1234 duration=5.67s]
```

---

##### **6. Common Issues and Solutions**

**Issue 1: "No handlers found" warning**

```python
## Symptom:
## No handlers could be found for logger "root"

## Cause:
## Worker not configured, or configured after logging calls

## Solution:
def worker(log_queue):
    configure_worker_logging(log_queue)  # FIRST!
    logging.info("Now this works")
```

**Issue 2: Duplicate log messages**

```python
## Symptom:
## Every message appears twice

## Cause:
## Worker has both QueueHandler and inherited handlers

## Solution:
def configure_worker_logging(log_queue):
    root_logger = logging.getLogger()
    # Clear existing handlers BEFORE adding new one
    root_logger.handlers.clear()
    queue_handler = logging.handlers.QueueHandler(log_queue)
    root_logger.addHandler(queue_handler)
```

**Issue 3: Lost log messages at shutdown**

```python
## Symptom:
## Last few log messages don't appear

## Cause:
## Listener stopped before all messages processed

## Solution:
def main():
    try:
        # ... work ...
    finally:
        # Wait for workers first
        for p in processes:
            p.join()
        
        # Give listener time to process remaining messages
        import time
        time.sleep(0.5)
        
        # Then stop listener
        log_listener.stop()
```

**Issue 4: Queue fills up (very rare)**

```python
## Symptom:
## Workers hang on logging calls

## Cause:
## Queue size limit reached (if not using -1)
## Listener not running or too slow

## Solution:
## 1. Use unlimited queue: multiprocessing.Queue(-1)
## 2. Check listener is started: listener.start()
## 3. Reduce logging volume or increase listener capacity
```

---

##### **7. Testing Logging**

**Test Script:**
```python
import multiprocessing
import logging
import logging.handlers
import time

def configure_worker_logging(log_queue):
    root = logging.getLogger()
    root.handlers.clear()
    handler = logging.handlers.QueueHandler(log_queue)
    root.addHandler(handler)
    root.setLevel(logging.DEBUG)

def test_worker(worker_id, log_queue):
    configure_worker_logging(log_queue)
    
    logging.info(f"Worker {worker_id} starting")
    
    for i in range(10):
        logging.debug(f"Worker {worker_id}: debug message {i}")
        logging.info(f"Worker {worker_id}: info message {i}")
        time.sleep(0.1)
    
    logging.info(f"Worker {worker_id} finished")

def main():
    # Setup logging
    log_queue = multiprocessing.Queue(-1)
    
    console = logging.StreamHandler()
    console.setFormatter(logging.Formatter(
        '%(asctime)s - %(processName)-12s - %(levelname)-8s - %(message)s'
    ))
    
    listener = logging.handlers.QueueListener(log_queue, console)
    listener.start()
    
    # Configure main process
    configure_worker_logging(log_queue)
    
    logging.info("Main process starting")
    
    # Spawn workers
    processes = []
    for i in range(4):
        p = multiprocessing.Process(target=test_worker, args=(i, log_queue))
        p.start()
        processes.append(p)
    
    # Wait for completion
    for p in processes:
        p.join()
    
    logging.info("All workers finished")
    
    # Cleanup
    time.sleep(0.5)  # Let remaining messages flush
    listener.stop()

if __name__ == '__main__':
    main()
```

**Expected Output:**
- Clean, non-interleaved messages
- Messages from all 4 workers plus main process
- Correct process names
- Chronological order (mostly - slight variations due to concurrency)

---

##### **8. Best Practices Summary**

**DO:**
- ✅ Create queue in main process
- ✅ Pass queue to workers as parameter
- ✅ Configure worker logging FIRST in worker function
- ✅ Use `listener.stop()` at program end
- ✅ Include process name in format string
- ✅ Use `exc_info=True` for exception logging
- ✅ Test with multiple workers to verify no corruption

**DON'T:**
- ❌ Configure handlers directly in workers
- ❌ Share handler objects across processes
- ❌ Forget to remove inherited handlers
- ❌ Use print() statements (inconsistent with logging)
- ❌ Log extremely frequently (can overwhelm queue)
- ❌ Forget to stop listener

---

This comprehensive logging setup ensures that all output from the multi-database synchronization system is properly captured, formatted, and persisted, even when running across multiple processes.

