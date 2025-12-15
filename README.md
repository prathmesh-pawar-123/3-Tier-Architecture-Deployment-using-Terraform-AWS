# 3-Tier-Architecture-Deployment-using-Terraform-AWS
3-Tier Architecture Deployment using Terraform on AWS

📌 Project Overview

This project demonstrates 3-Tier Architecture deployment on AWS using Terraform. Infrastructure is created and managed using Infrastructure as Code (IaC). The architecture follows a structured sequence based on the available screenshots and implementation flow.

Architecture Tiers

Presentation Tier – Web Server (EC2)

Application Tier – Application Server (EC2)

Database Tier – Database Server (EC2 / RDS if extended)



---

📂 Project Sequence 

1️⃣ GitHub Repository

Terraform code is stored and version-controlled using GitHub.

Repository contains all .tf files required for infrastructure provisioning.


Files included:

main.tf – Core resource definitions

variables.tf – Input variables

output.tf – Output values

![](./img/github%20repo.png)



---

2️⃣ EC2 Instances

EC2 instances are created for:

Web Tier

Application Tier

Database Tier


Instances are launched using Terraform aws_instance resource.

Key pair and security groups are attached.


Key Features:

Amazon Linux AMI

Instance type configurable using variables

Separate instances for each tier

![](./img/EC2%20instance.png)



---

3️⃣ VPC (Virtual Private Cloud)

A custom VPC is created to isolate the infrastructure.

CIDR block is defined using variables.

Enables secure and scalable network design.


VPC Components:

Custom CIDR block

DNS support enabled

DNS hostnames enabled

![](./img/VPC.png)



---

4️⃣ Subnets

Multiple subnets are created inside the VPC.

Subnets are divided based on tiers:

Public Subnet – Web Tier

Private Subnet – Application Tier

Private Subnet – Database Tier


![](./img/subnets.png)