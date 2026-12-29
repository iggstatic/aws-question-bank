# AWS Certified Cloud Practitioner (CLF-C02)

> **Service availability (checked December 2026):** some questions mention services that are closed to new customers, being retired or already shut down, mostly as incorrect options. The answers remain the best option listed, but check the [current exam guide](https://docs.aws.amazon.com/aws-certification/latest/cloud-practitioner-02/clf-02-in-scope-services.html) for what is in scope.
>
> - **Closed to new customers:** AWS Cloud9, Amazon CloudSearch, AWS Data Pipeline, and Amazon Forecast.
> - **Being retired:** AWS Snowball Edge, with support in commercial Regions ending December 31, 2026 (AWS recommends AWS DataSync or AWS Data Transfer Terminal), AWS Application Discovery Service and AWS Migration Hub on March 31, 2027 (AWS Transform), and Amazon Cloud Directory on July 24, 2027.
> - **Shut down:** Amazon Chime, AWS CodeStar, Amazon Elastic Transcoder, AWS IQ, Amazon Lumberyard, Amazon Mechanical Turk, AWS Mobile Hub, AWS OpsWorks, Amazon Pinpoint, AWS Server Migration Service, and AWS Snowmobile. The AWS Simple Monthly Calculator and TCO Calculator now redirect to AWS Pricing Calculator.
> - **Support plans:** Developer, Business, and Enterprise On-Ramp Support end January 1, 2027, except in AWS GovCloud (US). The current plans are Basic, Business Support+, Enterprise, and Unified Operations.
> - **Renamed:** the AWS Personal Health Dashboard and Service Health Dashboard are now the AWS Health Dashboard.
>
> Source: [AWS services in maintenance](https://docs.aws.amazon.com/general/latest/gr/maintenance_services.html), [sunset](https://docs.aws.amazon.com/general/latest/gr/sunset_services.html), and [full shutdown](https://docs.aws.amazon.com/general/latest/gr/full_shutdown_services.html), and [AWS Support plans](https://docs.aws.amazon.com/awssupport/latest/user/aws-support-plans.html).

## Question #1

Which AWS service can a customer use to set up an alert notification when the account is approaching a particular dollar amount?

- **A.** AWS Cost and Usage reports
- **B.** AWS Budgets
- **C.** AWS Cost Explorer
- **D.** AWS Trusted Advisor

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

AWS Budgets lets you set a cost or usage threshold and sends an alert when actual or forecasted spending approaches or exceeds it. AWS Cost Explorer is for viewing and analyzing spending, and AWS Cost and Usage Reports deliver detailed billing data for analysis.
</details>

## Question #2

What does it mean to grant least privilege to AWS IAM users?

- **A.** It is granting permissions to a single user only.
- **B.** It is granting permissions using AWS IAM policies only.
- **C.** It is granting AdministratorAccess policy permissions to trustworthy users.
- **D.** It is granting only the permissions required to perform a given task.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Least privilege means giving an identity only the permissions its tasks need, which limits the damage from mistakes or stolen credentials. Granting AdministratorAccess to trusted users does the opposite. Using IAM policies is just the mechanism for granting permissions and says nothing about how broad they are.
</details>

## Question #3

In which scenario should Amazon EC2 Spot Instances be used?

- **A.** A company wants to move its main website to AWS from an on-premises web server.
- **B.** A company has a number of application services whose Service Level Agreement (SLA) requires 99.999% uptime.
- **C.** A company’s heavily used legacy database is currently running on-premises.
- **D.** A company has a number of infrequent, interruptible jobs that are currently using On-Demand Instances.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Spot Instances use spare EC2 capacity at a discount, but AWS can reclaim them at short notice, so they suit infrequent jobs that can be interrupted. A main website, services with a strict uptime SLA and a heavily used database all need capacity that is not taken away.
</details>

## Question #4

Which feature adds elasticity to Amazon EC2 instances to handle the changing demand for workloads?

- **A.** Resource groups
- **B.** Lifecycle policies
- **C.** Application Load Balancer
- **D.** Amazon EC2 Auto Scaling

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Amazon EC2 Auto Scaling launches instances when demand rises and terminates them when it falls, so capacity follows the workload. An Application Load Balancer spreads traffic across the instances that already exist, but it does not add or remove them.
</details>

## Question #5

What can users access from AWS Artifact?

- **A.** AWS security and compliance documents.
- **B.** A download of configuration management details for all AWS resources.
- **C.** Training materials for AWS services.
- **D.** A security assessment of the applications deployed in the AWS Cloud.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

AWS Artifact is a self-service portal for downloading AWS security and compliance documents, such as SOC, ISO and PCI reports. These documents cover AWS itself, not the applications you deploy. Configuration details of your own resources come from AWS Config.
</details>

## Question #6

Which AWS service can be used to track resource changes and establish compliance?

- **A.** Amazon CloudWatch
- **B.** AWS Config
- **C.** AWS CloudTrail
- **D.** AWS Trusted Advisor

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

AWS Config records the configuration of your resources, keeps a history of changes and evaluates them against rules, so you can see when a resource stops being compliant. AWS CloudTrail records who made which API calls, and Amazon CloudWatch tracks metrics and logs.
</details>

## Question #7

As part of the AWS shared responsibility model, which of the following operational controls do users fully inherit from AWS?

- **A.** Security management of data center
- **B.** Patch management
- **C.** Configuration management
- **D.** User and access management

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Physical and environmental controls, such as data center security, are inherited in full from AWS. Patch management and configuration management are shared controls, and user and access management is the customer's responsibility.
</details>

## Question #8

An administrator needs to rapidly deploy a popular IT solution and start using it immediately. Where can the administrator find assistance?

- **A.** AWS Well-Architected Framework documentation.
- **B.** Amazon CloudFront.
- **C.** AWS CodeCommit.
- **D.** AWS Solutions Library.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

The AWS Solutions Library offers vetted solutions and guidance for common use cases, and is where AWS now points users of the former AWS Quick Starts. The Well-Architected Framework gives design principles, CloudFront delivers content, and CodeCommit hosts source code.
</details>

## Question #9

Which AWS Cloud benefit eliminates the need for users to try estimating future infrastructure usage?

- **A.** Easy and fast deployment of applications in multiple Regions around the world.
- **B.** Security of the AWS Cloud.
- **C.** Elasticity of the AWS Cloud.
- **D.** Lower variable costs due to massive economies of scale.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Elasticity lets you add or remove resources as demand changes, so you do not have to guess future capacity and pay for idle servers or run short. Economies of scale lower the price of what you use, but they do not remove the need to forecast.
</details>

## Question #10

A user has opened a "Production System Down" support case to get help from AWS Support after a production system disruption. What is the expected response time for this type of support case?

- **A.** 12 hours.
- **B.** 15 minutes.
- **C.** 24 hours.
- **D.** One hour.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

The target response time for a production system down case is one hour with Business Support+, Enterprise Support and Unified Operations. Enterprise Support has a 15-minute target only for the higher severity of business-critical system down.
</details>

## Question #11

Which of the following is the responsibility of AWS according to the AWS Shared Responsibility Model?

- **A.** Securing regions and edge locations.
- **B.** Performing auditing tasks.
- **C.** Monitoring AWS resources usage.
- **D.** Securing access to AWS resources.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

AWS is responsible for 'Securing regions and edge locations' (Physical infrastructure security).
</details>

## Question #12

Which AWS service or feature can enhance network security by blocking requests from a particular network for a web application on AWS? (Select TWO)

- **A.** AWS WAF.
- **B.** AWS Trusted Advisor.
- **C.** AWS Direct Connect.
- **D.** AWS Organizations.
- **E.** Network ACLs.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, E

AWS WAF (Web Application Firewall) and Network ACLs (NACLs) are the features that can block requests from specific networks/IPs. WAF works at the application layer, NACLs at the subnet layer.
</details>

## Question #13

Which of the following acts as a virtual firewall at the Amazon EC2 instance level to control traffic for one or more instances?

- **A.** Access keys
- **B.** Virtual private gateways
- **C.** Security groups
- **D.** Access Control Lists (ACL)

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Security groups act as virtual firewalls for EC2 instances, using rules that allow specific inbound and outbound traffic. Network ACLs also filter traffic, but they work at the subnet level. Access keys authenticate programmatic requests, and a virtual private gateway is the AWS side of a VPN connection.
</details>

## Question #14

Which of the following is an AWS Well-Architected Framework design principle related to reliability?

- **A.** Deployment to a single Availability Zone
- **B.** Ability to recover from failure
- **C.** Design for cost optimization
- **D.** Perform operations as code

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Recovering automatically from failure is a design principle of the reliability pillar, because a reliable workload must keep working or restore itself when components fail. A single Availability Zone is a single point of failure. Performing operations as code belongs to the operational excellence pillar.
</details>

## Question #15

Which service provides a hybrid storage service that enables on-premises applications to seamlessly use cloud storage?

- **A.** Amazon Glacier
- **B.** AWS Snowball
- **C.** AWS Storage Gateway
- **D.** Amazon Elastic Block Storage (Amazon EBS)

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

AWS Storage Gateway gives on-premises applications access to cloud storage through standard file, volume and tape interfaces, so they can use it without being rewritten. Amazon EBS provides volumes for EC2 instances, and AWS Snowball moves data on physical devices rather than providing ongoing hybrid storage.
</details>

## Question #16

A company with an AWS Business Support+ plan provisioned an Amazon RDS database and cannot connect to it. Who should the company contact for this level of support?

- **A.** AWS Support using a support case
- **B.** AWS Professional Services
- **C.** AWS technical account manager
- **D.** AWS consulting partners

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Business Support+ lets customers open an unlimited number of technical support cases with Cloud Support Engineers. A designated technical account manager comes only with Enterprise Support or higher, and Professional Services and partners are separate paid consulting engagements.
</details>

## Question #17

A company's application has flexible start and end times. Which Amazon EC2 pricing model will be the MOST cost-effective?

- **A.** On-Demand Instances
- **B.** Spot Instances
- **C.** Reserved Instances
- **D.** Dedicated Hosts

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Flexible start/end times: 'Spot Instances' (Lowest cost, interruptible).
</details>

## Question #18

Which AWS Service can perform health checks on Amazon EC2 instances?

- **A.** AWS CloudFormation.
- **B.** Amazon Route 53.
- **C.** Amazon Chime.
- **D.** Amazon Aurora.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Amazon Route 53 can perform health checks on resources (like EC2 instances) and route traffic away from unhealthy ones.
</details>

## Question #19

Which of the following services can be used to monitor the HTTP and HTTPS requests that are forwarded to Amazon CloudFront?

- **A.** AWS WAF.
- **B.** Amazon CloudWatch.
- **C.** AWS Cloud9.
- **D.** AWS CloudTrail.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

AWS WAF is a web application firewall that monitors the HTTP and HTTPS requests forwarded to protected resources such as CloudFront distributions, and can allow, block or count them. CloudWatch shows aggregate CloudFront metrics, such as request counts and error rates, rather than the individual requests.
</details>

## Question #20

You are working on two projects that require completely different network configurations. Which AWS service or feature will allow you to isolate resources and network configurations?

- **A.** Internet gateways.
- **B.** Virtual Private Cloud.
- **C.** Security Groups.
- **D.** Amazon CloudFront.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

A Virtual Private Cloud (VPC) allows you to isolate resources within a logically isolated virtual network. By creating separate VPCs for two different projects, you can ensure complete network isolation between them.
</details>

## Question #21

A user has underutilized on-premises resources. Which AWS Cloud concept can BEST address this issue?

- **A.** High availability
- **B.** Elasticity
- **C.** Security
- **D.** Loose coupling

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Elasticity means resources grow and shrink with demand, so you run and pay for only what you need instead of leaving hardware idle. High availability keeps a system running through failures, and loose coupling reduces dependencies between components, but neither one fixes unused capacity.
</details>

## Question #22

The ability to horizontally scale Amazon EC2 instances based on demand is an example of which concept in the AWS Cloud value proposition?

- **A.** Economy of scale
- **B.** Elasticity
- **C.** High availability
- **D.** Agility

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Elasticity is the ability to add instances when demand rises and remove them when it falls, which is what demand-based horizontal scaling does. Agility is about getting resources and trying ideas quickly, while high availability is about staying operational when something fails.
</details>

## Question #23

What does AWS Elastic Beanstalk provide?

- **A.** A PaaS solution to automate application deployment.
- **B.** A compute engine for Amazon ECS.
- **C.** A scalable file storage solution for use with AWS and on-premises servers.
- **D.** A NoSQL database service.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

AWS Elastic Beanstalk is a Platform as a Service (PaaS) solution that automates application deployment. You simply upload your code, and Elastic Beanstalk automatically handles the deployment, from capacity provisioning to load balancing and auto-scaling.
</details>

## Question #24

Which principles are used to architect applications for reliability on the AWS Cloud? (Choose two.)

- **A.** Design for automated failure recovery
- **B.** Use multiple Availability Zones
- **C.** Manage changes via documented processes
- **D.** Test for moderate demand to ensure reliability
- **E.** Backup recovery to an on-premises environment

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, B

Automated failure recovery restores a workload without waiting for a person to act, and multiple Availability Zones keep it running if one zone fails. Testing only for moderate demand leaves peak load unproven, and AWS recommends managing change through automation rather than documented manual processes.
</details>

## Question #25

For compliance and regulatory purposes, a government agency requires that their applications must run on hardware that is dedicated to them only. How can you meet this requirement?

- **A.** Use EC2 Dedicated Hosts.
- **B.** Use EC2 Reserved Instances.
- **C.** Use EC2 Spot Instances.
- **D.** Use EC2 On-demand Instances.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

EC2 Dedicated Hosts allow you to run instances on hardware dedicated to you, often required for compliance or software licensing.
</details>

## Question #26

Which AWS service provides on-demand access to AWS security and compliance documentation?

- **A.** AWS Directory Service
- **B.** AWS Artifact
- **C.** AWS Trusted Advisor
- **D.** Amazon Inspector

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

AWS Artifact lets customers download AWS security and compliance documentation, such as SOC and PCI reports, whenever they need it. Amazon Inspector scans workloads for vulnerabilities, and AWS Trusted Advisor checks an account against best practices, but neither one supplies AWS audit documents.
</details>

## Question #27

A company has an AWS-hosted website located behind an Application Load Balancer. The company wants to safeguard the website from SQL injection or cross-site scripting. Which AWS service should the company use?

- **A.** Amazon GuardDuty
- **B.** AWS WAF
- **C.** AWS Trusted Advisor
- **D.** Amazon Inspector

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

AWS WAF inspects web requests sent to an Application Load Balancer and can block those that match SQL injection or cross-site scripting patterns. Amazon GuardDuty detects threats and Amazon Inspector finds vulnerabilities, but neither one filters incoming web requests.
</details>

## Question #28

Which AWS service offers on-demand access to AWS security and compliance reports?

- **A.** AWS CloudTrail
- **B.** AWS Artifact
- **C.** AWS Health
- **D.** Amazon CloudWatch

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

AWS Artifact is the self-service source for AWS compliance reports, including those from third-party auditors, which customers can use as evidence in their own audits. AWS CloudTrail logs activity in your account, and AWS Health reports events that affect services and resources.
</details>

## Question #29

Which of the following are factors should be considered for Amazon EBS pricing? (Choose TWO)

- **A.** The size of volumes provisioned per month.
- **B.** The compute capacity you consume.
- **C.** The amount of data you have stored in snapshots.
- **D.** The compute time you consume.
- **E.** The number of Snowball storage devices you request.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, C

Amazon EBS pricing is primarily based on 'The size of volumes provisioned' (GB-months) and 'The amount of data you have stored in snapshots' (GB-months). Compute capacity is EC2, not EBS.
</details>

## Question #30

Which functions can users perform using AWS KMS?

- **A.** Create and manage AWS access keys for the AWS account root user
- **B.** Create and manage AWS access keys for an AWS account IAM user
- **C.** Create and manage keys for encryption and decryption of data
- **D.** Create and manage keys for multi-factor authentication

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

AWS KMS creates, stores and controls the cryptographic keys used to encrypt and decrypt data in your applications and in AWS services. Access keys for the root user and IAM users are sign-in credentials managed through IAM, and multi-factor authentication devices are also set up there.
</details>

## Question #31

Which of the following are benefits of AWS Global Accelerator? (Choose two.)

- **A.** Reduced cost to run services on AWS
- **B.** Improved availability of applications deployed on AWS
- **C.** Higher durability of data stored on AWS
- **D.** Decreased latency to reach applications deployed on AWS
- **E.** Higher security of data stored on AWS

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B, D

AWS Global Accelerator sends users over the AWS global network to a nearby healthy endpoint, which lowers latency, and it redirects traffic when an endpoint becomes unhealthy, which improves availability. It handles network traffic and does not store data, so it has no effect on data durability.
</details>

## Question #32

Which of the following is entirely the responsibility of AWS, according to the AWS shared responsibility model?

- **A.** Patching of the guest operating system
- **B.** Security awareness and training
- **C.** Physical and environmental controls
- **D.** Development of an IAM password policy

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

AWS operates the data centers, so physical and environmental controls such as building access, power and cooling are entirely its responsibility. Customers patch the guest operating system and define their own IAM password policy. Awareness and training is shared, because each side trains its own employees.
</details>

## Question #33

Which of the following services allows you to run containerized applications on a cluster of EC2 instances?

- **A.** Amazon ECS.
- **B.** AWS Data Pipeline.
- **C.** AWS Cloud9.
- **D.** AWS Personal Health Dashboard.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Amazon ECS (Elastic Container Service) is a fully managed container orchestration service that allows you to run and scale containerized applications on a cluster of EC2 instances (or using Fargate).
</details>

## Question #34

Which service would provide network connectivity in a hybrid architecture that includes the AWS Cloud?

- **A.** Amazon VPC
- **B.** AWS Direct Connect
- **C.** AWS Directory Service
- **D.** Amazon API Gateway

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

AWS Direct Connect provides a dedicated network connection between an on-premises environment and AWS. A VPC is only the network inside AWS and needs Direct Connect or a VPN to reach on-premises systems.
</details>

## Question #35

Which is the minimum AWS Support plan that includes AWS Countdown event management (formerly Infrastructure Event Management) without additional costs?

- **A.** Enterprise.
- **B.** Business Support+.
- **C.** Developer.
- **D.** Basic.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Enterprise Support includes access to AWS Countdown, which provides specialized TAM-led support for critical events such as launches and migrations. Basic Support has no event support, and Business Support+ customers can only add AWS Countdown Premium for an additional fee.
</details>

## Question #36

Which of the following are use cases for Amazon EMR? (Choose TWO)

- **A.** Enables you to backup extremely large amounts of data at very low costs.
- **B.** Enables you to move Exabyte-scale data from on-premises datacenters into AWS.
- **C.** Enables you to analyze and process extremely large amounts of data in a timely manner.
- **D.** Enables you to easily run and scale Apache Spark, Hadoop,and other Big Data frameworks.
- **E.** Enables you to easily run and manage Docker containers.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C, D

Amazon EMR runs big data frameworks such as Apache Spark and Hadoop on managed infrastructure, spreading the work across many nodes so very large datasets can be processed in a reasonable time. It is not a backup or data transfer service, and Docker containers are run with services such as Amazon ECS.
</details>

## Question #37

You are running a financial services web application on AWS. The application uses a MySQL database to store the data. Which of the following AWS services would improve the performance of your application by allowing you to retrieve information from fast in-memory caches?

- **A.** Amazon EFS.
- **B.** Amazon Neptune.
- **C.** Amazon ElastiCache.
- **D.** DAX.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Amazon ElastiCache allows you to retrieve information from fast, managed, in-memory caches (Valkey, Redis OSS or Memcached), significantly improving read performance for database-driven applications.
</details>

## Question #38

An Amazon EC2 instance runs only when needed yet must remain active for the duration of the process. What is the most appropriate purchasing option?

- **A.** Dedicated Instances
- **B.** Spot Instances
- **C.** On-Demand Instances
- **D.** Reserved Instances

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

On-Demand Instances can be started when needed and stopped afterward, with no commitment, and AWS does not reclaim them in the middle of a process as it can with Spot Instances. Reserved Instances require a one-year or three-year commitment, which does not suit occasional use.
</details>

## Question #39

Which AWS service handles the deployment details of capacity provisioning, load balancing, Auto Scaling, and application health monitoring?

- **A.** AWS Config
- **B.** AWS Elastic Beanstalk
- **C.** Amazon Route 53
- **D.** Amazon CloudFront

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

With AWS Elastic Beanstalk you upload your code and the service handles capacity provisioning, load balancing, scaling and health monitoring. AWS Config tracks resource configurations, Amazon Route 53 provides DNS, and Amazon CloudFront delivers content, so none of them deploys an application environment.
</details>

## Question #40

AWS has created a large number of Edge Locations as part of its Global Infrastructure. Which of the following is NOT a benefit of using Edge Locations?

- **A.** Edge locations are used by CloudFront to cache the most recent responses.
- **B.** Edge locations are used by CloudFront to improve your end users’ experience when uploading files.
- **C.** Edge locations are used by CloudFront to distribute traffic across multiple instances to reduce latency.
- **D.** Edge locations are used by CloudFront to distribute content to global users with low latency.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Edge locations are primarily used by CloudFront to cache content closer to users (reducing latency). While they help with transfer acceleration, they do NOT 'distribute traffic across multiple instances to reduce latency' in the way a Load Balancer directs traffic to backend EC2 instances.
</details>

## Question #41

Which AWS service provides inbound and outbound network ACLs to harden external connectivity to Amazon EC2?

- **A.** AWS IAM
- **B.** Amazon Connect
- **C.** Amazon VPC
- **D.** Amazon API Gateway

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Network ACLs are a feature of Amazon VPC that allow or deny inbound and outbound traffic at the subnet level, adding protection around EC2 instances. AWS IAM controls who can call AWS APIs, not network traffic. Amazon API Gateway manages APIs, and Amazon Connect is a contact center service.
</details>

## Question #42

A company has developed a media transcoding application in AWS. The application is designed to recover quickly from hardware failures. Which one of the following types of instance would be the most cost-effective choice to use?

- **A.** Reserved instances.
- **B.** Spot Instances.
- **C.** On-Demand instances.
- **D.** Dedicated instances.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Spot Instances use spare EC2 capacity at a large discount compared with On-Demand prices, but AWS can interrupt them. A transcoding application that recovers quickly from failures can tolerate interruptions, so Spot is the most cost-effective choice.
</details>

## Question #43

Which of the following activities may help reduce your AWS monthly costs?

- **A.** Enabling Amazon EC2 Auto Scaling for all of your workloads.
- **B.** Using the AWS Network Load Balancer (NLB) to load balance the incoming HTTP requests.
- **C.** Removing all of your Cost Allocation Tags.
- **D.** Deploying your AWS resources across multiple Availability Zones.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Deploying resources across multiple Availability Zones increases availability/reliability, but usually *increases* cost (or stays same). Removing unused Cost Allocation Tags doesn't save money. NLB costs money. Auto Scaling *can* save money by removing unused instances during low demand (dynamic scaling), so enabling it for workloads (with proper policies) is a cost-optimization strategy.
</details>

## Question #44

Where can AWS compliance and certification reports be downloaded?

- **A.** AWS Artifact.
- **B.** AWS Concierge.
- **C.** AWS Certificate Manager.
- **D.** AWS Trusted Advisor.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

AWS Artifact provides on-demand access to AWS' security and compliance reports.
</details>

## Question #45

Hundreds of thousands of DDoS attacks are recorded every month worldwide. What service does AWS provide to help protect AWS Customers from these attacks? (Choose TWO)

- **A.** AWS Shield.
- **B.** AWS Config.
- **C.** Amazon Cognito.
- **D.** AWS WAF.
- **E.** AWS KMS.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, D

AWS Shield offers protection against DDoS attacks. AWS Shield Standard is automatically enabled for all AWS customers. AWS WAF (Web Application Firewall) helps protect web applications from common web exploits (like SQL injection or XSS) and can also help mitigate DDoS attacks at the application layer.
</details>

## Question #46

Which service provides a user the ability to warehouse data in the AWS Cloud?

- **A.** Amazon EFS
- **B.** Amazon Redshift
- **C.** Amazon RDS
- **D.** Amazon VPC

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Amazon Redshift is a data warehouse service built for running analytical queries across large amounts of data. Amazon RDS is the closest alternative, but it hosts relational databases designed mainly for transactions. Amazon EFS provides file storage, and Amazon VPC provides networking.
</details>

## Question #47

You have just set up your AWS environment and have created six IAM user accounts for the DevOps team. What is the AWS recommendation when granting permissions to these IAM accounts?

- **A.** Attach a separate IAM policy for each individual account.
- **B.** Apply the Principle of Least Privilege.
- **C.** For security purposes, you should not grant any permission to the DevOps team.
- **D.** Create six different IAM passwords.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

The 'Principle of Least Privilege' is the standard security recommendation: grant only the permissions necessary to perform a task and no more.
</details>

## Question #48

How does AWS Trusted Advisor provide guidance to users of the AWS Cloud? (Select TWO)

- **A.** It identifies software vulnerabilities in applications running on AWS.
- **B.** It provides a list of cost optimization recommendations based on current AWS usage.
- **C.** It detects potential security vulnerabilities caused by permissions settings on account resources.
- **D.** It automatically corrects potential security issues caused by permissions settings on account resources.
- **E.** It provides proactive alerting whenever an Amazon EC2 instance has been compromised.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B, C

Trusted Advisor provides guidance on 'Cost optimization' and 'Security vulnerabilities' (among others like Performance, Fault Tolerance, Service Limits).
</details>

## Question #49

A company wants to expand from one AWS Region into a second AWS Region. What does the company need to do to start supporting the new Region?

- **A.** Contact an AWS Account Manager to sign a new contract.
- **B.** Move an Availability Zone to the new Region.
- **C.** Begin deploying resources in the second Region.
- **D.** Download the AWS Management Console for the new Region.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

AWS Regions are available through the same account, so a company can expand by selecting another Region and deploying resources there. No new contract is needed, and the AWS Management Console works across Regions without a download. Availability Zones are AWS facilities within a Region and cannot be moved.
</details>

## Question #50

A company that does not use identity federation needs to give a new employee long-term credentials to manage Amazon DynamoDB databases. Which of the following is a recommended best-practice when granting these permissions?

- **A.** Create an IAM role and attach a policy with Amazon DynamoDB access permissions.
- **B.** Create an IAM role and attach a policy with Administrator access permissions.
- **C.** Create an IAM user and attach a policy with Amazon DynamoDB access permissions.
- **D.** Create an IAM user and attach a policy with Administrator access permissions.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

An IAM user provides long-term credentials for one person, and least privilege means attaching only DynamoDB permissions rather than administrator access. IAM roles provide temporary credentials, which AWS recommends for people whenever federation is available.
</details>

## Question #51

Which of the following services will help businesses ensure compliance in AWS?

- **A.** CloudFront.
- **B.** CloudEndure Migration.
- **C.** CloudWatch.
- **D.** CloudTrail.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

AWS CloudTrail enables governance, compliance, and operational and risk auditing of your AWS account. Actions taken by a user, role, or an AWS service are recorded as events in CloudTrail.
</details>

## Question #52

A startup company is operating on limited funds and is extremely concerned about cost overruns. Which of the below options can be used to notify the company when their monthly AWS bill exceeds $2000? (Choose TWO)

- **A.** Setup a CloudWatch billing alarm that triggers an SNS notification when the threshold is exceeded.
- **B.** Configure the Amazon Simple Email Service to send billing alerts to their email address on a daily basis.
- **C.** Configure the AWS Budgets Service to alert the company when the threshold is exceeded.
- **D.** Configure AWS CloudTrail to automatically delete all AWS resources when the threshold is exceeded.
- **E.** Configure the Amazon Connect Service to alert the company when the threshold is exceeded.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, C

To be notified of billing thresholds, you can use AWS CloudWatch Billing Alarms which trigger an SNS notification. You can also use AWS Budgets to set flexible budgets and receive alerts when your costs or usage exceed (or are forecasted to exceed) your budgeted amount.
</details>

## Question #53

The owner of an E-Commerce application notices that the compute capacity requirements vary heavily from time to time. What makes AWS more economical than traditional data centers for this type of application?

- **A.** AWS allows customers to launch powerful EC2 instances to handle spikes in load.
- **B.** AWS allows customers to pay upfront to get bigger discounts.
- **C.** AWS allows customers to launch and terminate EC2 instances based on demand.
- **D.** AWS allows customers to choose cheaper types of EC2 instances that best fit their needs.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

AWS is more economical because it allows you to 'launch and terminate EC2 instances based on demand' (Elasticity), avoiding paying for peak capacity involved in on-prem data centers.
</details>

## Question #54

Which AWS Service helps enterprises extend their on-premises storage to AWS in a cost-effective manner?

- **A.** AWS Data Pipeline.
- **B.** AWS Storage Gateway.
- **C.** Amazon Aurora.
- **D.** Amazon EFS.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

AWS Storage Gateway is a hybrid cloud storage service that connects your on-premises environment to AWS storage (S3, EBS, etc.), providing a cost-effective way to extend storage.
</details>

## Question #55

What is a characteristic of Amazon S3 cross-region replication?

- **A.** Both source and destination S3 buckets must have versioning disabled
- **B.** The source and destination S3 buckets cannot be in different AWS Regions
- **C.** S3 buckets configured for cross-region replication can be owned by a single AWS account or by different accounts
- **D.** The source S3 bucket owner must have the source and destination AWS Regions disabled for their account

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

The source and destination buckets can belong to the same AWS account or to different accounts, as long as the destination owner grants permission to replicate. Versioning must be enabled on both buckets, not disabled, and cross-region replication by definition copies objects between different Regions.
</details>

## Question #56

Which AWS dashboard displays relevant and timely information to help users manage events in progress, and provides proactive notifications to help plan for scheduled activities?

- **A.** AWS Health Dashboard - Service health
- **B.** AWS Health Dashboard - Your account health
- **C.** AWS Trusted Advisor dashboard
- **D.** Amazon CloudWatch dashboard

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

The account health view shows events and scheduled changes that affect your own AWS resources and can send notifications. The Service health view shows public events for all AWS services, Trusted Advisor gives best-practice recommendations, and CloudWatch shows metrics.
</details>

## Question #57

Which AWS service offers persistent block storage on which an Amazon EC2 instance can create a file system?

- **A.** Amazon S3
- **B.** Amazon EC2 instance store
- **C.** Amazon Elastic Block Store (Amazon EBS)
- **D.** Amazon ElastiCache

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Amazon EBS volumes are persistent block storage that you attach to an EC2 instance and format with a file system. Instance store is block storage but is temporary, Amazon S3 is object storage, and ElastiCache is an in-memory cache.
</details>

## Question #58

What can you access by visiting the URL: <https://health.aws.amazon.com/health/status>?

- **A.** AWS Billing Dashboard.
- **B.** AWS Cost Dashboard.
- **C.** AWS Health Dashboard - Service health.
- **D.** AWS Security Dashboard.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

This URL opens the Service health view of the AWS Health Dashboard, formerly the AWS Service Health Dashboard. It shows reported events for AWS services across Regions and does not require signing in.
</details>

## Question #59

If a customer needs to audit the change management of AWS resources, which of the following AWS services should the customer use?

- **A.** AWS Config.
- **B.** AWS Trusted Advisor.
- **C.** Amazon CloudWatch.
- **D.** Amazon Inspector.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

AWS Config records every configuration change to supported resources and keeps a history, so auditors can see what changed and when. Amazon CloudWatch monitors performance metrics and logs, AWS Trusted Advisor gives best-practice recommendations, and Amazon Inspector looks for software vulnerabilities.
</details>

## Question #60

How many Availability Zones should compute resources be provisioned across to achieve high availability?

- **A.** A minimum of one.
- **B.** A minimum of two.
- **C.** A minimum of three.
- **D.** A minimum of four or more.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Each Availability Zone is isolated from failures in the others, so running compute resources in at least two lets the application continue if one zone fails. A single zone is a single point of failure. Three or more can add resilience, but they are not the minimum.
</details>

## Question #61

How can the AWS Cloud increase user workforce productivity after migration from an on-premises data center?

- **A.** Users do not have to wait for infrastructure provisioning.
- **B.** The AWS Cloud infrastructure is much faster than an on-premises data center infrastructure.
- **C.** AWS takes over application configuration management on behalf of users.
- **D.** Users do not need to address security and compliance issues.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

In the cloud, teams can get servers and other resources in minutes instead of waiting for hardware to be ordered and installed, so they spend more time on productive work. Customers still manage the configuration of their applications and share responsibility for security and compliance.
</details>

## Question #62

How are AWS customers billed for Linux-based Amazon EC2 usage?

- **A.** EC2 instances will be billed on one second increments, with a minimum of one minute.
- **B.** EC2 instances will be billed on one hour increments, with a minimum of one day.
- **C.** EC2 instances will be billed on one minute increments, with a minimum of one hour.
- **D.** EC2 instances will be billed on one day increments, with a minimum of one month.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Linux-based Amazon EC2 instances are billed in one-second increments, with a minimum of 60 seconds (one minute). An exception is SUSE Linux Enterprise Server, which is billed by the full hour.
</details>

## Question #63

Which AWS service is used to provide encryption for Amazon EBS?

- **A.** AWS Certificate Manager
- **B.** AWS Systems Manager
- **C.** AWS KMS
- **D.** AWS Config

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Amazon EBS uses AWS KMS keys to encrypt volumes and the snapshots created from them. AWS Certificate Manager handles SSL/TLS certificates, which protect data in transit rather than data stored on volumes. AWS Config can report whether volumes are encrypted, but it does not encrypt them.
</details>

## Question #64

What are the benefits of developing and running a new application in the AWS Cloud compared to on-premises? (Select TWO)

- **A.** AWS automatically distributes the data globally for higher durability.
- **B.** AWS will take care of operating the application.
- **C.** AWS makes it easy to architect for high availability.
- **D.** AWS can easily accommodate application demand changes.
- **E.** AWS takes care of application security patching.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C, D

Multiple Availability Zones and managed services make high availability easier to design than building a second data center, and resources can be scaled as demand changes. Data is not distributed globally unless you set that up, and customers still operate and patch their own applications.
</details>

## Question #65

Which AWS service enables you to quickly purchase and deploy SSL/TLS certificates?

- **A.** Amazon GuardDuty.
- **B.** AWS ACM.
- **C.** Amazon Detective.
- **D.** AWS WAF.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

AWS Certificate Manager (ACM) enables you to quickly provision, manage, and deploy public and private SSL/TLS certificates for use with AWS services.
</details>

## Question #66

Which of the following resources can an AWS customer use to learn more about prohibited uses of the services offered by AWS?

- **A.** AWS Service Control Policies (SCPs).
- **B.** AWS Artifact.
- **C.** AWS Budgets.
- **D.** AWS Acceptable Use Policy.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

The AWS Acceptable Use Policy describes the prohibited uses of AWS services, such as illegal activity or harming others. Service control policies are different: they are rules a customer sets to limit permissions within its own AWS Organizations accounts. AWS Artifact provides compliance reports and agreements.
</details>

## Question #67

Which component must be attached to a VPC to enable inbound Internet access?

- **A.** NAT gateway
- **B.** VPC endpoint
- **C.** VPN connection
- **D.** Internet gateway

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

An internet gateway attached to a VPC allows traffic between the VPC and the internet in both directions, provided that routes, public IP addresses and security rules permit it. A NAT gateway lets private instances make outbound connections but does not accept connections started from the internet.
</details>

## Question #68

Your company is developing a critical web application in AWS, and the security of the application is a top priority. Which of the following AWS services will provide infrastructure security optimization recommendations?

- **A.** AWS Shield.
- **B.** AWS Management Console.
- **C.** AWS Secrets Manager.
- **D.** AWS Trusted Advisor.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

AWS Trusted Advisor provides real-time guidance to help you provision your resources following AWS best practices. It checks for service limits, security gaps (like open security groups), cost optimization opportunities, and reliability risks.
</details>

## Question #69

How does the concierge included with AWS Enterprise Support help users?

- **A.** Supporting application development
- **B.** Providing architecture guidance
- **C.** Answering billing and account inquiries
- **D.** Answering questions regarding technical support cases

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

The concierge helps Enterprise Support customers with billing and account questions. Technical cases go to Cloud Support Engineers, and architecture guidance comes from the Technical Account Manager.
</details>

## Question #70

Which Amazon EC2 pricing model adjusts based on supply and demand of EC2 instances?

- **A.** On-Demand Instances.
- **B.** Reserved Instances.
- **C.** Spot Instances.
- **D.** Convertible Reserved Instances.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

The Spot price changes with the long-term supply of and demand for spare EC2 capacity. On-Demand Instances have a fixed rate, and Reserved Instances, including Convertible ones, give a discount in return for a one-year or three-year commitment.
</details>

## Question #71

What is the AWS Compute service that executes code only when triggered by events?

- **A.** AWS Lambda.
- **B.** Amazon CloudWatch.
- **C.** AWS Transit Gateway.
- **D.** Amazon EC2.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

AWS Lambda is the serverless compute service that runs code in response to events and automatically manages the computing resources.
</details>

## Question #72

A pharmaceutical company operates its infrastructure in a single AWS Region. The company has thousands of VPCs in a various AWS accounts that it wants to interconnect. Which AWS service or feature should the company use to help simplify management and reduce operational costs?

- **A.** VPC endpoint
- **B.** AWS Direct Connect
- **C.** AWS Transit Gateway
- **D.** VPC peering

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

AWS Transit Gateway acts as a central hub, so each VPC needs one attachment instead of a separate connection to every other VPC. VPC peering is not transitive and would need a huge mesh of connections at this scale. AWS Direct Connect links on-premises networks to AWS.
</details>

## Question #73

Which of the following allows AWS users to manage cost allocations for billing?

- **A.** Tagging resources
- **B.** Limiting who can create resources
- **C.** Adding a secondary payment method
- **D.** Running all operations on a single AWS account

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Tags are labels on resources, such as project or department. Once they are activated as cost allocation tags, AWS groups costs by them in billing reports. Using a single account or limiting who can create resources does not show which team or project caused a cost.
</details>

## Question #74

A company is seeking to deploy an existing .NET application onto AWS as quickly as possible. Which AWS Service should the customer use to achieve this goal?

- **A.** Amazon SNS.
- **B.** AWS Elastic Beanstalk.
- **C.** AWS Systems Manager.
- **D.** AWS Trusted Advisor.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

AWS Elastic Beanstalk is the fastest way to deploy an existing .NET (or Java, PHP, Python, etc.) application. It handles all the infrastructure provisioning (EC2, LB, ASG) automatically.
</details>

## Question #75

What can you use to assign permissions directly to an IAM user?

- **A.** IAM Identity.
- **B.** IAM Group.
- **C.** IAM Role.
- **D.** IAM Policy.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

You can use an 'IAM Policy' to assign permissions. You attach the policy to the user.
</details>

## Question #76

Amazon RDS supports multiple database engines to choose from. Which of the following is not one of them?

- **A.** PostgreSQL.
- **B.** Oracle.
- **C.** Microsoft SQL Server.
- **D.** Teradata.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

'Teradata' is NOT a supported engine on Amazon RDS. Supported engines include MySQL, PostgreSQL, MariaDB, Oracle, SQL Server, IBM Db2, and Aurora.
</details>

## Question #77

Which of the following are pillars of the AWS Well-Architected Framework? (Select TWO)

- **A.** Multiple Availability Zones.
- **B.** Performance efficiency.
- **C.** Security.
- **D.** Encryption usage.
- **E.** High availability.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B, C

Well-Architected Pillars: 'Performance efficiency', 'Security', 'Reliability', 'Cost Optimization', 'Operational Excellence', 'Sustainability'. So B and C.
</details>

## Question #78

Which of the following tasks is the responsibility of AWS?

- **A.** Encrypting client-side data.
- **B.** Configuring AWS Identity and Access Management (IAM) roles.
- **C.** Securing the Amazon EC2 hypervisor.
- **D.** Setting user password policies.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

AWS secures the infrastructure that runs its services, including the hypervisor that isolates EC2 instances from each other. Customers are responsible for what they configure on top of it, such as client-side encryption, IAM roles and password policies.
</details>

## Question #79

A key practice when designing solutions on AWS is to minimize dependencies between components so that the failure of a single component does not impact other components. What is this practice called?

- **A.** Elastic coupling.
- **B.** Loosely coupling.
- **C.** Scalable coupling.
- **D.** Tightly coupling.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

The practice of minimizing dependencies so failure doesn't cascade is called 'Loosely coupling' (or Loose Coupling).
</details>

## Question #80

Which of the following AWS offerings are serverless services? (Choose TWO)

- **A.** Amazon EC2.
- **B.** AWS Lambda.
- **C.** Amazon DynamoDB.
- **D.** Amazon EMR.
- **E.** Amazon RDS.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B, C

AWS Lambda and Amazon DynamoDB are serverless, so there are no servers or instances to provision or manage. Amazon EC2 provides virtual servers, and Amazon EMR and Amazon RDS run on instances by default.
</details>

## Question #81

You are working as a site reliability engineer (SRE) in an AWS environment, which of the following services helps monitor your applications?

- **A.** Amazon CloudWatch.
- **B.** Amazon CloudSearch.
- **C.** Amazon Elastic MapReduce.
- **D.** Amazon CloudHSM.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Amazon CloudWatch is the monitoring and observability service for AWS resources and applications.
</details>

## Question #82

What is one of the core principles to follow when designing a highly available application in the AWS Cloud?

- **A.** Design using a serverless architecture
- **B.** Assume that all components within an application can fail
- **C.** Design AWS Auto Scaling into every application
- **D.** Design all components using open-source code

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Assuming that any component can fail leads you to add redundancy and automatic recovery, so one failure does not stop the application. Serverless services and AWS Auto Scaling can support that goal, but they are optional tools rather than principles, and open-source code has no bearing on availability.
</details>

## Question #83

Which of the following describes the payment model that AWS makes available for customers that can commit to using Amazon EC2 over a one or 3-year term to reduce their total computing costs?

- **A.** Pay less as AWS grows.
- **B.** Pay as you go.
- **C.** Pay less by using more.
- **D.** Save when you reserve.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Reserved Instances (or Savings Plans) allow you to commit to a one or three-year term in exchange for a significant discount compared to On-Demand prices. This is the 'Save when you reserve' model.
</details>

## Question #84

Which AWS service can run a managed PostgreSQL database that provides online transaction processing (OLTP)?

- **A.** Amazon DynamoDB
- **B.** Amazon Athena
- **C.** Amazon RDS
- **D.** Amazon EMR

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Amazon RDS runs managed relational databases, including PostgreSQL, and is suited to the frequent small reads and writes of OLTP. Amazon DynamoDB also handles transactions but is a NoSQL database. Amazon Athena queries data in Amazon S3, and Amazon EMR processes big data.
</details>

## Question #85

A company has a web application that is hosted on a single EC2 instance and is approaching 100 percent CPU Utilization during peak loads. Rather than scaling the server vertically, the company has decided to deploy three Amazon EC2 instances in parallel and to distribute traffic across the three servers. What AWS Service should the company use to distribute the traffic evenly?

- **A.** AWS Global Accelerator.
- **B.** AWS Application Load Balancer (ALB).
- **C.** Amazon CloudFront.
- **D.** Transit VPC.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

The AWS Application Load Balancer (ALB) is best suited for distributing HTTP/HTTPS traffic across multiple targets (EC2 instances) to balance load.
</details>

## Question #86

Which of the following is an available option when purchasing Amazon EC2 instances?

- **A.** The ability to bid to get the lowest possible prices.
- **B.** The ability to register EC2 instances to get volume discounts on every hour the instances are running.
- **C.** The ability to buy Dedicated Instances for up to 90% discount.
- **D.** The ability to pay upfront to get lower hourly costs.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

The ability to 'pay upfront to get lower hourly costs' is a key option when purchasing Reserved Instances (All Upfront or Partial Upfront).
</details>

## Question #87

A director has been tasked with investigating hybrid cloud architecture. The company currently accesses AWS over the public internet. Which service will facilitate private hybrid connectivity?

- **A.** Amazon Virtual Private Cloud (Amazon VPC) NAT Gateway
- **B.** AWS Direct Connect
- **C.** Amazon Simple Storage Service (Amazon S3) Transfer Acceleration
- **D.** AWS Web Application Firewall (AWS WAF)

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

AWS Direct Connect provides a dedicated connection between an on-premises network and AWS that does not use the public internet. A NAT gateway gives private instances outbound access, and S3 Transfer Acceleration speeds up transfers to Amazon S3 over the internet, so neither provides private hybrid connectivity.
</details>

## Question #88

What does the Amazon S3 Intelligent-Tiering storage class offer?

- **A.** Payment flexibility by reserving storage capacity
- **B.** Long-term retention of data by copying the data to an encrypted Amazon Elastic Block Store (Amazon EBS) volume
- **C.** Automatic cost savings by moving objects between tiers based on access pattern changes
- **D.** Secure, durable, and lowest cost storage for data archival

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

S3 Intelligent-Tiering monitors how objects are accessed and moves those not used recently to lower-cost tiers automatically, which saves money when access patterns are unknown or changing. Lowest-cost archival storage describes S3 Glacier Deep Archive, and no storage capacity is reserved in advance.
</details>

## Question #89

Which AWS service enables users to securely connect to AWS resources over the public internet?

- **A.** Amazon VPC peering
- **B.** AWS Direct Connect
- **C.** AWS VPN
- **D.** Amazon Pinpoint

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

AWS VPN creates encrypted tunnels over the public internet, connecting on-premises networks or individual users to AWS securely. AWS Direct Connect uses a dedicated connection that bypasses the internet, and VPC peering connects one VPC to another rather than connecting users.
</details>

## Question #90

How does AWS notify customers about security and privacy events pertaining to AWS services?

- **A.** Using the AWS ACM service.
- **B.** Using Security Bulletins.
- **C.** Using the AWS Management Console.
- **D.** Using Compliance Resources.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

AWS provides 'Security Bulletins' (and the AWS Health Dashboard) to notify customers about significant security and privacy events.
</details>

## Question #91

What does it mean if a user deploys a hybrid cloud architecture on AWS?

- **A.** All resources run using on-premises infrastructure.
- **B.** Some resources run on-premises and some run in a colocation center.
- **C.** All resources run in the AWS Cloud.
- **D.** Some resources run on-premises and some run in the AWS Cloud.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

A hybrid architecture connects on-premises infrastructure with cloud resources, so parts of a workload run in each. Running everything in AWS is a cloud deployment, and running everything on premises is a private deployment. Combining on-premises systems with a colocation center involves no cloud resources.
</details>

## Question #92

Which AWS managed service is used to host databases?

- **A.** AWS Batch.
- **B.** AWS Artifact.
- **C.** AWS Data Pipeline.
- **D.** Amazon RDS.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Amazon RDS hosts relational databases and handles tasks such as provisioning, patching and backups. AWS Batch runs batch computing jobs, AWS Artifact provides compliance documents, and AWS Data Pipeline moves and transforms data between services, so none of them hosts a database.
</details>

## Question #93

What is the AWS service that provides a virtual network dedicated to your AWS account?

- **A.** AWS VPN.
- **B.** AWS Subnets.
- **C.** AWS Dedicated Hosts.
- **D.** Amazon VPC.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Amazon VPC (Virtual Private Cloud) lets you provision a logically isolated section of the AWS Cloud where you can launch AWS resources in a virtual network that you define. It gives you control over your virtual networking environment.
</details>

## Question #94

Which of the following AWS services helps plan a migration to the AWS Cloud by collecting usage and configuration data about on-premises servers?

- **A.** AWS Snowball Migration Service.
- **B.** AWS Application Discovery Service.
- **C.** AWS DMS.
- **D.** AWS Migration Hub.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

AWS Application Discovery Service collects server utilization, configuration and dependency data from on-premises data centers to help plan a migration. Migration Hub tracks migrations in one place, and AWS DMS migrates databases. The service is closed to new customers, and AWS recommends AWS Transform instead.
</details>

## Question #95

Which AWS Cloud best practice uses the elasticity and agility of cloud computing?

- **A.** Provision capacity based on past usage and theoretical peaks
- **B.** Dynamically and predictively scale to meet usage demands
- **C.** Build the application and infrastructure in a data center that grants physical access
- **D.** Break apart the application into loosely coupled components

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Scaling dynamically with current demand and predictively with forecasts uses the cloud's ability to add and remove resources quickly. Provisioning for theoretical peaks is the traditional approach and leaves capacity idle. Loose coupling is also good design, but it limits the impact of failures rather than matching capacity to demand.
</details>

## Question #96

A company is planning to migrate a database with high read/write activity to AWS. What is the best storage option to use?

- **A.** AWS Storage Gateway.
- **B.** Amazon S3.
- **C.** Amazon EBS.
- **D.** Amazon Glacier.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Amazon EBS (provisioned IOPS volumes) allows low-latency, high-throughput block storage suitable for high-performance database workloads. S3 is object storage (higher latency), Glacier is for archive.
</details>

## Question #97

What is the value of using third-party software from AWS Marketplace instead of installing third-party software on Amazon EC2? (Choose two.)

- **A.** Users pay for software by the hour or month depending on licensing.
- **B.** AWS Marketplace enables the user to launch applications with 1-Click.
- **C.** AWS Marketplace data encryption is managed by a third-party vendor.
- **D.** AWS Marketplace eliminates the need to upgrade to newer software versions.
- **E.** Users can deploy third-party software without testing.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, B

AWS Marketplace offers flexible licensing, including hourly and monthly pricing, and its 1-Click option launches supported products without a manual installation. Customers still need to test the software and keep its version up to date, and buying through AWS Marketplace does not hand data encryption to a third-party vendor.
</details>

## Question #98

Which AWS storage service is designed to transfer petabytes of data in and out of the cloud?

- **A.** AWS Storage Gateway
- **B.** Amazon S3 Glacier Deep Archive
- **C.** Amazon Lightsail
- **D.** AWS Snowball

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

AWS Snowball uses physical devices to move terabytes to petabytes of data in and out of AWS without relying on network bandwidth. Storage Gateway connects on-premises applications to cloud storage, Glacier Deep Archive is an archive storage class, and Lightsail provides virtual servers.
</details>

## Question #99

Which of the following services provide auditing for compliance and vulnerabilities? (Choose TWO)

- **A.** AWS Config.
- **B.** Amazon Redshift.
- **C.** Amazon MQ.
- **D.** AWS Trusted Advisor.
- **E.** Amazon Cognito.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, D

AWS Config records configuration changes and evaluates resources against compliance rules. AWS Trusted Advisor checks the account against AWS best practices and flags security gaps such as open security groups. The other options are a data warehouse, a message broker and a user sign-in service.
</details>

## Question #100

According to best practices, which of the below options is best suited for processing a large number of binary files?

- **A.** Vertically scaling EC2 instances.
- **B.** Running RDS instances in parallel.
- **C.** Vertically scaling RDS instances.
- **D.** Running EC2 instances in parallel.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

For processing a large number of items (binary files), 'Running EC2 instances in parallel' (Horizontal Scaling) allows you to distribute the workload and complete it faster/efficiently.
</details>

## Question #101

What does the term “Economies of scale” mean?

- **A.** It means that you save more when you consume more.
- **B.** It means as more time passes using AWS, you pay more for its services.
- **C.** It means that AWS will continuously lower costs as it grows.
- **D.** It means that you have the ability to pay as you go.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

'Economies of scale' in the context of AWS means that 'AWS will continuously lower costs as it grows'. Because AWS operates at a massive scale, they can achieve lower variable costs and pass those savings to customers.
</details>

## Question #102

A customer is planning to migrate their Microsoft SQL Server databases to AWS. Which AWS Services can the customer use to run their Microsoft SQL Server database on AWS? (Choose TWO)

- **A.** AWS Fargate.
- **B.** Amazon Elastic Compute Cloud.
- **C.** Amazon RDS.
- **D.** AWS Database Migration service (DMS).
- **E.** AWS Lambda.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B, C

To run MS SQL Server: You can use 'Amazon RDS' (Managed SQL Server) or 'Amazon Elastic Compute Cloud' (EC2) with SQL Server installed (Self-managed).
</details>

## Question #103

When a company provisions web servers in multiple AWS Regions, what is being increased?

- **A.** Coupling
- **B.** Availability
- **C.** Security
- **D.** Durability

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Web servers in several Regions keep the application available even if one whole Region has a problem, provided that traffic can be sent to the others. Durability is about not losing stored data, coupling describes dependencies between components, and extra Regions do not by themselves improve security.
</details>

## Question #104

Which design principle should be considered when architecting in the AWS Cloud?

- **A.** Think of servers as non-disposable resources
- **B.** Use synchronous integration of services
- **C.** Design loosely coupled components
- **D.** Implement the most permissive rules for security groups

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Loosely coupled components keep a failure or change in one component from cascading to others. Servers should be treated as disposable resources, asynchronous integration is preferred over synchronous, and security groups should allow only the traffic that is needed.
</details>

## Question #105

A financial services company decides to migrate one of its applications to AWS. The application deals with sensitive data, such as credit card information, and must run on a PCI-compliant environment. Which of the following is the company’s responsibility when building a PCI-compliant environment in AWS? (Choose TWO)

- **A.** Start the migration process immediately as all AWS services are PCI compliant.
- **B.** Ensure that AWS services are configured properly to meet all PCI DSS standards.
- **C.** Restrict any access to cardholder data and create a policy that addresses information security for all personnel.
- **D.** Configure the underlying infrastructure of AWS services to meet all PCI DSS requirements.
- **E.** Ensure that all PCI DSS physical security requirements are met.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B, C

The company must configure the AWS services it uses to meet PCI DSS, restrict access to cardholder data and maintain a security policy for its personnel. AWS is responsible for the underlying infrastructure and physical security. Using compliant services does not make the company's own application compliant.
</details>

## Question #106

What factors determine how you are charged when using AWS Lambda? (Choose TWO)

- **A.** Storage consumed.
- **B.** Number of requests to your functions.
- **C.** Number of volumes.
- **D.** Placement groups.
- **E.** Compute time consumed.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B, E

AWS Lambda pricing is based on 'Number of requests' and 'Compute time consumed' (duration * memory allocated).
</details>

## Question #107

Which of the following AWS services can be used to serve large amounts of online video content with the lowest possible latency? (Select TWO.)

- **A.** AWS Storage Gateway
- **B.** Amazon S3
- **C.** Amazon Elastic File System (EFS)
- **D.** Amazon Glacier
- **E.** Amazon CloudFront

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B, E

Serve large video/low latency: 'Amazon S3' (Storage) and 'Amazon CloudFront' (Delivery).
</details>

## Question #108

Which database service should you use if your application and data schema require "joins" or complex transactions?

- **A.** Amazon RDS.
- **B.** AWS Outposts.
- **C.** Amazon DocumentDB.
- **D.** Amazon DynamoDB.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

For 'joins' and 'complex transactions' (SQL features), a Relational Database like 'Amazon RDS' is the correct choice. DynamoDB is NoSQL (no joins).
</details>

## Question #109

What is Amazon CloudWatch?

- **A.** A code repository with customizable build and team commit features.
- **B.** A metrics repository with customizable notification thresholds and channels.
- **C.** A security configuration repository with threat analytics.
- **D.** A rule repository of a web application firewall with automated vulnerability prevention features.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

CloudWatch collects metrics from AWS resources and applications, and alarms on those metrics can notify you, for example through Amazon SNS, when a threshold you choose is crossed. It is not a code repository, threat analytics is provided by services such as Amazon GuardDuty, and web application firewall rules belong to AWS WAF.
</details>

## Question #110

An application designed to span multiple Availability Zones is described as:

- **A.** being highly available
- **B.** having global reach
- **C.** using an economy of scale
- **D.** having elasticity

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Availability Zones are isolated from each other, so an application running in several of them can keep serving users if one zone fails. That is high availability. Elasticity means adjusting capacity to demand, and global reach requires multiple Regions or edge locations, not several zones in one Region.
</details>

## Question #111

Which service should a customer use to consolidate and centrally manage multiple AWS accounts?

- **A.** AWS IAM.
- **B.** AWS Organizations.
- **C.** AWS Schema Conversion Tool.
- **D.** AWS Config.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

AWS Organizations groups multiple accounts under one management account, with consolidated billing and central policies such as service control policies. IAM controls access within an individual account, and AWS Config records and evaluates resource configurations rather than managing the accounts themselves.
</details>

## Question #112

A company is building an application that needs to deliver images and videos globally with minimal latency. Which approach can the company use to accomplish this in a cost effective manner?

- **A.** Deliver the content through Amazon CloudFront.
- **B.** Store the content on Amazon S3 and enable S3 cross-region replication.
- **C.** Implement a VPN across multiple AWS Regions.
- **D.** Deliver the content through AWS PrivateLink.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

CloudFront caches images and videos at edge locations close to viewers, which lowers latency and reduces repeated requests to the origin. S3 Cross-Region Replication stores and bills for full copies in each destination Region and does not by itself route users to the nearest copy. VPNs and PrivateLink provide private connectivity, not content delivery.
</details>

## Question #113

A solution that is able to support growth in users, traffic, or data size with no drop in performance aligns with which cloud architecture principle?

- **A.** Think parallel.
- **B.** Implement elasticity.
- **C.** Decouple your components.
- **D.** Design for failure.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

An elastic architecture adds resources as users, traffic or data grow and removes them when demand falls, so performance holds steady. Decoupling limits how a failure or change in one component affects others, and designing for failure is about recovery. Neither one adds capacity by itself.
</details>

## Question #114

Which AWS services provide a way to extend an on-premises architecture to the AWS Cloud? (Select TWO)

- **A.** Amazon EBS.
- **B.** AWS Direct Connect.
- **C.** Amazon CloudFront.
- **D.** AWS Storage Gateway.
- **E.** Amazon Connect.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B, D

Extend on-prem: 'AWS Direct Connect' (Dedicated link) and 'AWS Storage Gateway' (Hybrid storage).
</details>

## Question #115

AWS Budgets can be used to:

- **A.** prevent a given user from creating a resource
- **B.** send an alert when the utilization of Reserved Instances drops below a certain percentage
- **C.** set resource limits in AWS accounts to prevent overspending
- **D.** split an AWS bill across multiple forms of payment

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

AWS Budgets can track Reserved Instance utilization and send an alert when it falls below the threshold you set. It does not set resource limits or split a bill across payment methods, and a budget by itself does not stop a user from creating resources.
</details>

## Question #116

Both AWS and traditional IT distributors provide a wide range of virtual servers to meet their customers’ requirements. What is the name of these virtual servers in AWS?

- **A.** Amazon EBS Snapshots.
- **B.** Amazon VPC.
- **C.** AWS Managed Servers.
- **D.** Amazon EC2 Instances.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Amazon EC2 provides virtual servers, which AWS calls instances, in many combinations of CPU, memory, storage and networking. EBS snapshots are backups of storage volumes, and Amazon VPC is the isolated virtual network in which instances run.
</details>

## Question #117

Who is responsible for scaling a DynamoDB database in the AWS Shared Responsibility Model?

- **A.** Your security team.
- **B.** Your development team.
- **C.** AWS.
- **D.** Your internal DevOps team.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

AWS is responsible for scaling DynamoDB (it is a fully managed service).
</details>

## Question #118

A company is introducing a new product to their customers, and is expecting a surge in traffic to their web application. As part of their Enterprise Support plan, which of the following provides the company with architectural and scaling guidance?

- **A.** AWS Knowledge Center.
- **B.** AWS Health Dashboard.
- **C.** AWS Countdown (formerly Infrastructure Event Management).
- **D.** AWS Support Concierge Service.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

AWS Countdown, formerly Infrastructure Event Management, is included with Enterprise Support and provides specialized support, such as architectural and scaling guidance, for planned events like product launches. The Health Dashboard reports service events, and the concierge service handles billing and account questions.
</details>

## Question #119

During a compliance review, one of the auditors requires a copy of the AWS SOC 2 report. Which service should be used to submit this request?

- **A.** AWS Personal Health Dashboard
- **B.** AWS Trusted Advisor
- **C.** AWS Artifact
- **D.** Amazon S3

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

AWS Artifact is the self-service portal for AWS compliance documents, including SOC and PCI reports, so the SOC 2 report can be downloaded there on demand. Trusted Advisor checks your own account against best practices and does not supply auditor reports about AWS.
</details>

## Question #120

A global company with a large number of AWS accounts is seeking a way in which they can centrally manage billing and security policies across all accounts. Which AWS Service will assist them in meeting these goals?

- **A.** AWS Organizations.
- **B.** AWS Trusted Advisor.
- **C.** IAM User Groups.
- **D.** AWS Config.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

AWS Organizations helps you centrally manage and govern your environment as you grow and scale your AWS resources. It allows for consolidated billing and Service Control Policies (SCPs) to centrally manage security policies across accounts.
</details>

## Question #121

Which AWS offering enables customers to find, buy, and immediately start using software solutions in their AWS environment?

- **A.** AWS Config
- **B.** AWS OpsWorks
- **C.** AWS SDK
- **D.** AWS Marketplace

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

AWS Marketplace is a digital catalog of third-party software, data and services that customers can find, buy and deploy in their AWS environment, with charges appearing on the AWS bill. The AWS SDKs are libraries for calling AWS from code, and AWS Config tracks resource configurations; neither sells software.
</details>

## Question #122

A company wants to set up a highly available workload in AWS with a disaster recovery plan that will allow the company to recover in case of a regional service interruption. Which configuration will meet these requirements? (Choose two.)

- **A.** Run on two Availability Zones in one AWS Region, using the additional Availability Zones in the AWS Region for the disaster recovery site.
- **B.** Run on two Availability Zones in one AWS Region, using another AWS Region for the disaster recovery site.
- **C.** Run on two Availability Zones in one AWS Region, using a local AWS Region for the disaster recovery site.
- **D.** Run across two AWS Regions, using a third AWS Region for the disaster recovery site.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B, D

Recovering from a regional interruption requires a disaster recovery site in a different Region. Two Availability Zones with a second Region for recovery, and two Regions with a third Region for recovery, both provide this along with high availability. Keeping the recovery site in the same Region would not survive a regional interruption.
</details>

## Question #123

A company has multiple AWS accounts and wants to simplify and consolidate its billing process. Which AWS service will achieve this?

- **A.** AWS Cost and Usage Reports
- **B.** AWS Organizations
- **C.** AWS Cost Explorer
- **D.** AWS Budgets

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

The consolidated billing feature of AWS Organizations combines the charges of all member accounts into one bill paid by the management account. Cost Explorer, AWS Budgets and Cost and Usage Reports analyze or track spending, but they do not merge the billing of separate accounts.
</details>

## Question #124

Which tasks are the customer's responsibility in the AWS shared responsibility model? (Choose two.)

- **A.** Infrastructure facilities access management
- **B.** Cloud infrastructure hardware lifecycle management
- **C.** Configuration management of user's applications
- **D.** Networking infrastructure protection
- **E.** Security groups configuration

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C, E

Customers are responsible for security in the cloud, which includes configuring their own applications and the security group rules that control traffic to their instances. Facility access, the hardware lifecycle and protection of the underlying network infrastructure are security of the cloud, which AWS handles.
</details>

## Question #125

A company wants to build its new application workloads in the AWS Cloud instead of using on-premises resources. What expense can be reduced using the AWS Cloud?

- **A.** The cost of writing custom-built Java or Node .js code
- **B.** Penetration testing for security
- **C.** hardware required to support new applications
- **D.** Writing specific test cases for third-party applications.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

On AWS, applications run on hardware that AWS owns and maintains, so the company does not have to buy servers and storage for new workloads. Writing custom code, developing test cases and testing application security remain the company's own work wherever the application runs.
</details>

## Question #126

A media company has an application that requires the transfer of large data sets to and from AWS every day. This data is business critical and should be transferred over a consistent connection. Which AWS service should the company use?

- **A.** AWS Direct Connect.
- **B.** Amazon Comprehend.
- **C.** AWS Snowmobile.
- **D.** AWS VPN.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

AWS Direct Connect provides a dedicated, consistent network connection from your premises to AWS, bypassing the public internet.
</details>

## Question #127

Which of the following aspects of security are managed by AWS? (Choose TWO)

- **A.** Encryption of EBS volumes.
- **B.** VPC security.
- **C.** Access permissions.
- **D.** Hardware patching.
- **E.** Securing global physical infrastructure.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D, E

AWS manages the 'Security of the Cloud', which includes securing the global physical infrastructure (regions, availability zones, edge locations) and hardware patching (maintenance of the physical servers and host OS/hypervisor).
</details>

## Question #128

Why is it beneficial to use Elastic Load Balancers with applications?

- **A.** They allow for the conversion from Application Load Balancers to Classic Load Balancers.
- **B.** They are capable of handling constant changes in network traffic patterns.
- **C.** They automatically adjust the number of Amazon EC2 instances.
- **D.** They are provided at no charge to users.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Elastic Load Balancing distributes incoming traffic across healthy targets and scales itself to handle changing traffic patterns. Changing the number of instances is the job of Amazon EC2 Auto Scaling, and load balancers are not free of charge.
</details>

## Question #129

Which AWS services can be used to gather information about AWS account activity? (Select TWO)

- **A.** Amazon CloudFront.
- **B.** AWS Cloud9.
- **C.** AWS CloudTrail.
- **D.** AWS CloudHSM.
- **E.** Amazon CloudWatch.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C, E

Gather account activity: 'AWS CloudTrail' (API history) and 'Amazon CloudWatch' (Operational metrics/logs).
</details>

## Question #130

Which of the following security measures protect access to an AWS account? (Select TWO)

- **A.** Enable AWS CloudTrail.
- **B.** Grant least privilege access to IAM users.
- **C.** Create one IAM user and share with many developers and users.
- **D.** Enable Amazon CloudFront.
- **E.** Activate multi-factor authentication (MFA) for privileged users.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B, E

Least privilege limits what any one identity can do if it is misused, and MFA means a stolen password alone is not enough to sign in as a privileged user. CloudTrail records activity but does not block access, and sharing one IAM user among many people removes accountability.
</details>

## Question #131

Which scenarios represent the concept of elasticity on AWS? (Choose two.)

- **A.** Scaling the number of Amazon EC2 instances based on traffic.
- **B.** Resizing Amazon RDS instances as business needs change.
- **C.** Automatically directing traffic to less-utilized Amazon EC2 instances.
- **D.** Using AWS compliance documents to accelerate the compliance process.
- **E.** Having the ability to create and govern environments using code.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, B

Elasticity means matching resources to demand. Adding or removing EC2 instances does this horizontally, and resizing an RDS instance does it vertically. Directing traffic to less-utilized instances is load balancing, and governing environments with code is infrastructure as code.
</details>

## Question #132

AWS provides disaster recovery capability by allowing customers to deploy infrastructure into multiple [...].

- **A.** Regions.
- **B.** Transportation devices.
- **C.** Support plans.
- **D.** Edge locations.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Disaster recovery utilizes multiple 'Regions' to protect against widespread geographical outages.
</details>

## Question #133

What is an AWS Identity and Access Management (IAM) role?

- **A.** A user associated with an AWS resource
- **B.** A group associated with an AWS resource
- **C.** An entity that defines a set of permissions for use with an AWS resource
- **D.** An authentication credential associated with a multi-factor authentication (MFA) token

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

IAM Role: 'An entity that defines a set of permissions for use with an AWS resource' (Assumed by users/services).
</details>

## Question #134

Which of the following will affect how much you are charged for storing objects in S3? (Choose TWO)

- **A.** Using default encryption for any number of S3 buckets.
- **B.** The number of EBS volumes attached to your instances.
- **C.** The storage class used for the objects stored.
- **D.** Creating and deleting S3 buckets.
- **E.** The total size in gigabytes of all objects stored.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C, E

S3 storage is billed by the amount of data stored, and the rate depends on the storage class, such as S3 Standard or S3 Glacier Deep Archive. Default encryption with S3 managed keys adds no charge, and EBS volumes are billed separately from S3.
</details>

## Question #135

Which AWS service provides the ability to detect inadvertent data leaks of personally identifiable information (PII) and user credential data?

- **A.** Amazon GuardDuty
- **B.** Amazon Inspector
- **C.** Amazon Macie
- **D.** AWS Shield

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Amazon Macie uses machine learning and pattern matching to find sensitive data in Amazon S3, including personally identifiable information and credentials such as private keys. GuardDuty detects threats from suspicious activity, and Inspector looks for software vulnerabilities and unintended network exposure.
</details>

## Question #136

The AWS Trusted Advisor checks include recommendations regarding which of the following? (Choose two.)

- **A.** Information on Amazon S3 bucket permissions
- **B.** AWS service outages
- **C.** Multi-factor authentication enabled on the AWS account root user
- **D.** Available software patches
- **E.** Number of users in the account

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, C

Trusted Advisor security checks flag S3 buckets with open access permissions and a root user without MFA. Service outages are reported by the AWS Health Dashboard, and available software patches are handled by tools such as AWS Systems Manager Patch Manager.
</details>

## Question #137

A company needs to host a database in Amazon RDS for at least three years. Which of the following options would be the most cost-effective solution?

- **A.** Reserved Instances - No Upfront.
- **B.** Reserved Instances - Partial Upfront.
- **C.** On-Demand instances.
- **D.** Spot Instances.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Reserved DB instances cost less than On-Demand Instances for steady, long-term use. The No Upfront option is only available for a one-year term, so Partial Upfront with a three-year term gives the larger discount here. Spot Instances are an EC2 option and do not apply to Amazon RDS.
</details>

## Question #138

An organization needs to build a financial application that requires support for ACID transactions. Which AWS database service is most appropriate in this case?

- **A.** RedShift.
- **B.** RDS.
- **C.** CloudHSM.
- **D.** DMS.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Amazon RDS (Relational Database Service) supports ACID (Atomicity, Consistency, Isolation, Durability) transactions, which are essential for financial applications.
</details>

## Question #139

A company is hosting a web application in a Docker container on Amazon EC2. AWS is responsible for which of the following tasks?

- **A.** Scaling the web application and services developed with Docker
- **B.** Provisioning or scheduling containers to run on clusters and maintain their availability
- **C.** Performing hardware maintenance in the AWS facilities that run the AWS Cloud
- **D.** Managing the guest operating system, including updates and security patches

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

AWS maintains the physical servers and facilities that run the AWS Cloud. With Docker on EC2, the customer controls the instances, so patching the guest operating system, scheduling the containers and scaling the application are all customer tasks.
</details>

## Question #140

What does the "Principle of Least Privilege" refer to?

- **A.** You should grant your users only the permissions they need when they need them and nothing more.
- **B.** All IAM users should have at least the necessary permissions to access the core AWS services.
- **C.** All trusted IAM users should have access to any AWS service in the respective AWS account.
- **D.** IAM users should not be granted any permissions; to keep your account safe.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

The Principle of Least Privilege is a security best practice that states you should grant users only the permissions they need to perform their specific job tasks, and nothing more. This minimizes the potential impact if credentials are compromised.
</details>

## Question #141

Which of the following AWS services are serverless? (Choose two.)

- **A.** AWS Lambda
- **B.** Amazon OpenSearch Service provisioned domains
- **C.** AWS Elastic Beanstalk
- **D.** Amazon DynamoDB
- **E.** Amazon Redshift provisioned clusters

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, D

AWS Lambda and Amazon DynamoDB have no servers to provision or manage. Provisioned OpenSearch Service domains and Redshift clusters require choosing nodes, and Elastic Beanstalk runs EC2 instances in your account.
</details>

## Question #142

A company wants to allow full access to an Amazon S3 bucket for a particular user. Which element in the S3 bucket policy holds the user details that describe who needs access to the S3 bucket?

- **A.** Principal
- **B.** Action
- **C.** Resource
- **D.** Statement

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

The Principal element of a bucket policy names the user, account, role or service that is allowed or denied access. Action lists the operations covered, Resource identifies the bucket or objects, and Statement is the container that holds these elements.
</details>

## Question #143

Which of the following is an AWS Cloud architecture design principle?

- **A.** Implement single points of failure.
- **B.** Implement loose coupling.
- **C.** Implement monolithic design.
- **D.** Implement vertical scaling.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Loose coupling reduces dependencies between components, for example by placing a queue between them, so a failure or change in one does not cascade to the others. A monolithic design and single points of failure do the opposite, and vertical scaling is limited by the largest available instance size.
</details>

## Question #144

Which AWS Cloud design principles can help increase reliability? (Choose two.)

- **A.** Using monolithic architecture
- **B.** Measuring overall efficiency
- **C.** Testing recovery procedures
- **D.** Adopting a consumption model
- **E.** Automatically recovering from failure

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C, E

Testing recovery procedures shows whether the workload can really be restored, and automatic recovery fixes failures without waiting for a person. Both are design principles of the Reliability pillar. Measuring overall efficiency and adopting a consumption model belong to the Cost Optimization pillar.
</details>

## Question #145

Which of the following AWS services can be used to run a self-managed database?

- **A.** Amazon Route 53
- **B.** AWS X-Ray
- **C.** AWS Snowmobile
- **D.** Amazon Elastic Compute Cloud (Amazon EC2)

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

An EC2 instance gives you control of the operating system, so you can install and run any database engine yourself, while also taking on patching, backups and scaling. Route 53 is a DNS service and X-Ray traces application requests, so neither can host a database.
</details>

## Question #146

Which AWS Cloud service can send alerts to customers if custom spending thresholds are exceeded?

- **A.** AWS Budgets
- **B.** AWS Cost Explorer
- **C.** AWS Cost Allocation Tags
- **D.** AWS Organizations

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

With AWS Budgets you set a custom cost or usage threshold and receive an alert by email or Amazon SNS when actual or forecasted spending exceeds it. Cost Explorer is for viewing and analyzing spending, and cost allocation tags only label resources so that costs can be grouped.
</details>

## Question #147

A user is running an application on AWS and notices that one or more AWS-owned IP addresses is involved in a distributed denial-of-service (DDoS) attack. Who should the user contact FIRST about this situation?

- **A.** AWS Premium Support
- **B.** AWS Technical Account Manager
- **C.** AWS Solutions Architect
- **D.** AWS Trust & Safety team (formerly the AWS Abuse team)

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Abuse that comes from AWS-owned IP addresses, including DDoS traffic, should be reported to the AWS Trust & Safety team through the abuse form. Support staff, account managers and solutions architects do not investigate abuse reports.
</details>

## Question #148

Compared with costs in traditional and virtualized data centers, AWS has:

- **A.** Greater variable costs and greater upfront costs.
- **B.** Fixed usage costs and lower upfront costs.
- **C.** Lower variable costs and greater upfront costs.
- **D.** Lower variable costs and lower upfront costs.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

With AWS there is no need to buy data center hardware in advance, which lowers upfront costs. Usage from many customers gives AWS economies of scale, so variable costs are also lower than most companies could achieve alone. Charges follow actual usage and are not fixed.
</details>

## Question #149

How do customers benefit from Amazon’s massive economies of scale?

- **A.** Periodic price reductions as the result of Amazon’s operational efficiencies.
- **B.** New Amazon EC2 instance types providing the latest hardware.
- **C.** The ability to scale up and down when needed.
- **D.** Increased reliability in the underlying hardware of Amazon EC2 instances.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Because AWS serves a very large number of customers, it can buy and operate infrastructure more efficiently and pass the savings on as lower prices. Scaling up and down is the benefit of elasticity, and new instance types reflect hardware innovation rather than cost savings from scale.
</details>

## Question #150

Which AWS service provides the ability to host a NoSQL database in the AWS Cloud?

- **A.** Amazon Aurora
- **B.** Amazon DynamoDB
- **C.** Amazon RDS
- **D.** Amazon Redshift

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

DynamoDB is a fully managed NoSQL database that supports key-value and document data models. Aurora and Amazon RDS run relational database engines, and Amazon Redshift is a SQL data warehouse for analytics.
</details>

## Question #151

Which AWS service can be used to store and reliably deliver messages across distributed systems?

- **A.** Amazon Simple Queue Service.
- **B.** AWS Storage Gateway.
- **C.** Amazon Simple Email Service.
- **D.** Amazon Simple Storage Service.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Amazon Simple Queue Service (SQS) is a fully managed message queuing service that enables you to decouple and scale microservices, distributed systems, and serverless applications. It reliably delivers messages between components.
</details>

## Question #152

Which service provides object-level storage in AWS?

- **A.** Amazon EBS.
- **B.** Amazon Instance Store.
- **C.** Amazon EFS.
- **D.** Amazon S3.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Amazon S3 (Simple Storage Service) is an object storage service that offers industry-leading scalability, data availability, security, and performance. It stores data as objects within buckets.
</details>

## Question #153

A customer spent a lot of time configuring a newly deployed Amazon EC2 instance. After the workload increases, the customer decides to provision another EC2 instance with an identical configuration. How can the customer achieve this?

- **A.** By creating an AWS Config template from the old instance and launching a new instance from it.
- **B.** By creating an EBS Snapshot of the old instance.
- **C.** By installing Aurora on EC2 and launching a new instance from it.
- **D.** By creating an AMI from the old instance and launching a new instance from it.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

You can create an Amazon Machine Image (AMI) from an existing configured instance. This AMI can then be used to launch new instances with the exact same configuration (OS, software, settings).
</details>

## Question #154

Which disaster recovery scenario offers the lowest probability of down time?

- **A.** Backup and restore.
- **B.** Pilot light.
- **C.** Warm standby.
- **D.** Multi-site active-active.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Lowest probability of downtime: 'Multi-site active-active' (Both running, immediate failover).
</details>

## Question #155

Using AWS Identity and Access Management (IAM) to grant access only to the resources needed to perform a task is a concept known as:

- **A.** restricted access.
- **B.** as-needed access.
- **C.** least privilege access.
- **D.** token access.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Least privilege means granting only the permissions required for a task, which limits the damage if credentials are misused or stolen. The other phrases are not the established name for this security principle, and tokens are a form of credential rather than a rule about how much access to grant.
</details>

## Question #156

A web application is hosted on AWS using an Elastic Load Balancer, multiple Amazon EC2 instances, and Amazon RDS. Which security measures fall under the responsibility of AWS? (Choose two.)

- **A.** Running a virus scan on EC2 instances
- **B.** Protecting against IP spoofing and packet sniffing
- **C.** Installing the latest security patches on the RDS instance
- **D.** Encrypting communication between the EC2 instances and the Elastic Load Balancer
- **E.** Configuring a security group and a network access control list (NACL) for EC2

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B, C

AWS protects its network infrastructure against threats such as IP spoofing and packet sniffing, and because RDS is a managed service, AWS also patches its database instances. Scanning EC2 instances for viruses, encrypting traffic to them and configuring security groups and network ACLs are up to the customer.
</details>

## Question #157

A customer runs an On-Demand Amazon Linux EC2 instance for 3 hours, 5 minutes, and 6 seconds. For how much time will the customer be billed?

- **A.** 3 hours, 5 minutes
- **B.** 3 hours, 5 minutes, and 6 seconds
- **C.** 3 hours, 6 minutes
- **D.** 4 hours

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Billing Linux EC2: '3 hours, 5 minutes, and 6 seconds' (Per-second billing).
</details>

## Question #158

Which AWS tools automatically forecast future AWS costs?

- **A.** AWS Support Center
- **B.** AWS Total Cost of Ownership (TCO) Calculator
- **C.** AWS Simple Monthly Calculator
- **D.** Cost Explorer

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Cost Explorer uses past usage to forecast future AWS costs and shows the forecast alongside historical spending. Calculators only estimate costs from the configuration you enter, and AWS Support Center is where you open and manage support cases.
</details>

## Question #159

According to the AWS Shared responsibility model, which of the following are the responsibility of the customer? (Choose TWO)

- **A.** Managing environmental events of AWS data centers.
- **B.** Protecting the confidentiality of data in transit in Amazon S3.
- **C.** Controlling physical access to AWS Regions.
- **D.** Ensuring that the underlying EC2 host is configured properly.
- **E.** Patching applications installed on Amazon EC2.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B, E

Under the Shared Responsibility Model, the customer is responsible for 'Security in the Cloud'. This includes protecting data in transit (e.g., using SSL/TLS), controlling access to AWS resources (using IAM), and configuring the guest OS/applications (patching). AWS manages the physical security of Regions.
</details>

## Question #160

Which AWS services can host a Microsoft SQL Server database? (Select TWO)

- **A.** Amazon EC2.
- **B.** Amazon Relational Database Service (Amazon RDS).
- **C.** Amazon Aurora.
- **D.** Amazon Redshift.
- **E.** Amazon S3.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, B

SQL Server: 'Amazon EC2' (Self-managed) and 'Amazon RDS' (Managed).
</details>

## Question #161

According to the AWS shared responsibility model, what are the controls that customers fully inherit from AWS? (Choose TWO)

- **A.** Awareness and Training.
- **B.** Communications controls.
- **C.** Data center security controls.
- **D.** Environmental controls.
- **E.** Resource Configuration Management.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C, D

Inherited controls include 'Data center security controls' (Physical security) and 'Environmental controls' (Power, cooling).
</details>

## Question #162

A characteristic of edge locations is that they:

- **A.** Host Amazon EC2 instances closer to users.
- **B.** Help lower latency and improve performance for users.
- **C.** Cache frequently changing data without reaching the origin server.
- **D.** Refresh data changes daily.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Edge locations are placed close to users, and services such as CloudFront use them to serve cached content over a shorter distance, which reduces latency. They do not host EC2 instances, and cached content is refreshed according to its expiration settings rather than on a fixed daily schedule.
</details>

## Question #163

A developer has been hired by a large company and needs AWS credentials. Which are security best practices that should be followed? (Choose two.)

- **A.** Grant the developer access to only the AWS resources needed to perform the job.
- **B.** Share the AWS account root user credentials with the developer.
- **C.** Add the developer to the administrator's group in AWS IAM.
- **D.** Configure a password policy that ensures the developer's password cannot be changed.
- **E.** Ensure the account password policy requires a minimum length.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, E

Giving the developer only the access needed for the job follows least privilege, and a minimum password length makes passwords harder to guess. Root user credentials should never be shared, administrator access is broader than needed, and users should be able to change their own passwords.
</details>

## Question #164

Which service allows a company with multiple AWS accounts to combine its usage to obtain volume discounts?

- **A.** AWS Server Migration Service.
- **B.** AWS Organizations.
- **C.** AWS Budgets.
- **D.** AWS Trusted Advisor.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Consolidated billing in AWS Organizations adds together the usage of all member accounts, so the company can reach volume pricing tiers sooner than each account would alone. AWS Budgets only tracks spending and sends alerts, and Trusted Advisor recommends improvements without combining usage.
</details>

## Question #165

Which of the following can a customer use to enable single sign-on (SSO) to the AWS Console?

- **A.** Amazon Connect
- **B.** AWS IAM Identity Center
- **C.** Amazon Pinpoint
- **D.** Amazon Rekognition

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

AWS IAM Identity Center gives workforce users single sign-on to AWS accounts and applications, using its own directory, Active Directory or an external identity provider. Amazon Connect is a contact center service, and Amazon Rekognition analyzes images and video.
</details>

## Question #166

A company wants to monitor the CPU usage of its Amazon EC2 resources. Which AWS service should the company use?

- **A.** AWS CloudTrail
- **B.** Amazon CloudWatch
- **C.** AWS Cost and Usage report
- **D.** Amazon Simple Notification Service (Amazon SNS)

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

EC2 sends metrics such as CPUUtilization to Amazon CloudWatch, where you can graph them and set alarms. CloudTrail records API activity rather than performance, and Amazon SNS can deliver an alarm notification but does not collect metrics.
</details>

## Question #167

Amazon EC2 instances are conceptually very similar to traditional servers. However, using Amazon EC2 server instances in the same manner as traditional hardware server instances is only a starting point. What are the main benefits of using the AWS EC2 instances instead of traditional servers? (Choose TWO)

- **A.** Improves Fault-Tolerance.
- **B.** Provides your business with a seamless remote accessibility.
- **C.** Prevents unauthorized users from getting into your network.
- **D.** Provides automatic data backups.
- **E.** Can be scaled manually in a shorter period of time.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, E

Benefits of EC2 include 'Improves Fault-Tolerance' (via architecture features like AZs) and 'Can be scaled manually in a shorter period of time' (elasticity/agility) compared to racking physical servers.
</details>

## Question #168

Which of the following security-related services does AWS offer? (Select TWO)

- **A.** Multi-factor authentication physical tokens.
- **B.** AWS Trusted Advisor security checks.
- **C.** Data encryption.
- **D.** Automatic certification of customer applications for regulatory compliance.
- **E.** Amazon S3 copyrighted content detection.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B, C

AWS offers security checks in Trusted Advisor and data encryption, for example with AWS KMS. Physical MFA tokens are made by third parties, customers remain responsible for the compliance of their own applications, and Amazon S3 does not detect copyrighted content.
</details>

## Question #169

A company is developing a new application using a microservices framework. The new application is having performance and latency issues. Which AWS Service should be used to troubleshoot these issues?

- **A.** AWS CodePipeline.
- **B.** AWS X-Ray.
- **C.** Amazon Inspector.
- **D.** AWS CloudTrail.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

AWS X-Ray helps developers analyze and debug production, distributed applications, such as those built using a microservices architecture. It is designed effectively to pinpoint performance bottlenecks and latency issues.
</details>

## Question #170

How does AWS charge for AWS Lambda usage once the free tier has been exceeded? (Choose two.)

- **A.** By the time it takes for the Lambda function to execute.
- **B.** By the number of versions of a specific Lambda function.
- **C.** By the number of requests made for a given Lambda function.
- **D.** By the programming language that is used for the Lambda function.
- **E.** By the total number of Lambda functions in an AWS account.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, C

Lambda charges for the number of requests and for execution duration, which is weighted by the amount of memory configured for the function. The number of functions or versions you create and the programming language you choose are not billing dimensions for requests and duration.
</details>

## Question #171

What helps a company provide a lower latency experience to its users globally?

- **A.** Using an AWS Region that is central to all users
- **B.** Using a second Availability Zone in the AWS Region that is using used
- **C.** Enabling caching in the AWS Region that is being used
- **D.** Using edge locations to put content closer to all users

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Edge locations let services such as CloudFront serve content from a point near each user, wherever that user is. A single central Region still leaves many users far away, and adding an Availability Zone or a cache within the same Region does not shorten that distance.
</details>

## Question #172

A cloud practitioner has a data analysis workload that is infrequently executed and can be interrupted without harm. To optimize for cost, which Amazon EC2 purchasing option should be used?

- **A.** On-Demand Instances
- **B.** Reserved Instances
- **C.** Spot Instances
- **D.** Dedicated Hosts

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Spot Instances use spare EC2 capacity at a steep discount, and AWS can reclaim them with a short notice, which suits work that can be interrupted without harm. Reserved Instances pay off with steady long-term use, and On-Demand Instances cost more for the same job.
</details>

## Question #173

What are the advantages of the AWS Cloud? (Choose two.)

- **A.** Fixed rate monthly cost
- **B.** No need to guess capacity requirements
- **C.** Increased speed to market
- **D.** Increased upfront capital expenditure
- **E.** Physical access to cloud data centers

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B, C

Advantages: 'No need to guess capacity requirements' (Elasticity) and 'Increased speed to market' (Agility).
</details>

## Question #174

A company wants to connect to AWS over a private, low-latency connection from its remote office. What is the recommended method to meet these requirements?

- **A.** Create a VPN tunnel
- **B.** Connect across the public internet
- **C.** Use VPC peering to create a connection.
- **D.** Use AWS Direct Connect.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Direct Connect provides a dedicated private connection between the remote office and AWS, with more consistent latency than internet-based links. A VPN tunnel encrypts traffic but usually travels over the public internet, and VPC peering connects VPCs to each other rather than to an office.
</details>

## Question #175

Under the AWS shared responsibility model, the security and patching of the guest operating system is the responsibility of:

- **A.** AWS Support
- **B.** the customer
- **C.** AWS Systems Manager
- **D.** AWS Config

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Security/Patching Guest OS: 'the customer' (Context: EC2/IaaS).
</details>

## Question #176

Which of the following AWS services is designed with native Multi-AZ fault tolerance in mind? (Choose TWO)

- **A.** Amazon Redshift.
- **B.** AWS Snowball.
- **C.** Amazon Simple Storage Service.
- **D.** Amazon EBS.
- **E.** Amazon DynamoDB.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C, E

Amazon S3 and Amazon DynamoDB are designed with native Multi-AZ fault tolerance. Amazon S3 stores data across at least three Availability Zones, except in its One Zone storage classes. DynamoDB also replicates data across three Availability Zones automatically.
</details>

## Question #177

What is a benefit of consolidated billing for AWS accounts?

- **A.** Access to AWS Personal Health Dashboard
- **B.** Combined usage volume discounts
- **C.** Improved account security
- **D.** Centralized AWS IAM

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Consolidated billing treats all accounts in the organization as one for pricing, so their combined usage can reach volume discount tiers. It does not change account security or centralize IAM, and every AWS account can already use the health dashboard without it.
</details>

## Question #178

Which of the following benefits does the AWS Compliance program provide to AWS customers? (Choose two.)

- **A.** It verifies that hosted workloads are automatically compliant with the controls of supported compliance frameworks.
- **B.** AWS is responsible for the maintenance of common compliance framework documentation.
- **C.** It assures customers that AWS is maintaining physical security and data protection.
- **D.** It ensures the use of compliance frameworks that are being used by other cloud providers.
- **E.** It will adopt new compliance frameworks as they become relevant to customer workloads.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B, C

AWS maintains its own certifications, audit reports and mappings to common compliance frameworks, and independent auditors verify the physical security and data protection controls that AWS operates. Running on AWS does not make a workload compliant automatically, because customers remain responsible for what they build. AWS chooses which programs it joins and does not promise to adopt every framework a customer's workload needs.
</details>

## Question #179

Which AWS Service is used to manage user permissions?

- **A.** Security Groups.
- **B.** Amazon ECS.
- **C.** AWS IAM.
- **D.** AWS Support.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

AWS Identity and Access Management (IAM) is the service used to manage access to AWS services and resources securely. You use it to create users, groups, and roles, and manage their permissions.
</details>

## Question #180

Which of the following services is used when encrypting EBS volumes?

- **A.** AWS WAF.
- **B.** AWS KMS.
- **C.** Amazon Macie.
- **D.** Amazon GuardDuty.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

AWS KMS (Key Management Service) is used to create and manage the keys used for EBS encryption.
</details>

## Question #181

Which of the following activities supports the Operational Excellence pillar of the AWS Well-Architected Framework?

- **A.** Using AWS Trusted Advisor to find underutilized resources.
- **B.** Using AWS CloudTrail to record user activities.
- **C.** Using AWS CloudFormation to manage infrastructure as code.
- **D.** Deploying an application in multiple Availability Zones.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Operational Excellence involves 'Using AWS CloudFormation to manage infrastructure as code'. This allows for consistent, repeatable, and auditable infrastructure operations.
</details>

## Question #182

When performing a cost analysis that supports physical isolation of a customer workload, which compute hosting model should be accounted for in the Total Cost of Ownership (TCO)?

- **A.** Dedicated Hosts
- **B.** Reserved Instances
- **C.** On-Demand Instances
- **D.** No Upfront Reserved Instances

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Physical isolation requires 'Dedicated Hosts'.
</details>

## Question #183

How can a customer increase security to AWS account logons? (Select TWO)

- **A.** Configure AWS Certificate Manager
- **B.** Enable Multi-Factor Authentication (MFA)
- **C.** Use Amazon Cognito to manage access
- **D.** Configure a strong password policy
- **E.** Enable AWS Organizations

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B, D

MFA requires a second proof of identity in addition to the password, and a strong password policy makes passwords harder to guess. Amazon Cognito manages sign-in for users of your own applications, and AWS Certificate Manager handles TLS certificates, so neither strengthens account sign-in.
</details>

## Question #184

What is the customer's responsibility when using AWS Lambda?

- **A.** Operating system configuration
- **B.** Application management
- **C.** Platform management
- **D.** Code encryption

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

With Lambda, the customer manages the application itself: the function code, its configuration and its permissions. AWS runs the servers, operating system and platform, and it encrypts deployed function code at rest by default.
</details>

## Question #185

Your company requires a response time of less than 15 minutes from support interactions about their business-critical systems that are hosted on AWS if those systems go down. Which AWS Support Plan should this company use?

- **A.** AWS Basic Support.
- **B.** AWS Developer Support.
- **C.** AWS Business Support+.
- **D.** AWS Enterprise Support.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Enterprise Support has a 15-minute target response time for a business-critical system down case. Business Support+ targets 30 minutes for the same severity, and Basic Support does not include technical support cases.
</details>

## Question #186

Which AWS service will provide a way to generate encryption keys that can be used to encrypt data? (Choose two.)

- **A.** Amazon Macie
- **B.** AWS Certificate Manager
- **C.** AWS Key Management Service (AWS KMS)
- **D.** AWS Secrets Manager
- **E.** AWS CloudHSM

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C, E

AWS KMS creates and manages encryption keys and integrates with many AWS services, and CloudHSM lets you generate keys in dedicated hardware security modules that you control. Secrets Manager stores and rotates secrets such as database passwords, and Macie discovers sensitive data.
</details>

## Question #187

What are the advantages of deploying an application with Amazon EC2 instances in multiple Availability Zones? (Choose two.)

- **A.** Preventing a single point of failure
- **B.** Reducing the operational costs of the application
- **C.** Allowing the application to serve cross-region users with low latency
- **D.** Increasing the availability of the application
- **E.** Increasing the load of the application

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, D

If one Availability Zone fails, instances in the others can keep serving traffic, so no single zone is a point of failure and the application is more available. Running more instances does not lower operating costs, and zones in one Region do not bring the application closer to users in other Regions.
</details>

## Question #188

What is the AWS service that enables AWS architects to manage infrastructure as code?

- **A.** AWS CloudFormation.
- **B.** AWS Config.
- **C.** Amazon SES.
- **D.** Amazon EMR.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

AWS CloudFormation allows you to model and provision all your cloud infrastructure resources using a common language (JSON or YAML). This is known as Infrastructure as Code (IaC).
</details>

## Question #189

When comparing AWS Cloud with on-premises Total Cost of Ownership, which expenses must be considered? (Choose two.)

- **A.** Software development
- **B.** Project management
- **C.** Storage hardware
- **D.** Physical servers
- **E.** Antivirus software license

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C, D

On-premises environments require buying, housing and eventually replacing physical servers and storage hardware, while on AWS those costs are built into usage charges, so both belong in the comparison. Software development, project management and antivirus licenses can be needed in either environment and do not reflect the infrastructure difference.
</details>

## Question #190

How would a system administrator add an additional layer of login security to a user's AWS Management Console?

- **A.** Use AWS Cloud Directory
- **B.** Audit AWS Identity and Access Management (IAM) roles
- **C.** Enable Multi-Factor Authentication
- **D.** Enable AWS CloudTrail

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

With MFA, a user must provide a second factor, such as a passkey or a code from an authenticator app, in addition to the password. CloudTrail records sign-ins but does not add a login step, and auditing IAM roles reviews permissions rather than how users authenticate.
</details>

## Question #191

A company has multiple AWS accounts within AWS Organizations and wants to apply the Amazon EC2 Reserved Instances benefit to a single account only. Which action should be taken?

- **A.** Purchase the Reserved Instances from the management account and turn off Reserved Instance sharing.
- **B.** Enable billing alerts in the AWS Billing and Cost Management console.
- **C.** Purchase the Reserved Instances in the individual member account and turn off Reserved Instance sharing from the management account.
- **D.** Enable Reserved Instance sharing in the AWS Billing and Cost Management console.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

When Reserved Instance sharing is turned off, the discount applies only to the account that purchased the Reserved Instances, so they must be bought in the account that should benefit. Buying them in the management account would limit the discount to that account.
</details>

## Question #192

A company is planning to migrate from on-premises to the AWS Cloud. Which AWS tool or service provides detailed reports on estimated cost savings after migration?

- **A.** Migration Evaluator
- **B.** Cost Explorer
- **C.** AWS Budgets
- **D.** AWS Migration Hub

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Migration Evaluator analyzes on-premises usage and builds a business case with projected AWS costs and savings. Cost Explorer and AWS Budgets work with existing AWS spending, and Migration Hub tracks the progress of migrations.
</details>

## Question #193

Which of the following factors affect Amazon CloudFront cost? (Choose TWO)

- **A.** Number of Requests.
- **B.** Traffic Distribution.
- **C.** Number of Volumes.
- **D.** Instance type.
- **E.** Storage Class.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, B

CloudFront costs are driven by 'Number of Requests' and 'Traffic Distribution' (Data Transfer Out to internet).
</details>

## Question #194

You have multiple standalone AWS accounts and you want to decrease your AWS monthly charges. What should you do?

- **A.** Try to remove unnecessary AWS accounts.
- **B.** Add the accounts to an AWS Organization and use Consolidated Billing.
- **C.** Track the AWS charges that are incurred by the member accounts.
- **D.** Enable AWS tiered-pricing before provisioning resources.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

AWS Organizations 'Consolidated Billing' feature allows you to combine usage across all accounts in the organization, potentially qualifying for volume discounts (tiered pricing) and providing a single bill.
</details>

## Question #195

What are the benefits of using DynamoDB? (Choose TWO)

- **A.** Automatically scales to meet required throughput capacity.
- **B.** Provides resizable instances to match the current demand.
- **C.** Supports both relational and non-relational data models.
- **D.** Offers extremely low (single-digit millisecond) latency.
- **E.** Supports the most popular NoSQL database engines such as CouchDB and MongoDB.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, D

Amazon DynamoDB 'Automatically scales to meet required throughput capacity' (handling massive traffic) and 'Offers extremely low (single-digit millisecond) latency' at any scale.
</details>

## Question #196

A company is deploying a new two-tier web application in AWS. Where should the most frequently accessed data be stored so that the application’s response time is optimal?

- **A.** AWS OpsWorks.
- **B.** AWS Storage Gateway.
- **C.** Amazon EBS volume.
- **D.** Amazon ElastiCache.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Amazon ElastiCache is an in-memory data store service. Storing frequently accessed data in an in-memory cache (like Redis or Memcached) significantly improves read performance and reduces latency compared to disk-based databases.
</details>

## Question #197

A batch workload takes 5 hours to finish on an Amazon EC2 instance. The amount of data to be processed doubles monthly and the processing time is proportional. What is the best cloud architecture to address this consistently growing demand?

- **A.** Run the application on a bigger EC2 instance size.
- **B.** Switch to an EC2 instance family that better matches batch requirements.
- **C.** Distribute the application across multiple EC2 instances and run the workload in parallel.
- **D.** Run the application on a bare metal EC2 instance.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Because processing time grows with the data, splitting the work across instances running in parallel lets the company add instances as volume doubles. A bigger instance, a different family or bare metal gives a one-time gain that continued growth will soon exceed.
</details>

## Question #198

Which services can be used to deploy applications on AWS? (Choose two.)

- **A.** AWS Elastic Beanstalk
- **B.** AWS Config
- **C.** AWS CloudFormation
- **D.** AWS Application Discovery Service
- **E.** Amazon Kinesis

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, C

AWS Elastic Beanstalk deploys and runs applications from uploaded code, and AWS CloudFormation deploys an application stack from a template. AWS Config records resource configurations, Application Discovery Service gathers migration data, and Kinesis processes streaming data.
</details>

## Question #199

Which of the following are types of AWS Identity and Access Management (IAM) identities? (Choose TWO)

- **A.** AWS Resource Groups.
- **B.** IAM Policies.
- **C.** IAM Roles.
- **D.** IAM Users.
- **E.** AWS Organizations.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C, D

IAM identities are users, groups and roles, so IAM users and IAM roles are both correct. Policies are documents that define permissions, Resource Groups organize resources, and AWS Organizations manages accounts.
</details>

## Question #200

A Cloud Practitioner is developing a disaster recovery plan and intends to replicate data between multiple geographic areas. Which of the following meets these requirements?

- **A.** AWS Accounts
- **B.** AWS Regions
- **C.** Availability Zones
- **D.** Edge locations

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Each AWS Region is a separate geographic area, so replicating data to another Region protects it from an event that affects a whole area. Availability Zones are separate locations within a single Region, and edge locations mainly cache content for delivery to users.
</details>

## Question #201

You need to migrate a large number of on-premises workloads to AWS. Which AWS service is the most appropriate?

- **A.** AWS File Transfer Acceleration.
- **B.** AWS Application Migration Service.
- **C.** AWS Database Migration Service.
- **D.** AWS Application Discovery Service.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

AWS Application Migration Service, now called AWS Transform MGN, replicates physical, virtual and cloud servers to AWS and replaced AWS Server Migration Service. AWS DMS migrates databases, and Application Discovery Service only gathers planning data.
</details>

## Question #202

A user is able to set up a management account to view consolidated billing reports through:

- **A.** AWS Budgets.
- **B.** Amazon Macie.
- **C.** Amazon QuickSight.
- **D.** AWS Organizations.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

In AWS Organizations, the management account (formerly the master payer account) receives the consolidated bill and can view charges for each member account. AWS Budgets only tracks spending against thresholds, and Amazon Macie discovers sensitive data.
</details>

## Question #203

AWS Trusted Advisor provides recommendations on which of the following? (Choose two.)

- **A.** Cost optimization
- **B.** Auditing
- **C.** Serverless architecture
- **D.** Performance
- **E.** Scalability

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, D

Trusted Advisor groups its checks into categories that include cost optimization and performance, along with security, fault tolerance, service limits and operational excellence. Auditing, serverless architecture and scalability are not Trusted Advisor categories.
</details>

## Question #204

Which storage service can be used as a low-cost option for hosting static websites?

- **A.** Amazon Glacier.
- **B.** Amazon DynamoDB.
- **C.** Amazon Elastic File System (Amazon EFS).
- **D.** Amazon Simple Storage Service (Amazon S3).

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Amazon S3 can serve HTML, images and other static files directly from a bucket, with no servers to run and charges based on usage. Amazon EFS is a file system that needs compute to serve web pages, and Glacier is designed for archives, not for website delivery.
</details>

## Question #205

Which AWS managed service can be used to distribute traffic between one or more Amazon EC2 instances?

- **A.** NAT gateway
- **B.** Elastic Load Balancing
- **C.** Amazon Athena
- **D.** AWS PrivateLink

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Elastic Load Balancing distributes incoming traffic across registered EC2 instances and sends requests only to healthy ones. A NAT gateway gives instances in private subnets outbound access, and PrivateLink provides private connections to services; neither balances traffic across a group of instances.
</details>

## Question #206

Which statement best describes the concept of an AWS region?

- **A.** An AWS Region is a geographical location with a collection of Edge locations.
- **B.** An AWS Region is a virtual network dedicated only to a single AWS customer.
- **C.** An AWS Region is a geographical location with a collection of Availability Zones.
- **D.** An AWS Region represents the country where the AWS infrastructure exist.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

An AWS Region is a physical geographical location that consists of a cluster of data centers. Each Region contains multiple Availability Zones (AZs) which are isolated from each other.
</details>

## Question #207

When architecting cloud applications, which of the following are a key design principle?

- **A.** Use the largest instance possible.
- **B.** Provision capacity for peak load.
- **C.** Use the Scrum development process.
- **D.** Implement elasticity.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Elastic applications add capacity when demand rises and release it when demand falls, so you pay for what you need without losing performance. Provisioning for peak load or always choosing the largest instance leaves capacity idle, and Scrum is a project management method rather than an architecture principle.
</details>

## Question #208

What is a characteristic of Convertible Reserved Instances (RIs)?

- **A.** Users can exchange Convertible RIs for other Convertible RIs from a different instance family with an equal or higher value than the Convertible Reserved Instances that you are exchanging.
- **B.** Users can exchange Convertible RIs for other Convertible RIs in different AWS Regions.
- **C.** Users can sell and buy Convertible RIs on the AWS Marketplace.
- **D.** Users can shorten the term of their Convertible RIs by merging them with other Convertible RIs.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Convertible RIs can be exchanged during their term for other Convertible RIs with different attributes, such as instance family, operating system or tenancy, if the new ones are of equal or higher value. They cannot be sold in the Reserved Instance Marketplace, and exchanges do not shorten the commitment.
</details>

## Question #209

A company is planning to host an educational website on AWS. Their video courses will be streamed all around the world. Which of the following AWS services will help achieve high transfer speeds?

- **A.** Amazon SNS.
- **B.** Amazon Kinesis Video Streams.
- **C.** AWS CloudFormation.
- **D.** Amazon CloudFront.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Amazon CloudFront is a content delivery network (CDN) that speeds up the distribution of static and dynamic web content, such as .html, .css, .js, and image files, as well as video streams, to users via a global network of edge locations.
</details>

## Question #210

Which AWS IAM feature is used to associate a set of permissions with multiple users?

- **A.** Multi-factor authentication
- **B.** Groups
- **C.** Password policies
- **D.** Access keys

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Permissions attached to an IAM group apply to every user in it, so access for many users can be managed in one place. Password policies set rules for passwords, MFA adds a sign-in factor, and access keys are credentials for programmatic requests.
</details>

## Question #211

What AWS benefit refers to a customer's ability to deploy applications that scale up and down to meet variable demand?

- **A.** Elasticity
- **B.** Agility
- **C.** Security
- **D.** Scalability

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Elasticity is the ability to add resources when demand rises and release them when it falls, so capacity follows demand. Scalability is the ability to handle growth by adding resources, and agility is about how quickly you can obtain resources and experiment.
</details>

## Question #212

Which of the following actions may reduce Amazon EBS costs? (Choose TWO)

- **A.** Deleting unused buckets.
- **B.** Using reservations.
- **C.** Deleting unnecessary snapshots.
- **D.** Changing the type of the volume.
- **E.** Distributing requests to multiple volumes.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C, D

To reduce EBS costs: 'Deleting unnecessary snapshots' (saves storage costs) and 'Changing the type of the volume' (e.g., to a cheaper tier like HDD or gp3).
</details>

## Question #213

Which AWS service can be used to send promotional text messages (SMS) to more than 200 countries worldwide?

- **A.** Amazon Simple Email Service (Amazon SES).
- **B.** Amazon Simple Storage Service (Amazon S3).
- **C.** Amazon Simple Notification Service (Amazon SNS).
- **D.** Amazon Simple Queue Service (Amazon SQS).

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Amazon Simple Notification Service (Amazon SNS) allows you to send SMS messages to phone numbers in over 200 countries.
</details>

## Question #214

Which AWS service provides alerts when an AWS event may impact a company’s AWS resources?

- **A.** AWS Health Dashboard - Your account health.
- **B.** AWS Health Dashboard - Service health.
- **C.** AWS Trusted Advisor.
- **D.** AWS Infrastructure Event Management.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

The account health view, formerly the Personal Health Dashboard, shows events that affect your own account and resources and can send alerts through Amazon EventBridge. The Service health view covers public events for all AWS services, and Trusted Advisor gives best-practice recommendations.
</details>

## Question #215

When designing a typical three-tier web application, which AWS services and/or features improve availability and reduce the impact failures? (Choose two.)

- **A.** AWS Auto Scaling for Amazon EC2 instances
- **B.** Amazon VPC subnet ACLs to check the health of a service
- **C.** Distributed resources across multiple Availability Zones
- **D.** AWS Server Migration Service (AWS SMS) to move Amazon EC2 instances into a different Region
- **E.** Distributed resources across multiple AWS points of presence

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, C

Auto Scaling replaces unhealthy EC2 instances and keeps enough capacity running, and spreading resources across multiple Availability Zones lets the application survive the failure of one zone. Subnet ACLs filter traffic and do not check service health, and points of presence deliver cached content rather than host the web, application and database tiers.
</details>

## Question #216

Which AWS service collects metrics from running EC2 instances?

- **A.** Amazon Inspector.
- **B.** Amazon CloudWatch.
- **C.** AWS CloudFormation.
- **D.** AWS CloudTrail.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Amazon CloudWatch collects and tracks metrics from running EC2 instances.
</details>

## Question #217

Which services are parts of the AWS serverless platform?

- **A.** Amazon EC2, Amazon S3, Amazon Athena.
- **B.** Amazon Kinesis, Amazon SQS, Amazon EMR.
- **C.** AWS Step Functions, Amazon DynamoDB, Amazon SNS.
- **D.** Amazon Athena, Amazon Cognito, Amazon EC2.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

AWS Step Functions, Amazon DynamoDB and Amazon SNS are all serverless, with no servers to provision or manage. Two of the other options include Amazon EC2, and the third includes Amazon EMR, which traditionally runs on clusters that you manage.
</details>

## Question #218

Your web application currently faces performance issues and suffers from long load times. Which of the following AWS services could help fix these issues and improve performance?

- **A.** Amazon Detective.
- **B.** AWS X-Ray.
- **C.** AWS Security Hub.
- **D.** AWS Shield.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

AWS X-Ray helps developers analyze and debug production, distributed applications, such as those built using a microservices architecture, to improve performance.
</details>

## Question #219

Under the shared responsibility model, which of the following tasks are the responsibility of the AWS customer? (Select TWO)

- **A.** Ensuring that application data is encrypted at rest.
- **B.** Ensuring that AWS NTP servers are set to the correct time.
- **C.** Ensuring that users have received security training in the use of AWS services.
- **D.** Ensuring that access to data centers is restricted.
- **E.** Ensuring that hardware is disposed of properly.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, C

Customer responsibility: 'Ensuring application data is encrypted at rest' (A) and 'Ensuring users have received security training' (C).
</details>

## Question #220

A company wants to be notified when its AWS Cloud costs or usage exceed defined thresholds. Which AWS service will support these requirements?

- **A.** AWS Budgets
- **B.** Cost Explorer
- **C.** AWS CloudTrail
- **D.** Amazon Macie

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

AWS Budgets lets you set cost or usage thresholds and sends an alert when actual or forecasted values exceed them. Cost Explorer is for viewing and analyzing spending trends, while CloudTrail records API activity and Macie finds sensitive data in Amazon S3.
</details>

## Question #221

You have noticed that several critical Amazon EC2 instances have been terminated. Which of the following AWS services would help you determine who took this action?

- **A.** Amazon Inspector.
- **B.** AWS CloudTrail.
- **C.** AWS Trusted Advisor.
- **D.** EC2 Instance Usage Report.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

AWS CloudTrail tracks user activity and API usage. It provides an event history of your AWS account activity, including actions taken through the AWS Management Console, AWS SDKs, command line tools, and other AWS services. This allows you to identify who took a specific action, such as terminating an instance.
</details>

## Question #222

A company is migrating a web application to AWS. The application’s compute capacity is continually utilized throughout the year. Which of the below options offers the company the most cost-effective solution?

- **A.** On-demand Instances.
- **B.** Dedicated Hosts.
- **C.** Spot Instances.
- **D.** Reserved Instances.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

For a workload that is 'continually utilized throughout the year' (steady state), 'Reserved Instances' offer the most cost-effective solution due to the significant discount.
</details>

## Question #223

Jessica is managing an e-commerce web application in AWS. The application is hosted on six EC2 instances. One day, three of the instances crashed; but none of her customers were affected. What has Jessica done correctly in this scenario?

- **A.** She has properly built an elastic system.
- **B.** She has properly built a fault tolerant system.
- **C.** She has properly built an encrypted system.
- **D.** She has properly built a scalable system.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Jessica has built a 'Fault Tolerant' system. The system continued to operate (none of her customers were affected) despite the failure of some components (3 instances crashed). Ensuring no interruption in service despite component failure is the definition of fault tolerance.
</details>

## Question #224

Web servers running on Amazon EC2 access a legacy application running in a corporate data center. What term would describe this model?

- **A.** Cloud-native.
- **B.** Partner network.
- **C.** Hybrid architecture.
- **D.** Infrastructure as a service.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

A hybrid architecture connects cloud resources with systems that stay on premises, as when web servers on Amazon EC2 use an application in a corporate data center. A cloud-native design would run entirely on cloud services, and infrastructure as a service describes a type of cloud service rather than this connection between environments.
</details>

## Question #225

What are the immediate benefits of using the AWS Cloud? (Choose two.)

- **A.** Increased IT staff.
- **B.** Capital expenses are replaced with variable expenses.
- **C.** User control of infrastructure.
- **D.** Increased agility.
- **E.** AWS holds responsibility for security in the cloud.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B, D

In the cloud you replace upfront capital expense with variable expense, paying only for what you use, and gain agility because resources are available in minutes. AWS, not the user, controls the underlying infrastructure, and security in the cloud is the customer's responsibility.
</details>

## Question #226

Which AWS services can be used to move data from on-premises data centers to AWS? (Choose two.)

- **A.** AWS Snowball
- **B.** AWS Lambda
- **C.** AWS ElastiCache
- **D.** AWS Database Migration Service (AWS DMS)
- **E.** Amazon API Gateway

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, D

AWS Snowball moves large amounts of data on physical devices, and AWS DMS migrates databases with minimal downtime. AWS Lambda runs code, Amazon ElastiCache is an in-memory cache, and Amazon API Gateway publishes APIs.
</details>

## Question #227

Which AWS service can be used to automatically scale an application up and down without making capacity planning decisions?

- **A.** Amazon EC2 Auto Scaling
- **B.** Amazon Redshift
- **C.** AWS CloudTrail
- **D.** AWS Lambda

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

AWS Lambda runs code without servers and scales automatically with demand, so there is no capacity to plan. With Amazon EC2 Auto Scaling you still choose instance types and set the minimum and maximum size of the group.
</details>

## Question #228

Your company is designing a new application that will store and retrieve photos and videos. Which of the following services should you recommend as the underlying storage mechanism?

- **A.** Amazon EBS.
- **B.** Amazon SQS.
- **C.** Amazon S3.
- **D.** Amazon Instance store.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Amazon S3 (Simple Storage Service) is the best choice for storing and retrieving large amounts of data like photos and videos. It is highly durable, scalable, and cost-effective for object storage.
</details>

## Question #229

A web application running on AWS has been spammed with malicious requests from a recurring set of IP addresses. Which AWS service can help secure the application and block the malicious traffic?

- **A.** AWS IAM
- **B.** Amazon GuardDuty
- **C.** Amazon Simple Notification Service (Amazon SNS)
- **D.** AWS WAF

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

AWS WAF inspects web requests and can block them with rules, including IP set rules that match a list of known malicious addresses. GuardDuty detects and reports suspicious activity but does not filter web requests itself, and IAM controls permissions to AWS resources rather than web traffic.
</details>

## Question #230

What should users do if they want to install an application in geographically isolated locations?

- **A.** Install the application using multiple internet gateways.
- **B.** Deploy the application to an Amazon VPC.
- **C.** Deploy the application to multiple AWS Regions.
- **D.** Configure the application using multiple NAT gateways.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Each AWS Region is a separate geographic area, isolated from the other Regions, so deploying to several Regions places the application in geographically isolated locations. A VPC exists within a single Region, and internet gateways and NAT gateways only provide network connectivity.
</details>

## Question #231

What is the AWS Support feature that allows customers to manage support cases programmatically?

- **A.** AWS Trusted Advisor.
- **B.** AWS Operations Support.
- **C.** AWS Support API.
- **D.** AWS Personal Health Dashboard.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

The AWS Support API allows for programmatic management of support cases, allowing you to create, track, and resolve cases via code/scripts.
</details>

## Question #232

For Amazon RDS databases, what does AWS perform on your behalf? (Choose TWO)

- **A.** Database setup.
- **B.** Network traffic protection.
- **C.** Management of the operating system.
- **D.** Access management.
- **E.** Management of firewall rules.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, C

For Amazon RDS, AWS performs 'Database setup' (provisioning the instance and DB engine) and 'Management of the operating system' (patching, maintenance). (Note: 'Database setup' usually refers to the infrastructure setup, not schema creation).
</details>

## Question #233

A cloud practitioner needs an Amazon EC2 instance to launch and run for 7 hours without interruptions. What is the most suitable and cost-effective option for this task?

- **A.** On-Demand Instance
- **B.** Reserved Instance
- **C.** Dedicated Host
- **D.** Spot Instance

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

An On-Demand Instance is billed only for the time it runs, needs no commitment, and is not reclaimed by AWS the way Spot capacity can be. Spot Instances cost less but can be interrupted, while Reserved Instances require a one-year or three-year term and a Dedicated Host reserves a whole physical server.
</details>

## Question #234

The continual reduction of AWS Cloud pricing is due to:

- **A.** pay-as-you go pricing
- **B.** the AWS global infrastructure
- **C.** economies of scale
- **D.** reserved storage pricing

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

AWS combines the usage of a very large number of customers, which lowers its cost per unit, and it passes those savings on as lower prices. This is the benefit of economies of scale. Pay-as-you-go describes how customers are billed, not why prices fall over time.
</details>

## Question #235

Which of the following are advantages of using AWS as a cloud computing provider? (Choose TWO)

- **A.** Eliminates the need to monitor servers and applications.
- **B.** Manages all the compliance and auditing tasks.
- **C.** Provides custom hardware to meet any specification.
- **D.** Eliminates the need to guess on infrastructure capacity needs.
- **E.** Enables customers to trade their capital expenses for operational expenses.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D, E

Advantages: 'Eliminates the need to guess on infrastructure capacity needs' (Scalability) and 'Enables customers to trade their capital expenses for operational expenses' (Cost model).
</details>

## Question #236

Under the AWS shared responsibility model, which of the following is an example of security in the AWS Cloud?

- **A.** Managing edge locations
- **B.** Physical security
- **C.** Firewall configuration
- **D.** Global infrastructure

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Security in the cloud is the customer's part of the shared responsibility model, and it includes configuring firewalls such as security groups and network ACLs. Edge locations, physical security and the global infrastructure belong to security of the cloud, which AWS handles.
</details>

## Question #237

An application runs on multiple Amazon EC2 instances that access a shared file system simultaneously. Which AWS storage service should be used?

- **A.** Amazon EBS
- **B.** Amazon EFS
- **C.** Amazon ElastiCache
- **D.** AWS Artifact

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Amazon EFS is a managed NFS file system that many EC2 instances can mount at the same time. An EBS volume is block storage that is normally attached to one instance, ElastiCache is an in-memory cache, and AWS Artifact provides compliance reports.
</details>

## Question #238

Which option acts as a central hub that connects on-premises networks to many VPCs, including VPCs in other AWS Regions through peering?

- **A.** AWS Direct Connect
- **B.** AWS VPN
- **C.** AWS Client VPN
- **D.** AWS Transit Gateway

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

AWS Transit Gateway is a network hub to which VPCs, VPN connections and Direct Connect gateways attach, and transit gateways in different Regions can be peered. Direct Connect and VPN provide the link from on-premises to AWS but are not the hub, and Client VPN connects individual users.
</details>

## Question #239

Which of the following security resources are available to any user for free? (Choose TWO)

- **A.** AWS Bulletins.
- **B.** AWS TAM.
- **C.** AWS Support APl.
- **D.** AWS Security Blog.
- **E.** AWS Classroom Training.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, D

Free security resources: 'AWS Bulletins' (security advisories) and 'AWS Security Blog'. TAM and Support API cost money.
</details>

## Question #240

A company has an application with users in both Australia and Brazil. All the company infrastructure is currently provisioned in the Asia Pacific (Sydney) Region in Australia, and Brazilian users are experiencing high latency. What should the company do to reduce latency?

- **A.** Implement AWS Direct Connect for users in Brazil
- **B.** Provision resources in the South America (São Paulo) Region in Brazil.
- **C.** Use AWS Transit Gateway to quickly route users from Brazil to the application
- **D.** Launch additional Amazon EC2 instances in Sydney to handle the demand

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Running the application in the South America (São Paulo) Region places it close to the Brazilian users, so requests travel a much shorter distance. More EC2 instances in Sydney would add capacity but not reduce the distance, and Direct Connect links a company's own network to AWS rather than serving public users.
</details>

## Question #241

Which AWS service can be used to query stored datasets directly from Amazon S3 using standard SQL?

- **A.** AWS Glue.
- **B.** AWS Data Pipeline.
- **C.** Amazon CloudSearch.
- **D.** Amazon Athena.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Amazon Athena allows you to query data directly from S3 using standard SQL.
</details>

## Question #242

A user needs to automatically discover, classify, and protect sensitive data stored in Amazon S3. Which AWS service can meet these requirements?

- **A.** Amazon Inspector
- **B.** Amazon Macie
- **C.** Amazon GuardDuty
- **D.** AWS Secrets Manager

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Amazon Macie uses machine learning and pattern matching to discover and classify sensitive data in Amazon S3, such as personal information, and reports findings so that you can protect it. GuardDuty detects threats, Inspector scans workloads for vulnerabilities, and Secrets Manager stores credentials.
</details>

## Question #243

Which of the following can limit Amazon Simple Storage Service (Amazon S3) bucket access to specific users?

- **A.** A public and private key-pair.
- **B.** Amazon Inspector.
- **C.** AWS Identity and Access Management (IAM) policies.
- **D.** Security Groups.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

To limit access to specific users, use 'AWS Identity and Access Management (IAM) policies' (Identity-based) or Bucket Policies (Resource-based). Option C is IAM policies.
</details>

## Question #244

What are the benefits of the AWS Organizations service? (Choose TWO)

- **A.** Control access to AWS services.
- **B.** Help organizations design and maintain an accelerated path to successful cloud adoption.
- **C.** Manage your organization’s payment methods.
- **D.** Help organization achieve their desired business outcomes with AWS.
- **E.** Consolidate billing across multiple AWS accounts.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, E

AWS Organizations allows you to 'Control access to AWS services' (SCPs) and 'Consolidate billing across multiple AWS accounts'.
</details>

## Question #245

Which AWS services may be scaled using AWS Auto Scaling? (Choose two.)

- **A.** Amazon EC2
- **B.** Amazon DynamoDB
- **C.** Amazon S3
- **D.** Amazon Route 53
- **E.** Amazon Redshift

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, B

AWS Auto Scaling can adjust the number of EC2 instances in Auto Scaling groups and the read and write capacity of DynamoDB tables. Amazon S3 and Route 53 scale on their own with no capacity for you to adjust, and Amazon Redshift is not among the resources that AWS Auto Scaling manages.
</details>

## Question #246

Which features are available to customers with the AWS Business Support+ plan? (Choose TWO)

- **A.** 24x7 access to customer service.
- **B.** Access to Cloud Support Engineers via email only during business hours.
- **C.** Access to AWS Countdown Premium for an additional fee.
- **D.** 24x7 access to the TAM feature.
- **E.** Partial access to the core Trusted Advisor checks.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, C

Every plan includes 24x7 customer service for account and billing questions, and Business Support+ customers can add AWS Countdown Premium for an additional fee. Business Support+ also provides 24x7 phone, web and chat access to engineers and the full set of Trusted Advisor checks, but a TAM requires Enterprise Support or higher.
</details>

## Question #247

Which of the following are examples of the customer’s responsibility to implement “security IN the cloud”? (Choose TWO)

- **A.** Building a schema for an application.
- **B.** Replacing physical hardware.
- **C.** Creating a new hypervisor.
- **D.** Patch management of the underlying infrastructure.
- **E.** File system encryption.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, E

Security IN the cloud (customer responsibility) includes 'Building a schema for an application' (data management) and 'File system encryption' (protecting data at rest).
</details>

## Question #248

What are the advantages of Reserved Instances? (Choose two.)

- **A.** They provide a discount over on-demand pricing.
- **B.** They provide access to additional instance types.
- **C.** They provide additional networking capability.
- **D.** Customers can upgrade instances as new types become available.
- **E.** Customers can reserve capacity in an Availability Zone.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, E

Reserved Instances cost less than On-Demand Instances in return for a one-year or three-year commitment, and zonal Reserved Instances also reserve capacity in an Availability Zone. They do not add instance types or networking features, and only Convertible Reserved Instances can be exchanged for other types.
</details>

## Question #249

According to the AWS Acceptable Use Policy, which of the following statements is true regarding penetration testing of EC2 instances?

- **A.** Penetration testing is not allowed in AWS.
- **B.** Penetration testing is performed automatically by AWS to determine vulnerabilities in your AWS infrastructure.
- **C.** Penetration testing can be performed by the customer on their own instances without prior authorization from AWS.
- **D.** The AWS customers are only allowed to perform penetration testing on services managed by AWS.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

AWS customers may run penetration tests against their own resources on permitted services, including Amazon EC2, without prior approval. Some activities, such as denial of service attacks, are prohibited. AWS does not run penetration tests on customer instances automatically.
</details>

## Question #250

What AWS service would be used to centrally manage AWS access policies across multiple accounts?

- **A.** AWS Service Catalog
- **B.** AWS Config
- **C.** AWS Trusted Advisor
- **D.** AWS Organizations

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

AWS Organizations groups accounts and applies service control policies to them, which sets the maximum permissions available across many accounts from one place. AWS Config evaluates resource configurations, Service Catalog offers approved products for deployment, and Trusted Advisor gives best practice recommendations.
</details>

## Question #251

An organization has a legacy application designed using monolithic-based architecture. Which AWS Service can be used to decouple the components of the application?

- **A.** Amazon SQS.
- **B.** Virtual Private Gateway.
- **C.** AWS Artifact.
- **D.** Amazon CloudFront.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Amazon SQS (Simple Queue Service) allows you to decouple components of a monolithic application by letting them communicate asynchronously via queues.
</details>

## Question #252

One of the advantages to moving infrastructure from an on-premises data center to the AWS Cloud is:

- **A.** It allows the business to eliminate IT bills.
- **B.** It allows the business to put a server in each customer’s data center.
- **C.** It allows the business to focus on business activities.
- **D.** It allows the business to leave servers unpatched.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Advantage: 'It allows the business to focus on business activities' (Innovation over infrastructure).
</details>

## Question #253

Which of the following Identity and Access Management (IAM) entities is associated with an access key ID and secret access key when using AWS Command Line Interface (AWS CLI)?

- **A.** IAM group.
- **B.** IAM user.
- **C.** IAM role.
- **D.** IAM policy.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

When using the AWS CLI, an 'IAM user' is associated with an access key ID and secret access key.
</details>

## Question #254

Which AWS service can be used to turn text into life-like speech?

- **A.** Amazon Polly
- **B.** Amazon Transcribe
- **C.** Amazon Rekognition
- **D.** Amazon Lex

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Amazon Polly converts written text into natural-sounding speech. Amazon Transcribe does the reverse by turning speech into text, Amazon Rekognition analyzes images and video, and Amazon Lex builds conversational chatbots.
</details>

## Question #255

Under the AWS shared responsibility model, what are the customer's responsibilities? (Choose two.)

- **A.** Physical and environmental security
- **B.** Physical network devices including firewalls
- **C.** Storage device decommissioning
- **D.** Security of data in transit
- **E.** Data integrity authentication

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D, E

Customers decide how their data is protected, so encrypting data in transit and verifying its integrity are their responsibilities. AWS is responsible for the physical layer, which includes the security of the facilities, the network devices and the decommissioning of storage devices.
</details>

## Question #256

Which benefit is included with Enterprise Support but not with Business Support+?

- **A.** Access to a Technical Project Manager
- **B.** Access to a Technical Account Manager
- **C.** Access to a Cloud Support Engineer
- **D.** Access to a Solutions Architect

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Enterprise Support includes a designated Technical Account Manager who gives proactive guidance, and so does the higher Unified Operations plan. Business Support+ already includes access to Cloud Support Engineers but has no Technical Account Manager.
</details>

## Question #257

Which S3 storage class is best for data with unpredictable access patterns?

- **A.** Amazon S3 Intelligent-Tiering.
- **B.** Amazon S3 Glacier Flexible Retrieval.
- **C.** Amazon S3 Standard.
- **D.** Amazon S3 Standard-Infrequent Access.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Amazon S3 Intelligent-Tiering is the ideal storage class for data with unknown or changing access patterns. It automatically moves data between access tiers (Frequent Access, Infrequent Access and Archive Instant Access) when access patterns change, without performance impact or operational overhead.
</details>

## Question #258

How can you increase your application’s fault-tolerance while it is being hosted in AWS?

- **A.** Deploy your application across multiple EC2 instances.
- **B.** Deploy your application across multiple Availability Zones.
- **C.** Host your application on one powerful EC2 instance type instead of multiple smaller instances.
- **D.** Deploy the underlying application resources across multiple subnets.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Hosting across 'multiple Availability Zones' significantly increases fault tolerance. If one AZ fails, the application persists in others.
</details>

## Question #259

Which of the following is a cloud computing deployment model that connects infrastructure and applications between cloud-based resources and existing resources not located in the cloud?

- **A.** On-premises.
- **B.** Mixed.
- **C.** Hybrid.
- **D.** Cloud.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

A 'Hybrid' cloud connects cloud-based resources with existing on-premises (non-cloud) resources.
</details>

## Question #260

Which of the following Reserved Instance (RI) pricing models provides the highest average savings compared to On-Demand pricing?

- **A.** One-year, No Upfront, Standard RI pricing.
- **B.** One-year, All Upfront, Convertible RI pricing.
- **C.** Three-year, All Upfront, Standard RI pricing.
- **D.** Three-year, No Upfront, Convertible RI pricing.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

The 'Three-year, All Upfront, Standard RI' provides the highest discount.
</details>

## Question #261

Under the shared responsibility model, which of the following is the customer responsible for?

- **A.** Ensuring that disk drives are wiped after use.
- **B.** Ensuring that firmware is updated on hardware devices.
- **C.** Ensuring that data is encrypted at rest.
- **D.** Ensuring that network cables are category six or higher.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Customer is responsible for 'Ensuring that data is encrypted at rest' (Data security). AWS handles disk wiping and physical hardware.
</details>

## Question #262

A user wants guidance on possible savings when migrating from on-premises to AWS. Which tool is suitable for this scenario?

- **A.** AWS Budgets.
- **B.** Cost Explorer.
- **C.** Migration Evaluator.
- **D.** AWS Well-Architected Tool.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Migration Evaluator analyzes current on-premises usage and builds a business case with projected AWS costs. AWS Budgets and Cost Explorer only cover existing AWS spending, and the AWS Well-Architected Tool reviews architectures.
</details>

## Question #263

What are some of the benefits of using On-Demand EC2 instances? (Choose TWO)

- **A.** They provide free capacity when testing your new applications.
- **B.** They are cheaper than all other EC2 options.
- **C.** They remove the need to buy “safety net” capacity to handle periodic traffic spikes.
- **D.** They only require 1-2 days for setup and configuration.
- **E.** You can increase or decrease your compute capacity depending on the demands of your application.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C, E

On-Demand benefits: 'Remove the need to buy safety net capacity' (don't overprovision) and 'Increase or decrease capacity depending on demand'.
</details>

## Question #264

In your on-premises environment, you can create as many virtual servers as you need from a single template. What can you use to perform the same in AWS?

- **A.** IAM.
- **B.** An internet gateway.
- **C.** EBS Snapshot.
- **D.** AMI.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

An Amazon Machine Image (AMI) provides the information required to launch an instance. You can create an AMI from an existing instance and use it to launch new instances with the exact same configuration, acting as a template.
</details>

## Question #265

Which of the following are part of the seven design principles for security in the cloud? (Choose TWO)

- **A.** Use manual monitoring techniques to protect your AWS resources.
- **B.** Use IAM roles to grant temporary access instead of long-term credentials.
- **C.** Scale horizontally to protect from failures.
- **D.** Enable real-time traceability.
- **E.** Never store sensitive data in the cloud.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B, D

Security design principles: 'Use IAM roles to grant temporary access' (Least Privilege/Creds management) and 'Enable real-time traceability' (Logging/auditing).
</details>

## Question #266

Your CTO has asked you to contact AWS support using the chat feature to ask for guidance related to EBS. However, when you open the AWS support center you can't see a way to contact support via Chat. What should you do?

- **A.** There is no chat feature in AWS support.
- **B.** The chat feature is available for all plans for an additional fee, but you have to request it first.
- **C.** At a minimum, upgrade to the Business Support+ plan.
- **D.** Upgrade from the Basic Support plan to Developer Support.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Chat with Cloud Support Engineers is available with Business Support+, Enterprise Support and Unified Operations, so Business Support+ is the minimum upgrade. Basic Support covers only account and billing questions, not technical guidance.
</details>

## Question #267

A company wants to ensure that AWS Management Console users are meeting password complexity requirements. How can the company configure password complexity?

- **A.** Using an AWS IAM user policy
- **B.** Using an AWS Organizations service control policy (SCP)
- **C.** Using an AWS IAM account password policy
- **D.** Using an AWS Security Hub managed insight

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

The IAM account password policy sets requirements such as minimum length and character types for the passwords of all IAM users in the account. An IAM user policy and a service control policy control which actions are allowed, not how passwords are formed, and a Security Hub insight only groups related findings.
</details>

## Question #268

AWS recommends some practices to help organizations avoid unexpected charges on their bill. Which of the following is NOT one of these practices?

- **A.** Deleting unused EBS volumes after terminating an EC2instance.
- **B.** Deleting unused AutoScaling launch configuration.
- **C.** Deleting unused Elastic Load Balancers.
- **D.** Releasing unused Elastic IPs after terminating an EC2instance.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

AWS recommends deleting unused resources. Deleting EBS volumes, ELBs, and releasing Elastic IPs saves money. 'Deleting unused AutoScaling launch configuration' does NOT save money because Launch Configurations themselves are free; they are just metadata.
</details>

## Question #269

Which services use AWS edge locations? (Choose two.)

- **A.** Amazon CloudFront
- **B.** AWS Shield
- **C.** Amazon EC2
- **D.** Amazon RDS
- **E.** Amazon ElastiCache

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, B

Amazon CloudFront caches and delivers content from edge locations close to users, and AWS Shield protects against DDoS attacks at the edge for services such as CloudFront and Route 53. Amazon EC2, Amazon RDS and Amazon ElastiCache run their resources in Regions and Availability Zones instead.
</details>

## Question #270

Which of the following is a feature of Amazon RDS that performs automatic failover when the primary database fails to respond?

- **A.** RDS Single-AZ.
- **B.** RDS Write Replica.
- **C.** RDS Snapshots.
- **D.** RDS Multi-AZ.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

RDS Multi-AZ (Multi-Availability Zone) performs automatic failover to the standby instance in case of primary failure.
</details>

## Question #271

A company wants to track AWS resource configuration changes for compliance reasons. Which AWS feature can be used to meet this requirement?

- **A.** AWS Cost and Usage Report
- **B.** AWS Organizations service control policies (SCPs)
- **C.** AWS Config rules
- **D.** VPC Flow Logs

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

AWS Config records the configuration of resources and how it changes over time, and Config rules check whether those configurations comply with the desired settings. Service control policies limit permissions, VPC Flow Logs capture network traffic information, and the Cost and Usage Report covers billing data.
</details>

## Question #272

TYMO Cloud Corp is looking forward to migrating their entire on-premises data center to AWS. What tool can they use to perform a cost-benefit analysis of moving to the AWS Cloud?

- **A.** AWS Cost Explorer.
- **B.** Migration Evaluator.
- **C.** AWS Budgets.
- **D.** AWS Pricing Calculator.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Migration Evaluator builds a business case by comparing the current on-premises footprint with projected AWS costs. AWS Pricing Calculator only estimates the cost of the AWS services you enter, and Cost Explorer and AWS Budgets track existing AWS spending.
</details>

## Question #273

Which of the following are main components of the AWS global infrastructure? (Select TWO)

- **A.** Resource groups.
- **B.** Availability Zones.
- **C.** Security groups.
- **D.** Regions.
- **E.** Amazon Machine Images (AMIS).

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B, D

AWS builds its global infrastructure from Regions, which are separate geographic areas, and Availability Zones, which are isolated groups of data centers within each Region. Resource groups, security groups and Amazon Machine Images are things customers create or use inside AWS, not physical infrastructure.
</details>

## Question #274

App development companies move their business to AWS to reduce time-to-market and improve customer satisfaction, what are the AWS automation tools that help them deploy their applications faster? (Choose TWO)

- **A.** AWS CloudFormation.
- **B.** AWS Migration Hub.
- **C.** AWS IAM.
- **D.** AWS Elastic Beanstalk.
- **E.** Amazon Macie.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, D

AWS CloudFormation allows you to model and provision infrastructure resources in an automated and secure manner (Infrastructure as Code). AWS Elastic Beanstalk automates the deployment and management of applications, allowing developers to focus on code.
</details>

## Question #275

Which of the following Cloud Computing deployment models eliminates the need to run and maintain physical data centers?

- **A.** On-premises.
- **B.** IaaS.
- **C.** PaaS.
- **D.** Cloud.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

The 'Cloud' deployment model means the cloud provider manages the physical data centers.
</details>

## Question #276

Which element of the AWS global infrastructure consists of one or more discrete data centers, each with redundant power, networking, and connectivity, which are housed in separate facilities?

- **A.** AWS Regions
- **B.** Availability Zones
- **C.** Edge locations
- **D.** Amazon CloudFront

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

An Availability Zone is made up of one or more discrete data centers with redundant power, networking and connectivity in separate facilities. A Region is a larger geographic area that contains multiple Availability Zones, while edge locations are sites that services such as CloudFront use to deliver content closer to users.
</details>

## Question #277

A company wants to reduce the physical compute footprint that developers use to run code. Which service would meet that need by enabling serverless architectures?

- **A.** Amazon Elastic Compute Cloud (Amazon EC2).
- **B.** AWS Lambda.
- **C.** Amazon DynamoDB.
- **D.** AWS CodeCommit.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

AWS Lambda reduces the physical compute footprint (serverless).
</details>

## Question #278

Which of the following is an example of how moving to the AWS Cloud reduces upfront cost?

- **A.** By replacing large variable costs with lower capital investments
- **B.** By replacing large capital investments with lower variable costs
- **C.** By allowing the provisioning of compute and storage at a fixed level to meet peak demand
- **D.** By replacing the repeated scaling of virtual servers with a simpler fixed-scale model

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

With AWS, a company does not have to buy data centers and servers in advance. It pays variable costs for the resources it uses, which replaces a large initial capital investment. Provisioning a fixed level of capacity for peak demand is the traditional approach and leaves resources idle at other times.
</details>

## Question #279

Which of the following is an important architectural design principle when designing cloud applications?

- **A.** Use multiple Availability Zones.
- **B.** Use tightly coupled components.
- **C.** Use open source software.
- **D.** Provision extra capacity.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Key principle: 'Use multiple Availability Zones' to ensure high availability.
</details>

## Question #280

The use of what AWS feature or service allows companies to track and categorize spending on a detailed level?

- **A.** Cost allocation tags.
- **B.** Consolidated billing.
- **C.** AWS Budgets.
- **D.** AWS Marketplace.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Cost allocation tags are labels attached to resources, such as a project or department name, that let AWS cost reports break down spending by those categories. Consolidated billing combines the charges of several accounts into one bill, and AWS Budgets alerts on thresholds rather than categorizing resources.
</details>

## Question #281

An organization has a large number of technical employees who operate their AWS Cloud infrastructure. What does AWS provide to help organize them into teams and then assign the appropriate permissions for each team?

- **A.** IAM roles.
- **B.** IAM users.
- **C.** IAM user groups.
- **D.** AWS Organizations.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

IAM User Groups are collections of IAM users. You can use groups to specify permissions for a collection of users, which makes it easier to manage permissions for those users. For example, you could have a group called 'Admins' and give that group the types of administration permissions that typical administrators need.
</details>

## Question #282

You have deployed your application on multiple Amazon EC2 instances. Your customers complain that sometimes they can’t reach your application. Which AWS service allows you to monitor the performance of your EC2 instances to assist in troubleshooting these issues?

- **A.** AWS Lambda.
- **B.** AWS Config.
- **C.** Amazon CloudWatch.
- **D.** AWS CloudTrail.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Amazon CloudWatch is a monitoring and observability service. It collects data and tracks metrics (like CPU utilization, network I/O) for EC2 instances, which is essential for performance monitoring and troubleshooting.
</details>

## Question #283

Which tool can a non-AWS customer use to compare the cost of on-premises environment resources to AWS?

- **A.** AWS Cost Explorer.
- **B.** AWS Pricing Calculator.
- **C.** AWS Budgets.
- **D.** Migration Evaluator.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Migration Evaluator compares an on-premises environment with projected AWS costs, using collected or uploaded inventory data. AWS Pricing Calculator estimates AWS costs only, and Cost Explorer and AWS Budgets need existing AWS usage.
</details>

## Question #284

Which of the following services provides on-demand access to AWS compliance reports?

- **A.** AWS IAM
- **B.** AWS Artifact
- **C.** Amazon GuardDuty
- **D.** AWS KMS

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

AWS Artifact is a self-service portal for downloading AWS security and compliance documents, such as SOC and ISO reports, whenever they are needed. IAM manages access permissions, GuardDuty detects threats, and AWS KMS manages encryption keys.
</details>

## Question #285

What is the AWS IAM feature that provides an additional layer of security on top of user-name and password authentication?

- **A.** Key Pair.
- **B.** Access Keys.
- **C.** SDK.
- **D.** MFA.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Multi-Factor Authentication (MFA) adds an extra layer of protection on top of your user name and password. You must provide a unique code from an MFA device to sign in.
</details>

## Question #286

Which of the following will help AWS customers save on costs when migrating their workloads to AWS?

- **A.** Use servers instead of managed services.
- **B.** Use existing third-party software licenses on AWS.
- **C.** Migrate production workloads to AWS edge locations instead of AWS Regions.
- **D.** Use AWS Outposts to run all workloads in a cost-optimized environment.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

To save costs during migration (and ongoing), you can 'Use existing third-party software licenses on AWS' (BYOL) to avoid paying for license costs included in On-Demand instances (e.g., dedicated hosts).
</details>

## Question #287

How is asset management on AWS easier than asset management in a physical data center?

- **A.** AWS provides a Configuration Management Database that users can maintain.
- **B.** AWS performs infrastructure discovery scans on the customer's behalf.
- **C.** Amazon EC2 automatically generates an asset report and places it in the customer's specified Amazon S3 bucket.
- **D.** Users can gather asset metadata reliably with a few API calls.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

AWS resources can be listed and described through API calls, so an inventory can be gathered without a physical audit. AWS does not run discovery scans on your behalf, and Amazon EC2 does not automatically generate asset reports in an S3 bucket.
</details>

## Question #288

Which of the following components of the AWS Global Infrastructure consists of one or more discrete data centers interconnected through low latency links?

- **A.** Availability Zone
- **B.** Edge location
- **C.** Region
- **D.** Private networking

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

An Availability Zone consists of one or more discrete data centers that are connected by low-latency links. A Region is a geographic area containing multiple Availability Zones rather than a single group of data centers, and an edge location is a site for delivering content closer to users.
</details>

## Question #289

Which of the following is NOT a characteristic of Amazon Elastic Compute Cloud (Amazon EC2)?

- **A.** Amazon EC2 is considered a Serverless Web Service.
- **B.** Amazon EC2 eliminates the need to invest in hardware upfront.
- **C.** Amazon EC2 can launch as many or as few virtual servers as needed.
- **D.** Amazon EC2 offers scalable computing.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

A is correct (as the 'NOT' characteristic). Amazon EC2 is *not* a serverless service; it is a server-based service where you manage the instances. Lambda is serverless.
</details>

## Question #290

What will help a company perform a cost benefit analysis of migrating to the AWS Cloud?

- **A.** Cost Explorer
- **B.** Migration Evaluator
- **C.** AWS Simple Monthly Calculator
- **D.** AWS Trusted Advisor

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Migration Evaluator analyzes an on-premises environment and builds a business case with projected AWS costs. Cost Explorer covers existing AWS spending, the Simple Monthly Calculator only estimated AWS service costs before it was retired, and Trusted Advisor gives best-practice recommendations.
</details>

## Question #291

You work as an on-premises MySQL DBA. The work of database configuration, backups, patching, and DR can be time-consuming and repetitive. Your company has decided to migrate to the AWS Cloud. Which of the following can help save time on database maintenance so you can focus on data architecture and performance?

- **A.** Amazon RDS.
- **B.** Amazon Redshift.
- **C.** Amazon DynamoDB.
- **D.** Amazon CloudWatch.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Amazon RDS (Relational Database Service) is a managed service that makes it easy to set up, operate, and scale a relational database in the cloud. It automates time-consuming administration tasks such as hardware provisioning, database setup, patching, and backups.
</details>

## Question #292

Which statement is true in relation to security in AWS?

- **A.** AWS manages everything related to EC2 operating systems.
- **B.** AWS customers are responsible for patching any database software running on Amazon EC2.
- **C.** Server side encryption is the responsibility of AWS.
- **D.** AWS is responsible for the security of your application.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

In the Shared Responsibility Model, 'AWS customers are responsible for patching any database software running on Amazon EC2' (because it is self-managed). AWS manages the underlying EC2 host OS, but not the guest OS.
</details>

## Question #293

A company wants to migrate a MySQL database to AWS but does not have the budget for Database Administrators to handle routine tasks including provisioning, patching, and performing backups. Which AWS service will support this use case?

- **A.** Amazon RDS
- **B.** Amazon DynamoDB
- **C.** Amazon DocumentDB
- **D.** Amazon ElastiCache

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Amazon RDS supports MySQL and automates provisioning, patching and backups, so no database administrator is needed for those routine tasks. DynamoDB is a NoSQL database, DocumentDB is a document database with MongoDB compatibility, and ElastiCache is an in-memory cache, so none of them is a direct target for a MySQL database.
</details>

## Question #294

Which service would you use to send alerts based on Amazon CloudWatch alarms?

- **A.** Amazon Simple Notification Service (Amazon SNS)
- **B.** AWS CloudTrail
- **C.** AWS Trusted Advisor
- **D.** Amazon Route 53

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

A CloudWatch alarm can publish to an Amazon SNS topic when it changes state, and SNS then delivers the message to subscribers by email, SMS or other endpoints. CloudTrail records API activity, Trusted Advisor gives recommendations, and Route 53 is a DNS service.
</details>

## Question #295

Which of the following AWS Cloud services can be used to run a customer-managed relational database?

- **A.** Amazon EC2.
- **B.** Amazon Route 53.
- **C.** Amazon ElastiCache.
- **D.** Amazon DynamoDB.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

To run a 'customer-managed' relational database (you manage OS/DB), use 'Amazon EC2'.
</details>

## Question #296

Which of the following are categories of AWS Trusted Advisor? (Select TWO)

- **A.** Fault Tolerance.
- **B.** Instance Usage.
- **C.** Infrastructure.
- **D.** Performance.
- **E.** Storage Capacity.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, D

AWS Trusted Advisor groups its checks into cost optimization, performance, security, fault tolerance, service limits and operational excellence. Instance usage, infrastructure and storage capacity are not Trusted Advisor categories.
</details>

## Question #297

Which method helps to optimize costs of users moving to the AWS Cloud?

- **A.** Paying only for what is used
- **B.** Purchasing hardware before it is needed
- **C.** Manually provisioning cloud resources
- **D.** Purchasing for the maximum possible load

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Paying only for what is used means costs follow actual demand, with no money tied up in idle capacity. Buying hardware before it is needed or sizing for the maximum possible load leads to paying for resources that sit unused, and manual provisioning makes it harder to match capacity to demand.
</details>

## Question #298

What are the multiple, isolated locations within an AWS Region that are connected by low-latency networks called?

- **A.** AWS Direct Connects
- **B.** Amazon VPCs
- **C.** Edge locations
- **D.** Availability Zones

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Availability Zones are isolated locations within a Region, linked by low-latency networks so that applications can run across several of them and tolerate the failure of one. Edge locations sit outside this structure to deliver content near users, a VPC is a virtual network, and Direct Connect is a private connection to AWS.
</details>

## Question #299

A customer is using multiple AWS accounts with separate billing. How can the customer take advantage of volume discounts with minimal impact to the AWS resources?

- **A.** Create one global AWS account and move all AWS resources to that account.
- **B.** Sign up for three years of Reserved Instance pricing up front.
- **C.** Use the consolidated billing feature from AWS Organizations.
- **D.** Sign up for the AWS Enterprise support plan to get volume discounts.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Consolidated billing in AWS Organizations combines the usage of all member accounts, so the total can reach volume pricing tiers while the resources stay where they are. Moving everything into one account would cause major disruption, and neither a support plan nor upfront Reserved Instances combines usage across accounts for volume discounts.
</details>

## Question #300

Which AWS service or feature allows a company to visualize, understand, and manage AWS costs and usage over time?

- **A.** AWS Budgets
- **B.** AWS Cost Explorer
- **C.** AWS Organizations
- **D.** Consolidated billing

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

AWS Cost Explorer provides graphs and reports for viewing and analyzing costs and usage over time. AWS Budgets focuses on setting thresholds and sending alerts, consolidated billing combines the charges of several accounts into one bill, and AWS Organizations manages the accounts themselves.
</details>

## Question #301

What is the AWS tool that can help a company visualize their AWS spending in the last few months?

- **A.** AWS Cost Explorer.
- **B.** AWS Pricing Calculator.
- **C.** AWS Budgets.
- **D.** AWS Consolidated Billing.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

AWS Cost Explorer is the tool that allows you to visualize and analyze your costs and usage functionality over time.
</details>

## Question #302

What should you do in order to keep the data on EBS volumes safe? (Choose TWO)

- **A.** Regularly update firmware on EBS devices.
- **B.** Create EBS snapshots.
- **C.** Ensure that EBS data is encrypted at rest.
- **D.** Store a backup daily in an external drive.
- **E.** Prevent any unauthorized access to AWS data centers.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B, C

To keep data on Amazon EBS volumes safe, you should create EBS snapshots (backups to S3) and ensure that EBS volumes are encrypted at rest. Encryption protects data security, while snapshots protect data durability and allow for recovery.
</details>

## Question #303

A company has developed an eCommerce web application in AWS. What should they do to ensure that the application has the highest level of availability?

- **A.** Deploy the application across multiple Availability Zones and Edge locations.
- **B.** Deploy the application across multiple Availability Zones and subnets.
- **C.** Deploy the application across multiple Regions and Availability Zones.
- **D.** Deploy the application across multiple VPC’s and subnets.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

To ensure the highest level of availability for an application, you should deploy it across multiple Availability Zones (AZs) and potentially multiple Regions. Deploying across multiple Regions provides protection against regional failures, which is a higher level of availability than just multiple AZs within a single Region.
</details>

## Question #304

Which of the following is a benefit of using the AWS Cloud?

- **A.** Permissive security removes the administrative burden.
- **B.** Ability to focus on revenue-generating activities.
- **C.** Control over cloud network hardware.
- **D.** Choice of specific cloud hardware vendors.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Benefit: 'Ability to focus on revenue-generating activities' (Undifferentiated heavy lifting is removed).
</details>

## Question #305

A user needs to regularly audit and evaluate the setup of all AWS resources, identify non-compliant accounts, and be notified when a resource changes. Which AWS service can be used to meet these requirements?

- **A.** AWS Trusted Advisor
- **B.** AWS Config
- **C.** AWS Resource Access Manager
- **D.** AWS Systems Manager

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

AWS Config continuously records resource configurations, evaluates them against rules to find noncompliant resources and accounts, and can send notifications when a resource changes. Trusted Advisor offers best practice recommendations but does not keep a configuration history, and Resource Access Manager only shares resources between accounts.
</details>

## Question #306

Which service can be used to monitor and receive alerts for AWS account root user AWS Management Console sign-in events?

- **A.** Amazon CloudWatch
- **B.** AWS Config
- **C.** AWS Trusted Advisor
- **D.** AWS IAM

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Root user console sign-ins recorded by AWS CloudTrail can be sent to Amazon CloudWatch Logs, where a metric filter and alarm notify you. AWS Config tracks resource configurations, and Trusted Advisor gives best-practice recommendations.
</details>

## Question #307

What are the benefits of having infrastructure hosted in AWS? (Choose TWO)

- **A.** Increasing speed and agility.
- **B.** There is no need to worry about security.
- **C.** Gaining complete control over the physical infrastructure.
- **D.** Operating applications on behalf of customers.
- **E.** All of the physical security and most of the data/network security are taken care of for you.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, E

Hosting infrastructure in AWS provides speed and agility by allowing you to provision resources in minutes instead of weeks. Additionally, AWS manages the physical security of the data centers and much of the underlying infrastructure security (security 'of' the cloud), reducing the burden on the customer.
</details>

## Question #308

Which managed AWS service provides real-time guidance on AWS security best practices?

- **A.** AWS X-Ray
- **B.** AWS Trusted Advisor
- **C.** Amazon CloudWatch
- **D.** AWS Systems Manager

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

AWS Trusted Advisor inspects your AWS environment and recommends actions based on AWS best practices, including checks that help close security gaps. CloudWatch monitors metrics and logs, X-Ray traces application requests, and Systems Manager handles operational tasks such as patching.
</details>

## Question #309

Which of the following services is an AWS repository management system that allows for storing, versioning, and managing your application code?

- **A.** AWS CodePipeline.
- **B.** AWS CodeCommit.
- **C.** AWS X-Ray.
- **D.** Amazon Inspector.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

AWS CodeCommit is a fully managed source control service that hosts secure Git-based repositories.
</details>

## Question #310

Which of the following AWS features enables a user to launch a pre-configured Amazon Elastic Compute Cloud (Amazon EC2) instance?

- **A.** Amazon Elastic Block Store (Amazon EBS).
- **B.** Amazon Machine Image.
- **C.** Amazon EC2 Systems Manager.
- **D.** Amazon AppStream 2.0.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Launch pre-configured EC2: 'Amazon Machine Image' (AMI).
</details>

## Question #311

What are the default security credentials that are required to access the AWS management console for an IAM user account?

- **A.** MFA.
- **B.** Security tokens.
- **C.** A user name and password.
- **D.** Access keys.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

A user name and password are the default security credentials required to access the AWS Management Console. MFA is an optional (but recommended) additional security layer.
</details>

## Question #312

What should you do if you see resources, which you don’t remember creating, in the AWS Management Console? (Choose TWO)

- **A.** Stop all running services and open an investigation.
- **B.** Give your root account password to AWS Support so that they can assist in troubleshooting and securing the account.
- **C.** Check the AWS CloudTrail logs and delete all IAM users that have access to your resources.
- **D.** Open an investigation and delete any potentially compromised IAM users.
- **E.** Change your AWS root account password and the passwords of any IAM users.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D, E

If you see unknown resources/potential compromise: 'Open an investigation and delete any potentially compromised IAM users' and 'Change your AWS root account password and the passwords of any IAM users' (Rotate credentials).
</details>

## Question #313

Why should a company choose AWS instead of a traditional data center?

- **A.** AWS provides users with full control over the underlying resources.
- **B.** AWS does not require long-term contracts and provides a pay-as-you-go model.
- **C.** AWS offers edge locations in every country, supporting global reach.
- **D.** AWS has no limits on the number of resources that can be created.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

AWS lets a company start and stop using resources at any time and pay only for what it uses, with no long-term contract required. AWS keeps control of the underlying hardware, does not have edge locations in every country, and applies service quotas to the number of resources that can be created.
</details>

## Question #314

Which of the following services can help protect your web applications from SQL injection and other vulnerabilities in your application code?

- **A.** Amazon Cognito.
- **B.** AWS IAM.
- **C.** Amazon Aurora.
- **D.** AWS WAF.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

AWS WAF (Web Application Firewall) helps protect your web applications or APIs against common web exploits and bots that may affect availability, compromise security, or consume excessive resources, such as SQL injection or Cross-Site Scripting (XSS).
</details>

## Question #315

Which of the following is an advantage of using AWS?

- **A.** AWS audits user data.
- **B.** Data is automatically secure.
- **C.** There is no guessing on capacity needs.
- **D.** AWS manages compliance needs.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Advantage: 'There is no guessing on capacity needs' (Elasticity).
</details>

## Question #316

How does AWS charge for AWS Lambda?

- **A.** Users bid on the maximum price they are willing to pay per hour.
- **B.** Users choose a 1-, 3- or 5-year upfront payment term.
- **C.** Users pay for the required permanent storage on a file system or in a database.
- **D.** Users pay based on the number of requests and consumed compute resources.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Lambda charges for the number of requests and for the compute consumed, based on how long the code runs and how much memory is allocated. There is no upfront term to choose and no hourly bidding, and storage in databases or file systems is billed by those services instead.
</details>

## Question #317

What is the benefit of elasticity in the AWS Cloud?

- **A.** Ensure web traffic is automatically spread across multiple AWS Regions.
- **B.** Minimize storage costs by automatically archiving log data.
- **C.** Enable AWS to automatically select the most cost-effective services.
- **D.** Automatically adjust the required compute capacity to maintain consistent performance.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Elasticity means capacity is added when demand rises and removed when it falls, so performance stays consistent without paying for idle resources. It does not choose services for you or archive logs, and spreading traffic across Regions is a matter of routing, not elasticity.
</details>

## Question #318

Which of the following AWS Support Plans gives you 24/7 access to Cloud Support Engineers via email & phone? (Choose TWO)

- **A.** Developer.
- **B.** Premium.
- **C.** Enterprise.
- **D.** Standard.
- **E.** Business Support+.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C, E

Business Support+ and Enterprise Support both include 24/7 access to Cloud Support Engineers, as does the higher Unified Operations plan. Developer Support only offered email access during business hours, and Premium and Standard are not AWS Support plans.
</details>

## Question #319

Which of the following features can be configured through the Amazon Virtual Private Cloud (Amazon VPC) Dashboard? (Select TWO)

- **A.** Amazon CloudFront distributions.
- **B.** Amazon Route 53.
- **C.** Security Groups.
- **D.** Subnets.
- **E.** Elastic Load Balancing.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C, D

Subnets divide a VPC's address range, and security groups filter traffic to resources inside it, so both are managed in the VPC console. CloudFront and Route 53 are separate services with their own consoles, and load balancers are managed in the Amazon EC2 console.
</details>

## Question #320

How can an AWS user with an AWS Basic Support plan obtain technical assistance from AWS?

- **A.** AWS Senior Support Engineers.
- **B.** AWS Technical Account Managers.
- **C.** AWS Trusted Advisor.
- **D.** AWS re:Post.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Basic Support does not include technical support cases, so technical help comes from the AWS re:Post community, documentation and best practice guides. Support engineers and Technical Account Managers come with paid plans, and Trusted Advisor gives automated checks rather than assistance.
</details>

## Question #321

Which AWS service can be used to manually launch instances based on resource requirements?

- **A.** Amazon EBS.
- **B.** Amazon S3.
- **C.** Amazon EC2.
- **D.** Amazon ECS.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Amazon EC2 lets you launch virtual servers yourself and pick the instance type that matches your CPU, memory and network needs. EBS only supplies volumes for instances, S3 stores objects, and ECS runs and schedules containers instead of launching individual servers to your specification.
</details>

## Question #322

Which of the following are use cases for Amazon S3? (Choose TWO)

- **A.** Hosting static websites.
- **B.** Hosting websites that require sustained high CPU utilization.
- **C.** Cost-effective database and log storage.
- **D.** A media store for the CloudFront service.
- **E.** Processing data streams at any scale.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, D

Amazon S3 uses include 'Hosting static websites' (delivering HTML/JS/CSS directly) and acting as a 'Media store for the CloudFront service' (origin for content distribution).
</details>

## Question #323

Which service provides DNS in the AWS cloud?

- **A.** Route 53.
- **B.** AWS Config.
- **C.** Amazon CloudFront.
- **D.** Amazon EMR.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Amazon Route 53 is a highly available and scalable cloud Domain Name System (DNS) web service. It effectively connects user requests to infrastructure running in AWS or elsewhere.
</details>

## Question #324

What is the purpose of AWS Storage Gateway?

- **A.** It ensures on-premises data storage is 99.999999999% durable.
- **B.** It transports petabytes of data to and from AWS.
- **C.** It connects to multiple Amazon EC2 instances.
- **D.** It connects on-premises data storage to the AWS Cloud.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Storage Gateway is a hybrid storage service that gives on-premises applications access to cloud storage through standard file, volume and tape interfaces. It does not make the on-premises storage itself more durable, and it is not a device for shipping petabytes of data to AWS.
</details>

## Question #325

Which cloud design principle aligns with AWS Cloud best practices?

- **A.** Create fixed dependencies among application components
- **B.** Aggregate services on a single instance
- **C.** Deploy applications in a single Availability Zone
- **D.** Distribute the compute load across multiple resources

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Spreading load across multiple resources removes single points of failure and lets a workload scale horizontally. Fixed dependencies, a single instance or a single Availability Zone do the opposite: one failure can take down the whole application.
</details>

## Question #326

Which service’s PRIMARY purpose is software version control?

- **A.** Amazon CodeStar.
- **B.** AWS Command Line Interface (AWS CLI).
- **C.** Amazon Cognito.
- **D.** AWS CodeCommit.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

AWS CodeCommit hosts private Git repositories, so tracking and managing versions of source code is its main job. The AWS CLI runs commands against AWS services, and Amazon Cognito handles user sign-up and sign-in for applications.
</details>

## Question #327

What is one of the customer's responsibilities according to the AWS shared responsibility model?

- **A.** Virtualization infrastructure
- **B.** Network infrastructure
- **C.** Application security
- **D.** Physical security of hardware

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Customer responsibility: 'Application security' (Virtualization/Network/Physical are AWS).
</details>

## Question #328

Which AWS service enables users to consolidate billing across multiple accounts?

- **A.** Amazon QuickSight
- **B.** AWS Organizations
- **C.** AWS Budgets
- **D.** Amazon Forecast

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

AWS Organizations groups accounts under one management account, and its consolidated billing feature combines their charges into a single bill. AWS Budgets can track spending and send alerts, but it does not merge the bills of several accounts.
</details>

## Question #329

What are the AWS services/features that can help you maintain a highly available and fault-tolerant architecture in AWS? (Choose TWO)

- **A.** AWS Direct Connect.
- **B.** Amazon EC2 Auto Scaling.
- **C.** Elastic Load Balancer.
- **D.** CloudFormation.
- **E.** Network ACLs.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B, C

Amazon EC2 Auto Scaling helps maintain availability by automatically replacing unhealthy instances. Elastic Load Balancing (ELB) distributes traffic across multiple healthy targets, ensuring fault tolerance if a single target fails.
</details>

## Question #330

A company is planning to launch an ecommerce site in a single AWS Region to a worldwide user base. Which AWS services will allow the company to reach users and provide low latency and high transfer speeds? (Choose two.)

- **A.** Application Load Balancer
- **B.** AWS Global Accelerator
- **C.** AWS Direct Connect
- **D.** Amazon CloudFront
- **E.** AWS Lambda

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B, D

CloudFront caches content at edge locations close to users, and Global Accelerator routes traffic over the AWS global network from the nearest edge location to the application's Region. An Application Load Balancer works within one Region, and Direct Connect links private networks, not public users.
</details>

## Question #331

A company uses AWS Organizations to manage all of its AWS accounts. Which of the following allows the company to restrict what services and actions are allowed in each individual account?

- **A.** IAM Principals.
- **B.** AWS Service Control Policies (SCPs).
- **C.** IAM policies.
- **D.** AWS Fargate.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

AWS Service Control Policies (SCPs) are a type of organization policy that you can use to manage permissions in your organization. SCPs offer central control over the maximum available permissions for all accounts in your organization.
</details>

## Question #332

Which AWS service or feature can be used to monitor CPU usage?

- **A.** AWS CloudTrail.
- **B.** VPC Flow Logs.
- **C.** Amazon CloudWatch.
- **D.** AWS Config.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

CloudWatch collects metrics such as EC2 CPU utilization and can graph them or trigger alarms. CloudTrail records API activity, VPC Flow Logs capture IP traffic information, and AWS Config tracks resource configurations, so none of them reports CPU usage.
</details>

## Question #333

Which of the following helps a customer view the Amazon EC2 billing activity for the past month?

- **A.** AWS Budgets.
- **B.** AWS Pricing Calculator.
- **C.** AWS Systems Manager.
- **D.** AWS Cost & Usage Reports.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

AWS Cost & Usage Reports contain the most comprehensive set of AWS cost and usage data available. They can list AWS usage for each service category used by an account and its IAM users in hourly or daily line items, allowing for detailed tracking of EC2 billing activity.
</details>

## Question #334

A company has a large amount of structured data stored in their on-premises data center. They are planning to migrate all the data to AWS, what is the most appropriate AWS database option?

- **A.** Amazon DynamoDB.
- **B.** Amazon SNS.
- **C.** Amazon RDS.
- **D.** Amazon ElastiCache.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Amazon RDS is the best choice for migrating *structured* data (relational data) from an on-premises data center to the cloud, as it supports common relational database engines.
</details>

## Question #335

A workload on AWS will run for the foreseeable future by using a consistent number of Amazon EC2 instances. What pricing model will minimize cost while ensuring that compute resources remain available?

- **A.** Dedicated Hosts
- **B.** On-Demand Instances
- **C.** Spot Instances
- **D.** Reserved Instances

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Reserved Instances give a lower rate than On-Demand in return for a one- or three-year commitment, which suits a steady number of instances. Spot Instances can be interrupted, so availability is not assured, and On-Demand Instances cost more for constant use.
</details>

## Question #336

Which AWS services allow companies to connect an Amazon VPC to an on-premises data center? (Select TWO)

- **A.** AWS VPN.
- **B.** Amazon Redshift.
- **C.** API Gateway.
- **D.** AWS Direct Connect.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, D

AWS VPN creates encrypted tunnels over the internet between an on-premises data center and a VPC, and AWS Direct Connect provides a dedicated private connection. Amazon Redshift is a data warehouse, and API Gateway publishes and manages APIs.
</details>

## Question #337

Which Amazon Virtual Private Cloud (Amazon VPC) feature enables users to connect two VPCs together?

- **A.** Amazon VPC endpoints
- **B.** Amazon Elastic Compute Cloud (Amazon EC2) ClassicLink
- **C.** Amazon VPC peering
- **D.** AWS Direct Connect

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

VPC peering creates a private connection that routes traffic between two VPCs using private IP addresses. VPC endpoints connect a VPC to supported services instead, and Direct Connect links an on-premises network to AWS.
</details>

## Question #338

What can be used to reduce the cost of running Amazon EC2 instances? (Choose two.)

- **A.** Spot Instances for stateless and flexible workloads
- **B.** Memory optimized instances for high-compute workloads
- **C.** On-Demand Instances for high-cost and sustained workloads
- **D.** Reserved Instances for sustained workloads
- **E.** Spend limits set using AWS Budgets

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, D

Spot Instances use spare EC2 capacity at a steep discount, which suits stateless work that tolerates interruption, while Reserved Instances discount steady, long-running use. On-Demand is the more expensive choice for sustained workloads, and AWS Budgets tracks spending without lowering the instance price.
</details>

## Question #339

Where should users report that AWS resources are being used for malicious purposes?

- **A.** AWS Trust & Safety team (formerly the AWS Abuse team)
- **B.** AWS Shield
- **C.** AWS Support
- **D.** AWS re:Post

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Suspected malicious use of AWS resources is reported to the AWS Trust & Safety team through the abuse form or by email. AWS Shield is a DDoS protection service, AWS Support handles account and technical cases, and AWS re:Post is a community forum.
</details>

## Question #340

The pay-as-you-go pricing model for AWS services:

- **A.** reduces capital expenditures.
- **B.** requires payment up front for AWS services.
- **C.** is relevant only for Amazon EC2, Amazon S3, and Amazon RDS.
- **D.** reduces operational expenditures.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Paying only for what you use replaces large upfront purchases of hardware with variable operating costs, so capital expenditure falls. The usage charges are themselves operational expenses, no upfront payment is required, and the model covers far more than EC2, S3 and RDS.
</details>

## Question #341

A startup is working on a new application that needs to go to market quickly. The application requirements may need to be adjusted in the near future. Which of the following is a characteristic of the AWS Cloud that would meet this specific need?

- **A.** Elasticity
- **B.** Reliability
- **C.** Performance
- **D.** Agility

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Agility is the ability to get resources in minutes, experiment, and change direction quickly, which helps a startup launch fast and adapt as requirements change. Elasticity is narrower: it matches capacity to demand but does not describe the speed of developing and changing an application.
</details>

## Question #342

Which of the following is a type of MFA device that customers can use to protect their AWS resources?

- **A.** AWS CloudHSM.
- **B.** FIDO security key.
- **C.** AWS Access Keys.
- **D.** AWS Key Pair.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

IAM supports passkeys and FIDO security keys, virtual authenticator applications and hardware TOTP tokens as MFA devices. CloudHSM stores encryption keys, access keys sign API requests, and key pairs are used to connect to EC2 instances.
</details>

## Question #343

Which of the following services enables you to easily generate and use your own encryption keys in the AWS Cloud?

- **A.** AWS Shield.
- **B.** AWS Certificate Manager.
- **C.** AWS CloudHSM.
- **D.** AWS WAF.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

AWS CloudHSM is a cloud-based hardware security module that enables you to easily generate and use your own encryption keys on the AWS Cloud.
</details>

## Question #344

Which AWS Group assists customers in achieving their desired business outcomes?

- **A.** AWS Security Team.
- **B.** AWS Professional Services.
- **C.** AWS Trusted Advisor.
- **D.** AWS Concierge Support Team.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

AWS Professional Services helps customers achieve their desired business outcomes by providing global specialty practices and assisting with enterprise cloud computing initiatives.
</details>

## Question #345

A company is seeking to better secure its AWS account from unauthorized access. Which of the below options can the customer use to achieve this goal?

- **A.** Restrict any API call made through SDKs or CLI.
- **B.** Create one IAM account for each department in the company (Development, QA, Production), and share it across all staff in that department.
- **C.** Require Multi-Factor Authentication (MFA) for all IAM User access.
- **D.** Set up two login passwords.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

MFA (Multi-Factor Authentication) should be required for all IAM users, especially those with powerful permissions, to secure the account against compromised passwords.
</details>

## Question #346

When comparing AWS with on-premises Total Cost of Ownership (TCO), what costs are included?

- **A.** Data center security
- **B.** Business analysis
- **C.** Project management
- **D.** Operating system administration

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Running your own data center means paying for physical security such as guards, cameras and access control, so it belongs in the on-premises side of the comparison. Business analysis and project management are needed either way, and operating system administration still exists when you run EC2 instances.
</details>

## Question #347

What is an example of high availability in the AWS Cloud?

- **A.** Consulting AWS technical support at any time day or night
- **B.** Ensuring an application remains accessible, even if a resource fails
- **C.** Making any AWS service available for use by paying on demand
- **D.** Deploying in any part of the world using AWS Regions

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

High availability means a workload keeps serving users when a component fails, usually because redundant resources take over. Deploying in Regions around the world describes global reach, and paying on demand describes the pricing model.
</details>

## Question #348

Which long-term credentials can an IAM user configure in the AWS Command Line Interface (AWS CLI) to interact with AWS services?

- **A.** Access keys.
- **B.** Secret token.
- **C.** UserID.
- **D.** User name and password.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Access keys (an access key ID and a secret access key) are the long-term credentials that sign AWS CLI and API requests. AWS now recommends short-term credentials instead, for example by signing in to the CLI with console credentials or IAM Identity Center.
</details>

## Question #349

Which Amazon VPC feature enables users to capture information about the IP traffic that reaches Amazon EC2 instances?

- **A.** Security groups
- **B.** Elastic network interfaces
- **C.** Network ACLs
- **D.** VPC Flow Logs

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

VPC Flow Logs record details of IP traffic to and from network interfaces, such as source, destination, port and whether the traffic was accepted. Security groups and network ACLs allow or block traffic but do not log it, and an elastic network interface only connects an instance to the network.
</details>

## Question #350

A company is hosting business critical workloads in an AWS Region. To protect against data loss and ensure business continuity, a mirror image of the current AWS environment should be created in another AWS Region. Company policy requires that the standby environment must be available in minutes in case of an outage in the primary AWS Region. Which AWS service can be used to meet these requirements?

- **A.** AWS Elastic Disaster Recovery.
- **B.** AWS Application Migration Service.
- **C.** AWS Backup.
- **D.** AWS Glue.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

AWS Elastic Disaster Recovery, the successor to CloudEndure Disaster Recovery, continuously replicates servers to a staging area in another Region and can launch recovery instances within minutes. AWS Backup restores from backups instead, Application Migration Service is for migrations, and AWS Glue is for data integration.
</details>

## Question #351

Which pricing model would result in maximum Amazon Elastic Compute Cloud (Amazon EC2) savings for a database server that must be online for one year?

- **A.** Spot Instance
- **B.** On-Demand Instance
- **C.** Partial Upfront Reserved Instance
- **D.** No Upfront Reserved Instance

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Paying part of a one-year Reserved Instance upfront earns a larger discount than paying nothing upfront, and both cost less than On-Demand for constant use. Spot Instances can be interrupted by AWS, so they do not suit a database server that must stay online.
</details>

## Question #352

Which of the following AWS Support plans provides access to only a limited set of AWS Trusted Advisor checks?

- **A.** Business Support+.
- **B.** Basic Support.
- **C.** Enterprise Support.
- **D.** Unified Operations.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Basic Support includes all checks in the Service Limits category and selected Security and Fault Tolerance checks. Business Support+, Enterprise Support and Unified Operations include the full set of Trusted Advisor checks.
</details>

## Question #353

A company has a MySQL database running on a single Amazon EC2 instance. The company now requires higher availability in the event of an outage. Which set of tasks would meet this requirement?

- **A.** Add an Application Load Balancer in front of the EC2 instance
- **B.** Configure EC2 Auto Recovery to move the instance to another Availability Zone
- **C.** Migrate to Amazon RDS and enable Multi-AZ
- **D.** Enable termination protection for the EC2 instance to avoid outages

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

With Multi-AZ, Amazon RDS keeps a synchronized standby in another Availability Zone and fails over to it automatically. A load balancer in front of one instance adds no redundancy, EC2 automatic recovery only moves the instance to a different host, and termination protection only prevents accidental termination.
</details>

## Question #354

A company has distributed its workload on both the AWS Cloud and some on-premises servers. What type of architecture is this?

- **A.** Virtual private network
- **B.** Virtual private cloud
- **C.** Hybrid cloud
- **D.** Private cloud

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

A hybrid cloud combines cloud resources with on-premises infrastructure, which matches a workload split between AWS and local servers. A virtual private network is only a way to connect the two, and a virtual private cloud is an isolated network inside AWS.
</details>

## Question #355

What does the AWS Health Dashboard provide? (Choose TWO)

- **A.** Detailed troubleshooting guidance to address AWS events impacting your resources.
- **B.** Health checks for Auto Scaling instances.
- **C.** Recommendations for Cost Optimization.
- **D.** A dashboard detailing vulnerabilities in your applications.
- **E.** Personalized view of AWS service health.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, E

The AWS Health Dashboard provides a personalized view of the performance and availability of the AWS services underlying your AWS resources. It also provides detailed troubleshooting guidance to address AWS events impacting your resources.
</details>

## Question #356

What can be used to automate and manage secure, well-architected, multi-account AWS environments?

- **A.** AWS shared responsibility model
- **B.** AWS Control Tower
- **C.** AWS Security Hub
- **D.** AWS Well-Architected Tool

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

AWS Control Tower sets up a multi-account environment, called a landing zone, based on best practices and applies controls across its accounts. Security Hub gathers security findings, and the Well-Architected Tool reviews workloads, but neither creates or governs accounts.
</details>

## Question #357

Your application has recently experienced significant global growth, and international users are complaining of high latency. What is the AWS characteristic that can help improve your international users’ experience?

- **A.** Elasticity.
- **B.** Global reach.
- **C.** Data durability.
- **D.** High availability.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Global reach is the AWS characteristic that improves the experience for international users by allowing you to deploy your application in multiple Regions around the world or use global edge locations (CloudFront) closer to users.
</details>

## Question #358

Which AWS container service removes the need for users to install, operate, and scale their own cluster management infrastructure?

- **A.** Amazon Elastic Container Registry (Amazon ECR)
- **B.** AWS Elastic Beanstalk
- **C.** Amazon Elastic Container Service (Amazon ECS)
- **D.** Amazon Elastic Block Store (Amazon EBS)

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Amazon ECS is a fully managed container orchestration service, so there is no cluster management software to install or operate. Amazon ECR stores container images, Elastic Beanstalk deploys applications, and Amazon EBS provides block storage.
</details>

## Question #359

Which actions represent best practices for using AWS IAM? (Choose two.)

- **A.** Configure a strong password policy
- **B.** Share the security credentials among users of AWS accounts who are in the same Region
- **C.** Use access keys to log in to the AWS Management Console
- **D.** Rotate access keys on a regular basis
- **E.** Avoid using IAM roles to delegate permissions

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, D

A strong password policy and regular rotation of access keys limit the damage from leaked credentials. Sharing credentials or avoiding roles goes against best practice, and access keys cannot be used to sign in to the console. AWS recommends temporary credentials over long-term access keys where possible.
</details>

## Question #360

What does AWS require before a customer runs a penetration test against its own Amazon EC2 instances?

- **A.** Open a support case and wait for approval
- **B.** No prior approval, because Amazon EC2 is a permitted service
- **C.** Request the penetration test from a technical account manager
- **D.** Obtain written consent from an AWS sales representative

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

AWS allows customers to run penetration tests against their own resources on permitted services, such as Amazon EC2, without prior approval. To test services that are not on the permitted list, customers must work with AWS Support or their account representative.
</details>

## Question #361

Which service stores objects, provides real-time access to those objects, and offers versioning and lifecycle capabilities?

- **A.** Amazon Glacier.
- **B.** AWS Storage Gateway.
- **C.** Amazon S3.
- **D.** Amazon EBS.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Amazon S3 is object storage with immediate access to objects, versioning to keep earlier copies, and lifecycle rules to move or expire data. Amazon Glacier is meant for archives that must be retrieved first, EBS provides block volumes, and Storage Gateway connects on-premises systems to cloud storage.
</details>

## Question #362

Which AWS service should be used for long-term, low-cost storage of data backups?

- **A.** Amazon RDS.
- **B.** Amazon S3 Glacier storage classes.
- **C.** AWS Snowball.
- **D.** Amazon EBS.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

The Amazon S3 Glacier storage classes are designed for rarely accessed, long-term data at a low cost. Amazon RDS is a database service, Snowball devices transfer data, and Amazon EBS provides block storage volumes for EC2 instances.
</details>

## Question #363

What is the framework created by AWS Professional Services that helps organizations design a road map to successful cloud adoption?

- **A.** AWS Secrets Manager.
- **B.** AWS WAF.
- **C.** AWS CAF.
- **D.** Amazon EFS.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

The AWS Cloud Adoption Framework (AWS CAF) helps organizations understand how cloud adoption transforms the way they work, and it provides structure to identify and address gaps in skills and processes.
</details>

## Question #364

Savings Plans are available for which of the following AWS compute services? (Choose TWO)

- **A.** AWS Batch.
- **B.** AWS Outposts.
- **C.** Amazon Lightsail.
- **D.** Amazon EC2.
- **E.** AWS Lambda.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D, E

Savings Plans provides significant savings on compute usage. They apply to Amazon EC2 and AWS Lambda (and Fargate).
</details>

## Question #365

In order to implement best practices when dealing with a “Single Point of Failure,” you should attempt to build as much automation as possible in both detecting and reacting to failure. Which of the following AWS services would help? (Choose TWO)

- **A.** ELB.
- **B.** Auto Scaling.
- **C.** Amazon Athena.
- **D.** ECR.
- **E.** Amazon EC2.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, B

Elastic Load Balancing (ELB) automatically distributes incoming traffic across multiple healthy targets, reacting to failures by redirecting traffic. Auto Scaling monitors your applications and automatically adjusts capacity to maintain steady, predictable performance, replacing failed instances automatically.
</details>

## Question #366

What is the connectivity option that uses Internet Protocol Security (IPSec) to establish encrypted connectivity between an on-premises network and the AWS Cloud?

- **A.** Internet Gateway.
- **B.** AWS IQ.
- **C.** AWS Direct Connect.
- **D.** AWS Site-to-Site VPN.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

AWS Site-to-Site VPN uses IPsec to establish an encrypted, secure connection between your on-premises network and your Amazon VPC over the public internet.
</details>

## Question #367

Which of the following are benefits of hosting infrastructure in the AWS Cloud? (Choose two.)

- **A.** There are no upfront commitments.
- **B.** AWS manages all security in the cloud.
- **C.** Users have the ability to provision resources on demand.
- **D.** Users have access to free and unlimited storage.
- **E.** Users have control over the physical infrastructure.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, C

In the AWS Cloud you can start resources whenever you need them and pay for usage without signing a long-term contract. Security is shared between AWS and the customer, storage is billed by usage rather than being free and unlimited, and AWS alone controls the physical infrastructure.
</details>

## Question #368

How can AWS enable a company to control expenses as an application's usage changes unpredictably?

- **A.** AWS will refund the cost difference if a customer moves to larger servers.
- **B.** The application can be built to scale up or down automatically as resources are needed
- **C.** Spot instances will automatically be used if the price is lower than on-demand instances.
- **D.** Amazon CloudWatch will automatically predict what resources are needed.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

An application that scales automatically adds resources when usage rises and releases them when it falls, so spending follows real demand. AWS does not refund the cost of moving to larger servers, and Spot Instances are used only when the customer requests them.
</details>

## Question #369

What are the change management tools that helps AWS customers audit and monitor all resource changes in their AWS environment? (Choose TWO)

- **A.** AWS CloudTrail.
- **B.** Amazon Comprehend.
- **C.** AWS Transit Gateway.
- **D.** AWS X-Ray.
- **E.** AWS Config.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, E

AWS CloudTrail tracks user activity and API calls for auditing. AWS Config records and evaluates the configurations of your AWS resources, allowing you to audit changes and ensure compliance.
</details>

## Question #370

Which of the following AWS services can be used as a compute resource? (Choose TWO)

- **A.** Amazon VPC.
- **B.** Amazon CloudWatch.
- **C.** Amazon S3.
- **D.** Amazon EC2.
- **E.** AWS Lambda.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D, E

Amazon EC2 (Elastic Compute Cloud) and AWS Lambda are both compute services. EC2 provides virtual servers, while Lambda allows you to run code without provisioning or managing servers (serverless compute).
</details>

## Question #371

One benefit of On-Demand Amazon Elastic Compute Cloud (Amazon EC2) pricing is:

- **A.** The ability to bid for a lower hourly cost.
- **B.** Paying a daily rate regardless of time used.
- **C.** Paying only for time used.
- **D.** Pre-paying for instances and paying a lower hourly rate.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

On-Demand Instances are billed only while they run, with no commitment, so short or unpredictable workloads cost nothing once stopped or terminated, apart from attached resources such as storage. Paying in advance for a lower rate describes Reserved Instances, and there is no flat daily rate.
</details>

## Question #372

Why does every AWS Region contain multiple Availability Zones?

- **A.** Multiple Availability Zones allows you to build resilient and highly available architectures.
- **B.** Multiple Availability Zones results in lower total cost compared to deploying in a single Availability Zone.
- **C.** Multiple Availability Zones allows for data replication and global reach.
- **D.** Multiple Availability Zones within a region increases the storage capacity available in that region.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Multiple Availability Zones (AZs) allow you to build resilient and highly available architectures. If one AZ fails, your application can continue to run in another AZ without interruption.
</details>

## Question #373

A Japanese company hosts their applications on Amazon EC2 instances in the Tokyo Region. The company has opened new branches in the United States, and the US users are complaining of high latency. What can the company do to reduce latency for the users in the US while minimizing costs?

- **A.** Applying the Amazon Connect latency-based routing policy.
- **B.** Registering a new US domain name to serve the users in the US.
- **C.** Building a new data center in the US and implementing a hybrid model.
- **D.** Deploying new Amazon EC2 instances in a Region located in the US.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

To reduce latency for users in a specific geographic location (like the US) while minimizing costs compared to building a new data center, the best approach is to deploy new Amazon EC2 instances in an AWS Region located in that geography (e.g., us-east-1 or us-west-1).
</details>

## Question #374

Which of the below options is true of Amazon Cloud Directory?

- **A.** Amazon Cloud Directory allows the organization of hierarchies of data across multiple dimensions.
- **B.** Amazon Cloud Directory enables the analysis of video and data streams in real time.
- **C.** Amazon Cloud Directory allows users to access AWS with their existing Active Directory credentials.
- **D.** Amazon Cloud Directory allows for registration and management of domain names.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Amazon Cloud Directory organizes objects into multiple hierarchies, for example by reporting structure, location and project. Analyzing video streams, signing in with Active Directory credentials and registering domain names are done with other AWS services. Cloud Directory is closed to new customers and reaches end of support on July 24, 2027.
</details>

## Question #375

A Cloud Practitioner needs to store data for 7 years to meet regulatory requirements. Which AWS service will meet this requirement at the LOWEST cost?

- **A.** Amazon S3 Standard
- **B.** AWS Snowball
- **C.** Amazon Redshift
- **D.** Amazon S3 Glacier Deep Archive

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

S3 Glacier Deep Archive is the lowest-cost S3 storage class, meant for data that is kept for years and rarely read. S3 Standard is priced for frequent access, Snowball devices transfer data, and Amazon Redshift is a data warehouse.
</details>

## Question #376

Which activity is a customer responsibility in the AWS Cloud according to the AWS shared responsibility model?

- **A.** Ensuring network connectivity from AWS to the internet.
- **B.** Patching and fixing flaws within the AWS Cloud infrastructure.
- **C.** Ensuring the physical security of cloud data centers.
- **D.** Ensuring Amazon EBS volumes are backed up.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Customers are responsible for their own data, which includes deciding when to back up EBS volumes, for example with snapshots. AWS handles security of the cloud: the physical data centers, patching the underlying infrastructure and the network that connects AWS to the internet.
</details>

## Question #377

Which of the following can be used to protect data at rest on Amazon S3? (Choose TWO)

- **A.** Versioning.
- **B.** Deduplication.
- **C.** Permissions.
- **D.** Decryption.
- **E.** Conversion.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, C

Permissions, such as bucket policies and IAM policies, prevent unauthorized access to stored objects, and versioning lets you recover objects that were overwritten or deleted. Decryption makes data readable rather than protecting it, and deduplication and conversion are not protection features.
</details>

## Question #378

Which AWS service can be used to track all user account changes within the AWS Management Console?

- **A.** AWS CloudTrail
- **B.** Amazon Simple Notification Service (Amazon SNS)
- **C.** VPC Flow Logs
- **D.** AWS CloudHSM

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

AWS CloudTrail records console and API activity, including who made each account change and when. Amazon SNS sends notifications, VPC Flow Logs record network traffic rather than user actions, and CloudHSM stores encryption keys.
</details>

## Question #379

Which of the following tasks can only be performed after signing in with AWS account root user credentials? (Choose two.)

- **A.** Closing a standalone AWS account
- **B.** Creating a new IAM policy
- **C.** Registering as a seller in the Reserved Instance Marketplace
- **D.** Attaching a role to an Amazon EC2 instance
- **E.** Generating access keys for IAM users

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, C

Closing a standalone AWS account and registering as a seller in the Reserved Instance Marketplace require root user credentials. Creating IAM policies, attaching roles to EC2 instances and generating access keys for IAM users can be done by any IAM identity with the right permissions.
</details>

## Question #380

Why is AWS more economical than traditional data centers for applications with varying compute workloads?

- **A.** Amazon Elastic Compute Cloud (Amazon EC2) costs are billed on a monthly basis.
- **B.** Customers retain full administrative access to their Amazon EC2 instances.
- **C.** Amazon EC2 instances can be launched on-demand when needed.
- **D.** Customers can permanently run enough instances to handle peak workloads.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

With EC2 you launch instances when demand rises and stop them when it falls, so you do not pay for idle capacity. A traditional data center must be sized for peak load all the time, and permanently running enough instances for the peak would repeat that waste.
</details>

## Question #381

Which AWS service would you use to obtain compliance reports and certificates?

- **A.** AWS Artifact.
- **B.** AWS Lambda.
- **C.** Amazon Inspector.
- **D.** AWS Certificate Manager.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

AWS Artifact is a self-service portal for downloading AWS compliance documents such as SOC and PCI reports and ISO certifications. AWS Certificate Manager deals with a different kind of certificate, the SSL/TLS certificates that secure websites, and Amazon Inspector scans workloads for vulnerabilities.
</details>

## Question #382

Which AWS service or feature helps restrict the AWS services, resources, and individual API actions the users and roles in each member account can access?

- **A.** Amazon Cognito
- **B.** AWS Organizations
- **C.** AWS Shield
- **D.** AWS Firewall Manager

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Restrict access member accounts: 'AWS Organizations' (SCPs).
</details>

## Question #383

Which design principles relate to performance efficiency in AWS? (Choose TWO)

- **A.** Build multi-region architectures to better serve global customers.
- **B.** Apply security at all layers.
- **C.** Implement strong Identity and Access controls.
- **D.** Use serverless architectures.
- **E.** Enable audit logging.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, D

Performance Efficiency principles include 'Use serverless architectures' (removes operational burden) and 'Build multi-region architectures' (improves latency for global users). Security principles would be 'Apply security at all layers'.
</details>

## Question #384

The Amazon S3 Glacier storage classes are suitable for storing [...] & [...]. (Choose TWO)

- **A.** Active archives.
- **B.** Dynamic websites’ assets.
- **C.** Long-term analytic data.
- **D.** Active databases.
- **E.** Cached data.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, C

The S3 Glacier storage classes are optimized for 'Active archives' (data that is accessed rarely but needs to be kept for long periods) and 'Long-term analytic data'. They are not for active databases or dynamic assets.
</details>

## Question #385

A company wants to focus on business activities instead of managing compute and capacity. Which AWS service can be used to automatically add or remove Amazon EC2 instances based on demand?

- **A.** Elastic Load Balancer.
- **B.** Amazon EC2 Auto Scaling.
- **C.** Amazon Route 53.
- **D.** Amazon CloudFront.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Amazon EC2 Auto Scaling launches or terminates instances according to demand and the scaling policies you set, so nobody has to manage capacity by hand. Elastic Load Balancing spreads traffic over the instances that already exist but does not add or remove any.
</details>

## Question #386

Which AWS feature should a customer leverage to achieve high availability of an application?

- **A.** AWS Direct Connect.
- **B.** Availability Zones.
- **C.** Data centers.
- **D.** Amazon Virtual Private Cloud (Amazon VPC).

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Availability Zones are isolated locations within a Region, so an application running in several of them keeps working if one fails. Customers cannot select individual data centers, a VPC provides network isolation, and Direct Connect provides a private link to AWS.
</details>

## Question #387

How can AWS customers track and avoid over-spending on underutilized reserved instances?

- **A.** Customers can add all AWS accounts to an AWS Organization, enable Consolidated Billing, and turn off Reserved Instance sharing.
- **B.** Customers can use Amazon Neptune to track and analyze their usage patterns, detect underutilized reserved instances, and then sell them on the Amazon EC2 Reserved Instance Marketplace.
- **C.** Customers can use the AWS Budgets service to track the reserved instances usage and set up alert notifications when their utilization drops below the threshold that they define.
- **D.** Customers can use Amazon CloudTrail to automatically check for unused reservations and get recommendations to reduce their bill.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

AWS Budgets allow you to set custom budgets to track your cost and usage from the simplest to the most complex use cases. You can set alerts (notifications) when your utilization of Reserved Instances drops below a defined threshold.
</details>

## Question #388

A customer is planning to move billions of images and videos to be stored on Amazon S3. The customer has approximately 60 Petabytes of data to move. Which of the following AWS services, before it was discontinued in 2024, was designed for a transfer of this size?

- **A.** Snowball.
- **B.** S3 Transfer Acceleration.
- **C.** Snowmobile.
- **D.** Amazon VPC.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

AWS Snowmobile was a truck-mounted data center that moved up to 100 PB per vehicle, so it suited 60 PB better than many Snowball devices. It has been discontinued. For new transfers, AWS recommends AWS DataSync online or AWS Data Transfer Terminal for physical transfer.
</details>

## Question #389

Which AWS Service can be used to register a new domain name?

- **A.** Amazon Personalize.
- **B.** Amazon Route 53.
- **C.** AWS KMS.
- **D.** AWS Config.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Amazon Route 53 is a highly available and scalable cloud Domain Name System (DNS) web service. It can be used to register new domain names, in addition to routing traffic.
</details>

## Question #390

Which tool can be used to monitor AWS service limits?

- **A.** AWS Total Cost of Ownership (TCO) Calculator
- **B.** AWS Trusted Advisor
- **C.** AWS Personal Health Dashboard
- **D.** AWS Cost and Usage report

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

AWS Trusted Advisor has a Service Limits category that checks usage against service quotas and warns when it gets close to them. The Cost and Usage Report covers billing data, and the AWS health dashboard shows service events that affect your resources.
</details>

## Question #391

Which AWS service provides the EASIEST way to set up and manage a secure, well-architected, multi-account AWS environment?

- **A.** AWS Control Tower.
- **B.** Amazon Macie.
- **C.** AWS Systems Manager Patch Manager.
- **D.** AWS Security Hub.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

AWS Control Tower automates the setup of a multi-account environment that follows best practices and keeps it governed with ready-made controls. Security Hub reports security findings, Macie discovers sensitive data in Amazon S3, and Patch Manager patches servers, so none of them builds an account structure.
</details>

## Question #392

What technology enables compute capacity to adjust as loads change?

- **A.** Load balancing.
- **B.** Automatic failover.
- **C.** Round robin.
- **D.** Auto Scaling.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Auto Scaling adds capacity when load increases and removes it when load drops. Load balancing, including the round robin method, only distributes requests across existing resources, and automatic failover switches to a standby after a failure without adjusting capacity to demand.
</details>

## Question #393

How can a company isolate the costs of production and non-production workloads on AWS?

- **A.** Create Identity and Access Management (IAM) roles for production and non-production workloads.
- **B.** Use different accounts for production and non-production expenses.
- **C.** Use Amazon EC2 for non-production workloads and other services for production workloads.
- **D.** Use Amazon CloudWatch to monitor the use of services.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Every AWS account has its own usage and charges, so running production and non-production in different accounts separates their costs cleanly. IAM roles control permissions rather than costs, and CloudWatch monitors resources without dividing the bill between environments.
</details>

## Question #394

Where can a customer find information about prohibited actions on AWS infrastructure?

- **A.** AWS Trusted Advisor
- **B.** AWS Identity and Access Management (IAM)
- **C.** AWS Billing Console
- **D.** AWS Acceptable Use Policy

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

The AWS Acceptable Use Policy describes what customers may not do with AWS services, such as illegal activity, sending spam or attacking other systems. Trusted Advisor gives best practice recommendations, and IAM controls what your own users are allowed to do.
</details>

## Question #395

What are the benefits of using the AWS Cloud for companies with customers in many countries around the world? (Choose two.)

- **A.** Companies can deploy applications in multiple AWS Regions to reduce latency.
- **B.** Amazon Translate automatically translates third-party website interfaces into multiple languages.
- **C.** Amazon CloudFront has multiple edge locations around the world to reduce latency.
- **D.** Amazon Comprehend allows users to build applications that can respond to user requests in many languages.
- **E.** Elastic Load Balancing can distribute application web traffic to multiple AWS Regions around the world, which reduces latency.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, C

Running applications in several Regions places them closer to users, and CloudFront serves content from edge locations around the world, so both reduce latency. Elastic Load Balancing distributes traffic within a single Region, and Amazon Translate does not automatically translate third-party websites.
</details>

## Question #396

Which AWS service or resource is serverless?

- **A.** AWS Lambda
- **B.** Amazon EC2 instances
- **C.** Amazon Lightsail
- **D.** Amazon Elastic Block Store (Amazon EBS)

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

AWS Lambda runs code without servers to provision or manage. Amazon EC2 and Amazon Lightsail provide virtual servers, and Amazon EBS provides storage volumes that attach to EC2 instances.
</details>

## Question #397

A company will be moving from an on-premises data center to the AWS Cloud. What would be one financial difference after the move?

- **A.** Moving from variable operational expense ( opex ) to upfront capital expense (capex).
- **B.** Moving from upfront capital expense (capex) to variable capital expense (capex).
- **C.** Moving from upfront capital expense (capex) to variable operational expense ( opex ).
- **D.** Elimination of upfront capital expense (capex) and elimination of variable operational expense ( opex ).

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

An on-premises data center needs large upfront purchases of hardware and facilities, which are capital expenses. In the cloud you pay for what you use as you use it, which is a variable operational expense. Operational costs do not disappear; they replace the upfront investment.
</details>

## Question #398

When should a company consider using Amazon EC2 Spot Instances? (Select TWO)

- **A.** For non-production applications.
- **B.** For stateful workloads.
- **C.** For applications that cannot have interruptions.
- **D.** For fault-tolerant flexible applications.
- **E.** For sensitive database applications.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, D

Spot Instances: 'For non-production applications' (A) (cost saving, interruption ok) and 'For fault-tolerant flexible applications' (D).
</details>

## Question #399

Where can users find a catalog of AWS-recognized providers of third-party security solutions?

- **A.** AWS Service Catalog
- **B.** AWS Marketplace
- **C.** AWS Quick Start
- **D.** AWS CodeDeploy

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

AWS Marketplace is a catalog of software and services from third-party sellers, including a wide range of security products that run on or integrate with AWS. AWS Service Catalog instead holds the products an organization has approved for its own users, and CodeDeploy automates application deployments.
</details>

## Question #400

Which benefits are included with the AWS Business Support+ plan? (Select TWO)

- **A.** 24/7 assistance by way of live chat or a telephone call.
- **B.** Support from a dedicated AWS Technical Account Manager.
- **C.** An unlimited number of cases and contacts.
- **D.** 15-minute response time for production system interruption cases.
- **E.** Annual operational reviews with AWS Solutions Architects.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, C

Business Support+ includes 24/7 phone, web and chat access to Cloud Support Engineers and an unlimited number of support cases. A designated Technical Account Manager and a 15-minute critical response time start with Enterprise Support.
</details>

## Question #401

Which AWS Service can be used to establish a dedicated, private network connection between AWS and your datacenter?

- **A.** AWS Direct Connect.
- **B.** Amazon CloudFront.
- **C.** AWS Snowball.
- **D.** Amazon Route 53.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

AWS Direct Connect provides a dedicated network connection from your premises to AWS. This private connection can reduce network costs, increase bandwidth throughput, and provide a more consistent network experience than internet-based connections.
</details>

## Question #402

Which of the following can help secure your sensitive data in Amazon S3? (Choose TWO)

- **A.** Delete the encryption keys once your data is encrypted.
- **B.** With AWS you do not need to worry about encryption.
- **C.** Use S3 server-side encryption.
- **D.** Encrypt the data prior to uploading it.
- **E.** Delete all IAM users that have access to S3.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C, D

Amazon S3 encrypts new objects at rest by default, and customers can choose AWS KMS keys for more control. Encrypting data before uploading it protects the data before it leaves your environment. Deleting the encryption keys would make the data unreadable.
</details>

## Question #403

Which of the following common IT tasks can AWS cover to free up company IT resources? (Select TWO)

- **A.** Patching databases software.
- **B.** Testing application releases.
- **C.** Backing up databases.
- **D.** Creating database schema.
- **E.** Running penetration tests.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, C

Managed database services such as Amazon RDS can patch the database software and take backups automatically, which frees staff for other work. Designing the schema, testing application releases and running penetration tests depend on the customer's own application, so they stay with the customer.
</details>

## Question #404

Which AWS service enables users to create copies of resources across AWS Regions?

- **A.** Amazon ElastiCache
- **B.** AWS CloudFormation
- **C.** AWS CloudTrail
- **D.** AWS Systems Manager

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Copy resources across Regions: 'AWS CloudFormation' (StackSets).
</details>

## Question #405

A company is using EC2 Instances to run their e-commerce site on the AWS platform. If the site becomes unavailable, the company will lose a significant amount of money for each minute the site is unavailable. Which design principle should the company use to minimize the risk of an outage?

- **A.** Least Privilege.
- **B.** Pilot Light.
- **C.** Fault Tolerance.
- **D.** Multi-threading.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

The 'Fault Tolerance' design principle aims to ensure that a system remains operational even if some of its components fail. By building a fault-tolerant system (e.g., using redundant components), the company can minimize the risk of a complete site outage.
</details>

## Question #406

AWS CloudFormation is designed to help the user:

- **A.** model and provision resources.
- **B.** update application code.
- **C.** set up data lakes.
- **D.** create reports for billing.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

CloudFormation lets you describe AWS resources in a template and then creates and updates them together as a stack, which makes environments repeatable. Data lakes are set up with AWS Lake Formation, and releasing new application code is the job of tools such as AWS CodeDeploy.
</details>

## Question #407

An organization runs many systems and uses many AWS products. Which of the following services enables them to control how each developer interacts with these products?

- **A.** AWS Identity and Access Management.
- **B.** Amazon RDS.
- **C.** Network Access Control Lists.
- **D.** Amazon EMR.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

AWS Identity and Access Management (IAM) enables you to securely control access to AWS services and resources. You can create and manage AWS users and groups, and use permissions to allow and deny their access to AWS resources.
</details>

## Question #408

Access keys in AWS Identity and Access Management (IAM) are used to:

- **A.** Log in to the AWS Management Console.
- **B.** Make programmatic calls to AWS through the AWS CLI, SDKs or APIs.
- **C.** Log in to Amazon EC2 instances.
- **D.** Encrypt data stored in Amazon S3.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

An access key consists of an access key ID and a secret access key that sign requests sent through the AWS CLI, SDKs or APIs. Signing in to the console uses a password or federated sign-in, logging in to EC2 instances typically uses a key pair, and encryption uses separate encryption keys.
</details>

## Question #409

Which of the Reserved Instance (RI) pricing models can change the attributes of the RI as long as the exchange results in the creation of RIs of equal or greater value?

- **A.** Dedicated RIs.
- **B.** Scheduled RIs.
- **C.** Convertible RIs.
- **D.** Standard RIs.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

'Convertible RIs' allow you to change attributes (instance family, OS, tenancy) as long as the value is equal or greater.
</details>

## Question #410

A company is considering moving its on-premises data center to AWS. What factors should be included in doing a Total Cost of Ownership (TCO) analysis? (Choose two.)

- **A.** Amazon EC2 instance availability
- **B.** Power consumption of the data center
- **C.** Labor costs to replace old servers
- **D.** Application developer time
- **E.** Database engine capacity

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B, C

A TCO analysis compares the full cost of running your own data center with the cost of AWS, so electricity and the labor needed to replace aging servers both count. EC2 instance availability and database engine capacity are technical characteristics, and developers are needed in either environment.
</details>

## Question #411

Which of the following are true regarding the languages that are supported on AWS Lambda? (Choose TWO)

- **A.** Lambda only supports Python and Node.js, but third party plugins are available to convert code in other languages to these formats.
- **B.** Lambda natively supports a number of programming languages such as Node.js, Python, and Java.
- **C.** Lambda is AWS’ proprietary programming language for microservices.
- **D.** Lambda doesn’t support programming languages; it is a serverless compute service.
- **E.** Lambda can support any programming language using an API.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B, E

Lambda provides managed runtimes for languages such as Node.js, Python and Java, and any other language can be supported by building a custom runtime that uses the Lambda runtime API. Lambda is a compute service, not a programming language, and no third-party code converter is needed.
</details>

## Question #412

Which of the following services gives you access to all AWS auditor-issued reports and certifications?

- **A.** AWS Artifact.
- **B.** AWS Config.
- **C.** Amazon CloudWatch.
- **D.** AWS CloudTrail.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

AWS Artifact provides access to security and compliance reports (SOC, PCI, ISO).
</details>

## Question #413

IT systems should be designed to reduce interdependencies, so that a change or failure in one component does not cascade to other components. This is an example of which principle of cloud architecture design?

- **A.** Scalability
- **B.** Loose coupling
- **C.** Automation
- **D.** Automatic scaling

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Loose coupling lets components interact through well-defined interfaces, such as queues or load balancers, so a failure or change in one does not spread to the rest. Scalability and automatic scaling concern capacity, and automation concerns replacing manual work.
</details>

## Question #414

Which AWS Service allows customers to download AWS SOC & PCI reports?

- **A.** AWS Well-Architected Tool.
- **B.** AWS Artifact.
- **C.** AWS Glue.
- **D.** Amazon Chime.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

AWS Artifact provides on-demand access to AWS' security and compliance reports (like SOC & PCI) and select online agreements.
</details>

## Question #415

Which AWS service can be used in the application deployment process?

- **A.** AWS AppSync
- **B.** AWS Batch
- **C.** AWS CodePipeline
- **D.** AWS DataSync

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

AWS CodePipeline automates the build, test and deploy stages of a release each time code changes. AWS AppSync provides GraphQL APIs, AWS Batch runs batch computing jobs, and AWS DataSync moves data between storage systems, so none of them manages a deployment process.
</details>

## Question #416

A company needs 24/7 phone, email, and chat access with a response time of less than 1 hour if a production system has a service interruption. Which AWS Support plan meets these requirements at the LOWEST cost?

- **A.** Basic.
- **B.** Developer.
- **C.** Business Support+.
- **D.** Enterprise.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Business Support+ is the lowest-cost plan with 24/7 phone, web, chat and email access, and it targets a response in under 1 hour when a production system is down. Basic Support has no technical support cases, and Enterprise Support also qualifies but costs more.
</details>

## Question #417

Which AWS Service offers an NFS file system that can be mounted concurrently from multiple EC2 instances?

- **A.** Amazon Elastic File System.
- **B.** Amazon DynamoDB.
- **C.** Amazon Elastic Block Store.
- **D.** AWS Storage Gateway.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Amazon Elastic File System (Amazon EFS) provides a simple, scalable, fully managed elastic NFS file system for use with AWS Cloud services and on-premises resources. It supports concurrent access from multiple EC2 instances.
</details>

## Question #418

There is a requirement to grant a DevOps team full administrative access to all resources in an AWS account. Who can grant them these permissions?

- **A.** AWS account owner.
- **B.** AWS technical account manager.
- **C.** AWS security team.
- **D.** AWS cloud support engineers.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

The 'AWS account owner' (Root User) or an existing admin can grant these permissions.
</details>

## Question #419

Which AWS service helps users meet contractual and regulatory compliance requirements for data security by using dedicated hardware appliances within the AWS Cloud?

- **A.** AWS Secrets Manager
- **B.** AWS CloudHSM
- **C.** AWS Key Management Service (AWS KMS)
- **D.** AWS Directory Service

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

AWS CloudHSM provides dedicated, single-tenant hardware security modules, which helps when regulations or contracts require keys to be held in hardware only you control. AWS KMS also protects keys with HSMs, but it is a multi-tenant managed service, and Secrets Manager stores credentials rather than providing hardware.
</details>

## Question #420

What are the connectivity options that can be used to build hybrid cloud architectures? (Choose TWO)

- **A.** AWS Artifact.
- **B.** AWS Cloud9.
- **C.** AWS Direct Connect.
- **D.** AWS CloudTrail.
- **E.** AWS VPN.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C, E

AWS Direct Connect (dedicated physical connection) and AWS Site-to-Site VPN (encrypted tunnel over internet) are the two primary connectivity options for building hybrid cloud architectures connecting on-premises to AWS.
</details>

## Question #421

What does Amazon ElastiCache provide?

- **A.** In-memory caching for read-heavy applications.
- **B.** An Ehcache compatible in-memory data store.
- **C.** An online software store that allows Customers to launch pre-configured software with just few clicks.
- **D.** A domain name system in the cloud.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Amazon ElastiCache is a fully managed in-memory caching service supporting flexible, real-time use cases. It helps improve application performance by alleviating database load through caching frequent queries.
</details>

## Question #422

Which of the following is a correct relationship between regions, Availability Zones, and edge locations?

- **A.** Data centers contain regions.
- **B.** Regions contain Availability Zones.
- **C.** Availability Zones contain edge locations.
- **D.** Edge locations contain regions.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

An AWS Region is a geographic area made up of multiple isolated Availability Zones, and each Availability Zone consists of one or more data centers. Edge locations are separate sites used mainly to deliver content close to users, so they neither contain Regions nor sit inside Availability Zones.
</details>

## Question #423

A company is building an application that requires the ability to send, store, and receive messages between application components. The company has another requirement to process messages in first-in, first-out (FIFO) order. Which AWS service should the company use?

- **A.** AWS Step Functions
- **B.** Amazon Simple Notification Service (Amazon SNS)
- **C.** Amazon Kinesis Data Streams
- **D.** Amazon Simple Queue Service (Amazon SQS)

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Amazon SQS stores messages between application components until they are processed, and its FIFO queues preserve the exact order in which messages are sent. Amazon SNS pushes messages to subscribers rather than holding them in a queue, Kinesis Data Streams is built for real-time streaming data, and Step Functions coordinates workflows.
</details>

## Question #424

Which AWS services can be used as infrastructure automation tools? (Choose two.)

- **A.** AWS CloudFormation
- **B.** Amazon CloudFront
- **C.** AWS Batch
- **D.** AWS Systems Manager
- **E.** Amazon QuickSight

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, D

AWS CloudFormation provisions infrastructure from templates, and AWS Systems Manager automates operational tasks such as patching and configuration across resources. CloudFront delivers content, AWS Batch runs batch jobs, and QuickSight provides business intelligence.
</details>

## Question #425

Which of the following is equivalent to a user name and password and is used to authenticate your programmatic access to AWS services and APIs?

- **A.** Instance Password.
- **B.** Key pairs.
- **C.** Access Keys.
- **D.** MFA.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Access Keys (consisting of an Access Key ID and a Secret Access Key) are long-term credentials for an IAM user. They are used to sign programmatic requests to the AWS CLI or AWS API (directly or using the SDK).
</details>

## Question #426

A company plans to migrate a large amount of archived data to AWS. The archived data must be maintained for a period of 5 years and must be retrievable within 5 hours of a request. What is the most cost-effective AWS storage service to use?

- **A.** Amazon S3 Glacier Flexible Retrieval.
- **B.** Amazon EFS.
- **C.** Amazon S3 Standard.
- **D.** Amazon EBS.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Amazon S3 Glacier Flexible Retrieval is the most cost-effective storage class for data archiving where retrieval times of several hours (Standard retrieval is 3-5 hours) are acceptable.
</details>

## Question #427

Which of the below is a best-practice when designing solutions on AWS?

- **A.** Invest heavily in architecting your environment, as it is not easy to change your design later.
- **B.** Use AWS reservations to reduce costs when testing your production environment.
- **C.** Automate wherever possible to make architectural experimentation easier.
- **D.** Provision a large compute capacity to handle any spikes in load

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

A best practice when designing solutions on AWS is to 'Automate wherever possible'. Automation allows you to build your infrastructure faster and more reliably, reducing manual effort and the risk of human error. It also makes architectural experimentation easier and safer.
</details>

## Question #428

How does AWS help customers achieve compliance in the cloud?

- **A.** It's not possible to meet regulatory compliance requirements in the Cloud.
- **B.** AWS applies the most common Cloud security standards, and is responsible for complying with customers’ applicable laws and regulations.
- **C.** AWS has many common assurance certifications such as ISO 9001 and ISO 27001.
- **D.** Many AWS services are assessed regularly to comply with local laws and regulations.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

AWS holds many certifications and attestations, such as ISO, SOC and PCI DSS, for its infrastructure, and customers can build on those controls. Customers remain responsible for complying with the laws and regulations that apply to them. The regular assessments cover AWS services against recognized standards, not every local law.
</details>

## Question #429

Which AWS characteristics make AWS cost effective for a workload with dynamic user demand? (Select TWO)

- **A.** High availability.
- **B.** Shared security model.
- **C.** Elasticity.
- **D.** Pay-as-you-go pricing.
- **E.** Reliability.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C, D

Cost effective for dynamic demand: 'Elasticity' (matching supply to demand) and 'Pay-as-you-go pricing'.
</details>

## Question #430

Which statement best describes the AWS Pay-As-You-Go pricing model?

- **A.** With AWS, you replace low upfront expenses with large variable payments.
- **B.** With AWS, you replace low upfront expenses with large fixed payments.
- **C.** With AWS, you replace large upfront expenses with low fixed payments.
- **D.** With AWS, you replace large capital expenses with low variable payments.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

With pay-as-you-go pricing you avoid buying data centers and servers up front and pay only for the resources you consume, so large capital expenses become variable payments that follow usage. The payments are not fixed, because they rise and fall with demand.
</details>

## Question #431

What best describes penetration testing?

- **A.** Testing your application’s response time from different locations.
- **B.** Testing your network to find security vulnerabilities that an attacker could exploit.
- **C.** Testing your instances to check for the unhealthy ones.
- **D.** Testing your software for bugs and errors.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Penetration testing simulates an attack on a network or application to find security weaknesses before a real attacker does. Measuring response time is performance testing, checking for unhealthy instances is health monitoring, and looking for software bugs is functional testing.
</details>

## Question #432

Which AWS Cost Governance best practice recommends refining workloads regularly to make the most of existing AWS resources and reduce costs?

- **A.** Tagging Enforcement.
- **B.** Architecture Optimization.
- **C.** Budgeting Processes.
- **D.** Resource Controls.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

'Architecture Optimization' (Right-sizing) is the process of refining workloads to reduce costs.
</details>

## Question #433

Which AWS service allows for effective cost management of multiple AWS accounts?

- **A.** AWS Organizations
- **B.** AWS Trusted Advisor
- **C.** AWS Direct Connect
- **D.** Amazon Connect

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

AWS Organizations manages multiple accounts centrally and provides consolidated billing, so all accounts share one bill and can combine usage for volume discounts. Trusted Advisor can suggest savings but does not group accounts or their billing, while Direct Connect is a network link and Amazon Connect is a contact center service.
</details>

## Question #434

An organization uses a hybrid cloud architecture to run their business. Which AWS service enables them to deploy their applications to any AWS or on-premises server?

- **A.** Amazon Kinesis.
- **B.** Amazon QuickSight.
- **C.** AWS CodeDeploy.
- **D.** Amazon Athena.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

AWS CodeDeploy is a deployment service that automates software deployments to a variety of compute services such as Amazon EC2, AWS Fargate, AWS Lambda, and your on-premises servers.
</details>

## Question #435

A user would like to encrypt data that is received, stored, and managed by AWS CloudTrail. Which AWS service will provide this capability?

- **A.** AWS Secrets Manager
- **B.** AWS Systems Manager
- **C.** AWS Key Management Service (AWS KMS)
- **D.** AWS Certificate Manager

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

CloudTrail integrates with AWS KMS, so log files can be encrypted with a KMS key that you control (SSE-KMS) instead of the default Amazon S3 managed encryption. Secrets Manager stores credentials, and Certificate Manager handles SSL/TLS certificates that protect data in transit.
</details>

## Question #436

Which of the following is a component of the AWS Global Infrastructure?

- **A.** Amazon Alexa.
- **B.** AWS Regions.
- **C.** Amazon Lightsail.
- **D.** AWS Organizations.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

The AWS Global Infrastructure is the physical footprint of AWS: Regions, the Availability Zones inside them, and edge locations. Amazon Lightsail and AWS Organizations are services that run on that infrastructure, and Alexa is a voice assistant.
</details>

## Question #437

The principle “design for failure and nothing will fail” is very important when designing your AWS Cloud architecture. Which of the following would help adhere to this principle? (Choose TWO)

- **A.** Multi-factor authentication.
- **B.** Availability Zones.
- **C.** Elastic Load Balancing.
- **D.** Penetration testing.
- **E.** Vertical Scaling.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B, C

To 'design for failure', you should use Availability Zones (deploying across multiple physical locations to withstand site failures) and Elastic Load Balancing (automatically distributing traffic to healthy instances and routing around failed ones).
</details>

## Question #438

Treating infrastructure as code in the AWS Cloud allows users to:

- **A.** automate migration of on-premises hardware to AWS data centers.
- **B.** let a third party automate an audit of the AWS infrastructure.
- **C.** turn over application code to AWS so it can run on the AWS infrastructure.
- **D.** automate the infrastructure provisioning process.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Infrastructure as code describes resources in templates or code, so environments can be created, updated and repeated automatically, for example with AWS CloudFormation. It does not move on-premises hardware, and it does not hand application code or audits over to AWS or a third party.
</details>

## Question #439

A company wants to provide one of its employees with access to Amazon RDS. The company also wants to limit the interaction to only the AWS CLI and AWS software development kits (SDKs). Which combination of actions should the company take to meet these requirements while following the principles of least privilege? (Choose two.)

- **A.** Create an IAM user and provide AWS Management Console access only.
- **B.** Create an IAM user and provide programmatic access only.
- **C.** Create an IAM role and provide AWS Management Console access only.
- **D.** Create an IAM policy with administrator access and attach it to the IAM user.
- **E.** Create an IAM policy with Amazon RDS access and attach it to the IAM user.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B, E

Programmatic access lets the user work through the AWS CLI and SDKs without console sign-in, and a policy limited to Amazon RDS grants only the permissions the job needs. Administrator access would break least privilege, and console access is the type of interaction the company wants to avoid.
</details>

## Question #440

Which AWS Service allows customers to create a template that programmatically defines policies and configurations of all AWS resources as code and so that the same template can be reused among multiple projects?

- **A.** AWS CloudFormation.
- **B.** AWS Config.
- **C.** AWS CloudTrail.
- **D.** AWS Auto Scaling.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

AWS CloudFormation allows you to use a template (code) to model and provision resources.
</details>

## Question #441

Which of the following is a component of the shared responsibility model managed entirely by AWS?

- **A.** Patching operating system software
- **B.** Encrypting data
- **C.** Enforcing multi-factor authentication
- **D.** Auditing physical data center assets

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

AWS owns and operates the data centers, so auditing physical assets is entirely its job. Encrypting data and enforcing multi-factor authentication are customer choices, and operating system patching depends on the service: for Amazon EC2, the customer patches the guest operating system.
</details>

## Question #442

Which AWS service can be used to privately store and manage versions of source code?

- **A.** AWS CodeBuild
- **B.** AWS CodeCommit
- **C.** AWS CodePipeline
- **D.** AWS CodeStar

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

AWS CodeCommit hosts private Git repositories, which store source code and keep its full version history. CodeBuild compiles and tests code, and CodePipeline automates release steps, but neither is a source repository. CodeStar was a project management tool that AWS shut down in July 2024.
</details>

## Question #443

Which AWS Support plan provides access to architectural and operational reviews, as well as 24/7 access to Senior Cloud Support Engineers through email, online chat, and phone?

- **A.** Basic
- **B.** Business Support+
- **C.** Developer
- **D.** Enterprise

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Enterprise Support adds a designated Technical Account Manager and reviews with AWS experts to the 24/7 technical support that Business Support+ also provides. Basic Support covers only account and billing questions.
</details>

## Question #444

Which task is AWS responsible for in the shared responsibility model for security and compliance?

- **A.** Granting access to individuals and services.
- **B.** Encrypting data in transit.
- **C.** Updating Amazon EC2 host firmware.
- **D.** Updating operating systems.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

AWS is responsible for the physical hosts and virtualization layer that run Amazon EC2, including host firmware. Customers patch the guest operating system on their instances, decide who gets access, and choose how to encrypt their data in transit.
</details>

## Question #445

How can a user protect against AWS service disruptions if a natural disaster affects an entire geographic area?

- **A.** Deploy applications across multiple Availability Zones within an AWS Region.
- **B.** Use a hybrid cloud computing deployment model within the geographic area.
- **C.** Deploy applications across multiple AWS Regions.
- **D.** Store application artifacts using AWS Artifact and replicate them across multiple AWS Regions.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Regions are separate geographic areas isolated from one another, so an application running in more than one Region can continue when a disaster affects a whole area. Multiple Availability Zones protect against data center failures but remain within one Region. AWS Artifact provides compliance reports, not application storage.
</details>

## Question #446

Which AWS service or feature is used to manage the keys used to encrypt customer data?

- **A.** AWS KMS.
- **B.** AWS Service Control Policies (SCPs).
- **C.** Multi-Factor Authentication (MFA).
- **D.** Amazon Macie.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

AWS Key Management Service (AWS KMS) makes it easy for you to create and manage cryptographic keys and control their use across a wide range of AWS services.
</details>

## Question #447

A user is planning to launch two additional Amazon EC2 instances to increase availability. Which action should the user take?

- **A.** Launch the instances across multiple Availability Zones in a single AWS Region.
- **B.** Launch the instances as EC2 Reserved Instances in the same AWS Region and the same Availability Zone.
- **C.** Launch the instances in multiple AWS Regions but in the same Availability Zone.
- **D.** Launch the instances as EC2 Spot Instances in the same AWS Region but in different Availability Zones.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Availability Zones are isolated from each other's failures, so instances spread across several zones keep the application running if one zone fails. Placing them in a single zone leaves one point of failure, Spot Instances can be interrupted, and an Availability Zone cannot span multiple Regions.
</details>

## Question #448

Which design principle is achieved by following the reliability pillar of the AWS Well-Architected Framework?

- **A.** Vertical scaling
- **B.** Manual failure recovery
- **C.** Testing recovery procedures
- **D.** Changing infrastructure manually

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Testing recovery procedures is a design principle of the reliability pillar: you simulate failures and confirm that the workload recovers as planned. The pillar also favors automatic recovery, horizontal scaling and managing change through automation, which rules out manual recovery, vertical scaling and manual infrastructure changes.
</details>

## Question #449

Which AWS service or feature requires an internet service provider (ISP) and a colocation facility to be implemented?

- **A.** AWS VPN
- **B.** Amazon Connect
- **C.** AWS Direct Connect
- **D.** Internet gateway

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

AWS Direct Connect is a dedicated physical connection made at a Direct Connect location, which is a colocation facility, often with the help of a network provider. AWS VPN runs over an existing internet connection and needs no colocation, and an internet gateway is simply a component attached to a VPC.
</details>

## Question #450

Which AWS feature or service can be used to capture information about incoming and outgoing traffic in an AWS VPC infrastructure?

- **A.** AWS Config
- **B.** VPC Flow Logs
- **C.** AWS Trusted Advisor
- **D.** AWS CloudTrail

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

VPC Flow Logs record information about the IP traffic going to and from network interfaces in a VPC, such as source, destination, port and whether it was accepted or rejected. CloudTrail records API calls rather than network traffic, and AWS Config tracks resource configurations.
</details>

## Question #451

Which AWS service is a managed NoSQL database?

- **A.** Amazon Redshift
- **B.** Amazon DynamoDB
- **C.** Amazon Aurora
- **D.** Amazon RDS for MariaDB

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Amazon DynamoDB is a fully managed NoSQL database that supports key-value and document data. Amazon Aurora and Amazon RDS for MariaDB are relational databases, and Amazon Redshift is a data warehouse queried with SQL.
</details>

## Question #452

Which statement is true regarding the AWS Shared Responsibility Model?

- **A.** Responsibilities vary depending on the services used.
- **B.** Security of the IaaS services is the responsibility of AWS.
- **C.** Patching the guest OS is always the responsibility of AWS.
- **D.** Security of the managed services is the responsibility of the customer.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

The AWS Shared Responsibility Model dictates that security responsibilities vary depending on the services used. For example, with Amazon EC2 (IaaS), the customer is responsible for the guest OS and application, while with Amazon S3 (managed service), AWS handles more of the infrastructure security.
</details>

## Question #453

A company offers professional services that help AWS customers design and improve their architectures on AWS. Which AWS program may support this company?

- **A.** APN Consulting Partners.
- **B.** AWS TAM.
- **C.** APN Technology Partners.
- **D.** AWS Professional Services.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

APN Consulting Partners, now called AWS Services Partners, are professional services firms that help customers design, build, migrate and manage workloads on AWS. Technology Partners provide software or hardware products, while AWS Professional Services is AWS's own consulting team.
</details>

## Question #454

Which of the following services will automatically scale with an expected increase in web traffic?

- **A.** AWS CodePipeline.
- **B.** Elastic Load Balancing.
- **C.** Amazon EBS.
- **D.** AWS Direct Connect.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Scale with web traffic: 'Elastic Load Balancing' automatically distributes incoming traffic and scales its own capacity.
</details>

## Question #455

Which of the following is true regarding the AWS availability zones and edge locations?

- **A.** Edge locations are located in separate Availability Zones worldwide to serve global customers.
- **B.** An availability zone exists within an edge location to distribute content globally with low latency.
- **C.** An Availability Zone is a geographic location where AWS provides multiple, physically separated and isolated edge locations.
- **D.** An AWS Availability Zone is an isolated location within an AWS Region, however edge locations are located in multiple cities worldwide.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

An Availability Zone is an isolated location of one or more data centers inside a Region. Edge locations are separate sites in many cities worldwide that cache and deliver content close to users, so neither one contains the other.
</details>

## Question #456

Which AWS services provide a user with connectivity between the AWS Cloud and on-premises resources? (Choose two.)

- **A.** AWS VPN
- **B.** Amazon Connect
- **C.** Amazon Cognito
- **D.** AWS Direct Connect
- **E.** AWS Managed Services

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, D

AWS VPN creates encrypted tunnels over the internet between an on-premises network and AWS, and AWS Direct Connect provides a dedicated private connection. Despite its name, Amazon Connect is a contact center service, and Amazon Cognito handles sign-in for application users.
</details>

## Question #457

Which AWS service allows users to identify the changes made to a resource over time?

- **A.** Amazon Inspector.
- **B.** AWS Config.
- **C.** AWS Service Catalog.
- **D.** AWS IAM.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

AWS Config records the configuration of supported resources and keeps a history, so you can see how a resource changed over time. Amazon Inspector scans for software vulnerabilities, Service Catalog manages approved products, and IAM controls access.
</details>

## Question #458

Using Amazon RDS falls under the shared responsibility model. Which of the following are customer responsibilities? (Choose TWO)

- **A.** Building the relational database schema.
- **B.** Performing backups.
- **C.** Managing the database settings.
- **D.** Patching the database software.
- **E.** Installing the database software.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, C

For Amazon RDS, the customer designs the database schema and manages database settings such as parameter groups. AWS installs and patches the database software and performs automated backups, although the customer chooses the backup retention period.
</details>

## Question #459

A company is piloting a new customer-facing application on Amazon Elastic Compute Cloud (Amazon EC2) for one month. What pricing model is appropriate?

- **A.** Reserved Instances
- **B.** Spot Instances
- **C.** On-Demand Instances
- **D.** Dedicated Hosts

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

On-Demand Instances have no long-term commitment, so the company pays only for the one-month pilot. Reserved Instances require a one-year or three-year term, Spot Instances can be interrupted and are risky for a customer-facing application, and Dedicated Hosts add cost for dedicated hardware that is not needed.
</details>

## Question #460

Which of the following S3 storage classes is most appropriate to host static assets for a popular e-commerce website with stable access patterns?

- **A.** S3 Standard-IA.
- **B.** S3 Intelligent-Tiering.
- **C.** S3 Glacier Deep Archive.
- **D.** S3 Standard.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

S3 Standard is the best choice for a popular e-commerce site (high frequency access, low latency required). Intelligent-Tiering is also good but Standard is default for 'stable high access'. Standard-IA is for infrequent. Glacier is for archive.
</details>

## Question #461

Availability Zones within a Region are connected over low-latency links. Which of the following is a benefit of these links?

- **A.** Create private connection to your data center.
- **B.** Achieve global high availability.
- **C.** Automate the process of provisioning new compute resources.
- **D.** Make synchronous replication of your data possible.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

The low-latency links between AZs allow for 'Synchronous replication of your data' (high availability databases) and making it possible to treat multiple AZs as a single logical data center.
</details>

## Question #462

Which of the following will enhance the security of access to the AWS Management Console? (Choose two.)

- **A.** AWS Secrets Manager
- **B.** AWS Certificate Manager
- **C.** AWS Multi-Factor Authentication (AWS MFA)
- **D.** Security groups
- **E.** Password policies

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C, E

Multi-factor authentication requires a second proof of identity at console sign-in, and password policies enforce strong passwords and regular rotation for IAM users. Security groups filter network traffic to resources such as EC2 instances, not console sign-ins, and Certificate Manager handles SSL/TLS certificates.
</details>

## Question #463

As part of the Enterprise support plan, who is the primary point of contact for ongoing support needs?

- **A.** AWS Identity and Access Management (IAM) user.
- **B.** Infrastructure Event Management (IEM) engineer.
- **C.** AWS Consulting Partners.
- **D.** Technical Account Manager (TAM).

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

A Technical Account Manager (TAM) is a designated technical point of contact who provides advocacy and guidance to help plan and build solutions using best practices. The TAM is a key benefit of the Enterprise Support plan.
</details>

## Question #464

Which AWS service or feature can be used to prevent SQL injection attacks?

- **A.** Security groups
- **B.** Network ACLs
- **C.** AWS WAF
- **D.** IAM policy

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

AWS WAF inspects web requests and can block those that match SQL injection patterns before they reach the application. Security groups and network ACLs filter by IP address, port and protocol without inspecting request content, and IAM policies control access to AWS resources.
</details>

## Question #465

What is one benefit and one drawback of buying a reserved EC2 instance? (Select TWO)

- **A.** Instances can be shut down by AWS at any time with no notification.
- **B.** Reserved instances require at least a one-year pricing commitment.
- **C.** There is no additional charge for using dedicated instances.
- **D.** Reserved instances provide a significant discount compared to on-demand instances.
- **E.** Reserved instances are best suited for periodic workloads.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B, D

Reserved Instances provide a significant discount (up to 72%) compared to On-Demand pricing (Benefit). However, they require a commitment of a one-year or three-year term (Drawback/Constraint), reducing flexibility if your needs change.
</details>

## Question #466

Distributing workloads across multiple Availability Zones supports which cloud architecture design principle?

- **A.** Implement automation.
- **B.** Design for agility.
- **C.** Design for failure.
- **D.** Implement elasticity.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Designing for failure means assuming that any component can fail and removing single points of failure. Running in several Availability Zones lets the workload continue if one zone goes down. Elasticity is about matching capacity to demand, which spreading across zones does not do by itself.
</details>

## Question #467

Which of the following are components of Amazon VPC? (Choose two.)

- **A.** Objects
- **B.** Subnets
- **C.** Buckets
- **D.** Internet gateways
- **E.** Access key

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B, D

Subnets divide a VPC's IP address range into sections where resources are placed, and an internet gateway lets resources in the VPC communicate with the internet. Buckets and objects belong to Amazon S3, and access keys are IAM credentials.
</details>

## Question #468

Which AWS service can be used to provide an on-demand, cloud-based contact center?

- **A.** AWS Direct Connect
- **B.** Amazon Connect
- **C.** AWS Support Center
- **D.** AWS Managed Services

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Amazon Connect (now Amazon Connect Customer) is a cloud contact center service that handles customer calls and chats without on-premises telephone systems. AWS Direct Connect is a dedicated network link, and AWS Support Center is where customers open support cases with AWS.
</details>

## Question #469

What is the AWS serverless service that allows you to run your applications without any administrative burden?

- **A.** Amazon LightSail.
- **B.** AWS Lambda.
- **C.** Amazon RDS instances.
- **D.** Amazon EC2 instances.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

AWS Lambda is a serverless compute service that runs your code in response to events and automatically manages the underlying compute resources for you, removing the administrative burden of managing servers.
</details>

## Question #470

Which AWS service would simplify migration of a database to AWS?

- **A.** AWS Storage Gateway
- **B.** AWS Database Migration Service (AWS DMS)
- **C.** Amazon Elastic Compute Cloud (Amazon EC2)
- **D.** Amazon AppStream 2.0

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

AWS DMS moves databases to AWS while the source database stays operational, which keeps downtime low, and it supports migration between the same or different database engines. Storage Gateway links on-premises applications to cloud storage, and EC2 only provides servers on which you would do the migration yourself.
</details>

## Question #471

What is a value proposition of the AWS Cloud?

- **A.** AWS is responsible for security in the AWS Cloud.
- **B.** No long-term contract is required.
- **C.** Provision new servers in days.
- **D.** AWS manages user applications in the AWS Cloud.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

AWS services can generally be used on demand and stopped at any time, so customers need no long-term contract. Servers are available in minutes rather than days, customers manage their own applications, and security in the cloud is the customer's responsibility while AWS secures the cloud itself.
</details>

## Question #472

Where can you store files in AWS? (Choose TWO)

- **A.** Amazon EFS.
- **B.** Amazon SNS.
- **C.** Amazon EBS.
- **D.** Amazon ECS.
- **E.** Amazon EMR.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, C

Amazon EFS (Elastic File System) provides file storage. Amazon EBS (Elastic Block Store) provides block-level storage (which appears as a disk drive). Both are used to store files (EBS via a filesystem). S3 is object storage (not strictly a file system, but stores files as objects).
</details>

## Question #473

Which of the following can be used to enable the Virtual Multi-Factor Authentication? (Choose TWO)

- **A.** Amazon Connect.
- **B.** AWS CLI.
- **C.** AWS Identity and Access Management (IAM).
- **D.** Amazon SNS.
- **E.** Amazon Virtual Private Cloud.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B, C

Virtual MFA can be enabled via the 'AWS CLI' or the 'AWS Identity and Access Management (IAM)' console. (You configure the user's MFA settings in IAM).
</details>

## Question #474

Which of the following EC2 instance purchasing options supports the Bring Your Own License (BYOL) model for almost every BYOL scenario?

- **A.** Dedicated Instances.
- **B.** Dedicated Hosts.
- **C.** On-demand Instances.
- **D.** Reserved Instances.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Amazon EC2 Dedicated Hosts allow you to use your eligible software licenses from vendors such as Microsoft and Oracle on Amazon EC2, so that you get the flexibility and cost-effectiveness of using your own licenses, but with the resiliency, simplicity and elasticity of AWS. This is often required for BYOL compliance.
</details>

## Question #475

Which of the following strategies help analyze costs in AWS?

- **A.** Using tags to group resources.
- **B.** Using AWS CloudFormation to automate the deployment of resources.
- **C.** Deploying resources of the same type in different regions.
- **D.** Configuring Amazon Inspector to automatically analyze costs and email reports.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Tags label resources by project, department or environment, and once activated as cost allocation tags they let you break down costs by those labels. CloudFormation automates deployment without analyzing spending, and Amazon Inspector looks for security vulnerabilities, not costs.
</details>

## Question #476

How can a company reduce its Total Cost of Ownership (TCO) using AWS?

- **A.** By minimizing large capital expenditures.
- **B.** By having no responsibility for third-party license costs.
- **C.** By having no operational expenditures.
- **D.** By having AWS manage applications.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

With AWS a company does not have to buy and refresh its own servers and data centers, which removes large up-front spending from its total cost of ownership. It still has operational expenses, still manages its own applications, and may still pay for third-party licenses.
</details>

## Question #477

Which of the following is an important architectural principle when designing cloud applications?

- **A.** Store data and backups in the same region.
- **B.** Design tightly coupled system components.
- **C.** Avoid multi-threading.
- **D.** Design for failure

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Designing for failure means expecting components to fail and building in redundancy and automatic recovery so that the application keeps working. Tight coupling spreads failures between components, and keeping data and backups in the same Region exposes both to the same regional event.
</details>

## Question #478

Which AWS service can be used to track unauthorized API calls?

- **A.** AWS Config
- **B.** AWS CloudTrail
- **C.** AWS Trusted Advisor
- **D.** Amazon Inspector

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

AWS CloudTrail records API calls with details such as who made the call, when, and from which IP address, including calls that were denied. AWS Config tracks resource configurations, Trusted Advisor gives best-practice recommendations, and Amazon Inspector scans for vulnerabilities.
</details>

## Question #479

Which of the following are advantages of AWS consolidated billing? (Select TWO)

- **A.** The ability to receive one bill for multiple accounts.
- **B.** Service limits increasing by default in all accounts.
- **C.** A fixed discount on the monthly bill.
- **D.** Potential volume discounts, as usage in all accounts is combined.
- **E.** The automatic extension of the master account’s AWS support plan to all accounts.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, D

Consolidated billing gives an organization one bill for all its accounts and combines their usage, which can qualify for volume pricing discounts. The discount is not a fixed amount, service quotas are not raised automatically, and a Support plan is not extended to all accounts automatically.
</details>

## Question #480

Under the AWS shared responsibility model, which of the following is the customer's responsibility?

- **A.** Patching guest OS and applications
- **B.** Patching and fixing flaws in the infrastructure
- **C.** Physical and environmental controls
- **D.** Configuration of AWS infrastructure devices

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

For services such as Amazon EC2, the customer controls the guest operating system and the applications on it, and so must patch them. AWS handles the layers underneath: physical and environmental controls, infrastructure flaws, and the configuration of its own infrastructure devices.
</details>

## Question #481

The financial benefits of using AWS are: (Select TWO)

- **A.** Reduced Total Cost of Ownership (TCO).
- **B.** Increased capital expenditure (capex).
- **C.** Reduced operational expenditure ( opex ).
- **D.** Deferred payment plans for startups.
- **E.** Business credit lines for startups.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, C

Moving to AWS lowers total cost of ownership because there is no data center hardware to buy and maintain, and lowers operating costs because you pay only for what you use and benefit from AWS economies of scale. AWS reduces capital expenditure rather than increasing it.
</details>

## Question #482

Which service enables customers to audit and monitor changes in AWS resources?

- **A.** AWS Trusted Advisor
- **B.** Amazon GuardDuty
- **C.** Amazon Inspector
- **D.** AWS Config

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

AWS Config continuously records resource configurations and can evaluate them against rules, which supports both change monitoring and auditing. Trusted Advisor recommends best practices, GuardDuty detects threats, and Amazon Inspector scans for vulnerabilities; none of them keeps a configuration history.
</details>

## Question #483

Which of the following makes it easier for you to categorize, manage and filter your resources?

- **A.** Amazon CloudWatch.
- **B.** AWS Service Catalog.
- **C.** AWS Directory Service.
- **D.** AWS Tagging.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

AWS Tagging allows you to assign metadata to resources, which helps in categorizing, filtering, and cost allocation.
</details>

## Question #484

Which of the following services have Distributed Denial of Service (DDoS) mitigation features? (Select TWO)

- **A.** AWS WAF.
- **B.** Amazon DynamoDB.
- **C.** Amazon EC2.
- **D.** Amazon CloudFront.
- **E.** Amazon Inspector.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, D

DDoS mitigation: 'AWS WAF' (Application layer) and 'Amazon CloudFront' (Edge layer, Shield integration).
</details>

## Question #485

Under the AWS shared responsibility model, customer responsibilities include which one of the following?

- **A.** Securing the hardware, software, facilities, and networks that run all products and services.
- **B.** Providing certificates, reports, and other documentation directly to AWS customers under NDA.
- **C.** Configuring the operating system, network, and firewall.
- **D.** Obtaining industry certifications and independent third-party attestations.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Customers secure what they run in the cloud, which includes configuring the guest operating system, network settings and firewalls such as security groups. AWS secures the hardware and facilities, obtains the independent certifications, and supplies compliance reports to customers.
</details>

## Question #486

Which features or services can be used to monitor costs and expenses for an AWS account? (Choose two.)

- **A.** AWS Cost and Usage report
- **B.** AWS product pages
- **C.** AWS Simple Monthly Calculator
- **D.** Billing alerts and Amazon CloudWatch alarms
- **E.** AWS Price List API

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, D

The AWS Cost and Usage Report gives detailed data on what the account has used and spent, and billing alerts with CloudWatch alarms notify you when estimated charges pass a threshold. Product pages, the Price List API and pricing calculators show prices or estimates, not actual spending.
</details>

## Question #487

You are planning to launch an advertising campaign over the coming weekend to promote a new digital product. It is expected that there will be heavy spikes in load during the campaign period, and you can’t afford any downtime. You need additional compute resources to handle the additional load. What is the most cost-effective EC2 instance purchasing option for this job?

- **A.** Savings Plans.
- **B.** Spot Instances.
- **C.** Reserved Instances.
- **D.** On-Demand Instances.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

For a short-term requirement (weekend campaign) with no interruptions, 'On-Demand Instances' are the most appropriate. Reserved Instances and Savings Plans require a one-year or three-year commitment, and Spot Instances can be interrupted.
</details>

## Question #488

To protect against data loss, you need to backup your database regularly. What is the most cost-effective storage option that provides immediate retrieval of your backups?

- **A.** Amazon S3 Glacier Deep Archive.
- **B.** Amazon S3 Standard-Infrequent Access.
- **C.** Amazon S3 Glacier Flexible Retrieval.
- **D.** Instance Store.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Amazon S3 Standard-Infrequent Access (S3 Standard-IA) is cost-effective for data accessed less frequently but requires rapid access (millisecond latency) when needed. S3 Glacier Flexible Retrieval and Deep Archive take minutes to hours, and an instance store is temporary.
</details>

## Question #489

A company wants to use Amazon Elastic Container Service (Amazon ECS) to run its containerized applications. For compliance reasons, the company wants to retain complete visibility and control over the underlying server cluster. Which Amazon ECS launch type will satisfy these requirements?

- **A.** EC2 launch type.
- **B.** Fargate launch type.
- **C.** Lightsail launch type.
- **D.** Lambda launch type.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

The 'EC2 launch type' allows you to manage the EC2 instances that form the cluster, giving you complete control over the operating system, patching, and networking.
</details>

## Question #490

A company needs to track resource changes using the API call history. Which AWS service can help the company achieve this goal?

- **A.** AWS Config.
- **B.** Amazon CloudWatch.
- **C.** AWS CloudTrail.
- **D.** AWS CloudFormation.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

AWS CloudTrail records AWS API calls for your account and delivers log files to you. This history enables security analysis, resource change tracking, and compliance auditing.
</details>

## Question #491

According to the AWS shared responsibility model, what is the sole responsibility of AWS?

- **A.** Application security
- **B.** Edge location management
- **C.** Patch management
- **D.** Client-side data

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Edge locations are part of the AWS Global Infrastructure, so AWS alone operates them. Patch management is shared, because AWS patches the infrastructure while customers patch their guest operating systems and applications. Application security and client-side data belong to the customer.
</details>

## Question #492

Which of the following are benefits of the AWS Cloud? (Choose two.)

- **A.** Unlimited uptime
- **B.** Elasticity
- **C.** Agility
- **D.** Colocation
- **E.** Capital expenses

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B, C

Elasticity lets resources grow and shrink with demand, and agility means new resources are available in minutes, so teams can experiment faster. AWS does not promise unlimited uptime, the cloud reduces capital expenses rather than offering them as a benefit, and colocation means renting space for your own hardware.
</details>

## Question #493

Under the AWS shared responsibility model, which of the following is a customer responsibility?

- **A.** Installing security patches for the Xen and KVM hypervisors
- **B.** Installing operating system patches for Amazon DynamoDB
- **C.** Installing operating system security patches for Amazon EC2 database instances
- **D.** Installing operating system security patches for Amazon RDS database instances

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Amazon EC2 gives customers control of the guest operating system, so they must patch it even when the instance runs a database. For managed services such as Amazon RDS and DynamoDB, AWS patches the operating system, and AWS always maintains the hypervisors.
</details>

## Question #494

What is an Availability Zone in AWS?

- **A.** One or more physical data centers
- **B.** A completely isolated geographic location
- **C.** One or more edge locations based around the world
- **D.** A data center location with a single source of power and networking

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

An Availability Zone is one or more discrete data centers with redundant power, networking and connectivity inside an AWS Region. It does not depend on a single source of power and networking, a separate geographic area describes a Region, and edge locations are a different type of site.
</details>

## Question #495

What is the AWS feature that provides an additional level of security above the default authentication mechanism of usernames and passwords?

- **A.** Encrypted keys.
- **B.** Email verification.
- **C.** AWS KMS.
- **D.** AWS MFA.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

AWS Multi-Factor Authentication (MFA) provides an extra layer of security on top of your username and password. You must provide a valid MFA code from a physical or virtual device to assume the authenticated identity.
</details>

## Question #496

Which AWS service can run Chef recipes to automate the configuration of EC2 instances?

- **A.** AWS Config.
- **B.** AWS Systems Manager.
- **C.** Auto Scaling.
- **D.** AWS CloudFormation.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

AWS Systems Manager State Manager can run Chef recipes on managed EC2 instances to keep them in a defined state. AWS Config records and evaluates configurations, Auto Scaling changes the number of instances, and CloudFormation provisions infrastructure from templates.
</details>

## Question #497

Migration Evaluator is used to:

- **A.** receive reports that break down AWS Cloud compute costs by duration, resource, or tags
- **B.** estimate savings when comparing the AWS Cloud to an on-premises environment
- **C.** estimate a monthly bill for the AWS Cloud resources that will be used
- **D.** enable billing alerts to monitor actual AWS costs compared to estimated costs

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Migration Evaluator builds a business case for migration by comparing on-premises usage with projected AWS costs. AWS Pricing Calculator estimates the monthly bill for planned resources, Cost Explorer breaks down existing costs, and AWS Budgets sends cost alerts.
</details>

## Question #498

A company has a 500 TB image repository that needs to be transported to AWS for processing. Which AWS service can import this data MOST cost-effectively?

- **A.** AWS Snowball
- **B.** AWS Direct Connect
- **C.** AWS VPN
- **D.** Amazon S3

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Shipping 500 TB on AWS Snowball devices avoids the long transfer time and network cost of sending it online. Direct Connect and VPN are network connections rather than import services, and Amazon S3 is the destination for the data, not the way to transport it.
</details>

## Question #499

Which of the following assist in identifying costs by department? (Choose two.)

- **A.** Using tags on resources
- **B.** Using multiple AWS accounts
- **C.** Using an account manager
- **D.** Using AWS Trusted Advisor
- **E.** Using Consolidated Billing

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, B

Tags label resources with a department name so costs can be grouped by that label, and giving each department its own AWS account separates its charges on the bill. Consolidated billing combines accounts into one bill but does not itself assign costs to departments, and Trusted Advisor only gives recommendations.
</details>

## Question #500

What is the Amazon ElastiCache service used for? (Choose TWO)

- **A.** Provide an in-memory data storage service.
- **B.** Reduce delivery costs using Edge Locations.
- **C.** Improve web application performance.
- **D.** Provide a Chef-compatible cache to speed up application response.
- **E.** Distribute requests to multiple instances.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, C

Amazon ElastiCache keeps frequently used data in memory, and reading from memory is faster than repeatedly querying a disk-based database, which speeds up web applications. Delivering content from edge locations is the job of CloudFront, and distributing requests across instances is the job of Elastic Load Balancing.
</details>

## Question #501

Which AWS service can be used to retrieve compliance reports on demand?

- **A.** AWS Secrets Manager
- **B.** AWS Artifact
- **C.** AWS Security Hub
- **D.** AWS Certificate Manager

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

AWS Artifact is a self-service portal where customers can download AWS compliance reports, such as SOC and ISO reports, whenever they need them. Security Hub gathers security findings about your own environment, Secrets Manager stores credentials, and Certificate Manager handles SSL/TLS certificates.
</details>

## Question #502

Which AWS service or feature can be used to call AWS Services from different programming languages?

- **A.** AWS Software Development Kit.
- **B.** AWS Command Line Interface.
- **C.** AWS CodeDeploy.
- **D.** AWS Management Console.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

The AWS Software Development Kit (SDK) allows you to interact with AWS services using your preferred programming language (like Python, Java, Node.js). It simplifies coding by providing libraries and APIs.
</details>

## Question #503

Which AWS service is used to pay AWS bills, and monitor usage and budget costs?

- **A.** AWS Billing and Cost Management.
- **B.** Consolidated billing.
- **C.** Amazon CloudWatch.
- **D.** Amazon QuickSight.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

AWS Billing and Cost Management is where you view and pay AWS bills, monitor usage and set budgets. Consolidated billing is only a feature that combines the bills of several accounts, CloudWatch monitors resources and applications, and QuickSight is a business analytics service.
</details>

## Question #504

You are facing a lot of problems with your current contact center. Which service provides a cloud-based contact center that can deliver a better service for your customers?

- **A.** Amazon Lightsail.
- **B.** Amazon Connect.
- **C.** AWS Direct Connect.
- **D.** AWS Elastic Beanstalk.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Amazon Connect is an easy-to-use omnichannel cloud contact center service.
</details>

## Question #505

Which AWS service delivers data, videos, applications, and APIs to users globally with low latency and high transfer speeds?

- **A.** Amazon Route 53.
- **B.** Amazon Connect.
- **C.** Amazon CloudFront.
- **D.** Amazon EC2.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Amazon CloudFront is the global Content Delivery Network (CDN) service.
</details>

## Question #506

What are some key design principles for designing public cloud systems? (Choose TWO)

- **A.** Reserved capacity instead of on demand.
- **B.** Loose coupling over tight coupling.
- **C.** Servers instead of managed services.
- **D.** Disposable resources instead of fixed servers.
- **E.** Multi-AZ deployments instead of multi-region deployments.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B, D

Design principles: 'Loose coupling over tight coupling' (reduces interdependencies) and 'Disposable resources instead of fixed servers' (immutable infrastructure/ephemeral nature of cloud).
</details>

## Question #507

You want to transfer 200 Terabytes of data from on-premises locations to the AWS Cloud, which of the following can do the job in a cost-effective way?

- **A.** AWS Snowmobile.
- **B.** AWS Import/Export.
- **C.** AWS DMS.
- **D.** AWS Snowball.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

AWS Snowball moves data on physical devices, so 200 TB can be transferred without the time and network cost of sending it online. Snowmobile was meant for far larger, multi-petabyte transfers and has been discontinued, and AWS DMS migrates databases.
</details>

## Question #508

Which service is used to ensure that messages between software components are not lost if one or more components fail?

- **A.** Amazon SQS.
- **B.** Amazon SES.
- **C.** AWS Direct Connect.
- **D.** Amazon Connect.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Amazon SQS (Simple Queue Service) is a fully managed message queuing service that enables you to decouple and scale microservices, distributed systems, and serverless applications. It ensures messages are not lost if a component fails by storing them in a queue until they are processed.
</details>

## Question #509

What is the AWS data warehouse service that supports a high level of query performance on large amounts of datasets?

- **A.** Amazon Redshift.
- **B.** Amazon Kinesis.
- **C.** Amazon DynamoDB.
- **D.** Amazon RDS.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Amazon Redshift is a fast, scalable data warehouse that makes it simple and cost-effective to analyze all your data across your data warehouse and data lake.
</details>

## Question #510

What is AWS Trusted Advisor?

- **A.** It is an AWS staff member who provides recommendations and best practices on how to use AWS.
- **B.** It is a network of AWS partners who provide recommendations and best practices on how to use AWS.
- **C.** It is an online tool with a set of automated checks that provides recommendations on cost optimization, performance, and security.
- **D.** It is another name for AWS Technical Account Managers who provide recommendations on cost optimization, performance, and security.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

AWS Trusted Advisor is an automated tool that inspects your AWS environment and recommends improvements in areas such as cost optimization, performance and security. It is not a person or a partner network: Technical Account Managers are AWS staff who come with higher-level Support plans.
</details>

## Question #511

Which Amazon EC2 pricing model offers the MOST significant discount when compared to On-Demand Instances?

- **A.** Partial Upfront Reserved Instances for a 1-year term
- **B.** All Upfront Reserved Instances for a 1-year term
- **C.** All Upfront Reserved Instances for a 3-year term
- **D.** No Upfront Reserved Instances for a 3-year term

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Reserved Instance discounts grow with the length of the commitment and the amount paid in advance, so a 3-year term paid entirely up front gives the largest saving of these choices. A 1-year term or a No Upfront payment lowers the commitment and therefore the discount.
</details>

## Question #512

A Cloud Practitioner is asked how to estimate the cost of using a new application on AWS. What is the MOST appropriate response?

- **A.** Inform the user that AWS pricing allows for on-demand pricing.
- **B.** Direct the user to the AWS Pricing Calculator for an estimate.
- **C.** Use Amazon QuickSight to analyze current spending on-premises.
- **D.** Use Amazon AppStream 2.0 for real-time pricing analytics.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

AWS Pricing Calculator is a free web tool that estimates the cost of planned AWS services before they are used. Knowing that On-Demand pricing exists does not give an estimate, and QuickSight and AppStream 2.0 (now WorkSpaces Applications) are analytics and application streaming services.
</details>

## Question #513

A customer needs to run a MySQL database that easily scales. Which AWS service should they use?

- **A.** Amazon Aurora.
- **B.** Amazon Redshift.
- **C.** Amazon DynamoDB.
- **D.** Amazon ElastiCache.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Amazon Aurora is a PostgreSQL and MySQL-compatible database that automatically scales storage.
</details>

## Question #514

A company has an AWS Enterprise Support plan. They want quick and efficient guidance with their billing and account inquiries. Which of the following should the company use?

- **A.** AWS Health Dashboard.
- **B.** AWS Support Concierge.
- **C.** AWS Customer Service.
- **D.** AWS Operations Support.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

The AWS Support Concierge is a feature of the Enterprise Support plan. It provides a primary point of contact for billing and account inquiries, helping large organizations manage their AWS billing and account structures efficiently.
</details>

## Question #515

Which Amazon RDS feature can be used to achieve high availability?

- **A.** Multiple Availability Zones
- **B.** Amazon Reserved Instances
- **C.** Provisioned IOPS storage
- **D.** Enhanced monitoring

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

An Amazon RDS Multi-AZ deployment keeps a standby in another Availability Zone and fails over to it automatically if the primary fails. Provisioned IOPS improves storage performance, Enhanced Monitoring provides operating system metrics, and Reserved Instances only reduce cost.
</details>

## Question #516

Your application requirements for CPU and RAM are changing in an unpredictable way. Which service can be used to dynamically adjust these resources based on load?

- **A.** Auto Scaling.
- **B.** ELB.
- **C.** Amazon Route53.
- **D.** Amazon Elastic Container Service.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

AWS Auto Scaling (specifically EC2 Auto Scaling) monitors your applications and automatically adjusts capacity to maintain steady, predictable performance at the lowest possible cost.
</details>

## Question #517

Which of the following allows an application running on an Amazon EC2 instance to securely write data to an Amazon S3 bucket without using long term credentials?

- **A.** Amazon Cognito
- **B.** AWS Shield
- **C.** AWS IAM role
- **D.** AWS IAM user access key

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

An IAM role attached to the EC2 instance gives the application temporary credentials that are rotated automatically, so no secret has to be stored on the instance. An IAM user access key is a long-term credential, Cognito handles sign-in for application users, and Shield protects against DDoS attacks.
</details>

## Question #518

A company's web application currently has tight dependencies on underlying components, so when one component fails the entire web application fails. Applying which AWS Cloud design principle will address the current design issue?

- **A.** Implementing elasticity, enabling the application to scale up or scale down as demand changes.
- **B.** Enabling several EC2 instances to run in parallel to achieve better performance.
- **C.** Focusing on decoupling components by isolating them and ensuring individual components can function when other components fail.
- **D.** Doubling EC2 computing resources to increase system fault tolerance.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Loose coupling isolates components, for example with queues or load balancers between them, so a failure in one does not bring down the rest. Adding EC2 capacity, running instances in parallel or scaling with demand improves performance but leaves the tight dependencies in place.
</details>

## Question #519

An AWS customer has used one Amazon Linux instance for 2 hours, 5 minutes and 9 seconds, and one SUSE Linux Enterprise Server (SLES) instance for 4 hours, 23 minutes and 7 seconds. How much time will the customer be billed for?

- **A.** 3 hours for the Linux instance and 5 hours for the SLES instance.
- **B.** 2 hours, 5 minutes and 9 seconds for the Linux instance and 4 hours, 23 minutes and 7 seconds for the SLES instance.
- **C.** 2 hours, 5 minutes and 9 seconds for the Linux instance and 5 hours for the SLES instance.
- **D.** 3 hours for the Linux instance and 4 hours, 23 minutes and 7 seconds for the SLES instance.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Amazon Linux instances are billed per second with a 60-second minimum, so the customer pays for exactly 2 hours, 5 minutes and 9 seconds. SUSE Linux Enterprise Server instances are billed by the full hour, so 4 hours, 23 minutes and 7 seconds rounds up to 5 hours.
</details>

## Question #520

What are the benefits of using the Amazon Relational Database Service? (Choose TWO)

- **A.** Lower administrative burden.
- **B.** Complete control over the underlying host.
- **C.** Resizable compute capacity.
- **D.** Scales automatically to larger or smaller instance types.
- **E.** Supports the document and key-value data structure.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, C

Amazon RDS provides 'Lower administrative burden' (managed service) and 'Scalability' (resizable compute capacity, read replicas). It does NOT give complete control over the underlying host.
</details>

## Question #521

A company has multiple data sources across the organization and wants to consolidate data into one data warehouse. Which AWS service can be used to meet this requirement?

- **A.** Amazon DynamoDB
- **B.** Amazon Redshift
- **C.** Amazon Athena
- **D.** Amazon QuickSight

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Amazon Redshift is a managed data warehouse that brings data from many sources together for large-scale SQL analytics. DynamoDB is a NoSQL database for applications, Athena queries data where it already sits in Amazon S3, and QuickSight visualizes data rather than storing it in a warehouse.
</details>

## Question #522

What does AWS Snowball provide? (Choose TWO)

- **A.** Built-in computing capabilities that allow customers to process data locally.
- **B.** A catalog of third-party software solutions that customers need to build solutions and run their businesses.
- **C.** A hybrid cloud storage between on-premises environments and the AWS Cloud.
- **D.** An Exabyte-scale data transfer service that allows you to move extremely large amounts of data to AWS.
- **E.** Secure transfer of large amounts of data into and out of the AWS.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, E

AWS Snowball is a petabyte-scale data transport solution that uses secure appliances to transfer large amounts of data into and out of the AWS Cloud. It addresses common challenges with large-scale data transfers including high network costs, long transfer times, and security concerns. Snowball Edge devices can also process data locally.
</details>

## Question #523

A developer needs to set up an SSL security certificate for a client's eCommerce website in order to use the HTTPS protocol. Which of the following AWS services can be used to deploy the required SSL server certificates? (Choose TWO)

- **A.** Amazon Route 53.
- **B.** AWS ACM.
- **C.** AWS Directory Service.
- **D.** AWS Identity & Access Management.
- **E.** AWS Data Pipeline.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B, D

AWS Certificate Manager (ACM) provisions, deploys and renews SSL/TLS certificates and is the recommended service. IAM can also store and deploy server certificates obtained from an external provider, mainly for Regions that ACM does not support. Route 53 is a DNS service and does not deploy certificates.
</details>

## Question #524

AWS supports which of the following methods to add security to Identity and Access Management (IAM) users? (Select TWO)

- **A.** Implementing Amazon Rekognition.
- **B.** Using AWS Shield-protected resources.
- **C.** Blocking access with Security Groups.
- **D.** Using Multi-Factor Authentication (MFA).
- **E.** Enforcing password strength and expiration.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D, E

Multi-factor authentication requires a second factor in addition to the password, and an IAM password policy can enforce password strength and expiration. Security groups filter network traffic rather than user sign-ins, Shield protects against DDoS attacks, and Rekognition analyzes images and video.
</details>

## Question #525

For managed services like Amazon DynamoDB, which of the below is AWS responsible for? (Choose TWO)

- **A.** Protecting credentials.
- **B.** Logging access activity.
- **C.** Patching the database software.
- **D.** Operating system maintenance.
- **E.** Creating access policies.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C, D

For managed services like DynamoDB, AWS is responsible for 'Operating system maintenance' (patching the OS) and 'Patching the database software' itself. The customer handles access policies (IAM) and data protection.
</details>

## Question #526

Users are reporting latency when connecting to a website with a global customer base. Which AWS service will improve the customer experience by reducing latency?

- **A.** Amazon CloudFront
- **B.** AWS Direct Connect
- **C.** Amazon EC2 Auto Scaling
- **D.** AWS Transit Gateway

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Amazon CloudFront is a content delivery network that caches content at edge locations close to viewers, so a global customer base gets faster responses. AWS Direct Connect links an on-premises network to AWS, and EC2 Auto Scaling adjusts capacity rather than shortening the distance to users.
</details>

## Question #527

What are the main differences between an IAM user and an IAM role in AWS? (Choose TWO)

- **A.** An IAM user is uniquely associated with only one person, however a role is intended to be assumable by anyone who needs it.
- **B.** An IAM user has permanent credentials associated with it, however a role has temporary credentials associated with it.
- **C.** IAM users are more cost effective than IAM roles.
- **D.** A role is uniquely associated with only one person, however an IAM user is intended to be assumable by anyone who needs it.
- **E.** An IAM user has temporary credentials associated with it, however a role has permanent credentials associated with it.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, B

An IAM user represents one specific person or application and can hold long-term credentials, such as a password or access keys. An IAM role is not tied to one person: any trusted identity that needs it can assume it and receives temporary credentials. IAM users and roles have no charge, so cost is not a difference.
</details>

## Question #528

Which statement best describes Elastic Load Balancing?

- **A.** It translates a domain name into an IP address using DNS.
- **B.** It distributes incoming application traffic across one or more Amazon EC2 instances.
- **C.** It collects metrics on connected Amazon EC2 instances.
- **D.** It automatically adjusts the number of Amazon EC2 instances to support incoming traffic.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Elastic Load Balancing spreads incoming application traffic across targets such as Amazon EC2 instances and sends requests only to healthy ones. Changing the number of instances is the job of EC2 Auto Scaling, collecting metrics belongs to Amazon CloudWatch, and DNS name resolution belongs to Amazon Route 53.
</details>

## Question #529

Which IAM entity can best be used to grant temporary access to your AWS resources?

- **A.** IAM Users.
- **B.** Key Pair.
- **C.** IAM Roles.
- **D.** IAM Groups.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

IAM Roles are designed to provide temporary security credentials. Unlike users who have long-term passwords or access keys, roles provide short-term credentials that rotate automatically.
</details>

## Question #530

Which AWS service is suitable for an event-driven workload?

- **A.** Amazon EC2
- **B.** AWS Elastic Beanstalk
- **C.** AWS Lambda
- **D.** Amazon Lumberyard

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

AWS Lambda runs code in response to events, such as an object upload to Amazon S3 or a message in a queue, and uses compute only while the code runs. Amazon EC2 and AWS Elastic Beanstalk typically keep instances running to wait for requests, so they suit event-driven work less well.
</details>

## Question #531

Which AWS services offer compute capabilities? (Choose two.)

- **A.** Amazon EC2
- **B.** Amazon S3
- **C.** Amazon Elastic Block Store (Amazon EBS)
- **D.** Amazon Cognito
- **E.** AWS Lambda

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, E

Amazon EC2 provides virtual servers, and AWS Lambda runs code without servers to manage, so both supply compute. Amazon S3 and Amazon EBS store data, and Amazon Cognito handles user sign-up, sign-in and access for applications.
</details>

## Question #532

One of the most important AWS best-practices to follow is the cloud architecture principle of elasticity. How does this principle improve your architecture’s design?

- **A.** By automatically scaling your on-premises resources based on changes in demand.
- **B.** By automatically scaling your AWS resources using an Elastic Load Balancer.
- **C.** By reducing interdependencies between application components wherever possible.
- **D.** By automatically provisioning the required AWS resources based on changes in demand.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Elasticity improves architecture design by automatically provisioning the required AWS resources based on changes in demand. This ensures that you have enough capacity to handle traffic spikes without paying for idle resources during low-traffic periods.
</details>

## Question #533

Which features and benefits does the AWS Organizations service provide? (Choose two.)

- **A.** Establishing real-time communications between members of an internal team
- **B.** Facilitating the use of NoSQL databases
- **C.** Providing automated security checks
- **D.** Implementing consolidated billing
- **E.** Enforcing the governance of AWS accounts

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D, E

AWS Organizations groups accounts under one management account, which receives a single consolidated bill. It also enforces governance centrally through organizational units and policies such as service control policies. Automated security checks come from services such as AWS Trusted Advisor or AWS Security Hub, not from Organizations itself.
</details>

## Question #534

The AWS Cost Management tools give users the ability to do which of the following? (Choose two.)

- **A.** Terminate all AWS resources automatically if budget thresholds are exceeded.
- **B.** Break down AWS costs by day, service, and linked AWS account.
- **C.** Create budgets and receive notifications if current or forecasted usage exceeds the budgets.
- **D.** Switch automatically to Reserved Instances or Spot Instances, whichever is most cost-effective.
- **E.** Move data stored in Amazon S3 to a more cost-effective storage class.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B, C

AWS Cost Explorer breaks down costs by dimensions such as day, service and linked account, and AWS Budgets sends notifications when actual or forecasted usage passes a set amount. These tools do not automatically terminate every resource, switch purchasing options or move Amazon S3 data between storage classes.
</details>

## Question #535

Which AWS security service protects applications from distributed denial of service attacks with always-on detection and automatic inline mitigations?

- **A.** Amazon Inspector.
- **B.** AWS Web Application Firewall (AWS WAF).
- **C.** Elastic Load Balancing (ELB).
- **D.** AWS Shield.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

AWS Shield is the managed service dedicated to DDoS protection, with always-on detection and automatic inline mitigation. AWS WAF filters web requests using rules, Amazon Inspector scans workloads for vulnerabilities, and Elastic Load Balancing distributes traffic.
</details>

## Question #536

A company is developing a mobile application and wants to allow users to use their Amazon, Apple, Facebook, or Google identities to authenticate to the application. Which AWS Service should the company use for this purpose?

- **A.** Amazon GuardDuty.
- **B.** Amazon Personalize.
- **C.** Amazon Cognito.
- **D.** AWS IAM.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Amazon Cognito user pools let application users sign in through social identity providers such as Google, Facebook, Amazon and Apple. AWS IAM controls access to AWS resources, GuardDuty detects threats, and Amazon Personalize provides recommendations.
</details>

## Question #537

A company is developing an application that will leverage facial recognition to automate photo tagging. Which AWS Service should the company use for facial recognition?

- **A.** Amazon Comprehend.
- **B.** AWS IAM.
- **C.** Amazon Polly.
- **D.** Amazon Rekognition.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Amazon Rekognition is a deep learning-based image and video analysis service that can identify objects, people, text, scenes, and activities, including facial recognition.
</details>

## Question #538

A company must store critical business data in Amazon S3 with a backup to another AWS Region. How can this be achieved?

- **A.** Use an Amazon CloudFront Content Delivery Network (CDN) to cache data globally
- **B.** Set up Amazon S3 cross-region replication to another AWS Region
- **C.** Enable S3 Versioning on the source bucket only
- **D.** Take Amazon S3 bucket snapshots and copy that data to another AWS Region

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

S3 Cross-Region Replication automatically copies objects to a bucket in another AWS Region. Versioning is required for replication but keeps the copies in the same bucket, CloudFront only caches content temporarily, and Amazon S3 has no bucket snapshot feature.
</details>

## Question #539

Which AWS service allows customers to purchase unused Amazon EC2 capacity at an often discounted rate?

- **A.** Reserved Instances
- **B.** On-Demand Instances
- **C.** Dedicated Instances
- **D.** Spot Instances

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Spot Instances run on spare Amazon EC2 capacity at a discount from On-Demand prices, but AWS can reclaim them when it needs the capacity back. Reserved Instances are discounted in return for a one-year or three-year commitment, not for using spare capacity.
</details>

## Question #540

What does AWS Service Catalog provide?

- **A.** It enables customers to quickly find descriptions and use cases for AWS services.
- **B.** It enables customers to explore the different catalogs of AWS services.
- **C.** It simplifies organizing and governing commonly deployed IT services.
- **D.** It allows developers to deploy infrastructure on AWS using familiar programming languages.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

AWS Service Catalog allows organizations to create and manage catalogs of IT services that are approved for use on AWS. It simplifies organizing and governing commonly deployed IT services.
</details>

## Question #541

A user is planning to migrate an application workload to the AWS Cloud. Which control becomes the responsibility of AWS once the migration is complete?

- **A.** Patching the guest operating system
- **B.** Maintaining physical and environmental controls
- **C.** Protecting communications and maintaining zone security
- **D.** Patching specific applications

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

AWS operates the data centers, so physical security, power, cooling and other environmental controls are its responsibility. The customer still patches the guest operating system and applications, and protects communications and network zones within its own workload.
</details>

## Question #542

Which of the following are benefits of using AWS Trusted Advisor? (Choose two.)

- **A.** Providing high-performance container orchestration
- **B.** Creating and rotating encryption keys
- **C.** Detecting underutilized resources to save costs
- **D.** Improving security by proactively monitoring the AWS environment
- **E.** Implementing enforced tagging across AWS resources

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C, D

AWS Trusted Advisor inspects an AWS environment against best practices. Its cost optimization checks find underutilized resources, and its security checks point out risks such as overly permissive security groups. Encryption keys are managed with AWS KMS, and container orchestration is provided by services such as Amazon ECS and Amazon EKS.
</details>

## Question #543

Which of the following approaches will help you eliminate human error and automate the process of creating and updating your AWS environment?

- **A.** Use Software test automation tools.
- **B.** Use AWS CodeDeploy to build and automate your AWS environment.
- **C.** Use code to provision and operate your AWS infrastructure.
- **D.** Migrate all of your applications to a dedicated host.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

To eliminate human error and automate environment creation, you should use 'Code to provision and operate your AWS infrastructure' (Infrastructure as Code), such as AWS CloudFormation.
</details>

## Question #544

Which long-term IAM credentials allow developers to access AWS services through the AWS CLI?

- **A.** API keys.
- **B.** Access keys.
- **C.** User names/Passwords.
- **D.** SSH keys.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

An access key ID and secret access key sign the requests that developers make through the AWS CLI. SSH keys are used to connect to servers. AWS now recommends temporary credentials, such as those from IAM Identity Center, where possible.
</details>

## Question #545

Which of the following deployment models enables customers to fully trade their capital IT expenses for operational expenses?

- **A.** On-premises
- **B.** Hybrid
- **C.** Cloud
- **D.** Platform as a service

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

With a cloud deployment, customers rent all of their IT resources as they use them, so spending on data centers and servers becomes an operating expense. On-premises and hybrid deployments still involve buying and maintaining some hardware, while platform as a service is a service model, not a deployment model.
</details>

## Question #546

Where should a company go to search software listings from independent software vendors to find, test, buy and deploy software that runs on AWS?

- **A.** AWS Marketplace.
- **B.** Amazon Lumberyard.
- **C.** AWS Artifact.
- **D.** Amazon CloudSearch.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

AWS Marketplace is a digital catalog where customers find, test, buy and deploy third-party software that runs on AWS, including products from independent software vendors. AWS Artifact provides AWS compliance reports and agreements, not software listings.
</details>

## Question #547

What tool enables customers without an AWS account to estimate costs for almost all AWS services?

- **A.** Cost Explorer
- **B.** TCO Calculator
- **C.** AWS Budgets
- **D.** AWS Pricing Calculator

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

AWS Pricing Calculator is a free public web tool that estimates the cost of planned AWS services without requiring an AWS account. Cost Explorer and AWS Budgets work with the costs and usage of an existing account, so they cannot help someone who does not have one.
</details>

## Question #548

What does AWS Shield Standard provide?

- **A.** WAF rules
- **B.** DDoS protection
- **C.** Identity and Access Management (IAM) permissions and access to resources
- **D.** Data encryption

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

AWS Shield Standard automatically protects all AWS customers against common network and transport layer DDoS attacks at no additional charge. Web request filtering rules are provided by AWS WAF, permissions by IAM, and key management for data encryption by AWS KMS.
</details>

## Question #549

Which load balancer types are available with Elastic Load Balancing (ELB)? (Choose two.)

- **A.** Public load balancers with AWS Application Auto Scaling capabilities
- **B.** F5 Big-IP and Citrix NetScaler load balancers
- **C.** Classic Load Balancers
- **D.** Cross-zone load balancers with public and private IPs
- **E.** Application Load Balancers

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C, E

Elastic Load Balancing offers Application, Network and Gateway Load Balancers, and Classic Load Balancers remain as the previous generation. F5 and Citrix products are third-party load balancers, and cross-zone load balancing is a feature rather than a load balancer type.
</details>

## Question #550

Which Amazon EC2 instance pricing model can provide discounts of up to 90%?

- **A.** Reserved Instances.
- **B.** On-Demand.
- **C.** Dedicated Hosts.
- **D.** Spot Instances.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Spot Instances use spare EC2 capacity and can cost up to 90% less than On-Demand, in exchange for the possibility of interruption. On-Demand Instances carry no discount, and the maximum Reserved Instance discount is lower and requires a one-year or three-year commitment.
</details>

## Question #551

A company has decided to migrate its Oracle database to AWS. Which AWS service can help achieve this without negatively impacting the functionality of the source database?

- **A.** AWS OpsWorks.
- **B.** AWS Database Migration Service.
- **C.** AWS Server Migration Service.
- **D.** AWS Application Discovery Service.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

AWS Database Migration Service (AWS DMS) helps you migrate databases to AWS quickly and securely. The source database remains fully operational during the migration, minimizing downtime to applications that rely on the database.
</details>

## Question #552

Which service should be used to estimate the costs of running a new project on AWS?

- **A.** AWS TCO Calculator
- **B.** AWS Pricing Calculator
- **C.** AWS Cost Explorer API
- **D.** AWS Budgets

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

AWS Pricing Calculator estimates the cost of planned AWS usage before anything is deployed. Cost Explorer analyzes the costs of existing usage, and AWS Budgets tracks spending against a threshold.
</details>

## Question #553

You are using several on-demand EC2 Instances to run your development environment. What is the best way to reduce your charges when these instances are not in use?

- **A.** Deleting all EBS volumes attached to the instances.
- **B.** You cannot minimize charges for on-demand instances.
- **C.** Terminating the instances.
- **D.** Stopping the instances.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

To stop paying for On-Demand EC2 instances that are not in use, you should 'Stop' them. While stopped, you don't pay for compute hours (though you still pay for EBS storage). Terminating them destroys them.
</details>

## Question #554

What is the AWS service that provides you the highest level of control over the underlying virtual infrastructure?

- **A.** Amazon Redshift.
- **B.** Amazon DynamoDB.
- **C.** Amazon EC2.
- **D.** Amazon RDS.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Amazon EC2 (Elastic Compute Cloud) provides the highest level of control over the underlying virtual infrastructure because it gives you full root/admin access to the operating system of the virtual server.
</details>

## Question #555

Which Amazon S3 storage class is optimized to provide access to data with lower resiliency requirements, but rapid access when needed such as duplicate backups?

- **A.** Amazon S3 Standard
- **B.** Amazon S3 Glacier Deep Archive
- **C.** Amazon S3 One Zone-Infrequent Access
- **D.** Amazon S3 Glacier

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Amazon S3 One Zone-Infrequent Access keeps data in a single Availability Zone, so it is less resilient but still gives millisecond access, which suits secondary backup copies that can be recreated. S3 Standard stores data across multiple Availability Zones, and S3 Glacier Deep Archive objects must be restored before they can be read.
</details>

## Question #556

Using Amazon EC2 falls under which of the following cloud computing models?

- **A.** Iaas & SaaS.
- **B.** IaaS.
- **C.** SaaS.
- **D.** PaaS.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Amazon EC2 is Infrastructure as a Service (IaaS). It provides virtualized computing resources (servers, networking, storage) over the internet, and you manage the OS and middleware.
</details>

## Question #557

What is the primary storage service used by Amazon RDS database instances?

- **A.** Amazon Glacier.
- **B.** Amazon EBS.
- **C.** Amazon EFS.
- **D.** Amazon S3.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Amazon EBS (Elastic Block Store) is the underlying storage service used by Amazon RDS database instances for database storage and logs.
</details>

## Question #558

Why are Serverless Architectures more economical than Server-based Architectures?

- **A.** Serverless Architectures use new powerful computing devices.
- **B.** With the Server-based Architectures, compute resources continue to run all the time but with serverless architecture, compute resources are only used when code is being executed.
- **C.** When you reserve serverless capacity, you will get large discounts compared to server reservation.
- **D.** With Serverless Architectures you have the ability to scale automatically up or down as demand changes.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Serverless architectures are economical because 'compute resources are only used when code is being executed' (you don't pay for idle servers).
</details>

## Question #559

Under the AWS shared responsibility model, which of the following activities are the customer’s responsibility? (Select TWO)

- **A.** Patching operating system components for Amazon Relational Database Server (Amazon RDS).
- **B.** Encrypting data on the client-side.
- **C.** Training the data center staff.
- **D.** Configuring Network Access Control Lists (ACL).
- **E.** Maintaining environmental controls within a data center.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B, D

Encrypting data on the client side and configuring network ACLs are controlled by the customer. Amazon RDS is a managed service, so AWS patches its operating system, and AWS also trains data center staff and maintains the environmental controls.
</details>

## Question #560

Which AWS support plan includes a dedicated Technical Account Manager?

- **A.** Developer.
- **B.** Enterprise.
- **C.** Business Support+.
- **D.** Basic.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Enterprise Support includes a designated Technical Account Manager who gives proactive guidance, and so does the higher Unified Operations plan. Business Support+ provides Cloud Support Engineers but no TAM, and Basic Support has no technical support.
</details>

## Question #561

Which solution provides the FASTEST application response times to frequently accessed data to users in multiple AWS Regions?

- **A.** AWS CloudTrail across multiple Availability Zones
- **B.** Amazon CloudFront to edge locations
- **C.** AWS CloudFormation in multiple regions
- **D.** A virtual private gateway over AWS Direct Connect

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Amazon CloudFront caches frequently requested content at edge locations near users, so repeat requests are answered without a trip to the origin Region. AWS CloudFormation deploys infrastructure and AWS CloudTrail records API activity, while AWS Direct Connect serves private connections from on-premises networks.
</details>

## Question #562

According to best practices, how should an application be designed to run in the AWS Cloud?

- **A.** Use tightly coupled components.
- **B.** Use loosely coupled components.
- **C.** Use infrequently coupled components.
- **D.** Use frequently coupled components.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Loosely coupled components interact through interfaces such as queues, load balancers or APIs, so a failure or change in one is less likely to affect the others, and each can scale independently. In a tightly coupled design, one failing component can bring down the rest.
</details>

## Question #563

Which AWS feature will reduce the customer’s total cost of ownership (TCO)?

- **A.** Shared responsibility security model.
- **B.** Single tenancy.
- **C.** Elastic computing.
- **D.** Encryption.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Reduce TCO: 'Elastic computing' (Pay for what you use, shut down when not needed).
</details>

## Question #564

Sarah has deployed an application in the Northern California (us-west-1) region. After examining the application’s traffic, she notices that about 30% of the traffic is coming from Asia. What can she do to reduce latency for the users in Asia?

- **A.** Replicate the current resources across multiple Availability Zones within the same region.
- **B.** Migrate the application to a hosting provider in Asia.
- **C.** Recreate the website content.
- **D.** Create a CDN using CloudFront, so that content is cached at Edge Locations close to and in Asia.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

To reduce latency for users in a distant region (Asia) accessing an application in the US, creating a CDN using Amazon CloudFront is the most effective solution. It caches content at Edge Locations near the Asian users.
</details>

## Question #565

Which AWS service would a customer use with a static website to achieve lower latency and high transfer speeds?

- **A.** AWS Lambda
- **B.** Amazon DynamoDB Accelerator
- **C.** Amazon Route 53
- **D.** Amazon CloudFront

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Amazon CloudFront caches the files of a static website at edge locations worldwide and delivers them from a location near each visitor, which lowers latency and raises transfer speeds. Amazon Route 53 resolves domain names but does not deliver content, and DynamoDB Accelerator caches only DynamoDB data.
</details>

## Question #566

A company is planning to use Amazon S3 and Amazon CloudFront to distribute its video courses globally. What tool can the company use to estimate the costs of these services?

- **A.** AWS Cost Explorer.
- **B.** AWS Pricing Calculator.
- **C.** AWS Budgets.
- **D.** AWS Cost & Usage Report.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

The 'AWS Pricing Calculator' allows you to estimate the costs of AWS services (like S3 and CloudFront) for a specific solution before you implement it.
</details>

## Question #567

How does AWS MOST effectively reduce computing costs for a growing start-up company?

- **A.** It provides on-demand resources for peak usage.
- **B.** It automates the provisioning of individual developer environments.
- **C.** It automates customer relationship management.
- **D.** It implements a fixed monthly computing budget.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Reduce costs startup: 'It provides on-demand resources for peak usage' (Elasticity/Pay-as-you-go).
</details>

## Question #568

Which is the MINIMUM AWS Support plan that provides technical support through phone calls?

- **A.** Enterprise.
- **B.** Business Support+.
- **C.** Developer.
- **D.** Basic.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Business Support+ is the lowest plan with 24/7 phone, web and chat access to Cloud Support Engineers. Basic Support covers only account and billing questions, and Developer Support offered technical support by email only.
</details>

## Question #569

A company is migrating an application that is running non-interruptible workloads for a three-year time frame. Which pricing construct would provide the MOST cost-effective solution?

- **A.** Amazon EC2 Spot Instances.
- **B.** Amazon EC2 Dedicated Instances.
- **C.** Amazon EC2 On-Demand Instances.
- **D.** Amazon EC2 Reserved Instances.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Reserved Instances offer a large discount for a one-year or three-year commitment, which matches a steady three-year workload that cannot be interrupted. Spot Instances can be reclaimed by AWS, On-Demand Instances carry no commitment discount, and Dedicated Instances address hardware isolation rather than cost.
</details>

## Question #570

Which of the following is the customer's responsibility when using Amazon RDS?

- **A.** Patching the operating system of underlying hardware
- **B.** Controlling traffic to and from the database through security groups
- **C.** Running backups that enable point-in-time recovery of a DB instance
- **D.** Replacing failed DB instances

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

The customer decides who can reach an Amazon RDS database by configuring its security groups. Because RDS is a managed service, AWS patches the underlying operating system, performs the automated backups used for point-in-time recovery, and replaces failed hardware.
</details>

## Question #571

Which of the following is NOT correct regarding Amazon EC2 On-demand instances?

- **A.** You have to pay a start-up fee when launching a new instance for the first time.
- **B.** The on-demand instances follow the AWS pay-as-you-go pricing model.
- **C.** With on-demand instances, no longer-term commitments or upfront payments are needed.
- **D.** When using on-demand Linux instances, you are charged per second based on an hourly rate.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

The statement 'You have to pay a start-up fee' is incorrect. On-Demand instances have no upfront costs, no long-term commitments, and you pay only for the compute capacity you use.
</details>

## Question #572

Which AWS service helps identify malicious or unauthorized activities in AWS accounts and workloads?

- **A.** Amazon Rekognition
- **B.** AWS Trusted Advisor
- **C.** Amazon GuardDuty
- **D.** Amazon CloudWatch

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Amazon GuardDuty continuously analyzes sources such as AWS CloudTrail events, VPC Flow Logs and DNS logs to detect malicious or unauthorized activity. AWS Trusted Advisor checks configurations against best practices, and Amazon CloudWatch monitors performance metrics and logs rather than specializing in threat detection.
</details>

## Question #573

What are the capabilities of AWS X-Ray? (Choose TWO)

- **A.** Automatically decouples application components.
- **B.** Facilitates tracking of user requests to identify application issues.
- **C.** Helps improve application performance.
- **D.** Deploys applications to Amazon EC2 instances.
- **E.** Deploys applications to on-premises servers.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B, C

AWS X-Ray 'Facilitates tracking of user requests' (tracing) to help identify issues and 'Helps improve application performance' by pinpointing bottlenecks.
</details>

## Question #574

For which auditing process does AWS have sole responsibility?

- **A.** AWS IAM policies.
- **B.** Physical security.
- **C.** Amazon S3 bucket policies.
- **D.** AWS CloudTrail Logs.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

AWS owns and operates the data centers, so it alone controls their physical security, and independent auditors assess it there. IAM policies, Amazon S3 bucket policies and the use of AWS CloudTrail logs are configured by customers in their own accounts, so auditing them involves the customer.
</details>

## Question #575

Which AWS service can be used to generate alerts based on an estimated monthly bill?

- **A.** AWS Config
- **B.** Amazon CloudWatch
- **C.** AWS X-Ray
- **D.** AWS CloudTrail

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Alerts based on estimated bill: 'Amazon CloudWatch' (Billing Alarms).
</details>

## Question #576

What is an advantage of deploying an application across multiple Availability Zones?

- **A.** There is a lower risk of service failure if a natural disaster causes a service disruption in a given AWS Region.
- **B.** The application will have higher availability because it can withstand a service disruption in one Availability Zone.
- **C.** There will be better coverage as Availability Zones are geographically distant and can serve a wider area.
- **D.** There will be decreased application latency that will improve the user experience.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Each Availability Zone has independent power, cooling and networking, so an application running in several zones can keep working when one of them is disrupted. All of the zones are in the same Region, so this does not protect against a Region-wide event or extend coverage to distant users.
</details>

## Question #577

Which requirement must be met for a member account to be unlinked from an AWS Organizations account?

- **A.** The linked account must be actively compliant with AWS System and Organization Controls (SOC).
- **B.** The payer and the linked account must both create AWS Support cases to request that the member account be unlinked from the organization.
- **C.** The member account must meet the requirements of a standalone account.
- **D.** The payer account must be used to remove the linked account from the organization.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

An account that leaves an organization to operate on its own must meet the requirements of a standalone account, such as having its own contact information and a valid payment method. No AWS Support case or SOC compliance is needed to leave.
</details>

## Question #578

A company wants to ensure its infrastructure is designed for fault tolerance and business continuity in the event of an environmental disruption that affects a single data center location within a Region. Which AWS infrastructure component should the company replicate across?

- **A.** Edge locations
- **B.** Availability Zones
- **C.** Regions
- **D.** Amazon Route 53

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Availability Zones are physically separated groups of data centers within a Region, designed so that a fire, flood or power failure in one does not affect the others. Replicating across Regions addresses Region-wide events, and edge locations only deliver content.
</details>

## Question #579

Which of the following is an AWS database service?

- **A.** Amazon Redshift
- **B.** Amazon Elastic Block Store (Amazon EBS)
- **C.** Amazon S3 Glacier
- **D.** AWS Snowball

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Database service: 'Amazon Redshift' (Data Warehouse is a DB service type).
</details>

## Question #580

What costs are included when comparing AWS Total Cost of Ownership (TCO) with on-premises TCO?

- **A.** Project management.
- **B.** Antivirus software licensing.
- **C.** Data center security.
- **D.** Software development.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

When comparing TCO, you include 'Data center security' costs (which are part of the 'Facilities' cost in on-prem, but included in AWS).
</details>

## Question #581

Each department within a company has its own independent AWS account and its own payment method. New company leadership wants to centralize departmental governance and consolidate payments. How can this be achieved using AWS services or features?

- **A.** Forward monthly invoices for each account. Then create IAM roles to allow cross-account access.
- **B.** Create a new AWS account. Then configure AWS Organizations and invite all existing accounts to join.
- **C.** Configure AWS Organizations in each of the existing accounts. Then link all accounts together.
- **D.** Use Cost Explorer to combine costs from all accounts. Then replicate IAM policies across accounts.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

A new account can act as the management account of an organization in AWS Organizations, and the existing accounts join by invitation. This gives leadership central policies and one consolidated bill. An account can belong to only one organization at a time, so creating a separate organization in each account would not unite them.
</details>

## Question #582

The elasticity of the AWS Cloud enables customers to save costs when compared to traditional hosting providers. What can AWS customers do to benefit from the elasticity of the AWS Cloud? (Choose TWO)

- **A.** Deploy your resources across multiple Availability Zones.
- **B.** Use Amazon EC2 Auto Scaling.
- **C.** Deploy your resources in another region.
- **D.** Use Elastic Load Balancing.
- **E.** Use Serverless Computing whenever possible.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B, E

To benefit from elasticity: 'Use Amazon EC2 Auto Scaling' (automatic resizing) and 'Use Serverless Computing' (inherent scaling).
</details>

## Question #583

Which of the following is an AWS managed Domain Name System (DNS) web service?

- **A.** Amazon Route 53.
- **B.** Amazon Neptune.
- **C.** Amazon SageMaker.
- **D.** Amazon Lightsail.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Amazon Route 53 is a managed DNS service that translates domain names into IP addresses and also offers domain registration, health checks and routing policies. Amazon Neptune is a graph database, Amazon SageMaker builds machine learning models, and Amazon Lightsail provides simple virtual private servers.
</details>

## Question #584

Which AWS service provides a quick and automated way to create and manage AWS accounts?

- **A.** AWS QuickSight
- **B.** Amazon Lightsail
- **C.** AWS Organizations
- **D.** Amazon Connect

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

AWS Organizations can create new member accounts from its console or through an API, and manages them centrally with organizational units and policies. Amazon Lightsail offers simple virtual servers, AWS QuickSight (now AWS Quick Sight) is a business intelligence service, and Amazon Connect is a contact center service.
</details>

## Question #585

Which AWS service gives users on-demand, self-service access to AWS compliance control reports?

- **A.** AWS Config
- **B.** Amazon GuardDuty
- **C.** AWS Trusted Advisor
- **D.** AWS Artifact

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

AWS Artifact is a self-service portal for downloading AWS compliance documents, such as SOC and ISO reports, and for managing agreements with AWS. AWS Config evaluates the configuration of a customer's own resources and does not supply AWS audit reports.
</details>

## Question #586

Which tool can be used to create alerts when the actual or forecasted cost of AWS services exceeds a certain threshold?

- **A.** Cost Explorer
- **B.** AWS Budgets
- **C.** AWS Cost and Usage Report
- **D.** AWS CloudTrail

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

AWS Budgets lets users set a cost or usage threshold and sends an alert when the actual or forecasted amount exceeds it. Cost Explorer is mainly for visualizing and analyzing spending, the AWS Cost and Usage Report supplies detailed billing data, and AWS CloudTrail records API activity.
</details>

## Question #587

Which of the AWS global infrastructure is used to cache copies of content for faster delivery to users across the globe?

- **A.** AWS Regions
- **B.** Availability Zones
- **C.** Edge locations
- **D.** Data centers

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Edge locations are sites around the world where Amazon CloudFront caches copies of content, so users receive it from a nearby point. Regions and Availability Zones host the origin workloads and are far fewer in number, so they are not the caching layer.
</details>

## Question #588

Which AWS services can be used to provide network connectivity between an on-premises network and a VPC? (Choose two.)

- **A.** Amazon Route 53
- **B.** AWS Direct Connect
- **C.** AWS Data Pipeline
- **D.** AWS VPN
- **E.** Amazon Connect

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B, D

AWS Direct Connect provides a dedicated private connection between an on-premises network and AWS, and AWS VPN creates encrypted tunnels to a VPC over the internet. Amazon Route 53 is a DNS service, and Amazon Connect is a contact center service despite its name.
</details>

## Question #589

What are the advantages of using Auto Scaling Groups for EC2 instances?

- **A.** Auto Scaling Groups caches the most recent responses at global edge locations to reduce latency and improve performance.
- **B.** Auto Scaling Groups scales EC2 instances in multiple Availability Zones to increase application availability and fault tolerance.
- **C.** Auto Scaling Groups scales EC2 instances across multiple regions to reduce latency for global users.
- **D.** Auto Scaling Groups distributes application traffic across multiple Availability Zones to enhance performance.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Auto Scaling Groups can scale EC2 instances across 'multiple Availability Zones' within a Region. This increases availability and fault tolerance because if one AZ fails, the ASG can launch instances in another.
</details>

## Question #590

Which of the following strategies helps protect your AWS root account?

- **A.** Delete root user access keys if you do not need them.
- **B.** Apply MFA for the root account and use it for all of your work.
- **C.** Access the root account only from your personal Mobile Phone.
- **D.** Only share your AWS account password or access keys with trusted persons.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

A critical strategy to protect the AWS root account is to 'Delete root user access keys'. You should rely on the password and MFA, and avoiding using the root account for daily tasks.
</details>

## Question #591

What does the AWS Pricing Calculator do?

- **A.** Compares on-premises costs to colocation environments
- **B.** Estimates monthly billing based on projected usage
- **C.** Estimates power consumption at existing data centers
- **D.** Estimates CPU utilization

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

AWS Pricing Calculator estimates the cost of AWS services from the configuration and usage you enter, before anything is deployed. It does not assess data center power consumption, colocation costs or CPU utilization.
</details>

## Question #592

Which feature enables users to sign into their AWS accounts with their existing corporate credentials?

- **A.** Federation.
- **B.** Access keys.
- **C.** IAM Permissions.
- **D.** WAF rules.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

'Federation' allows users to use existing corporate credentials (e.g., Active Directory) to access AWS accounts.
</details>

## Question #593

Which component of AWS global infrastructure does Amazon CloudFront use to ensure low-latency delivery?

- **A.** AWS Regions
- **B.** AWS edge locations
- **C.** AWS Availability Zones
- **D.** Amazon Virtual Private Cloud (Amazon VPC.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Amazon CloudFront serves cached content from AWS edge locations, which are spread across many cities, so requests travel a shorter distance. Regions and Availability Zones host the origin resources, and Amazon VPC is an isolated virtual network rather than a delivery site.
</details>

## Question #594

A company is planning to migrate an application from Amazon EC2 to AWS Lambda to use a serverless architecture. Which of the following will be the responsibility of AWS after migration? (Choose TWO)

- **A.** Application management.
- **B.** Capacity management.
- **C.** Access control.
- **D.** Operating system maintenance.
- **E.** Data management.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B, D

In a serverless environment like AWS Lambda, AWS manages the underlying 'Operating system maintenance' and 'Capacity management' (provisioning and scaling). The customer manages application code and data.
</details>

## Question #595

What is an advantage of using the AWS Cloud over a traditional on-premises solution?

- **A.** Users do not have to guess about future capacity needs.
- **B.** Users can utilize existing hardware contracts for purchases.
- **C.** Users can fix costs no matter what their traffic is.
- **D.** Users can avoid audits by using reports from AWS.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

In the AWS Cloud, capacity can be added or removed as demand changes, so users do not have to buy hardware based on forecasts that may prove wrong. Costs vary with usage rather than staying fixed, and AWS compliance reports support customer audits but do not replace them.
</details>

## Question #596

Which AWS service identifies security groups that allow unrestricted access to a user’s AWS resources?

- **A.** AWS Trusted Advisor.
- **B.** Amazon Inspector.
- **C.** Amazon CloudWatch.
- **D.** AWS CloudTrail.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

AWS Trusted Advisor checks for 'Security Groups - Specific Ports Unrestricted'.
</details>

## Question #597

Which of the below options are use cases of the Amazon Route 53 service? (Choose TWO)

- **A.** Point-to-point connectivity between an on-premises data center and AWS.
- **B.** Detects configuration changes in the AWS environment.
- **C.** DNS configuration and management.
- **D.** Manages global application traffic through a variety of routing types.
- **E.** Provides infrastructure security optimization recommendations.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C, D

Amazon Route 53 hosts and manages DNS records, and its routing policies, such as latency-based, geolocation, weighted and failover, direct users to suitable endpoints worldwide. Detecting configuration changes is done by AWS Config, and private connectivity to a data center is provided by AWS Direct Connect.
</details>

## Question #598

When granting permissions to applications running on Amazon EC2 instances, which of the following is considered best practice?

- **A.** Generate new IAM access keys every time you delegate permissions.
- **B.** Store the required AWS credentials directly within the application code.
- **C.** Use temporary security credentials (IAM roles) instead of long-term access keys.
- **D.** Do nothing; Applications that run on Amazon EC2 instances do not need permission to interact with other AWS services or resources.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Best practice for EC2 applications: Use 'temporary security credentials (IAM roles)' attached to the instance. Never store long-term access keys in code.
</details>

## Question #599

Which of the following AWS services scale automatically without your intervention? (Choose TWO)

- **A.** Amazon EC2.
- **B.** Amazon S3.
- **C.** AWS Lambda.
- **D.** Amazon EMR.
- **E.** Amazon EBS.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B, C

Amazon S3 scales automatically to store any amount of data. AWS Lambda scales automatically by running code in response to each trigger. EC2 and EBS do not scale automatically (EC2 needs Auto Scaling, EBS needs manual resizing or specific configurations).
</details>

## Question #600

Your company has a data store application that requires access to a NoSQL database. Which AWS database offering would meet this requirement?

- **A.** Amazon Aurora.
- **B.** Amazon DynamoDB.
- **C.** Amazon Elastic Block Store.
- **D.** Amazon Redshift.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Amazon DynamoDB is a fully managed, serverless, key-value NoSQL database designed to run high-performance applications at any scale. It is the correct choice for a NoSQL requirement.
</details>

## Question #601

A customer would like to design and build a new workload on AWS Cloud but does not have the AWS-related software technical expertise in-house. Which of the following AWS programs can a customer take advantage of to achieve that outcome?

- **A.** AWS Software Partners (formerly APN Technology Partners).
- **B.** AWS Marketplace.
- **C.** AWS Services Partners (formerly APN Consulting Partners).
- **D.** AWS Service Catalog.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

AWS Services Partners are professional services firms that design, build and manage workloads for customers without in-house expertise. Software Partners provide products, AWS Marketplace sells third-party software, and Service Catalog manages approved products within an organization.
</details>

## Question #602

What are AWS shared controls?

- **A.** Controls that are solely the responsibility of the customer based on the application they are deploying within AWS services.
- **B.** Controls that a customer inherits from AWS.
- **C.** Controls that apply to both the infrastructure layer and customer layers.
- **D.** Controls that the customer and AWS collaborate together upon to secure the infrastructure.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Shared Controls are controls which apply to both the infrastructure layer and customer layers, but in completely separate contexts or perspectives. For example, AWS provides the requirements for the infrastructure, and the customer must provide their own control implementation within their use of AWS services. Examples include Patch Management, Configuration Management, and Awareness & Training. They are not controls that both parties carry out jointly, because each side implements its own part.
</details>

## Question #603

A Cloud Practitioner needs a consistent and dedicated connection between AWS resources and an on-premises system. Which AWS service can fulfill this requirement?

- **A.** AWS Direct Connect
- **B.** AWS VPN
- **C.** Amazon Connect
- **D.** AWS Data Pipeline

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

AWS Direct Connect provides a dedicated network connection from an on-premises site to AWS, which gives more consistent performance than internet-based connections. AWS VPN encrypts traffic but normally runs over the public internet, so its performance can vary. Amazon Connect is a contact center service.
</details>

## Question #604

What should you consider when storing data in the S3 Glacier Flexible Retrieval or S3 Glacier Deep Archive storage classes?

- **A.** They only accept data in a compressed format.
- **B.** They can only be used to store frequently accessed data and data archives.
- **C.** They do not provide immediate retrieval of data.
- **D.** They must be attached to an EC2 instance to be able to store data.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

S3 Glacier Flexible Retrieval and S3 Glacier Deep Archive are designed for archives, and objects must be restored before they can be read, which takes minutes to hours. When archived data needs immediate access, S3 Glacier Instant Retrieval provides it.
</details>

## Question #605

How should a web application be deployed to ensure high availability in the AWS Cloud?

- **A.** Deploy multiple instances of the application in multiple Availability Zones.
- **B.** Deploy multiple instances of the application in a single Availability Zone.
- **C.** Deploy the application to a compute-optimized Amazon EC2 instance in a single Availability Zone.
- **D.** Deploy the application in one Amazon EC2 instance in an Auto Scaling group.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Running several instances in multiple Availability Zones keeps the application available when an instance or an entire zone fails. Several instances in one zone, or one compute-optimized instance, still depend on that single zone, and a lone instance in an Auto Scaling group causes downtime while it is being replaced.
</details>

## Question #606

Which AWS cloud architecture principle states that systems should reduce interdependencies?

- **A.** Scalability
- **B.** Services, not servers
- **C.** Removing single points of failure
- **D.** Loose coupling

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Loose coupling reduces interdependencies, so a change or failure in one component does not cascade to others; queues, load balancers and APIs are common ways to achieve it. Removing single points of failure is about adding redundancy, and scalability is about handling growth in load.
</details>

## Question #607

Based on the AWS Shared Responsibility Model, which of the following are the sole responsibility of AWS? (Choose TWO)

- **A.** Monitoring network performance.
- **B.** Installing software on EC2 instances.
- **C.** Creating hypervisors.
- **D.** Configuring Access Control Lists (ACLs).
- **E.** Hardware maintenance.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C, E

AWS is responsible for 'Security of the Cloud', which includes physical security (Data Centers, Hardware maintenance like replacing failed disks) and the underlying infrastructure (Compute, Storage, Database, Networking software) like creating hypervisors.
</details>

## Question #608

Which of the following are features of Amazon CloudWatch Logs? (Select TWO)

- **A.** Summaries by Amazon Simple Notification Service (Amazon SNS).
- **B.** Free Amazon Elasticsearch Service analytics.
- **C.** Provided at no charge.
- **D.** Real-time monitoring.
- **E.** Adjustable retention.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D, E

CloudWatch Logs options: 'Real-time monitoring' (of log data) and 'Adjustable retention' (store indefinitely or expire).
</details>

## Question #609

Which of the below options is true of Amazon VPC?

- **A.** Amazon VPC allows customers to control user interactions with all other AWS resources.
- **B.** AWS Customers have complete control over their Amazon VPC virtual networking environment.
- **C.** AWS is responsible for all the management and configuration details of Amazon VPC.
- **D.** Amazon VPC helps customers to review their AWS architecture and adopt best practices.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Amazon VPC (Virtual Private Cloud) gives customers 'complete control over their virtual networking environment', including IP ranges, subnets, route tables, and gateways.
</details>

## Question #610

Which of the following will impact the price paid for an EC2 instance? (Choose TWO)

- **A.** Instance type.
- **B.** The AWS Region where the instance is provisioned.
- **C.** Load balancing.
- **D.** Number of buckets.
- **E.** Number of private IPs.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, B

The price of an EC2 instance depends on its instance type and on the AWS Region where it runs. Load balancers are billed as a separate service, and the number of S3 buckets or private IP addresses does not change the instance price.
</details>

## Question #611

Which Amazon EC2 pricing option is best suited for applications with short-term, spiky, or unpredictable workloads that cannot be interrupted?

- **A.** Spot Instances
- **B.** Dedicated Hosts
- **C.** On-Demand Instances
- **D.** Reserved Instances

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

On-Demand Instances need no long-term commitment and are not reclaimed the way Spot Instances are, so they suit short, unpredictable work that must not be interrupted. Reserved Instances pay off for steady long-term usage, and Dedicated Hosts are aimed at licensing and compliance needs.
</details>

## Question #612

You have developed a web application targeting a global audience. Which of the following will help you achieve the highest redundancy and fault tolerance from an infrastructure perspective?

- **A.** There is no need to architect for these capabilities in AWS, as AWS is redundant by default.
- **B.** Deploy the application in a single Availability Zone.
- **C.** Deploy the application in multiple Availability Zones in a single AWS region.
- **D.** Deploy the application in multiple Availability Zones in multiple AWS regions.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Highest redundancy: 'Deploy the application in multiple Availability Zones in multiple AWS regions'. Multi-Region is more resilient than Multi-AZ (single region).
</details>

## Question #613

A user must meet compliance and software licensing requirements that state a workload must be hosted on a physical server. Which Amazon EC2 instance pricing option will meet these requirements?

- **A.** Dedicated Hosts
- **B.** Dedicated Instances
- **C.** Spot Instances
- **D.** Reserved Instances

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

A Dedicated Host is a physical server allocated to one customer, with visibility into its sockets and cores, so existing server-bound software licenses and compliance rules can be met. Dedicated Instances also run on hardware dedicated to one customer, but they do not give the same visibility and control over the physical server.
</details>

## Question #614

Performing operations as code is a design principle that supports which pillar of the AWS Well-Architected Framework?

- **A.** Performance efficiency
- **B.** Operational excellence
- **C.** Reliability
- **D.** Security

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Operational excellence covers running and monitoring systems and continually improving processes. Defining infrastructure and procedures as code limits human error and makes responses to events consistent. The reliability, security and performance efficiency pillars focus on recovery from failure, protection of data and systems, and efficient use of resources.
</details>

## Question #615

Which of the following is the customer’s responsibility under the AWS shared responsibility model?

- **A.** Patching underlying infrastructure
- **B.** Physical security
- **C.** Patching Amazon EC2 instances
- **D.** Patching network infrastructure

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Customer responsibility: 'Patching Amazon EC2 instances' (Guest OS & Applications).
</details>

## Question #616

A customer is seeking to store objects in their AWS environment and to make those objects downloadable over the internet. Which AWS Service can be used to accomplish this?

- **A.** Amazon EBS.
- **B.** Amazon EFS.
- **C.** Amazon S3.
- **D.** Amazon Instance Store.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Amazon S3 allows you to store objects and serve them directly over the internet (if public access is allowed), making them downloadable via URL.
</details>

## Question #617

What does Amazon CloudFront use to distribute content to global users with low latency?

- **A.** AWS Global Accelerator.
- **B.** AWS Regions.
- **C.** AWS Edge Locations.
- **D.** AWS Availability Zones.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Amazon CloudFront uses a global network of Edge Locations to cache content closer to end-users. This reduces latency by serving requests from the nearest edge location rather than the origin server.
</details>

## Question #618

AWS allows users to manage their resources using a web based user interface. What is the name of this interface?

- **A.** AWS CLI.
- **B.** AWS API.
- **C.** AWS SDK.
- **D.** AWS Management Console.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

The AWS Management Console is a web-based user interface that allows you to manage your AWS resources. It provides a graphical interface for most AWS services.
</details>

## Question #619

How do ELBs improve the reliability of your application?

- **A.** By distributing traffic across multiple S3 buckets.
- **B.** By replicating data to multiple availability zones.
- **C.** By creating database Read Replicas.
- **D.** By ensuring that only healthy targets receive traffic.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Elastic Load Balancers (ELBs) improve reliability by performing health checks on targets and ensuring that traffic is only routed to healthy instances, draining connections from unhealthy ones.
</details>

## Question #620

Which of the following are advantages of the AWS Cloud? (Choose two.)

- **A.** AWS manages the maintenance of the cloud infrastructure
- **B.** AWS manages the security of applications built on AWS
- **C.** AWS manages capacity planning for physical servers
- **D.** AWS manages the development of applications on AWS
- **E.** AWS manages cost planning for virtual servers

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, C

AWS maintains the facilities, hardware and network, and it plans the physical server capacity behind its services, so customers do not have to do either. Customers remain responsible for developing and securing their own applications and for managing what they spend on virtual servers.
</details>

## Question #621

How can a company separate costs for network traffic, Amazon EC2, Amazon S3, and other AWS services by department, so that every charge is attributed even when resources are not tagged?

- **A.** Add department-specific tags to each resource
- **B.** Create a separate VPC for each department
- **C.** Create a separate AWS account for each department
- **D.** Use AWS Organizations

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

An AWS account is the default boundary for cost allocation, so all charges in a department's account, including network traffic, belong to that department. Tags only attribute costs for resources that are tagged. A separate VPC does not separate costs, and AWS Organizations alone does not divide costs by department.
</details>

## Question #622

Which of the following should be taken into account when performing a TCO analysis regarding the costs of running an application on AWS VS on-premises? (Choose TWO)

- **A.** Labor and IT costs.
- **B.** Cooling and power consumption.
- **C.** Amazon EBS computing power.
- **D.** Software architecture.
- **E.** Software compatibility.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, B

TCO Analysis should include 'Labor and IT costs' (admin time, training) and 'Cooling and power consumption' (data center utilities) of the on-premises solution to compare against AWS.
</details>

## Question #623

A company has infrastructure hosted in an on-premises data center. They currently have an operations team that takes care of identity management. If they decide to migrate to the AWS cloud, which of the following services would help them perform the same role in AWS?

- **A.** AWS IAM.
- **B.** AWS Outposts.
- **C.** AWS Federation.
- **D.** Amazon Redshift.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

AWS IAM lets the operations team manage users, groups, roles and permissions that control who can access AWS resources, which matches their current identity management role. AWS Outposts brings AWS infrastructure on premises, Amazon Redshift is a data warehouse, and federation is a sign-in approach used with IAM rather than a separate service.
</details>

## Question #624

What is the main benefit of the AWS Storage Gateway service?

- **A.** It automates the process of building, maintaining, and running ETL jobs.
- **B.** It provides physical devices to migrate data from on premises to AWS.
- **C.** It allows integration of on-premises IT environments with Cloud Storage.
- **D.** It provides hardware-based key storage for regulatory compliance.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

AWS Storage Gateway gives on-premises applications access to cloud storage through standard interfaces such as file shares, volumes and virtual tapes, with data stored in AWS. ETL jobs are the role of AWS Glue, physical migration devices were the role of the AWS Snow Family, and hardware-based key storage is provided by AWS CloudHSM.
</details>

## Question #625

Which AWS Trusted Advisor check is available to all AWS users?

- **A.** Core checks
- **B.** All checks
- **C.** Cost optimization checks
- **D.** Fault tolerance checks

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Every AWS account can use the core Trusted Advisor checks, which cover service limits and selected security and fault tolerance items. The full set, including the cost optimization checks and the remaining fault tolerance checks, requires a paid support plan such as Business Support+ or Enterprise Support.
</details>

## Question #626

A company is concerned that they are spending money on underutilized compute resources in AWS. Which AWS feature will help ensure that their applications are automatically adding/removing EC2 compute capacity to closely match the required demand?

- **A.** AWS Elastic Load Balancer.
- **B.** AWS Budgets.
- **C.** AWS Auto Scaling.
- **D.** AWS Cost Explorer.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

AWS Auto Scaling monitors your applications and automatically adjusts capacity to maintain steady, predictable performance at the lowest possible cost. It adds or removes EC2 instances based on demand.
</details>

## Question #627

Which options does AWS make available for customers who want to learn about security in the cloud in an instructor-led setting? (Select TWO)

- **A.** AWS Trusted Advisor.
- **B.** AWS Online Tech Talks.
- **C.** AWS Blog.
- **D.** AWS Forums.
- **E.** AWS Classroom Training.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B, E

AWS Classroom Training is taught by instructors, and AWS Online Tech Talks are sessions presented by AWS experts that include live Q&A, so both offer learning led by a person. The AWS Blog and AWS Forums (now AWS re:Post) are read at one's own pace, and AWS Trusted Advisor is a best-practice checking tool.
</details>

## Question #628

After selecting an Amazon EC2 Dedicated Host reservation, which pricing option would provide the largest discount?

- **A.** No upfront payment
- **B.** Hourly on-demand payment
- **C.** Partial upfront payment
- **D.** All upfront payment

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

A Dedicated Host Reservation gives a discount in return for a term commitment, and paying the full amount upfront gives the largest one. Partial upfront and no upfront payments reduce the initial cost but save less overall, and hourly On-Demand payment involves no reservation discount.
</details>

## Question #629

Which of the following are examples of AWS-managed databases? (Choose TWO)

- **A.** Amazon Neptune.
- **B.** Amazon CloudSearch.
- **C.** Microsoft SQL Server on Amazon EC2.
- **D.** MySQL on Amazon EC2.
- **E.** Amazon RDS for MySQL.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, E

Managed databases include 'Amazon RDS for MySQL' and 'Amazon Neptune' (Graph DB managed). SQL on EC2 is self-managed.
</details>

## Question #630

Which AWS service, before it was discontinued in 2024, was designed to transport exabyte-scale datasets into AWS?

- **A.** AWS Batch
- **B.** AWS Snowball
- **C.** AWS Migration Hub
- **D.** AWS Snowmobile

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

AWS Snowmobile was a truck-mounted data center for exabyte-scale transfers, while Snowball devices handled terabytes to petabytes. Snowmobile has been discontinued. AWS Batch runs batch jobs, and AWS Migration Hub tracks migrations.
</details>

## Question #631

What features does AWS offer to help protect your data in the Cloud? (Choose TWO)

- **A.** Access control.
- **B.** Physical MFA devices.
- **C.** Data encryption.
- **D.** Unlimited storage.
- **E.** Load balancing.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, C

AWS offers 'Access control' (IAM, Security Groups, NACLs) and 'Data encryption' (KMS, S3 Encryption, etc.) to help you protect your data in the cloud.
</details>

## Question #632

How should a customer forecast the future costs for running a new web application?

- **A.** Amazon Aurora Backtrack.
- **B.** Amazon CloudWatch Billing Alarms.
- **C.** AWS Pricing Calculator.
- **D.** AWS Cost and Usage report.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

AWS Pricing Calculator estimates the cost of AWS services before they are used, so it suits a new application. The Cost and Usage Report covers usage that has already happened, billing alarms alert on current charges, and Aurora Backtrack rewinds a database.
</details>

## Question #633

Fault tolerance refers to:

- **A.** the ability of an application to accommodate growth without changing design
- **B.** how well and how quickly an application's environment can have lost data restored
- **C.** how secure your application is
- **D.** the built-in redundancy of an application's components

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Fault tolerance means a system keeps working when a component fails, which depends on redundant components being built in. Accommodating growth without a design change is scalability, and restoring lost data quickly is recoverability.
</details>

## Question #634

Why would an organization decide to use AWS over an on-premises data center? (Choose TWO)

- **A.** Free commercial software licenses.
- **B.** Free technical support.
- **C.** Elastic resources.
- **D.** On-site visits for auditing.
- **E.** Cost Savings.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C, E

Organizations choose AWS for 'Cost Savings' (turning capital expense into variable expense) and 'Elastic resources' (ability to scale up and down instantly).
</details>

## Question #635

Which of the following allows you to create new RDS instances? (Choose TWO)

- **A.** AWS CodeDeploy.
- **B.** AWS Quick Starts.
- **C.** AWS CloudFormation.
- **D.** AWS DMS.
- **E.** AWS Management Console.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C, E

You can create RDS instances using the 'AWS Management Console' (manual) or 'AWS CloudFormation' (automated IaC).
</details>

## Question #636

What is the AWS customer responsible for according to the AWS shared responsibility model?

- **A.** Physical access controls.
- **B.** Data encryption.
- **C.** Secure disposal of storage devices.
- **D.** Environmental risk management.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

According to the Shared Responsibility Model, the customer is responsible for 'Data encryption' (Client-side or Server-side configuration).
</details>

## Question #637

Which of the following is the responsibility of AWS?

- **A.** Setting up AWS Identity and Access Management (IAM) users and groups
- **B.** Physically destroying storage media at end of life
- **C.** Patching guest operating systems
- **D.** Configuring security settings on Amazon EC2 instances

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

AWS controls the data centers and the hardware in them, so it decommissions and destroys storage media securely. IAM users and groups, guest operating system patches and EC2 security settings are all under the customer's control, so they are customer responsibilities.
</details>

## Question #638

What is the recommended storage option when hosting an often-changing database on an Amazon EC2 instance?

- **A.** Amazon EBS.
- **B.** Amazon RDS.
- **C.** You can't run a database inside an Amazon EC2 instance.
- **D.** Amazon DynamoDB.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Amazon EBS (Elastic Block Store) is the recommended persistent block storage for use with EC2, suitable for databases.
</details>

## Question #639

What does the Amazon CloudFront service provide? (Choose TWO)

- **A.** Tracks user activity and APl usage.
- **B.** Increases application availability by caching at the edge.
- **C.** Enables faster disaster recovery.
- **D.** Stores archived data at very low costs.
- **E.** Delivers content to end users with low latency.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B, E

Amazon CloudFront 'Increases application availability' (caching) and 'Delivers content to end users with low latency' (Edge locations).
</details>

## Question #640

Which AWS service enables users to deploy infrastructure as code by automating the process of provisioning resources?

- **A.** Amazon GameLift
- **B.** AWS CloudFormation
- **C.** AWS Data Pipeline
- **D.** AWS Glue

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

AWS CloudFormation provisions resources from a template that describes the infrastructure as code, so environments can be created and updated in a repeatable way. AWS Glue and AWS Data Pipeline move and transform data, and Amazon GameLift (now Amazon GameLift Servers) hosts multiplayer game servers.
</details>

## Question #641

Which tool can be used to identify scheduled changes to the AWS infrastructure?

- **A.** AWS Health Dashboard
- **B.** AWS Trusted Advisor
- **C.** Billing Dashboard
- **D.** AWS Config

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

The AWS Health Dashboard shows events that affect your account, including scheduled changes and planned maintenance. Trusted Advisor gives best-practice recommendations, the Billing Dashboard shows costs, and AWS Config records changes to your own resources.
</details>

## Question #642

Which of the following inspects AWS environments to find opportunities that can save money for users and also improve system performance?

- **A.** AWS Cost Explorer.
- **B.** AWS Trusted Advisor.
- **C.** Consolidated billing.
- **D.** Detailed billing.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

AWS Trusted Advisor inspects an AWS environment and recommends ways to save money, improve performance and availability, and close security gaps. Cost Explorer analyzes cost and usage, while consolidated and detailed billing deal with charges, so none of them checks system performance.
</details>

## Question #643

Which of the following are important design principles you should adopt when designing systems on AWS? (Choose TWO)

- **A.** Always use Global Services in your architecture rather than Regional Services.
- **B.** Always choose to pay as you go.
- **C.** Treat servers as fixed resources.
- **D.** Automate wherever possible.
- **E.** Remove single points of failure.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D, E

Key design principles for cloud architecture include 'Automate wherever possible' (to increase speed and consistency) and 'Remove single points of failure' (to achieve high availability and fault tolerance).
</details>

## Question #644

Which statement is true in relation to the security of Amazon EC2?

- **A.** You should use instance store volumes to store login data.
- **B.** You should regularly patch the operating system and applications on your EC2 instances.
- **C.** You should deploy critical components of your application in the Availability Zone that you trust.
- **D.** You can track all API calls using Amazon Athena.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Security of EC2: You (customer) are responsible for 'Regularly patch the operating system and applications' (Shared Responsibility Model).
</details>

## Question #645

Within the AWS shared responsibility model, who is responsible for security and compliance?

- **A.** The customer is responsible.
- **B.** AWS is responsible.
- **C.** AWS and the customer share responsibility.
- **D.** AWS shares responsibility with the relevant governing body.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Security and compliance are divided between both parties. AWS protects the infrastructure that runs its services, and the customer secures what they put on it, such as data, access permissions and guest operating systems. Neither side carries the whole responsibility, and governing bodies are not part of the model.
</details>

## Question #646

Which methods can be used to identify AWS costs by departments? (Choose two.)

- **A.** Enable multi-factor authentication for the AWS account root user.
- **B.** Create separate accounts for each department.
- **C.** Use Reserved Instances whenever possible.
- **D.** Use tags to associate each instance with a particular department.
- **E.** Pay bills using purchase orders.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B, D

A separate account for each department keeps its charges apart, and tags let costs be grouped by department when several departments share an account. Reserved Instances can lower costs and purchase orders are a way to handle payment, but neither shows which department used the resources.
</details>

## Question #647

Which statement is correct with regards to AWS service limits? (Choose TWO)

- **A.** You can contact AWS support to increase the service limits.
- **B.** Each IAM user has the same service limit.
- **C.** There are no service limits on AWS.
- **D.** You can use the AWS Trusted Advisor to monitor your service limits.
- **E.** The Amazon Simple Email Service is responsible for sending email notifications when usage approaches a service limit.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, D

A: You can contact AWS support to increase service limits (now called quotas) for many services. D: AWS Trusted Advisor allows you to check your service usage against current limits.
</details>

## Question #648

Which AWS feature allows a company to take advantage of usage tiers for services across multiple member accounts?

- **A.** Service control policies (SCPs).
- **B.** Consolidated billing.
- **C.** All Upfront Reserved Instances.
- **D.** AWS Cost Explorer.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Consolidated billing in AWS Organizations combines the usage of all member accounts, so the company can reach volume pricing tiers sooner than each account would alone. Service control policies limit permissions, and Cost Explorer only analyzes spending.
</details>

## Question #649

The AWS IAM best practice for granting least privilege is to:

- **A.** apply an IAM policy to an IAM group and limit the size of the group.
- **B.** require multi-factor authentication (MFA) for all IAM users.
- **C.** require each IAM user who has different permissions to have multiple passwords.
- **D.** apply an IAM policy only to IAM users who require it.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Least privilege means granting only the permissions needed for a task, so a policy should apply only to the users who require it. MFA strengthens sign-in but does not limit permissions, and limiting the size of a group does not ensure that every member needs its access.
</details>

## Question #650

Which are benefits of using Amazon RDS over Amazon EC2 when running relational databases on AWS? (Choose two.)

- **A.** Automated backups
- **B.** Schema management
- **C.** Indexing of tables
- **D.** Software patching
- **E.** Extract, transform, and load (ETL) management

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, D

Amazon RDS is a managed service that takes automated backups and patches the database software, work you would do yourself for a database on Amazon EC2. Schema design and table indexing remain the customer's job in both cases, and ETL is handled by other tools such as AWS Glue.
</details>

## Question #651

Which AWS service provides the ability to manage infrastructure as code?

- **A.** AWS CodePipeline.
- **B.** AWS CodeDeploy.
- **C.** AWS Direct Connect.
- **D.** AWS CloudFormation.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

AWS CloudFormation lets you define AWS resources in a template and then creates and updates them as a stack. CodeDeploy deploys application code, CodePipeline automates release stages, and Direct Connect provides a dedicated network connection.
</details>

## Question #652

One of the major advantages of using AWS is cost savings. What does AWS provide to reduce the cost of running Amazon EC2 instances?

- **A.** Low monthly instance maintenance costs.
- **B.** Low-cost instance tagging.
- **C.** Per-second instance billing.
- **D.** Low instance start-up fees.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Amazon EC2 bills most instances per second, with a one-minute minimum, so you do not pay for the unused part of an hour. Instance maintenance, tagging and start-up do not have fees of their own that would lower the cost.
</details>

## Question #653

Which of the following can an AWS customer use to launch a new Amazon Relational Database Service (Amazon RDS) cluster? (Select TWO)

- **A.** AWS Concierge.
- **B.** AWS CloudFormation.
- **C.** Amazon Simple Storage Service (Amazon S3).
- **D.** Amazon EC2 Auto Scaling.
- **E.** AWS Management Console.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B, E

You can launch RDS using 'AWS CloudFormation' (IaC) or the 'AWS Management Console' (GUI).
</details>

## Question #654

Which type of AWS storage is ephemeral and is deleted when an instance is stopped or terminated?

- **A.** Amazon EBS
- **B.** Amazon EC2 instance store
- **C.** Amazon EFS
- **D.** Amazon S3

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

An instance store is temporary block storage on disks physically attached to the host computer, so its data is lost when the instance stops or terminates. EBS volumes persist when an instance stops, and Amazon EFS and Amazon S3 store data independently of any instance.
</details>

## Question #655

What is the AWS service/feature that takes advantage of Amazon CloudFront’s globally distributed edge locations to transfer files to S3 with higher upload speeds?

- **A.** S3 Transfer Acceleration.
- **B.** AWS WAF.
- **C.** AWS Snowmobile.
- **D.** AWS Snowball.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Amazon S3 Transfer Acceleration enables fast, easy, and secure transfers of files over long distances between your client and an S3 bucket. It takes advantage of Amazon CloudFront’s globally distributed edge locations.
</details>

## Question #656

What does Amazon GuardDuty do to protect AWS accounts and workloads?

- **A.** Notifies AWS customers about abuse events once they are reported.
- **B.** Continuously monitors AWS infrastructure and helps detect threats such as attacker reconnaissance or account compromise.
- **C.** Helps AWS customers identify the root cause of potential security issues.
- **D.** Checks security groups for rules that allow unrestricted access to AWS. resources.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Amazon GuardDuty is a threat detection service that continuously monitors for malicious activity and unauthorized behavior.
</details>

## Question #657

A system in the AWS Cloud is designed to withstand the failure of one or more components. What is this an example of?

- **A.** Elasticity
- **B.** High Availability
- **C.** Scalability
- **D.** Agility

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

High availability means designing a system, usually with redundant components, so that it stays available when some of them fail. Elasticity and scalability are about adjusting capacity to demand, and agility is about how quickly resources can be obtained and changes made.
</details>

## Question #658

What is a responsibility of AWS in the shared responsibility model?

- **A.** Updating the network ACLs to block traffic to vulnerable ports.
- **B.** Patching operating systems running on Amazon EC2 instances.
- **C.** Updating the firmware on the underlying EC2 hosts.
- **D.** Updating the security group rules to block traffic to the vulnerable ports.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

AWS maintains the physical hosts that run EC2 instances, including their firmware, because customers have no access to that layer. Network ACLs, security group rules and the guest operating system are controlled by the customer, so updating them is the customer's job.
</details>

## Question #659

Which mechanism allows developers to access AWS services from application code?

- **A.** AWS Software Development Kit.
- **B.** AWS Management Console.
- **C.** AWS CodePipeline.
- **D.** AWS Config.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

AWS SDKs provide libraries for common programming languages, so application code can call AWS service APIs directly. The Management Console is a web interface for people, CodePipeline automates software releases, and AWS Config tracks resource configurations.
</details>

## Question #660

An external auditor has requested that a company provide a list of all its IAM users, including the status of users' credentials and access keys. What is the SIMPLEST way to provide this information?

- **A.** Create an IAM user account for the auditor, granting the auditor administrator permissions.
- **B.** Take a screenshot of each user's page in the AWS Management Console, then provide the screenshots to the auditor.
- **C.** Download the IAM credential report, then provide the report to the auditor.
- **D.** Download the AWS Trusted Advisor report, then provide the report to the auditor.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

The IAM credential report lists all users in the account with the status of their passwords, access keys and MFA devices in one downloadable file. Screenshots of every user are slow and error-prone, and giving an auditor administrator permissions breaks least privilege.
</details>

## Question #661

Which AWS service can be used to route end users to the nearest AWS Region to reduce latency?

- **A.** Amazon Cognito.
- **B.** AWS Systems Manager.
- **C.** AWS Cloud9.
- **D.** Amazon Route 53.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Amazon Route 53 (Latency-based routing) routes traffic to the region that provides the best latency.
</details>

## Question #662

What is a benefit of loose coupling as a principle of cloud architecture design?

- **A.** It facilitates low-latency request handling.
- **B.** It allows applications to have dependent workflows.
- **C.** It prevents cascading failures between different components.
- **D.** It allows companies to focus on their physical data center operations.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Loosely coupled components interact through interfaces such as queues or load balancers, so a failure in one is less likely to spread to the others. Dependent workflows describe tight coupling, and an extra layer between components does not by itself lower latency.
</details>

## Question #663

What are some key benefits of using AWS CloudFormation? (Choose TWO)

- **A.** It helps AWS customers deploy their applications without worrying about the underlying infrastructure.
- **B.** It applies advanced IAM security features automatically.
- **C.** It automates the provisioning and updating of your infrastructure in a safe and controlled manner.
- **D.** It allows you to model your entire infrastructure in just a text file.
- **E.** It compiles and builds application code in a timely manner.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C, D

CloudFormation describes your infrastructure in a template, which is a text file, and creates or updates the resources from it in a controlled way, with rollback if a change fails. It does not apply advanced IAM security by itself, and compiling and building code is the role of AWS CodeBuild.
</details>

## Question #664

A company is launching an e-commerce site that will store and process credit card data. The company requires information about AWS compliance reports and AWS agreements. Which AWS service provides on-demand access to these items?

- **A.** AWS Certificate Manager
- **B.** AWS Config
- **C.** AWS Artifact
- **D.** AWS CloudTrail

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

AWS Artifact is a self-service portal for downloading AWS compliance reports and for reviewing and accepting agreements with AWS. Certificate Manager handles SSL/TLS certificates, AWS Config records resource configurations, and CloudTrail logs account activity.
</details>

## Question #665

Which of the following BEST describe the AWS pricing model? (Select TWO)

- **A.** Fixed-term.
- **B.** Pay-as-you-go.
- **C.** Colocation.
- **D.** Planned.
- **E.** Variable cost.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B, E

AWS pricing model: 'Pay-as-you-go' (No upfront) and 'Variable cost' (Pay for what you use).
</details>

## Question #666

You decide to buy a reserved instance for a term of one year. Which option provides the largest total discount?

- **A.** All up-front reservation.
- **B.** All reserved instance payment options provide the same discount level.
- **C.** Partial up-front reservation.
- **D.** No up-front reservation.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

The 'All up-front reservation' option provides the largest total discount compared to On-Demand pricing. You pay for the entire term in one lump sum at the start.
</details>

## Question #667

You want to create a backup of your data in another geographical location. Where should you create this backup?

- **A.** In another Edge location.
- **B.** In another Region.
- **C.** In another VPC.
- **D.** In another Availability Zone.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

To protect against region-wide failure (disaster recovery), you should backup to 'In another Region'.
</details>

## Question #668

Under the shared responsibility model, which of the following is a shared control between a customer and AWS?

- **A.** Physical controls.
- **B.** Patch management.
- **C.** Zone security.
- **D.** Data center auditing.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Shared control: 'Patch management' (AWS patches infrastructure, You patch Guest OS/App).
</details>

## Question #669

Which of the following services is in the category of AWS serverless platform?

- **A.** Amazon EMR.
- **B.** Elastic Load Balancing.
- **C.** AWS Lambda.
- **D.** AWS Mobile Hub.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

AWS Lambda runs code without any servers for the customer to provision or manage, which makes it a core part of the AWS serverless platform. Amazon EMR is a big data platform commonly run on clusters, Elastic Load Balancing distributes traffic, and AWS Mobile Hub has been shut down.
</details>

## Question #670

If each department within a company has its own AWS account, what is one way to enable consolidated billing?

- **A.** Use AWS Budgets on each account to pay only to budget.
- **B.** Contact AWS Support for a monthly bill.
- **C.** Create an AWS Organization from the payer account and invite the other accounts to join.
- **D.** Put all invoices into one Amazon Simple Storage Service (Amazon S3) bucket, load data into Amazon Redshift, and then run a billing report.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

AWS Organizations allows you to create an organization from the payer account and invite other accounts to join, enabling 'Consolidated Billing'.
</details>

## Question #671

What are the benefits of the AWS Marketplace service? (Choose TWO)

- **A.** Protects customers by performing periodic security checks on listed products.
- **B.** Per-second billing.
- **C.** Provides cheaper options for purchasing Amazon EC2 on-demand instances.
- **D.** Provides flexible pricing options that suit most customer needs.
- **E.** Provides free AWS Support plans for all listed products.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, D

AWS Marketplace continuously scans listed products to check that they still meet its security policies, and sellers can offer flexible pricing such as hourly, monthly, annual and bring your own license. It does not discount EC2 On-Demand Instances or include AWS Support plans.
</details>

## Question #672

What is the benefit of using an API to access AWS Services?

- **A.** It improves the performance of AWS resources.
- **B.** It reduces the time needed to provision AWS resources.
- **C.** It reduces the number of developers necessary.
- **D.** It allows for programmatic management of AWS resources.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Using an API (Application Programming Interface) allows for 'Programmatic management of AWS resources'. This enables automation, efficient resource provisioning, and integration with your applications.
</details>

## Question #673

Which of the following describes a security best practice that can be implemented using AWS IAM?

- **A.** Disable AWS Management Console access for all users
- **B.** Generate secret keys for every IAM user
- **C.** Grant permissions to users who are required to perform a given task only
- **D.** Store AWS credentials within Amazon EC2 instances

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Granting permissions only to users who need them for a task applies least privilege, which limits the damage from mistakes or stolen credentials. Secret keys for every user and credentials stored on EC2 instances add long-term secrets that can leak; IAM roles provide temporary credentials instead.
</details>

## Question #674

You have just finished writing your application code. Which service can be used to automate the deployment and scaling of your application?

- **A.** Amazon Simple Storage Service.
- **B.** AWS Elastic Beanstalk.
- **C.** AWS CodeCommit.
- **D.** Amazon Elastic File System.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

AWS Elastic Beanstalk allows you to simply upload your code, and it automatically handles the deployment, from capacity provisioning, load balancing, auto-scaling to application health monitoring.
</details>

## Question #675

Using AWS Config to record, audit, and evaluate changes to AWS resources to enable traceability is an example of which AWS Well-Architected Framework pillar?

- **A.** Security
- **B.** Operational excellence
- **C.** Performance efficiency
- **D.** Cost optimization

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

The Security pillar includes maintaining traceability, which means monitoring, alerting on and auditing actions and changes in the environment. AWS Config supports this by recording and evaluating resource configurations. Performance efficiency and cost optimization focus on using resources well and avoiding unneeded cost.
</details>

## Question #676

Which of the following is NOT a benefit of using AWS Lambda?

- **A.** AWS Lambda runs code without provisioning or managing servers.
- **B.** AWS Lambda provides resizable compute capacity in the cloud.
- **C.** There is no charge when your AWS Lambda code is not running.
- **D.** AWS Lambda can be called directly from any mobile app.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Resizable compute capacity in the cloud describes Amazon EC2, where you choose and resize virtual servers. With Lambda you do not provision or manage servers, you are not charged when your code is not running, and your code can be called directly from any web or mobile app.
</details>

## Question #677

Under the Shared Responsibility Model, which of the following controls do customers fully inherit from AWS? (Choose TWO)

- **A.** Patch management controls.
- **B.** Database controls.
- **C.** Awareness & Training.
- **D.** Environmental controls.
- **E.** Physical controls.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D, E

Customers inherit 'Physical controls' (data center security) and 'Environmental controls' (HVAC, power) from AWS. AWS is solely responsible for managing these aspects.
</details>

## Question #678

Which tool is best suited for combining the billing of AWS accounts that were previously independent from one another?

- **A.** Detailed billing report
- **B.** Consolidated billing
- **C.** AWS Cost and Usage report
- **D.** Cost allocation report

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Consolidated billing in AWS Organizations lets existing accounts join one organization, so a single management account pays the charges for all of them. The detailed billing, Cost and Usage and cost allocation reports only show or break down charges; they do not combine separate accounts.
</details>

## Question #679

According to the AWS shared responsibility model, who is responsible for configuration management?

- **A.** It is solely the responsibility of the customer.
- **B.** It is solely the responsibility of AWS.
- **C.** It is shared between AWS and the customer.
- **D.** It is not part of the AWS shared responsibility model.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Configuration management: 'It is shared between AWS and the customer' (Infrastructure vs. Workload).
</details>

## Question #680

Which AWS service provides a simple and scalable shared file storage solution for use with Linux-based AWS and on-premises servers?

- **A.** Amazon S3.
- **B.** Amazon Glacier.
- **C.** Amazon EBS.
- **D.** Amazon EFS.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Amazon EFS (Elastic File System) provides a scalable shared file storage solution for Linux-based EC2 instances and on-prem servers.
</details>

## Question #681

Under the shared responsibility model, which of the following is the responsibility of AWS?

- **A.** Client-side encryption.
- **B.** Configuring infrastructure devices.
- **C.** Server-side encryption.
- **D.** Filtering traffic with Security Groups.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Under the Shared Responsibility Model, AWS is responsible for configuring and securing the detailed physical and network infrastructure devices (routers, switches, firewalls) that run the cloud services.
</details>

## Question #682

A company needs to host a big data application on AWS using EC2 instances. Which of the following AWS Storage services would they choose to automatically get high throughput to multiple compute nodes?

- **A.** Amazon Elastic Block Store.
- **B.** AWS Storage Gateway.
- **C.** Amazon Elastic File System.
- **D.** S3.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Amazon EFS (Elastic File System) is designed to provide scalable, shared file storage for use with EC2 instances (multiple nodes accessing same data).
</details>

## Question #683

The user is fully responsible for which action when running workloads on AWS?

- **A.** Patching the infrastructure components.
- **B.** Maintaining the underlying infrastructure components.
- **C.** Maintaining physical and environmental controls.
- **D.** Implementing controls to route application traffic.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Customer fully responsible for: 'Implementing controls to route application traffic' (Security Groups, Route Tables).
</details>

## Question #684

Which of the following would you use to manage your encryption keys in the AWS Cloud? (Choose TWO)

- **A.** AWS KMS.
- **B.** AWS Certificate Manager.
- **C.** AWS CodeDeploy.
- **D.** AWS CodeCommit.
- **E.** CloudHSM.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, E

AWS KMS creates and controls encryption keys and integrates with many AWS services, and CloudHSM provides dedicated hardware security modules in which you manage your own keys. Certificate Manager handles SSL/TLS certificates, while CodeDeploy and CodeCommit are developer tools.
</details>

## Question #685

Which architectural principle is used when deploying an Amazon Relational Database Service (Amazon RDS) instance in Multiple Availability Zone mode?

- **A.** Implement loose coupling.
- **B.** Design for failure.
- **C.** Automate everything that can be automated.
- **D.** Use services, not servers.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

A Multi-AZ deployment keeps a standby in another Availability Zone and fails over to it automatically, so it assumes that a failure will happen and prepares for it. Loose coupling is about reducing dependencies between components, not about keeping a redundant copy of a database.
</details>

## Question #686

Which AWS hybrid storage service enables on-premises applications to seamlessly use AWS Cloud storage through standard file-storage protocols?

- **A.** AWS Direct Connect
- **B.** AWS Snowball
- **C.** AWS Storage Gateway
- **D.** AWS Snowball Edge

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

AWS Storage Gateway connects on-premises applications to AWS storage, and its file gateway offers the standard NFS and SMB protocols. Direct Connect is only a network connection, and the Snowball devices were built for physical data transfer and edge computing rather than as an ongoing gateway to cloud storage.
</details>

## Question #687

When is it beneficial for a company to use a Spot Instance?

- **A.** When there is flexibility in when an application needs to run.
- **B.** When there are mission-critical workloads.
- **C.** When dedicated capacity is needed.
- **D.** When an instance should not be stopped.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Spot Instances use spare EC2 capacity at a discount, but AWS can reclaim them at short notice, so they suit work with flexible timing. Mission-critical workloads and instances that should not be stopped need On-Demand or reserved capacity instead.
</details>

## Question #688

A Cloud Practitioner identifies a billing issue after examining the AWS Cost and Usage report in the AWS Management Console. Which action can be taken to resolve this?

- **A.** Open a detailed case related to billing and submit it to AWS Support for help.
- **B.** Upload data describing the issue to a new object in a private Amazon S3 bucket.
- **C.** Create a pricing application and deploy it to a right-sized Amazon EC2 instance for more information.
- **D.** Proceed with creating a new dashboard in Amazon QuickSight.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Billing questions can be raised with AWS Support through a case, and account and billing support is available to all customers, including those on Basic Support. Uploading data to Amazon S3, building a pricing application or creating a dashboard may describe the problem but cannot correct the bill.
</details>

## Question #689

A company experiences fluctuations in traffic patterns to their e-commerce website when running flash sales. What service can help the company dynamically match the required compute capacity to handle spikes in traffic during flash sales?

- **A.** AWS Auto Scaling.
- **B.** Amazon Elastic Compute Cloud.
- **C.** Amazon Elastic File System.
- **D.** Amazon ElastiCache.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

AWS Auto Scaling allows you to automatically adjust the number of EC2 instances to match the demand (fluctuations in traffic), ensuring performance during flash sales.
</details>

## Question #690

What is the most cost-effective purchasing option for running a set of EC2 instances that must always be available for a period of two months?

- **A.** On-Demand Instances.
- **B.** Spot Instances.
- **C.** Reserved Instances - All Upfront.
- **D.** Reserved Instances - No Upfront.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

For a workload that must be available for a fixed short period (two months), On-Demand Instances are the most cost-effective. Reserved Instances require a minimum 1-year commitment, and Spot Instances can be interrupted.
</details>

## Question #691

A developer wants to quickly deploy and manage his application in the AWS Cloud, but he doesn’t have any experience with cloud computing. Which of the following AWS services would help the developer achieve his goal?

- **A.** AWS Fargate.
- **B.** AWS Batch.
- **C.** Amazon Personalize.
- **D.** AWS Elastic Beanstalk.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

AWS Elastic Beanstalk allows developers to deploy and manage applications in the AWS Cloud without worrying about the infrastructure.
</details>

## Question #692

What AWS team assists customers with accelerating cloud adoption through paid engagements in any of several specialty practice area ?

- **A.** AWS Enterprise Support
- **B.** AWS Solutions Architects
- **C.** AWS Professional Services
- **D.** AWS Account Managers

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

AWS Professional Services is a global team of experts that works with customers through paid engagements in specialty practice areas to speed up cloud adoption. Enterprise Support is a support plan, while Solutions Architects and account managers advise customers as part of the AWS account relationship.
</details>

## Question #693

What can assist in evaluating an application for migration to the cloud? (Select TWO)

- **A.** AWS Trusted Advisor.
- **B.** AWS Professional Services.
- **C.** AWS Systems Manager.
- **D.** AWS Partner Network (APN).
- **E.** AWS Secrets Manager.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B, D

AWS Professional Services and AWS Partner Network members both have migration experts who can assess applications and plan a move to the cloud. Trusted Advisor checks resources already in AWS, Systems Manager handles operational management, and Secrets Manager stores secrets.
</details>

## Question #694

The identification process of an online financial services company requires that new users must complete an online interview with their security team. The completed recorded interviews are only required in the event of a legal issue or a regulatory compliance breach. What is the most cost-effective service to store the recorded videos?

- **A.** S3 Intelligent-Tiering.
- **B.** AWS Marketplace.
- **C.** Amazon S3 Glacier Deep Archive.
- **D.** Amazon EBS.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

For data that is rarely accessed (only for legal/compliance issues) and where cost-effectiveness is the primary concern, Amazon S3 Glacier Deep Archive is the lowest-cost storage class. It is designed for long-term retention of data that is accessed once or twice in a year.
</details>

## Question #695

Which of the following AWS services integrates with AWS Shield and AWS Web Application Firewall (AWS WAF) to protect against network and application layer DDoS attacks?

- **A.** Amazon EFS.
- **B.** AWS Secrets Manager.
- **C.** AWS Systems Manager.
- **D.** Amazon CloudFront.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

AWS CloudFront integrates with Shield and WAF to provide protection at the edge.
</details>

## Question #696

Which AWS services are defined as global instead of regional? (Select TWO)

- **A.** Amazon Route 53.
- **B.** Amazon EC2.
- **C.** Amazon S3.
- **D.** Amazon CloudFront.
- **E.** Amazon DynamoDB.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, D

Global services: 'Amazon Route 53' (DNS) and 'Amazon CloudFront' (CDN). S3 is regional (buckets are in a region). EC2 is regional. DynamoDB is regional (Global Tables exist, but the service is regional).
</details>

## Question #697

Under the AWS shared responsibility model, AWS is responsible for which security-related task?

- **A.** Lifecycle management of IAM credentials
- **B.** Physical security of global infrastructure
- **C.** Encryption of Amazon EBS volumes
- **D.** Firewall configuration

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

AWS protects the facilities, hardware and networks that make up its global infrastructure, because customers have no physical access to them. Managing IAM credentials, choosing encryption for EBS volumes and configuring firewalls such as security groups are customer tasks.
</details>

## Question #698

Who from the following will get the largest discount?

- **A.** A user who chooses to buy On-demand, Convertible, Partial upfront instances.
- **B.** A user who chooses to buy Reserved, Convertible, All upfront instances.
- **C.** A user who chooses to buy Reserved, Standard, No upfront instances.
- **D.** A user who chooses to buy Reserved, Standard, All upfront instances.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

The largest discount for EC2 Reserved Instances is achieved by choosing 'Reserved, Standard, All upfront'. Standard offers higher discounts than Convertible, and paying All Upfront offers the highest discount.
</details>

## Question #699

What AWS service allows you to buy third-party software solutions and services that run on AWS resources?

- **A.** AWS Application Discovery service.
- **B.** Amazon DevPay.
- **C.** AWS Marketplace.
- **D.** Resource Groups.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

AWS Marketplace is a digital catalog with thousands of software listings from independent software vendors.
</details>

## Question #700

Data security is one of the top priorities of AWS. How does AWS deal with old storage devices that have reached the end of their useful life?

- **A.** AWS sells the old devices to other hosting providers.
- **B.** AWS destroys the old devices in accordance with industry-standard practices.
- **C.** AWS sends the old devices for remanufacturing.
- **D.** AWS stores the old devices in a secure place.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

AWS decommissions storage devices that have reached the end of their useful life using techniques described in NIST 800-88, so that customer data is not exposed. Devices that held customer data are not sold, sent for remanufacturing or kept in storage.
</details>

## Question #701

Which methods can be used by customers to interact with AWS Identity and Access Management (IAM)? (Choose TWO)

- **A.** AWS CLI.
- **B.** AWS Security Groups.
- **C.** AWS SDKs.
- **D.** AWS Network Access Control Lists.
- **E.** AWS CodeCommit.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, C

Customers can interact with IAM using the 'AWS CLI' (Command Line Interface) and 'AWS SDKs' (Software Development Kits) for programmatic access, in addition to the Management Console.
</details>

## Question #702

A company has business critical workloads hosted on AWS and they are unwilling to accept any downtime. Which of the following is a recommended best practice to protect their workloads in the event of an unexpected natural disaster?

- **A.** Replicate data across multiple Edge Locations worldwide and use Amazon CloudFront to perform automatic failover in the event of an outage.
- **B.** Deploy AWS resources across multiple Availability Zones within the same AWS Region.
- **C.** Create point-in-time backups in another subnet and recover this data when a disaster occurs.
- **D.** Deploy AWS resources to another AWS Region and implement an Active-Active disaster recovery strategy.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

To protect against a regional disaster (like a natural disaster affecting a whole region), you should deploy AWS resources to another AWS Region (Multi-Region) and run the workload in both Regions at once (Active-Active), so that traffic can continue if one Region fails. Multi-AZ only protects against data center failures within one region.
</details>

## Question #703

Which AWS service allows you to build a data warehouse in the cloud?

- **A.** AWS Shield.
- **B.** Amazon Redshift.
- **C.** Amazon RDS.
- **D.** Amazon Comprehend.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Amazon Redshift is a data warehouse that runs analytic queries over large volumes of data using columnar storage and parallel processing. Amazon RDS is mainly for transactional relational databases, Comprehend analyzes text, and Shield protects against DDoS attacks.
</details>

## Question #704

A company is running a self-managed Oracle database directly on Amazon EC2 for its steady-state database. The company wants to reduce compute costs. Which option should the company use to maximize savings over a 3-year term?

- **A.** EC2 Dedicated Instances
- **B.** EC2 Spot Instances
- **C.** EC2 Reserved Instances
- **D.** EC2 On-Demand Instances

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

A steady-state database runs continuously, so committing to Reserved Instances for 3 years gives a large discount over On-Demand prices. Spot Instances can be interrupted, which is unsuitable for this database, and Dedicated Instances provide hardware isolation rather than savings.
</details>

## Question #705

Which of the following services allows you to install and run custom relational database software?

- **A.** Amazon EC2.
- **B.** Amazon Cognito.
- **C.** Amazon RDS.
- **D.** Amazon Inspector.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

If you need to install and run *custom* database software (not supported by RDS), you use 'Amazon EC2' and install the DB yourself.
</details>

## Question #706

Which of the following requires an access key ID and a secret access key to get long-lived programmatic access to AWS resources? (Choose TWO)

- **A.** IAM group.
- **B.** IAM user.
- **C.** IAM role.
- **D.** AWS account root user.
- **E.** TAM.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B, D

'IAM User' (access keys for CLI) and 'AWS account root user' (has full access, including keys) can have long-lived keys. Roles use temporary keys.
</details>

## Question #707

Which AWS Support plans provide a full set of AWS Trusted Advisor checks?

- **A.** Business Support+ and Basic Support
- **B.** Enterprise Support and Basic Support
- **C.** Unified Operations and Basic Support
- **D.** Business Support+ and Enterprise Support

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Business Support+ and Enterprise Support, along with Unified Operations, include all Trusted Advisor checks. Basic Support includes only the Service Limits checks and selected Security and Fault Tolerance checks.
</details>

## Question #708

Which services manage and automate application deployments on AWS? (Choose two.)

- **A.** AWS Elastic Beanstalk
- **B.** AWS CodeCommit
- **C.** AWS Data Pipeline
- **D.** AWS CloudFormation
- **E.** AWS Config

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, D

Elastic Beanstalk deploys uploaded code and handles capacity, load balancing and scaling, while CloudFormation provisions the resources an application needs from a template. CodeCommit stores source code, Data Pipeline moves data, and AWS Config records resource configurations.
</details>

## Question #709

What is an AWS Cloud design best practice?

- **A.** Tight coupling of components
- **B.** Single point of failure
- **C.** High availability
- **D.** Overprovisioning of resources

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Designing for high availability keeps a workload running when individual components fail, for example by using several Availability Zones. Tight coupling and single points of failure let one fault bring down the system, and overprovisioning wastes money when capacity can scale with demand.
</details>

## Question #710

How do Amazon EC2 Auto Scaling groups help achieve high availability for a web application?

- **A.** They automatically add more instances across multiple AWS Regions based on global demand of the application.
- **B.** They automatically add or replace instances across multiple Availability Zones when the application needs it.
- **C.** They enable the application's static content to reside closer to end users.
- **D.** They are able to distribute incoming requests across a tier of web server instances.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

An Auto Scaling group replaces unhealthy instances and can spread instances across several Availability Zones, so the application survives the loss of an instance or a zone. A group works within one Region, distributing requests is the role of a load balancer, and CloudFront brings content closer to users.
</details>

## Question #711

Which of the following are AWS compute services? (Select two.)

- **A.** Amazon Lightsail
- **B.** AWS Systems Manager
- **C.** AWS CloudFormation
- **D.** AWS Batch
- **E.** Amazon Inspector

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, D

Amazon Lightsail provides simple virtual servers, and AWS Batch runs batch computing jobs on compute capacity that it provisions as needed. Systems Manager and CloudFormation are management tools, and Amazon Inspector scans workloads for vulnerabilities.
</details>

## Question #712

Which of the following are valid ways for a customer to interact with AWS services? (Select TWO)

- **A.** Command line interface.
- **B.** On-premises.
- **C.** Software Development Kits.
- **D.** Software-as-a-service.
- **E.** Hybrid.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, C

The command line interface lets customers call AWS services from a terminal or script, and Software Development Kits let application code call them. On-premises and hybrid are deployment models, and software as a service is a cloud service model, so none of these is an access method.
</details>

## Question #713

Which AWS service can serve a static website?

- **A.** Amazon S3.
- **B.** Amazon Route 53.
- **C.** Amazon QuickSight.
- **D.** AWS X-Ray.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Amazon S3 is the service used to serve static websites (HTML, CSS, JS, Images) without a server.
</details>

## Question #714

Which service enables risk auditing by continuously monitoring and logging account activity, including user actions in the AWS Management Console and AWS SDKs?

- **A.** Amazon CloudWatch.
- **B.** AWS CloudTrail.
- **C.** AWS Config.
- **D.** AWS Health.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

AWS CloudTrail is the service that enables governance, compliance, and operational and risk auditing of your AWS account.
</details>

## Question #715

Amazon Relational Database Service (Amazon RDS) offers which of the following benefits over traditional database management?

- **A.** AWS manages the data stored in Amazon RDS tables.
- **B.** AWS manages the maintenance of the operating system.
- **C.** AWS automatically scales up instance types on demand.
- **D.** AWS manages the database type.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Amazon RDS runs on infrastructure that AWS manages, so AWS maintains the operating system, which customers do themselves with a traditional database. The customer still manages the data in the tables and chooses the database engine, and RDS does not automatically move to larger instance types on demand.
</details>

## Question #716

Which AWS service makes it easy to create and manage AWS users and groups, and provide them with secure access to AWS resources at no charge?

- **A.** AWS Direct Connect
- **B.** Amazon Connect
- **C.** AWS Identity and Access Management (IAM)
- **D.** AWS Firewall Manager

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

IAM creates and manages users and groups and uses policies to control their access to AWS resources, at no additional charge. Direct Connect is a dedicated network link, Amazon Connect is a contact center service, and Firewall Manager centrally manages firewall rules.
</details>

## Question #717

Which of the following AWS services, now discontinued, used Puppet to automate how EC2 instances were configured?

- **A.** AWS OpsWorks.
- **B.** AWS CloudFormation.
- **C.** AWS Quick Starts.
- **D.** AWS CloudTrail.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

AWS OpsWorks used Chef and Puppet to automate how servers were configured, deployed and managed. It reached end of support in May 2024 and is no longer available. CloudFormation provisions infrastructure from templates, and CloudTrail records account activity.
</details>

## Question #718

You have a real-time IoT application that requires sub-millisecond latency. Which of the following services should you use?

- **A.** Amazon Redshift.
- **B.** Amazon Athena.
- **C.** AWS Cloud9.
- **D.** Amazon ElastiCache.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Amazon ElastiCache keeps data in memory, which gives real-time applications very low latency. Amazon Redshift is a data warehouse, Amazon Athena queries data in Amazon S3, and AWS Cloud9 is a development environment, so none of them is designed for sub-millisecond responses.
</details>

## Question #719

Which services can be used across hybrid AWS Cloud architectures? (Select TWO)

- **A.** Amazon Route 53.
- **B.** Virtual Private Gateway.
- **C.** Classic Load Balancer.
- **D.** Auto Scaling.
- **E.** Amazon CloudWatch default metrics.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, B

Hybrid architecture services: 'Amazon Route 53' (DNS resolution across hybrid) and 'Virtual Private Gateway' (VPN/Direct Connect termination).
</details>

## Question #720

A company is migrating from on-premises data centers to the AWS Cloud and is looking for hands-on help with the project. How can the company get this support? (Choose two.)

- **A.** Ask for a quote from the AWS Marketplace team to perform a migration into the company's AWS account.
- **B.** Contact AWS Support and open a case for assistance
- **C.** Use AWS Professional Services to provide guidance and to set up an AWS Landing Zone in the company's AWS account
- **D.** Select a partner from the AWS Partner Network (APN) to assist with the migration
- **E.** Use Amazon Connect to create a new request for proposal (RFP) for expert assistance in migrating to the AWS Cloud.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C, D

AWS Professional Services and AWS Partner Network members both work directly with customers on migration projects, including setting up the account environment. An AWS Support case helps with specific technical or account issues rather than delivering a project, and Amazon Connect is a contact center service.
</details>

## Question #721

Which AWS tool can a company use to estimate the cost of running an application in the AWS Cloud, so that it can compare the estimate with its on-premises costs?

- **A.** AWS Trusted Advisor
- **B.** AWS Simple Monthly Calculator
- **C.** AWS Pricing Calculator
- **D.** Cost Explorer

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

AWS Pricing Calculator estimates the cost of planned AWS usage, which can then be compared with known on-premises costs. It replaced the Simple Monthly Calculator. Cost Explorer analyzes existing AWS usage, and Trusted Advisor gives best-practice recommendations.
</details>

## Question #722

Which of the following is not a benefit of Amazon S3? (Choose TWO)

- **A.** Amazon S3 provides unlimited storage for any type of data.
- **B.** Amazon S3 can run any type of application or backend system.
- **C.** Amazon S3 stores any number of objects, but with object size limits.
- **D.** Amazon S3 can be scaled manually to store and retrieve any amount of data from anywhere.
- **E.** Amazon S3 provides 99.999999999% (11 9’s) of data durability.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B, D

Statements B and D are incorrect (and thus the answer). S3 is object storage, not a compute service, so it cannot 'run' applications or backend systems directly (B). S3 scales automatically; manual scaling is not required or possible (D).
</details>

## Question #723

What is one of the advantages of the Amazon Relational Database Service (Amazon RDS)?

- **A.** It simplifies relational database administration tasks.
- **B.** It provides 99.99999999999% reliability and durability.
- **C.** It automatically scales databases for loads.
- **D.** It removes the need to choose a database engine.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Amazon RDS simplifies administration tasks such as provisioning, patching and backups. Customers still choose a database engine, RDS does not automatically scale the database compute for every load, and AWS does not advertise the reliability figure shown.
</details>

## Question #724

What is the AWS service that enables you to manage all of your AWS accounts from a single management account?

- **A.** AWS WAF.
- **B.** AWS Trusted Advisor.
- **C.** AWS Organizations.
- **D.** AWS Config.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

AWS Organizations allows you to centrally manage and govern your environment as you grow and scale your AWS resources. You can create new accounts and invite existing accounts to join your organization.
</details>

## Question #725

What feature of Amazon RDS helps to create globally redundant databases?

- **A.** Snapshots
- **B.** Automatic patching and updating
- **C.** Cross-Region read replicas
- **D.** Provisioned IOPS

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

A cross-Region read replica keeps a copy of the database in another AWS Region and can be promoted if the primary Region has a problem. Snapshots are point-in-time backups rather than a running copy, and Provisioned IOPS improves storage performance.
</details>

## Question #726

What is the MOST effective resource for staying up to date on AWS security announcements?

- **A.** AWS Personal Health Dashboard
- **B.** AWS Secrets Manager
- **C.** AWS Security Bulletins
- **D.** Amazon Inspector

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

AWS Security Bulletins are the public notices that AWS publishes about security issues affecting its services and software. The AWS Health Dashboard (formerly the Personal Health Dashboard) focuses on events that affect your account, Inspector scans your workloads, and Secrets Manager stores secrets.
</details>

## Question #727

Which service can you use to route traffic to the endpoint that provides the best application performance for your users worldwide?

- **A.** AWS Global Accelerator.
- **B.** AWS Data Pipeline.
- **C.** AWS DAX Accelerator.
- **D.** AWS Transfer Acceleration.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

AWS Global Accelerator improves the availability and performance of your applications with local or global users by directing traffic to optimal endpoints.
</details>

## Question #728

What approach to transcoding a large number of individual video files adheres to AWS architecture principles?

- **A.** Using many instances in parallel.
- **B.** Using a single large instance during off-peak hours.
- **C.** Using dedicated hardware.
- **D.** Using a large GPU instance type.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Transcoding large number of files: 'Using many instances in parallel' (Horizontal Scaling).
</details>

## Question #729

Which of the following procedures will help reduce your Amazon S3 costs?

- **A.** Use the Import/Export feature to move old files automatically to Amazon Glacier.
- **B.** Use the right combination of storage classes based on different use cases.
- **C.** Pick the right Availability Zone for your S3 bucket.
- **D.** Move all the data stored in S3 standard to EBS.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

To reduce S3 costs, you should use the right combination of storage classes (e.g., moving infrequently accessed data to S3 Standard-IA or Glacier) based on access patterns. Lifecycle policies can automate this.
</details>

## Question #730

What are the benefits of using an AWS-managed service? (Choose TWO)

- **A.** Provides complete control over the virtual infrastructure.
- **B.** Allows customers to deliver new solutions faster.
- **C.** Lowers operational complexity.
- **D.** Eliminates the need to encrypt data.
- **E.** Allows developers to control all patching related activities.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B, C

Managed services (like RDS, DynamoDB) 'Lower operational complexity' because AWS handles tasks like patching and backups. This allows customers to 'Deliver new solutions faster' by focusing on their application logic rather than infrastructure management.
</details>

## Question #731

How can one AWS account use Reserved Instances from another AWS account?

- **A.** By using Amazon EC2 Dedicated Instances.
- **B.** By using AWS Organizations consolidated billing.
- **C.** By using the AWS Cost Explorer tool.
- **D.** By using AWS Budgets.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

With consolidated billing in AWS Organizations, accounts are treated as one for billing, so a Reserved Instance discount bought in one account can apply to matching usage in another when sharing is turned on. Cost Explorer and AWS Budgets only analyze and track costs.
</details>

## Question #732

Which of the following services allows customers to manage their agreements with AWS?

- **A.** AWS Artifact.
- **B.** AWS Certificate Manager.
- **C.** AWS Systems Manager.
- **D.** AWS Organizations.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

AWS Artifact is your go-to, central resource for compliance-related information. It provides on-demand access to AWS' security and compliance reports and select online agreements.
</details>

## Question #733

Which AWS service allows users to download security and compliance reports about the AWS infrastructure on demand?

- **A.** Amazon GuardDuty
- **B.** AWS Security Hub
- **C.** AWS Artifact
- **D.** AWS Shield

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

AWS Artifact gives customers on-demand downloads of AWS security and compliance reports, such as SOC and PCI reports. GuardDuty detects threats, Security Hub collects security findings about your own environment, and Shield protects against DDoS attacks.
</details>

## Question #734

A company is running an ecommerce application hosted in Europe. To decrease latency for users who access the website from other parts of the world, the company would like to cache frequently accessed static content closer to the users. Which AWS service will support these requirements?

- **A.** Amazon ElastiCache
- **B.** Amazon CloudFront
- **C.** Amazon Elastic File System (Amazon EFS)
- **D.** Amazon Elastic Block Store (Amazon EBS)

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Amazon CloudFront caches static content at edge locations around the world, so users outside Europe get it from a nearby location. ElastiCache is an in-memory cache used close to the application or database, and Amazon EFS and Amazon EBS are storage for compute resources, not content delivery.
</details>

## Question #735

A company requires a dedicated network connection between its on-premises servers and the AWS Cloud. Which AWS service should be used?

- **A.** AWS VPN
- **B.** AWS Direct Connect
- **C.** Amazon API Gateway
- **D.** Amazon Connect

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

AWS Direct Connect provides a dedicated private network connection between an on-premises site and AWS. AWS VPN creates encrypted tunnels that normally run over the shared public internet, API Gateway manages APIs, and Amazon Connect is a contact center service.
</details>

## Question #736

Which of the following are characteristics of Amazon S3? (Select TWO)

- **A.** A global file system.
- **B.** An object store.
- **C.** A local file store.
- **D.** A network file system.
- **E.** A durable storage system.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B, E

S3: 'An object store' (B) and 'A durable storage system' (E) (11 9s).
</details>

## Question #737

What is the AWS database service that allows you to upload data structured in key-value format?

- **A.** Amazon DynamoDB.
- **B.** Amazon Aurora.
- **C.** Amazon Redshift.
- **D.** Amazon RDS.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Amazon DynamoDB is a key-value and document database that delivers single-digit millisecond performance at any scale. It allows you to store data in key-value structure.
</details>

## Question #738

AWS Enterprise Support users have access to which service or feature that is not available to users with Basic Support or Business Support+?

- **A.** AWS Trusted Advisor.
- **B.** AWS Support case.
- **C.** Billing concierge.
- **D.** Amazon Connect.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Enterprise Support includes a billing concierge that handles billing and account questions. Every plan can open account and billing cases and has at least some Trusted Advisor checks, and Amazon Connect is a separate contact center service.
</details>

## Question #739

Which of the following is a cloud architectural design principle?

- **A.** Scale up not out.
- **B.** Loosely couple components.
- **C.** Build monolithic systems.
- **D.** Use commercial database software.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

A key design principle is to 'Loosely couple components' to reduce interdependencies and failure cascades.
</details>

## Question #740

Which AWS service is used to track record, and audit configuration changes made to AWS resources?

- **A.** AWS Shield.
- **B.** AWS Config.
- **C.** AWS IAM.
- **D.** Amazon Inspector.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

AWS Config records the configuration of supported resources, keeps a history of every change and evaluates it against rules, which is what an audit needs. Amazon Inspector looks for software vulnerabilities, IAM controls permissions, and AWS Shield protects against DDoS attacks.
</details>

## Question #741

Which AWS services should be used for read/write of constantly changing data? (Select TWO)

- **A.** Amazon Glacier.
- **B.** Amazon RDS.
- **C.** AWS Snowball.
- **D.** Amazon Redshift.
- **E.** Amazon EFS.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B, E

For constantly changing data (Read/Write): 'Amazon RDS' (Transactional DB) and 'Amazon EFS' (Shared File System).
</details>

## Question #742

Which of the following can help protect your EC2 instances from DDoS attacks? (Choose TWO)

- **A.** AWS CloudHSM.
- **B.** Security Groups.
- **C.** AWS Batch.
- **D.** AWS IAM.
- **E.** Network Access Control Lists (Network ACLs).

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B, E

Security groups filter traffic at the instance level and network ACLs filter it at the subnet level, so both reduce the attack surface and can block unwanted traffic during an attack. AWS CloudHSM manages encryption keys, AWS Batch runs batch jobs, and IAM controls access to AWS resources.
</details>

## Question #743

Select the services that are server-based: (Choose TWO)

- **A.** Amazon RDS.
- **B.** Amazon DynamoDB.
- **C.** AWS Lambda.
- **D.** AWS Fargate.
- **E.** Amazon EMR.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, E

Server-based services require you to manage instances/nodes: 'Amazon RDS' (you choose instance type) and 'Amazon EMR' (you configure clusters). DynamoDB, Lambda, Fargate are serverless.
</details>

## Question #744

Which situation should be reported to the AWS Trust & Safety team (formerly the AWS Abuse team)?

- **A.** An Availability Zone has a service disruption
- **B.** An intrusion attempt is made from an AWS IP address
- **C.** A user has trouble accessing an Amazon S3 bucket from an AWS IP address
- **D.** A user needs to change payment methods due to a compromise

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

An intrusion attempt from an AWS IP address is abusive use of AWS resources, which the AWS Trust & Safety team investigates. Service disruptions appear on the AWS Health Dashboard, and access problems and payment changes are account or support matters.
</details>

## Question #745

Which AWS service will allow a user to set custom cost and usage limits, and will alert when the thresholds are exceeded?

- **A.** AWS Organizations
- **B.** AWS Budgets
- **C.** Cost Explorer
- **D.** AWS Trusted Advisor

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

AWS Budgets lets you set your own cost and usage thresholds and sends alerts when actual or forecasted values pass them. Cost Explorer shows and forecasts spending but is an analysis tool, and AWS Organizations manages accounts rather than tracking a spending threshold.
</details>

## Question #746

Which of the following allows users to provision a dedicated network connection from their internal network to AWS?

- **A.** AWS CloudHSM
- **B.** AWS Direct Connect
- **C.** AWS VPN
- **D.** Amazon Connect

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

AWS Direct Connect links an internal network to AWS over a dedicated private connection that does not cross the public internet. AWS VPN also connects the two networks, but its encrypted tunnels normally run over the shared internet. Amazon Connect is a contact center service.
</details>

## Question #747

What does the AWS Business Support+ plan provide? (Choose TWO)

- **A.** Access to the full set of Trusted Advisor checks.
- **B.** Support Concierge Service.
- **C.** Less than 15 minutes response-time support if your business critical system goes down.
- **D.** AWS Support API.
- **E.** Proactive Technical Account Management.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, D

Business Support+ includes the full set of Trusted Advisor checks and the AWS Support API. A designated Technical Account Manager, a billing concierge and a 15-minute response for business-critical outages start with Enterprise Support.
</details>

## Question #748

A company has moved to AWS recently. Which of the following AWS Services will help ensure that they have the proper security settings? (Choose TWO)

- **A.** AWS Trusted Advisor.
- **B.** Amazon Inspector.
- **C.** Amazon SNS.
- **D.** Amazon CloudWatch.
- **E.** Concierge Support Team.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, B

AWS Trusted Advisor inspects your AWS environment and makes recommendations for saving money, improving system availability and performance, and closing security gaps. Amazon Inspector continually scans EC2 instances, container images and Lambda functions for software vulnerabilities and unintended network exposure.
</details>

## Question #749

Which of the below is a best-practice when building applications on AWS?

- **A.** Strengthen physical security by applying the principle of least privilege.
- **B.** Ensure that the application runs on hardware from trusted vendors.
- **C.** Use IAM policies to maintain performance.
- **D.** Decouple the components of the application so that they run independently.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

A key best practice is to 'Decouple the components of the application'. This reduces interdependencies so that a failure in one component does not propagate to others, improving reliability and scalability.
</details>

## Question #750

What is the best resource for a user to find compliance-related information and reports about AWS?

- **A.** AWS Artifact
- **B.** AWS Marketplace
- **C.** Amazon Inspector
- **D.** AWS Support

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

AWS Artifact is the self-service source for AWS compliance reports, such as SOC and PCI reports, and for certain agreements with AWS. Amazon Inspector scans your own workloads for vulnerabilities, and AWS Marketplace sells third-party software.
</details>

## Question #751

What is the benefit of using AWS managed services, such as Amazon ElastiCache and Amazon Relational Database Service (Amazon RDS)?

- **A.** They require the customer to monitor and replace failing instances.
- **B.** They have better performance than customer-managed services.
- **C.** They simplify patching and updating underlying OSs.
- **D.** They do not require the customer to optimize instance type or size selections.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Managed services like RDS and ElastiCache 'simplify patching and updating underlying OSs' because AWS handles it.
</details>

## Question #752

Which components are required to build a successful site-to-site VPN connection on AWS? (Choose two.)

- **A.** Internet gateway
- **B.** NAT gateway
- **C.** Customer gateway
- **D.** VPC peering connection
- **E.** Virtual private gateway

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C, E

The customer gateway represents the on-premises device, and the virtual private gateway is the VPN endpoint attached to the VPC on the AWS side. A transit gateway can take the place of the virtual private gateway when many VPCs share the connection. NAT gateways and VPC peering are not part of a Site-to-Site VPN.
</details>

## Question #753

A new service using AWS must be highly available. Yet, due to regulatory requirements, all of its Amazon EC2 instances must be located in a single geographic area. According to best practices, to meet these requirements, the EC2 instances must be placed in at least two:

- **A.** AWS Regions
- **B.** Availability Zones
- **C.** subnets
- **D.** placement groups

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Single geo area HA: 'Availability Zones' (Minimum 2).
</details>

## Question #754

Which of the following is an advantage of consolidated billing on AWS?

- **A.** Volume pricing qualification.
- **B.** Shared access permissions.
- **C.** Multiple bills per account.
- **D.** Eliminates the need for tagging.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Consolidated billing provides 'Volume pricing qualification' (combining usage ranges).
</details>

## Question #755

Which AWS Cost Management tool allows you to view the most granular data about your AWS bill?

- **A.** AWS Cost Explorer.
- **B.** AWS Budgets.
- **C.** AWS Cost and Usage report.
- **D.** AWS Billing dashboard.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

The AWS Cost and Usage Report contains the most comprehensive cost and usage data, with line items for each product, usage type and operation, broken down by the hour, day or month. Cost Explorer visualizes trends, AWS Budgets tracks thresholds, and the Billing dashboard shows only a summary.
</details>

## Question #756

A company is running a large web application that needs to always be available. The application tends to slow down when CPU usage is greater than 60%. How can they track when CPU usage goes above 60% for any of the EC2 Instances in their account?

- **A.** Use CloudFront to monitor the CPU usage.
- **B.** Set the AWS Config CPU threshold to 60% to receive a notification when EC2 usage exceeds that value.
- **C.** Use CloudWatch Alarms to monitor the CPU and alert when the CPU usage is >= 60%.
- **D.** Use SNS to monitor the utilization of the server.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

You can use 'Amazon CloudWatch Alarms' to monitor metrics (like CPUUtilization) and send notifications or take action when a threshold (e.g., 60%) is breached.
</details>

## Question #757

Which of the following are recommended practices for managing IAM users? (Choose two.)

- **A.** Require IAM users to change their passwords after a specified period of time
- **B.** Prevent IAM users from reusing previous passwords
- **C.** Recommend that the same password be used on AWS and other sites
- **D.** Require IAM users to store their passwords in raw text
- **E.** Disable multi-factor authentication (MFA) for IAM users

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, B

An IAM account password policy can enforce both practices: password expiration limits how long a stolen password stays useful, and blocking reuse stops users from returning to an old one. Sharing passwords across sites, storing them in raw text and disabling MFA all make an account easier to compromise.
</details>

## Question #758

Under the AWS shared responsibility model, the customer manages which of the following? (Choose two.)

- **A.** Decommissioning of physical storage devices
- **B.** Security group and ACL configuration
- **C.** Patch management of an Amazon RDS instance operating system
- **D.** Controlling physical access to data centers
- **E.** Patch management of an Amazon EC2 instance operating system

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B, E

Security groups, network ACLs and the guest operating system on an EC2 instance are under the customer's control, so the customer must configure and patch them. Amazon RDS is a managed service, so AWS patches its operating system, and AWS also handles data center access and the disposal of storage devices.
</details>

## Question #759

A company wants to use Amazon Elastic Compute Cloud (Amazon EC2) to deploy a global commercial application. The deployment solution should be built with the highest redundancy and fault tolerance. Based on this situation, the Amazon EC2 instances should be deployed:

- **A.** in a single Availability Zone in one AWS Region
- **B.** with multiple Elastic Network Interfaces belonging to different subnets
- **C.** across multiple Availability Zones in one AWS Region
- **D.** across multiple Availability Zones in two AWS Regions

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Multiple Availability Zones protect against the failure of a data center or Availability Zone, and a second Region also protects against a Region-wide failure while bringing a global application closer to its users. Multiple Availability Zones in one Region still depend on that single Region.
</details>

## Question #760

A developer is planning to build a two-tier web application that has a MySQL database layer. Which of the following AWS database services would provide automated backups for the application?

- **A.** A MySQL database installed on an EC2 instance.
- **B.** Amazon Aurora.
- **C.** Amazon DynamoDB.
- **D.** Amazon Neptune.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Amazon Aurora is a fully managed relational database engine that's compatible with MySQL and PostgreSQL. It provides automated backups, point-in-time recovery, and continuous backing up of data to S3.
</details>

## Question #761

When comparing the total cost of ownership (TCO) of an on-premises infrastructure to a cloud architecture, what costs should be considered? (Choose two.)

- **A.** The credit card processing fees for application transactions in the cloud.
- **B.** The cost of purchasing and installing server hardware in the on-premises data center.
- **C.** The cost of administering the infrastructure, including operating system and software installations, patches, backups, and recovering from failures.
- **D.** The costs of third-party penetration testing.
- **E.** The advertising costs associated with an ongoing enterprise-wide campaign.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B, C

A fair comparison counts what the cloud replaces: buying and installing on-premises servers, and the staff effort of installing, patching, backing up and recovering systems. Card processing fees, advertising and third-party penetration tests are business costs that do not depend on where the infrastructure runs.
</details>

## Question #762

To use the AWS CLI with long-term IAM user credentials, users are required to generate:

- **A.** a password policy.
- **B.** an access/secret key.
- **C.** a managed policy.
- **D.** an API key.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

An access key ID and secret access key sign the AWS CLI requests made as an IAM user. Password and managed policies control sign-in rules and permissions but are not credentials. AWS now recommends short-term credentials instead of long-term access keys where possible.
</details>

## Question #763

Which tool is used to forecast AWS spending?

- **A.** AWS Trusted Advisor
- **B.** AWS Organizations
- **C.** Cost Explorer
- **D.** Amazon Inspector

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Cost Explorer analyzes past cost and usage and forecasts future spending from that history. AWS Trusted Advisor recommends ways to save money but does not forecast the bill, AWS Organizations groups accounts, and Amazon Inspector finds vulnerabilities.
</details>

## Question #764

Which of the following has the greatest impact on cost? (Choose TWO)

- **A.** Compute charges.
- **B.** The number of services used.
- **C.** Data Transfer In charges.
- **D.** Data Transfer Out charges.
- **E.** The number of IAM roles provisioned.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, D

Significant cost drivers often include 'Compute charges' (EC2 running time) and 'Data Transfer Out charges' (traffic leaving AWS). Data Transfer In is usually free.
</details>

## Question #765

Which of the following is a benefit of running an application in multiple Availability Zones?

- **A.** Allows you to exceed AWS service limits.
- **B.** Reduces application response time between servers and global users.
- **C.** Increases available compute capacity.
- **D.** Increases the availability of your application.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Running an application in multiple Availability Zones increases the availability and fault tolerance of your application. It ensures that your application remains accessible even if an entire data center (AZ) goes down.
</details>

## Question #766

Which AWS hybrid storage service enables a user's on-premises applications to seamlessly use AWS Cloud storage?

- **A.** AWS Backup
- **B.** Amazon Connect
- **C.** AWS Direct Connect
- **D.** AWS Storage Gateway

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

AWS Storage Gateway gives on-premises applications access to AWS storage through standard file, volume and tape interfaces, so they can use it without being rewritten. AWS Direct Connect supplies only the network link, and AWS Backup manages backups rather than presenting storage to applications.
</details>

## Question #767

Which AWS service provides a self-service portal for on-demand access to AWS compliance reports?

- **A.** AWS Config
- **B.** AWS Certificate Manager
- **C.** Amazon Inspector
- **D.** AWS Artifact

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

AWS Artifact lets customers download AWS compliance reports, such as SOC reports, on demand without opening a support case. AWS Config checks the configuration of your own resources, and AWS Certificate Manager handles SSL/TLS certificates rather than compliance documents.
</details>

## Question #768

Which cloud computing benefit does AWS demonstrate with its ability to offer lower variable costs as a result of high purchase volumes?

- **A.** Pay-as-you-go pricing
- **B.** High availability
- **C.** Global reach
- **D.** Economies of scale

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

AWS combines the usage of a very large number of customers, so it buys and operates infrastructure at a scale that lowers its costs, and it passes savings on as lower variable prices. Pay-as-you-go describes how customers are charged, not why the unit price is lower.
</details>

## Question #769

A company that does business online needs to quickly deliver new functionality in an iterative manner, minimizing the time to market. Which AWS Cloud feature can provide this?

- **A.** Elasticity
- **B.** High availability
- **C.** Agility
- **D.** Reliability

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Agility means that teams can get resources in minutes, experiment and release in small steps, which shortens the time to market. Elasticity matches capacity to demand, while high availability and reliability keep a workload running. None of these describes the speed of delivering new features.
</details>

## Question #770

A company wants to use an AWS service to monitor the health of application endpoints, with the ability to route traffic to healthy regional endpoints to improve application availability. Which service will support these requirements?

- **A.** Amazon Inspector
- **B.** Amazon CloudWatch
- **C.** AWS Global Accelerator
- **D.** Amazon CloudFront

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

AWS Global Accelerator checks the health of application endpoints and directs users over the AWS global network to healthy endpoints in one or more Regions. Amazon CloudWatch can monitor and raise alarms but does not route user traffic, and Amazon CloudFront is mainly a content delivery network.
</details>

## Question #771

A company is considering using AWS for a self-hosted database that requires a nightly shutdown for maintenance and cost-saving purposes. Which service should the company use?

- **A.** Amazon Redshift.
- **B.** Amazon DynamoDB.
- **C.** Amazon Elastic Compute Cloud (Amazon EC2) with Amazon EC2 instance store.
- **D.** Amazon EC2 with Amazon Elastic Block Store (Amazon EBS).

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

For a self-hosted DB (you manage) with nightly shutdown (stop instance), use 'Amazon EC2 with Amazon EBS'. Instance Store would lose data.
</details>

## Question #772

How does AWS shorten the time to provision IT resources?

- **A.** It supplies an online IT ticketing platform for resource requests.
- **B.** It supports automatic code validation services.
- **C.** It provides the ability to programmatically provision existing resources.
- **D.** It automates the resource request process from a company’s IT vendor list.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

AWS shortens provision time by providing 'the ability to programmatically provision existing resources' (IaC/API vs Racking servers).
</details>

## Question #773

A company is designing an application hosted in a single AWS Region serving end-users spread across the world. The company wants to provide the end-users low latency access to the application data. Which of the following services will help fulfill this requirement?

- **A.** Amazon CloudFront
- **B.** AWS Direct Connect
- **C.** Amazon Route 53 global DNS
- **D.** Amazon Simple Storage Service (Amazon S3) transfer acceleration

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Amazon CloudFront caches content at edge locations around the world, so users get data from a nearby location even though the application runs in one Region. Route 53 only answers DNS queries, S3 Transfer Acceleration speeds up long-distance transfers to and from a bucket, and Direct Connect links private networks to AWS.
</details>

## Question #774

What are the benefits of implementing a tagging strategy for AWS resources? (Choose TWO)

- **A.** Quickly identify resources that belong to a specific project.
- **B.** Quickly identify software solutions on AWS.
- **C.** Track API calls in your AWS account.
- **D.** Quickly identify deleted resources and their metadata.
- **E.** Track AWS spending across multiple resources.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, E

Tagging strategies allow you to 'Quickly identify resources that belong to a specific project' (Environment/Project tags) and 'Track AWS spending across multiple resources' (Cost Allocation Tags).
</details>

## Question #775

Which AWS service or feature allows a user to easily scale connectivity among thousands of VPCs?

- **A.** VPC peering
- **B.** AWS Transit Gateway
- **C.** AWS Direct Connect
- **D.** AWS Global Accelerator

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

AWS Transit Gateway acts as a central hub: each VPC attaches once and can reach the others through it, so the network stays manageable as it grows. VPC peering connects only two VPCs at a time and is not transitive, so the number of connections grows quickly.
</details>

## Question #776

Which AWS database service is MySQL-compatible and provides several times the throughput of a standard MySQL database?

- **A.** Amazon Aurora.
- **B.** Amazon Redshift.
- **C.** Amazon DynamoDB.
- **D.** Amazon Neptune.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Amazon Aurora is a fully managed relational database engine that combines the speed and availability of high-end commercial databases with the simplicity and cost-effectiveness of open source databases, with up to 6x the throughput of stock MySQL on similar hardware.
</details>

## Question #777

What is the main benefit of attaching security groups to an Amazon RDS instance?

- **A.** Manages user access and encryption keys.
- **B.** Controls what IP address ranges can connect to your database instance.
- **C.** Deploys SSL/TLS certificates for use with your database instance.
- **D.** Distributes incoming traffic across multiple targets.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Security groups act as a virtual firewall for your instance to control inbound and outbound traffic. By attaching them to an RDS instance, you can control what IP addresses or EC2 instances can connect to your database.
</details>

## Question #778

A company has a compliance requirement to record and evaluate configuration changes, as well as perform remediation actions on AWS resources. Which AWS service should the company use?

- **A.** AWS Config
- **B.** AWS Secrets Manager
- **C.** AWS CloudTrail
- **D.** AWS Trusted Advisor

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

AWS Config records configuration changes, evaluates resources against rules and can start remediation actions for noncompliant resources. AWS CloudTrail records who made an API call but does not evaluate the resulting configuration, and AWS Trusted Advisor gives general best-practice recommendations.
</details>

## Question #779

A company operating in the AWS Cloud requires separate invoices for specific environments, such as development, testing, and production. How can this be achieved?

- **A.** Use multiple AWS accounts
- **B.** Use resource tagging
- **C.** Use multiple VPCs
- **D.** Use Cost Explorer

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Charges and invoices are tied to AWS accounts, so placing development, testing and production in separate accounts allows each to be invoiced separately. Tags and Cost Explorer can split costs by environment in reports, but they do not produce separate invoices, and VPCs are only a network boundary.
</details>

## Question #780

Which of the below options are related to the reliability of AWS? (Choose TWO)

- **A.** Applying the principle of least privilege to all AWS resources.
- **B.** Automatically provisioning new resources to meet demand.
- **C.** All AWS services are considered Global Services, and this design helps customers serve their international users.
- **D.** Providing compensation to customers if issues occur.
- **E.** Ability to recover quickly from failures.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B, E

Reliability in the cloud includes the ability to recover quickly from failures (resiliency) and automatically provisioning new resources to meet demand (elasticity) to ensure application availability. These are core components of a reliable system architecture.
</details>

## Question #781

Under the AWS shared responsibility model, customers are responsible for which aspects of security in the cloud? (Choose two.)

- **A.** Virtualization management
- **B.** Hardware management
- **C.** Encryption management
- **D.** Facilities management
- **E.** Firewall management

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C, E

Customers configure their own firewalls, such as security groups, and decide how their data is encrypted. AWS manages the virtualization layer, the hardware and the facilities.
</details>

## Question #782

According to the AWS shared responsibility model, what is AWS responsible for?

- **A.** Configuring Amazon VPC
- **B.** Managing application code
- **C.** Maintaining application traffic
- **D.** Managing the network infrastructure

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

AWS runs the global infrastructure, including the physical network that connects its data centers. Customers configure what they build on top of it, such as their Amazon VPC settings, their application code and the traffic their applications handle.
</details>

## Question #783

Which of the following is AWS's responsibility under the AWS shared responsibility model?

- **A.** Configuring third-party applications
- **B.** Maintaining physical hardware
- **C.** Securing application access and data
- **D.** Managing custom Amazon Machine Images (AMIs)

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

AWS owns and maintains the physical servers, storage and network devices in its data centers, so customers never handle hardware. Customers remain responsible for what they add: third-party applications, access to applications and data, and custom AMIs.
</details>

## Question #784

Which of the following AWS services would help you migrate on-premise databases to AWS?

- **A.** AWS DMS.
- **B.** Amazon S3 Transfer Acceleration.
- **C.** AWS Directory Service.
- **D.** AWS Transit Gateway.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

AWS Database Migration Service (AWS DMS) helps you migrate databases to AWS quickly and securely.
</details>

## Question #785

What can AWS edge locations be used for? (Select TWO)

- **A.** Hosting applications.
- **B.** Delivering content closer to users.
- **C.** Running NoSQL database caching services.
- **D.** Reducing traffic on the server by caching responses.
- **E.** Sending notification messages to end users.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B, D

Edge locations: 'Delivering content closer to users' (CloudFront) and 'Reducing traffic on the server' (caching).
</details>

## Question #786

Which of the below options is a best practice for making your application on AWS highly available?

- **A.** Deploy the application to at least two Availability Zones.
- **B.** Use Elastic Load Balancing (ELB) across multiple AWS Regions.
- **C.** Deploy the application code on at least two servers in the same Availability Zone.
- **D.** Rewrite the application code to handle all incoming requests.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

A best practice for high availability is to 'Deploy the application to at least two Availability Zones'. This protects against a single data center failure.
</details>

## Question #787

Where are AWS compliance documents, such as an SOC 1 report, located?

- **A.** Amazon Inspector.
- **B.** AWS CloudTrail.
- **C.** AWS Artifact.
- **D.** AWS Certificate Manager.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

AWS Artifact provides on-demand access to AWS compliance reports and select online agreements.
</details>

## Question #788

Which of the following AWS offerings is a MySQL-compatible relational database service that can scale capacity automatically based on demand?

- **A.** Amazon Neptune.
- **B.** Amazon Aurora.
- **C.** Amazon RDS for SQL Server.
- **D.** Amazon RDS for PostgreSQL.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Amazon Aurora is a MySQL and PostgreSQL-compatible relational database built for the cloud. 'Aurora Serverless' or standard Aurora (with read replicas) can scale capacity. Note: The question asks for a service that can scale capacity automatically - Aurora does this better than standard RDS.
</details>

## Question #789

A web developer is concerned that a DDoS attack could target an application. Which AWS services or features can help protect against such an attack? (Choose two.)

- **A.** AWS Shield
- **B.** AWS CloudTrail
- **C.** Amazon CloudFront
- **D.** AWS Support Center
- **E.** AWS Service Health Dashboard

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, C

AWS Shield protects against DDoS attacks, and its Standard tier covers all customers automatically. Amazon CloudFront serves traffic from edge locations, which absorbs and spreads out an attack before it reaches the application. CloudTrail only records API activity, and the health dashboard only reports service status.
</details>

## Question #790

Which is the MINIMUM AWS Support plan that allows for one-hour target response time for support cases?

- **A.** Enterprise.
- **B.** Business Support+.
- **C.** Developer
- **D.** Basic

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Business Support+ targets a response within one hour when a production system is down. Basic Support has no technical support cases, Developer Support had slower targets, and Enterprise Support also meets the target but is a higher plan.
</details>

## Question #791

Which of the following AWS services provide compute resources? (Choose two.)

- **A.** AWS Lambda
- **B.** Amazon Elastic Container Service (Amazon ECS)
- **C.** AWS CodeDeploy
- **D.** Amazon Glacier
- **E.** AWS Organizations

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, B

Compute resources: 'AWS Lambda' and 'Amazon Elastic Container Service (Amazon ECS)' (Manages compute/containers).
</details>

## Question #792

Which of the following is a shared control between the customer and AWS?

- **A.** Providing a key for Amazon S3 client-side encryption
- **B.** Configuration of an Amazon EC2 instance
- **C.** Environmental controls of physical AWS data centers
- **D.** Awareness and training

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

In a shared control, AWS and the customer each act in their own area: AWS trains its employees, and customers must train theirs. Environmental controls in data centers belong to AWS alone, while client-side encryption keys and EC2 instance configuration belong to the customer.
</details>

## Question #793

Which feature of the AWS Cloud will support an international company’s requirement for low latency to all of its customers?

- **A.** Fault tolerance.
- **B.** Global reach.
- **C.** Pay-as-you-go pricing.
- **D.** High availability.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Support international low latency: 'Global reach' (Global Infrastructure).
</details>

## Question #794

Which of the following is a fast and reliable NoSQL database service?

- **A.** Amazon Redshift.
- **B.** Amazon RDS.
- **C.** Amazon DynamoDB.
- **D.** Amazon S3.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Amazon DynamoDB is a managed NoSQL database for key-value and document data, designed for single-digit millisecond performance at any scale. Amazon RDS and Amazon Redshift are relational services, for transactions and data warehousing, and Amazon S3 is object storage rather than a database.
</details>

## Question #795

A company needs an Amazon S3 bucket that cannot have any public objects due to compliance requirements. How can this be accomplished?

- **A.** Enable S3 Block Public Access from the AWS Management Console.
- **B.** Hold a team meeting to discuss the importance if only uploading private S3 objects.
- **C.** Require all S3 objects to be manually approved before uploading.
- **D.** Create a service to monitor all S3 uploads and remove any public uploads.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

S3 Block Public Access overrides bucket policies and ACLs that would grant public access, so objects cannot be made public by mistake while it is on. Meetings and manual approval depend on people, and a service that removes public uploads acts only after an object was already exposed.
</details>

## Question #796

For new AWS customers, what is the EASIEST way to launch a simple WordPress website on AWS?

- **A.** Run WordPress on an Amazon Lightsail instance.
- **B.** Install WordPress on an Amazon EC2 instance.
- **C.** Use the Amazon S3 Web hosting feature.
- **D.** Host the website directly on AWS Cloud Development Kit (AWS CDK).

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Amazon Lightsail is the easiest way to launch and manage a virtual private server and common applications like WordPress.
</details>

## Question #797

What is a user responsible for when running an application in the AWS Cloud?

- **A.** Managing physical hardware
- **B.** Updating the underlying hypervisor
- **C.** Providing a list of users approved for data center access
- **D.** Managing application software updates

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Customers manage the software they run in the cloud, including application updates. AWS manages the physical hardware, the hypervisor and physical access to its data centers.
</details>

## Question #798

A company must ensure that its endpoint for a database instance remains the same after a single Availability Zone service interruption. The application needs to resume database operations without the need for manual administrative intervention. How can these requirements be met?

- **A.** Use multiple Amazon Route 53 routes to the standby database instance endpoint hosted on AWS Storage Gateway.
- **B.** Configure Amazon RDS Multi-Availability Zone deployments with automatic failover to the standby.
- **C.** Add multiple Application Load Balancers and deploy the database instance with AWS Elastic Beanstalk.
- **D.** Deploy a single Network Load Balancer to distribute incoming traffic across multiple Amazon CloudFront origins.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

An Amazon RDS Multi-AZ deployment keeps a synchronized standby in another Availability Zone. When the primary fails, RDS promotes the standby automatically and points the same endpoint name to it, so the application reconnects without administrator action. Load balancers, CloudFront and Storage Gateway do not provide database failover.
</details>

## Question #799

A user who wants to get help with billing and reactivate a suspended account should submit an account and billing request to:

- **A.** the AWS Support forum
- **B.** AWS Abuse
- **C.** an AWS Solutions Architect
- **D.** AWS Support

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

AWS Support handles account and billing cases, and every customer can open them, including those on the Basic plan. AWS Abuse deals with reports of harmful use of AWS resources, Solutions Architects advise on design, and a public forum cannot act on a private account.
</details>

## Question #800

Why do many startup companies prefer AWS over traditional on-premises solutions? (Choose TWO)

- **A.** AWS allows them to pay later when their business succeed.
- **B.** AWS can build complete data centers faster than any other Cloud provider.
- **C.** Using AWS, they can reduce time-to-market by focusing on business activities rather than on building and managing data centers.
- **D.** AWS removes the need to invest in operational expenditure.
- **E.** Using AWS allows companies to replace large capital expenditure with low variable costs.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C, E

Startups prefer AWS because it allows them to 'Replace large capital expenditure with low variable costs' (saving cash flow) and 'Reduce time-to-market' by focusing on their product, not infrastructure.
</details>

## Question #801

Which of the following can be described as a global content delivery network (CDN) service?

- **A.** AWS VPN.
- **B.** AWS Direct Connect.
- **C.** AWS Regions.
- **D.** Amazon CloudFront.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Amazon CloudFront is a global Content Delivery Network (CDN) service that securely delivers data, videos, applications, and APIs to customers globally with low latency and high transfer speeds.
</details>

## Question #802

Which of the following is one of the benefits of moving infrastructure from an on-premises data center to AWS?

- **A.** Free support for all enterprise customers.
- **B.** Automatic data protection.
- **C.** Reduced Capital Expenditure (CapEx).
- **D.** AWS holds responsibility for managing customer applications.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Moving to AWS reduces Capital Expenditure (CapEx). Instead of investing heavily in data centers and servers before you know how you’re going to use them, you can pay only when you consume computing resources, and pay only for how much you consume (Variable Expense/OpEx).
</details>

## Question #803

Which AWS service should a cloud practitioner use to identify security vulnerabilities of an AWS account?

- **A.** AWS Secrets Manager
- **B.** Amazon Cognito
- **C.** Amazon Macie
- **D.** AWS Trusted Advisor

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

AWS Trusted Advisor checks the account against security best practices, such as MFA on the root user and security groups with unrestricted access. Amazon Macie finds sensitive data in Amazon S3, AWS Secrets Manager stores credentials, and Amazon Cognito signs in application users.
</details>

## Question #804

Which service is best for storing common database query results, which helps to alleviate database access load?

- **A.** Amazon Machine Learning.
- **B.** Amazon SQS.
- **C.** Amazon ElastiCache.
- **D.** Amazon EC2 Instance Store.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Amazon ElastiCache is best for storing common query results to alleviate database load (Caching).
</details>

## Question #805

How would an AWS customer easily apply common access controls to a large set of users?

- **A.** Apply an IAM policy to an IAM group.
- **B.** Apply an IAM policy to an IAM role.
- **C.** Apply the same IAM policy to all IAM users with access to the same workload.
- **D.** Apply an IAM policy to an Amazon Cognito user pool.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Apply common access controls by 'Applying an IAM policy to an IAM group', then adding users to that group.
</details>

## Question #806

Which of the following is used to control network traffic in AWS? (Choose TWO)

- **A.** Network Access Control Lists (NACLs).
- **B.** Key Pairs.
- **C.** Access Keys.
- **D.** IAM Policies.
- **E.** Security Groups.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, E

Network Access Control Lists (NACLs) and Security Groups are the primary features used to control network traffic in AWS. Security Groups act as a firewall for associated EC2 instances, while NACLs act as a firewall for associated subnets.
</details>

## Question #807

Which statement is true regarding AWS pricing? (Choose TWO)

- **A.** With the AWS pay-as-you-go pricing model, you don't have to pay any upfront fee.
- **B.** You have no responsibility for third-party software license costs.
- **C.** You only pay for the individual services that you need with no long-term contracts.
- **D.** For some services, you have to pay a startup fee in order to get the service running.
- **E.** There are no reservations on AWS, you only pay for what you use.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, C

Pay-as-you-go pricing needs no upfront payment, and you pay only for the services you use, without a long-term contract. AWS does offer reservations as an option for lower prices, so it is false that none exist, and customers can still owe license costs for third-party software.
</details>

## Question #808

What time-savings advantage is offered with the use of Amazon Rekognition?

- **A.** Amazon Rekognition provides automatic watermarking of images.
- **B.** Amazon Rekognition provides automatic detection of objects appearing in pictures.
- **C.** Amazon Rekognition provides the ability to resize millions of images automatically.
- **D.** Amazon Rekognition uses Amazon Mechanical Turk to allow humans to bid on object detection jobs.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Amazon Rekognition uses pre-trained machine learning models to label objects in images, which saves people from reviewing pictures by hand or building their own models. It does not watermark or resize images, and its detection is done by models rather than by human workers.
</details>

## Question #809

Which AWS networking service enables a company to create a virtual network within AWS?

- **A.** AWS Config
- **B.** Amazon Route 53
- **C.** AWS Direct Connect
- **D.** Amazon Virtual Private Cloud (Amazon VPC).

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Amazon VPC provides a logically isolated virtual network in which you choose the IP address ranges, subnets and routing. Route 53 is a DNS service, and AWS Direct Connect links an existing on-premises network to AWS rather than creating a network inside it.
</details>

## Question #810

A company is building an online cloud storage platform. They need a storage service that can scale capacity automatically, while minimizing cost. Which AWS storage service should the company use to meet these requirements?

- **A.** Amazon Simple Storage Service.
- **B.** Amazon Elastic Block Store.
- **C.** Amazon Elastic Container Service.
- **D.** AWS Storage Gateway.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Amazon S3 (Simple Storage Service) scales storage capacity automatically (infinite scaling) and is very cost-effective (pay only for what you use).
</details>

## Question #811

Which of the following does NOT belong to the AWS Cloud Computing models?

- **A.** Platform as a Service (PaaS).
- **B.** Infrastructure as a Service (IaaS).
- **C.** Software as a Service (SaaS).
- **D.** Networking as a Service (NaaS).

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Networking as a Service (NaaS) is not a standard category in the NIST cloud computing model definitions used by AWS. The three main models are Infrastructure as a Service (IaaS), Platform as a Service (PaaS), and Software as a Service (SaaS).
</details>

## Question #812

Which of the following compute resources are serverless? (Choose TWO)

- **A.** Amazon EC2.
- **B.** AWS Fargate.
- **C.** AWS Lambda.
- **D.** Amazon ECS.
- **E.** Amazon EMR.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B, C

Serverless compute options: 'AWS Fargate' (serverless for containers) and 'AWS Lambda' (serverless functions).
</details>

## Question #813

A company wants to try a third-party ecommerce solution before deciding to use it long term. Which AWS service or tool will support this effort?

- **A.** AWS Marketplace
- **B.** AWS Partner Network (APN)
- **C.** AWS Managed Services
- **D.** AWS Service Catalog

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

AWS Marketplace is a catalog of third-party software, and some products offer free trials or usage-based pricing, so a company can test one before committing. The AWS Partner Network is a program for partner companies, and AWS Service Catalog distributes products that an organization has already approved internally.
</details>

## Question #814

Which is a recommended pattern for designing a highly available architecture on AWS?

- **A.** Ensure that components have low-latency network connectivity.
- **B.** Run enough Amazon EC2 instances to operate at peak load.
- **C.** Ensure that the application is designed to accommodate failure of any single component.
- **D.** Use a monolithic application that handles all operations.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Design for HA: 'Ensure that the application is designed to accommodate failure of any single component' (Fault tolerance).
</details>

## Question #815

Under the AWS shared responsibility model, which of the following is a responsibility of AWS?

- **A.** Choosing the AWS KMS keys that encrypt objects stored in S3
- **B.** Applying AWS IAM security policies
- **C.** Patching the operating system on an Amazon EC2 instance
- **D.** Applying updates to the hypervisor

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

AWS operates the virtualization layer, including the hypervisor. Choosing encryption keys, applying IAM policies and patching the operating system of an EC2 instance are the customer's responsibility.
</details>

## Question #816

Which of the following is an example of horizontal scaling in the AWS Cloud?

- **A.** Replacing an existing EC2 instance with a larger, more powerful one.
- **B.** Increasing the compute capacity of a single EC2 instance to address the growing demands of an application.
- **C.** Adding more RAM capacity to an EC2 instance.
- **D.** Adding more EC2 instances of the same size to handle an increase in traffic.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Horizontal scaling involves adding more instances to your pool of resources (scaling out), whereas vertical scaling involves increasing the specifications (CPU, RAM) of an individual instance (scaling up). Adding more EC2 instances of the same size is a classic example of horizontal scaling.
</details>

## Question #817

Which AWS managed services can be used to extend an on-premises data center to the AWS network? (Choose two.)

- **A.** AWS VPN
- **B.** NAT gateway
- **C.** AWS Direct Connect
- **D.** Amazon Connect
- **E.** Amazon Route 53

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, C

AWS VPN connects an on-premises network to a VPC through encrypted tunnels, and AWS Direct Connect does so over a dedicated private connection. A NAT gateway only gives private subnets outbound access, Route 53 provides DNS, and Amazon Connect is a contact center service.
</details>

## Question #818

Which AWS service will help users determine if an application running on an Amazon EC2 instance has sufficient CPU capacity?

- **A.** Amazon CloudWatch
- **B.** AWS Config
- **C.** AWS CloudTrail
- **D.** Amazon Inspector

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Amazon CloudWatch collects the CPU utilization metric from EC2 instances, so users can see whether an instance is short of capacity and set an alarm. AWS Config tracks configuration, CloudTrail records API calls, and Amazon Inspector looks for vulnerabilities; none of them measures CPU load.
</details>

## Question #819

When running a workload in AWS, the customer is NOT responsible for: (Select TWO)

- **A.** Running penetration tests.
- **B.** Reserving capacity.
- **C.** Data center operations.
- **D.** Auditing and regulatory compliance.
- **E.** Infrastructure security.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C, E

Customers are NOT responsible for 'Data center operations' (physical security, power, cooling) and 'Infrastructure security' (physical hosts, network cables). These are AWS responsibilities.
</details>

## Question #820

What is the advantage of the AWS-recommended practice of "decoupling" applications?

- **A.** Allows treating an application as a single, cohesive unit.
- **B.** Reduces inter-dependencies so that failures do not impact other components of the application.
- **C.** Allows updates of any monolithic application quickly and easily.
- **D.** Allows tracking of any API call made to any AWS service.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Decoupling applications prevents cascading failures. By reducing inter-dependencies, if one component fails or is slow, other components can continue to function or queue work until the failed component recovers. This improves the overall application reliability.
</details>

## Question #821

Which of the following provides the ability to share the cost benefits of Reserved Instances across AWS accounts?

- **A.** AWS Cost Explorer between AWS accounts
- **B.** Linked accounts and consolidated billing
- **C.** Amazon Elastic Compute Cloud (Amazon EC2) Reserved Instance Utilization Report
- **D.** Amazon EC2 Instance Usage Report between AWS accounts

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

With consolidated billing, the linked accounts of an organization are treated together for billing, so a Reserved Instance discount bought in one account can apply to matching usage in another. Cost Explorer and the usage or utilization reports only display data and do not share discounts.
</details>

## Question #822

Which of the following is a benefit of the "Loose Coupling" architecture principle?

- **A.** It eliminates the need for change management.
- **B.** It allows for Cross-Region Replication.
- **C.** It helps AWS customers reduce Privileged Access to AWS resources.
- **D.** It allows individual application components or services to be modified without affecting other components.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Loose coupling 'allows individual application components or services to be modified without affecting other components', reducing the risk of cascading failures.
</details>

## Question #823

Which AWS service should be used to create a billing alarm?

- **A.** AWS Trusted Advisor
- **B.** AWS CloudTrail
- **C.** Amazon CloudWatch
- **D.** Amazon QuickSight

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Amazon CloudWatch receives estimated charges as a metric, and a billing alarm fires when the charges exceed the threshold you set. CloudTrail records API activity, Trusted Advisor gives recommendations, and QuickSight (now AWS Quick Sight) builds dashboards for business data.
</details>

## Question #824

Which of the following are examples of AWS-Managed Services, where AWS is responsible for the operational and maintenance burdens of running the service? (Choose TWO)

- **A.** Amazon VPC.
- **B.** Amazon DynamoDB.
- **C.** Amazon Elastic MapReduce.
- **D.** AWS IAM.
- **E.** Amazon Elastic Compute Cloud.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B, C

Amazon DynamoDB is fully managed, so AWS runs the servers, operating system and patching. Amazon EMR provisions clusters and installs big data frameworks for you, which removes most of the work of running them yourself. With Amazon EC2, the customer manages the guest operating system.
</details>

## Question #825

You have set up consolidated billing for several AWS accounts. One of the accounts has purchased a number of reserved instances for 3 years. Which of the following is true regarding this scenario?

- **A.** The Reserved Instance discounts can only be shared with the management account.
- **B.** All accounts can receive the hourly cost benefit of the Reserved Instances.
- **C.** The purchased instances will have better performance than On-demand instances.
- **D.** There are no cost benefits from using consolidated billing; It is for informational purposes only.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

With Consolidated Billing in AWS Organizations, all accounts in the organization are treated as one account for billing purposes. This means that the hourly cost benefit of Reserved Instances purchased in one account can be applied to usage in other accounts if the purchasing account is not using them, maximizing savings.
</details>

## Question #826

Which AWS service can automate configuration management by running Chef recipes and Ansible playbooks?

- **A.** AWS Config
- **B.** AWS Systems Manager
- **C.** AWS CloudFormation
- **D.** AWS Service Catalog

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

AWS Systems Manager State Manager keeps managed nodes in a defined state and can run Chef recipes and Ansible playbooks. AWS Config records and evaluates configurations, CloudFormation provisions infrastructure from templates, and Service Catalog manages approved products.
</details>

## Question #827

Which of the following factors should be considered when determining the region in which AWS Resources will be deployed? (Choose TWO)

- **A.** The AWS Region’s security level.
- **B.** Data sovereignty.
- **C.** Cost.
- **D.** The planned number of VPCs.
- **E.** Geographic proximity to the company's location.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B, C

When choosing a Region, you should consider 'Data sovereignty' (compliance laws requiring data to stay in a country) and 'Cost' (prices vary by region).
</details>

## Question #828

As part of the AWS Migration Acceleration Program (MAP), what does AWS provide to accelerate Enterprise adoption of AWS? (Choose TWO)

- **A.** AWS Partners.
- **B.** AWS Artifact.
- **C.** AWS Professional Services.
- **D.** Amazon Athena.
- **E.** Amazon PinPoint.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, C

The AWS MAP program leverages 'AWS Partners' (consulting expertise) and 'AWS Professional Services' to help enterprises migrate. (Artifact, Athena, Pinpoint are tools, not migration acceleration resources in this context).
</details>

## Question #829

A company is looking for a scalable data warehouse solution. Which of the following AWS solutions would meet the company’s needs?

- **A.** Amazon Simple Storage Service (Amazon S3).
- **B.** Amazon DynamoDB.
- **C.** Amazon Kinesis.
- **D.** Amazon Redshift.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Amazon Redshift is a data warehouse built for complex SQL analytics over very large datasets, and it can scale as the data grows. Amazon S3 is object storage, DynamoDB is a NoSQL database for fast lookups, and Kinesis ingests and processes streaming data.
</details>

## Question #830

Which of the following statements describes the AWS Cloud’s agility?

- **A.** AWS allows you to host your applications in multiple regions around the world.
- **B.** AWS provides customizable hardware at the lowest possible cost.
- **C.** AWS allows you to provision resources in minutes.
- **D.** AWS allows you to pay upfront to reduce costs.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Agility in the cloud refers to the speed at which you can provision resources. 'AWS allows you to provision resources in minutes' allows businesses to innovate faster and respond to change quickly.
</details>

## Question #831

For some services, AWS automatically replicates data across multiple Availability Zones to provide fault tolerance in the event of a server failure or Availability Zone outage. Select TWO services that automatically replicate data across Availability Zones.

- **A.** Instance Store.
- **B.** S3.
- **C.** DynamoDB.
- **D.** Amazon Route 53.
- **E.** AWS VPN.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B, C

Services that replicate data across AZs automatically: 'S3' (Standard classes) and 'DynamoDB'. Instance Store does not. VPN is networking.
</details>

## Question #832

Which of the following services could be used to deploy an application to servers running on-premises? (Select TWO)

- **A.** AWS Elastic Beanstalk.
- **B.** AWS Systems Manager.
- **C.** AWS CodeDeploy.
- **D.** AWS Batch.
- **E.** AWS X-Ray.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B, C

AWS CodeDeploy deploys application revisions to registered on-premises servers, and AWS Systems Manager can run commands and scripts on on-premises servers that are registered as managed nodes. Elastic Beanstalk deploys to AWS resources, AWS Batch runs batch jobs, and AWS X-Ray traces requests.
</details>

## Question #833

Which AWS Support plan includes a billing concierge service?

- **A.** Premium Support.
- **B.** Business Support+.
- **C.** Enterprise Support.
- **D.** Standard Support.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Enterprise Support includes a billing concierge for account and billing questions. Business Support+ includes 24/7 billing support without a concierge, and Premium and Standard are not AWS Support plans.
</details>

## Question #834

A company is migrating production workloads to AWS, and they are concerned about cost management across different departments. Which option should the company implement to categorize and track AWS spending?

- **A.** Use the AWS Pricing Calculator service to monitor the costs incurred by each department.
- **B.** Use Amazon Aurora to forecast AWS spending based on usage.
- **C.** Apply cost allocation tags to segment AWS costs by different projects and departments.
- **D.** Configure AWS Price List API to receive billing updates for each department automatically.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Cost allocation tags label resources by project or department, so AWS cost reports can break down spending by those labels. AWS Pricing Calculator only estimates planned costs, Amazon Aurora is a database, and the AWS Price List API provides service prices rather than department bills.
</details>

## Question #835

Which AWS services can be used to improve the performance of a global application and reduce latency for its users? (Choose TWO)

- **A.** AWS KMS.
- **B.** AWS Global accelerator.
- **C.** AWS Direct Connect.
- **D.** AWS Glue.
- **E.** Amazon CloudFront.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B, E

AWS Global Accelerator improves the availability and performance of your applications with local or global users. Amazon CloudFront is a CDN that reduces latency by caching content at edge locations close to users.
</details>

## Question #836

Which of the following is NOT a factor when estimating the costs of Amazon EC2? (Choose TWO)

- **A.** The amount of time the instances will be running.
- **B.** Number of security groups.
- **C.** Allocated Elastic IP Addresses.
- **D.** Number of Hosted Zones.
- **E.** Number of instances.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B, D

EC2 costs are driven by Instance Type, Region, AMI, and usage duration. 'Number of security groups' is NOT a cost factor (they are free). 'Number of Hosted Zones' is a Route 53 cost, not EC2. So B and D are NOT EC2 cost factors.
</details>

## Question #837

A company is considering migrating its applications to AWS. The company wants to compare the cost of running the workload on-premises to running the equivalent workload on the AWS platform. Which tool can be used to perform this comparison?

- **A.** AWS Simple Monthly Calculator
- **B.** Migration Evaluator
- **C.** AWS Billing and Cost Management console
- **D.** Cost Explorer

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Migration Evaluator analyzes on-premises usage and builds a business case that compares it with projected AWS costs. The Simple Monthly Calculator only estimated AWS costs and has been retired, while Cost Explorer and the billing console show costs for existing AWS usage.
</details>

## Question #838

An architecture design includes Amazon EC2, an Elastic Load Balancer, and Amazon RDS. What is the BEST way to get a monthly cost estimation for this architecture?

- **A.** Open an AWS Support case, provide the architecture proposal, and ask for a monthly cost estimation.
- **B.** Collect the published prices of the AWS services and calculate the monthly estimate.
- **C.** Use the AWS Pricing Calculator to estimate the monthly cost.
- **D.** Use the AWS Total Cost of Ownership (TCO) Calculator to estimate the monthly cost.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

AWS Pricing Calculator models an architecture before it is built and returns a monthly estimate. Adding up published prices by hand is slow and error-prone, AWS Support does not prepare estimates, and the TCO Calculator compared on-premises and AWS costs before it was retired.
</details>

## Question #839

Which Amazon EC2 pricing model is the MOST cost efficient for an uninterruptible workload that runs once a year for 24 hours?

- **A.** On-Demand Instances
- **B.** Reserved Instances
- **C.** Spot Instances
- **D.** Dedicated Instances

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

On-Demand Instances need no commitment, and AWS does not reclaim them the way it can reclaim Spot Instances. A Reserved Instance would be paid for all year but used for only one day, and Dedicated Instances cost more without adding a benefit here.
</details>

## Question #840

AnyCompany recently purchased Example Corp. Both companies use AWS resources, and AnyCompany wants a single aggregated bill. Which option allows AnyCompany to receive a single bill?

- **A.** Example Corp. must submit a request to its AWS solutions architect or AWS technical account manager to link the accounts and consolidate billing.
- **B.** AnyCompany must create a new support case in the AWS Support Center requesting that both bills be combined.
- **C.** Send an invitation to join the organization from AnyCompany's AWS Organizations management account to Example Corp.
- **D.** Migrate the Example Corp. VPCs, Amazon EC2 instances, and other resources into the AnyCompany AWS account.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

When the invited account joins the organization in AWS Organizations, consolidated billing combines the charges of both companies into one bill paid by the management account. No support case or AWS employee is needed to link accounts, and migrating every resource would be far more work with no billing benefit.
</details>

## Question #841

A company is expecting a short-term spike in internet traffic for its application. During the traffic increase, the application cannot be interrupted. The company also needs to minimize cost and maximize flexibility. Which Amazon EC2 instance type should the company use to meet these requirements?

- **A.** On-Demand Instances
- **B.** Spot Instances
- **C.** Reserved Instances
- **D.** Dedicated Hosts

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

On-Demand Instances run without interruption for as long as they are needed and require no long-term commitment, which suits a short spike. Spot Instances cost less but can be interrupted, Reserved Instances require a one-year or three-year term, and Dedicated Hosts add the cost of a whole physical server.
</details>

## Question #842

An external auditor is requesting a log of all accesses to the AWS resources in the company’s account. Which of the following services will provide the auditor with the requested information?

- **A.** AWS CloudTrail.
- **B.** Amazon CloudFront.
- **C.** AWS CloudFormation.
- **D.** Amazon CloudWatch.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

AWS CloudTrail records API activity in the account, including who made each call, when and from where. Management events are logged by default, while data events, such as access to S3 objects, must be enabled. This provides the audit trail required by the auditor.
</details>

## Question #843

A company has discovered that multiple S3 buckets were deleted, but it is unclear who deleted the buckets. Which of the following can the company use to determine the identity that deleted the buckets?

- **A.** SNS logs.
- **B.** SQS logs.
- **C.** CloudWatch Logs.
- **D.** CloudTrail logs.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

AWS CloudTrail records API activity in your AWS account, including who made the call, when, and from where. This is the tool to use to identify who deleted an S3 bucket.
</details>

## Question #844

Which security service automatically recognizes and classifies sensitive data or intellectual property on AWS?

- **A.** Amazon GuardDuty.
- **B.** Amazon Macie.
- **C.** Amazon Inspector.
- **D.** AWS Shield.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Amazon Macie automatically recognizes and classifies sensitive data (PII) using ML.
</details>

## Question #845

You have just hired a skilled sys-admin to join your team. As usual, you have created a new IAM user for him to interact with AWS services. On his first day, you ask him to create snapshots of all existing Amazon EBS volumes and save them in a new Amazon S3 bucket. However, the new member reports back that he is unable to create neither EBS snapshots nor S3 buckets. What might prevent him from doing this simple task?

- **A.** EBS and S3 are accessible only to the root account owner.
- **B.** The systems administrator must contact AWS Support first to activate his new IAM account.
- **C.** There is not enough space in S3 to store the snapshots.
- **D.** There is a non-explicit deny to all new users.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

By default, a new IAM user has NO permissions (implicit deny). There is a 'non-explicit deny to all new users' (meaning nothing is allowed unless explicitly allowed). You must attach a policy granting permissions.
</details>

## Question #846

How can you view the distribution of AWS spending in one of your AWS accounts?

- **A.** By using Amazon VPC console.
- **B.** By contacting the AWS Support team.
- **C.** By using AWS Cost Explorer.
- **D.** By contacting the AWS Finance team.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

AWS Cost Explorer is a tool that enables you to visualize, understand, and manage your AWS costs and usage over time. You can view data by service, linked account, or tag to see the distribution of spending.
</details>

## Question #847

You are working on a project that involves creating thumbnails of millions of images. Consistent uptime is not an issue, and continuous processing is not required. Which EC2 buying option would be the most cost-effective?

- **A.** Reserved Instances.
- **B.** On-demand Instances.
- **C.** Dedicated Instances.
- **D.** Spot Instances.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Spot Instances allow you to use spare Amazon EC2 computing capacity for a significantly reduced cost (up to 90% off). Since the workload requires processing millions of images but 'uptime is not an issue' and it can be interrupted, Spot Instances are the most cost-effective choice.
</details>

## Question #848

A Cloud Practitioner must determine if any security groups in an AWS account have been provisioned to allow unrestricted access for specific ports. What is the SIMPLEST way to do this?

- **A.** Review the inbound rules for each security group in the Amazon EC2 management console to check for source 0.0.0.0/0.
- **B.** Run AWS Trusted Advisor and review the findings.
- **C.** Open the AWS IAM console and check the inbound rule filters for open access.
- **D.** In AWS Config, create a custom rule that invokes an AWS Lambda function to review firewall rules for inbound access.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

AWS Trusted Advisor has built-in security checks that flag security groups allowing unrestricted access to specific ports, so the findings are ready to review. Checking every group by hand or writing a custom AWS Config rule takes more work, and the IAM console does not show security group rules.
</details>

## Question #849

An organization has decided to purchase an Amazon EC2 Reserved Instance (RI) for three years in order to reduce costs. It is possible that the application workloads could change during the reservation period. What is the EC2 Reserved Instance (RI) type that will allow the company to exchange the purchased reserved instance for another reserved instance with higher computing power if they need to?

- **A.** Elastic RI.
- **B.** Premium RI.
- **C.** Standard RI.
- **D.** Convertible RI.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Convertible Reserved Instances allow you to exchange the instance for another Reserved Instance with new attributes (instance family, instance type, platform, scope, or tenancy) as long as the exchange results in the creation of Reserved Instances of equal or greater value.
</details>

## Question #850

What are two advantages of using Cloud Computing over using traditional data centers? (Choose TWO)

- **A.** Reserved Compute capacity.
- **B.** Eliminating Single Points of Failure (SPOFs).
- **C.** Distributed infrastructure.
- **D.** Virtualized compute resources.
- **E.** Dedicated hosting.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B, C

AWS runs workloads across multiple Availability Zones and Regions. This distributed infrastructure lets customers remove single points of failure without building several data centers. Virtualization, dedicated hosting and reserved capacity are also available in traditional data centers.
</details>

## Question #851

What credential components are required to gain programmatic access to an AWS account? (Select TWO)

- **A.** An access key ID.
- **B.** A primary key.
- **C.** A secret access key.
- **D.** A user ID.
- **E.** A secondary key.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, C

Programmatic requests through the AWS CLI, SDKs or API are signed with an access key, which has two parts: an access key ID that identifies the key and a secret access key that creates the signature. A user ID alone cannot sign requests, and primary and secondary keys are not AWS credential types.
</details>

## Question #852

A company has deployed a new web application on multiple Amazon EC2 instances. Which of the following should they use to ensure that the incoming HTTP traffic is distributed evenly across the instances?

- **A.** AWS EC2 Auto Recovery.
- **B.** AWS Auto Scaling.
- **C.** AWS Network Load Balancer.
- **D.** AWS Application Load Balancer.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

AWS Application Load Balancer (ALB) is used to distribute incoming HTTP/HTTPS traffic across multiple targets, such as EC2 instances. It operates at the application layer (Layer 7).
</details>

## Question #853

You are working as a web app developer. You are currently facing issues in media playback for mobile devices because your media format is not supported. Which of the following AWS services can help you convert your media into another format?

- **A.** AWS Elemental MediaConvert.
- **B.** Amazon Pinpoint.
- **C.** Amazon S3.
- **D.** Amazon Rekognition.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

AWS Elemental MediaConvert is a file-based video processing service that converts media into formats that play on different devices. It is the current alternative to Amazon Elastic Transcoder, which has been shut down. Amazon S3 only stores files, and Amazon Rekognition analyzes images and video.
</details>

## Question #854

Amazon Route 53 enables users to:

- **A.** encrypt data in transit
- **B.** register DNS domain names
- **C.** generate and manage SSL certificates
- **D.** establish a dedicated network connection to AWS

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Amazon Route 53 is a DNS service that also acts as a domain registrar, so users can register domain names and route traffic for them. SSL/TLS certificates are managed by AWS Certificate Manager, and dedicated network connections to AWS come from AWS Direct Connect.
</details>

## Question #855

Under the shared responsibility model; which of the following areas are the customer's responsibility? (Choose two.)

- **A.** Firmware upgrades of network infrastructure
- **B.** Patching of operating systems
- **C.** Patching of the underlying hypervisor
- **D.** Physical security of data centers
- **E.** Configuration of the security group

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B, E

Customers control the guest operating systems and network access rules of their own resources, so patching operating systems, as on Amazon EC2, and configuring security groups are their tasks. AWS operates the layers below: network infrastructure firmware, the hypervisor and the physical security of data centers.
</details>

## Question #856

A user needs to generate a report that outlines the status of key security checks in an AWS account. The report must include: (The status of Amazon S3 bucket permissions, Whether multi-factor authentication is enabled for the AWS account root user, If any security groups are configured to allow unrestricted access.) Where can all this information be found in one location?

- **A.** Amazon QuickSight dashboard
- **B.** AWS CloudTrail trails
- **C.** AWS Trusted Advisor report
- **D.** IAM credential report

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

AWS Trusted Advisor includes checks for S3 bucket permissions, MFA on the root user and security groups with unrestricted access, all in one place. The IAM credential report covers only user credentials such as MFA status, and CloudTrail records API activity instead of evaluating security settings.
</details>

## Question #857

Which of the following is an AWS-managed compute service?

- **A.** Amazon SWF.
- **B.** Amazon EC2.
- **C.** AWS Lambda.
- **D.** Amazon Aurora.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

AWS Lambda is a 'managed compute service' (Serverless). EC2 is unmanaged (IaaS).
</details>

## Question #858

A customer is deploying a new application and needs to choose an AWS Region. Which of the following factors could influence the customer’s decision? (Select TWO)

- **A.** Reduced latency to users.
- **B.** The application’s presentation in the local language.
- **C.** Data sovereignty compliance.
- **D.** Cooling costs in hotter climates.
- **E.** Proximity to the customer’s office for on-site visits.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, C

A Region close to users reduces network latency, and data sovereignty rules may require data to stay in a particular country or area. Application language does not depend on the Region, cooling is handled by AWS, and customers cannot visit AWS data centers for on-site work.
</details>

## Question #859

What does AWS provide to help deploy common solutions on AWS with the least amount of effort and time?

- **A.** Amazon Aurora.
- **B.** Amazon CloudWatch.
- **C.** AWS Solutions Library.
- **D.** AWS OpsWorks.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

The AWS Solutions Library offers vetted solutions and guidance that reduce the effort of building common use cases, and is where AWS now points users of the former AWS Quick Starts. Amazon Aurora is a database, and Amazon CloudWatch is a monitoring service.
</details>

## Question #860

Which of the following are valid Amazon EC2 Reserved Instance types? (Choose TWO)

- **A.** Convertible.
- **B.** Expedited.
- **C.** Bulk.
- **D.** Spot.
- **E.** Standard.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, E

Valid EC2 Reserved Instance types are 'Convertible' and 'Standard'. 'Expedited' and 'Bulk' are Glacier retrieval options.
</details>

## Question #861

A company wants to migrate its applications to a VPC on AWS. These applications will need to access on-premises resources. What combination of actions will enable the company to accomplish this goal? (Choose two.)

- **A.** Use the AWS Service Catalog to identify a list of on-premises resources that can be migrated.
- **B.** Build a VPN connection between an on-premises device and a virtual private gateway in the new VPC.
- **C.** Use Amazon Athena to query data from the on-premises database servers.
- **D.** Connect the company's on-premises data center to AWS using AWS Direct Connect.
- **E.** Leverage Amazon CloudFront to restrict access to static web content provided through the company's on-premises web servers.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B, D

An AWS VPN connection links an on-premises device to a virtual private gateway over the internet, and AWS Direct Connect provides a dedicated private connection. Either gives applications in the VPC a network path to on-premises resources. Service Catalog, Athena and CloudFront do not connect a VPC to an on-premises network.
</details>

## Question #862

What is the lowest-cost, durable storage option for retaining database backups for immediate retrieval?

- **A.** Amazon S3
- **B.** Amazon S3 Glacier Deep Archive
- **C.** Amazon EBS
- **D.** Amazon EC2 Instance Store

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Amazon S3 offers low-cost, highly durable storage with immediate access. S3 Glacier Deep Archive is cheaper but takes hours to retrieve data, Amazon EBS costs more, and an EC2 instance store is not durable.
</details>

## Question #863

A user has limited knowledge of AWS services, but wants to quickly deploy a scalable Node.js application in the AWS Cloud. Which service should be used to deploy the application?

- **A.** AWS CloudFormation
- **B.** AWS Elastic Beanstalk
- **C.** Amazon EC2
- **D.** AWS OpsWorks

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

AWS Elastic Beanstalk supports Node.js and handles provisioning, load balancing, scaling and health monitoring once the code is uploaded, so little AWS knowledge is needed. With CloudFormation the user must define the infrastructure in a template, and with Amazon EC2 the user must configure the servers and scaling.
</details>

## Question #864

Which AWS service provides a customized view of the health of specific AWS services that power a customer’s workloads running on AWS?

- **A.** AWS Health Dashboard - Service health.
- **B.** AWS X-Ray.
- **C.** AWS Health Dashboard - Your account health.
- **D.** Amazon CloudWatch.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

The account health view shows events that affect the services and resources in your own account. The Service health view shows public events for all AWS services, X-Ray traces application requests, and CloudWatch collects metrics and logs.
</details>

## Question #865

Which of the following steps should be taken by a customer when conducting penetration testing on AWS?

- **A.** Conduct penetration testing using Amazon Inspector, and then notify AWS support.
- **B.** Request and wait for approval from the customer’s internal security team, and then conduct testing.
- **C.** Notify AWS support, and then conduct testing immediately.
- **D.** Conduct testing without prior approval on the services that AWS lists as permitted, following the AWS penetration testing policy.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

AWS allows customers to run penetration tests against their own resources on permitted services without prior approval or notification. Testing that includes command and control (C2) needs prior approval, and denial of service attacks are prohibited.
</details>

## Question #866

Which of the following are factors in determining the appropriate database technology to use for a specific workload? (Choose TWO)

- **A.** Availability Zones.
- **B.** Data sovereignty.
- **C.** The number of reads and writes per second.
- **D.** The nature of the queries.
- **E.** Software bugs.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C, D

When choosing a database, you consider 'The nature of the queries' (Relational vs Key-Value vs Graph) and 'The number of reads and writes per second' (Throughput requirements).
</details>

## Question #867

Which design principles for cloud architecture are recommended when re-architecting a large monolithic application? (Select TWO)

- **A.** Use manual monitoring.
- **B.** Use fixed servers.
- **C.** Implement loose coupling.
- **D.** Rely on individual components.
- **E.** Design for scalability.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C, E

Loose coupling splits a monolith into components that can change, fail and scale without bringing down the others. Designing for scalability lets those components add or remove capacity as demand changes. Fixed servers, manual monitoring and reliance on individual components keep the limits and single points of failure of the old design.
</details>

## Question #868

A user deploys an Amazon RDS DB instance in multiple Availability Zones. This strategy involves which pillar of the AWS Well-Architected Framework?

- **A.** Performance efficiency
- **B.** Reliability
- **C.** Cost optimization
- **D.** Security

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Reliability covers the ability of a workload to keep working and recover from failures. A Multi-AZ RDS deployment keeps a standby in another Availability Zone and fails over to it automatically. Performance efficiency is about using resources effectively, and a standby in a Multi-AZ instance deployment does not serve read traffic.
</details>

## Question #869

A company is migrating its on-premises database to Amazon RDS. What should the company do to ensure Amazon RDS costs are kept to a minimum?

- **A.** Right-size before and after migration.
- **B.** Use a Multi-Region Active-Passive architecture.
- **C.** Combine On-demand Capacity Reservations with Saving Plans.
- **D.** Use a Multi-Region Active-Active architecture.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

To keep costs to a minimum in RDS, you should 'Right-size' your instances (choose the smallest instance type that meets your performance needs) before and after migration to avoid paying for unneeded capacity.
</details>

## Question #870

Which AWS Service offers volume discounts based on usage?

- **A.** Amazon VPC.
- **B.** Amazon S3.
- **C.** Amazon Lightsail.
- **D.** AWS Cost Explorer.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Amazon S3 offers volume discounts (tiered pricing) where the price per GB decreases as you store more data.
</details>

## Question #871

The AWS account administrator of your company has been fired. With the permissions granted to him as an administrator, he was able to create multiple IAM user accounts and access keys. Additionally, you are not sure whether he has access to the AWS root account or not. What should you do immediately to protect your AWS infrastructure? (Choose TWO)

- **A.** Download all the attached policies in a safe place.
- **B.** Delete all IAM accounts and recreate them.
- **C.** Use the CloudWatch service to check all API calls that have been made in your account since the administrator was fired.
- **D.** Rotate all access keys.
- **E.** Change the email address and password of the root user account and enable MFA.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D, E

Immediate actions: 'Rotate all access keys' (invalidate old ones) and 'Change the email address and password of the root user account' (secure the root).
</details>

## Question #872

Which of the following services falls under the responsibility of the customer to maintain operating system configuration, security patching, and networking?

- **A.** Amazon RDS.
- **B.** Amazon EC2.
- **C.** Amazon ElastiCache.
- **D.** AWS Fargate.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Amazon EC2 provides virtual servers, so the customer configures and patches the guest operating system and sets up networking such as security groups. With Amazon RDS, Amazon ElastiCache and AWS Fargate, AWS manages and patches the underlying operating system.
</details>

## Question #873

What does AWS Marketplace allow users to do? (Choose two.)

- **A.** Sell unused Amazon EC2 Spot Instances.
- **B.** Sell solutions to other AWS users.
- **C.** Buy third-party software that runs on AWS.
- **D.** Purchase AWS security and compliance documents.
- **E.** Order AWS Snowball.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B, C

AWS Marketplace is a digital catalog where vendors sell software and services to other AWS customers, and where customers find, buy and deploy third-party software that runs on AWS. Spot Instances cannot be resold, and AWS compliance documents are available through AWS Artifact, not bought in the Marketplace.
</details>

## Question #874

Which AWS Service provides the current status of all AWS Services in all AWS Regions?

- **A.** AWS Health Dashboard - Service health.
- **B.** AWS Management Console.
- **C.** Amazon CloudWatch.
- **D.** AWS Health Dashboard - Your account health.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

The Service health view of the AWS Health Dashboard (health.aws.amazon.com/health/status) shows the status of all AWS services across Regions. The account health view shows only events that affect your own account and resources.
</details>

## Question #875

What is the minimum level of AWS support that provides 24x7 access to technical support engineers via phone and chat?

- **A.** Enterprise Support.
- **B.** Developer Support.
- **C.** Basic Support.
- **D.** Business Support+.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Business Support+ is the lowest plan with 24x7 phone, web and chat access to Cloud Support Engineers. Basic Support covers only account and billing questions, and Developer Support offered email access during business hours.
</details>

## Question #876

What are the Amazon RDS features that can be used to improve the availability of your database? (Choose TWO)

- **A.** AWS Regions.
- **B.** Multi-AZ Deployment.
- **C.** Automatic patching.
- **D.** Read Replicas.
- **E.** Edge Locations.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B, D

Multi-AZ deployments keep a standby in another Availability Zone and fail over automatically. Read replicas mainly scale reads, but they also help availability because they can serve reads while the source is unavailable and can be promoted if it fails. Patching, Regions and edge locations are not RDS availability features.
</details>

## Question #877

What is the MINIMUM AWS Support plan level that will provide users with access to the AWS Support API?

- **A.** Developer
- **B.** Enterprise
- **C.** Business Support+
- **D.** Basic

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

The AWS Support API, which automates support cases and Trusted Advisor operations, is available from Business Support+ upwards. Basic Support and Developer Support do not include it, and Enterprise Support is a higher plan than necessary.
</details>

## Question #878

You have AWS Basic support, and you have discovered that AWS resources you do not own are being used maliciously against your workloads and could compromise your data. What should you do?

- **A.** Contact the AWS Customer Service team.
- **B.** Contact the AWS Trust & Safety team (formerly the AWS Abuse team).
- **C.** Contact the AWS Concierge team.
- **D.** Contact the AWS Security team.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

The AWS Trust & Safety team handles reports of abusive activity coming from AWS resources, such as port scanning, spam or DDoS attacks. Reporting abuse does not require a paid Support plan.
</details>

## Question #879

You have been tasked with auditing the security of your VPC. As part of this process, you need to start by analyzing what inbound and outbound traffic is allowed on your EC2 instances. What two parts of the VPC do you need to check to accomplish this task?

- **A.** Network ACLs and Traffic Manager.
- **B.** Network ACLs and Subnets.
- **C.** Security Groups and Internet Gateways.
- **D.** Security Groups and Network ACLs.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Security Groups (stateful firewall at instance level) and Network ACLs (stateless firewall at subnet level) are the two main networking security layers to check in a VPC.
</details>

## Question #880

What are the benefits of consolidated billing for AWS Cloud services? (Choose two.)

- **A.** Volume discounts
- **B.** A minimal additional fee for use
- **C.** One bill for multiple accounts
- **D.** Installment payment options
- **E.** Custom cost and usage budget creation

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, C

Consolidated billing combines the usage of all accounts in an organization, so together they can reach lower volume pricing tiers, and it produces one bill for multiple accounts. It has no additional fee and offers no installment plans. Custom budgets are created with AWS Budgets.
</details>

## Question #881

You have migrated your application to AWS recently. How can you view the AWS costs applied to your account?

- **A.** Using the AWS Cost & Usage Report.
- **B.** Using the AWS Total Cost of Ownership (TCO) dashboard.
- **C.** Using the AWS CloudWatch logs dashboard.
- **D.** Using the Amazon VPC dashboard.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

The AWS Cost & Usage Report contains the most detailed cost and usage data for an account and delivers it to an Amazon S3 bucket. TCO tools compare or project costs before a migration instead of showing actual charges, while CloudWatch Logs and the VPC dashboard do not report account costs.
</details>

## Question #882

The TCO gap between AWS infrastructure and traditional infrastructure has widened over the recent years. Which of the following could be the reason for that?

- **A.** AWS helps customers invest more in capital expenditures.
- **B.** AWS automates all infrastructure operations, so customers save more on human resources costs.
- **C.** AWS continues to lower the cost of cloud computing for its customers.
- **D.** AWS secures AWS resources at no additional charge.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

The TCO gap widens because 'AWS continues to lower the cost of cloud computing' (economies of scale allowing price reductions) while on-premises costs often remain static or increase.
</details>

## Question #883

Which of the following Amazon EC2 pricing models allow customers to use existing server-bound software licenses?

- **A.** Spot Instances.
- **B.** Reserved Instances.
- **C.** Dedicated Hosts.
- **D.** On-Demand Instances.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Dedicated Hosts provide a physical server dedicated to one customer, with visibility of its sockets and cores, so existing per-socket, per-core or per-VM licenses can be used. On-Demand, Reserved and Spot Instances are purchasing options that do not by themselves give control over a physical server.
</details>

## Question #884

Which AWS service or feature is used to send both text and email messages from distributed applications?

- **A.** Amazon Simple Notification Service (Amazon SNS)
- **B.** Amazon Simple Email Service (Amazon SES)
- **C.** Amazon CloudWatch alerts
- **D.** Amazon Simple Queue Service (Amazon SQS)

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Amazon SNS is a publish/subscribe service that can deliver messages from distributed applications to subscribers by SMS text and email. Amazon SES sends only email, and Amazon SQS holds messages in a queue until another application component retrieves them.
</details>

## Question #885

Which of the following AWS security features is associated with an EC2 instance and functions to filter incoming traffic requests?

- **A.** AWS X-Ray.
- **B.** Network ACL.
- **C.** Security Groups.
- **D.** VPC Flow logs.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Security Groups transmit/filter traffic at the instance level (stateful firewall). Network ACLs operate at the subnet level (stateless firewall). VPC Flow logs monitor traffic but don't filter it.
</details>

## Question #886

Which of the below are responsibilities of the customer when using Amazon EC2? (Choose TWO)

- **A.** Protecting sensitive data.
- **B.** Patching of the underlying infrastructure.
- **C.** Setup and operation of managed databases.
- **D.** Maintaining consistent hardware components.
- **E.** Installing and configuring third-party software.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, E

With Amazon EC2, the customer manages the guest operating system, installed software and data, so protecting sensitive data and installing third-party software are customer tasks. AWS maintains the hardware and patches the underlying infrastructure.
</details>

## Question #887

Which service can identify the user that made the API call when an Amazon Elastic Compute Cloud (Amazon EC2) instance is terminated?

- **A.** Amazon CloudWatch
- **B.** AWS CloudTrail
- **C.** AWS X-Ray
- **D.** AWS Identity and Access Management (AWS IAM)

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

AWS CloudTrail records API calls such as TerminateInstances, including the identity that made the call, the time and the source IP address. IAM controls who may perform an action but does not keep a log of API calls, and CloudWatch focuses on metrics, logs and alarms.
</details>

## Question #888

A user needs an automated security assessment report that will identify unintended network access to Amazon EC2 instances and vulnerabilities on those instances. Which AWS service will provide this assessment report?

- **A.** EC2 security groups
- **B.** AWS Config
- **C.** Amazon Macie
- **D.** Amazon Inspector

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Amazon Inspector automatically scans EC2 instances for software vulnerabilities and unintended network exposure, and creates a detailed finding for each issue. AWS Config evaluates resource configurations, Amazon Macie looks for sensitive data in Amazon S3, and security groups filter traffic without assessing it.
</details>

## Question #889

Which of the following services is a MySQL-compatible database whose storage grows automatically by default, without configuring storage autoscaling?

- **A.** Amazon Elastic Compute Cloud (Amazon EC2)
- **B.** Amazon Relational Database Service (Amazon RDS) for MySQL
- **C.** Amazon Lightsail
- **D.** Amazon Aurora

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Amazon Aurora is MySQL-compatible, and its cluster volumes grow automatically as data increases. Amazon RDS for MySQL can also grow its storage, but only when storage autoscaling is enabled for the DB instance.
</details>

## Question #890

What function do security groups serve related Amazon Elastic Compute Cloud (Amazon EC2) instance security?

- **A.** Act as a virtual firewall for the Amazon EC2 instance.
- **B.** Secure AWS user accounts with AWS identity and Access Management (IAM) policies.
- **C.** Provide DDoS protection with AWS Shield.
- **D.** Use Amazon CloudFront to protect the Amazon EC2 instance.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

A security group controls the inbound and outbound traffic allowed to reach and leave an EC2 instance, so it acts as a virtual firewall. IAM policies control what identities may do in AWS, AWS Shield protects against DDoS attacks, and CloudFront delivers content.
</details>

## Question #891

Which of the following should be considered when performing a TCO analysis to compare the costs of running an application on AWS instead of on-premises?

- **A.** Application development.
- **B.** Market research.
- **C.** Business analysis.
- **D.** Physical hardware.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

When performing a TCO (Total Cost of Ownership) analysis, you compare the costs of 'Physical hardware', data center space, power, cooling, and IT labor on-premises versus the utility costs of AWS.
</details>

## Question #892

Under the AWS shared responsibility model, which of the following are customer responsibilities? (Choose two.)

- **A.** Setting up server-side encryption on an Amazon S3 bucket
- **B.** Amazon RDS instance patching
- **C.** Network and firewall configurations
- **D.** Physical security of data center facilities
- **E.** Compute capacity availability

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, C

Customers decide how their data is protected and who can reach their resources, so configuring S3 server-side encryption and network and firewall settings is their responsibility. AWS patches Amazon RDS instances, secures the data centers and provides the underlying compute capacity.
</details>

## Question #893

Which of the following describes the relationships among AWS Regions, Availability Zones, and edge locations? (Choose two.)

- **A.** There are more AWS Regions than Availability Zones.
- **B.** There are more edge locations than AWS Regions.
- **C.** An edge location is an Availability Zone.
- **D.** There are more AWS Regions than edge locations.
- **E.** There are more Availability Zones than AWS Regions.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B, E

Every AWS Region contains multiple Availability Zones, so there are more Availability Zones than Regions. Edge locations are placed in many more cities than Regions to bring content closer to users. An edge location is a separate site used by services such as CloudFront, not an Availability Zone.
</details>

## Question #894

Which benefit of the AWS Cloud supports matching the supply of resources with changing workload demands?

- **A.** Security
- **B.** Reliability
- **C.** Elasticity
- **D.** High availability

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Elasticity is the ability to add resources when demand rises and release them when it falls, so supply follows the workload. High availability keeps a system accessible when components fail, and reliability is about working correctly and recovering, but neither means matching capacity to demand.
</details>

## Question #895

Which AWS service is a content delivery network that securely delivers data, video, and applications to users globally with low latency and high speeds?

- **A.** AWS CloudFormation
- **B.** AWS Direct Connect
- **C.** Amazon CloudFront
- **D.** Amazon Pinpoint

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Amazon CloudFront is a content delivery network that caches and serves data, video and applications from edge locations close to users, which lowers latency. AWS Direct Connect is a private connection between a customer's network and AWS, and AWS CloudFormation provisions infrastructure from templates.
</details>

## Question #896

Engineers are wasting a lot of time and effort managing batch computing software in traditional data centers. Which of the following AWS services allows them to easily run thousands of batch computing jobs?

- **A.** Amazon EC2.
- **B.** AWS Batch.
- **C.** Lambda@Edge.
- **D.** AWS Fargate.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

AWS Batch enables developers, scientists, and engineers to easily and efficiently run hundreds of thousands of batch computing jobs on AWS.
</details>

## Question #897

The AWS Cloud’s multiple Regions are an example of:

- **A.** Agility.
- **B.** Global infrastructure.
- **C.** Elasticity.
- **D.** Pay-as-you-go pricing.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Regions are separate geographic areas around the world where AWS operates data centers, so having many of them is part of its global infrastructure. Agility is about obtaining resources quickly, elasticity is about adjusting capacity to demand, and pay-as-you-go describes pricing.
</details>

## Question #898

Which of the following security-related actions are available at no cost?

- **A.** Calling AWS Support.
- **B.** Contacting AWS Professional Services to request a workshop.
- **C.** Accessing forums, blogs, and whitepapers.
- **D.** Attending AWS classes at a local university.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

AWS publishes security blogs, whitepapers and community forums that anyone can read free of charge. Technical help from AWS Support requires a paid plan, AWS Professional Services engagements are paid, and a local university may charge for its classes.
</details>

## Question #899

A company needs protection from expanded distributed denial of service (DDoS) attacks on its website and assistance from AWS experts during such events. Which AWS managed service will meet these requirements?

- **A.** AWS Shield Advanced
- **B.** AWS Firewall Manager
- **C.** AWS WAF
- **D.** Amazon GuardDuty

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

AWS Shield Advanced adds expanded DDoS protection and access to the Shield Response Team, whose experts help during an attack. AWS WAF filters web requests, AWS Firewall Manager manages firewall rules across accounts, and Amazon GuardDuty detects threats, but none of them provides this DDoS expert team.
</details>

## Question #900

Who is responsible for patching the guest operating system for Amazon RDS?

- **A.** The AWS Product team
- **B.** The customer Database Administrator
- **C.** Managed partners
- **D.** AWS Support

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Amazon RDS is a managed service, so AWS patches the operating system and the database software. The customer remains responsible for data, access control and database settings. With a database on Amazon EC2, the customer would patch the operating system.
</details>

## Question #901

What is the benefit of Amazon EBS volumes being automatically replicated within the same availability zone?

- **A.** Elasticity.
- **B.** Durability.
- **C.** Traceability.
- **D.** Accessibility.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Automatic replication within the AZ provides 'Durability' (protects against component failure within the AZ).
</details>

## Question #902

Which AWS service helps developers compile and test their code?

- **A.** AWS CodeDeploy.
- **B.** AWS CodeCommit.
- **C.** CloudEndure.
- **D.** AWS CodeBuild.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

AWS CodeBuild is a fully managed build service that compiles source code, runs tests, and produces software packages.
</details>

## Question #903

What is the purpose of having an internet gateway within a VPC?

- **A.** To create a VPN connection to the VPC
- **B.** To allow communication between the VPC and the Internet
- **C.** To impose bandwidth constraints on internet traffic
- **D.** To load balance traffic from the Internet across Amazon EC2 instances

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Internet Gateway purpose: 'To allow communication between the VPC and the Internet'.
</details>

## Question #904

Under the shared responsibility model, which of the following tasks are the responsibility of the customer? (Choose two.)

- **A.** Maintaining the underlying Amazon EC2 hardware.
- **B.** Managing the VPC network access control lists.
- **C.** Encrypting data in transit and at rest.
- **D.** Replacing failed hard disk drives.
- **E.** Deploying hardware in different Availability Zones.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B, C

Customers configure their own VPC, including network access control lists, and decide how their data is encrypted in transit and at rest. AWS maintains the EC2 hardware, replaces failed disks and deploys hardware in the Availability Zones, because it is responsible for the physical infrastructure.
</details>

## Question #905

What do you gain from setting up consolidated billing for five different AWS accounts under another management account?

- **A.** AWS services’ costs will be reduced to half the original price.
- **B.** The consolidated billing feature is just for organizational purpose.
- **C.** Each AWS account gets volume discounts.
- **D.** Each AWS account gets five times the free-tier services capacity.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Consolidated billing combines the usage of all accounts in the organization, which can reach volume pricing tiers sooner. AWS then allocates each member account a portion of the overall volume discount based on its usage. The Free Tier applies once to the organization's total usage, not to each account.
</details>

## Question #906

Which statement best describes the operational excellence pillar of the AWS Well-Architected Framework?

- **A.** The ability of a system to recover gracefully from failure.
- **B.** The efficient use of computing resources to meet requirements.
- **C.** The ability to monitor systems and improve supporting processes and procedures.
- **D.** The ability to manage datacenter operations more efficiently.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

The Operational Excellence pillar of the Well-Architected Framework focuses on running and monitoring systems to deliver business value, and continually improving processes and procedures. It involves automating changes, responding to events, and defining standards to manage daily operations.
</details>

## Question #907

Each AWS Region is composed of multiple Availability Zones. Which of the following best describes what an Availability Zone is?

- **A.** It is a data center designed to be completely isolated from other data centers in the same region.
- **B.** It is a collection of data centers distributed in multiple countries.
- **C.** It is a logically isolated network of the AWS Cloud.
- **D.** It is a distinct location within a region that is insulated from failures in other Availability Zones.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

An Availability Zone is one or more data centers in a distinct location within a Region, isolated so that a failure in one zone does not affect the others. A logically isolated network is a VPC, and a zone never spans countries.
</details>

## Question #908

Which AWS service or feature allows the user to manage cross-region application traffic?

- **A.** Amazon AppStream 2.0
- **B.** Amazon VPC
- **C.** Elastic Load Balancer
- **D.** Amazon Route 53

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Amazon Route 53 can direct users to application endpoints in different Regions with routing policies such as latency, geolocation and failover. Elastic Load Balancing distributes traffic among targets within a single Region, and a VPC is a private network that belongs to one Region.
</details>

## Question #909

Which pillar of the AWS Well-Architected Framework provides recommendations to help customers select the right compute resources based on workload requirements?

- **A.** Operational Excellence.
- **B.** Security.
- **C.** Performance Efficiency.
- **D.** Reliability.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

'Performance Efficiency' focuses on using IT and computing resources efficiently (selecting the right resource types).
</details>

## Question #910

A company needs to migrate their website from on-premises to AWS. Security is a major concern for them, so they need to host their website on hardware that is NOT shared with other AWS customers. Which of the following EC2 instance options meets this requirement?

- **A.** On-demand instances.
- **B.** Spot instances.
- **C.** Dedicated instances.
- **D.** Reserved instances.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Dedicated Instances are Amazon EC2 instances that run in a VPC on hardware that's dedicated to a single customer. This ensures that your instances are physically isolated at the host hardware level from instances that belong to other AWS accounts.
</details>

## Question #911

What is an example of agility in the AWS Cloud?

- **A.** Access to multiple instance types.
- **B.** Access to managed services.
- **C.** Using Consolidated Billing to produce one bill.
- **D.** Decreased acquisition time for new compute resources.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Agility: 'Decreased acquisition time for new compute resources' (minutes instead of weeks).
</details>

## Question #912

A company is trying to analyze the costs applied to their AWS account recently. Which of the following provides them the most granular data about their AWS costs and usage?

- **A.** Amazon Machine Image.
- **B.** AWS Cost Explorer.
- **C.** AWS Cost & Usage Report.
- **D.** Amazon CloudWatch.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

The AWS Cost & Usage Report (CUR) provides the most granular data about your costs and usage. It lists AWS usage for each service category used by an account and its IAM users in hourly or daily line items.
</details>

## Question #913

A user needs to quickly deploy a non-relational database on AWS. The user does not want to manage the underlying hardware or the database software. Which AWS service can be used to accomplish this?

- **A.** Amazon RDS
- **B.** Amazon DynamoDB
- **C.** Amazon Aurora
- **D.** Amazon Redshift

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Amazon DynamoDB is a serverless non-relational (NoSQL) database, so there is no hardware to manage and no database software to install or patch. Amazon RDS and Amazon Aurora are managed too, but they are relational, and Amazon Redshift is a data warehouse queried with SQL.
</details>

## Question #914

What is the AWS tool that enables you to use scripts to manage all AWS services and resources?

- **A.** AWS Console.
- **B.** AWS Service Catalog.
- **C.** AWS OpsWorks.
- **D.** AWS CLI.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

The AWS CLI (Command Line Interface) is a unified tool to manage your AWS services. It enables you to control multiple AWS services from the command line and automate them through scripts.
</details>

## Question #915

Where can AWS account owners get a list of all users in their account, including the status of their AWS credentials?

- **A.** AWS CloudTrail Trails.
- **B.** IAM Credential Report.
- **C.** AWS Artifact reports.
- **D.** AWS Cost and Usage Report.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

The 'IAM Credential Report' lists all users in the account and the status of their credentials (passwords, access keys, MFA).
</details>

## Question #916

Which of the following procedures can reduce latency when your end users are retrieving data? (Choose TWO)

- **A.** Store media assets in the region closest to your end users.
- **B.** Store media assets on an additional EBS volume and increase the capacity of your server.
- **C.** Replicate media assets to at least two availability zones.
- **D.** Reduce the size of media assets using the Amazon Elastic Transcoder.
- **E.** Store media assets in S3 and use CloudFront to distribute these assets.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, E

Data travels a shorter distance when media is stored in the Region closest to users. CloudFront reduces latency further by caching the assets stored in S3 at edge locations. Extra EBS capacity and copies in more Availability Zones of the same Region do not bring content closer to distant users.
</details>

## Question #917

A company has hundreds of VPCs in multiple AWS Regions worldwide. What service does AWS offer to simplify the connection management among the VPCs?

- **A.** VPC Peering.
- **B.** AWS Transit Gateway.
- **C.** Amazon Connect.
- **D.** Security Groups.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

AWS Transit Gateway connects VPCs and on-premises networks through a central hub. This simplifies your network and puts an end to complex peering relationships (full mesh) as your network grows.
</details>

## Question #918

How can you protect data stored on Amazon S3 from accidental deletion?

- **A.** By enabling S3 Versioning.
- **B.** By configuring S3 Bucket Policies.
- **C.** By configuring S3 Lifecycle Policies.
- **D.** By disabling S3 Cross-Region Replication (CRR).

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

S3 Versioning allows you to preserve, retrieve, and restore every version of every object in your bucket, preventing accidental deletion.
</details>

## Question #919

What tasks should a customer perform when that customer suspects an AWS account has been compromised? (Choose two.)

- **A.** Rotate passwords and access keys.
- **B.** Remove MFA tokens.
- **C.** Move resources to a different AWS Region.
- **D.** Delete AWS CloudTrail Resources.
- **E.** Contact AWS Support.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, E

Rotating passwords and access keys stops anyone who has obtained the old credentials from using them, and AWS Support can help investigate and recover the account. Removing MFA tokens weakens security, deleting CloudTrail resources destroys evidence, and moving to another Region does not remove an attacker's access.
</details>

## Question #920

Which AWS tools assist with estimating costs? (Choose TWO)

- **A.** Detailed billing report
- **B.** Cost allocation tags
- **C.** AWS Pricing Calculator
- **D.** Migration Evaluator
- **E.** Cost Eliminator

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C, D

AWS Pricing Calculator estimates the cost of planned AWS usage, and Migration Evaluator builds a cost projection for moving on-premises workloads to AWS. Billing reports and cost allocation tags show and organize costs that have already been incurred.
</details>

## Question #921

Select TWO examples of the AWS shared controls.

- **A.** Patch Management.
- **B.** IAM Management.
- **C.** VPC Management.
- **D.** Configuration Management.
- **E.** Data Center operations.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, D

Patch Management and Configuration Management are shared controls. AWS manages the patching and configuration of the infrastructure devices, while the customer manages the patching and configuration of their guest OS and applications.
</details>

## Question #922

When building a cloud Total Cost of Ownership (TCO) model, which cost elements should be considered for workloads running on AWS? (Choose three.)

- **A.** Compute costs
- **B.** Facilities costs
- **C.** Storage costs
- **D.** Data transfer costs
- **E.** Network infrastructure costs
- **F.** Hardware lifecycle costs

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, C, D

TCO cost elements: 'Compute costs', 'Storage costs', 'Data transfer costs'. (Facilities/Hardware included in comparison, but AWS charges for Compute/Storage/Transfer directly).
</details>

## Question #923

Which AWS service provides cost-optimization recommendations?

- **A.** AWS Trusted Advisor.
- **B.** AWS Pricing Calculator.
- **C.** Amazon QuickSight.
- **D.** AWS X-Ray.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

AWS Trusted Advisor provides real-time guidance to help you provision your resources following AWS best practices, including a specific category for 'Cost Optimization' which recommends ways to save money.
</details>

## Question #924

You want to run a questionnaire application for only one day (without interruption), which Amazon EC2 purchase option should you use?

- **A.** Reserved instances.
- **B.** Spot instances.
- **C.** Dedicated instances.
- **D.** On-demand instances.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

For a one-time, short-term (one day) uninterrupted workload, On-Demand Instances are the best choice. They require no upfront commitment or long-term contract. Spot instances could be interrupted. Reserved and Dedicated instances involve longer commitments or extraneous features not needed here.
</details>

## Question #925

According to the AWS Well-Architected Framework, what change management steps should be taken to achieve reliability in the AWS Cloud? (Choose two.)

- **A.** Use AWS Config to generate an inventory of AWS resources
- **B.** Use service limits to prevent users from creating or making changes to AWS resources
- **C.** Use AWS CloudTrail to record AWS API calls into an auditable log file
- **D.** Use AWS Certificate Manager to whitelist approved AWS resources and services
- **E.** Use Amazon GuardDuty to validate configuration changes made to AWS resources

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, C

Change management reliability: 'use AWS Config' (Inventory) and 'use AWS CloudTrail' (Tracking API changes).
</details>

## Question #926

You manage a blog on AWS that has different environments: development, testing, and production. What can you use to create a custom console for each environment to view and manage your resources easily?

- **A.** AWS Resource Groups.
- **B.** AWS Placement Groups.
- **C.** AWS Management Console.
- **D.** AWS Tag Editor.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

AWS Resource Groups allow you to create a custom console view for resources that share tags (e.g., Environment: Production).
</details>

## Question #927

An ecommerce company anticipates a huge increase in web traffic for two very popular upcoming shopping holidays. Which AWS service or feature can be configured to dynamically adjust resources to meet this change in demand?

- **A.** AWS CloudTrail
- **B.** Amazon EC2 Auto Scaling
- **C.** Amazon Forecast
- **D.** AWS Config

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Amazon EC2 Auto Scaling adds instances when demand rises and removes them when it falls, and scheduled scaling can prepare for known dates such as holidays. Amazon Forecast produces time-series predictions but does not change capacity, while CloudTrail records API activity and AWS Config tracks configurations.
</details>

## Question #928

A company has deployed several relational databases on Amazon EC2 instances. Every month, the database software vendor releases new security patches that need to be applied to the databases. What is the MOST efficient way to apply the security patches?

- **A.** Connect to each database instance on a monthly basis, and download and apply the necessary security patches from the vendor.
- **B.** Enable automatic patching for the instances using the Amazon RDS console.
- **C.** In AWS Config, configure a rule for the instances and the required patch level.
- **D.** Use AWS Systems Manager to automate database patching according to a schedule.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

AWS Systems Manager can run patching tasks across many EC2 instances on a defined schedule, which removes the monthly manual work. Connecting to each instance does not scale, Amazon RDS patching does not apply to databases that customers install on EC2, and AWS Config evaluates configurations without scheduling patches.
</details>

## Question #929

What is the AWS service that performs automated network assessments of Amazon EC2 instances to check for vulnerabilities?

- **A.** Amazon Kinesis.
- **B.** Security groups.
- **C.** Amazon Inspector.
- **D.** AWS Network Access Control Lists.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Amazon Inspector continually scans EC2 instances for software vulnerabilities and unintended network exposure. Security groups and network ACLs filter traffic but do not assess it, and Amazon Kinesis processes streaming data.
</details>

## Question #930

A user has a stateful workload that will run on Amazon EC2 for the next 3 years. What is the MOST cost-effective pricing model for this workload?

- **A.** On-Demand Instances
- **B.** Reserved Instances
- **C.** Dedicated Instances
- **D.** Spot Instances

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Reserved Instances offer a discount over On-Demand pricing for a one-year or three-year commitment, which matches a steady three-year need. Spot Instances can be interrupted, which is a poor fit for a stateful workload, and Dedicated Instances are meant for hardware isolation, not savings.
</details>

## Question #931

What is the AWS’ recommendation regarding access keys?

- **A.** Delete all access keys and use passwords instead.
- **B.** Only share them with trusted people.
- **C.** Rotate them regularly.
- **D.** Save them within your application code.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

AWS recommends protecting your access keys. You should never embed them in code. Best practices include 'Rotate them regularly' to minimize the impact if they are compromised. Ideally, use IAM roles instead of long-term keys where possible.
</details>

## Question #932

What is the maximum amount of data that can be stored in S3 in a single AWS account?

- **A.** 100 PetaBytes.
- **B.** Virtually unlimited storage.
- **C.** 5TeraBytes.
- **D.** 10 Exabytes.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Amazon S3 does not limit the total amount of data or the number of objects an account can store, and capacity grows automatically as objects are added. Size limits apply to individual objects, not to the total storage in an account, so fixed totals such as 100 petabytes are not a cap.
</details>

## Question #933

In the AWS Shared responsibility Model, which of the following are the responsibility of the customer? (Choose TWO)

- **A.** Disk disposal.
- **B.** Controlling physical access to compute resources.
- **C.** Patching the Network infrastructure.
- **D.** Setting password complexity rules.
- **E.** Configuring network access rules.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D, E

In the Shared Responsibility Model, the customer is responsible for setting password complexity rules for their IAM users and configuring network access rules (Security Groups, NACLs) to control traffic to their instances.
</details>

## Question #934

Which of the following tasks is required to deploy a PCI-compliant workload on AWS?

- **A.** Use any AWS service and implement PCI controls at the application layer
- **B.** Use an AWS service that is in-scope for PCI compliance and raise an AWS support ticket to enable PCI compliance at the application layer
- **C.** Use any AWS service and raise an AWS support ticket to enable PCI compliance on that service
- **D.** Use an AWS service that is in scope for PCI compliance and apply PCI controls at the application layer

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Compliance is shared: AWS validates the infrastructure of the services in scope for PCI DSS, and the customer must apply PCI controls to the application and data built on them. Using any service regardless of scope is not enough, and a support ticket cannot make a workload compliant.
</details>

## Question #935

Which Amazon EC2 pricing model should be used to comply with per-core software license requirements?

- **A.** Dedicated Hosts
- **B.** On-Demand Instances
- **C.** Spot Instances
- **D.** Reserved Instances

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Dedicated Hosts expose the physical cores and sockets of a server reserved for one customer, which makes it possible to track and comply with per-core software licenses. On-Demand, Spot and Reserved Instances are purchasing options and do not by themselves provide that visibility of the physical server.
</details>

## Question #936

A company’s AWS workflow requires that it periodically perform large-scale image and video processing jobs. The customer is seeking to minimize cost and has stated that the amount of time it takes to process these jobs is not critical, but that cost minimization is the most important factor in designing the solution. Which EC2 instance class is best suited for this processing?

- **A.** EC2 On-Demand Instances.
- **B.** EC2 Reserved Instances - No Upfront.
- **C.** EC2 Spot Instances.
- **D.** EC2 Reserved Instances - All Upfront.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

If completion time is NOT critical and cost minimization is key, 'EC2 Spot Instances' are the best choice. They are the cheapest but can be interrupted (which is acceptable here).
</details>

## Question #937

Adjusting compute capacity dynamically to reduce cost is an implementation of which AWS cloud best practice?

- **A.** Build security in every layer.
- **B.** Parallelize tasks.
- **C.** Implement elasticity.
- **D.** Adopt monolithic architecture.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Adjusting compute capacity dynamically to reduce cost is an implementation of the concept of Elasticity. This allows you to match supply with demand, avoiding over-provisioning (waste) or under-provisioning (performance issues).
</details>

## Question #938

Which is the MINIMUM AWS Support plan that provides designated Technical Account Managers?

- **A.** Enterprise
- **B.** Business Support+
- **C.** Developer
- **D.** Basic

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Enterprise Support is the lowest plan with a designated Technical Account Manager. Business Support+ provides 24/7 access to Cloud Support Engineers but no TAM, and Basic Support has no technical support cases.
</details>

## Question #939

What does AWS Cost Explorer provide to help manage your AWS spend?

- **A.** Cost comparisons between AWS Cloud environments and on-premises environments.
- **B.** Accurate estimates of AWS service costs based on your expected usage.
- **C.** Consolidated billing.
- **D.** Cost forecasts for up to 18 months ahead.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

AWS Cost Explorer shows up to 13 months of past costs and forecasts spending for the next 18 months based on past usage. Estimates based on expected usage come from AWS Pricing Calculator, and consolidated billing is a feature of AWS Organizations.
</details>

## Question #940

Which AWS tool will identify security groups that grant unrestricted Internet access to a limited list of ports?

- **A.** AWS Organizations
- **B.** AWS Trusted Advisor
- **C.** AWS Usage Report
- **D.** Amazon EC2 dashboard

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

AWS Trusted Advisor has a security check that flags security groups allowing unrestricted access to specific ports. The Amazon EC2 dashboard lets users view security group rules but does not evaluate them this way, AWS Organizations manages multiple accounts, and usage reports show consumption, not security risks.
</details>

## Question #941

Which of the following Amazon RDS features facilitates offloading of database read activity?

- **A.** Database Snapshots.
- **B.** Multi-AZ Deployments.
- **C.** Automated Backups.
- **D.** Read Replicas.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Read Replicas allow you to create one or more read-only copies of your database instance within the same or different AWS Region. You can direct application read traffic to them to offload the primary database.
</details>

## Question #942

Which service provides a virtually unlimited amount of online highly durable object storage?

- **A.** Amazon Redshift.
- **B.** Amazon Elastic File System (Amazon EFS).
- **C.** Amazon Elastic Container Service (Amazon ECS).
- **D.** Amazon S3.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Amazon S3 is object storage designed for high durability, and it places no limit on the total data stored. Amazon EFS also grows automatically, but it is a file system, not object storage. Amazon Redshift is a data warehouse, and Amazon ECS runs containers.
</details>

## Question #943

An organization needs to analyze and process a large number of data sets. Which AWS service should they use?

- **A.** Amazon EMR.
- **B.** Amazon MQ.
- **C.** Amazon SNS.
- **D.** Amazon SQS.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Amazon EMR (Elastic MapReduce) is the industry-leading cloud big data platform for processing vast amounts of data using open source tools such as Apache Spark, Apache Hive, Amazon HBase, Apache Flink, Apache Hudi, and Presto.
</details>

## Question #944

Which tool can be used to compare the costs of running a web application in a traditional hosting environment to running it on AWS?

- **A.** AWS Cost Explorer
- **B.** AWS Budgets
- **C.** AWS Cost and Usage report
- **D.** Migration Evaluator

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Migration Evaluator analyzes the current on-premises environment and projects its cost on AWS. Cost Explorer, AWS Budgets and the Cost and Usage Report only cover AWS spending.
</details>

## Question #945

Which of the following AWS services can help you perform security analysis and regulatory compliance auditing? (Choose TWO)

- **A.** Amazon Inspector.
- **B.** AWS Virtual Private Gateway.
- **C.** AWS Batch.
- **D.** Amazon ECS.
- **E.** AWS Config.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, E

Amazon Inspector helps with security analysis (vulnerability assessment). AWS Config helps with compliance auditing (recording and evaluating resource configurations).
</details>
