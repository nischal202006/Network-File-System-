# Network File System (NFS)

**Author:** G Nischal  
**Roll No:** 2024102070  

This project implements a robust, distributed file system designed to allow multiple clients to seamlessly interact with storage servers orchestrated by a central naming server. It supports essential file system operations such as file creation, deletion, copying, reading, and writing, while prioritizing data integrity, synchronization, and fault tolerance through automated backups.

## System Architecture Overview

The architecture consists of three primary components:
- **Clients (`cl.c`)**: Interface for users to issue file system commands.
- **Naming Server (`ns.c`)**: The central coordinator that directs client requests to the appropriate storage servers.
- **Storage Servers (`ss.c`)**: Distributed nodes responsible for actual file storage and operations.

## Key Features

### 1. Comprehensive File & Directory Operations
- Support for creating, deleting, copying, reading, and writing both files and directories.
- Configurable writes: Supports both synchronous and asynchronous writes.

### 2. Fault Tolerance & Automated Backups
- Automatic replication of files to two additional storage servers to ensure data redundancy.
- Dynamic management of backup paths for high availability.

### 3. Efficient Path Management
- Built-in capabilities to list all accessible paths from the root directory.
- Utilizes an optimized Trie-based data structure for fast path resolution and management.

### 4. Robust Client-Server Communication
- Clients dynamically locate storage servers by querying the naming server.
- Reliable communication implemented over standard TCP sockets.

### 5. Advanced Error Handling
- Gracefully handles invalid paths, unavailable server nodes, and network timeout scenarios.
- Returns intuitive and actionable error messages defined in `errors.h`.

### 6. High Concurrency & Thread Safety
- Multi-threaded architecture designed to handle numerous simultaneous client requests.
- Strict synchronization utilizing mutex locks and condition variables to prevent race conditions.

### 7. Performance Optimization
- Implements a caching mechanism for frequently accessed paths, significantly reducing lookup latency and improving overall system throughput.

### 8. System Health Monitoring
- The Naming Server conducts periodic health checks (heartbeats) on Storage Servers to guarantee system availability and trigger failovers if necessary.

## System Design Assumptions & Constraints

1. **File/Directory Conflicts**: The source file/directory being copied must not have naming conflicts with existing destination entities.
2. **Accessible Paths**: The `LIST_ALL_ACCESSIBLE_PATHS` function enumerates all paths relative to the designated root directory.
3. **Write Configuration (`WRITE PATH DATA ASYN_FLAG`)**: 
   - Flag `1`: Enforces a synchronous write.
   - Flag `0`: Delegates the decision to the storage server (threshold for asynchronous writes is set at 1MB of data).
4. **Copy Operation Limits**: Restricted to compatible entity types (files-to-files, directories-to-directories). Cannot occur if a client is simultaneously writing to the target file.
5. **Port Allocation**: All client-facing ports on the storage servers are strictly unique.
6. **Streaming Exclusions**: Large streaming data (e.g., audio/video files) are excluded from the automated backup mechanism to conserve bandwidth and storage.
7. **Server Identification**: Storage servers are uniquely identified by a combination of their naming server port and client communication port.
8. **Backup Scope**: Backup mechanisms are not triggered on write operations since direct acknowledgments are not routed back to the naming server post-write.
9. **Timeout Thresholds**: The system enforces a 5-second timeout for acknowledgments. After this period, a timeout warning is issued, though the underlying request is not forcibly terminated.
