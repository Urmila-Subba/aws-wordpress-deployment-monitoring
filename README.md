# aws-wordpress-deployment-monitoring

## Project Overview
This project demonstrates the deployment and management of a WordPress application on AWS, incorporating infrastructure automation, monitoring, and cost optimisation.

The solution includes a production WordPress instance and a separate development environment, with automated scheduling and availability monitoring.

## Technologies Used
- Amazon EC2: Hosting WordPress application
- Amazon RDS (MySQL): Database management
- AWS CloudFormation: Infrastructure as Code (IaC)
- AWS Lambda: Automated EC2 start and stop
- Amazon EventBridge: Scheduling automation
- Amazon Route 53: Application health checks
- AWS IAM: Access management and security

## Key Implementations

1. WordPress Deployment: Installed and configured WordPress on Amazon Linux EC2 and connected it to Amazon RDS MySQL.
2. Infrastructure as Code: Provisioned AWS resources using CloudFormation.
3. Automation: Configured Lambda functions and EventBridge schedules to start the development instance at 9 AM IST and stop it at 6 PM IST on weekdays.
4. Monitoring: Implemented Route 53 HTTP health checks to monitor application availability.
5. Security: Applied IAM least-privilege access and restricted security group rules.


## Project Screenshots
Screenshots of the AWS infrastructure, deployment, automation and monitoring are available in the `screenshots` folder.

## Key Learnings
- AWS infrastructure provisioning using CloudFormation.
- Deployment and configuration of WordPress on EC2.
- Database integration using Amazon RDS.
- Server automation using Lambda and EventBridge.
- Application availability monitoring using Route 53.
- AWS security and cost optimisation practices.
