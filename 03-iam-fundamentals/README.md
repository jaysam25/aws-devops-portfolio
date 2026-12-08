IAM Fundamentals
Project Overview
This project demonstrates the use of AWS Identity and Access Management (IAM) to securely manage users, groups, permissions, and access to AWS resources.

The objective was to understand authentication, authorization, and the principle of least privilege.

Technologies Used
AWS IAM
IAM Users
IAM Groups
IAM Policies
Multi-Factor Authentication (MFA)

Architecture

AWS Account
     │
     ├── IAM Users
     │
     ├── IAM Groups
     │
     └── IAM Policies

Tasks Completed
1. Created IAM Users
Created IAM users to understand how AWS accounts can securely manage access without sharing the root account.

2. Created IAM Groups
Created groups and assigned permissions through group membership.

Examples:

Administrators
Developers
Support Team
3. Assigned Policies
Attached AWS managed policies to users and groups.

Examples:

AdministratorAccess
ReadOnlyAccess
4. Explored Least Privilege
Learned how users should only be granted permissions necessary to perform their jobs.

5. Created Terraform IAM User
Created a dedicated IAM user:

terraform-user
Used for AWS CLI and Terraform authentication instead of using the root account.

Skills Demonstrated
Identity Management
Access Control
AWS Security Best Practices
IAM Policy Management
Principle of Least Privilege
Key Learnings
Root accounts should not be used for daily administration.
IAM users provide individual identities.
IAM groups simplify permission management.
Policies define permissions.
MFA increases account security.

Outcome
Successfully configured IAM users, groups, and permissions while learning AWS security best practices.
