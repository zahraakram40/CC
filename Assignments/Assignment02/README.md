
# Assignment 02: Deploy a Multi-Tier Web Stack with Terraform and Nginx

## Overview
This assignment demonstrates the deployment of a multi-tier web infrastructure on AWS using Terraform. Nginx acts as a reverse proxy and load balancer, distributing incoming requests across multiple Apache backend web servers.

## Technologies Used
- AWS EC2
- Terraform
- Nginx
- Apache HTTP Server
- Linux
- Git and GitHub

## Project Structure
- `project/` – Main Terraform project.
- `project/modules/networking/` – VPC and subnet configuration.
- `project/modules/security/` – Security group configuration.
- `project/modules/webserver/` – EC2 web server configuration.
- `project/scripts/` – Apache and Nginx installation scripts.

## Implemented Features
- Multi-tier AWS infrastructure.
- Modular Terraform configuration.
- Nginx reverse proxy and load balancing.
- HTTPS with a self-signed SSL certificate.
- Proxy caching.
- Backend health checking.
- Backup backend server.
- Rate limiting.
- Custom error pages.
- Security response headers.
- HTTP-to-HTTPS redirection.

## Documentation
See [`project/README.md`](project/README.md) for detailed setup instructions, configuration, testing, and implementation details.

## Security
Sensitive configuration files, Terraform state files, private keys, and generated outputs are excluded from Git using `.gitignore`.

## Author
zahraakram40
