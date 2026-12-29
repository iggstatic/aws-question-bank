# AWS Certified Solutions Architect - Associate (SAA-C03) Question Bank

> **Service availability (checked December 2026):** some questions cover services that are closed to new customers. Existing customers can still use them, and the answers remain the best option listed, but check the [current exam guide](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-associate-03/saa-03-in-scope-services.html) for what is in scope.
>
> - **Closed to new customers:** AWS App Runner (AWS recommends Amazon ECS Express Mode), AWS CloudTrail Lake (Amazon CloudWatch), Amazon Application Recovery Controller readiness checks (ARC Region switch), and Amazon Timestream for LiveAnalytics (Timestream for InfluxDB).
> - **Being retired:** AWS Application Discovery Service and AWS Migration Hub on March 31, 2027 (AWS recommends AWS Transform), and AWS Snowball Edge, with support in commercial Regions ending December 31, 2026 (AWS DataSync or AWS Data Transfer Terminal).
>
> Source: [AWS services in maintenance](https://docs.aws.amazon.com/general/latest/gr/maintenance_services.html), [sunset](https://docs.aws.amazon.com/general/latest/gr/sunset_services.html), and [full shutdown](https://docs.aws.amazon.com/general/latest/gr/full_shutdown_services.html).

## Question #1

A genomics team runs a preprocessing pipeline on EC2 instances in private subnets. The instances must write result files to an Amazon S3 bucket, and the security team does not want this traffic to depend on internet egress devices. The architects also want the lowest recurring network cost for this path. Which design best fits?

- **A.** Place a NAT gateway in each Availability Zone and route S3 traffic through it
- **B.** Create an interface VPC endpoint for Amazon S3 in each subnet
- **C.** Create a gateway VPC endpoint for Amazon S3 and update the relevant route tables
- **D.** Attach an internet gateway to the VPC and restrict the bucket with a bucket policy

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

A gateway VPC endpoint is the native private path from a VPC to Amazon S3 and is the lowest recurring-cost option for this use case. NAT gateways would send the traffic through internet egress infrastructure and add processing charges, while an S3 interface endpoint is only needed for different connectivity boundaries, such as certain on-premises or cross-network patterns. The key decision is that the callers are inside the VPC and only need private access to S3.
</details>

## Question #2

A retailer has an ordering system in a branch data center connected to AWS through Direct Connect. The application must call Amazon DynamoDB privately, and the network team wants the traffic to stay on private connectivity all the way into AWS. Which option should the team choose?

- **A.** Create a gateway VPC endpoint for DynamoDB
- **B.** Create an interface VPC endpoint for DynamoDB
- **C.** Send the traffic through a NAT gateway in a public subnet
- **D.** Publish DynamoDB access through an Application Load Balancer

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Because the callers are reaching AWS from on-premises through a hybrid network, the team needs an interface endpoint for DynamoDB. A gateway endpoint is the low-cost choice for VPC-local access, but it is not the right construct for extending private service access from on-premises networks. NAT is still internet egress, and a load balancer is not how DynamoDB is exposed. The deciding boundary is that the request originates outside the VPC.
</details>

## Question #3

A SaaS company wants to let customers consume a billing API that runs on EC2 instances in the provider VPC. Customer VPC CIDR ranges often overlap with each other, and the provider wants customers to reach only that API over private connectivity, not the rest of the provider network. Which AWS design should be used?

- **A.** Create VPC peering connections to every customer VPC
- **B.** Expose the API through an endpoint service powered by AWS PrivateLink
- **C.** Attach all customer VPCs to one shared transit gateway
- **D.** Publish the API on the public internet behind an internet-facing Application Load Balancer

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

AWS PrivateLink is designed for private, service-specific exposure from a provider VPC to consumer VPCs. It works well when consumer CIDR ranges overlap because it does not require full routed connectivity the way VPC peering or Transit Gateway attachments do. A public ALB would violate the private-only requirement. The deciding factor is that the provider wants to share one private service, not merge networks.
</details>

## Question #4

An enterprise has 30 application VPCs, separate inspection VPCs, and two on-premises data centers. The network team wants a single regional routing hub so they can avoid maintaining a growing mesh of peering links and can segment traffic with central route tables. Which AWS service best fits?

- **A.** Create full-mesh VPC peering among all VPCs and terminate the data centers with VPNs
- **B.** Deploy AWS Client VPN for all network segments
- **C.** Use AWS Transit Gateway as the central routing hub
- **D.** Use one interface endpoint in each VPC

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

AWS Transit Gateway is the scalable hub-and-spoke construct for connecting many VPCs and on-premises networks through centralized routing. It reduces the operational burden of a peering mesh and supports route-table-based segmentation. Client VPN is for end users, not network hubs, and interface endpoints are service-specific rather than network-wide connectivity tools. The scope of connectivity here is many networks, not a single service or two-VPC link.
</details>

## Question #5

A company keeps its shared CI tooling in one VPC and its internal developer portal in another VPC in the same Region. The VPC CIDR ranges do not overlap, only these two VPCs need to communicate, and the architects want the simplest private routing option. Which design is the best fit?

- **A.** Create a VPC peering connection between the two VPCs
- **B.** Attach both VPCs to a new transit gateway
- **C.** Expose the developer portal through AWS PrivateLink
- **D.** Route traffic through a NAT gateway

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

VPC peering is the straightforward option when only two non-overlapping VPCs need private IP connectivity. Transit Gateway would add unnecessary operational surface for a simple two-VPC relationship, and NAT gateways do not provide private VPC-to-VPC routing. PrivateLink would only make sense if the goal were to expose one specific service rather than allow normal routed communication between both VPCs.
</details>

## Question #6

A trading firm wants a dedicated private link from its colocation facility to AWS for market data systems. The network team needs predictable bandwidth, BGP-based routing, and no dependence on internet VPN tunnels for the primary path. Which service should they adopt?

- **A.** AWS Site-to-Site VPN
- **B.** AWS Client VPN
- **C.** AWS Direct Connect
- **D.** VPC peering

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

AWS Direct Connect provides dedicated private connectivity from an on-premises location to AWS and supports the hybrid routing model expected here. Site-to-Site VPN normally runs over the internet, so it does not satisfy the dedicated primary-path requirement. Client VPN is for remote end users, and VPC peering does not connect on-premises sites. The deciding requirement is a dedicated private site-to-AWS connection.
</details>

## Question #7

A consulting company needs to give contractors secure access to internal dashboards hosted in private subnets. The contractors connect from home networks and travel frequently, and the company wants AWS to manage the remote-access service instead of operating its own VPN servers. Which AWS service is the best match?

- **A.** AWS Site-to-Site VPN
- **B.** AWS Transit Gateway
- **C.** AWS Client VPN
- **D.** Gateway VPC endpoint

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

AWS Client VPN is the managed client-based remote-access service for users connecting from arbitrary locations into AWS resources and, if needed, on-premises networks. Site-to-Site VPN is for network-to-network connectivity, not a distributed workforce. Transit Gateway is a routing hub, and gateway endpoints are for private access to specific AWS services from inside a VPC. The access pattern here is remote users, not sites or services.
</details>

## Question #8

A backend service in private subnets must read objects from Amazon S3, write session state to Amazon DynamoDB, and retrieve database credentials from AWS Secrets Manager. The architects want all three calls to stay on private AWS networking and want to minimize recurring endpoint charges. Which design should they implement?

- **A.** Use interface endpoints for Amazon S3, DynamoDB, and Secrets Manager
- **B.** Use one NAT gateway for all three services
- **C.** Use AWS Direct Connect for the application VPC
- **D.** Use gateway endpoints for Amazon S3 and DynamoDB, plus an interface endpoint for Secrets Manager

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Amazon S3 and DynamoDB are the classic gateway endpoint services, so using gateway endpoints for those two minimizes recurring endpoint cost while preserving private connectivity. AWS Secrets Manager requires an interface endpoint when you want private access from the VPC. Using interface endpoints for all three would work but would not be the lowest recurring-cost design, and NAT is still internet egress rather than private service access. The answer boundary is mixed service types with a cost constraint.
</details>

## Question #9

A training company keeps newly uploaded course recordings in Amazon S3 where they are watched heavily for about 45 days. After that, they are rarely viewed, but the support team must still be able to retrieve a file within a few hours when a customer dispute occurs. What is the most cost-effective design?

- **A.** Transition objects from S3 Standard to S3 Glacier Flexible Retrieval after 45 days with a lifecycle rule
- **B.** Keep everything in S3 Standard permanently
- **C.** Transition objects to S3 Glacier Deep Archive after 45 days
- **D.** Store all files in S3 One Zone-IA from day one

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

S3 Glacier Flexible Retrieval is appropriate when objects become cold after a predictable period and retrieval within minutes to hours is acceptable. A lifecycle rule lets the team keep the frequently accessed early period in S3 Standard and then reduce cost afterward. Deep Archive is optimized for much longer retrieval times, and One Zone-IA would reduce resilience because the files are kept in only one Availability Zone, and it adds retrieval charges while the files are watched heavily. The key boundary is predictable aging plus non-immediate but still practical retrieval.
</details>

## Question #10

A legal archive must retain signed case evidence for seven years. Access is extremely rare, and the team accepts waiting up to 12 hours for retrieval when a file is requested. Which S3 storage class is the best fit?

- **A.** S3 Standard-IA
- **B.** S3 Glacier Deep Archive
- **C.** S3 Glacier Instant Retrieval
- **D.** S3 Intelligent-Tiering

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

S3 Glacier Deep Archive is built for very rarely accessed long-term retention where the lowest storage cost is the priority and retrieval times of hours are acceptable. Glacier Instant Retrieval would preserve millisecond access, which is unnecessary here and typically more expensive for storage. Standard-IA and Intelligent-Tiering are both aimed at more active access patterns. The deciding boundary is very cold archival data with long retention and relaxed retrieval time.
</details>

## Question #11

An analytics team stores partitioned Parquet files in Amazon S3 and wants to run ad hoc SQL queries directly against that data without provisioning or managing database servers. Which AWS service is the best fit?

- **A.** Amazon Redshift
- **B.** Amazon Athena
- **C.** AWS Glue DataBrew
- **D.** Amazon RDS for PostgreSQL

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Amazon Athena is a serverless query service that runs SQL directly against data in Amazon S3, making it a strong fit for ad hoc analytics with minimal operational work. Redshift can also analyze data, but it requires a warehouse model and more operational decisions. Glue helps with ETL and cataloging rather than being the direct query engine here. The critical boundary is direct SQL on S3 with minimal infrastructure management.
</details>

## Question #12

A genomics workflow runs on many Linux EC2 instances and needs a shared file system with POSIX semantics, standard NFS access, and regional durability across multiple Availability Zones. Which service is the best fit?

- **A.** Amazon EFS
- **B.** Amazon EBS Multi-Attach
- **C.** Amazon FSx for Windows File Server
- **D.** Amazon S3 accessed through the S3 API

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Amazon EFS is the managed NFS file system for Linux workloads that need shared access and POSIX-compatible semantics across multiple instances in multiple Availability Zones. EBS Multi-Attach provides block storage and has a much narrower attachment model, while FSx for Windows targets SMB workloads. The S3 API provides object access, not a POSIX file system (S3 Files adds NFS access to a bucket, but it is not an option here). The boundary is Linux shared file access with regional managed storage.
</details>

## Question #13

A company is moving a Windows-based content management system to AWS. The application expects an SMB file share and native Microsoft Active Directory integration. Which managed file service best matches those requirements?

- **A.** Amazon EFS
- **B.** Amazon FSx for Windows File Server
- **C.** Amazon S3
- **D.** Amazon FSx for Lustre

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Amazon FSx for Windows File Server is purpose-built for Windows workloads that need SMB, NTFS permissions, and Active Directory integration. EFS is oriented around NFS and Linux-style shared file access, while S3 is object storage rather than a drop-in SMB file share. FSx for Lustre is aimed at high-performance compute workloads rather than Windows application file serving. The key boundary is managed Windows file storage.
</details>

## Question #14

An operations team wants to trigger near-real-time processing whenever new log objects arrive in Amazon S3. The downstream Lambda function can fail transiently, so the team wants durable buffering between S3 notifications and processing. Which architecture should they use?

- **A.** S3 Event Notifications to Amazon SQS, then Lambda consumes from the queue
- **B.** S3 Lifecycle transition rules to Lambda
- **C.** S3 Cross-Region Replication to Lambda
- **D.** S3 Event Notifications directly to an internet gateway

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Sending S3 event notifications to Amazon SQS creates a durable queue between object creation and Lambda processing. That buffering is useful when the consumer fails or must retry, because messages remain in the queue for later processing. Direct S3-to-Lambda invocation can be simpler, but it does not provide the same explicit queue-based retry buffer. The deciding requirement is durable event buffering before processing.
</details>

## Question #15

A company is preparing Amazon S3 Cross-Region Replication for disaster recovery. Before replication can be enabled, what must be configured on both the source and destination buckets?

- **A.** S3 Transfer Acceleration
- **B.** S3 Object Lock
- **C.** S3 Versioning
- **D.** S3 Inventory

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

S3 replication depends on versioning, and versioning must be enabled on both the source and destination buckets. Transfer Acceleration, Object Lock, and Inventory can all be useful in other scenarios, but they are not the prerequisite that makes replication function. The answer boundary is the required foundational feature, not an optional enhancement.
</details>

## Question #16

A compliance team needs to discover and classify sensitive personal data stored in Amazon S3 so it can investigate unexpected access patterns. Which AWS service is purpose-built for that job?

- **A.** Amazon GuardDuty
- **B.** Amazon Macie
- **C.** Amazon Inspector
- **D.** AWS Config

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Amazon Macie is designed to discover, classify, and help protect sensitive data in Amazon S3. GuardDuty focuses on threat detection, Inspector on workload vulnerability assessment, and Config on configuration state. The key requirement is content classification in S3, which is Macie’s domain.
</details>

## Question #17

An audit firm needs temporary access to a handful of evidence files in an Amazon S3 bucket. The bucket owner does not want to create IAM users or make the bucket public. Which mechanism is the best fit?

- **A.** Publish the bucket through S3 website hosting
- **B.** Generate S3 presigned URLs for the required objects
- **C.** Enable S3 Transfer Acceleration
- **D.** Create a new public bucket and copy the files

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Presigned URLs allow time-limited access to specific S3 objects without making the bucket public or provisioning long-lived external identities for the simple sharing need. Website hosting or public buckets would unnecessarily expose data more broadly. Transfer Acceleration improves upload/download performance but does not solve authorization. The decision boundary is limited-time, object-level sharing.
</details>

## Question #18

A retailer keeps historical invoices for 18 months. They are read only a few times per quarter, but when a file is requested it must open immediately, and the company still wants multi-Availability Zone resilience. Which storage class is the best fit?

- **A.** S3 Standard-IA
- **B.** S3 One Zone-IA
- **C.** S3 Glacier Flexible Retrieval
- **D.** S3 Glacier Deep Archive

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

S3 Standard-IA is designed for infrequently accessed data that still needs millisecond retrieval and standard multi-AZ resilience. One Zone-IA would reduce resiliency to a single Availability Zone, while Glacier Flexible Retrieval and Glacier Deep Archive require a restore before a file can be opened. The deciding boundary is infrequent access with immediate use and multi-AZ durability.
</details>

## Question #19

A data science team stores regenerated feature files in Amazon S3. The files are read about once a month and kept for several months. They are not mission-critical because they can be rebuilt from source data, and the team wants to reduce storage cost while preserving millisecond retrieval. Which storage class is the best fit?

- **A.** S3 Standard
- **B.** S3 Standard-IA
- **C.** S3 Glacier Instant Retrieval
- **D.** S3 One Zone-IA

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

S3 One Zone-IA trades multi-AZ resilience for lower storage cost and is a better fit when the data is infrequently accessed and can be recreated if needed. Standard-IA provides stronger resilience but at a higher cost profile for this scenario. Glacier Instant Retrieval is intended for archival-style objects rather than actively reusable secondary data sets. The boundary is recreatable data where single-AZ storage is acceptable.
</details>

## Question #20

A visual effects studio needs a high-performance shared file system for Linux render nodes. The workload is throughput-intensive and the team also wants native integration with an Amazon S3 bucket that stores the source assets. Which service is the best fit?

- **A.** Amazon FSx for Lustre
- **B.** Amazon EFS
- **C.** Amazon FSx for Windows File Server
- **D.** Amazon S3 Glacier Flexible Retrieval

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Amazon FSx for Lustre is optimized for high-performance compute workloads and integrates with Amazon S3, making it a good fit for rendering, analytics, and HPC-style pipelines. EFS is a general-purpose shared file system but not the same high-performance parallel file system. FSx for Windows is aimed at SMB-based Windows workloads. The deciding boundary is HPC-style performance with S3-backed data sets.
</details>

## Question #21

A company has 40 TB of files on an on-premises NFS server and wants to move them to AWS over the network while preserving metadata and minimizing custom scripting. Which service is the best fit?

- **A.** AWS DataSync
- **B.** AWS Snowball Edge
- **C.** Amazon S3 Batch Operations
- **D.** S3 presigned URLs

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

AWS DataSync is purpose-built for moving large datasets between on-premises storage and AWS storage services over the network while handling transfer acceleration, validation, and metadata preservation. Snowball Edge was meant for cases where bandwidth limits make network transfer impractical, which the question does not establish, and it is closed to new customers. S3 Batch Operations and presigned URLs solve different problems. The boundary is managed online migration of file data.
</details>

## Question #22

A company already stores 180 TB of historical content in Amazon S3 Standard. It wants to move that content into a lower-cost archival class over time, and the team does not want the transition to consume on-premises or branch-office network bandwidth. Which approach is the most efficient?

- **A.** Use an S3 lifecycle transition rule
- **B.** Copy the objects back to an on-premises server and re-upload them to the archival class
- **C.** Export the data with Snowball Edge and re-import it
- **D.** Route the transition through S3 Transfer Acceleration

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

If the data is already in Amazon S3, the cleanest and most efficient way to move it to another S3 storage class is an S3 lifecycle transition rule. That transition occurs inside AWS and does not require external network bandwidth. Snowball and Transfer Acceleration are transfer tools, not the right answer for an in-place storage-class move. The boundary is existing S3-resident data that only needs tiering.
</details>

## Question #23

A software vendor collects multi-gigabyte diagnostic bundles from customers worldwide into a single Amazon S3 bucket. Upload performance from distant regions is inconsistent, and the vendor wants an AWS-managed feature to accelerate long-distance transfers. Which option should it use?

- **A.** S3 Object Lock
- **B.** Amazon Macie
- **C.** Amazon Athena
- **D.** Amazon S3 Transfer Acceleration

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

S3 Transfer Acceleration is designed to improve transfer performance to an S3 bucket over long geographic distances by using optimized network paths. Macie, Athena, and Object Lock address data classification, analytics, and retention rather than upload performance. The deciding requirement is faster global transfer into S3, not storage governance or query.
</details>

## Question #24

A design firm wants branch office users to keep working with standard file shares while files are ultimately stored durably in AWS. The users expect low-latency local access to recently used files, and the team does not want to rewrite applications for object APIs. Which service is the best fit?

- **A.** Amazon S3 Glacier Deep Archive
- **B.** Amazon S3 File Gateway (AWS Storage Gateway)
- **C.** Amazon FSx for Lustre
- **D.** Amazon Athena

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Amazon S3 File Gateway (AWS Storage Gateway) presents NFS or SMB file shares locally while storing the objects in Amazon S3 and caching active data on premises for low-latency access. That makes it a better fit than asking users to interact directly with object storage. FSx for Lustre is a high-performance file system for compute workloads, not branch file gatewaying. The key boundary is legacy file-share access backed by S3.
</details>

## Question #25

A clustered database appliance runs on several EC2 instances in one Availability Zone and needs shared block storage attached to multiple instances at the same time. Which storage feature is designed for that use case?

- **A.** Amazon EBS Multi-Attach
- **B.** Amazon EFS
- **C.** Amazon S3 Standard
- **D.** Amazon FSx for Windows File Server

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Amazon EBS Multi-Attach is the feature for attaching a single provisioned IOPS EBS volume to multiple EC2 instances in the same Availability Zone. EFS is shared file storage rather than shared block storage, and S3 is object storage. FSx for Windows provides SMB file shares, which is also a different access model. The deciding boundary is shared block storage, not shared files.
</details>

## Question #26

An investigations team must freeze selected Amazon S3 objects immediately because of pending litigation. The hold should remain until the legal team explicitly removes it, regardless of the normal retention schedule. Which S3 capability should be used?

- **A.** S3 lifecycle expiration
- **B.** S3 Object Lock legal hold
- **C.** S3 Intelligent-Tiering archive access tier
- **D.** S3 Transfer Acceleration

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

An S3 Object Lock legal hold is specifically intended to prevent deletion of an object until the hold is removed, independent of a time-based retention period. Lifecycle rules do the opposite by automating deletion or transitions. Intelligent-Tiering and Transfer Acceleration are unrelated to legal preservation. The decision boundary is an indefinite hold controlled by legal workflow rather than by a preset retention clock.
</details>

## Question #27

A manufacturing platform needs one managed file service that can present NFS to Linux applications, SMB to Windows applications, and also provide enterprise data management features such as snapshots and clones. Which AWS service is the best fit?

- **A.** Amazon FSx for NetApp ONTAP
- **B.** Amazon EFS
- **C.** Amazon FSx for Lustre
- **D.** Amazon S3 Standard

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Amazon FSx for NetApp ONTAP supports multiprotocol access patterns and enterprise-style data management features such as snapshots and cloning. EFS is NFS-focused and does not provide the same multiprotocol ONTAP model. FSx for Lustre is targeted at high-performance compute use cases instead. The answer boundary is a managed multiprotocol enterprise file platform.
</details>

## Question #28

A company needs to apply a new tag and invoke an operation across tens of millions of objects already stored in Amazon S3. The team wants a managed bulk mechanism rather than writing custom loops to list and process every key. Which feature should it use?

- **A.** Amazon S3 Batch Operations
- **B.** Amazon Athena
- **C.** Amazon Macie
- **D.** S3 presigned URLs

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Amazon S3 Batch Operations is built for performing large-scale actions across many S3 objects using a managed job model. Athena queries data; Macie classifies sensitive content; presigned URLs share individual objects. The deciding boundary is a managed bulk action across an existing object population.
</details>

## Question #29

A platform team wants one AWS-native service to define backup policies centrally and protect Amazon EBS volumes, Amazon EFS file systems, and Amazon RDS databases across accounts. Which service is the best fit?

- **A.** Amazon S3 Inventory
- **B.** Amazon Macie
- **C.** AWS Backup
- **D.** AWS DataSync

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

AWS Backup is the centralized managed service for defining backup plans and applying them across supported AWS services, including EBS, EFS, and RDS. S3 Inventory reports object metadata, Macie classifies S3 content, and DataSync moves data. The key requirement is centralized policy-based backup management across multiple AWS storage services.
</details>

## Question #30

A merchandising application uses Amazon RDS for MySQL for transactional writes. A separate reporting team runs heavy read-only queries that slow down the checkout path, but the company does not want to change database engines. Which design is the best fit?

- **A.** Enable Multi-AZ on the DB instance
- **B.** Create one or more read replicas and send reporting traffic there
- **C.** Add a NAT gateway to the database subnet
- **D.** Move the reporting queries into Amazon S3 Glacier Flexible Retrieval

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Read replicas are used to offload read-heavy workloads from the primary relational database instance. Multi-AZ improves availability and failover but does not serve the same role for scaling read traffic in the standard RDS instance deployment model. The deciding boundary is read scaling for reporting without changing engines.
</details>

## Question #31

A payment service stores orders in Amazon RDS for PostgreSQL. The architects need automatic failover to a standby instance in another Availability Zone, but the application does not need extra read capacity. Which feature should they choose?

- **A.** Multi-AZ deployment
- **B.** Amazon Redshift
- **C.** Read replicas
- **D.** Amazon ElastiCache

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

A Multi-AZ deployment is the high-availability feature for a relational database that needs synchronous standby failover in another Availability Zone. Read replicas are for offloading reads, not for the same standby failover objective. Redshift and ElastiCache solve different analytics and caching problems. The decision boundary is high availability without a read-scaling requirement.
</details>

## Question #32

An API tier built with AWS Lambda opens large numbers of short-lived connections to an Amazon RDS for MySQL database. During sudden traffic spikes, the database spends too much time handling connection churn. Which AWS service is designed to help with this problem?

- **A.** Amazon DynamoDB global tables
- **B.** Amazon RDS Proxy
- **C.** AWS Schema Conversion Tool
- **D.** Amazon Neptune

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Amazon RDS Proxy pools and shares database connections, which is especially useful when highly elastic compute such as Lambda creates bursts of connection requests. Global tables, SCT, and Neptune address different database problems. The answer boundary is connection management for a relational database, not engine conversion or graph traversal.
</details>

## Question #33

A gaming leaderboard stores player state in Amazon DynamoDB. The application needs microsecond-level latency for hot, eventually consistent reads during peak match activity. Which service is the best fit?

- **A.** Amazon Aurora reader endpoint
- **B.** DynamoDB Accelerator (DAX)
- **C.** Amazon RDS Proxy
- **D.** AWS Database Migration Service

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

DynamoDB Accelerator (DAX) is the in-memory cache that is API-compatible with DynamoDB and is built to reduce read latency from single-digit milliseconds to microseconds for suitable eventually consistent workloads. Aurora reader endpoints and RDS Proxy are relational features, and DMS is a migration tool. The key boundary is microsecond read acceleration for DynamoDB.
</details>

## Question #34

A ticketing platform expects sudden, unpredictable traffic spikes during product launches. The developers want a serverless NoSQL database that can absorb large demand changes without capacity planning. Which service configuration is the best fit?

- **A.** Amazon RDS for PostgreSQL with read replicas
- **B.** Amazon DocumentDB with provisioned instances
- **C.** Amazon Redshift Serverless
- **D.** Amazon DynamoDB on-demand mode

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

DynamoDB on-demand mode is intended for workloads with unpredictable traffic because it removes throughput capacity planning and scales automatically with demand. RDS with replicas is still relational infrastructure, Redshift is an analytics warehouse, and provisioned DocumentDB instances need capacity planning. The decision boundary is serverless key-value/document-style access with unpredictable request volume.
</details>

## Question #35

A QA team needs a full copy of a 20 TB Amazon Aurora database for testing. The copy must be created quickly and with minimal extra storage at the moment of creation. Which Aurora feature best fits?

- **A.** Snapshot export to Amazon S3
- **B.** Aurora cloning
- **C.** Read replica promotion
- **D.** AWS DMS full load

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Aurora cloning uses a copy-on-write model so a new cluster can be created quickly while initially sharing the same underlying data pages. That is much faster and more space-efficient than making a full physical copy up front. A promoted read replica is not the same as creating an independent test copy from a clone. The deciding boundary is rapid full-environment cloning with minimal initial storage overhead.
</details>

## Question #36

An application uses Amazon Aurora MySQL with several replicas. The developers want one endpoint that automatically distributes read-only sessions across available replicas. Which Aurora feature should they use?

- **A.** Writer endpoint
- **B.** RDS Proxy endpoint
- **C.** Reader endpoint
- **D.** Custom VPC endpoint

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

The Aurora reader endpoint balances read-only connections across Aurora replicas, which reduces read load on the writer instance. The writer endpoint is for write traffic to the primary instance. RDS Proxy can still be useful in some designs, but it is not the native Aurora feature that answers this exact read distribution requirement. The boundary is built-in Aurora read balancing.
</details>

## Question #37

A global commerce platform needs one relational database with a primary Region for writes, fast local reads in other Regions, and a recovery strategy for a full-Region outage. Which Aurora feature is the best fit?

- **A.** RDS storage autoscaling
- **B.** Aurora cloning
- **C.** Multi-AZ DB instance deployment
- **D.** Aurora Global Database

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Aurora Global Database is designed for multi-Region relational deployments with one primary Region and one or more secondary Regions that can provide local reads and improve disaster recovery posture. Multi-AZ covers Availability Zone failover inside a Region, not multi-Region read locality and failover. Cloning and storage autoscaling solve unrelated problems. The key boundary is global relational reads plus Region-level resilience.
</details>

## Question #38

A SaaS team wants a MySQL-compatible relational database for highly variable tenant traffic. The database should scale capacity automatically and bill based on actual usage rather than a fixed instance size. Which option is the best fit?

- **A.** Amazon RDS Multi-AZ
- **B.** Amazon Aurora Serverless (formerly Aurora Serverless v2)
- **C.** Amazon Redshift Serverless
- **D.** Amazon ElastiCache Serverless

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Aurora Serverless is the autoscaling Aurora deployment option for variable relational workloads and is charged based on consumed capacity rather than a fixed provisioned size. Standard RDS Multi-AZ is a high-availability deployment pattern, not an on-demand autoscaling relational capacity model. Redshift and ElastiCache solve analytics and caching problems instead. The boundary is variable relational demand with Aurora compatibility.
</details>

## Question #39

A BI team needs to run complex SQL analytics across several terabytes of historical sales data with a warehouse-style schema. The workload is analytical, not transactional, and the team wants a managed columnar data warehouse. Which service is the best fit?

- **A.** Amazon DynamoDB
- **B.** Amazon Aurora PostgreSQL
- **C.** Amazon Neptune
- **D.** Amazon Redshift

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Amazon Redshift is the managed data warehouse service for large-scale SQL analytics. DynamoDB is NoSQL, Aurora is a transactional relational database, and Neptune is for graph data. The deciding factor is warehouse-style analytics over large datasets rather than OLTP processing.
</details>

## Question #40

A company plans to move an Oracle database to Aurora PostgreSQL. Before any data migration starts, the architects want an assessment of schema conversion complexity and an automated way to convert as much schema as possible. Which AWS tool should they run first?

- **A.** An AWS DMS full-load replication task
- **B.** AWS Schema Conversion Tool
- **C.** Amazon RDS Proxy
- **D.** Amazon Redshift Spectrum

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

AWS Schema Conversion Tool is the tool for assessing and converting schema when moving between heterogeneous database engines. A DMS replication task moves data and does not perform this assessment. DMS Schema Conversion, a feature of DMS, offers similar assessment and conversion, but it is not one of the options. RDS Proxy and Redshift Spectrum solve entirely different problems. The boundary is schema assessment and conversion before data movement.
</details>

## Question #41

A production PostgreSQL database must be migrated to Amazon Aurora PostgreSQL with minimal downtime. The initial bulk data load can happen before cutover, but ongoing changes must continue to replicate until the final switch. Which AWS DMS capability is required?

- **A.** RDS read replica creation
- **B.** Aurora cloning
- **C.** Change data capture (CDC)
- **D.** DynamoDB point-in-time recovery

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Change data capture (CDC) in AWS DMS is the feature that keeps ongoing source changes flowing to the target during a low-downtime migration. Read replicas and Aurora cloning are not generic migration mechanisms across engines or environments. PITR is for recovery, not live migration. The answer boundary is continuous replication of changes after the initial load.
</details>

## Question #42

A mobile game needs a globally distributed NoSQL database where players in North America and Europe can both read and write locally. The data must replicate automatically across Regions. Which feature is the best fit?

- **A.** DynamoDB global tables
- **B.** RDS Multi-AZ
- **C.** Aurora Global Database
- **D.** Amazon Redshift data sharing

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

DynamoDB global tables provide multi-Region, multi-active replication with local read and write capability in each replica Region. RDS Multi-AZ is regional high availability, and Aurora Global Database uses a primary Region with read-only secondary Regions in the normal design. Redshift data sharing is for analytics. The decision boundary is multi-active global NoSQL writes.
</details>

## Question #43

An operations engineer accidentally deletes several items from a DynamoDB table. The team wants the ability to restore the table to its state from a few hours earlier without having to manage backup jobs manually. Which feature should be enabled?

- **A.** DynamoDB point-in-time recovery
- **B.** DynamoDB global tables
- **C.** Amazon RDS automated backups
- **D.** DynamoDB Accelerator (DAX)

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

DynamoDB point-in-time recovery provides continuous backups and lets you restore to any second within the recovery window without managing a manual backup schedule. Global tables replicate writes but are not the recovery control for this requirement. DAX is a cache, and RDS backups are not part of DynamoDB. The key boundary is managed continuous table recovery.
</details>

## Question #44

A development team uses MongoDB-compatible drivers and stores flexible JSON-like application documents. It wants a fully managed AWS database that preserves that programming model without redesigning the application into tables. Which service is the best fit?

- **A.** Amazon RDS for SQL Server
- **B.** Amazon Neptune
- **C.** Amazon DocumentDB (with MongoDB compatibility)
- **D.** Amazon Redshift

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Amazon DocumentDB is the managed AWS document database service designed for MongoDB-compatible application patterns. Neptune is for graph workloads, RDS for SQL Server is relational, and Redshift is a warehouse. The key boundary is flexible document storage with MongoDB compatibility.
</details>

## Question #45

A fraud detection platform needs to model complex relationships among accounts, devices, merchants, and transactions. The queries must traverse many connected edges efficiently. Which AWS database service is the best fit?

- **A.** Amazon Neptune
- **B.** Amazon Aurora MySQL
- **C.** Amazon DynamoDB
- **D.** Amazon ElastiCache

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Amazon Neptune is the graph database service for highly connected data and relationship traversal. Aurora and DynamoDB can store the data, but they are not purpose-built for efficient graph traversal across billions of relationships. ElastiCache is an in-memory cache, not the system of record here. The answer boundary is graph-shaped data and relationship-centric queries.
</details>

## Question #46

A self-managed application is moved onto Amazon RDS for PostgreSQL. The engine must stay the same, but the team wants the storage volume to grow automatically when free space gets low. Which RDS capability should be enabled?

- **A.** RDS storage autoscaling
- **B.** Read replicas
- **C.** Aurora Global Database
- **D.** DynamoDB on-demand mode

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

RDS storage autoscaling increases allocated storage automatically when an RDS instance is running low on free space. Read replicas scale reads, Aurora Global Database is a multi-Region Aurora feature, and DynamoDB on-demand is a NoSQL throughput mode. The boundary is automatic storage growth on a standard RDS instance.
</details>

## Question #47

An e-commerce site needs a fully managed in-memory layer to cache hot catalog data and reduce read load on its primary database. The cache should improve response time for frequently requested items but is not the system of record. Which AWS service is the best fit?

- **A.** Amazon Redshift
- **B.** Amazon Neptune
- **C.** Amazon ElastiCache
- **D.** AWS Schema Conversion Tool

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Amazon ElastiCache is the managed in-memory caching service used to speed up frequently accessed data and reduce load on the primary database. Neptune, Redshift, and SCT address graph storage, warehousing, and schema conversion instead. The deciding requirement is a managed cache, not a primary database engine.
</details>

## Question #48

A SaaS vendor needs a PostgreSQL-compatible managed database with automatic storage growth, built-in replication, and capacity for large relational datasets well beyond the limits of a typical single RDS instance. Which service is the best fit?

- **A.** Amazon DynamoDB
- **B.** Amazon Aurora PostgreSQL-Compatible Edition
- **C.** Amazon ElastiCache
- **D.** Amazon Neptune

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Aurora PostgreSQL is the managed PostgreSQL-compatible service with a shared storage architecture, automatic storage growth, and large-scale relational capabilities. DynamoDB is NoSQL, ElastiCache is caching, and Neptune is graph. The key boundary is PostgreSQL compatibility plus Aurora-style scaling characteristics.
</details>

## Question #49

A company has a licensed Oracle workload with stored procedures and vendor certification requirements that depend on staying on Oracle. It wants AWS to manage backups, patching, and infrastructure. Which service is the best fit?

- **A.** Amazon RDS for Oracle
- **B.** Amazon Aurora MySQL
- **C.** AWS Database Migration Service
- **D.** Amazon DocumentDB

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Amazon RDS for Oracle is the managed Oracle database option when the workload must remain on Oracle. Aurora MySQL changes engines, DMS is a migration service rather than the target runtime, and DocumentDB is document-oriented. The answer boundary is managed Oracle without engine change.
</details>

## Question #50

A team restores a DynamoDB table by using point-in-time recovery after accidental deletion. What is the behavior of the restore operation?

- **A.** It rewinds the existing table in place
- **B.** It restores the data into a new table
- **C.** It restores only to the latest backup, not a selected time
- **D.** It requires DAX to be enabled first

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

DynamoDB point-in-time recovery restores data to a new table rather than rewinding the source table in place. That distinction matters for operational planning, IAM permissions, and cutover. DAX is unrelated, and the whole point of PITR is selecting a previous point in time. The boundary is restore semantics, not just recovery availability.
</details>

## Question #51

A MySQL-compatible workload needs regional high availability and also wants readable standby instances for read traffic in the same Region, using the newer Amazon RDS deployment model rather than classic single-standby Multi-AZ. Which option best fits?

- **A.** Multi-AZ DB cluster deployment for Amazon RDS
- **B.** Single-standby Multi-AZ DB instance deployment
- **C.** Read replicas only
- **D.** Aurora Global Database

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

A Multi-AZ DB cluster deployment for Amazon RDS provides a writer plus readable standbys across three Availability Zones, combining high availability with additional read capacity. The classic single-standby Multi-AZ DB instance deployment provides failover but not the same readable-standby model. Read replicas alone are not the same HA deployment pattern. The answer boundary is the newer RDS Multi-AZ cluster model with readable standbys.
</details>

## Question #52

A startup stores user sessions in a relational database, but the read workload is simple key-based retrieval and the data is short-lived. The team wants to reduce latency and avoid using the relational database as the primary session store. Which option is the best fit?

- **A.** Use Amazon ElastiCache as the session store/cache layer
- **B.** Keep sessions only in Amazon RDS Multi-AZ
- **C.** Use AWS SCT to convert the schema
- **D.** Use Amazon Redshift Serverless

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Session data with simple access patterns and low-latency needs is a typical fit for an in-memory cache such as Amazon ElastiCache. Keeping that workload in the primary relational store creates unnecessary overhead. AWS SCT and Redshift solve migration and analytics problems instead. The decision boundary is ephemeral, latency-sensitive session state rather than durable relational transactions.
</details>

## Question #53

A finance team runs warehouse-style analytics only a few times per day. They want the simplicity of a managed analytics service without keeping a provisioned data warehouse running all day when idle. Which AWS option is the best fit?

- **A.** Amazon Redshift Serverless
- **B.** Amazon RDS Proxy
- **C.** Amazon Neptune
- **D.** DynamoDB on-demand mode

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Amazon Redshift Serverless is intended for analytics workloads that benefit from managed warehouse capacity without the overhead of maintaining provisioned clusters all the time. RDS Proxy, Neptune, and DynamoDB on-demand solve connection pooling, graph storage, and NoSQL request scaling. The key boundary is intermittent analytical warehousing.
</details>

## Question #54

A team is migrating a self-managed PostgreSQL database to Amazon RDS for PostgreSQL. Because the source and target use the same engine family, the team wants AWS-managed migration tooling rather than schema conversion for a different engine. Which AWS capability is the best fit?

- **A.** AWS Schema Conversion Tool only
- **B.** Amazon Neptune bulk loader
- **C.** AWS DMS homogeneous data migration
- **D.** Aurora cloning

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

For same-engine PostgreSQL migrations, AWS DMS homogeneous data migration is designed to handle the move with AWS-managed migration workflows. SCT is most valuable when schema conversion between different engines is required, which is not the main need here. Neptune and Aurora cloning are unrelated. The boundary is same-engine migration rather than heterogeneous conversion.
</details>

## Question #55

A team runs workloads on Amazon EC2 and wants applications to call AWS APIs without storing long-term access keys on the instances. Which IAM approach is the best fit?

- **A.** Create one shared IAM user and copy its access keys to every instance
- **B.** Attach an IAM role to the EC2 instances by using an instance profile
- **C.** Store root account access keys in AWS Systems Manager Parameter Store
- **D.** Generate access keys for each developer and reuse them on the instances

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

An IAM role attached through an instance profile gives EC2 instances temporary credentials automatically, which avoids distributing long-term access keys. Shared IAM users and root keys create unnecessary credential risk. The key boundary is machine-to-AWS API access without embedded static credentials.
</details>

## Question #56

A finance account must let analysts in a separate analytics account read specific cost reports, but the finance team does not want to create duplicate IAM users in the finance account. Which design is the best fit?

- **A.** Create IAM users in both accounts and synchronize passwords manually
- **B.** Allow the analytics users to assume a role in the finance account
- **C.** Share the finance account root credentials with the analytics team
- **D.** Use a NAT gateway to forward identity traffic between the accounts

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Cross-account role assumption is the standard IAM pattern when users in one AWS account need controlled access to resources in another account. It avoids duplicating identities and keeps permissions centralized in the target account. Root credential sharing and duplicate users are both weaker security patterns. The deciding boundary is controlled cross-account access.
</details>

## Question #57

An organization wants to make sure member accounts can never disable Amazon GuardDuty, even if an account administrator creates an overly permissive IAM policy locally. Which control should be used?

- **A.** A permissions boundary on each IAM user
- **B.** An EC2 security group
- **C.** A bucket policy on the GuardDuty service
- **D.** An AWS Organizations service control policy (SCP)

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

An SCP sets the maximum available permissions for principals in member accounts and is the right organization-wide guardrail when local admins must not be able to bypass the restriction. A permissions boundary is useful within one account, but it does not provide the same organization-level maximum-permission control. The key boundary is org-wide preventive control across accounts.
</details>

## Question #58

A platform team delegates IAM role creation to application teams, but it must guarantee that any permissions those teams grant remain inside an approved ceiling. Which IAM feature is designed for that requirement?

- **A.** Permissions boundaries
- **B.** Resource-based policies only
- **C.** AWS WAF web ACLs
- **D.** Route tables

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Permissions boundaries define the maximum permissions an IAM principal can receive, even if identity policies try to grant more. That makes them useful for delegated administration scenarios where teams can create roles but must remain within a preapproved limit. Resource policies and WAF do not solve the same principal permission ceiling problem. The boundary is delegated IAM administration with a hard cap.
</details>

## Question #59

A security team wants to identify S3 buckets and KMS keys that are reachable from outside the organization because of resource policies or grants. Which AWS service is purpose-built to analyze that type of external access?

- **A.** AWS Shield Advanced
- **B.** Amazon Inspector
- **C.** AWS IAM Access Analyzer
- **D.** Amazon Redshift

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

IAM Access Analyzer evaluates resource policies and related access paths to identify resources that can be accessed from outside a trusted zone such as the organization or account. Inspector focuses on vulnerability findings for compute resources and images, while Shield Advanced is DDoS protection. The deciding boundary is policy-based external access analysis.
</details>

## Question #60

A service must encrypt large files before storing them. The team wants to minimize calls to AWS KMS while still protecting each data object with a unique data key. Which AWS KMS pattern is the best fit?

- **A.** Client-side gzip compression
- **B.** A single hard-coded application key
- **C.** Envelope encryption
- **D.** S3 Transfer Acceleration

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Envelope encryption uses KMS-protected data keys so applications can encrypt large amounts of data efficiently while KMS protects the master key material. Hard-coded keys and unrelated transfer features do not solve the same cryptographic design problem. The key boundary is scalable encryption of large data while limiting direct KMS use on every byte.
</details>

## Question #61

An application stores database credentials in AWS and needs those credentials rotated automatically on a schedule. Which AWS service is the best fit?

- **A.** Amazon Athena
- **B.** AWS Systems Manager Parameter Store standard parameters
- **C.** Amazon S3 Inventory
- **D.** AWS Secrets Manager

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

AWS Secrets Manager is designed for storing, retrieving, and rotating secrets such as database credentials. Parameter Store can store values, but automatic secret rotation is a core Secrets Manager capability. S3 Inventory and Athena are unrelated. The answer boundary is secret lifecycle management with rotation.
</details>

## Question #62

A security baseline requires database credentials to rotate every 30 days, and the compliance team wants proof that the secret is actually configured for periodic rotation. Which AWS service can continuously evaluate that requirement by using managed rules?

- **A.** Amazon GuardDuty
- **B.** AWS Config
- **C.** Amazon Neptune
- **D.** Amazon Redshift

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

AWS Config can evaluate resource compliance by using managed or custom rules, including checks related to Secrets Manager rotation settings. GuardDuty is for threat detection, not configuration compliance evaluation. The key boundary is continuous compliance assessment against a security rule.
</details>

## Question #63

A public web application is receiving SQL injection probes and cross-site scripting attempts. The team wants a managed service that can filter these HTTP-layer attacks before they reach the application. Which service should they use?

- **A.** Amazon GuardDuty
- **B.** AWS Shield Advanced only
- **C.** AWS WAF
- **D.** Amazon Route 53 Resolver

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

AWS WAF is designed for Layer 7 filtering of web requests and includes protections for attacks such as SQL injection and cross-site scripting. Shield Advanced focuses on broader DDoS protection, not fine-grained web request inspection rules. GuardDuty detects threats but does not sit inline to filter web traffic. The boundary is HTTP request filtering.
</details>

## Question #64

A company wants additional protection and expert support for large-scale DDoS attacks against its internet-facing applications running behind CloudFront and Application Load Balancers. Which AWS service tier is the best fit?

- **A.** AWS Shield Advanced
- **B.** AWS Shield Standard
- **C.** Amazon Inspector
- **D.** AWS Secrets Manager

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

AWS Shield Advanced adds additional DDoS protections, visibility, and access to the Shield Response Team (SRT) beyond the baseline protections of Shield Standard. Inspector and Secrets Manager solve vulnerability and secret-management problems instead. The key boundary is advanced managed DDoS protection with expert response support.
</details>

## Question #65

A security operations center wants one managed service to aggregate and normalize security findings from multiple AWS security services and partner products in a central place. Which service is the best fit?

- **A.** Amazon ElastiCache
- **B.** AWS Config
- **C.** AWS Security Hub CSPM (formerly AWS Security Hub)
- **D.** Amazon Aurora

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

AWS Security Hub CSPM (formerly AWS Security Hub) aggregates and normalizes security findings from integrated AWS and partner services so teams can work from a central findings view. AWS Config provides configuration state and compliance tracking, which is different from a findings hub. The deciding boundary is multi-source security finding aggregation.
</details>

## Question #66

A cloud security team wants managed threat detection that analyzes AWS logs and telemetry to identify suspicious behaviors such as credential misuse, unusual API activity, and potential compromise. Which service should it enable?

- **A.** AWS Backup
- **B.** AWS IAM Identity Center
- **C.** Amazon Neptune
- **D.** Amazon GuardDuty

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Amazon GuardDuty is the threat-detection service that analyzes AWS signal sources and generates findings about suspicious activity. IAM Identity Center manages workforce access, Neptune is a graph database, and Backup handles recovery policies. The key boundary is managed threat detection, not identity provisioning or storage protection.
</details>

## Question #67

A platform team wants a managed service that continuously scans Amazon EC2 instances and container images in Amazon ECR for software vulnerabilities. Which service is the best fit?

- **A.** Amazon Macie
- **B.** Amazon Inspector
- **C.** AWS Organizations
- **D.** AWS Client VPN

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Amazon Inspector is the managed vulnerability management service for workloads such as EC2 instances and container images in ECR. Macie classifies S3 data, Organizations manages accounts, and Client VPN provides remote access. The deciding boundary is vulnerability scanning for compute assets and images.
</details>

## Question #68

A company wants an authoritative record of who called AWS APIs, when the calls happened, and from which source. Which service should it rely on?

- **A.** AWS CloudTrail
- **B.** AWS WAF
- **C.** Amazon ElastiCache
- **D.** AWS Snowball Edge

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

AWS CloudTrail records API activity for governance, auditing, and operational investigation. WAF filters web traffic, ElastiCache is a cache, and Snowball is a transfer appliance. The key boundary is auditable API event history across AWS activity.
</details>

## Question #69

An application stores files in Amazon S3 and the compliance team requires the encryption key to be customer controlled, with audit visibility into key usage. Which S3 encryption choice is the best fit?

- **A.** SSE-KMS with a customer managed KMS key
- **B.** SSE-S3
- **C.** Client-side compression
- **D.** S3 Transfer Acceleration

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

SSE-KMS with a customer managed KMS key gives the customer control over the key policy and visibility into key usage through AWS services such as CloudTrail. SSE-S3 is still server-side encryption, but it does not give the same KMS key management and auditing model. The boundary is customer-controlled key governance for S3 encryption.
</details>

## Question #70

A customer-facing web and mobile application needs user sign-up, sign-in, and token-based authentication managed by AWS instead of building a custom identity system from scratch. Which service is the best fit?

- **A.** AWS IAM Identity Center
- **B.** Amazon Cognito
- **C.** AWS Organizations
- **D.** Amazon Inspector

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Amazon Cognito is the AWS service for customer identity, authentication flows, and token issuance for applications. IAM Identity Center is geared toward workforce access rather than end-user app identity. Organizations and Inspector are unrelated. The key boundary is customer application authentication, not employee access.
</details>

## Question #71

A root account is currently protected only by a strong password. Which additional control is most important to reduce the risk of account takeover?

- **A.** Create more IAM users
- **B.** Enable multi-factor authentication for the root user
- **C.** Add an internet gateway to the management VPC
- **D.** Deploy Amazon Neptune

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Enabling MFA for the root user is a foundational security best practice because the root account has unrestricted authority, and AWS now requires it for the root user of every account type. Creating more IAM users or unrelated infrastructure changes does not materially address root-account takeover risk. The key boundary is protecting the most privileged identity.
</details>

## Question #72

An API service needs one web-facing control plane action that can decrypt stored values with AWS KMS but must not be allowed to administer keys, rotate key policies, or schedule deletion. What is the right IAM approach?

- **A.** Grant only the specific KMS usage permissions the service needs
- **B.** Grant the service kms:* on all keys
- **C.** Use an SCP to deny every KMS action in the account
- **D.** Share the root account credentials with the service

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Following least privilege means granting only the specific KMS actions required, such as decrypt or generate data key operations, rather than broad administrative permissions. An SCP that denies all KMS actions would break the use case entirely, and root credential sharing is unacceptable. The boundary is operational use of a key without key administration.
</details>

## Question #73

A security engineer wants to know whenever an S3 bucket becomes public because of a configuration change. The team needs continuous evaluation of resource configuration state against a rule. Which service is the best fit?

- **A.** Amazon GuardDuty
- **B.** AWS Config
- **C.** AWS Shield Advanced
- **D.** Amazon ElastiCache

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

AWS Config is the service for tracking resource configuration state and evaluating it against rules over time. GuardDuty can produce security findings, including findings related to risky S3 exposure, but it is not the configuration-compliance rule engine requested in the scenario. Shield Advanced and ElastiCache are unrelated to S3 public-access compliance tracking. The boundary is continuous resource configuration evaluation against a rule.
</details>

## Question #74

A company must store API tokens that applications retrieve at runtime. The security architect wants automatic encryption, controlled retrieval permissions, and optional managed rotation. Which AWS service is the best fit?

- **A.** Amazon Athena
- **B.** Amazon S3 Batch Operations
- **C.** AWS Secrets Manager
- **D.** AWS Snowball Edge

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Secrets Manager is designed for storing and retrieving secrets with IAM-controlled access and optional rotation support. The other services solve analytics, bulk object operations, and data transfer. The deciding boundary is secret storage and lifecycle management for runtime credentials.
</details>

## Question #75

A company wants a detective control that highlights EC2 instances potentially communicating with known malicious IP addresses and domains. Which AWS service is the best fit?

- **A.** Amazon GuardDuty
- **B.** AWS WAF
- **C.** AWS Organizations
- **D.** Amazon Redshift

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Amazon GuardDuty analyzes AWS telemetry and threat intelligence to generate findings about potentially compromised resources and suspicious communications. WAF is an inline web filter, Organizations manages accounts, and Redshift is a warehouse. The key boundary is managed threat detection for suspicious resource behavior.
</details>

## Question #76

A team is packaging a stateless API into containers and wants AWS to run the service without managing EC2 worker nodes or patching cluster hosts. Which compute option is the best fit?

- **A.** Amazon Neptune
- **B.** Amazon ECS on self-managed EC2 only
- **C.** Amazon ECS on AWS Fargate
- **D.** Amazon Redshift

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Amazon ECS on AWS Fargate lets the team run containers without managing server fleets. ECS on EC2 requires instance management for the cluster capacity, which is exactly what the team wants to avoid. Neptune and Redshift are unrelated data services. The boundary is managed container execution without host management.
</details>

## Question #77

A platform team wants to run long-lived containerized services with fine-grained control over underlying EC2 instance types, daemon agents, and host-level tuning. Which ECS capacity model best fits?

- **A.** Amazon Cognito
- **B.** AWS Lambda
- **C.** AWS App Runner
- **D.** Amazon ECS on EC2

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Amazon ECS on EC2 is the right model when the team wants control over the underlying instance fleet and host configuration. Fargate and App Runner abstract away that layer, which is not what the team wants here. Lambda is event-driven function compute rather than host-managed container services. The key boundary is host-level control.
</details>

## Question #78

A small team has source code for a web API and wants the fastest path to deploy it as a managed web service directly from source or container image, with minimal infrastructure decisions. Which AWS service is the best fit?

- **A.** Amazon ECS on EC2
- **B.** AWS App Runner
- **C.** Amazon Neptune
- **D.** Amazon RDS Proxy

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

AWS App Runner is purpose-built for quickly deploying web apps and APIs directly from source code or container images with very little infrastructure management. ECS on EC2 requires more operational choices around clusters and capacity. Neptune and RDS Proxy solve unrelated problems. The deciding boundary is simplest managed web-service deployment path.
</details>

## Question #79

A company has an event-driven image resize task that runs for a few seconds per request and should incur no charge when idle. The code does not need custom container orchestration. Which compute service is the best fit?

- **A.** Amazon EC2 Auto Scaling group
- **B.** Amazon ECS on EC2
- **C.** AWS Lambda
- **D.** AWS Direct Connect

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

AWS Lambda is the natural fit for short-lived event-driven functions that should scale automatically and incur no execution cost when idle. ECS on EC2 and Auto Scaling groups involve always-on infrastructure decisions that are unnecessary for this use case. Direct Connect is networking, not compute. The boundary is short-lived event-driven code with idle-free operations.
</details>

## Question #80

A latency-sensitive checkout API uses AWS Lambda and occasionally suffers from cold-start outliers during bursts. The team wants pre-initialized environments ready to serve requests immediately. Which Lambda feature should it configure?

- **A.** S3 Transfer Acceleration
- **B.** Dead-letter queues
- **C.** Reserved concurrency only
- **D.** Provisioned concurrency

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Provisioned concurrency keeps Lambda execution environments initialized and ready for low-latency responses, which directly addresses cold-start sensitivity for interactive workloads. Reserved concurrency caps and reserves concurrency but does not pre-initialize environments. The key boundary is pre-initialized execution capacity for latency-sensitive traffic.
</details>

## Question #81

A Java-based AWS Lambda function has heavy initialization code and the team wants to reduce startup latency on published versions without keeping execution environments permanently pre-warmed. Which feature is the best fit?

- **A.** Lambda SnapStart
- **B.** Lambda destinations
- **C.** RDS Proxy
- **D.** AWS Batch

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Lambda SnapStart reduces startup latency by snapshotting the initialized execution environment for published versions, which is especially useful for runtimes with expensive initialization. RDS Proxy addresses database connections, while Batch is for batch computing. The deciding boundary is initialization-latency reduction for published Lambda versions.
</details>

## Question #82

A workflow coordinates several AWS Lambda functions, includes branching logic, retries, and waits between steps, and the team wants the orchestration state managed by AWS. Which service is the best fit?

- **A.** AWS Step Functions
- **B.** Amazon SQS only
- **C.** Amazon EBS Multi-Attach
- **D.** Amazon FSx for Lustre

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

AWS Step Functions is the orchestration service for stateful workflows with branching, retries, waits, and service integrations. SQS is messaging, but it does not provide the same visual state-machine execution model. The other services are storage products. The key boundary is managed workflow orchestration with state.
</details>

## Question #83

A genomics research group submits large queues of containerized simulation jobs that can run for hours. They want a managed service built for queueing, scheduling, and scaling batch compute resources. Which service is the best fit?

- **A.** Amazon EventBridge Scheduler launching individual container tasks
- **B.** Amazon ECS service with a fixed desired task count
- **C.** AWS Batch
- **D.** Amazon SQS with an Auto Scaling group of self-managed EC2 workers

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

AWS Batch is the managed batch-computing service for queued compute-intensive jobs and can provision the right underlying compute resources automatically. An ECS service with fixed desired count is better for continuously running services than queued batch jobs, EventBridge Scheduler is time-based scheduling rather than batch queue management, and SQS with self-managed EC2 workers adds custom fleet operations. The boundary is managed scheduled batch computing rather than request-driven service hosting or custom worker fleets.
</details>

## Question #84

A web application can tolerate interruptions because its instances are stateless and backed by an Auto Scaling group. The team wants to lower EC2 cost aggressively. Which purchasing option is the best fit for the interruptible portion of the fleet?

- **A.** On-Demand Capacity Reservations
- **B.** Dedicated Hosts
- **C.** Spot Instances
- **D.** A 1-year partial upfront RI only

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Spot Instances are ideal for fault-tolerant, interruptible workloads that can handle capacity reclamation. Dedicated Hosts and Capacity Reservations are about isolation or guaranteed capacity rather than lowest-cost interruptible execution. The key boundary is tolerance for interruption in exchange for lower price.
</details>

## Question #85

A company runs a steady baseline of Amazon EC2, AWS Fargate, and AWS Lambda usage, and it wants one savings commitment model that can apply across all three. Which purchasing option is the best fit?

- **A.** Dedicated Hosts
- **B.** Standard Reserved Instances for one EC2 family
- **C.** Spot Instances
- **D.** Compute Savings Plans

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Compute Savings Plans are the flexible commitment model that can apply across eligible EC2, Fargate, and Lambda usage. Standard EC2 reservations are narrower and do not cover all three service types. Spot and Dedicated Hosts are different purchasing models with different goals. The deciding boundary is cross-service compute savings flexibility.
</details>

## Question #86

A team runs variable EC2 web traffic and wants one Auto Scaling group that can combine On-Demand and Spot capacity with multiple instance types for better availability and cost optimization. Which design is the best fit?

- **A.** A DynamoDB global table
- **B.** One fixed single-instance-type On-Demand group only
- **C.** An S3 lifecycle rule
- **D.** A mixed instances Auto Scaling group

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

A mixed instances Auto Scaling group is specifically designed to combine multiple instance types and purchase options such as On-Demand and Spot in one scaling group. The other options do not address fleet-level compute capacity diversification. The key boundary is cost-aware resilient scaling across instance types and purchase models.
</details>

## Question #87

A development team wants the simplest path to deploy a conventional web application written in a supported language while still letting AWS provision instances, load balancing, health checks, and scaling. Which service is the best fit?

- **A.** Amazon ECS on EC2 only
- **B.** AWS Elastic Beanstalk
- **C.** Amazon Neptune
- **D.** AWS Snowball Edge

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Elastic Beanstalk is the managed application platform for supported web application stacks and abstracts much of the infrastructure provisioning and scaling work. ECS on EC2 is more container-centric and operationally involved. Neptune and Snowball solve unrelated problems. The deciding boundary is rapid deployment of a traditional web app with managed infrastructure automation.
</details>

## Question #88

A microservice runs in containers and the team wants to expose it publicly with a managed load balancer while each task has its own elastic network interface and isolation boundary. Which container launch model best fits?

- **A.** Amazon DocumentDB
- **B.** Amazon EC2 Spot Fleet without containers
- **C.** AWS Lambda function URLs only
- **D.** Amazon ECS with AWS Fargate

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

AWS Fargate tasks in ECS provide task-level isolation and own ENIs, making them a strong fit for managed containerized microservices behind a load balancer. Spot Fleet without containers is not the same application model, and Lambda function URLs do not solve the same container-service requirement. The key boundary is managed container service isolation.
</details>

## Question #89

A Lambda function processes messages from Amazon SQS. Some messages in a batch may fail while others succeed, and the team wants to avoid retrying messages that already completed successfully. What design principle is most important here?

- **A.** Move the queue to Amazon S3
- **B.** Implement partial batch response handling
- **C.** Use Amazon Neptune for retries
- **D.** Enable S3 Transfer Acceleration

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

When Lambda processes SQS batches, partial batch response handling lets the function report only failed records so successfully processed messages are not retried unnecessarily. The other options are unrelated. The key boundary is correct per-record retry behavior inside batched queue processing.
</details>

## Question #90

An internal service runs continuously all year on a fixed EC2 instance family in one Region, and the team does not expect to change that footprint. Which pricing model generally provides the deepest discount among flexible long-term options for that narrow EC2 commitment?

- **A.** EC2 Instance Savings Plans
- **B.** On-Demand only
- **C.** Spot Instances for the entire mandatory baseline
- **D.** AWS Direct Connect

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

EC2 Instance Savings Plans are optimized for savings within a chosen EC2 instance family in a Region and are less flexible than Compute Savings Plans, which is part of why they can provide deeper savings for that narrower commitment. Spot is not appropriate for a mandatory always-on baseline. The answer boundary is fixed EC2 family commitment rather than broad compute portability.
</details>

## Question #91

A data-processing platform needs containers with GPU access and custom AMIs. The team also wants to keep using the Amazon ECS control plane. Which compute option is the best fit?

- **A.** AWS Lambda
- **B.** AWS Fargate
- **C.** AWS App Runner
- **D.** Amazon ECS on EC2

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

ECS on EC2 is the right fit when workloads need host-level capabilities such as custom AMIs or specialized instance types including GPU-backed instances. Fargate deliberately abstracts away host management and is not the answer for every host-specific requirement. App Runner and Lambda are even higher-level abstractions. The key boundary is host-specific container requirements.
</details>

## Question #92

A company wants to run asynchronous worker code from an Amazon SQS queue in a Beanstalk-managed environment instead of exposing a public web tier. Which Elastic Beanstalk environment type best fits?

- **A.** Transit Gateway attachment
- **B.** Web server environment only
- **C.** Single EBS volume
- **D.** Worker environment

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Elastic Beanstalk worker environments are specifically designed to process messages from an Amazon SQS queue. A web server environment is for HTTP-facing application tiers. The other options are unrelated infrastructure constructs. The key boundary is queue-driven background processing in Beanstalk.
</details>

## Question #93

A company needs the absolute simplest way to run a small request-driven function with no container packaging and no server fleet to manage. Which service is the best fit?

- **A.** Amazon ECS task on AWS Fargate behind an Application Load Balancer
- **B.** AWS App Runner service
- **C.** AWS Lambda
- **D.** AWS Step Functions Standard workflow

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Lambda is the simplest request-driven compute service for code functions when the team does not want to package and operate containers or servers. App Runner and ECS on Fargate are better fits for containerized web services, and Step Functions orchestrates workflows rather than running a single code function by itself. The key boundary is minimal operational overhead for direct function execution.
</details>

## Question #94

A mixed EC2 fleet has a fixed 24/7 baseline that cannot be interrupted and an elastic overflow tier that is fault tolerant. Which purchasing model combination is the most appropriate?

- **A.** Spot for both baseline and overflow
- **B.** Savings Plans or reserved-style commitment for the baseline plus Spot for the elastic tier
- **C.** On-Demand only for every instance
- **D.** Dedicated Hosts for the overflow tier only

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

A steady mandatory baseline is a good candidate for committed pricing such as Savings Plans or reserved-style savings, while the interruptible overflow tier is a good candidate for Spot. Using Spot for the mandatory baseline creates availability risk, and On-Demand only misses a clear cost-optimization opportunity. The key boundary is separating noninterruptible baseline from flexible burst capacity.
</details>

## Question #95

A team wants a container platform with full Kubernetes APIs and ecosystem compatibility, but it does not want to self-manage the Kubernetes control plane. Which AWS service is the best fit?

- **A.** AWS App Runner
- **B.** Amazon ECS
- **C.** AWS Lambda
- **D.** Amazon EKS

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Amazon EKS provides managed Kubernetes control plane capability for teams that need Kubernetes APIs and compatibility. ECS and App Runner are container services but are not Kubernetes control planes. Lambda is event-driven function compute. The deciding boundary is managed Kubernetes, not just managed containers.
</details>

## Question #96

An EKS platform team wants to run selected pods without provisioning or managing any EC2 nodes, while still using Kubernetes scheduling semantics in the cluster. Which option is the best fit?

- **A.** Use Karpenter to provision EC2 nodes for those pods
- **B.** Run those pods on AWS Fargate for Amazon EKS
- **C.** Use an EKS managed node group with Cluster Autoscaler
- **D.** Run the workload as standalone AWS Batch jobs outside the cluster

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

AWS Fargate for Amazon EKS lets selected pods run without self-managed nodes while remaining part of the EKS cluster model. Karpenter and managed node groups can automate or simplify EC2 node capacity, but the pods still run on nodes. AWS Batch moves the workload outside normal Kubernetes pod scheduling. The key boundary is node-less pod execution inside EKS.
</details>

## Question #97

A product team wants to publish a simple HTTPS endpoint backed by Lambda but does not need the full feature set of Amazon API Gateway for this specific use case. Which feature could satisfy that direct invocation pattern?

- **A.** Lambda function URL
- **B.** An EBS snapshot
- **C.** AWS Snowball Edge
- **D.** Amazon FSx for ONTAP

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

A Lambda function URL provides a direct HTTPS endpoint to invoke a Lambda function and is suitable when the use case does not require the broader feature set of API Gateway. The other options are unrelated storage and transfer features. The key boundary is a simple direct HTTPS endpoint for a Lambda function.
</details>

## Question #98

A company needs to expose an HTTP service running on multiple ECS tasks and wants traffic sent only to healthy tasks based on application-level health probes. Which component should it use?

- **A.** A DynamoDB global table
- **B.** Application Load Balancer target group health checks
- **C.** A KMS key policy
- **D.** An S3 lifecycle rule

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

An Application Load Balancer uses target groups and health checks to route requests only to healthy registered targets. The other options do not provide HTTP traffic distribution or application health awareness. The boundary is application-level request routing to healthy service tasks.
</details>

## Question #99

An order platform publishes one event when a purchase completes. The billing, loyalty, and fraud services must all receive the event, but each service only cares about a subset of order types. Which design is the best fit?

- **A.** One NAT gateway per consumer
- **B.** Single Amazon SQS queue shared by all consumers
- **C.** Amazon SNS topic with subscription filter policies
- **D.** Amazon EBS Multi-Attach

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Amazon SNS provides fan-out to multiple subscribers, and subscription filter policies let each downstream consumer receive only the events it needs. A single shared SQS queue would distribute messages among consumers instead of sending each message to all of them. The key boundary is one-to-many delivery with per-subscriber filtering.
</details>

## Question #100

A payment workflow must preserve the exact order of updates for each transaction and must avoid introducing duplicate queue entries when producers retry sends. Which Amazon SQS queue type is the best fit?

- **A.** FIFO queue
- **B.** Standard queue
- **C.** Dead-letter queue
- **D.** Delay queue only

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

An SQS FIFO queue is designed for ordered processing with deduplication capabilities, which fits transaction-by-transaction ordering requirements. Standard queues prioritize scale and best-effort ordering instead. A dead-letter queue is a failure-handling pattern, not the primary queue type for ordered processing. The boundary is ordered, deduplicated messaging.
</details>

## Question #101

A worker occasionally needs several minutes to process a message from Amazon SQS. The same message sometimes becomes visible again before processing finishes, causing another worker to start it. Which queue setting should be adjusted first?

- **A.** Message retention period
- **B.** Visibility timeout
- **C.** Delay seconds
- **D.** Long polling wait time

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

The visibility timeout controls how long a received message stays hidden from other consumers while it is being processed. If it is too short, another worker can receive the same message before the first one finishes. Retention, delay, and long polling settings solve different queue behaviors. The boundary is duplicate concurrent processing due to early re-visibility.
</details>

## Question #102

A queue-based processing system has occasional poison messages that repeatedly fail and block clean throughput. The team wants those bad messages isolated automatically after repeated receive attempts. Which SQS feature should be configured?

- **A.** Message timer
- **B.** Long polling
- **C.** Dead-letter queue
- **D.** SNS filter policy

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

A dead-letter queue captures messages that repeatedly fail processing so the main queue can continue moving healthy work. Long polling reduces empty receives but does not isolate poison messages. Message timers delay delivery rather than separating failures. The key boundary is isolating repeatedly failing messages.
</details>

## Question #103

A fleet of pollers checks an Amazon SQS queue and often receives empty responses, driving up API call volume and cost. Which SQS feature should the team enable?

- **A.** A FIFO queue
- **B.** Long polling
- **C.** A Route 53 health check
- **D.** An SCP

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Long polling lets SQS wait briefly for messages before returning a response, which reduces empty responses and unnecessary polling cost. FIFO changes ordering semantics, not polling efficiency. The other options are unrelated. The key boundary is reducing empty receives from SQS consumers.
</details>

## Question #104

A telemetry platform ingests ordered events and must let several independent applications read the same stream at the same time with low latency. Which service is the best fit?

- **A.** Amazon SQS standard queue
- **B.** Amazon Kinesis Data Streams
- **C.** Amazon SNS topic only
- **D.** AWS Storage Gateway File Gateway

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Kinesis Data Streams is designed for ordered streaming data with multiple consumers reading the same shard data. An SQS queue distributes messages to consumers rather than letting all of them independently read the same stream. SNS is pub/sub but not the same replayable ordered stream model. The boundary is shared low-latency stream consumption.
</details>

## Question #105

A security team wants to route AWS service events to multiple targets by matching event patterns, without building custom polling code or point-to-point integrations. Which AWS service is the best fit?

- **A.** Amazon SQS FIFO
- **B.** Amazon EventBridge
- **C.** Amazon EBS
- **D.** Amazon FSx for Lustre

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

EventBridge is the event routing service for matching events against patterns and sending them to one or more targets. SQS is a queue, but it does not provide native event-pattern routing across producers and targets. The storage services are unrelated. The deciding boundary is event-pattern-based routing.
</details>

## Question #106

Two internal services are tightly coupled through synchronous HTTP calls. The team wants the producer to hand work off quickly while the consumer processes at its own pace, even during consumer slowdowns. Which AWS service is the simplest decoupling fit?

- **A.** AWS KMS
- **B.** Amazon Route 53 latency routing
- **C.** AWS WAF
- **D.** Amazon SQS

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Amazon SQS decouples producers from consumers by buffering work in a queue so the producer does not depend on the consumer’s immediate availability. Route 53, WAF, and KMS do not provide asynchronous workload buffering. The key boundary is simple asynchronous decoupling with backpressure tolerance.
</details>

## Question #107

A company runs a primary application endpoint and wants DNS to fail over to a standby endpoint only when the primary becomes unhealthy. Which Route 53 routing policy is the best fit?

- **A.** Multivalue answer routing only
- **B.** Simple routing
- **C.** Geolocation routing
- **D.** Failover routing

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Route 53 failover routing is the policy designed for active-passive behavior with primary and secondary records. Simple routing does not incorporate health-based primary/standby logic. The boundary is explicit active-passive DNS failover.
</details>

## Question #108

A global SaaS application has healthy endpoints in multiple Regions and wants DNS responses to direct users to the Region with the lowest network latency. Which Route 53 routing policy is the best fit?

- **A.** Failover routing
- **B.** Latency routing
- **C.** Simple routing
- **D.** IP-based routing

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Route 53 latency routing is designed to send users to the AWS Region that provides the lowest measured latency. Failover routing is for primary/secondary recovery, not active latency optimization. The key boundary is latency-based global distribution.
</details>

## Question #109

A gaming platform needs fixed anycast IP addresses for client allowlists and wants fast traffic redirection to the nearest healthy regional endpoint during outages. Which AWS service is the best fit?

- **A.** AWS Global Accelerator
- **B.** Amazon Route 53 failover routing only
- **C.** Amazon SQS
- **D.** AWS Secrets Manager

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

AWS Global Accelerator provides static anycast IP addresses and routes traffic over the AWS global network to healthy endpoints, making it a strong fit for low-latency failover with fixed client-facing IPs. Route 53 is DNS-based and does not provide the same static anycast IP model. The boundary is fixed global entry points with health-aware routing.
</details>

## Question #110

A public web tier runs on EC2 and must remain available if one Availability Zone fails. The team wants requests distributed across instances in multiple AZs and unhealthy instances replaced automatically. Which design is the best fit?

- **A.** One EC2 instance with a larger EBS volume
- **B.** Application Load Balancer with an Auto Scaling group spanning multiple AZs
- **C.** A single NAT gateway in one AZ
- **D.** Amazon Athena with S3

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

An ALB distributes traffic across healthy targets, and an Auto Scaling group spanning multiple Availability Zones can replace unhealthy instances and preserve capacity during an AZ failure. A single instance and unrelated services do not meet the resilience requirement. The key boundary is multi-AZ web-tier resilience with automated replacement.
</details>

## Question #111

An EC2 Auto Scaling group is behind an Application Load Balancer. The team wants instances replaced automatically when they stop passing application health checks even if the EC2 system status is still healthy. What should be enabled?

- **A.** A dead-letter queue
- **B.** Elastic Load Balancing health checks for the Auto Scaling group
- **C.** S3 versioning
- **D.** DynamoDB PITR

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

By enabling ELB health checks for the Auto Scaling group, Auto Scaling can consider application-level target health from the load balancer when deciding to replace instances. EC2 status checks alone do not capture every app-level failure. The other options are unrelated. The key boundary is application-aware instance replacement.
</details>

## Question #112

A trading workflow requires ordered fan-out of messages to multiple downstream systems, and all subscribers must preserve ordering for a given message group. Which messaging combination is the best fit?

- **A.** AWS Batch
- **B.** SNS standard topic with SQS standard queues
- **C.** One shared standard SQS queue
- **D.** SNS FIFO topic with SQS FIFO subscriptions

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

SNS FIFO with SQS FIFO subscribers preserves ordering and supports fan-out for workloads that need ordered delivery semantics across subscribers. Standard SNS/SQS does not provide the same ordering guarantees. The boundary is ordered pub/sub fan-out.
</details>

## Question #113

An Auto Scaling group of workers consumes messages from an SQS queue. The team wants scaling to reflect how much unprocessed work is waiting. Which metric is the most direct input?

- **A.** EBS burst balance
- **B.** CPU utilization of one worker
- **C.** ALB target response time
- **D.** ApproximateNumberOfMessagesVisible

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

ApproximateNumberOfMessagesVisible is the SQS metric that most directly represents visible backlog waiting to be processed. CPU can still matter, but it is not the direct signal of queue depth. The key boundary is backlog-based worker scaling.
</details>

## Question #114

A team needs exactly one consumer group to process each message, but also wants to allow the consumer fleet to scale horizontally without producers being aware of worker count. Which service is the best fit?

- **A.** Route 53 latency routing
- **B.** Amazon SNS topic
- **C.** AWS Global Accelerator
- **D.** Amazon SQS

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Amazon SQS gives one-consumer-group queue semantics while allowing many workers to poll the queue horizontally. SNS is fan-out pub/sub where all subscribers receive the message. The key boundary is one logical work queue with scalable consumers.
</details>

## Question #115

A company wants Route 53 to stop returning a record when the endpoint is unhealthy, but all healthy records of the same name should continue serving traffic. Which failover style is this closest to?

- **A.** Active-active using health checks
- **B.** Active-passive with one primary only
- **C.** No health checks at all
- **D.** A dead-letter queue pattern

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Route 53 active-active behavior with health checks lets multiple healthy records serve traffic and removes unhealthy ones from responses. Active-passive is the primary/secondary standby model instead. The key boundary is all healthy endpoints being active rather than one designated standby pair.
</details>

## Question #116

A globally distributed application needs a content delivery layer that caches static content near users and can reduce origin load during traffic spikes. Which AWS service is the best fit?

- **A.** AWS Batch
- **B.** Amazon SQS
- **C.** Amazon CloudFront
- **D.** AWS KMS

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Amazon CloudFront caches content at edge locations close to users, reducing origin load and improving latency for static or cacheable content. SQS, Batch, and KMS solve messaging, batch compute, and key management problems. The boundary is edge caching and content delivery.
</details>

## Question #117

A company needs a load balancer for a TCP-based service and the clients must be able to allowlist static IP addresses exposed by the service entry point. Which Elastic Load Balancing option is the best fit?

- **A.** Gateway Load Balancer
- **B.** Application Load Balancer
- **C.** Network Load Balancer
- **D.** Classic Load Balancer for path routing

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

A Network Load Balancer is the Layer 4 load balancer option and provides static IP addresses, which makes it suitable when clients need allowlisting and the protocol is TCP or UDP. An Application Load Balancer focuses on HTTP/HTTPS and does not expose the same static IP model. The key boundary is Layer 4 traffic with static IP requirements.
</details>

## Question #118

A company has several HTTP microservices and wants one entry point that can route requests based on hostnames and URL paths to different backends. Which load balancer is the best fit?

- **A.** Application Load Balancer
- **B.** Network Load Balancer
- **C.** A single NAT gateway
- **D.** Amazon SQS FIFO

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

An Application Load Balancer is the right choice for HTTP/HTTPS traffic that needs host-based or path-based routing across multiple services. A Network Load Balancer is Layer 4 and does not provide the same application-layer routing logic. The key boundary is content-aware web routing.
</details>

## Question #119

A producer should publish an event once and then forget about it, while downstream systems can subscribe or unsubscribe over time without any producer-side reconfiguration. Which service is the best fit?

- **A.** One shared SQS queue
- **B.** Amazon SNS topic
- **C.** AWS Global Accelerator
- **D.** Amazon EBS volume

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

An SNS topic is the right pub/sub abstraction when producers should remain unaware of which consumers currently subscribe. A shared SQS queue is one work queue, not a decoupled subscription model for multiple independent consumers. The key boundary is producer-blind publish/subscribe.
</details>

## Question #120

A company wants failed messages from an SQS source queue to move automatically into a separate queue only after a configurable number of receive attempts. Which setting controls that threshold?

- **A.** maxReceiveCount in the redrive policy
- **B.** Visibility timeout
- **C.** Message retention period
- **D.** Delivery delay

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

The redrive policy uses maxReceiveCount to determine how many times a message can be received before SQS moves it to the dead-letter queue. Visibility timeout and retention period affect different behaviors. The key boundary is the failure-count threshold for DLQ movement.
</details>

## Question #121

A company uses Route 53 health checks with failover records. The team wants to understand what happens if every endpoint in a failover set is considered unhealthy. Which statement is the most accurate?

- **A.** Route 53 can still return records as a last-resort behavior instead of returning no answer
- **B.** Route 53 permanently deletes the records
- **C.** Route 53 converts the records into latency routing automatically
- **D.** The hosted zone becomes read-only

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Route 53 includes protective logic to avoid making some failover situations worse and can treat all records as healthy as a last-resort behavior rather than returning no answer at all. The other options are not how Route 53 failover works. The key boundary is DNS behavior during total-health-check failure scenarios.
</details>

## Question #122

A software company stores release packages in an Amazon S3 bucket and wants customers to download them through Amazon CloudFront. The bucket must not be directly reachable from the internet, and the team wants the AWS-recommended approach for new designs. Which option is the best fit?

- **A.** Use a CloudFront distribution with origin access control (OAC) for the S3 origin
- **B.** Make the bucket public and rely on CloudFront caching for scale
- **C.** Use an origin access identity (OAI) because it is the preferred modern method
- **D.** Place the files on an EC2 instance behind an Application Load Balancer

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Origin access control is the current AWS-recommended way to restrict access to an S3 origin behind CloudFront. It lets CloudFront send authenticated requests to S3 while keeping the bucket from being directly exposed. Making the bucket public defeats the requirement, and OAI is the legacy approach that AWS no longer recommends for new designs.
</details>

## Question #123

A licensing service grants a customer access to one installer file for 15 minutes after purchase. The client is a custom downloader that does not use browser cookies. Which approach should the architects choose?

- **A.** CloudFront signed cookie
- **B.** CloudFront signed URL
- **C.** CloudFront geographic restriction
- **D.** CloudFront response headers policy

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

A signed URL is designed for granting temporary access to an individual object, and it works well for clients that do not rely on cookies. Signed cookies are better when access should cover multiple files without changing each URL. Geographic restriction and response headers policies solve different problems.
</details>

## Question #124

A media company can distribute one catalog globally except for a few titles that must be restricted at the city level in some countries. The team currently uses one CloudFront distribution for all titles. Which design best meets the requirement?

- **A.** Use a third-party geolocation service with CloudFront signed URLs or cookies for the restricted titles
- **B.** Use CloudFront geographic restrictions because they support city-level allow lists inside one distribution
- **C.** Use only an origin request policy to forward the viewer IP address to the origin
- **D.** Use CloudFront standard logs to block requests after they occur

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

CloudFront geographic restrictions operate at the country level for an entire distribution. When restrictions apply only to a subset of files or need finer granularity such as city-level control, AWS documentation points to combining CloudFront with a third-party geolocation service and private-content controls. Forwarding headers or analyzing logs does not enforce the restriction by itself.
</details>

## Question #125

A multilingual website uses the same path for every article and selects language through a `lang` query string. The origin returns identical content except for the language variant. The team wants CloudFront to cache a separate copy per language without adding unnecessary cache fragmentation. What should they do?

- **A.** Use an origin request policy to forward every query string while leaving the cache key unchanged
- **B.** Use a cache policy that includes only the `lang` query string in the cache key
- **C.** Forward all headers, all cookies, and all query strings to maximize cache correctness
- **D.** Disable caching so each request always reaches the origin

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

A cache policy controls which viewer request values become part of the cache key. Including only the `lang` query string creates distinct cached objects per language while avoiding unnecessary fragmentation from unrelated values. An origin request policy affects what reaches the origin but does not by itself create separate cached variants.
</details>

## Question #126

An application serves the same image assets to all users through CloudFront, but the origin must still receive an `X-Campaign-Id` header on cache misses for logging. The team does not want that header to create separate cache entries. Which configuration is best?

- **A.** Use signed cookies instead of any forwarding policy
- **B.** Attach a cache policy that includes the `X-Campaign-Id` header in the cache key
- **C.** Disable caching for the cache behavior
- **D.** Attach an origin request policy that forwards the `X-Campaign-Id` header without adding it to the cache key

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

An origin request policy controls what CloudFront sends to the origin without automatically making those values part of the cache key. That fits the case where the origin needs the header but cached objects should remain shared. Putting the header into the cache policy would fragment the cache by header value.
</details>

## Question #127

A storefront shows one of four region-specific landing pages based on a cookie named `country`. The marketing team wants CloudFront to cache one version per country value instead of forwarding every request to the origin. Which approach is best?

- **A.** Use signed URLs for the landing pages
- **B.** Use only a response headers policy
- **C.** Enable CloudFront Origin Shield
- **D.** Configure CloudFront to cache based on the `country` cookie value

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

CloudFront can cache separate object variants based on selected cookie values. Caching on the specific `country` cookie gives one cache entry per region variant and avoids sending every request to the origin. Response headers policies, Origin Shield, and signed URLs do not create cookie-based cache variants.
</details>

## Question #128

A global marketing site needs to normalize incoming URLs and add a small viewer header at extremely high request rates. The logic is simple, must run with very low latency, and does not need network access or the request body. Which service is the best fit?

- **A.** Amazon API Gateway
- **B.** Lambda@Edge
- **C.** CloudFront Functions
- **D.** AWS Step Functions

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

CloudFront Functions is designed for lightweight, latency-sensitive request and response manipulation at very high scale. The scenario does not need request-body inspection, filesystem access, or network calls, so Lambda@Edge would be heavier than necessary. API Gateway and Step Functions are unrelated to CDN edge customization.
</details>

## Question #129

An edge customization must inspect the HTTP request body and call an external authorization service before the origin request proceeds. Which option best fits this requirement?

- **A.** CloudFront response headers policy
- **B.** CloudFront Functions
- **C.** Lambda@Edge
- **D.** CloudFront standard logging

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Lambda@Edge can read the HTTP request body and call any external service. CloudFront Functions cannot read the request body, and its network calls are limited to one per invocation, to an origin configured on the same distribution. Response headers policies and logging do not execute custom authorization logic.
</details>

## Question #130

A retail company deploys new JavaScript bundles several times per day through CloudFront. The team wants users to receive new assets quickly without constantly issuing large invalidations. Which practice is the best fit?

- **A.** Set the CloudFront error caching TTL to zero
- **B.** Invalidate `/*` after every deployment
- **C.** Publish new files with versioned names and update application references
- **D.** Use signed cookies for JavaScript files

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

AWS recommends versioned file names for updated content because they give immediate control over what viewers request and avoid repeated invalidation operations. Invalidating everything on every release is less efficient and can add cost or operational noise. Error caching and signed cookies do not solve deployment refresh for public static assets.
</details>

## Question #131

A web application uses CloudFront in front of a custom origin. The team wants a friendly 503 page when the origin is unhealthy, and that page must still be available if the primary origin is down. What should they do?

- **A.** Disable caching of all 5xx responses globally
- **B.** Keep the custom error page on the same origin as the application so configuration stays simple
- **C.** Use an origin request policy to retry the request automatically until it succeeds
- **D.** Store custom error pages in a separate location or origin that CloudFront can still access

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

CloudFront can return custom error pages, but AWS recommends keeping those pages in a location separate from the main origin. If the application origin itself is failing, CloudFront still needs a healthy place to retrieve the custom error content. The other options do not ensure the fallback page remains reachable.
</details>

## Question #132

A newly fixed origin continues to show old 503 errors for too long because CloudFront cached the error response. The architects want CloudFront to retry the origin sooner after a failure is resolved. Which setting should they adjust?

- **A.** Enable CloudFront geographic restrictions
- **B.** Increase the default object TTL in the cache policy
- **C.** Switch from CloudFront to Global Accelerator
- **D.** Lower the Error Caching Minimum TTL for the relevant status code

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

CloudFront caches some error responses, and the Error Caching Minimum TTL controls how long those errors remain cached. Reducing that value shortens the period that viewers continue to see stale error responses after the origin has recovered. Default object TTL, Global Accelerator, and geo restrictions do not target cached error behavior.
</details>

## Question #133

An origin receives large spikes of repeated requests for the same objects from many CloudFront edge locations, and the team wants an extra caching layer that reduces origin load and can improve cache hit ratio. Which feature is the best fit?

- **A.** CloudFront field-level encryption
- **B.** CloudFront signed cookies
- **C.** CloudFront Origin Shield
- **D.** CloudFront standard logging

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Origin Shield adds an additional centralized caching layer in front of the origin. AWS documents it as a way to reduce origin load and improve cache hit ratio when many edges request the same objects. The other options address access control, encryption, or observability instead of origin offload.
</details>

## Question #134

An operations team wants CloudFront access records delivered within seconds so a streaming analytics pipeline can react to traffic anomalies in near real time. Which option should they use?

- **A.** CloudFront real-time logs delivered to Kinesis Data Streams
- **B.** CloudFront standard logs written to Amazon S3 once per hour
- **C.** AWS Config rules for the distribution
- **D.** Amazon S3 server access logging on the origin bucket

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

CloudFront real-time logs are the feature designed for near-real-time request visibility, and they deliver records to Kinesis Data Streams. Standard logs are delayed and better for historical analysis, while Config and S3 access logging do not provide per-request CloudFront telemetry within seconds.
</details>

## Question #135

A team wants CloudFront request history for troubleshooting and periodic reporting, but it does not need second-by-second delivery and wants the simpler lower-overhead option. What is the best fit?

- **A.** Rely on Route 53 query logging
- **B.** Enable CloudFront real-time logs to a Kinesis stream
- **C.** Use CloudFront Functions to write custom logs
- **D.** Enable CloudFront standard logging

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Standard logging is the appropriate CloudFront feature for historical access logs when near-real-time delivery is not required. Real-time logs are built for live pipelines and add Kinesis integration and extra operational overhead. CloudFront Functions and Route 53 query logs do not replace CloudFront access logs.
</details>

## Question #136

A company serves JavaScript and CSS through CloudFront and wants faster page delivery with lower transfer volume. The team is already using modern cache policies. Which change is most appropriate?

- **A.** Create an origin request policy that forwards all headers
- **B.** Enable CloudFront automatic compression with gzip and Brotli in the cache behavior
- **C.** Invalidate the files more often
- **D.** Use field-level encryption on the static assets

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

CloudFront can automatically compress eligible objects and, with cache policies, support gzip and Brotli for faster delivery and lower transfer size. Forwarding more headers does not improve payload size, invalidations do not reduce transfer volume, and field-level encryption is unrelated to static asset compression.
</details>

## Question #137

A security team wants every viewer response from CloudFront to include HSTS and several common security headers without modifying the origin application. Which feature should the architects use?

- **A.** Attach a response headers policy to the cache behavior
- **B.** Use an origin request policy
- **C.** Turn on standard logging
- **D.** Use CloudFront signed URLs

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

A response headers policy adds or removes HTTP headers in the responses that CloudFront sends to viewers, including common security headers. This avoids changing the origin application for a header-only requirement. Origin request policies affect requests to the origin, not viewer response headers.
</details>

## Question #138

A payment form is delivered through CloudFront, and the business wants specific sensitive POST fields encrypted at the edge so that only authorized backend components can decrypt them. Which CloudFront capability fits this requirement?

- **A.** Price class
- **B.** Signed cookies
- **C.** Origin Shield
- **D.** Field-level encryption

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

CloudFront field-level encryption is built for encrypting selected data fields close to the viewer and keeping them encrypted through the application path until authorized components decrypt them. Signed cookies, Origin Shield, and price class do not encrypt form fields.
</details>

## Question #139

A platform team wants to test a new CloudFront cache configuration with a small percentage of real production traffic before promoting it to everyone. Which approach is the best fit?

- **A.** Use CloudFront continuous deployment with a staging distribution
- **B.** Create a second DNS record and manually ask users to test it
- **C.** Use standard logging to compare deployments after a full cutover
- **D.** Use CloudFront geographic restrictions to route 5% of users

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

CloudFront continuous deployment is specifically designed to send a subset of real production traffic to a staging distribution so changes can be validated before promotion. The other options either require manual testing or misuse unrelated features.
</details>

## Question #140

A company stores replicated static assets in multiple AWS Regions behind an S3 Multi-Region Access Point and wants to keep using CloudFront with private origin access. Which design best matches AWS guidance?

- **A.** Expose each regional bucket publicly and use client-side logic to choose one
- **B.** Replace CloudFront with a direct public S3 Multi-Region Access Point URL
- **C.** Use an origin access identity because OAC is not supported with Multi-Region Access Points
- **D.** Use the S3 Multi-Region Access Point as the CloudFront origin and protect it with origin access control

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

CloudFront supports S3 Multi-Region Access Point origins and can protect them with origin access control. That keeps the global origin private while preserving CloudFront features. The other options either make the origin public or use the wrong legacy access mechanism.
</details>

## Question #141

A team wants CloudFront in front of an Amazon S3 website endpoint and also wants the origin locked down with origin access control so users cannot bypass CloudFront. Which change is required?

- **A.** Use the S3 bucket REST endpoint as the origin instead of the website endpoint so OAC can be used
- **B.** Keep the website endpoint and attach OAC directly because website endpoints fully support OAC
- **C.** Use signed cookies on the website endpoint because they replace OAC
- **D.** Move the website to Amazon EFS because CloudFront cannot work with S3

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

AWS documents that OAC applies to S3 bucket origins, not S3 website endpoints. Website endpoints are treated as custom origins, so if the design requires private CloudFront-to-S3 access with OAC, the origin must be the bucket REST endpoint rather than the website endpoint. The other choices do not satisfy that boundary.
</details>

## Question #142

A workload uploads objects through CloudFront to an Amazon S3 origin and also uses SSE-KMS on the bucket. The architects are reviewing whether to keep a legacy origin access identity or change it. Which choice is the best fit?

- **A.** Use CloudFront geographic restrictions to secure the upload path
- **B.** Keep origin access identity because it is the preferred option for dynamic S3 requests
- **C.** Make the bucket public because CloudFront adds enough protection by itself
- **D.** Move to origin access control because it supports SSE-KMS and dynamic methods such as PUT and DELETE

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Origin access control is the recommended mechanism for modern S3 origins and supports scenarios that OAI does not, including SSE-KMS and dynamic methods like PUT and DELETE. Keeping OAI would leave the design on a legacy path that AWS explicitly documents as more limited. Public access and geo restriction do not solve the origin-authentication requirement.
</details>

## Question #143

A distributor must block access to all content in a short list of countries, and the same restriction applies to the entire CloudFront distribution. Which feature is the simplest fit?

- **A.** CloudFront signed URLs
- **B.** CloudFront geographic restrictions
- **C.** A response headers policy
- **D.** An origin request policy

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

CloudFront geographic restrictions are meant for country-level allow or deny lists that apply to an entire distribution. This is exactly the requirement described. Signed URLs, response headers policies, and origin request policies solve different access or request-handling problems.
</details>

## Question #144

A global site serves localized content from the same path and determines the variant from the `Accept-Language` header. The team wants CloudFront to cache separate objects for different language headers, but only for that one header. What should they configure?

- **A.** An origin request policy that forwards all viewer headers
- **B.** A cache policy that includes the `Accept-Language` header in the cache key
- **C.** A response headers policy that adds `Accept-Language` to responses
- **D.** CloudFront geographic restrictions

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Because the content variant depends on a request header, CloudFront must include that specific header in the cache key. A cache policy is the mechanism that controls header-based cache variation. An origin request policy can forward headers to the origin, but it does not by itself create separate cached objects.
</details>

## Question #145

A payments API publishes a custom CloudWatch metric named `CheckoutErrors`. The operations team wants an alert when the metric exceeds a fixed threshold for several consecutive evaluation periods. Which feature should they configure?

- **A.** AWS Systems Manager Patch Manager
- **B.** AWS Config managed rule
- **C.** AWS Cost Explorer report
- **D.** Amazon CloudWatch metric alarm

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

A CloudWatch metric alarm is designed to watch a metric and change state when the metric breaches a threshold for the configured evaluation periods. AWS Config evaluates resource configuration, Cost Explorer analyzes spending, and Patch Manager automates patching. The boundary is threshold-based alerting on a metric.
</details>

## Question #146

A web team has separate alarms for latency, 5xx errors, and unhealthy targets. They want to page the on-call engineer only when a combination of conditions indicates a real service incident, reducing duplicate notifications from individual alarms. What should they use?

- **A.** CloudWatch composite alarm
- **B.** CloudWatch dashboard only
- **C.** AWS CloudTrail Lake query
- **D.** AWS Budgets alert

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

A CloudWatch composite alarm evaluates the states of other alarms using Boolean logic, which fits a higher-level health signal and reduces alarm noise. A dashboard visualizes data but does not page by itself, CloudTrail Lake queries API events, and Budgets alerts on cost thresholds.
</details>

## Question #147

An application writes `PAYMENT_DECLINED` messages to CloudWatch Logs. The team wants to count those log events as a CloudWatch metric and alarm when the count rises quickly. Which feature is the best fit?

- **A.** AWS X-Ray trace map
- **B.** CloudWatch Logs metric filter
- **C.** AWS Config custom rule
- **D.** Service Quotas

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

A CloudWatch Logs metric filter extracts matching log events and publishes metric data that can then be alarmed on. X-Ray traces request paths, Config evaluates resource configuration, and Service Quotas tracks limits. The boundary is converting a log pattern into a metric.
</details>

## Question #148

An operations manager wants a single visual page showing CPU, latency, error-rate, and queue-depth widgets for several production services. The page is for human review, not automated alerting. Which CloudWatch capability should be used?

- **A.** CloudWatch composite alarm
- **B.** CloudWatch dashboard
- **C.** AWS Config aggregator
- **D.** AWS Cost and Usage Report

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

CloudWatch dashboards provide customizable visual pages for metrics and alarms across resources. Composite alarms are for alert logic, Config aggregators centralize compliance data, and Cost and Usage Reports are billing exports. The need here is human-facing operational visualization.
</details>

## Question #149

A company wants to continuously test a public checkout workflow from outside the application by loading a page and checking that critical steps succeed. The check should run on a schedule and alert on failure. Which service feature fits best?

- **A.** AWS Config managed rule
- **B.** CloudWatch Synthetics canary
- **C.** VPC Flow Logs
- **D.** AWS Trusted Advisor

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

CloudWatch Synthetics canaries run scripted checks on a schedule to monitor endpoints and user flows from the outside. Config evaluates resource settings, VPC Flow Logs capture network metadata, and Trusted Advisor provides best-practice checks. The boundary is synthetic end-user monitoring.
</details>

## Question #150

A microservices application has intermittent latency spikes. The team needs to see request traces across services and identify where time is spent in each downstream call. Which service is the best fit?

- **A.** AWS Budgets
- **B.** AWS X-Ray
- **C.** AWS Config
- **D.** Amazon Route 53 Resolver query logging

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

AWS X-Ray is built for tracing requests through distributed applications and analyzing latency across service calls. Budgets handles spend alerts, Config handles resource compliance, and Route 53 Resolver query logging records DNS queries. The boundary is distributed request tracing.
</details>

## Question #151

A security team wants to continuously evaluate whether EBS volumes are encrypted and whether security groups violate approved rules. They prefer predefined checks that can be customized instead of writing Lambda code. Which AWS service should they use?

- **A.** AWS CloudTrail event history
- **B.** Amazon GuardDuty threat findings
- **C.** AWS Config managed rules
- **D.** Amazon CloudWatch Logs Insights

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

AWS Config managed rules are predefined, customizable rules that evaluate whether resources comply with desired configuration settings. GuardDuty detects threats, CloudTrail records API calls, and Logs Insights queries logs. The requirement is continuous configuration compliance evaluation.
</details>

## Question #152

A central cloud governance account needs to view AWS Config compliance and resource configuration data from many member accounts and Regions. Which feature should be configured?

- **A.** Systems Manager Session Manager
- **B.** CloudWatch composite alarm
- **C.** AWS Budgets report
- **D.** AWS Config aggregator

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

An AWS Config aggregator collects configuration and compliance data from multiple accounts and Regions into an aggregator account. Composite alarms combine alarm states, Budgets handles cost thresholds, and Session Manager provides instance access. The boundary is centralized Config visibility.
</details>

## Question #153

Administrators need shell access to private EC2 instances for troubleshooting, but security policy forbids inbound SSH ports, long-lived SSH keys, and bastion hosts. Which AWS capability should they use?

- **A.** VPC peering
- **B.** Amazon EC2 key pairs with a public bastion
- **C.** AWS Systems Manager Session Manager
- **D.** AWS CloudTrail Lake

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Session Manager provides managed interactive access to instances through Systems Manager without opening inbound ports, maintaining bastions, or managing SSH keys. A bastion violates the stated requirement, and VPC peering or CloudTrail Lake do not provide shell access.
</details>

## Question #154

A fleet of EC2 instances must be scanned for missing operating system security updates and patched according to approved baselines. The team wants a managed AWS operations tool for this. Which service should they choose?

- **A.** AWS Systems Manager Patch Manager
- **B.** AWS Config aggregator
- **C.** Amazon Inspector only
- **D.** AWS Cost Explorer

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Patch Manager automates scanning and installing approved patches on managed nodes and reports patch compliance against baselines. Inspector finds vulnerabilities, but Patch Manager is the operational patching tool. Config aggregators and Cost Explorer solve different problems.
</details>

## Question #155

An operations team repeatedly performs the same remediation steps after a known alarm: stop an instance, create a snapshot, update a tag, and restart it. They want an auditable AWS-managed runbook instead of manual console work. What should they use?

- **A.** Amazon Macie
- **B.** CloudWatch dashboard
- **C.** AWS Cost and Usage Report
- **D.** AWS Systems Manager Automation

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Systems Manager Automation runs predefined or custom runbooks for repeatable operational tasks and remediation workflows. A dashboard only visualizes data, CUR exports billing data, and Macie discovers sensitive S3 data. The boundary is repeatable automated operations.
</details>

## Question #156

A finance team wants an alert when forecasted monthly AWS spend is likely to exceed a fixed dollar amount. They do not need detailed line-item export, only budget tracking and notifications. Which service should they use?

- **A.** AWS Cost and Usage Reports
- **B.** AWS Budgets
- **C.** AWS Compute Optimizer
- **D.** AWS Config

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

AWS Budgets is designed to track cost or usage against budgeted thresholds and send alerts, including forecasted spend alerts. CUR is detailed billing export, Compute Optimizer provides rightsizing recommendations, and Config evaluates resource compliance.
</details>

## Question #157

A product owner wants to investigate which services drove higher spend over the last few months and view forecasted costs through an interactive console. Which tool is the best fit?

- **A.** AWS Systems Manager Patch Manager
- **B.** AWS Budgets only
- **C.** AWS Config managed rules
- **D.** AWS Cost Explorer

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Cost Explorer provides interactive cost and usage analysis, historical trends, and forecasts. Budgets is mainly for thresholds and notifications, Config evaluates resource settings, and Patch Manager handles patching. The boundary is exploratory cost analysis.
</details>

## Question #158

A data engineering team needs the most detailed AWS billing dataset delivered to Amazon S3 so they can query line items with Athena and join the data to internal chargeback tables. Which option is best?

- **A.** CloudWatch metric alarm
- **B.** AWS Budgets notification
- **C.** AWS Cost and Usage Reports
- **D.** AWS Trusted Advisor check

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

AWS Cost and Usage Reports provide detailed billing and usage data that can be delivered to S3 for analysis with services such as Athena. AWS now recommends creating them as CUR 2.0 exports through AWS Data Exports. Budgets alerts on thresholds, CloudWatch alarms watch metrics, and Trusted Advisor provides recommendations rather than the full line-item dataset.
</details>

## Question #159

A company wants recommendations to right-size underutilized EC2 instances and identify more efficient compute configurations based on utilization metrics. Which AWS service should it use?

- **A.** AWS Config
- **B.** AWS Budgets
- **C.** AWS Compute Optimizer
- **D.** Amazon Macie

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

AWS Compute Optimizer analyzes resource configuration and utilization metrics to generate rightsizing and optimization recommendations. Budgets tracks spend thresholds, Config evaluates compliance, and Macie classifies sensitive S3 data. The boundary is resource rightsizing advice.
</details>

## Question #160

An account team wants a broad best-practice review that can flag cost-optimization opportunities, service limit risks, security checks, and fault-tolerance recommendations. Which service should they consult?

- **A.** AWS Systems Manager Patch Manager
- **B.** AWS X-Ray
- **C.** CloudWatch Logs metric filters
- **D.** AWS Trusted Advisor

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Trusted Advisor provides best-practice checks across categories such as cost optimization, security, fault tolerance, performance, and service limits. X-Ray traces requests, metric filters turn logs into metrics, and Patch Manager handles patches. The boundary is broad best-practice recommendations.
</details>

## Question #161

A workload launch may exceed the default limit for a specific AWS resource. The team wants to view the quota, create alarms for usage where supported, and request an increase through AWS. Which service should they use?

- **A.** Amazon CloudFront
- **B.** AWS Budgets
- **C.** AWS Config aggregator
- **D.** Service Quotas

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Service Quotas is the AWS service for viewing and managing quotas and requesting quota increases. Budgets handles spend thresholds, Config aggregators centralize compliance data, and CloudFront is a CDN. The boundary is quota visibility and increase requests.
</details>

## Question #162

An operations center wants notifications about AWS service events and planned changes that affect resources in its own accounts. Which service provides account-specific service health information?

- **A.** AWS Health
- **B.** Amazon CloudWatch Synthetics
- **C.** AWS Cost Explorer
- **D.** AWS Config managed rules

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

AWS Health provides visibility into service events and planned changes that can affect your AWS accounts and resources. Synthetics monitors endpoints, Cost Explorer analyzes spending, and Config evaluates resource configuration. The boundary is account-specific AWS service health.
</details>

## Question #163

A team running Amazon ECS and Amazon EKS wants container-level metrics and logs such as CPU, memory, and task or pod performance inside CloudWatch. Which feature should they enable?

- **A.** AWS Budgets
- **B.** AWS Config managed rules
- **C.** CloudWatch Container Insights
- **D.** CloudTrail Lake

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

CloudWatch Container Insights collects, aggregates, and summarizes metrics and logs from containerized applications and microservices on ECS and EKS. Config, Budgets, and CloudTrail Lake do not provide container performance telemetry. The boundary is container observability.
</details>

## Question #164

Network engineers need metadata about accepted and rejected IP traffic for subnets and network interfaces to troubleshoot connectivity. They do not need full packet payload capture. Which feature should they enable?

- **A.** VPC Flow Logs
- **B.** AWS X-Ray
- **C.** CloudWatch Synthetics
- **D.** AWS Cost and Usage Reports

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

VPC Flow Logs capture metadata about IP traffic to and from VPC resources such as network interfaces, subnets, and VPCs. They do not capture full packet payloads. X-Ray traces applications, Synthetics checks endpoints, and CUR exports billing data.
</details>

## Question #165

A security analyst wants to run SQL-style queries over years of recorded AWS API activity without building a separate log analytics pipeline. Which CloudTrail feature is the best fit?

- **A.** AWS Config aggregator
- **B.** CloudWatch dashboard
- **C.** AWS CloudTrail Lake
- **D.** AWS Compute Optimizer

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

CloudTrail Lake is designed for storing, querying, and analyzing CloudTrail events using SQL-based queries. Dashboards visualize metrics, Config aggregators centralize configuration compliance, and Compute Optimizer gives rightsizing recommendations. The boundary is queryable CloudTrail event history.
</details>

## Question #166

A maintenance task must run every night to invoke a Lambda function that checks for expired temporary files. The team wants a managed schedule rather than a cron process on an EC2 instance. Which service should be used?

- **A.** Amazon GuardDuty
- **B.** AWS Config managed rule
- **C.** AWS Budgets
- **D.** Amazon EventBridge scheduled rule

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

An EventBridge scheduled rule can invoke targets such as Lambda functions on a rate or cron schedule. Scheduled rules are now a legacy feature, and AWS recommends EventBridge Scheduler for new schedules. Config evaluates resource compliance, Budgets tracks spend, and GuardDuty detects threats. The boundary is managed event scheduling.
</details>

## Question #167

An application team wants CloudWatch to automatically analyze common problems for a .NET and SQL Server application and surface detected issues without building every dashboard and alarm manually. Which feature is the best fit?

- **A.** AWS Systems Manager Session Manager
- **B.** AWS Cost Explorer
- **C.** Service Quotas
- **D.** CloudWatch Application Insights

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

CloudWatch Application Insights helps monitor applications and detect common problems by setting up relevant metrics, logs, alarms, and dashboards for supported workloads. Cost Explorer, Service Quotas, and Session Manager address cost analysis, quota management, and instance access. The boundary is application-aware operational monitoring.
</details>

## Question #168

A company wants to rehost 300 on-premises virtual machines to Amazon EC2 with minimal changes. The team needs continuous replication, non-disruptive testing, and a controlled cutover window. Which AWS service is the best fit?

- **A.** AWS Transform MGN (formerly AWS Application Migration Service)
- **B.** AWS DataSync
- **C.** AWS Database Migration Service
- **D.** AWS Transfer Family

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

AWS Transform MGN is built for lift-and-shift server migrations and continuously replicates source servers so they can be launched for testing and cutover on AWS. DataSync moves file or object data, DMS migrates database data, and Transfer Family handles protocol-based file transfers. The boundary is full server rehosting to EC2.
</details>

## Question #169

A migration team is configuring how replicated source servers should use staging resources, encryption, security groups, and replication server settings before cutover. Which AWS Transform MGN (formerly AWS Application Migration Service) setting area controls this?

- **A.** CloudFront cache policy
- **B.** Replication settings and replication template
- **C.** DMS table mapping rules only
- **D.** AWS Budgets cost filter

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

MGN replication settings define how source servers replicate into the AWS account, including replication server configuration, EBS settings, security groups, routing, and tags. DMS table mappings apply to database tasks, and CloudFront or Budgets settings are unrelated. The boundary is MGN replication behavior.
</details>

## Question #170

After initial replication completes, a team needs to launch test instances and later launch cutover instances for each migrated source server. Which AWS Transform MGN (formerly AWS Application Migration Service) configuration is used for those launched EC2 instances?

- **A.** CloudWatch Logs metric filters
- **B.** AWS Config managed rules
- **C.** DataSync task options
- **D.** Launch settings and the EC2 launch template

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

MGN launch settings, including the EC2 launch template, determine how test and cutover instances are launched for each source server. DataSync tasks move data, Config rules evaluate compliance, and metric filters extract log metrics. The boundary is the EC2 instance configuration used during MGN test and cutover.
</details>

## Question #171

A company is moving an Oracle database to Amazon Aurora PostgreSQL. The schema, stored procedures, and data types must be converted before data migration. Which combination is most appropriate?

- **A.** AWS Transfer Family for database replication
- **B.** AWS DataSync for schema conversion and AWS Backup for data migration
- **C.** AWS Application Migration Service for table conversion
- **D.** AWS Schema Conversion Tool for schema conversion and AWS DMS for data migration

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

A heterogeneous database migration requires schema and code conversion before data is migrated. AWS SCT handles schema conversion, while AWS DMS migrates the data and can support ongoing replication. DataSync, MGN, and Transfer Family do not convert relational schemas between database engines.
</details>

## Question #172

Before planning migration waves, an enterprise wants to collect on-premises server configuration, utilization, and dependency data and group discovered servers into applications. Which AWS service helps with this discovery phase?

- **A.** AWS Application Migration Service only
- **B.** AWS Application Discovery Service
- **C.** AWS Transfer Family
- **D.** Amazon CloudFront

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

AWS Application Discovery Service collects usage and configuration data from on-premises servers and databases and integrates with Migration Hub for planning. MGN performs server migration, Transfer Family handles file-transfer protocols, and CloudFront is a CDN. The boundary is migration discovery and planning data.
</details>

## Question #173

A company has partners that already send files through SFTP. It wants to keep the partners’ SFTP clients and land files directly in Amazon S3 without managing SFTP servers. Which service should be used?

- **A.** AWS Transfer Family
- **B.** AWS DataSync
- **C.** AWS Snowball Edge
- **D.** AWS DMS

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

AWS Transfer Family provides fully managed SFTP, FTPS, FTP, and AS2 endpoints backed by AWS storage such as Amazon S3 and EFS. DataSync transfers data between storage locations, Snowball handles offline transfer, and DMS migrates databases. The boundary is managed SFTP-compatible file transfer into AWS storage.
</details>

## Question #174

A workflow must automatically retrieve files from an external partner-owned SFTP server into Amazon S3 and also send processed files back to that remote server. Which AWS Transfer Family feature fits this need?

- **A.** AWS Application Migration Service
- **B.** SFTP server endpoint only
- **C.** AWS Storage Gateway file share
- **D.** SFTP connector

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

AWS Transfer Family SFTP connectors connect to remote SFTP servers and can send files from S3 or retrieve files into S3. A Transfer Family server endpoint accepts client connections into AWS, which is a different direction of integration. Storage Gateway and MGN solve different hybrid problems.
</details>

## Question #175

An on-premises analytics application must keep using an SMB file share, but the company wants the files stored durably as objects in Amazon S3. Which AWS service pattern is the best fit?

- **A.** AWS DataSync one-time transfer
- **B.** Amazon S3 File Gateway
- **C.** AWS Database Migration Service
- **D.** AWS Application Discovery Service

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Amazon S3 File Gateway provides file protocol access for on-premises applications while storing data as objects in S3. DataSync is better for transfer jobs rather than an ongoing file-share interface, and DMS or Application Discovery do not provide file shares.
</details>

## Question #176

A legacy on-premises application needs low-latency block storage locally, but snapshots should be stored in AWS for durability and recovery. Which Storage Gateway type should be considered?

- **A.** AWS Transfer Family
- **B.** Tape Gateway
- **C.** Volume Gateway
- **D.** AWS DMS

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Volume Gateway presents block storage volumes to on-premises applications and stores volume data or snapshots in AWS, depending on mode. Tape Gateway replaces tape libraries, Transfer Family handles file-transfer protocols, and DMS migrates databases. The boundary is hybrid block storage.
</details>

## Question #177

A backup team wants to replace physical tape infrastructure with a virtual tape library that integrates with existing backup software and stores virtual tapes in AWS. Which option is best?

- **A.** AWS Storage Gateway Tape Gateway
- **B.** AWS Snowball Edge
- **C.** AWS DataSync
- **D.** AWS Transfer Family

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Tape Gateway provides a virtual tape library interface for existing backup applications while storing virtual tapes in AWS. Snowball is a transfer device, DataSync moves files or objects, and Transfer Family provides protocol endpoints. The boundary is replacing tape backup infrastructure.
</details>

## Question #178

A small branch office needs encrypted connectivity to a VPC quickly and can use its existing internet connection. Dedicated private circuits are not required. Which option is the best fit?

- **A.** AWS Site-to-Site VPN
- **B.** AWS Direct Connect only
- **C.** AWS Snowball Edge
- **D.** AWS Migration Hub

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

AWS Site-to-Site VPN creates encrypted tunnels between an on-premises network and a VPC over internet connectivity. Direct Connect is for dedicated private circuits, Snowball is for device-based transfer, and Migration Hub tracks migrations. The boundary is encrypted hybrid connectivity without a dedicated circuit.
</details>

## Question #179

A global company has one AWS Direct Connect connection and wants to reach VPCs in multiple Regions through a central construct instead of building separate private virtual interfaces to each VPC. Which feature helps with this design?

- **A.** AWS Transit Gateway Network Manager
- **B.** AWS Direct Connect gateway
- **C.** AWS Storage Gateway
- **D.** Amazon Route 53 health checks

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

A Direct Connect gateway lets you connect a Direct Connect connection to VPCs in multiple Regions through a private virtual interface with virtual private gateways, or a transit virtual interface with transit gateways. Storage Gateway and Route 53 do not extend Direct Connect connectivity, and Network Manager is not the core attachment construct here.
</details>

## Question #180

A storage team is setting up DataSync to read from an on-premises SMB server. They ask what component runs in their environment to access the source storage for the transfer. What should they deploy?

- **A.** AWS DataSync agent
- **B.** AWS Application Migration Service replication server only
- **C.** AWS Transfer Family user
- **D.** CloudFront Function

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

For on-premises storage transfers, DataSync uses an agent deployed in the storage environment to read from or write to the source or destination. MGN replication servers, Transfer Family users, and CloudFront Functions do not provide DataSync access to on-premises SMB storage.
</details>

## Question #181

A team plans to move an entire database server operating system and application stack to EC2 with little change. They are considering AWS DMS because a database is involved. Which service is the better fit for the full server move?

- **A.** AWS Database Migration Service
- **B.** AWS Transform MGN (formerly AWS Application Migration Service)
- **C.** AWS Schema Conversion Tool
- **D.** AWS Cost Explorer

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

AWS Transform MGN rehosts whole source servers to EC2, including the operating system and application stack. AWS DMS migrates database data, not the full server environment, and SCT converts schemas. The boundary is server rehosting rather than database-only migration.
</details>

## Question #182

A hybrid application in a VPC must call services by private on-premises DNS names, and on-premises clients must resolve private hosted zone records in AWS. The team wants managed DNS forwarding rather than custom DNS proxy instances. What should they use?

- **A.** AWS Config aggregator
- **B.** AWS Direct Connect gateway only
- **C.** AWS Transfer Family
- **D.** Route 53 VPC Resolver inbound and outbound endpoints

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Route 53 VPC Resolver inbound and outbound endpoints provide managed DNS forwarding between VPCs and on-premises networks. Direct Connect can provide connectivity but does not by itself implement DNS forwarding. Transfer Family and Config aggregators solve unrelated needs.
</details>

## Question #183

An order-processing system places work messages in Amazon SQS. A Lambda function should poll the queue, receive messages in batches, and delete messages only after successful processing. Which Lambda feature should be configured?

- **A.** Lambda event source mapping for Amazon SQS
- **B.** Lambda function URL
- **C.** API Gateway WebSocket API
- **D.** EventBridge scheduled rule

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

A Lambda event source mapping polls supported queue and stream sources such as SQS and invokes the function with batches of records. With SQS, successful processing lets Lambda delete messages from the queue. Function URLs and API Gateway expose HTTP endpoints, while EventBridge schedules time-based invocations.
</details>

## Question #184

A financial application processes records from a Kinesis data stream. The team wants Lambda to process records from each shard while preserving per-shard ordering. Which integration pattern fits best?

- **A.** EventBridge scheduled rule invoking Lambda
- **B.** API Gateway REST API invoking Lambda
- **C.** Lambda event source mapping for Kinesis Data Streams
- **D.** Lambda function URL behind CloudFront

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Lambda event source mappings support stream sources such as Kinesis and process records by shard, preserving ordering within a shard. API Gateway and function URLs are HTTP entry points, and scheduled rules do not read stream shards. The boundary is stream polling with ordered shard processing.
</details>

## Question #185

A DynamoDB stream contains several event types, but a Lambda consumer should run only for item inserts that match a specific attribute pattern. The team wants to avoid invoking the function for irrelevant records. Which feature should they use?

- **A.** API Gateway request validation
- **B.** A CloudFront cache policy
- **C.** Reserved concurrency only
- **D.** Lambda event filtering on the event source mapping

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Lambda event filtering lets an event source mapping discard records that do not match a filter pattern before invoking the function. Reserved concurrency controls capacity, not event selection. CloudFront and API Gateway features do not filter DynamoDB stream records.
</details>

## Question #186

A Lambda function is invoked asynchronously after image uploads. If processing fails after retries, the team wants a reliable record sent to another service for later remediation. Which feature should be configured?

- **A.** API Gateway usage plan
- **B.** Lambda asynchronous invocation destination or dead-letter handling
- **C.** CloudWatch dashboard only
- **D.** Step Functions Express workflow type

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

For asynchronous Lambda invocations, AWS supports destinations and failure handling so records can be sent to another target after processing succeeds or fails. API Gateway usage plans and dashboards do not retain failed async events, and merely choosing Express workflow does not configure Lambda async failure capture.
</details>

## Question #187

A Lambda function reads from an SQS queue, but the downstream database can safely handle only a limited number of concurrent writers. Which configuration should cap the function concurrency to protect the database?

- **A.** AWS Cost Explorer forecast
- **B.** CloudFront Origin Shield
- **C.** API Gateway WebSocket route selection
- **D.** Reserved concurrency on the Lambda function

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Reserved concurrency sets both a reservation and a maximum concurrency for a Lambda function, which can cap how many instances run at the same time. That protects downstream systems from too many concurrent writes. The other options do not control Lambda concurrency.
</details>

## Question #188

A startup needs a low-cost HTTPS API in front of Lambda functions. It only needs basic REST-style routing, JWT authorization, and CORS support, and does not require advanced REST API features. Which API Gateway type is usually the best fit?

- **A.** AWS AppSync GraphQL API
- **B.** API Gateway REST API
- **C.** API Gateway WebSocket API
- **D.** API Gateway HTTP API

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

HTTP APIs are designed for lower-cost, lower-latency RESTful APIs with a simpler feature set and support for Lambda integrations, JWT authorization, and CORS. REST APIs support more advanced API Gateway features, while WebSocket APIs and AppSync solve different communication models.
</details>

## Question #189

A public API requires API keys, usage plans, request validation, and mature API Gateway REST features. The team accepts the additional feature surface and cost. Which API Gateway type should it choose?

- **A.** API Gateway REST API
- **B.** API Gateway HTTP API
- **C.** API Gateway WebSocket API
- **D.** Lambda function URL only

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

REST APIs provide the mature API Gateway feature set, including capabilities such as API keys, usage plans, request validation, and extensive request/response controls. HTTP APIs are simpler and lower cost but have fewer features. WebSocket APIs are for bidirectional messaging.
</details>

## Question #190

A live collaboration app needs clients to keep persistent connections open so the backend can push updates to users without waiting for a new HTTP request. Which API type is the best fit?

- **A.** CloudWatch Synthetics canary
- **B.** API Gateway REST API
- **C.** API Gateway HTTP API
- **D.** API Gateway WebSocket API

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

API Gateway WebSocket APIs support bidirectional communication over persistent connections, allowing backends to send callback messages to connected clients. REST and HTTP APIs are request/response models, and Synthetics is for monitoring.
</details>

## Question #191

A loan approval workflow can run for several days, must be auditable, and should not rerun non-idempotent payment-related tasks unless explicitly retried. Which Step Functions workflow type is best?

- **A.** EventBridge Pipes
- **B.** Step Functions Express Workflow
- **C.** Lambda asynchronous invocation only
- **D.** Step Functions Standard Workflow

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Standard Workflows are intended for long-running, durable, auditable workflows and provide exactly-once workflow execution unless retries are configured. Express Workflows are for high-volume short-duration workloads and have different execution semantics. Asynchronous Lambda invocation on its own does not track multi-step workflow state. That would need Lambda durable functions, which are not an option here.
</details>

## Question #192

A telemetry platform needs to run a very high volume of short-lived serverless workflows for IoT events. Individual workflow executions finish quickly and the workload is designed to tolerate at-least-once processing. Which Step Functions type is the best fit?

- **A.** Step Functions Standard Workflow
- **B.** Step Functions Express Workflow
- **C.** API Gateway REST API
- **D.** AWS Migration Hub Orchestrator

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Express Workflows are designed for high-event-rate, short-duration workloads and use at-least-once semantics for asynchronous executions. Standard Workflows are better for long-running durable workflows with detailed audit history. The boundary is high-volume short workflow execution.
</details>

## Question #193

A human approval step must pause an order workflow until an external system calls back with a task token. The workflow should continue only after that callback is received. Which AWS service pattern is the best fit?

- **A.** Step Functions callback with task token
- **B.** Lambda reserved concurrency
- **C.** EventBridge scheduled rule
- **D.** API Gateway HTTP API only

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Step Functions supports callback patterns where a task waits for an external callback with a task token before the state machine continues. Lambda concurrency and EventBridge schedules do not provide durable wait-for-callback workflow state. API Gateway might receive the callback, but Step Functions provides the workflow pattern.
</details>

## Question #194

A workflow coordinates several AWS service calls and currently uses Lambda functions only to call downstream AWS APIs and pass results to the next step. The team wants to reduce glue code where possible. Which Step Functions capability should it use?

- **A.** AWS Transfer Family
- **B.** Lambda function URLs
- **C.** CloudFront Functions
- **D.** Step Functions service integrations

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Step Functions service integrations can call supported AWS services directly from workflow states, reducing Lambda glue code for orchestration. Function URLs expose Lambda over HTTP, CloudFront Functions run at the edge, and Transfer Family handles file transfers.
</details>

## Question #195

Several independent services publish business events, and many consumers need to subscribe based on event patterns. New consumers should be added without changing the publishers. Which EventBridge construct is the best fit?

- **A.** EventBridge event bus with rules
- **B.** EventBridge Pipe from one source to one target
- **C.** API Gateway REST API
- **D.** Lambda provisioned concurrency

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

An EventBridge event bus supports event-driven routing where many producers publish events and rules route matching events to multiple targets. EventBridge Pipes are point-to-point integrations from one source to one target. API Gateway and Lambda concurrency do not provide many-to-many event routing.
</details>

## Question #196

An SQS queue should send only high-priority messages to a Step Functions workflow after calling a Lambda function to enrich each message. The team wants a managed point-to-point integration without writing a custom poller. Which feature should they use?

- **A.** CloudWatch dashboard
- **B.** EventBridge event bus only
- **C.** API Gateway WebSocket API
- **D.** Amazon EventBridge Pipes

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

EventBridge Pipes connects one supported source to one target with optional filtering and enrichment. That matches a point-to-point SQS-to-Step-Functions integration with Lambda enrichment. Event buses are better for many-to-many routing, and API Gateway or dashboards do not poll SQS.
</details>

## Question #197

A Lambda function consuming from SQS occasionally processes messages slowly. The team wants Lambda to scale pollers but keep maximum concurrency under control for this queue source. Which area should they configure?

- **A.** API Gateway usage plans only
- **B.** CloudFront response headers policy
- **C.** Lambda SQS event source scaling and function concurrency controls
- **D.** AWS DataSync task options

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Lambda integrates with SQS through an event source mapping and has scaling behavior for SQS pollers; the mapping's maximum concurrency setting caps concurrency for this queue, while reserved concurrency caps the whole function. API Gateway usage plans and CloudFront or DataSync settings do not control SQS-to-Lambda processing scale.
</details>

## Question #198

A Lambda function needs to connect to a private Amazon RDS database in private subnets. The function should not expose the database publicly. Which Lambda configuration is required?

- **A.** Configure the Lambda function for VPC access to the private subnets
- **B.** Use a Lambda function URL for database access
- **C.** Put the database behind CloudFront
- **D.** Use an EventBridge scheduled rule only

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Configuring Lambda for VPC access lets the function connect to private resources such as RDS instances in private subnets. Function URLs expose HTTP access to the function, not private database connectivity. CloudFront and schedules do not provide VPC network attachment.
</details>

## Question #199

A Lambda-based image processor needs several gigabytes of temporary working space during invocation, but the output is stored in S3 after processing. Which Lambda setting should be adjusted?

- **A.** EventBridge event bus archive
- **B.** Reserved concurrency only
- **C.** API Gateway stage cache
- **D.** Ephemeral storage size for `/tmp`

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Lambda lets you configure ephemeral storage for the `/tmp` directory when a function needs more temporary local disk space during invocation. Reserved concurrency controls scale, API Gateway cache affects API responses, and EventBridge archives store events.
</details>

## Question #200

A team wants to define Lambda functions, API Gateway routes, and event sources in a concise infrastructure-as-code format built specifically for serverless applications. Which framework should it use?

- **A.** Amazon Macie
- **B.** AWS Schema Conversion Tool
- **C.** AWS Migration Hub
- **D.** AWS Serverless Application Model (AWS SAM)

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

AWS SAM is an open-source framework and template specification for defining serverless applications such as Lambda functions, APIs, and event source mappings. SCT converts database schemas, Migration Hub tracks migrations, and Macie classifies S3 data.
</details>

## Question #201

A mobile app needs a managed GraphQL API that can integrate with DynamoDB and Lambda and support real-time data updates to clients. Which AWS service is the best fit?

- **A.** API Gateway REST API
- **B.** AWS AppSync
- **C.** AWS Step Functions Standard Workflow
- **D.** Amazon SQS

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

AWS AppSync is a managed GraphQL service that can connect to data sources such as DynamoDB and Lambda and supports real-time application patterns. API Gateway REST APIs are request/response APIs, Step Functions orchestrates workflows, and SQS queues messages.
</details>

## Question #202

A DynamoDB table should trigger processing whenever items change, and the processor must receive the stream records for each item in order. Which integration should be used?

- **A.** DynamoDB Streams with Lambda
- **B.** API Gateway HTTP API with Lambda
- **C.** EventBridge scheduled rule
- **D.** CloudFront Function

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

DynamoDB Streams can capture table item changes and invoke Lambda for stream processing. API Gateway handles HTTP requests, scheduled rules run on time intervals, and CloudFront Functions run at the edge. The boundary is table-change stream processing.
</details>

## Question #203

A Lambda function processes records from Kinesis and should handle several records per invocation to improve efficiency. Which setting area controls batch size and batching window for the stream source?

- **A.** CloudWatch composite alarm rule
- **B.** API Gateway route selection expression
- **C.** Step Functions workflow type
- **D.** Lambda event source mapping settings

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Lambda event source mapping settings control how Lambda reads from stream sources, including batch size and batching behavior. API Gateway routes, Step Functions workflow type, and CloudWatch alarm rules do not control Kinesis record batching into Lambda.
</details>

## Question #204

A Lambda function is invoked asynchronously by an application. The team wants to send successful results to one target and failed events to another target for later analysis. Which feature is most direct?

- **A.** API Gateway usage plan
- **B.** SQS visibility timeout only
- **C.** Lambda destinations for asynchronous invocation
- **D.** CloudFront signed cookies

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Lambda destinations can route the result of asynchronous invocations to different targets on success or failure. SQS visibility timeout applies to queue message processing, and API Gateway or CloudFront settings do not route async Lambda outcomes.
</details>

## Question #205

A business continuity team is documenting disaster recovery requirements. They need to define the maximum acceptable downtime and the maximum acceptable data loss after a disaster. Which pair of objectives captures these requirements?

- **A.** MTU for downtime and TTL for data loss
- **B.** RTO for downtime and RPO for data loss
- **C.** IAM policy and security group
- **D.** CPU utilization and request latency

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Recovery Time Objective defines the maximum acceptable delay before service is restored, while Recovery Point Objective defines the maximum acceptable data loss measured from the last recovery point. Network and security settings do not express disaster recovery targets. The boundary is DR objective definition.
</details>

## Question #206

A customer portal needs core infrastructure and replicated data already present in a recovery Region, but the application fleet can be scaled up during recovery. The company wants better RTO than backup and restore without running the full stack at all times. Which DR strategy fits?

- **A.** Active-active multi-Region
- **B.** Backup and restore only
- **C.** Pilot light
- **D.** Single-AZ standby

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Pilot light keeps the critical core of the workload and replicated data available in the recovery Region, then scales the rest during recovery. Backup and restore is slower, active-active runs full capacity in multiple Regions, and single-AZ standby is not a Regional DR strategy.
</details>

## Question #207

An ecommerce platform needs a recovery Region that already runs a scaled-down but complete copy of the application. During disaster recovery, the team will scale it up to production capacity. Which strategy is this?

- **A.** Warm standby
- **B.** Backup and restore
- **C.** Pilot light with only data replication
- **D.** Single-Region Multi-AZ

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Warm standby runs a functional but reduced-capacity copy of the workload in another Region, allowing faster recovery by scaling up. Pilot light usually keeps only core components ready, and backup and restore requires rebuilding more of the environment. Multi-AZ is intra-Region availability.
</details>

## Question #208

A global application must serve users from multiple Regions at the same time and continue operating if one Region fails, with the lowest practical RTO. The company accepts the highest cost and operational complexity. Which DR strategy fits?

- **A.** Active-active multi-Region
- **B.** Backup and restore
- **C.** Pilot light
- **D.** Single-Region Multi-AZ

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Active-active multi-Region runs the workload in more than one Region simultaneously and offers the lowest recovery time, but with the highest cost and complexity. Backup and restore, pilot light, and single-Region Multi-AZ do not meet simultaneous multi-Region operation.
</details>

## Question #209

A compliance policy requires backups of supported AWS resources to be automatically copied to a second AWS Region. The team wants a managed backup service rather than custom snapshot scripts. Which service capability should they use?

- **A.** AWS DMS change data capture
- **B.** Amazon Route 53 failover routing
- **C.** Amazon CloudFront origin failover
- **D.** AWS Backup cross-Region copy

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

AWS Backup can copy backups to another Region on demand or as part of a scheduled backup plan. Route 53 and CloudFront are traffic-layer features, and DMS CDC is for database migration replication. The boundary is managed backup copy across Regions.
</details>

## Question #210

A security team wants backup copies stored in a separate AWS account in the same organization so accidental deletion or compromise in the source account is less likely to remove all recovery points. Which AWS Backup feature fits?

- **A.** Cross-account backup copy
- **B.** Route 53 ARC zonal shift
- **C.** RDS Multi-AZ deployment
- **D.** CloudWatch composite alarm

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

AWS Backup supports copying backups to another AWS account in the organization, which helps isolate recovery points from the source account. Zonal shift moves traffic away from an AZ, RDS Multi-AZ is database availability, and alarms do not isolate backups.
</details>

## Question #211

A company wants disaster recovery for on-premises servers by continuously replicating them to AWS and launching recovery instances on EC2 during failover. Which AWS service is designed for this?

- **A.** AWS DataSync
- **B.** AWS Backup only
- **C.** AWS Elastic Disaster Recovery
- **D.** AWS Database Migration Service

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

AWS Elastic Disaster Recovery continuously replicates source servers and can launch recovery instances in AWS during a failover. AWS Backup protects supported resources, DataSync transfers files, and DMS migrates database data. The boundary is server-level disaster recovery to EC2.
</details>

## Question #212

A disaster recovery team wants to test recovery of protected servers without disrupting production traffic. They also want to validate launch settings and recovery procedures before an actual event. What should they run?

- **A.** AWS Budgets forecast
- **B.** A production failover without testing
- **C.** CloudFront invalidation
- **D.** AWS Elastic Disaster Recovery drill instances

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Elastic Disaster Recovery supports launching drill instances so teams can test recovery without affecting production. Running an untested production failover is risky, and CloudFront or Budgets features are unrelated to server recovery validation.
</details>

## Question #213

An Application Load Balancer-backed service is experiencing a bad deployment in one Availability Zone. The team wants to temporarily move traffic away from that impaired AZ while keeping the service in the same Region. Which capability should be used?

- **A.** Aurora Global Database failover
- **B.** Route 53 latency routing
- **C.** AWS Backup cross-Region copy
- **D.** Amazon Application Recovery Controller zonal shift

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

ARC zonal shift temporarily moves traffic for supported resources away from an impaired Availability Zone to healthy AZs in the same Region. Route 53 latency routing is DNS-based global routing, backups protect data, and Aurora Global Database is database DR.
</details>

## Question #214

A multi-Region application uses Route 53 records to direct traffic to active and standby cells. Operators need highly reliable manual switches to control which cell receives traffic during recovery. Which ARC capability fits?

- **A.** Routing controls integrated with Route 53 health checks
- **B.** CloudWatch dashboards only
- **C.** AWS Backup vault lock
- **D.** S3 Lifecycle rules

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

ARC routing controls are highly reliable on/off switches that can be integrated with Route 53 health checks to reroute traffic between cells such as Regions or AZs. Dashboards and backup features do not provide recovery traffic controls.
</details>

## Question #215

Before a Region failover, a team wants ongoing checks that compare whether required resources in each recovery cell are ready and similarly configured. Which ARC capability addresses recovery readiness?

- **A.** ARC readiness checks
- **B.** CloudFront real-time logs
- **C.** AWS WAF managed rules
- **D.** AWS Cost Explorer

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

ARC readiness checks audit resource sets and help determine whether application cells are ready for recovery. Logs, WAF, and cost analysis do not evaluate recovery readiness across cells. The boundary is validating failover readiness.
</details>

## Question #216

A team uses Aurora Global Database and wants application write connections to follow the current primary Region after a managed switchover or failover without changing connection strings manually. Which endpoint should they use?

- **A.** A CloudFront distribution endpoint
- **B.** An individual reader endpoint in each secondary Region
- **C.** Aurora Global Database writer endpoint
- **D.** An S3 Multi-Region Access Point alias

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Aurora Global Database provides a writer endpoint that automatically points to the current primary DB cluster after supported switchover or failover operations. Reader endpoints are for reads, and CloudFront or S3 aliases do not route database writes.
</details>

## Question #217

A company stores compliance documents in Amazon S3 and wants new objects copied automatically to a bucket in another Region. The goal is object-level replication, not full application failover. What should it configure?

- **A.** Route 53 ARC routing controls
- **B.** AWS Elastic Disaster Recovery
- **C.** RDS Multi-AZ
- **D.** Amazon S3 Replication

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

S3 Replication automatically copies objects from one bucket to another bucket in the same or different Region. Elastic Disaster Recovery protects servers, RDS Multi-AZ protects databases inside a Region, and ARC controls traffic failover.
</details>

## Question #218

A service behind an Application Load Balancer plans to use ARC zonal shift during an AZ impairment. What must the team consider before shifting traffic away from one AZ?

- **A.** Zonal shift permanently disables the impaired Availability Zone
- **B.** Zonal shift automatically creates new subnets in another Region
- **C.** The remaining AZs must have enough capacity to absorb the shifted traffic
- **D.** AWS Backup must restore all EC2 instances first

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

ARC zonal shift moves traffic away from one AZ to the remaining healthy AZs, so the application must be pre-scaled or able to scale enough to handle the extra load. It does not create subnets, permanently disable AZs, or restore instances from backup.
</details>

## Question #219

A workload is highly available across three Availability Zones in one Region. Leadership asks whether this alone satisfies a requirement to survive complete Region loss. What is the correct assessment?

- **A.** Yes; Route 53 automatically recreates the workload in another Region
- **B.** Yes; using three AZs always protects against Region-wide disasters
- **C.** No; Multi-AZ improves Regional availability but a separate multi-Region DR strategy is needed for Region loss
- **D.** No; Multi-AZ is useful only for storage services

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Multi-AZ architecture improves availability against AZ-level or component failures inside a Region, but it does not by itself provide recovery from a full Region outage. Region-level DR requires a strategy such as backup and restore, pilot light, warm standby, or active-active across Regions.
</details>

## Question #220

A team relies only on DNS failover for disaster recovery. The application stack, data replication, and capacity in the secondary Region are not tested. What is the key problem with this plan?

- **A.** Route 53 failover automatically replicates all databases
- **B.** DNS failover is never useful for DR
- **C.** DNS failover can route traffic, but it does not prove the recovery Region is ready to serve the application
- **D.** AWS WAF must be disabled before failover

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Route 53 failover can direct traffic based on health checks, but recovery also depends on application deployment, data, capacity, and readiness in the target Region. DNS routing alone cannot guarantee application recovery. The boundary is traffic routing versus end-to-end DR readiness.
</details>

## Question #221

After using AWS Elastic Disaster Recovery to launch recovery instances in AWS, a company later wants to return workloads to the original source environment after it is repaired. Which DRS process is involved?

- **A.** CloudFront origin failover
- **B.** S3 replication
- **C.** Failback
- **D.** DynamoDB point-in-time recovery

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Elastic Disaster Recovery failback is the process of restoring workloads from recovery instances back to the original or source environment after a failover. S3 replication, CloudFront failover, and DynamoDB restore do not return recovered servers to the source site.
</details>

## Question #222

A company wants object data in Amazon S3 to be available in another Region for compliance and recovery planning. It also needs a separate backup plan for supported resources such as EBS and RDS. Which statement is most accurate?

- **A.** Use Route 53 failover routing to replicate S3 objects and EBS volumes
- **B.** Use S3 Replication for object replication and AWS Backup for managed backup plans across supported services
- **C.** Use RDS Multi-AZ for all S3 and EBS recovery needs
- **D.** Use ARC zonal shift to copy data between Regions

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

S3 Replication handles object-level replication between buckets, while AWS Backup manages backup plans and copies for supported AWS resources such as EBS and RDS. DNS failover, RDS Multi-AZ, and ARC zonal shift do not replicate object and backup data across services.
</details>

## Question #223

A company is building a landing zone and wants managed preventive and detective controls applied at the OU level for enrolled accounts. Which AWS service is designed for this governance model?

- **A.** Amazon GuardDuty only
- **B.** AWS Compute Optimizer
- **C.** AWS Control Tower controls
- **D.** AWS Cost and Usage Reports

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

AWS Control Tower provides controls for governing accounts and OUs in a landing zone, including preventive, detective, and proactive controls. Compute Optimizer makes rightsizing recommendations, GuardDuty detects threats, and CUR exports billing data. The boundary is landing-zone governance.
</details>

## Question #224

A platform team wants to share a supported resource, such as a subnet or license configuration, with several AWS accounts in an OU without copying the resource into each account. Which service should they use?

- **A.** AWS Resource Access Manager
- **B.** AWS Backup
- **C.** AWS Systems Manager Patch Manager
- **D.** Amazon Macie

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

AWS RAM securely shares supported resources across AWS accounts, OUs, or an organization. It does not duplicate the resource; consuming accounts receive access according to the resource share and their permissions. Backup, Patch Manager, and Macie solve unrelated problems.
</details>

## Question #225

A company uses licensed Microsoft and Oracle software across accounts and wants to track BYOL usage, set license rules, and reduce the risk of overusing entitlements. Which AWS service is the best fit?

- **A.** AWS Config aggregator only
- **B.** AWS Cost Explorer
- **C.** AWS License Manager
- **D.** Amazon Inspector

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

AWS License Manager helps manage software licenses across accounts and Regions, including BYOL tracking and license rule enforcement. Cost Explorer analyzes spend, Config aggregates compliance data, and Inspector scans for vulnerabilities. The boundary is license compliance and usage tracking.
</details>

## Question #226

A team wants a billing discount for a known EC2 workload and also needs a capacity reservation in one specific Availability Zone. Which purchase option can provide both when scoped correctly?

- **A.** AWS Budget
- **B.** Compute Savings Plan
- **C.** Zonal EC2 Reserved Instance
- **D.** Cost Category

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

An EC2 Reserved Instance purchased for a specific Availability Zone can provide a capacity reservation as well as a billing discount. Compute Savings Plans provide flexible discounts but do not reserve specific capacity. Budgets and Cost Categories do not reserve compute capacity.
</details>

## Question #227

A company wants to map AWS charges into internal business units using rules based on linked accounts, tags, services, and Regions. Which billing feature should it configure?

- **A.** AWS CloudTrail Lake
- **B.** AWS Budgets
- **C.** Savings Plans recommendations
- **D.** AWS Cost Categories

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

AWS Cost Categories let organizations define rules that group AWS costs into meaningful business categories such as teams, products, or business units. Budgets alerts on thresholds, Savings Plans reduce eligible usage cost, and CloudTrail Lake queries API events.
</details>

## Question #228

A company bought Savings Plans in its management account and has sharing enabled in consolidated billing. How are the benefits applied across eligible usage?

- **A.** Savings Plans apply only to the exact EC2 instance ID used when purchased
- **B.** Savings Plans reserve EC2 capacity in each Availability Zone
- **C.** Savings Plans apply automatically to eligible usage and can apply across accounts when sharing is enabled
- **D.** Savings Plans require manual attachment to every Lambda function

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Savings Plans apply automatically to eligible usage, and in a consolidated billing family they can apply across accounts when sharing is enabled. They are billing commitments, not capacity reservations, and are not attached to individual functions or instances.
</details>

## Question #229

A platform team wants recommendations for a Savings Plans hourly commitment based on historical usage and existing coverage. Where should they look?

- **A.** AWS License Manager inventory
- **B.** AWS Config managed rules
- **C.** VPC Flow Logs
- **D.** Savings Plans recommendations in AWS Cost Management

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

AWS provides Savings Plans recommendations based on historical usage to help estimate an appropriate commitment and potential savings. Config, Flow Logs, and License Manager do not calculate Savings Plans commitments.
</details>

## Question #230

A central platform team wants to standardize tag keys and allowed values across accounts in AWS Organizations. The goal is tag governance, not cost grouping after charges are generated. Which policy type fits?

- **A.** IAM permissions boundary
- **B.** AWS Cost Category
- **C.** AWS Organizations tag policy
- **D.** CloudWatch dashboard

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Tag policies help standardize tag keys and values across AWS Organizations accounts. Cost Categories group charges for billing analysis but do not enforce or standardize resource tag values. IAM boundaries and dashboards solve different problems.
</details>

## Question #231

A security team says an SCP should grant developers access to Amazon S3 in member accounts. What is the correct response?

- **A.** SCPs replace all IAM policies in member accounts
- **B.** SCPs grant permissions only to root users
- **C.** SCPs do not grant permissions; they set maximum available permissions
- **D.** SCPs are used only for billing alerts

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

SCPs do not grant permissions. They define the maximum permissions available to accounts in an organization, and identities still need IAM permissions or resource policies that allow the action. The other statements misunderstand SCP behavior.
</details>

## Question #232

A large organization frequently creates VPCs in multiple accounts and Regions. It wants centralized planning, allocation, and monitoring of CIDR blocks to avoid overlapping address space. Which AWS feature is the best fit?

- **A.** CloudFront origin groups
- **B.** AWS Cost Categories
- **C.** AWS Backup vault lock
- **D.** Amazon VPC IP Address Manager

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Amazon VPC IPAM helps plan, allocate, track, and monitor IP address space across AWS workloads, accounts, and Regions. Cost Categories, Backup, and CloudFront origin groups do not manage CIDR allocation. The boundary is centralized IP address management.
</details>

## Question #233

A networking team needs to allocate VPC CIDR blocks automatically from preapproved pools that reflect Region and environment boundaries. Which VPC IPAM concept is directly involved?

- **A.** AWS License Manager rules
- **B.** CloudWatch composite alarms
- **C.** Savings Plans commitments
- **D.** IPAM pools and allocations

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

IPAM pools organize contiguous CIDR ranges, and allocations assign CIDRs from pools to resources such as VPCs. The other options do not allocate network address ranges. The boundary is controlled VPC CIDR provisioning.
</details>

## Question #234

A Transit Gateway has production and shared-services VPC attachments. The network team wants production VPCs to reach shared services but not other production VPCs. Which Transit Gateway feature supports this segmentation?

- **A.** AWS Budgets action
- **B.** One security group attached to the transit gateway
- **C.** CloudFront geographic restrictions
- **D.** Separate transit gateway route tables with selective association and propagation

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Transit Gateway route tables can be associated with attachments and selectively receive propagated or static routes, enabling segmentation between groups of VPCs. Security groups do not attach to transit gateways, and CloudFront or Budgets features are unrelated.
</details>

## Question #235

A networking account owns a VPC and wants application accounts to deploy resources into selected subnets, but application teams should not modify the VPC route tables or shared network infrastructure. Which pattern is appropriate?

- **A.** VPC sharing with participant accounts
- **B.** VPC peering from every application account
- **C.** Public subnets in each application account
- **D.** AWS Transfer Family

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

With VPC sharing, the owner account shares subnets with participant accounts, and participants can create supported resources in shared subnets without owning the VPC infrastructure. Peering creates separate VPCs and does not provide shared subnet placement.
</details>

## Question #236

A central networking team must choose between PrivateLink and Transit Gateway. The requirement is that consumers privately access one provider service, not route freely to the provider VPC network. Which option is more appropriate?

- **A.** VPC peering mesh
- **B.** AWS Transit Gateway
- **C.** AWS PrivateLink
- **D.** Route 53 Resolver inbound endpoint only

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

PrivateLink provides private access to a specific service through interface endpoints without exposing broad network connectivity to the provider VPC. Transit Gateway and peering are broader network routing constructs. Resolver endpoints handle DNS forwarding, not service exposure.
</details>

## Question #237

A shared resource is created in one account and shared with an OU using AWS RAM. Which statement about permissions is accurate?

- **A.** The resource is copied into every participant account
- **B.** AWS RAM automatically grants administrator access in every consuming account
- **C.** The consuming account still needs IAM permissions for principals to use the shared resource
- **D.** The sharing account loses ownership of the resource

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

AWS RAM grants access to the shared resource, but permissions that apply to roles and users in the consuming account still govern what principals can do. The resource is not copied and ownership remains with the resource owner.
</details>

## Question #238

A company wants to reduce cost for stable Amazon RDS usage with a one-year or three-year commitment. The team is evaluating reservation-style discounts for database capacity. Which option should it consider?

- **A.** S3 Lifecycle rules
- **B.** Reserved DB instances or eligible Database Savings Plans depending on flexibility needs
- **C.** AWS WAF managed rules
- **D.** Route 53 Resolver rules

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

RDS supports reserved DB instances with one-year or three-year terms. Database Savings Plans have only a one-year term but apply more flexibly across supported database services. S3 Lifecycle, WAF, and Resolver rules solve storage lifecycle, security filtering, and DNS forwarding rather than database cost commitments.
</details>

## Question #239

A multi-account organization wants to share a subnet only with accounts inside the organization and avoid invitation workflows for those accounts. What prerequisite improves this AWS RAM sharing experience?

- **A.** Create a public hosted zone
- **B.** Enable sharing with AWS Organizations in AWS RAM
- **C.** Disable all SCPs
- **D.** Purchase a Compute Savings Plan

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

When sharing with accounts in the same organization, enabling AWS RAM sharing with AWS Organizations lets principals in the organization access shares without invitation workflows. Hosted zones, SCPs, and Savings Plans do not enable organization-integrated RAM sharing.
</details>

## Question #240

A company wants to track public and private IP address utilization trends and identify inefficient address use across its AWS accounts and Regions. Which service capability should it use?

- **A.** CloudTrail event history
- **B.** VPC IPAM tracking and monitoring
- **C.** AWS Budgets alert
- **D.** AWS Transfer Family connector

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

VPC IPAM provides visibility into IP address allocations, utilization, and usage trends across AWS. CloudTrail records API events, Budgets alerts on cost, and Transfer Family handles file transfer. The boundary is IP address usage tracking.
</details>

## Question #241

A data lake contains new CSV and Parquet datasets in S3. The analytics team wants schema metadata discovered automatically and registered so Athena can query the data. What should they use?

- **A.** AWS Glue crawler and Data Catalog
- **B.** Amazon OpenSearch Service
- **C.** AWS Transfer Family
- **D.** Amazon MQ

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

AWS Glue crawlers can discover datasets and populate the AWS Glue Data Catalog with table metadata that Athena can use. OpenSearch is for search and log analytics, Transfer Family handles file transfer, and Amazon MQ is a message broker.
</details>

## Question #242

An application emits clickstream events continuously, and the team wants a managed service to deliver the stream to Amazon S3 with buffering and minimal custom consumer code. Which service should be used?

- **A.** Amazon Data Firehose
- **B.** Amazon Athena
- **C.** AWS Glue Data Catalog only
- **D.** Amazon EFS

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Amazon Data Firehose is a managed service for delivering streaming data to destinations such as Amazon S3, with buffering and delivery management. Athena queries stored data, Glue Catalog stores metadata, and EFS is a file system.
</details>

## Question #243

A big data team needs managed Hadoop and Spark clusters for large-scale ETL jobs and wants control over cluster runtime frameworks. Which AWS service fits best?

- **A.** AWS Quick Sight
- **B.** Amazon Athena only
- **C.** Amazon EMR
- **D.** AWS Cost Categories

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Amazon EMR provides managed big data clusters for frameworks such as Apache Spark and Hadoop. Athena is serverless SQL, Quick Sight is BI visualization, and Cost Categories groups billing data. The boundary is managed distributed processing frameworks.
</details>

## Question #244

A support team needs near-real-time search across application logs, text fields, and operational events, including full-text search and dashboards. Which managed service is the best fit?

- **A.** AWS Backup
- **B.** Amazon S3 Glacier Deep Archive
- **C.** AWS DMS
- **D.** Amazon OpenSearch Service

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Amazon OpenSearch Service is managed OpenSearch for search, log analytics, and real-time application monitoring use cases. Glacier Deep Archive is archival storage, DMS migrates databases, and Backup manages backups. The boundary is search and analytics indexing.
</details>

## Question #245

Business users need managed dashboards and visualizations over AWS and external data sources without operating BI servers. Which service should they use?

- **A.** AWS Quick Sight (formerly Amazon QuickSight)
- **B.** Amazon EMR
- **C.** Amazon MQ
- **D.** Amazon FSx for Lustre

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

AWS Quick Sight is AWS managed business intelligence for dashboards, visualizations, and analysis. EMR runs big data frameworks, MQ is a broker, and FSx for Lustre is a high-performance file system.
</details>

## Question #246

A company wants centralized fine-grained permissions for a data lake so teams can govern table and column access across analytics services. Which service is most appropriate?

- **A.** AWS Application Discovery Service
- **B.** Amazon EC2 Auto Scaling
- **C.** AWS Lake Formation
- **D.** Amazon CloudFront

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

AWS Lake Formation helps build, secure, and manage data lakes, including centralized permissions for data access. Auto Scaling manages compute capacity, Discovery Service gathers migration inventory, and CloudFront delivers content.
</details>

## Question #247

A team needs to catalog data sources so Athena, Glue jobs, and other analytics services can share table definitions. Which component provides this central metadata repository?

- **A.** Amazon VPC IPAM
- **B.** Amazon RDS Proxy
- **C.** AWS Glue Data Catalog
- **D.** AWS License Manager

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

The AWS Glue Data Catalog is a central metadata repository for databases, tables, schemas, and locations used by analytics services such as Athena and Glue. RDS Proxy, IPAM, and License Manager solve unrelated database connection, IP, and license needs.
</details>

## Question #248

An application uses Amazon EFS and must support many parallel clients with bursty throughput demands. The team needs to understand EFS throughput and performance choices before selecting a mode. Which documentation area is most relevant?

- **A.** Route 53 failover routing
- **B.** AWS Cost Categories
- **C.** Amazon EFS performance and throughput modes
- **D.** AWS DMS task settings

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Amazon EFS performance documentation explains throughput and performance behavior for different workload patterns. Cost Categories, Route 53, and DMS address billing grouping, DNS failover, and database migration rather than EFS file system performance.
</details>

## Question #249

A batch-processing workload can checkpoint progress and tolerate interruptions. The team wants to reduce EC2 compute cost significantly. Which capacity option should it consider?

- **A.** Amazon EC2 Spot Instances
- **B.** On-Demand Instances only
- **C.** Zonal Reserved Instances for every job
- **D.** RDS Proxy

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Spot Instances let you use spare EC2 capacity at lower prices and are well suited for fault-tolerant, flexible, or interruptible workloads. On-Demand is simpler but more expensive, zonal RIs reserve capacity for steady usage, and RDS Proxy is unrelated.
</details>

## Question #250

A stateless web application has predictable daily traffic patterns and needs EC2 capacity to scale before the morning peak arrives. Which service capability helps automate this?

- **A.** Amazon Macie discovery
- **B.** AWS Backup cross-account copy
- **C.** EC2 Auto Scaling scheduled or predictive scaling
- **D.** AWS Transfer Family SFTP connector

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

EC2 Auto Scaling can adjust capacity to meet demand, including planned or forecasted demand patterns depending on configuration. Backup, Macie, and Transfer Family do not scale compute fleets.
</details>

## Question #251

A workload uses open-source Apache Kafka clients and needs a managed Kafka-compatible streaming platform. The team does not want to operate brokers itself. Which service should it choose?

- **A.** Amazon SQS FIFO
- **B.** Amazon Managed Streaming for Apache Kafka
- **C.** Amazon EventBridge Pipes
- **D.** Amazon MQ

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Amazon MSK is a managed service for Apache Kafka-compatible streaming, allowing Kafka clients and applications to run without self-managing broker infrastructure. SQS FIFO and EventBridge solve different messaging patterns, and Amazon MQ is for traditional brokers.
</details>

## Question #252

A company has existing enterprise applications that require a managed message broker compatible with ActiveMQ or RabbitMQ protocols. Which AWS service is the best fit?

- **A.** Amazon SQS
- **B.** Amazon MSK
- **C.** Amazon MQ
- **D.** Amazon EventBridge

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Amazon MQ is a managed message broker service for Apache ActiveMQ and RabbitMQ compatibility. MSK is for Kafka, SQS is a managed queue with its own API, and EventBridge is event routing. The boundary is traditional broker protocol compatibility.
</details>

## Question #253

A monitoring platform stores billions of timestamped sensor measurements and frequently queries recent time windows and aggregations. Which purpose-built database is the best fit?

- **A.** Amazon Timestream for InfluxDB
- **B.** Amazon Neptune
- **C.** Amazon DocumentDB
- **D.** Amazon MQ

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Amazon Timestream for InfluxDB is purpose-built for time-series data, including storage and queries over timestamped measurements. Neptune is graph, DocumentDB is document-oriented, and MQ is messaging. The boundary is time-series data and time-window analytics.
</details>

## Question #254

An application needs low-latency repeated reads of session-like data but can rebuild the data from the primary database if the cache is lost. Which service is appropriate?

- **A.** Amazon ElastiCache
- **B.** Amazon RDS Multi-AZ
- **C.** Amazon S3 Glacier Flexible Retrieval
- **D.** AWS Backup

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

ElastiCache is appropriate for ephemeral in-memory cache data that improves latency and reduces load on the primary database. Multi-AZ and Backup protect durable databases, while Glacier is archival storage.
</details>

## Question #255

A team is reviewing a workload against AWS best practices across operational excellence, security, reliability, performance efficiency, cost optimization, and sustainability. Which framework provides this structured review model?

- **A.** AWS Schema Conversion Tool
- **B.** AWS Well-Architected Framework
- **C.** Amazon VPC IPAM
- **D.** AWS Transfer Family

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

The AWS Well-Architected Framework organizes architecture review around pillars including operational excellence, security, reliability, performance efficiency, cost optimization, and sustainability. SCT, IPAM, and Transfer Family solve specific migration, networking, and file-transfer problems.
</details>

## Question #256

A company wants employees to access multiple AWS accounts through a central access portal using their corporate identity provider. The team wants to assign account permissions to groups from one place. Which AWS service is the best fit?

- **A.** Amazon Cognito user pools
- **B.** IAM access keys for every employee
- **C.** AWS IAM Identity Center
- **D.** AWS Secrets Manager

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

IAM Identity Center is designed for centralized workforce access to AWS accounts and applications, including permission assignments for users and groups. IAM access keys are long-term credentials and do not provide a central access portal, while Cognito is for application users.
</details>

## Question #257

A developer says an IAM role should be used by an EC2 instance so the application can call AWS APIs without storing access keys on disk. Which IAM concept supports this design?

- **A.** Temporary credentials from an IAM role
- **B.** Long-term IAM user access keys embedded in the AMI
- **C.** A public S3 bucket policy
- **D.** A CloudFront signed cookie

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

IAM roles provide temporary credentials to trusted AWS services such as EC2, removing the need to store long-term access keys on instances. Embedding access keys in AMIs creates credential leakage risk. Bucket policies and signed cookies do not provide instance credentials.
</details>

## Question #258

An audit team wants evidence that backup plans meet requirements such as encryption, backup frequency, and retention period. Which AWS Backup feature is designed for this compliance reporting?

- **A.** AWS Config aggregator only
- **B.** AWS Backup Audit Manager
- **C.** CloudWatch Contributor Insights
- **D.** AWS Cost Categories

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

AWS Backup Audit Manager audits backup policies against defined controls and can generate reports for backup compliance requirements. Config aggregators centralize configuration data, Contributor Insights analyzes log contributors, and Cost Categories group charges.
</details>

## Question #259

An operations team wants to analyze CloudWatch Logs and identify the top client IP addresses causing the most errors in near real time. Which CloudWatch feature should they use?

- **A.** AWS License Manager
- **B.** CloudWatch dashboard only
- **C.** AWS Backup Audit Manager
- **D.** CloudWatch Contributor Insights

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

CloudWatch Contributor Insights analyzes high-cardinality log data and can identify top contributors such as IP addresses, URLs, or hosts. Dashboards visualize data but do not perform contributor analysis by themselves. Backup Audit Manager and License Manager solve different governance needs.
</details>

## Question #260

A support organization needs persistent cloud-based desktops for remote employees and wants AWS to manage desktop provisioning instead of shipping physical machines. Which service should it use?

- **A.** Amazon WorkSpaces Personal
- **B.** Amazon EC2 Auto Scaling
- **C.** AWS AppSync
- **D.** AWS Batch

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Amazon WorkSpaces provides managed virtual cloud desktops, and WorkSpaces Personal is appropriate for persistent desktops assigned to individual users. Auto Scaling manages EC2 fleets, AppSync is GraphQL, and Batch runs jobs.
</details>

## Question #261

A regulated organization wants a governed multi-account landing zone with account enrollment and standardized controls. Which AWS service provides this landing-zone governance experience?

- **A.** AWS Lambda function URL
- **B.** AWS DataSync
- **C.** Amazon OpenSearch Service
- **D.** AWS Control Tower

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

AWS Control Tower provides a managed landing zone experience with account enrollment and controls for AWS Organizations. DataSync transfers data, OpenSearch supports search analytics, and Lambda function URLs expose functions over HTTPS.
</details>

## Question #262

A finance team wants AWS to alert them when spending behavior looks unusual compared with historical patterns, even if a fixed monthly budget has not yet been exceeded. Which service feature fits?

- **A.** AWS Budgets only
- **B.** AWS Cost Anomaly Detection
- **C.** AWS Cost Categories only
- **D.** Amazon CloudWatch Contributor Insights

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Cost Anomaly Detection is designed to identify anomalous AWS spending patterns and alert subscribed users. Budgets alerts against defined thresholds, Cost Categories group costs, and Contributor Insights analyzes logs.
</details>

## Question #263

A company wants centralized workforce sign-in to AWS accounts, but workload applications running on EC2 still need AWS API permissions without human sign-in. Which combination is correct?

- **A.** CloudFront signed URLs for AWS account access
- **B.** IAM users with long-term keys for both workforce and workloads
- **C.** Cost Categories for workforce access and SCPs for application credentials
- **D.** IAM Identity Center for workforce access and IAM roles for workloads

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

IAM Identity Center centralizes workforce access to AWS accounts and applications, while IAM roles provide temporary credentials for workloads such as EC2 applications. Long-term keys increase risk, and the other options do not provide these identity functions.
</details>

## Question #264

A company uses one AWS account for development and another AWS account for production. Members of the operations team sign in to the development account as IAM users. The team must be able to start, stop, and reboot Amazon EC2 instances in the production account. The company does not want team members to keep a second set of long-term credentials for the production account. What should a solutions architect do to meet these requirements?

- **A.** In the development account, add an IAM role with EC2 permissions that name the production instance ARNs. Attach the role to the team's IAM group.
- **B.** Share the production EC2 instances with the development account by using AWS Resource Access Manager (AWS RAM). Grant the team EC2 permissions in the development account.
- **C.** In the production account, add an IAM role with EC2 permissions and a trust policy for the development account. Allow the team to assume the role.
- **D.** Create IAM users for the team in the production account with EC2 permissions. Store each user's access key in AWS Secrets Manager in the development account.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

A role in the production account holds the EC2 permissions, and its trust policy lets principals from the development account assume it. Team members switch to the role and get temporary credentials, so they keep only their existing sign-in.
- A: A policy in the development account cannot grant access to resources in another account on its own. The production account must trust the caller, which needs a role or a resource policy in the production account.
- B: AWS RAM shares resources such as subnets and transit gateways. It does not share EC2 instances, so the team would still have no access to the production instances.
- D: This creates a second set of long-term credentials for each team member, which the company wants to avoid. Storing the keys in Secrets Manager does not change that they are long-term keys.
</details>

## Question #265

A startup created its AWS account with a shared team email address. The founders use the root user for daily administration, and the root user has an active access key that a deployment script uses. An audit finds that the account does not follow AWS security best practices for the root user. Which combination of steps will meet these requirements? (Select TWO.)

- **A.** Delete the root user access key. Give the deployment script an IAM role with only the permissions that the script needs.
- **B.** Attach an IAM policy to the root user that denies billing actions. Keep the root user for daily work by the founders.
- **C.** Rotate the root user access key every 90 days. Store the new access key in AWS Secrets Manager for the deployment script to read.
- **D.** Turn on MFA for the root user. Keep the root user for daily administration and send an alert to the founders after each root sign-in.
- **E.** Turn on multi-factor authentication (MFA) for the root user. Give each founder individual administrative access through IAM Identity Center.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, E

- A (correct): AWS recommends that the root user have no access keys. A role with least privilege gives the script temporary credentials instead of the most powerful credentials in the account.
- B: IAM policies cannot be attached to the root user, which always has full access to the account. The root user would also stay in daily use.
- C: Rotating the key still leaves a long-term root access key in use. The best practice is to remove root access keys entirely, not to rotate them.
- D: MFA is a good step, but the root user should be kept for the few tasks that need it. Alerts after each sign-in do not stop the risky daily use.
- E (correct): MFA protects the root user, and individual access through IAM Identity Center means nobody needs the root user for daily administration. Together they follow the root user best practices.
</details>

## Question #266

A company manages 25 member accounts through AWS Organizations. The security team must make sure that no user or role in any member account can stop or delete the AWS CloudTrail trails that the security team created. This restriction must also apply to administrators in the member accounts and to accounts that join the organization later. Which solution will meet these requirements with the LEAST operational overhead?

- **A.** Create an IAM policy that denies cloudtrail:StopLogging and cloudtrail:DeleteTrail. Attach the policy to every IAM user and role in each member account.
- **B.** Create an AWS Config rule in each account that detects stopped trails. Add an automatic remediation that turns logging back on for each stopped trail.
- **C.** Attach a service control policy (SCP) to the organization root. Deny cloudtrail:StopLogging and cloudtrail:DeleteTrail in the SCP.
- **D.** Create an Amazon EventBridge rule in each account that matches StopLogging events. Invoke an AWS Lambda function that turns logging back on.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

An SCP sets the maximum permissions for every principal in the member accounts, including administrators. Attached to the root, it also covers accounts that join later, with one policy to maintain.
- A: Administrators in each account could detach or edit the policy, and each new user, role, and account needs the policy added. This is more work and does not stop administrators.
- B: This reacts after a trail has already stopped, so some activity goes unrecorded. It also needs a rule and remediation in every account.
- D: This also reacts after the fact, and someone could still delete a trail. It needs a rule and a function in every account.
</details>

## Question #267

A company has 40 AWS accounts in AWS Organizations. Employees already sign in to all business applications through a third-party identity provider (IdP) that supports SAML 2.0 and SCIM. The company wants employees to use their existing credentials to access the AWS accounts. Access must be assigned by job function and must be removed automatically when an employee leaves. Which solution will meet these requirements with the LEAST operational overhead?

- **A.** Create IAM users for each employee in a central identity account. Let the users assume roles in the other accounts that match their job function.
- **B.** Turn on AWS IAM Identity Center with the IdP as the identity source. Provision users and groups through SCIM and assign permission sets to groups for each account.
- **C.** Turn on AWS IAM Identity Center with its built-in identity store. Create a user for each employee and assign permission sets to groups for each account.
- **D.** Create an IAM SAML identity provider and federated roles in each of the 40 accounts. Map the IdP groups to the roles in each account.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

IAM Identity Center connects to the IdP once for all accounts in the organization. SCIM keeps users and groups in sync, so removing an employee in the IdP removes access, and permission sets map job functions to accounts.
- A: IAM users are separate long-term credentials that employees must manage. They are also not removed when the IdP account is disabled.
- C: The built-in identity store gives employees a second set of credentials. Someone would also have to remove each user when an employee leaves.
- D: Federation in each account works, but the company would maintain a SAML provider and roles in 40 accounts. That is far more work than one central connection.
</details>

## Question #268

A company is building a mobile app that lets users sign in with their Google or Apple accounts. After sign-in, each user uploads photos directly to an Amazon S3 bucket. Each user must be able to write only to an S3 prefix that matches the user's own ID, and the app must not contain any AWS access keys. What should a solutions architect do to meet these requirements?

- **A.** Use an Amazon Cognito identity pool to give users temporary AWS credentials. Use an IAM policy with a policy variable for the identity ID in the S3 prefix.
- **B.** Send each photo to an Amazon API Gateway REST API that writes the object to Amazon S3. Use an API key in the app to identify each user.
- **C.** Use an Amazon Cognito user pool for sign-in and create an IAM user for each new user. Return the IAM user's access key to the app after each sign-in.
- **D.** Use an Amazon Cognito identity pool to give users temporary AWS credentials. Use an IAM policy that grants s3:PutObject on the whole bucket to signed-in users.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

An identity pool exchanges the Google or Apple token for temporary credentials for an IAM role. The policy variable for the Cognito identity ID limits each user to a prefix that matches that user's ID.
- B: An API key identifies the app, not the user, and anyone who extracts it can call the API. The photos also no longer go directly to Amazon S3.
- C: This hands long-term IAM access keys to the app, which the company does not allow, and it would create an IAM user for every app user.
- D: Temporary credentials remove the stored keys, but every signed-in user could write to every other user's prefix.
</details>

## Question #269

An application reads and writes objects in one Amazon S3 bucket from Amazon EC2 instances that an Auto Scaling group launches. The launch template passes an IAM user's access key and secret key to the instances in user data. A security review requires the company to remove long-term credentials from the instances. Which solution will meet these requirements MOST securely?

- **A.** Store the access key and secret key in AWS Secrets Manager. Grant the instances permission to read the secret when they start up.
- **B.** Create an IAM role with access to only that bucket. Attach the role to the instances through an instance profile in the launch template.
- **C.** Create an IAM role with access to only that bucket. Have the application call AWS STS GetSessionToken with the IAM user's keys at startup.
- **D.** Encrypt the access key and secret key with an AWS KMS key before they go into user data. Decrypt the keys in the application at startup.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

An instance profile delivers the role's temporary credentials through the instance metadata service, and the SDK rotates them automatically. No long-term keys exist on the instances, and the role is limited to the one bucket.
- A: The access key is still a long-term credential, now fetched from a different place. It can still leak from the instance and does not expire.
- C: GetSessionToken still starts from the IAM user's long-term keys, which must stay on the instance. The new role is also never used.
- D: Encryption hides the keys in user data, but the application still holds long-term keys after it decrypts them.
</details>

## Question #270

A company lets its developers create IAM roles for the AWS Lambda functions that they deploy. The security team is concerned that a developer could create a role with more permissions than the developer has, such as full access to IAM. The security team must cap the permissions of any role that developers create, without reviewing each role. What should a solutions architect do to meet these requirements?

- **A.** Turn on IAM Access Analyzer to find roles that grant broad access. Delete any role that the analyzer reports after the developer creates it.
- **B.** Create a managed policy that sets the maximum permissions. Set it as the permissions boundary of each developer's own IAM user instead of the new roles.
- **C.** Attach a service control policy (SCP) to the developers' accounts that denies iam:CreateRole. Have the security team create each role on request.
- **D.** Create a managed policy that sets the maximum permissions. Let developers create roles only when that policy is attached as the role's permissions boundary.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

A condition on iam:CreateRole that requires the boundary means every role a developer creates is capped by that policy, whatever permissions the developer attaches to it.
- A: Access Analyzer reports after a role exists, so the broad role can be used before it is found and deleted.
- B: A boundary applies only to the entity that it is attached to. It would cap the developers' own users, but the roles that they create would still be uncapped.
- C: This stops developers from creating roles at all, and the security team would review every request, which the company wants to avoid.
</details>

## Question #271

A company runs Microsoft Active Directory in its on-premises data center and connects to AWS through AWS Direct Connect. The company plans to launch Amazon EC2 Windows instances that must join the existing domain. Employees must sign in with their current domain credentials, and the company does not want to store any directory data in AWS. Which solution will meet these requirements?

- **A.** Deploy AWS Managed Microsoft AD in the VPC. Create a two-way forest trust with the on-premises domain and join the instances to the new domain.
- **B.** Deploy Simple AD in the VPC. Import the on-premises users into Simple AD and join the instances to the Simple AD domain.
- **C.** Deploy AD Connector in two subnets in the VPC. Point AD Connector at the on-premises domain controllers and join the instances to the domain through it.
- **D.** Use an Amazon Cognito user pool as the directory for the instances. Federate the user pool with the on-premises domain through SAML.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

AD Connector is a directory gateway that sends requests to the on-premises domain controllers without caching directory data in AWS. Instances join the existing domain, and employees use their current credentials.
- A: AWS Managed Microsoft AD is a separate directory that stores its own data in AWS. The instances would join the new domain instead of the existing one.
- B: Simple AD is a separate directory, and importing users copies directory data into AWS. Employees would also have separate accounts.
- D: Cognito user pools serve application sign-in. EC2 Windows instances cannot join a Cognito user pool as a domain.
</details>

## Question #272

A company is moving to a multi-account strategy on AWS. It needs a baseline that creates separate accounts for central logging and security auditing, applies preventive and detective controls to every account, and gives teams a standard way to request new accounts. The company has a small cloud team and wants to follow AWS best practices. Which solution will meet these requirements with the LEAST operational overhead?

- **A.** Publish a product in AWS Service Catalog that creates accounts through the AWS Organizations API. Add AWS Config rules to the product for detective controls.
- **B.** Create an organization in AWS Organizations with SCPs for preventive controls. Deploy AWS Config conformance packs in each account for detective controls.
- **C.** Set up an AWS Control Tower landing zone. Turn on the controls that the company needs and use Account Factory to create new accounts.
- **D.** Create an organization in AWS Organizations. Write AWS CloudFormation StackSets for the logging setup, the controls, and account creation, and maintain them in-house.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Control Tower can set up a landing zone with separate accounts for central logging and auditing, applies managed preventive and detective controls, and provides Account Factory for standard account requests. AWS maintains the building blocks.
- A: This gives a way to request accounts, but the team would build and maintain the account creation logic and the shared accounts itself.
- B: This covers the controls, but it does not create the logging and audit accounts or a standard way to request accounts.
- D: StackSets can build all of this, but the small team would design and maintain the whole baseline itself.
</details>

## Question #273

A financial services company stores reports in an Amazon S3 bucket. Applications in a VPC access the bucket through an S3 gateway endpoint. A new compliance rule states that the bucket must reject all requests that do not come through that specific endpoint, including requests from users who have valid IAM permissions. What should a solutions architect do to meet these requirements?

- **A.** Add an endpoint policy to the gateway endpoint that allows access only to the reports bucket. Keep the current bucket policy.
- **B.** Remove the routes to the internet gateway from the VPC's route tables. Keep the gateway endpoint route in each private route table.
- **C.** Add a bucket policy that denies all S3 actions when the aws:SourceIp condition key does not match the CIDR range of the VPC.
- **D.** Add a bucket policy that denies all S3 actions when the aws:SourceVpce condition key does not match the ID of the gateway endpoint.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

A deny statement in the bucket policy applies to every caller, whatever their IAM permissions. Checking aws:SourceVpce rejects any request that does not arrive through the named endpoint.
- A: An endpoint policy controls what traffic through the endpoint can reach. It does nothing to requests that reach the bucket from outside the VPC.
- B: Route changes affect only traffic from this VPC. Users outside the VPC could still reach the bucket over the internet.
- C: Requests through a VPC endpoint carry private addresses that aws:SourceIp does not match, so this policy would block the applications themselves.
</details>

## Question #274

A company runs application servers on Amazon EC2 instances in private subnets in two Availability Zones. The servers must download operating system updates from the internet over IPv4. The servers must not be reachable from the internet, and outbound access must stay available if one Availability Zone fails. Each zone already has a public subnet with a route to an internet gateway. Which solution will meet these requirements?

- **A.** Attach an egress-only internet gateway to the VPC. Route the internet traffic from each private subnet to the egress-only internet gateway.
- **B.** Create a NAT gateway in each private subnet. Route each private subnet's internet traffic to the NAT gateway in the same subnet.
- **C.** Deploy one NAT gateway for each Availability Zone, placed in a public subnet. Point each private subnet's default route at the NAT gateway in its own zone.
- **D.** Create one NAT gateway in a public subnet in one Availability Zone. Route the internet traffic from the private subnets in both zones to that NAT gateway.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

A NAT gateway lets private instances start outbound connections while blocking connections from the internet. One per zone, each with its own route, keeps outbound access working when a zone fails.
- A: An egress-only internet gateway handles outbound IPv6 traffic only. The servers download updates over IPv4.
- B: A zonal NAT gateway needs a public subnet with a route to an internet gateway. In a private subnet it cannot reach the internet.
- D: This works until that zone fails. Then the servers in the other zone also lose their path to the internet.
</details>

## Question #275

An Application Load Balancer (ALB) sends a web application's traffic to Amazon EC2 instances that an Auto Scaling group manages. The IP addresses of the instances and the ALB nodes change often. The instances must accept HTTP traffic on port 8080 only from the ALB, and the rules must not need updates when addresses change. What should a solutions architect do to meet these requirements?

- **A.** Add an inbound rule for port 8080 to the instances' security group with the CIDR ranges of the ALB's subnets as the source.
- **B.** Add an inbound rule for port 8080 to the instances' security group with the ALB's security group as the source.
- **C.** Add an inbound rule for port 8080 to the instances' security group for each current ALB node IP address. Update the rule from an AWS Lambda function.
- **D.** Add an inbound rule for port 8080 to the network ACL of the instances' subnets from the ALB's subnets. Allow return traffic on ephemeral ports.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

A security group rule can reference another security group. Any traffic from resources in the ALB's security group is allowed, whatever their addresses, so the rule never needs updates.
- A: Subnet ranges would also allow any other resource in those subnets, not only the ALB.
- C: This needs constant updates and custom code, and traffic fails between an address change and the next update.
- D: Network ACLs work at the subnet level with address ranges, so they also allow other resources in the ALB's subnets.
</details>

## Question #276

A company's web servers run on Amazon EC2 instances in a public subnet. The security team has found an IP address range that is sending malicious traffic to the servers. The team must block all traffic from that range to every instance in the subnet immediately, while all other internet users keep their access. Which solution will meet these requirements?

- **A.** Remove the security group rule that allows web traffic from 0.0.0.0/0. Add allow rules for the IP ranges that the company's customers use.
- **B.** In the subnet's network ACL, deny inbound traffic from the IP range in a rule numbered higher than the rule that allows web traffic.
- **C.** In the web servers' security group, deny inbound traffic from the IP range. Keep the rule that allows web traffic from 0.0.0.0/0.
- **D.** In the subnet's network ACL, deny inbound traffic from the IP range in a rule numbered lower than the rule that allows web traffic.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Network ACLs support deny rules and evaluate rules in order, starting with the lowest number. A deny rule numbered below the allow rule blocks the range for every instance in the subnet.
- A: This blocks every internet user who is not on the list, which breaks access for other users.
- B: The allow rule matches the traffic first and is applied, so the deny rule with the higher number is never reached.
- C: Security groups support allow rules only, so a deny rule cannot be added.
</details>

## Question #277

A company's web application runs behind an Application Load Balancer (ALB). A penetration test found a SQL injection flaw in how the application handles query strings. The development team needs several weeks to fix the code. The company needs to block SQL injection attempts before they reach the application as soon as possible. Which solution will meet these requirements?

- **A.** Create a web ACL in AWS WAF that limits the number of requests from each IP address. Associate the web ACL with the ALB.
- **B.** Create an AWS WAF web ACL that uses the AWS managed SQL database rule group. Associate the web ACL with the ALB.
- **C.** Subscribe to AWS Shield Advanced for the ALB. Request that the Shield Response Team add rules that block SQL injection.
- **D.** Create an AWS WAF web ACL that uses the AWS managed SQL database rule group. Associate the web ACL with the VPC that contains the ALB.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

The SQL database managed rule group inspects requests for SQL injection patterns. AWS WAF on the ALB blocks matching requests before they reach the application.
- A: A rate-based rule limits how many requests an address sends. A single SQL injection request is still allowed through.
- C: Shield Advanced protects against DDoS attacks. It does not inspect requests for SQL injection on its own.
- D: A web ACL is associated with resources such as an ALB, API Gateway, or CloudFront. It cannot be associated with a VPC.
</details>

## Question #278

A media company runs a public website on Amazon CloudFront with an Application Load Balancer (ALB) origin. Large DDoS attacks hit the site during two product launches, and the scaling during the attacks increased the AWS bill. The company wants 24/7 help from AWS DDoS experts during attacks and protection from scaling charges that DDoS attacks cause. Which solution will meet these requirements?

- **A.** Subscribe to AWS Shield Advanced. Add only the ALB as a protected resource and keep the distribution on AWS Shield Standard.
- **B.** Subscribe to AWS Shield Advanced. Add the CloudFront distribution and the ALB as protected resources.
- **C.** Add AWS WAF rate-based rules to the distribution and the ALB. Use AWS Firewall Manager to apply the rules to all accounts.
- **D.** Rely on AWS Shield Standard, which already protects CloudFront. Add AWS WAF rate-based rules to the distribution.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Shield Advanced adds access to the Shield Response Team (which also requires a Business or Enterprise Support plan) and cost protection for scaling charges caused by DDoS attacks on protected resources. Protecting both the distribution and the ALB covers the whole path.
- A: Cost protection applies only to protected resources, so CloudFront charges from an attack on the distribution would not be covered.
- C: Rate-based rules can slow some attacks, but they add neither expert help nor protection from scaling charges.
- D: Shield Standard gives baseline protection at no cost, but it includes neither the response team nor cost protection.
</details>

## Question #279

A company's login API runs on Amazon API Gateway. The security team sees credential stuffing attacks in which single IP addresses send thousands of login requests in a few minutes. Normal users send fewer than 20 login requests in 5 minutes. The company must automatically block any IP address that goes over a set request rate. Which solution will meet these requirements?

- **A.** Protect the API stage with an AWS WAF web ACL. Add a rate-based rule that is scoped to the login path and blocks IP addresses over the limit.
- **B.** Protect the API stage with an AWS WAF web ACL. Add an IP set rule that blocks the IP addresses that appeared in the previous day's access logs.
- **C.** Turn on Amazon GuardDuty for the account. Configure GuardDuty to block IP addresses that send large numbers of login requests.
- **D.** Configure an API Gateway usage plan with a throttle limit for the login path. Give each user an API key to include in each request.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

A rate-based rule counts requests from each IP address over a time window and blocks addresses that pass the limit, then lets them through again when the rate drops. The scope keeps other paths unaffected.
- B: An IP set built from old logs is static and always behind. New attacking addresses would get through.
- C: GuardDuty reports threats but does not block traffic to API Gateway.
- D: Usage plans throttle by API key. Attackers would not send a valid key for each request, and throttling is not blocking by IP address.
</details>

## Question #280

An application on Amazon EC2 connects to a MySQL database on Amazon RDS. The database password is stored in a configuration file on each instance. A new policy requires the password to change every 30 days without application downtime, and the application must always read the current password at run time. Which solution will meet these requirements with the LEAST operational overhead?

- **A.** Move the password into AWS Secrets Manager with automatic rotation every 30 days. Update the application to read the secret at run time.
- **B.** Store the password in AWS Secrets Manager. Create an Amazon EventBridge schedule that runs a custom AWS Lambda function to change the password every 30 days.
- **C.** Store the password as a SecureString parameter in AWS Systems Manager Parameter Store. Update the application to read the parameter at run time.
- **D.** Turn on automatic rotation for the AWS KMS key that encrypts the DB instance. Update the application to decrypt the password with that key.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Secrets Manager rotates RDS credentials on a schedule with a rotation function that AWS provides, and it updates the database and the secret together. The application always reads the current value.
- B: A custom function and schedule repeat what Secrets Manager rotation already does, and the team would maintain the code.
- C: Parameter Store keeps the value encrypted, but it has no built-in rotation, so someone would still change the password.
- D: Rotating a KMS key changes the key material that encrypts data. It does not change the database password.
</details>

## Question #281

A company's security team suspects that some Amazon EC2 instances are communicating with known cryptocurrency mining servers. The team wants a managed service that analyzes VPC flow logs, DNS logs, and AWS CloudTrail events across all accounts in its organization and reports this kind of activity, without installing agents. The security team must review the findings for all accounts from one account. Which solution will meet these requirements?

- **A.** Turn on Amazon Macie in all accounts with a delegated administrator account. Review the findings in the delegated administrator account.
- **B.** Turn on Amazon Inspector in all accounts with a delegated administrator account. Review the findings in the delegated administrator account.
- **C.** Turn on Amazon GuardDuty in each account as a standalone account. Have each account's team review its own findings.
- **D.** Turn on Amazon GuardDuty in all accounts with a delegated administrator account. Review the findings in the delegated administrator account.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

GuardDuty analyzes flow logs, DNS logs, and CloudTrail events with threat intelligence and reports findings such as communication with mining pools. A delegated administrator sees findings from every account.
- A: Macie discovers sensitive data in Amazon S3. It does not analyze network or account activity for threats.
- B: Amazon Inspector scans workloads for software vulnerabilities and network exposure. It does not detect active communication with malicious servers.
- C: GuardDuty would detect the activity, but the findings would stay in each account instead of in one place for the security team.
</details>

## Question #282

A company stores customer files in hundreds of Amazon S3 buckets across several accounts in its organization. A new privacy regulation requires the company to find which buckets contain personally identifiable information (PII), such as passport and payment card numbers, and to keep finding new PII as the data changes. Which solution will meet these requirements?

- **A.** Turn on Amazon GuardDuty S3 Protection for the organization. Review the findings for buckets that store PII.
- **B.** Turn on Amazon Macie for the organization. Run a one-time sensitive data discovery job on the current buckets.
- **C.** Turn on Amazon Macie for the organization. Turn on automated sensitive data discovery for the S3 buckets.
- **D.** Query each bucket with Amazon Athena by using regular expressions for PII patterns. Run the queries each week from AWS Step Functions.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Macie identifies PII such as passport and payment card numbers with managed data identifiers. Automated discovery keeps sampling the buckets, so new PII is found as data changes.
- A: GuardDuty S3 Protection looks for suspicious access to buckets. It does not classify the data in them.
- B: A one-time job finds the PII that exists today, but it does not keep finding PII as data changes.
- D: This is custom code that needs ongoing tuning, and Athena reads only data in formats that it can query.
</details>

## Question #283

A company needs a private, encrypted connection between its office network and a VPC within the next week. Traffic between the office and AWS is about 50 Mbps during business hours. The office already has a reliable internet connection and a firewall that supports IPsec. The company will review a dedicated connection again if traffic grows. Which solution will meet these requirements MOST cost-effectively?

- **A.** Order a 50 Mbps AWS Direct Connect hosted connection from an AWS Direct Connect Partner. Run a Site-to-Site VPN connection over the hosted connection.
- **B.** Create an AWS Client VPN endpoint in the VPC. Install the Client VPN software on each office computer that needs access to the VPC.
- **C.** Use AWS Site-to-Site VPN between a virtual private gateway on the VPC and the office firewall, which acts as the customer gateway.
- **D.** Order a 1 Gbps AWS Direct Connect dedicated connection. Create a private virtual interface to a virtual private gateway on the VPC.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Site-to-Site VPN uses the existing internet connection and firewall, encrypts traffic with IPsec, and can be set up in hours. It costs far less than Direct Connect for this amount of traffic.
- A: A hosted connection still takes time to provision through a partner and adds port and partner costs that the VPN alone avoids.
- B: Client VPN connects individual devices, not a network, and it charges for each connection. It is a poor fit for an office network.
- D: A dedicated connection takes weeks or longer to deliver and costs much more. Direct Connect alone also does not encrypt traffic.
</details>

## Question #284

A company's data center reaches a VPC over AWS Direct Connect through a private virtual interface. A new regulation requires all traffic between the data center and the VPC to be encrypted in transit. The company wants to keep the consistent network performance that Direct Connect provides. The VPC uses a virtual private gateway. Which solution will meet these requirements?

- **A.** Replace the private virtual interface with AWS Site-to-Site VPN tunnels over the internet to the virtual private gateway after a cutover.
- **B.** Create an AWS Client VPN endpoint for each server in the data center. Route the Client VPN traffic over the private virtual interface.
- **C.** Create a public virtual interface on the Direct Connect connection. Run an AWS Site-to-Site VPN connection over it to the virtual private gateway.
- **D.** Turn on encryption for the private virtual interface in the Direct Connect console. Keep the existing routes to the virtual private gateway.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

An IPsec VPN that runs over Direct Connect encrypts the traffic while it still travels on the dedicated connection, so the company keeps consistent performance.
- A: This encrypts the traffic, but it moves it to the internet, so the company loses the consistent performance of Direct Connect.
- B: Client VPN is for individual users and devices. Running it for every server is impractical and does not fit this design.
- D: A private virtual interface has no encryption setting. Direct Connect traffic is not encrypted by default.
</details>

## Question #285

Amazon EC2 instances in private subnets call the Amazon SQS API. The subnets have no route to the internet, and the company does not want to add a NAT gateway. The application uses the default SQS endpoint name and must work without any code changes. DNS resolution and DNS hostnames are turned on for the VPC. What should a solutions architect do to meet these requirements?

- **A.** Create a gateway VPC endpoint for Amazon SQS. Add the endpoint to the route tables of the private subnets.
- **B.** Create an egress-only internet gateway for the VPC. Route the SQS traffic from the private subnets to the egress-only internet gateway.
- **C.** Create an interface VPC endpoint for Amazon SQS in the private subnets. Turn on private DNS for the endpoint.
- **D.** Create an interface VPC endpoint for Amazon SQS in the private subnets. Change the application to call the endpoint-specific DNS name.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

An interface endpoint gives SQS private addresses in the subnets. With private DNS, the default SQS endpoint name resolves to those addresses, so the code does not change.
- A: Gateway endpoints exist only for Amazon S3 and DynamoDB. SQS needs an interface endpoint.
- B: An egress-only internet gateway carries IPv6 traffic to the internet. The company does not want internet access for these subnets.
- D: This reaches SQS privately, but the application would need a code or configuration change, which the company does not want.
</details>

## Question #286

A software company offers an API to customers that run workloads in their own AWS accounts. In the company's VPC, a Network Load Balancer (NLB) fronts the Amazon EC2 instances that serve the API. Customers want private access without using the internet, and many customer VPCs use CIDR ranges that overlap with the company's VPC. Which solution will meet these requirements?

- **A.** Create a VPC endpoint service that uses the NLB. Let customers create interface VPC endpoints for the service in their own VPCs.
- **B.** Attach the company VPC and each customer VPC to an AWS Transit Gateway. Add routes for the API subnets to the route tables of each VPC.
- **C.** Create a VPC peering connection with each customer VPC. Add routes to the API subnets in the route tables of each peered VPC.
- **D.** Put the NLB behind an Amazon CloudFront distribution with a custom domain. Restrict the distribution to the IP addresses of the customers.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

AWS PrivateLink exposes the service through an interface endpoint in each customer VPC. Traffic stays on the AWS network, and overlapping CIDR ranges do not matter because no routing between the VPCs is needed.
- B: Transit gateway routing also breaks with overlapping CIDR ranges and connects whole networks instead of one service.
- C: VPC peering cannot connect VPCs with overlapping CIDR ranges, and it would open routing between whole networks.
- D: CloudFront serves traffic over the internet, which the customers do not want.
</details>

## Question #287

A company's administrators connect to Linux Amazon EC2 instances in private subnets through a bastion host that allows SSH from the office IP range. The company wants to remove the bastion host, close all inbound ports on the instances, and record every session for audit. The administrators already sign in to AWS through IAM Identity Center. Which solution will meet these requirements MOST securely?

- **A.** Use AWS Systems Manager Session Manager with the SSM Agent and an instance profile. Send the session logs to Amazon S3.
- **B.** Move the bastion host to a private subnet behind a Network Load Balancer. Allow inbound SSH on the instances from the bastion host only.
- **C.** Use EC2 Instance Connect to push temporary SSH keys. Allow inbound SSH on the instances from the office IP range.
- **D.** Use AWS Systems Manager Session Manager with the SSM Agent and an instance profile. Keep inbound SSH open from the office IP range as a fallback.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Session Manager connects through the SSM Agent's outbound connection, so the instances need no inbound ports and no bastion host. IAM controls access, and session activity can be logged to S3.
- B: The bastion host remains, and the instances still accept inbound SSH.
- C: Temporary keys help, but inbound SSH stays open, which the company wants to close.
- D: Session Manager is the right tool, but leaving SSH open keeps an inbound port that the company wants closed.
</details>

## Question #288

A company serves static assets from an Amazon S3 bucket through an Amazon CloudFront distribution. Users have found that they can also download the files from the S3 bucket URL, which bypasses the distribution's geographic restrictions. The objects are encrypted with SSE-KMS. The files must be available only through CloudFront. The distribution already uses the bucket as its origin. Which solution will meet these requirements?

- **A.** Configure an origin access identity (OAI) on the distribution. Change the bucket policy to allow only the OAI to read objects.
- **B.** Configure origin access control (OAC) on the distribution. Allow only the CloudFront service principal for that distribution in the bucket policy and the KMS key policy.
- **C.** Configure origin access control (OAC) on the distribution. Keep the current public bucket policy and add a geographic restriction.
- **D.** Use the S3 static website endpoint as a custom origin. Add a bucket policy that allows only requests with a secret Referer header.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

OAC signs CloudFront's requests to S3 and supports objects encrypted with SSE-KMS. Allowing only the distribution in the bucket and key policies blocks direct access to the bucket.
- A: An OAI does not support objects that are encrypted with SSE-KMS, so CloudFront could not read the files.
- C: The public bucket policy still lets anyone download directly from S3, so the bypass remains.
- D: S3 website endpoints do not serve SSE-KMS encrypted objects, and a Referer header is easy to copy.
</details>

## Question #289

A training company sells video courses. Each course has hundreds of video segment files in Amazon S3 that are delivered through Amazon CloudFront. Only customers who bought a course may watch it. The URLs that the video player requests for each segment must stay the same. Customers watch the courses on the company's website after they sign in. Which solution will meet these requirements?

- **A.** Issue CloudFront signed cookies for the course path after a customer signs in. Require signed requests on the cache behavior for the courses.
- **B.** Issue S3 presigned URLs for each segment file after a customer signs in. Keep the CloudFront distribution in front of the bucket.
- **C.** Add an AWS WAF rule to the distribution that allows only the IP address that each customer used when the customer signed in.
- **D.** Issue CloudFront signed URLs for each segment file after a customer signs in. Require signed requests on the cache behavior for the courses.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Signed cookies grant access to many files under a path without changing their URLs, which suits players that request many segments.
- B: Presigned URLs go to S3 directly instead of through CloudFront, and they also change every segment URL.
- C: IP addresses change and are shared behind networks, so this would block buyers and allow others.
- D: Signed URLs work, but every segment URL would change to include a signature, which the company does not want.
</details>

## Question #290

A company collects application logs from 30 AWS accounts in its organization in AWS Organizations into one Amazon S3 bucket in a central logging account. New accounts join every month. Only principals from accounts in the organization may write to the bucket, and the bucket policy must not need changes when accounts join. Which solution will meet these requirements?

- **A.** Add a bucket policy statement that allows s3:PutObject when the aws:PrincipalOrgID condition key matches the organization ID.
- **B.** Add a bucket policy statement that allows s3:PutObject for all principals. Turn on S3 Object Ownership to take ownership of the uploaded logs.
- **C.** Add a bucket policy statement that allows s3:PutObject for each account ID. Add new account IDs to the statement as accounts join.
- **D.** Create an IAM role in the logging account that can write to the bucket. Add each new account ID to the role's trust policy as accounts join.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

aws:PrincipalOrgID matches any principal from an account in the organization, so new accounts can write without policy changes, and principals outside the organization are refused.
- B: This lets anyone write to the bucket. Object Ownership controls who owns objects, not who can upload them.
- C: Listing account IDs works, but the policy must change every month, which the company wants to avoid.
- D: The trust policy would need an update for every new account.
</details>

## Question #291

A company has many project teams that share one AWS account. Each team must be able to manage only the Amazon EC2 instances that belong to its project. The company creates new projects every week and wants to avoid writing a new IAM policy for each project. All instances and IAM roles already have a Project tag. Which solution will meet these requirements in the MOST operationally efficient way?

- **A.** Create an IAM policy for each project that lists the instance IDs of that project. Attach each policy to the role of the matching team.
- **B.** Create a service control policy (SCP) for each project that denies actions on other projects' instances. Attach the SCPs to the account.
- **C.** Create one IAM policy that allows EC2 actions when the instance's Project tag matches the Project tag of the calling role. Attach it to all team roles.
- **D.** Create a separate VPC for each project and launch the project's instances in it. Grant each team's role EC2 permissions in its own VPC.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Attribute-based access control compares the resource tag with the principal tag in one policy. New projects need only tags, not new policies.
- A: This needs a new policy for each project and an update each time instances change.
- B: A new SCP for each project is still a policy per project, and an account can have only a few SCPs attached.
- D: A new VPC for each project is heavy, and many EC2 permissions cannot be scoped to a VPC.
</details>

## Question #292

A European company must keep all workloads in the eu-west-1 and eu-central-1 Regions for data residency. It uses AWS Organizations with many member accounts. Users must not be able to create resources in any other Region, but global services such as IAM must keep working. The rule must also apply to administrators in the member accounts. What should a solutions architect do to meet these requirements?

- **A.** Attach an SCP that denies actions outside the two Regions by using the aws:RequestedRegion condition key, with an exception for global services.
- **B.** Turn off all other Regions in the account settings of each member account. Turn a Region back on when a team requests it.
- **C.** Attach an IAM policy to each user and role that allows actions only in the two Regions. Add the policy to each new account.
- **D.** Attach an SCP that denies actions outside the two Regions by using the aws:RequestedRegion condition key, with no exception for any service.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

The SCP blocks requests to other Regions in every member account. Global services such as IAM send their requests through us-east-1, so they need an exception to keep working.
- B: Regions that are turned on by default cannot be turned off, so this does not block them.
- C: Administrators in each account could change these policies, so users could still reach other Regions. It is also more work.
- D: Without an exception, calls to global services that are served from us-east-1 would be denied, which breaks IAM.
</details>

## Question #293

A company is building a REST API on Amazon API Gateway with AWS Lambda backends for a customer web app. Customers must sign up and sign in with an email address, and some customers want to use MFA. Only signed-in customers may call the API. The company does not want to build or run its own user database. Which solution will meet these requirements with the LEAST operational overhead?

- **A.** Create an API key for each customer in API Gateway. Require the key on each API method and send the key to each customer after sign-up.
- **B.** Create an Amazon Cognito user pool with optional MFA. Add a Cognito user pool authorizer to the API methods.
- **C.** Store users and hashed passwords in an Amazon DynamoDB table. Add a Lambda authorizer that checks the credentials on each request.
- **D.** Create an Amazon Cognito identity pool that allows unauthenticated identities. Use IAM authorization on the API methods for all callers.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

A user pool handles sign-up, sign-in, and MFA as a managed directory. The user pool authorizer validates tokens on each call, so only signed-in customers reach the API.
- A: API keys identify clients for usage plans. They do not sign users in and are not a secure way to authorize callers.
- C: This builds and runs a user database and authentication code, which the company wants to avoid.
- D: Unauthenticated identities let anyone get credentials, so callers who have not signed in could call the API.
</details>

## Question #294

A company stores millions of small objects in an Amazon S3 bucket that uses SSE-KMS with a customer managed key. AWS KMS request charges have grown sharply as the number of uploads and downloads has increased. The company must keep using the same KMS key for the objects. The bucket receives about 50 million requests each day. Which solution will meet these requirements MOST cost-effectively?

- **A.** Change the bucket's default encryption to SSE-S3 and use the KMS key only for new buckets. Keep the existing objects under the KMS key.
- **B.** Switch the bucket's default encryption to DSSE-KMS, which adds a second layer of encryption. Use the same KMS key for both layers.
- **C.** Turn on S3 Bucket Keys in the bucket's default encryption settings.
- **D.** Request a higher AWS KMS request quota for the account to allow more requests at a lower rate.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

An S3 Bucket Key is a bucket-level key that S3 derives from the KMS key. S3 then calls AWS KMS far less often, which cuts request costs while the same KMS key protects the data.
- A: SSE-S3 removes the KMS charges, but the objects would no longer be protected by the company's KMS key.
- B: DSSE-KMS applies two layers of encryption and makes more KMS requests, so the cost would go up.
- D: A quota increase lets the account make more requests. It does not lower the price of each request.
</details>

## Question #295

A company's PostgreSQL database on Amazon RDS was created without encryption. A new security standard requires all databases to be encrypted at rest with an AWS KMS key. The company can accept a short maintenance window for the change. The application's connection string can be updated during that window. What should a solutions architect do to meet these requirements?

- **A.** Take an RDS snapshot of the DB instance. Copy the snapshot with encryption turned on, and restore a new DB instance from the encrypted copy.
- **B.** Create an RDS read replica of the DB instance with the default encryption settings. Promote the read replica to a standalone DB instance after it catches up.
- **C.** Turn on Amazon EBS encryption by default for the Region. Reboot the DB instance to encrypt its storage volumes.
- **D.** Modify the RDS DB instance to turn on encryption at rest. Apply the change during the next scheduled maintenance window.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Encryption cannot be turned on in place for an existing unencrypted DB instance. Copying a snapshot with encryption and restoring from the copy creates an encrypted DB instance with the same data.
- B: Unless encryption is turned on for the replica, it is unencrypted like its source, so promoting it does not produce an encrypted database.
- C: EBS encryption by default applies to EC2 volumes that are created later. It does not encrypt RDS storage.
- D: RDS does not allow encryption to be added to an existing unencrypted DB instance through a modification.
</details>

## Question #296

A company's developers launch Amazon EC2 instances from many different AMIs and launch templates in one AWS Region. An audit found several unencrypted Amazon EBS volumes. Every new EBS volume and snapshot copy in the Region must be encrypted, even when a developer forgets to ask for encryption. Developers must still be able to create volumes themselves. Which solution will meet these requirements with the LEAST operational overhead?

- **A.** Create an SCP that denies ec2:CreateVolume to all developers. Let a central team create encrypted volumes for developers on request.
- **B.** Create an AWS Config rule that finds unencrypted EBS volumes. Have an AWS Lambda function snapshot, encrypt, and replace each volume that the rule finds.
- **C.** Turn on EBS encryption by default for the Region to ensure that every new volume is encrypted.
- **D.** Add an EBS encryption setting to the block device mappings in every launch template and AMI. Review new templates each week.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Encryption by default is one setting for each Region. After it is on, every new volume and snapshot copy is encrypted, whatever the developer requests.
- A: This blocks developers and adds a manual request process for every volume.
- B: This reacts after unencrypted volumes exist and replaces volumes in place, which is complex and disruptive.
- D: This depends on every template being correct, and the weekly review would miss volumes created in between.
</details>

## Question #297

A company uses a customer managed AWS KMS key to encrypt sensitive data. The security team must manage the key, including its key policy and rotation, but must not be able to encrypt or decrypt data with it. An application role must be able to encrypt and decrypt data but must not be able to change the key. What should a solutions architect do to meet these requirements?

- **A.** In the key policy, give both roles kms:* on the key. Turn on AWS CloudTrail logging to review how each role uses the key.
- **B.** Create one KMS key for the security team to manage. Give the application role a second key that has no key administrators.
- **C.** In the key policy, give the security team's role the key administration actions only. Give the application role only the cryptographic actions that it uses.
- **D.** In the key policy, give the application role the key administration actions and the cryptographic actions. Give the security team read-only access.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Key policies can separate key administrators from key users. Administrators manage the key but have no permission to use it in cryptographic operations, and the application can use it but not change it. Administrators can edit the key policy, so monitor policy changes with CloudTrail.
- A: CloudTrail records use after it happens. Both roles would still be able to do everything with the key.
- B: The security team would not manage the key that protects the data, and a key without administrators is hard to maintain.
- D: The application role could then change the key policy, and the security team could no longer manage the key.
</details>

## Question #298

A payments company must keep its encryption keys in single-tenant hardware security modules (HSMs) that only the company controls. AWS must not have access to the key material. The company's applications use the standard PKCS #11 library. The HSMs must run in the company's own VPC and stay available if one Availability Zone fails. Which solution will meet these requirements?

- **A.** Import the company's own key material into AWS KMS customer managed keys. Delete the local copy of the key material after the import.
- **B.** Create AWS KMS customer managed keys with key material that AWS KMS generates. Restrict the key policies to the application roles.
- **C.** Create an AWS CloudHSM cluster with one HSM in a single Availability Zone. Connect the applications through the PKCS #11 library.
- **D.** Create an AWS CloudHSM cluster with HSMs in two Availability Zones. Connect the applications to the cluster through the PKCS #11 library.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

CloudHSM gives the company dedicated HSMs in its VPC that it fully controls, and it supports the PKCS #11 library. HSMs in two zones keep the cluster available.
- A: Imported key material is still used inside AWS KMS, which is not a single-tenant HSM controlled by the company.
- B: AWS KMS runs on HSMs that AWS operates for many customers. It does not give single-tenant HSMs that only the company controls.
- C: A cluster with one HSM in one zone is a single point of failure, and the HSMs must stay available if a zone fails.
</details>

## Question #299

A company runs several public websites behind Application Load Balancers (ALBs). Its TLS certificates come from a third-party certificate authority, and twice last year a certificate expired because a renewal was missed. The company wants certificates that renew without any action from its staff. The company's domain names are hosted in Amazon Route 53. Which solution will meet these requirements with the LEAST operational overhead?

- **A.** Create a certificate authority in AWS Private CA. Issue the website certificates from it and attach them to the ALB HTTPS listeners.
- **B.** Request public certificates from ACM with email validation. Attach the certificates to the ALB HTTPS listeners.
- **C.** Import the third-party certificates into ACM to provide a single place to manage them. Attach the imported certificates to the ALB HTTPS listeners.
- **D.** Request public certificates from AWS Certificate Manager (ACM) with DNS validation. Attach the certificates to the ALB HTTPS listeners.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

ACM renews public certificates that use DNS validation automatically while the validation record stays in place, and the ALB picks up the renewed certificate.
- A: Browsers do not trust certificates from a private certificate authority, so public visitors would see errors.
- B: Email-validated certificates need someone to approve a renewal email, so staff action is still required.
- C: ACM does not renew imported certificates. Someone would still renew each one with the third-party authority and import it again.
</details>

## Question #300

A company hosts an application in the eu-west-2 Region behind an Application Load Balancer. The company is adding an Amazon CloudFront distribution with the custom domain name www.example.com. A public certificate for the domain was requested from AWS Certificate Manager (ACM) in eu-west-2, but the certificate does not appear when the team edits the distribution. What should a solutions architect do to meet these requirements?

- **A.** Wait for ACM to replicate the eu-west-2 certificate to the other Regions. Choose the certificate in the distribution settings after replication finishes.
- **B.** Request a certificate for the domain from ACM in the Region nearest to most users. Choose that certificate in the distribution settings.
- **C.** Attach the eu-west-2 certificate to the ALB. Configure CloudFront to pass the viewer's TLS connection through to the ALB unchanged.
- **D.** Request a certificate for the domain from ACM in the US East (N. Virginia) Region. Choose that certificate in the distribution settings.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

CloudFront uses ACM certificates only from the US East (N. Virginia) Region. A certificate requested there appears in the distribution settings.
- A: ACM does not replicate certificates between Regions, so the certificate would never appear.
- B: The Region nearest to users does not matter. CloudFront looks for the certificate only in US East (N. Virginia).
- C: CloudFront ends the viewer's TLS connection at the edge. It needs its own certificate for the custom domain.
</details>

## Question #301

A company's security policy requires all access to its Amazon S3 buckets to use encrypted connections. A scan shows that some older clients still upload data to one bucket over HTTP. The company must reject these requests at the bucket itself instead of waiting for every client to be updated. What should a solutions architect do to meet these requirements?

- **A.** Add a bucket policy statement that denies uploads that do not include the x-amz-server-side-encryption request header.
- **B.** Add a bucket policy statement that denies all S3 actions when the aws:SecureTransport condition key is false.
- **C.** Turn on S3 Transfer Acceleration for the bucket and give the older clients the accelerated endpoint name to use.
- **D.** Turn on default encryption for the bucket with SSE-S3. Apply it to the existing objects with S3 Batch Operations.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

aws:SecureTransport is false for requests over plain HTTP. The deny statement rejects those requests, so every client must use HTTPS.
- A: That header requests encryption at rest. It says nothing about whether the connection is encrypted.
- C: Transfer Acceleration speeds up long-distance transfers. It does not reject HTTP requests.
- D: Default encryption protects data at rest. It does not stop clients from sending data over HTTP.
</details>

## Question #302

A brokerage firm must store trade records in Amazon S3 for 7 years in a write once, read many (WORM) format. No user, including the root user of the account, may delete or overwrite a record during that period. Auditors also need proof that an administrator cannot remove the protection. Which solution will meet these requirements?

- **A.** Turn on S3 Object Lock for the bucket. Store the records with a 7-year retention period in compliance mode.
- **B.** Turn on S3 Object Lock for the bucket. Store the records with a 7-year retention period in governance mode.
- **C.** Add an S3 Lifecycle rule that moves the records to S3 Glacier Deep Archive after 1 day and expires them after 7 years.
- **D.** Turn on S3 Versioning and MFA delete for the bucket. Add a bucket policy that denies s3:DeleteObject to all users.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

In compliance mode, no user, including the root user, can delete a locked object version or shorten its retention until the period ends.
- B: Users with the s3:BypassGovernanceRetention permission can remove governance mode protection, so it is not strict WORM.
- C: Lifecycle rules manage storage class and expiration. Records in Deep Archive can still be deleted at any time.
- D: The root user or an administrator could change the bucket policy, so records could still be deleted.
</details>

## Question #303

A company stores design files in an Amazon S3 bucket. Users sometimes overwrite or delete files by mistake. The company must be able to restore any earlier version of a file for 90 days after it changes, and storage costs must not keep growing with old versions. The bucket holds about 40 TB, and files change many times each day. Which combination of steps will meet these requirements? (Select TWO.)

- **A.** Turn on S3 Cross-Region Replication to a second bucket in another Region.
- **B.** Add a lifecycle rule that permanently deletes noncurrent versions 90 days after they become noncurrent.
- **C.** Lock every object for 90 days with S3 Object Lock in compliance mode. Let users read every stored version.
- **D.** Add a lifecycle rule that expires current object versions 90 days after they are created.
- **E.** Turn on S3 Versioning for the bucket.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B, E

- A: Replication copies the data to another Region and doubles storage cost. It does not give a 90-day version history on its own.
- B (correct): Removing noncurrent versions after 90 days keeps the recovery window that the company needs and stops old versions from piling up.
- C: Compliance mode would stop users from deleting files on purpose too, and it does not remove old versions after 90 days.
- D: This would delete the files that users are still working on after 90 days.
- E (correct): Versioning keeps the earlier version of an object when it is overwritten or deleted, so users can restore it.
</details>

## Question #304

A company runs Amazon RDS databases, Amazon EBS volumes, and Amazon DynamoDB tables in us-east-1. For disaster recovery, auditors require daily backups of all three, kept for 35 days, with a copy of each backup in us-west-2. The company wants one place to manage and monitor these backups. Every resource that needs protection carries a Backup tag. Which solution will meet these requirements with the LEAST operational overhead?

- **A.** Create an AWS Backup plan with a daily rule and 35-day retention. Add a copy action to a backup vault in us-west-2 and assign the resources by tag.
- **B.** Use RDS automated backups, Amazon Data Lifecycle Manager policies for the volumes, and DynamoDB point-in-time recovery. Copy each type of backup to us-west-2 with a scheduled script.
- **C.** Create an AWS Backup plan in us-west-2 with 35-day retention that backs up the us-east-1 resources directly each day.
- **D.** Create an AWS Backup plan in us-east-1 with a daily rule and 35-day retention. Turn on S3 Cross-Region Replication for the backup vault.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

AWS Backup covers RDS, EBS, and DynamoDB in one plan, and a copy action sends each backup to a vault in another Region. One console shows the status of every job.
- B: This uses three different tools and a custom script, so there is no single place to manage and monitor the backups.
- C: A backup plan protects resources in its own Region. Copies to another Region are made with a copy action.
- D: A backup vault is not an S3 bucket, so S3 replication settings do not apply to it. The copy action is the cross-Region feature.
</details>

## Question #305

A healthcare company uses AWS Backup to protect its databases. After a ransomware incident at another company, the security team requires that nobody, including administrators and the root user, can delete backups before their retention period ends or shorten that period. The vault holds backups of the production databases from several accounts. Which solution will meet these requirements?

- **A.** Apply AWS Backup Vault Lock in governance mode to the backup vault. Set the minimum retention to match the backup plan.
- **B.** Apply AWS Backup Vault Lock in compliance mode to the backup vault. Set the minimum retention to match the backup plan.
- **C.** Add an access policy to the backup vault that denies backup:DeleteRecoveryPoint to every IAM user and role in the account.
- **D.** Encrypt the backup vault with a customer managed AWS KMS key. Remove the kms:Decrypt permission from all administrators.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

After the grace period, a vault locked in compliance mode cannot be changed or deleted by anyone, including the root user, and recovery points cannot be deleted early.
- A: Users with enough IAM permissions can remove a governance mode lock, so administrators could still delete backups.
- C: An administrator or the root user could change or remove the vault access policy.
- D: Removing decrypt access does not stop anyone from deleting the backups.
</details>

## Question #306

A company encrypts data in Amazon S3 and Amazon EBS with a customer managed AWS KMS key. A compliance standard requires the key material to change at least once a year. Data that was encrypted before a change must stay readable, and applications must not need changes. About 30 applications in the account use the key. Which solution will meet these requirements?

- **A.** Create a new customer managed KMS key each year. Re-encrypt all existing data with the new key and delete the old key.
- **B.** Turn on automatic key rotation for the customer managed KMS key.
- **C.** Turn on S3 Bucket Keys for each bucket, which creates a new bucket-level key from the KMS key each day.
- **D.** Create a new customer managed KMS key each year and point the key alias at it. Schedule the old key for deletion after 30 days.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Automatic rotation creates new key material on a schedule and keeps the older material, so AWS KMS can still decrypt data that was encrypted before. The key ID and alias stay the same.
- A: Re-encrypting all data each year is a large manual job, and any data that is missed becomes unreadable after the old key is deleted.
- C: Bucket Keys reduce KMS requests. They do not rotate the KMS key material and do not cover EBS.
- D: Data encrypted under the old key becomes unreadable when that key is deleted.
</details>

## Question #307

An application encrypts records with AWS KMS before it stores them in an Amazon DynamoDB global table that replicates between us-east-1 and eu-west-1. Applications in each Region must decrypt any record locally, even when us-east-1 is unavailable. The records hold payment data, so the keys must stay in AWS KMS. Which solution will meet these requirements?

- **A.** Create a separate single-Region customer managed KMS key in each Region. Have each application use the key in its own Region.
- **B.** Create a single-Region key in each Region with the same alias name. Use the shared alias to decrypt records from either Region.
- **C.** Create a KMS multi-Region primary key in us-east-1 and a replica key in eu-west-1. Have each application use the key in its own Region.
- **D.** Create a single-Region customer managed KMS key in us-east-1. Have the applications in both Regions call that key in us-east-1 to decrypt records.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Multi-Region keys share the same key ID and key material, so a record encrypted in one Region can be decrypted with the related key in the other Region without a cross-Region call.
- A: Separate keys have different key material, so neither Region could decrypt records that were encrypted in the other Region.
- B: An alias is only a name. Keys with the same alias in two Regions still have different key material.
- D: The eu-west-1 application could not decrypt anything when us-east-1 is unavailable.
</details>

## Question #308

A company has 60 AWS accounts in AWS Organizations. After a data leak from a public bucket, the security team requires that no Amazon S3 bucket or object in any member account can be made public. Member account administrators must not be able to change this protection. The security team has a dedicated IAM role that it uses to manage these settings. Which combination of steps will meet these requirements? (Select TWO.)

- **A.** Turn on S3 Block Public Access at the account level in every member account.
- **B.** Turn on default encryption with SSE-KMS for every bucket in every member account. Use a separate KMS key in each account.
- **C.** Create an AWS Config rule that finds public buckets and notifies the security team of each one.
- **D.** Attach an SCP that denies s3:PutAccountPublicAccessBlock to all principals except a security team role.
- **E.** Turn on S3 Block Public Access for the buckets that hold customer data. Leave the other buckets on their current settings.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, D

- A (correct): The account-level setting overrides bucket policies and ACLs that would grant public access, for every bucket in the account.
- B: Encryption at rest does not stop a bucket or object from being made public.
- C: Config detects public buckets after they become public. It does not prevent it.
- D (correct): The SCP stops member account administrators from turning the account-level setting off.
- E: This leaves other buckets open, and administrators could still change the setting.
</details>

## Question #309

A company's web application lets customers download invoices that are stored as private objects in Amazon S3. The application gives each download link only to the customer who requested it, and the link must stop working after 15 minutes. The bucket must stay private. The application already runs with an IAM role that can read the invoice objects. Which solution will meet these requirements?

- **A.** Make the invoice object public with an object ACL. Remove the ACL after 15 minutes with an AWS Lambda function.
- **B.** Have the application generate an S3 presigned URL that expires after 15 minutes to allow temporary access to the invoice.
- **C.** Add an S3 bucket policy statement that allows s3:GetObject from the customer's IP address for 15 minutes.
- **D.** Have the application copy each requested invoice to a public S3 bucket and delete the copy after 15 minutes.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

A presigned URL grants temporary access to one object by using the application's credentials, and it expires at the set time. The bucket stays private. Anyone who has the URL can use it until it expires, so the application must send it only to that customer.
- A: The object would be public for 15 minutes, which the company does not allow.
- C: Changing the bucket policy for every download is impractical, and IP addresses can be shared by many users.
- D: Anyone who finds the public copy could download it during those 15 minutes.
</details>

## Question #310

A company stores patient records in an Amazon DynamoDB table. Auditors require the company to control the key that encrypts the table, to be able to disable that key, and to see each use of the key in AWS CloudTrail. The table serves a production application and must stay online during the change. Which solution will meet these requirements?

- **A.** Encrypt the table with a customer managed AWS KMS key to provide full control of the key.
- **B.** Keep the default encryption with an AWS owned KMS key and turn on CloudTrail data events for the table.
- **C.** Encrypt the table with the AWS managed KMS key for DynamoDB (aws/dynamodb) and turn on rotation for that key.
- **D.** Encrypt the items in the application with a key that is stored in a Lambda environment variable.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

A customer managed key is created and controlled by the company, can be disabled, and each use of it is logged in CloudTrail.
- B: The company cannot see, manage, or disable an AWS owned key.
- C: The company cannot disable or change an AWS managed key, and AWS already rotates it.
- D: A key in an environment variable is not managed in AWS KMS, so it cannot be disabled centrally and its use is not logged.
</details>

## Question #311

Account A owns an Amazon S3 bucket whose objects are encrypted with SSE-KMS by using a customer managed key in account A. An IAM role in account B must read the objects, which must stay encrypted with that key. The role has an IAM policy that allows s3:GetObject on the bucket and kms:Decrypt on the key, but requests fail with Access Denied. Which combination of steps will meet these requirements? (Select TWO.)

- **A.** Turn off SSE-KMS on the bucket and copy the objects again with SSE-S3 encryption. Update the bucket policy for the account B role.
- **B.** Copy the KMS key into account B and update the role's IAM policy to use the copied key.
- **C.** Add a statement to the key policy in account A that allows the account B role to call kms:Decrypt.
- **D.** Add a statement to the bucket policy in account A that allows the account B role to call s3:GetObject.
- **E.** Create a grant for the key from account B that allows the role to call kms:Decrypt.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C, D

- A: The objects must stay encrypted with the customer managed key, so removing SSE-KMS breaks the requirement.
- B: KMS keys cannot be copied between accounts, and the objects stay encrypted under the original key.
- C (correct): The key owner must also allow the other account. Without a key policy statement, the IAM policy in account B is not enough to use the key.
- D (correct): For cross-account access, the bucket owner must also allow the role. The bucket policy statement grants that permission.
- E: Account B cannot create grants on a key that it does not own unless account A has already allowed it.
</details>

## Question #312

A company runs 40 AWS Lambda functions that read about 200 configuration values, such as feature flags and endpoint URLs, and one third-party API key. The values change a few times a month, and the API key does not need automatic rotation. The API key must be encrypted at rest. The functions read the values when they start. Which solution will meet these requirements MOST cost-effectively?

- **A.** Store the values as standard parameters in AWS Systems Manager Parameter Store, with the API key as a SecureString parameter.
- **B.** Store each configuration value and the API key as a separate secret in AWS Secrets Manager. Cache the values in each function.
- **C.** Store the values and the API key in one Amazon S3 object encrypted with SSE-KMS. Read it on each invocation.
- **D.** Store the values and the API key as advanced parameters in AWS Systems Manager Parameter Store.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Standard parameters have no storage charge, and a SecureString parameter encrypts the API key with AWS KMS. Rotation is not needed, so Secrets Manager adds nothing here.
- B: Secrets Manager charges for each secret each month, so 201 secrets cost far more than parameters.
- C: Reading the object on every invocation adds S3 and KMS request charges that grow with traffic.
- D: Advanced parameters have a monthly charge for each parameter, which standard parameters do not.
</details>

## Question #313

A company has 80 AWS accounts in AWS Organizations. Auditors require a record of API activity in every account and Region, delivered to one Amazon S3 bucket in a log archive account. Member account administrators must not be able to turn off this logging, and new accounts must be covered automatically. Which solution will meet these requirements with the LEAST operational overhead?

- **A.** Turn on AWS Config in every account and Region. Send the configuration history to the central bucket through an aggregator.
- **B.** Create an AWS CloudTrail organization trail for all Regions from the management account. Deliver the logs to the bucket in the log archive account.
- **C.** Create a multi-Region CloudTrail trail in each member account that delivers to the central bucket. Add the trail to each new account during onboarding.
- **D.** Create an Amazon EventBridge rule in each account that forwards all API events to a central event bus for storage.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

An organization trail logs events for every account in the organization, including new accounts. Member accounts can see the trail but cannot change or delete it.
- A: AWS Config records resource configuration changes, not a full record of API activity.
- C: Member administrators could stop their own trails, and every new account needs setup.
- D: This needs rules in every account and custom storage, and administrators could change the rules.
</details>

## Question #314

A company must keep every Amazon S3 bucket in an account set to block public access. When a bucket becomes noncompliant, the setting must be fixed automatically within minutes, and the company needs a history of each bucket's compliance over time. The account has about 400 buckets, and teams create new buckets every week. Which solution will meet these requirements?

- **A.** Create an Amazon EventBridge rule that matches PutBucketPolicy events. Invoke an AWS Lambda function that turns on Block Public Access for the bucket.
- **B.** Use an AWS Config managed rule for S3 public access. Add an automatic remediation with a Systems Manager Automation runbook that blocks public access.
- **C.** Use an AWS Config managed rule for S3 public access settings. Send each noncompliant result to an Amazon SNS topic that alerts the security team.
- **D.** Run Amazon Macie jobs every hour to find public buckets. Have the security team block public access on each bucket that Macie reports.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

AWS Config evaluates each bucket, keeps a compliance timeline, and runs the remediation runbook automatically when a bucket becomes noncompliant.
- A: This can fix some changes, but it keeps no compliance history and misses changes made through other API calls.
- C: Notifications alone do not fix the setting, so the bucket stays noncompliant until someone acts.
- D: Macie finds sensitive data. The fix here depends on people and could take much longer than minutes.
</details>

## Question #315

A payment application runs on Amazon EC2 instances that an Auto Scaling group manages, and an Application Load Balancer (ALB) receives client traffic. A compliance rule requires that traffic be encrypted from clients to the ALB and from the ALB to the instances. The company wants AWS to manage the public certificate that clients see. Which combination of steps will meet these requirements? (Select TWO.)

- **A.** Add a TCP listener on port 443 to the ALB and pass the encrypted traffic through to the instances.
- **B.** Add an HTTPS listener to the ALB with a public certificate from AWS Certificate Manager (ACM).
- **C.** Use a target group with the HTTP protocol on port 443 to reach the instances. Keep the HTTPS listener on the ALB.
- **D.** Use a target group with the HTTPS protocol. Install a certificate on each instance for the ALB connections.
- **E.** Set the target group protocol version to HTTP/2 and keep the HTTP protocol on port 80. Keep the HTTPS listener on the ALB for clients.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B, D

- A: Application Load Balancers support only HTTP and HTTPS listeners. TCP passthrough needs a Network Load Balancer.
- B (correct): The HTTPS listener ends the client's TLS connection with an ACM certificate that AWS renews.
- C: The port number does not encrypt anything. The HTTP protocol sends the traffic in plaintext.
- D (correct): An HTTPS target group makes the ALB open a new TLS connection to each instance, which encrypts the second leg.
- E: HTTP/2 over the HTTP protocol is still unencrypted between the ALB and the instances.
</details>

## Question #316

A company runs workloads on Amazon EC2 instances and stores container images in Amazon ECR. The security team needs continuous scanning for software vulnerabilities and unintended network exposure, with results updated automatically when new vulnerabilities are published. The team does not want to buy and run a separate scanning product. Which solution will meet these requirements?

- **A.** Turn on Amazon Inspector for EC2 scanning and Amazon ECR enhanced scanning.
- **B.** Turn on AWS Security Hub CSPM with the AWS Foundational Security Best Practices standard for the account. Review the failed controls each week.
- **C.** Turn on Amazon ECR basic scanning on push. Run a weekly AWS Systems Manager Patch Manager scan on the instances.
- **D.** Turn on Amazon GuardDuty Runtime Monitoring for the EC2 instances and the container workloads. Review the findings in the GuardDuty console.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Amazon Inspector continuously scans EC2 instances and ECR images for software vulnerabilities, checks EC2 instances for network reachability, and rescans when new vulnerabilities are published.
- B: This standard checks resource configurations against best practices. It does not scan software for vulnerabilities.
- C: Basic scanning runs when an image is pushed, not continuously, and neither tool checks network exposure.
- D: Runtime Monitoring detects threats in running workloads. It does not scan for software vulnerabilities.
</details>

## Question #317

A company runs a MySQL database on Amazon EC2. The operations team spends many hours each month patching the operating system and the database engine and managing backups. The company wants AWS to take on these tasks while it keeps using MySQL. The database is about 500 GB and uses only standard MySQL features. Which solution will meet these requirements?

- **A.** Run the database on Amazon RDS for MySQL instead. Set a maintenance window and an automated backup retention period.
- **B.** Move the database to an EC2 Dedicated Host, where AWS takes over patching of the operating system and the database engine.
- **C.** Migrate the database to Amazon DynamoDB, which removes all patching and backup tasks.
- **D.** Keep the database on EC2 and turn on AWS Systems Manager Patch Manager for the operating system.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

With RDS, AWS patches the operating system and the database engine during the maintenance window and takes automated backups, while the company keeps MySQL.
- B: A Dedicated Host is physical capacity for the company's instances. The company still patches its own software on it.
- C: DynamoDB is not MySQL, so the application would need to be rewritten.
- D: Patch Manager automates OS patching, but the team still patches the database engine and manages backups.
</details>

## Question #318

A company's workloads in private subnets reach the internet through NAT gateways. The security team must allow outbound HTTPS traffic only to an approved list of domain names, such as software update sites, and block all other outbound web traffic. The approved list changes a few times each month and must be updated in one central place. Which solution will meet these requirements?

- **A.** Deploy AWS Network Firewall with a domain list rule group. Route the NAT gateway subnets' internet traffic through the firewall endpoints.
- **B.** Add outbound rules to the workloads' security groups that allow HTTPS only to each approved domain name and no other destination.
- **C.** Put an AWS WAF web ACL on the NAT gateways. Add a rule that allows outbound requests only to the approved domain names.
- **D.** Add outbound deny rules to the private subnets' network ACLs for the IP addresses of every website that is not on the approved list.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Network Firewall domain list rules inspect the server name in HTTPS traffic and allow or deny it by domain. Routing through the firewall endpoints puts all outbound traffic under the rules.
- B: Security group rules use IP addresses, prefix lists, or security groups. They cannot match domain names.
- C: AWS WAF protects resources such as load balancers and APIs from incoming requests. It cannot be associated with a NAT gateway.
- D: The list of websites that are not approved is endless and keeps changing, so this cannot be maintained.
</details>

## Question #319

A company has 50 accounts in AWS Organizations, and teams create new Application Load Balancers (ALBs) every week. The security team must make sure that a standard AWS WAF web ACL protects every ALB in every account, including new ALBs and new accounts. The security team wants to manage this from one central account. Which solution will meet these requirements in the MOST operationally efficient way?

- **A.** Create one web ACL in the security account and share it with every account through AWS Resource Access Manager (AWS RAM).
- **B.** Use AWS Firewall Manager with an AWS WAF policy that applies the web ACL to all ALBs in the organization.
- **C.** Create an AWS Config rule that finds ALBs without the web ACL. Notify the team that owns each ALB that the rule finds.
- **D.** Deploy the web ACL to each account with AWS CloudFormation StackSets. Have each team associate it with every new ALB that it creates.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Firewall Manager applies the web ACL across accounts and automatically adds new ALBs and new accounts that are in the policy scope.
- A: Web ACLs cannot be shared through AWS RAM, so the other accounts could not use it.
- C: This finds gaps after they appear and still relies on teams to fix them.
- D: This depends on each team remembering to associate the web ACL with each new ALB.
</details>

## Question #320

A company runs three microservices as Amazon ECS tasks on AWS Fargate. One service writes to an Amazon SQS queue, one reads from an Amazon DynamoDB table, and one reads from an Amazon S3 bucket. Each service must have only the permissions that it needs. Each service has its own task definition, and none of the services may use long-term credentials. Which solution will meet these requirements?

- **A.** Create an IAM user for each service with only its permissions. Pass the user's access keys to the containers as environment variables.
- **B.** Create a separate IAM role for each service with only its permissions. Set each role as the task execution role in that service's task definition.
- **C.** Create a separate IAM role for each service with only its permissions. Set each role as the task role in that service's task definition.
- **D.** Create one IAM role with the permissions of all three services. Set the role as the task role in all three task definitions.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

A task role gives the containers in a task temporary credentials for that role. A role for each service keeps each one to least privilege.
- A: Access keys are long-term credentials that can leak from environment variables, and roles make them unnecessary.
- B: The task execution role is used by ECS to pull images and send logs. The application code does not get its permissions.
- D: Every service would get the permissions of all three, which breaks least privilege.
</details>

## Question #321

A company runs an Amazon RDS for PostgreSQL DB instance in us-east-1. A disaster recovery policy requires point-in-time restore of the database in us-west-2 if us-east-1 becomes unavailable. The company does not need a running database in us-west-2. The database holds 2 TB of data that changes constantly during business hours. Which solution will meet these requirements?

- **A.** Take a manual snapshot each day and copy it to us-west-2 with an AWS Lambda function to provide a recovery point.
- **B.** Create a cross-Region read replica in us-west-2. Promote the read replica if us-east-1 becomes unavailable.
- **C.** Convert the DB instance to Multi-AZ, with a standby in another Availability Zone.
- **D.** Turn on cross-Region automated backups replication to us-west-2 for the DB instance.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Replicated automated backups copy snapshots and transaction logs to the other Region, which supports point-in-time restore there without a running database.
- A: Daily snapshots restore only to the time of each snapshot, not to any point in time.
- B: A read replica is a running database, which the company does not need, and promotion does not restore to a chosen point in time.
- C: The standby is in the same Region, so it does not help if us-east-1 becomes unavailable.
</details>

## Question #322

A company is designing a VPC for a three-tier web application in two Availability Zones. Only the load balancer may be reachable from the internet. The application servers must reach the internet for updates, and the database must accept connections only from the application servers. Each tier must run in both Availability Zones. Which combination of steps will meet these requirements? (Select THREE.)

- **A.** Place the database in private subnets with a security group that allows the database port only from the application servers' security group.
- **B.** Place an internet-facing Application Load Balancer in public subnets in both Availability Zones.
- **C.** Place the application servers in public subnets with public IP addresses and security groups that allow traffic only from the load balancer.
- **D.** Place the application servers in private subnets. Route their internet traffic through NAT gateways in the public subnets.
- **E.** Place the database in public subnets with a network ACL that allows the database port from the whole VPC CIDR range.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, B, D

- A (correct): The security group reference allows only the application servers to reach the database, which has no internet route.
- B (correct): The load balancer is the only internet-facing component and spreads traffic across both zones.
- C: Servers with public IP addresses in public subnets are reachable from the internet if a rule is ever loosened, which breaks the design.
- D (correct): Private subnets keep the servers unreachable from the internet, and NAT gateways let them start outbound connections for updates.
- E: A database in a public subnet is exposed, and the network ACL would allow every resource in the VPC.
</details>

## Question #323

A company plans to store regulated files on a new Amazon EFS file system that Linux instances will mount. The data must be encrypted at rest with a customer managed AWS KMS key and encrypted in transit between the instances and the file system. Several hundred instances in three Availability Zones will mount the file system. Which combination of steps will meet these requirements? (Select TWO.)

- **A.** Create the EFS file system without encryption. Turn on encryption at rest later from the console.
- **B.** Turn on S3 Bucket Keys for the EFS file system to reduce AWS KMS request costs.
- **C.** Mount the EFS file system with the standard NFS client and turn on IPsec on each instance's network adapter.
- **D.** Create the EFS file system with encryption at rest turned on, and choose the customer managed key.
- **E.** Mount the file system with the Amazon EFS mount helper and the tls mount option on each instance.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D, E

- A: Encryption at rest cannot be turned on for an existing unencrypted file system.
- B: S3 Bucket Keys are an Amazon S3 feature and do not apply to Amazon EFS.
- C: This is not how EFS encrypts traffic in transit. The mount helper handles TLS for each mount.
- D (correct): Encryption at rest is chosen when an EFS file system is created, and it can use a customer managed key.
- E (correct): The mount helper with the tls option encrypts NFS traffic between the instance and the file system.
</details>

## Question #324

An online retailer has a web tier and a fulfillment tier that both run on Amazon EC2. During flash sales, the web tier sends orders straight to the fulfillment tier faster than the fulfillment tier can process them, and some orders are lost. No order may be lost during a spike, and the fulfillment tier must grow and shrink with the amount of pending work. Which solution will meet these requirements with the LEAST operational overhead?

- **A.** Send orders to an Amazon SQS queue. Run the fulfillment tier in an Auto Scaling group that scales on the queue backlog for each instance.
- **B.** Send orders to an Amazon SNS topic. Subscribe each fulfillment instance to the topic through an HTTP endpoint.
- **C.** Send orders to an Amazon SQS queue. Run a fixed fleet of fulfillment instances that is sized for the largest flash sale on record.
- **D.** Place an Application Load Balancer before the fulfillment tier. Scale the fulfillment instances on their average CPU utilization.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

The queue stores every order durably until a worker deletes it, so a spike builds a backlog instead of losing orders. Scaling on the backlog for each instance adds workers as pending work grows and removes them as it shrinks.
- B: SNS pushes each message to endpoints and does not hold a backlog for busy subscribers. Overloaded instances would still miss orders.
- C: The queue prevents lost orders, but a fixed fleet does not grow or shrink with the pending work and sits idle between sales.
- D: A load balancer spreads requests but does not buffer them. When every instance is busy, requests still fail during the spike.
</details>

## Question #325

When a customer uploads a document, a company's application must notify three separate services: one that scans for malware, one that extracts text, and one that updates a search index. Each service must receive every upload event and process it at its own pace. Events must be kept for retry if a service is offline for several hours. Which solution will meet these requirements?

- **A.** Publish each event to an Amazon SNS topic. Subscribe one Amazon SQS queue for each service to the topic.
- **B.** Write each event to an Amazon DynamoDB table. Have each service scan the table every minute to find new events.
- **C.** Publish each event to one Amazon SQS standard queue. Have all three services poll that same queue for new events.
- **D.** Publish each event to an Amazon SNS topic. Subscribe the HTTPS endpoint of each service to the topic directly.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

This is the fanout pattern. SNS copies each event to every subscribed queue, and each queue holds the events until its own service processes them, even after hours offline.
- B: Scanning a table every minute is slow and costly, and each service would have to track what it has already processed.
- C: Consumers of one queue compete for messages, so each event would reach only one of the three services.
- D: SNS retries HTTPS deliveries for a limited time only. A service that is offline for hours would miss events.
</details>

## Question #326

A bank's application sends account transactions to a queue for processing. Transactions for the same account must be processed in the exact order in which they were sent, and each one must be processed only once. Transactions for different accounts can be processed in parallel to keep throughput high. The bank has about 50,000 active accounts. Which solution will meet these requirements?

- **A.** Use an Amazon SQS standard queue. Add a sequence number to each message and sort the messages in the consumer.
- **B.** Use an Amazon SQS FIFO queue, with the account number as the message group ID of each message.
- **C.** Use an Amazon SQS FIFO queue, with the same message group ID on every message in the queue.
- **D.** Use an Amazon SNS standard topic with one Amazon SQS standard queue subscribed for each account.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

FIFO queues keep order within each message group and do not introduce duplicate messages. One group for each account keeps that account in order while different accounts are processed in parallel.
- A: Standard queues can deliver a message more than once and out of order, so sorting in the consumer cannot guarantee single processing.
- C: One message group for everything forces all transactions through in a single sequence, which removes the parallelism.
- D: Standard topics and queues do not guarantee order, and a queue for every account does not scale.
</details>

## Question #327

A video service uses an Amazon SQS standard queue to send transcoding jobs to workers on Amazon EC2. Each job takes 4 to 6 minutes to finish, and the queue still uses its default settings. The team notices that many videos are transcoded two or three times, although each job is sent to the queue only once. What is the MOST likely cause of this issue?

- **A.** The SQS queue has no dead-letter queue, so the failed messages return to the queue again and again.
- **B.** The SQS visibility timeout is shorter than the processing time, so messages become visible again before the workers delete them.
- **C.** The SQS message retention period is too short, so the queue removes messages before the workers finish processing them.
- **D.** The SQS queue uses short polling, so each receive request returns the same message to several workers at the same time.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

The default visibility timeout is 30 seconds. A job that takes minutes becomes visible again while it is still running, so another worker picks it up and processes it again.
- A: A dead-letter queue catches messages that fail repeatedly. These jobs do not fail; they are picked up again while they run.
- C: The default retention period is 4 days. Removing messages early would cause lost jobs, not repeated ones.
- D: Short polling can return empty responses, but a received message is hidden from other consumers for the visibility timeout.
</details>

## Question #328

An order service reads messages from an Amazon SQS queue. A few malformed messages fail every time, return to the queue, and keep workers busy with them for hours. The team must move these messages aside after a few failed attempts and be alerted when that happens. The messages must not be lost. Which combination of steps will meet these requirements? (Select TWO.)

- **A.** Create an Amazon CloudWatch alarm on the number of visible messages in the dead-letter queue.
- **B.** Change the workers to delete any message that fails on its first processing attempt.
- **C.** Lower the message retention period of the queue to 1 hour to clear the bad messages.
- **D.** Increase the visibility timeout of the queue to 12 hours, the maximum value.
- **E.** Configure a dead-letter queue with a redrive policy that sets maxReceiveCount to 3.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, E

- A (correct): An alarm on the dead-letter queue depth tells the team when a message has been moved aside.
- B: Deleting failed messages loses them, and messages that failed for a temporary reason would also be lost.
- C: Messages would expire after an hour and be lost, which the company does not allow.
- D: A longer timeout only spaces out the retries. The messages still come back and are never moved aside.
- E (correct): After three failed receives, SQS moves the message to the dead-letter queue, where it waits for review instead of blocking workers.
</details>

## Question #329

A lender's loan approval process has six steps that run as AWS Lambda functions. Some steps must retry on errors with backoff, two credit checks can run at the same time, and a loan officer must approve large loans before the final step, which can take days. Today the functions call each other directly, and failures are hard to trace. Which solution will meet these requirements in the MOST operationally efficient way?

- **A.** Model the process as an AWS Step Functions state machine. Use Retry fields, a Parallel state, and a task token to wait for the approval.
- **B.** Have one coordinating Lambda function call the six steps in order. Store the progress in an Amazon DynamoDB table between calls.
- **C.** Model the process as an AWS Step Functions Express Workflow. Use Retry fields, a Parallel state, and a task token for the approval.
- **D.** Chain the functions through Amazon SQS queues. Add retry logic and approval checks to the code of each function.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Step Functions provides retries with backoff, parallel branches, and a callback with a task token that can wait for days. Each run is visible step by step, which makes failures easy to trace.
- B: A standard Lambda invocation times out after 30 minutes at most, so this function cannot wait days for an approval, and the team would build its own state tracking.
- C: Express Workflows run for at most 5 minutes and do not support the callback pattern with a task token, so they cannot wait days for an approval.
- D: Queues decouple the steps, but every function would carry its own retry and approval code, and there is no single view of a loan's progress.
</details>

## Question #330

A retail company is splitting a monolith into microservices. When an order's status changes, several services must react, and new services will subscribe often. Each service needs only some events, such as orders over a certain amount or orders from one country. The service that publishes the events must not change when subscribers are added. Which solution will meet these requirements with the LEAST operational overhead?

- **A.** Publish order events to an Amazon SNS topic. Have each subscribing service filter the events in its own code after delivery.
- **B.** Publish order events to an Amazon EventBridge event bus. Create a rule with an event pattern for each subscribing service.
- **C.** Publish order events to an Amazon EventBridge event bus. Create one rule that sends every event to all of the subscribing services.
- **D.** Publish order events to one Amazon SQS queue. Have each new service read from the queue and discard the events that it does not need.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

EventBridge rules match events by content and route them to each target. New services add their own rules, and the publisher never changes.
- A: Fanout through SNS works, but filtering in each service's code means every service receives and pays for events that it throws away.
- C: Each service would receive every event instead of only the events that it needs, and the shared rule would need a new target for every new service.
- D: Consumers of one queue compete for messages, so each event would reach only one service.
</details>

## Question #331

A startup is building a mobile backend with a few dozen REST endpoints. Traffic is very low at night and can grow 50 times during marketing campaigns. The team has no operations staff and must not manage servers or capacity. The backend must limit the request rate of each client app. Which solution will meet these requirements?

- **A.** Run the endpoints on Amazon EC2 instances that an Auto Scaling group manages, with an Application Load Balancer. Throttle clients in code.
- **B.** Run the endpoints as containers on Amazon ECS with the EC2 launch type. Throttle each client with an AWS WAF rate-based rule.
- **C.** Build the endpoints with Amazon API Gateway and AWS Lambda. Use API Gateway usage plans with an API key for each client.
- **D.** Build the endpoints with Amazon API Gateway and AWS Lambda. Set the reserved concurrency of each function to throttle each client.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

API Gateway and Lambda scale with traffic and need no servers. Usage plans apply a rate limit and a quota to each API key, which limits each client.
- A: The team would manage the instances, scaling, and patching, which it must not do.
- B: The EC2 launch type means the team manages the container instances.
- D: Reserved concurrency limits a whole function, not each client, so one busy client could use up the limit for everyone.
</details>

## Question #332

A company runs a fleet of Amazon EC2 instances that poll an Amazon SQS queue and process each message in less than 30 seconds. The queue is empty for most of the day, but the instances run all the time. The company wants processing to scale automatically with the number of messages and to stop paying for idle compute. Which solution will meet these requirements?

- **A.** Move the processing code to an AWS Lambda function, with the queue as the function's event source.
- **B.** Move the processing code to an Amazon ECS service on AWS Fargate that keeps two tasks running at all times.
- **C.** Move the processing code to an AWS Lambda function. Invoke the function every minute from an Amazon EventBridge schedule to read the queue.
- **D.** Keep the instances. Add scheduled actions that stop them at night and start them in the morning.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

With an event source mapping, Lambda polls the queue, scales the number of concurrent batches with the backlog, and charges only when it runs.
- B: Two tasks that always run still cost money when the queue is empty, and the service does not scale with the queue as described.
- C: One invocation each minute does not scale with a burst of messages, and the code would manage the polling itself.
- D: Messages can still arrive at night, and the fleet still does not scale with the queue during the day.
</details>

## Question #333

A company has containerized a Java web application with Docker. It wants to run the containers on AWS behind a load balancer and to scale the number of containers with traffic. The company does not want to patch, scale, or otherwise manage any servers or clusters of virtual machines. Traffic is highest on weekday mornings. Which solution will meet these requirements with the LEAST operational overhead?

- **A.** Run the containers as an Amazon ECS service on AWS Fargate behind an Application Load Balancer, with service auto scaling.
- **B.** Run the containers as an Amazon ECS service on Amazon EC2 container instances behind an Application Load Balancer, with service auto scaling.
- **C.** Run the containers on Amazon EKS with self-managed node groups behind a Network Load Balancer.
- **D.** Install Docker on the Amazon EC2 instances of an Auto Scaling group and start the containers from user data.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Fargate runs each task without servers for the company to manage, and ECS service auto scaling changes the task count with traffic.
- B: The company would patch and scale the EC2 container instances.
- C: Self-managed node groups are EC2 instances that the company patches and scales.
- D: The company would manage the instances and Docker itself, with no container orchestration.
</details>

## Question #334

A company runs dozens of services on a self-managed Kubernetes cluster in its data center. The teams deploy with Helm charts and Kubernetes manifests that they want to keep. The company wants AWS to run the Kubernetes control plane across multiple Availability Zones. The teams must keep their deployment tooling after the move. Which solution will meet these requirements?

- **A.** Migrate the services to Amazon EKS and deploy them with the existing Helm charts and manifests. Use managed node groups for the worker nodes.
- **B.** Migrate the services to Amazon ECS and rewrite the manifests as ECS task definitions. Run the tasks on AWS Fargate.
- **C.** Install Kubernetes on Amazon EC2 instances in three Availability Zones and apply the existing manifests. Run the control plane nodes in an Auto Scaling group.
- **D.** Run the services on Amazon EKS Anywhere on the company's own servers in its data center.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Amazon EKS runs a managed Kubernetes control plane across multiple Availability Zones, and standard Helm charts and manifests work on it.
- B: ECS is not Kubernetes, so the teams would rewrite their deployments.
- C: The company would still install, run, and upgrade the control plane itself.
- D: EKS Anywhere runs Kubernetes on the company's own infrastructure, so AWS would not run the control plane across Availability Zones.
</details>

## Question #335

Users of a shopping website reach Amazon EC2 instances through an Application Load Balancer with session stickiness turned on. Session data, including shopping carts, is kept in the memory of each instance. When Amazon EC2 Auto Scaling removes an instance, the users on it lose their carts. The instances must scale in and out freely without users losing session data. Which solution will meet these requirements?

- **A.** Turn on scale-in protection for every instance in the Auto Scaling group to prevent the loss of sessions.
- **B.** Store session data in an Amazon ElastiCache cluster in each Availability Zone. Have each instance use only the cluster in its own zone.
- **C.** Increase the duration of the load balancer's sticky sessions to 24 hours.
- **D.** Store session data in an Amazon ElastiCache cluster that all instances share, instead of in instance memory.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

A shared cache keeps sessions outside the instances, so any instance can serve any user and instances can be removed without losing carts.
- A: Protected instances cannot be removed, so the group cannot scale in freely.
- B: An instance in another zone cannot read a session that was stored in a different zone's cluster, so users lose their carts when they are sent to another zone.
- C: Longer stickiness does not help when the instance that holds the session is removed.
</details>

## Question #336

A news website runs in us-east-1. Readers in Asia and Europe report slow page loads. Most page content is images, scripts, and style sheets that change once a day, and the articles themselves change every few minutes. The company wants lower latency for global readers and less load on its web servers, without deploying servers in other Regions. Which solution will meet these requirements?

- **A.** Add Amazon Route 53 latency records that send each reader to the closest web server in us-east-1.
- **B.** Turn on S3 Transfer Acceleration for the website's assets and serve all pages through the accelerated endpoint.
- **C.** Serve the website through an Amazon CloudFront distribution. Cache the static files for a day and the article pages for a short time.
- **D.** Deploy web servers and database read replicas in Asia and in Europe. Point the readers in each region at the copy that is nearest to them.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

CloudFront serves cached content from edge locations close to readers. Long caching for static files and short caching for articles cut latency and origin load without new Regions.
- A: All the servers are in one Region, so latency-based routing has nothing closer to choose.
- B: Transfer Acceleration speeds up transfers to and from a bucket but does not cache pages near readers.
- D: This deploys servers in other Regions, which the company does not want, and adds databases to run.
</details>

## Question #337

A company's product catalog runs on an Amazon RDS for MySQL DB instance. About 95% of the queries are repeated reads of the same products, and the company has already scaled the DB instance up twice to keep latency low. Product data that is up to 5 minutes old is acceptable. Which solution will meet these requirements MOST cost-effectively?

- **A.** Add five read replicas and spread the product reads across them in the application.
- **B.** Add Amazon ElastiCache in front of the database. Cache product reads in the application with a 5-minute time to live (TTL).
- **C.** Scale the DB instance up to the next larger instance class to give the database more memory and CPU.
- **D.** Add Amazon ElastiCache in front of the database. Cache product reads in the application with no expiration time.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

A small cache answers the repeated reads from memory, so the database does less work and does not need to grow. The TTL keeps data within the 5-minute limit.
- A: Five more DB instances cost much more than a cache for the same repeated reads.
- C: Each step up roughly doubles the instance cost, and the repeated reads would keep growing.
- D: Without an expiration time, cached products could stay stale far longer than the 5 minutes that the company allows.
</details>

## Question #338

An Amazon RDS for PostgreSQL database serves an online store. Every morning, analysts run long reporting queries that slow down checkout for customers. The reports can use data that is a few minutes old, and the analysts' tools need a PostgreSQL connection. Checkout must not slow down while the reports run. Which solution will meet these requirements?

- **A.** Scale the DB instance up to a larger class each morning and back down when the reports finish.
- **B.** Add a read replica of the DB instance. Send the checkout traffic to the replica while the reports run on the primary.
- **C.** Add a read replica of the DB instance. Point the analysts' reporting tools at the replica's endpoint.
- **D.** Change the DB instance to a Multi-AZ deployment. Point the reporting tools at its standby instance.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

A read replica receives changes asynchronously and serves read-only queries on its own resources, so the reports no longer slow down checkout.
- A: The reports would still compete with checkout on the same instance, and the daily resizing adds work and short outages.
- B: Checkout writes orders, and a read replica accepts only reads, so checkout would fail.
- D: The standby in a Multi-AZ DB instance deployment does not accept connections, so it cannot run reports.
</details>

## Question #339

A logistics company receives shipping files from 200 partners over SFTP. The SFTP server is one Amazon EC2 instance, which the company patches and backs up. Files must land in Amazon S3 for processing, and partners must keep using their current SFTP clients and the same host name. The partners sign in with SSH keys that the company manages. Which solution will meet these requirements with the LEAST operational overhead?

- **A.** Give partners presigned URLs to upload their files to Amazon S3 directly instead of through SFTP.
- **B.** Keep the SFTP server. Run an AWS DataSync task each hour that copies new files to Amazon S3.
- **C.** Move the SFTP server to an Auto Scaling group of two EC2 instances behind a Network Load Balancer. Copy the files to Amazon S3 with a cron job.
- **D.** Create an AWS Transfer Family SFTP server that stores files in Amazon S3. Point the current host name at it with a Route 53 record.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Transfer Family is a managed SFTP service that writes files to S3. Partners keep their clients and host name, and the company no longer patches a server.
- A: Partners would have to change from SFTP to a new upload method, which is not allowed.
- B: The company still runs the server, and files reach S3 up to an hour late.
- C: The company would still run and patch servers and maintain the copy job.
</details>

## Question #340

A company is moving an on-premises application to AWS. The application's components exchange messages through Apache ActiveMQ by using JMS and AMQP. The company must not change the messaging code and wants a managed message broker that fails over across Availability Zones. AWS should patch the broker software. Which solution will meet these requirements with the LEAST operational overhead?

- **A.** Replace ActiveMQ with Amazon SQS queues and update the components to call the SQS API. Use a FIFO queue for each message type.
- **B.** Replace ActiveMQ with Amazon SNS topics and subscribe each component through an HTTPS endpoint. Add a dead-letter queue for failed deliveries.
- **C.** Deploy an Amazon MQ for ActiveMQ broker as an active/standby deployment across two Availability Zones. Point the components at the broker's endpoints.
- **D.** Install ActiveMQ on two Amazon EC2 instances in different Availability Zones that share an Amazon EFS file system.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Amazon MQ runs ActiveMQ as a managed service with the same protocols, and the active/standby deployment fails over to the standby in another zone.
- A: SQS uses its own API, so the messaging code would change.
- B: SNS is not a JMS broker, so the messaging code would change.
- D: This works, but the company would install, patch, and fail over the brokers itself.
</details>

## Question #341

Users upload profile photos to an Amazon S3 bucket, and three thumbnail sizes of each photo must exist within seconds of the upload. Upload volume is unpredictable, from none for hours to thousands in a minute, and the company does not want to run servers. The thumbnails go to a second bucket that the website reads. Which solution will meet these requirements?

- **A.** Configure an S3 event notification for new objects that invokes an AWS Lambda function to create the thumbnails.
- **B.** Run an AWS Lambda function every hour from an Amazon EventBridge schedule. Have the function list new objects and create the thumbnails.
- **C.** Configure S3 Replication to a second bucket and create the thumbnails from the replicated objects.
- **D.** Run an Amazon EC2 instance that lists the bucket every few seconds and creates thumbnails for new objects.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

S3 invokes the function for each new object within seconds, and Lambda scales with the number of uploads without servers.
- B: An hourly schedule creates thumbnails up to an hour late.
- C: Replication copies objects. It does not create thumbnails.
- D: This runs a server, which the company does not want, and listing a large bucket every few seconds is slow.
</details>

## Question #342

A web application runs on four Amazon EC2 instances in one Availability Zone. Traffic doubles at lunchtime, when CPU utilization reaches 90% and response times rise. At night, traffic drops to a quarter of the daytime level. The application must stay available if a zone fails, and the company wants average CPU utilization to stay near 50%. Which solution will meet these requirements?

- **A.** Replace the instances with one larger instance in each of two Availability Zones. Split traffic between them with Amazon Route 53.
- **B.** Create an Auto Scaling group in the current Availability Zone with an Application Load Balancer. Add a target tracking policy for 50% average CPU utilization.
- **C.** Create an Auto Scaling group that spans two Availability Zones, with an Application Load Balancer. Add a target tracking policy for 50% average CPU utilization.
- **D.** Create an Auto Scaling group that spans two Availability Zones, with an Application Load Balancer. Add a scheduled action that doubles the group at lunchtime.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Two zones keep the application running when one fails, and target tracking adds and removes instances to hold average CPU near 50% as traffic changes.
- A: Two fixed instances cannot follow the daily swing in traffic.
- B: All instances stay in one zone, so a zone failure stops the application.
- D: A fixed schedule does not follow the actual load, so CPU utilization drifts from the target on busy or quiet days.
</details>

## Question #343

A content management system runs on Linux Amazon EC2 instances that an Auto Scaling group spreads across three Availability Zones. All instances must read and write the same uploaded files at the same time. Storage must grow automatically, with no capacity planning. The files are mostly small images and documents that editors change throughout the day. Which solution will meet these requirements?

- **A.** Store the files on each instance's instance store and copy changes between the instances with rsync.
- **B.** Store the files on an Amazon EFS file system that every instance mounts. Use Regional storage for the file system.
- **C.** Store the files on an Amazon EBS volume with Multi-Attach turned on. Attach the volume to every instance.
- **D.** Store the files on Amazon FSx for Windows File Server, mounted on each instance over SMB. Use the Multi-AZ deployment type.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

EFS is a shared file system that instances in every zone can mount at the same time, and it grows and shrinks as files are added and removed.
- A: Instance store is lost when an instance stops, and copying changes between instances is fragile.
- C: Multi-Attach works only within one Availability Zone, and a standard file system is not built for writes from many instances.
- D: FSx for Windows File Server is sized by storage capacity, so it does not grow automatically, and it is built for Windows workloads.
</details>

## Question #344

A company runs three microservices on Amazon ECS. Requests to /orders, /users, and /search must go to different services. The company wants a single public endpoint with one TLS certificate and does not want a separate load balancer for each service. Each service runs as its own ECS service with its own tasks. Which solution will meet these requirements?

- **A.** Use one Application Load Balancer with an HTTPS listener whose path-based rules forward to a target group for each service.
- **B.** Use one Network Load Balancer with a TLS listener. Give each service its own listener port and target group.
- **C.** Use a separate Application Load Balancer for each service, and Amazon Route 53 weighted records that map the three paths.
- **D.** Use one Classic Load Balancer with an HTTPS listener. Send each service's traffic to a different instance port on the backends.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Listener rules on an Application Load Balancer can match the URL path and forward each path to its own target group behind one endpoint and certificate.
- B: A Network Load Balancer works at the connection level and cannot route by URL path.
- C: This adds a load balancer for each service, and DNS records cannot route by URL path.
- D: Classic Load Balancers cannot route by path and are a previous-generation option.
</details>

## Question #345

A company runs 30 nightly jobs as cron entries on one Amazon EC2 instance. Each job calls an internal API and finishes in under 2 minutes. When the instance failed last month, no jobs ran for two days. The jobs must run on schedule without depending on a single server. The company also wants to stop maintaining operating systems for these jobs. Which solution will meet these requirements with the LEAST operational overhead?

- **A.** Run the cron instance in an Auto Scaling group that always keeps exactly one instance running.
- **B.** Move each job to an AWS Lambda function. Keep one Lambda function running all night that starts the other jobs at the right times.
- **C.** Move each job to an AWS Lambda function. Create an Amazon EventBridge Scheduler schedule for each function.
- **D.** Copy the cron entries to a second EC2 instance in another Availability Zone. Keep that instance as a standby.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Short jobs fit Lambda, and EventBridge Scheduler invokes each function on its schedule. There is no server to fail or maintain.
- A: The group replaces a failed instance, but the company still maintains a server and its cron setup.
- B: A Lambda function times out after 30 minutes at most (90 minutes for some invocations on Lambda Managed Instances), so it cannot run all night.
- D: Someone must keep two servers in sync and switch to the standby, which adds work.
</details>

## Question #346

An application stores orders in an Amazon DynamoDB table. Each time an order is created or changed, a loyalty service must update the customer's points. The update must still happen if the application crashes right after it writes the order. The code that writes the orders must stay as it is. Which solution will meet these requirements in the MOST operationally efficient way?

- **A.** Change the application to call the loyalty service right after it writes each order to the table.
- **B.** Turn on DynamoDB Streams for the table. Process the stream with an AWS Lambda function that updates the points.
- **C.** Scan the table every 5 minutes with a scheduled AWS Lambda function that finds orders that changed.
- **D.** Turn on point-in-time recovery and read the order changes from the table's recovery data.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

DynamoDB Streams records every item change, and Lambda processes the stream records with retries. The update happens even if the application crashes after the write, and the writing code does not change.
- A: This changes the writing code, and a crash between the write and the call would skip the update.
- C: Full scans every 5 minutes are slow and costly, and they need custom tracking of what changed.
- D: Point-in-time recovery is for restoring the table. Its data cannot be read as a change feed.
</details>

## Question #347

A small team has built a Python web application. It wants to deploy the application on AWS with load balancing, automatic scaling, health monitoring, and rolling updates. The team has no infrastructure experience and wants AWS to provision and manage these resources. The application stores its data in an existing Amazon RDS database. Which solution will meet these requirements with the LEAST operational overhead?

- **A.** Deploy the application with AWS Elastic Beanstalk in a load-balanced environment. Upload the code as an application version.
- **B.** Deploy the application with AWS Elastic Beanstalk in a single-instance environment. Upload new versions of the code through the console.
- **C.** Write AWS CloudFormation templates for the load balancer, the Auto Scaling group, and the Amazon CloudWatch alarms.
- **D.** Launch Amazon EC2 instances from the console and install the application on each instance. Register each instance with a load balancer.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Elastic Beanstalk takes the application code and provisions the load balancer, Auto Scaling group, health monitoring, and rolling deployments for the team.
- B: A single-instance environment has no load balancer and runs only one instance, so it does not give the load balancing and scaling that the team needs.
- C: The team would design and maintain the templates, which needs infrastructure skills that it does not have.
- D: This has no load balancing, scaling, or managed updates.
</details>

## Question #348

A company collects clickstream events from its website. Three applications must read the same events, in order within each user session, at the same time. When a fraud model is updated, it must be able to reprocess the last 3 days of events. Events arrive at about 5,000 records each second. Which solution will meet these requirements?

- **A.** Send the events to Amazon Data Firehose with a delivery stream to Amazon S3.
- **B.** Send the events to an Amazon SQS FIFO queue with the session ID as the message group ID. Give each application access to the queue.
- **C.** Send the events to Amazon Kinesis Data Streams with the session ID as the partition key. Set a 3-day retention period.
- **D.** Send the events to Amazon Kinesis Data Streams with a random partition key. Keep the default 24-hour retention period.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Records with the same partition key go to the same shard in order. Several applications can read a stream independently, and a longer retention period lets the model read old records again.
- A: Firehose delivers data in batches to destinations. It does not give several applications ordered, real-time reads.
- B: Each message in a queue goes to one consumer and is deleted after processing, so the three applications cannot share events or replay them.
- D: A random key spreads one session's events across shards, which breaks the order within each session, and 24 hours of retention cannot replay 3 days of events.
</details>

## Question #349

A company is launching a new software as a service (SaaS) product on Amazon Aurora PostgreSQL. Database load is hard to predict: it is near zero on most nights and can rise tenfold within minutes when a large customer runs reports. Database capacity must follow the load automatically, without anyone resizing instances. Which solution will meet these requirements?

- **A.** Use a provisioned Aurora DB instance that is sized for the highest expected load.
- **B.** Use a provisioned Aurora DB instance and an AWS Lambda function that changes the instance class each night and each morning.
- **C.** Use Aurora Serverless DB instances in the cluster with a minimum and maximum capacity range.
- **D.** Use Aurora Auto Scaling for Aurora Replicas with a target on the CPU utilization of the writer instance.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Aurora Serverless adjusts capacity automatically as load changes, inside the minimum and maximum range that the company sets.
- A: A fixed size does not follow the load. It wastes capacity at night and may still fall short at peaks.
- B: A schedule cannot react to a spike that starts within minutes at any time.
- D: Auto Scaling adds read replicas, but the writer instance keeps the same size.
</details>

## Question #350

A company's order database runs on a Single-AZ Amazon RDS for MySQL DB instance. An Availability Zone outage stopped orders for 3 hours last month. The database must fail over to another zone automatically within a few minutes and must not lose committed transactions. The application connects through the DB instance endpoint, and the company does not want to change it. What should a solutions architect do to meet these requirements?

- **A.** Create a read replica in another Availability Zone. Promote the replica with a script if the zone fails.
- **B.** Modify the DB instance to a Multi-AZ deployment. Change the application to connect to the standby's endpoint after each failover.
- **C.** Create a read replica in another Region. Point the application at the replica with Amazon Route 53 if the zone fails.
- **D.** Modify the DB instance to a Multi-AZ deployment. Keep the application on the same DB instance endpoint.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Multi-AZ keeps a synchronous standby in another zone and fails over automatically. The endpoint stays the same because DNS moves to the new primary, and committed transactions are kept.
- A: Replication to a read replica is asynchronous, so recent transactions can be lost, and promotion depends on a custom script.
- B: The application does not need a different endpoint. The DB instance endpoint moves to the new primary automatically, and the company does not want to change the application.
- C: Cross-Region replication is asynchronous, and the application would connect to a new endpoint.
</details>

## Question #351

A gaming company keeps its player database on Amazon Aurora MySQL in eu-west-1. It needs a disaster recovery plan for a full Regional outage that loses at most about 1 second of data and restores service in under 1 minute. Players in North America also need fast local reads of the player data. Which solution will meet these requirements?

- **A.** Copy Aurora snapshots to us-east-1 every hour. Restore a new cluster from the latest snapshot in a Regional outage.
- **B.** Create a cross-Region read replica in us-east-1 that uses MySQL binary log replication, and promote the replica in a Regional outage.
- **C.** Create an Aurora global database with a secondary cluster in us-east-1. Serve local reads from it and fail over to it in an outage.
- **D.** Add Aurora Replicas in three Availability Zones in eu-west-1 and rely on automatic failover in an outage.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

An Aurora global database replicates with storage-based replication, typically with under a second of lag, and a secondary Region can typically be promoted in less than 1 minute. The secondary cluster also serves local reads.
- A: Hourly snapshots give an RPO of up to an hour and a restore takes far longer than a minute.
- B: Binary log replication has more lag and a slower promotion, so it is unlikely to meet the RPO and RTO.
- D: All replicas stay in eu-west-1, so they do not help in a Regional outage or with reads in North America.
</details>

## Question #352

A company runs a critical web application in us-east-1 on Amazon EC2 instances with an Amazon Aurora database. If the Region fails, the business requires a recovery time objective (RTO) of 5 minutes and a recovery point objective (RPO) of 1 minute. The company wants to spend no more on standby resources than these targets require. Which solution will meet these requirements MOST cost-effectively?

- **A.** Use warm standby: a scaled-down copy of the application in us-west-2 with an Aurora global database secondary cluster, scaled out during failover.
- **B.** Use a pilot light with only an Aurora global database secondary cluster in us-west-2. Build the application tier from templates during a failover.
- **C.** Use backup and restore. Copy AMIs and Aurora snapshots to us-west-2 every hour and rebuild the environment during a failover.
- **D.** Use multi-site active/active. Run the full application in both Regions with an Aurora global database, and send traffic to both Regions at all times.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

A warm standby keeps a small, working copy of the whole stack running, so recovery takes minutes and the database lag is about a second. It costs far less than running full capacity in two Regions.
- B: Building and starting the application tier during a failover usually takes tens of minutes, which can miss a 5-minute RTO.
- C: Rebuilding from hourly backups takes hours and loses up to an hour of data.
- D: Active/active meets the targets, but it runs full capacity in both Regions, which costs more than the targets require.
</details>

## Question #353

A company runs an internal reporting application in one AWS Region on Amazon EC2 and Amazon RDS for PostgreSQL. For a Regional disaster, the business accepts a recovery time objective (RTO) of 24 hours and a recovery point objective (RPO) of 24 hours. Disaster recovery spending must stay as low as possible. Which solution will meet these requirements MOST cost-effectively?

- **A.** Use backup and restore. Copy daily AWS Backup recovery points of the instances and the database to a second Region, and restore from them in a disaster.
- **B.** Use a pilot light. Keep a cross-Region read replica of the database running in a second Region, and launch the application tier from AMIs in a disaster.
- **C.** Use a warm standby. Run a scaled-down copy of the application and a read replica in a second Region at all times.
- **D.** Use multi-site active/active. Run the full application in two Regions and split traffic between them with Amazon Route 53.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Daily backup copies meet a 24-hour RPO, and restoring within a day meets the RTO. Only backup storage is paid for until a disaster.
- B: A running read replica costs money every hour, which these generous targets do not need.
- C: A running copy of the application and database costs more than backups and is not needed for a 24-hour RTO.
- D: Running two full environments is the most expensive strategy and far exceeds the targets.
</details>

## Question #354

A company serves a web application from an Application Load Balancer (ALB) in us-east-1. It has also built a static maintenance website in an Amazon S3 bucket in us-west-2. If the application becomes unhealthy, users must be sent to the maintenance website automatically, and they must return to the application when it recovers. Which combination of steps will meet these requirements? (Select TWO.)

- **A.** Create a secondary failover record in Amazon Route 53 that points to the S3 website endpoint.
- **B.** Create a geolocation record that sends users in North America to the ALB and all other users to the S3 website.
- **C.** Create a primary failover record in Amazon Route 53 that points to the ALB and is associated with a health check.
- **D.** Lower the TTL of the current simple record to 0 seconds and change the record with a script during an outage.
- **E.** Create a latency-based record for each Region in Amazon Route 53 that points to the ALB and to the S3 website.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, C

- A (correct): When the primary is unhealthy, Route 53 answers with the secondary record, and it switches back when the primary recovers.
- B: Geolocation routing splits users by location, not by health, so many users would always get the maintenance site.
- C (correct): The primary record answers while its health check passes, which keeps users on the application.
- D: A script must notice the outage and run, so failover is not automatic and can fail.
- E: Latency routing sends some users to the maintenance site even while the application is healthy.
</details>

## Question #355

A company's shopping cart service uses an Amazon DynamoDB table in us-east-1. The company is launching in Europe, and users there must read and write carts with low latency. Carts must stay available in either Region if the other Region fails, and writes in each Region must be replicated to the other Region automatically. Which solution will meet these requirements with the LEAST operational overhead?

- **A.** Add a DynamoDB Accelerator (DAX) cluster in eu-west-1 in front of the table in us-east-1.
- **B.** Create a second table in eu-west-1. Copy changes between the two tables with DynamoDB Streams and AWS Lambda functions in each Region.
- **C.** Convert the table to a DynamoDB global table with a replica in eu-west-1.
- **D.** Export the table to Amazon S3 every hour and import the export into a table in eu-west-1.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Global tables replicate writes in both directions between Regions automatically, and each Region serves local reads and writes even if the other Region is down.
- A: DAX caches reads in the Region of its table, and every write would still go to us-east-1.
- B: This rebuilds what global tables do, with custom code that must handle conflicts and failures.
- D: Hourly exports are one-way, up to an hour behind, and do not accept writes in Europe.
</details>

## Question #356

A media company stores master video files in an Amazon S3 bucket in us-east-1. A business continuity policy requires a copy of each new object in us-west-2. At least 99.9% of new objects must be copied within 15 minutes, and the team must be alerted about any object that takes longer. Which solution will meet these requirements?

- **A.** Configure S3 Same-Region Replication to a second bucket in us-east-1 and turn on S3 Replication Time Control (S3 RTC).
- **B.** Run an AWS DataSync task every 15 minutes that copies new objects to a bucket in us-west-2.
- **C.** Configure S3 Cross-Region Replication to a bucket in us-west-2 and turn on S3 Replication Time Control (S3 RTC).
- **D.** Configure S3 Cross-Region Replication to a bucket in us-west-2 with the default replication settings.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

S3 RTC replicates 99.9% of new objects within 15 minutes, backed by a service level agreement, and it publishes metrics and events for objects that take longer.
- A: The copy stays in us-east-1, which does not meet the requirement for a copy in us-west-2.
- B: A scheduled task adds up to 15 minutes of delay before the copy even starts, and it has no per-object alerts.
- D: Default replication is usually fast but has no 15-minute target or alerts for late objects.
</details>

## Question #357

A serverless API uses AWS Lambda functions that connect to a MySQL database on Amazon RDS. During traffic peaks, thousands of concurrent functions open new database connections, the database runs out of connections, and requests fail. The company wants to keep using Lambda and RDS for MySQL. The traffic peaks happen several times each day without warning. Which solution will meet these requirements?

- **A.** Add RDS read replicas and spread the functions' connections across the replicas. Point each function at a different replica.
- **B.** Set the reserved concurrency of the functions to 1 to limit the number of database connections.
- **C.** Raise the max_connections parameter to the highest value that the RDS DB instance class allows.
- **D.** Put Amazon RDS Proxy between the functions and the DB instance. Point the functions at the proxy endpoint.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

RDS Proxy keeps a pool of database connections and shares them among many function invocations, so bursts of functions no longer exhaust the database's connections.
- A: Writes must still go to the primary, and each replica would face the same connection storm.
- B: One concurrent function would throttle almost every request during peaks.
- C: Each connection uses memory, so the limit cannot grow far enough for thousands of functions, and the instance would slow down.
</details>

## Question #358

An application runs on Amazon EC2 instances that an Auto Scaling group manages and that are registered with an Application Load Balancer (ALB). Sometimes the application process hangs while the instance keeps running. Users get errors until an engineer replaces the instance. The company wants these instances detected and replaced automatically. Which combination of steps will meet these requirements? (Select TWO.)

- **A.** Configure the Auto Scaling group to use Elastic Load Balancing health checks in addition to EC2 status checks.
- **B.** Turn on detailed monitoring for the instances to get EC2 status checks every minute.
- **C.** Add an Amazon CloudWatch alarm that reboots any instance whose CPU utilization stays above 90%.
- **D.** Turn on cross-zone load balancing for the ALB. Keep the default EC2 status checks for the Auto Scaling group.
- **E.** Configure the target group health check to request a health page that the application serves.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, E

- A (correct): With Elastic Load Balancing health checks turned on, the group replaces instances that the ALB reports as unhealthy.
- B: Detailed monitoring changes the metric interval. EC2 status checks still cannot see a hung application.
- C: A hung process often uses little CPU, so this alarm may never fire, and a reboot is not a replacement.
- D: Cross-zone load balancing spreads traffic across zones. It does not detect or replace failed instances.
- E (correct): A health page that the application itself serves fails when the process hangs, so the ALB marks the target unhealthy.
</details>

## Question #359

A company updates its application by running scripts that patch Amazon EC2 instances in place. Over time, instances in the same Auto Scaling group have drifted to different configurations, and a failed patch once left half of the fleet broken. Every release must produce identical instances, and the company must be able to roll back quickly. Which solution will meet these requirements?

- **A.** Take an Amazon EBS snapshot of each instance before patching it. Restore the snapshot if the patch fails.
- **B.** Bake each release into a new AMI. Point the launch template at the new AMI and replace the instances with an instance refresh.
- **C.** Use AWS Config to detect configuration drift and send an alert to the team after each release.
- **D.** Keep patching in place, but run the scripts on all instances at once with AWS Systems Manager Run Command.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Immutable releases replace instances with new ones built from the same AMI, so every instance matches. Rolling back means pointing the launch template at the previous AMI and refreshing again.
- A: Snapshots help undo a bad patch, but instances are still changed in place and can drift apart.
- C: Config reports drift after it happens. It does not produce identical instances or speed up a rollback.
- D: Run Command makes patching faster, but instances still change in place and can still drift or break together.
</details>

## Question #360

A company keeps a pilot light environment in us-west-2 for a workload that runs in us-east-1. During a failover test, the team could not launch the required number of Amazon EC2 instances in us-west-2. The instances also failed to start because the application's AMI was not available in that Region. Both problems must be fixed before the next test. Which combination of steps will meet these requirements? (Select TWO.)

- **A.** Request Service Quotas increases in us-east-1, which then apply to every Region in the account.
- **B.** Share the AMIs from us-east-1 with us-west-2 by using AWS Resource Access Manager (AWS RAM).
- **C.** Copy the application's AMIs to us-west-2 as part of each release.
- **D.** Request Service Quotas increases in us-west-2 for the instance types and counts that the full workload needs.
- **E.** Turn on predictive scaling for the Auto Scaling group in us-west-2.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C, D

- A: Quota increases apply only to the Region where they are requested.
- B: AWS RAM does not share AMIs between Regions. An AMI must be copied to the other Region.
- C (correct): AMIs belong to a Region. Copying each new AMI to us-west-2 makes it available there when a failover starts.
- D (correct): Quotas are set for each Region, so the recovery Region needs its own increases before a disaster.
- E: Predictive scaling forecasts load. It neither raises quotas nor makes the AMI available.
</details>

## Question #361

A company's checkout request passes through Amazon API Gateway, four AWS Lambda functions, and an Amazon DynamoDB table. Some requests take more than 5 seconds, but the logs of each function show normal durations. The team must find which component adds the delay to slow requests. The team does not want to add custom timing code to each function. Which solution will meet these requirements?

- **A.** Turn on VPC flow logs for the subnets of the functions. Review the logs for network delays.
- **B.** Turn on AWS CloudTrail data events for the functions and the table. Review the event timestamps.
- **C.** Turn on AWS X-Ray active tracing for the API stage and the functions. Review the traces of the slow requests.
- **D.** Turn on detailed Amazon CloudWatch metrics for the API stage. Review the average latency each hour.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

X-Ray traces follow each request through API Gateway and each function and show the time spent in each. With the AWS SDK client instrumented, for example with OpenTelemetry, they also show the DynamoDB calls, so the slow component stands out.
- A: Flow logs record IP traffic, not request timings between services.
- B: CloudTrail records API calls for auditing. It does not trace a request through the components.
- D: Averages hide the slow requests and do not show which component caused them.
</details>

## Question #362

A company runs a legacy license server on a single Amazon EC2 instance. The vendor no longer exists, so the software cannot be changed and only one copy may run at a time. Clients connect through a Network Load Balancer. If the instance or its Availability Zone fails, the server must come back automatically in another zone within minutes. Which solution will meet these requirements?

- **A.** Create an Amazon CloudWatch alarm that runs the EC2 recover action when the instance fails its system status check.
- **B.** Take an Amazon EBS snapshot every hour. If the zone fails, launch a new instance from the latest snapshot in another zone and register it with the NLB.
- **C.** Run two copies of the server at the same time in two Availability Zones behind the NLB.
- **D.** Launch the server from its AMI through an Auto Scaling group that spans two zones and always keeps exactly one instance, as an NLB target.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

The group keeps exactly one instance running and launches a replacement in another zone if the instance or zone fails. The target group registration keeps clients on the same NLB name.
- A: The recover action restarts the instance on new hardware in the same zone, so it does not help when the whole zone fails.
- B: Someone must notice the failure and launch the instance, so recovery is not automatic.
- C: Only one copy may run at a time, so two copies are not allowed.
</details>

## Question #363

A bug in a new release overwrote thousands of items in an Amazon DynamoDB table with wrong values. The company noticed the problem 6 hours later. In the future, the company must be able to restore the table to its state at any second in the past several days. The table holds about 200 GB of data. Which solution will meet these requirements?

- **A.** Convert the table to a DynamoDB global table with a replica in another Region to protect the data.
- **B.** Turn on DynamoDB Streams and keep the stream records for several days. Replay the records to undo bad writes.
- **C.** Turn on point-in-time recovery (PITR) for the DynamoDB table to allow restores to any second.
- **D.** Take an on-demand DynamoDB backup of the table once a day. Keep each backup for 35 days.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

PITR keeps continuous backups and can restore the table to any second within its recovery period.
- A: A replica receives the same bad writes within seconds, so it does not protect against them.
- B: Stream records are kept for 24 hours, and replaying them is not a restore feature.
- D: Daily backups restore only to the moment of each backup, not to any second.
</details>

## Question #364

A company runs 300 Amazon EC2 instances whose Amazon EBS volumes are tagged by environment. Production volumes need a snapshot every 6 hours that is kept for 7 days. Test volumes need a daily snapshot that is kept for 2 days. Old snapshots must be deleted automatically. The company wants a managed feature for this instead of writing code. Which solution will meet these requirements with the LEAST operational overhead?

- **A.** Create an Amazon Data Lifecycle Manager policy for each environment tag with the right schedule and retention.
- **B.** Create one Amazon Data Lifecycle Manager policy for all volumes with a snapshot every 6 hours kept for 7 days.
- **C.** Write a script that creates the snapshots and deletes old ones. Run the script from cron on a dedicated EC2 instance.
- **D.** Create an Amazon CloudWatch alarm for each of the 300 volumes that starts a new snapshot of the volume every 6 hours.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Data Lifecycle Manager creates and deletes snapshots on a schedule for volumes that match tags, with no code or servers to maintain.
- B: One policy applies the production schedule to the test volumes too, which keeps far more test snapshots than the 2-day requirement and costs more.
- C: The team would maintain the script and the server that runs it.
- D: Alarms react to metrics. They are not a backup scheduler, and 300 alarms add a lot of work.
</details>

## Question #365

A company runs a multiplayer game on UDP game servers behind Network Load Balancers in us-east-1 and eu-west-1. The game client has fixed IP addresses built in for the servers. Players must reach the nearest healthy Region, and traffic must move to the other Region within seconds if one Region fails. Which solution will meet these requirements?

- **A.** Create an Amazon CloudFront distribution with both NLBs as origins in an origin group.
- **B.** Create an AWS Global Accelerator accelerator with an endpoint group for each Region's NLB. Put its static IP addresses in the client.
- **C.** Create Amazon Route 53 latency records with health checks for the two NLBs. Change the client to connect by the DNS name.
- **D.** Assign Elastic IP addresses to the NLB in each Region. Build both sets of addresses into the game client for it to try in turn.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Global Accelerator gives two static anycast IP addresses, routes UDP traffic over the AWS network to the nearest healthy endpoint group, and fails over within seconds.
- A: CloudFront does not carry UDP game traffic.
- C: The client needs fixed IP addresses, and DNS changes depend on resolvers and TTLs, so failover takes longer.
- D: The client has no way to pick the nearest healthy Region from a list of addresses, and failover would depend on client logic.
</details>

## Question #366

A company's web application runs in us-east-1 on Amazon EC2 instances that sit behind an Application Load Balancer, with an Amazon Aurora PostgreSQL database. Leadership requires the application to recover in us-west-2 within 30 minutes of a Regional outage and to lose no more than a few seconds of data. Which combination of steps will meet these requirements? (Select TWO.)

- **A.** Use Amazon Route 53 geolocation records that send all North American users to the application in us-east-1.
- **B.** Deploy the application tier in us-west-2 behind its own load balancer. Use Amazon Route 53 failover records with health checks.
- **C.** Add an Aurora global database secondary cluster in us-west-2.
- **D.** Copy daily Aurora snapshots to us-west-2 with AWS Backup. Restore from the latest copy in an outage.
- **E.** Add Aurora Replicas in three Availability Zones in us-east-1 and turn on automatic failover between them.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B, C

- A: Geolocation routing does not move users away from a failed Region.
- B (correct): A ready application tier and DNS failover move users to us-west-2 well within 30 minutes.
- C (correct): The secondary cluster keeps data within about a second of the primary and can be promoted quickly, which meets the data loss target.
- D: Daily snapshots could lose up to a day of data.
- E: Replicas in one Region do not survive a Regional outage.
</details>

## Question #367

A hotel chain receives 50,000 guest reviews each month in several languages. Managers want each review labeled as positive, negative, neutral, or mixed, and they want a list of the key phrases that guests mention. The company has no machine learning experts. The results must be ready each morning for the previous day's reviews. Which solution will meet these requirements?

- **A.** Use Amazon Translate to translate the reviews into English, and Amazon Polly to read them to the managers.
- **B.** Use Amazon Comprehend to detect the language, sentiment, and key phrases of each review. Store the results in Amazon S3 for the managers.
- **C.** Use Amazon Rekognition to analyze each review and detect its sentiment. Store the labels in Amazon S3.
- **D.** Train a custom sentiment model in Amazon SageMaker AI on labeled reviews from the past year. Host the model on a SageMaker AI endpoint.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Comprehend is a managed natural language service that detects language, sentiment, and key phrases with no model training.
- A: Translation and speech do not label sentiment or extract key phrases.
- C: Rekognition analyzes images and video, not text sentiment.
- D: Training and running a custom model needs machine learning skills that the company does not have.
</details>

## Question #368

A news company wants to offer an audio version of every article on its website. Hundreds of articles are published each day in English and Spanish. The audio must be ready within minutes of publication, and the company does not want to hire voice actors. Readers must be able to play the audio from each article page. Which solution will meet these requirements?

- **A.** Use Amazon Polly to turn each article into speech when it is published. Store the audio files in Amazon S3.
- **B.** Use Amazon Transcribe to turn each article's text into speech when the article is published. Store the audio in Amazon S3.
- **C.** Use Amazon Comprehend to create an audio summary of each article. Store the audio files in Amazon S3.
- **D.** Use Amazon Lex to build a chatbot that reads each article aloud to readers. Publish the chatbot on the website.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Polly is a managed text-to-speech service with voices in many languages, so audio can be created automatically for each new article.
- B: Transcribe does the opposite: it turns speech into text.
- C: Comprehend analyzes text. It does not produce audio.
- D: Lex builds conversational interfaces. It is not a way to produce audio files for articles.
</details>

## Question #369

A payment partner sends TCP traffic to a company's API and allows outbound connections only to IP addresses on its firewall allow list. The partner can add only a few fixed IP addresses for the company. The API runs on a fleet of Amazon EC2 instances in two Availability Zones, and the fleet size changes with load. Which solution will meet these requirements?

- **A.** Give each instance its own Elastic IP address. Give the partner the full list of addresses in the fleet.
- **B.** Place the instances behind an Application Load Balancer. Give the partner the full CIDR ranges of every subnet that the load balancer has nodes in.
- **C.** Place the instances behind a Network Load Balancer with one Elastic IP address in each Availability Zone. Give the partner those addresses.
- **D.** Place the instances behind an Application Load Balancer. Give the partner the IP addresses that the load balancer uses today.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

A Network Load Balancer can use one Elastic IP address in each zone, so the partner gets a small, fixed set of addresses while the instances behind it change.
- A: The list changes every time the fleet scales, and the partner can add only a few addresses.
- B: Whole subnet ranges are not a few fixed addresses and would allow far more than the API.
- D: Application Load Balancer addresses can change at any time, so the allow list would break.
</details>

## Question #370

A company runs a small cluster of six Amazon EC2 instances that each hold a replica of critical data. The application can survive the loss of one instance but not the loss of several instances at once. The company wants to lower the chance that a single hardware failure affects more than one instance. Which solution will meet these requirements?

- **A.** Use a spread placement group for the EC2 instances.
- **B.** Launch all six instances on a single Dedicated Host.
- **C.** Launch the instances as EC2 Spot Instances with the capacity-optimized allocation strategy.
- **D.** Use a cluster placement group for the EC2 instances. Choose an instance type with enhanced networking.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

A spread placement group puts each instance on distinct hardware with its own power and network, which reduces correlated failures.
- B: One host means one hardware failure stops all six instances.
- C: Spot Instances can be reclaimed, and the allocation strategy does not separate the hardware.
- D: A cluster placement group packs instances close together for low latency, which increases the chance of shared failures.
</details>

## Question #371

A company's service level objective says that the checkout page must return a successful response for at least 99.9% of requests in each 5-minute period. The page is served through an Application Load Balancer. The operations team wants an alarm that reflects this objective instead of server health alone. The alarm must notify the on-call engineer through Amazon SNS. Which solution will meet these requirements?

- **A.** Create an Amazon CloudWatch alarm on the load balancer's ActiveConnectionCount metric, summed over each 5-minute period. Notify the on-call engineer through Amazon SNS when it fires.
- **B.** Create an Amazon CloudWatch alarm on the average CPU utilization of the instances over 5 minutes. Notify the on-call engineer through Amazon SNS.
- **C.** Create an Amazon CloudWatch alarm on the HealthyHostCount metric that fires when fewer than two healthy hosts remain.
- **D.** Create a CloudWatch alarm on a metric math expression: the sum of the target and load balancer 5XX counts divided by the request count over 5 minutes. Notify the on-call engineer through Amazon SNS.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Metric math turns the load balancer's error and request counts into an error rate, which matches the objective of 99.9% successful requests.
- A: Connection counts measure load, not the share of successful requests.
- B: CPU utilization says nothing about whether requests succeed.
- C: Healthy hosts can still return errors, so this alarm reflects server health only.
</details>

## Question #372

An AWS Lambda function reads messages from an Amazon SQS queue and sends each one to a partner's API, which can handle at most 50 requests at the same time. When a large batch arrives, the function scales out and the partner's API starts to reject requests. Messages must not be lost. Which solution will meet these requirements?

- **A.** Configure provisioned concurrency of 50 for the function. Keep the default reserved concurrency.
- **B.** Increase the memory of the function to process each message faster. Keep the default concurrency settings.
- **C.** Set the batch size of the event source mapping to 1. Keep the default concurrency settings for the function.
- **D.** Set the reserved concurrency of the function to 50. Keep the SQS queue as the event source.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Reserved concurrency caps the function at 50 concurrent executions. Throttled messages return to the queue and are retried. Set a high enough maxReceiveCount, or also set maximum concurrency on the event source mapping, so that throttled messages do not end up in a dead-letter queue.
- A: Provisioned concurrency keeps environments ready but does not cap concurrency at 50.
- B: Faster processing does not limit how many requests reach the partner at once.
- C: A smaller batch changes the work per invocation, not the number of concurrent invocations.
</details>

## Question #373

A company stores user sessions in an Amazon ElastiCache (Redis OSS) cluster that has one node. When the node failed last week, every user was signed out. The session store must survive the failure of a node or of an Availability Zone with minimal impact on users. The application uses Redis OSS commands that must not change. Which solution will meet these requirements?

- **A.** Add a replica in another Availability Zone and turn on Multi-AZ with automatic failover.
- **B.** Move to an ElastiCache (Memcached) cluster with two nodes in the same Availability Zone.
- **C.** Add a replica in the primary node's Availability Zone. Turn on automatic failover.
- **D.** Scale the node up to a larger node type with more memory. Keep the cluster in one Availability Zone.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

With a replica in another zone and Multi-AZ turned on, ElastiCache promotes the replica automatically when the primary or its zone fails, and sessions stay available.
- B: Memcached does not replicate data, and both nodes are in one zone.
- C: A replica in the same zone protects against a node failure, but not against the loss of that Availability Zone.
- D: A larger node is still a single node in a single zone.
</details>

## Question #374

A company runs its web application and its MySQL database together on one Amazon EC2 instance. The application stores no local data apart from the database. The application must keep running if an instance or an Availability Zone fails, with as few code changes as possible. Traffic varies during the day, and failed web servers must be replaced automatically. Which combination of steps will meet these requirements? (Select THREE.)

- **A.** Move the instance to a larger instance type that supports enhanced networking.
- **B.** Create an AMI of the web tier. Run it in an Auto Scaling group that spans two Availability Zones.
- **C.** Register the Auto Scaling group with an Application Load Balancer. Point the domain name at the load balancer.
- **D.** Attach an Elastic IP address to the instance. Move the address to a new instance with a script after a failure.
- **E.** Run the database on Amazon RDS for MySQL as a Multi-AZ DB instance.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B, C, E

- A: A larger instance is still a single point of failure.
- B (correct): Separating the stateless web tier into an Auto Scaling group across two zones replaces failed instances and survives a zone failure.
- C (correct): The load balancer sends traffic only to healthy instances in both zones and gives users one stable name.
- D: This is a manual, single-instance design that depends on a script during an outage.
- E (correct): Multi-AZ gives the database a standby in another zone with automatic failover, and the application keeps using MySQL.
</details>

## Question #375

A research lab stores raw instrument data in Amazon S3. The data cannot be recreated, is read a few times each quarter, and must stay available even if an entire Availability Zone is destroyed. Reads must return data within milliseconds. The dataset grows by about 5 TB each month. Which solution will meet these requirements?

- **A.** Store the data in S3 Standard-IA to provide multi-zone durability at a lower price.
- **B.** Store the data in S3 One Zone-IA, which has the lowest price of the infrequent access classes.
- **C.** Store the data on Amazon EBS Cold HDD (sc1) volumes attached to an EC2 instance.
- **D.** Store the data in S3 Glacier Deep Archive, which has the lowest storage price in Amazon S3.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

S3 Standard-IA stores data across multiple Availability Zones, returns it in milliseconds, and costs less for data that is rarely read.
- B: One Zone-IA keeps data in a single zone, so the data would be lost if that zone is destroyed.
- C: An EBS volume lives in one Availability Zone and depends on a single instance.
- D: Deep Archive restores take hours, not milliseconds.
</details>

## Question #376

A genomics research team runs a high performance computing (HPC) job each week on hundreds of Amazon EC2 instances. The input data, about 200 TB, is stored in Amazon S3. During the job, every instance needs shared file access with sub-millisecond latency and hundreds of GB/s of aggregate throughput. Results must be written back to Amazon S3 at the end, and the file system is not needed between jobs. Which solution will meet these requirements?

- **A.** Mount the S3 bucket on each instance with Mountpoint for Amazon S3. Have the job read the input and write all of its temporary files directly to the bucket during the run.
- **B.** Create an Amazon FSx for Lustre scratch file system that is linked to the S3 bucket. Mount it on the instances and export the results to Amazon S3 after the job.
- **C.** Create an Amazon EFS file system in Max I/O mode. Copy the input data from Amazon S3 to the file system and mount it on every instance.
- **D.** Create an Amazon FSx for Lustre persistent file system that is not linked to Amazon S3. Copy the input data to it with the AWS CLI before each weekly job.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

FSx for Lustre is built for HPC throughput and latency, and a link to S3 loads input data on demand and exports results back. A scratch file system suits short jobs that need no long-term copy.
- A: Mountpoint gives high read throughput from S3, but it is not a full shared POSIX file system and does not give sub-millisecond latency.
- C: EFS is a general-purpose shared file system. It does not give the throughput and latency of a parallel file system for this kind of job.
- D: A persistent file system costs money between jobs, and copying 200 TB by hand each week is slow and error-prone.
</details>

## Question #377

A company runs a self-managed Oracle database on an Amazon EC2 instance. The database needs a sustained 60,000 IOPS with consistent sub-millisecond latency, and the storage must be highly durable because it holds financial records. The current General Purpose SSD volume cannot keep up during month-end processing. The company must keep running Oracle on EC2 because of its licensing terms. What should a solutions architect do to meet these requirements?

- **A.** Move the database files to an EBS Provisioned IOPS SSD (io2) Block Express volume with 60,000 IOPS provisioned. Use an EBS-optimized instance type that supports that rate.
- **B.** Move the database files to the instance store of a storage optimized instance. Copy each night's changes to an Amazon S3 bucket for durability.
- **C.** Move the database files to an EBS Throughput Optimized HDD (st1) volume. Spread the data across several st1 volumes in a RAID 0 array for more throughput.
- **D.** Move the database files to an EBS General Purpose SSD (gp3) volume with IOPS set to the highest value that gp3 allows. Attach the volume to a larger instance in the same family.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

io2 Block Express volumes are designed for sustained high IOPS with sub-millisecond latency and higher durability than other EBS volume types, which suits a critical database.
- B: Instance store data is lost if the instance stops or fails, so up to a day of financial records could be lost.
- C: HDD volumes are built for large sequential reads and writes. They cannot deliver tens of thousands of small random IOPS.
- D: gp3 volumes are general purpose. They do not offer the durability and consistent latency of io2 for a critical database at this rate.
</details>

## Question #378

A company has 200 Amazon EC2 instances that each use a 1 TiB General Purpose SSD (gp2) volume. Monitoring shows that the volumes need about 4,000 IOPS during peaks but use only 300 GiB of space. The team originally chose 1 TiB volumes only to get more IOPS, because gp2 performance grows with size. Which solution will meet these requirements MOST cost-effectively?

- **A.** Keep the EBS gp2 volumes and add a second 1 TiB gp2 volume to each instance in a RAID 0 array.
- **B.** Change the volumes to EBS Throughput Optimized HDD (st1) with the same 1 TiB size to cut the price per GiB.
- **C.** Change the volumes to EBS Provisioned IOPS SSD (io1) and provision 4,000 IOPS on each 1 TiB volume.
- **D.** Replace the volumes with new, smaller EBS gp3 volumes that fit the data with room to grow. Set 4,000 IOPS and migrate the data.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

gp3 lets IOPS be set apart from size and includes a baseline of 3,000 IOPS, so the instances can pay for smaller volumes and a little extra IOPS instead of oversized gp2 volumes.
- A: Doubling the volumes doubles the storage cost for space that is not used.
- B: HDD volumes cannot deliver thousands of random IOPS, so performance would drop.
- C: io1 charges for each provisioned IOPS on top of storage, which costs more than gp3 for this level of performance.
</details>

## Question #379

A company processes clickstream logs on Amazon EC2. Each night a job reads about 8 TB of log files in large sequential blocks from a single EBS volume and writes a summary. The job needs high throughput but does not need high IOPS or low latency, and the volume is not the boot volume. The current Provisioned IOPS SSD volume is expensive. Which solution will meet these requirements MOST cost-effectively?

- **A.** Use an EBS Throughput Optimized HDD (st1) volume for the log data to provide high throughput at a low price.
- **B.** Use an EBS Cold HDD (sc1) volume for the log data, which has the lowest price per GiB of the EBS volume types.
- **C.** Use an EBS General Purpose SSD (gp3) volume for the log data with its throughput set to the highest value.
- **D.** Use an EBS Provisioned IOPS SSD (io2) volume for the log data with fewer IOPS provisioned than today.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

st1 is a low-cost HDD volume built for frequently read, large sequential workloads such as log processing, measured in throughput rather than IOPS.
- B: sc1 is for data that is read rarely. Its throughput is lower than st1, so a nightly 8 TB scan would take longer.
- C: gp3 is an SSD volume, which costs more per GiB than st1 for 8 TB of sequential data.
- D: io2 is the most expensive type and is built for IOPS, which this job does not need.
</details>

## Question #380

A video platform has creators in Asia, Europe, and South America who upload raw files of 5 to 50 GB to one Amazon S3 bucket in us-east-1. Uploads over long distances are slow and sometimes fail near the end, which forces creators to start over. The company wants faster, more reliable uploads without running servers in other Regions. Which combination of steps will meet these requirements? (Select TWO.)

- **A.** Serve the bucket through an Amazon CloudFront distribution. Cache the uploaded files at edge locations.
- **B.** Have clients upload each file with multipart upload. Retry only the parts that fail.
- **C.** Create an S3 bucket in each creator's Region, and replicate the objects to us-east-1 with S3 Cross-Region Replication.
- **D.** Turn on S3 Transfer Acceleration for the bucket. Have clients upload to the accelerate endpoint.
- **E.** Turn on S3 Versioning for the bucket to keep each attempt of an upload separately.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B, D

- A: CloudFront caches downloads. Caching does not speed up or protect uploads.
- B (correct): Multipart upload sends parts in parallel and lets a failed part be sent again without restarting the whole file.
- C: This creates buckets in other Regions to manage and adds replication time before the files reach us-east-1.
- D (correct): Transfer Acceleration routes uploads through the nearest edge location and over the AWS network, which speeds up long-distance transfers.
- E: Versioning keeps object versions after they are written. It does not help an upload finish.
</details>

## Question #381

An application writes millions of small sensor readings to one Amazon S3 bucket every hour and then reads them back for processing. All objects use the same prefix, readings/, followed by a timestamp. During peaks the application receives HTTP 503 Slow Down errors, although its request rate is well below what the team expected S3 to support. What should a solutions architect do to meet these requirements?

- **A.** Turn on S3 Transfer Acceleration for the bucket and send all requests to the accelerate endpoint during peaks.
- **B.** Change the storage class of the objects to S3 Standard-IA, which supports a higher request rate for each prefix.
- **C.** Turn on S3 Versioning for the bucket, which keeps a separate version of each object that is written to the prefix.
- **D.** Spread the S3 objects across many prefixes, for example by adding the sensor ID to each key's prefix.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

S3 supports a high request rate for each prefix and scales by prefix. Spreading writes and reads across many prefixes raises the total rate that the bucket can handle.
- A: Transfer Acceleration speeds up long-distance transfers. It does not raise the request rate for a prefix.
- B: Storage classes do not change request rate limits, and Standard-IA adds retrieval charges for data that is read often.
- C: Versioning adds versions but does not raise the request rate and can make throttling worse.
</details>

## Question #382

A manufacturing company has on-premises applications that read and write files over NFS. The company wants to move the files into Amazon S3 for analytics, but the applications cannot be changed and need low-latency access to recently used files. The data center has a 1 Gbps internet connection. About 20 TB of files are written each month, and most reads are for files from the last week. Which solution will meet these requirements with the LEAST operational overhead?

- **A.** Change the applications to call the Amazon S3 API directly. Add a local cache in each application for recently used files.
- **B.** Run an AWS DataSync task each hour that copies the files from the NFS server to Amazon S3. Keep the applications on the NFS server.
- **C.** Deploy Amazon S3 File Gateway on premises. Mount its NFS share on the application servers and store the files as objects in Amazon S3.
- **D.** Deploy Amazon S3 File Gateway on premises. Copy the files from the existing NFS server to the gateway share each night with a cron job.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

S3 File Gateway presents an NFS share that stores files as objects in S3 and keeps a local cache of recently used data for low-latency access. The applications keep using NFS with no code changes.
- A: The applications cannot be changed, so calling the S3 API directly is not possible.
- B: DataSync copies data well, but the company keeps running the NFS server and the data in S3 is up to an hour old.
- D: The applications would still write to the old NFS server, and the nightly copy job adds work and delay.
</details>

## Question #383

A company is moving Windows file servers that hold department shares to AWS. Users access the shares over SMB with their Active Directory accounts and NTFS permissions. The shares must stay available if an Availability Zone fails. About 2,000 employees use the shares every day, and the company wants AWS to manage the file servers. Which combination of steps will meet these requirements? (Select TWO.)

- **A.** Deploy Amazon FSx for Windows File Server with the Multi-AZ deployment type.
- **B.** Create an Amazon EFS file system and mount it on the users' Windows computers.
- **C.** Deploy Amazon FSx for Lustre and share the file system with the users over SMB. Join the file system to Active Directory.
- **D.** Join the file system to the company's Active Directory domain to keep users' existing permissions.
- **E.** Deploy Amazon FSx for Windows File Server with the Single-AZ deployment type in two zones. Copy changes between them.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, D

- A (correct): The Multi-AZ deployment keeps a standby file server in another zone and fails over automatically.
- B: Amazon EFS uses NFS and is not supported on Windows clients.
- C: FSx for Lustre is a Linux file system for high performance computing and does not serve SMB shares.
- D (correct): Joining Active Directory lets users sign in with their accounts and keeps NTFS permissions on the shares.
- E: Two separate file systems need custom replication and a manual switch, and users would see two different shares.
</details>

## Question #384

A media company stores rendered frames on an Amazon EFS file system that many Linux instances share. Most of the day the file system is almost idle, but during a few unpredictable bursts each week, hundreds of instances read the data at once and throughput hits a limit. The company wants throughput to follow these bursts automatically, without provisioning for the peak. Which solution will meet these requirements?

- **A.** Switch the file system to EFS One Zone storage to raise its maximum throughput for each client.
- **B.** Switch the EFS file system to Elastic throughput mode to allow throughput to follow the bursts.
- **C.** Switch the EFS file system to Provisioned throughput mode with throughput set for the largest burst.
- **D.** Add more data to the EFS file system to raise its baseline throughput in Bursting throughput mode.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Elastic throughput scales throughput up and down automatically with the workload and charges for what is used, which suits rare and unpredictable bursts.
- A: One Zone storage changes durability and price. It does not make throughput follow the workload.
- C: Provisioned throughput would charge for the peak level all week, even while the file system is idle.
- D: Storing extra data only to gain throughput adds storage cost and may still fall short during bursts.
</details>

## Question #385

A company is moving an in-memory analytics database to Amazon EC2. The database needs 512 GiB of RAM to keep its working set in memory, but its CPU usage stays modest, around 20% of 16 vCPUs during tests on a general purpose instance. The company wants the best price for this workload profile. Which solution will meet these requirements?

- **A.** Use a compute optimized EC2 instance from the C family with at least 512 GiB of memory.
- **B.** Use a storage optimized EC2 instance from the I family and rely on its NVMe instance store as memory.
- **C.** Use a general purpose EC2 instance from the M family with at least 512 GiB of memory.
- **D.** Use a memory optimized EC2 instance from the R family with at least 512 GiB of memory.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Memory optimized instances have more memory for each vCPU than the other families listed, so the workload gets its 512 GiB while paying for the least unused CPU.
- A: Compute optimized instances have the least memory for each vCPU, so reaching 512 GiB means paying for far more CPU than needed.
- B: Instance store is disk storage, not memory. The working set would not stay in RAM.
- C: General purpose instances have a balanced ratio, so 512 GiB comes with more vCPUs than this workload uses.
</details>

## Question #386

A company runs a nightly batch job that encodes video files on Amazon EC2. The job is limited by CPU, uses little memory, and must finish within a 4-hour window. Testing shows that the work is spread evenly across all vCPUs. The company currently uses general purpose instances and wants to lower cost while it meets the window. Which solution will meet these requirements MOST cost-effectively?

- **A.** Run the job on memory optimized R family EC2 instances, which give more memory for each vCPU.
- **B.** Run the job on compute optimized C family EC2 instances, which give more vCPU performance for each dollar.
- **C.** Run the job on burstable T family EC2 instances in standard mode, which cost less for each hour.
- **D.** Run the job on storage optimized I family EC2 instances, which have fast local NVMe storage.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Compute optimized instances are built for CPU-bound work such as encoding and give the best price for each unit of compute.
- A: Extra memory adds cost that a job with low memory use does not need.
- C: Burstable instances run out of CPU credits under sustained load, which would slow the job and risk missing the window.
- D: Local storage performance is not the limit here, so this pays for the wrong resource.
</details>

## Question #387

A CPU-heavy AWS Lambda function resizes images. It is configured with 512 MB of memory, uses about 200 MB, and takes 9 seconds for each image. Users say that results are too slow, and the team is surprised that the function seems slow even though it does not use all of its memory. What should a solutions architect do to meet these requirements?

- **A.** Lower the Lambda memory setting of the function to 256 MB, because the function uses only 200 MB.
- **B.** Increase the function's memory setting. Lambda gives a function more CPU power as its memory grows.
- **C.** Turn on Lambda provisioned concurrency for the function to give each invocation a dedicated CPU core while it runs.
- **D.** Increase the Lambda function's timeout to 15 minutes to give the function more time to finish.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Lambda gives more CPU to functions with more memory. A CPU-bound function runs faster at a higher memory setting, often for a similar total cost.
- A: Less memory also means less CPU, which would make the function slower.
- C: Provisioned concurrency removes cold starts. It does not add CPU power to each invocation.
- D: A longer timeout lets a slow function run longer. It does not make it faster.
</details>

## Question #388

A pharmaceutical company runs thousands of containerized simulation jobs each week. The jobs vary from minutes to hours, can be interrupted and restarted, and arrive in large bursts. The company wants a managed service that queues the jobs, chooses instance types, scales compute up and down, and uses Spot Instances where possible. Which solution will meet these requirements with the LEAST operational overhead?

- **A.** Run the jobs as tasks in an Amazon ECS cluster on EC2 Spot capacity. Start each task from a script.
- **B.** Submit the jobs to AWS Batch with a managed compute environment that uses Spot Instances.
- **C.** Run each job as an AWS Lambda function invoked from an Amazon SQS queue that holds the job requests.
- **D.** Run the jobs on an Auto Scaling group of Spot Instances that a custom scheduler on another EC2 instance manages.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

AWS Batch queues jobs, picks instance types, scales a managed compute environment, and can use Spot Instances, with no scheduler for the company to build.
- A: ECS runs the containers, but the company would build the job queue and the scheduling scripts.
- C: Jobs that run for hours exceed the maximum timeout of a Lambda function.
- D: The company would build and run its own scheduler and scaling logic.
</details>

## Question #389

A company stores 50 TB of clickstream data in Amazon S3 and wants to run Apache Spark jobs that join and aggregate the data each night. The data science team already has Spark code and wants to keep using open source frameworks. The jobs need dozens of nodes for a few hours each night. Which solution will meet these requirements?

- **A.** Run the Spark jobs on one large Amazon EC2 instance with enough memory to hold the joined data. Keep the instance running all day for other jobs.
- **B.** Load the data into Amazon RDS for PostgreSQL each night and rewrite the Spark jobs as SQL queries.
- **C.** Run the Spark jobs on an Amazon EMR cluster that reads the data from Amazon S3, and end the cluster when the jobs finish.
- **D.** Run the Spark jobs as AWS Lambda functions that each process one S3 object.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

EMR runs Spark on a managed cluster that reads directly from S3 and can scale to dozens of nodes, and a short-lived cluster costs nothing between runs.
- A: One instance cannot match a cluster for 50 TB, and running all day wastes money.
- B: A relational database is not built for nightly scans of 50 TB, and the existing Spark code would be thrown away.
- D: Functions that each process one S3 object cannot join and aggregate 50 TB across objects. That work needs a Spark cluster.
</details>

## Question #390

A trading application runs on Amazon EC2 instances that an Auto Scaling group manages. Every weekday, load rises sharply at 9:00 AM when markets open, and new instances take 8 minutes to boot and warm up. Target tracking adds capacity only after CPU rises, so the first minutes of each day are slow. The daily pattern has been the same for months. Which solution will meet these requirements?

- **A.** Increase the health check grace period of the Auto Scaling group to give new instances more time to warm up.
- **B.** Add a predictive scaling policy that forecasts the daily load and launches instances ahead of the rise.
- **C.** Lower the target value of the target tracking policy from 60% to 20% CPU utilization for the whole day.
- **D.** Add a step scaling policy that adds more instances when CPU utilization rises above 80%.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Predictive scaling learns the repeating daily pattern and launches capacity before the expected rise, so warm instances are ready at 9:00 AM.
- A: The grace period delays health checks. It does not launch instances earlier.
- C: A lower target keeps extra instances running all day, and the rise still starts before new capacity is ready.
- D: Step scaling still reacts after CPU rises, so the 8-minute boot delay remains.
</details>

## Question #391

An API on Amazon API Gateway calls a Java AWS Lambda function. Most requests are fast, but after quiet periods, some users wait several seconds while new execution environments initialize the Java runtime and load frameworks. The function receives steady traffic of about 100 concurrent requests during business hours. The company must not rewrite the function in another language. Which solution will meet these requirements with the LEAST latency?

- **A.** Increase the timeout of the Lambda function to 5 minutes for business hours. Set it back to 30 seconds each evening.
- **B.** Configure provisioned concurrency of about 100 for the Lambda function during business hours. Schedule the setting with Application Auto Scaling.
- **C.** Increase the reserved concurrency of the Lambda function to 100 for business hours. Remove the limit after business hours.
- **D.** Move the Lambda function into a VPC with interface endpoints for the services it calls. Turn on private DNS for each endpoint.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Provisioned concurrency keeps the configured number of environments initialized and ready, so requests do not wait for the runtime and frameworks to start.
- A: A longer timeout does not remove the startup delay.
- C: Reserved concurrency guarantees and limits capacity, but the environments still start cold.
- D: VPC placement does not keep environments warm, so the cold starts remain.
</details>

## Question #392

A research group runs a tightly coupled computational fluid dynamics application on 64 Amazon EC2 instances. The nodes exchange messages constantly through MPI, and performance is limited by network latency between instances. The group wants the lowest possible latency and highest throughput between nodes. The MPI library that the group uses supports the instance types that it plans to use. Which combination of steps will meet these requirements? (Select TWO.)

- **A.** Use a cluster placement group in one Availability Zone for the EC2 instances.
- **B.** Put the instances behind a Network Load Balancer that sends the MPI traffic between nodes.
- **C.** Launch the EC2 instances in a partition placement group with one instance in each partition.
- **D.** Use instance types that support Elastic Fabric Adapter (EFA). Attach an EFA to each instance.
- **E.** Use a spread placement group across three Availability Zones for the EC2 instances.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, D

- A (correct): A cluster placement group packs instances close together in one zone for low latency and high throughput between them.
- B: MPI nodes talk directly to each other. A load balancer adds a hop and latency.
- C: Partition groups separate instances for fault isolation, which works against low latency.
- D (correct): EFA bypasses the operating system network stack for MPI traffic, which lowers latency for tightly coupled HPC.
- E: Spreading instances across zones raises latency between them.
</details>

## Question #393

A gaming company's player profile service reads items from an Amazon DynamoDB table thousands of times each second. Most reads are for the same popular profiles and can be eventually consistent. Read latency is single-digit milliseconds today, but a new feature needs response times in microseconds without changing the data model. Which solution will meet these requirements with the LEAST latency?

- **A.** Use strongly consistent DynamoDB reads for the popular profiles to get the latest data faster. Keep the current item layout.
- **B.** Add a DynamoDB global secondary index on the profile ID to serve the popular profiles. Query the index for each profile read.
- **C.** Add a DynamoDB Accelerator (DAX) cluster and point the service's DynamoDB client at it.
- **D.** Switch the DynamoDB table to on-demand capacity mode, which removes read throttling.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

DAX is an in-memory cache for DynamoDB that serves eventually consistent reads in microseconds and uses the same API, so the data model does not change.
- A: Strongly consistent reads are not faster, and they cost more read capacity.
- B: An index on the same key adds cost and still reads from DynamoDB in milliseconds.
- D: On-demand mode changes billing and capacity, not the single-digit millisecond read latency.
</details>

## Question #394

A company is launching a new mobile game. It has no idea how many players will join, traffic could swing from a few requests to tens of thousands each second within minutes, and long quiet periods are likely. The game stores player state in a new Amazon DynamoDB table, and the small team does not want to plan or adjust capacity. Which solution will meet these requirements with the LEAST operational overhead?

- **A.** Create the DynamoDB table in provisioned capacity mode and change the capacity with a scheduled AWS Lambda function.
- **B.** Create the DynamoDB table in on-demand capacity mode to allow traffic to change without capacity planning.
- **C.** Create the DynamoDB table in provisioned capacity mode with auto scaling between 5 and 40,000 units. Set the target utilization to 70%.
- **D.** Create the DynamoDB table in provisioned capacity mode with enough capacity for the highest expected peak. Lower the capacity after launch if it is not needed.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

On-demand mode scales with traffic and charges per request, with no capacity to plan or adjust, which suits an unknown and spiky workload. A very sharp launch spike can still throttle a new table unless it is pre-warmed.
- A: A schedule cannot follow traffic that is unknown, and the team would maintain the function.
- C: Auto scaling reacts to traffic over minutes and may throttle sudden spikes, and the team must still choose the limits.
- D: Paying for peak capacity during long quiet periods wastes money, and the peak is unknown.
</details>

## Question #395

A company's web application uses an Amazon Aurora MySQL DB cluster with one writer and no replicas. Read traffic grows during the day and is now 90% of all queries, and the writer's CPU reaches 85% at peak. The application can send reads and writes to different endpoints. The company wants read capacity that grows and shrinks with demand. Which combination of steps will meet these requirements? (Select TWO.)

- **A.** Create cross-Region read replicas in two other Regions for the read queries. Send the writes to the primary cluster.
- **B.** Send the application's read queries to the Aurora cluster endpoint, which spreads them across replicas.
- **C.** Send the application's read queries to the Aurora cluster's reader endpoint.
- **D.** Scale the Aurora writer instance up to a larger instance class during the day. Scale it back down each night.
- **E.** Configure Aurora Auto Scaling to add and remove Aurora Replicas based on average reader CPU utilization.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C, E

- A: Replicas in other Regions add latency and cost for an application that runs in one Region.
- B: The cluster endpoint always points to the writer, so the reads would stay on the writer.
- C (correct): The reader endpoint spreads connections across the Aurora Replicas, which takes the reads off the writer.
- D: A larger writer helps for a while, but it does not grow and shrink with read demand.
- E (correct): Aurora Auto Scaling adds replicas when reader load rises and removes them when it drops, so read capacity follows demand.
</details>

## Question #396

A retailer wants to analyze 5 years of sales history, about 30 TB, with complex SQL queries that join large tables and aggregate billions of rows. Business analysts run the queries from business intelligence tools throughout the day. The current reporting database is an Amazon RDS for PostgreSQL instance, and these queries take hours. Which solution will meet these requirements?

- **A.** Add five read replicas to the RDS for PostgreSQL instance and spread the analysts' queries across them.
- **B.** Move the data to Amazon ElastiCache and run the analysts' queries from the cache. Keep the RDS database as the source of the data.
- **C.** Move the data to Amazon DynamoDB and run the analysts' queries with PartiQL. Add global secondary indexes for the joins.
- **D.** Load the data into Amazon Redshift and point the business intelligence tools at the data warehouse. Load the sales history into it with AWS DMS.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Redshift is a columnar, massively parallel data warehouse built for complex analytic SQL over terabytes of data, and it works with common business intelligence tools.
- A: Replicas spread the load, but each replica is still a row-based database that scans billions of rows slowly.
- B: ElastiCache is an in-memory cache, not an analytic database for 30 TB of history.
- C: DynamoDB is built for key-value access, not for joins and large aggregations.
</details>

## Question #397

A mobile game must show a real-time leaderboard of the top 100 players out of 10 million, updated as scores change thousands of times each second. The current solution sorts scores in an Amazon RDS table on every request, which is slow and loads the database heavily. Players expect their rank to update within a second of a new score. Which solution will meet these requirements?

- **A.** Keep the scores in an Amazon ElastiCache (Redis OSS) sorted set. Read the top 100 entries from it.
- **B.** Add an index on the score column of the RDS table. Run the sort query on a read replica.
- **C.** Store the scores in Amazon S3. Query the top 100 players with Amazon Athena on each request.
- **D.** Keep the scores in an Amazon ElastiCache (Memcached) cluster. Sort them in the application on every request.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Sorted sets keep members ordered by score in memory, so updates and top-N reads are fast at very high rates.
- B: An index helps, but a relational database still does far more work per request than an in-memory sorted set at this rate.
- C: Athena scans data in S3 and takes seconds per query, which is too slow for a real-time leaderboard.
- D: Memcached stores simple values with no sorting, so the application would still sort millions of scores on every request.
</details>

## Question #398

A company runs an online transaction processing (OLTP) database on Amazon RDS for MySQL with General Purpose SSD storage. The database has steady I/O-intensive traffic around the clock, and latency becomes inconsistent when burst credits run out. The company needs consistent, predictable storage performance at a known IOPS level. The workload needs about 20,000 IOPS at its peak. Which solution will meet these requirements?

- **A.** Turn on Multi-AZ for the RDS DB instance to double the storage IOPS. Keep General Purpose SSD storage.
- **B.** Add an RDS read replica and send half of the write traffic to the replica. Keep General Purpose SSD storage on both instances.
- **C.** Change the RDS DB instance storage to magnetic storage, which does not use a burst credit balance that can run out.
- **D.** Change the RDS DB instance storage to Provisioned IOPS SSD and set the IOPS that the workload needs.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Provisioned IOPS storage delivers the configured IOPS consistently, which suits I/O-intensive OLTP workloads that need predictable performance.
- A: The Multi-AZ standby is for failover and does not add IOPS for the primary.
- B: Read replicas cannot accept writes.
- C: Magnetic storage is a previous-generation option with much lower performance.
</details>

## Question #399

A company is moving a 4 TB Oracle database from its data center to Amazon Aurora PostgreSQL to reduce licensing costs. The database has stored procedures and Oracle-specific SQL. The application must keep running during the migration with only a short cutover window at the end. The company wants to use AWS services for both the conversion and the data copy. Which combination of steps will meet these requirements? (Select TWO.)

- **A.** Use AWS DataSync to copy the Oracle data files to Amazon S3. Attach the files to the Aurora PostgreSQL cluster.
- **B.** Use AWS DMS with a full load only task. Stop the application for the whole copy.
- **C.** Convert the schema and code objects to PostgreSQL with AWS DMS Schema Conversion and fix the items that it flags.
- **D.** Copy the data with AWS Database Migration Service (AWS DMS) in full load and change data capture (CDC) mode to keep it in sync.
- **E.** Export the Oracle database with Oracle Data Pump and restore the export directly into the Aurora PostgreSQL cluster.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C, D

- A: Oracle data files cannot be attached to a PostgreSQL database.
- B: A full load alone means the application must stop during the copy, which is far longer than a short cutover window.
- C (correct): A heterogeneous migration needs the schema and code converted. DMS Schema Conversion converts most objects and reports the ones that need manual changes.
- D (correct): A full load with CDC copies the existing data and then applies ongoing changes, so the application keeps running until a short cutover.
- E: Data Pump is an Oracle format that PostgreSQL cannot import.
</details>

## Question #400

A social network wants to recommend new connections by finding friends of friends who share interests and live nearby. The data has hundreds of millions of people, interests, and places, linked by billions of relationships. Queries that walk several levels of relationships take minutes in the current relational database because of many self-joins, and they must return in milliseconds. Which solution will meet these requirements?

- **A.** Store the data in Amazon Neptune and query the relationships with a graph query language such as openCypher or Gremlin.
- **B.** Store the data in Amazon Redshift and run the multi-level joins as scheduled queries each night.
- **C.** Keep the data in Amazon RDS for MySQL. Add indexes on every foreign key column that the joins use.
- **D.** Store the data in Amazon DynamoDB with one item for each relationship, and walk the levels with repeated queries in the application.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Neptune is a graph database built to store relationships and traverse them quickly, so multi-level friend-of-friend queries return in milliseconds.
- B: Redshift is built for analytics, and nightly results are not interactive recommendations.
- C: Indexes help single joins, but deep traversals still need many self-joins that grow slower as the data grows.
- D: The application would issue many round trips for each level and assemble the graph itself, which is slow and complex.
</details>

## Question #401

A company runs a self-managed MongoDB replica set on three Amazon EC2 instances for a product catalog. The team spends a lot of time on patching, backups, and replacing failed nodes. The company wants a managed database that works with its existing MongoDB drivers and queries, with storage that grows automatically. Which solution will meet these requirements with the LEAST operational overhead?

- **A.** Keep MongoDB on EC2, and automate the maintenance with AWS Systems Manager Patch Manager and AWS Backup plans for the instances.
- **B.** Migrate the data to Amazon RDS for PostgreSQL and store each catalog document in a JSONB column.
- **C.** Migrate the data to Amazon DocumentDB (with MongoDB compatibility) and point the application at the cluster endpoint.
- **D.** Migrate the data to Amazon DynamoDB and rewrite the catalog queries with the DynamoDB API.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

DocumentDB is a managed document database that supports MongoDB drivers and query APIs, with automatic storage growth, backups, and replica failover.
- A: Automation helps, but the team still runs and repairs the database nodes itself.
- B: This changes the database engine and the queries, which means a rewrite.
- D: DynamoDB is a different API, so the application would be rewritten.
</details>

## Question #402

An IoT platform writes device readings to an Amazon DynamoDB table in provisioned mode. The partition key is the date, and the sort key is the device ID. The table has far more write capacity than the total traffic needs, yet many writes are throttled every day while most of the capacity goes unused. What is the MOST likely cause of this issue?

- **A.** All writes for the current day share one partition key value, so DynamoDB sends them to one partition and they exceed that partition's throughput.
- **B.** The table has no global secondary index on the device ID attribute, so DynamoDB throttles the device writes until a matching index is created.
- **C.** The DynamoDB table's provisioned write capacity is too low for the total write traffic of the devices each day.
- **D.** DynamoDB Streams is not turned on, so writes are throttled while the table tracks the changes.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

A partition key with very few values sends all of the day's writes to the same partition. That partition hits its own limit while the rest of the table's capacity sits idle.
- B: A global secondary index is not required for writes, and a throttled index would affect writes only if it existed.
- C: The table has more capacity than the total traffic needs, so the total is not the problem.
- D: Streams is optional and has no effect on write throttling when it is turned off.
</details>

## Question #403

A company runs the same web application in us-east-1 and ap-southeast-2, each behind its own Application Load Balancer. Users are spread around the world. Each user must be sent to the Region that gives the fastest response for that user, and traffic must move away from a Region whose load balancer becomes unhealthy. Which solution will meet these requirements?

- **A.** Create an Amazon Route 53 simple record that returns both load balancer DNS names for the client to choose from.
- **B.** Create Amazon Route 53 geolocation records that send users from each continent to the closer of the two Regions.
- **C.** Create Amazon Route 53 weighted records that split traffic evenly between the two load balancers.
- **D.** Create Amazon Route 53 latency-based records for the two load balancers with health checks turned on.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Latency-based routing answers with the Region that has the lowest measured network latency for each user, and health checks remove an unhealthy Region from the answers.
- A: A simple record has no health checks, and clients do not pick the faster Region.
- B: Geography is not the same as network latency, so some users would be sent to the slower Region.
- C: An even split sends half of the users to the slower Region.
</details>

## Question #404

A company has 45 VPCs across several accounts in one Region and connects them to two on-premises data centers through AWS Site-to-Site VPN. It manages hundreds of VPC peering connections and route table entries today, and every new VPC needs new peering connections to all of the others. The company expects to add 20 more VPCs this year. Which solution will meet these requirements with the LEAST operational overhead?

- **A.** Create an AWS Transit Gateway, share it with the accounts through AWS Resource Access Manager. Attach every VPC and VPN connection to it.
- **B.** Keep VPC peering. Create the new peering connections and route table entries with an AWS CloudFormation template for each new VPC that is added.
- **C.** Merge all workloads into one large VPC with many subnets to remove the need for peering.
- **D.** Create a transit VPC with virtual router appliances on Amazon EC2 instances that every VPC connects to through VPN.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

A transit gateway is a regional hub. Each VPC and VPN connects once, and routing between them is managed in the transit gateway route tables instead of in a full mesh of peering connections.
- B: Templates help, but the number of peering connections still grows with every VPC, and peering is not transitive for the VPN.
- C: Merging accounts' workloads into one VPC breaks account isolation and is a large migration.
- D: The company would run, patch, and scale the router instances itself.
</details>

## Question #405

A company moves several terabytes between its data center and a VPC every day and needs consistent bandwidth and latency that the internet cannot provide. If the primary dedicated connection fails, traffic must keep flowing, even at lower performance, and the company wants to avoid paying for a second dedicated circuit. Which combination of steps will meet these requirements? (Select TWO.)

- **A.** Create an AWS Client VPN endpoint as the backup path for the data center's servers. Install the client software on each server.
- **B.** Add AWS Site-to-Site VPN to the same virtual private gateway as a backup path for the Direct Connect connection.
- **C.** Turn on S3 Transfer Acceleration for the daily transfers to give them a second network path. Use the accelerate endpoint for each transfer.
- **D.** Order a second AWS Direct Connect dedicated connection at another Direct Connect location as the backup path.
- **E.** Order an AWS Direct Connect dedicated connection and create a private virtual interface to the VPC.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B, E

- A: Client VPN connects individual users and devices, not a data center network.
- B (correct): A VPN over the internet is a low-cost backup that takes over through BGP routing if the Direct Connect link fails.
- C: Transfer Acceleration applies only to Amazon S3 transfers, not to traffic into a VPC.
- D: A second dedicated connection gives the best resilience, but the company wants to avoid paying for a second circuit.
- E (correct): Direct Connect provides a private, dedicated link with consistent bandwidth and latency for daily bulk transfers.
</details>

## Question #406

A company's VPC uses the 10.0.0.0/24 CIDR block, and its subnets have almost run out of private IPv4 addresses as the company adds containers that each get their own address. The VPC is peered with other VPCs that use 10.1.0.0/16 and 10.2.0.0/16. The company needs many more addresses without recreating the VPC or moving existing workloads. What should a solutions architect do to meet these requirements?

- **A.** Change the VPC's primary CIDR block from 10.0.0.0/24 to 10.0.0.0/16 to make the existing subnets larger.
- **B.** Add a secondary IPv4 CIDR block of 10.1.0.0/16 to match the peered VPC and create new subnets in it.
- **C.** Add a secondary IPv4 CIDR block, such as 10.3.0.0/16, that no peered VPC uses. Create new subnets in it.
- **D.** Create a new VPC with a larger CIDR block. Connect it to the old VPC with VPC peering to share the extra IP addresses with it.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

A VPC can take secondary IPv4 CIDR blocks, and new subnets in a non-overlapping block add addresses without touching existing workloads or peering.
- A: A VPC's primary CIDR block cannot be changed after the VPC is created.
- B: Overlapping CIDR blocks break routing to the peered VPC and are not allowed with an active peering connection.
- D: A peered VPC does not share its addresses, and workloads would have to move to it.
</details>

## Question #407

A financial data provider streams market prices over a custom TCP protocol to thousands of clients. The service must handle millions of new connections each second during market opens, add as little latency as possible, and keep the clients' source IP addresses visible to the servers. The servers run on Amazon EC2 instances in three Availability Zones. Which solution will meet these requirements?

- **A.** Use an Amazon CloudFront distribution with the servers as a custom origin. Turn off caching for the stream paths.
- **B.** Use an Application Load Balancer with HTTPS listeners in front of the servers. Turn on cross-zone load balancing.
- **C.** Use a Gateway Load Balancer to spread the TCP connections across the servers. Register the servers as targets of the load balancer.
- **D.** Use a Network Load Balancer with TCP listeners in front of the servers. Register the servers as targets.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

A Network Load Balancer works at layer 4, handles millions of requests each second with very low latency, and can preserve the client source IP address.
- A: CloudFront delivers HTTP content. It does not proxy a custom TCP streaming protocol.
- B: An Application Load Balancer handles HTTP and HTTPS at layer 7, not a custom TCP protocol, and it adds more processing time.
- C: A Gateway Load Balancer is for deploying network appliances such as firewalls, not for serving clients.
</details>

## Question #408

A factory runs a control application that must respond to machines on the factory floor within a few milliseconds. Local regulations also require production data to stay on site. The company wants to use the same AWS services, APIs, and tools that it uses in the cloud and to have AWS manage the hardware. Which solution will meet these requirements?

- **A.** Run the application on servers that the company buys and manages in the factory. Send copies of the data to Amazon S3.
- **B.** Install AWS Outposts in the factory and run the application on Amazon EC2 instances on the Outpost.
- **C.** Run the application in an AWS Wavelength Zone of the factory's mobile carrier.
- **D.** Run the application on Amazon EC2 in the nearest AWS Region and connect the factory with AWS Direct Connect.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Outposts brings AWS-managed infrastructure and the same AWS APIs on premises, so the application runs next to the machines and the data stays on site.
- A: The company would manage its own hardware and lose the AWS APIs and tools that it wants.
- C: Wavelength Zones sit in carrier networks, not in the factory, so data still leaves the site.
- D: A Region adds network latency that can exceed a few milliseconds, and the data would leave the site.
</details>

## Question #409

A company must inspect all traffic that enters its VPCs from the internet with a third-party firewall appliance from AWS Marketplace. The appliances must scale out with traffic, be highly available across Availability Zones, and be transparent to the applications behind them. The security team wants to run the appliances in one central inspection VPC. Which solution will meet these requirements?

- **A.** Deploy the appliances behind an Application Load Balancer. Add a listener rule for each application.
- **B.** Deploy one appliance in each VPC. Set it as the default route in each public subnet's route table.
- **C.** Deploy the appliances behind a Network Load Balancer. Point the applications' DNS names at the load balancer.
- **D.** Deploy the appliances behind a Gateway Load Balancer. Route inbound traffic through Gateway Load Balancer endpoints.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

A Gateway Load Balancer spreads traffic across a fleet of appliances, keeps flows on the same appliance, and is inserted transparently through routing with its endpoints.
- A: An Application Load Balancer handles HTTP requests only and cannot pass all traffic through a firewall fleet.
- B: One appliance in each VPC does not scale with traffic and fails if its instance or zone fails.
- C: A Network Load Balancer changes the destination of traffic and does not insert appliances transparently in the routing path.
</details>

## Question #410

A weather service exposes a REST API on Amazon API Gateway that calls an AWS Lambda function, which queries a database. Most requests ask for the same forecast for the same city, and forecasts change every 10 minutes. The database is overloaded at peak times, and responses are slow. The company wants to reduce the load on the database without changing the API. Which solution will meet these requirements?

- **A.** Increase the memory of the Lambda function to make each database query run faster and return the forecast sooner.
- **B.** Add an Amazon SQS queue between API Gateway and the Lambda function to smooth out the requests.
- **C.** Turn on API Gateway caching for the stage, with the city in the cache key and a TTL of up to 10 minutes.
- **D.** Turn on API Gateway throttling for the stage to limit the number of requests that reach the database.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

The stage cache answers repeated requests without calling the function or the database. Caching by city with a TTL that matches the forecast interval keeps answers fresh.
- A: More memory may speed up the function a little, but the database still answers every repeated request.
- B: A queue makes the API asynchronous, so callers would not get the forecast in the response.
- D: Throttling protects the database by rejecting requests, which makes the experience worse instead of faster.
</details>

## Question #411

A company builds an augmented reality app for phones on a 5G mobile network. Parts of the app must run on servers with single-digit millisecond latency to the phones, and the company wants to use Amazon EC2 and the usual AWS tools. The mobile carrier is an AWS partner. The app's other components can stay in the nearest AWS Region. Which solution will meet these requirements?

- **A.** Deploy the latency-sensitive parts on EC2 instances in an AWS Wavelength Zone in the carrier's network. Keep the other components in the parent Region.
- **B.** Deploy the latency-sensitive parts on AWS Lambda functions behind an Amazon CloudFront distribution.
- **C.** Deploy the latency-sensitive parts on EC2 instances in a cluster placement group in the nearest Region. Use instance types with enhanced networking.
- **D.** Deploy the latency-sensitive parts on EC2 instances in the AWS Region nearest to most users. Use the largest instance size for the lowest latency.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Wavelength Zones place AWS compute at the edge of the carrier's network, so traffic from phones reaches the application without leaving the mobile network.
- B: CloudFront speeds up web content, but compute in a Region still sits far from the 5G network.
- C: A placement group lowers latency between instances, not between phones and the Region.
- D: Traffic from phones must cross the internet to reach a Region, which adds latency.
</details>

## Question #412

A company collects JSON events from thousands of devices and must land them in Amazon S3 within a few minutes for analysis with Amazon Athena. The analysts want the data in Apache Parquet format to reduce the amount of data that each query scans. The company does not want to write or run conversion code. Which solution will meet these requirements with the LEAST operational overhead?

- **A.** Send the events to Amazon Data Firehose with record format conversion to Parquet, using a schema from the AWS Glue Data Catalog.
- **B.** Send the events to Amazon SQS. Have an AWS Lambda function batch the messages and write Parquet files to Amazon S3.
- **C.** Send the events to Amazon Kinesis Data Streams. Run a fleet of Amazon EC2 consumers that write Parquet files to Amazon S3.
- **D.** Send the events to Amazon Data Firehose in JSON format. Run an AWS Glue job each hour that converts the new files to Parquet.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Firehose buffers the stream, converts JSON to Parquet with the schema from the Data Catalog, and delivers files to S3, with no code for the company to write or run.
- B: The company would write and maintain the batching and conversion code.
- C: The company would write and run the consumer code and servers.
- D: This works, but it adds an hourly job to maintain and delays the Parquet data beyond a few minutes.
</details>

## Question #413

Analysts query 3 years of CSV sales data in Amazon S3 with Amazon Athena. Almost every query filters on a date range of a few days, but each query scans the whole dataset, which is slow. The company wants faster queries that scan less data, and the data lands in S3 as new CSV files every day. Which combination of steps will meet these requirements? (Select TWO.)

- **A.** Compress the CSV files with gzip but keep them in the same flat layout in Amazon S3.
- **B.** Use an AWS Glue ETL job to convert the CSV files to a columnar format such as Apache Parquet.
- **C.** Move the data to S3 Glacier Flexible Retrieval to reduce the cost of each query.
- **D.** Run the queries on a larger Athena workgroup to scan the CSV files faster. Increase the query timeout for each analyst.
- **E.** Store the converted data in Amazon S3 partitioned by date. Register the partitions in the AWS Glue Data Catalog.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B, E

- A: Compression reduces the bytes read, but Athena still reads every file and every column.
- B (correct): Columnar formats let Athena read only the columns that a query needs, which cuts scanned data and speeds up queries.
- C: Athena cannot query objects in Glacier Flexible Retrieval without a restore first.
- D: Workgroups manage settings and costs. They do not reduce the data that a query scans.
- E (correct): Date partitions let Athena skip every partition outside the query's date range.
</details>

## Question #414

A security team stores VPC flow logs and Application Load Balancer access logs in Amazon S3. A few times each month, analysts need to run ad hoc SQL queries over months of logs during an investigation. The team does not want to load the data into a database or manage any servers. Which solution will meet these requirements with the LEAST operational overhead?

- **A.** Define tables for the logs in the AWS Glue Data Catalog and query them in place with Amazon Athena.
- **B.** Define tables for the logs in the AWS Glue Data Catalog. Query them from an Amazon Redshift provisioned cluster that runs all the time.
- **C.** Launch an Amazon EMR cluster with Apache Hive for each investigation and query the logs with HiveQL.
- **D.** Load the logs into an Amazon Redshift provisioned cluster each night and run the queries there.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Athena is serverless and queries data in S3 with standard SQL, and the team pays only for the queries that it runs.
- B: Redshift can query the data in S3 through the catalog, but a cluster that runs all the time is a server to manage and pay for, for a few investigations each month.
- C: An EMR cluster is a set of servers to start, size, and shut down for each investigation.
- D: This loads the data into a database and keeps a cluster running for occasional queries.
</details>

## Question #415

A company is building a data lake in Amazon S3 that several teams query with Amazon Athena. The finance team may see all columns of the sales table, but the marketing team must not see the customer email and phone columns, and some analysts may see only rows for their own country. The company wants to manage these permissions in one place. Which solution will meet these requirements?

- **A.** Register the data lake with AWS Lake Formation. Grant each team access to whole tables only.
- **B.** Register the data lake with AWS Lake Formation and grant table, column, and row-level permissions to each team.
- **C.** Write S3 bucket policies that deny the marketing team access to the objects that hold the email and phone columns.
- **D.** Create a separate copy of the sales table in Amazon S3 for each team with the hidden columns removed.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Lake Formation manages fine-grained permissions on Data Catalog tables, including column and row filters, and Athena enforces them, all in one place.
- A: Table-level grants would show the marketing team the email and phone columns, and they cannot limit analysts to their own country's rows.
- C: Columns are not stored as separate objects, so bucket policies cannot hide individual columns.
- D: Copies multiply storage and quickly fall out of sync, and they are hard to manage for row-level rules.
</details>

## Question #416

Business users want interactive dashboards with charts of daily sales and inventory, built on data in Amazon Athena and Amazon Redshift. The dashboards must refresh on a schedule, be shared with hundreds of users who do not have AWS accounts, and need no servers for the company to manage. Which solution will meet these requirements?

- **A.** Build the dashboards in AWS Quick Sight, connect them to Athena and Redshift. Share them with the users.
- **B.** Run an open source dashboard tool on Amazon EC2 instances. Give the users a shared sign-in.
- **C.** Export the data to CSV files in Amazon S3 each day, and email the files to the users to build their own charts.
- **D.** Build the dashboards in Amazon Managed Grafana and give each business user an IAM user to sign in.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Quick Sight is a managed business intelligence service that connects to Athena and Redshift, refreshes data on a schedule, and shares dashboards with many readers.
- B: The company would manage servers, and a shared sign-in is insecure.
- C: Users would build their own charts by hand, which is not an interactive dashboard.
- D: Managed Grafana focuses on operational metrics, and IAM users for hundreds of business users are hard to manage.
</details>

## Question #417

A company must move 500 TB of files from an on-premises NFS server to Amazon EFS over a 10 Gbps AWS Direct Connect link. The copy must run while the files are still changing, verify data integrity, and finish with a final incremental sync during a short cutover. The team does not want to write copy scripts. Which solution will meet these requirements?

- **A.** Deploy Amazon S3 File Gateway on premises, copy the files to it. Move the data from Amazon S3 to EFS.
- **B.** Mount the EFS file system on premises over Direct Connect. Copy the files with rsync from a cron job on a server until the cutover.
- **C.** Deploy an AWS DataSync agent on premises. Run a task from the NFS share to the EFS file system, with incremental runs until cutover.
- **D.** Use AWS Transfer Family to create an SFTP endpoint for EFS, and upload the files over SFTP from the NFS server.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

DataSync moves data online from NFS to EFS, uses the network efficiently, verifies integrity, and copies only changed files on later runs, with no scripts to write.
- A: This adds an extra copy through S3 and another step to reach EFS.
- B: rsync works, but the team would write and run the scripts and handle integrity checks and retries itself.
- D: SFTP uploads are slow for 500 TB and need scripts to handle changed files.
</details>

## Question #418

A company runs Apache Kafka on a self-managed cluster in its data center for event streaming between dozens of applications. It is moving those applications to AWS. The applications use Kafka client libraries and topics that the teams want to keep, and the company no longer wants to run Kafka brokers and ZooKeeper nodes itself. Which solution will meet these requirements in the MOST operationally efficient way?

- **A.** Install Apache Kafka on Amazon EC2 instances in three Availability Zones and move the topics to them.
- **B.** Move the topics to Amazon MSK clusters. Point the existing Kafka clients at the MSK brokers.
- **C.** Migrate the topics to Amazon SQS queues and change each application to use the SQS API.
- **D.** Migrate the topics to Amazon Kinesis Data Streams and change each application to use the Kinesis client library.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

MSK runs Apache Kafka as a managed service, so the applications keep their Kafka clients and topics while AWS runs the brokers.
- A: The company would still run and patch the Kafka brokers.
- C: SQS is a queue, not a Kafka stream, and every application would change.
- D: Kinesis has a different API, so every application would change.
</details>

## Question #419

A marketing team wants a copy of opportunity and account data from Salesforce in Amazon S3 every hour for analysis. The transfer must be encrypted and must not cross the public internet where possible. The team has no developers and wants to set this up in the console. About 50,000 records change each day. Which solution will meet these requirements with the LEAST operational overhead?

- **A.** Write an AWS Lambda function that calls the Salesforce API every hour and writes the results to Amazon S3.
- **B.** Export the data from Salesforce by hand each hour and upload the files to Amazon S3 in the console.
- **C.** Run an AWS Glue job every hour with a custom script that reads from the Salesforce API.
- **D.** Create an Amazon AppFlow flow from Salesforce to Amazon S3 that runs every hour.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

AppFlow is a managed integration service that moves data from software as a service (SaaS) applications such as Salesforce to S3 on a schedule, with encryption and no code.
- A: The team has no developers to write and maintain the function.
- B: Hourly manual exports are not practical and are easy to miss.
- C: A custom script needs developers to write and maintain it.
</details>

## Question #420

An online store wants its product search to support full-text search with relevance ranking, misspellings, and filters by brand and price across 20 million products. Searches must return in under 100 milliseconds. Product data lives in Amazon DynamoDB, and the current search uses Scan operations that are slow. Search results may lag behind product changes by a few seconds. Which solution will meet these requirements?

- **A.** Index the product data in Amazon OpenSearch Service and send search queries to the OpenSearch domain. Update the index from DynamoDB Streams.
- **B.** Export the products to Amazon S3 and run the searches with Amazon Athena. Partition the data by brand.
- **C.** Add global secondary indexes on the product name, brand, and price attributes of the DynamoDB table.
- **D.** Cache the full product table in Amazon ElastiCache and scan the cache for matches. Refresh the cache every few minutes.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

OpenSearch Service is built for full-text search with relevance scoring, fuzzy matching, and filtering at low latency over large catalogs.
- B: Athena queries take seconds and do not rank results by relevance.
- C: Secondary indexes support key lookups and sort key ranges, not full-text search with relevance or misspellings.
- D: Scanning 20 million items in a cache for each search is still slow and has no relevance ranking.
</details>

## Question #421

A data engineering team receives new CSV and JSON datasets in Amazon S3 from partners every week. The file layouts sometimes change. Analysts must be able to query each dataset with Amazon Athena soon after it arrives, without the engineers defining every table schema by hand. Each dataset lands under its own prefix in one bucket. Which solution will meet these requirements?

- **A.** Load each new dataset into an Amazon RDS for PostgreSQL database first, where the database engine detects the columns automatically.
- **B.** Schedule an AWS Glue crawler on the S3 locations to infer the schemas and update the AWS Glue Data Catalog tables.
- **C.** Store a JSON schema file next to each dataset in Amazon S3 for Athena to read.
- **D.** Write the CREATE TABLE statement for each new dataset in the Athena query editor when the partner sends it.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

A crawler reads the data, infers the schema, and creates or updates Data Catalog tables, including when the layout changes, so Athena can query new data quickly.
- A: RDS does not detect columns automatically, and loading data first adds work and delay.
- C: Athena reads table definitions from the Data Catalog, not from schema files next to the data.
- D: Writing every schema by hand is exactly the work that the team wants to avoid.
</details>

## Question #422

A company runs a machine learning inference service that classifies images. On general purpose instances, each request takes 2 seconds of CPU time, and the company needs results in under 200 milliseconds at a steady rate of thousands of images each minute. The model framework supports NVIDIA GPUs. The team can change the instance type in the launch template without code changes. Which solution will meet these requirements?

- **A.** Run the inference service on storage optimized EC2 instances with local NVMe storage. Cache the model on the local disk.
- **B.** Run the inference service on accelerated computing EC2 instances with NVIDIA GPUs, such as the G family.
- **C.** Run the inference service on memory optimized EC2 instances with more memory for each vCPU. Load the model into memory at startup.
- **D.** Run the inference service on burstable T family EC2 instances in unlimited mode. Add more instances during peaks.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

GPU instances run the model's parallel math far faster than CPUs, which brings inference time down to the required range at a steady rate.
- A: Fast local storage does not speed up model computation.
- C: More memory does not speed up computation that is limited by CPU.
- D: Unlimited mode lets the instances burst for an extra charge, but each request still runs on a CPU, and adding instances does not make a single request faster.
</details>

## Question #423

A gaming company has a global player base and runs its game API in us-east-1 behind an Application Load Balancer. Players far from the Region see high latency and packet loss over the public internet, and the API uses HTTPS and long-lived WebSocket connections that cannot be cached. The company wants to improve performance without deploying to new Regions. Which solution will meet these requirements?

- **A.** Add an Amazon CloudFront distribution that caches the API responses for 24 hours at edge locations.
- **B.** Add Amazon Route 53 latency-based routing records for the Application Load Balancer. Add health checks for the load balancer.
- **C.** Add an AWS Global Accelerator accelerator with the Application Load Balancer as its endpoint. Give players the accelerator's DNS name.
- **D.** Add S3 Transfer Acceleration to the API endpoint to route traffic through edge locations. Give players the accelerated endpoint name.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Global Accelerator brings player traffic onto the AWS global network at the nearest edge location, which reduces latency and packet loss for dynamic traffic that cannot be cached.
- A: The API responses cannot be cached, so long caching would serve wrong data, and caching does not help WebSocket traffic.
- B: With one Region, latency-based routing has only one answer to give.
- D: Transfer Acceleration works only for Amazon S3 buckets.
</details>

## Question #424

A company stores application log files in Amazon S3. Logs are read often during the first 30 days for troubleshooting, are read only a few times during the next 60 days, and after 90 days are kept only for audits, which can wait up to 2 days for a retrieval. Regulations require the logs to be kept for 7 years and then deleted. Which solution will meet these requirements MOST cost-effectively?

- **A.** Add an S3 Lifecycle rule that moves objects to S3 Glacier Instant Retrieval after 1 day. Expire the objects after 7 years.
- **B.** Add an S3 Lifecycle rule that moves objects to S3 Standard-IA after 30 days and to S3 Glacier Deep Archive after 90 days. Expire the objects after 7 years.
- **C.** Add an S3 Lifecycle rule that moves objects to S3 Standard-IA after 30 days and keeps them there. Expire the objects after 7 years to meet the retention rule.
- **D.** Store all objects in S3 Intelligent-Tiering from the start. Expire the objects after 7 years with an S3 Lifecycle rule.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

The rule matches each access phase to a cheaper class: Standard for active use, Standard-IA for occasional reads, and Deep Archive for audits that can wait up to 2 days. Expiration deletes the logs when the 7 years end.
- A: Moving logs after 1 day adds retrieval charges during the first 30 days when the logs are read often, and Instant Retrieval costs more than Deep Archive for the audit years.
- C: Keeping years of audit data in Standard-IA costs far more than an archive class for data that is almost never read.
- D: Intelligent-Tiering adds a monitoring charge for each object, and automatic tiers alone do not reach the lowest-cost archive class for the audit years.
</details>

## Question #425

A media company stores 2 PB of images in Amazon S3. Some images become popular again months after upload, and the company cannot predict which ones. Each image is larger than 1 MB. When an image is requested, it must load in milliseconds, and the company wants to lower storage costs without building any access tracking itself. Which solution will meet these requirements MOST cost-effectively?

- **A.** Move the images to S3 Glacier Instant Retrieval. Accept the retrieval charge on each request to keep the storage price low.
- **B.** Move the images to S3 Standard-IA. Accept the retrieval charge on each request to keep the storage price low.
- **C.** Move the images to S3 One Zone-IA. Copy any image that becomes popular back to S3 Standard with a scheduled job.
- **D.** Move the images to S3 Intelligent-Tiering. Let it move each object between access tiers based on its own access pattern.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Intelligent-Tiering tracks access for each object and moves it to cheaper tiers when it is not used, then back to the frequent tier when it is, with millisecond access and no retrieval charges.
- A: Instant Retrieval has the highest retrieval charges of the millisecond classes, which hurts for images that become popular again.
- B: Popular images would pay a retrieval charge on every request, which can cost more than Standard for objects that are read often.
- C: The company would build the tracking job that it wants to avoid, and one zone storage risks losing data.
</details>

## Question #426

A research institute publishes a 400 TB climate dataset in Amazon S3 for universities around the world. Download traffic has made data transfer the institute's largest AWS cost. The institute wants the universities, all of which have AWS accounts, to pay for their own downloads while the institute keeps paying for storage. Which solution will meet these requirements?

- **A.** Copy the dataset to a bucket in each university's AWS account with S3 Replication to provide local copies.
- **B.** Turn on Requester Pays for the S3 bucket. Keep allowing anonymous downloads from the universities' websites.
- **C.** Serve the dataset through Amazon CloudFront. Invoice each university for its share of the CloudFront charges.
- **D.** Turn on Requester Pays for the S3 bucket. Have the universities send authenticated requests that acknowledge the charges.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

With Requester Pays, the account that makes the request pays the request and data transfer charges, and the bucket owner keeps paying for storage.
- A: Replication charges the institute for the transfer and multiplies storage across accounts.
- B: Requester Pays does not allow anonymous requests, because AWS must know which account to charge.
- C: CloudFront still bills the institute, and invoicing each university is manual work outside AWS.
</details>

## Question #427

A bank must keep scanned loan documents for 10 years to meet regulations. After the first month, the documents are almost never read. When an auditor does ask for a document, the bank can wait up to 48 hours for it. The bank stores 800 TB today and adds 20 TB each month, and it wants the lowest storage cost. Which solution will meet these requirements MOST cost-effectively?

- **A.** Store the documents in S3 Glacier Instant Retrieval after the first month to provide fast access for audits.
- **B.** Store the documents in S3 Glacier Flexible Retrieval after the first month. Use standard retrievals for audits.
- **C.** Store the documents in S3 Glacier Deep Archive after the first month. Use bulk retrievals for audits.
- **D.** Store the documents in S3 One Zone-IA after the first month. Copy them to a second Region for durability.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Deep Archive is the lowest-cost S3 storage class for data kept for years, and bulk retrievals typically finish within 48 hours at the lowest retrieval price.
- A: Instant Retrieval gives millisecond access that the bank does not need, at a much higher storage price.
- B: Flexible Retrieval costs more to store than Deep Archive, and the bank does not need its faster retrievals.
- D: One Zone-IA costs more than the archive classes, and copying to another Region doubles the storage.
</details>

## Question #428

A hospital keeps medical images in S3 Standard. Each image is read only a few times each year, usually when a patient returns for a visit, but when a doctor opens an image it must appear within milliseconds. The images must be kept for 5 years, and the hospital wants to cut storage costs. Which solution will meet these requirements MOST cost-effectively?

- **A.** Move the images to S3 Glacier Deep Archive with an S3 Lifecycle rule. Restore each image when the patient books a visit.
- **B.** Move the images to S3 Glacier Instant Retrieval with an S3 Lifecycle rule to provide millisecond access at a lower price.
- **C.** Move the images to S3 Glacier Flexible Retrieval with an S3 Lifecycle rule. Use expedited retrievals when a doctor opens an image.
- **D.** Keep the images in S3 Standard, and compress each image to lower the storage cost.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Instant Retrieval is built for data that is read about once a quarter or less but needs millisecond access, at a much lower storage price than Standard.
- A: Deep Archive restores take hours, and patients do not always book ahead.
- C: Even expedited retrievals take minutes, not milliseconds.
- D: Medical images often compress poorly, and Standard is still the most expensive class for data read a few times each year.
</details>

## Question #429

A company's Amazon EFS file system holds 60 TB of project files. Files are worked on heavily for a few weeks and then rarely opened, but users still need to open old files directly from the same paths without a restore step. Most of the data is more than 90 days old, and all of it is billed at the EFS Standard price. Which solution will meet these requirements?

- **A.** Copy the files that are older than 90 days to S3 Glacier Deep Archive with AWS DataSync. Delete them from the file system.
- **B.** Turn on EFS lifecycle management to move files that are not accessed for 30 days to Infrequent Access, and back when they are opened.
- **C.** Move the file system to EFS One Zone storage to lower the price of all files by keeping every file in a single Availability Zone.
- **D.** Switch the file system to Provisioned throughput mode to lower the storage price of files that are not accessed.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Lifecycle management moves cold files to the cheaper Infrequent Access class automatically, and the files stay at the same paths. They move back when users open them again.
- A: Users would lose direct access at the same paths and would wait hours for a restore.
- C: One Zone lowers the price but gives up multi-zone durability for all files, and it does not tier cold data.
- D: Throughput mode changes performance and billing for throughput. It does not lower storage prices.
</details>

## Question #430

A company takes monthly Amazon EBS snapshots of its databases and must keep each one for 7 years for compliance. The snapshots are almost never restored, and a restore can take a few days when it is needed. Snapshot storage has become a large part of the AWS bill. The snapshots must stay in the same account and Region. Which solution will meet these requirements?

- **A.** Move monthly snapshots older than 90 days to the EBS Snapshots Archive tier to provide low-cost long-term storage.
- **B.** Delete the monthly snapshots older than 90 days and keep only the daily snapshots from the last 90 days.
- **C.** Turn on EBS fast snapshot restore for the monthly snapshots to lower their storage price. Keep the snapshots in the standard tier.
- **D.** Copy the monthly snapshots to another AWS Region to provide a cheaper long-term copy. Delete the originals after the copy finishes.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

The archive tier stores full snapshots at a much lower price for long-term retention. Restores take hours to days, which the company can accept.
- B: Deleting the monthly snapshots breaks the 7-year compliance requirement.
- C: Fast snapshot restore speeds up restores and adds charges. It does not lower storage prices.
- D: A copy in another Region adds a second set of storage charges and data transfer.
</details>

## Question #431

A company's S3 bill keeps growing, although the amount of data that its applications store has been flat for months. A review shows that a data upload tool often fails partway through large multipart uploads and does not clean up. The company wants to find the waste across all of its buckets and stop paying for it. Which combination of steps will meet these requirements? (Select TWO.)

- **A.** Use Amazon S3 Storage Lens to see the bytes in incomplete multipart uploads for each bucket.
- **B.** Move each bucket to S3 Intelligent-Tiering to lower the price of the uploaded parts. Keep the current upload tool.
- **C.** Add an S3 Lifecycle rule to each bucket that aborts incomplete multipart uploads a few days after they start.
- **D.** Turn on S3 Transfer Acceleration for each bucket to make uploads finish faster.
- **E.** Turn on S3 Versioning for each bucket to keep the partial uploads as previous object versions.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, C

- A (correct): Storage Lens reports incomplete multipart upload bytes across accounts and buckets, which shows where the hidden storage is.
- B: Changing the storage class does not remove the parts of unfinished uploads, so the company keeps paying for them.
- C (correct): The lifecycle action removes the parts of uploads that never finished, so they stop adding charges.
- D: Faster uploads may fail less, but existing parts stay and still cost money.
- E: Versioning does not apply to unfinished uploads and can add more storage.
</details>

## Question #432

A company backs up its on-premises servers to physical tapes with commercial backup software and ships the tapes to an offsite vault. Tape handling is slow and costly. The company wants to keep its backup software and processes but store the backups in AWS at low cost for 10 years. Which solution will meet these requirements with the LEAST operational overhead?

- **A.** Replace the backup software with AWS Backup. Create backup plans for each on-premises server that store backups in a vault.
- **B.** Deploy Amazon S3 File Gateway. Change the backup software to write backup files to the NFS share, and move the files to S3 Glacier Deep Archive with a lifecycle rule.
- **C.** Deploy AWS Storage Gateway as a Tape Gateway. Point the backup software at the virtual tape library and archive tapes to S3 Glacier Deep Archive.
- **D.** Copy the backup files to Amazon S3 each night with AWS DataSync. Move them to S3 Glacier Deep Archive with a lifecycle rule.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Tape Gateway presents a virtual tape library that existing backup software already understands, and archived virtual tapes move to low-cost Deep Archive. Processes stay the same.
- A: Replacing the backup software changes the processes that the company wants to keep.
- B: The backup jobs would change from tape to file targets, which changes the company's processes.
- D: This adds a separate copy job and changes how the backups are written and found.
</details>

## Question #433

Thousands of devices each send a 2 KB status record every few seconds. An AWS Lambda function writes each record to Amazon S3 as its own object, which creates more than a billion objects each month. S3 PUT request charges are now higher than storage charges. Analysts query the data with Amazon Athena once a day. Which solution will meet these requirements MOST cost-effectively?

- **A.** Send the records to Amazon Data Firehose. Buffer them into larger objects before delivery to Amazon S3.
- **B.** Keep writing one object for each record, but turn on S3 Transfer Acceleration for the bucket. Query the objects with Athena once a day as before.
- **C.** Send the records to Amazon SQS. Have the Lambda function write each message to Amazon S3 as its own object.
- **D.** Keep writing one object for each record, but store the objects in S3 Standard-IA. Query the objects with Athena once a day.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Firehose buffers records by size or time and writes them as far fewer, larger objects, which cuts the number of PUT requests while daily Athena queries still work.
- B: Transfer Acceleration adds a charge and does not reduce the number of requests.
- C: The same number of PUT requests still reaches Amazon S3, so the cost stays the same.
- D: Standard-IA has a higher PUT price and a minimum billable object size, so tiny objects would cost more.
</details>

## Question #434

A company has 50 TB of files on an on-premises NFS server that it must copy to Amazon S3 over its existing internet connection within 3 weeks. The transfer must be scheduled for nights, verify that every file arrives intact, and retry failures without staff watching it. The team has no time to write or test scripts. Which solution will meet these requirements with the LEAST operational overhead?

- **A.** Deploy Amazon S3 File Gateway on premises. Copy the files into its share by hand each night.
- **B.** Write a script that runs the AWS CLI s3 sync command each night from an on-premises server. Check its output and retry failed files each morning.
- **C.** Mount the NFS share on an Amazon EC2 instance over a VPN. Copy the files to Amazon S3 with rsync from a cron job.
- **D.** Deploy an AWS DataSync agent on premises. Create a task from the NFS share to Amazon S3 with a nightly schedule and data verification turned on.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

DataSync runs scheduled transfers, verifies integrity, retries failures, and reports progress, with no scripts to write or watch.
- A: Copying files by hand each night needs staff and does not verify each file.
- B: The team would write and test the script and check every run, which it has no time for.
- C: This adds a VPN, an instance, and custom copy jobs to build and watch.
</details>

## Question #435

A company runs a development environment that uses an Amazon EFS file system for build caches and test data. The data can be recreated from source control in an hour if it is lost. The environment runs in one Availability Zone, and the company wants to lower its file storage cost. Which solution will meet these requirements?

- **A.** Move the data to an EFS file system that uses EFS Regional storage with Provisioned throughput turned on.
- **B.** Move the data to a Multi-AZ file system on Amazon FSx for Windows File Server to lower the storage price.
- **C.** Keep the EFS Regional file system and turn on EFS Replication to a second Region to protect the data.
- **D.** Move the data to an EFS file system that uses EFS One Zone storage in the same Availability Zone as the environment.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

One Zone storage costs less than Regional storage by keeping data in one zone. The data can be recreated and the environment uses one zone, so the lower durability is acceptable.
- A: Regional storage with Provisioned throughput costs more, not less.
- B: A Multi-AZ Windows file system costs more and does not suit Linux build hosts.
- C: Replication adds a second copy and more cost for data that can be recreated.
</details>

## Question #436

A company runs a steady 24/7 baseline of Amazon EC2 instances for its web tier, and it expects to change instance families and move some workloads to AWS Fargate and AWS Lambda over the next 3 years. It also runs nightly batch jobs that can be stopped and restarted at any time. All workloads run On-Demand today. Which combination of steps will meet these requirements? (Select TWO.)

- **A.** Purchase Standard Reserved Instances for the current instance types for the batch jobs.
- **B.** Run the nightly batch jobs on EC2 Spot Instances.
- **C.** Purchase a Compute Savings Plan for the steady baseline usage.
- **D.** Run the steady web tier on EC2 Spot Instances to get the largest discount. Keep the batch jobs On-Demand.
- **E.** Purchase EC2 Instance Savings Plans for the current instance family for the baseline.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B, C

- A: The batch jobs run only at night, so reservations would sit unused most of the day.
- B (correct): Interruptible batch jobs are a good fit for Spot Instances, which cost far less than On-Demand.
- C (correct): Compute Savings Plans apply to EC2 usage of any family and Region, and to Fargate and Lambda, so the discount follows the planned changes.
- D: Spot Instances can be interrupted, which is not suitable for a web tier that must run all the time.
- E: EC2 Instance Savings Plans are tied to one instance family in one Region, so they stop applying when the company changes families or moves to Fargate.
</details>

## Question #437

A company runs 30 m6i.xlarge Amazon EC2 instances in eu-west-1 around the clock for a stable core application. The company is confident that it will keep this instance family and Region for at least 3 years and wants the largest discount that still allows changes to instance size and operating system. Which solution will meet these requirements MOST cost-effectively?

- **A.** Run the application on Spot Instances with a capacity-optimized allocation strategy.
- **B.** Purchase a Compute Savings Plan with a 3-year term for the same hourly commitment. Apply it to the m6i instances in eu-west-1.
- **C.** Purchase On-Demand Capacity Reservations for the 30 instances for 3 years. Keep paying On-Demand rates for the usage.
- **D.** Purchase an EC2 Instance Savings Plan for the m6i family in eu-west-1 with a 3-year term. Keep the instances in eu-west-1.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

EC2 Instance Savings Plans give the largest Savings Plans discount for one instance family in one Region, and they still apply across sizes and operating systems within that family.
- A: Spot Instances can be interrupted, which does not suit a stable core application.
- B: Compute Savings Plans are more flexible but give a smaller discount, and the company does not need that flexibility.
- C: Capacity Reservations reserve capacity at On-Demand prices and give no discount by themselves.
</details>

## Question #438

A company runs a large nightly rendering job on 200 Amazon EC2 instances. Each frame is rendered independently, progress is saved to Amazon S3 after each frame, and the job must finish by morning but can take longer during the night. The company wants to reduce compute costs as much as possible. Which solution will meet these requirements MOST cost-effectively?

- **A.** Run the job on Spot Instances of a single instance type in a single Availability Zone to keep the fleet configuration simple.
- **B.** Run the job on Dedicated Instances, which are not interrupted by the needs of other AWS customers.
- **C.** Run the job on Spot Instances across many instance types and Availability Zones with price-capacity-optimized allocation.
- **D.** Run the job on On-Demand Instances that a 1-year EC2 Instance Savings Plan covers to lower the hourly price.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Interrupted frames can be rendered again, so Spot Instances fit well. Spreading across many instance types and zones with price-capacity-optimized allocation lowers both cost and the chance of interruptions.
- A: One instance type in one zone has a smaller capacity pool, which raises the chance of interruptions and delays.
- B: Dedicated Instances cost more than On-Demand, and the job can tolerate interruptions.
- D: A Savings Plan for a job that runs only at night pays for hours that are not used.
</details>

## Question #439

A stateless web application runs in an Auto Scaling group of On-Demand Instances. At least 4 instances are always needed to serve base traffic, and peaks need up to 20. The application handles losing an instance without errors. The company wants to cut compute costs while keeping the base capacity reliable. Which solution will meet these requirements MOST cost-effectively?

- **A.** Keep all capacity On-Demand, and lower the maximum size of the group from 20 instances to 10 to limit spending.
- **B.** Use a mixed instances policy with an On-Demand base capacity of 4 and Spot Instances of a single instance type for all of the capacity above that base.
- **C.** Use a mixed instances policy with an On-Demand base capacity of 4 and Spot Instances for capacity above the base, across several instance types.
- **D.** Use a mixed instances policy with Spot Instances for all capacity, including the base, across several instance types.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

The On-Demand base keeps the 4 needed instances reliable, and Spot covers peak capacity at a much lower price. Several instance types give Spot more capacity pools to draw from.
- A: A lower maximum saves money by failing to serve peak traffic.
- B: A single instance type makes Spot interruptions and shortages more likely during peaks.
- D: If Spot capacity is reclaimed, the base could drop below the 4 instances that the application always needs.
</details>

## Question #440

A company runs hundreds of Amazon EC2 instances, Auto Scaling groups, and Amazon EBS volumes that teams sized years ago. The company suspects that many resources are larger than they need to be, but it has no time to analyze utilization metrics for each one. It wants specific recommendations for smaller or cheaper resources. Which solution will meet these requirements with the LEAST operational overhead?

- **A.** Turn on AWS Compute Optimizer for the accounts and review its rightsizing recommendations for the instances, groups, and volumes.
- **B.** Export the CloudWatch metrics of every resource to a spreadsheet each month. Compare the utilization of each one by hand to find oversized resources.
- **C.** Turn on AWS Config for all resources and review the configuration history of each instance and volume.
- **D.** Use AWS Cost Explorer to find the accounts with the highest EC2 spend and cut their instance sizes in half.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Compute Optimizer analyzes utilization metrics with machine learning and recommends specific instance types, group settings, and volume types, with no manual analysis.
- B: This is the manual analysis that the company has no time for.
- C: Config records configuration changes, not utilization, so it does not show which resources are oversized.
- D: Spending by account does not show which resources are oversized, and halving sizes at random can break workloads.
</details>

## Question #441

Developers use large Amazon EC2 instances as workstations during business hours. Each workstation takes 20 minutes after boot to load a large in-memory dataset before it can be used. The company wants to stop paying for instance hours at night but does not want developers to wait 20 minutes every morning. Which solution will meet these requirements?

- **A.** Keep the instances running at night with a 1-year EC2 Instance Savings Plan to lower the hourly price.
- **B.** Terminate the instances each evening and launch new ones from the AMI each morning.
- **C.** Relaunch the instances with hibernation enabled. Hibernate them each evening and start them each morning.
- **D.** Stop the instances each evening and start them each morning. Accept the reload time.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Hibernation, which must be enabled at launch, saves the contents of memory to the EBS root volume. Instance hours stop at night, and the dataset is back in memory as soon as the instance resumes.
- A: A Savings Plan lowers the price, but the company still pays for every hour at night.
- B: New instances start empty, so the dataset would load again, and local changes would be lost.
- D: A normal stop clears memory, so developers would wait 20 minutes each morning.
</details>

## Question #442

A company runs an internal API on two Amazon EC2 instances 24/7. The API receives about 5,000 requests each day, mostly during business hours, and each request takes less than 1 second to process. The instances sit idle most of the time, and the company wants to lower the cost of the API without changing its interface. Which solution will meet these requirements?

- **A.** Move the API to Amazon API Gateway and AWS Lambda, which charge only for the requests that arrive.
- **B.** Move the API to two smaller EC2 instances and keep them running all the time.
- **C.** Move the API to AWS Lambda behind Amazon API Gateway, with provisioned concurrency that keeps two environments warm all day.
- **D.** Keep the API on the two EC2 instances. Buy a 3-year EC2 Instance Savings Plan that covers both of them.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

With Lambda and API Gateway, the company pays per request and per duration, which costs very little for a few thousand short requests each day, and the API keeps the same interface.
- B: Smaller instances cost less but still sit idle most of the time.
- C: Provisioned concurrency charges for the warm environments every hour, including the many idle hours, which works against the goal.
- D: A Savings Plan lowers the hourly price, but the company still pays for idle instances around the clock.
</details>

## Question #443

A company runs a fleet of Java microservices on Amazon EC2 m5 instances. The services run on Linux and use no x86-specific libraries. The company wants better price performance for the fleet with as little change to the services as possible. The fleet runs around the clock on about 120 instances and is the company's largest compute cost. Which solution will meet these requirements?

- **A.** Move the services to burstable EC2 t3 instances in standard mode to lower the hourly price.
- **B.** Move the services to AWS Graviton-based EC2 instances, such as the m7g family, after testing them on the Arm architecture.
- **C.** Move the services to larger EC2 m5 instances to finish each request faster and run fewer instances.
- **D.** Move the services to x86 compute optimized EC2 c5 instances to provide more CPU for each dollar for every service.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Graviton instances use Arm-based processors with better price performance than comparable x86 instances, and Java on Linux usually runs with little or no change.
- A: Burstable instances run short of CPU credits under steady load, which hurts performance.
- C: Larger instances cost more per hour, and fewer of them may not offset the price.
- D: Compute optimized instances have less memory for each vCPU, which may not suit every service, and they do not improve price performance as much.
</details>

## Question #444

A company hosts 12 small internal web applications. Each application has its own Application Load Balancer, its own DNS name under example.com, and very little traffic. Load balancer hourly charges are now larger than the compute cost of the applications. All applications use HTTPS and run in the same VPC. Each application has its own host name and TLS certificate. Which solution will meet these requirements MOST cost-effectively?

- **A.** Replace the 12 load balancers with one Network Load Balancer. Add a TLS listener on a different port for each application to keep the traffic of each application apart.
- **B.** Keep the 12 load balancers and purchase a Savings Plan to lower their hourly charges.
- **C.** Replace the 12 load balancers with Amazon Route 53 weighted records that point directly at the instances of each application.
- **D.** Replace the 12 load balancers with one Application Load Balancer. Add host-based listener rules that forward each host name to the application's target group.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

One Application Load Balancer can route requests by host name to many target groups, so the company pays one set of hourly charges instead of 12.
- A: Users would need a different port for each application, and one TLS certificate setup per port adds work that host rules avoid.
- B: Savings Plans do not apply to Elastic Load Balancing charges.
- C: DNS records do not check the health of instances in the same way or end TLS, and each instance would need its own certificate.
</details>

## Question #445

A company copied its production architecture to build a development environment: a VPC across three Availability Zones with a NAT gateway in each zone, and a PostgreSQL database on Amazon RDS with Multi-AZ turned on. The development environment can be unavailable for a few hours if a zone fails, and the company wants to lower its cost. Which combination of steps will meet these requirements? (Select TWO.)

- **A.** Add a read replica to the development DB instance to take load off the primary. Keep the Multi-AZ deployment.
- **B.** Change the development DB instance to a Single-AZ deployment.
- **C.** Use one NAT gateway in one Availability Zone for all private subnets in the development VPC.
- **D.** Replace the NAT gateways with an internet gateway route in each private subnet to provide free outbound access.
- **E.** Purchase Reserved Instances for the three NAT gateways in the development VPC. Keep one NAT gateway in each zone.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B, C

- A: A read replica adds another DB instance and more cost.
- B (correct): A Single-AZ DB instance costs about half as much as Multi-AZ, and the environment can tolerate the downtime.
- C (correct): One shared NAT gateway removes two sets of hourly charges. Losing outbound access during a zone failure is acceptable for development.
- D: Private subnets with an internet gateway route would need public IP addresses, which changes the network design and exposes the instances.
- E: NAT gateways cannot be reserved, so this does not lower their charges.
</details>

## Question #446

A company has one AWS account shared by five product teams. Finance wants each team to see its own monthly spending and to get an alert when a team's spending is forecast to exceed its budget. All of the teams' resources are already tagged with a Team tag. Finance does not want to split the account into several accounts. Which combination of steps will meet these requirements? (Select TWO.)

- **A.** Activate the Team tag as a user-defined cost allocation tag for the account.
- **B.** Create one AWS Budgets cost budget for the whole account with an alert on forecasted spend.
- **C.** Move each team into its own AWS account to provide a separate bill for each team.
- **D.** Create an Amazon CloudWatch billing alarm for each team, filtered by the Team tag on the EstimatedCharges metric.
- **E.** Create an AWS Budgets cost budget for each team, filtered by the Team tag, with an alert on forecasted spend.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, E

- A (correct): User-defined tags must be activated as cost allocation tags before billing tools can group and filter costs by them.
- B: One budget for the whole account does not show each team's spending or alert on each team's budget.
- C: Separate accounts would work but are a large change that the tags already make unnecessary.
- D: The EstimatedCharges metric is not split by resource tag, so it cannot track each team.
- E (correct): Budgets can filter costs by a cost allocation tag and alert when forecasted spending passes the budget.
</details>

## Question #447

A finance team needs hourly, resource-level cost and usage data for all accounts in the company's organization. The team wants to run its own SQL queries on the data, join it with internal cost center tables, and keep the history for years. The team does not want to build its own data collection. Which solution will meet these requirements with the LEAST operational overhead?

- **A.** Write an AWS Lambda function that calls the Cost Explorer API every hour. Store the results in Amazon S3 for Amazon Athena to query.
- **B.** Use AWS Cost Explorer reports for each account. Copy the charts into the finance team's reports each week.
- **C.** Use AWS Data Exports to create a Cost and Usage Report (CUR 2.0) export to Amazon S3 in Parquet format. Query it with Amazon Athena.
- **D.** Download the monthly bill as a PDF from the Billing console each month. Load the totals into a spreadsheet.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

The Cost and Usage Report delivers detailed, hourly, resource-level data to S3 automatically, and Athena can query it with SQL and join it with other tables.
- A: This builds the custom data collection that the team wants to avoid, and each Cost Explorer API request has a charge.
- B: Cost Explorer is good for visual analysis, but copying charts by hand does not give SQL access to detailed data.
- D: A PDF bill has no hourly or resource-level detail and needs manual work every month.
</details>

## Question #448

A company runs 15 development and test databases on provisioned Amazon Aurora PostgreSQL DB instances. Each database is used for a few hours on some weekdays and sits idle the rest of the time, including every night and weekend. The developers accept a short delay when a database is used again after a long idle period. Which solution will meet these requirements MOST cost-effectively?

- **A.** Change the databases to Aurora Serverless with a minimum capacity of 8 ACUs to keep them ready for developers.
- **B.** Keep the provisioned DB instances and move them to the largest instance class to finish the tests sooner.
- **C.** Change the databases to Aurora Serverless with a minimum capacity of 0 ACUs and automatic pause turned on.
- **D.** Keep the provisioned DB instances and purchase Reserved Instances for all 15 databases to lower the hourly price.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

With a minimum of 0 ACUs, Aurora Serverless pauses idle databases and charges only for storage while paused, which suits databases that are idle most of the time.
- A: A high minimum keeps paying for capacity during the long idle periods.
- B: Larger instances cost more per hour and still run while idle.
- D: Reserved Instances lower the price of instances that run all the time, but these databases are idle most of the time.
</details>

## Question #449

A company's Amazon DynamoDB table uses provisioned capacity mode with a steady load of about 20,000 read capacity units and 5,000 write capacity units, every hour of every day. The load has been stable for two years and is expected to stay the same for at least another year. Finance has approved a commitment of up to three years. Which solution will meet these requirements MOST cost-effectively?

- **A.** Purchase DynamoDB reserved capacity for the steady read and write capacity. Keep the table in provisioned capacity mode.
- **B.** Switch the table to on-demand capacity mode to pay only for the requests that are made. Keep the current table class.
- **C.** Turn on DynamoDB auto scaling with a target of 90% to trim the provisioned capacity. Set the minimum to the steady load.
- **D.** Switch the table to the DynamoDB Standard-IA table class to lower the price of reads and writes.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Reserved capacity gives a large discount on provisioned capacity in exchange for a one-year or three-year commitment, which fits a steady, predictable load.
- B: On-demand pricing costs more than provisioned capacity for steady, predictable traffic.
- C: Auto scaling helps when load changes, but this load is flat, so it saves little compared with a reservation.
- D: Standard-IA lowers storage prices but raises the price of reads and writes.
</details>

## Question #450

An application stores user session records in an Amazon DynamoDB table. Each record is needed for 24 hours and then is never read again, but the records are never deleted, so the table has grown to 4 TB. The company wants old records removed automatically without using write capacity for the deletes. Which solution will meet these requirements with the LEAST operational overhead?

- **A.** Run an AWS Lambda function every hour that scans the DynamoDB table and deletes the records that are older than 24 hours.
- **B.** Create a new DynamoDB table each day. Delete the table from two days earlier with a scheduled script.
- **C.** Export the table to Amazon S3 each day. Delete the exported records with BatchWriteItem calls.
- **D.** Add an expiration timestamp attribute to each record. Turn on DynamoDB Time to Live (TTL) on that attribute.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

TTL deletes expired items in the background at no charge for writes, with no code to maintain.
- A: Scans and deletes use read and write capacity, and the function must be written and maintained.
- B: Rotating tables needs changes to the application and a script to maintain.
- C: This adds exports and custom deletes, which use write capacity.
</details>

## Question #451

A company's production MySQL database runs on Amazon RDS as a Multi-AZ deployment. It has used the same db.r6g.2xlarge instance class 24/7 for two years. The company expects the database to keep the same size and engine for at least three more years, and it wants to lower the database's compute costs. Which solution will meet these requirements?

- **A.** Purchase a 3-year Compute Savings Plan to provide a discount on the DB instance. Apply the plan to all compute usage.
- **B.** Purchase a 3-year Reserved Instance for the DB instance class and Multi-AZ deployment that the database uses.
- **C.** Purchase a 3-year Reserved Instance for a Single-AZ deployment of the same DB instance class.
- **D.** Move the database to Amazon EC2 Spot Instances and run MySQL on them to provide a much lower hourly price for the database.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

RDS Reserved Instances give a large discount for a one-year or three-year commitment to a DB instance class, which fits a steady production database.
- A: Compute Savings Plans apply to EC2, Fargate, and Lambda, not to Amazon RDS.
- C: A Single-AZ reservation covers only half of the usage of a Multi-AZ DB instance, so the discount would not apply in full.
- D: Spot Instances can be interrupted, and the company would manage MySQL itself.
</details>

## Question #452

A company provisions large amounts of storage for its Amazon RDS databases up front because running out of space once caused an outage. Most databases use less than 30% of their allocated storage, but growth is hard to predict. The company wants to allocate less storage while still avoiding outages from full disks. Which solution will meet these requirements with the LEAST operational overhead?

- **A.** Allocate storage closer to current needs. Run a weekly script that checks free space and resizes each RDS database.
- **B.** Allocate storage closer to current needs. Create a CloudWatch alarm that emails the team to add RDS storage by hand.
- **C.** Keep the current allocation. Move the RDS databases to a cheaper storage type such as magnetic storage.
- **D.** Allocate storage closer to current needs. Turn on RDS storage autoscaling with a maximum storage threshold.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Storage autoscaling grows the storage automatically when free space runs low, up to the set maximum, so databases can start smaller without risking full disks.
- A: A weekly script can miss fast growth and must be built and maintained.
- B: This depends on someone acting on each alarm in time, which is the risk that caused the outage.
- C: Amazon RDS has deprecated magnetic storage and no longer offers it for new DB instances, and the databases would stay oversized.
</details>

## Question #453

A company keeps 18 months of order history in an Amazon DynamoDB table. Orders older than 30 days are read only a few times each month for customer service, but they make up 90% of the table's data. Storage is now the largest part of the table's cost, and the application must keep querying the same table. Which solution will meet these requirements MOST cost-effectively?

- **A.** Change the table to the DynamoDB Standard-Infrequent Access (Standard-IA) table class.
- **B.** Change the table to on-demand capacity mode to lower the cost of reads and writes.
- **C.** Export orders older than 30 days to Amazon S3 Glacier Deep Archive and delete them from the table.
- **D.** Cache reads from the table in a DynamoDB Accelerator (DAX) cluster to lower the cost of reads.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

The Standard-IA table class lowers storage prices for tables whose storage cost is high compared with their throughput, and the application keeps using the same table.
- B: Capacity mode changes how throughput is billed, not the price of storage.
- C: Customer service could no longer query old orders in the table, and restores from Deep Archive take hours.
- D: DAX adds the cost of a cache cluster and does not lower storage costs.
</details>

## Question #454

Amazon EC2 instances in private subnets process large files that they read from and write to Amazon S3 in the same Region, about 80 TB each month. All of this traffic goes through NAT gateways, and NAT gateway data processing charges have become one of the company's largest network costs. The instances must stay in private subnets. Which solution will meet these requirements MOST cost-effectively?

- **A.** Create an S3 gateway endpoint and add it to the route tables of the private subnets.
- **B.** Replace the NAT gateways with NAT instances on smaller EC2 instance types to provide the same outbound access.
- **C.** Create an S3 interface endpoint in each private subnet and turn on private DNS for it.
- **D.** Move the instances to public subnets and give each one a public IP address to provide direct internet access.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Gateway endpoints for S3 have no hourly or data processing charges, and traffic to S3 in the same Region stops passing through the NAT gateways.
- B: NAT instances are a single point of failure to manage, and the S3 traffic would still pass through them.
- C: Interface endpoints remove the NAT charges but add hourly and per-GB endpoint charges, which cost more than a gateway endpoint.
- D: This exposes the instances to the internet and is a large change to the network design.
</details>

## Question #455

A company's analytics cluster runs on Amazon EC2 in us-west-2 and reads 200 TB each month from an Amazon S3 bucket in eu-central-1, where the data must stay for regulatory reasons. Cross-Region data transfer charges are now higher than the cost of the cluster itself. The analysis results are small, and a team in us-west-2 reads them. Which solution will meet these requirements?

- **A.** Run the analytics cluster in eu-central-1, next to the S3 bucket. Send only the small results to us-west-2.
- **B.** Copy the bucket to us-west-2 with S3 Cross-Region Replication and run the cluster there. Delete the copy each month after the analysis.
- **C.** Turn on S3 Transfer Acceleration for the bucket to provide faster, cheaper transfers to us-west-2.
- **D.** Serve the bucket through an Amazon CloudFront distribution to provide a cache for the cluster's reads.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Processing the data in the Region where it is stored removes the cross-Region transfer of 200 TB each month, and the data stays in eu-central-1.
- B: Replication still transfers the data across Regions and puts a copy outside eu-central-1, which regulations do not allow.
- C: Transfer Acceleration adds a charge on top of data transfer and does not remove the cross-Region transfer.
- D: The cluster reads different data each time, so a cache saves little, and CloudFront adds its own charges.
</details>

## Question #456

A software company lets customers download installer files of 1 to 4 GB from an Amazon S3 bucket in us-east-1. Customers, mostly in North America and Europe, download about 300 TB each month, and the same few installers make up most downloads. Data transfer out from Amazon S3 is the company's largest AWS cost. Which solution will meet these requirements MOST cost-effectively?

- **A.** Copy the installers to S3 buckets in five Regions with S3 Cross-Region Replication. Route each customer to the nearest bucket with Route 53.
- **B.** Turn on S3 Transfer Acceleration for the bucket and give customers the accelerate endpoint.
- **C.** Serve the downloads through an Amazon CloudFront distribution with the bucket as its origin. Use origin access control for the bucket.
- **D.** Move the installers to S3 Standard-IA to lower the price of each download. Keep serving the downloads from the bucket.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Data transfer from S3 to CloudFront has no charge, and CloudFront data transfer out costs less than S3 data transfer out in North America and Europe. Caching popular installers at edge locations also speeds up downloads.
- A: Replication adds storage and replication charges in five Regions while each download still pays S3 data transfer out.
- B: Transfer Acceleration adds a charge to each transfer and does not cache the files.
- D: Standard-IA adds a retrieval charge to each download and does not lower data transfer prices.
</details>

## Question #457

A company has two VPCs in the same Region that exchange about 500 TB of data each month between instances in the same Availability Zones. There are no other VPCs, and none are planned. The VPCs are connected through an AWS Transit Gateway today, and its data processing charges are high. Which solution will meet these requirements?

- **A.** Keep the transit gateway and send the traffic through NAT gateways in each VPC. Add a route to each NAT gateway.
- **B.** Connect the two VPCs over AWS Site-to-Site VPN instead of the transit gateway.
- **C.** Connect the two VPCs with VPC peering instead of the transit gateway. Update the route tables in both VPCs.
- **D.** Keep the transit gateway and add a second transit gateway to split the traffic. Split the VPC attachments between them.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

VPC peering has no hourly charge and no data processing charge, and traffic between instances in the same Availability Zone over a peering connection is free. With only two VPCs, the hub of a transit gateway adds cost but no value.
- A: NAT gateways add their own data processing charges and do not route traffic between VPCs.
- B: A VPN between two VPCs adds hourly charges and limits bandwidth for 500 TB each month.
- D: A second transit gateway doubles the hourly charges and still charges for data processing.
</details>

## Question #458

An order processing service receives about 100 orders each second on average, but marketing emails cause short bursts of up to 2,000 orders each second. The backend instances are sized for the bursts and sit mostly idle. Orders can be processed up to 15 minutes after they arrive, and the company wants to lower the backend cost. Which solution will meet these requirements?

- **A.** Send orders to an Amazon SQS queue. Keep the backend sized for the largest burst.
- **B.** Send orders to an Amazon SQS queue, and size the backend for the average order rate.
- **C.** Turn on API Gateway throttling at 100 requests each second and reject the extra orders.
- **D.** Keep the backend sized for the bursts. Purchase a Savings Plan that lowers the hourly price of the instances.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

The queue holds orders during bursts, so a smaller backend works through the backlog within the allowed 15 minutes. The company stops paying for idle burst capacity.
- A: The queue protects the orders, but a backend sized for the largest burst still sits idle most of the time and costs the same.
- C: Rejecting orders loses business, which the company does not want.
- D: A discount still pays for capacity that sits idle most of the time.
</details>

## Question #459

A company connects its data center to AWS through one AWS Site-to-Site VPN connection to a virtual private gateway. Traffic has grown to about 3 Gbps, and the VPN tunnels cannot carry it. The company is not ready to order AWS Direct Connect and wants more bandwidth at low cost. Which combination of steps will meet these requirements? (Select TWO.)

- **A.** Add more VPN connections to the virtual private gateway. Spread traffic across them with static routes.
- **B.** Replace the VPN with AWS Client VPN to provide more bandwidth for each user. Give each server in the data center a client profile.
- **C.** Turn on equal-cost multi-path (ECMP) routing on the transit gateway, and advertise the same routes over all of the VPN tunnels.
- **D.** Change the VPN tunnels to use larger maximum transmission units (MTUs) to provide more bandwidth. Keep one VPN connection on the virtual private gateway.
- **E.** Attach the VPC to an AWS Transit Gateway, and terminate several Site-to-Site VPN connections on the transit gateway.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C, E

- A: A virtual private gateway does not use ECMP across VPN connections, so the bandwidth does not add up.
- B: Client VPN connects individual users, not a data center network.
- C (correct): ECMP spreads traffic across the tunnels, so the bandwidth adds up beyond the limit of a single standard 1.25 Gbps tunnel.
- D: The MTU is not a bandwidth setting, and each tunnel keeps its throughput limit.
- E (correct): A transit gateway can terminate several VPN connections, which provides more tunnels for the traffic.
</details>

## Question #460

A company has 12 AWS accounts that each pay their own bills with separate credit cards. Finance wants one monthly bill for all accounts and wants the combined usage of all accounts to count toward volume pricing tiers, such as the tiers for Amazon S3 storage. The accounts must stay separate. Which solution will meet these requirements in the MOST operationally efficient way?

- **A.** Export each account's bill each month and combine them in a spreadsheet for finance. Pay each bill with its own card.
- **B.** Move all workloads into one AWS account to combine the usage for volume pricing. Close the other 11 accounts.
- **C.** Create a cost allocation tag in each account with the same name to combine the bills. Use the tag to group costs in Cost Explorer.
- **D.** Create an organization in AWS Organizations, invite the 12 accounts. Use consolidated billing. Keep each account's own resources in place.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Consolidated billing gives one bill for all member accounts and combines their usage for volume pricing tiers, while each account stays separate.
- A: A spreadsheet combines the numbers by hand but gives neither one bill nor combined volume pricing.
- B: The accounts must stay separate, and merging them is a large migration.
- C: Tags group costs inside an account. They do not combine bills or usage across accounts.
</details>

## Question #461

A company's internal timesheet application runs on Amazon EC2 instances that an Auto Scaling group manages. Employees use it only on weekdays from 8 AM to 6 PM local time, and nobody uses it at night or on weekends. The group runs 6 instances at all times, and the company wants to stop paying for unused instance hours. Which solution will meet these requirements?

- **A.** Purchase EC2 Instance Savings Plans for the 6 instances to lower the hourly price that the company pays.
- **B.** Add scheduled actions that scale the group to 0 each weekday evening and back to 6 each weekday morning.
- **C.** Replace the instances with Spot Instances. Keep 6 instances running at all times to serve employees.
- **D.** Add an Auto Scaling target tracking policy on average CPU utilization. Keep the minimum capacity of the group at 6 instances.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Scheduled actions change capacity at known times, so the company pays for instances only during business hours.
- A: A Savings Plan lowers the price but still pays for every hour at night and on weekends.
- C: Spot lowers the price but still pays for idle hours, and interruptions can affect employees.
- D: A minimum of 6 keeps all instances running, so nothing changes at night.
</details>

## Question #462

A company sends about 50 TB of processed data each month from AWS to its on-premises data warehouse over the internet. Transfers often slow down at busy times, and data transfer out charges are high. The company expects this volume to keep growing for years. The data warehouse team needs predictable transfer times to plan its nightly loads. Which solution will meet these requirements?

- **A.** Set up a second AWS Site-to-Site VPN connection to double the bandwidth of the internet transfers. Keep the existing internet connection.
- **B.** Set up an AWS Direct Connect connection to the data center. Send the data over a private virtual interface. Size the connection for the expected growth.
- **C.** Compress the data with a stronger algorithm and keep sending it over the internet. Schedule the transfers outside busy hours.
- **D.** Turn on S3 Transfer Acceleration for the bucket that holds the processed data. Send the data through the accelerate endpoint.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Direct Connect gives consistent bandwidth and has lower data transfer out rates than the internet, which pays off for large, steady, growing volumes.
- A: VPN traffic still crosses the internet with the same congestion and internet data transfer out rates.
- C: Compression helps a little, but the transfers still cross a congested internet path at internet rates.
- D: Transfer Acceleration speeds up long-distance transfers to and from S3 but adds charges and still uses the internet.
</details>

## Question #463

A company's marketing website consists only of HTML pages, images, and JavaScript files that change a few times each week. It is served by six Amazon EC2 instances in two Availability Zones with an Application Load Balancer, and visitors come from all over the world. Hosting costs must drop while the site stays fast and highly available. Which solution will meet these requirements MOST cost-effectively?

- **A.** Host the site in an Amazon S3 bucket in each of three Regions, with Amazon Route 53 latency records.
- **B.** Move the site to two smaller EC2 instances behind the Application Load Balancer to provide the same pages.
- **C.** Host the site on the EC2 instances and purchase a 3-year Savings Plan for them.
- **D.** Host the site in an Amazon S3 bucket and serve it through an Amazon CloudFront distribution.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Static files need no servers. S3 stores them durably, and CloudFront caches them close to visitors, which costs far less than six instances and a load balancer.
- A: Three buckets triple the storage and the publishing work without the caching of a CDN.
- B: Smaller instances still cost more than S3 and CloudFront for static files, and visitors far away still see high latency.
- C: A discount still pays for servers and a load balancer that static files do not need.
</details>
