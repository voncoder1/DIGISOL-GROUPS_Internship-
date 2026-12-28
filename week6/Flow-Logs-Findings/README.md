# VPC Flow Logs Findings

## What was reviewed
VPC Flow Logs were enabled and their records were viewed in CloudWatch Logs.

## Observed records
The supplied CloudWatch screenshot shows records involving private address `10.0.11.31` and external addresses including `16.171.82.185` and `16.171.81.237`. The visible records include traffic on destination port `443`.

The action field at the end of the visible records is `ACCEPT`.

## Interpretation
`ACCEPT` means the traffic represented by that flow record was permitted by the network controls evaluated for the flow. The visible entries are consistent with accepted HTTPS-related traffic involving the private instance.

The screenshot is a sample of observed records, not a complete traffic history. This submission reports the records visible in the supplied evidence and does not claim an unobserved outcome.

## Why Flow Logs are useful
Flow Logs provide network-level visibility into traffic metadata, including source and destination addresses, ports, protocol, packet/byte counts, and whether the traffic was accepted or rejected. They help investigate routing and filtering problems without capturing packet payloads.
