# Technical Documentation

## Table of Contents
- [Application Components](#application-components)
- [Deployment Architecture](#deployment-architecture)
- [Configuration and Environment Setup](#configuration-and-environment-setup)
- [Key Features and Functionality](#key-features-and-functionality)
- [Dependencies and External Integrations](#dependencies-and-external-integrations)

---

## Application Components

### 1. Web Application Container (simple-app)

#### Component Overview
The primary container running the PHP web application with Apache HTTP Server.

#### Technology Stack
- **Operating System**: Amazon Linux 2
- **Web Server**: Apache HTTP Server (httpd)
- **Runtime**: PHP (bundled with Amazon Linux 2)
- **Base Image**: `amazonlinux:2`

#### Directory Structure
```
/var/www/
├── html/                      # Web application root
│   ├── index.php             # Main application entry point
│   └── assets/               # Static assets
│       ├── css/              # Bootstrap CSS files
│       │   ├── bootstrap.min.css
│       │   └── bootstrap-responsive.min.css
│       └── js/               # JavaScript files
│           └── bootstrap.min.js
└── my-vol/                   # Shared volume mount point
    └── date                  # Timestamp file (written by sidecar)
```

#### Responsibilities
1. **HTTP Request Handling**: Accept and process HTTP requests on port 80
2. **PHP Execution**: Execute PHP code for dynamic content generation
3. **Static File Serving**: Serve CSS, JavaScript, and other static assets
4. **Data Display**: Read and display timestamp from shared volume
5. **Logging**: Generate Apache access and error logs

#### Configuration Details

**Environment Variables:**
```bash
APACHE_RUN_USER=apache
APACHE_RUN_GROUP=apache
APACHE_LOG_DIR=/var/log/apache2
```

**Exposed Ports:**
- Port 80 (HTTP) - Mapped to host port 80

**File Ownership:**
```bash
Owner: apache:apache
Path: /var/www/*
```

**Entry Point:**
```bash
/usr/sbin/apache2 -D FOREGROUND
```

#### Resource Allocation
- **CPU**: 10 CPU units (0.01 vCPU)
- **Memory**: 500 MB
- **Essential**: Yes (task fails if this container stops)

### 2. Sidecar Container (busybox)

#### Component Overview
A lightweight utility container that generates timestamp data for the main application.

#### Technology Stack
- **Base Image**: `busybox` (minimal Unix utilities)
- **Shell**: sh (Bourne shell)

#### Responsibilities
1. **Timestamp Generation**: Execute `date` command every second
2. **File Writing**: Write timestamp to shared volume
3. **Continuous Operation**: Run indefinitely in a loop

#### Script Logic
```bash
/bin/sh -c "while true; do /bin/date > /var/www/my-vol/date; sleep 1; done"
```

**Breakdown:**
- `while true`: Infinite loop
- `date`: Generate current timestamp
- `> /var/www/my-vol/date`: Overwrite file with new timestamp
- `sleep 1`: Wait 1 second before next iteration

#### Resource Allocation
- **CPU**: 10 CPU units (0.01 vCPU)
- **Memory**: 500 MB
- **Essential**: No (task continues if this container fails)

#### Volume Access
Inherits volumes from `simple-app` container via `volumesFrom` configuration.

### 3. Shared Volume (my-vol)

#### Volume Configuration
- **Name**: my-vol
- **Type**: Host volume (empty host path)
- **Purpose**: Inter-container communication

#### Mount Points
| Container | Mount Path | Access |
|-----------|-----------|---------|
| simple-app | /var/www/my-vol | Read |
| busybox | /var/www/my-vol | Write |

#### Data Characteristics
- **File**: `/var/www/my-vol/date`
- **Format**: Plain text timestamp
- **Update Frequency**: Every 1 second
- **Size**: ~30 bytes (typical date string)
- **Example Content**: `Mon Dec  2 22:18:44 UTC 2025`

### 4. Frontend Components

#### Bootstrap Framework
- **Version**: 2.x (legacy version)
- **Components Used**:
  - Grid system for responsive layout
  - Hero unit for main content display
  - Typography and styling utilities

#### HTML Structure
```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <!-- Meta tags, CSS imports -->
  </head>
  <body>
    <div class="container">
      <div class="hero-unit">
        <!-- Application content -->
      </div>
    </div>
    <!-- JavaScript imports -->
  </body>
</html>
```

#### Styling
- **Background**: Dark (#333)
- **Layout**: Centered container with top margin
- **Responsive**: Bootstrap-responsive.min.css for mobile support

#### External Dependencies
- jQuery 1.8.3 (loaded from Google CDN)
- Bootstrap JavaScript plugins

---

## Deployment Architecture

### Container Registry

#### Image Storage Options

**Option 1: Amazon Elastic Container Registry (ECR)**
```bash
# Build image
docker build -t ecs-demo-php-simple-app .

# Tag for ECR
docker tag ecs-demo-php-simple-app:latest \
  <account-id>.dkr.ecr.<region>.amazonaws.com/ecs-demo-php-simple-app:latest

# Login to ECR
aws ecr get-login-password --region <region> | \
  docker login --username AWS --password-stdin \
  <account-id>.dkr.ecr.<region>.amazonaws.com

# Push image
docker push <account-id>.dkr.ecr.<region>.amazonaws.com/ecs-demo-php-simple-app:latest
```

**Option 2: Docker Hub**
```bash
# Build and tag
docker build -t <username>/ecs-demo-php-simple-app:latest .

# Login
docker login

# Push
docker push <username>/ecs-demo-php-simple-app:latest
```

### ECS Cluster Setup

#### Cluster Types

**1. EC2 Launch Type**

Infrastructure managed by you. Provides more control but requires instance management.

```bash
# Create cluster
aws ecs create-cluster --cluster-name ecs-demo-cluster

# Launch EC2 instances with ECS-optimized AMI
# Instances auto-register with cluster via ECS agent
```

**Requirements:**
- ECS-optimized AMI
- IAM role for EC2 instance (ecsInstanceRole)
- Security group allowing inbound on port 80
- User data script to register with cluster

**2. Fargate Launch Type**

Serverless compute for containers. AWS manages infrastructure.

```bash
# Create cluster
aws ecs create-cluster \
  --cluster-name ecs-demo-cluster \
  --capacity-providers FARGATE FARGATE_SPOT
```

**Requirements:**
- Task definition must specify networkMode: awsvpc
- Each task gets own ENI
- Specify subnet and security group in task configuration

### Task Definition Registration

#### Using AWS CLI

```bash
# Register task definition
aws ecs register-task-definition \
  --cli-input-json file://simple-app-task-def.json
```

#### Task Definition Components

```json
{
  "family": "console-sample-app",
  "networkMode": "bridge",  // or "awsvpc" for Fargate
  "requiresCompatibilities": ["EC2"],  // or ["FARGATE"]
  "cpu": "256",  // Task-level CPU (Fargate)
  "memory": "512",  // Task-level memory (Fargate)
  "containerDefinitions": [ /* ... */ ],
  "volumes": [ /* ... */ ]
}
```

### Service Deployment

#### Create ECS Service

**Without Load Balancer:**
```bash
aws ecs create-service \
  --cluster ecs-demo-cluster \
  --service-name ecs-demo-service \
  --task-definition console-sample-app:1 \
  --desired-count 2 \
  --launch-type EC2
```

**With Application Load Balancer:**
```bash
aws ecs create-service \
  --cluster ecs-demo-cluster \
  --service-name ecs-demo-service \
  --task-definition console-sample-app:1 \
  --desired-count 2 \
  --launch-type EC2 \
  --load-balancers \
    targetGroupArn=arn:aws:elasticloadbalancing:...,\
    containerName=simple-app,\
    containerPort=80
```

### Network Architecture

#### VPC Configuration

```mermaid
graph TB
    subgraph "VPC: 10.0.0.0/16"
        subgraph "Public Subnet: 10.0.1.0/24"
            ALB[Application Load Balancer]
            NAT[NAT Gateway]
        end
        
        subgraph "Private Subnet: 10.0.2.0/24"
            ECS1[ECS Task 1]
            ECS2[ECS Task 2]
        end
        
        subgraph "Private Subnet: 10.0.3.0/24"
            ECS3[ECS Task 3]
            ECS4[ECS Task 4]
        end
    end
    
    Internet((Internet)) --> ALB
    ALB --> ECS1
    ALB --> ECS2
    ALB --> ECS3
    ALB --> ECS4
    
    ECS1 --> NAT
    ECS2 --> NAT
    NAT --> Internet
    
    style ALB fill:#FF9900
    style NAT fill:#FF9900
    style ECS1 fill:#146EB4
    style ECS2 fill:#146EB4
    style ECS3 fill:#146EB4
    style ECS4 fill:#146EB4
```

#### Security Groups

**Load Balancer Security Group:**
```
Inbound:
  - Port 80 (HTTP) from 0.0.0.0/0
  - Port 443 (HTTPS) from 0.0.0.0/0

Outbound:
  - All traffic to ECS Security Group
```

**ECS Task Security Group:**
```
Inbound:
  - Port 80 from Load Balancer Security Group
  - Port 80 from VPC CIDR (for internal access)

Outbound:
  - Port 443 to 0.0.0.0/0 (for external APIs)
  - All traffic within VPC
```

### Infrastructure Requirements

#### Minimum Requirements

**EC2 Launch Type:**
- **Instance Type**: t2.micro (1 vCPU, 1 GB RAM) minimum
- **ECS Agent**: Version 1.29.0 or later
- **Docker**: Version 19.03.0 or later
- **Available Ports**: 80, ECS agent port (51678)

**Fargate Launch Type:**
- **Task CPU**: 0.25 vCPU (256 CPU units) minimum
- **Task Memory**: 0.5 GB (512 MB) minimum
- **Platform Version**: LATEST (1.4.0+)

#### IAM Roles

**ECS Task Role (for application):**
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Service": "ecs-tasks.amazonaws.com"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

**ECS Task Execution Role (for container management):**
- Managed Policy: `AmazonECSTaskExecutionRolePolicy`
- Permissions: Pull images from ECR, write to CloudWatch Logs

**ECS Instance Role (EC2 launch type only):**
- Managed Policy: `AmazonEC2ContainerServiceforEC2Role`
- Permissions: Register with cluster, report metrics

### Load Balancer Configuration

#### Application Load Balancer Setup

**Target Group:**
```
Protocol: HTTP
Port: 80
Health Check Path: /
Health Check Interval: 30 seconds
Healthy Threshold: 2
Unhealthy Threshold: 3
Timeout: 5 seconds
```

**Listener Rules:**
```
Protocol: HTTP
Port: 80
Default Action: Forward to target group
```

**Integration with ECS:**
- Dynamic port mapping (EC2 launch type)
- Automatic target registration/deregistration
- Connection draining: 300 seconds

---

## Configuration and Environment Setup

### Local Development Setup

#### Prerequisites
```bash
# Required software
- Docker 19.03+
- Docker Compose (optional)
- AWS CLI 2.0+
- Git
```

#### Build and Run Locally

**Step 1: Clone Repository**
```bash
git clone https://github.com/davep76/ecs-demo-php-simple-app.git
cd ecs-demo-php-simple-app
```

**Step 2: Build Docker Image**
```bash
docker build -t ecs-demo-php-simple-app:local .
```

**Step 3: Create Volume**
```bash
docker volume create my-vol
```

**Step 4: Run BusyBox Container**
```bash
docker run -d \
  --name busybox-date \
  -v my-vol:/var/www/my-vol \
  busybox \
  sh -c "while true; do date > /var/www/my-vol/date; sleep 1; done"
```

**Step 5: Run Application Container**
```bash
docker run -d \
  --name simple-app \
  -p 8080:80 \
  -v my-vol:/var/www/my-vol \
  ecs-demo-php-simple-app:local
```

**Step 6: Test Application**
```bash
curl http://localhost:8080
# or open browser to http://localhost:8080
```

#### Docker Compose Setup

Create `docker-compose.yml`:
```yaml
version: '3.8'

services:
  simple-app:
    build: .
    ports:
      - "8080:80"
    volumes:
      - shared-vol:/var/www/my-vol
    depends_on:
      - busybox

  busybox:
    image: busybox
    volumes:
      - shared-vol:/var/www/my-vol
    command: sh -c "while true; do date > /var/www/my-vol/date; sleep 1; done"

volumes:
  shared-vol:
```

**Run with Docker Compose:**
```bash
docker-compose up -d
docker-compose logs -f
```

### AWS Environment Setup

#### Step-by-Step Deployment

**1. Create ECR Repository**
```bash
aws ecr create-repository \
  --repository-name ecs-demo-php-simple-app \
  --region us-east-1
```

**2. Build and Push Image**
```bash
# Get ECR login
aws ecr get-login-password --region us-east-1 | \
  docker login --username AWS --password-stdin \
  <account-id>.dkr.ecr.us-east-1.amazonaws.com

# Build
docker build -t ecs-demo-php-simple-app .

# Tag
docker tag ecs-demo-php-simple-app:latest \
  <account-id>.dkr.ecr.us-east-1.amazonaws.com/ecs-demo-php-simple-app:latest

# Push
docker push <account-id>.dkr.ecr.us-east-1.amazonaws.com/ecs-demo-php-simple-app:latest
```

**3. Create ECS Cluster**
```bash
aws ecs create-cluster --cluster-name ecs-demo-cluster
```

**4. Update Task Definition**

Modify `simple-app-task-def.json` to use your ECR image:
```json
{
  "image": "<account-id>.dkr.ecr.us-east-1.amazonaws.com/ecs-demo-php-simple-app:latest"
}
```

**5. Register Task Definition**
```bash
aws ecs register-task-definition \
  --cli-input-json file://simple-app-task-def.json
```

**6. Create Service**
```bash
aws ecs create-service \
  --cluster ecs-demo-cluster \
  --service-name ecs-demo-service \
  --task-definition console-sample-app \
  --desired-count 1 \
  --launch-type FARGATE \  # or EC2
  --network-configuration "awsvpcConfiguration={subnets=[subnet-xxx],securityGroups=[sg-xxx],assignPublicIp=ENABLED}"
```

### Environment Variables

#### Apache Configuration
Set in Dockerfile:
```dockerfile
ENV APACHE_RUN_USER apache
ENV APACHE_RUN_GROUP apache
ENV APACHE_LOG_DIR /var/log/apache2
```

#### Task Definition Environment Variables
Add to container definition:
```json
"environment": [
  {
    "name": "APP_ENV",
    "value": "production"
  },
  {
    "name": "LOG_LEVEL",
    "value": "info"
  }
]
```

#### Secrets Management
Use AWS Secrets Manager or Parameter Store:
```json
"secrets": [
  {
    "name": "DB_PASSWORD",
    "valueFrom": "arn:aws:secretsmanager:region:account:secret:prod/db/password"
  }
]
```

### Logging Configuration

#### CloudWatch Logs Setup

Add to task definition:
```json
"logConfiguration": {
  "logDriver": "awslogs",
  "options": {
    "awslogs-group": "/ecs/ecs-demo-php-simple-app",
    "awslogs-region": "us-east-1",
    "awslogs-stream-prefix": "ecs"
  }
}
```

Create log group:
```bash
aws logs create-log-group \
  --log-group-name /ecs/ecs-demo-php-simple-app
```

#### Log Retention
```bash
aws logs put-retention-policy \
  --log-group-name /ecs/ecs-demo-php-simple-app \
  --retention-in-days 7
```

### Health Checks

#### Container Health Check
Add to task definition:
```json
"healthCheck": {
  "command": ["CMD-SHELL", "curl -f http://localhost/ || exit 1"],
  "interval": 30,
  "timeout": 5,
  "retries": 3,
  "startPeriod": 60
}
```

#### Load Balancer Health Check
Configured in target group (see Load Balancer section).

---

## Key Features and Functionality

### 1. Dynamic Content Generation

**Feature**: Display server-side PHP version
```php
<?php echo phpversion(); ?>
```

**Output**: Shows the PHP version running in the container (e.g., "5.4.16")

### 2. Real-Time Timestamp Display

**Feature**: Display continuously updating timestamp from sidecar container

**Implementation**:
```php
<?php
  $myfile = fopen("/var/www/my-vol/date", "r") or die("");
  echo fread($myfile, filesize("/var/www/my-vol/date"));
  fclose($myfile);
?>
```

**Behavior**:
- Reads timestamp file generated by busybox container
- Updates every second (busybox refresh rate)
- Page refresh shows new timestamp

### 3. Responsive Web Interface

**Features**:
- Bootstrap responsive grid system
- Mobile-friendly layout
- Clean, professional design
- Dark theme background

**Browser Compatibility**:
- Modern browsers (Chrome, Firefox, Safari, Edge)
- Internet Explorer 9+ (with html5shim polyfill)

### 4. Multi-Container Orchestration

**Feature**: Demonstrates sidecar pattern with two containers working together

**Benefits**:
- Separation of concerns (web serving vs. data generation)
- Independent container lifecycle management
- Shared state through volume

### 5. Static Asset Serving

**Feature**: Serves CSS and JavaScript files for frontend functionality

**Assets Included**:
- Bootstrap 2.x CSS (including responsive styles)
- Bootstrap 2.x JavaScript plugins
- jQuery 1.8.3 (from CDN)

### 6. Container Health Monitoring

**Feature**: Built-in health indicators

**Indicators**:
- Apache process running (essential for task)
- Successful HTTP responses (200 OK)
- File system access working (timestamp display)

### 7. Scalability

**Feature**: Stateless design allows horizontal scaling

**Scaling Capabilities**:
- Deploy multiple tasks across cluster
- Use service auto-scaling based on metrics
- Support for thousands of concurrent connections with proper resource allocation

### 8. Educational Demonstration

**Feature**: Comprehensive example of AWS ECS concepts

**Concepts Demonstrated**:
- Multi-container tasks
- Volume sharing
- Essential vs. non-essential containers
- Container networking
- Image building and deployment
- Task definitions and services

---

## Dependencies and External Integrations

### Runtime Dependencies

#### Operating System Packages
Installed in Dockerfile:
```dockerfile
RUN yum install -y \
    curl \
    httpd \
    php \
 && ln -s /usr/sbin/httpd /usr/sbin/apache2
```

**Package Details**:
- **curl**: HTTP client for health checks and debugging
- **httpd**: Apache HTTP Server 2.4.x
- **php**: PHP runtime (version from Amazon Linux 2 repos, typically 5.4.x)

#### System Libraries
Automatically included with above packages:
- Apache modules (mod_php, mod_mime, etc.)
- PHP extensions (standard library)
- SSL/TLS libraries (OpenSSL)

### Frontend Dependencies

#### Bootstrap Framework
- **Version**: 2.3.2 (included in assets)
- **License**: Apache License 2.0
- **Files**:
  - `bootstrap.min.css` (~100 KB)
  - `bootstrap-responsive.min.css` (~16 KB)
  - `bootstrap.min.js` (~30 KB)

#### jQuery
- **Version**: 1.8.3
- **Source**: Google CDN
- **URL**: `//ajax.googleapis.com/ajax/libs/jquery/1.8.3/jquery.min.js`
- **License**: MIT License

**Note**: CDN dependency requires internet access from container. Consider hosting locally for air-gapped environments.

### Container Images

#### Base Images
1. **amazonlinux:2**
   - Source: Docker Hub (official AWS image)
   - Size: ~163 MB
   - Maintained by: AWS

2. **busybox**
   - Source: Docker Hub (official image)
   - Size: ~1.24 MB
   - Version: Latest (minimal Unix utilities)

### AWS Service Dependencies

#### Required Services
- **Amazon ECS**: Container orchestration
- **Amazon ECR** (optional): Container image registry
- **IAM**: Authentication and authorization
- **CloudWatch Logs** (optional): Log aggregation

#### Optional Services
- **Application Load Balancer**: Traffic distribution
- **Auto Scaling**: Dynamic capacity management
- **VPC**: Network isolation
- **Route 53**: DNS management
- **Certificate Manager**: SSL/TLS certificates
- **Secrets Manager**: Secrets storage
- **Systems Manager Parameter Store**: Configuration management

### Network Dependencies

#### Outbound Connections
From containers (if internet access available):
- Docker Hub (image pulls)
- Amazon ECR (image pulls)
- Google CDN (jQuery loading)
- AWS API endpoints (for task role credentials)

#### Inbound Connections
To containers:
- Port 80 (HTTP) from clients/load balancer

### Build Dependencies

#### Docker Build Requirements
- Docker Engine 19.03+
- Network access to pull base images
- Sufficient disk space (~500 MB for build context)

#### Development Tools
Optional for local development:
- Git (source control)
- AWS CLI (AWS resource management)
- Text editor or IDE
- Web browser (testing)
- curl or wget (API testing)

### Version Matrix

| Component | Version | Source |
|-----------|---------|--------|
| Amazon Linux | 2 | Docker Hub |
| Apache HTTP Server | 2.4.x | Amazon Linux repos |
| PHP | 5.4.x | Amazon Linux repos |
| BusyBox | latest | Docker Hub |
| Bootstrap | 2.3.2 | Included in repo |
| jQuery | 1.8.3 | Google CDN |
| Docker | 19.03+ | Host system |
| AWS CLI | 2.0+ | Development machine |

### External Integrations

#### Monitoring Integrations
- **CloudWatch**: Metrics and logs
- **X-Ray** (optional): Distributed tracing
- **Third-party APM**: Datadog, New Relic, etc.

#### CI/CD Integrations
- **AWS CodePipeline**: Automated deployments
- **AWS CodeBuild**: Image building
- **GitHub Actions**: CI/CD workflows
- **Jenkins**: Custom pipelines
- **GitLab CI**: Integrated DevOps

#### Observability Integrations
- **Prometheus**: Metrics collection
- **Grafana**: Visualization
- **ELK Stack**: Log analysis
- **Splunk**: Enterprise log management

### Security Dependencies

#### Image Scanning
- **AWS ECR Image Scanning**: Vulnerability detection
- **Docker Scout** (optional): Security insights
- **Trivy** (optional): Open-source scanning

#### Runtime Security
- **AWS GuardDuty**: Threat detection
- **AWS Security Hub**: Security posture management
- **Falco** (optional): Runtime security monitoring

### Dependency Management

#### Updating Dependencies

**Update OS Packages:**
```dockerfile
RUN yum update -y && \
    yum install -y curl httpd php
```

**Update Base Image:**
```dockerfile
FROM amazonlinux:2.0.20231218.0  # Pin specific version
```

**Update Frontend Libraries:**
Replace files in `src/assets/` directory with newer versions.

#### Security Patch Management
- Monitor AWS security bulletins
- Regularly rebuild images with latest base image
- Enable automated security scanning
- Subscribe to CVE notifications

---

## Troubleshooting Guide

### Common Issues

#### Issue: Container Won't Start
**Symptoms**: Task immediately goes to STOPPED state

**Diagnosis**:
```bash
aws ecs describe-tasks \
  --cluster ecs-demo-cluster \
  --tasks <task-arn>
```

**Common Causes**:
- Image pull failure (check ECR permissions)
- Port already in use
- Insufficient resources
- Invalid entry point command

#### Issue: Application Not Accessible
**Symptoms**: Connection timeout or refused

**Checks**:
1. Verify security group allows port 80
2. Check task public IP (if no load balancer)
3. Verify container is running: `docker ps`
4. Check Apache logs: `docker logs <container-id>`

#### Issue: Timestamp Not Updating
**Symptoms**: Date shows empty or old value

**Diagnosis**:
```bash
# Check busybox container status
docker ps -a | grep busybox

# Check volume mount
docker inspect simple-app | grep -A 10 Mounts

# Manually check file
docker exec simple-app cat /var/www/my-vol/date
```

**Solution**: Restart busybox container or entire task

### Performance Tuning

#### Apache Configuration
Create custom httpd.conf for optimization:
- Adjust MaxRequestWorkers
- Enable KeepAlive
- Configure caching headers
- Enable gzip compression

#### Resource Allocation
Adjust based on load testing:
```json
"cpu": 256,  // Increase for high traffic
"memory": 512  // Increase if memory pressure detected
```

---

## Best Practices

### Development
1. Use `.dockerignore` to exclude unnecessary files
2. Pin specific image versions in production
3. Implement health check endpoints
4. Use multi-stage builds for optimization

### Deployment
1. Use blue/green or rolling deployments
2. Implement proper health checks
3. Configure auto-scaling policies
4. Use infrastructure as code (CloudFormation/Terraform)

### Security
1. Run containers as non-root user
2. Use secrets management for sensitive data
3. Enable image scanning
4. Implement least-privilege IAM policies
5. Use private subnets for tasks

### Monitoring
1. Enable CloudWatch Container Insights
2. Set up alerts for critical metrics
3. Implement distributed tracing
4. Monitor costs with Cost Explorer

---

## Additional Resources

### Documentation
- [AWS ECS Documentation](https://docs.aws.amazon.com/ecs/)
- [Docker Documentation](https://docs.docker.com/)
- [Apache HTTP Server Documentation](https://httpd.apache.org/docs/)
- [PHP Manual](https://www.php.net/manual/)

### Tutorials
- [AWS ECS Docker Basics](http://docs.aws.amazon.com/AmazonECS/latest/developerguide/docker-basics.html)
- [ECS Workshop](https://ecsworkshop.com/)

### Tools
- [AWS CLI Reference](https://awscli.amazonaws.com/v2/documentation/api/latest/reference/ecs/index.html)
- [Docker Compose](https://docs.docker.com/compose/)
- [ECS CLI](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/ECS_CLI.html)
