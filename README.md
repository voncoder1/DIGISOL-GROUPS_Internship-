# Digisol Network & Cloud Engineering Internship

A practical record of my Network and Cloud Engineering internship at Digisol.

This repository documents the technical projects, configurations, experiments, troubleshooting activities, and deliverables completed throughout the internship.

## Technical Areas

- Computer networking and network troubleshooting
- Linux administration
- IP addressing and subnetting
- Web servers and reverse proxies
- Load balancing
- AWS cloud infrastructure
- Virtual Private Clouds (VPCs)
- Network security and traffic monitoring
- Infrastructure deployment and documentation

## Development Environment

- Operating System: Ubuntu on WSL 2
- Version Control: Git and GitHub
- Cloud Platform: Amazon Web Services (AWS)
- Web Server: Nginx
- Application Backend: Python Flask
- Networking Tools: curl, dig, ip, ping, traceroute, tcpdump
- Monitoring: AWS CloudWatch and VPC Flow Logs

## Repository Structure

| Folder | Description |
|---|---|
| networking/ | Networking exercises and practical configurations |
| week3/ | Nginx gateway, web server and HTTPS configuration |
| week4/ | Load balancing, multiple backends, security headers and testing |
| week5/ | AWS VPC creation, subnetting, gateways and routing |
| week6/ | Secure VPC, public Nginx gateway, private backends, security groups, NACLs and Flow Logs |

## Internship Progress

### Week 3 — Nginx Gateway
- Configured Nginx as a web server and reverse proxy.
- Connected the gateway to a Flask backend.
- Configured HTTPS using a self-signed TLS certificate.

### Week 4 — Load Balancing
- Deployed multiple Flask backend servers.
- Configured Nginx load balancing.
- Explored round-robin, weighted, least-connections and IP-hash methods.
- Tested backend availability, TLS, security headers and rate limiting.

### Week 5 — AWS VPC
- Created a custom AWS VPC.
- Configured public and private subnets.
- Created and attached an Internet Gateway.
- Configured public and private route tables.
- Set up NAT Gateway routing for private subnet outbound access.

### Week 6 — Project 2: Secure VPC
- Deployed an Nginx gateway in a public subnet.
- Deployed backend application servers in private subnets.
- Configured security groups to restrict backend access.
- Tested Network ACL rules.
- Enabled and reviewed VPC Flow Logs in CloudWatch.
- Investigated routing, package installation and Systems Manager connectivity issues.

## Project Deliverables

Each weekly project folder contains its relevant technical work and documentation.

The Week 6 folder includes:
- Secure VPC architecture diagram
- Security group and Network ACL rule documentation
- VPC Flow Logs findings
- Troubleshooting report
- Gateway and backend demonstration screenshots
- Internship report

## Purpose

This repository serves as a technical portfolio of my practical learning and project work in Network Engineering, Cloud Infrastructure and Network Security.

