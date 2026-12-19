# Secure Multi-Tier Java Application Deployment on AWS

## Project Overview

This project demonstrates the deployment of a secure multi-tier Java web application on Amazon Web Services (AWS). The application follows a production-inspired architecture by separating the Web, Application, and Database tiers to improve security, maintainability, and scalability.

The project uses three Amazon EC2 instances to implement the infrastructure:

- **Proxy Server** – Hosts Nginx and receives incoming client requests.
- **Application Server** – Hosts Apache Tomcat 9 and the Java Student Registration application.
- **Database Connect Server** – Used to securely connect to and manage the private Amazon RDS MySQL instance.

Amazon RDS MySQL serves as the managed database, while Amazon VPC networking, public/private subnets, and Security Groups provide secure communication between all infrastructure components.

This project helped me gain practical experience in deploying Java applications on AWS, configuring reverse proxy servers, integrating managed databases, and troubleshooting real-world deployment issues.

---

# Architecture


> **AWS Multi-Tier Architecture**


                    Internet
                        │
                        ▼
                Internet Gateway
                        │
                        ▼
                Public Subnet
                        │
        ┌─────────────────────────┐
        │ EC2 (Proxy Server)      │
        │ Nginx Reverse Proxy     │
        └─────────────┬───────────┘
                      │
                      ▼
          Private Application Subnet
        ┌─────────────────────────┐
        │ EC2 (Application Server)│
        │ Apache Tomcat 9         │
        │ Student Registration App│
        └─────────────┬───────────┘
                      │ JDBC
                      ▼
            Private Database Subnet
        ┌─────────────────────────┐
        │ Amazon RDS MySQL        │
        │ Student Database        │
        └─────────────────────────┘
               ▲
               │
      EC2 (Database Connect)
      Secure Database Access

# Architecture Diagram
![](./images/Architecture.jpeg)

---
## Project Objectives

The primary objectives of this project were:

- Deploy a Java web application using a secure multi-tier architecture.
- Configure Nginx as a reverse proxy.
- Integrate Apache Tomcat with Amazon RDS using JDBC.
- Implement secure networking using Amazon VPC.
- Gain practical experience in deploying and troubleshooting cloud infrastructure.
---
# Key Features

- Deployed a secure multi-tier Java web application on AWS.
- Configured Nginx as a reverse proxy to securely forward client requests.
- Hosted the application using Apache Tomcat 9.
- Integrated Amazon RDS MySQL using JDBC.
- Implemented secure communication between application components using Amazon VPC and Security Groups.
- Designed public and private subnet architecture for improved security.
- Performed end-to-end deployment, testing, and troubleshooting.
- Successfully validated data storage and retrieval through Amazon RDS.

---

# Tech Stack

| Category | Technologies |
|----------|--------------|
| Cloud Platform | AWS EC2, Amazon RDS, Amazon VPC |
| Web Server | Nginx |
| Application Server | Apache Tomcat 9 |
| Programming Language | Java |
| Web Technologies | JSP, Servlets |
| Database | MySQL |
| Connectivity | JDBC |
| Operating System | Linux |
| Version Control | Git, GitHub |

---

# AWS Services Used

| AWS Service | Purpose |
|-------------|---------|
| Amazon EC2 | Hosts the Web and Application Servers |
| Amazon RDS | Managed MySQL Database |
| Amazon VPC | Provides isolated network infrastructure |
| Public Subnet | Hosts the Nginx Reverse Proxy |
| Private Application Subnet | Hosts the Apache Tomcat Server |
| Private Database Subnet | Hosts Amazon RDS |
| Internet Gateway | Enables internet access for the Web Tier |
| Route Tables | Controls traffic routing between subnets |
| Security Groups | Restricts communication between application components |
| Elastic IP | Provides a static public IP for the Web Server |

---

# Infrastructure Components

The deployment consists of three Amazon EC2 instances, each responsible for a specific role within the multi-tier architecture.

| EC2 Instance | Role | Purpose |
|-------------|------|---------|
| Proxy Server | Web Tier | Hosts Nginx Reverse Proxy and receives client requests from the internet. |
| Application Server | Application Tier | Hosts Apache Tomcat 9 and runs the Java Student Registration application. |
| Database Connect Server | Database Utility | Used to securely access and manage the private Amazon RDS MySQL database. |

### EC2 Instances

The screenshot below shows the three EC2 instances used in the deployment.

**Screenshot**

![](./images/three_instances.png)
---
# Networking Configuration

