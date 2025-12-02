# Architecture Overview

## Application Structure

The **ecs-demo-php-simple-app** is a containerized PHP web application designed to demonstrate Amazon Elastic Container Service (ECS) deployment patterns. The application showcases multi-container orchestration with inter-container communication through shared volumes.

## High-Level Architecture

```mermaid
graph TB
    subgraph "Client Layer"
        A[Web Browser]
    end
    
    subgraph "AWS Cloud"
        subgraph "Amazon ECS Cluster"
            subgraph "ECS Task"
                B[Apache/PHP Container]
                C[BusyBox Container]
                D[Shared Volume]
                
                B -->|reads| D
                C -->|writes| D
            end
        end
    end
    
    A -->|HTTP Request :80| B
    B -->|HTTP Response| A
    
    style B fill:#FF9900
    style C fill:#146EB4
    style D fill:#232F3E
```

### Architecture Components

#### 1. **Web Application Container (simple-app)**
- **Base Image**: Amazon Linux 2
- **Web Server**: Apache HTTP Server (httpd)
- **Runtime**: PHP
- **Purpose**: Serves the web application and displays dynamic content
- **Resource Allocation**: 
  - CPU: 10 units
  - Memory: 500 MB
- **Port Exposure**: 80 (HTTP)

#### 2. **Sidecar Container (busybox)**
- **Base Image**: BusyBox
- **Purpose**: Generates timestamp data for the main application
- **Function**: Writes current date/time to shared volume every second
- **Resource Allocation**:
  - CPU: 10 units
  - Memory: 500 MB
- **Container Type**: Non-essential (can fail without affecting main app)

#### 3. **Shared Volume (my-vol)**
- **Type**: Host volume
- **Mount Path**: `/var/www/my-vol`
- **Purpose**: Enables inter-container communication
- **Data Flow**: BusyBox writes → Volume → PHP app reads

## AWS ECS Deployment Model

### Task Definition Architecture

```mermaid
graph LR
    subgraph "ECS Task Definition: console-sample-app"
        subgraph "Container 1: simple-app"
            A1[Apache/PHP Server]
            A2[Port 80]
            A3[Essential: true]
        end
        
        subgraph "Container 2: busybox"
            B1[Date Writer]
            B2[Essential: false]
        end
        
        subgraph "Shared Resources"
            C1[Volume: my-vol]
        end
        
        A1 --> C1
        B1 --> C1
    end
    
    style A1 fill:#FF9900
    style B1 fill:#146EB4
    style C1 fill:#232F3E
```

### Deployment Characteristics

#### Container Orchestration
- **Task Family**: `console-sample-app`
- **Launch Type**: Compatible with EC2 and Fargate
- **Container Count**: 2 (multi-container task)
- **Essential Container**: Only the PHP application container
- **Startup Order**: Containers start in parallel

#### Resource Management
- **Total CPU**: 20 units (10 per container)
- **Total Memory**: 1000 MB (500 MB per container)
- **Networking**: Bridge mode (host port mapping)
- **Volume Management**: Host-based volume binding

#### High Availability Considerations
- Non-essential sidecar allows main app to continue if date writer fails
- Lightweight resource footprint enables high task density
- Stateless design supports horizontal scaling

## Container Lifecycle

```mermaid
sequenceDiagram
    participant ECS as ECS Service
    participant Task as Task Scheduler
    participant Apache as Apache Container
    participant BusyBox as BusyBox Container
    participant Volume as Shared Volume
    
    ECS->>Task: Deploy Task Definition
    Task->>Volume: Create my-vol volume
    Task->>Apache: Start simple-app container
    Task->>BusyBox: Start busybox container
    
    loop Every Second
        BusyBox->>Volume: Write timestamp to /var/www/my-vol/date
    end
    
    Apache->>Apache: Start httpd server on port 80
    Apache->>Volume: Mount /var/www/my-vol
    
    Note over Apache,Volume: Container ready to serve requests
    
    Apache->>Volume: Read date file on request
    Apache->>Apache: Render PHP page with timestamp
```

## Scalability Model

### Horizontal Scaling
The application supports horizontal scaling through ECS service configuration:

- **Service Scaling**: Deploy multiple tasks across cluster
- **Load Distribution**: Use Application Load Balancer (ALB) for traffic distribution
- **Auto Scaling**: Configure service auto-scaling based on metrics:
  - CPU utilization
  - Memory utilization
  - Request count per target

### Scaling Considerations
- Each task is self-contained with its own volume
- No shared state between tasks (stateless design)
- Session management requires external store for multi-task deployments

## Security Architecture

### Network Security
- **Port Exposure**: Only port 80 exposed (HTTP)
- **VPC Integration**: Deploy tasks in private subnets with NAT gateway
- **Security Groups**: Control inbound/outbound traffic at task level

### Container Security
- **Base Image**: Amazon Linux 2 (AWS maintained)
- **Least Privilege**: Apache runs as `apache` user (non-root)
- **File Permissions**: Proper ownership configured (`apache:apache`)
- **Process Isolation**: Containers run in isolated namespaces

### Recommendations for Production
1. **HTTPS**: Add SSL/TLS termination at load balancer
2. **Secrets Management**: Use AWS Secrets Manager or Parameter Store
3. **IAM Roles**: Assign task roles for AWS service access
4. **Network Isolation**: Deploy in private subnets
5. **Image Scanning**: Enable ECR image scanning for vulnerabilities

