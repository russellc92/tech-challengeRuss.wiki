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
* **Kubernetes** -  Container orchestration and deployment - 
* * SAD

SaaS Specific:
* **AWS Cloud** - Platform host - AA specified.
* **AWS Elastic Kubernetes Service (EKS)** - Container orchestration and deployment - 
* **AWS RDS (PostgreSQL)** - Relational database - 
* **AWS Elastic File System (EFS)** - File system storage - 
* **(AWS Managed) Prometheus** - Solution monitoring - 
* **(AWS Managed) Granafa** - Visualisation tooling - 
* **(AWS Managed) RabbitMQ** - (MQTT) Message-broker - 
* **AWS GuardDuty** - see "Security View - HLD" section below
* **AWS Security Hub** - ^
* **AWS Shield** - ^
* **AWS Web Application Firewall (WAF)** - ^

***

## Service Orchestration & Deployment View
The solution utilises Kubernetes.....

**SaaS AWS EKS Deployment**

![hldeks](https://github.com/russellc92/tech-challengeRuss/blob/main/assets/AA-HLD-eks.png)

**On-premise Kubernetes Deployment**

![hldk8s](https://github.com/russellc92/tech-challengeRuss/blob/main/assets/AA-HLD-k8s.png)

**Tech Stack Selection:**
* Vault
* Loki

***

## Security View - HLD

Security Specific Tech Stack Selection:
* AWS Security Center
* AWS Guard Duty 
* 


***
