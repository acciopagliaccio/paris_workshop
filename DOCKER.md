# Docker Instructions for Node.js HTTP Server

This document provides instructions for building and running the containerized Node.js HTTP server application.

## Application Overview

- **Application Type:** Simple Node.js HTTP Server
- **Port:** 3000
- **Entry Point:** index.js
- **Base Image:** Amazon Linux 2023
- **Node.js Version:** 18.x

## Prerequisites

- Docker installed on your system
- Docker daemon running

## Building the Docker Image

To build the Docker image, run the following command from the repository root:

```bash
docker build -t nodejs-http-server:latest .
```

This will:
- Use Amazon Linux 2023 as the base image
- Install Node.js 18 and npm
- Create a non-root user (appuser) for security
- Copy the application files
- Expose port 3000

## Running the Container

### Basic Run Command

To run the container:

```bash
docker run -d -p 3000:3000 --name nodejs-server nodejs-http-server:latest
```

### Run with Custom Port Mapping

To map the container port to a different host port (e.g., 8080):

```bash
docker run -d -p 8080:3000 --name nodejs-server nodejs-http-server:latest
```

### Run in Foreground (with logs)

To run the container in the foreground and see logs:

```bash
docker run -p 3000:3000 --name nodejs-server nodejs-http-server:latest
```

## Testing the Application

Once the container is running, test the application:

### Using curl

```bash
curl http://localhost:3000
```

Expected response:
```
Hello World!
```

### Using a Web Browser

Open your browser and navigate to:
```
http://localhost:3000
```

## Container Management

### View Running Containers

```bash
docker ps
```

### View Container Logs

```bash
docker logs nodejs-server
```

### Follow Container Logs (real-time)

```bash
docker logs -f nodejs-server
```

### Stop the Container

```bash
docker stop nodejs-server
```

### Start the Container

```bash
docker start nodejs-server
```

### Remove the Container

```bash
docker rm nodejs-server
```

### Remove the Container (force)

```bash
docker rm -f nodejs-server
```

## Image Management

### List Docker Images

```bash
docker images
```

### Remove the Image

```bash
docker rmi nodejs-http-server:latest
```

## Security Features

The Dockerfile implements the following security best practices:

- ✅ **Non-root user:** Application runs as `appuser` (not root)
- ✅ **Minimal base image:** Uses Amazon Linux 2023
- ✅ **Specific versions:** Uses Node.js 18 (not latest)
- ✅ **Clean build:** Removes unnecessary files with `dnf clean all`
- ✅ **Network binding:** Application binds to 0.0.0.0 for container accessibility

## Troubleshooting

### Port Already in Use

If you get an error that port 3000 is already in use:

```bash
# Find the process using port 3000
lsof -i :3000

# Or use a different host port
docker run -d -p 8080:3000 --name nodejs-server nodejs-http-server:latest
```

### Container Exits Immediately

Check the container logs:

```bash
docker logs nodejs-server
```

### Cannot Connect to Application

Ensure:
1. The container is running: `docker ps`
2. Port mapping is correct
3. No firewall blocking the port
4. Using the correct host (localhost or 127.0.0.1)

## Application Details

### Modified Files

The following file was modified for containerization:
- **index.js:** Changed hostname from `127.0.0.1` to `0.0.0.0` to allow external connections

### Network Configuration

- **Original:** Bound to 127.0.0.1 (localhost only)
- **Containerized:** Bound to 0.0.0.0 (all network interfaces)
- **Exposed Port:** 3000

## Deploying to AWS ECS with CloudFormation

CloudFormation and Terraform templates have been generated to deploy this application to Amazon ECS with Fargate.

### CloudFormation Deployment

The CloudFormation template creates a secure-by-default ECS deployment with:
- ECS Service running on Fargate
- Security Groups with least-privilege access
- CloudWatch Log Group with KMS encryption
- VPC Endpoints for secure AWS service access
- Optional Application Load Balancer

#### Prerequisites for ECS Deployment

1. AWS CLI configured with appropriate credentials
2. Existing VPC with private subnets
3. Container image pushed to Amazon ECR
4. Route table IDs for VPC endpoints

#### Deploy with CloudFormation

Navigate to the `cloudformation-templates` directory and customize the `parameters.json` file, then deploy:

```bash
# Deploy the stack
aws cloudformation create-stack \
  --stack-name nodejs-http-server-ecs \
  --template-body file://nodejs-http-server-ecs-infrastructure.json \
  --parameters file://parameters.json \
  --capabilities CAPABILITY_NAMED_IAM
```

#### Recommended Task Resources

For this lightweight Node.js application, the following resources are recommended:

- **TaskCpu:** 256 (0.25 vCPU)
- **TaskMemory:** 512 (512 MB)

These values provide sufficient resources for the simple HTTP server while minimizing costs.

#### Monitor Deployment

```bash
aws cloudformation describe-stacks --stack-name nodejs-http-server-ecs
```

#### Access the Application

- **Private Deployment (default):** Access via VPC resources or VPN/Direct Connect
- **Public Deployment (if ALB enabled):** Access via Load Balancer DNS

Get the Load Balancer DNS:
```bash
aws cloudformation describe-stacks \
  --stack-name nodejs-http-server-ecs \
  --query 'Stacks[0].Outputs[?OutputKey==`LoadBalancerDNS`].OutputValue' \
  --output text
```

### Terraform Deployment

Terraform templates are also available in the `terraform` directory. See the README in that directory for Terraform-specific deployment instructions.

## Additional Information

- No external dependencies required (uses built-in Node.js modules)
- No environment variables needed
- No database or external service connections
- Lightweight image optimized for production use
