# oddball-code-challenge-repo-1756382194664-undefined-

# Coding Challenge

## Problem Description
You are tasked with creating a simple CI/CD pipeline for a web application that runs on AWS. The application is a basic Flask web application that fetches data from an S3 bucket and displays it. Your goal is to automate the deployment of this application using GitHub Actions, Docker, and Terraform.

## Requirements
1. **GitHub Actions**: Set up a workflow that builds the Docker image and pushes it to Docker Hub whenever code is pushed to the main branch.
2. **Docker**: Create a Dockerfile for the Flask application that includes all dependencies and runs the application on port 5000.
3. **Terraform**: Write Terraform scripts to provision an AWS ECS cluster, an S3 bucket for storing data, and a security group to allow traffic on port 5000.
4. **Documentation**: Document each step of the CI/CD process in a README.md file.

## Technical Specifications
### Flask Application
- Create a Flask application that:
  - Fetches a .txt file from an S3 bucket.
  - Displays the contents of the file on the web page.
  
### Dockerfile
```dockerfile
# Use the official Python image
FROM python:3.9-slim

# Set the working directory
WORKDIR /app

# Copy requirements.txt
COPY requirements.txt .

# Install dependencies
RUN pip install --no-cache-dir -r requirements.txt

# Copy the application files
COPY . .

# Expose the application port
EXPOSE 5000

# Command to run the application
CMD ["python", "app.py"]
```

### Terraform Configuration (main.tf)
```hcl
provider "aws" {
  region = "us-east-1"
}

resource "aws_s3_bucket" "mybucket" {
  bucket = "my-awesome-bucket"
}

resource "aws_ecs_cluster" "my_cluster" {
  name = "my-cluster"
}

resource "aws_security_group" "web_sg" {
  name        = "web_sg"
  description = "Allow traffic on port 5000"

  ingress {
    from_port   = 5000
    to_port     = 5000
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }
}
```

### GitHub Actions Workflow (ci-cd.yml)
```yaml
name: CI/CD Pipeline

on:
  push:
    branches: 
      - main

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
    - name: Checkout code
      uses: actions/checkout@v2

    - name: Set up Docker Buildx
      uses: docker/setup-buildx-action@v1

    - name: Log in to Docker Hub
      uses: docker/login-action@v1
      with:
        username: ${{ secrets.DOCKER_USERNAME }}
        password: ${{ secrets.DOCKER_PASSWORD }}

    - name: Build and push Docker image
      uses: docker/build-push-action@v2
      with:
        context: .
        push: true
        tags: username/my-flask-app:latest
```

## Evaluation Criteria
Your submission will be evaluated based on:
- **Functionality**: Does the CI/CD pipeline work as intended?
- **Code Quality**: Is the code clean, well-organized, and follows best practices?
- **Documentation**: Is the README.md file clear and comprehensive?
- **Terraform Scripts**: Are the Terraform scripts correctly provisioned and configured?

## Submission Instructions
1. Fork the provided repository containing the starter files.
2. Implement the required changes based on the specifications above.
3. Push your changes to your forked repository.
4. Submit a pull request to the original repository with a description of your implementation.
5. Include any additional notes or instructions in the README.md file if necessary.

### Starter Code Files (with Bugs)
- **app.py**
```python
from flask import Flask
import boto3

app = Flask(__name__)

@app.route('/')
def index():
    s3 = boto3.client('s3')
    # This line may contain a bug
    response = s3.get_object(Bucket='my-awesome-bucket', Key='data.txt')
    data = response['Body'].read().decode('utf-8')
    return f"<h1>Data from S3:</h1><pre>{data}</pre>"

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=5000)
```

- **requirements.txt**
```
Flask==2.0.1
boto3==1.18.0
```

- **README.md**
```markdown
# Flask S3 Data Display

This project is a simple Flask application that fetches data from an S3 bucket and displays it.

## Setup Instructions

1. Clone the repository.
2. Navigate to the project directory.
3. Build the Docker image.
4. Run the application.

## CI/CD Pipeline

This project uses GitHub Actions for CI/CD. The pipeline is triggered on every push to the main branch.
```

Good luck with your challenge!