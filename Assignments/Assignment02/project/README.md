# Assignment 02: Deploy a Multi-Tier Web Stack with Terraform and Nginx

## 1. Project Overview

This project deploys a multi-tier web application infrastructure on AWS using Terraform.

The infrastructure contains:
- One Nginx reverse proxy server.
- Three Apache backend web servers.
- One custom VPC and public subnet.
- Internet Gateway and route table.
- Security groups controlling network access.
- HTTPS using a self-signed SSL certificate.
- Nginx load balancing, caching, rate limiting, and custom error pages.
- A health-check script for monitoring Nginx.

## 2. Architecture

The architecture consists of one Nginx server receiving client requests and forwarding them to Apache backend servers.

- Nginx Proxy: Public entry point for HTTP and HTTPS traffic.
- Apache Web 1: Primary backend server.
- Apache Web 2: Primary backend server.
- Apache Web 3: Backup backend server.
- AWS VPC: Isolated network for all project resources.

All EC2 instances are deployed in the Singapore region (ap-southeast-1), Availability Zone ap-southeast-1a.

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
Assignment02/
├── README.md
├── project/
│   ├── main.tf
│   ├── variables.tf
│   ├── locals.tf
│   ├── outputs.tf
│   ├── terraform.tfvars.example
│   ├── modules/
│   │   ├── networking/
│   │   ├── security/
│   │   └── webserver/
│   └── scripts/
│       ├── apache-setup.sh
│       └── nginx-setup.sh
└── screenshots/
```

## 5. Deployment Instructions

### Prerequisites

- An AWS account with access to the Singapore region.
- Terraform installed.
- AWS credentials configured.
- An SSH key pair.
- Git installed.

### Configure Variables

Copy the example variables file and update the required values:

```bash
cp terraform.tfvars.example terraform.tfvars
```

### Initialize Terraform

```bash
terraform init
```

### Validate Configuration

```bash
terraform fmt -recursive
terraform validate
```

### Review Deployment Plan

```bash
terraform plan
```

### Deploy Infrastructure

```bash
terraform apply
```

Review the plan and confirm with `yes` when prompted.

## 6. Access the Application

After deployment, retrieve the Nginx public IP:

```bash
terraform output nginx_public_ip
```

Open the following address in a browser:

```text
https://<NGINX_PUBLIC_IP>
```

The project uses a self-signed SSL certificate, so the browser may display a security warning.

## 7. Testing and Verification

The following features were tested:

- Apache backend servers returned HTTP 200 responses.
- Nginx HTTPS access was verified.
- Nginx forwarded requests to the backend servers.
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

Run it with:

```bash
sudo /usr/local/bin/nginx-health-check.sh
```

View the health-check log:

```bash
sudo cat /var/log/nginx/health-check.log
```

## 9. Destroy Infrastructure

After completing the demonstration and collecting screenshots, remove the AWS resources to avoid ongoing charges.

Run:

```bash
terraform destroy
```

Review the proposed destruction and confirm with `yes`.

Verify that the Terraform state is empty:

```bash
terraform state list
```

## 10. Security Notes

- Terraform state files and private SSH keys must not be committed to GitHub.
- The `terraform.tfvars` file is excluded from version control.
- The example variables file can be committed.
- Backend HTTP access is restricted through security groups.
- IMDSv2 is required for EC2 metadata access.
- The SSL certificate used in this project is self-signed and intended for demonstration purposes.

## 11. Conclusion

This project demonstrates infrastructure automation using Terraform and the deployment of a multi-tier web architecture on AWS. It includes Nginx reverse proxy configuration, Apache backend servers, load balancing, caching, security controls, rate limiting, custom error handling, and health monitoring.