The application infrastructure is deployed inside a custom Amazon VPC with one public subnet and two private subnets.

- **Public Subnet**
  - Hosts the Proxy Server running Nginx.
  - Receives incoming HTTP requests from users.

- **Private Application Subnet**
  - Hosts the Apache Tomcat Application Server.
  - Accessible only from the Proxy Server.

- **Private Database Subnet**
  - Hosts the Amazon RDS MySQL database.
  - Accessible only from the Application Server and the Database Connect Server.

This network design helps isolate backend resources while allowing secure communication between application components.

## Amazon VPC

A dedicated VPC was created to provide network isolation for the application infrastructure.

**Screenshot**

![](./images/VPC.PNG)

---

## Public Subnet

Configured a public subnet to host the Nginx Reverse Proxy server.

**Screenshot**

![](./images/Pub_sub_c.PNG)

---

## Private Application Subnet

Configured a private subnet to host the Apache Tomcat application server.

**Screenshot**

![](./images/P-sub-c1.PNG)

---
## Private Database Subnet

 A second private subnet is also created for the database tier to improve network separation.

**Screenshot**

![](./images/P-sub-c2.PNG)
---

## Internet Gateway

Attached an Internet Gateway to provide internet connectivity to the public subnet.

**Screenshot**
![](./images/IGW.PNG)

---

## NAT Gateway

Configured a NAT Gateway to allow private instances to securely download software updates and packages without exposing them directly to the internet.

**Screenshot**

![](./images/Nat-e-prt.PNG)

---

## Security Groups

Configured Security Groups to control inbound and outbound communication between the Web, Application, and Database tiers.

**Screenshot**

![](./images/inbound_r.PNG)

---

# Request Flow

The following workflow explains how a user request travels through the complete application infrastructure.

1. A user accesses the application using the public IP address of the Nginx web server.
2. Nginx receives the request and forwards it to the Apache Tomcat application server running in the private subnet.
3. Apache Tomcat processes the request and executes the Java Student Registration application.
4. The application connects to Amazon RDS MySQL using JDBC.
5. Student information is stored or retrieved from the database.
6. The processed response is sent back through Nginx and displayed to the user.

---

# Deployment Steps

## Step 1: Launch AWS Infrastructure

The AWS infrastructure was created manually using the AWS Management Console.

Tasks performed:

- Created a custom Amazon VPC
- Created one Public Subnet
- Created two Private Subnets
- Attached an Internet Gateway
- Configured Route Tables
- Created and associated Security Groups
- Allocated an Elastic IP for the Web Server
- Created an Amazon RDS MySQL instance

---

## Step 2: Configure the Web Server

An EC2 instance was launched in the Public Subnet to host the Nginx Reverse Proxy.

Tasks performed:

- Installed Nginx
- Started and enabled the Nginx service
- Configured Reverse Proxy
- Verified connectivity with the Application Server

### Screenshot

![](./images/nginx%20status.PNG)

---

## Step 3: Configure the Application Server

A second EC2 instance was launched in the Private Application Subnet to host Apache Tomcat.

Tasks performed:

- Installed Amazon Corretto Java
- Downloaded Apache Tomcat 9
- Extracted and configured Tomcat
- Deployed the Student Registration WAR file
- Started the Tomcat service

### Apache Tomcat Installation

**Screenshot**

![](./images/tomcat_in.PNG)

---

## Step 4: Configure JDBC Connectivity

To connect the Java application with Amazon RDS, the MySQL Connector/J driver was added to the Tomcat library.

Tasks performed:

- Downloaded MySQL Connector/J
- Copied the connector JAR into the Tomcat lib directory
- Configured the JDBC DataSource in context.xml
- Restarted Apache Tomcat

### JDBC Driver Installation

**Screenshot**

![](./images/connector_install.PNG)

---

## Step 5: Configure Amazon RDS

An Amazon RDS MySQL instance was created to store application data.

Tasks performed:

- Created the MySQL database instance
- Configured database credentials
- Created the studentapp database
- Allowed database access from the Application Server Security Group
- Verified database connectivity using JDBC

![](./images/connect_rds_with_db_server.png)

---

# Nginx Reverse Proxy

Nginx was configured as a reverse proxy to securely forward incoming HTTP requests from the Web Tier to the Apache Tomcat application server running in the private subnet.

Example configuration:

```nginx
location / {
    proxy_pass http://<Tomcat-Private-IP>:8080/student/;
}
```

This configuration ensures that users communicate only with the Nginx server while the application server remains isolated inside the private subnet.

