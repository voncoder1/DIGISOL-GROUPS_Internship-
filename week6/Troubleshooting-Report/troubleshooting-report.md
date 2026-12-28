# Week 6 Troubleshooting Report

## 1. Public gateway package installation failed

**Symptom:** `apt update` and installation of Nginx could not reach Ubuntu package repositories. The terminal displayed connection timeouts and network-unreachable messages.

**Finding:** The public route table was found with its default route pointing to a NAT Gateway in `Blackhole` state.

**Correction:** The public subnet's default route was corrected to point to the attached Internet Gateway. A public instance also requires a public IPv4 address and suitable security-group and NACL rules.

## 2. Private instance could not connect through Session Manager

**Symptom:** AWS Systems Manager initially reported that the instance was not connected. The SSM Agent reported that it could not acquire valid EC2 identity credentials.

**Actions taken:** The EC2 IAM role `Digisol-EC2-SSM-Role` and Systems Manager permissions were checked. The instance's Systems Manager connection and network path were investigated. The private route table was found pointing to an Internet Gateway rather than the intended NAT Gateway route.

**Correction and outcome:** The private route was corrected to use a NAT Gateway for outbound connectivity. The user subsequently established a successful Session Manager shell on Backend 1.

## 3. Incorrect private route table target

**Symptom:** The private route table showed `0.0.0.0/0` pointing to an Internet Gateway.

**Correction:** The intended private-subnet default route is `0.0.0.0/0` to an available NAT Gateway located in a public subnet. The VPC local route `10.0.0.0/16 -> local` remains in place.

## 4. NACL rule testing

A Network ACL inbound rule was configured to deny TCP port 8080 from `0.0.0.0/0`, with a lower rule number than the general allow rule. This demonstrates how a specific deny rule is evaluated before a broader allow rule.

## Lessons learned

- Public subnets use an Internet Gateway as their default route.
- Private subnets use a NAT Gateway for outbound internet access when required.
- Systems Manager requires valid instance credentials, the correct IAM permissions, a running agent, and network connectivity to its service endpoints.
- Security groups and NACLs operate at different levels and have different stateful/stateless behaviour.