## Monitoring and Observability

### Built-in Logging
- **Apache Logs**: Stored in `/var/log/apache2`
- **Container Logs**: Streamed to CloudWatch Logs (configure in task definition)
- **BusyBox Output**: Simple loop output for monitoring

### Recommended Monitoring
```mermaid
graph LR
    A[ECS Task] -->|Container Logs| B[CloudWatch Logs]
    A -->|Metrics| C[CloudWatch Metrics]
    B -->|Alerts| D[CloudWatch Alarms]
    C -->|Dashboards| E[CloudWatch Dashboard]
    
    style A fill:#FF9900
    style B fill:#146EB4
    style C fill:#146EB4
    style D fill:#FF9900
    style E fill:#232F3E
```

### Key Metrics to Monitor
- Task CPU utilization
- Task memory utilization
- Container restart count
- HTTP response codes
- Request latency
- Active connection count

## Infrastructure Requirements

### AWS Services
- **Amazon ECS**: Container orchestration
- **Amazon ECR**: Container image registry (optional)
- **Amazon EC2** or **AWS Fargate**: Compute for tasks
- **Amazon VPC**: Network isolation
- **IAM**: Access control and task roles
- **CloudWatch**: Logging and monitoring

### Minimum Cluster Requirements
- **EC2 Launch Type**:
  - Instance type: t2.micro or larger
  - Available memory: ≥1 GB
  - Available CPU: ≥20 units
  
- **Fargate Launch Type**:
  - Task CPU: 0.25 vCPU (minimum)
  - Task Memory: 0.5 GB (minimum)

## Design Patterns Demonstrated

### 1. **Sidecar Pattern**
The BusyBox container acts as a sidecar, providing supplementary functionality (timestamp generation) to the main application without modifying its code.

### 2. **Shared Volume Communication**
Demonstrates inter-container communication through filesystem-based data sharing, suitable for simple data exchange scenarios.

### 3. **Essential vs Non-Essential Containers**
Shows how to configure container criticality - main app continues running even if sidecar fails.

### 4. **Containerized Web Application**
Traditional LAMP-style application modernized with container technology for cloud deployment.

## Deployment Topology Options

### Single Task Deployment
```mermaid
graph TB
    A[Application Load Balancer] --> B[ECS Task 1]
    B --> C[Target Group]
    
    style A fill:#FF9900
    style B fill:#146EB4
```

### Multi-Task Deployment
```mermaid
graph TB
    A[Application Load Balancer] --> B[Target Group]
    B --> C[ECS Task 1]
    B --> D[ECS Task 2]
    B --> E[ECS Task 3]
    
    style A fill:#FF9900
    style B fill:#232F3E
    style C fill:#146EB4
    style D fill:#146EB4
    style E fill:#146EB4
```

### Multi-AZ High Availability
```mermaid
graph TB
    A[Application Load Balancer] --> B[Target Group]
    
    subgraph "Availability Zone 1"
        B --> C[ECS Task 1]
        B --> D[ECS Task 2]
    end
    
    subgraph "Availability Zone 2"
        B --> E[ECS Task 3]
        B --> F[ECS Task 4]
    end
    
    style A fill:#FF9900
    style B fill:#232F3E
    style C fill:#146EB4
    style D fill:#146EB4
    style E fill:#146EB4
    style F fill:#146EB4
```

## Technology Stack

| Layer | Technology | Version/Details |
|-------|-----------|-----------------|
| Operating System | Amazon Linux | 2 |
| Web Server | Apache HTTP Server | httpd from Amazon Linux 2 repos |
| Programming Language | PHP | Default version from Amazon Linux 2 |
| Container Runtime | Docker | Compatible with Docker API |
| Orchestration | Amazon ECS | AWS managed service |
| Utility Container | BusyBox | Latest from Docker Hub |
| Frontend Framework | Bootstrap | 2.x (included in assets) |

## Cost Optimization

### Resource Efficiency
- **Right-Sizing**: Minimal resource allocation (10 CPU units, 500 MB per container)
- **Fargate Spot**: Consider Fargate Spot for development/test environments
- **Task Density**: Small footprint allows multiple tasks per EC2 instance

### Cost Factors
- Compute (EC2 instances or Fargate pricing)
- Data transfer (outbound traffic)
- CloudWatch Logs storage
- Load balancer hours (if used)

### Optimization Recommendations
1. Use Fargate Spot for non-production workloads (70% savings)
2. Implement task auto-scaling to match demand
3. Configure log retention policies to manage storage costs
4. Use reserved capacity for predictable workloads

## Future Enhancement Opportunities

### Application Improvements
- Add health check endpoint for better monitoring
- Implement graceful shutdown handling
- Add application-level metrics
- Upgrade to PHP 8.x for performance
- Migrate to modern frontend framework

### Infrastructure Enhancements
- Implement Blue/Green deployments
- Add X-Ray tracing for request monitoring
- Integrate with AWS App Mesh for service mesh capabilities
- Implement CI/CD pipeline with CodePipeline
- Add WAF for web application firewall protection

### Operational Improvements
- Automate deployments with Infrastructure as Code (CloudFormation/Terraform)
- Implement automated backups and disaster recovery
- Add chaos engineering for resilience testing
- Implement comprehensive alerting strategy
