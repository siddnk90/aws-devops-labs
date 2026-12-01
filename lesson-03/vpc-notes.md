# Lesson 3: VPC Fundamentals

## What I built (region: ap-south-1, Mumbai)
- VPC: sidd-lab-vpc, CIDR 10.0.0.0/16
- 2 public subnets (10.0.1.0/24, 10.0.2.0/24) across two Availability Zones
- 2 private subnets (10.0.11.0/24, 10.0.12.0/24) across two Availability Zones
- Internet Gateway: sidd-igw, attached to the VPC
- Public route table: 0.0.0.0/0 -> Internet Gateway, associated with the public subnets
- Private route table: local route only, associated with the private subnets

## Key concepts
- A subnet is public only because its route table sends 0.0.0.0/0 to an Internet Gateway
- Private subnets have no route to the internet; resources there stay unreachable from outside
- Every route table has a local route so resources inside the VPC can talk to each other
- Two Availability Zones give resilience if one data center fails
- The default VPC was left untouched

## Next
- Security Groups vs Network ACLs
- NAT Gateway for outbound access from private subnets
- Launch an EC2 instance in a public subnet and connect with SSH

## Security Groups vs Network ACLs
- Security Group: instance level, stateful, allow rules only
- NACL: subnet level, stateless, allow and deny rules, evaluated by rule number
- Because NACLs are stateless, return traffic needs an explicit rule (ephemeral ports 1024-65535)
- Created sidd-web-sg: SSH from my IP, HTTP from anywhere
- Created sidd-db-sg: MySQL (3306) allowed only from sidd-web-sg (security group reference)
- Created sidd-public-nacl with explicit allow rules; not yet associated with a subnet
- Never open SSH to 0.0.0.0/0

## EC2, SSH and Linux practice
- Launched a t3.micro Amazon Linux 2023 instance (sidd-web-1) in a public subnet with sidd-web-sg
- Connected over SSH with a .pem key; the private key stays on my laptop and is never committed to Git (.gitignore blocks *.pem)
- chmod 600 on a file makes it readable and writable only by the owner; chmod +x makes a script executable
- Installed Apache with dnf, started it with systemctl start/enable, and served a custom index.html on port 80
- A web page loading from the public IP confirmed the full path: Internet Gateway, public route table, security group, server

## Bastion host and NAT Gateway
- Launched a private instance (sidd-private-1) with no public IP in a private subnet; its security group allows SSH only from sidd-web-sg
- Reached it through the public instance using SSH jump (-J) with ssh-agent, so the key never leaves my laptop
- Before NAT: ping and curl from the private instance failed (no route to the internet)
- Created a NAT Gateway, added 0.0.0.0/0 -> NAT in the private route table; ping and curl then worked
- NAT is outbound only: the internet cannot start connections to private instances
- NAT Gateways are billed per hour; deleted it, removed the route and checked that no Elastic IP was left