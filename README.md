# Scalable Multi-Tier Book Review Application on AWS

## Project Overview

This project demonstrates the deployment of a highly available, scalable, and secure web application architecture on AWS using EC2, Application Load Balancers, Auto Scaling Groups, Amazon RDS, and private/public subnet segmentation.

The application deployed is a full-stack Book Review platform consisting of:

* Frontend: Next.js application
* Backend: Node.js + Express REST API
* Database: Amazon RDS MySQL

The infrastructure was designed following AWS cloud architecture best practices including:

* Multi-AZ deployment
* Private subnet isolation
* Internal service communication
* Layered security groups
* Load balancing
* Auto scaling
* Process management using PM2

---

# Architecture Overview

## High Level Architecture

![Architecture](./screenshots/project.png)

---

# AWS Services Used

| Service                         | Purpose                                   |
| ------------------------------- | ----------------------------------------- |
| Amazon VPC                      | Isolated network environment              |
| EC2                             | Hosting frontend and backend applications |
| Application Load Balancer       | Traffic distribution                      |
| Internal ALB                    | Backend API routing                       |
| Auto Scaling Groups             | Automatic scaling and high availability   |
| Amazon RDS MySQL                | Managed relational database               |
| NAT Gateway                     | Internet access for private instances     |
| Internet Gateway                | Public internet connectivity              |
| IAM Roles                       | Secure Systems Manager access             |
| Systems Manager Session Manager | Secure instance access without SSH        |

---

# Solution Architecture

The infrastructure was designed using multiple subnet layers across two Availability Zones for fault tolerance.

## Network Layers

### Public Layer

Contains:

* Public ALB
* NAT Gateway

### Private Web Layer

Contains:

* Frontend EC2 instances
* Next.js application

### Private Application Layer

Contains:

* Backend EC2 instances
* Node.js REST API

### Private Database Layer

Contains:

* Amazon RDS MySQL instance

---

# Architecture Flow

1. User accesses the Public Application Load Balancer
2. Public ALB routes traffic to frontend EC2 instances
3. Frontend application communicates internally with backend services using Internal ALB
4. Backend services communicate securely with Amazon RDS MySQL database

---

# VPC and Networking Setup

## Step 1 — Create Custom VPC

Created a dedicated VPC for the project.

### Configuration

* CIDR Block: `10.0.0.0/20`

![VPC](./screenshots/vpc.png)

---

## Step 2 — Create Public and Private Subnets

Created subnets across two Availability Zones for high availability.

### Public Subnets

| Subnet          | AZ         |
| --------------- | ---------- |
| public-subnet-1 | us-east-1a |
| public-subnet-2 | us-east-1b |

### Private Web Subnets

| Subnet              | AZ         |
| ------------------- | ---------- |
| private-subnet-web1 | us-east-1a |
| private-subnet-web2 | us-east-1b |

### Private App Subnets

| Subnet              | AZ         |
| ------------------- | ---------- |
| private-subnet-app1 | us-east-1a |
| private-subnet-app2 | us-east-1b |

### Private DB Subnets

| Subnet             | AZ         |
| ------------------ | ---------- |
| private-subnet-db1 | us-east-1a |
| private-subnet-db2 | us-east-1b |

![Subnets](./screenshots/subnets.png)

---

## Step 3 — Configure Internet Gateway

Created and attached Internet Gateway to the VPC.

Purpose:

* Enable internet access for public resources

![Internet Gateway](./screenshots/igw.png)

---

## Step 4 — Configure NAT Gateway

Created NAT Gateway in public subnet.

Purpose:

* Allow private instances to access internet securely for package installations and updates

![NAT Gateway](./screenshots/nat.png)

---

## Step 5 — Configure Route Tables

### Public Route Table

![Public Route Table](./screenshots/publicrt.png)

![Public Route Table Subnets](./screenshots/publicrtsubnets.png)

### Private Route Tables

![Private Route Table](./screenshots/privatert.png)

![Private Route Table Subnets](./screenshots/privatertsubnets.png)
---

# Security Group Configuration

Implemented layered security architecture using dedicated security groups.

---

## LoadBalancerSG

### Inbound Rules

| Type | Port | Source    |
| ---- | ---- | --------- |
| HTTP | 80   | 0.0.0.0/0 |

Purpose:

* Accept public web traffic

![Load Balancer Security Group](./screenshots/LoadBalancerSG.png)

---

## WebServerSG

### Inbound Rules

| Type       | Port | Source          |
|------------|------|-----------------|
| Custom TCP | 3000 | LoadBalancerSG  |
| HTTP       | 80   | LoadBalancerSG  |

Purpose:

* Allow frontend traffic only from Public ALB
* Port 80 was temporarily enabled during ALB routing and health check troubleshooting/testing.

![Web Server Security Group](./screenshots/WebServerSG.png)

---

## AppServerSG

### Inbound Rules

| Type       | Port | Source        |
| ---------- | ---- | ------------- |
| Custom TCP | 3001 | InternalALBSG |

