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


1. Presentation Layer – Frontend Delivery
Administrator / Web Browser
- Accesses the AWS InfraWatch Lite application.
- Logs in to the monitoring dashboard.
- Views AWS resource and IAM user-related information.
⬇️

HTML / CSS Frontend
- Provides the user interface.
- Displays the login page and monitoring dashboard.
- Presents IAM users, services, resource details and region information.
⬇️

Apache Web Server
- Receives incoming HTTP requests.
- Handles web traffic and forwards application requests to Flask through mod_wsgi.
2. Application Layer – Backend Processing
Amazon VPC
- Provides an isolated network environment for the application and database.
- Contains the public subnet and private subnet used by the project.
⬇️

Amazon EC2 – Application Server (Public Subnet)
- Hosts the AWS InfraWatch Lite application.
- Runs Ubuntu Linux.
- Provides the environment for Apache, Flask and Python application code.
⬇️

Apache + mod_wsgi
- Apache receives HTTP requests.
- mod_wsgi connects Apache with the Flask application.
⬇️

Flask (Python Backend)
- Handles administrator login and application logic.
- Processes dashboard requests.
- Retrieves information from the database.
- Sends information to frontend HTML templates.
⬇️

Boto3 – AWS SDK for Python
- Connects the Flask application with AWS services.
- Uses AWS APIs to collect resource and user-related information.
AWS Services Integration
- IAM: Retrieves IAM user information.
- EC2: Retrieves EC2 instance details and status.
- S3: Retrieves S3 bucket information and region details.
- CloudTrail: Retrieves AWS API activity events to identify associated user identities.
⬇️

Cron Job + refresh_cache.py
- Executes the Python cache refresh script periodically (every 10 minutes).
- Collects updated AWS resource information using Boto3.
- Updates the cached information in RDS MySQL.
⬇️

SSM Session Manager
- Provides secure administration access to the EC2 instance.
- Allows server management without relying on direct SSH access, when configured.
3. Database Layer – Data Storage
Amazon RDS for MySQL (Private Subnet)
- Stores application user information.
- Stores IAM user and resource-related information collected by the application.
- Maintains cached AWS resource information.
- Supports dashboard data retrieval.
⬇️

PyMySQL
- Connects the Flask application with Amazon RDS MySQL.
- Executes SQL queries.
- Reads and writes application and cached resource data.
⬇️

MySQL Database Tables
- app_users – Application login information.
- users – IAM user information.
- resources – AWS resource information.
- region_summary_cache – Cached regional usage summary.
- user_resource_cache – Cached user-resource information.

## AWS Services Used

| AWS Service | Purpose |
|---|---|
| Amazon EC2 | Hosts the InfraWatch Lite application using Ubuntu, Apache and Flask. |
| Amazon RDS for MySQL | Stores application login details, IAM user information, resource details and cached data. |
| Amazon VPC | Provides an isolated network environment for the application and database. |
| Amazon VPC Subnets | Separates the application server (public subnet) and database (private subnet). |
| Internet Gateway (IGW) | Enables internet connectivity for the public subnet. |
| AWS IAM | Manages identities and permissions required to access AWS resources. |
| Amazon S3 | Provides S3 bucket information for monitoring. |
| AWS CloudTrail | Records AWS API activity and helps identify associated user identities. |
| AWS Systems Manager (SSM) | Provides secure EC2 instance administration through Session Manager. |
| Security Groups | Controls network traffic between the EC2 application server and RDS database. |
