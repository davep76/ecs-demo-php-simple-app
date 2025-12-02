# Data Flow Diagrams

## Overview

This document provides detailed visualizations of data flow and component interactions within the ECS PHP Simple Demo Application. It covers request/response flows, inter-container communication, and system-level interactions.

## Table of Contents
- [HTTP Request/Response Flow](#http-requestresponse-flow)
- [Inter-Container Data Flow](#inter-container-data-flow)
- [Container Initialization Flow](#container-initialization-flow)
- [File System Operations](#file-system-operations)
- [ECS Service Deployment Flow](#ecs-service-deployment-flow)
- [Error Handling Flows](#error-handling-flows)

---

## HTTP Request/Response Flow

### Complete Request Lifecycle

```mermaid
sequenceDiagram
    autonumber
    participant Client as Web Browser
    participant LB as Load Balancer (Optional)
    participant ECS as ECS Task
    participant Apache as Apache Server
    participant PHP as PHP Runtime
    participant FS as File System
    participant Vol as Shared Volume
    
    Client->>LB: HTTP GET / request
    LB->>ECS: Forward to Task (Port 80)
    ECS->>Apache: Route to httpd process
    
    Apache->>Apache: Accept connection
    Apache->>Apache: Parse HTTP request
    Apache->>PHP: Execute index.php
    
    PHP->>PHP: Render HTML header
    PHP->>PHP: Execute phpversion()
    
    Note over PHP,Vol: Dynamic content generation
    PHP->>FS: Open /var/www/my-vol/date
    FS->>Vol: Access shared volume
    Vol-->>FS: Return file handle
    FS-->>PHP: File handle returned
    
    PHP->>FS: Read file content
    FS->>Vol: Read timestamp data
    Vol-->>FS: Return timestamp
    FS-->>PHP: Timestamp content
    
    PHP->>FS: Close file
    PHP->>Apache: Complete HTML response
    
    Apache->>Apache: Add HTTP headers
    Apache->>ECS: Send response
    ECS->>LB: Forward response
    LB->>Client: HTTP 200 OK with HTML
    
    Client->>Client: Render page
    Client->>LB: Request CSS assets
    LB->>ECS: GET /assets/css/bootstrap.min.css
    ECS->>Apache: Serve static file
    Apache-->>Client: Return CSS file
    
    Client->>LB: Request JS assets
    LB->>ECS: GET /assets/js/bootstrap.min.js
    ECS->>Apache: Serve static file
    Apache-->>Client: Return JS file
```

### Request Processing Detail

```mermaid
flowchart TD
    A[Incoming HTTP Request] --> B{Port 80 Open?}
    B -->|No| C[Connection Refused]
    B -->|Yes| D[Apache Accepts Connection]
    
    D --> E{Valid HTTP Request?}
    E -->|No| F[Return 400 Bad Request]
    E -->|Yes| G[Parse Request Path]
    
    G --> H{Request Type?}
    H -->|/ or /index.php| I[Execute PHP Script]
    H -->|/assets/*| J[Serve Static File]
    H -->|Other| K[Return 404 Not Found]
    
    I --> L[Initialize PHP Runtime]
    L --> M[Execute PHP Code]
    M --> N{File Read Success?}
    N -->|Yes| O[Include Timestamp]
    N -->|No| P[Show Error Message]
    
    O --> Q[Generate HTML]
    P --> Q
    J --> R[Read Static File]
    
    Q --> S[Add HTTP Headers]
    R --> S
    S --> T[Send Response to Client]
    T --> U[Log Request]
    U --> V[Close Connection]
    
    style A fill:#4CAF50
    style T fill:#2196F3
    style C fill:#F44336
    style F fill:#F44336
    style K fill:#F44336
    style P fill:#FF9800
```

---

## Inter-Container Data Flow

### Sidecar Pattern Implementation

```mermaid
graph TB
    subgraph "ECS Task Execution Environment"
        subgraph "BusyBox Container"
            A[Shell Script Loop]
            B[Date Command]
            C[File Write Operation]
        end
        
        subgraph "Shared Volume: my-vol"
            D["/var/www/my-vol/date"]
        end
        
        subgraph "Apache/PHP Container"
            E[PHP Application]
            F[File Read Operation]
            G[HTML Rendering]
        end
        
        A -->|Execute every 1s| B
        B -->|Generate timestamp| C
        C -->|Write to| D
        
        E -->|HTTP Request triggers| F
        F -->|Read from| D
        D -->|Return content| F
        F -->|Process data| G
        G -->|Display in page| H[HTTP Response]
    end
    
    style A fill:#90CAF9
    style D fill:#FFE082
    style E fill:#FF9800
    style H fill:#4CAF50
```

### Volume Data Synchronization

```mermaid
sequenceDiagram
    autonumber
    participant BB as BusyBox Container
    participant Kernel as Linux Kernel
    participant VFS as Virtual File System
    participant Vol as Host Volume
    participant PHP as PHP Container
    
    loop Every Second
        BB->>BB: Execute date command
        BB->>Kernel: write() syscall
        Kernel->>VFS: Write to /var/www/my-vol/date
        VFS->>Vol: Update file on volume
        Note over Vol: File metadata updated<br/>(mtime, size)
    end
    
    Note over PHP: User makes HTTP request
    PHP->>Kernel: open() syscall
    Kernel->>VFS: Open /var/www/my-vol/date
    VFS->>Vol: Access file
    Vol-->>VFS: Return file descriptor
    VFS-->>PHP: File handle
    
    PHP->>Kernel: read() syscall
    Kernel->>VFS: Read file content
    VFS->>Vol: Read data blocks
    Vol-->>VFS: Return data
    VFS-->>PHP: File content (timestamp)
    
    PHP->>Kernel: close() syscall
    Kernel->>VFS: Close file handle
    
    Note over PHP: Display timestamp in HTML
```

---

## Container Initialization Flow

### Task Startup Sequence

```mermaid
flowchart TD
    A[ECS Agent Receives Task] --> B[Pull Container Images]
    B --> C{Images Available?}
    C -->|No| D[Pull from Registry]
    C -->|Yes| E[Skip Pull]
    D --> E
    
    E --> F[Create Network Namespace]
    F --> G[Allocate Task Resources]
    
    G --> H[Create Host Volume: my-vol]
    H --> I[Initialize Volume Directory]
    
    I --> J[Start Container: simple-app]
    J --> K[Start Container: busybox]
    
    Note right of K: Containers start in parallel
    
    K --> L[Mount Volume in simple-app]
    K --> M[Mount Volume in busybox]
    
    L --> N[Execute: /usr/sbin/apache2 -D FOREGROUND]
    M --> O[Execute: sh -c while loop]
    
    N --> P{Apache Started?}
    P -->|Yes| Q[Health Check Pass]
    P -->|No| R[Container Exit]
    
    O --> S[BusyBox Writing Loop]
    
    Q --> T[Task Running State]
    S --> T
    
    R --> U[Task Failed]
    
    style T fill:#4CAF50
    style U fill:#F44336
    style B fill:#2196F3
```

### Apache Initialization Process

```mermaid
sequenceDiagram
    autonumber
    participant Docker as Docker Engine
    participant Container as Container Process
    participant Apache as Apache httpd
    participant System as System Resources
    
    Docker->>Container: Start container with entrypoint
    Container->>Container: Set environment variables<br/>APACHE_RUN_USER=apache<br/>APACHE_RUN_GROUP=apache
    
    Container->>Apache: Execute /usr/sbin/apache2 -D FOREGROUND
    Apache->>System: Check configuration files
    Apache->>System: Load Apache modules
    Apache->>System: Load PHP module
    
    Apache->>System: Bind to port 80
    System-->>Apache: Port bound successfully
    
    Apache->>System: Change process user to 'apache'
    Apache->>System: Initialize worker processes
    
    Apache->>System: Open log files
    System-->>Apache: Logs ready at /var/log/apache2/
    
    Apache->>Apache: Enter main event loop
    Note over Apache: Ready to accept connections
    
    Apache->>Docker: Container health: running
```

---

## File System Operations

### PHP File Read Operation Detail

```mermaid
flowchart TD
    A[PHP: fopen] --> B{File Exists?}
    B -->|No| C[Return false, trigger 'die']
    B -->|Yes| D[Open File Handle]
    
    D --> E[PHP: filesize]
    E --> F{Get File Size}
    F --> G[Return Size in Bytes]
    
    G --> H[PHP: fread]
    H --> I[Read 'size' Bytes from File]
    I --> J{Read Successful?}
    J -->|No| K[Return Empty String]
    J -->|Yes| L[Return File Content]
    
    L --> M[PHP: fclose]
    M --> N[Close File Handle]
    N --> O[Free System Resources]
    
    O --> P[Echo Content to Output Buffer]
    P --> Q[Content Rendered in HTML]
    
    C --> R[Display: Empty or Error]
    K --> R
    
    style A fill:#2196F3
    style Q fill:#4CAF50
    style C fill:#F44336
    style K fill:#FF9800
```

### Volume Mount and Access Pattern

```mermaid
graph TB
    subgraph "Host System"
        A[Docker Volume: my-vol]
        B[Host Directory]
    end
    
    subgraph "simple-app Container"
        C[Container Filesystem]
        D[Mount Point: /var/www/my-vol]
        E[PHP Process]
        F[Apache Process]
    end
    
    subgraph "busybox Container"
        G[Container Filesystem]
        H[Mount Point: /var/www/my-vol]
        I[Shell Process]
    end
    
    A -.->|bind mount| B
    B -->|mounted at| D
    B -->|mounted at| H
    
    D --> C
    H --> G
    
    E -->|reads from| D
    F -->|serves files from| D
    I -->|writes to| H
    
    style A fill:#FFE082
    style D fill:#90CAF9
    style H fill:#90CAF9
    style E fill:#FF9800
    style I fill:#64B5F6
```

---

## ECS Service Deployment Flow

### Complete Deployment Lifecycle

```mermaid
flowchart TD
    A[Developer Builds Image] --> B[Push to ECR/Registry]
    B --> C[Update Task Definition]
    C --> D[Create/Update ECS Service]
    
    D --> E[ECS Scheduler Triggered]
    E --> F{Capacity Available?}
    F -->|No| G[Wait for Capacity]
    F -->|Yes| H[Place Task on Instance]
    
    G --> F
    H --> I[ECS Agent Pulls Image]
    I --> J[Start Task Containers]
    
    J --> K{Health Check Enabled?}
    K -->|Yes| L[Run Health Checks]
    K -->|No| M[Mark Task as Running]
    
    L --> N{Health Check Pass?}
    N -->|No| O[Stop Task]
    N -->|Yes| M
    
    M --> P{Using Load Balancer?}
    P -->|Yes| Q[Register with Target Group]
    P -->|No| R[Task Active]
    
    Q --> S{Target Health Check Pass?}
    S -->|No| O
    S -->|Yes| T[Begin Receiving Traffic]
    
    T --> R
    O --> U[Task Terminated]
    R --> V[Monitor Task]
    
    style A fill:#2196F3
    style R fill:#4CAF50
    style U fill:#F44336
    style T fill:#8BC34A
```

### Rolling Deployment Strategy

```mermaid
sequenceDiagram
    autonumber
    participant User as Developer
    participant ECS as ECS Service
    participant Old as Old Task (v1)
    participant New as New Task (v2)
    participant LB as Load Balancer
    
    User->>ECS: Deploy new task definition
    ECS->>ECS: Calculate deployment configuration<br/>(Min: 100%, Max: 200%)
    
    Note over ECS,New: Start new task
    ECS->>New: Launch task with new definition
    New->>New: Container initialization
    New->>ECS: Report healthy status
    
    ECS->>LB: Register new task
    LB->>New: Health check
    New-->>LB: Health check passed
    
    Note over LB: Gradual traffic shift
    LB->>Old: Route 80% traffic
    LB->>New: Route 20% traffic
    
    ECS->>ECS: Monitor new task stability
    
    Note over ECS: After stability period
    LB->>Old: Route 50% traffic
    LB->>New: Route 50% traffic
    
    ECS->>ECS: Continue monitoring
    
    LB->>New: Route 100% traffic
    
    ECS->>Old: Stop old task
    Old->>Old: Graceful shutdown
    Old->>ECS: Task stopped
    
    ECS->>LB: Deregister old task
    
    Note over ECS,New: Deployment complete
```

---

## Error Handling Flows

### Container Failure Scenarios

```mermaid
flowchart TD
    A[Task Running] --> B{Container Health Status}
    
    B -->|Apache Container Fails| C[Essential Container Failed]
    B -->|BusyBox Container Fails| D[Non-Essential Container Failed]
    B -->|Both Healthy| E[Continue Normal Operation]
    
    C --> F[ECS Stops Entire Task]
    F --> G[Task Enters STOPPED State]
    G --> H{Service Auto-Restart?}
    H -->|Yes| I[Schedule New Task]
    H -->|No| J[Manual Intervention Required]
    
    I --> K[Deploy Replacement Task]
    K --> L{Task Starts Successfully?}
    L -->|Yes| E
    L -->|No| M[Exponential Backoff]
    M --> N{Retry Limit Reached?}
    N -->|No| I
    N -->|Yes| J
    
    D --> O[Log Warning]
    O --> P[Task Continues Running]
    P --> Q[Apache Still Serves Requests]
    Q --> R{Date File Exists?}
    R -->|Yes| S[Show Last Known Timestamp]
    R -->|No| T[PHP Shows Error/Empty]
    S --> E
    T --> E
    
    style C fill:#F44336
    style D fill:#FF9800
    style E fill:#4CAF50
    style J fill:#F44336
```

### PHP File Access Error Handling

```mermaid
sequenceDiagram
    autonumber
    participant User as Client Request
    participant PHP as PHP Runtime
    participant FS as File System
    participant Page as HTML Output
    
    User->>PHP: HTTP GET /
    PHP->>PHP: Execute index.php
    
    PHP->>FS: fopen("/var/www/my-vol/date", "r")
    
    alt File exists and readable
        FS-->>PHP: Return file handle
        PHP->>FS: filesize() and fread()
        FS-->>PHP: Return timestamp content
        PHP->>PHP: fclose()
        PHP->>Page: Echo timestamp in HTML
        Page-->>User: Full page with timestamp
    else File doesn't exist or not readable
        FS-->>PHP: Return false
        PHP->>PHP: Trigger die("") function
        PHP->>Page: Output nothing (empty string)
        Page-->>User: Page with empty timestamp section
    end
    
    Note over User,Page: Current implementation fails silently<br/>Improvement: Show meaningful error message
```

### Network Request Failure Flow

```mermaid
flowchart TD
    A[Client Initiates Request] --> B{Network Reachable?}
    B -->|No| C[Connection Timeout]
    B -->|Yes| D{Load Balancer Healthy?}
    
    D -->|No| E[502 Bad Gateway]
    D -->|Yes| F{Target Available?}
    
    F -->|No| G[503 Service Unavailable]
    F -->|Yes| H{Container Port Open?}
    
    H -->|No| I[Connection Refused]
    H -->|Yes| J[Apache Processes Request]
    
    J --> K{Apache Healthy?}
    K -->|No| L[500 Internal Server Error]
    K -->|Yes| M{PHP Execution Success?}
    
    M -->|No| N[PHP Fatal Error / 500]
    M -->|Yes| O[200 OK Response]
    
    C --> P[Client Retry Logic]
    E --> P
    G --> Q[ECS Restarts Task]
    I --> Q
    L --> R[Check Apache Logs]
    N --> R
    O --> S[Success]
    
    style S fill:#4CAF50
    style C fill:#F44336
    style E fill:#F44336
    style G fill:#F44336
    style I fill:#F44336
    style L fill:#F44336
    style N fill:#F44336
```

---

## Performance Data Flow

### Request Latency Breakdown

```mermaid
gantt
    title HTTP Request Processing Timeline
    dateFormat X
    axisFormat %L ms
    
    section Network
    Client to LB           :0, 10
    LB to ECS Task        :10, 15
    
    section Container
    ECS to Apache         :15, 17
    Apache Accept         :17, 20
    
    section Processing
    Apache Parse          :20, 25
    PHP Init              :25, 35
    File Open             :35, 38
    File Read             :38, 42
    File Close            :42, 43
    HTML Generation       :43, 50
    
    section Response
    Apache Headers        :50, 52
    Send to Client        :52, 70
    
    section Render
    Client Parse          :70, 85
    Asset Loading         :85, 200
```

### Throughput and Concurrency

```mermaid
graph LR
    A[Concurrent Requests] --> B[Apache MPM]
    B --> C{Worker Available?}
    C -->|Yes| D[Assign to Worker Thread]
    C -->|No| E[Queue Request]
    
    E --> F{Queue Full?}
    F -->|Yes| G[Return 503]
    F -->|No| E
    
    D --> H[Process Request]
    H --> I[PHP Execution]
    I --> J[File I/O]
    J --> K[Generate Response]
    K --> L[Send to Client]
    L --> M[Free Worker]
    M --> C
    
    style A fill:#2196F3
    style L fill:#4CAF50
    style G fill:#F44336
```

---

## Summary

This data flow documentation covers:

1. **HTTP Request/Response Flow**: Complete lifecycle from client to server and back
2. **Inter-Container Data Flow**: Sidecar pattern with shared volume communication
3. **Container Initialization**: Startup sequence and resource allocation
4. **File System Operations**: Detailed PHP file access patterns
5. **ECS Service Deployment**: Task placement and rolling updates
6. **Error Handling**: Failure scenarios and recovery mechanisms
7. **Performance Considerations**: Latency breakdown and concurrency management

These flows provide a comprehensive understanding of how data moves through the system, enabling better debugging, optimization, and operational management of the application.