Purpose:

* Allow backend traffic only from Internal ALB

![App Server Security Group](./screenshots/AppServerSG.png)

---

## DBServerSG

### Inbound Rules

| Type         | Port | Source      |
| ------------ | ---- | ----------- |
| MySQL/Aurora | 3306 | AppServerSG |

Purpose:

* Restrict database access only to backend servers

![Database Server Security Group](./screenshots/DatabaseServerSG.png)

---

# RDS Database Deployment

## Step 1 — Create DB Subnet Group

Configured DB subnet group using:

* private-subnet-db1
* private-subnet-db2

Purpose:

* Deploy database in isolated private network

![Database Server Subnet Group](./screenshots/DBSubnets.png)

---

## Step 2 — Launch Amazon RDS MySQL

### Configuration

* Engine: MySQL
* Public Access: Disabled
* Multi-AZ: Enabled
* Security Group: DBServerSG

![Database](./screenshots/DB.png)

---
# Configured EC2 instances for frontend and backend

## Launch Backend EC2 Instance

Launched:

* app-server-1

### Configuration

* Private App Subnet
* IAM Role attached
* AppServerSG attached

![App Server 1](./screenshots/appserver1.png)

## Launch Frontend EC2 Instance

Launched:

* web-server-1

### Configuration

* Private Web Subnet
* IAM Role attached
* WebServerSG attached

![Web Server 1](./screenshots/webserver1.png)


---
# Load Balancer & Target Group Configuration

Application traffic was distributed using:

* Public Application Load Balancer
* Internal Application Load Balancer
* Target Groups
* Listener Rules

---

# Frontend Target Group

Created:

* web-target-group

### Configuration

| Setting     | Value    |
| ----------- | -------- |
| Protocol    | HTTP     |
| Port        | 3000     |
| Target Type | Instance |

### Registered Target

* web-server-1

### Health Check Configuration

| Setting  | Value  |
| -------- | ------ |
| Protocol | HTTP   |
| Path     | /login |

Purpose:

* Route frontend traffic to Next.js frontend server

---

# Backend Target Group

Created:

* app-target-group

### Configuration

| Setting     | Value    |
| ----------- | -------- |
| Protocol    | HTTP     |
| Port        | 3001     |
| Target Type | Instance |

### Registered Target

* app-server-1

### Health Check Configuration

| Setting  | Value      |
| -------- | ---------- |
| Protocol | HTTP       |
| Path     | /api/books |

Purpose:

* Route backend API requests to Node.js backend server

---

# Public Application Load Balancer

Created:

* public-alb

Purpose:

* Receive internet traffic
* Route frontend and API requests

### Listener Configuration

| Protocol | Port |
| -------- | ---- |
| HTTP     | 80   |

### Default Action

* Forward traffic to `web-target-group`

![Public ALB](./screenshots/publicalb.png)

---

# Internal Application Load Balancer

Created:

* alb-internal

Purpose:

* Internal communication between frontend and backend layers

### Listener Configuration

| Protocol | Port |
| -------- | ---- |
| HTTP     | 80   |

### Default Action

* Forward traffic to `app-target-group`

![Internal ALB](./screenshots/internalalb.png)

---

# Backend Server Deployment

Backend API deployed on EC2 instance inside private application subnet.

---

## Step 1 — Install Dependencies

![Install](./screenshots/install1.png)
![Install](./screenshots/install2.png)
![Install](./screenshots/install3.png)

---

## Step 2 — Clone Backend Repository

![Clone](./screenshots/install4.png)
---

## Step 3 — Install Backend Packages

![Install npm](./screenshots/install5.png)
---

## Step 4 — Configure Backend Environment Variables

Created `.env`

![Backend env variables](./screenshots/install6.png)
---

## Step 5 — Start Backend Application

![Start application](./screenshots/install8.png)
---

## Step 6 — Configure PM2 for Backend

![pm2 install](./screenshots/pm2install.png)
![pm2 start](./screenshots/pm2start.png)
![pm2 save](./screenshots/pm2save.png)
---

# Backend Validation

Verified API functionality locally:

![test](./screenshots/test1.png)
![test](./screenshots/test2.png)

User register:

![test](./screenshots/userregistertest.png)

User login:

![test](./screenshots/userlogintest.png)

Leave review:

![test](./screenshots/leavereviewtest.png)

Internal ALB Test:
![Internal ALB Test](./screenshots/internalalbtest.png)

---

# Frontend Server Deployment

Frontend application deployed on EC2 instance inside private web subnet.

---

## Step 1 — Install Application Dependencies

![Install frontend](./screenshots/frontend1.png)
![Install frontend](./screenshots/frontend2.png)

---

## Step 2 — Clone Frontend Repository

![Clone frontend](./screenshots/frontendclone.png)

---

## Step 3 — Install Frontend Packages

![Install frontend](./screenshots/frontend4.png)

## Step 4 — Configure Frontend Environment Variables

Created `.env.local`

![Install frontend](./screenshots/frontend5.png)

