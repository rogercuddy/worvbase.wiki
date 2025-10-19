[Threaded Example](#threaded-example)  
[Multiprocessing Example](#multiprocessing-example)  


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

