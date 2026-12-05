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

## Major Problems Faced During Implementation

### 1. EC2 SSH Connection Timeout

**Problem**

The EC2 instance was running, but SSH access from the local Windows machine using PuTTY was failing with a connection timeout.

**Troubleshooting**

The following configurations were checked:

- EC2 instance status checks
- Public IPv4 address
- Subnet route table
- Internet Gateway configuration
- Security Group inbound rules
- SSH port 22 access

**Cause**

The public IP address of the EC2 instance had changed, but the Security Group SSH inbound rule still contained the previous public IP address.

**Resolution**

The SSH inbound rule was updated with the current public IP address. After updating the rule, SSH access was successfully established.

**Key Finding**

An EC2 instance can be running and healthy but still be inaccessible if its network configuration or Security Group rules are incorrect.

---

### 2. Boto3 NoRegionError

**Problem**

While integrating the EC2 service with the Python application, Boto3 returned the following error:

```text
NoRegionError: You must specify a region.
```

The application could not retrieve EC2 instance information because the AWS region was not specified.

**Troubleshooting**

The Boto3 client configuration was reviewed to verify whether the AWS region had been configured.

**Resolution**

The AWS region was explicitly specified while creating the Boto3 client.

```python
ec2 = boto3.client(
    'ec2',
    region_name='ap-south-1'
)
```

After specifying the region, the application successfully retrieved EC2 instance information.

**Key Finding**

Boto3 requires a valid AWS region configuration for regional services such as EC2. Specifying the correct region helps ensure that API requests are sent to the intended AWS region.

---

### 3. AWS IAM Permission Issues

**Problem**

During AWS service integration, the application required permission to retrieve information about IAM users, EC2 instances, S3 buckets and CloudTrail events.

Insufficient IAM permissions could prevent the application from retrieving the required information.

**Troubleshooting**

The IAM permissions associated with the application were reviewed.

The required API actions included:

- `iam:ListUsers`
- `ec2:DescribeInstances`
- `ec2:DescribeRegions`
- `s3:ListAllMyBuckets`
- `s3:GetBucketLocation`
- `cloudtrail:LookupEvents`

**Resolution**

The required permissions were reviewed and configured to allow the application to retrieve the necessary AWS resource information.

**Key Finding**

Boto3 uses AWS credentials and IAM permissions to communicate with AWS services. Having valid credentials alone does not guarantee access to every AWS API operation.

---

### 4. Amazon RDS Database Connection Issues

**Problem**

During the integration of the Flask application with Amazon RDS MySQL, database connection issues prevented the application from communicating with the database.

**Troubleshooting**

The following configurations were verified:

- RDS instance status
- RDS endpoint
- Database name
- Database username and password
- MySQL port 3306
- Security Group inbound rules
- Database connectivity from the EC2 instance

The database connection was also tested directly from the EC2 instance.

**Resolution**

The database configuration and network connectivity were reviewed and corrected. After resolving the connection issues, the application successfully connected to Amazon RDS.

The following message confirmed the connection:

```text
RDS Connection Successful
```

**Key Finding**

Successful database connectivity depends on the database status, correct endpoint, authentication details and network access between EC2 and RDS.

---

### 5. MySQL Table Creation and SQL Syntax Errors

**Problem**

While creating the database tables for InfraWatch Lite, SQL syntax errors occurred during table creation and database operations.

These errors prevented the required database structure from being created correctly.

**Troubleshooting**

The following items were reviewed:

- SQL table creation statements
- Column names and data types
- Primary key definitions
- SQL syntax
- Database selection

**Resolution**

The SQL statements were reviewed and corrected. The database tables were then created successfully.

**Key Finding**

Correct database structure and SQL syntax are important for storing and retrieving application information reliably.

---

### 6. Apache and mod_wsgi Configuration

**Problem**

After developing the Flask application, configuring it to run through Apache required additional setup.

Apache needed to communicate with the Python Flask application to handle incoming web requests.

**Troubleshooting**

The following configurations were reviewed:

- Apache web server configuration
- Python virtual environment
- Flask application location
- mod_wsgi installation and configuration
- Application entry point
- Apache error logs

**Resolution**

Apache and mod_wsgi were configured to connect the Flask application with the web server.

Apache receives incoming HTTP requests and mod_wsgi forwards application requests to Flask for processing.

**Key Finding**

Flask handles application logic, while Apache serves as the web server. mod_wsgi acts as the interface between Apache and the Python application.

---

### 7. AWS Resource Information Retrieval Using Boto3

**Problem**

During the development of the monitoring dashboard, information needed to be retrieved from multiple AWS services, including IAM, EC2, S3 and CloudTrail.

Each AWS service provides different API operations and response structures.

**Troubleshooting**

The Boto3 service integrations were tested individually to verify that the application could retrieve the required information.

The following integrations were checked:

- IAM user listing
- EC2 instance information
- EC2 region information
- S3 bucket listing
- S3 bucket location
- CloudTrail event lookup

