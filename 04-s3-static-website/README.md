S3 Static Website Hosting
Project Overview
This project demonstrates how I hosted a static website using Amazon S3 without provisioning a web server.

The objective was to understand object storage, static website hosting, bucket policies, and public access management.

Technologies Used
Amazon S3
Static Website Hosting
Bucket Policies

HTML Architecture

Internet
   │
Amazon S3 Bucket
   │
index.html
   │
Static Website Endpoint

Tasks Completed

1. Created an S3 Bucket
Created a unique S3 bucket:

john-samu-devops-lab-2026
2. Uploaded Website Files
Uploaded:

index.html
containing a simple personal webpage.

3. Enabled Static Website Hosting
Configured:

Static Website Hosting
and defined:

Index Document:
index.html
4. Configured Public Access
Disabled Block Public Access settings and applied a bucket policy allowing public read access.

Example policy:

{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::john-samu-devops-lab-2026/*"
    }
  ]
}
5. Verified Website Accessibility
Successfully accessed the website through the S3 website endpoint.

Website content:

Hello from Amazon S3!

My name is John Samu

This website is hosted directly from an S3 bucket.

Skills Demonstrated

Amazon S3 Administration
Object Storage
Static Website Hosting
Bucket Policies
Public Access Management
Website Deployment

Key Learnings

S3 can host static websites without EC2.
Bucket names must be globally unique.
Website files are stored as S3 objects.
Bucket policies control access permissions.
S3 is suitable for static content such as HTML, CSS, JavaScript, images, and documents.

Outcome
Successfully deployed and accessed a static website hosted directly from Amazon S3 using static website hosting.
