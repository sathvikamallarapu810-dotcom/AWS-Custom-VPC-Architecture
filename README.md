# AWS-Custom-VPC-Architecture
Created a custom AWS VPC with public and private subnets, Internet Gateway, Route Table, and EC2 deployment.

## 📌 Project Overview

This project demonstrates how to design and deploy a **custom AWS networking environment** using Amazon Virtual Private Cloud (VPC).

In this project, I created a custom VPC, configured public and private subnets, attached an Internet Gateway, configured Route Tables, and launched an EC2 instance inside the custom network.

The goal of this project was to understand how AWS networking works behind cloud applications and how resources communicate securely.

---

# 🏗️ Architecture Diagram

                     Internet
                        |
                        |
             Internet Gateway
                cloud-lab-igw
                        |
                        |
             cloud-lab-vpc
             CIDR: 10.0.0.0/16

                        |
             Public Route Table
             0.0.0.0/0 → IGW

                |
      -------------------------
      |                       |
      |                       |

Public Subnet Private Subnet
10.0.1.0/24 10.0.2.0/24

      |
      |
 EC2 Instance

cloud-lab-vpc-server


---

# ☁️ AWS Services Used

## Amazon VPC
Used to create a logically isolated virtual network in AWS.

## Subnets
Created separate public and private sections inside the VPC.

## Internet Gateway
Enabled communication between the VPC and the internet.

## Route Tables
Defined traffic routing rules inside the VPC.

## Amazon EC2
Launched a virtual server inside the custom public subnet.

## Security Groups
Configured inbound access rules for SSH and HTTP traffic.

---

# ⚙️ Implementation Steps

## 1. Created Custom VPC

Created a new VPC with the following configuration:
VPC Name:
cloud-lab-vpc
IPv4 CIDR Block:
10.0.0.0/16
This CIDR block provides a private IP address range for AWS resources.--

# 2. Created Subnets
## Public Subnet
Configuration:
Subnet Name:
cloud-lab-public-subnet
CIDR Block:
10.0.1.0/24


Purpose:
- Hosts internet-facing resources.
- Used for EC2 web servers.
---

## Private Subnet

Configuration:
Subnet Name:
cloud-lab-private-subnet
CIDR Block:
10.0.2.0/24


Purpose:
- Used for internal resources.
- Designed for secure services like databases.
---

# 3. Created Internet Gateway

Created an Internet Gateway:
Name:
cloud-lab-igw
Attached it to:
cloud-lab-vpc
Purpose:

- Allows communication between VPC resources and the internet.

---

# 4. Configured Route Table

Created a public route table:

cloud-lab-public-route-table


Added internet route:


Destination:
0.0.0.0/0

Target:
Internet Gateway


Associated the route table with:


cloud-lab-public-subnet


This made the subnet publicly accessible.

---

# 5. Launched EC2 Instance

Created an EC2 instance inside the custom VPC.

Configuration:


Instance Name:
cloud-lab-vpc-server

Subnet:
cloud-lab-public-subnet

Operating System:
Ubuntu

Access:
SSH


Connected successfully using SSH.

---

# 🔐 Security Configuration

Configured Security Group rules:

| Type | Port | Source |
|------|------|--------|
| SSH | 22 | My IP |
| HTTP | 80 | 0.0.0.0/0 |

SSH was used for secure remote access.

HTTP was enabled for web traffic.

---

# 📸 Project Screenshots

## VPC Created

![VPC Created](screenshots/vpc-created.png)
<img width="959" height="509" alt="Screenshot 2026-07-22 235449" src="https://github.com/user-attachments/assets/ebcfe1de-b65c-455a-a4a1-9ac7fe47c6ff" />



## Subnets Created

![Subnets](screenshots/subnet-created.png)
<img width="953" height="532" alt="Screenshot 2026-07-22 235623" src="https://github.com/user-attachments/assets/f1966aa9-3e5f-4ba1-93f0-8c7d45131311" />


## Internet Gateway

![Internet Gateway](screenshots/internet-gateway.png)
<img width="952" height="530" alt="Screenshot 2026-07-22 235726" src="https://github.com/user-attachments/assets/5e0603a4-9cd6-4f48-a1e0-90c54e829530" />


## Route Table Configuration

![Route Table](screenshots/route-table.png)
<img width="955" height="524" alt="Screenshot 2026-07-22 235756" src="https://github.com/user-attachments/assets/3e31f123-6cad-40bc-99fc-adaa0eda4676" />


## EC2 Instance in Custom VPC

![EC2 Instance](screenshots/ec2-vpc-instance.png)
<img width="953" height="530" alt="Screenshot 2026-07-22 235841" src="https://github.com/user-attachments/assets/3da606d7-2339-4380-ac57-bffbfeb98801" />


---

# 🎯 Key Learnings

Through this project, I learned:

✅ How to create a custom AWS VPC  
✅ CIDR block planning  
✅ Creating public and private subnets  
✅ Internet Gateway configuration  
✅ Route Table configuration  
✅ Subnet association  
✅ EC2 networking  
✅ Secure SSH connection  
✅ AWS networking fundamentals  

---

# 🚀 Future Improvements

Future enhancements planned:

- Add NAT Gateway for private subnet internet access
- Deploy EC2 in private subnet
- Add Application Load Balancer
- Connect RDS database
- Build a complete three-tier architecture

---

# 💻 Skills Demonstrated

Cloud:

AWS VPC
AWS EC2
AWS Networking
AWS Security Groups

Networking:

CIDR
Subnetting
Routing
Internet Connectivity
---

# 👨‍💻 Author
**Sathvika**
B.Tech Computer Science Engineering Student

Learning:
- AWS Cloud
- Cloud Infrastructure
- DevOps Fundamentals

---

⭐ If you find this project useful, feel free to explore the repository.
