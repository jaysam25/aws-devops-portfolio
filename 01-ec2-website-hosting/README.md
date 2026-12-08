EC2 Website Hosting
Project Overview
This project demonstrates how I deployed and hosted a static website on an AWS EC2 instance using Ubuntu Linux and Nginx.

The goal was to learn cloud compute fundamentals, remote server access, Linux administration, web server configuration, and website hosting.

Technologies Used

AWS EC2
Ubuntu Linux
Nginx
SSH
Security Groups

Architecture
Internet
   │
Public IP
   │
AWS Security Group
   │
EC2 Instance (Ubuntu)
   │
Nginx
   │
index.html

Tasks Completed

1. Launched an EC2 Instance
Created an Ubuntu EC2 instance in AWS.
Configured a Security Group.
Generated and downloaded an SSH key pair.
2. Connected to EC2 Using SSH
ssh -i john-key.pem ubuntu@<public-ip>
3. Installed Nginx
sudo apt update
sudo apt install nginx -y
4. Created a Custom Website

Created a custom index.html page containing:

Hello from AWS EC2!

My name is John Samu

This website is hosted on Ubuntu Linux, Nginx and AWS EC2.

Built during my DevOps learning journey.

5. Verified Public Access
Configured Security Group rules to allow:

SSH (Port 22)
HTTP (Port 80)
Verified website accessibility from a browser using the EC2 public IP address.

Skills Demonstrated
AWS EC2 Administration
Linux Server Management
SSH Connectivity
Security Group Configuration
Nginx Installation
Website Deployment
Troubleshooting

Key Learnings
How EC2 instances are provisioned.
How Security Groups control inbound traffic.
How Nginx serves web content.
How websites are hosted on cloud infrastructure.
Basic troubleshooting of Linux and SSH connectivity.

Outcome
Successfully deployed and accessed a custom website hosted on an AWS EC2 instance running Ubuntu Linux and Nginx.
