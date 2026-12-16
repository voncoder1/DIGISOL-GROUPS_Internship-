# Digisol Internship — Week 5

## AWS Networking: Build a VPC by Hand

This folder contains the Week 5 written article and architecture diagram source.

### Files
- `vpc-build-article.md` — technical article draft describing the VPC lab.
- `Digisol-Week5-VPC-Architecture.drawio` — editable diagrams.net/draw.io diagram.
- `Digisol-Week5-VPC-Architecture.svg` — vector export of the architecture diagram.
- `Digisol_Week5_Internship_Report.docx` — weekly report.

### Implemented lab topology
- VPC: `10.0.0.0/16`
- Public A: `10.0.1.0/24`
- Public B: `10.0.2.0/24`
- Private A: `10.0.11.0/24`
- Private B: `10.0.12.0/24`
- Internet Gateway: `Digisol-Week5-IGW`
- Public route table: `Digisol-Public-RT`
- NAT Gateway: `Digisol-Week5-NAT` in Public Subnet A
- Private route table: `Digisol-Private-RT`
- Private EC2: `Digisol-Week5-Private-Server`
- SSM role: `Digisol-Week5-SSM-Role`

### Important notes
This is a one-NAT-Gateway learning-lab design. Both private subnets use the NAT Gateway in Availability Zone A, so the design is not Availability-Zone resilient. NAT Gateways incur AWS charges. Verify NAT Gateway deletion and Elastic IP release in the AWS console if the lab is no longer using them.

Add actual AWS console and terminal screenshots to the weekly report before submitting it. The GitHub article should be published only after reviewing the final wording and adding any screenshots or diagram links you want to include.
