CloudWatch Monitoring and Alarms
Project Overview
This project demonstrates monitoring AWS resources using Amazon CloudWatch and configuring alarms to detect abnormal resource utilization.

The objective was to understand observability, performance monitoring, and proactive alerting in AWS.

Technologies Used
Amazon CloudWatch
Amazon EC2
CloudWatch Metrics
CloudWatch Alarms
Architecture
EC2 Instance
      │
      ▼
CloudWatch Metrics
      │
      ▼
CloudWatch Alarm
      │
      ▼
Alert Condition Evaluation

Tasks Completed

1. Explored CloudWatch Metrics
Navigated to:

CloudWatch
→ Metrics
→ EC2
→ Per-Instance Metrics
Monitored:

CPUUtilization
NetworkIn
NetworkOut
EC2 Status Checks

2. Analyzed CPU Utilization
Observed EC2 CPU activity for a running Ubuntu web server.

Typical utilization:

0% - 6%
indicating a healthy and lightly loaded server.

3. Created a CloudWatch Alarm
Configured an alarm named:

john-web-server-high-cpu
Monitored metric:

CPUUtilization
Threshold:

Greater than 80%
4. Learned Alarm States
CloudWatch alarm states:

OK
ALARM
INSUFFICIENT_DATA
Learned how CloudWatch evaluates metrics and changes alarm status based on defined thresholds.

Skills Demonstrated
Cloud Monitoring
Metrics Analysis
Performance Monitoring
Alert Configuration
AWS Observability

Key Learnings

CloudWatch collects metrics from AWS resources.
Metrics provide visibility into system health.
Alarms monitor metrics and trigger actions when thresholds are exceeded.
Monitoring is essential for maintaining reliable cloud infrastructure.
Outcome
Successfully monitored EC2 performance and created CloudWatch alarms to support proactive infrastructure monitoring.
