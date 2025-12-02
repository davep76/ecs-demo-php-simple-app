# Amazon ECS PHP Simple Demo App

A containerized PHP web application demonstrating multi-container orchestration patterns on Amazon Elastic Container Service (ECS). This application showcases the sidecar pattern with shared volume communication between containers.

![License](https://img.shields.io/badge/license-Apache%202.0-blue.svg)
![Docker](https://img.shields.io/badge/docker-19.03%2B-blue.svg)
![AWS ECS](https://img.shields.io/badge/AWS-ECS-orange.svg)

## Overview

This demo application consists of two containers working together:

1. **Apache/PHP Container**: Serves a web application displaying PHP version and dynamic timestamp
2. **BusyBox Sidecar**: Continuously generates timestamp data written to a shared volume

The application demonstrates key AWS ECS concepts including:
- Multi-container task definitions
- Inter-container communication via shared volumes
- Essential vs. non-essential container patterns
- Container orchestration and lifecycle management

## Features

- ✅ **Multi-Container Architecture**: Demonstrates the sidecar pattern
- ✅ **Dynamic Content**: Real-time timestamp updates from sidecar container
- ✅ **Responsive Design**: Bootstrap-based UI for mobile and desktop
- ✅ **Production Ready**: Includes health checks and logging configuration
- ✅ **Scalable**: Stateless design supports horizontal scaling
- ✅ **AWS Native**: Optimized for ECS deployment (EC2 and Fargate)

## Quick Start

### Prerequisites

- Docker 19.03 or later
- AWS CLI 2.0 or later (for AWS deployment)
- AWS account with ECS permissions

### Local Development

```bash
# Clone the repository
git clone https://github.com/davep76/ecs-demo-php-simple-app.git
cd ecs-demo-php-simple-app

# Build the Docker image
docker build -t ecs-demo-php-simple-app:local .

# Run with Docker Compose (recommended)
docker-compose up -d

# Access the application
open http://localhost:8080
```

### Deploy to AWS ECS

For detailed deployment instructions, see [DEPLOYMENT_GUIDE.md](./DEPLOYMENT_GUIDE.md).

**Quick Deploy:**
```bash
# Push image to ECR
aws ecr create-repository --repository-name ecs-demo-php-simple-app
docker tag ecs-demo-php-simple-app:local <account-id>.dkr.ecr.<region>.amazonaws.com/ecs-demo-php-simple-app:latest
docker push <account-id>.dkr.ecr.<region>.amazonaws.com/ecs-demo-php-simple-app:latest

# Create ECS cluster and service
aws ecs create-cluster --cluster-name ecs-demo-cluster
aws ecs register-task-definition --cli-input-json file://simple-app-task-def.json
aws ecs create-service --cluster ecs-demo-cluster --service-name ecs-demo-service --task-definition console-sample-app --desired-count 1
```

## Documentation

Comprehensive documentation is available in the following files:

| Document | Description |
|----------|-------------|
| [ARCHITECTURE.md](./ARCHITECTURE.md) | Detailed architecture overview, deployment models, and design patterns |
| [DATA_FLOW.md](./DATA_FLOW.md) | Request/response flows, component interactions, and sequence diagrams |
| [TECHNICAL_DOCUMENTATION.md](./TECHNICAL_DOCUMENTATION.md) | Component details, configuration, dependencies, and troubleshooting |
| [DEPLOYMENT_GUIDE.md](./DEPLOYMENT_GUIDE.md) | Step-by-step deployment instructions for local and AWS environments |

## Architecture Diagram

```mermaid
graph TB
    subgraph "ECS Task"
        subgraph "Apache/PHP Container"
            A[Apache Server<br/>Port 80]
            B[PHP Runtime]
        end
        
        subgraph "BusyBox Container"
            C[Date Generator]
        end
        
        D[Shared Volume<br/>/var/www/my-vol]
        
        B -->|reads| D
        C -->|writes| D
    end
    
    E[Client] -->|HTTP| A
    A -->|response| E
    
    style A fill:#FF9900
    style C fill:#146EB4
    style D fill:#232F3E
```

## Technology Stack

- **OS**: Amazon Linux 2
- **Web Server**: Apache HTTP Server (httpd)
- **Runtime**: PHP 5.4+
- **Frontend**: Bootstrap 2.x, jQuery 1.8.3
- **Container Runtime**: Docker
- **Orchestration**: Amazon ECS
- **Utility Container**: BusyBox

## Project Structure

```
ecs-demo-php-simple-app/
├── Dockerfile                          # Container image definition
├── simple-app-task-def.json           # ECS task definition
├── src/
│   ├── index.php                      # Main application entry point
│   └── assets/                        # Static assets (CSS, JS)
├── ARCHITECTURE.md                    # Architecture documentation
├── DATA_FLOW.md                       # Data flow diagrams
├── TECHNICAL_DOCUMENTATION.md         # Technical details
├── DEPLOYMENT_GUIDE.md                # Deployment instructions
└── README.md                          # This file
```

## Configuration

### Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `APACHE_RUN_USER` | apache | User for Apache process |
| `APACHE_RUN_GROUP` | apache | Group for Apache process |
| `APACHE_LOG_DIR` | /var/log/apache2 | Apache log directory |

### Container Resources

| Container | CPU | Memory | Essential |
|-----------|-----|--------|-----------|
| simple-app | 10 units | 500 MB | Yes |
| busybox | 10 units | 500 MB | No |

## Development

### Building the Image

```bash
docker build -t ecs-demo-php-simple-app:latest .
```

### Running Tests

```bash
# Start the application
docker-compose up -d

# Run basic connectivity test
curl -f http://localhost:8080 || echo "Failed"

# Check timestamp is updating
sleep 2
curl http://localhost:8080 | grep "$(date +%Y)"

# Cleanup
docker-compose down
```

### Making Changes

1. Modify source files in `src/` directory
2. Rebuild the Docker image
3. Test locally with Docker or Docker Compose
4. Push to ECR and update ECS service

## Deployment Options

### EC2 Launch Type
- More control over infrastructure
- Lower cost for sustained workloads
- Requires EC2 instance management

### Fargate Launch Type
- Serverless container execution
- No infrastructure management
- Pay-per-use pricing model

### With Load Balancer
- Distributes traffic across multiple tasks
- Enables auto-scaling
- Provides high availability

See [DEPLOYMENT_GUIDE.md](./DEPLOYMENT_GUIDE.md) for detailed instructions on each option.

## Monitoring

### CloudWatch Logs
Configure log groups in task definition:
```json
"logConfiguration": {
  "logDriver": "awslogs",
  "options": {
    "awslogs-group": "/ecs/console-sample-app",
    "awslogs-region": "us-east-1",
    "awslogs-stream-prefix": "ecs"
  }
}
```

### Key Metrics
- Task CPU/Memory utilization
- HTTP response codes
- Request count
- Container health status

## Troubleshooting

### Common Issues

**Container exits immediately:**
- Check CloudWatch logs for error messages
- Verify image is accessible from ECS
- Ensure proper IAM permissions

**Application not accessible:**
- Verify security group allows port 80
- Check task has public IP (if not using load balancer)
- Ensure task is in running state

**Timestamp not updating:**
- Verify busybox container is running
- Check volume mount is correct
- Review container logs for errors

For more troubleshooting tips, see [TECHNICAL_DOCUMENTATION.md](./TECHNICAL_DOCUMENTATION.md#troubleshooting-guide).

## Performance Considerations

- **Recommended minimum**: 0.25 vCPU, 512 MB memory for Fargate
- **Concurrent connections**: Depends on Apache configuration (default ~150)
- **Scaling**: Supports horizontal scaling with load balancer
- **Latency**: Typical response time <100ms for uncached requests

## Security Best Practices

1. **Container Security**
   - Runs as non-root user (apache)
   - Regular image updates for security patches
   - Enable ECR image scanning

2. **Network Security**
   - Deploy tasks in private subnets
   - Use security groups to restrict access
   - Enable VPC Flow Logs

3. **Access Control**
   - Use IAM roles for task permissions
   - Implement least-privilege policies
   - Enable CloudTrail for audit logging

4. **Data Protection**
   - Enable encryption at rest (EBS volumes)
   - Use HTTPS with ALB SSL termination
   - Implement AWS WAF for protection

## Cost Optimization

- Use Fargate Spot for development/test (up to 70% savings)
- Right-size task resources based on actual usage
- Implement auto-scaling to match demand
- Use reserved capacity for predictable workloads
- Configure log retention policies

## Contributing

Contributions are welcome! Please feel free to submit issues or pull requests.

## Resources

- [AWS ECS Documentation](https://docs.aws.amazon.com/ecs/)
- [Docker Basics Tutorial](http://docs.aws.amazon.com/AmazonECS/latest/developerguide/docker-basics.html)
- [ECS Workshop](https://ecsworkshop.com/)
- [AWS Architecture Center](https://aws.amazon.com/architecture/)

## License

This project is licensed under the Apache License 2.0. See [LICENSE](./LICENSE) file for details.

## Support

For issues related to:
- **Application bugs**: Open an issue in this repository
- **AWS ECS**: Contact [AWS Support](https://aws.amazon.com/support/)
- **Documentation**: Submit a pull request with improvements

## Acknowledgments

- Twitter Bootstrap for the UI framework
- Amazon Web Services for the ECS platform
- The open-source community

---

**Note**: This is a demo application for learning purposes. For production deployments, consider additional security hardening, monitoring, and high-availability configurations.
