# Custom VPC Web Deployment on AWS

This project demonstrates how to design and configure a custom Virtual Private Cloud (VPC) on AWS and deploy a web application inside it. 

The primary goal of this project was to understand AWS networking fundamentals such as CIDR blocks, subnets, Internet Gateway, route tables, and security groups, and then validate the setup by successfully deploying and accessing a web application hosted on an EC2 instance.

This project focuses on infrastructure and networking architecture rather than application development.

---

## Project Objective

The objective of this project was to:

- Create a custom VPC from scratch
- Design and configure a public subnet
- Enable internet access using an Internet Gateway
- Configure route tables correctly
- Set up security groups for controlled access
- Deploy and access a web application inside the custom network

This project helped strengthen understanding of AWS networking and infrastructure-level configuration.

---

## Architecture Overview

The architecture consists of:

- Custom VPC with a defined CIDR block
- Public Subnet within the VPC
- Internet Gateway attached to the VPC
- Route Table configured for internet access
- Security Group controlling inbound traffic
- EC2 instance deployed inside the public subnet
- IAM Role attached to EC2 for secure S3 access
- Web application running on EC2

---

## AWS Services Used

- Amazon VPC
- Subnets
- Internet Gateway
- Route Tables
- Security Groups
- Amazon EC2
- IAM Role
- Amazon S3

---

## Implementation Steps

1. Created a custom VPC with CIDR block 10.0.0.0/16.
2. Created a public subnet with CIDR block 10.0.1.0/24.
3. Enabled auto-assign public IP for the subnet.
4. Created and attached an Internet Gateway to the VPC.
5. Created a route table and added a default route (0.0.0.0/0) pointing to the Internet Gateway.
6. Associated the route table with the public subnet.
7. Created a custom security group allowing SSH and web traffic.
8. Launched an EC2 instance inside the custom VPC.
9. Attached an IAM role to the EC2 instance.
10. Deployed and accessed the web application successfully.

---

## Key Learnings

- Understanding how CIDR blocks define IP address ranges.
- Difference between default VPC and custom VPC.
- How public subnets provide internet connectivity.
- How route tables control traffic flow.
- Importance of security groups in controlling inbound access.
- How EC2 interacts with other AWS services inside a VPC.
- How to troubleshoot networking issues when an application is not accessible.

---

## Future Enhancements

- Add a private subnet and move database layer to private network
- Implement a 2-tier architecture
- Add Application Load Balancer
- Configure Auto Scaling
- Convert to a 3-tier architecture

---

## Conclusion

This project strengthened practical understanding of AWS networking concepts and infrastructure deployment. It demonstrates the ability to configure core networking components required in real-world cloud environments and deploy applications within a structured VPC architecture.
