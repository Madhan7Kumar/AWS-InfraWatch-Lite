# AWS-InfraWatch-Lite

# Project Overview
   
AWS InfraWatch Lite is a cloud resource monitoring dashboard developed using AWS services, Python Flask and MySQL.
The main purpose of this project is to help an administrator monitor AWS resources and view which IAM users are associated with AWS activities and resource usage.
Instead of checking different AWS services individually through the AWS Management Console, the administrator can view the collected information in one centralized dashboard.

# Problem Statement
As organizations increasingly use AWS cloud services, managing and monitoring resources becomes difficult for administrators. AWS resources such as EC2 instances and S3 buckets are managed through different services, making it challenging to get a centralized view of resource usage and user activities.

The major challenges include:
- Lack of Centralized Monitoring: Administrators must navigate different AWS services to check resource information.
- Difficulty Tracking Users: Identifying which IAM users are associated with resource creation and AWS activities requires reviewing multiple records.
- Resource Visibility: Administrators may find it difficult to track resource details, regions, status and creation information in one place.
- Manual Monitoring: Checking AWS resources individually takes time and effort.
- Activity Tracking: Monitoring AWS API activities and identifying the users responsible for actions can be challenging.
- Data Organization: Resource information needs to be collected and stored systematically for easy access and analysis.

# Proposed System 
The proposed system is to develop a centralized AWS resource monitoring dashboard that simplifies cloud resource management and monitoring for administrators.
The application integrates AWS services using Python Boto3 and provides a single interface to view resource information and user-related AWS activities.

The major features of the proposed system include:
- Centralized Dashboard: Provides a single interface to monitor AWS resources instead of checking multiple services individually.
- IAM User Monitoring: Displays IAM user information and helps administrators understand user-related resource activities.
- EC2 Resource Monitoring: Retrieves EC2 instance details, status, region and available creation information.
- S3 Bucket Monitoring: Collects and displays S3 bucket information and associated regions.
- Activity Tracking: Uses AWS CloudTrail to retrieve API activity events and identify associated user identities.
- Database Integration: Uses Amazon RDS MySQL to store application data and cached resource information.
- Automatic Data Refresh: Uses Cron jobs to periodically collect and update AWS resource information.

  ## Architecture Diagram

The project follows a three-tier architecture consisting of the Presentation Layer, Application Layer and Database Layer.

![AWS InfraWatch Lite Architecture](FINAL_AR_DIAGRAM.png)
Overall, AWS InfraWatch Lite helps administrators simplify AWS resource monitoring, improve resource visibility and track user-related activities through a centralized web-based application.
