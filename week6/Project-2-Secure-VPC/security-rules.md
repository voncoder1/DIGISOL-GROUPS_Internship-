# Security Group and Network ACL Rules

## Security groups

### Digisol-Nginx-SG — attached to the public Nginx gateway

| Direction | Protocol | Port | Source / destination | Reason |
|---|---|---:|---|---|
| Inbound | TCP | 80 | 0.0.0.0/0 | Allow public HTTP requests and HTTP-to-HTTPS redirection. |
| Inbound | TCP | 443 | 0.0.0.0/0 | Allow public HTTPS requests to the Nginx gateway. |
| Outbound | All | All | 0.0.0.0/0 | Allow the gateway to reach private backends and required external services. |

No inbound SSH rule was part of the intended configuration.

### Digisol-Backend-SG — attached to both private backends

| Direction | Protocol | Port | Source / destination | Reason |
|---|---|---:|---|---|
| Inbound | TCP | 5000 | Digisol-Nginx-SG | Permit Flask application traffic from the Nginx gateway security group only. |
| Outbound | All | All | 0.0.0.0/0 | Permit responses and required outbound access, including package updates or Systems Manager connectivity through the configured egress path. |

Security groups are stateful. Response traffic for an allowed connection is automatically permitted.

## Network ACL test recorded in the supplied screenshot

The supplied AWS rule-editing screenshot shows these inbound rules:

| Rule number | Protocol | Port | Source | Action | Reason |
|---:|---|---:|---|---|---|
| 90 | TCP | 8080 | 0.0.0.0/0 | DENY | Temporarily block TCP port 8080 to demonstrate subnet-level traffic filtering. |
| 100 | All traffic | All | 0.0.0.0/0 | ALLOW | Permit other traffic not matched by an earlier rule. |
| * | All traffic | All | 0.0.0.0/0 | DENY (default) | Deny traffic not matched by a numbered rule. |

NACL rules are evaluated from the lowest rule number upward. Therefore rule 90 is evaluated before rule 100.

## Security group and NACL difference

- Security groups are stateful controls attached to network interfaces. They support allow rules; return traffic is automatically permitted.
- Network ACLs are stateless controls applied at subnet boundaries. Inbound and outbound rules must both allow the required traffic, including return traffic on ephemeral ports.

The screenshot proves the deny rule was configured on the ACL editing screen. It does not, by itself, prove a particular connection was blocked; that conclusion requires a corresponding connectivity test.
