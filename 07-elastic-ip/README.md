Elastic IP Configuration

Project Overview
This project demonstrates how I configured an AWS Elastic IP address and associated it with an EC2 instance.

The objective was to understand static public IP addressing and why Elastic IPs are useful for production workloads.

Technologies Used
AWS EC2
Elastic IP
Ubuntu Linux
Nginx

Architecture

Internet
    │
Elastic IP
    │
EC2 Instance
    │
Nginx Website

Tasks Completed
1. Allocated an Elastic IP
Created a new Elastic IP address in AWS:

16.192.230.116
2. Associated the Elastic IP
Attached the Elastic IP to my EC2 instance hosting a static website.

Result:

Public access remained available through the Elastic IP.
3. Verified Website Accessibility
Accessed the website through:

http://16.192.230.116
Successfully loaded the website hosted on the EC2 instance.

4. Tested Stop and Start Operations
Stopped the EC2 instance.

Started the EC2 instance again.

Verified:

Elastic IP remained unchanged.
Skills Demonstrated
Elastic IP Administration
EC2 Networking
Website Hosting
Public IP Management
Verification and Testing

Key Learnings

Standard public IP addresses can change after a stop/start cycle.
Elastic IP addresses remain persistent.
Elastic IPs provide stable endpoints for applications.
DNS records become easier to manage when using static addresses.

Outcome
Successfully configured and verified an Elastic IP address that remained attached to the EC2 instance even after stopping and starting the server.
