[Database 01](#database-staging-data-synchronization-tool-requirements)  


## Database Staging Data Synchronization Tool Requirements

### Core Functionality
- **Primary Objective**: Compare staging table data between production and UAT environments, identifying and copying missing loads from prod to UAT
- **Comparison Method**: Date-based comparison using `insert_dtm` column, rounded to day granularity
- **Data Transfer**: Batch-based copying optimized for high-memory, multi-CPU environment

### Configuration Management
- **Schema Configuration**: File-based specification of target schemas with include/exclude capabilities
- **Table Filtering**: Per-schema table exclusion lists to skip specific tables
- **Priority Ordering**: Configurable priority levels for both schemas and tables within schemas
- **Batch Sizing**: Configurable batch sizes with intelligent defaults based on available resources

### Connection Management
- **Environment Abstraction**: Integration with existing connection component using schema name and environment tier
- **Connection Pooling**: Efficient context-managed connections for both prod and UAT environments
- **Transaction Management**: Proper transaction boundaries for batch operations

### Concurrency and Performance
- **Parallel Processing**: Schema-level parallelism with configurable concurrent process count
- **Resource Management**: Target <50% total system utilization (24 CPU cores, 200GB RAM maximum)
- **Batch Optimization**: Dynamic batch sizing based on table size, available memory, and concurrent load

### Logging and Monitoring
- **Configurable Verbosity**: Multiple log levels (ERROR, WARN, INFO, DEBUG, TRACE)
- **Progress Tracking**: Schema and table-level progress reporting
- **Performance Metrics**: Timing, row counts, and resource utilization logging
- **Error Handling**: Detailed error logging with continuation capabilities

### Additional Requirements
- **Dry Run Mode**: Ability to analyze differences without performing copies
- **Resume Capability**: Handle interruptions gracefully with ability to resume from last successful point
- **Data Validation**: Post-copy validation to ensure data integrity
- **Rollback Planning**: Logging sufficient for rollback operations if needed
- **Configuration Validation**: Startup validation of configuration files and database connectivity

### Operational Considerations
- **Zero-Downtime**: Minimize impact on production systems during comparison operations
- **Audit Trail**: Complete audit logging of all copy operations for compliance
- **Resource Monitoring**: Built-in monitoring to prevent resource exhaustion
- **Graceful Shutdown**: Clean termination handling for operational maintenance windows

Would you like me to elaborate on any of these requirements, or should we proceed to discuss the architectural approach for implementing this tool?
