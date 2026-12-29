# AWS Certified CloudOps Engineer - Associate (SOA-C03)

> **Service availability (checked December 2026):** some questions cover services that are closed to new customers. Existing customers can still use them, and the answers remain the best option listed, but check the [current exam guide](https://docs.aws.amazon.com/aws-certification/latest/sysops-administrator-associate-03/sysops-administrator-associate-03.html) for what is in scope.
>
> - **Closed to new customers:** AWS CloudTrail Lake and AWS Snowball Edge. Both appear only as incorrect options.
> - **Renamed:** AWS DevOps Agent is now AWS Ops Agent, and Amazon Route 53 Resolver is now Route 53 VPC Resolver. The exam may still use the older names.
>
> Source: [AWS CloudTrail Lake availability change](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-lake-service-availability-change.html), [AWS Snowball Edge](https://docs.aws.amazon.com/snowball/latest/developer-guide/whatisedge.html), [AWS Ops Agent](https://docs.aws.amazon.com/devopsagent/latest/userguide/whats-new.html), and [Route 53 VPC Resolver](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/resolver.html).

## Question #1

A company runs a Java application on a fleet of Amazon EC2 Linux instances. The company needs an alarm when memory utilization on any instance exceeds 85%. A CloudOps engineer cannot find a memory metric in the AWS/EC2 namespace. What should the CloudOps engineer do to meet this requirement?

- **A.** Create an Amazon CloudWatch metric math expression that derives memory usage from the CPUUtilization metric.
- **B.** Enable detailed monitoring on each instance to publish memory metrics at 1-minute intervals.
- **C.** Install the Amazon CloudWatch agent on the instances. Configure it to collect the mem_used_percent metric.
- **D.** Enable EC2 Instance Connect to allow Amazon CloudWatch to read memory statistics from each instance.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Amazon EC2 cannot see inside the guest operating system, so memory is not a default EC2 metric. The CloudWatch agent runs on the instance and publishes OS-level metrics such as mem_used_percent to the CWAgent namespace, where you can alarm on them.
- A: CPU utilization and memory utilization are independent. Metric math can only combine metrics that already exist, so it cannot derive memory usage from CPU data.
- B: Detailed monitoring only increases the frequency of the default hypervisor-level metrics to 1 minute. It does not add memory metrics, because the hypervisor cannot see guest memory usage.
- D: EC2 Instance Connect provides SSH access to an instance. It does not publish any metrics to CloudWatch.
</details>

## Question #2

A company has 400 Amazon EC2 instances that are managed by AWS Systems Manager. A CloudOps engineer must install the Amazon CloudWatch agent on every instance and must ensure that all instances use the same agent configuration. The configuration will change several times each year. Which solution will meet these requirements in the MOST operationally efficient way?

- **A.** Bake the agent and its configuration file into a new AMI, and replace all instances each time the configuration changes.
- **B.** Store the agent configuration in Parameter Store. Use Systems Manager to install the agent and apply that configuration.
- **C.** Add commands that install and configure the agent to the user data script in the launch template for each instance.
- **D.** Connect to each instance with Session Manager, run the agent configuration wizard, and save the file locally.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Systems Manager can install the agent on all managed instances with the AWS-ConfigureAWSPackage document and apply a configuration stored in Parameter Store with the AmazonCloudWatch-ManageAgent document. A configuration change becomes one parameter update and one command or State Manager association, with no per-instance work.
- A: A new AMI works for new instances, but replacing 400 instances several times a year just to change a configuration adds a lot of effort and risk.
- C: User data runs only when an instance first launches. It would not configure the instances that are already running, and every configuration change would require relaunching instances.
- D: Configuring 400 instances one at a time is slow and error prone, and the local files would drift apart over time.
</details>

## Question #3

A CloudOps engineer installs and starts the Amazon CloudWatch agent on an Amazon EC2 instance in a private subnet. The subnet routes internet traffic through a NAT gateway. The agent log shows AccessDenied errors when the agent calls the PutMetricData API. No custom metrics appear in CloudWatch. What should the CloudOps engineer do to resolve this issue?

- **A.** Restart the agent with the fetch-config action to reload its JSON configuration file.
- **B.** Attach the CloudWatchAgentServerPolicy managed policy to the IAM role in the instance profile.
- **C.** Create an interface VPC endpoint for CloudWatch in the subnet to allow the agent to reach the service.
- **D.** Enable detailed monitoring on the instance to allow CloudWatch to accept metrics at 1-minute intervals.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

An AccessDenied error means the request reached CloudWatch but the caller lacked permission. The agent uses the credentials from the instance profile, so the role needs the permissions in CloudWatchAgentServerPolicy, such as cloudwatch:PutMetricData and the CloudWatch Logs write actions.
- A: Reloading the configuration does not change the permissions of the agent's credentials. The calls would still be denied.
- C: A VPC endpoint fixes network reachability. The NAT gateway already provides a path, and the error is a permissions error, not a timeout.
- D: Detailed monitoring applies only to the default EC2 metrics. It has no effect on custom metrics or on IAM permissions.
</details>

## Question #4

A company runs a critical background process named order-sync on Amazon EC2 Linux instances. The process sometimes stops without writing any error to the application logs. The company needs an alarm within 1 minute of the process stopping on any instance. Which solution will meet this requirement?

- **A.** Create an Amazon CloudWatch alarm on the StatusCheckFailed_Instance metric for each instance that runs order-sync.
- **B.** Create a metric filter on the application log group that counts events containing the text order-sync, and alarm on it.
- **C.** Enable detailed monitoring and alarm when the CPUUtilization metric for any of the instances drops below 5 percent.
- **D.** Use the Amazon CloudWatch agent procstat plugin to publish the order-sync process count, and alarm when the count is below 1.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

The procstat plugin monitors individual processes by name or pattern and publishes metrics such as procstat_lookup_pid_count. An alarm on a count below 1 fires when the process is no longer running, even when the process writes nothing to its logs.
- A: The instance status check detects operating system problems such as exhausted memory or a corrupted file system. A single process can stop while the instance stays healthy.
- B: A filter that counts log lines cannot show that a process is gone, because the process stops without logging anything.
- C: Low CPU can have many causes, and other processes keep using CPU after order-sync stops. This alarm would be unreliable in both directions.
</details>

## Question #5

A company runs workloads on an Amazon EKS cluster. The company's operations team needs pod-level and container-level CPU and memory metrics, and container logs, in Amazon CloudWatch. Which solution will meet these requirements with the LEAST operational overhead?

- **A.** Deploy and maintain a self-managed Prometheus server in the cluster. Configure it to remote write metrics to CloudWatch.
- **B.** Enable control plane logging on the EKS cluster. Send the API server and audit logs to CloudWatch Logs.
- **C.** Install the Amazon CloudWatch Observability EKS add-on to enable Container Insights with enhanced observability.
- **D.** Configure detailed monitoring on the worker node instances, and build one CloudWatch dashboard for each namespace.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

The CloudWatch Observability add-on installs the CloudWatch agent and Fluent Bit as a managed EKS add-on. It enables Container Insights with enhanced observability, which collects cluster, node, pod, and container metrics and sends container logs to CloudWatch Logs.
- A: Running your own Prometheus server means patching, scaling, and storing data yourself, which is more effort than a managed add-on.
- B: Control plane logs describe the Kubernetes API server, authenticator, and scheduler. They do not contain pod resource metrics or application container logs.
- D: Detailed monitoring gives node-level EC2 metrics only. EC2 cannot see the CPU and memory use of individual pods or containers.
</details>

## Question #6

A company runs several services on an Amazon ECS cluster that uses AWS Fargate. A CloudOps engineer must view CPU and memory utilization for each task and each service. The CloudOps engineer also must create alarms on the number of running tasks. Which solution will meet these requirements?

- **A.** Install the Amazon CloudWatch agent on the Fargate hosts by using an AWS Systems Manager State Manager association.
- **B.** Configure Container Insights with enhanced observability for the cluster. Create alarms on the ECS/ContainerInsights metrics.
- **C.** Enable AWS X-Ray tracing for each service. Create alarms on the trace segment counts for the tasks.
- **D.** Configure VPC Flow Logs on the task network interfaces. Create metric filters for CPU and memory values.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Container Insights with enhanced observability collects CPU and memory metrics for each task and service, and it publishes RunningTaskCount for each service in the ECS/ContainerInsights namespace. It works with Fargate because AWS collects the data, so there is no host to manage.
- A: With Fargate, AWS manages the underlying hosts. You cannot install agents on them or target them with Systems Manager.
- C: X-Ray traces requests through an application. Trace counts do not show resource utilization or the number of running tasks.
- D: Flow logs record IP traffic metadata such as addresses, ports, and bytes. They contain no CPU or memory data.
</details>

## Question #7

A company has an application on Amazon EC2 instances that writes its logs to an Amazon CloudWatch Logs log group. The company's operations team needs an email notification whenever the application writes more than 20 log lines that contain the word ERROR within 5 minutes. Which combination of steps will meet this requirement? (Select TWO.)

- **A.** Create a metric filter on the log group that matches ERROR and publishes a count metric.
- **B.** Run a CloudWatch Logs Insights query every 5 minutes from the console and email the results.
- **C.** Create a subscription filter that sends the log group to an Amazon SQS queue for email delivery.
- **D.** Create a CloudWatch alarm on that metric with a threshold of 20 that notifies an Amazon SNS topic.
- **E.** Export the log group to Amazon S3 every 5 minutes and use Amazon S3 Event Notifications to send email.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, D

- A (correct): A metric filter turns matching log events into a CloudWatch metric. Counting events that contain ERROR gives the team a number to alarm on.
- B: A query that someone runs by hand from the console is not automated, so it cannot reliably notify the team within the 5-minute window.
- C: Subscription filters deliver to Lambda, Kinesis Data Streams, Data Firehose, or OpenSearch Service, not to SQS. SQS also cannot send email.
- D (correct): An alarm that uses the Sum statistic over a 5-minute period with a threshold of 20 fires when the error count is exceeded. An Amazon SNS topic with an email subscription delivers the notification.
- E: Export tasks are batch jobs for archiving logs. They are not designed for near real-time alerting, and the exported files would still need parsing to count errors.
</details>

## Question #8

A CloudOps engineer creates an Amazon CloudWatch Logs metric filter that counts HTTP 500 responses in a web server log group. The CloudOps engineer creates an alarm on the metric with a threshold of 10 in 5 minutes. During periods when the server logs only successful requests, the alarm shows INSUFFICIENT_DATA instead of OK. What should the CloudOps engineer do so that the alarm reports OK when there are no errors?

- **A.** Change the alarm period from 5 minutes to 1 minute.
- **B.** Change the alarm statistic from Sum to Average.
- **C.** Enable high-resolution storage on the metric.
- **D.** Set a default value of 0 on the metric filter.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

By default, a metric filter publishes nothing when no events match, so the alarm has no data points and shows INSUFFICIENT_DATA. A default value of 0 makes the filter report 0 when logs are ingested but no events match, so the alarm evaluates to OK. If no logs arrive at all, the filter still reports nothing. Treating missing data as not breaching covers that case too.
- A: A shorter period is evaluated more often but still finds no data points during quiet periods.
- B: Changing the statistic does not create data points. With no matching events, there is still nothing to average.
- C: High resolution changes how granular the stored data is. It does not create data points when no events match.
</details>

## Question #9

A company has a web application that runs on Amazon EC2 instances behind an Application Load Balancer (ALB). The company has one Amazon CloudWatch alarm for high CPU utilization on the instances and another alarm for high target response time on the ALB. On-call engineers are often paged when CPU utilization spikes briefly without affecting users. Engineers must be paged only when both conditions are true at the same time. Which solution will meet this requirement in the MOST operationally efficient way?

- **A.** Use a metric math expression that multiplies CPU by response time. Create an alarm on the product.
- **B.** Create an AWS Lambda function that runs every minute, reads the state of both alarms, and pages when both are in ALARM.
- **C.** Raise the CPU alarm threshold to 95% and its evaluation period to 15 minutes to reduce how often it fires.
- **D.** Create a composite alarm that combines both alarms with AND. Move the paging action from the child alarms to it.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

A composite alarm evaluates a rule expression over other alarms, such as ALARM(cpu) AND ALARM(latency). Putting the notification on the composite alarm and removing it from the child alarms pages only when both conditions are true, with no code to maintain. An actions suppressor alarm can also silence it during planned maintenance.
- A: The product of two unrelated metrics has no meaningful threshold. A high value could come from either metric alone, so it does not express that both are high.
- B: A polling function would work, but it is custom code to build, secure, and maintain. Composite alarms provide the same logic as a managed feature.
- C: A higher threshold reduces noise but still pages on CPU alone. It does not require high response time, and it can delay real alerts.
</details>

## Question #10

A company has an application on Amazon EC2 instances that tracks the number of orders that are waiting to be processed. The company must graph this value in Amazon CloudWatch and must create an alarm on the value. Which solution will meet these requirements?

- **A.** Enable VPC Flow Logs for the application subnets. Create an alarm on the size of the published flow logs.
- **B.** Enable AWS CloudTrail data events for the application. Create an alarm on the number of delivered events.
- **C.** Enable detailed monitoring on the instances. Create an alarm on the matching metric in the AWS/EC2 namespace.
- **D.** Update the application to publish the value as a custom metric by using the PutMetricData API. Create an alarm on the metric.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Only the application knows this business value, so the application must publish it. PutMetricData sends a custom metric to CloudWatch, where you can graph it and create alarms. The instance role needs the cloudwatch:PutMetricData permission. The CloudWatch agent's StatsD support and OpenTelemetry are other ways to publish custom metrics.
- A: Flow logs record metadata about IP traffic. They do not contain the number of waiting orders.
- B: CloudTrail records AWS API activity. It has no view of a value inside the application.
- C: Detailed monitoring sends the default EC2 metrics every minute instead of every 5 minutes. It does not add application values such as the number of waiting orders.
</details>

## Question #11

A company has an application that publishes a custom metric named FailedPayments only when a payment fails. An Amazon CloudWatch alarm monitors the metric with a threshold of 1. Long periods with no failures cause the alarm to change to INSUFFICIENT_DATA, which opens a ticket in the company's ticketing system. Which alarm setting should a CloudOps engineer change to stop the false tickets?

- **A.** Change the statistic to SampleCount.
- **B.** Treat missing data as missing.
- **C.** Treat missing data as breaching.
- **D.** Treat missing data as notBreaching.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

When no failures occur, no data points are published. Treating missing data as notBreaching tells CloudWatch to count those periods as within the threshold, so the alarm stays in OK.
- A: SampleCount still needs data points to evaluate. It does not change how the alarm handles periods with no data.
- B: Missing is the default behavior, and it is what causes the INSUFFICIENT_DATA state in the first place.
- C: Treating missing data as breaching would put the alarm into ALARM during quiet periods and create even more false tickets.
</details>

## Question #12

A company has an Amazon CloudWatch alarm on the p99 latency of an API. The alarm uses a 1-minute period and 1 evaluation period. One-minute spikes cause the alarm to fire several times each day. The alarm must fire only when latency is high for at least 3 of the last 5 minutes. How should a CloudOps engineer configure the alarm to meet this requirement?

- **A.** Set Datapoints to alarm to 3 and Evaluation periods to 5.
- **B.** Change the statistic from p99 to Minimum over 1 minute.
- **C.** Set Datapoints to alarm to 5 and Evaluation periods to 3.
- **D.** Set the period to 5 minutes and Evaluation periods to 3.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

An M out of N alarm fires when M of the last N data points breach. With 3 of 5 one-minute data points, a single spike does not fire the alarm, but a problem that lasts 3 minutes within any 5-minute window does.
- B: Minimum hides real latency problems, because one fast request in the minute keeps the value low. It changes what is measured instead of how long the problem must last.
- C: Datapoints to alarm cannot be larger than the number of evaluation periods, so this configuration is not valid.
- D: This requires three consecutive 5-minute periods to breach, so a real problem would take 15 minutes to alarm. It does not match the requirement of 3 of the last 5 minutes.
</details>

## Question #13

A company runs a legacy application on a single Amazon EC2 instance that has an Elastic IP address and Amazon EBS volumes. The application cannot run behind a load balancer. If the underlying host has a hardware problem, the instance must recover automatically with the same instance ID and IP address. Which solution will meet these requirements?

- **A.** Create an Amazon EventBridge rule that launches a new instance from the latest AMI when the host fails.
- **B.** Place the instance in an Auto Scaling group with a minimum, maximum, and desired capacity of 1.
- **C.** Create an Amazon CloudWatch alarm on StatusCheckFailed_System that uses the EC2 recover action.
- **D.** Create an Amazon CloudWatch alarm on StatusCheckFailed_Instance that uses the EC2 reboot action.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

A system status check failure points to a problem with the AWS hardware or host. The recover action moves the instance to new hardware and keeps the instance ID, private IP addresses, Elastic IP addresses, and EBS volumes. Many current instance types also recover automatically by default.
- A: A new instance launched from an AMI gets a new instance ID and would need extra steps to move the Elastic IP address and data volumes.
- B: An Auto Scaling group replaces an unhealthy instance with a new instance. The new instance has a new instance ID, which the scenario does not allow.
- D: An instance status check failure points to a problem inside the operating system, and a reboot stays on the same host. A reboot does not fix a hardware problem on the host.
</details>

## Question #14

A company has an Amazon CloudWatch alarm for a payment service. When the alarm enters the ALARM state, the company must start an AWS Step Functions state machine that collects diagnostics. The company also must invoke an existing AWS Lambda function that posts a message to a chat channel. The alarm's own actions already send Amazon SNS notifications. Which solution will meet these requirements with the LEAST operational overhead?

- **A.** Create a metric filter on the AWS CloudTrail log group that detects SetAlarmState calls and starts the workflows.
- **B.** Create an Amazon EventBridge rule that matches CloudWatch Alarm State Change events for the alarm and targets both.
- **C.** Add a Lambda alarm action that runs new code to start the state machine and then calls the chat function.
- **D.** Subscribe an Amazon SQS queue to the SNS topic, and poll the queue from an Amazon EC2 instance that starts both workflows.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

CloudWatch sends an event to the EventBridge default event bus every time an alarm changes state. One rule that matches the alarm name and the ALARM state can invoke up to five targets, including a Step Functions state machine and a Lambda function, without new code.
- A: When CloudWatch evaluates an alarm and changes its state, that is not a SetAlarmState API call in CloudTrail, so this would not detect the transitions reliably.
- C: Alarms can invoke a Lambda function directly, but this design needs new glue code to start the state machine and call the other function. EventBridge can send the event to both targets natively.
- D: Polling a queue from an EC2 instance adds a server to patch and run. It is far more effort than an EventBridge rule.
</details>

## Question #15

A company has 30 AWS accounts in AWS Organizations. The company's central operations team must search logs, view metrics, and view traces from all accounts in one place without copying the data. New accounts must be included automatically. Which solution will meet these requirements?

- **A.** Create subscription filters in every account that copy all log groups to a central account through Data Firehose.
- **B.** Set up Amazon CloudWatch cross-account observability with a monitoring account, and link the source accounts through Organizations.
- **C.** Create a cross-account IAM role in each account, and switch roles in the console to view the data for each account.
- **D.** Create an Amazon CloudWatch dashboard in each account. Share each dashboard publicly with the central operations team.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

CloudWatch cross-account observability links source accounts to a monitoring account. The monitoring account can search logs, graph metrics, and view traces from linked accounts without copying data, and an organization-wide setup links new accounts automatically.
- A: Subscription filters copy the data, which the team wants to avoid, and each new account would need its own setup. They also do not cover metrics or traces.
- C: Switching roles shows only one account at a time, so the team cannot search across all accounts together.
- D: Public dashboards expose data to anyone who has the link, and separate dashboards do not provide one place to search logs across accounts.
</details>

## Question #16

A company needs to give its support managers access to an Amazon CloudWatch dashboard that shows application health. The managers do not have AWS accounts, and the company does not want to create IAM identities for them. The dashboard contains internal hostnames and must not be visible to the public. What should a CloudOps engineer do to meet these requirements?

- **A.** Share the dashboard with the managers' email addresses.
- **B.** Create an IAM user for each manager that has console access and the CloudWatchReadOnlyAccess policy.
- **C.** Share the dashboard publicly. Send the link to the managers through the company's internal chat tool.
- **D.** Take a screenshot of the dashboard every hour with an AWS Lambda function, and email it to all of the managers.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

CloudWatch can share a dashboard with specific email addresses. Each person gets a link and signs in with a username and password that Amazon Cognito manages, so they can view the dashboard without an AWS account and without it being public.
- B: The scenario rules out creating IAM identities. Console access through IAM users also grants far more than one dashboard view.
- C: Anyone who has a public link can see the dashboard, which would expose the internal hostnames.
- D: Screenshots are custom work to maintain, they are out of date between runs, and they are not interactive.
</details>

## Question #17

A company runs an in-memory analytics application on m5.2xlarge Amazon EC2 instances. Amazon CloudWatch shows that memory utilization stays above 95% and that CPU utilization stays below 20%. The company must improve the application's performance. Which solution will meet this requirement MOST cost-effectively?

- **A.** Change the instances to a burstable performance instance type, such as the T family.
- **B.** Change the instances to a memory optimized instance type, such as the R family.
- **C.** Change the Amazon EBS volumes to io2 Block Express, and increase the provisioned IOPS.
- **D.** Change the instances to a compute optimized instance type, such as the C family.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Memory optimized instances are designed for workloads that process large data sets in memory. The R family has more memory for each vCPU than the M family, which fits a workload that is short of memory and uses little CPU.
- A: Burstable performance instances suit low, spiky CPU use. They do not address a shortage of memory.
- C: Faster storage does not add memory. The application would still run short of memory, and io2 volumes add cost.
- D: Compute optimized instances have less memory for each vCPU than the M family, so the memory shortage would get worse.
</details>

## Question #18

A company uses AWS Organizations. The company's security team requires API activity from every current and future account to be logged to a central Amazon S3 bucket. Auditors also must be able to prove that log files were not changed after delivery. Which solution will meet these requirements?

- **A.** Create a trail in each member account by using a StackSet. Enable S3 Versioning for the central bucket.
- **B.** Use AWS CloudTrail event history in each account, and download 90 days of events to the central bucket each month.
- **C.** Configure AWS CloudTrail Lake event data stores in every account, and export the events to the central bucket weekly.
- **D.** Create an organization trail from the management account with log file integrity validation enabled.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

An organization trail logs events for all accounts in the organization, including accounts that join later, and member accounts cannot change it. Log file integrity validation adds signed digest files, so auditors can run the validate-logs command to prove that files were not modified or deleted.
- A: Per-account trails can be changed or stopped by account administrators, and new accounts need extra setup. Versioning keeps old versions but does not prove that a file is unmodified.
- B: Event history covers only 90 days of management events, and manual downloads are neither reliable nor tamper evident.
- C: Weekly exports leave gaps, and an export is not a validated record of the original delivered log files. CloudTrail Lake also closed to new customers on May 31, 2026.
</details>

## Question #19

A company stores invoices in an Amazon S3 bucket. Objects are being deleted from the bucket, and the company does not know who is deleting them. An AWS CloudTrail trail already logs management events. The company must identify the IAM principal behind future deletions. What should a CloudOps engineer do to meet this requirement?

- **A.** Enable CloudTrail data events for the bucket.
- **B.** Configure S3 Versioning.
- **C.** Enable CloudTrail Insights events.
- **D.** Configure VPC Flow Logs for the VPC that the application uses to reach the bucket.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Object-level actions such as GetObject, PutObject, and DeleteObject are data events, which trails do not log by default. Logging data events for the bucket records the principal, source IP address, and time of each deletion.
- B: Versioning protects data by keeping a delete marker and earlier versions, but it does not record who made the request.
- C: Insights detects unusual API call rates and API error rates. It does not log individual object-level calls or who made each one.
- D: Flow logs record IP traffic metadata only. They do not show API actions or IAM identities, and requests to S3 might not even pass through that VPC.
</details>

## Question #20

A company needs to receive an alert when the volume of write API calls in its AWS account changes sharply from normal, for example, when a script starts to create hundreds of security groups. The company does not want to define a threshold for each API. Which solution will meet these requirements?

- **A.** Run an Amazon Athena query on the trail's Amazon S3 bucket every hour, and compare the results with those of the prior week.
- **B.** Create a metric filter for each write API in the trail's log group. Create an alarm with a static threshold.
- **C.** Configure AWS CloudTrail Insights for the trail. Route Insights events to an Amazon SNS topic with an Amazon EventBridge rule.
- **D.** Configure AWS Config recording for all resource types. Create a rule that counts the configuration changes.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

CloudTrail Insights learns the normal rate of write management API calls and API error rates, and it records an Insights event when activity is unusual. No per-API thresholds are needed, and an EventBridge rule can send the events to an SNS topic.
- A: A custom hourly comparison is code to build and maintain, and it alerts late.
- B: This requires a filter and a threshold for every API, which the company wants to avoid. Static thresholds also do not adapt to normal patterns.
- D: Config records resource configuration changes and evaluates compliance. A custom rule that counts changes is not a built-in way to detect unusual API call rates.
</details>

## Question #21

A company runs Kubernetes applications on Amazon EKS. The applications already expose Prometheus metrics. The company needs a fully managed way to collect and store these metrics and to build dashboards. The company does not want to run Prometheus servers or agents in the cluster. Which solution will meet these requirements?

- **A.** Run a self-managed Prometheus server on Amazon EC2 that scrapes the cluster. Install Grafana on the same instance.
- **B.** Install the Amazon CloudWatch agent as a DaemonSet with Prometheus scraping enabled, and build CloudWatch dashboards.
- **C.** Configure EKS control plane logging. Use Amazon CloudWatch Logs Insights to query the Prometheus metrics in the logs.
- **D.** Use an Amazon Managed Service for Prometheus managed collector, and visualize the workspace in Amazon Managed Grafana.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

An Amazon Managed Service for Prometheus collector is an agentless scraper that AWS runs for you. It scrapes Prometheus metrics from the EKS cluster into a managed workspace, and Amazon Managed Grafana can query that workspace for dashboards.
- A: A self-managed server is not fully managed. The company would need to patch, scale, and back up both Prometheus and Grafana.
- B: This works, but it runs agents inside the cluster, which the company wants to avoid.
- C: Control plane logs do not contain application Prometheus metrics, and Logs Insights is not a metrics store.
</details>

## Question #22

A company has a support chatbot that calls a foundation model through Amazon Bedrock. The company's operations team must keep a copy of every prompt and model response for troubleshooting. Which solution will meet this requirement?

- **A.** Install the Amazon CloudWatch agent on the Bedrock model endpoint to collect the prompts and the responses.
- **B.** Configure model invocation logging in Bedrock, and deliver the logs to Amazon CloudWatch Logs or Amazon S3.
- **C.** Enable AWS CloudTrail data events for Bedrock.
- **D.** Create an AWS Config rule that records each Bedrock invocation as a configuration item for review.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Model invocation logging is disabled by default. When it is on, Bedrock records the request data, response data, and metadata for calls through the bedrock-runtime endpoint in the account and Region, and delivers them to CloudWatch Logs, Amazon S3, or both. To alert on throttling, use a separate CloudWatch alarm on the InvocationThrottles metric.
- A: Bedrock is a managed service, so there are no model hosts for you to install an agent on.
- C: CloudTrail records who called the Bedrock API and when. It is an audit log of API activity, so it does not keep the full prompt and response text.
- D: Config tracks resource configurations, not individual API requests and their content.
</details>

## Question #23

A company has an AWS Lambda function that sometimes runs much longer than normal. A CloudOps engineer needs to find the 20 slowest invocations from the last 24 hours, with their request IDs, by using the function's log group. Which solution will meet this requirement with the LEAST operational overhead?

- **A.** Export the log group to Amazon S3, and then use Amazon Athena to parse the REPORT lines and sort them by duration.
- **B.** Create a metric filter that extracts the duration value, and view the metric on an Amazon CloudWatch graph.
- **C.** Run an Amazon CloudWatch Logs Insights query that filters REPORT lines and sorts by @duration in descending order.
- **D.** Enable Lambda Insights, and wait 24 hours for the function's performance dashboard to fill with data.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Logs Insights automatically discovers fields in Lambda REPORT log lines, including @duration and @requestId. A query such as filter @type = "REPORT" | sort @duration desc | limit 20 returns the slowest invocations directly.
- A: This would work, but exporting the logs and setting up Athena is much more effort than one query on data that is already in CloudWatch Logs.
- B: A metric filter applies only to new log events and produces aggregated numbers. It cannot return the request IDs of individual invocations.
- D: Lambda Insights collects data only after it is enabled, so it cannot show the past 24 hours.
</details>

## Question #24

A company must stream application logs from Amazon CloudWatch Logs in several AWS accounts to a central Amazon S3 bucket in a logging account. Logs must arrive within a few minutes of each event and must be compressed when stored. Which solution will meet these requirements?

- **A.** Configure S3 Replication from each account's log bucket to the central bucket with S3 Replication Time Control.
- **B.** Schedule a daily CloudWatch Logs export task in each account that writes the log groups to the central bucket.
- **C.** Install the CloudWatch agent in the logging account. Configure it to read the log groups from every account.
- **D.** Create subscription filters to a cross-account log destination that delivers through Amazon Data Firehose to S3.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Subscription filters stream log events in near real time. A CloudWatch Logs destination in the logging account can receive events from other accounts and pass them to Amazon Data Firehose, which buffers, compresses, and delivers them to Amazon S3.
- A: The logs are in CloudWatch Logs, not in S3 buckets, so there is nothing for S3 Replication to copy.
- B: Daily exports do not meet the requirement to deliver logs within a few minutes.
- C: The CloudWatch agent collects logs from the host that it runs on. It cannot pull log groups from other accounts.
</details>

## Question #25

A company stores debug logs in Amazon CloudWatch Logs with the retention setting Never expire. The logs are needed only for occasional investigations within 30 days, and the company does not use metric filters or alarms on them. CloudWatch Logs costs are growing every month. Which combination of steps will reduce costs and still meet these requirements? (Select TWO.)

- **A.** Use the Essentials log class (formerly Infrequent Access) for new debug log groups.
- **B.** Enable high-resolution storage for the debug log groups.
- **C.** Set the retention period of the debug log groups to 30 days.
- **D.** Export the logs to Amazon S3 daily and keep the CloudWatch copy too.
- **E.** Create a metric filter that counts debug lines per minute.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, C

- A (correct): The Essentials log class (formerly Infrequent Access) has a lower ingestion price and still supports most Logs Insights query commands. It does not support features such as metric filters, which the team does not use. The class is chosen when the log group is created.
- B: There is no high-resolution storage setting for log groups. High resolution applies to metrics, and it would not lower costs.
- C (correct): Logs that never expire keep adding storage cost. A 30-day retention period deletes older events automatically and still covers the investigation window.
- D: Exporting adds S3 storage without removing the CloudWatch copy, so total cost goes up.
- E: A metric filter creates a custom metric, which adds cost and does not reduce log storage.
</details>

## Question #26

A CloudOps engineer configures Amazon S3 Event Notifications on a bucket to publish to an Amazon SNS topic when objects are created. When the CloudOps engineer saves the configuration, Amazon S3 returns the error Unable to validate the following destination configurations. What should the CloudOps engineer do to resolve this issue?

- **A.** Enable S3 Versioning for the bucket, because event notifications need a versioned bucket to validate.
- **B.** Update the Amazon SNS topic access policy to allow the Amazon S3 service principal to publish from that bucket.
- **C.** Attach an IAM policy to the engineer's user that allows the sns:Publish action on all topics in the account.
- **D.** Create a gateway VPC endpoint for Amazon S3.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Amazon S3 publishes the notification as the s3.amazonaws.com service principal, so the topic's access policy must allow that principal to call sns:Publish. Conditions on aws:SourceArn and aws:SourceAccount limit the permission to that bucket. S3 checks this permission when the configuration is saved.
- A: Event notifications work on unversioned buckets. Versioning does not affect destination validation.
- C: The notification is sent by the S3 service, not by the engineer. The engineer's own permissions do not let S3 publish to the topic.
- D: Event notifications are delivered between AWS services. A VPC endpoint has no effect on this delivery.
</details>

## Question #27

A company's security policy requires every Amazon SNS topic to use server-side encryption. A CloudOps engineer enables encryption with the AWS managed key (aws/sns) for a topic that receives Amazon CloudWatch alarm notifications. CloudWatch alarms still change state, but notifications stop arriving. What should the CloudOps engineer do to restore notifications and keep encryption?

- **A.** Add a statement to the topic access policy that allows the CloudWatch service principal to call sns:Subscribe.
- **B.** Re-create each CloudWatch alarm.
- **C.** Disable encryption on the topic during business hours, and turn it back on with an Amazon EventBridge schedule.
- **D.** Encrypt the topic with a customer managed AWS KMS key whose key policy lets the CloudWatch service use the key.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

The key policy of the AWS managed key aws/sns cannot be edited, so it cannot grant CloudWatch permission to use the key. With a customer managed key, the key policy can allow the cloudwatch.amazonaws.com service principal the kms:Decrypt and kms:GenerateDataKey* actions it needs to publish to the encrypted topic.
- A: Publishing needs sns:Publish and access to the KMS key. Allowing sns:Subscribe does not help, because the missing piece is the key permission.
- B: The alarms are not the problem. They would still fail to publish because the CloudWatch service cannot use the AWS managed key.
- C: Turning off encryption breaks the security policy, and only alarms that fire during the unencrypted window would notify.
</details>

## Question #28

A company runs Amazon EC2 instances. AWS sometimes schedules maintenance or retirement for the instances. The company's operations team often misses the emails that go to the account's root email address. Scheduled change notices for Amazon EC2 must reach an on-call distribution list automatically. Which solution will meet this requirement?

- **A.** Create an Amazon EventBridge rule for AWS Health events from the EC2 service that targets an Amazon SNS topic for the list.
- **B.** Use AWS Trusted Advisor to check for scheduled instance events, and email its weekly summary to the distribution list.
- **C.** Create an Amazon CloudWatch alarm on the StatusCheckFailed metric for each instance that notifies the distribution list.
- **D.** Create an AWS Config rule that checks for retired instances and sends its findings to the distribution list daily.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

AWS Health sends events, including scheduled changes such as instance retirement and maintenance, to EventBridge. A rule that matches aws.health events for EC2 can send them to an SNS topic that the on-call list subscribes to. The AWS Health Dashboard shows the same events.
- B: Trusted Advisor checks cost, security, and other best practices. Scheduled maintenance notices come from AWS Health, and a weekly email would arrive too late.
- C: Status checks report failures that are happening now. They do not warn about maintenance that AWS has scheduled for the future.
- D: Config evaluates resource configurations. It does not receive AWS Health scheduled change notices.
</details>

## Question #29

A company's public website sometimes returns errors on the checkout page. Customers report the problem before the company's operations team notices. The company must detect a broken checkout flow within 5 minutes, including steps that need a web browser. Which solution will meet these requirements?

- **A.** Create an Amazon Route 53 health check that requests the home page every 30 seconds from several AWS Regions.
- **B.** Create an alarm on the ALB HealthyHostCount metric.
- **C.** Enable access logs for the ALB. Run an Amazon Athena query each morning to find the failed checkout requests.
- **D.** Create an Amazon CloudWatch Synthetics canary that runs a browser script against the checkout flow every 5 minutes.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Synthetics canaries are scripts that run on a schedule and can drive a headless browser through multi-step flows such as adding to cart and checking out. Failures and latency are reported as CloudWatch metrics that you can alarm on, so the team finds problems before customers do.
- A: A Route 53 health check requests one URL and checks the response. It cannot perform the multi-step browser actions needed to test checkout.
- B: Targets can pass health checks while the checkout flow is broken, for example when a downstream payment call fails.
- C: Analyzing logs once a day finds problems hours later, not within 5 minutes.
</details>

## Question #30

A company has an online store. The number of orders per minute follows a strong daily and weekly pattern. A static threshold alarm either misses drops at night or fires falsely during quiet hours. The company needs an alert when the order rate is unusually low for the time of day. Which solution will meet this requirement in the MOST operationally efficient way?

- **A.** Create 24 alarms with a different static threshold for each hour. Enable each alarm on an hourly schedule.
- **B.** Use a metric math expression that divides the order rate by 24. Set a static threshold on the result.
- **C.** Create an Amazon CloudWatch alarm based on an anomaly detection band, and alert when the metric drops below the band.
- **D.** Write an AWS Lambda function that compares the current rate with last week's rate and publishes an alert to Amazon SNS.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Anomaly detection trains a model on the metric's history, including daily and weekly patterns, and creates a band of expected values. An alarm on values below the band fires when orders are unusually low for that time, with no thresholds to maintain.
- A: Hourly thresholds would need constant tuning and do not handle weekly patterns. Turning alarms on and off on a schedule adds even more work.
- B: Dividing by a constant only scales the metric. It still needs a static threshold, so it has the same problem.
- D: This is custom code to build and maintain, and one comparison with last week is easily thrown off by a holiday or one unusual week.
</details>

## Question #31

A CloudOps engineer uses AWS CloudFormation to create an Amazon EventBridge rule that sends Amazon EC2 instance state-change events to an AWS Lambda function. The rule's target does not specify an IAM role. When instances stop, the rule's MatchedEvents metric increases, and its FailedInvocations metric increases at the same rate. The function never runs. What is the MOST likely cause of this issue?

- **A.** The event pattern in the rule does not match EC2 Instance State-change Notification events.
- **B.** The Lambda function's execution role does not allow the function to write to Amazon CloudWatch Logs.
- **C.** The Lambda function's resource-based policy does not allow EventBridge to invoke the function.
- **D.** The EventBridge rule was created on the default event bus instead of on a custom event bus.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

MatchedEvents shows that the pattern matches, and FailedInvocations shows that delivery to the target fails. When the target has no execution role, EventBridge relies on the function's resource-based policy. In CloudFormation, add an AWS::Lambda::Permission resource that allows events.amazonaws.com to invoke the function. Alternatively, specify an IAM role on the target that allows lambda:InvokeFunction.
- A: If the pattern did not match, MatchedEvents would not increase. The rule matches events but fails to deliver them.
- B: Missing log permissions stop the function from writing logs, but the function would still be invoked. FailedInvocations shows that EventBridge cannot call the function at all.
- D: AWS service events such as EC2 state changes are delivered to the default event bus, so the default bus is the correct place for this rule.
</details>

## Question #32

A company has an Amazon EventBridge rule that sends Amazon GuardDuty findings to an Amazon SNS topic. The topic emails the company's security team. Each email contains the full raw JSON event and is hard to read. The security team needs a short message that includes only the finding type, severity, and account ID. What should a CloudOps engineer do to meet this requirement?

- **A.** Add a filter policy to the SNS subscription that removes every field except type, severity, and account.
- **B.** Configure an input transformer on the rule's target that maps the three fields into a custom message template.
- **C.** Change the event pattern of the rule to match only the finding type, severity, and account fields.
- **D.** Change the SNS subscription protocol from Email to Email-JSON.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

An input transformer has an input path that extracts values from the event, such as $.detail.type and $.detail.severity, and a template that builds the text sent to the target. The SNS topic then receives only the short message.
- A: SNS filter policies decide whether a subscriber receives a message. They do not remove fields from the message body.
- C: An event pattern decides which events match the rule. It does not change the content that is sent to the target.
- D: Email-JSON sends the raw JSON message, which is even less readable for people. It does not reduce the content.
</details>

## Question #33

A company has 20 workload accounts in AWS Organizations. A central operations account must receive the Amazon EC2 Auto Scaling events from every workload account so that one set of rules can start automation. Which solution will meet this requirement in the MOST operationally efficient way?

- **A.** Create an Amazon SNS topic in each workload account. Subscribe an AWS Lambda function in the central account that forwards the events locally.
- **B.** Configure an organization trail. Create an Amazon EventBridge rule in the central account for the Auto Scaling events that the trail records.
- **C.** Create an Amazon EventBridge rule in the central account with an event pattern that lists the account IDs of all 20 workload accounts.
- **D.** Create rules in each workload account that send the events to the central account's event bus. Allow the organization in that bus's policy.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

EventBridge can deliver events to an event bus in another account as a rule target. A resource-based policy on the central bus that allows the organization (aws:PrincipalOrgID) lets every workload account put events, and rules in the central account then trigger the automation.
- A: This works, but it adds topics and forwarding code to maintain in 20 accounts. EventBridge cross-account delivery does the same thing natively.
- B: Auto Scaling launch and terminate events are service events, not API records in CloudTrail. An organization trail also does not deliver events to EventBridge in another account.
- C: Events are delivered only to event buses in the account where they occur. A rule in the central account cannot see events from other accounts unless they are sent to it.
</details>

## Question #34

A company's production Amazon EC2 instance was terminated yesterday. A CloudOps engineer must identify which IAM principal terminated the instance and when. The company did not configure any additional logging before the event. Which solution will meet these requirements with the LEAST operational overhead?

- **A.** Search AWS CloudTrail Event history for the TerminateInstances event. Review the user identity in the event.
- **B.** Use AWS Config to review the instance's compliance history. Review the rule that evaluated the instance last.
- **C.** Run an Amazon CloudWatch Logs Insights query on the instance's logs. Review the last operating system events.
- **D.** Query VPC Flow Logs for the instance's network interface. Review the source of the last accepted connection.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

CloudTrail is enabled by default, and Event history keeps the past 90 days of management events at no extra cost. TerminateInstances is a management event, and its record shows who made the call, when, and from where.
- B: AWS Config records resource configuration and compliance, and it must be set up before the event. Compliance history does not show who called the API.
- C: Operating system logs do not record the AWS API call that terminated the instance, and they need an agent that was set up before the event.
- D: Flow logs record network traffic, not API calls, and they must be enabled before the event.
</details>

## Question #35

A company has an Amazon EventBridge rule that sends events to a partner's webhook through an API destination. During partner outages, some events are lost after EventBridge stops retrying. The company must keep every event that cannot be delivered so that the company can resend the events later. What should a CloudOps engineer do to meet this requirement?

- **A.** Set the retry policy of the rule to a maximum event age of 30 days.
- **B.** Create an archive on the API destination for undelivered events.
- **C.** Configure an Amazon SQS dead-letter queue on the rule's target.
- **D.** Configure AWS CloudTrail data events for the event bus that the rule uses.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

When EventBridge exhausts the retry policy for a target, it can send the event to an SQS dead-letter queue instead of dropping it. The queue keeps the failed events with error details so the company can resend them after the partner recovers.
- A: The maximum event age in a retry policy is 24 hours. Events that are still undelivered after that are dropped unless a dead-letter queue is configured.
- B: Archives are created on event buses, not on API destinations, and an archive does not track which deliveries failed.
- D: CloudTrail records API calls made to EventBridge. It does not store the event payloads that failed delivery.
</details>

## Question #36

A company runs hundreds of Amazon EC2 instances and Amazon EBS volumes across several accounts in AWS Organizations. The company suspects that many of the resources are over-provisioned. A CloudOps engineer must identify which resources to resize based on historical utilization data. Which solution will meet this requirement with the LEAST operational overhead?

- **A.** Create an AWS Config rule for each instance type in each account. Review the compliance results of each rule.
- **B.** Create an Amazon CloudWatch dashboard in each account. Compare the CPUUtilization metric of each instance manually.
- **C.** Export AWS CloudTrail logs to Amazon S3. Query the RunInstances events in the logs by using Amazon Athena.
- **D.** Opt in to AWS Compute Optimizer for the organization. Review the recommendations for the instances and the volumes.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Compute Optimizer analyzes the configuration and utilization metrics of resources, including EC2 instances and EBS volumes, and gives rightsizing recommendations. It supports the management account of an organization and its member accounts. Installing the CloudWatch agent adds memory metrics to the analysis.
- A: AWS Config can check whether an instance type is allowed. It does not analyze utilization or recommend a size.
- B: This can show utilization, but comparing hundreds of resources manually is a lot of work, and it does not produce sizing recommendations.
- C: CloudTrail records API activity, such as who launched an instance. It does not contain utilization data.
</details>

## Question #37

A company has a web server on an Amazon EC2 instance. The disk fills up every few weeks because of old log files. An Amazon CloudWatch alarm already monitors disk usage on the instance. The old log files must be removed automatically when the alarm fires, without anyone logging in to the instance. Which solution will meet these requirements with the LEAST operational overhead?

- **A.** Use an Amazon EventBridge rule on the alarm's ALARM state to start an Automation runbook that runs the cleanup command.
- **B.** Create an AWS Lambda function that connects to the instance over SSH with a stored key and deletes the old log files.
- **C.** Enable Amazon EBS Elastic Volumes auto-growth.
- **D.** Replace the instance every few weeks with a new instance from the AMI by using an Auto Scaling scheduled action.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

EventBridge can start a Systems Manager Automation runbook as a rule target. The runbook can use the aws:runCommand action to run a cleanup script on the instance through SSM Agent, so no one logs in and no SSH keys are needed.
- B: SSH from Lambda requires network access to the instance and a stored private key, which adds security risk and code to maintain.
- C: EBS has no automatic growth feature. Growing the volume would also hide the problem and increase cost.
- D: Replacing instances on a schedule is disruptive and does not react to the alarm. Logs could still fill the disk between replacements.
</details>

## Question #38

A CloudOps engineer is writing a custom AWS Systems Manager Automation runbook that restarts a production database cluster. Company policy requires a member of the database team to approve each restart before it happens. What should the CloudOps engineer do to meet this requirement?

- **A.** Add an aws:approve step before the restart steps. List the database team's IAM principals as approvers.
- **B.** Add an aws:assertAwsResourceProperty step that checks whether the database team signed in that day.
- **C.** Add an aws:sleep step of 24 hours before the restart steps.
- **D.** Add an aws:executeScript step that emails the database team and waits for each reply before it continues.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

The aws:approve action pauses an Automation run until the required number of designated approvers approve or reject it. Approvers can be IAM users or roles, and an SNS topic can notify them that an approval is waiting.
- B: This step checks a property of an AWS resource. Whether someone signed in is not an approval of the restart.
- C: A sleep step only delays the restart. The restart would still happen without anyone approving it.
- D: Scripts in aws:executeScript have a short time limit and cannot wait for an email reply. Building custom approval logic is unnecessary when aws:approve exists.
</details>

## Question #39

A company must run the same AWS Systems Manager Automation runbook to enable a security setting in 40 AWS accounts across 3 AWS Regions. The accounts are members of an organization in AWS Organizations. Which solution will meet this requirement in the MOST operationally efficient way?

- **A.** Write a script that loops over the accounts and Regions and assumes a role to start each run.
- **B.** Sign in to each of the 40 accounts, and start the runbook in each of the 3 Regions from the console.
- **C.** Share the runbook with each account, and ask each account owner to start it in their own Regions.
- **D.** Run the runbook once from the management or delegated administrator account by targeting the OUs and Regions.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Automation supports multi-account and multi-Region runs. From the management account or a delegated administrator account, you choose target accounts or OUs and Regions, and Automation runs the runbook in each one by assuming an execution role in the target accounts.
- A: A custom script works, but it is code to write, secure, and maintain. Automation provides this capability natively.
- B: 120 manual runs take a long time and are easy to get wrong or skip.
- C: Depending on 40 account owners is slow and hard to track, and some runs might never happen.
</details>

## Question #40

A CloudOps engineer must run an AWS Systems Manager Automation runbook that patches and reboots 300 Amazon EC2 instances tagged Env=Prod. No more than 10% of the instances can be offline at the same time. The run must stop if more than 5 instances fail. Which Automation settings will meet these requirements?

- **A.** Target the Env=Prod tag, with concurrency set to 30 and the error threshold set to 0%.
- **B.** Target the Env=Prod tag, with concurrency set to 10% and the error threshold set to 5.
- **C.** Target a resource group, with concurrency set to 100% and the error threshold set to 10%.
- **D.** Target each instance ID in a separate run. Start each run after the last one ends.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Rate control lets you target resources by tag and limit concurrency as a number or a percentage. A concurrency of 10% keeps no more than 30 instances in progress at once, and an error threshold of 5 stops the run when more than 5 instances fail.
- A: A concurrency of 30 works, but an error threshold of 0% stops the run after the first failure, which is stricter than required.
- C: 100% concurrency patches and reboots every instance at the same time, which takes the whole fleet offline.
- D: Hundreds of separate runs add a lot of manual work. Rate controls exist to do this in a single run.
</details>

## Question #41

A company's on-call engineers spend hours during each incident correlating Amazon CloudWatch metrics and logs with recent deployments and code changes in GitHub. An investigation must start automatically when a high-severity CloudWatch alarm fires. The company also needs a root cause analysis and mitigation steps. Which solution will meet these requirements with the LEAST operational overhead?

- **A.** Create a CloudWatch dashboard that shows metrics, logs, and deployment markers for each service in a single view.
- **B.** Configure AWS CloudTrail Insights.
- **C.** Configure AWS Ops Agent (formerly AWS DevOps Agent) with GitHub access, and start investigations from the alarms.
- **D.** Build an AWS Step Functions workflow that collects metrics, logs, and commit history, and emails them to the on-call team.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

AWS Ops Agent investigates incidents on its own when an alert arrives. A CloudWatch alarm can start an investigation by sending its event to the agent's webhook. The agent correlates telemetry with code repositories and deployment history, and it reports root cause findings and a mitigation plan, which reduces mean time to resolution. The exam guide still uses the older name, AWS DevOps Agent, so know both.
- A: A dashboard puts data in one place, but engineers still have to correlate it and find the root cause by hand.
- B: Insights detects unusual API call rates and API error rates. Most application incidents are not caused by API call volume, and Insights provides no root cause analysis.
- D: This gathers data but still leaves the analysis to people, and the workflow is custom code to build and maintain.
</details>

## Question #42

A CloudOps engineer uses Kiro to write AWS CloudFormation templates and remediation scripts. Company standards require CostCenter and Owner tags on every resource, and all scripts must use the company's logging library. The CloudOps engineer does not want to repeat these standards in every chat session. Which Kiro feature should the CloudOps engineer use?

- **A.** An agent hook that runs each time a file in the project is deleted
- **B.** A Model Context Protocol server that stores each tag value
- **C.** A spec that is regenerated at the start of every chat session
- **D.** Steering files in the .kiro/steering folder of the workspace

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Steering files are Markdown files that give Kiro persistent knowledge of a project's conventions and standards. Workspace steering in .kiro/steering applies to every session in that project, so the tagging and logging rules are followed without being repeated.
- A: Hooks run an agent action when an event occurs, such as saving a file. A delete trigger does not teach Kiro the team's standards when it writes new code.
- B: MCP servers connect Kiro to external tools and data. They are not where team coding conventions belong.
- C: Specs capture the requirements, design, and tasks for a specific feature. Regenerating one for every session does not give persistent, project-wide standards.
</details>

## Question #43

A CloudOps engineer uses Kiro to help investigate a latency problem. Kiro must read live Amazon CloudWatch metrics, alarms, and logs from the account while it drafts a remediation runbook. Kiro must be able to read data only. What should the CloudOps engineer do to meet these requirements?

- **A.** Export the CloudWatch data to a CSV file every hour, and add each file to the Kiro workspace manually.
- **B.** Create an agent hook that grants Kiro the AdministratorAccess policy each time that a file is saved.
- **C.** Configure an AWS MCP server for CloudWatch in Kiro that uses an IAM role with read-only permissions.
- **D.** Paste the root user's access keys into a Kiro steering file.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Kiro uses the Model Context Protocol (MCP) to connect to external tools. AWS provides MCP servers that let an agent query services such as CloudWatch, and the credentials that the server uses decide what it can do. A read-only role meets the requirement.
- A: Hourly CSV exports are manual work and give Kiro stale data instead of live metrics.
- B: Hooks run agent actions on IDE events. Granting administrator access breaks the read-only requirement.
- D: Root user access keys should never be created or shared, and steering files are plain-text project guidance, not a credential store.
</details>

## Question #44

A CloudOps engineer creates an Amazon CloudWatch alarm on the HTTPCode_Target_5XX_Count metric of an Application Load Balancer. The alarm has a threshold of 50 errors in 5 minutes and uses the Average statistic. During an incident, the access logs show more than 300 errors in 5 minutes, but the alarm stays in the OK state. What should the CloudOps engineer do to resolve this issue?

- **A.** Change the alarm period from 5 minutes to 1 hour.
- **B.** Enable access logging for the target group as well.
- **C.** Change the alarm statistic from Average to Sum.
- **D.** Change the alarm statistic from Average to Minimum.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Count metrics such as HTTPCode_Target_5XX_Count should be alarmed on with the Sum statistic. Average divides the total by the number of data points received, so it stays low. Sum shows the real number of errors in the period.
- A: A longer period changes the time window and would delay alerts. The problem is the statistic, not the period.
- B: The access logs already show the errors. More logs do not change how the alarm evaluates the metric.
- D: Minimum reports the smallest value seen in the period, which makes the alarm even less likely to fire.
</details>

## Question #45

A company's application runs behind an Application Load Balancer. After a deployment, users receive HTTP 503 errors. The HTTPCode_ELB_503_Count metric is high, and the HTTPCode_Target_5XX_Count and HealthyHostCount metrics for the target group have stopped reporting data. What is the MOST likely cause of this issue?

- **A.** The targets are taking longer than the idle timeout to respond.
- **B.** The target group has no registered targets to route requests to.
- **C.** The application on the targets is throwing unhandled exceptions.
- **D.** The ALB security group blocks inbound HTTPS from the internet.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

An ELB 503 error commonly means that the target group has no registered targets. HealthyHostCount is reported only while targets are registered, so its missing data fits that cause. The deployment most likely deregistered the targets. If the targets were registered but all unhealthy, the ALB would fail open and still send them requests.
- A: Responses that take too long cause 504 Gateway Timeout errors from the load balancer, not 503 errors.
- C: Application errors would appear as target 5XX responses, but HTTPCode_Target_5XX_Count shows no data.
- D: If the security group blocked clients, their requests would never reach the load balancer, so it could not return a 503 error.
</details>

## Question #46

A company has an AWS Lambda function that processes images that are uploaded to Amazon S3. During a marketing campaign, the function's Throttles metric rises sharply, and ConcurrentExecutions for the account in that AWS Region levels off at 1,000. Other functions in the account also are being throttled. What should a CloudOps engineer do to resolve this issue?

- **A.** Increase the memory of the function to process more images with each invocation.
- **B.** Enable provisioned concurrency for every function in the account to remove throttles.
- **C.** Set reserved concurrency of 1,000 on the image function to allow it to scale further.
- **D.** Request an increase to the Lambda concurrent executions quota through Service Quotas.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

The account has reached its Regional concurrency limit, which affects every function in the account. Requesting a higher concurrent executions quota through Service Quotas raises the ceiling for all functions.
- A: More memory can shorten each run, but it does not raise the account concurrency limit that causes the throttles.
- B: Provisioned concurrency also counts against the account limit, and it adds cost. It does not raise the ceiling.
- C: Reserved concurrency carves capacity out of the existing account limit and cannot raise it. Lambda also keeps 100 units unreserved for other functions, so it would reject a reservation of 1,000 in this account.
</details>

## Question #47

A company has worker instances that read jobs from an Amazon SQS queue. Every job must start within 10 minutes of being queued. A CloudOps engineer needs an alarm that warns when this requirement is at risk. Which metric should the alarm use?

- **A.** NumberOfEmptyReceives
- **B.** ApproximateAgeOfOldestMessage
- **C.** NumberOfMessagesSent
- **D.** SentMessageSize

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

ApproximateAgeOfOldestMessage shows how long the oldest unprocessed message has waited. An alarm below 10 minutes, for example at 8 minutes, warns the team before jobs miss their start target.
- A: Empty receives are polls that found no messages, which shows idle workers, not delays.
- C: This counts messages added to the queue. A high value does not show whether workers are falling behind.
- D: Message size does not show how long jobs wait in the queue.
</details>

## Question #48

A company needs to right-size 200 Amazon EC2 instances. AWS Compute Optimizer marks many of the instances as over-provisioned. However, the application team says that the workloads are memory-bound and would fail on smaller instances. What should a CloudOps engineer do to get more accurate recommendations?

- **A.** Enable detailed monitoring on the instances.
- **B.** Switch the instances to burstable performance types.
- **C.** Export the recommendations to Amazon S3, and remove instances with high memory use from the results.
- **D.** Install the Amazon CloudWatch agent to publish memory utilization.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

By default, Compute Optimizer analyzes metrics that EC2 provides, such as CPU and network, and it cannot see memory. When the CloudWatch agent publishes memory utilization, Compute Optimizer uses it and stops recommending smaller instances for memory-bound workloads. Enhanced infrastructure metrics can also extend the lookback period to 3 months.
- A: Compute Optimizer already uses CPU data. More frequent CPU data does not tell it about memory pressure.
- B: Changing instance families just to collect a different metric could hurt performance, and it still would not provide memory data.
- C: Filtering results by hand is manual work and does not make the remaining recommendations any more accurate.
</details>

## Question #49

A company runs an internal reporting application on a t3.large Amazon EC2 instance in standard credit mode. Every afternoon, report generation becomes very slow. Amazon CloudWatch shows CPUCreditBalance falling to 0 and CPUUtilization staying flat at about 30%. Which solution will resolve this issue with the LEAST operational overhead?

- **A.** Attach a larger gp3 volume to the instance.
- **B.** Configure detailed monitoring for the instance.
- **C.** Change the instance to unlimited credit mode.
- **D.** Move the instance to a cluster placement group.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

When a burstable instance in standard mode runs out of CPU credits, it is held to its baseline performance, which is 30% for a t3.large. Unlimited mode lets the instance burst above the baseline without credits, for an extra charge. If the load stays high most of the time, a fixed-performance instance such as an M-family instance is a better long-term choice.
- A: The bottleneck is CPU credits, not storage. A larger volume does not change CPU throttling.
- B: Detailed monitoring gives more frequent metrics. It does not add CPU capacity.
- D: Cluster placement groups reduce network latency between instances. They do not affect CPU credits.
</details>

## Question #50

A company runs a tightly coupled high performance computing (HPC) application on Amazon EC2 instances. The nodes exchange large amounts of data and need the lowest possible network latency between them. The company accepts the risk of running all nodes in one Availability Zone. Which EC2 placement strategy should a CloudOps engineer use to meet these requirements?

- **A.** An Auto Scaling group with no placement group
- **B.** A partition placement group with 3 partitions
- **C.** A spread placement group across Availability Zones
- **D.** A cluster placement group in one Availability Zone

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

A cluster placement group packs instances close together inside one Availability Zone. This gives the low-latency network performance that tightly coupled node-to-node communication needs. A shared hardware failure can affect more nodes, which the company accepts.
- A: Without a placement group, Amazon EC2 does not keep the instances physically close, so latency between nodes is higher and less consistent.
- B: A partition placement group separates groups of instances onto different racks to limit the effect of a hardware failure. It suits large distributed workloads such as HDFS and Cassandra, not the lowest latency.
- C: A spread placement group places each instance on distinct hardware to reduce correlated failures. Spreading instances does not give the lowest latency between them.
</details>

## Question #51

A company has hundreds of 1,000 GiB gp2 Amazon EBS volumes. Each volume delivers its baseline of 3,000 IOPS, which the workloads need. The company must reduce storage costs without downtime and without reducing performance. What should a CloudOps engineer do to meet these requirements?

- **A.** Stop each instance, and attach a new st1 volume as the root.
- **B.** Change each volume to io2 in place by using Elastic Volumes.
- **C.** Change each volume to gp3 in place by using Elastic Volumes.
- **D.** Create snapshots. Restore each one as a new sc1 volume.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

gp3 costs about 20% less per GiB than gp2 and includes 3,000 IOPS and 125 MiB/s at any size. Elastic Volumes changes the volume type while the volume stays attached and in use, so there is no downtime. If you set no performance values, EBS matches the higher of the source gp2 performance and the gp3 baseline.
- A: st1 cannot be used as a boot volume, and HDD volumes do not suit random I/O.
- B: io2 provides provisioned IOPS and high durability, but it costs more than gp2 for this workload.
- D: sc1 is cold HDD storage with low throughput, and it is not designed for random IOPS, so performance would drop sharply.
</details>

## Question #52

A company runs a database on an m5.xlarge Amazon EC2 instance with a gp3 Amazon EBS volume that is provisioned for 16,000 IOPS and 1,000 MiB/s. Under heavy load, throughput levels off far below 1,000 MiB/s, and the VolumeQueueLength metric is high. The volume's metrics show that it is well below its provisioned limits. What should a CloudOps engineer do to improve throughput?

- **A.** Change the volume type from gp3 to st1 for higher throughput.
- **B.** Configure fast snapshot restore for the volume's snapshots.
- **C.** Move the database to an instance type with higher EBS bandwidth.
- **D.** Increase the provisioned IOPS on the gp3 volume to 80,000.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Each instance type has a maximum EBS bandwidth and IOPS. When the instance limit is lower than the volume's provisioned performance, the instance becomes the bottleneck and I/O queues up. A larger or EBS-optimized instance type with more EBS bandwidth raises that ceiling.
- A: st1 is an HDD volume for large sequential reads. It has higher latency and fewer IOPS, which does not suit a database.
- B: Fast snapshot restore removes first-read latency on volumes created from snapshots. It does not raise ongoing throughput.
- D: The volume is already below its provisioned limits, so more IOPS would not help. The instance cannot drive the volume any harder.
</details>

## Question #53

A company runs a critical database on a Nitro-based Amazon EC2 instance with a gp3 Amazon EBS volume. The database needs a sustained 150,000 IOPS on a single volume. The volume must have 99.999% durability. The company cannot accept downtime for the change. Which solution will meet these requirements?

- **A.** Change the volume type to Provisioned IOPS SSD (io2 Block Express) by using Elastic Volumes.
- **B.** Move the database to instance store volumes. Take a nightly backup to Amazon S3.
- **C.** Increase the provisioned IOPS of the gp3 volume to 150,000 by using Elastic Volumes.
- **D.** Change the volume type to Throughput Optimized HDD (st1) by using Elastic Volumes.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

io2 Block Express provides up to 256,000 IOPS on Nitro-based instances and is designed for 99.999% durability. Elastic Volumes can change the volume type without detaching the volume or restarting the instance.
- B: Instance store data does not survive stopping or terminating the instance, so it does not meet the durability requirement. A nightly backup also allows up to a day of data loss.
- C: gp3 supports up to 80,000 IOPS and is designed for 99.8% to 99.9% durability, so it meets neither requirement.
- D: st1 is a hard disk volume for sequential throughput. It cannot deliver this level of random IOPS.
</details>

## Question #54

During a disaster recovery test, a company creates a large Amazon EBS volume from a snapshot for a database. The database is slow for several hours because each block loads from the snapshot the first time that it is read. New volumes must deliver full performance as soon as they are created. What should a CloudOps engineer do to meet this requirement?

- **A.** Copy the snapshot to another AWS Region. Create the new volume from that copy instead.
- **B.** Take a new snapshot of the slow volume, and create a second volume from that new snapshot.
- **C.** Create the new volume as io2 with more provisioned IOPS than the original volume had.
- **D.** Configure fast snapshot restore for the snapshot in the Availability Zone of the new volume.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Volumes created from a snapshot load blocks from Amazon S3 on first access, so early reads are slow. With fast snapshot restore enabled for a snapshot in an Availability Zone, new volumes there deliver their full performance when they are created. It is billed while it is on, so disable it when it is not needed. A provisioned rate for volume initialization is a related option when you only need a predictable initialization time.
- A: A snapshot copy is stored the same way, so a volume created from it has the same first-read delay.
- B: A volume created from the new snapshot also loads its blocks on first read, so the delay remains.
- C: Provisioned IOPS do not change how blocks are fetched from the snapshot, so first reads would still be slow, and io2 adds cost.
</details>

## Question #55

A company runs a log analytics job that reads 2 TiB of data sequentially from an Amazon EBS volume every night. Throughput is important for the job, but low latency is not. The data is currently stored on a gp3 volume, and the company needs to reduce storage cost. Which EBS volume type will meet these requirements MOST cost-effectively?

- **A.** Throughput Optimized HDD (st1)
- **B.** General Purpose SSD (gp2)
- **C.** Cold HDD (sc1)
- **D.** Provisioned IOPS SSD (io2)

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

st1 is a low-cost HDD volume designed for frequently accessed, throughput-intensive sequential workloads such as log processing. It costs much less per GiB than SSD volumes and suits a nightly sequential scan.
- B: gp2 is an SSD volume that costs more per GiB than gp3, so it would increase cost.
- C: sc1 is the lowest-cost volume type, but it is meant for data that is accessed infrequently and has much lower throughput. A nightly 2 TiB scan would take far longer.
- D: io2 is for latency-sensitive workloads that need high IOPS and durability. It is the most expensive option, and its strengths are not needed here.
</details>

## Question #56

A media company uploads video files of 20 GB to 80 GB from its data center to an Amazon S3 bucket. Uploads often fail partway through and restart from the beginning. The S3 bill also shows storage charges that are larger than the total size of the completed objects. Which combination of steps will resolve these issues? (Select TWO.)

- **A.** Enable S3 Versioning to keep failed uploads as earlier versions of each object.
- **B.** Add a lifecycle rule that aborts incomplete multipart uploads after a few days.
- **C.** Use multipart uploads to retry failed parts without restarting the whole file.
- **D.** Enable S3 Object Lock to prevent partial uploads from being deleted by mistake.
- **E.** Upload each file with a single PUT request to store it as one complete object.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B, C

- A: Versioning applies to completed objects. It does not keep or resume failed uploads, and it can add storage cost.
- B (correct): Parts from uploads that never complete are stored and billed until the upload is completed or aborted. A lifecycle rule with the AbortIncompleteMultipartUpload action deletes those leftover parts automatically.
- C (correct): Multipart upload splits a file into parts that are uploaded independently and in parallel. If a part fails, only that part is retried. Objects larger than 5 GB must use multipart upload, and AWS recommends it for objects larger than 100 MB.
- D: Object Lock prevents the deletion of object versions. It would not help uploads finish and could make extra storage permanent.
- E: A single PUT request can upload at most 5 GB, so it cannot handle these files, and any failure would still restart the whole upload.
</details>

## Question #57

A company has users in Asia, Europe, and South America who upload large files from a browser to a single Amazon S3 bucket in us-east-1. Uploads from distant locations are slow. The company must speed up uploads without changing the bucket's AWS Region or managing servers. Which solution will meet these requirements?

- **A.** Enable S3 Intelligent-Tiering for the bucket.
- **B.** Create a bucket on each continent. Use S3 Replication to copy files to the bucket in us-east-1.
- **C.** Enable S3 Transfer Acceleration for the bucket. Use the accelerate endpoint for uploads.
- **D.** Use AWS DataSync agents on each continent to copy the files from the users' browsers to the bucket.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Transfer Acceleration routes uploads to the nearest CloudFront edge location and then across the AWS backbone network to the bucket. It speeds up long-distance transfers to a single bucket, and clients only change the endpoint that they use.
- A: Intelligent-Tiering moves objects between storage tiers to save cost. It does not speed up uploads.
- B: This adds buckets and replication to manage, and files would reach us-east-1 later than with a direct accelerated upload.
- D: DataSync agents run on hosts that you manage and copy data from storage systems. They cannot receive uploads from users' browsers.
</details>

## Question #58

A company must copy 50 TB of files from an on-premises NFS server to Amazon EFS over an existing AWS Direct Connect connection. The copy must verify data integrity. After the first copy, only changed files must be copied each night until cutover. Which solution will meet these requirements with the LEAST operational overhead?

- **A.** Use an Amazon S3 File Gateway to copy the files to Amazon S3. Copy them from S3 to Amazon EFS.
- **B.** Deploy an AWS DataSync agent on premises. Create a task that runs on a nightly schedule.
- **C.** Order an AWS Snowball Edge device for the first copy, and use the AWS CLI for the nightly changes.
- **D.** Mount the EFS file system on an on-premises server, and run rsync from a cron job each night.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

DataSync copies data between NFS shares and EFS, verifies integrity, and copies only changed files on each run. Tasks run on a schedule and can use a bandwidth limit, so no custom scripts are needed.
- A: Copying through S3 adds an extra hop and an extra copy step, and it does not preserve POSIX metadata the same way.
- C: The company already has Direct Connect, so shipping a device adds time, and the AWS CLI cannot sync NFS changes into EFS. Snowball Edge is also no longer available to new customers.
- D: rsync can work, but scripting, monitoring, and retrying it is manual effort, and it lacks managed scheduling and integrity reporting.
</details>

## Question #59

A company has an analytics application that writes 15,000 objects per second to an Amazon S3 bucket. Every object is written under the same prefix, logs/. The application receives many HTTP 503 Slow Down errors. Which solution will MOST effectively reduce the errors?

- **A.** Enable S3 Versioning to store more versions of each object at the same time.
- **B.** Keep the single prefix. Use longer object names to spread the keys more evenly.
- **C.** Spread the objects across multiple prefixes, such as logs/shard-01/ through logs/shard-10/.
- **D.** Enable S3 Transfer Acceleration to send the writes through edge locations.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Amazon S3 supports at least 3,500 write requests per second for each partitioned prefix and scales by adding partitions. 15,000 writes per second to one prefix exceeds that, so spreading the writes across several prefixes lets S3 scale. Retrying with exponential backoff also helps while S3 scales.
- A: Versioning keeps multiple versions of objects. It does not increase request throughput, and it adds storage.
- B: Request capacity scales with prefixes, not with how long the object names are. One prefix still has the same request rate.
- D: Transfer Acceleration speeds up long-distance transfers. It does not raise the request rate for a prefix.
</details>

## Question #60

A company stores 400 TB of user-generated content in Amazon S3 Standard. Some objects are read heavily for months and others are never read again, and the pattern cannot be predicted. Reads must stay in milliseconds. The company must reduce storage costs without building analysis jobs. Which solution will meet these requirements?

- **A.** Move all objects to S3 Glacier Deep Archive after 30 days with a lifecycle rule.
- **B.** Use S3 Storage Lens to find cold prefixes. Move them to S3 Standard-IA manually each month.
- **C.** Move the objects to S3 Intelligent-Tiering by using a lifecycle rule.
- **D.** Move all objects to S3 One Zone-IA after 30 days with a lifecycle rule.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Intelligent-Tiering moves each object between access tiers based on its own access pattern and moves it back when it is read again. The automatic tiers keep millisecond reads, and there are no retrieval fees, which suits unpredictable access. A small monthly monitoring fee applies for each object.
- A: Deep Archive retrieval takes hours, which fails the millisecond requirement, and objects that are still read heavily would incur retrieval costs.
- B: This is manual analysis and movement, which the company wants to avoid, and Standard-IA charges retrieval fees for objects that become popular again.
- D: One Zone-IA keeps data in one Availability Zone and charges for retrievals. Objects that are read heavily would cost more, and resilience would be lower.
</details>

## Question #61

A company is migrating a Windows-based line-of-business application to Amazon EC2. The application needs a shared file system that supports the SMB protocol, uses Microsoft Active Directory for permissions, and supports DFS namespaces. Which storage service should a CloudOps engineer choose to meet these requirements?

- **A.** Amazon S3 Files mounted on each instance
- **B.** Amazon FSx for Windows File Server
- **C.** Amazon FSx for Lustre linked to an Amazon S3 bucket
- **D.** Amazon EFS with Max I/O performance mode

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

FSx for Windows File Server provides fully managed Windows file shares over SMB. It joins Microsoft Active Directory, uses Windows ACLs, and supports DFS namespaces and shadow copies.
- A: S3 Files provides NFS access to the data in an S3 bucket. It does not provide SMB shares or Windows ACLs from Active Directory.
- C: FSx for Lustre is a high-performance file system for compute-intensive Linux workloads such as HPC. It does not provide SMB shares.
- D: EFS is an NFS file system for Linux workloads. It does not support SMB or Windows permissions that come from Active Directory.
</details>

## Question #62

A company has a content management system that stores files on an Amazon EFS file system. The file system uses Bursting throughput mode and holds only 50 GiB of data, and traffic is spiky. During peaks, file operations become slow, and the BurstCreditBalance metric drops to 0. Which solution will resolve this issue with the LEAST operational overhead?

- **A.** Add 1 TiB of placeholder files to earn more burst credits.
- **B.** Create a second mount target in the same subnet.
- **C.** Switch the file system to Max I/O performance mode.
- **D.** Switch the file system to Elastic throughput mode.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

In Bursting mode, throughput scales with the amount of data stored, so a small file system earns few credits. Elastic throughput scales up and down automatically with the workload, and you pay for the throughput that you use, which suits spiky traffic.
- A: More stored data does raise baseline throughput, but placeholder files are a workaround that adds storage cost and must be maintained.
- B: A file system can have only one mount target in each Availability Zone, and mount targets do not add throughput.
- C: Max I/O is a performance mode for highly parallel workloads, and it has higher latency. It does not add throughput when burst credits run out.
</details>

## Question #63

A company's data science team keeps 300 TB of datasets in an Amazon S3 bucket. The team's Python tools and shell scripts need a shared POSIX file system, so engineers copy data to Amazon EBS volumes before each job. The company needs to stop copying the data. Which solution will meet this requirement with the LEAST operational overhead?

- **A.** Create a file system for the bucket with Amazon S3 Files, and mount it on the compute instances.
- **B.** Copy the datasets to an Amazon EFS file system each night. Copy results back with AWS DataSync.
- **C.** Use Mountpoint for Amazon S3 on each instance. Change the tools that edit files in place.
- **D.** Create an Amazon FSx for Windows File Server share. Use AWS DataSync to keep it in sync with the bucket.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

S3 Files makes an S3 bucket accessible as a shared NFS file system that compute resources can mount. The data stays in the bucket, changes made through the file system are synced back to S3, and there is no copy step or migration.
- B: Nightly copies duplicate 300 TB of data and add sync jobs to manage, which is the overhead the team wants to remove.
- C: Mountpoint for Amazon S3 does not provide full file system semantics, such as editing existing files in place, so the tools would need changes.
- D: FSx for Windows File Server provides SMB shares for Windows workloads. It does not suit Linux Python tools, and syncing it with the bucket keeps a second copy of the data.
</details>

## Question #64

A company has an Amazon RDS for PostgreSQL DB instance that shows high CPU utilization every day at 11:00. A CloudOps engineer needs to identify which SQL statements and wait events cause the load. Which solution will meet this requirement with the LEAST operational overhead?

- **A.** Configure AWS CloudTrail data events for the DB instance, and search the trail for the SQL that ran at 11:00.
- **B.** Export the instance's metrics to Amazon S3, and use Amazon Athena to correlate CPU with query counts.
- **C.** Enable Enhanced Monitoring. Review the operating system process list for the DB instance.
- **D.** Use Amazon CloudWatch Database Insights (formerly Performance Insights) to view DB load by top SQL and wait events.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

CloudWatch Database Insights shows database load as average active sessions and breaks it down by dimensions such as top SQL and wait events, which identifies the statements behind the 11:00 load directly. It replaced Performance Insights in 2026. The exam guide still uses the older name, so know both.
- A: CloudTrail records RDS management API calls, such as modifying an instance. It does not record SQL statements that run inside the database.
- B: CloudWatch metrics such as CPUUtilization do not include individual SQL statements, so this analysis cannot find them.
- C: Enhanced Monitoring shows OS metrics and processes. It shows that database processes use CPU, but not which SQL statements cause it.
</details>

## Question #65

A company has an AWS Lambda function that connects to an Amazon Aurora MySQL database. During traffic spikes, thousands of function instances open new connections. The database reaches its max_connections limit, and requests fail with Too many connections errors. Which solution will resolve this issue with the LEAST change to the application code?

- **A.** Set the function's reserved concurrency to 0 during spikes.
- **B.** Create an Amazon RDS Proxy for the database. Change the function to connect to the proxy endpoint.
- **C.** Increase the max_connections parameter to the highest value allowed for the DB instance class.
- **D.** Add an Aurora Replica. Send all of the function's connections to the cluster reader endpoint.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

RDS Proxy pools and shares database connections, so many function instances reuse a smaller number of connections to the database. Only the connection endpoint changes in the function's configuration. The proxy can also use IAM authentication and Secrets Manager for credentials.
- A: Reserved concurrency of 0 stops the function from running at all, so the requests would fail.
- C: A higher limit uses more database memory and only delays the problem, because each new connection still adds overhead.
- D: A reader endpoint accepts read-only work. Writes from the function would fail, and the replica has its own connection limit.
</details>

## Question #66

A company runs a web application on Amazon EC2 instances in an Auto Scaling group. Load changes throughout the day without a fixed pattern. The company must keep average CPU utilization near 50%. Which scaling policy will meet this requirement with the LEAST operational overhead?

- **A.** A target tracking policy on ASGAverageCPUUtilization with a target of 50
- **B.** A scheduled action that changes the desired capacity every hour
- **C.** A step scaling policy with separate alarms at 40%, 50%, and 60% CPU
- **D.** A simple scaling policy that adds one instance when CPU passes 50%

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Target tracking works like a thermostat. You choose a metric and a target value, and EC2 Auto Scaling creates and manages the CloudWatch alarms and adjusts capacity in both directions to keep the metric near the target.
- B: Scheduled actions suit predictable patterns, and this load has no fixed pattern.
- C: Step scaling can work, but you must create and tune the alarms and step adjustments yourself, which is more effort.
- D: Simple scaling adds one instance at a time and waits for a cooldown before it acts again, so it reacts slowly to large changes. It also needs a separate scale-in policy.
</details>

## Question #67

A company runs a stateless API on Amazon EC2 instances in an Auto Scaling group behind an Application Load Balancer. Load tests show that each instance handles up to 1,000 requests per minute before latency rises. CPU utilization stays below 40% even at that point. Which scaling configuration will keep latency low?

- **A.** A step scaling policy that adds instances when HealthyHostCount drops
- **B.** A target tracking policy on ASGAverageNetworkIn with a target of 1,000
- **C.** A target tracking policy on ALBRequestCountPerTarget with a target of about 800
- **D.** A target tracking policy on ASGAverageCPUUtilization with a target of 40

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

The instances slow down because of request volume, not CPU. Request count per target measures that load directly, and a target below the 1,000 limit leaves headroom while new instances start.
- A: HealthyHostCount drops when targets fail health checks. It does not track the request load that causes the latency.
- B: Network bytes in are not the same as requests, and 1,000 bytes is not a meaningful target for this API.
- D: CPU stays below 40% even when latency rises, so a CPU target would not add instances in time.
</details>

## Question #68

A company has an internal HR application that runs in an Auto Scaling group. The application has almost no traffic at night. Every weekday at 08:00, 4,000 employees sign in within 10 minutes, and the group's target tracking policy cannot add instances fast enough. What should a CloudOps engineer do to handle the morning peak?

- **A.** Add a scheduled action that raises the minimum capacity at 07:45 each weekday and lowers it in the evening.
- **B.** Replace the target tracking policy with a simple scaling policy that has a shorter cooldown period.
- **C.** Change the default instance warmup to count new instances toward the group's metrics sooner.
- **D.** Lower the target value of the target tracking policy to run twice the instances that the group needs.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

The peak is predictable, so a scheduled action can add capacity before users arrive. Target tracking stays in place to handle changes during the day, and a second scheduled action lowers the minimum in the evening to save cost.
- B: A simple scaling policy still reacts only after the load arrives, so instances would still be late for the peak.
- C: Warmup controls when a new instance's metrics are counted. It does not start instances any earlier, so they would still be late.
- D: Running twice the needed capacity all day and night wastes money, especially at night when there is almost no traffic.
</details>

## Question #69

A company's retail website runs on Amazon EC2 instances in an Auto Scaling group. Traffic follows a repeating daily and weekly pattern. New instances take 8 minutes to boot and warm their caches. Capacity must be ready before traffic increases, without a manually maintained schedule. Which solution will meet these requirements?

- **A.** Add a predictive scaling policy. Keep a target tracking policy for unexpected changes.
- **B.** Create scheduled actions for each hour of the week. Update them every month.
- **C.** Use step scaling with larger step adjustments to start more instances at once.
- **D.** Enable detailed monitoring to evaluate the scaling alarms every minute.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Predictive scaling uses machine learning on the group's history to forecast load and can launch capacity ahead of the forecast. The default pre-launch time is 5 minutes, so set it to more than 8 minutes to cover the boot time. Target tracking still reacts to changes that the forecast does not predict.
- B: A full set of scheduled actions must be built and kept up to date by hand, which the company wants to avoid.
- C: Step scaling still reacts after the load arrives, so new instances would still be 8 minutes late.
- D: More frequent metrics help scaling react slightly sooner, but capacity still arrives after the traffic does.
</details>

## Question #70

A company has an Auto Scaling group of Amazon EC2 instances that run an initialization script that takes 12 minutes. During sudden spikes, users see errors until the new instances finish initializing. The company needs faster scale-out without paying for running instances that do not serve traffic. Which solution will meet these requirements?

- **A.** Add a launch lifecycle hook that holds new instances in Pending:Wait.
- **B.** Add a warm pool of pre-initialized instances in the Stopped state.
- **C.** Lower the health check grace period.
- **D.** Raise the minimum capacity of the group by the size of a typical spike.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

A warm pool keeps instances that have already run their initialization. Stopped instances incur no instance charges, only EBS storage, and they move into service much faster than new instances that start from scratch.
- A: A lifecycle hook gives an instance time to finish setup before it enters service. It does not shorten the 12-minute setup.
- C: A shorter grace period does not make initialization faster. Instances could be marked unhealthy and replaced before they are ready.
- D: A higher minimum capacity keeps extra instances running without serving traffic, which is the cost the company wants to avoid.
</details>

## Question #71

A company has an Auto Scaling group of Amazon EC2 instances that write application logs to local disk. When the group scales in, the logs on terminated instances are lost. The logs must be uploaded to Amazon S3 before each instance is terminated. Which solution will meet this requirement?

- **A.** Add a termination lifecycle hook that runs a script to upload the logs before the instance terminates.
- **B.** Increase the deregistration delay of the target group to give the logs time to upload.
- **C.** Enable scale-in protection for all instances to prevent the group from terminating them.
- **D.** Set the termination policy to OldestLaunchTemplate to keep the newer instances.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

A termination lifecycle hook holds the instance in the Terminating:Wait state. An EventBridge rule can run a script on the instance, for example with Systems Manager Run Command, that uploads the logs and then completes the lifecycle action so termination continues.
- B: Deregistration delay lets in-flight requests finish at the load balancer. It does not run scripts or upload files.
- C: Scale-in protection stops the group from removing instances, which breaks scale-in and increases cost.
- D: A termination policy decides which instance is removed. The removed instance still loses its logs.
</details>

## Question #72

A company has an Auto Scaling group of Amazon EC2 instances behind an Application Load Balancer (ALB). The instances sometimes have a hung web server process. The ALB marks those targets as unhealthy and stops sending them traffic, but the Auto Scaling group never replaces them. The EC2 status checks pass. What should a CloudOps engineer do so that the group replaces these instances?

- **A.** Configure detailed monitoring for every instance in the Auto Scaling group.
- **B.** Enable Elastic Load Balancing health checks for the Auto Scaling group.
- **C.** Lower the ALB health check interval from 30 seconds to 5 seconds.
- **D.** Add an Amazon CloudWatch alarm that reboots instances on StatusCheckFailed.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

By default, an Auto Scaling group uses only EC2 status checks, which pass because the instance is still running. When ELB health checks are enabled, the group also treats targets that fail the load balancer health check as unhealthy and replaces them.
- A: Detailed monitoring adds 1-minute metrics. It does not change how the group decides that an instance is unhealthy.
- C: A shorter interval detects the failure sooner at the load balancer, but the group still ignores the load balancer's health status.
- D: The status checks pass, so this alarm would never fire for a hung web server process.
</details>

## Question #73

A CloudOps engineer enables Elastic Load Balancing (ELB) health checks for an Auto Scaling group. New instances are now terminated and replaced repeatedly. Each instance needs about 6 minutes to install dependencies before the application responds. The health check grace period is 60 seconds. What should the CloudOps engineer do to resolve this issue?

- **A.** Enable scale-in protection for each instance as it launches.
- **B.** Lower the unhealthy threshold count on the target group to 2.
- **C.** Increase the health check grace period to longer than the startup time.
- **D.** Switch the Auto Scaling group back to Amazon EC2 status checks only.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

The grace period tells the group to ignore health check results for a new instance until it has had time to start. A value longer than the 6-minute startup stops the group from replacing instances that are still initializing.
- A: Scale-in protection affects scale-in decisions. It does not stop the group from replacing instances that it considers unhealthy.
- B: A lower threshold marks targets unhealthy even faster, which makes the problem worse.
- D: This stops the loop, but the group could no longer replace instances whose application stops responding.
</details>

## Question #74

A company runs a batch processing fleet in an Auto Scaling group. The workload can tolerate interruptions. The company must minimize cost, keep at least 2 On-Demand Instances at all times, and reduce the chance of Spot Instance interruptions. Which configuration will meet these requirements?

- **A.** A launch template for Spot Instances of one instance type, and a scheduled action that adds 2 On-Demand Instances daily
- **B.** Two Auto Scaling groups: one with 2 On-Demand Instances, and one with Spot Instances that use a single instance type
- **C.** A mixed instances policy with an On-Demand base capacity of 2, a single instance type, and the lowest-price Spot strategy
- **D.** A mixed instances policy with an On-Demand base capacity of 2, several instance types, and the price-capacity-optimized Spot strategy

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

The On-Demand base capacity keeps 2 On-Demand Instances, and the rest of the group can use Spot. Allowing several instance types gives Auto Scaling more Spot capacity pools, and price-capacity-optimized chooses pools that have low prices and a low chance of interruption.
- A: A scheduled action does not guarantee that 2 On-Demand Instances are always running, and one Spot instance type increases interruption risk.
- B: Two groups add management effort, and a single Spot instance type still increases interruption risk.
- C: One instance type limits Spot to fewer pools, and lowest-price ignores available capacity, which raises the risk of interruptions.
</details>

## Question #75

A company has worker instances in an Auto Scaling group that process video jobs that can run for up to 45 minutes. When the group scales in, it sometimes terminates an instance in the middle of a job. How can a CloudOps engineer prevent the group from terminating instances that are processing jobs?

- **A.** Have the worker enable instance scale-in protection when a job starts. Disable it when the job ends.
- **B.** Set the minimum capacity equal to the maximum capacity to stop the group from scaling in.
- **C.** Increase the cooldown period of the scaling policy to 45 minutes to scale in less often.
- **D.** Change the termination policy to terminate the instance with the newest launch template.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Instance scale-in protection stops Auto Scaling from choosing that instance during scale-in. Setting it through the API when a job starts and clearing it when the job finishes protects only busy instances, while idle instances can still be removed.
- B: A fixed size removes elasticity and keeps idle instances running, which raises cost.
- C: A longer cooldown delays scaling activities but does not protect instances that are in the middle of a job.
- D: The termination policy only changes which instance is chosen. A busy instance can still be terminated.
</details>

## Question #76

A company has an Auto Scaling group of worker instances that process messages from an Amazon SQS queue. Each instance processes about 100 messages per minute. The number of instances must grow and shrink so that any backlog is cleared within about 5 minutes. Which scaling approach will meet this requirement?

- **A.** Use a scheduled action that sets the desired capacity to the queue length at the top of each hour.
- **B.** Use step scaling on the queue's NumberOfMessagesSent metric with one step for each 100 messages.
- **C.** Publish a backlog per instance metric. Use target tracking with a target of 500 messages per instance.
- **D.** Use target tracking on the group's average CPU utilization with a target value of 70%.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Backlog per instance is ApproximateNumberOfMessagesVisible divided by the number of running instances. Each instance clears 100 messages per minute, so 500 messages per instance is about 5 minutes of work. Target tracking on this metric adds and removes instances as the queue grows and shrinks.
- A: An hourly schedule cannot react to a backlog that changes within minutes.
- B: Messages sent shows the arrival rate, not the backlog, and it ignores how many instances are already running.
- D: CPU does not show how many messages are waiting. Workers can run at low CPU while the backlog grows.
</details>

## Question #77

A company has a new mobile game that uses an Amazon DynamoDB table in provisioned capacity mode with auto scaling enabled. Traffic is unpredictable and sometimes doubles within seconds after a social media post. Requests are throttled during these jumps. Which solution will MOST effectively stop the throttling?

- **A.** Lower the auto scaling target utilization to 50%.
- **B.** Enable DynamoDB Streams for the table.
- **C.** Switch the table to on-demand capacity mode.
- **D.** Add a global secondary index to the table.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

On-demand mode serves traffic without capacity planning and instantly accommodates up to double the table's previous peak. Auto scaling in provisioned mode adjusts over minutes, so it cannot keep up with spikes that arrive within seconds.
- A: A lower target adds more headroom, but auto scaling still reacts after the spike, so sudden jumps are still throttled.
- B: Streams capture item changes for other consumers. They do not add read or write capacity.
- D: A global secondary index has its own capacity needs. It does not add capacity to the base table.
</details>

## Question #78

A company has a product catalog in an Amazon DynamoDB table. Reads outnumber writes by 50 to 1, and the same items are read repeatedly. The application needs microsecond read latency, and the company wants the fewest possible code changes. Which solution will meet these requirements?

- **A.** Create a global table in a second Region. Send half of the reads to the replica table.
- **B.** Switch the table to on-demand capacity mode.
- **C.** Add a DynamoDB Accelerator (DAX) cluster. Point the DynamoDB client at the DAX endpoint.
- **D.** Add an Amazon ElastiCache cluster, and write cache logic for every read and write in the application.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

DAX is an in-memory cache built for DynamoDB that delivers microsecond read latency for cached items. It is compatible with the DynamoDB API, so the application mostly changes its client configuration to use the DAX endpoint.
- A: A replica in another Region does not bring read latency down to microseconds, and it adds cost and replication to manage.
- B: On-demand mode changes how capacity is billed and scaled. It does not lower read latency to microseconds.
- D: ElastiCache can cache the data, but the team would have to write and maintain caching logic, which means more code changes.
</details>

## Question #79

A company has an Amazon Aurora MySQL cluster that serves a reporting dashboard. Read traffic doubles during the last week of each month, and the reader instances reach 90% CPU utilization. At other times, one reader is enough. Which solution will meet the read demand with the LEAST operational overhead?

- **A.** Move the cluster to a larger instance class before each month end, and resize it back later.
- **B.** Create an Amazon RDS Proxy for the cluster.
- **C.** Configure Aurora Auto Scaling for Aurora Replicas with a target on average reader CPU utilization.
- **D.** Add a cross-Region read replica each month. Delete it after the reporting week ends.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Aurora Auto Scaling adds and removes Aurora Replicas based on a target tracking policy, such as the average CPU of the readers. Applications that use the reader endpoint automatically spread reads across the replicas that it adds.
- A: Resizing by hand every month is manual work and can cause brief interruptions during each change.
- B: RDS Proxy pools connections. It does not add CPU capacity for read queries.
- D: Cross-Region replicas are meant for disaster recovery and local reads in another Region, and creating them by hand every month is extra work.
</details>

## Question #80

A company runs an application on an Amazon RDS for MySQL DB instance. Read-heavy reporting queries run throughout the day and slow down the application's writes. A CloudOps engineer must reduce the load on the primary DB instance. The reports can use slightly stale data. Which solution will meet these requirements with the LEAST operational overhead?

- **A.** Create a read replica of the DB instance. Update the reporting queries to use the read replica's endpoint.
- **B.** Increase the automated backup retention period. Run the reporting queries against the latest snapshot.
- **C.** Restore a new DB instance from a snapshot each day. Run the reporting queries against the new DB instance.
- **D.** Convert the DB instance to a Multi-AZ deployment. Send the reporting queries to the standby instance.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

A read replica is a read-only copy that Amazon RDS updates asynchronously. Routing read queries to it reduces the load on the primary, and the small replication lag is acceptable for reports.
- B: A snapshot cannot be queried directly, and a longer retention period does not reduce the load on the primary.
- C: This can work, but it needs a daily restore process and leaves the data up to a day old, which is more work than a read replica.
- D: The standby in a Multi-AZ DB instance deployment cannot serve read traffic. It exists for high availability.
</details>

## Question #81

A company has a web application that stores user session data in the memory of each Amazon EC2 instance. The Application Load Balancer uses sticky sessions. When the Auto Scaling group scales in, users on the terminated instances are logged out. Load is also uneven across the instances. Which solution will resolve these issues?

- **A.** Store session data in Amazon ElastiCache. Disable sticky sessions on the target group.
- **B.** Configure scale-in protection for every instance that has active user sessions in its memory.
- **C.** Store session data on an Amazon EBS volume on each instance, and take snapshots of the volumes every hour.
- **D.** Increase the stickiness duration on the target group.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Keeping sessions in a shared in-memory store makes the web tier stateless. Any instance can serve any request, so scale-in does not log users out, and disabling stickiness lets the load balancer spread requests evenly.
- B: Protecting instances that have sessions would block most scale-in and keep extra instances running.
- C: Session data on a local volume is still unavailable to the other instances, and hourly snapshots cannot restore live sessions.
- D: Longer stickiness makes the uneven load worse, and sessions are still lost when an instance is terminated.
</details>

## Question #82

A company has an application that uses Amazon ElastiCache with a lazy loading strategy in front of an Amazon RDS database. After prices change in the database, users sometimes see prices that are several hours out of date. The cache must continue to serve most reads. Which solution will reduce stale data with the LEAST impact on the cache hit rate?

- **A.** Write the new value to the cache whenever a price is updated, and set a TTL on each key.
- **B.** Flush the entire cache every 5 minutes to reload every key from the database.
- **C.** Disable the cache, and read every price directly from the RDS database instead.
- **D.** Increase the TTL of each price key to keep items in the cache for a longer time.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

With write-through, the application updates the cache at the same time as the database, so reads see the new price immediately. A TTL acts as a safety net that expires any keys that are missed, while popular keys stay cached.
- B: Flushing everything causes a burst of cache misses and database load every 5 minutes.
- C: Removing the cache sends every read to the database, which loses the performance benefit.
- D: A longer TTL keeps stale prices in the cache for even longer.
</details>

## Question #83

A company has an Amazon ElastiCache (Redis OSS) cluster with cluster mode disabled. The Evictions metric is rising steadily, and the cache hit rate is falling. The DatabaseMemoryUsagePercentage metric is near 100%, and CPU utilization is low. What should a CloudOps engineer do to resolve this issue?

- **A.** Add more read replicas to the shard.
- **B.** Set the maxmemory-policy parameter to noeviction.
- **C.** Scale up to nodes with more vCPUs, because evictions show that the engine is CPU bound.
- **D.** Scale up to a node type with more memory, or enable cluster mode and add shards.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Evictions happen when the cache runs out of memory and removes keys to make room. More memory per node, or more shards that split the key space, increases the memory available for data, which reduces evictions and restores the hit rate.
- A: Read replicas hold copies of the same data, so they add read capacity but no extra space for more keys.
- B: With noeviction, write commands fail with errors when memory is full instead of removing keys, which breaks the application.
- C: CPU utilization is low, so the engine is not CPU bound. The evictions are caused by memory pressure.
</details>

## Question #84

A company's news website serves images and JavaScript files directly from an Application Load Balancer (ALB) to users around the world. During breaking news, the Amazon EC2 instances behind the ALB reach high CPU utilization because of requests for the same static files. Which solution will MOST reduce the load on the instances?

- **A.** Put an Amazon CloudFront distribution in front of the site, and cache static files with long TTLs.
- **B.** Enable cross-zone load balancing to spread requests evenly across all instances.
- **C.** Move the ALB into a larger subnet to create more load balancer nodes.
- **D.** Add more instances to the Auto Scaling group, and raise the maximum capacity of the group.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

CloudFront caches static content at edge locations close to users. Repeated requests for the same images and scripts are served from the cache instead of reaching the instances, which removes most of that load.
- B: Cross-zone load balancing is already on by default for an ALB. Spreading requests does not reduce how many requests there are.
- C: Subnet size does not limit request capacity in this way, and the instances, not the load balancer, are the bottleneck.
- D: More instances absorb the load but cost more, and every request still reaches the origin.
</details>

## Question #85

A company has a latency-sensitive API that runs on AWS Lambda functions. Users complain about slow responses for the first requests each morning because of cold starts. Traffic is high from 08:00 to 18:00 on weekdays and low at other times. Which solution will reduce cold starts during business hours MOST cost-effectively?

- **A.** Set reserved concurrency on the function to the peak level.
- **B.** Use Application Auto Scaling to schedule provisioned concurrency on an alias during business hours.
- **C.** Invoke the function every minute from an Amazon EventBridge schedule to keep exactly one instance warm.
- **D.** Configure provisioned concurrency at the peak level on the function alias 24 hours a day, every day.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Provisioned concurrency keeps execution environments initialized, so requests avoid cold starts. Application Auto Scaling can raise it on a schedule before 08:00 and lower it after 18:00, so you pay for it only when traffic is high.
- A: Reserved concurrency limits and guarantees how many concurrent executions a function can use. It does not pre-initialize execution environments.
- C: One warm environment does not help when many requests arrive at the same time, so most morning requests would still have cold starts.
- D: This removes cold starts, but it pays for peak provisioned concurrency during nights and weekends when traffic is low.
</details>

## Question #86

A company has an Amazon ECS service that runs on an Auto Scaling group of Amazon EC2 container instances. During peaks, the service needs more tasks, but Amazon ECS cannot place new tasks because the cluster has no free capacity. Which combination of steps will let the service scale automatically? (Select TWO.)

- **A.** Configure ECS service auto scaling with a target tracking policy on CPU.
- **B.** Raise the desired task count of the service to the peak value permanently.
- **C.** Change the task placement strategy from spread to binpack on memory only.
- **D.** Use a capacity provider with managed scaling for the Auto Scaling group.
- **E.** Enable the deployment circuit breaker for the service in the cluster.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, D

- A (correct): Service auto scaling uses Application Auto Scaling to change the desired number of tasks based on metrics such as average CPU, so the service adds tasks during peaks.
- B: A permanently high task count wastes capacity at quiet times and still needs instances to run the tasks.
- C: Binpack can fit tasks more tightly, but it cannot place tasks when the cluster is full.
- D (correct): A capacity provider with managed scaling scales the Auto Scaling group based on the capacity that tasks need. Tasks that are waiting for capacity cause the group to add instances so that the tasks can be placed.
- E: The circuit breaker rolls back failed deployments. It does not add tasks or instances.
</details>

## Question #87

A company has an Amazon DynamoDB table that stores sensor readings. The partition key is the sensor model. Ten thousand sensors share only three model names. The table has plenty of total provisioned capacity, but writes are throttled. What should a CloudOps engineer recommend to resolve this issue?

- **A.** Add a local secondary index on the sensor model.
- **B.** Double the table's provisioned write capacity, and keep the sensor model as the partition key.
- **C.** Use a high-cardinality partition key, such as the sensor ID.
- **D.** Enable point-in-time recovery.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

A key with only three values sends all writes to a few partitions, which become hot and throttle even when the table has spare capacity. A key with many distinct values, such as the sensor ID, spreads writes evenly. Adaptive capacity helps with uneven load but cannot fix a key with only three values.
- A: Local secondary indexes share the partition key of the base table, so writes still concentrate on the same few keys.
- B: Each partition has its own throughput limit, so the hot partitions keep throttling while cost rises.
- D: Point-in-time recovery protects against data loss. Throttled writes are rejected and never stored, so there is nothing to restore.
</details>

## Question #88

A CloudOps engineer adds an HTTP-to-HTTPS redirect to a web server configuration. All targets in an Application Load Balancer target group then become unhealthy. The health check uses HTTP on port 80 with the path /health and expects a 200 response. What should the CloudOps engineer do to resolve this issue?

- **A.** Configure stickiness.
- **B.** Change the health check protocol to TCP.
- **C.** Increase the healthy threshold count.
- **D.** Exclude the /health path from the redirect.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

The redirect makes the web server answer the health check with a 301 or 302 code, which does not match the expected 200, so every target fails. Returning 200 on the health check path, or adding the redirect code to the success codes, fixes the checks.
- A: Stickiness affects how client requests are routed. It has no effect on health checks.
- B: Target groups for an Application Load Balancer support only HTTP and HTTPS health checks, not TCP.
- C: A higher threshold makes targets take longer to become healthy. It does not change the redirect response.
</details>

## Question #89

A company creates a new Application Load Balancer (ALB) for an existing fleet of Amazon EC2 instances. All targets fail health checks with the reason Request timed out. The application responds normally when a CloudOps engineer runs curl on the instances. The instances' security group allows inbound port 80 only from the company's office IP range. What should the CloudOps engineer do to resolve this issue?

- **A.** Change the target type of the target group from instance to IP to skip security groups.
- **B.** Allow inbound port 80 on the instance security group from the ALB's security group.
- **C.** Add a route to the ALB in the route tables of the subnets that contain the instances.
- **D.** Allow inbound port 80 on the ALB's security group from the instance security group.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Health checks come from the load balancer nodes, so the targets' security group must allow the health check port from the load balancer. Referencing the ALB's security group allows that traffic without hardcoding IP addresses.
- A: Security groups still apply to IP targets. Changing the target type does not bypass them.
- C: Traffic within a VPC uses the local route, which already exists. No extra route is needed.
- D: The ALB's inbound rules control traffic from clients to the load balancer. The timeout happens on the path from the ALB to the instances.
</details>

## Question #90

A company has a Network Load Balancer (NLB) with nodes in two Availability Zones. Zone A has 2 targets, and zone B has 8 targets. The 2 targets in zone A are overloaded, while the targets in zone B are mostly idle. Which solution will spread traffic evenly across all 10 targets?

- **A.** Increase the deregistration delay of the target group.
- **B.** Change the NLB target group to use IP targets.
- **C.** Configure sticky sessions for the NLB target group.
- **D.** Enable cross-zone load balancing for the NLB.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Cross-zone load balancing is off by default for Network Load Balancers, so each node sends traffic only to targets in its own zone. Each zone gets about half the traffic, so 2 targets receive as much as 8. Turning on cross-zone load balancing spreads traffic across all registered targets. Data transfer charges between zones can apply.
- A: Deregistration delay controls how long in-flight connections can finish when a target is removed. It does not change routing.
- B: The target type does not change how traffic is split between zones.
- C: Stickiness keeps a client on the same target. It does not balance load between zones.
</details>

## Question #91

A company runs an application that handles uploads that can take up to 90 seconds. Users see failed requests every time the Auto Scaling group scales in. The Application Load Balancer target group uses a deregistration delay of 10 seconds. What should a CloudOps engineer do to resolve this issue?

- **A.** Disable cross-zone load balancing to keep requests in each Availability Zone.
- **B.** Lower the health check interval to remove targets from service faster.
- **C.** Increase the deregistration delay to longer than the longest request.
- **D.** Enable slow start mode to give new targets a gradual share of requests.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

When a target is deregistered, the load balancer stops sending it new requests but lets in-flight requests finish during the deregistration delay. A 10-second delay cuts off uploads that need up to 90 seconds, so a longer delay prevents the failures.
- A: Cross-zone settings control how traffic is spread. They do not protect requests during deregistration.
- B: Removing targets faster would cut off in-flight requests even sooner.
- D: Slow start helps new targets warm up. It does nothing for requests on targets that are being removed.
</details>

## Question #92

A company runs its primary web application behind an Application Load Balancer. Users must see a static maintenance page that is hosted in Amazon S3 whenever the application becomes unavailable. The switch must happen automatically. Which Amazon Route 53 configuration will meet these requirements?

- **A.** Failover routing: a primary alias to the ALB with Evaluate Target Health, and a secondary record for the S3 site
- **B.** Latency-based routing with one record for the ALB and one record for the S3 site in the same AWS Region
- **C.** Weighted routing that sends 90% of traffic to the ALB and 10% to the S3 site, with no health checks on either record
- **D.** Multivalue answer routing that returns both the ALB and the S3 site

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Failover routing answers with the primary record while it is healthy and with the secondary record when it is not. An alias record to the ALB with Evaluate Target Health uses the load balancer's target health, so Route 53 switches to the S3 maintenance page when the application is down.
- B: Latency routing picks the record with the lowest latency. Both records are in one Region, and nothing here switches traffic based on health.
- C: Weighted routing without health checks keeps sending 90% of users to the failed ALB, and it sends 10% to the maintenance page even when the site is healthy.
- D: Multivalue answer returns several records for clients to try. It is not designed to show a maintenance page only during failures, and clients could pick it while the site is up.
</details>

## Question #93

A company uses Amazon Route 53 failover routing between two internal API endpoints that run in private subnets. The endpoints are not reachable from the internet, so the public Route 53 health checkers cannot connect to them. The company still needs failover based on endpoint health. What should a CloudOps engineer do to meet this requirement?

- **A.** Replace failover routing with simple routing that lists both endpoints as values in a single record.
- **B.** Create a calculated health check that combines a public HTTP health check for each private endpoint.
- **C.** Create a Route 53 health check that monitors the state of an Amazon CloudWatch alarm for each endpoint.
- **D.** Open each endpoint's security group to 0.0.0.0/0 to allow the Route 53 health checkers to connect.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

The public Route 53 health checkers run on the internet and cannot reach private resources. A health check can instead monitor a CloudWatch alarm, such as an alarm on the endpoint's error rate. The health check becomes unhealthy when the alarm is in ALARM, which drives the failover. Route 53 also offers private endpoint health checks, which run from a health check source in the VPC.
- A: Simple routing with several values returns them with no health checking, so clients could still be sent to a failed endpoint.
- B: A calculated health check only combines the results of other health checks. The public HTTP health checks still come from the internet, so they cannot reach the private endpoints.
- D: Opening the endpoints to the internet breaks the private design, and the subnets have no internet path anyway.
</details>

## Question #94

A company keeps critical documents in an Amazon S3 bucket in us-east-1. For disaster recovery, a copy of every new object must be stored automatically in a bucket in eu-west-1. Which solution will meet this requirement with the LEAST operational overhead?

- **A.** Run the aws s3 sync command from an Amazon EC2 instance. Schedule the command by using a cron job on the instance.
- **B.** Enable versioning on both buckets. Create an S3 Replication rule on the source bucket that targets the eu-west-1 bucket.
- **C.** Create an AWS Backup plan for the source bucket. Run a weekly copy job to a backup vault in eu-west-1.
- **D.** Create an AWS Lambda function that copies each object. Invoke the function from an event notification on the source bucket.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

S3 Replication copies new objects to the destination automatically. Both buckets must have versioning enabled, and Amazon S3 needs an IAM role with replication permissions. To copy objects that already exist, use S3 Batch Replication.
- A: An instance with a cron job must be patched and monitored, and new objects wait until the next run.
- C: A weekly copy job leaves up to a week of new objects without a copy in the second Region.
- D: This can work, but the company would have to write and maintain code for retries, large objects, and failures. Replication handles these without custom code.
</details>

## Question #95

A company has an application that connects to an Amazon RDS for MySQL Multi-AZ DB instance by using the DB endpoint. During a test failover, Amazon RDS promotes the standby within 60 seconds, but the application continues to fail for 20 minutes until it is restarted. What is the MOST likely cause of this issue?

- **A.** The standby needs 20 minutes to replay transaction logs before it accepts connections.
- **B.** Multi-AZ failover creates a new endpoint name that the application must be updated to use.
- **C.** The standby instance is in a different DB subnet group that the application cannot reach.
- **D.** The application caches the DNS lookup of the endpoint for longer than the record's TTL.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

During a Multi-AZ failover, RDS updates the endpoint's DNS record to point to the new primary. The endpoint name stays the same, but an application or runtime that caches DNS results for too long keeps connecting to the old address. Honoring the short TTL, or connecting through RDS Proxy, shortens recovery.
- A: The standby is kept current with synchronous replication, and the scenario says the promotion finished within 60 seconds.
- B: The endpoint name does not change during a Multi-AZ failover. Only the IP address behind it changes.
- C: The primary and standby are in the same DB subnet group and VPC, so the application's network path is the same.
</details>

## Question #96

A company runs Amazon RDS for PostgreSQL in a Multi-AZ DB instance deployment. The company needs faster failover, typically under 35 seconds, and needs to use the standby capacity for read queries. Which solution will meet these requirements?

- **A.** Add a read replica in another Region. Promote it during an outage.
- **B.** Move to a Multi-AZ DB cluster deployment with two readable standby instances.
- **C.** Keep the Multi-AZ DB instance deployment. Send read queries to its standby instance.
- **D.** Enable RDS storage autoscaling.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

A Multi-AZ DB cluster has a writer and two readable standby instances in three Availability Zones. Failover is typically under 35 seconds, and applications can send read queries to the reader endpoint.
- A: Promoting a cross-Region replica is a manual disaster recovery step that takes longer and changes the endpoint.
- C: In a Multi-AZ DB instance deployment, the standby cannot serve reads. It exists only for failover.
- D: Storage autoscaling grows storage when free space runs low. It has no effect on failover time.
</details>

## Question #97

A company has an Amazon Aurora MySQL cluster with a writer and three Aurora Replicas: two db.r6g.2xlarge replicas that the application uses, and one db.r6g.large replica for ad hoc reports. During a failover test, Aurora promoted the small reporting replica, and the application performed poorly. How should a CloudOps engineer ensure that a large replica is promoted during failover?

- **A.** Add the large replicas to a custom endpoint named failover for the cluster.
- **B.** Set the large replicas to promotion tier 0 and the reporting replica to tier 15.
- **C.** Move the reporting replica to a different Availability Zone from the one the writer uses.
- **D.** Enable Aurora Backtrack.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Aurora promotes the replica with the highest priority, which is the lowest tier number. Tier 0 for the large replicas and tier 15 for the reporting replica makes Aurora choose a large replica. Among replicas in the same tier, Aurora picks the largest one.
- A: Custom endpoints group instances for connections. They do not affect which replica is promoted.
- C: Availability Zone placement does not decide which replica is promoted.
- D: Backtrack rewinds a cluster's data to an earlier point in time. It does not control failover.
</details>

## Question #98

A company has a financial application that uses Amazon Aurora PostgreSQL in us-east-1. The company needs a disaster recovery plan for a Regional outage with an RPO of about 1 second and an RTO of a few minutes. The company also needs low-latency reads in eu-west-1. Which solution will meet these requirements?

- **A.** Convert the cluster to an Aurora Global Database with a secondary cluster in eu-west-1.
- **B.** Take hourly cluster snapshots, and copy each snapshot to eu-west-1 by using an AWS Backup plan.
- **C.** Export the database to Amazon S3 each night, and import it into a cluster in eu-west-1.
- **D.** Create a Multi-AZ DB cluster in us-east-1 that spans three Availability Zones.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Aurora Global Database replicates storage to secondary Regions with typical lag of under 1 second, and the secondary cluster serves reads locally. During a Regional outage, a secondary cluster can be promoted to accept writes within minutes.
- B: Hourly snapshots give an RPO of up to an hour, and restoring a cluster from a snapshot takes much longer than a few minutes.
- C: Nightly exports can lose up to a day of data, which fails the 1-second RPO.
- D: Multi-AZ protects against an Availability Zone failure, not a Regional outage, and it provides no reads in eu-west-1.
</details>

## Question #99

A company has an application on Amazon EC2 instances in three Availability Zones. The instances share files through an Amazon EFS file system that uses the One Zone storage class. When the file system's Availability Zone had an outage, all instances lost access to the shared files. Which solution will prevent this issue in the future?

- **A.** Move the data to an EFS file system with Regional storage and a mount target in each zone.
- **B.** Configure EFS Replication to another One Zone file system in the same Availability Zone.
- **C.** Add mount targets for the One Zone file system in the two other Availability Zones.
- **D.** Enable Elastic throughput for the One Zone file system.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Regional EFS file systems store data redundantly across multiple Availability Zones, and a mount target in each zone gives instances local access. The file system stays available if one zone fails.
- B: A replica in the same zone fails along with the source, so it does not protect against a zone outage.
- C: A One Zone file system stores data in one zone and has a mount target only in that zone. Instances in other zones still lose access when that zone fails.
- D: The throughput mode affects performance, not where the data is stored.
</details>

## Question #100

A company runs an application behind an Application Load Balancer in three Availability Zones. During an incident, monitoring shows elevated errors in one Availability Zone, but health checks still pass. The company must move traffic away from that Availability Zone quickly and move it back later, without changing the targets or the Auto Scaling group. Which solution will meet these requirements?

- **A.** Update the Auto Scaling group to remove the impaired zone's subnet. Add the subnet back after the event.
- **B.** Lower the health check thresholds.
- **C.** Deregister the targets in the impaired zone from the target group, and register them again after the event.
- **D.** Start a zonal shift in Amazon Application Recovery Controller to move the ALB's traffic away from the zone.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

A zonal shift moves traffic for a supported resource, such as a load balancer, away from one Availability Zone for a duration that you set. It works even when health checks pass, changes no infrastructure, and can be canceled or allowed to expire to restore traffic. The load balancer must be opted in to zonal shift beforehand, and the other zones need enough capacity to absorb the load.
- A: Changing the group's subnets terminates and relaunches instances, which is a slow infrastructure change.
- B: Lower thresholds affect every zone and may not catch the problem if checks still succeed. They also stay in place after the event.
- C: Deregistering and registering targets by hand is slow and error prone during an incident, and it must be undone carefully.
</details>

## Question #101

A company runs a critical application in an Auto Scaling group across two Availability Zones with 4 instances in each Availability Zone. The application needs at least 8 instances to serve peak load. The application must continue to serve peak load if one Availability Zone fails, without waiting for new instances to launch. Which configuration will meet this requirement?

- **A.** Run 4 instances in each of two Availability Zones. Set the maximum capacity to 16.
- **B.** Run 8 instances in a single Availability Zone only.
- **C.** Run 6 instances in each of two Availability Zones.
- **D.** Run 4 instances in each of three Availability Zones.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

With 12 instances across three zones, losing any one zone leaves 8 instances, which is enough for peak load. This is static stability: enough capacity is already running, so recovery does not depend on launching instances during the event.
- A: A higher maximum lets the group scale out, but it must launch instances after the zone fails, which takes time and might be constrained during a zone event.
- B: A single zone is a single point of failure. Losing that zone takes down the whole application.
- C: Losing one zone leaves only 6 instances, which is below the 8 needed, so the group would have to launch more during the event.
</details>

## Question #102

A company has an Amazon ElastiCache (Redis OSS) replication group with one primary node and no replicas. When the primary node failed, the application lost its cache for 30 minutes while a new node was created and filled with data. Which solution will provide the FASTEST recovery from a primary node failure?

- **A.** Change the node type to a larger size to start a new primary node and load data faster.
- **B.** Enable data tiering to store the cache data on SSDs that survive the node failure.
- **C.** Configure daily automatic backups. Restore the latest backup whenever the primary node fails.
- **D.** Add a replica in another Availability Zone. Enable Multi-AZ with automatic failover.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

With Multi-AZ and automatic failover, ElastiCache promotes a replica in another Availability Zone when the primary fails, and the replica already holds the data. The primary endpoint stays the same, so the application reconnects without configuration changes.
- A: A larger node still has to be created and refilled with data, so recovery is not much faster.
- B: Data tiering extends capacity by using SSDs on the same node. It does not protect against that node failing.
- C: Restoring from a backup creates a new cluster, still takes a long time, and loses data written since the backup.
</details>

## Question #103

A company must back up every Amazon EBS volume, Amazon RDS database, and Amazon DynamoDB table that has the tag Backup=Daily. Backups must be kept for 35 days, and a copy must be stored in a second AWS Region. New resources that get the tag must be included automatically. Which combination of steps will meet these requirements with the LEAST operational overhead? (Select TWO.)

- **A.** Use Amazon Data Lifecycle Manager for all three resource types, with a cross-Region copy rule.
- **B.** Assign resources to the backup plan by using the Backup=Daily tag.
- **C.** Configure Amazon S3 Cross-Region Replication for the bucket where AWS Backup stores the recovery points.
- **D.** Create an AWS Backup plan with a daily rule, 35-day retention, and a copy action to a vault in the second Region.
- **E.** Create an Amazon EventBridge schedule that invokes an AWS Lambda function to snapshot each tagged resource every day.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B, D

- A: Data Lifecycle Manager manages EBS snapshots and EBS-backed AMIs. It does not back up RDS databases or DynamoDB tables.
- B (correct): Tag-based resource assignment includes every supported resource that has the tag, including resources created later, so no one has to update the plan.
- C: AWS Backup stores recovery points in backup vaults, not in an S3 bucket that you manage, so there is no bucket to replicate.
- D (correct): An AWS Backup plan defines when backups run and how long they are kept. A copy action sends each recovery point to a backup vault in another Region, with its own retention.
- E: Custom snapshot code must be built and maintained for each resource type, and it still needs separate retention and copy logic.
</details>

## Question #104

A company has production AWS accounts in an organization in AWS Organizations. The company's security team needs backups of the production accounts stored in a separate backup account, so that a compromised production account cannot delete them. Which solution will meet this requirement?

- **A.** Share each production backup vault with the backup account by using AWS Resource Access Manager.
- **B.** Create a second backup vault in each production account. Copy every recovery point into it.
- **C.** Enable cross-account backup in AWS Backup. Add a copy action to a vault in the backup account.
- **D.** Give the backup account's IAM users permission to start backup jobs inside each production account.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

With cross-account backup enabled in the organization's management account, a backup plan can copy recovery points to a vault in another account. Production administrators cannot delete copies that live in the backup account, and a vault access policy can restrict access further.
- A: Standard backup vaults are not shared through AWS RAM, and the backups would still be stored in the production accounts.
- B: A second vault in the same account is still controlled by that account, so a compromise could delete both copies.
- D: Backups created inside the production accounts still live there and can be deleted from a compromised account.
</details>

## Question #105

A company must keep backups for 7 years to comply with a regulation. No one, including the root user, can be allowed to delete the backups before the retention period ends. Which solution will meet these requirements?

- **A.** Add a vault access policy that denies backup:DeleteRecoveryPoint to all IAM users in the account.
- **B.** Enable MFA delete for the backup vault.
- **C.** Apply AWS Backup Vault Lock in governance mode to the vault, with a minimum retention of 7 years.
- **D.** Apply AWS Backup Vault Lock in compliance mode to the vault, with a minimum retention of 7 years.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Vault Lock in compliance mode makes the retention settings immutable after the grace period ends. No one, including the root user and AWS, can delete recovery points early or remove the lock.
- A: Users with enough permissions, or the root user, can change the vault access policy, so it is not an immutable control.
- B: MFA delete is an S3 bucket feature. Backup vaults use Vault Lock for this purpose.
- C: Governance mode can be removed or changed by users who have sufficient IAM permissions, so it does not stop all deletions.
</details>

## Question #106

A company stores shared files on an Amazon EFS file system in us-east-1. For disaster recovery, the company needs a copy in us-west-2 that is no more than about 15 minutes behind the source. Which solution will meet these requirements in the MOST operationally efficient way?

- **A.** Enable EFS Replication with a destination file system in us-west-2.
- **B.** Back up the file system with AWS Backup every day, and copy each backup to us-west-2.
- **C.** Mount both file systems on an Amazon EC2 instance, and run rsync from a cron job every 15 minutes.
- **D.** Run an AWS DataSync task every hour from us-east-1 to an EFS file system in us-west-2.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

EFS Replication keeps a read-only replica in another Region, with a recovery point objective of 15 minutes for most file systems, and it needs no scripts or schedules. During a disaster, you fail over to the replica.
- B: A daily backup can lose up to a day of changes, which fails the 15-minute target.
- C: A cron job on a server must be patched, monitored, and retried, which is far more overhead than a managed replication feature.
- D: DataSync is built for scheduled transfers, so it adds tasks to run, and an hourly schedule does not meet the 15-minute target.
</details>

## Question #107

A company's auditors require monthly evidence that backups of critical Amazon RDS databases and Amazon EBS volumes can be restored, and how long each restore takes. The company's CloudOps team currently performs these restores manually. Which solution will meet this requirement with the LEAST operational overhead?

- **A.** Copy every recovery point to a second Region each month.
- **B.** Configure AWS Backup Audit Manager with a framework that checks that a backup plan covers each resource.
- **C.** Create an AWS Backup restore testing plan that restores recent recovery points on a schedule.
- **D.** Write an AWS Lambda function that restores each backup monthly, times it, and saves results to a spreadsheet.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Restore testing runs scheduled restores of selected recovery points, records whether each restore succeeded and how long it took, and then cleans up the test resources. This gives auditors monthly evidence with no manual restores.
- A: Copies prove that data was duplicated, not that it can be restored.
- B: Audit Manager reports whether backup controls, such as plans and retention, are in place. On its own, it does not run restores to prove that they work.
- D: A custom function works, but it is code to build and maintain for each resource type.
</details>

## Question #108

A company needs hourly snapshots of Amazon EBS volumes that have the tag Tier=Critical, kept for 48 hours. The company also needs daily snapshots of the same volumes, kept for 30 days. The company wants a policy-based feature that is built into Amazon EBS and needs no custom code. Which solution will meet these requirements?

- **A.** Create an Amazon EventBridge rule that runs every hour and invokes an AWS Lambda function to snapshot the volumes.
- **B.** Enable fast snapshot restore for the tagged volumes.
- **C.** Create an Amazon Data Lifecycle Manager policy that targets the tag and has two schedules.
- **D.** Create an Auto Scaling scheduled action that creates snapshots of the volumes every hour.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Data Lifecycle Manager automates the creation, retention, and deletion of EBS snapshots for volumes or instances selected by tag. One policy can have several schedules, such as hourly snapshots kept for 48 hours and daily snapshots kept for 30 days.
- A: Custom code must handle creating, keeping, and deleting snapshots, which Data Lifecycle Manager provides natively.
- B: Fast snapshot restore speeds up creating volumes from existing snapshots. It does not create snapshots.
- D: Auto Scaling scheduled actions change a group's capacity. They cannot create EBS snapshots.
</details>

## Question #109

A company stores application logs in Amazon S3 Standard. The logs are read often for 30 days and rarely after that. The logs must be kept for 1 year for compliance and must be retrievable within hours. After 1 year, the logs must be deleted. Which solution will meet these requirements MOST cost-effectively?

- **A.** Create an S3 Lifecycle configuration that transitions objects to S3 Glacier Flexible Retrieval after 30 days and expires objects after 365 days.
- **B.** Create an AWS Lambda function that runs each day to copy objects older than 30 days to S3 Glacier Flexible Retrieval and delete objects older than 1 year.
- **C.** Enable S3 Object Lock in compliance mode with a retention period of 1 year. Keep all objects in S3 Standard for the full retention period.
- **D.** Create an S3 Lifecycle configuration that transitions objects to S3 Standard-IA after 30 days and expires objects after 365 days.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

S3 Lifecycle moves objects to a lower-cost storage class and deletes them at the end of the retention period without custom code. S3 Glacier Flexible Retrieval costs less than S3 Standard-IA and supports retrieval within hours, which meets the requirement.
- B: This re-creates what a lifecycle rule does natively, and the company would have to pay for and maintain the code.
- C: Object Lock prevents early deletion, but it does not delete objects when the retention period ends. Keeping everything in S3 Standard is also the most expensive choice.
- D: This meets the requirements, but S3 Standard-IA costs more than S3 Glacier Flexible Retrieval for logs that are rarely read and can wait hours for retrieval.
</details>

## Question #110

A CloudOps engineer accidentally deleted several Amazon EBS snapshots and AMIs that were needed for recovery. The company must be able to recover deleted snapshots and AMIs for 14 days after they are deleted. Which solution will meet this requirement?

- **A.** Create Recycle Bin retention rules for EBS snapshots and for AMIs with a 14-day retention period.
- **B.** Add an IAM policy that denies ec2:DeleteSnapshot to all users, including the backup automation role.
- **C.** Enable AWS CloudTrail data events for Amazon EBS to re-create each deleted snapshot from the trail.
- **D.** Enable AWS Config recording to restore deleted snapshots and AMIs from configuration history.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Recycle Bin keeps deleted EBS snapshots and EBS-backed AMIs for the retention period of a matching rule. During that time you can recover them, and after that they are permanently deleted.
- B: Denying all deletions breaks the backup automation's retention cleanup, and snapshot costs would grow without limit.
- C: CloudTrail records the delete API call. The snapshot data is gone and cannot be rebuilt from a log.
- D: Config records configuration history. It cannot restore the data in a deleted snapshot.
</details>

## Question #111

A company has a production Amazon RDS for MySQL database. At 14:05, a developer accidentally ran a DELETE statement without a WHERE clause. Automated backups are enabled with a 7-day retention period. The company needs the data as it was at 14:04. What should a CloudOps engineer do to meet this requirement?

- **A.** Restore the DB instance to a point in time of 14:04 as a new DB instance. Point the application to it.
- **B.** Promote the Multi-AZ standby instance, because the standby still has the data from before 14:05.
- **C.** Create a read replica of the DB instance. Promote the replica to recover the data from before 14:05.
- **D.** Restore the most recent daily automated snapshot onto the existing DB instance to overwrite its current data.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Point-in-time restore uses automated backups and transaction logs to create a new DB instance at any second within the retention period, up to about 5 minutes before the current time. A restore always creates a new instance, so the application must be pointed to the new endpoint, or the instances must be renamed.
- B: The standby is synchronously replicated, so the DELETE was applied to it as well.
- C: A new replica copies the current data, which already has the rows deleted.
- D: RDS restores always create a new DB instance. You cannot restore a snapshot onto an existing instance, and a daily snapshot would lose more data.
</details>

## Question #112

A company runs a stateless web application on a single Amazon EC2 instance in one Availability Zone. An outage in the Availability Zone took the application offline. The application must remain available if an Availability Zone fails and must replace failed instances automatically. Which solution will meet these requirements?

- **A.** Create an Auto Scaling group that spans multiple Availability Zones. Place an Application Load Balancer in front of the group.
- **B.** Launch a second instance in another Availability Zone. Create an Amazon Route 53 simple record with both IP addresses.
- **C.** Change the instance to a larger instance type. Create an Amazon CloudWatch alarm that uses the EC2 recover action.
- **D.** Create an Auto Scaling group in the existing Availability Zone. Set the minimum capacity of the group to 4 instances.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

An Auto Scaling group across Availability Zones replaces failed instances and rebalances capacity. An Application Load Balancer sends traffic only to healthy targets in the zones that are still working. This is the standard pattern for a highly available stateless application.
- B: A simple record has no health checks, so clients still receive the failed instance's IP address, and nothing replaces failed instances.
- C: The recover action helps with hardware problems on one instance. It does not protect against the loss of the whole Availability Zone.
- D: All instances are still in one Availability Zone, so an outage in that zone stops the application.
</details>

## Question #113

A company runs a production database on a Single-AZ Amazon RDS for PostgreSQL DB instance. The database must fail over automatically if the Availability Zone fails. Committed transactions must not be lost, and the application must continue to use the same endpoint. Which solution will meet these requirements?

- **A.** Take a manual snapshot every hour. Restore the latest snapshot in another Availability Zone during an outage.
- **B.** Install PostgreSQL on an Amazon EC2 instance in another Availability Zone. Configure log shipping to the instance.
- **C.** Modify the DB instance to use a Multi-AZ deployment with a synchronous standby in another Availability Zone.
- **D.** Create a read replica in another Availability Zone. Promote the read replica during an Availability Zone outage.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

A Multi-AZ DB instance deployment keeps a synchronous standby in another Availability Zone. Amazon RDS fails over automatically and updates the DNS record of the DB endpoint, so the application reconnects to the same endpoint.
- A: A restore loses the changes made since the last snapshot, and the restored DB instance has a new endpoint.
- B: The company would have to patch and fail over this database itself, and log shipping does not fail over automatically.
- D: Replication to a read replica is asynchronous, so committed transactions can be lost. Promotion is manual, and the replica has a different endpoint.
</details>

## Question #114

A company has an Amazon DynamoDB table with point-in-time recovery enabled. A bug in a deployment 2 hours ago overwrote attributes in thousands of items. The company needs the data as it was before the bug. What should a CloudOps engineer do to meet this requirement?

- **A.** Restore the table to a point in time before the deployment as a new table. Copy the needed data back.
- **B.** Enable DynamoDB Streams, and replay the stream records from the last 2 hours in reverse order.
- **C.** Use the on-demand backup that DynamoDB created automatically when point-in-time recovery was enabled.
- **D.** Restore the table in place to a point in time before the deployment.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Point-in-time recovery restores a table to any second within its recovery period, which can be set from 1 to 35 days. The restore always creates a new table, so the team can copy the correct items back or switch the application to the restored table.
- B: Turning on Streams now captures only future changes, so the earlier values are not available this way.
- C: Turning on point-in-time recovery does not create an on-demand backup. The two are separate features.
- D: DynamoDB cannot restore a table in place. Every restore creates a new table.
</details>

## Question #115

A global ecommerce company needs its Amazon DynamoDB shopping cart table to accept writes in us-east-1 and eu-west-1 at the same time. Changes must replicate between the AWS Regions automatically, and the application must continue to work if one Region fails. Which solution will meet these requirements?

- **A.** Take on-demand backups every hour, and restore them in the other Region.
- **B.** Use AWS Backup to copy the table to the other Region every 15 minutes.
- **C.** Enable DynamoDB Streams. Use an AWS Lambda function to copy writes to a table in the other Region.
- **D.** Convert the table to a DynamoDB global table with replicas in both Regions.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Global tables provide multi-Region, multi-active replication. Applications can read and write in each replica Region, DynamoDB replicates changes automatically, and the application can keep working in one Region if the other fails.
- A: Hourly backups lose up to an hour of carts, and restored tables are separate copies that cannot both accept writes and stay in sync.
- B: Periodic copies are not live replicas, so the second Region cannot accept writes that stay in sync.
- C: Custom stream replication is code to build and operate, and handling conflicts and failures yourself is complex.
</details>

## Question #116

A company has an Amazon S3 bucket with versioning enabled. A user accidentally deleted an important report with a simple DELETE request that did not specify a version ID. The report no longer appears in the bucket listing. How can a CloudOps engineer restore the report with the LEAST operational overhead?

- **A.** Ask AWS Support to recover the object from the bucket's deleted storage.
- **B.** Rebuild the object from the S3 server access logs that recorded the upload.
- **C.** Create a new bucket with versioning enabled. Copy the object back from it.
- **D.** Delete the delete marker that is now the current version of the object.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

In a versioned bucket, a simple DELETE adds a delete marker as the current version and keeps the earlier versions. Removing the delete marker makes the previous version current again, so the report reappears.
- A: No support request is needed, because the earlier version is still stored in the bucket.
- B: Server access logs record requests, not object contents, so they cannot rebuild the report.
- C: A new bucket does not contain the deleted object, so there is nothing to copy back.
</details>

## Question #117

A company has an Amazon S3 bucket with versioning enabled. The bucket stores files that are overwritten many times each day. Storage costs continue to rise because every old version is kept indefinitely. The company must be able to recover overwritten files for 30 days. Which solution will meet these requirements?

- **A.** Enable S3 Intelligent-Tiering to move the old versions to a cheaper tier after 30 days.
- **B.** Add a lifecycle rule that permanently deletes noncurrent versions 30 days after they become noncurrent.
- **C.** Add a lifecycle rule that expires the current versions of all objects 30 days after creation.
- **D.** Suspend versioning on the bucket to stop keeping old versions of the overwritten files.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

The NoncurrentVersionExpiration action deletes old versions a set number of days after they are replaced. Overwritten files stay recoverable for 30 days, and storage no longer grows without limit.
- A: Intelligent-Tiering lowers the price of data that is not accessed, but it keeps every version forever, so costs still grow.
- C: Expiring current versions deletes live files, which the company does not want, and it does not remove old versions.
- D: Suspending versioning stops keeping new versions, so overwritten files could no longer be recovered, and existing old versions would remain.
</details>

## Question #118

A company stores trading records in Amazon S3. Regulations require that no user can overwrite or delete a record for 5 years. Separately, the company's legal team sometimes needs to keep specific records indefinitely during an investigation. Which combination of steps will meet these requirements? (Select TWO.)

- **A.** Place a legal hold on specific object versions during an investigation.
- **B.** Add a bucket policy that denies s3:DeleteObject to every user except the root user.
- **C.** Enable S3 Object Lock. Set a default retention of 5 years in compliance mode.
- **D.** Set a default retention of 5 years in governance mode with no extra permissions.
- **E.** Enable MFA delete.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, C

- A (correct): A legal hold prevents an object version from being deleted or overwritten until the hold is removed. It has no expiration date, which suits investigations of unknown length.
- B: Administrators can change a bucket policy, and the root user would still be able to delete records.
- C (correct): Object Lock in compliance mode prevents every user, including the root user, from overwriting or deleting a protected version until its retention period ends, and the retention period cannot be shortened.
- D: Users with the s3:BypassGovernanceRetention permission can delete objects in governance mode, so it does not meet a rule that applies to every user.
- E: MFA delete makes deletions harder, but the root user can still delete versions, and it does not set a retention period.
</details>

## Question #119

A company enables Amazon S3 Cross-Region Replication from a bucket in us-east-1 to a bucket in us-west-2 for disaster recovery. New objects replicate correctly, but the 2 million objects that existed before replication was configured are missing from the destination. The company also needs 99.9% of new objects replicated within 15 minutes. Which combination of steps will meet these requirements? (Select TWO.)

- **A.** Configure S3 Transfer Acceleration for the source bucket.
- **B.** Suspend and then resume versioning on the source bucket.
- **C.** Enable S3 Replication Time Control for the replication rule.
- **D.** Add a lifecycle rule that copies existing objects to us-west-2.
- **E.** Run an S3 Batch Replication job to replicate the existing objects.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C, E

- A: Transfer Acceleration speeds up client transfers to a bucket. It does not affect replication.
- B: Changing the versioning state does not replicate existing objects, and replication requires versioning to stay enabled.
- C (correct): Replication Time Control replicates most new objects in seconds and 99.9% of them within 15 minutes, backed by a service level agreement, and it adds replication metrics and notifications.
- D: Lifecycle rules transition or expire objects. They cannot copy objects to another Region.
- E (correct): Replication rules apply only to objects written after the rule is created. S3 Batch Replication replicates existing objects, and objects that failed to replicate before, on demand.
</details>

## Question #120

A company has an Amazon FSx for Windows File Server share. Users often overwrite documents by mistake and open tickets to get earlier versions back. Users must be able to restore earlier versions of their files themselves from Windows File Explorer. What should a CloudOps engineer configure to meet this requirement?

- **A.** Enable shadow copies for the FSx file system on a regular schedule.
- **B.** Configure daily automatic backups of the FSx file system with 30-day retention.
- **C.** Configure data deduplication for the FSx file system to keep copies of changes.
- **D.** Enable Amazon S3 Versioning for the bucket that stores the FSx file system data.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Shadow copies are point-in-time snapshots of the file system that Windows users can browse on the Previous Versions tab in File Explorer. Users can restore earlier versions of their own files without opening a ticket.
- B: Automatic backups protect the whole file system, but restoring one creates a new file system. That needs an administrator and does not give users self-service restores.
- C: Deduplication saves storage by removing duplicate data. It does not keep earlier versions of files.
- D: FSx for Windows File Server data is not stored in a bucket that you manage, so there is no S3 Versioning to enable.
</details>

## Question #121

A company copies the AMIs of its application servers from us-east-1 to us-west-2 for disaster recovery. The AMIs' Amazon EBS snapshots are encrypted with a customer managed AWS KMS key that is in us-east-1. The copies must be encrypted with a customer managed key. What must a CloudOps engineer specify when copying the AMIs?

- **A.** The same KMS key ARN from us-east-1, because AMI copies keep the source Region's key.
- **B.** No key at all, because AMI copies across Regions are always left unencrypted by default.
- **C.** The AWS owned key for EBS, because customer managed keys cannot be used across Regions.
- **D.** A KMS key in us-west-2 to encrypt the copied snapshots, because KMS keys are Regional.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

KMS keys are Regional, so a key in us-east-1 cannot encrypt data in us-west-2. When you copy an AMI with encrypted snapshots to another Region, you specify a key in the destination Region, such as a customer managed key or a replica of a multi-Region key.
- A: A single-Region key exists only in its own Region and cannot encrypt the copies in us-west-2.
- B: Copies of encrypted snapshots are always encrypted. They cannot become unencrypted.
- C: EBS uses the AWS managed key aws/ebs by default, not an AWS owned key. Customer managed keys work as long as the key is in the destination Region.
</details>

## Question #122

A company has an internal wiki. During a Regional disaster, the wiki can be down for up to 24 hours, and losing up to 12 hours of data is acceptable. The company needs the lowest-cost disaster recovery strategy. Which strategy should a CloudOps engineer implement?

- **A.** Pilot light, with a live database replica in a second Region
- **B.** Backup and restore, with backups copied to a second Region
- **C.** Multi-site active/active across two Regions
- **D.** Warm standby, with a scaled-down copy running in a second Region

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Backup and restore costs the least because nothing runs in the recovery Region until a disaster. Copying backups to a second Region every few hours meets a 12-hour RPO, and rebuilding from infrastructure as code and backups fits a 24-hour RTO.
- A: Pilot light keeps core components such as a database replica running all the time, which costs more than these targets need.
- C: Active/active gives near-zero RTO and RPO at the highest cost, far beyond what the wiki needs.
- D: Warm standby runs a scaled-down copy of the whole workload, which costs more than a 24-hour RTO requires.
</details>

## Question #123

A company has an order system that must recover from a Regional disaster within 4 hours with no more than 5 minutes of data loss. To keep costs low, the company does not want application servers running in the recovery AWS Region. Which disaster recovery strategy will meet these requirements MOST cost-effectively?

- **A.** Warm standby: run a scaled-down copy of every tier in the recovery Region
- **B.** Pilot light: replicate the database continuously, and keep application servers off until failover
- **C.** Multi-site active/active: serve traffic from both Regions at all times
- **D.** Backup and restore: copy nightly database snapshots to the recovery Region, and rebuild there

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Pilot light keeps the core data, such as a cross-Region database replica, continuously up to date, which meets a 5-minute RPO. Application servers are created from AMIs and infrastructure as code only during a failover, which fits a 4-hour RTO at low cost.
- A: Warm standby meets the targets but keeps application servers running all the time, which the company wants to avoid.
- C: Active/active has the highest cost and runs full capacity in both Regions.
- D: Nightly snapshots could lose up to a day of orders, which fails the 5-minute RPO.
</details>

## Question #124

A company has a customer-facing application that must recover from a Regional disaster in under 15 minutes with an RPO of seconds. The company is willing to pay for a smaller, always-running copy of the workload in the recovery AWS Region, but not for full duplicate capacity. Which disaster recovery strategy will meet these requirements?

- **A.** Pilot light
- **B.** Warm standby
- **C.** Backup and restore
- **D.** Multi-site active/active

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Warm standby runs a scaled-down but fully working copy of the workload in the recovery Region, with data replicated continuously. During a disaster, the copy scales up and takes traffic within minutes.
- A: Pilot light keeps only core components running, so application servers must be started and scaled during failover, which usually takes longer than 15 minutes.
- C: Backup and restore rebuilds everything from backups, which takes hours and loses the data written since the last backup.
- D: Active/active meets the targets but runs full capacity in both Regions, which the company does not want to pay for.
</details>

## Question #125

A company runs an Amazon RDS for PostgreSQL DB instance in us-east-1 and keeps a cross-Region read replica in us-west-2 for disaster recovery. During a Regional outage drill, the database in us-west-2 must start accepting writes. What should a CloudOps engineer do to meet this requirement?

- **A.** Change the replica's parameter group to set read_only to 0, and then reboot the replica instance.
- **B.** Restore the latest snapshot of the primary instance in us-west-2. Delete the read replica afterward.
- **C.** Promote the read replica in us-west-2 to a standalone DB instance. Point the application to it.
- **D.** Start a Multi-AZ failover on the primary instance.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Promoting a read replica stops replication and turns the replica into a standalone DB instance that accepts writes. Applications then connect to the promoted instance's endpoint, often through a DNS record that is updated during the failover.
- A: RDS manages replication on read replicas. Changing a parameter does not turn a replica into a writable primary.
- B: Restoring a snapshot loses data written since the snapshot and takes longer than promoting the replica, which already has current data.
- D: Multi-AZ failover switches to a standby in the same Region. It does not involve cross-Region read replicas, and it cannot run if the primary Region is down.
</details>

## Question #126

A company has an Amazon EC2 instance in us-east-1a with an Amazon EBS data volume that has hourly snapshots. The us-east-1a Availability Zone is impaired, and the company needs the data online on a new instance in us-east-1b. What should a CloudOps engineer do to meet this requirement?

- **A.** Create a new volume from the latest snapshot in us-east-1b. Attach it to the new instance.
- **B.** Configure EBS Multi-Attach.
- **C.** Detach the volume in us-east-1a, and attach it directly to the new instance in us-east-1b.
- **D.** Copy the snapshot to us-east-1b first, because each EBS snapshot is stored only in the zone of its volume.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

EBS snapshots are stored regionally, so a volume can be created from a snapshot in any Availability Zone in the Region. The new volume in us-east-1b holds the data as of the last snapshot.
- B: Multi-Attach works only for Provisioned IOPS volumes and only with instances in the same Availability Zone, so it cannot make the volume available in us-east-1b.
- C: An EBS volume can be attached only to instances in its own Availability Zone.
- D: Snapshots are already available to every zone in the Region. Snapshot copies are for moving snapshots between Regions or accounts, or for changing encryption.
</details>

## Question #127

A company keeps automated backups for an Amazon RDS database for 35 days, the maximum. A new policy requires monthly backups to be kept for 1 year and then deleted automatically. Which solution will meet this requirement with the LEAST operational overhead?

- **A.** Change the automated backup retention period of the DB instance from 35 days to 365 days.
- **B.** Enable Multi-AZ for the DB instance.
- **C.** Ask a CloudOps engineer to take a manual snapshot each month and delete snapshots older than 1 year.
- **D.** Create an AWS Backup plan with a monthly rule for the database and a 1-year retention period.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

AWS Backup can take monthly snapshots of RDS databases, keep them for the retention period that you set, and delete them automatically. These snapshots are not limited by the 35-day window for automated backups.
- A: The maximum retention for RDS automated backups is 35 days, so 365 days is not allowed.
- B: A Multi-AZ standby is a live copy for failover. It does not keep historical backups.
- C: Manual snapshots meet the retention need, but taking and deleting them by hand is effort and easy to forget.
</details>

## Question #128

A company backs up Amazon EC2 instances that run Microsoft SQL Server on Windows. Restores from crash-consistent backups sometimes require database recovery steps. The company needs application-consistent backups without stopping the instances. What should a CloudOps engineer do to meet these requirements?

- **A.** Take Amazon EBS snapshots of each volume at different times to spread the I/O load.
- **B.** Configure fast snapshot restore for the snapshots that AWS Backup creates.
- **C.** Stop the instances before each backup by using a scheduled AWS Lambda function.
- **D.** Enable Windows VSS in the AWS Backup plan for the EC2 instances.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

With the Windows VSS option enabled, AWS Backup uses the Volume Shadow Copy Service through SSM Agent to quiesce applications such as SQL Server before the snapshot. This creates application-consistent backups without stopping the instance. The instance needs SSM Agent and the required IAM permissions.
- A: Snapshots taken at different times are not consistent with each other, which makes the problem worse.
- B: Fast snapshot restore speeds up volume creation. It does not make backups application consistent.
- C: Stopping instances gives consistent backups but causes downtime, which the company wants to avoid.
</details>

## Question #129

A company completes a business impact analysis for its billing system. The system can lose at most 15 minutes of data and must be back online within 2 hours after a disaster. Which statement correctly describes these targets?

- **A.** The RPO is 15 minutes, and the RTO is 2 hours.
- **B.** The RPO and the RTO are both 2 hours and 15 minutes.
- **C.** The RPO is 2 hours, and the SLA is 15 minutes.
- **D.** The RTO is 15 minutes, and the RPO is 2 hours.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

The recovery point objective (RPO) is the maximum acceptable data loss, measured as the time since the last recovery point, which is 15 minutes here. The recovery time objective (RTO) is the maximum acceptable time to restore service, which is 2 hours.
- B: RPO and RTO are separate targets. They are not added together.
- C: The 2-hour target is the RTO, and an SLA is a service commitment, not a data loss target.
- D: This reverses the definitions. RTO is about downtime, and RPO is about data loss.
</details>

## Question #130

A company must be able to restore the objects in an Amazon S3 bucket to their state at any point in the past 14 days after accidental bulk changes. Versioning is already enabled for the bucket. Which solution will meet this requirement with the LEAST operational overhead?

- **A.** Enable S3 Cross-Region Replication.
- **B.** Use AWS Backup continuous backups for the bucket with 14-day retention. Restore to a point in time.
- **C.** Write a script that reads all object versions and copies the versions from the chosen time back into place.
- **D.** Add a lifecycle rule that moves noncurrent versions to S3 Glacier Deep Archive after 14 days.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

AWS Backup supports continuous backups for Amazon S3, which allow restores to any point in time within a retention period of up to 35 days. The bucket must have versioning enabled, which it already does.
- A: Replication copies changes as they happen, including the accidental changes, so the replica would not keep the older state.
- C: This can work, but writing and testing a script that rebuilds a bucket from its versions is a lot of effort and error prone.
- D: Moving old versions to Deep Archive reduces cost but makes them slow to restore, and it does not provide a point-in-time restore.
</details>

## Question #131

A company builds its golden AMI manually each month. A CloudOps engineer launches an Amazon EC2 instance; installs patches, the Amazon CloudWatch agent, and security hardening; creates an AMI; and copies the AMI to three AWS Regions. The process takes a day and sometimes misses steps. Which solution will automate this process with the LEAST operational overhead?

- **A.** Create an Auto Scaling group whose user data installs everything. Create an AMI from the newest instance each month.
- **B.** Write an AWS Lambda function that launches an instance, runs a script with Run Command, creates an AMI, and copies it to each Region.
- **C.** Use AWS CloudFormation to launch an instance each month with cfn-init. Create the AMI manually after the stack completes.
- **D.** Create an EC2 Image Builder pipeline with a recipe, test components, a monthly schedule, and distribution to the three Regions.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

EC2 Image Builder automates building, testing, and distributing images. A recipe lists the base image and components such as patching, the CloudWatch agent, and hardening. Test components validate the image, a schedule runs the pipeline monthly, and distribution settings copy the AMI to other Regions and accounts.
- A: Creating AMIs from running instances is not repeatable or tested, and running the install in user data adds boot time to every launch.
- B: This works, but it is custom code that must handle failures, testing, and cleanup, which Image Builder already provides.
- C: The AMI step is still manual, and there is no built-in testing or multi-Region distribution.
</details>

## Question #132

A company has development Amazon EC2 instances that are used only during business hours. The instances must stop at 19:00 and must start at 07:00 on weekdays. Which solution will meet these requirements with the LEAST operational overhead?

- **A.** Create an AWS Lambda function for each instance. Run each function from a cron job on an on-premises server.
- **B.** Create Amazon EventBridge Scheduler schedules that start the AWS-StopEC2Instance and AWS-StartEC2Instance Automation runbooks.
- **C.** Create a cron job on a separate EC2 instance that runs AWS CLI commands to stop and start the development instances.
- **D.** Create an Auto Scaling group for the instances. Set the group's capacity to 0 each evening to terminate the instances.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

EventBridge Scheduler runs on a cron schedule with no servers to manage, and it can start AWS Systems Manager Automation runbooks. The AWS-StopEC2Instance and AWS-StartEC2Instance runbooks already exist, so no custom code is needed.
- A: This needs custom code for each instance and depends on an on-premises server to run the schedule.
- C: The separate instance must itself be patched, monitored, and kept running, which adds work.
- D: Scaling to 0 terminates the instances instead of stopping them, so development data on local volumes can be lost.
</details>

## Question #133

A CloudOps engineer shares an AMI with another AWS account. The AMI's snapshots are encrypted with a customer managed AWS KMS key. Users in the other account can see the AMI, but their launches fail with a KMS error. What should the CloudOps engineer do to resolve this issue?

- **A.** Share the AMI with the whole organization instead of sharing it with only the one account.
- **B.** Make the AMI public to allow any account to launch it without access to the KMS key.
- **C.** Update the KMS key policy to allow the other account to use the key. Have that account grant its users access.
- **D.** Re-encrypt the snapshots with the AWS managed key aws/ebs to allow the other account to use the AMI.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

To launch an AMI with encrypted snapshots, the other account needs permission to use the KMS key, such as kms:Decrypt, kms:DescribeKey, kms:CreateGrant, and kms:ReEncrypt*. The key policy must allow the other account, and that account's IAM policies must allow its users. The other account can also copy the AMI and re-encrypt it with its own key.
- A: Sharing with an organization still requires access to the KMS key, so launches would fail in the same way.
- B: AMIs with encrypted snapshots cannot be made public, and public images are a security risk.
- D: Snapshots encrypted with the AWS managed key cannot be shared with other accounts, because the policy of that key cannot be changed.
</details>

## Question #134

A company has a CI pipeline that pushes a new container image to an Amazon ECR repository on every commit. The repository now has thousands of untagged images, and storage costs are rising. The company needs only the last 20 release images and no untagged images older than 7 days. Which solution will meet these requirements in the MOST operationally efficient way?

- **A.** Add an ECR lifecycle policy that expires untagged images after 7 days and keeps the last 20 release images.
- **B.** Enable enhanced scanning to have Amazon Inspector delete the old and vulnerable images.
- **C.** Configure ECR replication to another Region. Delete the source repository once each month.
- **D.** Add a step to the CI pipeline that lists and deletes old images after each push by using the AWS CLI.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

ECR lifecycle policies expire images automatically based on rules such as tag status, tag prefix, image count, and image age. One policy can expire untagged images older than 7 days and keep only the 20 newest images with a release tag prefix.
- B: Enhanced scanning finds vulnerabilities. It does not delete images.
- C: Replication copies images. Deleting the repository each month would destroy images that are still needed.
- D: Custom cleanup in the pipeline is code to maintain, and it runs only when the pipeline runs.
</details>

## Question #135

A company's security team requires all container images in Amazon ECR to be scanned for vulnerabilities in both operating system packages and programming language packages when the images are pushed. Images also must be rescanned automatically when new CVEs are published. Which solution will meet these requirements?

- **A.** Configure basic scanning with scan on push for each repository in the registry.
- **B.** Enable enhanced scanning for the registry with continuous scanning, which uses Amazon Inspector.
- **C.** Run a vulnerability scanner in the CI pipeline before each image is pushed to the registry.
- **D.** Configure Amazon GuardDuty Runtime Monitoring for the Amazon ECS clusters that run the images.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Enhanced scanning integrates Amazon ECR with Amazon Inspector. It scans images for operating system and programming language package vulnerabilities on push and keeps rescanning them as new vulnerabilities are published.
- A: Basic scanning checks operating system packages when images are pushed or scanned manually. It does not rescan images continuously or cover language packages.
- C: A pipeline scan checks the image once, before it is pushed. It does not rescan stored images when new CVEs appear.
- D: Runtime Monitoring detects threats in running workloads. It does not scan images for known vulnerabilities.
</details>

## Question #136

A company has an AWS CloudFormation template that hardcodes Amazon Linux AMI IDs for each AWS Region in a Mappings section. The IDs go out of date, and new stacks launch old, unpatched images. How should a CloudOps engineer ensure that the template always uses the latest Amazon Linux AMI?

- **A.** Set the ImageId property to latest.
- **B.** Add a Lambda-backed custom resource that searches for the newest image by name in each Region.
- **C.** Update the Mappings section manually each month with the latest AMI IDs for every Region.
- **D.** Use an SSM parameter type that reads the latest AMI ID from the public AWS Systems Manager parameter.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

AWS publishes the latest Amazon Linux AMI IDs as public Systems Manager parameters, such as /aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64. A template parameter of type AWS::SSM::Parameter::Value<AWS::EC2::Image::Id> resolves the current ID in each Region when the stack is created or updated.
- A: ImageId must be a real AMI ID. Amazon EC2 does not accept latest as a value.
- B: A custom resource works, but it is code to maintain, and the public parameters already provide this data.
- C: Manual updates are what caused the problem. They are slow and easy to forget.
</details>

## Question #137

A CloudOps engineer needs to update a production AWS CloudFormation stack that contains an Amazon RDS DB instance. Before the update runs, the CloudOps engineer must confirm that no resource will be replaced. What should the CloudOps engineer do to meet this requirement?

- **A.** Delete the stack with a Retain deletion policy. Create a new stack from the updated template.
- **B.** Update the stack directly with termination protection enabled.
- **C.** Run drift detection on the stack, and check whether the database shows a status of MODIFIED.
- **D.** Create a change set. Review the Replacement value for each resource before executing it.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

A change set shows how an update will change each resource before anything happens, including whether each resource will be replaced (True, False, or Conditional). The engineer can review it and execute it only if it is safe.
- A: Deleting and re-creating the stack is risky and unnecessary just to preview changes.
- B: Termination protection prevents the whole stack from being deleted. It does not stop an update from replacing a resource.
- C: Drift detection compares resources with the current template. It does not preview the changes in a new template.
</details>

## Question #138

A company's security audit finds that a security group created by an AWS CloudFormation stack allows SSH from 0.0.0.0/0, but the template does not include that rule. A CloudOps engineer suspects that someone changed the security group in the AWS Management Console. Which CloudFormation feature will confirm this and show the difference?

- **A.** Termination protection on the stack
- **B.** A standard change set for the stack
- **C.** A stack policy on the stack
- **D.** Drift detection on the stack

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Drift detection compares the current configuration of stack resources with the configuration that the template expects. It reports the security group as MODIFIED and shows the exact property differences, such as the extra ingress rule.
- A: Termination protection prevents the stack from being deleted. It does not detect changes.
- B: A standard change set compares a new template with the previous template. It does not account for changes made outside CloudFormation. Only the separate drift-aware type of change set does that.
- C: A stack policy limits which resources stack updates can change. It does not detect or block console changes.
</details>

## Question #139

A company has an AWS CloudFormation stack that contains an Amazon RDS DB instance. A final snapshot must be created if the stack is deleted and also if a stack update replaces the DB instance. Which attributes should a CloudOps engineer set on the DB instance resource to meet these requirements?

- **A.** A CreationPolicy with a ResourceSignal and DeletionPolicy: Delete
- **B.** DeletionPolicy: Retain and a stack policy that denies Update:*
- **C.** DeletionPolicy: Snapshot and UpdateReplacePolicy: Snapshot
- **D.** DependsOn the stack's Amazon S3 bucket and UpdatePolicy: Snapshot

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

DeletionPolicy controls what happens when the resource is removed from the stack or the stack is deleted. UpdateReplacePolicy controls what happens to the old resource when an update replaces it. Snapshot on both creates a final DB snapshot in each case.
- A: A CreationPolicy waits for signals during creation, and a Delete policy removes the instance without a snapshot.
- B: Retain keeps the instance instead of taking a snapshot, and denying all updates blocks legitimate changes.
- D: DependsOn controls creation order, and UpdatePolicy applies to resources such as Auto Scaling groups. Neither creates snapshots.
</details>

## Question #140

A company uses an AWS CloudFormation stack to manage a production web tier and a production database. The company updates the web tier often. Stack updates must never modify or replace the database unless someone explicitly overrides the protection. What should a CloudOps engineer do to meet these requirements?

- **A.** Create an IAM policy that denies the cloudformation:UpdateStack action for every user in the account.
- **B.** Set a DeletionPolicy of Retain on the database to prevent updates to any of its properties.
- **C.** Enable termination protection for the stack to prevent updates to the database resource.
- **D.** Apply a stack policy that denies Update:* on the database resource and allows updates on all other resources.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

A stack policy defines which resources stack updates can change. Denying Update:* on the database protects it from modification and replacement, while the rest of the stack can still change. A temporary override policy can be supplied with an update when a database change is really needed.
- A: Denying all stack updates also blocks the frequent web tier changes.
- B: DeletionPolicy affects deletion, not updates. An update could still modify or replace the database.
- C: Termination protection prevents deleting the stack. It does not stop updates.
</details>

## Question #141

A company has an AWS CloudFormation stack that creates an Auto Scaling group. The group's instances install an application through user data. The stack reports CREATE_COMPLETE before the application is installed, and sometimes the installation fails without the stack noticing. How should a CloudOps engineer make the stack wait for a successful installation?

- **A.** Add a DependsOn attribute to the group to wait for the user data script to finish.
- **B.** Add a CreationPolicy to the group. Run cfn-signal at the end of the user data script.
- **C.** Increase the stack's timeout to make CloudFormation wait longer before it reports success.
- **D.** Add a stack output that checks the application URL to make the stack wait for a response.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

A CreationPolicy makes CloudFormation wait for a set number of success signals within a timeout before it marks the resource complete. cfn-signal sends success or failure based on the script's exit code, and a failure or timeout makes the stack roll back.
- A: DependsOn orders resource creation inside the stack. It cannot see whether a script inside an instance has finished.
- C: The stack timeout limits how long the stack can take. It does not make CloudFormation wait for the installation.
- D: Outputs are values that the stack returns. They do not test URLs or make the stack wait.
</details>

## Question #142

A company launches Amazon EC2 instances by using an AWS CloudFormation stack. The instances are configured by cfn-init from AWS::CloudFormation::Init metadata. A CloudOps engineer changes a configuration file in the metadata and updates the stack, but the running instances do not get the new file. What should the CloudOps engineer do so that running instances apply metadata changes automatically?

- **A.** Enable drift detection to make CloudFormation push the new file to the instances.
- **B.** Add the configuration file to the user data to run it again on every stack update.
- **C.** Add an UpdatePolicy to the instances to make cfn-init read the metadata on each boot.
- **D.** Run the cfn-hup daemon on the instances to detect metadata changes and rerun cfn-init.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

cfn-hup is a helper daemon that polls the resource metadata for changes. When it detects a change, it runs the actions in its hooks, typically cfn-init, so running instances apply the new configuration without being replaced.
- A: Drift detection reports differences. It does not change resources or push files.
- B: User data runs only at first launch by default, so changing it does not update running instances.
- C: UpdatePolicy applies to resources such as Auto Scaling groups during updates. It does not make instances rerun cfn-init.
</details>

## Question #143

A company's CloudOps engineers deploy AWS infrastructure with Terraform from their own workstations. Each engineer keeps a local copy of the Terraform state file. Twice, one engineer's apply overwrote changes that another engineer had made. The company must keep one shared state and must prevent two engineers from changing the state at the same time. Which solution will meet these requirements?

- **A.** Commit the state file to the Git repository. Require each engineer to pull the latest commit before each apply.
- **B.** Store the state file on a shared Amazon EFS file system. Ask the engineers to take turns running terraform apply.
- **C.** Run terraform apply -refresh-only before each apply. Keep a separate copy of the state file on each engineer's workstation.
- **D.** Configure an Amazon S3 backend for the state, with bucket versioning and encryption. Enable state locking for the backend.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

The S3 backend keeps one shared state file. Versioning lets the team recover an earlier state, and encryption protects secrets that the state can contain. State locking makes a second operation wait or fail instead of overwriting the state. Current Terraform versions lock with a lock file in the bucket (use_lockfile); locking with an Amazon DynamoDB table is deprecated.
- A: State files can contain secrets, and Git has no lock, so two engineers can still apply from different copies of the state.
- B: A shared file system gives one copy, but taking turns is a manual process with no lock, so conflicts can still happen.
- C: A refresh-only run updates each local copy from the real resources, but each engineer still has a separate state, and nothing stops two applies at the same time.
</details>

## Question #144

An AWS CloudFormation stack update failed, and the rollback also failed because someone deleted one of the stack's resources outside CloudFormation. The stack is now in the UPDATE_ROLLBACK_FAILED state. What should a CloudOps engineer do to return the stack to a working state?

- **A.** Run drift detection on the stack, and then execute the most recent change set again.
- **B.** Delete the stack. Create a new stack from the original template with the same name.
- **C.** Update the stack again with the new template, because updates are allowed in this state.
- **D.** Continue the update rollback, and skip the resource that was deleted outside CloudFormation.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

From UPDATE_ROLLBACK_FAILED, you can continue the update rollback and list resources to skip, such as one that no longer exists. CloudFormation marks the skipped resources as complete and finishes the rollback to UPDATE_ROLLBACK_COMPLETE, after which the stack can be updated again.
- A: Drift detection only reports differences, and a change set cannot be executed while the stack is in UPDATE_ROLLBACK_FAILED.
- B: Deleting and re-creating the stack is disruptive and could delete production resources that still work.
- C: A stack in UPDATE_ROLLBACK_FAILED cannot be updated until its rollback is continued and completes.
</details>

## Question #145

A company has an AWS CloudFormation networking stack that exports its VPC ID. Three application stacks read the ID by using Fn::ImportValue. A CloudOps engineer tries to update the networking stack to rename the export, and the update fails. Why does the update fail?

- **A.** Exports can be renamed only by deleting and re-creating the networking stack.
- **B.** Fn::ImportValue works only between stacks that are nested in the same parent.
- **C.** An export cannot be changed or removed while another stack imports it.
- **D.** The networking stack needs termination protection before exports can change.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

CloudFormation blocks changes to, and deletion of, an output export that other stacks import. The engineer must first update the importing stacks to stop using the export, and then change it.
- A: Re-creating the networking stack is not required, and deleting it would also be blocked while the export is in use.
- B: Fn::ImportValue works between any stacks in the same account and Region. Nested stacks are not required.
- D: Termination protection prevents stack deletion. It has nothing to do with changing exports.
</details>

## Question #146

Several teams at a company copy the same 300 lines of AWS CloudFormation code for a standard load balancer and Auto Scaling setup into their own templates. When the standard changes, each copy must be updated manually, and some copies no longer match the standard. Which solution will reduce this duplication?

- **A.** Use Fn::ImportValue to import the 300 lines of resources from a stack that one team owns.
- **B.** Move the standard setup into its own template. Use it in each stack as a nested stack.
- **C.** Enable drift detection for every stack.
- **D.** Add the standard setup to a Mappings section that every template copies from a shared file.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Nested stacks let a template include another template through an AWS::CloudFormation::Stack resource. The standard setup lives in one template that every team uses as a nested stack, so a change to the standard is made in one place.
- A: Fn::ImportValue imports output values, such as IDs. It cannot import resource definitions.
- C: Drift detection compares stacks with their own templates. It does not keep templates in sync with each other.
- D: Mappings hold static lookup values. They cannot hold resources, and copying a file still duplicates it.
</details>

## Question #147

A company has an AWS CloudFormation template that creates an Amazon RDS DB instance. The master password is passed as a plaintext parameter and appears in deployment logs. The password is already stored in AWS Secrets Manager. How should a CloudOps engineer supply the password without exposing it?

- **A.** Pass the password as a parameter with a default value.
- **B.** Store the password in the template's Mappings section, and mark the mapping as encrypted.
- **C.** Use a dynamic reference such as {{resolve:secretsmanager:prod-db:SecretString:password}}.
- **D.** Put the password in an exported stack output, and import it into the DB instance resource.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Dynamic references retrieve values from Secrets Manager or Systems Manager Parameter Store while the stack operation runs. CloudFormation does not store or display the resolved secret value. Setting ManageMasterUserPassword so that RDS manages the secret in Secrets Manager is another option.
- A: Default values are stored in plain text in the template, which spreads the secret further.
- B: Mappings are plain text in the template, and there is no encryption setting for them.
- D: Outputs are visible to anyone who can describe the stack, so this exposes the password further.
</details>

## Question #148

A company created dozens of resources manually in the AWS Management Console over several years. The company now needs to manage these existing resources with AWS CloudFormation without re-creating them. Which solution will meet this requirement with the LEAST operational overhead?

- **A.** Write a new template from scratch, deploy it as a stack, and delete the original resources after testing.
- **B.** Use AWS Config to export the resource configurations, and upload the export as a CloudFormation stack.
- **C.** Configure drift detection in the account.
- **D.** Use the CloudFormation IaC generator to scan the resources, generate a template, and import them into a stack.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

The IaC generator scans existing resources in the account and generates a template for the resources that you select. You can then import those resources into a new stack, so CloudFormation manages them without re-creating them.
- A: Re-creating resources causes downtime and data migration work, which the company wants to avoid.
- B: Config configuration items are not CloudFormation templates, and uploading them would not create a valid stack.
- C: Drift detection works only on resources that are already in a stack. It does not adopt unmanaged resources.
</details>

## Question #149

A CloudOps engineer runs cdk deploy for the first time in a new AWS account and AWS Region. The deployment fails with an error that says that the stack uses assets and that the toolkit stack must be deployed to the environment. What should the CloudOps engineer do to resolve this issue?

- **A.** Run cdk synth to create a template. Deploy it manually in the AWS CloudFormation console.
- **B.** Run cdk bootstrap for that account and Region. Run cdk deploy again.
- **C.** Run cdk diff to see the asset differences. Add the assets to the stack manually.
- **D.** Create an Amazon S3 bucket with the same name as the stack. Run cdk deploy again.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Bootstrapping deploys the CDKToolkit stack, which creates the S3 bucket, ECR repository, and IAM roles that the CDK uses to upload assets and deploy stacks. Each account and Region must be bootstrapped once before you deploy CDK apps that use assets.
- A: The synthesized template still references assets that must be uploaded to the bootstrap resources, so a manual deployment would also fail.
- C: cdk diff only shows changes. It does not create the resources needed for assets.
- D: The CDK expects its own bootstrap resources and roles, not a bucket named after the stack.
</details>

## Question #150

A company manages infrastructure with the AWS CDK. Before each deployment, a reviewer must see exactly which AWS resources and IAM permissions will change compared with the deployed stack. Which CDK command should a CloudOps engineer run to meet this requirement?

- **A.** cdk doctor
- **B.** cdk diff
- **C.** cdk synth
- **D.** cdk bootstrap

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

cdk diff compares the synthesized template with the deployed stack and lists added, changed, and removed resources. It also highlights security-related changes such as IAM policy statements and security group rules.
- A: cdk doctor checks the local CDK setup for problems. It does not show infrastructure changes.
- C: cdk synth generates the CloudFormation template, but it does not compare the template with the deployed stack.
- D: cdk bootstrap prepares an environment for deployments. It does not preview changes.
</details>

## Question #151

A company keeps AWS CloudFormation templates and parameter files in a GitHub repository. Stacks must update automatically whenever changes are merged into the main branch, without a CI/CD pipeline. Which solution will meet these requirements?

- **A.** Enable CloudFormation Git sync for each stack, and link it to the repository and branch.
- **B.** Set up Amazon S3 Event Notifications on a bucket that GitHub copies the templates into after merges.
- **C.** Create an Amazon EventBridge rule for GitHub commits that runs cfn-init on the stack's instances.
- **D.** Configure drift detection for each stack.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Git sync connects a stack to a Git repository through an AWS CodeConnections connection. When a commit changes the template or deployment file on the tracked branch, CloudFormation updates the stack automatically.
- B: GitHub does not copy files to a bucket on its own, and this would still need custom code to update the stacks.
- C: cfn-init configures software on instances. It does not update stacks, and GitHub commits do not arrive as EventBridge events by default.
- D: Drift detection compares resources with their templates. It does not watch a Git repository.
</details>

## Question #152

A company has an Auto Scaling group that fails to launch instances during scale-out. The activity history shows that the subnets do not have enough free IP addresses. The group uses one /28 subnet in each of two Availability Zones. What should a CloudOps engineer do to resolve this issue?

- **A.** Add larger subnets to the VPC. Add them to the Auto Scaling group.
- **B.** Configure auto-assign public IPv4 addresses for the existing subnets.
- **C.** Change to a larger instance type that needs fewer IP addresses in total.
- **D.** Release the five IP addresses that AWS reserves in each subnet.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

A /28 subnet has 16 addresses, and AWS reserves 5 addresses in every subnet, so only 11 are usable. Adding larger subnets, after adding a secondary CIDR block to the VPC if needed, gives the group room to launch instances.
- B: Public IPv4 addresses do not replace the private addresses that each instance needs from the subnet.
- C: Every instance still needs at least one private IP address, so larger instances do not fix the shortage, and they cost more.
- D: AWS uses the five reserved addresses for the network address, the VPC router, DNS, future use, and broadcast. They cannot be released.
</details>

## Question #153

A CloudOps engineer's IAM user can create AWS CloudFormation stacks. A stack that launches an Amazon EC2 instance with an instance profile fails with an error that says that the user is not authorized to perform iam:PassRole on the role. What should be done to resolve this issue while following the principle of least privilege?

- **A.** Remove the instance profile from the template.
- **B.** Attach the AdministratorAccess managed policy to the engineer's IAM user.
- **C.** Allow iam:PassRole on that specific role's ARN in the engineer's IAM policy.
- **D.** Add the engineer's IAM user as a principal in the trust policy of the instance profile role.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Passing a role to a service, such as attaching an instance profile to an EC2 instance, requires iam:PassRole on that role. Allowing it only on the specific role ARN, optionally with an iam:PassedToService condition for ec2.amazonaws.com, follows least privilege.
- A: Removing the instance profile breaks the application's access to AWS services.
- B: Administrator access fixes the error but grants far more than is needed.
- D: The trust policy decides who can assume the role. Amazon EC2 assumes it here, and the user needs permission to pass it, not to assume it.
</details>

## Question #154

A company has an AWS CloudFormation stack that creates a new VPC. The stack fails with the error The maximum number of VPCs has been reached. The account already has 5 VPCs in the AWS Region, and all of them are in use. What should a CloudOps engineer do to resolve this issue?

- **A.** Change the VPC's CIDR block to a smaller range to fit within the current quota.
- **B.** Delete the default VPC's subnets to stop the VPC from counting toward the quota.
- **C.** Add a DependsOn attribute to create the VPC after the other resources in the stack.
- **D.** Request a VPC quota increase for the Region through Service Quotas, and retry the stack.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

The default quota is 5 VPCs per Region, and it is adjustable. Requesting an increase through Service Quotas lets the stack create the VPC once the increase is approved.
- A: The quota counts VPCs, not address space, so a smaller CIDR block does not help.
- B: Deleting subnets does not remove the VPC, so it still counts toward the quota.
- C: The order in which resources are created does not change the account's VPC quota.
</details>

## Question #155

A company has an Auto Scaling group that uses a single instance type in one Availability Zone. During a large scaling event, the group fails to launch instances. The activity history shows InsufficientInstanceCapacity errors. Which solution will MOST improve the group's ability to launch instances?

- **A.** Configure the group to use several instance types across multiple Availability Zones.
- **B.** Request a higher quota for On-Demand Instances of that type through Service Quotas.
- **C.** Increase the group's maximum capacity to retry more launches at once.
- **D.** Change the group's health check type from EC2 to ELB to replace failed launches.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

InsufficientInstanceCapacity means that AWS does not have enough capacity of that instance type in that Availability Zone at that moment. Allowing more instance types and more zones gives Auto Scaling other capacity pools to launch from. On-Demand Capacity Reservations can guarantee capacity for planned events.
- B: This error is about AWS capacity in the zone, not the account's quota. A quota error would say that a limit was exceeded.
- C: Raising the maximum does not create capacity, so more launches would fail in the same way.
- D: The health check type affects how running instances are judged. It does not help instances launch.
</details>

## Question #156

A company has an AWS CloudFormation template that creates an Amazon S3 bucket with the BucketName property set to app-logs. The stack fails in the first account where the company deploys it, with an error that the bucket already exists. What should a CloudOps engineer do so that the template can be deployed in any account and AWS Region?

- **A.** Remove the BucketName property.
- **B.** Create the stack with termination protection.
- **C.** Add a DeletionPolicy of Retain to the bucket.
- **D.** Delete any existing bucket called app-logs in the account. Deploy the stack again.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

By default, S3 general purpose buckets use a shared global namespace, where each name must be unique across all AWS accounts and Regions in a partition, so a fixed name such as app-logs is almost certainly taken. If BucketName is left out, CloudFormation generates a unique name that other resources can reference with Ref. A name can also be built from the account ID and Region.
- B: Termination protection prevents the stack from being deleted. It has no effect on bucket names.
- C: A Retain policy affects what happens on deletion. It does not reserve a name.
- D: The existing bucket is probably in another AWS account, so it cannot be deleted from this account.
</details>

## Question #157

A company has a launch template that uses Amazon EBS volumes that are encrypted with a customer managed AWS KMS key. When the Auto Scaling group launches instances, the instances move to the terminated state almost immediately with the reason Client.InternalError: Client error on launch. What is the MOST likely cause of this issue?

- **A.** The Auto Scaling service-linked role does not have permission to use the KMS key.
- **B.** The subnet for the Auto Scaling group does not have a route to an internet gateway.
- **C.** The launch template does not specify an IAM instance profile for the new instances.
- **D.** The KMS key has automatic key rotation enabled, which blocks new EBS volumes.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Auto Scaling launches instances by using its service-linked role, AWSServiceRoleForAutoScaling. If the key policy does not allow that role to use the customer managed key, EBS cannot create the encrypted volumes, and the instances terminate at once with this error. Adding the role to the key policy, or creating a grant, fixes it.
- B: Private subnets without an internet route can still launch instances. Routing does not cause this launch error.
- C: Instances can launch without an instance profile. A missing profile affects the application's AWS access, not the launch.
- D: Key rotation does not block use of the key. Older key material stays available for decryption.
</details>

## Question #158

A company uses AWS Organizations. The company's security team must deploy a standard set of IAM roles and an AWS Config rule to every account in the Workloads OU, including accounts that are added later. Which solution will meet these requirements in the MOST operationally efficient way?

- **A.** Write an AWS Lambda function that runs when an account is created and deploys the stack by assuming a role in it.
- **B.** Create a StackSet with self-managed permissions. Add each new account's ID to the StackSet when it joins.
- **C.** Create a StackSet with service-managed permissions that targets the OU and has automatic deployment enabled.
- **D.** Ask each account owner to deploy the template from a shared Amazon S3 bucket when their account is created.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

With service-managed permissions, StackSets uses Organizations to create the required roles for you. Targeting the OU with automatic deployment enabled deploys stack instances to accounts that join the OU later, and it can remove them from accounts that leave.
- A: Custom code can work, but StackSets provides this behavior natively.
- B: Self-managed permissions require you to create administration and execution roles in every account, and each new account must be added by hand.
- D: Relying on account owners is slow and error prone, and some accounts would be missed.
</details>

## Question #159

A company does not use AWS Organizations. A CloudOps engineer needs to deploy an AWS CloudFormation template to 10 accounts by using a StackSet with self-managed permissions. The stack instances fail with an error that the StackSet could not assume a role in the target accounts. What should the CloudOps engineer do to resolve this issue?

- **A.** Configure trusted access for StackSets in AWS Organizations.
- **B.** Share the template with each target account through AWS RAM, and then retry the stack instances.
- **C.** Create the AWSCloudFormationStackSetExecutionRole in each target account. Trust the administrator account.
- **D.** Add the target account IDs to the template's Parameters section. Run the operation again.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Self-managed StackSets need an administration role in the administrator account (AWSCloudFormationStackSetAdministrationRole) and an execution role in each target account (AWSCloudFormationStackSetExecutionRole) that trusts it. Without the execution role, StackSets cannot assume a role to create the stack.
- A: Trusted access and service-managed permissions require AWS Organizations, which the company does not use.
- B: StackSets does not need the template to be shared. The failure is about assuming a role.
- D: Target accounts are chosen when you create stack instances, not in template parameters, and this does not create the missing roles.
</details>

## Question #160

A company manages most of its AWS infrastructure with Terraform. An Amazon DynamoDB table that holds production data was created manually in the AWS Management Console. The table must now be managed by Terraform without being deleted or re-created. What should a CloudOps engineer do to meet these requirements?

- **A.** Write a resource block for the table. Add the table to the Terraform state by using an import block or the terraform import command.
- **B.** Write a resource block for the table with the same name. Run terraform apply to adopt the existing table by its name.
- **C.** Run terraform apply -refresh-only to add the table to the state. Write a resource block for the table after the run.
- **D.** Back up the table to Amazon S3, and delete it. Write a resource block with the same table name, and run terraform apply to re-create it.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Importing adds an existing resource to the Terraform state, so Terraform manages it from then on without changing it. An import block is reviewed in a plan like any other change, and the terraform import command does the same from the command line. After the import, terraform plan should show no changes when the resource block matches the real table.
- B: Without an import, Terraform plans to create a new table with that name, and the apply fails because the table already exists.
- C: A refresh-only run updates resources that are already in the state. It does not add a resource that Terraform has never managed.
- D: Deleting and re-creating the table causes downtime and puts production data at risk, which the requirement rules out.
</details>

## Question #161

A company's network team owns a central VPC in a networking account. Application teams in other accounts in the same organization must launch Amazon EC2 instances and Amazon RDS databases into subnets of that VPC. The network team must keep control of routing and network ACLs. Which solution will meet these requirements?

- **A.** Create a cross-account IAM role in the networking account for the application teams to assume.
- **B.** Use an AWS CloudFormation StackSet to copy the central VPC into each of the application accounts.
- **C.** Create VPC peering connections between the central VPC and a VPC in each application account.
- **D.** Share the subnets with the application accounts by using AWS Resource Access Manager.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

VPC sharing uses AWS RAM to share subnets with other accounts. Participants launch their own resources into the shared subnets, while the owner account keeps control of the VPC, route tables, network ACLs, and gateways.
- A: Assuming a role in the networking account would create the application resources in that account, which mixes ownership and billing.
- B: Copying the VPC creates separate VPCs in each account, so the network team would not control a single shared network.
- C: Peering connects separate VPCs. The application resources would live in their own VPCs, not in the central VPC's subnets.
</details>

## Question #162

A company has Amazon Route 53 VPC Resolver forwarding rules in a shared services account. The rules send queries for corp.example.com to on-premises DNS servers. Fifty VPCs in other accounts in the organization must use the same rules. Which solution will meet this requirement in the MOST operationally efficient way?

- **A.** Create an outbound endpoint and identical forwarding rules in every account and every VPC.
- **B.** Share the Resolver rules through AWS RAM. Associate them with the VPCs in each account.
- **C.** Change the DHCP options set in each VPC to use the on-premises DNS servers directly.
- **D.** Create a private hosted zone named corp.example.com. Associate it with all 50 VPCs.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Resolver rules can be shared with other accounts through AWS RAM. The other accounts associate the shared rules with their VPCs, and queries are forwarded through the outbound endpoint in the shared services account, so there is only one set of rules and endpoints to maintain.
- A: Duplicating endpoints and rules in every account adds cost and makes changes harder.
- C: Pointing VPCs directly at on-premises DNS servers breaks resolution of AWS private names and makes every query depend on the hybrid link.
- D: A private hosted zone would answer the queries itself in AWS. It would not forward them to the on-premises DNS servers.
</details>

## Question #163

A company's developers must be able to launch a standard, approved environment from an AWS CloudFormation template on their own. The developers must not have IAM permissions to create the underlying resources, such as VPCs and IAM roles, directly. Which solution will meet these requirements?

- **A.** Publish the template as an AWS Service Catalog product with a launch constraint role that has the needed permissions.
- **B.** Share the template in an Amazon S3 bucket. Let the developers deploy it with their own IAM permissions.
- **C.** Give the developers the AdministratorAccess policy, and ask them to deploy only the approved template.
- **D.** Create a StackSet in the management account that deploys the environment into every developer account daily.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

AWS Service Catalog lets administrators publish approved products in portfolios. A launch constraint names an IAM role that Service Catalog uses to provision the product, so developers need permission only to launch the product, not to create each resource.
- B: Deploying with their own permissions requires developers to have rights to create VPCs and IAM roles.
- C: Administrator access breaks the requirement that developers cannot create the resources directly.
- D: Daily deployments into every account do not let developers launch environments on demand, and they create environments that might not be needed.
</details>

## Question #164

A company runs an Amazon ECS service behind an Application Load Balancer. Each new version must run alongside the current version and must be tested before it receives production traffic. The company must be able to roll back quickly. Which deployment approach will meet these requirements?

- **A.** Stop the service, update the task definition, and start the service again during a maintenance window.
- **B.** Increase the service's desired count, and register the new task definition with the same target group.
- **C.** Use an ECS blue/green deployment that tests the new version before it shifts production traffic.
- **D.** Use an ECS rolling update with a minimum healthy percent of 100 and a maximum percent of 200.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

ECS blue/green deployments start the new revision (green) alongside the current one (blue) and can send test traffic to it first. Lifecycle hooks can run validation, production traffic then shifts, and ECS can roll back to blue quickly if CloudWatch alarms fire. ECS supports this natively, and CodeDeploy can also orchestrate it.
- A: Stopping the service causes downtime and gives no way to test before release.
- B: Mixing new tasks into the same target group sends production traffic to them right away, with no validation step or quick rollback.
- D: A rolling update replaces tasks gradually behind the same listener, so there is no separate test traffic path, and rolling back means another rolling deployment.
</details>

## Question #165

A company deploys a new version of an AWS Lambda function that handles payments. The company needs 10% of traffic to go to the new version for 10 minutes and the rest to shift automatically if no errors occur. The release must roll back automatically if an Amazon CloudWatch alarm fires. Which solution will meet these requirements?

- **A.** Publish the new version. Update the alias to send all traffic to it after testing it in the console.
- **B.** Increase the provisioned concurrency of the new version.
- **C.** Use AWS CodeDeploy with the LambdaCanary10Percent10Minutes configuration and alarm-based rollback.
- **D.** Create a second function for the new code. Use Amazon Route 53 weighted records to split the traffic.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

CodeDeploy shifts traffic between versions on a Lambda alias. The canary configuration sends 10% of traffic to the new version for 10 minutes and then shifts the rest, and a CloudWatch alarm on the deployment group triggers an automatic rollback.
- A: Moving all traffic at once is not a canary release, and there is no automatic rollback.
- B: Provisioned concurrency reduces cold starts. It does not split or shift traffic between versions.
- D: Route 53 weighted records apply to DNS names, not to direct Lambda invocations, and this setup has no automatic rollback.
</details>

## Question #166

A company releases a new AMI for a 40-instance Auto Scaling group. The company must replace instances gradually, keep at least 90% of capacity healthy, and pause after the first 25% of instances so that a CloudOps engineer can verify the release. Which solution will meet these requirements?

- **A.** Update the launch template, and wait for the group to replace instances during normal scaling.
- **B.** Start an instance refresh with a minimum healthy percentage of 90 and a checkpoint at 25%.
- **C.** Create a new Auto Scaling group with the new AMI. Delete the old group after it launches.
- **D.** Update the launch template, and terminate 10 instances manually every hour until all are new.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

An instance refresh replaces instances in rolling batches and keeps at least the minimum healthy percentage in service. A checkpoint pauses the refresh after a set percentage of instances is replaced, so the team can verify before it continues. Auto rollback can also be enabled.
- A: Normal scaling might never replace some instances, so the fleet would run mixed versions for a long time.
- C: Deleting the old group after launching a new one does not give a gradual, verified rollout, and it needs traffic switching work.
- D: Manual terminations are slow and error prone, and there is no built-in pause or health threshold.
</details>

## Question #167

A company deployed a faulty container image to an Amazon ECS service. The new tasks continued to fail their health checks, and the deployment continued to start new tasks for hours until a CloudOps engineer noticed. What should the CloudOps engineer configure so that Amazon ECS detects failed deployments and returns to the last working version automatically?

- **A.** Set the service's minimum healthy percent to 0 during deployments.
- **B.** Enable the ECS deployment circuit breaker with the rollback option.
- **C.** Increase the health check grace period of the service to 2 hours.
- **D.** Enable ECS Exec.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

The deployment circuit breaker detects when a rolling deployment cannot reach a steady state, for example when new tasks keep failing health checks. With rollback enabled, ECS returns the service to the last completed deployment automatically.
- A: A minimum healthy percent of 0 lets ECS stop all old tasks during a deployment, which can cause an outage.
- C: A longer grace period makes ECS wait longer before it acts on failed health checks, which makes the problem worse.
- D: ECS Exec helps with debugging inside containers. It does not detect failed deployments or roll back.
</details>

## Question #168

A company uses an AWS CloudFormation stack update to change a web application's configuration. CloudFormation must roll back the update automatically if the application's 5XX error alarm goes into the ALARM state during the update or within 15 minutes after the update. What should a CloudOps engineer configure to meet these requirements?

- **A.** Enable termination protection.
- **B.** Add the alarm as a rollback trigger on the stack with a monitoring time of 15 minutes.
- **C.** Add a CreationPolicy that waits 15 minutes for a signal from the 5XX error alarm on update.
- **D.** Add a stack policy that denies updates whenever the 5XX error alarm is in the ALARM state.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Rollback triggers make CloudFormation monitor CloudWatch alarms during a stack create or update and for a monitoring period afterward of up to 180 minutes. If an alarm goes into ALARM, CloudFormation rolls back the whole operation.
- A: Termination protection blocks stack deletion. It does not roll back failed updates.
- C: A CreationPolicy waits for signals from instances during creation. CloudWatch alarms do not send these signals.
- D: Stack policies are static rules about which resources can be updated. They do not react to alarm states.
</details>

## Question #169

A company uses an AWS CloudFormation stack to manage a VPC and its subnets. Several application stacks in the same account and AWS Region must use the subnet IDs. Engineers currently copy the IDs into parameter files, and the copies often go out of date. Which solution will resolve this issue with the LEAST operational overhead?

- **A.** Use the Mappings section in each application template to hardcode the subnet IDs for each AWS Region and account.
- **B.** Add the VPC and the subnets to every application template. Create a separate network for each application stack.
- **C.** Store the subnet IDs in an Amazon S3 object. Update the application stacks to read the object during each deployment.
- **D.** Export the subnet IDs in the Outputs section of the networking stack. Use Fn::ImportValue in the application stacks.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

A cross-stack reference shares values between stacks in the same account and Region. The networking stack exports a value from its Outputs section, and other stacks read it with Fn::ImportValue, so there are no copies to keep up to date.
- A: Mappings are still hardcoded copies, so they go out of date in the same way as the parameter files.
- B: This creates many separate networks instead of sharing one, which does not meet the requirement to use the existing subnets.
- C: CloudFormation cannot read values from an S3 object without custom code, and someone must still keep the object up to date.
</details>

## Question #170

A company manages most of its infrastructure with AWS CloudFormation. An Amazon S3 bucket was created manually in the AWS Management Console. The bucket must now be managed by an existing stack without being deleted or re-created. What should a CloudOps engineer do to meet these requirements?

- **A.** Add the bucket to the stack's template with a DeletionPolicy attribute. Import the bucket by using a change set of type IMPORT.
- **B.** Add the bucket to the stack's template with the same BucketName. Update the stack so that CloudFormation adopts the bucket.
- **C.** Empty and delete the bucket. Add a new bucket with the same name to the stack's template, and update the stack.
- **D.** Run drift detection on the stack. Accept the bucket that drift detection finds as a new resource in the stack.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

A resource import brings an existing resource under stack management. The template must describe the resource and include a DeletionPolicy attribute, and you provide the resource's identifier, which is the bucket name here. A change set of type IMPORT then adds the bucket to the stack without changing it.
- B: Without an import, CloudFormation tries to create a new bucket with that name, and the update fails because the bucket already exists. CloudFormation can import named resources automatically during an update, but only if you request it in the change set and the resource has a suitable DeletionPolicy.
- C: Deleting the bucket destroys its data, and the requirement is to keep the bucket.
- D: Drift detection compares resources that are already in the stack with the template. It does not find or adopt resources outside the stack.
</details>

## Question #171

A company's developers deploy their own AWS CloudFormation templates. The developers must be able to create and update stacks, but they must not have direct IAM permissions to create the underlying resources. The company must follow the principle of least privilege. Which solution will meet these requirements?

- **A.** Attach the AdministratorAccess policy to the developers' IAM roles. Add a permissions boundary that denies all resource creation.
- **B.** Add a stack policy to each stack that allows updates. Remove the developers' IAM permissions for CloudFormation actions.
- **C.** Create an IAM user with the needed permissions. Share the user's access keys with the developers for each deployment.
- **D.** Create an IAM service role for CloudFormation with the needed permissions. Allow the developers to pass the role when they create stacks.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

A CloudFormation service role lets CloudFormation make the calls to create, update, and delete resources, so the developers do not need those permissions themselves. Developers need CloudFormation permissions and iam:PassRole for that one role.
- A: A boundary that denies resource creation would also block the stack operations, because CloudFormation would use the developers' permissions.
- B: A stack policy protects stack resources from updates. It does not grant permissions, and the developers would no longer be able to use CloudFormation.
- C: Shared long-term access keys cannot be traced to one person and are against IAM best practices.
</details>

## Question #172

A company has thousands of Amazon EC2 instances in 30 accounts and 4 AWS Regions in AWS Organizations. The company must scan instances for missing patches daily and install approved security patches every Sunday, managed from one central configuration. Which solution will meet these requirements with the LEAST operational overhead?

- **A.** Add a cron job to each instance's user data that runs the operating system package update command.
- **B.** Create a maintenance window and a patch baseline in each account and Region. Register the instances as targets.
- **C.** Create a patch policy in Quick Setup for Patch Manager that targets the organization and its Regions.
- **D.** Build a new AMI each Sunday with the latest patches, and replace every instance in the organization.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Patch policies, created through Quick Setup, configure Patch Manager scan and install schedules and patch baselines across an organization's accounts and Regions from one place.
- A: Cron jobs on each instance are hard to manage, give no compliance reporting, and do not use approved baselines.
- B: This works, but it must be built and maintained in 120 account and Region combinations.
- D: Replacing thousands of instances every week is disruptive and not feasible for every workload.
</details>

## Question #173

A company uses AWS Systems Manager Patch Manager. Security updates must be installed on production Red Hat Enterprise Linux (RHEL) instances only after the updates have been available for 7 days, so that problems can be found in testing first. Patches must then be approved automatically. How should a CloudOps engineer configure Patch Manager to meet these requirements?

- **A.** Configure Amazon Inspector, and patch only CVEs that Amazon Inspector has reported for at least 7 days.
- **B.** Create a patch group that excludes patches from the last 7 days by listing each one as rejected.
- **C.** Create a custom patch baseline with a rule that auto-approves security patches 7 days after release.
- **D.** Create a custom patch baseline that approves patches with no delay. Schedule the patch installation to run every 7 days.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Patch baseline approval rules can auto-approve patches by classification and severity a set number of days after they are released. A 7-day delay for security patches gives time for testing before production installs them.
- A: Inspector finds vulnerabilities but does not control patch approval timing, and this would still need a patching process.
- B: Rejecting each new patch by hand is constant manual work and easy to get wrong.
- D: Running the installation every 7 days does not delay approval. A patch released the day before could still be installed.
</details>

## Question #174

A company's policy requires a specific security agent to be installed and running on every Amazon EC2 instance. Engineers sometimes stop the agent while troubleshooting and forget to start it again. Which solution will keep the agent in the required state automatically?

- **A.** Run a Run Command document once to install the agent on all of the instances in the fleet.
- **B.** Add the agent installation to the AMI.
- **C.** Create an AWS Config rule that reports instances where the agent is not running.
- **D.** Create a State Manager association that installs and starts the agent on a schedule.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

A State Manager association applies a document to targets on a schedule, such as every 30 minutes, and reports compliance. If someone stops the agent, the next run installs or starts it again.
- A: A one-time command installs the agent once but does not fix it when someone stops it later.
- B: Baking the agent into the AMI covers new instances, but it does not restart the agent on running instances.
- C: Config can report the problem, but reporting alone does not keep the agent running.
</details>

## Question #175

A CloudOps engineer launches Amazon EC2 instances in a private subnet that has no NAT gateway or other internet access. The instances use an AMI with SSM Agent preinstalled, but the instances do not appear as managed nodes in AWS Systems Manager Fleet Manager. Which combination of steps will resolve this issue? (Select TWO.)

- **A.** Assign an Elastic IP address to each instance to allow Systems Manager to reach it.
- **B.** Create interface VPC endpoints for the Systems Manager services, such as ssm and ssmmessages.
- **C.** Open inbound port 22 on the instance security group from the Systems Manager service.
- **D.** Attach an instance profile that includes the AmazonSSMManagedInstanceCore policy.
- **E.** Install the Amazon CloudWatch agent to report each instance's status to Fleet Manager.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B, D

- A: Elastic IP addresses do not help in a subnet with no route to an internet gateway, and Systems Manager does not need inbound access.
- B (correct): SSM Agent connects outbound to Systems Manager endpoints over HTTPS. Without internet access, interface endpoints for ssm and ssmmessages (and ec2messages for older agent versions) give the agent a private path. The endpoint security group must allow HTTPS from the instances.
- C: Systems Manager does not connect inbound to instances, and it does not use SSH. The agent makes outbound connections.
- D (correct): SSM Agent needs AWS credentials with Systems Manager permissions, which the AmazonSSMManagedInstanceCore managed policy provides through an instance profile. Default Host Management Configuration is another way to provide them.
- E: The CloudWatch agent publishes metrics and logs. Managed node registration depends on SSM Agent, credentials, and network access.
</details>

## Question #176

A company runs Terraform from a GitHub Actions workflow to deploy resources to AWS. The workflow uses the access keys of an IAM user, which are stored as repository secrets. The company's security team must remove all long-lived credentials from the workflow. What should a CloudOps engineer do to meet this requirement?

- **A.** Create a separate IAM user for each workflow. Grant each IAM user only the permissions that its workflow needs.
- **B.** Store the IAM user's access keys in AWS Secrets Manager. Have the workflow read the keys from the secret at the start of each run.
- **C.** Create an IAM OIDC identity provider for GitHub. Allow the workflow to assume an IAM role that provides temporary credentials.
- **D.** Rotate the IAM user's access keys every 30 days. Update the repository secrets after each rotation of the keys.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

With an OIDC identity provider for GitHub, the workflow gets a short-lived token and exchanges it for temporary credentials by assuming an IAM role. A condition on the token.actions.githubusercontent.com:sub key in the role's trust policy limits which repositories and branches can assume the role, and no long-lived keys are stored.
- A: Separate users improve least privilege, but each user still has long-lived access keys stored in GitHub.
- B: The workflow would still need credentials to read from Secrets Manager, and the access keys would still be long-lived.
- D: Rotation shortens how long each key is valid, but the keys are still long-lived credentials that are stored in GitHub.
</details>

## Question #177

A company needs to patch and run commands on 300 on-premises Linux servers by using the same AWS Systems Manager tools that it uses for its Amazon EC2 instances. What should a CloudOps engineer do to meet this requirement?

- **A.** Install the Amazon CloudWatch agent on each server. Send Run Command documents through CloudWatch.
- **B.** Attach an EC2 instance profile to each on-premises server to give SSM Agent role credentials.
- **C.** Create a hybrid activation. Install SSM Agent on each server with the activation code and ID.
- **D.** Open inbound port 443 on each server to allow Systems Manager to push commands to the servers.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

A hybrid activation creates an activation code and ID that are tied to an IAM service role. Installing SSM Agent with them registers each server as a managed node, so Run Command, Patch Manager, and the other tools work the same way as they do on EC2.
- A: The CloudWatch agent collects metrics and logs. It does not run Systems Manager commands.
- B: Instance profiles exist only for EC2 instances. On-premises servers get credentials through a hybrid activation.
- D: SSM Agent makes outbound HTTPS connections to Systems Manager. Systems Manager does not push commands through inbound ports.
</details>

## Question #178

A CloudOps engineer needs to run a shell script once on 500 Linux Amazon EC2 instances that are tagged Role=Web to change a local log configuration. The output of every run must be kept for later review, and SSH access is not allowed. Which solution will meet these requirements with the LEAST operational overhead?

- **A.** Add the script to each instance's user data, and reboot the instances.
- **B.** Use EC2 Instance Connect to open a session to each instance, and save the output in a document.
- **C.** Use Run Command with AWS-RunShellScript. Target the Role=Web tag. Send output to an Amazon S3 bucket.
- **D.** Create an EC2 Image Builder pipeline that adds the script to a new AMI. Replace all of the instances.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Run Command runs a document on many managed nodes at once, selected by tag, with rate controls and no SSH. Command output can be written to Amazon S3 or CloudWatch Logs for review.
- A: User data runs only on first boot by default, so a reboot does not run it again, and the output is not kept centrally.
- B: Instance Connect uses SSH, which is not allowed, and connecting to 500 instances by hand is slow.
- D: Building a new AMI and replacing instances is far more work than running one script once.
</details>

## Question #179

A company's security team needs a report of which software packages and versions are installed on every Amazon EC2 instance across 20 accounts. The report must be queryable with SQL and must stay up to date automatically. Which solution will meet these requirements?

- **A.** Enable AWS Systems Manager Inventory. Use a resource data sync to an Amazon S3 bucket that Amazon Athena can query.
- **B.** Configure AWS CloudTrail data events for Amazon EC2, and search the trail for package install API calls.
- **C.** Enable AWS Config recording for EC2 instances, and download each configuration item as a CSV file.
- **D.** Run a script on each instance every day that emails its package list to the security team.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Inventory collects metadata such as installed applications and versions from managed nodes. A resource data sync gathers inventory from many accounts and Regions into one S3 bucket, where Amazon Athena can query it with SQL.
- B: Installing a package inside an operating system is not an AWS API call, so CloudTrail does not record it.
- C: Downloading configuration items by hand does not give an automatic, SQL-queryable report across accounts, and software data comes from Systems Manager anyway.
- D: Daily emails from each instance are hard to combine and query, and the script must be maintained.
</details>

## Question #180

A company has an application with 80 configuration values for each of three environments: dev, test, and prod. Developers store the values in AWS Systems Manager Parameter Store as one long flat list of parameter names, and loading the right set for an environment is error prone. Some of the values are secrets. How should a CloudOps engineer organize the parameters?

- **A.** Store all values for each environment in one String parameter as a large JSON document.
- **B.** Use a path hierarchy such as /app/prod/db-url. Use SecureString for the secret values.
- **C.** Store each value as a separate secret in AWS Secrets Manager with the environment in a tag.
- **D.** Put all values in environment variables in the AMI.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Hierarchical names group parameters by application and environment, and the GetParametersByPath operation retrieves the parameters under /app/prod/, in pages of up to 10. IAM policies can grant access by path, and SecureString encrypts the secret values with AWS KMS.
- A: One large document is hard to update safely and can exceed the 4 KB size limit of standard parameters. The secrets would also be stored as plain text.
- C: Secrets Manager suits secrets that need rotation, but storing 240 ordinary configuration values there costs more and is not needed.
- D: Values in an AMI are hard to change, are visible to anyone on the instance, and need a new AMI for each change.
</details>

## Question #181

A company has users who upload images and PDF files to the uploads/ prefix of an Amazon S3 bucket. An AWS Lambda function must create a thumbnail for every .jpg file within seconds of upload. Other files must not invoke the function. Which solution will meet these requirements in the MOST operationally efficient way?

- **A.** Configure AWS CloudTrail data events. Invoke the function from a metric filter on PutObject calls.
- **B.** Enable S3 Inventory each day. Invoke the function for each .jpg file listed in the report.
- **C.** Add an S3 event notification for object creation with prefix uploads/ and suffix .jpg that invokes the function.
- **D.** Schedule the function every minute to list the bucket. Create thumbnails for any new .jpg files.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

S3 Event Notifications can invoke a Lambda function directly when objects are created, with prefix and suffix filters so that only .jpg files under uploads/ trigger it. Events usually arrive within seconds.
- A: Metric filters create metrics and cannot pass object details to a function, so this is slow and indirect.
- B: S3 Inventory reports are produced daily or weekly, which is far too slow.
- D: Polling the bucket every minute is slower, costs more as the bucket grows, and must track which files were already processed.
</details>

## Question #182

A company has an Amazon S3 bucket. When objects are created in the bucket, three teams must each process them: one with an AWS Lambda function, one with an AWS Step Functions workflow, and one through an Amazon SQS queue. The third team needs only objects larger than 1 GB. Which combination of steps will meet these requirements with the LEAST operational overhead? (Select TWO.)

- **A.** Create Amazon EventBridge rules for each team, with a size filter in the pattern for the team that needs it.
- **B.** Create three S3 Event Notifications with the same event type and prefix, one for each target.
- **C.** Write a Lambda function that receives each S3 event and forwards it to the other two targets.
- **D.** Configure S3 Replication to three buckets, one for each team. Configure events on each copy.
- **E.** Configure Amazon EventBridge notifications for the bucket.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, E

- A (correct): EventBridge rules can match fields in the event, such as the object size with a numeric filter, and each rule can send to targets such as Lambda, Step Functions, and SQS. Each team gets its own routing without code.
- B: S3 Event Notifications cannot have overlapping configurations for the same event type and prefix, and they cannot filter by object size.
- C: A forwarding function is custom code to maintain and a single point of failure.
- D: Replicating every object three times adds storage cost and delay just to send events to three teams.
- E (correct): When EventBridge notifications are enabled, Amazon S3 sends the bucket's events to the default event bus, where many rules can use them.
</details>

## Question #183

A company has an AWS Lambda function that is invoked by Amazon S3 object creation events on a bucket. The function resizes each image and writes the result back to the same bucket. After deployment, invocations and costs grow out of control. What should a CloudOps engineer do to resolve the root cause of this issue?

- **A.** Write the resized images to a different bucket, or use a prefix filter that excludes the output prefix.
- **B.** Increase the function's reserved concurrency to keep up with the number of events.
- **C.** Add a dead-letter queue to the function to move the extra invocations into the queue.
- **D.** Enable S3 Versioning to send only one event notification for each object key that is written.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Each resized image written to the same bucket creates a new event, which invokes the function again in a loop. Writing output to a separate bucket, or triggering only on an input prefix that the output never uses, breaks the loop. Lambda recursive loop detection can stop some loops, but the design still needs fixing.
- B: More concurrency lets the loop grow even faster and raises costs.
- C: A dead-letter queue holds failed asynchronous invocations. These invocations succeed, so the loop continues.
- D: Versioning does not reduce events. Every write still creates a new event.
</details>

## Question #184

A company has an AWS Lambda function that processes messages from an Amazon SQS standard queue. The function's timeout is 5 minutes, and the queue's visibility timeout is 30 seconds. Some messages are processed several times, and a few malformed messages fail repeatedly. Which combination of steps will resolve these issues? (Select TWO.)

- **A.** Increase the queue's message retention period from 4 days to 14 days.
- **B.** Enable long polling for the queue by setting a receive wait time of 20 seconds.
- **C.** Change the function's timeout to 30 seconds to match the visibility timeout.
- **D.** Add a dead-letter queue with a redrive policy that sets a maxReceiveCount.
- **E.** Set the queue's visibility timeout to at least six times the function's timeout.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D, E

- A: Longer retention keeps failing messages around even longer.
- B: Long polling reduces empty receives and cost. It does not stop duplicates or failing messages.
- C: A shorter function timeout could cut off valid processing that needs more than 30 seconds.
- D (correct): A redrive policy moves a message to a dead-letter queue after it has been received maxReceiveCount times without being deleted. Malformed messages stop retrying and can be examined separately.
- E (correct): If the visibility timeout is shorter than the processing time, messages become visible again while the function is still working on them, so they are processed again. AWS recommends a visibility timeout of at least six times the function timeout for Lambda event source mappings.
</details>

## Question #185

A company has a monthly database maintenance process with five steps: take a snapshot, run an AWS Lambda function to verify the snapshot, wait for a DBA to approve, apply a parameter change, and send a report. Each step must retry on failure, and the process must wait up to 24 hours for the approval. Which solution will orchestrate this process with the LEAST custom code?

- **A.** Run a cron job on an Amazon EC2 instance that calls each step in order and polls a file for the approval.
- **B.** Chain five Lambda functions that call each other directly, and sleep inside the approval function.
- **C.** Build an AWS Step Functions state machine with retries and a callback task that waits for an approval token.
- **D.** Create five Amazon EventBridge rules that each start the next step when the previous one writes a log.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Step Functions coordinates multi-step workflows with built-in retries and error handling. A task that uses the waitForTaskToken pattern pauses until an approver returns the token, and standard workflows can run for up to a year, so a 24-hour wait is fine.
- A: A server-based script must be patched and monitored, and it needs its own retry logic.
- B: A standard Lambda invocation can run for at most 30 minutes, so a function cannot sleep for 24 hours, and chained calls make retries hard to manage.
- D: Chaining rules through log messages is fragile and hard to follow, and it gives no clear way to wait for approval.
</details>

## Question #186

A company uses AWS Ops Agent (formerly AWS DevOps Agent) to investigate incidents. When an investigation completes, the company must create a ticket in its internal ticketing system through an HTTP API and must post a summary to a chat channel automatically. Which solution will meet these requirements with the LEAST operational overhead?

- **A.** Create an Amazon EventBridge rule for Ops Agent investigation events that targets an API destination and the chat function.
- **B.** Create an Amazon CloudWatch alarm on an Ops Agent metric that opens a ticket whenever an investigation ends.
- **C.** Poll the Ops Agent API every 5 minutes from an Amazon EC2 instance, and create tickets for any new results.
- **D.** Have an engineer copy each finished investigation from the Ops Agent web app into the ticketing system.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

AWS Ops Agent publishes investigation events to Amazon EventBridge for custom automation. A rule that matches completed investigations can call the ticketing system through an API destination and invoke the function that posts to chat, with no polling.
- B: An alarm watches metric values. It cannot carry investigation details to create a ticket.
- C: Polling from a server is custom code and infrastructure to maintain, and EventBridge already delivers the events.
- D: Manual copying is slow and depends on someone remembering to do it.
</details>

## Question #187

A CloudOps engineer uses the Kiro agent to write and edit AWS CloudFormation templates. Kiro must run cfn-lint and fix simple problems automatically every time the agent saves a template file, without being asked each time. Which Kiro feature should the CloudOps engineer configure?

- **A.** A spec that describes how the templates should be linted
- **B.** A steering file that lists all of the cfn-lint rules for the project
- **C.** An MCP server that stores the most recent lint results
- **D.** An agent hook that is triggered when a template file is saved

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Agent hooks run a shell command or an agent prompt automatically when an event happens, such as the agent saving a file that matches a pattern. A hook on template saves can run cfn-lint and fix simple findings without a manual prompt. File hooks respond to changes that the agent makes, not to manual edits in the editor.
- A: Specs plan the requirements, design, and tasks for a feature. They do not react to file events.
- B: Steering files give Kiro persistent guidance, but they do not run anything when a file is saved.
- C: MCP servers connect Kiro to external tools and data. Storing results does not run the linter on each save.
</details>

## Question #188

A company's finance team needs every new Amazon EC2 instance to be tagged with the IAM identity of the person who launched it, within minutes of launch, whether the person used the console, the AWS CLI, or an SDK. AWS CloudTrail is enabled in the account. Which combination of steps will meet this requirement? (Select TWO.)

- **A.** Require every user to add an Owner tag in the console launch wizard before launching an instance.
- **B.** Run an AWS Config rule once a day that tags instances with the name of the account's root user.
- **C.** Add a user data script to the launch template that tags each instance with its instance profile.
- **D.** Target an AWS Lambda function that reads userIdentity from the event and tags the new instances.
- **E.** Create an Amazon EventBridge rule that matches the RunInstances event from AWS API Call via CloudTrail.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D, E

- A: Relying on users is not reliable, and it does not cover launches from the CLI, SDKs, or automation.
- B: The root user is not the person who launched the instance, and a daily rule does not tag within minutes.
- C: The instance profile identifies the instance's role, not the person who launched it, and not every launch uses this template.
- D (correct): The event's userIdentity field shows who made the call, and responseElements lists the new instance IDs. A Lambda function can call CreateTags with that identity.
- E (correct): EventBridge receives CloudTrail management events as AWS API Call via CloudTrail events. A rule on ec2:RunInstances matches every launch, whether it comes from the console, the CLI, an SDK, or infrastructure as code.
</details>

## Question #189

A company runs version 1 of an application in an Auto Scaling group behind an Application Load Balancer. Version 2 is deployed to a second Auto Scaling group with its own target group. The company must shift 10%, then 50%, then 100% of traffic to version 2 and must be able to switch back instantly if needed, without DNS changes. Which solution will meet these requirements?

- **A.** Register the version 2 instances in the version 1 target group. Remove old instances gradually.
- **B.** Use weighted target groups in the ALB listener rule. Change the weights at each step.
- **C.** Run an instance refresh on the version 1 group with checkpoints at 10% and 50% of the instances.
- **D.** Create an Amazon Route 53 weighted record for each group. Change the record weights at each step.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

An ALB listener rule can forward to several target groups with weights. Changing the weights moves traffic between versions within seconds, with no DNS caching delays, and setting the old group back to 100% rolls back instantly.
- A: Mixing both versions in one target group gives no control over the share of traffic and no instant rollback.
- C: An instance refresh replaces instances in one group. Rolling back means another refresh, which is not instant.
- D: Weighted DNS records can split traffic, but the scenario rules out DNS changes, and clients that cache DNS make shifts and rollbacks slow.
</details>

## Question #190

A CloudOps engineer deletes an AWS CloudFormation stack for a retired application. The deletion fails with DELETE_FAILED because the stack's Amazon S3 bucket is not empty. The data in the bucket is no longer needed. What should the CloudOps engineer do to resolve this issue?

- **A.** Empty the bucket, and then delete the stack again.
- **B.** Enable termination protection on the stack. Delete the stack again.
- **C.** Run drift detection, and then execute a change set.
- **D.** Add a DeletionPolicy of Delete to the bucket only.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

CloudFormation cannot delete an S3 bucket that still contains objects. After the objects, and all object versions if versioning is on, are deleted, the stack deletion can finish. If the data were still needed, the bucket could be retained when the stack is deleted.
- B: Termination protection prevents a stack from being deleted, which is the opposite of what is needed.
- C: Drift detection and change sets do not remove objects from the bucket.
- D: Delete is already the default policy, and it still cannot delete a bucket that has objects in it.
</details>

## Question #191

A company uses AWS CodeDeploy in-place deployments to release new versions of an application to 10 Amazon EC2 instances. At least 9 instances must stay in service at all times during a deployment. Which deployment configuration should a CloudOps engineer choose to meet this requirement?

- **A.** CodeDeployDefault.HalfAtATime
- **B.** CodeDeployDefault.AllAtOnce
- **C.** A custom configuration with 50% minimum healthy hosts
- **D.** CodeDeployDefault.OneAtATime

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

OneAtATime deploys to one instance at a time, so 9 of the 10 instances stay in service throughout the deployment.
- A: HalfAtATime deploys to up to half of the instances at once, which leaves only 5 in service.
- B: AllAtOnce deploys to every instance at the same time, which can take the whole application out of service.
- C: A 50% minimum healthy hosts setting allows 5 instances to be out of service at once.
</details>

## Question #192

A company must patch its production Amazon EC2 Linux instances only on Saturdays between 02:00 and 05:00. New patching tasks must not start during the last hour of that period. All instances are managed by AWS Systems Manager. Which solution will meet these requirements with the LEAST operational overhead?

- **A.** Create an AWS Config rule that checks for missing patches. Add an automatic remediation action that installs patches as soon as an instance is noncompliant.
- **B.** Create a cron job on each instance that runs the package manager's update command at 02:00 on Saturdays. Send the output of each run to Amazon S3.
- **C.** Create a Systems Manager maintenance window with a 3-hour duration and a 1-hour cutoff. Register the instances as targets and AWS-RunPatchBaseline as a task.
- **D.** Create an Amazon EventBridge rule that runs at 02:00 on Saturdays. Invoke an AWS Lambda function that connects to each instance over SSH to install patches.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

A maintenance window defines a schedule, a duration, and a cutoff, which is the number of hours before the end of the window when Systems Manager stops starting new tasks. AWS-RunPatchBaseline is the Patch Manager document that scans for and installs patches.
- A: Remediation runs when the rule finds noncompliance, which can be at any time, not only during the allowed period.
- B: Cron jobs must be set up and maintained on every instance, and they do not stop new work before the end of the period.
- D: This needs custom code and inbound SSH access, which Systems Manager makes unnecessary.
</details>

## Question #193

A company has a script that refreshes currency exchange rates from a partner API and writes them to an Amazon DynamoDB table every 15 minutes. The script runs as a cron job on a dedicated t3.micro Amazon EC2 instance that must be patched and sometimes stops. The script finishes in under 1 minute. Which solution will run the script with the LEAST operational overhead?

- **A.** Configure DynamoDB Streams. Run the script whenever an item in the table is written or changed.
- **B.** Move the script to an AWS Lambda function. Invoke it every 15 minutes with Amazon EventBridge Scheduler.
- **C.** Move the cron job to a larger instance. Add an Auto Scaling group to keep one instance running.
- **D.** Move the script into an Amazon ECS service that runs one task all the time and sleeps 15 minutes in a loop.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Lambda runs short tasks with no servers to patch, and EventBridge Scheduler invokes it at a fixed rate with retries. A task that finishes in under 1 minute fits well within the 15-minute Lambda limit.
- A: Streams trigger on table changes, not on a schedule, so the rates would not be refreshed every 15 minutes.
- C: This keeps a server to patch and adds cost, which is the overhead the team wants to remove.
- D: A task that runs all the time and sleeps wastes resources and still needs its own scheduling logic.
</details>

## Question #194

A company manages its production infrastructure with AWS CloudFormation. The company requires a review of the exact resource changes before any stack update is applied. The company also must identify each day any manual changes that were made outside CloudFormation. Which combination of steps will meet these requirements? (Select TWO.)

- **A.** Enable termination protection on each stack. Review the stack events after each update.
- **B.** Apply a stack policy that denies all updates. Remove the policy during each planned update.
- **C.** Create a change set for each update. Review the change set before executing it.
- **D.** Deploy the cloudformation-stack-drift-detection-check AWS Config managed rule.
- **E.** Enable AWS CloudTrail Insights on the account's trail to detect manual resource changes.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C, D

- A: Termination protection stops a stack from being deleted. Stack events show what already happened, not what will change.
- B: A stack policy can block updates to resources, but it does not show which changes an update will make.
- C (correct): A change set shows how a stack update will change each resource, including replacements, before anything changes. You execute the change set only after the review.
- D (correct): This managed rule runs drift detection on the stacks and marks a stack as noncompliant when its resources differ from the template. It runs on a periodic schedule, so manual changes are found each day.
- E: CloudTrail Insights detects unusual rates of API calls. It does not compare resources with a template.
</details>

## Question #195

A company uses Amazon S3 events to invoke an AWS Lambda function asynchronously. When the function continues to fail after its retries, the event is lost. Failed events must be sent to an Amazon SQS queue along with error details, and successful results must be sent to an Amazon EventBridge event bus. Which solution will meet these requirements?

- **A.** Add a try and catch block to the function code that writes every event to both targets before returning.
- **B.** Enable S3 Versioning to replay failed events from the previous versions of the objects.
- **C.** Set the function's reserved concurrency to 1 to process events one at a time without failures.
- **D.** Configure Lambda destinations: on failure to the SQS queue, and on success to the event bus.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

For asynchronous invocations, Lambda destinations send a record of each invocation to a target based on the result. The on-failure record includes the original event and error details, and on-success records can go to an EventBridge event bus, with no code changes.
- A: Code inside the function cannot capture failures such as timeouts that stop the function, and it adds logic to maintain.
- B: Object versions are not events, and versioning does not keep a record of failed invocations.
- C: Lower concurrency does not prevent failures, and it slows processing.
</details>

## Question #196

A company requires IAM users to sign in with MFA before they can do anything other than manage their own MFA device. Some users sign in without MFA and can still stop Amazon EC2 instances. Which IAM policy approach will enforce this requirement?

- **A.** Attach a policy that denies all but MFA self-management actions when aws:MultiFactorAuthPresent is false.
- **B.** Enable an account password policy that requires users to change their passwords every 30 days.
- **C.** Attach a policy that allows all actions only when the aws:SecureTransport condition key is set to true.
- **D.** Attach a policy that denies all actions whenever the aws:RequestedRegion condition key does not equal us-east-1.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

A Deny statement with a condition such as BoolIfExists aws:MultiFactorAuthPresent false blocks every action except the ones a user needs to set up MFA. After the user signs in with MFA, the condition no longer matches, and the user's other permissions apply.
- B: A password policy controls password strength and rotation. It does not require MFA.
- C: aws:SecureTransport checks whether a request used TLS. It has nothing to do with MFA.
- D: aws:RequestedRegion restricts Regions. It does not check whether the user signed in with MFA.
</details>

## Question #197

A company has an application on an Amazon EC2 instance that reads objects from an Amazon S3 bucket. The developers stored an IAM user's access keys in the application's configuration file. A security review flags this as a risk. Which solution will remove this risk in the MOST secure manner?

- **A.** Rotate the access keys every 90 days. Store the new keys in the same configuration file.
- **B.** Attach an IAM role with read access to the bucket through an instance profile. Delete the keys.
- **C.** Encrypt the configuration file with AWS KMS.
- **D.** Move the access keys into environment variables on the instance. Remove them from the file.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

An instance profile gives the application temporary credentials that rotate automatically through the instance metadata service. The SDK picks them up with no keys in files, and the long-lived keys can be deleted.
- A: Rotation limits how long a key is exposed, but the keys are still long-lived and stored on the instance.
- C: The application still has to decrypt and use long-lived keys, so the keys can still leak and never expire.
- D: Environment variables still hold long-lived keys that can leak through logs or process listings.
</details>

## Question #198

A company's third-party monitoring vendor needs read-only access to the company's AWS account. The vendor serves many customers and calls the company's account from the vendor's own AWS account. How should a CloudOps engineer grant access in the MOST secure manner?

- **A.** Create an IAM role that trusts the vendor's account. Require a unique external ID in the trust policy.
- **B.** Add the vendor's account to the company's Amazon S3 bucket policies. Allow all read actions on all buckets.
- **C.** Create an IAM user for the vendor with read-only permissions. Send the access keys by email.
- **D.** Share the company account's root credentials with the vendor.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

A cross-account role lets the vendor use temporary credentials from its own account. Requiring a unique external ID in the trust policy (the sts:ExternalId condition) protects against the confused deputy problem, where another of the vendor's customers could trick the vendor into accessing your account.
- B: Bucket policies cover only Amazon S3, and monitoring needs read access across many services.
- C: Long-lived access keys sent by email can leak and must be rotated by hand, and they are not needed for cross-account access.
- D: Root credentials must never be shared. They have unrestricted access to the account.
</details>

## Question #199

A company has 25 AWS accounts in AWS Organizations and 2,000 employees in Microsoft Entra ID. Employees must sign in with their corporate credentials and get access to accounts based on their Entra ID groups. The company must stop using IAM users. Which solution will meet these requirements in the MOST operationally efficient way?

- **A.** Create a SAML identity provider and roles in each of the 25 accounts, and map groups in each one.
- **B.** Connect IAM Identity Center to Entra ID with SAML and SCIM, and assign permission sets to groups.
- **C.** Create one IAM user per team in the management account. Share the passwords with each team.
- **D.** Create an IAM user in every account for each employee, and sync their passwords from Entra ID every night.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

IAM Identity Center provides single sign-on to all accounts in the organization. SAML federates sign-in with Entra ID, SCIM provisions users and groups automatically, and permission sets that are assigned to groups create the roles in each account.
- A: Per-account SAML federation works, but it must be built and maintained in 25 accounts, which is more overhead.
- C: Shared credentials break accountability and least privilege.
- D: This keeps thousands of IAM users with long-lived credentials, which the company wants to stop.
</details>

## Question #200

A company stores sensitive data in an Amazon S3 bucket. The bucket must be accessible only through a specific gateway VPC endpoint in the company's VPC, even by users who have IAM permissions to the bucket. Which solution will meet this requirement?

- **A.** Attach a security group to the bucket that allows inbound HTTPS only from the gateway VPC endpoint.
- **B.** Add a route in the VPC route table that sends all traffic for the bucket to a NAT gateway.
- **C.** Add a bucket policy that denies all S3 actions when aws:SourceVpce does not equal the endpoint ID.
- **D.** Add a bucket policy that allows access only when aws:SourceIp matches the VPC's CIDR block.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

A Deny statement with a StringNotEquals condition on aws:SourceVpce blocks every request that does not arrive through that endpoint. An explicit deny overrides any allow, so even users with IAM permissions cannot reach the bucket from anywhere else.
- A: S3 buckets do not have security groups.
- B: A NAT gateway sends traffic to the public S3 endpoint, which does not limit access to the VPC endpoint.
- D: aws:SourceIp does not contain private VPC addresses for requests that arrive through a VPC endpoint, so this condition would not work as intended.
</details>

## Question #201

A company must keep all workloads in eu-central-1 and eu-west-1 for data residency. Users in member accounts must not be able to create resources in other AWS Regions, but global services such as IAM and Amazon Route 53 must continue to work. Which solution will meet these requirements?

- **A.** Configure AWS Config in all other Regions with a rule that deletes any new resources that it finds.
- **B.** Attach an SCP that denies requests to other Regions by using aws:RequestedRegion, with global services exempted.
- **C.** Attach an IAM policy to each IAM user and role that allows actions only in eu-central-1 and eu-west-1.
- **D.** Opt out of every other Region for each member account from the account settings in the management account.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

An SCP that denies aws:RequestedRegion values other than the two approved Regions sets a guardrail for every principal in member accounts. Exempting global services such as IAM, AWS Organizations, Route 53, CloudFront, and AWS Support keeps them working, because their requests go to us-east-1.
- A: Deleting resources after they are created is reactive, and data might already be stored in the wrong Region.
- C: IAM policies on each identity are easy to miss or change, and new roles would not be covered automatically.
- D: Only opt-in Regions can be disabled. Regions that are enabled by default cannot be disabled, so this cannot block them.
</details>

## Question #202

A company allows developers to create IAM roles for their AWS Lambda functions. The company's security team must ensure that any role a developer creates can never have more than a defined set of permissions, even if the developer attaches AdministratorAccess to the role. Which solution will meet this requirement?

- **A.** Require a permissions boundary on every role that developers create, enforced with an IAM condition key.
- **B.** Enable IAM Access Analyzer to delete any role with too many permissions automatically every day.
- **C.** Attach an SCP to the account that denies the developers access to the iam:CreateRole action.
- **D.** Ask developers to use only AWS managed policies when they attach policies to their new roles.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

A permissions boundary sets the maximum permissions that identity-based policies can grant to a role. If the developers' own policy allows iam:CreateRole only when the iam:PermissionsBoundary condition matches the approved boundary, every role they create is capped, even with AdministratorAccess attached.
- B: Access Analyzer reports findings. It does not delete roles or cap their permissions.
- C: Denying role creation stops developers from doing their work, which is not the goal.
- D: AWS managed policies include AdministratorAccess, and a request to developers is not an enforced control.
</details>

## Question #203

A company has hundreds of projects that share one AWS account. Engineers must be able to start and stop only the Amazon EC2 instances that belong to their own project. New projects are added every week, and the company's security team does not want to update IAM policies for each new project. Which solution will meet these requirements?

- **A.** Create an IAM policy for each project that lists the instance IDs of that project's instances. Update it weekly.
- **B.** Create an IAM group for each project. Add a new group with its own policy every week for each new project.
- **C.** Tag instances and roles with Project. Allow actions only when the resource and principal Project tags match.
- **D.** Create a separate VPC for each project. Allow the engineers to manage instances only inside their own VPC.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Attribute-based access control (ABAC) uses tags in policy conditions. One policy that compares aws:ResourceTag/Project with aws:PrincipalTag/Project works for every project, including new ones, as long as resources and roles are tagged correctly. Engineers must not be allowed to change the Project tag.
- A: Per-project policies with instance IDs must change whenever instances or projects change, which is the work the team wants to avoid.
- B: A new group and policy every week is the manual work the team wants to avoid.
- D: IAM does not easily scope EC2 start and stop actions by VPC, and a VPC for each project adds network overhead.
</details>

## Question #204

A company's security review finds that the root user of an AWS account has active access keys and no MFA device. Administrators sign in through AWS IAM Identity Center for their daily work. Which combination of steps follows AWS best practices? (Select TWO.)

- **A.** Rotate the root user's access keys every 90 days.
- **B.** Delete the access keys for the root user.
- **C.** Attach a permissions boundary to the root user.
- **D.** Configure MFA for the root user.
- **E.** Store the root user's access keys in AWS Secrets Manager.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B, D

- A: Rotation shortens how long a key is valid, but the root user should have no access keys at all.
- B (correct): Root user access keys grant unrestricted access to the account and should not exist. Delete them, and use roles for programmatic access.
- C: Permissions boundaries apply to IAM users and roles. They cannot limit the root user.
- D (correct): MFA protects the most powerful identity in the account from a stolen password. In AWS Organizations, centralized root access management can also remove root credentials from member accounts.
- E: Storing the keys more safely still leaves long-lived root credentials that should not exist.
</details>

## Question #205

A company has an application role that sometimes receives AccessDenied errors from AWS KMS when it reads encrypted objects from Amazon S3. A CloudOps engineer needs to find which KMS key, which API action, and which principal were involved in each failure. What should the CloudOps engineer do to meet this requirement?

- **A.** Enable S3 server access logging, and wait for the next failure to see the error in the logs.
- **B.** Search AWS CloudTrail for kms.amazonaws.com events with errorCode AccessDenied, and review their details.
- **C.** Run the IAM policy simulator against every KMS key in the account with every possible KMS action.
- **D.** Enable VPC Flow Logs for the application's subnets, and look for rejected traffic going to AWS KMS.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

CloudTrail records KMS API calls, including failed ones, with the errorCode, the action (such as Decrypt), the key ARN, and the userIdentity of the caller. If a trail delivers events to CloudWatch Logs, CloudWatch Logs Insights can filter these events quickly.
- A: Server access logs show S3 requests, but they do not show the KMS call details or the key that denied access.
- C: Simulating every key and action is slow and would not show what actually failed.
- D: Flow logs show network traffic. AccessDenied is a permissions error, not a network problem.
</details>

## Question #206

A CloudOps engineer needs to attach a new IAM policy to a production role. Before attaching the policy, the CloudOps engineer must confirm that the role will be allowed to call s3:PutObject on one bucket and denied on all other buckets. The check must account for the SCPs and permissions boundary that apply to the role. Which tool should the CloudOps engineer use?

- **A.** The IAM policy simulator
- **B.** AWS Trusted Advisor checks
- **C.** Amazon Inspector findings
- **D.** AWS Config rule evaluations

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

The IAM policy simulator tests identity-based policies, permissions boundaries, resource-based policies, and SCPs against chosen actions and resources. It shows whether each request would be allowed or denied without making real requests.
- B: Trusted Advisor checks for best practices, such as unrestricted security groups. It does not evaluate specific policy decisions.
- C: Inspector finds software vulnerabilities and network exposure. It does not test IAM policies.
- D: Config evaluates resource configurations against rules. It does not simulate API authorization.
</details>

## Question #207

A company's security team must be notified whenever an Amazon S3 bucket, AWS KMS key, IAM role, or AWS Lambda function in any of the organization's accounts is shared with a principal outside the organization. Which solution will meet this requirement with the LEAST operational overhead?

- **A.** Configure Amazon GuardDuty in every account, and alert on findings that show data being read from S3 buckets.
- **B.** Write a Lambda function that reads every resource policy each hour and compares the principals with the organization.
- **C.** Use AWS Trusted Advisor to check bucket permissions weekly, and email the results to the security team.
- **D.** Create an organization external access analyzer in IAM Access Analyzer. Route findings to Amazon SNS with Amazon EventBridge.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

An external access analyzer that uses the organization as its zone of trust analyzes resource-based policies and reports findings for resources shared outside the organization. Findings are sent to EventBridge, so a rule can notify the team through Amazon SNS.
- A: GuardDuty detects threats from activity. It does not analyze resource policies for external sharing.
- B: This is custom code that must understand complex policy logic for many resource types.
- C: The Trusted Advisor check covers only S3 bucket permissions, and a weekly email is not timely.
</details>

## Question #208

A company must find IAM roles that have not been used for 90 days, and permissions inside roles that are never used, so that the company can remove them and enforce least privilege across all of its accounts. Which solution will meet this requirement?

- **A.** Create an unused access analyzer in IAM Access Analyzer with a 90-day tracking period.
- **B.** Search the AWS CloudTrail event history in each account for roles that have no events in 90 days.
- **C.** Create an external access analyzer in IAM Access Analyzer with the account as the zone of trust.
- **D.** Configure AWS Config. Use a managed rule that deletes IAM roles that are older than 90 days.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

An unused access analyzer reports unused roles, unused access keys and passwords, and unused service and action permissions, based on a tracking period that you choose. It can cover the whole organization and gives findings that you can act on.
- B: Event history keeps only 90 days of management events for each Region, and analyzing it by hand across all accounts is slow and incomplete.
- C: External access analyzers find resources shared outside the zone of trust. They do not report unused permissions.
- D: A role's age does not show whether it is used, and deleting roles automatically could break workloads.
</details>

## Question #209

A company has a new application role with broad permissions. The application has run in a test account for 30 days with AWS CloudTrail enabled. The company needs a least-privilege policy based on what the application actually used. What should a CloudOps engineer do to meet this requirement?

- **A.** Attach the ReadOnlyAccess managed policy. Add actions back when the application fails.
- **B.** Use IAM Access Analyzer to generate a policy from the role's CloudTrail activity. Review it.
- **C.** Use AWS Config to record the role's permissions. Copy the recorded policy to production.
- **D.** Use the IAM policy simulator to generate a policy that allows every action the role has access to.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Access Analyzer policy generation reviews the role's CloudTrail activity for a chosen period and creates a policy template from the services and actions that it finds. It does not identify actions from data events, such as Amazon S3 object reads, so the team must review the policy and add any missing actions before attaching it.
- A: Fixing failures one at a time in production causes outages and slow progress.
- C: Config records the current broad policy, so copying it does not reduce the permissions.
- D: The simulator tests existing policies. It does not generate policies, and allowing every action is not least privilege.
</details>

## Question #210

A user in a member account has an IAM policy that allows ec2:RunInstances on all resources. When the user tries to launch a p4d.24xlarge Amazon EC2 instance, the request fails with an explicit deny, but launches of t3 instances work. No permissions boundary is attached to the user. What is the MOST likely cause of this issue?

- **A.** The p4d.24xlarge instance type requires the user to sign in with the AWS account root user.
- **B.** The user's IAM policy is missing the ec2:DescribeInstanceTypes action for large types.
- **C.** An SCP that applies to the account denies ec2:RunInstances for certain instance types.
- **D.** The account has an On-Demand Instance quota that is too low for the p4d instance family.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

An explicit deny that the user's own policy does not explain often comes from a service control policy. SCPs can deny actions with conditions such as ec2:InstanceType, and an explicit deny overrides the IAM allow. Decoding the authorization message shows which kind of policy denied the request.
- A: Launching instances never requires the root user.
- B: Describe permissions are not needed to launch a specific instance type, and a missing permission would cause an implicit deny, not an explicit deny.
- D: A quota problem returns a limit exceeded error, not an access denied error.
</details>

## Question #211

An Amazon EC2 API call fails with an error that includes an encoded authorization failure message. A CloudOps engineer needs to see which policy statement denied the request. What should the CloudOps engineer do to meet this requirement?

- **A.** Base64 decode the message locally to read the policy statement.
- **B.** Run aws iam simulate-custom-policy with the encoded message text.
- **C.** Paste the encoded message into the AWS CloudTrail console to decode it.
- **D.** Run aws sts decode-authorization-message with the encoded message.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

STS DecodeAuthorizationMessage turns the encoded message into readable details about the request, including the matched statements and whether the deny was explicit. The caller needs the sts:DecodeAuthorizationMessage permission.
- A: AWS encodes the message because it can contain privileged information, and it provides an STS operation to decode it. A local Base64 decode does not return the readable policy details.
- B: The policy simulator tests policies that you give it. It does not decode authorization messages.
- C: CloudTrail records the failed call, but it does not decode this message.
</details>

## Question #212

A company has an Amazon S3 bucket in account A. The bucket's objects are encrypted with a customer managed AWS KMS key in account A. A role in account B has an IAM policy that allows s3:GetObject on the bucket, and the bucket policy allows the role. Downloads from account B continue to fail with AccessDenied. What should a CloudOps engineer do to resolve this issue?

- **A.** Change the bucket's default encryption to SSE-S3 for new objects, and leave the existing objects encrypted as they are.
- **B.** Add the account B role to the bucket's ACL with full control, in addition to the existing bucket policy.
- **C.** Enable S3 Object Ownership with the bucket owner preferred setting.
- **D.** Allow the account B role to use kms:Decrypt in the key policy. Allow kms:Decrypt in the role's IAM policy.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

To read objects encrypted with SSE-KMS, the caller needs permission to use the key. Across accounts, the key policy in account A must allow the account B role (or account B), and the role's IAM policy in account B must also allow kms:Decrypt on the key ARN.
- A: Existing objects stay encrypted with the KMS key, so reads of them would still fail.
- B: ACLs grant S3 permissions only, and S3 access is already allowed. The missing piece is the KMS key permission.
- C: Object Ownership controls who owns uploaded objects. It does not grant KMS permissions.
</details>

## Question #213

A company attaches an SCP to the organization root that denies stopping AWS CloudTrail trails. During a test, a user in the management account can still stop a trail. Why can the user stop the trail?

- **A.** SCPs do not affect users and roles in the management account.
- **B.** SCPs apply only to resources created after the SCP is attached.
- **C.** SCPs apply only to the root users of the member accounts.
- **D.** SCPs take 24 hours to apply after they are attached to the root.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Service control policies never restrict the management account, even when they are attached to the organization root. Sensitive actions there must be controlled with IAM policies, and workloads should run in member accounts.
- B: SCPs restrict actions on all resources, no matter when the resources were created.
- C: SCPs apply to all IAM users and roles in member accounts, including the root user of those accounts.
- D: SCPs take effect quickly after they are attached. There is no 24-hour delay.
</details>

## Question #214

A company's security team must manage Amazon GuardDuty, AWS Security Hub CSPM, and IAM Access Analyzer for all accounts from a dedicated security account instead of the management account. What should a CloudOps engineer do to meet this requirement?

- **A.** Share the management account's root credentials with the security team for these three services.
- **B.** Register the security account as the delegated administrator for each service in Organizations.
- **C.** Create IAM users in the management account for the security team. Use them for each service.
- **D.** Move the security account to the root OU.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Many security services support a delegated administrator. Registering the security account as the delegated administrator lets it enable and manage the service for all member accounts, so the security team does not need to work in the management account.
- A: Root credentials must never be shared.
- C: This keeps the team working in the management account, which AWS recommends limiting to essential tasks.
- D: OU placement does not grant administrative powers over other accounts.
</details>

## Question #215

A company is setting up a new multi-account environment. New accounts must be created with a standard baseline, central logging, and preventive and detective guardrails that are applied automatically. Which solution will meet these requirements with the LEAST operational overhead?

- **A.** Create accounts manually, and ask each account owner to follow a written security checklist.
- **B.** Create one account for every workload. Use IAM policies as the only guardrails.
- **C.** Create accounts with the Organizations API. Run a script that configures each new account.
- **D.** Set up AWS Control Tower. Create accounts through Account Factory in governed OUs.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Control Tower sets up a landing zone with log archive and audit accounts, and Account Factory creates new accounts with a standard baseline. Controls are applied to OUs as preventive SCPs, detective AWS Config rules, and proactive CloudFormation hooks.
- A: Manual setup and checklists are inconsistent, and they do not enforce guardrails.
- B: IAM policies alone can be changed by account administrators, and they give no organization-wide guardrails or central logging.
- C: Scripts can work, but they are custom tooling to build and maintain.
</details>

## Question #216

A company's finance team requires every new Amazon EC2 instance to have a CostCenter tag with one of five approved values. Launches that do not include a valid tag must be blocked in all accounts in the organization. Which combination of steps will meet these requirements? (Select TWO.)

- **A.** Create an SCP that denies ec2:RunInstances when aws:RequestTag/CostCenter is missing.
- **B.** Create a tag policy that defines CostCenter and its allowed values, with enforcement for EC2 instances.
- **C.** Create an AWS Config rule that deletes instances without a CostCenter tag once a day.
- **D.** Enable cost allocation tags in the Billing console for the CostCenter tag key only.
- **E.** Ask each team to add the CostCenter tag in the console when they launch instances.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, B

- A (correct): Tag policies do not block resources that are created without the tag. An SCP that denies ec2:RunInstances when the aws:RequestTag/CostCenter key is null makes the tag required at launch.
- B (correct): Tag policies standardize tag keys and values across the organization. With enforcement enabled for a resource type, a request that sets the tag to a value that is not allowed is blocked.
- C: Deleting instances after they launch is disruptive, and it does not block the launch.
- D: Cost allocation tags make tags appear in billing reports. They do not require or validate tags.
- E: A request to teams is not enforced, and it does not cover the CLI or automation.
</details>

## Question #217

A company stores shared reports in an Amazon S3 bucket. Applications in every account in the company's organization in AWS Organizations must be able to read the reports, and no one outside the organization can have access. New accounts are added often. Which solution will meet these requirements with the LEAST operational overhead?

- **A.** Create an IAM role in the bucket's account. Have the applications in each account assume it.
- **B.** Disable S3 Block Public Access. Allow s3:GetObject for all principals in the bucket policy.
- **C.** Add a bucket policy that allows s3:GetObject when aws:PrincipalOrgID matches the organization ID.
- **D.** Add a bucket policy that lists the ID of every member account. Update it for each new account.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

The aws:PrincipalOrgID condition key checks that the caller belongs to the organization, so new accounts are covered automatically and no account list is needed. Roles in other accounts still need IAM permissions to read the bucket. Resource control policies (RCPs) can enforce a similar boundary across many resources.
- A: A shared role adds setup in every account and changes how each application reaches the reports.
- B: This makes the bucket public, so anyone on the internet could read the reports.
- D: An account list works, but someone must update it every time an account is added, which is the overhead the company wants to avoid.
</details>

## Question #218

A company uses a bastion host with SSH keys to administer Amazon EC2 instances in private subnets. The company's security team must remove the bastion host and all inbound SSH rules. The security team also needs a record of each session. Which solution will meet these requirements with the LEAST operational overhead?

- **A.** Use AWS Systems Manager Session Manager with an instance profile on each instance. Send session logs to Amazon S3.
- **B.** Move the bastion host to a public subnet. Restrict inbound SSH to the office IP range, and log each SSH command.
- **C.** Use Amazon EC2 Instance Connect to push temporary SSH keys. Keep inbound port 22 open to the VPC CIDR block.
- **D.** Create an AWS Site-to-Site VPN connection to the VPC. Allow inbound SSH from the on-premises network to the instances.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Session Manager needs no open inbound ports, no bastion hosts, and no SSH keys. Access is controlled through IAM, and session logs can go to Amazon S3 or Amazon CloudWatch Logs. The instances need an instance profile with the AmazonSSMManagedInstanceCore policy.
- B: This keeps the bastion host and the inbound SSH rules, which the security team must remove.
- C: Instance Connect avoids long-term keys, but it still uses SSH and an inbound rule on port 22.
- D: A VPN changes the network path, but the inbound SSH rules and SSH keys remain.
</details>

## Question #219

A company's engineers sign in to AWS through AWS IAM Identity Center. The engineers now need to run AWS CLI commands against several accounts, and they must not create IAM access keys. What should the engineers do to meet these requirements?

- **A.** Create an IAM user with access keys in each account. Add the keys to the AWS CLI configuration file.
- **B.** Copy the session cookie from the AWS access portal into the AWS CLI configuration on each workstation.
- **C.** Configure an AWS CLI profile for IAM Identity Center. Run aws sso login to get temporary credentials.
- **D.** Ask an administrator to share the management account's access keys with all of the engineers' profiles.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

The AWS CLI supports IAM Identity Center profiles. aws sso login opens a browser sign-in, and the CLI then gets short-lived credentials for the chosen account and permission set, so no access keys are needed.
- A: This creates long-lived access keys, which the engineers must avoid.
- B: Session cookies are not CLI credentials, and copying them is insecure.
- D: Sharing access keys breaks least privilege and accountability.
</details>

## Question #220

A company uses AWS Organizations. The company's security team must ensure that no one in any member account, including account administrators, can stop AWS CloudTrail logging or delete a trail. Which solution will meet this requirement?

- **A.** Attach an SCP to the member accounts' OUs that denies cloudtrail:StopLogging and cloudtrail:DeleteTrail.
- **B.** Enable CloudTrail log file integrity validation.
- **C.** Attach an IAM policy that denies those actions to every IAM user and role in each of the member accounts.
- **D.** Create an AWS Config rule that reports when CloudTrail logging is stopped in any member account.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

SCPs set the maximum permissions for every principal in member accounts, including administrators and the root user, and account administrators cannot remove them. An organization trail also helps, because member accounts cannot change it.
- B: Validation proves whether log files changed after delivery. It does not stop anyone from disabling logging.
- C: Administrators in each account could detach or edit the policy, and new roles would not be covered automatically.
- D: Config can detect and report the change, but it does not prevent it.
</details>

## Question #221

A company's AWS Trusted Advisor dashboard shows a red security check for security groups that allow unrestricted access (0.0.0.0/0) to port 22 on several production instances. Administrators use SSH only for occasional troubleshooting. Which solution will resolve the finding and keep administrative access in the MOST secure manner?

- **A.** Change the SSH rules to allow 0.0.0.0/0 on port 2222 instead of port 22 on the instances.
- **B.** Keep the SSH rules. Suppress the AWS Trusted Advisor check for these security groups.
- **C.** Remove the SSH rules. Use AWS Systems Manager Session Manager for administrative access.
- **D.** Keep the SSH rules. Enable Amazon GuardDuty to detect brute force SSH attempts.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Session Manager gives shell access through SSM Agent with no inbound ports and no SSH keys, and sessions are controlled by IAM and can be logged. Removing the open SSH rules removes the exposure that Trusted Advisor flagged.
- A: Moving SSH to another port still leaves it open to the whole internet.
- B: Hiding the finding does not fix the exposure.
- D: GuardDuty detects attacks, but the open port remains exposed.
</details>

## Question #222

AWS notifies a company that an IAM user's access key was found in a public GitHub repository. The AWS Trusted Advisor Exposed Access Keys check is also red for the key. What should a CloudOps engineer do FIRST?

- **A.** Make the GitHub repository private to stop others from seeing the access key from now on.
- **B.** Deactivate the exposed access key, and replace it with a new key or a role for the workload.
- **C.** Enable AWS CloudTrail Insights to report unusual API activity from the key in the future.
- **D.** Add the key to an IAM policy that denies it only for requests that come from outside the VPC.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

An exposed key must be treated as compromised. Deactivating it stops further use right away. The team should then replace it, preferably with temporary credentials from a role, review CloudTrail for misuse, and delete the old key.
- A: The key has already been seen and may already be in use by attackers. Hiding the repository does not revoke it.
- C: Detecting unusual activity later does not stop an attacker who already has the key.
- D: IAM policies cannot target a single access key in this way, and the key would still be valid.
</details>

## Question #223

A company must receive a notification and must start remediation automatically whenever the status of an AWS Trusted Advisor security check changes to red in its account. Which solution will meet these requirements?

- **A.** Create an Amazon CloudWatch alarm that watches the Trusted Advisor console page, and refresh the page every 5 minutes.
- **B.** Configure AWS Config in us-east-1. Create an AWS Config rule for each of the Trusted Advisor security checks.
- **C.** Export the Trusted Advisor report to Amazon S3 weekly, and run an AWS Lambda function that compares the reports.
- **D.** Create an Amazon EventBridge rule for Trusted Advisor check status changes in us-east-1 with Amazon SNS and AWS Lambda targets.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Trusted Advisor sends check status change events to EventBridge in the us-east-1 Region. A rule that matches red security checks can notify the team through Amazon SNS and invoke a Lambda function or an Automation runbook to remediate. The account needs a support plan such as AWS Business Support+ or AWS Enterprise Support to create this rule.
- A: CloudWatch alarms watch metrics, not web pages.
- B: Config rules evaluate resource configurations. They do not receive Trusted Advisor check results.
- C: Weekly comparisons are slow and are custom code to maintain.
</details>

## Question #224

A company uses AWS Organizations. An auditor requires 40 accounts to be continuously evaluated against a common set of controls based on the CIS AWS Foundations Benchmark, with results for each account. Which solution will meet this requirement in the MOST operationally efficient way?

- **A.** Write custom AWS Lambda functions for each CIS control, and run them in every account of the organization once a week.
- **B.** Deploy an AWS Config conformance pack based on the CIS template to all accounts from the delegated administrator.
- **C.** Run Amazon Inspector in every account, and export the vulnerability findings to the auditor each month.
- **D.** Configure AWS CloudTrail in every account, and ask the auditor to read through the trail logs for each of the controls.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

A conformance pack is a collection of AWS Config rules and remediation actions that is deployed as one unit. Sample templates exist for frameworks such as CIS, and organization conformance packs deploy them to all member accounts and report compliance by account.
- A: Custom functions for every control are a lot of code to build and maintain, and weekly runs are not continuous.
- C: Inspector finds software vulnerabilities and network exposure. It does not evaluate CIS account configuration controls.
- D: Logs alone do not evaluate controls. The auditor would have to analyze configurations by hand.
</details>

## Question #225

A company uses AWS Config in 30 accounts and 3 AWS Regions. The company's compliance team needs a single view of noncompliant resources across all of those accounts and Regions. What should a CloudOps engineer do to meet this requirement?

- **A.** Create a Config rule in the central account that evaluates resources in all accounts.
- **B.** Copy every Config snapshot to one Amazon S3 bucket, and read the files manually each week.
- **C.** Create an AWS Config aggregator for the organization in a central account.
- **D.** Create an Amazon CloudWatch dashboard in each account that shows Config compliance data.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

An aggregator collects AWS Config configuration and compliance data from multiple accounts and Regions, or from a whole organization, into one account. The team can view and query noncompliant resources in one place.
- A: Config rules evaluate resources in their own account and Region. An aggregator is needed to combine the results.
- B: Reading snapshot files by hand is slow and does not scale.
- D: Per-account dashboards do not give a single cross-account view.
</details>

## Question #226

A company has an AWS Config managed rule that marks security groups that allow SSH from 0.0.0.0/0 as noncompliant. The company's security team needs these SSH rules removed automatically within minutes of detection. Which solution will meet this requirement with the LEAST operational overhead?

- **A.** Add an automatic remediation action to the Config rule that runs the AWS-DisablePublicAccessForSecurityGroup runbook.
- **B.** Enable Amazon GuardDuty to remove the open SSH rules when it detects SSH brute force activity.
- **C.** Email the noncompliant resources to the security team each day to fix them manually.
- **D.** Create an AWS Lambda function that runs every hour, lists every security group in every Region, and removes any open SSH rules.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Config rules can have remediation actions that run Systems Manager Automation runbooks. With automatic remediation enabled, Config runs the runbook, such as AWS-DisablePublicAccessForSecurityGroup, on each noncompliant security group by using an IAM role that you provide.
- B: GuardDuty detects threats. It does not change security groups by itself.
- C: Manual fixes are slow, and open SSH rules would stay in place for up to a day.
- D: A scheduled function is custom code and runs only hourly, so open rules could exist for up to an hour.
</details>

## Question #227

A company's policy requires every Amazon EBS volume to have a DataClass tag and to be encrypted. The company needs one AWS Config rule that checks both conditions together, but no managed rule does this. What should a CloudOps engineer create to meet this requirement?

- **A.** An AWS Config custom rule that uses AWS CloudFormation Guard or an AWS Lambda function
- **B.** An Amazon CloudWatch alarm on the VolumeQueueLength metric for each volume
- **C.** An AWS CloudTrail Insights selector for all of the EBS volume creation events
- **D.** An AWS Trusted Advisor custom check that covers each of the EBS volumes

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

When no managed rule fits, a custom rule can evaluate configuration items with a policy written in CloudFormation Guard, or with a Lambda function for more complex logic. One rule can check both the tag and the encryption setting.
- B: VolumeQueueLength measures pending I/O. It says nothing about tags or encryption.
- C: CloudTrail Insights detects unusual API activity rates. It does not evaluate resource configurations.
- D: Trusted Advisor does not support custom checks of this kind.
</details>

## Question #228

A company must be able to determine how each of its security groups was configured at any point in time. The company also must evaluate each configuration change against company rules. Which solution will meet these requirements?

- **A.** Enable VPC Flow Logs for each network interface. Run Amazon Athena queries against the logs to review accepted connections.
- **B.** Enable AWS Config to record security groups. Create AWS Config rules, and review the resource timeline for each security group.
- **C.** Enable AWS CloudTrail Insights on the account's trail. Review the Insights events that are recorded for each security group.
- **D.** Review the AWS Trusted Advisor security checks each week. Export the results of each check to an Amazon S3 bucket.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

AWS Config records how resources are configured and how they change over time, and the resource timeline shows each past configuration. AWS Config rules evaluate each change against the company's desired settings. CloudTrail shows who made the API call, while AWS Config shows the resulting configuration.
- A: Flow logs show traffic that the security groups allowed or rejected, not the rules that were configured.
- C: CloudTrail Insights detects unusual API call rates. It does not keep the configuration of a security group at each point in time.
- D: Trusted Advisor checks show current best-practice results. They do not provide a history of each configuration change.
</details>

## Question #229

A company has 2,000 Amazon S3 buckets across many accounts. The company's security team needs to find which buckets contain personally identifiable information (PII), such as passport numbers and credit card numbers, and must continue to check as the data changes. Which solution will meet these requirements with the LEAST operational overhead?

- **A.** Enable Amazon GuardDuty S3 Protection to inspect every object for sensitive data.
- **B.** Run Amazon Athena queries over every bucket each week to search for PII patterns.
- **C.** Configure Amazon Macie with automated sensitive data discovery for the organization.
- **D.** Use S3 Inventory reports to list object names that contain the words passport or card.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Macie uses managed and custom data identifiers to find sensitive data, such as PII and financial data, in Amazon S3. Automated sensitive data discovery samples objects across buckets continuously and keeps a sensitivity score for each bucket, across the organization.
- A: GuardDuty S3 Protection detects suspicious access to S3. It does not inspect object contents for sensitive data.
- B: Athena works only on data that you define tables for, and weekly custom queries across 2,000 buckets are a lot of work.
- D: Object names do not show what the objects contain.
</details>

## Question #230

A company must continuously scan its Amazon EC2 instances and Amazon ECR container images for software vulnerabilities and unintended network exposure. New resources must be included automatically. Which solution will meet these requirements with the LEAST operational overhead?

- **A.** Enable Amazon GuardDuty in the account. Review the threat findings for the EC2 instances and the container images.
- **B.** Enable Amazon Macie in the account. Review the sensitive data findings for the EC2 instances and the container images.
- **C.** Enable Amazon Inspector in the account. Review the findings for the EC2 instances and the container images.
- **D.** Enable AWS Config in the account. Review the compliance results for the EC2 instances and the container images.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Amazon Inspector is a vulnerability management service. It automatically discovers EC2 instances, container images, and Lambda functions, and it continually scans them for software vulnerabilities and unintended network exposure.
- A: GuardDuty detects active threats from logs and runtime activity. It does not inventory software vulnerabilities.
- B: Macie finds sensitive data in Amazon S3. It does not scan instances or container images.
- D: AWS Config evaluates resource configuration. It does not scan installed software for known vulnerabilities.
</details>

## Question #231

A company is implementing a data classification scheme. Every Amazon S3 bucket must be labeled Public, Internal, or Confidential, and only the security team can read Confidential buckets. The company also must detect buckets that have no label. Which combination of steps will meet these requirements? (Select TWO.)

- **A.** Tag each bucket with a DataClassification key, and find missing tags with the AWS Config required-tags rule.
- **B.** Use bucket policies or tag-based conditions that let only the security team's roles read Confidential buckets.
- **C.** Record each bucket's classification in a spreadsheet, and review it with the security team every quarter.
- **D.** Enable S3 Versioning for Confidential buckets to stop other users from reading the objects.
- **E.** Encrypt Confidential buckets with SSE-S3 to allow only the security team to decrypt the objects.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, B

- A (correct): Tags are a common way to label resources with their classification. The AWS Config required-tags managed rule reports buckets that are missing the DataClassification key, so missing labels are found continuously.
- B (correct): Access controls based on the classification, such as a bucket policy or a condition on aws:ResourceTag/DataClassification, make sure that only the security team's roles can read Confidential data. For general purpose buckets, S3 evaluates the tag condition only after ABAC is enabled on the bucket. Encryption with a customer managed KMS key adds another layer.
- C: A spreadsheet is not linked to the resources and goes out of date quickly.
- D: Versioning keeps object versions. It does not restrict who can read objects.
- E: S3 manages SSE-S3 keys for every authorized user, so SSE-S3 does not limit who can read the objects.
</details>

## Question #232

A company's security team must receive an email notification whenever the root user of the company's AWS account is used. An AWS CloudTrail trail already delivers events to an Amazon CloudWatch Logs log group. Which solution will meet this requirement?

- **A.** Enable AWS Config with the root-account-mfa-enabled managed rule. Send each rule compliance change to an Amazon SNS topic.
- **B.** Create an IAM Access Analyzer external access analyzer. Send each new analyzer finding to an Amazon SNS topic.
- **C.** Review the AWS Trusted Advisor security checks each week. Send the summary to the security team's email address.
- **D.** Create a metric filter on the log group that matches root user activity. Create an alarm on the metric that notifies an Amazon SNS topic.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

A metric filter on CloudTrail logs can match events where userIdentity.type is Root. An alarm on the resulting metric then notifies an SNS topic with an email subscription. AWS security standards recommend this exact control for root user use.
- A: This rule checks whether the root user has MFA. It does not report when the root user is used.
- B: Access Analyzer finds resources that are shared outside the zone of trust. It does not report root user activity.
- C: A weekly manual review does not notify the team whenever the root user is used.
</details>

## Question #233

A company has an Amazon RDS for MySQL DB instance that was created without encryption. A new policy requires all databases to be encrypted at rest with a customer managed AWS KMS key. What should a CloudOps engineer do to meet this requirement?

- **A.** Create a read replica of the DB instance with the source's encryption setting. Promote that read replica to primary.
- **B.** Modify the DB instance. Enable encryption with the KMS key. Apply the change immediately.
- **C.** Take a snapshot, copy it with encryption using the KMS key, and restore a new DB instance from the copy.
- **D.** Enable default Amazon EBS encryption in the Region.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Encryption cannot be turned on by modifying an existing DB instance. Copying a snapshot with encryption and restoring it creates an encrypted instance. The application then moves to the new endpoint, so the change needs a planned cutover. An RDS blue/green deployment, or a read replica that is created with a KMS key and then promoted, can also encrypt an unencrypted DB instance.
- A: A read replica that is created without a KMS key has the same encryption state as its source, so the promoted DB instance would still be unencrypted. The method works only if encryption is turned on when the replica is created.
- B: RDS does not support enabling encryption for an existing unencrypted DB instance.
- D: EBS encryption by default applies to EBS volumes that you create. It does not change RDS storage.
</details>

## Question #234

A company needs every new Amazon EBS volume in an AWS Region to be encrypted automatically. The company also has an unencrypted data volume, attached to a running instance, that must be encrypted. Which combination of steps will meet these requirements? (Select TWO.)

- **A.** Attach an IAM policy that denies the creation of unencrypted EBS volumes only.
- **B.** Snapshot the volume, create an encrypted volume from it, and swap the volumes.
- **C.** Run the modify-volume command with the encrypted option on the existing volume.
- **D.** Enable Amazon S3 default encryption for the bucket that stores the EBS snapshots.
- **E.** Enable EBS encryption by default for the account in the Region.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B, E

- A: A deny policy blocks unencrypted volumes, but it does not encrypt anything automatically, and it does nothing for the existing volume.
- B (correct): An existing volume cannot be encrypted in place. Creating an encrypted volume from a snapshot, and then attaching it in place of the old volume, encrypts the data. The switch needs a short planned stop for the data volume.
- C: Elastic Volumes can change size, type, and performance, but it cannot encrypt an existing volume.
- D: EBS snapshots are not stored in a bucket that you manage, so S3 bucket settings do not apply.
- E (correct): EBS encryption by default is a Regional account setting. After it is enabled, all new volumes and snapshot copies in the Region are encrypted with the default KMS key or a key that you choose.
</details>

## Question #235

A company has a data pipeline that writes millions of small objects every hour to an Amazon S3 bucket that uses SSE-KMS with a customer managed key. The pipeline receives ThrottlingException errors from AWS KMS, and KMS request costs are high. Which solution will reduce the KMS requests with the LEAST operational overhead?

- **A.** Configure S3 Bucket Keys for the bucket's SSE-KMS encryption setting.
- **B.** Create a second KMS key, and split the objects across the two keys at random.
- **C.** Switch the bucket to dual-layer encryption with DSSE-KMS for every object.
- **D.** Request a higher limit for the S3 PUT request rate on the bucket's prefixes.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

With S3 Bucket Keys, S3 uses a short-lived bucket-level key from AWS KMS to create data keys for objects, instead of calling KMS for every object. This can reduce KMS requests and costs by up to 99%.
- B: Splitting traffic across keys needs application changes and does not reduce the total number of KMS requests, because request quotas are shared across keys in the account and Region.
- C: Dual-layer encryption adds a second layer of encryption and increases KMS use instead of reducing it.
- D: The errors come from AWS KMS, not from S3 request rates.
</details>

## Question #236

A company's compliance standard requires the key material of a customer managed AWS KMS key to be rotated every 180 days. The key was created with key material that AWS KMS generated. What should a CloudOps engineer do to meet this requirement?

- **A.** Enable automatic key rotation for the key with a rotation period of 180 days.
- **B.** Create a new key every 180 days, and re-encrypt all of the data with the new key manually.
- **C.** Schedule the key for deletion every 180 days.
- **D.** Enable automatic rotation for the AWS managed key that the service uses by default.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Automatic rotation for customer managed keys supports a custom rotation period from 90 to 2,560 days. KMS creates new key material on that schedule and keeps the older material to decrypt existing data, so nothing needs to be re-encrypted. On-demand rotation is also available.
- B: Manual rotation with re-encryption is a lot of work and is not needed for keys with KMS-generated key material.
- C: Deleting a key makes all data encrypted under it unrecoverable.
- D: AWS managed keys rotate every year on a schedule that you cannot change.
</details>

## Question #237

A company has an application that encrypts data in us-east-1 with an AWS KMS key and replicates the encrypted data to eu-west-1 for disaster recovery. The application in eu-west-1 must decrypt the data locally without calling the KMS key in us-east-1. Which solution will meet this requirement?

- **A.** Use a KMS multi-Region primary key in us-east-1 and a replica key in eu-west-1.
- **B.** Share the us-east-1 key with eu-west-1 by using AWS RAM.
- **C.** Export the key material from us-east-1, and import it into the AWS managed key in eu-west-1.
- **D.** Create a new single-Region key in eu-west-1. Use it to decrypt the replicated data.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Multi-Region keys are related keys in different Regions that share the same key ID and key material. Data encrypted with the primary key in us-east-1 can be decrypted with the replica key in eu-west-1 without any cross-Region KMS calls.
- B: KMS keys are not shared across Regions through AWS RAM.
- C: AWS KMS does not let you export key material that it generated, and AWS managed keys cannot import key material.
- D: A different key cannot decrypt data that was encrypted under the original key.
</details>

## Question #238

A CloudOps engineer schedules a customer managed AWS KMS key for deletion with a 30-day waiting period because the company believes that the key is unused. The company must be alerted if anything tries to use the key during the waiting period. Which solution will meet this requirement?

- **A.** Shorten the waiting period to 7 days to find any problems with the deletion sooner.
- **B.** Disable the key instead, and wait for the users of the key to open a support ticket with the team.
- **C.** Create a metric filter and alarm on AWS CloudTrail logs for requests that fail because the key is pending deletion.
- **D.** Enable automatic key rotation to write a new entry in AWS CloudTrail each time that the key is used.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

During the waiting period, the key cannot be used, and requests that try to use it fail and are recorded in CloudTrail. A metric filter on those events in CloudWatch Logs, with an alarm, alerts the team so that it can cancel the deletion if the key is still needed.
- A: A shorter waiting period gives less time to find problems before the key, and any data encrypted under it, is lost for good.
- B: Disabling a key first is a safer test, but waiting for tickets is not an alert and may come too late.
- D: Rotation creates new key material. It does not alert anyone about attempted use.
</details>

## Question #239

A company has an Amazon S3 bucket with default encryption that uses SSE-KMS with a specific customer managed key. Some applications upload objects with an explicit header that requests SSE-S3, which overrides the default. The company's security team requires every object to be encrypted with that KMS key. Which solution will enforce this requirement?

- **A.** Rely on the bucket's default encryption setting, because it always overrides any headers that applications send.
- **B.** Add a bucket policy that denies PutObject requests whose encryption headers do not specify the required KMS key.
- **C.** Enable S3 Object Lock in compliance mode to prevent objects from being uploaded with SSE-S3.
- **D.** Enable S3 Bucket Keys to make all objects use the bucket-level key no matter which headers are sent.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

A bucket policy can deny PutObject requests unless the encryption headers name SSE-KMS and the required key, by using condition keys such as s3:x-amz-server-side-encryption-aws-kms-key-id. Uploads that ask for SSE-S3 or for a different key are rejected.
- A: Default encryption applies only when a request does not specify encryption. An explicit header overrides it.
- C: Object Lock protects object versions from deletion. It does not control encryption settings.
- D: S3 Bucket Keys reduce KMS request costs. They do not override an explicit request for SSE-S3.
</details>

## Question #240

A company runs a public website behind an Application Load Balancer that has only an HTTP listener on port 80. The company must serve all traffic over HTTPS with a free certificate that renews automatically. Users who type http:// must be sent to HTTPS. Which combination of steps will meet these requirements? (Select TWO.)

- **A.** Request a public ACM certificate with DNS validation. Add an HTTPS listener on port 443 that uses it.
- **B.** Change the port 80 listener's default action to redirect requests to HTTPS on port 443.
- **C.** Install a self-signed certificate on each Amazon EC2 instance. Keep the ALB listener on port 80.
- **D.** Add a rule to the ALB security group that blocks inbound port 80 traffic from the internet.
- **E.** Import a certificate bought from a third-party CA into ACM, and renew it manually every year.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, B

- A (correct): Public ACM certificates are free, and ACM renews DNS-validated certificates automatically as long as the validation CNAME record stays in place. An HTTPS listener on the ALB terminates TLS with the certificate.
- B (correct): A listener rule with a redirect action returns an HTTP 301 response to the HTTPS URL, so users who type http:// are moved to HTTPS.
- C: Browsers do not trust self-signed certificates, and the ALB would still serve plain HTTP to users.
- D: Security groups cannot block traffic from the internet with a deny rule, and blocking port 80 would break users who type http:// instead of redirecting them.
- E: Imported certificates cost money from the CA and are not renewed automatically by ACM.
</details>

## Question #241

AWS Certificate Manager (ACM) sends a company a notice that a DNS-validated public certificate used by an Amazon CloudFront distribution is not eligible for automatic renewal. Someone recently cleaned up old records in the domain's Amazon Route 53 hosted zone. What should a CloudOps engineer do to resolve this issue?

- **A.** Request a new certificate with email validation. Attach it to the distribution each year.
- **B.** Export the certificate from ACM, and import it again.
- **C.** Move the certificate to the Region of the CloudFront origin.
- **D.** Re-create the ACM validation CNAME record in the hosted zone.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

ACM renews DNS-validated certificates automatically only while the CNAME validation record is present and resolvable. Restoring the record lets ACM validate the domain again and renew the certificate before it expires.
- A: Email validation requires someone to approve each renewal, which adds manual work and risk. AWS is also deprecating email validation in ACM during 2027 and recommends DNS validation instead.
- B: Re-importing does not extend a certificate's expiration date, and ACM does not renew imported certificates.
- C: Certificates for CloudFront must be in us-east-1, regardless of where the origin is.
</details>

## Question #242

A CloudOps engineer requested an AWS Certificate Manager (ACM) certificate for www.example.com in eu-west-1 and needs to use the certificate with an Amazon CloudFront distribution. The certificate does not appear in the certificate list in the CloudFront console. What should the CloudOps engineer do to resolve this issue?

- **A.** Request or import the certificate in the us-east-1 Region, and select it in CloudFront.
- **B.** Attach the certificate to an ALB in eu-west-1. Set that ALB as the CloudFront origin.
- **C.** Wait 24 hours for the certificate to replicate from eu-west-1 to all CloudFront locations.
- **D.** Share the certificate with the CloudFront service principal by using AWS Resource Access Manager.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

CloudFront can use only ACM certificates that are in the US East (N. Virginia) Region, us-east-1. The certificate must be requested or imported there.
- B: A certificate on the origin load balancer secures traffic from CloudFront to the origin. It does not serve the viewer-facing domain on CloudFront.
- C: ACM certificates do not replicate between Regions.
- D: ACM certificates are not shared with CloudFront through AWS RAM.
</details>

## Question #243

An auditor finds that clients can download objects from a company's Amazon S3 bucket over plain HTTP. The company requires all requests to the bucket to use TLS. What should a CloudOps engineer do to meet this requirement?

- **A.** Enable default encryption with SSE-KMS to encrypt all requests in transit.
- **B.** Add a bucket policy that denies all S3 actions when aws:SecureTransport is false.
- **C.** Enable S3 Block Public Access to reject HTTP requests from the internet.
- **D.** Enable S3 Transfer Acceleration to route requests over encrypted connections.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

aws:SecureTransport is false for requests made over HTTP. A Deny statement with that condition rejects every unencrypted request, so clients must use HTTPS.
- A: Server-side encryption protects data at rest. It does not stop requests from using plain HTTP.
- C: Block Public Access controls public permissions. It does not decide whether authorized requests use TLS.
- D: Transfer Acceleration speeds up transfers. It does not block HTTP requests.
</details>

## Question #244

A company requires every connection to its Amazon RDS for PostgreSQL DB instance to use TLS. Some older clients still connect without TLS. How should a CloudOps engineer enforce this requirement?

- **A.** Configure encryption at rest for the DB instance by restoring it from an encrypted snapshot copy.
- **B.** Add a security group rule that allows only port 443 to the DB instance from the application.
- **C.** Configure IAM database authentication.
- **D.** Set the rds.force_ssl parameter to 1 in the DB parameter group. Update the clients.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

The rds.force_ssl parameter makes the database reject connections that do not use SSL/TLS. Clients must be updated to connect with TLS and to trust the RDS certificate authority before the change, or they will fail to connect.
- A: Encryption at rest protects stored data. It does not force connections to use TLS.
- B: PostgreSQL listens on its own port, usually 5432. A port 443 rule does not control whether database connections use TLS.
- C: IAM authentication changes how users authenticate. It does not force other clients to use TLS.
</details>

## Question #245

A company imports certificates from a third-party certificate authority into AWS Certificate Manager (ACM) for several load balancers. ACM does not renew imported certificates, and one of the certificates expired last month and caused an outage. Which solution will warn the company at least 30 days before an imported certificate expires?

- **A.** Enable automatic renewal for each imported certificate in the ACM console settings.
- **B.** Create an Amazon CloudWatch alarm on the ACM DaysToExpiry metric, or an Amazon EventBridge rule for expiration events.
- **C.** Enable AWS CloudTrail data events for ACM to log each expiration in the trail.
- **D.** Create an Amazon Route 53 health check for each of the domains to fail on the day that the certificate expires.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

ACM publishes the DaysToExpiry metric for certificates and sends approaching expiration events to EventBridge, starting 45 days before expiration by default. An alarm or rule can notify the team in time to renew the certificate and import it again. The acm-certificate-expiration-check Config rule is another option.
- A: ACM cannot renew imported certificates. They must be renewed with the issuing CA and imported again.
- C: Expiration is not an API call, so CloudTrail does not record it.
- D: A health check that fails on the expiration day gives no warning in advance.
</details>

## Question #246

A company's security standard requires an Application Load Balancer to accept only TLS 1.2 and TLS 1.3 with strong ciphers. A scan shows that the HTTPS listener still accepts TLS 1.0 and TLS 1.1. What should a CloudOps engineer do to meet this requirement?

- **A.** Configure AWS WAF with a rule that blocks TLS 1.0 and TLS 1.1 requests at the listener.
- **B.** Import a new certificate into ACM that was issued with the TLS 1.3 protocol enabled for it.
- **C.** Change the HTTPS listener's security policy to one that allows only TLS 1.2 and TLS 1.3.
- **D.** Add a security group rule that blocks clients that try to connect with TLS 1.0 or 1.1.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

The listener's security policy, such as ELBSecurityPolicy-TLS13-1-2-2021-06, sets which TLS versions and ciphers the load balancer negotiates. Choosing a policy that allows only TLS 1.2 and 1.3 stops the older protocols.
- A: AWS WAF inspects HTTP requests after TLS is negotiated, so it cannot control which TLS versions the listener accepts.
- B: Certificates are not tied to a TLS version. The protocol versions come from the listener's security policy.
- D: Security groups filter by IP address, port, and protocol. They cannot see TLS versions.
</details>

## Question #247

A company has an application that keeps the master password for an Amazon RDS for MySQL database in a configuration file. The password must be stored securely and rotated every 30 days without custom code. Which solution will meet these requirements in the MOST secure manner?

- **A.** Store the password as a SecureString in Parameter Store. Enable its automatic rotation feature.
- **B.** Let RDS manage the master user password in AWS Secrets Manager. Set the rotation schedule to 30 days.
- **C.** Store the password in an encrypted Amazon S3 object. Replace it every 30 days by using a scheduled AWS Lambda script.
- **D.** Store the password in an AWS Lambda environment variable. Update the variable manually each month.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

When RDS manages the master user password, it stores the password in Secrets Manager and rotates it with managed rotation, with no Lambda function to write. The application reads the current value from Secrets Manager. The default rotation period is 7 days, and it can be changed.
- A: Parameter Store does not rotate SecureString parameters automatically.
- C: This is custom code, and the database password would still have to be changed and kept in sync correctly.
- D: Manual updates are error prone, and environment variables are not a secure secret store.
</details>

## Question #248

A company has an AWS Secrets Manager rotation function that runs in private subnets so that the function can reach an Amazon RDS database. Rotation fails, and the function's logs show timeouts when the function calls the Secrets Manager API. The subnets have no NAT gateway. What should a CloudOps engineer do to resolve this issue?

- **A.** Attach the SecretsManagerReadWrite policy to the database's IAM role to complete the rotation.
- **B.** Move the rotation function out of the VPC to reach both Secrets Manager and the database.
- **C.** Increase the rotation function's timeout from 30 seconds to 15 minutes to give the API call time to finish.
- **D.** Create an interface VPC endpoint for Secrets Manager that allows HTTPS from the function's security group.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

A function in private subnets without a NAT gateway has no path to the public Secrets Manager endpoint. An interface VPC endpoint gives it a private path, and the endpoint's security group must allow inbound HTTPS from the function.
- A: This is a network problem, not a permissions problem, and the database does not call Secrets Manager.
- B: Outside the VPC, the function could reach Secrets Manager but not the private database.
- C: The calls time out because there is no network path, so a longer timeout only delays the failure.
</details>

## Question #249

A company has a secret in AWS Secrets Manager in account A that stores API credentials. An application role in account B must read the secret. The secret is encrypted with the AWS managed key aws/secretsmanager. Which solution will allow the role in account B to read the secret?

- **A.** Share the secret with account B by using AWS RAM. Keep using the aws/secretsmanager key for it.
- **B.** Encrypt the secret with a customer managed key. Allow account B in the key policy and the secret policy.
- **C.** Add a resource policy to the secret that allows account B to read it. Keep using the aws/secretsmanager key.
- **D.** Replicate the secret to a second Region in account A. Keep using the aws/secretsmanager key for the replica.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Cross-account access to a secret needs a resource policy on the secret that allows the role, a customer managed KMS key whose key policy allows account B to decrypt, and an IAM policy in account B that allows GetSecretValue and kms:Decrypt. The policy of the AWS managed key cannot be changed to allow another account.
- A: Secrets Manager uses resource policies, not AWS RAM, for cross-account access, and account B still could not use the AWS managed key.
- C: The resource policy alone is not enough, because account B cannot use the AWS managed key.
- D: Multi-Region replication keeps the replica in account A, and account B cannot use the AWS managed key that encrypts it. Secrets Manager also supports replication to another account, but that replica must be in the same Region and must use a customer managed key.
</details>

## Question #250

A company has a multi-Region application that reads database credentials from AWS Secrets Manager in us-east-1. During a disaster recovery test in us-west-2, the application cannot start because it cannot reach the secret. Which solution will make the secret available in us-west-2 and keep it in sync with rotations?

- **A.** Create a new secret in us-west-2 manually. Copy the value each time the secret rotates.
- **B.** Store a copy of the secret value in Parameter Store in us-west-2 as a String parameter.
- **C.** Grant the us-west-2 application access to the us-east-1 secret's AWS KMS key in that Region.
- **D.** Replicate the secret to us-west-2 with Secrets Manager multi-Region secret replication.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Secrets Manager can replicate a secret to other Regions. Replicas stay in sync when the primary secret's value changes, including through rotation, and the application can read the replica locally during a Regional outage.
- A: Manual copies drift out of sync after each rotation.
- B: A String parameter stores the credentials in plain text, and it does not stay in sync with rotations.
- C: The secret itself would still exist only in us-east-1, which might be unavailable during a disaster.
</details>

## Question #251

A company has an application that needs a third-party license key that never rotates, along with 30 other configuration values. The license key must be encrypted at rest at the lowest cost. Where should a CloudOps engineer store the license key?

- **A.** In the application's source code repository
- **B.** In AWS Secrets Manager with a 30-day automatic rotation schedule
- **C.** In Parameter Store as a SecureString standard parameter
- **D.** In a plaintext String parameter in Parameter Store

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

SecureString parameters are encrypted with AWS KMS, and standard parameters have no storage charge. They suit secrets that do not need automatic rotation, such as a fixed license key.
- A: Secrets in source code can leak through the repository and its history.
- B: Secrets Manager charges for each secret every month and is built for rotation, which this key does not need.
- D: A String parameter is not encrypted, so the license key would be stored in plain text.
</details>

## Question #252

Amazon GuardDuty reports a CryptoCurrency:EC2/BitcoinTool.B!DNS finding for a company's Amazon EC2 instance. For future findings of this type, the company's security team needs the instance isolated automatically and its disks preserved for forensics. Which solution will meet these requirements?

- **A.** Add a GuardDuty trusted IP list that contains the instance's IP address to block its traffic.
- **B.** Enable GuardDuty Malware Protection for EC2 to terminate the instance as soon as malware is found.
- **C.** Create a suppression rule for the finding type to stop the instance from sending cryptocurrency DNS queries.
- **D.** Use an Amazon EventBridge rule on the finding type to start automation that isolates the instance and snapshots its volumes.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

GuardDuty sends findings to EventBridge. A rule that matches the finding type can start a Systems Manager Automation runbook or a Lambda function that replaces the instance's security groups with an isolation security group and creates EBS snapshots for forensics.
- A: Trusted IP lists tell GuardDuty not to generate findings for those addresses. They do not block traffic.
- B: Malware Protection scans EBS volumes and reports findings. It does not terminate instances, and terminating would destroy evidence.
- C: Suppression rules hide findings from view. They do not stop the activity, and they would hide a real threat.
</details>

## Question #253

A company runs an approved vulnerability scanner from a fixed Amazon EC2 instance. Every day, Amazon GuardDuty generates many Recon:EC2/Portscan findings for this scanner, which hides real findings. What should a CloudOps engineer do to resolve this issue?

- **A.** Add the scanner's IP address to a GuardDuty threat list.
- **B.** Archive each Portscan finding manually from the GuardDuty console after the security team reviews it.
- **C.** Create a GuardDuty suppression rule that matches the finding type and the scanner instance.
- **D.** Disable GuardDuty in the account during the hours of each day when the scanner is running.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Suppression rules automatically archive new findings that match criteria such as the finding type and the instance ID. The expected scanner findings no longer appear in the active list, while other findings are unaffected.
- A: Threat lists contain known malicious IP addresses and would generate more findings, not fewer.
- B: Archiving findings by hand every day is repetitive work that suppression rules automate.
- D: Turning off GuardDuty leaves the account unmonitored for real threats during those hours.
</details>

## Question #254

A company must detect threats in its AWS account, such as Amazon EC2 instances that communicate with known malicious IP addresses and unusual API activity. The solution must analyze existing AWS logs and must not require agents on the instances. Which solution will meet these requirements with the LEAST operational overhead?

- **A.** Enable Amazon Macie in the account. Send the findings to the security team through Amazon EventBridge.
- **B.** Enable Amazon GuardDuty in the account. Send the findings to the security team through Amazon EventBridge.
- **C.** Enable Amazon Inspector in the account. Send the findings to the security team through Amazon EventBridge.
- **D.** Enable AWS CloudTrail data events. Run a weekly Amazon Athena query to find unusual activity in the events.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

GuardDuty is a threat detection service that analyzes data sources such as CloudTrail events, VPC Flow Logs, and DNS logs. It uses threat intelligence and machine learning, and its foundational detection needs no agents.
- A: Macie finds sensitive data in Amazon S3. It does not monitor instance traffic or API activity.
- C: Inspector finds software vulnerabilities and network exposure. It does not detect active threats such as communication with malicious IP addresses.
- D: This needs custom queries and a weekly review. It would not use threat intelligence to identify malicious IP addresses.
</details>

## Question #255

A company uses Amazon Inspector agent-based scanning for the Amazon EC2 instances in an account. Several instances show no vulnerability findings and are listed as unmanaged. SSM Agent is installed on these instances, but the instances have no instance profile. What should a CloudOps engineer do to resolve this issue?

- **A.** Enable VPC Flow Logs for the instances to allow Amazon Inspector to find old software packages.
- **B.** Enable AWS Config recording for the instances to allow Amazon Inspector to read their package list.
- **C.** Enable Amazon GuardDuty Runtime Monitoring to send vulnerability data to Amazon Inspector.
- **D.** Attach an instance profile with the AmazonSSMManagedInstanceCore policy to the instances.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

For agent-based scanning, an instance must be managed by Systems Manager: SSM Agent must be running, and the instance needs permission. AmazonSSMManagedInstanceCore provides that permission. With hybrid or agentless scanning enabled, Inspector can also scan unmanaged instances by using EBS snapshots.
- A: Flow logs record network traffic metadata. They do not show installed software versions.
- B: Inspector does not use Config data to find software vulnerabilities.
- C: Runtime Monitoring detects threats in running workloads for GuardDuty. It does not supply package inventories to Inspector.
</details>

## Question #256

A company's security team needs all accounts in the organization evaluated against the AWS Foundational Security Best Practices standard. The same standards and controls must be enabled in every account and AWS Region and must be managed from one place. Which solution will meet these requirements with the LEAST operational overhead?

- **A.** Configure AWS Security Hub CSPM in each account and Region manually. Enable the standard in each one.
- **B.** Deploy a separate AWS Config rule for each control in the standard by using a StackSet for every account.
- **C.** Configure Amazon Inspector in every account.
- **D.** Use AWS Security Hub CSPM central configuration from the delegated administrator with a configuration policy.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Central configuration lets the delegated administrator create configuration policies that enable Security Hub CSPM, standards, and controls for chosen accounts, OUs, and Regions. New accounts get the same settings automatically.
- A: Configuring every account and Region by hand is slow and drifts over time.
- B: Rebuilding the standard as separate Config rules is a large effort that Security Hub CSPM already provides.
- C: Inspector finds software vulnerabilities. It does not evaluate the best practices controls.
</details>

## Question #257

AWS Security Hub CSPM generates findings for a control whose risk a company has accepted for its development accounts only. These findings must be marked as suppressed automatically in development accounts, while the same findings stay active in production accounts. What should a CloudOps engineer do to meet these requirements?

- **A.** Archive each finding in the development accounts manually after it appears in the Security Hub console.
- **B.** Disable the control in every account and Region in the organization, including the production accounts.
- **C.** Disable Security Hub CSPM in the development accounts.
- **D.** Create an automation rule that matches the control in development accounts and sets the status to SUPPRESSED.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Automation rules update findings as Security Hub receives them, based on criteria such as the control ID and the account ID. Setting the workflow status to SUPPRESSED for development accounts hides the accepted findings there, while production findings stay active.
- A: Manual handling is repetitive and easy to forget.
- B: Disabling the control everywhere removes the check from production too.
- C: Turning off Security Hub CSPM removes all of the other checks in those accounts.
</details>

## Question #258

A company's security team receives separate findings from Amazon GuardDuty, Amazon Inspector, Amazon Macie, and AWS Security Hub CSPM. The security team needs these signals correlated to show which resources face the highest risk. Which solution will meet this requirement with the LEAST operational overhead?

- **A.** Enable AWS Security Hub with the Essentials plan, which correlates the signals into exposures.
- **B.** Enable AWS Config aggregators.
- **C.** Create an Amazon CloudWatch dashboard that shows the finding counts for each service side by side.
- **D.** Export all findings to Amazon S3, and write Amazon Athena queries that join them by resource ID.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

With the Essentials plan, AWS Security Hub correlates signals from GuardDuty, Inspector, Macie, and Security Hub CSPM and identifies exposures, such as a reachable resource with an exploitable vulnerability. It prioritizes risks so that the team can act on the most important issues first. The Essentials plan is an optional paid plan, and Security Hub without it does not include exposure findings.
- B: Config aggregators combine configuration and compliance data. They do not correlate security findings from these services.
- C: Counts side by side do not show which specific resources combine several risks.
- D: Custom queries can join findings, but building and maintaining risk correlation logic is a large effort.
</details>

## Question #259

A company needs to test a new customer-facing web application for exploitable vulnerabilities before each major release. The company has no penetration testing staff and needs on-demand tests that take the application's design and code into account. Which solution will meet these requirements?

- **A.** Enable Amazon GuardDuty for the account to test the application for attacks.
- **B.** Enable Amazon Inspector to perform penetration tests on the web application.
- **C.** Use AWS Security Agent to run on-demand penetration tests against the application.
- **D.** Enable AWS Shield Advanced to simulate attacks against the application.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

AWS Security Agent, which is now part of AWS Continuum, performs on-demand penetration testing that uses context from the application's design documents and source code. It reports exploitable vulnerabilities with guidance for fixing them, and it also offers design and code security reviews.
- A: GuardDuty detects threats from activity in the account. It does not attack your application to find vulnerabilities.
- B: Inspector scans for known software vulnerabilities and network reachability. It does not perform penetration tests of application logic.
- D: Shield Advanced protects against DDoS attacks. It does not test applications for vulnerabilities.
</details>

## Question #260

A company's administrators use AWS Systems Manager Session Manager to access Amazon EC2 instances. Auditors require a record of every command typed in each session, and the session data must be encrypted with a key that the company controls. Which combination of steps will meet these requirements? (Select TWO.)

- **A.** Open port 22 on the instances to capture session commands by using VPC Flow Logs.
- **B.** Configure Session Manager preferences to send session logs to Amazon S3 or Amazon CloudWatch Logs.
- **C.** Enable AWS CloudTrail data events to record every command that is typed in a session.
- **D.** Install the Amazon CloudWatch agent to capture the keyboard input of each session.
- **E.** Configure AWS KMS encryption of session data with a customer managed key in the preferences.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B, E

- A: Session Manager does not use SSH, and flow logs record only traffic metadata, not commands.
- B (correct): Session Manager can upload or stream session output, including the commands that are run, to an S3 bucket or a CloudWatch Logs log group for auditing.
- C: CloudTrail records the StartSession API call and who started it, but not the commands typed inside the session.
- D: The CloudWatch agent collects metrics and log files. It is not the way to record session activity.
- E (correct): Session Manager preferences can require that session data is encrypted with a customer managed KMS key, in addition to the TLS encryption that protects data in transit.
</details>

## Question #261

A company has Amazon EC2 instances in a private subnet that cannot download operating system updates from the internet. A NAT gateway was created in the same private subnet, and the private subnet's route table sends 0.0.0.0/0 to that NAT gateway. What should a CloudOps engineer do to resolve this issue?

- **A.** Create the NAT gateway in a public subnet that routes to an internet gateway. Point the private route at it.
- **B.** Change the private subnet's route for 0.0.0.0/0 to the VPC's local route instead of to the NAT gateway.
- **C.** Assign an Elastic IP address to each instance in the private subnet.
- **D.** Add an inbound rule to the instance security group that allows all traffic from 0.0.0.0/0 on every port.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

A public zonal NAT gateway must be in a public subnet whose route table sends 0.0.0.0/0 to an internet gateway. A NAT gateway inside the private subnet has no path to the internet, so its traffic goes nowhere. A regional NAT gateway is another option that does not need a public subnet.
- B: The local route covers only traffic within the VPC's CIDR range. It cannot send traffic to the internet.
- C: Instances in a subnet without a route to an internet gateway cannot use public IP addresses to reach the internet, and the design is meant to keep them private.
- D: Security groups are stateful, so return traffic for outbound requests is already allowed. Opening inbound access adds risk and does not create a route.
</details>

## Question #262

A CloudOps engineer launches a web server on an Amazon EC2 instance in a subnet whose route table sends 0.0.0.0/0 to an internet gateway. The instance's security group allows HTTP from 0.0.0.0/0. Users still cannot reach the server from the internet. What is the MOST likely cause of this issue?

- **A.** The VPC does not have a NAT gateway for inbound traffic from the internet.
- **B.** The security group needs an outbound rule that allows the HTTP responses.
- **C.** The subnet's default network ACL allows all inbound and outbound traffic.
- **D.** The instance does not have a public IPv4 address or an Elastic IP address.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

An instance needs a public IPv4 address or an Elastic IP address to be reached from the internet through an internet gateway. If auto-assign public IP is disabled for the subnet, the instance has only a private address.
- A: NAT gateways are for outbound connections from private subnets. They do not accept inbound connections from the internet.
- B: Security groups are stateful, so responses to allowed inbound requests are allowed automatically.
- C: The default network ACL allows all traffic, so it would not block the users.
</details>

## Question #263

A company has a custom network ACL on a public subnet. The network ACL allows inbound TCP 443 from 0.0.0.0/0 and outbound TCP 443 to 0.0.0.0/0, and it denies all other traffic. Clients cannot load pages from a web server in the subnet, and their connections time out. What should a CloudOps engineer change to resolve this issue?

- **A.** Allow outbound TCP 1024-65535 to 0.0.0.0/0 in the network ACL for return traffic.
- **B.** Move the deny rule for all traffic to the lowest rule number.
- **C.** Add an outbound rule for TCP 443 to the instance's security group for responses.
- **D.** Allow inbound TCP 1024-65535 from 0.0.0.0/0 in the instance's security group.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Network ACLs are stateless, so return traffic must be allowed explicitly. Responses from the server go to the client's ephemeral port, typically in the range 1024-65535, which the outbound rules currently deny.
- B: Rules are evaluated from the lowest number up, so a deny-all rule at the top would block all traffic, including HTTPS.
- C: Security groups track connections, so responses to allowed inbound traffic do not need outbound rules.
- D: Security groups are stateful and already allow responses. The block is in the stateless network ACL.
</details>

## Question #264

A company has a three-tier application with web, app, and database tiers. The app tier runs in an Auto Scaling group whose instance IP addresses change often. The database security group must allow MySQL traffic only from the app tier instances. How should a CloudOps engineer configure the database security group?

- **A.** Add an inbound rule for port 3306 with the app tier's security group as the source.
- **B.** Add a network ACL rule that allows port 3306 from each app instance's current IP address.
- **C.** Add an inbound rule for port 3306 with the app subnet's CIDR blocks as the source.
- **D.** Add an inbound rule for port 3306 from 0.0.0.0/0, and rely on the private subnets.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

A security group rule can use another security group as its source. Any instance that has the app tier's security group is allowed, whatever its IP address, so scaling events need no rule changes.
- B: Per-instance IP rules break whenever instances are replaced, and network ACLs have a small rule limit.
- C: CIDR blocks allow every resource in those subnets, not only the app tier, and they need updates if the subnets change.
- D: 0.0.0.0/0 allows any source that can route to the database, which is far broader than required.
</details>

## Question #265

A company has a VPC with IPv6 enabled. Amazon EC2 instances in a private subnet must reach IPv6 software repositories on the internet, but inbound IPv6 connections from the internet must not reach the instances. What should a CloudOps engineer configure to meet these requirements?

- **A.** A gateway VPC endpoint for the repositories with an IPv6 prefix list
- **B.** An egress-only internet gateway with a ::/0 route from the private subnet
- **C.** An internet gateway with a ::/0 route and a network ACL that blocks inbound
- **D.** A NAT gateway with an IPv6 route from the private subnet to ::/0

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

An egress-only internet gateway allows outbound IPv6 traffic and the responses to it, but it blocks connections that start from the internet. It is the IPv6 equivalent of outbound-only access through a NAT gateway.
- A: Gateway VPC endpoints exist only for Amazon S3 and DynamoDB, not for general internet repositories.
- C: An internet gateway allows inbound IPv6 connections. A stateless network ACL that blocks inbound traffic would also block the responses unless it is carefully tuned, which is fragile.
- D: NAT gateways translate IPv4 addresses (and support NAT64 to reach IPv4 services). They are not used for IPv6-to-IPv6 egress.
</details>

## Question #266

A company has a VPC with private subnets in three Availability Zones. All of the subnets route through a single NAT gateway in one Availability Zone. When that Availability Zone had an outage, instances in the other two Availability Zones lost internet access. What should a CloudOps engineer do to prevent this issue?

- **A.** Add a second Elastic IP address to the existing NAT gateway.
- **B.** Add an internet gateway route to the private subnets for use when the NAT gateway is unavailable.
- **C.** Replace the NAT gateway with a NAT instance in an Auto Scaling group that has a desired capacity of one.
- **D.** Create a NAT gateway in each Availability Zone. Route each private subnet to its own zone's gateway.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

A zonal NAT gateway runs in one Availability Zone, so it is lost with that zone. One NAT gateway per zone, with each private route table pointing to the gateway in the same zone, keeps the other zones online and avoids cross-zone data charges. NAT gateways now also offer a regional availability mode that spans zones automatically.
- A: Elastic IP addresses do not move a NAT gateway out of its Availability Zone.
- B: An internet gateway route makes the subnets public, and instances without public IP addresses still could not use it.
- C: A NAT instance is a server to patch and scale, and it is still a single point of failure while it is being replaced.
</details>

## Question #267

A company has a VPC with the CIDR block 10.0.0.0/24 that has run out of IP addresses. The company cannot re-create the VPC because many resources depend on it. What should a CloudOps engineer do to resolve this issue?

- **A.** Associate a secondary IPv4 CIDR block with the VPC. Create new subnets in it.
- **B.** Change the VPC's primary CIDR block from /24 to /16 by editing the VPC settings.
- **C.** Delete the five reserved addresses in each subnet.
- **D.** Resize the existing subnets to larger CIDR blocks while the instances keep running.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

You can add secondary IPv4 CIDR blocks to an existing VPC, within the allowed ranges, and create new subnets in them. Existing resources keep working, and new resources use the new subnets.
- B: A VPC's primary CIDR block cannot be changed after the VPC is created.
- C: AWS reserves five addresses in every subnet, and they cannot be released.
- D: A subnet's CIDR block cannot be changed after the subnet is created.
</details>

## Question #268

A company hosts a web application on Amazon EC2 instances. Requests to example.com/api must go to one group of instances, and requests to example.com/images must go to a different group of instances. All requests must use the same domain name and HTTPS. Which solution will meet these requirements with the LEAST operational overhead?

- **A.** Use one target group for all instances. Run a reverse proxy on every instance that forwards requests to the correct group of instances.
- **B.** Use two Application Load Balancers. Create an Amazon Route 53 weighted record that splits the traffic between the load balancers.
- **C.** Use one Application Load Balancer with two target groups. Add listener rules with path conditions that route each path to its target group.
- **D.** Use one Network Load Balancer with two target groups. Configure the TCP listener to choose a target group based on the URL path.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

An Application Load Balancer works at the application layer. A listener rule with a path-pattern condition can send each URL path to its own target group behind one domain name and one HTTPS listener.
- A: This adds software to manage on every instance for a feature that the load balancer provides.
- B: Weighted records split traffic by percentage. DNS cannot route by URL path.
- D: A Network Load Balancer works at the transport layer and cannot read the URL path.
</details>

## Question #269

A company's partner accepts API calls only from a fixed list of IP addresses. The company's application runs on Amazon EC2 instances in private subnets that use a NAT gateway for outbound traffic. Which IP address should the company give to the partner?

- **A.** The public IP address of the VPC's internet gateway
- **B.** The private IP addresses that are assigned to each application instance
- **C.** The CIDR block of the private subnets in the VPC
- **D.** The Elastic IP address that is associated with the NAT gateway

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Traffic from the private subnets leaves through the NAT gateway, which replaces the source address with its Elastic IP address. The partner sees only that address, so allowlisting it covers every instance behind the NAT gateway.
- A: An internet gateway does not have its own public IP address. It translates addresses that belong to resources.
- B: Private addresses are not routable on the internet, and the partner never sees them.
- C: Private CIDR blocks are not visible on the internet.
</details>

## Question #270

A company has applications in private subnets that upload large amounts of data to Amazon S3 in the same AWS Region through a NAT gateway. NAT gateway data processing charges are high. The company's security team also requires this path to reach only the company's own buckets. Which combination of steps will meet these requirements? (Select TWO.)

- **A.** Create a gateway VPC endpoint for S3. Associate it with the private subnets' route tables.
- **B.** Create an interface VPC endpoint for S3 in each subnet to remove all charges for S3 traffic.
- **C.** Enable S3 Transfer Acceleration to make uploads bypass the NAT gateway automatically.
- **D.** Attach an endpoint policy that allows access only to the company's bucket ARNs.
- **E.** Move the NAT gateway to a larger size to process data at a lower price per GB.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, D

- A (correct): A gateway endpoint for S3 adds a route that uses the S3 prefix list, so traffic to S3 in the Region bypasses the NAT gateway. Gateway endpoints have no hourly or data processing charge.
- B: Interface endpoints for S3 have hourly and data processing charges. They are useful for on-premises access, but the gateway endpoint is the cheaper fix here.
- C: Transfer Acceleration uses edge locations and still sends traffic from private subnets through the NAT gateway, and it adds charges.
- D (correct): Endpoint policies control which actions and resources can be reached through the endpoint. Allowing only the company's bucket ARNs stops data from being sent to other buckets through this path.
- E: NAT gateways do not have sizes, and data processing is charged per GB.
</details>

## Question #271

A CloudOps engineer creates an interface VPC endpoint for Amazon SQS with private DNS enabled. Amazon EC2 instances in the VPC still resolve sqs.us-east-1.amazonaws.com to public IP addresses, and their requests go through the NAT gateway. What should the CloudOps engineer check FIRST?

- **A.** Verify that a gateway VPC endpoint for SQS is attached to each of the private subnets' route tables.
- **B.** Verify that the endpoint's security group allows inbound UDP port 53 from the instance subnets.
- **C.** Verify that the SQS queue policy allows access only from the endpoint's private IP addresses.
- **D.** Verify that the VPC has both the enableDnsSupport and enableDnsHostnames attributes enabled.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Private DNS for interface endpoints relies on the Amazon-provided DNS resolver and a private hosted zone that AWS manages. Both enableDnsSupport and enableDnsHostnames must be true on the VPC for the service name to resolve to the endpoint's private addresses.
- A: Gateway endpoints exist only for Amazon S3 and DynamoDB.
- B: DNS queries go to the VPC resolver, not to the endpoint, so the endpoint does not need to allow port 53. It needs to allow HTTPS from clients.
- C: A queue policy controls access, but it does not change how the name resolves.
</details>

## Question #272

A SaaS company must offer a TCP service to 200 customer VPCs in other AWS accounts. Many customer VPCs use CIDR blocks that overlap with the company's VPC. Customers must not get access to any other resources in the company's VPC. Which solution will meet these requirements?

- **A.** Create a VPC peering connection with each customer VPC. Add routes to the service subnet.
- **B.** Give the service a public IP address, and ask customers to reach it through their NAT gateways.
- **C.** Put the service behind a Network Load Balancer, and share it as a PrivateLink endpoint service.
- **D.** Attach every customer VPC to a shared transit gateway. Add routes to the service subnet.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

AWS PrivateLink exposes a service behind a Network Load Balancer as an endpoint service. Customers create interface endpoints in their own VPCs, traffic flows only to the service, and overlapping CIDR blocks do not matter because there is no routing between the VPCs.
- A: VPC peering does not work with overlapping CIDR blocks, and peering gives broader network access than one service.
- B: Public exposure sends traffic over the internet and opens the service to anyone who can reach it.
- D: Routes alone do not work with overlapping CIDR blocks. Transit gateways can translate overlapping addresses with 1:1 NAT, but this solution does not configure it, and routing to the subnet exposes more of the network than one service.
</details>

## Question #273

A company has VPC A peered with VPC B, and VPC B peered with VPC C. Instances in VPC A cannot reach instances in VPC C, even though all route tables have routes for the peering connections that they use. What should a CloudOps engineer do to allow traffic between VPC A and VPC C?

- **A.** Add a route in VPC A that sends VPC C's CIDR block to the A-to-B peering connection.
- **B.** Allow VPC C's CIDR block in the security groups of the instances in VPC A and VPC B.
- **C.** Enable DNS resolution for the existing peering connections in both of the directions.
- **D.** Create a peering connection between VPC A and VPC C. Add routes in both VPCs.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

VPC peering is not transitive, so traffic cannot pass through VPC B to reach VPC C. A direct peering connection between A and C, with routes on both sides and matching security group rules, connects them. For many VPCs, a transit gateway is easier to manage.
- A: VPC B does not forward traffic between peering connections, so this route does not work.
- B: Security groups allow traffic only when a route exists, and there is no route from A to C.
- C: DNS resolution settings help resolve private hostnames. They do not make peering transitive.
</details>

## Question #274

A company connects 30 VPCs to a transit gateway. Production VPCs must not be able to reach development VPCs, but every VPC must be able to reach a shared services VPC. How should a CloudOps engineer configure the transit gateway to meet these requirements?

- **A.** Create a separate transit gateway for each VPC, and peer every transit gateway with each other.
- **B.** Use one TGW route table for every attachment, and block the traffic with network ACLs in each of the VPCs.
- **C.** Disable default route table association, and leave the attachments without any route tables.
- **D.** Use separate TGW route tables for production and development that both propagate the shared VPC.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Transit gateway route tables control which attachments can reach each other. Production attachments associate with a production route table and development attachments with a development route table. Each of these tables has routes to the shared services VPC but not to the other environment, and the shared services table has routes to both.
- A: Thirty transit gateways and a full mesh of peering connections add cost and complexity.
- B: A single route table lets every VPC reach every other VPC, and maintaining network ACLs in 30 VPCs is error prone.
- C: Attachments without route tables cannot route traffic at all, so no VPC could reach the shared services VPC.
</details>

## Question #275

A company's on-premises servers connect to a VPC through AWS Direct Connect with a private virtual interface. The servers must upload data to Amazon S3 privately, without traversing the public internet. Which solution will meet this requirement?

- **A.** Configure S3 Transfer Acceleration. Send the uploads to the accelerate endpoint over the link.
- **B.** Create an interface VPC endpoint for S3. Have the servers use its endpoint-specific DNS names.
- **C.** Create a gateway VPC endpoint for S3. Add a route to it in each of the on-premises router tables.
- **D.** Route the on-premises traffic through a NAT gateway in the VPC to reach the public S3 endpoint.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Interface endpoints for S3 have private IP addresses in the VPC, so on-premises servers can reach them over Direct Connect or VPN. The servers use the endpoint-specific DNS names, or Route 53 VPC Resolver inbound endpoints with private DNS, to send S3 requests through the endpoint.
- A: Transfer Acceleration sends traffic over the internet to edge locations, not over the private link.
- C: Gateway endpoints work only for traffic that starts inside the VPC. They cannot be reached from on-premises networks.
- D: VPCs do not support edge-to-edge routing, so on-premises traffic cannot use the VPC's NAT gateway to reach the internet.
</details>

## Question #276

A company uses AWS Site-to-Site VPN with static routing, and only one of the two tunnels is configured on its customer gateway device. During AWS maintenance on that tunnel, the company lost connectivity. Which solution will provide automatic failover between the tunnels?

- **A.** Enable acceleration for the VPN.
- **B.** Configure both tunnels on the customer gateway. Use BGP dynamic routing for failover.
- **C.** Create a second customer gateway in AWS that points to the same IP address of the device.
- **D.** Replace the VPN with a VPC peering connection to the on-premises network for redundancy.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Each Site-to-Site VPN connection has two tunnels that terminate on different AWS endpoints for redundancy. Configuring both tunnels and using BGP lets traffic move to the healthy tunnel automatically during maintenance or a failure.
- A: Accelerated VPN improves performance through AWS Global Accelerator. It does not keep a tunnel up during maintenance.
- C: A second customer gateway resource with the same IP address does not add a tunnel on the device, so the single-tunnel problem remains.
- D: VPC peering connects VPCs only. It cannot connect to an on-premises network.
</details>

## Question #277

A company has a login page behind an Application Load Balancer. The page receives credential stuffing attacks in which single IP addresses send thousands of requests per minute. Normal users send fewer than 20 login requests in 5 minutes. What should a CloudOps engineer do to mitigate these attacks?

- **A.** Increase the ALB idle timeout to limit how many connections attackers can open each minute.
- **B.** Add a security group rule on the ALB that denies the attacking IP addresses as they appear.
- **C.** Add an AWS WAF rate-based rule, scoped down to the login path, that blocks IPs over a limit.
- **D.** Enable AWS Shield Standard for the ALB to block each of the credential stuffing attempts.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

A rate-based rule counts requests from each IP address over a time window and blocks addresses that exceed the limit. A scope-down statement limits the count to the login path, so normal browsing is not affected. The AWS WAF Fraud Control account takeover prevention rule group adds more protection.
- A: A longer idle timeout keeps connections open longer, which does not limit requests.
- B: Security groups do not support deny rules, and tracking attacker IP addresses by hand cannot keep up.
- D: Shield Standard protects against common network and transport layer DDoS attacks. It does not inspect login requests.
</details>

## Question #278

A company plans to add the AWS Managed Rules core rule set to the AWS WAF web ACL of a production application. The company is concerned that some of the rules might block legitimate traffic. How should a CloudOps engineer roll out the rule group safely?

- **A.** Add the rule group with its rule actions overridden to Count, review the logs, and then remove the overrides.
- **B.** Add the rule group. Change the web ACL's default action from Allow to Block at the same time.
- **C.** Add the rule group in Block mode during a weekend. Remove it if users complain on Monday.
- **D.** Add the rule group to a web ACL that is not associated with any resource, and then wait for one week.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Overriding rule actions to Count lets AWS WAF record which requests would match without blocking them. After reviewing WAF logs and sampled requests, the team can exclude or scope down noisy rules and then enable blocking.
- B: Changing the default action to Block would block all traffic that no rule allows, which is a much bigger change.
- C: Blocking first risks an outage, and waiting for complaints means that real users were affected.
- D: A web ACL that is not associated with a resource sees no traffic, so it provides no data.
</details>

## Question #279

A company enables AWS WAF for its application. Some customers now receive HTTP 403 errors when they submit a support form that contains code samples. A CloudOps engineer needs to find which rule blocks these requests. What should the CloudOps engineer do to meet this requirement?

- **A.** Configure AWS CloudTrail data events for AWS WAF.
- **B.** Enable web ACL logging, and look for the terminatingRuleId in the logs for the blocked requests.
- **C.** Configure ALB access logs, and look for the WAF rule name inside the user agent field of each request.
- **D.** Enable VPC Flow Logs for the ALB subnets, and look for rejected packets from the customers.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Web ACL logs record each inspected request, the action taken, and the terminatingRuleId of the rule that blocked it. Logs can go to CloudWatch Logs, Amazon S3, or Data Firehose. Sampled requests in the console also help.
- A: CloudTrail records WAF configuration API calls, not the web requests that AWS WAF inspects.
- C: ALB access logs do not record which WAF rule matched, and the user agent is set by the client.
- D: The requests are blocked at layer 7 with an HTTP 403 response, so flow logs would show accepted traffic.
</details>

## Question #280

A company's public website has been hit by large DDoS attacks that caused scaling costs to spike. The company needs 24/7 access to the AWS Shield Response Team during attacks and protection against scaling charges caused by DDoS attacks. Which solution will meet these requirements?

- **A.** Subscribe to AWS Shield Advanced. Add the website's resources as protected resources.
- **B.** Enable Amazon GuardDuty. Use its findings to request credits for DDoS scaling charges.
- **C.** Rely on AWS Shield Standard, which includes the Shield Response Team at no extra cost.
- **D.** Add AWS WAF rate-based rules, which include cost protection for DDoS scaling charges.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Shield Advanced adds enhanced DDoS detection and mitigation for protected resources such as CloudFront distributions, Application Load Balancers, Global Accelerator accelerators, and Route 53 hosted zones. It gives access to the Shield Response Team, which also requires an eligible paid AWS Support plan, and it offers cost protection in the form of service credits for scaling charges caused by DDoS attacks.
- B: GuardDuty detects threats in your account. It is not a DDoS protection service, and it does not provide credits.
- C: Shield Standard protects all AWS customers against common attacks at no cost, but it does not include the Shield Response Team or cost protection.
- D: Rate-based rules help with application layer floods, but AWS WAF does not provide DDoS cost protection.
</details>

## Question #281

A company must restrict outbound internet traffic from its private subnets to an approved list of domain names, such as updates.example.com, and block everything else. The traffic currently leaves through a NAT gateway. Which solution will meet this requirement?

- **A.** Create an Amazon Route 53 private hosted zone for each approved domain.
- **B.** Deploy AWS Network Firewall with a stateful domain list rule group. Route egress traffic through it.
- **C.** Add network ACL rules that allow the approved domain names and deny all other outbound traffic.
- **D.** Add security group outbound rules that allow the approved domain names and deny all of the other traffic.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Network Firewall supports stateful domain list rules that inspect the TLS SNI and HTTP Host header to allow or deny traffic by domain name. Routing the private subnets' egress through firewall endpoints before the NAT gateway enforces the allow list.
- A: Private hosted zones answer for the names that they contain. They do not stop queries for other names or connections to other IP addresses.
- C: Network ACLs filter by IP address and port only.
- D: Security groups work with IP addresses, CIDR blocks, prefix lists, and other security groups. They cannot filter by domain name, and they have no deny rules.
</details>

## Question #282

A company's security team must stop Amazon EC2 instances in every VPC in the account from resolving domain names that are known to be used for malware and botnet command and control. The company does not want to maintain domain lists manually. Which solution will meet these requirements?

- **A.** Create a private hosted zone named com that returns 0.0.0.0 for every malicious domain name.
- **B.** Use Amazon Route 53 Resolver DNS Firewall with AWS managed domain lists associated with each VPC.
- **C.** Configure Amazon GuardDuty.
- **D.** Add a network ACL rule that denies outbound traffic on port 53 from every subnet in each VPC.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

DNS Firewall filters DNS queries that go through Route 53 VPC Resolver in your VPCs. AWS managed domain lists, such as lists of malware and botnet domains, are kept up to date by AWS, and a rule group can block or alert on queries that match them.
- A: A hosted zone named com would break resolution of every .com domain, and keeping it current by hand is the work the team wants to avoid.
- C: GuardDuty detects DNS activity linked to threats and reports findings, but it does not block queries.
- D: Blocking all DNS traffic would break every name lookup, not only the malicious ones.
</details>

## Question #283

A company's bill shows high Regional data transfer charges. Application instances in us-east-1a send most of their internet traffic to a NAT gateway in us-east-1b and read from database replicas in other Availability Zones. The company must keep its Multi-AZ design. Which solution will MOST reduce these data transfer charges?

- **A.** Enable cross-zone load balancing on every load balancer to spread traffic across zones.
- **B.** Move all instances and databases into one Availability Zone to remove all cross-zone traffic.
- **C.** Route each zone's traffic to a NAT gateway in the same zone, and prefer same-zone database replicas.
- **D.** Replace the NAT gateway with an internet gateway route in the private subnets of us-east-1a.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Data transfer between Availability Zones in the same Region is charged in each direction. Sending each zone's internet-bound traffic through a NAT gateway in the same zone, and reading from replicas in the same zone where possible, removes most cross-zone charges while keeping the Multi-AZ design.
- A: Cross-zone load balancing spreads traffic across zones, which can increase cross-zone data transfer.
- B: One zone removes the charges but breaks the Multi-AZ requirement, so the application would fail if that zone fails.
- D: An internet gateway route would make the subnets public, and instances without public IP addresses still could not use it.
</details>

## Question #284

A company's VPC costs increased after AWS began to charge for all public IPv4 addresses. The company has many Elastic IP addresses that are not associated with any resource. The company also has many instances with public IP addresses that are reached only through a load balancer. Which combination of steps will reduce these costs? (Select TWO.)

- **A.** Move instances behind the load balancer to private subnets without public IPs.
- **B.** Release the Elastic IP addresses that are not associated with any resource.
- **C.** Move the load balancer into private subnets.
- **D.** Replace each public IPv4 address with a second Elastic IP address on the instance.
- **E.** Enable auto-assign public IPv4 addresses for every subnet in the VPC by default.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, B

- A (correct): Instances that are reached only through a load balancer do not need public addresses. Placing them in private subnets, with NAT for outbound access if needed, removes their public IPv4 charges and reduces exposure.
- B (correct): AWS charges for every public IPv4 address, whether it is in use or idle. Releasing Elastic IP addresses that are not associated with anything removes their charge. IPAM public IP insights can help find them.
- C: An internet-facing load balancer must be in public subnets with public addresses to receive internet traffic, so this would take the site offline.
- D: Elastic IP addresses are also public IPv4 addresses and are charged the same way.
- E: Auto-assigning public addresses adds more public IPv4 addresses and more cost.
</details>

## Question #285

A media company serves large video files directly from an Amazon S3 bucket to viewers around the world. Data transfer out from Amazon S3 to the internet is the largest item on the bill, and many viewers request the same files. Which solution will reduce data transfer costs?

- **A.** Create S3 Replication copies in three Regions. Let viewers pick the nearest one.
- **B.** Move the files to S3 Glacier Instant Retrieval to lower the cost of each download.
- **C.** Enable S3 Transfer Acceleration to send downloads through the AWS edge network.
- **D.** Serve the files through an Amazon CloudFront distribution with the S3 bucket as its origin.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Data transfer from Amazon S3 to CloudFront is free, and CloudFront serves repeated requests from edge caches. CloudFront data transfer out pricing is usually lower than S3 data transfer to the internet, so caching popular files reduces cost and improves performance.
- A: Extra copies add storage and replication costs, and downloads still incur S3 data transfer out charges.
- B: Glacier Instant Retrieval lowers storage cost but adds retrieval charges, and data transfer out is still charged.
- C: Transfer Acceleration adds a per-GB charge on top of normal data transfer, so it increases cost.
</details>

## Question #286

A company uses a single NAT instance that a CloudOps engineer must patch and manage. The NAT instance has become a bottleneck and a single point of failure for private subnets in two Availability Zones. Which solution will resolve these issues with the LEAST operational overhead?

- **A.** Create an internet gateway for the private subnets. Update each private route table to send internet traffic to the internet gateway.
- **B.** Launch a larger NAT instance in an Auto Scaling group with a minimum size of 1. Use a script to update the route tables after each replacement.
- **C.** Create a NAT gateway in a public subnet in each Availability Zone. Update each private route table to use the NAT gateway in its Availability Zone.
- **D.** Launch a second NAT instance in the other Availability Zone. Use a script to move the routes when a health check of an instance fails.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

AWS recommends NAT gateways over NAT instances because they provide better availability and bandwidth and AWS manages them. One NAT gateway in each Availability Zone keeps each zone independent.
- A: Routing to an internet gateway makes the subnets public and does not work for instances without public IP addresses.
- B: A NAT instance still needs patching, and a script must manage failover. Bandwidth depends on the instance type.
- D: Two NAT instances remove the single point of failure, but the company must still patch them and maintain the failover script.
</details>

## Question #287

A company created an Amazon Route 53 private hosted zone named internal.example.com in account A and associated the zone with a VPC in account A. Instances in a VPC in account B must resolve the zone's records, but their queries return NXDOMAIN. What should a CloudOps engineer do to resolve this issue?

- **A.** Create a VPC peering connection between the VPCs.
- **B.** Create a public hosted zone with the same name.
- **C.** Share the private hosted zone with account B by using AWS RAM, and accept the share in account B.
- **D.** Authorize the association in account A. Associate the zone with the VPC from account B.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

A private hosted zone can be associated with a VPC in another account. An administrator in account A creates a VPC association authorization, and an administrator in account B then associates the VPC with the zone. The VPC must have DNS resolution and DNS hostnames enabled.
- A: Peering does not make a private hosted zone available to the other VPC. The zone must be associated with that VPC.
- B: A public zone would expose the internal records to the internet.
- C: Private hosted zones themselves are not shared through AWS RAM, so cross-account association uses an association authorization. Route 53 Profiles, which can be shared through AWS RAM, are another way to apply DNS settings at scale.
</details>

## Question #288

A company has applications in a VPC that must resolve hostnames in the on-premises domain corp.local, which only the on-premises DNS servers know. The VPC is connected to the data center through AWS Direct Connect. What should a CloudOps engineer configure to meet this requirement?

- **A.** A Resolver outbound endpoint with a forwarding rule for corp.local to the on-premises DNS servers
- **B.** A private hosted zone named corp.local with a copy of each on-premises DNS record in it
- **C.** A DHCP options set that points the VPC only at the on-premises DNS server IP addresses
- **D.** A Route 53 VPC Resolver inbound endpoint that the on-premises DNS servers are able to forward queries to

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

An outbound endpoint lets Route 53 VPC Resolver send queries out of the VPC. A forwarding rule for corp.local sends matching queries to the on-premises DNS servers over Direct Connect, while all other queries are still resolved by Route 53 VPC Resolver.
- B: Copying records by hand goes out of date and duplicates the on-premises DNS data.
- C: Sending all queries to on-premises servers breaks resolution of AWS private names and makes every lookup depend on the hybrid link.
- D: Inbound endpoints handle the opposite direction: they let on-premises servers resolve names in AWS.
</details>

## Question #289

A company's on-premises servers must resolve records in an Amazon Route 53 private hosted zone named aws.example.com that is associated with a VPC. The data center connects to the VPC through an AWS Site-to-Site VPN connection. What should a CloudOps engineer do to meet this requirement?

- **A.** Create a Resolver outbound endpoint in the VPC. Associate a forwarding rule for aws.example.com.
- **B.** Point the on-premises servers directly at the Amazon DNS server address at the base of the VPC CIDR block plus two.
- **C.** Create a Resolver inbound endpoint in the VPC. Forward aws.example.com from on-premises DNS to it.
- **D.** Change the private hosted zone into a public hosted zone.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

An inbound endpoint gives Route 53 VPC Resolver IP addresses in the VPC that on-premises DNS servers can reach over the VPN. A conditional forwarder for aws.example.com on the on-premises servers sends those queries to the endpoint, which answers from the private hosted zone.
- A: Outbound endpoints send queries from the VPC to other DNS servers, which is the opposite direction.
- B: The Amazon-provided DNS server cannot be reached from outside the VPC, so on-premises servers cannot query it directly.
- D: A private hosted zone cannot be converted into a public zone, and publishing internal records is a security risk.
</details>

## Question #290

A company runs the same application in us-east-1, eu-west-1, and ap-southeast-1. Users around the world must be sent to the AWS Region that gives them the fastest response, and traffic must avoid any Region that becomes unhealthy. Which Amazon Route 53 configuration will meet these requirements?

- **A.** Geolocation records for each continent, with a default record for others
- **B.** Weighted records with equal weights for each Region and no health checks
- **C.** Latency-based records for each Region, with health checks associated
- **D.** A simple record with all three load balancer addresses as its values

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Latency-based routing answers with the Region that has the lowest measured network latency for the user. With health checks, Route 53 skips an unhealthy Region and answers with the next best one.
- A: Geolocation routes by the user's location, not by measured latency, so some users might not get the fastest Region.
- B: Equal weights spread users across Regions regardless of latency, and without health checks a failed Region keeps receiving traffic.
- D: A simple record with several values returns them in random order, with no latency awareness or health checks.
</details>

## Question #291

A company has a licensing agreement that requires users in Germany to be served by an application stack in eu-central-1. All other users must be served by a stack in us-east-1. Users whose location cannot be determined must still be served. Which Amazon Route 53 configuration will meet these requirements?

- **A.** Latency-based routing with one record for eu-central-1 and one record for us-east-1
- **B.** Geolocation routing with only a Germany record that points to eu-central-1
- **C.** Geoproximity routing with a large positive bias on the eu-central-1 record and none on us-east-1
- **D.** Geolocation routing with a Germany record for eu-central-1 and a Default record for us-east-1

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Geolocation routing answers based on where the DNS query comes from. A record for Germany sends those users to eu-central-1, and the Default record covers every other location, including queries whose location cannot be determined.
- A: Latency routing would send some users outside Germany to eu-central-1, and some German users could go elsewhere, which breaks the licensing rule.
- B: Without a Default record, Route 53 returns no answer for users outside Germany or for unknown locations.
- C: Geoproximity shifts traffic by distance and bias, so the boundary would not match the borders of Germany.
</details>

## Question #292

A company is migrating a website from an on-premises server to an Application Load Balancer on AWS. The company must send 10% of users to AWS first, increase the share gradually, and move users back if errors appear. Which Amazon Route 53 routing policy will meet these requirements?

- **A.** IP-based routing
- **B.** Failover routing
- **C.** Multivalue answer routing
- **D.** Weighted routing

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Weighted routing splits DNS responses between records in proportion to their weights, such as 90 and 10. Changing the weights shifts traffic gradually, and setting the AWS record's weight to 0 moves users back. A low TTL makes changes take effect faster.
- A: IP-based routing sends users based on their source IP ranges, not by percentage.
- B: Failover routing sends all traffic to the primary while it is healthy, so it cannot send a percentage of users.
- C: Multivalue answer returns several healthy records for clients to choose from. It does not control the share of traffic.
</details>

## Question #293

A company has a small internal service that runs on 6 Amazon EC2 instances without a load balancer. DNS must return up to 8 healthy instance IP addresses at random so that clients spread their requests. Unhealthy instances must not be returned. Which Amazon Route 53 configuration will meet these requirements?

- **A.** Multivalue answer records for each instance, each with its own health check
- **B.** A simple record that lists all 6 instance IP addresses as values of the same record
- **C.** Failover records, with one primary record and five secondary records
- **D.** Latency-based records for each instance in the same AWS Region

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Multivalue answer routing returns up to 8 healthy records, chosen at random, for each query. A health check on each record removes unhealthy instances from the responses. It does not replace a load balancer, but it improves availability for simple cases.
- B: A simple record returns all of its values without health checks, so clients can still receive the addresses of failed instances.
- C: Failover routing supports one primary and one secondary record, and it does not spread traffic across instances.
- D: Latency routing chooses between Regions. Records in the same Region do not spread traffic in a useful way.
</details>

## Question #294

A company needs both example.com (the zone apex) and www.example.com to point to an Application Load Balancer (ALB). A CloudOps engineer tries to create a CNAME record for example.com, and Amazon Route 53 rejects the record. What should the CloudOps engineer do to resolve this issue?

- **A.** Create a TXT record for example.com that contains the ALB's DNS name.
- **B.** Create an MX record for example.com that points to the ALB's DNS name.
- **C.** Create an alias A record for example.com that targets the ALB.
- **D.** Create an A record for example.com with the ALB's current IP addresses.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

DNS does not allow a CNAME record at the zone apex. A Route 53 alias record can point the apex to AWS resources such as an ALB, a CloudFront distribution, or an S3 website endpoint. It follows IP address changes automatically, and queries to alias records for AWS resources have no charge.
- A: TXT records hold text values, such as verification strings. Browsers do not use them to find a website.
- B: MX records direct email delivery. They do not route web traffic.
- D: ALB IP addresses change over time, so a static A record would break.
</details>

## Question #295

A company's security team must log every DNS query that public resolvers send to Amazon Route 53 for the company's public hosted zone. A CloudOps engineer tries to set up query logging to an Amazon CloudWatch Logs log group in eu-west-1, but the log group cannot be selected. What should the CloudOps engineer do to resolve this issue?

- **A.** Enable AWS CloudTrail data events for Route 53 to record every public DNS query in the trail.
- **B.** Enable Resolver query logging for the VPC in eu-west-1 to capture public zone queries.
- **C.** Create the log group in us-east-1. Add a resource policy that allows Route 53 to write to it.
- **D.** Change the hosted zone to a private hosted zone to allow query logging in any AWS Region.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Query logging for public hosted zones sends logs to CloudWatch Logs in the US East (N. Virginia) Region. The log group must be in us-east-1, and a CloudWatch Logs resource policy must allow Route 53 to publish to it.
- A: CloudTrail records Route 53 API calls, such as record changes, not DNS queries.
- B: Resolver query logging records queries made from inside your VPCs. It does not capture queries from public resolvers on the internet.
- D: Changing the zone type would make the domain unreachable from the internet.
</details>

## Question #296

A company will move a website to a new IP address next week. The current A record has a TTL of 86,400 seconds. Users must reach the new address within minutes after the change. What should a CloudOps engineer do to meet this requirement?

- **A.** Keep the TTL at 86,400 seconds, and ask each public DNS resolver to flush its cache after the cutover is done.
- **B.** Delete the record during the cutover. Create a new record with the same name a day later.
- **C.** Lower the TTL to 60 seconds at least a day before the change, and update the record during the cutover.
- **D.** Raise the TTL to 172,800 seconds before the change.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Resolvers cache a record for its TTL. Lowering the TTL in advance, by at least as long as the old TTL, makes sure that cached copies expire quickly. After the cutover, the TTL can be raised again.
- A: You cannot flush the caches of public resolvers that you do not control.
- B: Deleting the record causes failed lookups for a full day.
- D: A longer TTL keeps the old address cached for even longer.
</details>

## Question #297

A company serves a static website from an Amazon S3 bucket through an Amazon CloudFront distribution. Users can also download files directly from the bucket's URL, which bypasses CloudFront and its AWS WAF rules. The bucket uses SSE-KMS encryption. How should a CloudOps engineer make the files reachable only through CloudFront?

- **A.** Add a CloudFront geo restriction that blocks every country except the countries where the users live.
- **B.** Use an origin access identity. Disable Block Public Access.
- **C.** Configure S3 static website hosting. Allow public read access only for the CloudFront edge IP ranges.
- **D.** Use origin access control. Allow only the distribution's ARN in the bucket policy and key policy.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Origin access control (OAC) lets CloudFront sign its requests to the S3 origin. A bucket policy that allows the cloudfront.amazonaws.com service principal only when AWS:SourceArn is the distribution's ARN blocks direct access. OAC supports SSE-KMS, so the key policy must also allow the distribution.
- A: Geo restriction applies to requests that go through CloudFront. It does not stop direct requests to the bucket.
- B: Origin access identity is the legacy method and does not support SSE-KMS, and disabling Block Public Access is unnecessary and risky.
- C: Public read access, even if it is scoped to IP ranges, keeps the bucket publicly reachable and is hard to maintain.
</details>

## Question #298

A training company sells video courses. Each course has hundreds of video files under one path in Amazon CloudFront. Only paying customers can watch the videos, and customers must not be able to share links that work indefinitely. Which solution will meet these requirements with the LEAST development effort?

- **A.** Make the Amazon S3 bucket public, and change the object names every few days.
- **B.** Enable CloudFront geo restriction for the countries of paying customers.
- **C.** Use CloudFront signed cookies with an expiration time for the course path.
- **D.** Use CloudFront signed URLs for each of the hundreds of files in a course.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Signed cookies grant access to many files, such as everything under one path, with one set of cookies. The policy can set an expiration time, so shared access stops working after it expires.
- A: A public bucket can be accessed by anyone who finds an object name, and renaming files does not control access.
- B: Geo restriction controls access by country, not by whether a user has paid.
- D: Signed URLs work, but the application would have to create a signed URL for every file, which is more effort when a course has hundreds of files.
</details>

## Question #299

A company has an Amazon CloudFront distribution that serves images from an Amazon S3 bucket in us-east-1. The company replicates the bucket to us-west-2. CloudFront must serve images from us-west-2 automatically if the primary bucket returns errors. What should a CloudOps engineer configure to meet this requirement?

- **A.** A longer default TTL
- **B.** A Lambda@Edge function that copies each failed image from us-west-2 into us-east-1 on demand
- **C.** Two distributions, and an Amazon Route 53 failover record that points to the second one when needed
- **D.** An origin group with the primary bucket, the secondary bucket, and failover status codes

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

An origin group has a primary and a secondary origin. When the primary returns one of the configured status codes, such as 500, 502, 503, or 504, or the connection fails, CloudFront retries the request against the secondary origin automatically.
- A: Caching helps only for images that are already cached. New or expired requests would still fail.
- B: Copying files on demand is custom code, and the primary bucket would still be failing.
- C: Two distributions with DNS failover are more complex and slower, because DNS changes depend on health checks and caching.
</details>

## Question #300

A company has a multiplayer game that uses UDP and runs on Network Load Balancers in two AWS Regions. Players need static IP addresses that they can allowlist in their firewalls, lower latency over long distances, and failover between Regions within seconds. Which solution will meet these requirements?

- **A.** Use Elastic IP addresses on the NLBs, and ask players to switch addresses during a failure.
- **B.** Use an Amazon CloudFront distribution in front of the NLBs with caching disabled.
- **C.** Use AWS Global Accelerator with endpoint groups for the NLBs in both Regions.
- **D.** Use Amazon Route 53 latency-based routing with health checks for the two NLBs.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Global Accelerator provides two static anycast IP addresses, carries traffic over the AWS global network from the nearest edge location, and supports TCP and UDP. Health checks move traffic to healthy endpoint groups within seconds, without DNS caching delays.
- A: Asking players to switch addresses by hand is not automatic failover.
- B: CloudFront delivers HTTP and HTTPS content. It does not proxy arbitrary UDP traffic, so it cannot front a UDP game.
- D: DNS-based routing gives no static IP addresses that cover both Regions, and failover is slowed by DNS caching.
</details>

## Question #301

A company uses an Application Load Balancer (ALB) as the origin for an Amazon CloudFront distribution that has AWS WAF rules. Users can bypass CloudFront by calling the ALB's DNS name directly. The ALB must accept only requests that come through this distribution. Which combination of steps will meet these requirements? (Select TWO.)

- **A.** Configure cross-zone load balancing.
- **B.** Enable access logs for the ALB, and block direct callers manually when they show up in the logs.
- **C.** Allow inbound traffic on the ALB security group only from the CloudFront managed prefix list.
- **D.** Have CloudFront add a secret custom header. Add an ALB listener rule that requires it.
- **E.** Add a CloudFront geo restriction that blocks the countries where most direct requests come from.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C, D

- A: Cross-zone load balancing spreads traffic across targets. It does not restrict who can reach the ALB.
- B: Blocking callers by hand after the fact is slow and does not prevent the bypass.
- C (correct): The AWS-managed prefix list com.amazonaws.global.cloudfront.origin-facing contains the IP ranges that CloudFront uses to reach origins. Allowing only that prefix list blocks direct requests from other sources.
- D (correct): The prefix list covers every CloudFront distribution, including distributions that other customers own. A secret header that only your distribution adds, checked by an ALB listener rule, makes sure that requests come through your distribution. CloudFront VPC origins, which keep the ALB in private subnets, are another option.
- E: Geo restriction applies only to requests that come through CloudFront, so it does not affect direct calls to the ALB.
</details>

## Question #302

A company needs to redirect old URL paths to new paths and add security headers to every Amazon CloudFront response. The logic is simple, and the company needs the lowest cost. Which solution will meet these requirements?

- **A.** CloudFront Functions on the viewer request and viewer response events
- **B.** An AWS Lambda function behind an ALB that the distribution uses as its origin
- **C.** Lambda@Edge functions on the origin request and origin response events
- **D.** An AWS WAF rule group that rewrites URLs and adds the response headers

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

CloudFront Functions run lightweight JavaScript at edge locations on viewer request and viewer response events, with sub-millisecond startup and very high scale, at a lower price than Lambda@Edge. Redirects and header changes are typical uses. A response headers policy can also add security headers without code.
- B: Sending every request to an origin function adds latency and cost and removes the benefit of edge caching.
- C: Lambda@Edge suits heavier logic, such as network calls, but it costs more, so it is not the cheapest choice for simple logic.
- D: AWS WAF filters requests. It does not rewrite URLs or add response headers to responses.
</details>

## Question #303

A company's video service delivers content through Amazon CloudFront. Because of distribution rights, the service must not serve content to viewers in three specific countries. Which solution will meet this requirement in the MOST operationally efficient way?

- **A.** Create an Amazon Route 53 geolocation record that returns no answer for those three countries.
- **B.** Enable CloudFront geographic restrictions with a block list of those countries.
- **C.** Add a bucket policy that denies requests from the IP ranges of those three countries.
- **D.** Write a Lambda@Edge function that looks up each viewer's country in a third-party API.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

CloudFront geographic restrictions use a GeoIP database to allow or block viewers by country. A block list returns HTTP 403 to viewers in the listed countries, with no code.
- A: DNS answers do not block access to the distribution. Route 53 can only estimate a viewer's location, sometimes from the resolver's address, and viewers can use the distribution's cloudfront.net domain name or a resolver in another country.
- C: Requests to the bucket come from CloudFront, not from viewers, and country IP ranges change often.
- D: A custom function adds latency and cost, and CloudFront already provides country-based restrictions.
</details>

## Question #304

A company uses Amazon Route 53 health checks for a public web server. The health checks always report unhealthy, but the site works for users. The server's security group allows HTTPS only from the company's office and from a list of partner IP addresses. What should a CloudOps engineer do to resolve this issue?

- **A.** Allow inbound HTTPS from the Route 53 health checker IP ranges in the security group.
- **B.** Change the health check to specify the server by its public IP address instead of by its domain name.
- **C.** Increase the health check failure threshold to 10 to report healthy more often.
- **D.** Enable string matching in the health check to ignore connection timeouts from the server.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Route 53 health checkers send requests from AWS IP ranges on the internet, so the security group must allow them. The ranges are published in ip-ranges.json under the ROUTE53_HEALTHCHECKS service, and an AWS-managed prefix list for Route 53 health checks is also available.
- B: The requests would still come from the same Route 53 health checker IP ranges, which the security group blocks, so every check would still fail.
- C: A higher threshold only delays the unhealthy status. Every check still fails.
- D: String matching checks the response body. It cannot help when the request never reaches the server.
</details>

## Question #305

Users cannot connect to a company's application on an Amazon EC2 instance. VPC Flow Logs for the instance's network interface show the inbound request from a user as ACCEPT and show the instance's response to the user's ephemeral port as REJECT. What is the MOST likely cause of this issue?

- **A.** The instance's security group denies the inbound request traffic.
- **B.** The subnet's network ACL denies the outbound response traffic.
- **C.** The route table has no route back to the user's IP address range.
- **D.** The instance's security group denies the outbound response traffic.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Security groups are stateful: if an inbound request is accepted, its response is allowed automatically. A rejected response therefore points to the stateless network ACL, which must allow outbound traffic to the client's ephemeral ports.
- A: The flow log shows the inbound request as ACCEPT, so it was not denied.
- C: A missing route would not appear as a REJECT record for the response. Flow logs show REJECT when a security group or network ACL denies traffic.
- D: Because security groups are stateful, an accepted inbound request means that its response is allowed, whatever the outbound rules say.
</details>

## Question #306

A CloudOps engineer must find which instances in private subnets send the most traffic to the internet through a NAT gateway. VPC flow logs on the NAT gateway's network interface show only the NAT gateway's own IP address as the source of the internet traffic. Which solution will identify the original source instances with the LEAST operational overhead?

- **A.** Use a custom flow log format with pkt-srcaddr and pkt-dstaddr, publish to Amazon S3, and query with Amazon Athena.
- **B.** Enable ALB access logs for the NAT gateway, and sort the requests by the client IP field in each log.
- **C.** Install packet capture software on the NAT gateway, and analyze the captures each day.
- **D.** Enable AWS CloudTrail data events for the NAT gateway to record each connection.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

The pkt-srcaddr and pkt-dstaddr fields show the original packet-level addresses of traffic that passes through an intermediate device such as a NAT gateway. Publishing flow logs to Amazon S3 and querying them with Athena makes it easy to rank instances by bytes sent.
- B: NAT gateways are not load balancers and have no access logs.
- C: NAT gateways are managed by AWS, so you cannot install software on them.
- D: CloudTrail records API calls, not network connections.
</details>

## Question #307

A company has an application on an Amazon EC2 instance in VPC A that cannot connect to a database on port 5432 on an instance in VPC B. The VPCs are connected through a transit gateway, and the path involves several route tables, security groups, and network ACLs. Which tool will MOST quickly identify the component that blocks the path?

- **A.** Amazon CloudWatch Synthetics
- **B.** AWS Trusted Advisor
- **C.** Amazon Inspector network reachability findings
- **D.** VPC Reachability Analyzer

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Reachability Analyzer analyzes the network configuration between a source and a destination without sending packets. It reports whether the destination is reachable and, if it is not, which component blocks the path, such as a missing transit gateway route, a security group rule, or a network ACL rule.
- A: Synthetics canaries can show that a connection fails, but not which configuration component causes the failure.
- B: Trusted Advisor checks for best practices. It does not analyze a specific network path.
- C: Inspector network reachability findings show which ports on instances are exposed to networks such as the internet. They do not trace a specific path between two resources to show what blocks it.
</details>

## Question #308

Users report that some of a company's API calls through an Application Load Balancer take more than 10 seconds. A CloudOps engineer must determine whether the time is spent in the load balancer or in the backend targets for each slow request. Which data source should the CloudOps engineer use?

- **A.** ALB access logs, comparing the request, target, and response processing time fields
- **B.** VPC Flow Logs for the ALB network interfaces, comparing the start and end time of each record
- **C.** The ALB's HealthyHostCount metric, comparing the number of healthy targets during each request
- **D.** AWS CloudTrail management events for Elastic Load Balancing, comparing the event times of each call

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Each ALB access log entry records request_processing_time, target_processing_time, and response_processing_time. A large target_processing_time shows that the backend was slow, while large values in the other fields point to the load balancer or the client connection. The TargetResponseTime metric shows the same trend in aggregate.
- B: Flow logs aggregate traffic over capture windows and do not show HTTP request timings.
- C: HealthyHostCount shows how many targets are healthy. It does not show the latency of individual requests.
- D: CloudTrail records API calls that manage the load balancer, not client requests.
</details>

## Question #309

A company has an Amazon CloudFront distribution in front of a product catalog. The cache hit ratio is 15%. The cache key includes a session cookie, tracking query strings such as utm_source, and the User-Agent header. The catalog content does not depend on any of these values. Which solution will MOST improve the cache hit ratio?

- **A.** Add more origins to an origin group to spread cache misses across several origin servers.
- **B.** Enable Origin Shield in a Region far from the origin to share one cache across more edge locations.
- **C.** Use a cache policy that leaves cookies, the tracking query strings, and User-Agent out of the cache key.
- **D.** Lower the minimum TTL in the cache policy to 0 seconds to refresh objects more often.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Every value in the cache key creates a separate cached object, so including cookies, tracking parameters, and User-Agent splits the cache into many copies of the same content. A cache policy that includes only values that change the response raises the hit ratio. An origin request policy can still forward values that the origin needs without adding them to the cache key.
- A: Origin groups are for failover. They do not change how often CloudFront finds objects in its cache.
- B: Origin Shield can help, but it should be placed in the Region closest to the origin, and it does not fix a fragmented cache key.
- D: A lower TTL makes objects expire sooner, which lowers the hit ratio.
</details>

## Question #310

A company deploys updates to main.js in the Amazon S3 origin of an Amazon CloudFront distribution. After a deployment, many users still receive the old version for up to 24 hours, which is the file's TTL. Users must get new versions right after each deployment from now on. Which combination of steps will meet this requirement? (Select TWO.)

- **A.** Enable S3 Versioning for the origin bucket to make CloudFront fetch the newest version.
- **B.** Create a CloudFront invalidation for /main.js right after the current deployment.
- **C.** Use versioned file names, such as main.3f2a1c.js. Update the HTML references.
- **D.** Increase the default TTL to 7 days to make CloudFront check the origin less often.
- **E.** Enable CloudFront standard logging to remove stale objects from the edge locations.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B, C

- A: S3 Versioning keeps object versions in the bucket. CloudFront still serves its cached copy until the TTL expires.
- B (correct): An invalidation removes the cached object from edge caches, so the next request fetches the new file from the origin. It fixes the current deployment, and invalidation paths beyond the monthly free allowance are charged.
- C (correct): Versioned file names give each release a new URL that is not in any cache, so users get the new file at once while long TTLs stay in place. This is the recommended long-term approach.
- D: A longer TTL makes stale content last even longer.
- E: Logging records requests. It does not remove anything from the cache.
</details>

## Question #311

A company has an Amazon CloudFront distribution that uses a custom origin, origin.example.com, over HTTPS. After the origin team replaced the origin's certificate with a self-signed certificate, CloudFront started to return HTTP 502 errors. What should a CloudOps engineer do to resolve this issue?

- **A.** Increase the origin response timeout in the distribution settings from 30 to 60 seconds.
- **B.** Change the viewer protocol policy to allow HTTP and remove the need for viewer certificates.
- **C.** Install a certificate on the origin from a trusted CA that covers origin.example.com.
- **D.** Invalidate all paths in the distribution to make CloudFront fetch new copies of objects.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

CloudFront validates the origin's certificate when it connects over HTTPS. A self-signed certificate, or one whose name does not match the origin domain, makes the TLS handshake fail, and CloudFront returns 502 Bad Gateway. A certificate from a trusted CA that covers the origin name fixes the problem.
- A: The timeout setting affects slow responses, which cause 504 errors. Here the TLS handshake fails before any response.
- B: The viewer protocol policy controls the viewer side. The failure is on the connection from CloudFront to the origin.
- D: Invalidations clear cached objects. They do not fix the connection to the origin.
</details>

## Question #312

A company has an Amazon CloudFront distribution in front of an Application Load Balancer. The distribution returns HTTP 504 errors for a reporting endpoint. The origin needs about 45 seconds to generate each report. Other endpoints work normally. What should a CloudOps engineer do to resolve this issue?

- **A.** Increase the origin response timeout for the origin to more than 45 seconds.
- **B.** Replace the ALB origin with an Amazon S3 bucket that serves the reporting endpoint.
- **C.** Add a geo restriction to allow only users near the origin to call the endpoint.
- **D.** Lower the distribution's default TTL to refresh the reports more often.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

CloudFront waits for the origin response timeout, 30 seconds by default, before it gives up and returns 504 Gateway Timeout. Raising the timeout above 45 seconds (values above 120 seconds need a quota increase) lets the report finish. Making the report asynchronous is a better long-term fix.
- B: S3 cannot run the report generation logic.
- C: Distance to the origin is not the cause. The origin itself takes 45 seconds.
- D: TTL affects caching of successful responses. It does not let slow requests finish.
</details>

## Question #313

A company serves static images through Amazon CloudFront. The images always show Miss in the X-Cache response header. The origin sends Cache-Control: no-store on every response, and the cache policy uses the origin's cache headers with a minimum TTL of 0. What should a CloudOps engineer do to make CloudFront cache the images?

- **A.** Change the origin to send Cache-Control: max-age for images, or set a minimum TTL in the cache policy.
- **B.** Enable HTTP/3 for the distribution to serve the image requests from the edge caches.
- **C.** Enable automatic compression in the cache policy to make the images small enough to cache.
- **D.** Add the images' query strings to the cache key to give each image request its own cache entry.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

With a minimum TTL of 0, CloudFront follows the origin's Cache-Control headers, and no-store tells it not to cache. Sending a max-age value for images from the origin, or raising the minimum TTL in the cache policy, lets CloudFront cache them.
- B: HTTP/3 changes the protocol between viewers and CloudFront. It does not affect caching rules.
- C: Compression reduces object size. It does not override caching directives.
- D: Adding values to the cache key splits the cache further, and it does not change the no-store directive.
</details>

## Question #314

A company runs Amazon ECS tasks on AWS Fargate in private subnets that have no NAT gateway. The tasks fail to start with an error that says that they cannot pull the container image from Amazon ECR. Which combination of VPC endpoints is required for the tasks to pull images? (Select TWO.)

- **A.** A gateway VPC endpoint for Amazon DynamoDB, where ECR stores image manifests
- **B.** An interface VPC endpoint for AWS Systems Manager, which ECS uses to pull
- **C.** An interface VPC endpoint for Amazon EC2, which Fargate uses for images
- **D.** Interface VPC endpoints for com.amazonaws.region.ecr.api and ecr.dkr
- **E.** A gateway VPC endpoint for Amazon S3, where ECR stores image layers

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D, E

- A: ECR does not store manifests in DynamoDB, and no DynamoDB endpoint is needed to pull images.
- B: Systems Manager endpoints are not used to pull container images.
- C: Fargate does not need an EC2 endpoint to pull images from ECR.
- D (correct): Pulling an image calls the ECR API (ecr.api) for authentication and metadata and the Docker registry endpoint (ecr.dkr) for the image itself. Without internet access, the tasks need interface endpoints for both.
- E (correct): ECR stores image layers in Amazon S3, so a gateway endpoint for S3 on the private route tables is also needed. If the tasks send logs to CloudWatch Logs, a logs interface endpoint is needed too.
</details>

## Question #315

A company has an AWS Site-to-Site VPN connection that uses BGP, and both tunnels show UP. On-premises hosts cannot reach instances in the VPC's private subnets. The on-premises router receives the VPC CIDR block through BGP correctly. What should a CloudOps engineer check to resolve this issue?

- **A.** Verify that route propagation from the virtual private gateway is enabled in the subnets' route tables.
- **B.** Verify that the customer gateway has an Elastic IP address that is attached to an Amazon EC2 instance in the VPC.
- **C.** Verify that the VPN connection uses static routing instead of BGP.
- **D.** Verify that an internet gateway is attached to the VPC.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

The tunnels are up and the on-premises side has the VPC routes, so the missing piece is the return path. Turning on route propagation for the virtual private gateway in the private subnets' route tables adds the on-premises prefixes learned through BGP. Security groups and network ACLs must also allow the traffic.
- B: The customer gateway is the on-premises device. It is not an Elastic IP address on an AWS instance.
- C: BGP is working, and switching to static routing would not add routes to the VPC route tables.
- D: VPN traffic uses the virtual private gateway, not an internet gateway.
</details>

## Question #316

A company has VPC A and VPC B attached to a transit gateway. Both attachments are associated with the same transit gateway route table, which has propagated routes for both VPC CIDR blocks. Instances in VPC A still cannot reach VPC B. What is the MOST likely cause of this issue?

- **A.** The transit gateway needs an internet gateway attachment to route traffic between the two VPCs.
- **B.** Transit gateways do not support traffic between two VPCs that are attached to the same route table.
- **C.** VPC A's subnet route tables have no route that sends VPC B's CIDR block to the transit gateway.
- **D.** VPC A and VPC B must be peered with each other in addition to being attached to the transit gateway.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

The transit gateway route table handles routing between attachments, but each VPC's own subnet route tables must also send traffic for the other VPC's CIDR block to the transit gateway. VPC B also needs a return route.
- A: Transit gateways route between attachments directly. Internet gateways are attached to VPCs, not to transit gateways.
- B: Attachments that share a route table with routes to each other can communicate. This is a common design.
- D: Peering is not needed when both VPCs route through the transit gateway.
</details>

## Question #317

A company runs a TCP-based application on Amazon EC2 instances. A partner must allowlist the application's IP addresses in its firewall, so each Availability Zone needs a static IP address. The application must handle millions of requests each second. Which solution will meet these requirements?

- **A.** Use an Application Load Balancer. Give the partner the IP addresses that its DNS name currently resolves to.
- **B.** Use an Amazon CloudFront distribution. Give the partner the published IP ranges for all CloudFront edge locations.
- **C.** Use an Amazon Route 53 simple record. Point the record to the public IP address of each EC2 instance.
- **D.** Use a Network Load Balancer. Associate an Elastic IP address with the load balancer in each Availability Zone.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

A Network Load Balancer works at the transport layer and handles millions of requests per second. An internet-facing Network Load Balancer can have one Elastic IP address for each Availability Zone, which gives the partner static addresses.
- A: The IP addresses of an Application Load Balancer can change over time, so they are not safe to allowlist.
- B: CloudFront IP ranges are shared, very large, and change over time, so this does not give the partner a small static list.
- C: This exposes each instance directly, gives no load balancing, and the addresses change when instances are replaced.
</details>

## Question #318

A global streaming company hosts its application on AWS. The company needs to know when internet problems, such as an ISP outage in a specific city, affect its users' latency and availability, and which users are affected. Which service should a CloudOps engineer use to meet these requirements?

- **A.** Amazon CloudWatch Network Flow Monitor
- **B.** AWS Health Dashboard
- **C.** VPC Flow Logs
- **D.** Amazon CloudWatch Internet Monitor

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Internet Monitor uses AWS's view of global internet traffic to measure performance and availability between your application and its users, broken down by city, network (ASN), and Region. It creates health events when internet issues affect your users and can suggest changes, such as serving users from different Regions.
- A: Network Flow Monitor measures traffic between workloads inside AWS, not the internet path to end users.
- B: The Health Dashboard reports events that affect AWS services and your resources, not problems with third-party ISPs.
- C: Flow logs record traffic metadata for VPC network interfaces. They do not measure user experience across the internet.
</details>

## Question #319

A company connects its data center to a VPC by using an AWS Site-to-Site VPN connection over the internet. The company transfers large datasets every day and needs a dedicated private connection that does not use the internet. Which solution will meet these requirements?

- **A.** Add a second Site-to-Site VPN connection. Configure both connections to use the same customer gateway device.
- **B.** Create an AWS Global Accelerator accelerator. Send the data center's traffic to the accelerator's static IP addresses.
- **C.** Order an AWS Direct Connect connection. Create a private virtual interface to the VPC's virtual private gateway.
- **D.** Create an Amazon CloudFront distribution in front of the VPC. Send the data center's traffic to the distribution.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Direct Connect links the data center to an AWS Direct Connect location over a dedicated Ethernet fiber-optic connection, bypassing internet service providers. A private virtual interface gives access to the VPC.
- A: A second VPN connection adds resilience, but the traffic still travels over the internet.
- B: Global Accelerator improves paths for internet users to AWS endpoints. The data center's traffic still starts on the internet.
- D: CloudFront delivers content to viewers. It is not a private connection from a data center to a VPC.
</details>

## Question #320

A company's remote employees connect to an AWS Client VPN endpoint successfully, but they cannot reach application servers in a private subnet of the associated VPC. The servers' security group allows traffic from the Client VPN endpoint's security group. What should a CloudOps engineer check FIRST?

- **A.** Verify that an authorization rule allows the users' group to access the private subnet's CIDR range.
- **B.** Verify that each employee's laptop has a public IP address that is registered in the VPC's route tables.
- **C.** Verify that the private subnet has a NAT gateway for the VPN clients to reach the servers.
- **D.** Verify that the Client VPN endpoint uses split tunneling for all traffic to use the tunnel.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Client VPN authorization rules control which networks connected users can reach. Without a rule that allows the users, or their Active Directory or SAML group, to reach the subnet's CIDR range, connections succeed but traffic to that network is dropped. The Client VPN route table also needs a route to the destination.
- B: Client VPN assigns client addresses from its own CIDR range. Employees' public IP addresses do not go into VPC route tables.
- C: NAT gateways provide outbound internet access. VPN clients do not need them to reach private resources.
- D: Split tunneling sends only VPC-bound traffic through the VPN, which is the opposite of what this option says, and it does not grant access to subnets.
</details>

## Question #321

A company attached an AWS Lambda function to private subnets so that the function can reach an Amazon RDS database. Since then, the function times out when it calls a third-party payment API on the internet. What should a CloudOps engineer do to resolve this issue?

- **A.** Assign a public IP address to the function's network interfaces through the Lambda console.
- **B.** Increase the function timeout to 15 minutes to give the payment API call time to complete.
- **C.** Move the function into a public subnet to use the internet gateway route of the subnet.
- **D.** Add a NAT gateway path for the function's private subnets. Keep the function in the VPC.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Lambda functions that are attached to a VPC get only private IP addresses, so they need a NAT gateway (zonal or regional) to reach the internet. Routing the function's subnets through NAT keeps database access and restores internet access.
- A: Lambda does not support public IP addresses on the network interfaces that it creates.
- B: The call fails because there is no network path, so a longer timeout only delays the failure.
- C: Even in a public subnet, the function's network interfaces have no public IP addresses, so the internet gateway route does not help.
</details>

## Question #322

A company uses a single AWS Direct Connect connection to reach its VPCs. During a recent fiber cut, all connectivity to AWS was lost for 6 hours. The company needs a low-cost backup path that takes over automatically. Which solution will meet these requirements?

- **A.** Order a second Direct Connect connection in the same location on the same router at the same speed.
- **B.** Add an AWS Site-to-Site VPN to the same virtual private gateway or transit gateway. Use BGP for failover.
- **C.** Ask the on-premises team to route traffic through the public internet to the instances' public IPs.
- **D.** Configure Direct Connect SiteLink.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

A Site-to-Site VPN over the internet is a low-cost backup for Direct Connect. When both use BGP with the same gateway, AWS prefers the Direct Connect path while it is up and fails over to the VPN automatically when the Direct Connect BGP session goes down.
- A: A second connection on the same router and in the same location shares the same failure points, and it costs more than a VPN.
- C: Routing to public IP addresses over the internet exposes resources and is not an automatic, private failover.
- D: SiteLink connects on-premises sites to each other through Direct Connect locations. It does not back up a single failed connection.
</details>

## Question #323

A CloudOps engineer tries to create a VPC peering connection between VPC A (10.0.0.0/16) and VPC B (10.0.128.0/17). The request fails. Why does the request fail?

- **A.** VPC peering requires that both VPCs use exactly the same CIDR block size, such as /16.
- **B.** VPC peering is allowed only between VPCs that are in two different AWS accounts.
- **C.** The CIDR blocks of the two VPCs overlap, and peering does not allow overlapping CIDR blocks.
- **D.** The two VPCs must be in different AWS Regions before any peering connection between them can be created.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

10.0.128.0/17 falls inside 10.0.0.0/16, so the ranges overlap. A VPC peering connection cannot be created between VPCs with overlapping IPv4 CIDR blocks. Re-addressing one VPC, or using PrivateLink for specific services, solves this.
- A: Peered VPCs can use different CIDR block sizes as long as the ranges do not overlap.
- B: Peering works between VPCs in the same account or in different accounts.
- D: Peering works both within a Region and across Regions.
</details>

## Question #324

A company has an Amazon ECS service on AWS Fargate. Tasks stop shortly after they start, and the reason is not visible. The task definition does not configure any logging. What should a CloudOps engineer do to see the container's output?

- **A.** Enable AWS CloudTrail data events for ECS.
- **B.** Configure VPC Flow Logs for the task's network interface to see the output that the container wrote.
- **C.** Connect to the Fargate host with SSH, and read the Docker logs in the host's /var/log directory.
- **D.** Add the awslogs log driver to the task definition.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

The awslogs log driver, or FireLens for routing to other destinations, sends the container's stdout and stderr to CloudWatch Logs. The task's stopped reason and the container exit code in the ECS console also help explain why tasks stop. The task execution role needs permission to write the logs.
- A: CloudTrail records ECS API calls, not container output.
- B: Flow logs record network traffic metadata, not application output.
- C: Fargate hosts are managed by AWS, so there is no SSH access to them.
</details>

## Question #325

A company's application on Amazon EC2 instances intermittently fails to receive connections. A CloudOps engineer must determine whether security groups or network ACLs are rejecting traffic to the instances' network interfaces. The CloudOps engineer must be able to query the results. Which solution will meet these requirements?

- **A.** Create an AWS CloudTrail trail with data events for the VPC that publishes to Amazon S3. Query the events by using Amazon Athena.
- **B.** Enable detailed monitoring on the instances. Create an Amazon CloudWatch dashboard that shows the NetworkPacketsIn metric.
- **C.** Create a VPC flow log with the REJECT filter that publishes to Amazon CloudWatch Logs. Query the logs by using CloudWatch Logs Insights.
- **D.** Enable access logs on the security groups and network ACLs. Query the access logs by using Amazon CloudWatch Logs Insights.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

VPC Flow Logs capture information about the IP traffic to and from network interfaces, including whether security groups and network ACLs accepted or rejected the traffic. Publishing to CloudWatch Logs lets the engineer query the records with Logs Insights.
- A: CloudTrail records API calls, not network traffic. Rejected packets do not appear in a trail.
- B: NetworkPacketsIn counts packets that the instance received. It does not show packets that were rejected before reaching the instance.
- D: Security groups and network ACLs do not have their own access logs. VPC Flow Logs provide this information.
</details>
