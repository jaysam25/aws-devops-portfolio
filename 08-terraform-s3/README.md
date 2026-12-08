Terraform S3 Bucket Deployment
Project Overview
This project demonstrates Infrastructure as Code (IaC) using Terraform to provision and manage AWS resources.

The objective was to learn how to automate cloud infrastructure deployment instead of manually creating resources through the AWS Management Console.

Technologies Used
Terraform
AWS CLI
AWS S3
IAM
Ubuntu Linux (WSL)
Architecture
Terraform
    │
AWS Provider
    │
AWS API
    │
Amazon S3 Bucket

Tasks Completed

1. Installed Terraform
Verified installation using:

terraform --version
2. Configured AWS Authentication
Configured AWS CLI credentials:

aws configure
Verified access:

aws sts get-caller-identity
3. Created Terraform Configuration
Created a Terraform configuration file:

resource "aws_s3_bucket" "terraform_lab" {
  bucket = "john-samu-devops-terraform-2026-001"
}
4. Initialized Terraform
Executed:

terraform init
Downloaded the AWS provider and initialized the workspace.

5. Validated Configuration
Executed:

terraform validate
Result:

Success! The configuration is valid.
6. Reviewed Execution Plan
Executed:

terraform plan
Terraform generated an execution plan showing:

Plan: 1 to add, 0 to change, 0 to destroy.
7. Deployed Infrastructure
Executed:

terraform apply
Successfully created an S3 bucket in AWS.

Result:

Resources: 1 added.
8. Managed Terraform State
Examined deployed resources:

terraform state list
Result:

aws_s3_bucket.terraform_lab
9. Destroyed Infrastructure

Executed:
terraform destroy
Result:

Resources: 1 destroyed.
Verified successful deletion.

Skills Demonstrated
Infrastructure as Code (IaC)
Terraform Workflow
AWS Automation
State Management
Cloud Resource Lifecycle Management
AWS Authentication

Key Learnings

Infrastructure can be defined and managed using code.
Terraform maintains state information about resources.
Terraform plans should always be reviewed before applying.
Resources can be safely created and removed using Terraform.
Infrastructure becomes repeatable and version-controlled.

Terraform Commands Used
terraform init
terraform validate
terraform plan
terraform apply
terraform state list
terraform plan -destroy
terraform destroy

Outcome
Successfully provisioned, managed, and destroyed AWS infrastructure using Terraform and Infrastructure as Code principles.
