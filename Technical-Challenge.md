# Full-stack / back-end / web dev – Technical challenge

Solution overview, High Level Design (HLD) and tech stack selection.   



## "Birds Eye" View - HLD

Considerations have been made to accommodate on-premise deployments, whilst maintaining a cloud-native approach for AWS deployments to run as a SaaS solution.

The following shows, at a very high level, the design approach taken:

**SaaS AWS Deployment**

![hldcloud](https://github.com/russellc92/tech-challengeRuss/blob/main/assets/AA-HLD-cloud.png)

**On-premise Deployment**

![hldop](https://github.com/russellc92/tech-challengeRuss/blob/main/assets/AA-HLD-op.png)

Crucially, components and services used between these two design approaches were selected to minimise/eliminate duplication of infrastructure/solution configuration and code to accommodate the deployment environment. 
As a result, there is only one repository for the solution, and different versions of the solution are not required to achieve agnostic deployments.


**Tech Stack Selection:**
The following lists the tech selected, purpose and rationale.

**SaaS Specific:**
* **AWS Cloud** - Platform host 
  * Initial Cloud offering selected
* **AWS Elastic Kubernetes Service (EKS)** - Container orchestration and deployment
  * Managed Kubernetes service. AWS Fargate flavour is optional here. This will reduce the burden it takes to manage a Kubernetes cluster, whilst maintaining compatibility with on-premise deployments using Kubernetes. Provides automatic scaling of services with the ability for custom deployments (e.g. blue/green). 
* **AWS RDS (PostgreSQL)** - Relational database
  * Database to hold various service generate data including users of the product
* **AWS Elastic File System (EFS)** - File system storage
  * File system to store the underlying data from Prometheus and InfluxDB
* **(AWS Managed) Prometheus** - Solution monitoring
  * To monitor the running services for faults, crashes or errors
* **(AWS Managed) Granafa** - Visualisation tooling  
  * Visualise Prometheus metrics and other necessary datastores
* **(AWS Managed) RabbitMQ** - (MQTT) Message-broker
  * Allows for IoT devices to publish messages to, and receive messages from.
* **AWS GuardDuty** - see "Security View - HLD" section below
* **AWS Security Hub** - ^
* **AWS Shield** - ^
* **AWS Web Application Firewall (WAF)** - ^

**On-Premise Specific**
All applications chosen here (e.g. Kubernetes, PostgreSQL & RabbitMQ) maintain platform agnostic requirements and allow for cloud/on-premise deployments from one code-base

Customer is responsible for platform security - it would be impossible to provide this type of security for all the various types of platforms that exist.

***

## Service Orchestration & Deployment View

The core component of the solution is the EKS/Kubernetes cluster. This is where the majority of the solution services would be hosted.
Kubernetes was chosen predominantly because it is platform agnostic. It can be provisioned in an on-premise environment or in the cloud. 
Additionally, Kubernetes would allow for automated service deployment, discovery, scaling and management.

The downside to using Kubernetes is the complexity involved to set it up. AWS EKS can help here to reduce this burden when deploying to AWS.
Providing customers with the solution containers and let them deploy them as they wish is also an option.

This section will highlight the services hosted by EKS/Kubernetes as containers. Any persistent storage would be via EFS/File-System, PostgreSQL or RabbitMQ (not in the containers that host the service themselves).

"IoT Management Services" refer to the apps created by AA.   

**SaaS AWS EKS Deployment**

![hldeks](https://github.com/russellc92/tech-challengeRuss/blob/main/assets/AA-HLD-eks.png)

**On-premise Kubernetes Deployment**

![hldk8s](https://github.com/russellc92/tech-challengeRuss/blob/main/assets/AA-HLD-k8s.png)

**Tech Stack Selection:**
* **InfluxDB** - Time series database 
  * Platform Agnostic
  * Stores data from IoT devices in time series format
* **Loki** - Log Aggregation and traceability/observability platform
  * Platform Agnostic
  * Used to aggregate logs from Kubernetes hosted applications.
  * Enables traceability of errors across the solution
* **Vault** - see "Security View - HLD" section below
* **Prometheus** - Solution monitoring
  * Platform Agnostic
  * (optional) if required, to replace AWS Managed Prometheus
  * To monitor the running services for faults, crashes or errors
* **Grafana** - Visualisation tooling 
  * Platform Agnostic
  * (optional) if required, to replace AWS Managed Grafana
  * Visualise Prometheus metrics and other necessary datastores
* **Kong** - API Gateway 
  * Where required, an API gateway can be used to facilitate data/request routing
  * EKS and/or on-premise Kubernetes
  * Platform agnostic


***

## Security View - HLD

The following denotes the AWS deployed platform and endpoint security 

![appsec](https://github.com/russellc92/tech-challengeRuss/blob/main/assets/AA-HLD-app-sec.png)

**AWS Security Specific Tech Stack Selection:**  

As shown previously, the following AWS services are used to aid in the security of the SaaS solution.
Whilst these would not be available to on-premise customers, they absolutely should be utilised for the AWS SaaS solution. The combination of the services when used create a powerful security backbone for the solution - which would take significant time/effort to reproduce otherwise.

![secaws](https://github.com/russellc92/tech-challengeRuss/blob/main/assets/AA-sec.png)

**AWS Stack:**
* **AWS Security Hub** - Central area to view and manage security related alerts and configuration
  * Automate security and compliance checks against industry standards and frameworks (e.g. CIS security benchmarks)
* **AWS Guard Duty** - Threat detection service
  * This service automatically and continuously monitors for malicious activity and unauthorized actions within the AWS environment. Alerts generated by this service can then be used to notify platform administrators or perform automated remediation
* **AWS Shield** - Managed DDoS protection 
  * Optional
  * DDoS prevention
* **AWS WAF** - 
  * Helps protect and web applications and APIs from web exploits (e.g. SQL injection and XSS)
* **AWS VPC** 
  * Internal network isolation

**Other Security Related Services Stack: (AWS & On-Premise)**
* **(Hashicorp) Vault** - Secrets Management 
  * Platform Agnostic
  * Secure storage of solution/application secrets, API Keys, Passwords, Certs, and other sensitive data
  

***

# Options

For the AWS hosted solution the following services utilise the managed service offered by AWS to host the service:
RabbitMQ, Prometheus and Grafana

It is also possible to have these service hosted in the AWS EKS cluster, bringing closer parity to an on-premise deployment with Kubernetes.
Using the managed service would help with solution build to start with, but consideration should be made as to whether EKS should be used from the get go.

***

# Other aspects to cover in future
* Risk
* Implementation View
* Deployment View