---


# Database Integration

The application communicates with Amazon RDS MySQL using JDBC.

The JDBC DataSource was configured in the Tomcat context.xml file, allowing the application to securely store and retrieve student records from the database.

### Amazon RDS Database

The screenshot below confirms that student records were successfully stored inside the database.

**Screenshot**

![](./images/database_entry.PNG)
---

# Application Validation

After deployment, the application was tested by submitting student registration details through the web interface.

The submitted data was successfully stored in Amazon RDS and retrieved through the application, confirming successful communication between all three tiers.

### Student Registration Application

**Screenshot**
![](./images/registration%20page.PNG)
![](./images/info_added-2.PNG)

---

# Challenges Faced & Solutions

### 1. Tomcat Deployment Issue

**Issue**

The application returned HTTP 404 after deployment.

**Solution**

Verified the application deployment directory, corrected the Tomcat configuration, and restarted the application server.

---

### 2. Invalid context.xml Configuration

**Issue**

The application failed to start because of an invalid XML configuration.

**Solution**

Corrected the XML syntax and updated the JDBC DataSource configuration.

---

### 3. JDBC Connectivity Issue

**Issue**

The application was unable to connect to Amazon RDS.

**Solution**

Verified the JDBC driver, updated the database endpoint, corrected the connection configuration, and validated Security Group rules.

---

### 4. Reverse Proxy Configuration

**Issue**

Nginx was not forwarding requests to Apache Tomcat.

**Solution**

Updated the proxy_pass configuration with the correct private IP address and application context path.

---

### 5. End-to-End Validation

After resolving the above issues, the complete request flow from the user to Amazon RDS was successfully validated.

---

# Learning Outcomes

Working on this project helped me understand how a production-inspired multi-tier application is deployed on AWS.

Some of the key concepts I learned include:

- Designing secure cloud infrastructure using Amazon VPC.
- Configuring public and private subnet architecture.
- Deploying Java applications using Apache Tomcat 9.
- Configuring Nginx as a reverse proxy.
- Integrating applications with Amazon RDS using JDBC.
- Managing communication between multiple application tiers.
- Troubleshooting deployment, networking, and database connectivity issues.
- Understanding how different AWS services work together in a real-world deployment.

---

## Project Highlights

- Secure multi-tier architecture using AWS.
- Three dedicated EC2 instances for web, application, and database connectivity.
- Amazon RDS integration using JDBC.
- Reverse proxy implementation using Nginx.
- Network isolation using public and private subnets.
- End-to-end application deployment and validation.
---

# Future Enhancements

This project can be further improved by implementing:

- HTTPS using SSL/TLS certificates.
- Amazon CloudWatch monitoring and dashboards.
- Amazon SNS notifications for infrastructure alerts.
- Application Load Balancer (ALB).
- Auto Scaling Groups for high availability.
- CI/CD pipeline using GitHub Actions or Jenkins.
- Infrastructure as Code (IaC) using Terraform.

---

# Repository Structure

```text
Secure-MultiTier-Java-Application-Deployment-on-AWS/
│
├── architecture/
│   └── architecture.png
│
├── screenshots/
│   ├── ec2-instances.png
│   ├── VPC.PNG
│   ├── Pub_sub_c.PNG
│   ├── Pr-sub-c1.PNG
│   ├── Pr-sub-c2.PNG
│   ├── IGW.PNG
│   ├── Nat-e-prt.PNG
│   ├── inbound_r.PNG
│   ├── RDS-MySQL-Instance.PNG
│   ├── tomcat_in.PNG
│   ├── connector_install.PNG
│   ├── database_entry.PNG
│   └── info_added-2.PNG
│
└── README.md
```

---

# Conclusion

This project provided hands-on experience in deploying a secure multi-tier Java web application on AWS. It strengthened my understanding of cloud infrastructure, networking, reverse proxy configuration, managed database integration, and application deployment. More importantly, troubleshooting real deployment issues throughout the implementation helped me develop practical problem-solving skills that are valuable in Cloud and DevOps environments.

---

## Author

**Yashpal Rajput**

MCA Graduate | AWS Cloud & DevOps Enthusiast

GitHub: https://github.com/yashpal9370

LinkedIn: https://www.linkedin.com/in/yashpal-rajput-2a58a8312/

---

## License

This project is created for learning purposes to demonstrate practical cloud infrastructure deployment and application hosting on Amazon Web Services (AWS).

If you found this repository helpful, consider giving it a ⭐.
