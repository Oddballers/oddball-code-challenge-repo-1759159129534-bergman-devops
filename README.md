# oddball-code-challenge-repo-1759159129534-bergman-devops

# Coding Challenge

## Problem Description
Hi Josh, welcome to the coding challenge for the DevOps position. This challenge is designed to assess your skills and understanding of DevOps practices at an intermediate level. You will be tasked with creating and debugging a CI/CD pipeline using Terraform and Docker.

## Requirements
1. Create a CI/CD pipeline that builds a Docker image and deploys it to an AWS ECS cluster.
2. Write a Terraform configuration file to set up the necessary AWS infrastructure.
3. Document the process in a README file, including how to run the pipeline and any prerequisites.
4. Identify and fix any issues in the provided starter files.

## Technical Specifications  
- The solution should be compatible with AWS services such as ECS, S3, and RDS.
- You must use Docker for containerization.
- Ensure the CI/CD pipeline is defined in a way that can be easily integrated with GitHub Actions.
- The challenge should be completable within 90 minutes.

## Starter Files

### File 1: `Dockerfile`
```dockerfile
# Use the official Node.js image
FROM node:14

# Set the working directory
WORKDIR /app

# Copy package.json and install dependencies
COPY package.json ./
RUN npm install

# Copy the application code
COPY . .

# Expose the port
EXPOSE 3000

# Command to run the application
CMD ["node", "server.js"]
```

### File 2: `main.tf`  
```hcl
provider "aws" {
  region = "us-west-2"
}

resource "aws_ecs_cluster" "my_cluster" {
  name = "my-cluster"
}

resource "aws_ecs_task_definition" "my_task" {
  family                   = "my-task"
  requires_compatibilities = ["FARGATE"]
  network_mode            = "awsvpc"
  container_definitions   = jsonencode([{
    name      = "my-container"
    image     = "my-docker-image:latest"
    cpu       = 256
    memory    = 512
    essential = true
    portMappings = [{
      containerPort = 3000
      hostPort      = 3000
      protocol      = "tcp"
    }]
  }])
}

resource "aws_ecs_service" "my_service" {
  name            = "my-service"
  cluster         = aws_ecs_cluster.my_cluster.id
  task_definition = aws_ecs_task_definition.my_task.arn
  desired_count   = 1

  launch_type = "FARGATE"

  network_configuration {
    subnets          = ["subnet-123456"]
    security_groups  = ["sg-123456"]
    assign_public_ip = true
  }
}
```

### File 3: `README.md`
```markdown
# CI/CD Pipeline for Node.js Application

## Overview
This project sets up a CI/CD pipeline for a Node.js application using Docker and Terraform to deploy on AWS ECS.

## Prerequisites
- AWS account
- Docker installed
- Terraform installed

## Steps to Deploy
1. Build the Docker image:
   ```bash
   docker build -t my-docker-image .
   ```

2. Initialize Terraform:
   ```bash
   terraform init
   ```

3. Apply the Terraform configuration:
   ```bash
   terraform apply
   ```

4. Deploy the application using ECS.

## Notes
Make sure to replace the subnet and security group IDs in `main.tf` with your actual IDs.
```

## Sample Data 
N/A

## Evaluation Criteria
- Correctness of the CI/CD pipeline and Terraform configurations.
- Quality and clarity of documentation in the README file.
- Ability to identify and fix bugs in the starter files.

## Submission Instructions
Please submit your completed code in a zip file containing the modified `Dockerfile`, `main.tf`, and `README.md`. Ensure that all files are properly formatted and tested.