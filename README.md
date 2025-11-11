# AWS CloudFormation – Creating EC2 & Security Group

This project contains my first AWS CloudFormation (CFT) YAML template that deploys:
- A Security Group allowing SSH (22) and HTTP (80)
- An EC2 instance using that Security Group

## What It Does ?

The template:
- Creates a Security Group inside selected VPC
- Launches an EC2 instance (Amazon Linux 2) within that VPC
- Attaches the SG to allow SSH and HTTP traffic

## CloudFormation Template :
File: `template.yaml`

## To deploy:
1. Go to AWS → CloudFormation → Stacks
2. Click **Create stack → With new resources (standard)**
3. Upload `template.yaml`
4. Name the stack (e.g. `First-Yaml`)
5. Review → Create
6. Wait for **CREATE_COMPLETE**
7. Verify the EC2 and Security Group under EC2 console

#### Screenshots : 
![Creation in progress](./Screenshots/Creation_inprogress.PNG)
![Stack Success](./Screenshots/Yaml_suceeded.PNG)
![Ec2 Running](./Screenshots/Ec2_up.PNG)