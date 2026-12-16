# Building a Custom AWS VPC with Public and Private Subnets

## Introduction

As part of my Network and Cloud Engineering internship at Digisol, I built a custom Amazon Virtual Private Cloud (VPC) using the AWS Management Console. The objective was to create a segmented network with public and private subnets across two Availability Zones, configure controlled internet connectivity, and securely access a private EC2 instance without exposing it directly to the internet.

## 1. Creating the VPC

I created a VPC named `Digisol-Week5-VPC` with the IPv4 CIDR block `10.0.0.0/16`.

## 2. Designing the Subnets

Four /24 subnets were created across two Availability Zones:

| Subnet | CIDR block | Network role |
|---|---|---|
| Digisol-Public-A | `10.0.1.0/24` | Public |
| Digisol-Public-B | `10.0.2.0/24` | Public |
| Digisol-Private-A | `10.0.11.0/24` | Private |
| Digisol-Private-B | `10.0.12.0/24` | Private |

The public and private subnet pairs were distributed across two Availability Zones to demonstrate network segmentation and availability-zone separation.

## 3. Internet Gateway and Public Routing

I created an Internet Gateway named `Digisol-Week5-IGW` and attached it to the VPC. I then created a public route table named `Digisol-Public-RT` with a default route:

`0.0.0.0/0 → Digisol-Week5-IGW`

The public route table was associated with both public subnets. Automatic public IPv4 assignment was enabled for the public subnets only.

## 4. NAT Gateway and Private Routing

I created a public NAT Gateway named `Digisol-Week5-NAT` in `Digisol-Public-A` and allocated an Elastic IP address to it. I created a private route table named `Digisol-Private-RT` with the default route:

`0.0.0.0/0 → Digisol-Week5-NAT`

The private route table was associated with both private subnets. This allows private instances to initiate outbound internet connections without requiring public IPv4 addresses.

This lab uses one NAT Gateway as a cost-conscious design. Both private subnets therefore depend on the NAT Gateway in Availability Zone A. A production design requiring stronger Availability Zone resilience would normally consider a NAT Gateway in each Availability Zone and separate private route tables.

**Cost note:** NAT Gateways incur hourly and data-processing charges, and an allocated public IPv4 address may also incur charges. The NAT Gateway's deletion and the release of its Elastic IP must be verified in the AWS console before assuming that recurring charges have stopped.

## 5. Private EC2 Instance

I created an IAM role named `Digisol-Week5-SSM-Role` for EC2 and attached the AWS-managed policy `AmazonSSMManagedInstanceCore`.

I launched an Ubuntu EC2 instance named `Digisol-Week5-Private-Server` in `Digisol-Private-A`. The instance was configured without a public IPv4 address and without an inbound SSH security group rule. The IAM role was attached to the instance through its instance profile.

## 6. Secure Administration with Session Manager

I used AWS Systems Manager Session Manager to open a browser-based terminal session to the private EC2 instance. This provided administrative access without requiring a public IP address, an SSH key pair, or an inbound SSH port. The instance communicates outbound with Systems Manager; in this lab, private-subnet internet-bound traffic is routed through the NAT Gateway.

## 7. Connectivity Verification

The following commands were used from the private instance to inspect its network configuration and verify connectivity:

- `ip addr` — inspect network interfaces and assigned addresses.
- `ip route` — inspect the routing table.
- `ping -c 4 8.8.8.8` — test outbound IP connectivity.
- `nslookup google.com` — test DNS resolution.
- `curl -I https://www.google.com` — test HTTPS connectivity.
- `sudo apt update` — verify access to package repositories.

The connectivity checks were reported as completed during the lab. Actual terminal outputs and screenshots should be retained as supporting evidence.

## 8. Key Learning Outcomes

This exercise provided practical experience with VPC design, CIDR addressing, subnet segmentation, route tables, Internet Gateways, NAT Gateways, EC2, IAM instance roles, and Systems Manager Session Manager. It also demonstrated the importance of controlling access to private resources and monitoring billable cloud infrastructure.

## Conclusion

The Week 5 exercise demonstrated how AWS networking components work together to provide segmented cloud networking and controlled outbound connectivity. A private EC2 instance was accessed successfully through Session Manager without a public IP address or inbound SSH access. The design is suitable as a learning lab; production deployment would require additional availability, monitoring, security, and cost considerations.

#AWS #AmazonVPC #CloudNetworking #EC2 #AWSSystemsManager #NetworkEngineering #CloudSecurity
