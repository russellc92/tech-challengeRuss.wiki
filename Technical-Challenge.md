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
* **Kubernetes** -  Container orchestration and deployment
  * rationale

SaaS Specific:
* **AWS Cloud** - Platform host - AA specified.
  * rationale
* **AWS Elastic Kubernetes Service (EKS)** - Container orchestration and deployment
  * rationale
* **AWS RDS (PostgreSQL)** - Relational database
  * rationale
* **AWS Elastic File System (EFS)** - File system storage
  * rationale
* **(AWS Managed) Prometheus** - Solution monitoring
  * rationale
* **(AWS Managed) Granafa** - Visualisation tooling  
  * rationale
* **(AWS Managed) RabbitMQ** - (MQTT) Message-broker
  * rationale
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
* **InfluxDB** - Time series database 
  * ratoinale
* **Loki** - 
  * rationale
* **Vault** - see "Security View - HLD" section below

***

## Security View - HLD

The following denotes the AWS deployed endpoint security 
![appsec](https://github.com/russellc92/tech-challengeRuss/blob/main/assets/AA-HLD-app-sec.png)

**AWS Security Specific Tech Stack Selection:**
As shown previously, the following AWS services are used to aid in the security of the SaaS solution.
Whilst these would not be available to on-premise customers, they absolutely should be utilised for the AWS SaaS solution. The combination of the services when used create a powerful security backbone for the solution - which would take significant time/effort to reproduce otherwise.

![secaws](https://github.com/russellc92/tech-challengeRuss/blob/main/assets/AA-sec.png)

**Stack:**
* **AWS Security Center** - 
  * rationale
* **AWS Guard Duty** - 
  * rationale
* **AWS Shield** - 
  * rationale
* **AWS WAF** - 
  * rationale
* **AWS VPC** 
  * Internal network isolation

**Other:**
* **(Hashicorp) Vault** - ad
  * rationale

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
