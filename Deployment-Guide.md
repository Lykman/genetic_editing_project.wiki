# Deployment Guide

This section provides instructions for deploying the Genetic Editing Project in a production environment.

## Prerequisites
- AWS Account (or any cloud provider).
- Docker installed.

## Steps
1. Set up an EC2 instance on AWS.
2. Install Docker on the instance:
   ```bash
   sudo apt-get update
   sudo apt-get install docker.io

Clone the repository to the instance:
git clone https://github.com/Lykman/genetic-editing-project.git

Build the Docker image:
docker build -t genetic-editing .

Run the Docker container:
docker run -d -p 80:80 genetic-editing