---

## Step 5 — Start Frontend Application

![Install frontend](./screenshots/frontend6.png)
---

## Step 6 — Configure PM2

PM2 was used for:

* Automatic process restart
* Background execution
* Application monitoring

![Install pm2 for frontend](./screenshots/frontendpm2.png)
![Install pm2 for frontend](./screenshots/frontendpm2status.png)

---

# Frontend Validation

Verified:

* Homepage loading successfully
* Login/Register pages accessible
* Frontend communicating with backend locally

![Home](./screenshots/final.png)
![User register](./screenshots/finalregister.png)
![User register](./screenshots/finalregister2.png)
![User login](./screenshots/finallogin.png)
![User login](./screenshots/finallogin2.png)
![User review](./screenshots/finalreview.png)
![User review](./screenshots/finalreview2.png)
---


# AMI Creation

Created custom AMIs after:

* Installing dependencies
* Verifying frontend/backend functionality
* Successful ALB routing validation

![AMI](./screenshots/ami.png)

---

# Launch Template Configuration

Created Launch Templates using custom AMIs for:

* Frontend servers
* Backend servers

Configured:

* Instance type
* Security Groups
* IAM Role
* Subnets

![Frontend Launch Template](./screenshots/frontendlt.png)

![Backend Launch Template](./screenshots/backendlt.png)
---

# Auto Scaling Configuration

Created Auto Scaling Groups for:

* Frontend layer
* Backend layer

Purpose:

* Maintain high availability
* Automatically replace unhealthy instances
* Deploy instances across multiple Availability Zones

### Configuration

| Layer        | Min | Desired | Max |
| ------------ | --- | ------- | --- |
| Frontend ASG | 2   | 2       | 2   |
| Backend ASG  | 2   | 2       | 2   |

![Auto scaling frontend](./screenshots/frontendasg.png)
![Auto scaling frontend](./screenshots/frontendasg2.png)
![Auto scaling backend](./screenshots/backendasg.png)
![Auto scaling backend](./screenshots/backendasg2.png)
---
# Auto Scaling Integration with Load Balancers

After creating Auto Scaling Groups, the target groups were attached to the respective ASGs to enable automatic instance registration and health monitoring.

---

## Frontend ASG Integration

Attached:

* frontend-asg
* web-target-group

Purpose:

* Automatically register frontend instances launched by Auto Scaling
* Maintain frontend high availability
* Replace unhealthy frontend instances automatically

---

## Backend ASG Integration

Attached:

* backend-asg
* app-target-group

Purpose:

* Automatically register backend instances launched by Auto Scaling
* Maintain backend high availability
* Replace unhealthy backend instances automatically

---

# Auto Scaling Target Group Validation

Validated:

* Newly launched instances automatically appeared in target groups
* Health checks passed successfully
* Traffic routing continued without manual registration
* ALB routing continued successfully after instance replacement

![App Target Group](./screenshots/apptargetgroup.png)

![Web Target Group](./screenshots/webtargetgroup.png)

![Backend ASG Instances](./screenshots/backendasgtg.png)

![Frontend ASG Instances](./screenshots/frontendasgtg.png)

---

# Multi-AZ Validation

Verified deployment across:

* us-east-1a
* us-east-1b

Validated:

* Multi-AZ instance distribution
* ALB routing across Availability Zones
* Health checks passing successfully
* Auto Scaling functionality
* High availability architecture validation

![EC2 Instances](./screenshots/ec2instances.png)

![Web Target Group Multi AZ](./screenshots/frontendaz.png)

![App Target Group Multi AZ](./screenshots/backendaz.png)

![Backend ASG Instances](./screenshots/backendasgtg.png)

![Frontend ASG Instances](./screenshots/frontendasgtg.png)

Application working in multi az

![Application Output](./screenshots/finalmulti.png)

![Application Output](./screenshots/finalmulti2.png)

![Application Output](./screenshots/finalmulit3.png)


---

# Challenges Faced During Implementation

* Troubleshooting ALB 502 Bad Gateway errors caused by backend connectivity issues
* Configuring accurate target group health check paths and ports
* Implementing secure communication using Internal Application Load Balancer
* Debugging Auto Scaling Group instance health and launch behavior
* Handling security group dependencies and internal traffic rules
* Troubleshooting frontend-to-backend API communication issues
* Managing multi-AZ deployments and target registration behavior
* Adapting Ubuntu-based installation commands for Amazon Linux environment

---

# Key Learnings

* Designing highly available multi-tier AWS architectures
* Implementing secure public and private subnet isolation
* Configuring Application Load Balancers and target groups
* Deploying scalable EC2 infrastructure using Auto Scaling Groups
* Managing backend service communication through Internal ALB
* Understanding AWS networking, routing tables, and NAT Gateway behavior
* Troubleshooting health checks, load balancing, and application availability
* Using Launch Templates and AMIs for scalable deployments
* Working with Amazon Linux while adapting documentation from Ubuntu-based setups
---