**Resolution**

The required Boto3 clients and API operations were configured for the respective AWS services. The application was then able to retrieve the required information for the monitoring dashboard.

**Key Finding**

Boto3 provides a programmatic way to interact with AWS services. Each service requires the appropriate client, API operation, region configuration where applicable, and IAM permissions.

### 8. Automatic AWS Data Refresh Using Cron Job

**Problem**

The monitoring dashboard requires updated AWS resource information. Manually executing the data collection script every time would be inefficient and would not provide automatic data updates.

**Troubleshooting**

The following configurations were reviewed:

- Cron job configuration
- Scheduled execution interval
- Python virtual environment path
- refresh_cache.py script location
- Database connectivity
- Script execution permissions
- Cron execution logs

**Resolution**

A Cron job was configured to execute the `refresh_cache.py` script automatically at regular intervals.

The script uses Boto3 to retrieve the required AWS resource information and updates the cached data in Amazon RDS MySQL.

**Execution Flow**

Cron Job  
↓  
refresh_cache.py 
↓  
Boto3 AWS API Calls  
↓  
IAM / EC2 / S3 / CloudTrail  
↓  
Amazon RDS MySQL  
↓  
Updated Dashboard Information

**Key Finding**

Cron automates repetitive tasks in Linux by executing scripts at scheduled intervals. It helps keep the monitoring dashboard data updated without requiring manual execution.
| AWS Systems Manager (SSM) | Provides secure EC2 instance administration through Session Manager. |
| Security Groups | Controls network traffic between the EC2 application server and RDS database. |

## Website Screenshots

### 1. Login Page
![Login Page](screenshots/LOGIN.JPG)

### 2. Dashboard
![Dashboard](screenshots/DASHBOARD.JPG)

### 3. IAM Users
![IAM Users](screenshots/IAM.JPG)

### 4. EC2 Resources in TEST-USER1
![EC2 Resources in TEST-USER1](screenshots/EC2.JPG)

### 5. S3 Region
![S3 Region](screenshots/S3-R.JPG)

### 6. S3 Resource Details
![S3 Resource Details](screenshots/S333.JPG)

### 7. TEST-USER-1-RESOURCES
![TEST-USER-1-RESOURCES](screenshots/T1-D.JPG)

### 8. Region Usage Summary
![Region Usage Summary](screenshots/T1-REGION.JPG)

## Future Improvements

AWS InfraWatch Lite currently provides centralized monitoring of IAM users, EC2 instances, S3 buckets and AWS activity. The following enhancements can be introduced in future versions to improve its functionality, automation, scalability and deployment process.

### 1. Support for Additional AWS Services

Extend the monitoring dashboard to support additional AWS services, such as:

- Amazon RDS
- AWS Lambda
- Amazon VPC
- Elastic Load Balancing

### 2. Automated Data Collection Using Amazon EventBridge

Enhance the existing Cron-based data refresh mechanism by introducing Amazon EventBridge Scheduler to trigger the data collection process automatically.

EventBridge can trigger an AWS Lambda function that uses Boto3 to retrieve AWS resource information and update the cached data in Amazon RDS MySQL.

### 3. Advanced Monitoring Dashboard

Improve the dashboard by introducing interactive charts, graphs and visual summaries to display resource distribution, status and usage across AWS regions.

### 4. Real-Time Resource Monitoring

Introduce event-driven monitoring to detect important AWS resource changes and update the dashboard more frequently instead of relying only on scheduled data collection.

### 5. Advanced User Activity Tracking

Enhance CloudTrail integration to provide detailed information about API activities, user actions, resource creation and resource modification.

### 6. Resource Usage Analytics

Introduce historical data analysis and resource usage reports to help administrators understand resource utilization and identify unused or underutilized resources.

### 7. Improved Application Security

Enhance application security by implementing role-based access control, stronger authentication mechanisms and secure credential management.

### 8. Monitoring Notifications

Integrate Amazon CloudWatch and Amazon SNS to send notifications about important resource status changes, monitoring events and potential issues.

### 9. Multi-Region Monitoring

Enhance the dashboard to provide a consolidated view of AWS resources across multiple regions, including region-wise resource summaries and comparisons.

### 10. Application Containerization Using Docker

Containerize the Flask application using Docker to simplify deployment and environment management.

Docker can package the application, Python dependencies and configurations into a container image, ensuring a consistent environment across development, testing and production.

### 11. CI/CD Automation Using Jenkins

Integrate Jenkins to automate the application build, testing and deployment process.

A Jenkins pipeline can be configured to retrieve the latest source code from GitHub, install dependencies, execute tests, build the Docker image and deploy the updated application to Amazon EC2.

This can reduce manual deployment effort and improve deployment consistency.

### Future Goal

The objective is to evolve AWS InfraWatch Lite into a comprehensive AWS monitoring platform with automated data collection, centralized resource visibility, advanced user activity tracking, containerized deployment and automated CI/CD pipelines.
