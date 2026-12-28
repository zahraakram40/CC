

# Assignment 02: Deploy a Multi-Tier Web Stack with Terraform and Nginx

## 1. Project Overview

This project deploys a multi-tier web application infrastructure on Amazon Web Services (AWS) using Terraform.

The infrastructure consists of:
- One Nginx reverse proxy server.
- Three Apache backend web servers.
- One custom VPC and public subnet.
- An Internet Gateway and route table.
- Security groups controlling network access.
- HTTPS using a self-signed SSL certificate.
- Nginx load balancing, caching, rate limiting, and custom error pages.
- A health-check script for monitoring Nginx.

## 2. Architecture

The architecture uses one Nginx server as the public entry point. It receives incoming client requests and forwards them to Apache backend servers.

- **Nginx Proxy:** Public entry point for HTTP and HTTPS traffic.
- **Apache Web 1:** Primary backend server.
- **Apache Web 2:** Primary backend server.
- **Apache Web 3:** Backup backend server.
- **AWS VPC:** Isolated network for all project resources.

All EC2 instances are deployed in the AWS Singapore region (`ap-southeast-1`), Availability Zone `ap-southeast-1a`.

## 3. Technologies Used

- Amazon Web Services (AWS)
- Terraform
- Nginx
- Apache HTTP Server
- Bash scripting
- Linux (Amazon Linux 2023)
- Git and GitHub

## 4. Project Structure

```text
project/
├── .gitignore
├── .terraform.lock.hcl
├── README.md
├── main.tf
├── variables.tf
├── locals.tf
├── outputs.tf
├── terraform.tfvars.example
├── modules/
│   ├── networking/
│   ├── security/
│   └── webserver/
└── scripts/
    ├── apache-setup.sh
    └── nginx-setup.sh
```

## 5. Deployment Instructions

### Prerequisites

Before deploying the infrastructure, ensure you have:

- An AWS account with access to the Singapore region.
- Terraform installed.
- AWS credentials configured.
- An SSH key pair.
- Git installed.

### Step 1: Navigate to the Project Directory

From the repository root, run:

```bash
cd Assignments/Assignment02/project
```

### Step 2: Configure Variables

Copy the example variables file:

```bash
cp terraform.tfvars.example terraform.tfvars
```

Update `terraform.tfvars` with the required configuration values.

### Step 3: Initialize Terraform

```bash
terraform init
```

### Step 4: Format and Validate Configuration

```bash
terraform fmt -recursive
terraform validate
```

### Step 5: Review Deployment Plan

```bash
terraform plan
```

### Step 6: Deploy Infrastructure

```bash
terraform apply
```

Review the proposed changes and enter `yes` when prompted.

## 6. Access the Application

After deployment, retrieve the Nginx public IP address:

```bash
terraform output nginx_public_ip
```

Open the following address in a web browser:

```text
https://<NGINX_PUBLIC_IP>
```

The project uses a self-signed SSL certificate. Therefore, the browser may display a security warning.

## 7. Testing and Verification

The following features were tested:

- Apache backend servers returned HTTP 200 responses.
- Nginx HTTPS access was verified.
- Nginx forwarded requests to backend servers.
- Load balancing between primary backend servers was tested.
- Backup backend activation was tested.
- Proxy caching was verified using cache MISS and HIT responses.
- Custom 404 and 502 error pages were tested.
- Rate limiting was verified using HTTP 429 responses.
- Security headers and HTTP-to-HTTPS redirection were checked.
- Nginx health monitoring returned HTTP 200.

## 8. Health Monitoring

The health-check script is located at:

```text
/usr/local/bin/nginx-health-check.sh
```

Run the health-check script:

```bash
sudo /usr/local/bin/nginx-health-check.sh
```

View the health-check log:

```bash
sudo cat /var/log/nginx/health-check.log
```

## 9. Destroy Infrastructure

After completing the demonstration and collecting the required screenshots, remove the AWS resources to avoid ongoing charges.

Run:

```bash
terraform destroy
```

Review the proposed destruction and enter `yes` when prompted.

Verify that the Terraform state is empty:

```bash
terraform state list
```

No resources should be listed after successful destruction.

**Note:** The infrastructure for this assignment has already been destroyed after testing and screenshot collection.

## 10. Security Notes

- Terraform state files and private SSH keys must not be committed to GitHub.
- The `terraform.tfvars` file is excluded from version control.
- The example variables file can be committed.
- Backend HTTP access is restricted through security groups.
- IMDSv2 is required for EC2 metadata access.
- The SSL certificate is self-signed and intended for demonstration purposes.

## 11. Conclusion

This project demonstrates how Terraform can automate the deployment of a multi-tier web infrastructure on AWS.

It also demonstrates Nginx reverse proxy configuration, load balancing, caching, HTTPS, rate limiting, backend failover, custom error handling, and health monitoring.

The infrastructure was successfully deployed, tested, documented, and destroyed after completion.
