EBS Volumes and Snapshots
Project Overview
This project demonstrates the use of Amazon Elastic Block Store (EBS) volumes and EBS snapshots in AWS.

The objective was to understand persistent storage, data durability, backup strategies, and disaster recovery concepts for EC2 instances.

Technologies Used

AWS EC2
Amazon EBS
EBS Snapshots
Ubuntu Linux
Architecture
EC2 Instance
      │
      ▼
EBS Volume
      │
      ▼
Snapshot
      │
      ▼
Backup Stored in AWS
Tasks Completed

1. Verified EBS Persistence
Created a test file:

echo "John EBS Test" > ~/ebs-test.txt
Verified:

cat ~/ebs-test.txt
Output:

John EBS Test
2. Tested Instance Stop and Start
Stopped the EC2 instance.
Started the EC2 instance again.
Reconnected using SSH.
Confirmed that the test file still existed.
Result:

Data persisted after stop/start.
3. Created an EBS Snapshot
Created a snapshot of the EBS volume attached to the EC2 instance.

Purpose:

Data protection
Backup
Recovery
Disaster recovery
4. Learned Snapshot Recovery Concepts
Understood that snapshots can be used to:

Restore lost data
Create new EBS volumes
Recover from accidental deletion
Rebuild environments
Skills Demonstrated
EBS Volume Management
Snapshot Creation
Backup and Recovery Concepts
Linux File Verification
AWS Storage Fundamentals

Key Learnings

EBS provides persistent block storage for EC2 instances.
Data survives stop/start operations.
Snapshots provide backup and recovery capabilities.
Snapshots can be used to create new EBS volumes.
Storage should be separated from compute whenever possible.

Outcome
Successfully verified EBS persistence and learned how snapshots provide backup and disaster recovery capabilities in AWS.
