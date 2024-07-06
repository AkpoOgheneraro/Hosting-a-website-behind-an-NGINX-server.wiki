# DevOps Project: Hosting a Website Behind an NGINX Server
## Overview
This project involves containerizing a web application, deploying it to a virtual machine (VM) using a CI/CD pipeline, and setting up monitoring with Prometheus and Grafana. The domain name used is raro.solutions.

## Technology Stack

## Required Technologies
* Docker: Containerization platform ([Documentation](https://docs.docker.com/))
* Docker Compose: Multi-container orchestration for Docker ([Documentation](https://docs.docker.com/compose/))
* Terraform: Infrastructure provisioning tool ([Documentation](https://www.terraform.io/))
* GitHub Actions: CI/CD tool ([Documentation](https://docs.github.com/en/actions))
* Prometheus: Monitoring tool ([Documentation](https://prometheus.io/))
* Grafana: Monitoring tool ([Documentation](https://grafana.com/))

## Project Setup

### 1. Create a Local Development Directory:

### Bash
![Create a Local Development Directory](https://github.com/AkpoOgheneraro/Hosting-a-website-behind-an-NGINX-server/assets/152994401/06175a69-895a-4042-b53c-8be01146d9d5)


2. Initialize a Git Repository:
### Bash

![Initialize a Git Repository](https://github.com/AkpoOgheneraro/Hosting-a-website-behind-an-NGINX-server/assets/152994401/5cc341f1-e7ae-4f0b-ab90-4d010286694d)


# Part 1: Containerization
## 1.1 Application Container

### 1.1.1 Create a Sample Node.js Application
### Directory Structure:
![Directory Structure](https://github.com/AkpoOgheneraro/Hosting-a-website-behind-an-NGINX-server/assets/152994401/1bf372ef-a644-4597-9c64-e0e80926e0fc)

### app/package.json:
![apppackage json11111](https://github.com/AkpoOgheneraro/Hosting-a-website-behind-an-NGINX-server/assets/152994401/b094f212-9ce6-4a9a-bbaa-f101dffd7ba9)


### app/server.js:
![appserver js123](https://github.com/AkpoOgheneraro/Hosting-a-website-behind-an-NGINX-server/assets/152994401/fc72e4f4-f40f-47b5-a192-baf6a882473e)

### 1.1.2 Create a Dockerfile for the Application
### app/Dockerfile:

### Dockerfile
![appDockerfile](https://github.com/AkpoOgheneraro/Hosting-a-website-behind-an-NGINX-server/assets/152994401/325df46b-645e-46b8-b009-7c0524ab207c)

## 1.2 NGINX Server Container
### 1.2.1 Create NGINX Configuration

### nginx/nginx.conf:
### nginx
![nginxnginx conf](https://github.com/AkpoOgheneraro/Hosting-a-website-behind-an-NGINX-server/assets/152994401/6887eef2-06bd-4e62-821e-1e51ed522fee)

### 1.2.2 Create a Dockerfile for NGINX
### nginx/Dockerfile:
![nginxDockerfile](https://github.com/AkpoOgheneraro/Hosting-a-website-behind-an-NGINX-server/assets/152994401/7e0ceda9-5204-4f18-bdef-a72a1f58da0a)

### Dockerfile

## 1.3 Multi-Container Orchestration (Docker Compose)
### docker-compose.yml:

### yaml
![docker-compose yml](https://github.com/AkpoOgheneraro/Hosting-a-website-behind-an-NGINX-server/assets/152994401/deb78f18-553c-4917-b84b-160a3966b6a0)


### prometheus.yml:
### yaml
![prometheus yml](https://github.com/AkpoOgheneraro/Hosting-a-website-behind-an-NGINX-server/assets/152994401/b08f7613-bd88-47ad-b7eb-e4d0ad0eda60)

## Part 2: Infrastructure Provisioning with Terraform
### 2.1 Install Terraform
Download and install Terraform from the [official website](https://www.terraform.io/downloads.html).

### 2.2 Write Terraform Configuration
### terraform/main.tf:
![terraformmain tf](https://github.com/AkpoOgheneraro/Hosting-a-website-behind-an-NGINX-server/assets/152994401/c1d43697-dcca-40fe-990c-88db2094aa37)

### 2.3 Initialize and Apply Terraform Configuration
![Initialize and Apply Terraform Configuration](https://github.com/AkpoOgheneraro/Hosting-a-website-behind-an-NGINX-server/assets/152994401/acc364e8-45f5-4c40-abe9-b09a929eda0f)

## Part 3: CI/CD Pipeline with GitHub Actions
### 3.1 Create GitHub Actions Workflow

### .github/workflows/deploy.yml:
![githubworkflowsdeploy yml](https://github.com/AkpoOgheneraro/Hosting-a-website-behind-an-NGINX-server/assets/152994401/1ba54460-8749-48a0-8af5-d7fb3fbd9be1)

## Part 4: Final Touches
## 4.1 Domain Name Configuration
If using a domain name, configure your DNS records to point to the public IP of your VM obtained from the Terraform output.

## 4.2 Testing and Monitoring
1. Test your website:

Open a browser and navigate to your domain name, mine was ( http://raro.solutions ) (or the public IP of your VM).

2. Set up Grafana:

Access Grafana at http://<VM_IP>:3001 and configure it to use Prometheus as a data source.

3. Monitor your application:

Use Grafana dashboards to visualize metrics from Prometheus.