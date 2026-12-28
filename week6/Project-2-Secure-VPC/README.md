# Project 2: Secure VPC

## Objective
Deploy an Nginx gateway in a public subnet and keep application backends in private subnets. Public web requests are intended to reach the gateway, while the Flask backends accept application traffic from the gateway security group only.

## Lab environment
- AWS Region: eu-north-1 (Europe/Stockholm)
- VPC: Digisol-Week5-VPC — 10.0.0.0/16
- Public subnet: Digisol-Public-A — 10.0.1.0/24
- Private subnet A: Digisol-Private-A — 10.0.11.0/24
- Private subnet B: Digisol-Private-B — 10.0.12.0/24
- Nginx gateway public IPv4: 13.60.223.54
- Nginx gateway private IPv4: 10.0.1.242
- Backend 1 private IPv4: 10.0.11.21
- Backend 2 private IPv4: 10.0.12.169

## Instances and services
- Digisol-Week6-Nginx: public subnet, Nginx reverse proxy.
- Digisol-Week6-Backend-1: private subnet A, Flask application on TCP 5000.
- Digisol-Week6-Backend-2: private subnet B, Flask application on TCP 5000.

## Security configuration
The intended security-group and Network ACL rules, with reasons, are documented in `security-rules.md`.

## Nginx configuration
The configuration file used for the gateway is in `configs/digisol-nginx.conf`.

## Architecture
The editable Draw.io diagram is in `diagrams/`. It represents the public gateway and private backend layout.

