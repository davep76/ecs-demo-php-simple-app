# Deployment Guide

## Quick Start

This guide provides step-by-step instructions for deploying the ECS PHP Simple Demo Application to AWS ECS.

## Table of Contents
- [Prerequisites](#prerequisites)
- [Local Development Setup](#local-development-setup)
- [Building the Docker Image](#building-the-docker-image)
- [AWS Infrastructure Setup](#aws-infrastructure-setup)
- [Deploying to ECS](#deploying-to-ecs)
- [Deployment Options](#deployment-options)
- [Post-Deployment Validation](#post-deployment-validation)
- [Scaling and Updates](#scaling-and-updates)
- [Troubleshooting](#troubleshooting)

---

## Prerequisites

### Required Tools
```bash
# Check versions
docker --version          # Required: 19.03+
aws --version            # Required: AWS CLI 2.0+
git --version            # Required: 2.0+
```

### AWS Account Requirements
- Active AWS account with appropriate permissions
- IAM user or role with ECS, ECR, IAM, and VPC permissions
- AWS CLI configured with credentials

### Configure AWS CLI
```bash
aws configure
# Enter:
# - AWS Access Key ID
# - AWS Secret Access Key
# - Default region (e.g., us-east-1)
# - Output format (json)

# Verify configuration
aws sts get-caller-identity
```

---

## Local Development Setup

### Step 1: Clone the Repository
```bash
git clone https://github.com/davep76/ecs-demo-php-simple-app.git
cd ecs-demo-php-simple-app
```

### Step 2: Explore the Code Structure
```bash
tree -L 2
# Output:
# .
# ├── Dockerfile
# ├── README.md
# ├── simple-app-task-def.json
# └── src/
#     ├── assets/
#     └── index.php
```

### Step 3: Test Locally with Docker

**Option A: Manual Docker Commands**
```bash
# Build the image
docker build -t ecs-demo-php-simple-app:local .

# Create a shared volume
docker volume create my-vol

# Start the busybox container (timestamp generator)
docker run -d \
  --name busybox-date \
  -v my-vol:/var/www/my-vol \
  busybox \
  sh -c "while true; do date > /var/www/my-vol/date; sleep 1; done"

# Start the application container
docker run -d \
  --name simple-app \
  -p 8080:80 \
  -v my-vol:/var/www/my-vol \
  ecs-demo-php-simple-app:local

# Test the application
curl http://localhost:8080
# or open http://localhost:8080 in browser

# View logs
docker logs -f simple-app
docker logs -f busybox-date

# Stop and cleanup
docker stop simple-app busybox-date
docker rm simple-app busybox-date
docker volume rm my-vol
```

**Option B: Docker Compose (Recommended)**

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

Run with Docker Compose:
```bash
# Start services
docker-compose up -d

# View logs
docker-compose logs -f

# Test
curl http://localhost:8080

# Stop services
docker-compose down
```

---

## Building the Docker Image

### Build Process

```bash
# Build with appropriate tags
docker build -t ecs-demo-php-simple-app:latest .

# Verify image was created
docker images | grep ecs-demo-php-simple-app

# Optional: Test the built image
docker run --rm -p 8080:80 ecs-demo-php-simple-app:latest
```

### Build Optimization Tips

**Use Build Cache:**
```bash
docker build --cache-from ecs-demo-php-simple-app:latest \
  -t ecs-demo-php-simple-app:v1.1 .
```

**Multi-Platform Build:**
```bash
docker buildx build --platform linux/amd64,linux/arm64 \
  -t ecs-demo-php-simple-app:latest .
```

---

## AWS Infrastructure Setup

### Step 1: Create VPC (Optional - skip if using default VPC)

```bash
# Create VPC
aws ec2 create-vpc --cidr-block 10.0.0.0/16

# Create subnets
aws ec2 create-subnet \
  --vpc-id vpc-xxxxx \
  --cidr-block 10.0.1.0/24 \
  --availability-zone us-east-1a

aws ec2 create-subnet \
  --vpc-id vpc-xxxxx \
  --cidr-block 10.0.2.0/24 \
  --availability-zone us-east-1b

# Create and attach internet gateway
aws ec2 create-internet-gateway
aws ec2 attach-internet-gateway \
  --internet-gateway-id igw-xxxxx \
  --vpc-id vpc-xxxxx
```

### Step 2: Create Security Groups

**Security Group for ECS Tasks:**
```bash
aws ec2 create-security-group \
  --group-name ecs-demo-sg \
  --description "Security group for ECS demo tasks" \
  --vpc-id vpc-xxxxx

# Allow HTTP traffic
aws ec2 authorize-security-group-ingress \
  --group-id sg-xxxxx \
  --protocol tcp \
  --port 80 \
  --cidr 0.0.0.0/0
```

### Step 3: Create ECR Repository

```bash
# Create repository
aws ecr create-repository \
  --repository-name ecs-demo-php-simple-app \
  --region us-east-1

# Output will include repositoryUri - save this!
# Example: 123456789012.dkr.ecr.us-east-1.amazonaws.com/ecs-demo-php-simple-app
```

### Step 4: Push Image to ECR

```bash
# Set variables
AWS_REGION=us-east-1
AWS_ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
ECR_REPOSITORY=ecs-demo-php-simple-app
IMAGE_TAG=latest

# Authenticate Docker to ECR
aws ecr get-login-password --region $AWS_REGION | \
  docker login --username AWS --password-stdin \
  $AWS_ACCOUNT_ID.dkr.ecr.$AWS_REGION.amazonaws.com

# Tag the image
docker tag ecs-demo-php-simple-app:$IMAGE_TAG \
  $AWS_ACCOUNT_ID.dkr.ecr.$AWS_REGION.amazonaws.com/$ECR_REPOSITORY:$IMAGE_TAG

# Push to ECR
docker push $AWS_ACCOUNT_ID.dkr.ecr.$AWS_REGION.amazonaws.com/$ECR_REPOSITORY:$IMAGE_TAG

# Verify image was pushed
aws ecr describe-images \
  --repository-name $ECR_REPOSITORY \
  --region $AWS_REGION
```

### Step 5: Create IAM Roles

**Task Execution Role:**
```bash
# Create trust policy file
cat > task-execution-assume-role.json << 'POLICY'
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
POLICY

# Create role
aws iam create-role \
  --role-name ecsTaskExecutionRole \
  --assume-role-policy-document file://task-execution-assume-role.json

# Attach managed policy
aws iam attach-role-policy \
  --role-name ecsTaskExecutionRole \
  --policy-arn arn:aws:iam::aws:policy/service-role/AmazonECSTaskExecutionRolePolicy

# Additional permissions for ECR
cat > ecr-policy.json << 'POLICY'
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "ecr:GetAuthorizationToken",
        "ecr:BatchCheckLayerAvailability",
        "ecr:GetDownloadUrlForLayer",
        "ecr:BatchGetImage"
      ],
      "Resource": "*"
    }
  ]
}
POLICY

aws iam put-role-policy \
  --role-name ecsTaskExecutionRole \
  --policy-name ECRAccessPolicy \
  --policy-document file://ecr-policy.json
```

### Step 6: Create ECS Cluster

```bash
# Create cluster
aws ecs create-cluster --cluster-name ecs-demo-cluster

# Verify cluster
aws ecs describe-clusters --clusters ecs-demo-cluster
```

---

## Deploying to ECS

### Option 1: EC2 Launch Type Deployment

#### Step 1: Launch ECS-Optimized EC2 Instances

```bash
# Get latest ECS-optimized AMI ID
aws ssm get-parameters \
  --names /aws/service/ecs/optimized-ami/amazon-linux-2/recommended \
  --region us-east-1

# Create launch template or launch instances directly
aws ec2 run-instances \
  --image-id ami-xxxxx \
  --instance-type t2.micro \
  --iam-instance-profile Name=ecsInstanceRole \
  --security-group-ids sg-xxxxx \
  --subnet-id subnet-xxxxx \
  --user-data file://user-data.sh \
  --count 1
```

**user-data.sh:**
```bash
#!/bin/bash
echo ECS_CLUSTER=ecs-demo-cluster >> /etc/ecs/ecs.config
```

#### Step 2: Create Task Definition

Update `simple-app-task-def.json` with your ECR image:
```json
{
    "family": "console-sample-app",
    "executionRoleArn": "arn:aws:iam::ACCOUNT_ID:role/ecsTaskExecutionRole",
    "networkMode": "bridge",
    "requiresCompatibilities": ["EC2"],
    "volumes": [
        {
            "name": "my-vol",
            "host": {}
        }
    ],
    "containerDefinitions": [
        {
            "name": "simple-app",
            "image": "ACCOUNT_ID.dkr.ecr.us-east-1.amazonaws.com/ecs-demo-php-simple-app:latest",
            "cpu": 10,
            "memory": 500,
            "essential": true,
            "portMappings": [
                {
                    "containerPort": 80,
                    "hostPort": 80,
                    "protocol": "tcp"
                }
            ],
            "mountPoints": [
                {
                    "sourceVolume": "my-vol",
                    "containerPath": "/var/www/my-vol"
                }
            ],
            "logConfiguration": {
                "logDriver": "awslogs",
                "options": {
                    "awslogs-group": "/ecs/console-sample-app",
                    "awslogs-region": "us-east-1",
                    "awslogs-stream-prefix": "ecs"
                }
            }
        },
        {
            "name": "busybox",
            "image": "busybox",
            "cpu": 10,
            "memory": 500,
            "essential": false,
            "volumesFrom": [
                {
                    "sourceContainer": "simple-app"
                }
            ],
            "command": [
                "/bin/sh -c \"while true; do /bin/date > /var/www/my-vol/date; sleep 1; done\""
            ],
            "entryPoint": ["sh", "-c"]
        }
    ]
}
```

#### Step 3: Register Task Definition

```bash
# Create CloudWatch log group first
aws logs create-log-group --log-group-name /ecs/console-sample-app

# Register task definition
aws ecs register-task-definition \
  --cli-input-json file://simple-app-task-def.json
```

#### Step 4: Create Service

```bash
aws ecs create-service \
  --cluster ecs-demo-cluster \
  --service-name ecs-demo-service \
  --task-definition console-sample-app \
  --desired-count 1 \
  --launch-type EC2
```

### Option 2: Fargate Launch Type Deployment

#### Step 1: Update Task Definition for Fargate

```json
{
    "family": "console-sample-app-fargate",
    "executionRoleArn": "arn:aws:iam::ACCOUNT_ID:role/ecsTaskExecutionRole",
    "networkMode": "awsvpc",
    "requiresCompatibilities": ["FARGATE"],
    "cpu": "256",
    "memory": "512",
    "volumes": [],
    "containerDefinitions": [
        {
            "name": "simple-app",
            "image": "ACCOUNT_ID.dkr.ecr.us-east-1.amazonaws.com/ecs-demo-php-simple-app:latest",
            "essential": true,
            "portMappings": [
                {
                    "containerPort": 80,
                    "protocol": "tcp"
                }
            ],
            "logConfiguration": {
                "logDriver": "awslogs",
                "options": {
                    "awslogs-group": "/ecs/console-sample-app",
                    "awslogs-region": "us-east-1",
                    "awslogs-stream-prefix": "fargate"
                }
            }
        }
    ]
}
```

**Note:** Fargate doesn't support host volumes, so we've simplified to single container.

#### Step 2: Register Fargate Task Definition

```bash
aws ecs register-task-definition \
  --cli-input-json file://simple-app-task-def-fargate.json
```

#### Step 3: Create Fargate Service

```bash
aws ecs create-service \
  --cluster ecs-demo-cluster \
  --service-name ecs-demo-fargate-service \
  --task-definition console-sample-app-fargate \
  --desired-count 1 \
  --launch-type FARGATE \
  --network-configuration "awsvpcConfiguration={
    subnets=[subnet-xxxxx,subnet-yyyyy],
    securityGroups=[sg-xxxxx],
    assignPublicIp=ENABLED
  }"
```

---

## Deployment Options

### With Application Load Balancer

#### Step 1: Create Target Group

```bash
aws elbv2 create-target-group \
  --name ecs-demo-targets \
  --protocol HTTP \
  --port 80 \
  --vpc-id vpc-xxxxx \
  --target-type ip \
  --health-check-path / \
  --health-check-interval-seconds 30
```

#### Step 2: Create Load Balancer

```bash
aws elbv2 create-load-balancer \
  --name ecs-demo-alb \
  --subnets subnet-xxxxx subnet-yyyyy \
  --security-groups sg-xxxxx \
  --scheme internet-facing \
  --type application
```

#### Step 3: Create Listener

```bash
aws elbv2 create-listener \
  --load-balancer-arn arn:aws:elasticloadbalancing:... \
  --protocol HTTP \
  --port 80 \
  --default-actions Type=forward,TargetGroupArn=arn:aws:elasticloadbalancing:...
```

#### Step 4: Create Service with Load Balancer

```bash
aws ecs create-service \
  --cluster ecs-demo-cluster \
  --service-name ecs-demo-service-alb \
  --task-definition console-sample-app-fargate \
  --desired-count 2 \
  --launch-type FARGATE \
  --network-configuration "awsvpcConfiguration={
    subnets=[subnet-xxxxx,subnet-yyyyy],
    securityGroups=[sg-xxxxx]
  }" \
  --load-balancers "targetGroupArn=arn:aws:elasticloadbalancing:...,containerName=simple-app,containerPort=80"
```

### Infrastructure as Code

#### CloudFormation Example

Create `ecs-demo-stack.yaml`:
```yaml
AWSTemplateFormatVersion: '2010-09-09'
Description: ECS Demo PHP Simple App

Parameters:
  VpcId:
    Type: AWS::EC2::VPC::Id
  SubnetIds:
    Type: List<AWS::EC2::Subnet::Id>
  ImageUri:
    Type: String
    Description: ECR image URI

Resources:
  ECSCluster:
    Type: AWS::ECS::Cluster
    Properties:
      ClusterName: ecs-demo-cluster

  TaskDefinition:
    Type: AWS::ECS::TaskDefinition
    Properties:
      Family: console-sample-app
      NetworkMode: awsvpc
      RequiresCompatibilities:
        - FARGATE
      Cpu: 256
      Memory: 512
      ExecutionRoleArn: !GetAtt TaskExecutionRole.Arn
      ContainerDefinitions:
        - Name: simple-app
          Image: !Ref ImageUri
          Essential: true
          PortMappings:
            - ContainerPort: 80
          LogConfiguration:
            LogDriver: awslogs
            Options:
              awslogs-group: !Ref LogGroup
              awslogs-region: !Ref AWS::Region
              awslogs-stream-prefix: ecs

  Service:
    Type: AWS::ECS::Service
    Properties:
      ServiceName: ecs-demo-service
      Cluster: !Ref ECSCluster
      TaskDefinition: !Ref TaskDefinition
      DesiredCount: 2
      LaunchType: FARGATE
      NetworkConfiguration:
        AwsvpcConfiguration:
          Subnets: !Ref SubnetIds
          SecurityGroups:
            - !Ref SecurityGroup
          AssignPublicIp: ENABLED

  SecurityGroup:
    Type: AWS::EC2::SecurityGroup
    Properties:
      GroupDescription: ECS Demo Security Group
      VpcId: !Ref VpcId
      SecurityGroupIngress:
        - IpProtocol: tcp
          FromPort: 80
          ToPort: 80
          CidrIp: 0.0.0.0/0

  LogGroup:
    Type: AWS::Logs::LogGroup
    Properties:
      LogGroupName: /ecs/console-sample-app
      RetentionInDays: 7

  TaskExecutionRole:
    Type: AWS::IAM::Role
    Properties:
      AssumeRolePolicyDocument:
        Statement:
          - Effect: Allow
            Principal:
              Service: ecs-tasks.amazonaws.com
            Action: sts:AssumeRole
      ManagedPolicyArns:
        - arn:aws:iam::aws:policy/service-role/AmazonECSTaskExecutionRolePolicy

Outputs:
  ClusterName:
    Value: !Ref ECSCluster
  ServiceName:
    Value: !GetAtt Service.Name
```

Deploy with:
```bash
aws cloudformation create-stack \
  --stack-name ecs-demo-stack \
  --template-body file://ecs-demo-stack.yaml \
  --parameters \
    ParameterKey=VpcId,ParameterValue=vpc-xxxxx \
    ParameterKey=SubnetIds,ParameterValue=subnet-xxxxx\\,subnet-yyyyy \
    ParameterKey=ImageUri,ParameterValue=123456789012.dkr.ecr.us-east-1.amazonaws.com/ecs-demo-php-simple-app:latest \
  --capabilities CAPABILITY_IAM
```

---

## Post-Deployment Validation

### Verify Service is Running

```bash
# Check service status
aws ecs describe-services \
  --cluster ecs-demo-cluster \
  --services ecs-demo-service

# Check running tasks
aws ecs list-tasks \
  --cluster ecs-demo-cluster \
  --service-name ecs-demo-service

# Get task details
aws ecs describe-tasks \
  --cluster ecs-demo-cluster \
  --tasks arn:aws:ecs:...
```

### Test the Application

**For Fargate with Public IP:**
```bash
# Get task public IP
TASK_ARN=$(aws ecs list-tasks --cluster ecs-demo-cluster --service-name ecs-demo-service --query 'taskArns[0]' --output text)

TASK_IP=$(aws ecs describe-tasks \
  --cluster ecs-demo-cluster \
  --tasks $TASK_ARN \
  --query 'tasks[0].attachments[0].details[?name==`networkInterfaceId`].value' \
  --output text | xargs -I {} aws ec2 describe-network-interfaces \
  --network-interface-ids {} \
  --query 'NetworkInterfaces[0].Association.PublicIp' \
  --output text)

# Test application
curl http://$TASK_IP
```

**For Load Balancer:**
```bash
# Get ALB DNS name
ALB_DNS=$(aws elbv2 describe-load-balancers \
  --names ecs-demo-alb \
  --query 'LoadBalancers[0].DNSName' \
  --output text)

# Test application
curl http://$ALB_DNS
```

### Monitor Logs

```bash
# View container logs via CloudWatch
aws logs tail /ecs/console-sample-app --follow

# Or get specific log stream
aws logs get-log-events \
  --log-group-name /ecs/console-sample-app \
  --log-stream-name ecs/simple-app/TASK_ID
```

---

## Scaling and Updates

### Manual Scaling

```bash
# Scale service to 3 tasks
aws ecs update-service \
  --cluster ecs-demo-cluster \
  --service ecs-demo-service \
  --desired-count 3
```

### Auto Scaling

```bash
# Register scalable target
aws application-autoscaling register-scalable-target \
  --service-namespace ecs \
  --scalable-dimension ecs:service:DesiredCount \
  --resource-id service/ecs-demo-cluster/ecs-demo-service \
  --min-capacity 1 \
  --max-capacity 10

# Create scaling policy (target tracking)
aws application-autoscaling put-scaling-policy \
  --service-namespace ecs \
  --scalable-dimension ecs:service:DesiredCount \
  --resource-id service/ecs-demo-cluster/ecs-demo-service \
  --policy-name cpu-scaling-policy \
  --policy-type TargetTrackingScaling \
  --target-tracking-scaling-policy-configuration file://scaling-policy.json
```

**scaling-policy.json:**
```json
{
  "TargetValue": 70.0,
  "PredefinedMetricSpecification": {
    "PredefinedMetricType": "ECSServiceAverageCPUUtilization"
  },
  "ScaleOutCooldown": 60,
  "ScaleInCooldown": 60
}
```

### Update Deployment

```bash
# Build new image with tag
docker build -t ecs-demo-php-simple-app:v1.1 .

# Push to ECR
docker tag ecs-demo-php-simple-app:v1.1 \
  $AWS_ACCOUNT_ID.dkr.ecr.$AWS_REGION.amazonaws.com/$ECR_REPOSITORY:v1.1
docker push $AWS_ACCOUNT_ID.dkr.ecr.$AWS_REGION.amazonaws.com/$ECR_REPOSITORY:v1.1

# Update task definition with new image
# Edit simple-app-task-def.json to reference :v1.1

# Register new task definition revision
aws ecs register-task-definition \
  --cli-input-json file://simple-app-task-def.json

# Update service to use new task definition
aws ecs update-service \
  --cluster ecs-demo-cluster \
  --service ecs-demo-service \
  --task-definition console-sample-app:2  # New revision number
```

---

## Troubleshooting

### Service Won't Start

**Check service events:**
```bash
aws ecs describe-services \
  --cluster ecs-demo-cluster \
  --services ecs-demo-service \
  --query 'services[0].events[0:5]'
```

**Common issues:**
- Insufficient capacity
- Image pull errors (check ECR permissions)
- Invalid task definition
- Security group blocking traffic

### Container Exits Immediately

**Check stopped task reason:**
```bash
aws ecs describe-tasks \
  --cluster ecs-demo-cluster \
  --tasks TASK_ARN \
  --query 'tasks[0].stoppedReason'
```

**Check container logs:**
```bash
aws logs get-log-events \
  --log-group-name /ecs/console-sample-app \
  --log-stream-name ecs/simple-app/TASK_ID \
  --limit 50
```

### Application Not Accessible

**Verify security group rules:**
```bash
aws ec2 describe-security-groups --group-ids sg-xxxxx
```

**Check task network interface:**
```bash
aws ecs describe-tasks \
  --cluster ecs-demo-cluster \
  --tasks TASK_ARN \
  --query 'tasks[0].attachments[0].details'
```

**Test from within VPC:**
```bash
# Launch temporary EC2 instance in same VPC
# SSH to instance and test
curl http://TASK_PRIVATE_IP
```

---

## Cleanup

### Remove Service

```bash
# Scale service to 0
aws ecs update-service \
  --cluster ecs-demo-cluster \
  --service ecs-demo-service \
  --desired-count 0

# Delete service
aws ecs delete-service \
  --cluster ecs-demo-cluster \
  --service ecs-demo-service \
  --force
```

### Remove Cluster

```bash
aws ecs delete-cluster --cluster ecs-demo-cluster
```

### Remove ECR Repository

```bash
aws ecr delete-repository \
  --repository-name ecs-demo-php-simple-app \
  --force
```

### Remove CloudFormation Stack

```bash
aws cloudformation delete-stack --stack-name ecs-demo-stack
```

### Remove IAM Roles

```bash
aws iam detach-role-policy \
  --role-name ecsTaskExecutionRole \
  --policy-arn arn:aws:iam::aws:policy/service-role/AmazonECSTaskExecutionRolePolicy

aws iam delete-role --role-name ecsTaskExecutionRole
```

---

## Next Steps

- **Enable HTTPS**: Add SSL/TLS certificate to load balancer
- **Implement CI/CD**: Automate builds and deployments
- **Add Monitoring**: Configure CloudWatch dashboards and alarms
- **Enhance Security**: Implement AWS WAF, enable GuardDuty
- **Optimize Costs**: Use Fargate Spot, right-size resources
- **Improve Reliability**: Multi-AZ deployment, health checks

For more information, refer to:
- [ARCHITECTURE.md](./ARCHITECTURE.md) - Detailed architecture documentation
- [DATA_FLOW.md](./DATA_FLOW.md) - Data flow diagrams and interactions
- [TECHNICAL_DOCUMENTATION.md](./TECHNICAL_DOCUMENTATION.md) - Component details and configurations
