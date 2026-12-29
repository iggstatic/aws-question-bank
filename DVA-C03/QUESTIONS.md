# AWS Certified Developer - Associate (DVA-C03)

> **Service availability (checked December 2026):** some questions cover services that are closed to new customers. Existing customers can still use them, and the answers remain the best option listed, but check the [current exam guide](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03.html) for what is in scope.
>
> - **Closed to new customers:** Amazon Bedrock Agents (now Agents Classic).
>
> Source: [AWS services in maintenance](https://docs.aws.amazon.com/general/latest/gr/maintenance_services.html).

## Question #1

A retail company has an order service that calls an inventory service with a synchronous HTTP request for every new order. The two services are owned by different teams and are deployed on separate schedules. When the inventory service slows down during sales events, the order service times out and customers see errors. The order service must keep accepting orders even when the inventory service is unavailable. The inventory service must process every order at its own pace. Which solution will meet these requirements?

- **A.** Raise the HTTP client timeout in the order service to 60 seconds to allow slow responses. Retry failed inventory calls with exponential backoff before returning an error.
- **B.** Have the order service send each order to an Amazon SQS queue. Wait for a reply on a response queue from the inventory service before confirming the order.
- **C.** Publish each order to an Amazon SNS topic with an HTTPS subscription for the inventory service. Set a delivery retry policy on the subscription for the endpoint.
- **D.** Have the order service send each order to an Amazon SQS queue. Change the inventory service to poll the queue and delete each message after it updates stock.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

The queue stores orders durably, so the order service succeeds even when the inventory service is down. The inventory service pulls messages when it has capacity, which is the loose coupling the scenario asks for.
- A: A longer timeout and retries keep the two services tightly coupled. If the inventory service is down for longer than the retries, the order still fails.
- B: The order service still waits for the inventory service to answer before it confirms the order. When the inventory service is down, no reply arrives and orders still fail, so the services stay coupled.
- C: SNS pushes messages to the endpoint instead of letting the service pull at its own pace. After the retry policy runs out, undelivered messages are lost unless a dead-letter queue is set, so orders can be dropped during a long outage.
</details>

## Question #2

A developer is building an event flow for a ride-sharing app. When a trip ends, the trip service must notify a billing service, a driver ratings service, and an analytics service. Each service is owned by a different team and scales on its own. Each service must receive every trip event even if it is offline for a few hours. The team plans to add more consumers later without changing the trip service. What should the developer do to meet these requirements?

- **A.** Send trip events to one Amazon SQS queue that all services poll.
- **B.** Have the trip service send each event to three Amazon SQS queues.
- **C.** Publish to an Amazon SNS topic and subscribe each service's HTTPS endpoint.
- **D.** Publish to an Amazon SNS topic and subscribe an SQS queue for each service.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

This is the SNS to SQS fan-out pattern. Each queue holds a copy of every event until its service is ready, and a new consumer only needs a new queue subscribed to the topic.
- A: Consumers of one queue compete for messages, so each trip event reaches only one of the three services. Every service needs its own copy of each event.
- B: Each service gets a copy, but the trip service must know every queue. Adding a consumer means changing the trip service, which the team wants to avoid.
- C: Direct HTTPS delivery depends on the endpoint being reachable. A service that is offline for hours can miss events after the delivery retries run out, because no queue holds them.
</details>

## Question #3

A fintech company processes payment instructions from many merchant accounts. Instructions for the same merchant must be processed in the order they were sent, but different merchants can be processed in parallel. The producer sometimes retries a send after a network timeout, and each retry carries a new timestamp field in the message body. Duplicates from these retries must be dropped. Which combination of steps will meet these requirements? (Select TWO.)

- **A.** Use an SQS FIFO queue with one fixed MessageGroupId for all messages.
- **B.** Turn on content-based deduplication and send no deduplication ID.
- **C.** Use an SQS standard queue with a delivery delay of 5 minutes.
- **D.** Set each MessageDeduplicationId to the payment instruction ID.
- **E.** Use an Amazon SQS FIFO queue with the merchant ID as the MessageGroupId.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D, E

- A: One message group keeps every instruction in order, but it also serializes all merchants. The scenario needs merchants processed in parallel.
- B: Content-based deduplication hashes the message body. Each retry has a new timestamp, so the hash changes and the retry is not treated as a duplicate.
- C: A standard queue does not guarantee order and can deliver duplicates. A delivery delay does not remove retries.
- D (correct): A deduplication ID taken from the instruction stays the same across retries. SQS drops any message with an ID it already accepted within the 5-minute deduplication interval.
- E (correct): Messages in the same message group are delivered in strict order, and different groups can be consumed in parallel. Grouping by merchant gives per-merchant ordering with parallelism across merchants.
</details>

## Question #4

A developer maintains a REST API on Amazon API Gateway. One of its methods uses a Lambda non-proxy integration to start a data export that runs for about 4 minutes and emails a download link to the user when it finishes. The method must return a response to the client within a few seconds. Users report timeouts on this method. Which solution will meet these requirements with the LEAST operational overhead?

- **A.** Create an Amazon SQS queue and a second Lambda function that reads from it. Change the current function to queue the export and return.
- **B.** Turn on provisioned concurrency for the Lambda function. Increase the function memory to shorten the time that each export takes.
- **C.** Raise the API Gateway integration timeout for the method to 5 minutes. Set the Lambda function timeout to match it.
- **D.** In the API Gateway integration request, map X-Amz-Invocation-Type to the static value 'Event'. Leave the code unchanged.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

With the header set to Event, API Gateway invokes the function asynchronously. Lambda queues the event and the method returns at once while the export runs and sends its email, with no new resources.
- A: This also returns quickly, but it adds a queue and a second function to build and run. The asynchronous invocation header gets the same result with one setting.
- B: Provisioned concurrency removes cold starts and more memory adds CPU, but the export still takes minutes. The method would still time out.
- C: The client would still wait about 4 minutes for a response, which breaks the few-seconds requirement. Raising the timeout above 29 seconds can also require a lower account throttle quota.
</details>

## Question #5

A developer is building an API for a document service. Amazon API Gateway invokes an AWS Lambda function synchronously to create a PDF report, which takes 2 to 6 minutes. Mobile clients must get a response within 2 seconds after they submit a request. Clients must then be able to check whether their report is ready and download it. Which solution will meet these requirements?

- **A.** Raise the API Gateway integration timeout and the Lambda function timeout to 10 minutes. Have the function return the finished report in the response to the original request.
- **B.** Turn on provisioned concurrency for the Lambda function and raise its memory to 10,240 MB. Return the finished report in the response to the original request.
- **C.** Start an AWS Step Functions Synchronous Express Workflow from the API with StartSyncExecution. Have the workflow create the report and return the output to the client when it finishes.
- **D.** Save a job record with a new job ID in Amazon DynamoDB, send the job to an Amazon SQS queue, and return HTTP 202 with the job ID. Process the queue with a second Lambda function and add a status route.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

The API returns at once with a job ID, and the queue and worker create the report in the background. The client polls the status route with the job ID and downloads the report when it is ready.
- A: The client would wait minutes for the response, which breaks the 2-second requirement. A longer timeout does not change the synchronous pattern.
- B: More memory and no cold starts may shorten the work a little, but a report still takes minutes. The client still cannot get a response within 2 seconds.
- C: A synchronous workflow makes the client wait until the report is done. Express Workflows also have a maximum duration of 5 minutes, and some reports take 6.
</details>

## Question #6

A developer is building a checkout API for an online store. Each request must run three steps in order: validate the cart, reserve stock, and calculate tax. All three steps finish in under 5 seconds. The API must return the combined result of the steps in the HTTP response. The developer wants AWS Step Functions to handle retries between the steps. Which solution will meet these requirements?

- **A.** Create a Standard Workflow that API Gateway starts with StartExecution.
- **B.** Create a Standard Workflow and have the client poll DescribeExecution.
- **C.** Create an Asynchronous Express Workflow that API Gateway starts with StartExecution calls.
- **D.** Create a Synchronous Express Workflow that API Gateway starts with StartSyncExecution.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

A Synchronous Express Workflow starts, waits until it completes, and returns the output. API Gateway can pass that output straight back in the HTTP response, and the workflow handles retries between steps.
- A: StartExecution returns as soon as the execution starts, with only an execution ARN. The API cannot return the result of the steps in the same response.
- B: Polling moves the waiting to the client and needs extra requests. The API itself still does not return the combined result in its response.
- C: Asynchronous Express Workflows confirm that the workflow started but do not wait for it to finish. The result is not available in the HTTP response.
</details>

## Question #7

A developer has a Python application on Amazon ECS that uses the AWS SDK to call Amazon S3, Amazon SQS, and Amazon DynamoDB. During traffic spikes, some calls fail with throttling errors after the default number of attempts. The developer wants every AWS client in the container to make up to 6 attempts with exponential backoff and jitter. The same container image runs in three environments, and the application code must not change. What should the developer do to meet these requirements?

- **A.** Add a redrive policy with a maxReceiveCount of 6 to the SQS queue.
- **B.** Set AWS_RETRY_MODE=adaptive in the task definition and keep default attempts.
- **C.** Wrap each SDK call in a retry loop with a 1-second sleep.
- **D.** Set AWS_RETRY_MODE=standard and AWS_MAX_ATTEMPTS=6 in the task definition.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Standard mode retries with exponential backoff and full jitter, and AWS_MAX_ATTEMPTS raises the attempt count. The SDK reads both environment variables, so every client changes without a code change.
- A: A redrive policy controls how many times a consumer can receive a message before it moves to a dead-letter queue. It does not retry the SDK calls to S3 and DynamoDB that are throttled.
- B: Adaptive mode adds client-side rate limiting, but the attempt count stays at the default. The calls would still stop after the default number of attempts.
- C: This changes the application code, which is not allowed. A fixed 1-second sleep also has no backoff or jitter.
</details>

## Question #8

In a payments application, an AWS Lambda function processes messages from an Amazon SQS standard queue, and each message has a unique payment ID. Logs show that some messages are processed twice, which charges customers twice. The developer must stop the duplicate charges. What should the developer do to meet these requirements?

- **A.** Before charging, read the payment ID from an Amazon DynamoDB table with an eventually consistent GetItem call. If the ID is not found, charge the customer and then write the ID.
- **B.** Set the visibility timeout on the SQS queue to six times the function timeout. Keep the function code the same and rely on the longer timeout against repeat deliveries.
- **C.** Before charging, write the payment ID to an Amazon DynamoDB table with a condition expression that the ID does not already exist. Skip the charge when the conditional write fails.
- **D.** Delete each message from the SQS queue as the first step in the function, before any other work. Charge the customer only after the DeleteMessage call returns successfully.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

The conditional write records each payment ID once, and a second attempt fails the condition and skips the charge. This makes the function idempotent, which AWS recommends for event source mappings that deliver at least once.
- A: Two copies of a message processed at the same time can both find no record and both charge. A read followed by a separate write is not atomic, and an eventually consistent read can also miss a recent write.
- B: A longer visibility timeout reduces redelivery while a message is in progress. A standard queue still delivers at least once, so a duplicate can still arrive and be charged.
- D: A standard queue can deliver a second copy that the function receives anyway. Deleting first also loses the payment if the charge then fails.
</details>

## Question #9

A logistics company uses an AWS Step Functions workflow to book shipments through a carrier API. The Task state that calls the API sometimes fails with a timeout error that usually clears within a minute. The carrier asks clients not to retry at fixed intervals, because synchronized retries overload its API. The developer wants the state to retry with growing delays and random jitter. If every retry fails, the workflow must send the shipment to a manual review queue instead of failing. What should the developer do to meet these requirements?

- **A.** Add a Catch field for States.Timeout that routes back to the same Task state. Add a Wait state with a fixed 10-second delay before the Task state runs again after each error.
- **B.** Set TimeoutSeconds on the Task state to 120 seconds. Add an Amazon EventBridge rule that matches failed workflow executions and sends each shipment to the review queue.
- **C.** Add a Retry field for States.Timeout with IntervalSeconds, MaxAttempts, BackoffRate, and JitterStrategy set to FULL. Add a Catch field that routes States.ALL to a state that queues the shipment.
- **D.** Add a Retry field for States.ALL with MaxAttempts set to 0 and BackoffRate set to 2. Add a Catch field that routes States.Timeout errors to a state that queues the shipment.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

The Retry field multiplies the interval by BackoffRate after each attempt, and JitterStrategy FULL randomizes each delay. When the retries are used up, the Catch field moves the execution to the fallback state instead of failing.
- A: A fixed delay has no backoff or jitter, and a loop back to the Task state has no limit on attempts. This builds retry logic by hand that the Retry field already provides.
- B: A longer task timeout does not retry the call, and the workflow still fails. Handling the failure afterward with EventBridge does not meet the requirement that the workflow does not fail.
- D: A MaxAttempts value of 0 means the error is never retried. The workflow would go to the fallback on the first timeout.
</details>

## Question #10

A developer manages an Amazon API Gateway REST API that forwards POST requests to an AWS Lambda function. A partner integration calls the API about 2 million times each day. Many requests arrive without the required customerId query string parameter or with a body that is missing required fields. The function wastes invocations on these bad requests. The API must reject them before they reach the function. Which solution will meet these requirements with the LEAST operational overhead?

- **A.** Attach an AWS WAF web ACL to the API Gateway stage with a string match rule for each required field. Block each request that does not match all of the rules.
- **B.** Add a Lambda request authorizer to the method that reads the incoming request and checks the parameter and the body fields. Return a Deny policy for each request that fails the checks.
- **C.** Add validation code at the start of the Lambda function that checks the customerId parameter and each required body field. Return a 400 status code with an error message when a check fails.
- **D.** Define a model with a JSON schema for the request body and mark customerId as a required query string parameter. Turn on an API Gateway request validator for the body and parameters.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

API Gateway checks required parameters and validates the body against the model before the integration runs. Invalid requests get a 400 response and never invoke the function.
- A: WAF rules can match strings, but writing a rule for every field is more work than a schema and does not validate the body structure. Request validation is the built-in feature for this.
- B: Lambda authorizers receive headers, query strings, and context, not the request body, so the body checks cannot work. It also adds a second function to maintain.
- C: The function would still be invoked for every bad request. The scenario needs the API to reject them before the function runs.
</details>

## Question #11

A company is replacing a legacy order backend with a new HTTP service. Existing mobile clients send JSON with the fields custName and qty, but the new service expects customer_name and quantity inside a nested order object. The developer cannot update the mobile clients or the new service. The API runs on Amazon API Gateway. Which solution will meet these requirements?

- **A.** Create a REST API with an HTTP proxy integration to the new service. Add a request validator to the method with a model that describes the new request format.
- **B.** Create a REST API with an HTTP proxy integration to the new service. Define stage variables that map each old field name to the name the new service expects.
- **C.** Create a REST API with a non-proxy HTTP integration to the new service. Add a mapping template to the integration request that rebuilds the body in the new format.
- **D.** Create an HTTP API with an HTTP proxy integration to the new service. Use parameter mapping on the route to rename custName and qty in the request body.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

A mapping template is a Velocity Template Language script that runs on the integration request. It can read the old fields and write the nested object that the new service expects, with no change to clients or service.
- A: A request validator only checks a request against a model. It rejects requests that do not match instead of changing them, so every existing client would fail.
- B: Stage variables hold configuration values such as an endpoint name. They do not rewrite a request body, and a proxy integration passes the body through as it is.
- D: HTTP API parameter mapping can change headers, query strings, and paths, but HTTP APIs do not support request body transformation. The body would reach the service unchanged.
</details>

## Question #12

A SaaS company exposes a weather data API to partner companies. Each partner must have its own key, a monthly request quota, and a request rate limit that depends on the partner's tier. The backend is an AWS Lambda function. The company wants to use built-in Amazon API Gateway features instead of custom code. Which solution will meet these requirements?

- **A.** Create a REST API and an API key for each partner. Add a usage plan with throttle and quota settings for each tier, and associate each key with its plan.
- **B.** Create an HTTP API and set route-level throttling on each route of the API. Give each partner tier its own route path that returns the same weather data.
- **C.** Create an HTTP API with a Lambda authorizer that looks up each partner key in a table. Count each partner's requests in Amazon DynamoDB and reject calls over the tier limits.
- **D.** Create a REST API and set stage-level and method-level throttling limits on the deployment stage. Issue one shared API key that all of the partners send with their requests.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

REST APIs support API keys and usage plans, which set a rate limit, a burst, and a quota for the keys associated with each plan. Partners get their own key and their tier's limits with no custom code.
- B: Route throttling applies to everyone who calls the route, not to each partner. HTTP APIs have no per-client quotas, and duplicating routes for tiers is hard to maintain.
- C: This builds key checks and quota counting in custom code, which the company wants to avoid. HTTP APIs do not offer API keys or usage plans.
- D: Stage and method throttling apply to all callers together, and one shared key cannot identify partners. There would be no quota or rate limit for each partner.
</details>

## Question #13

A single-page application at https://app.example.com calls an Amazon API Gateway REST API on a different domain. The GET method uses a Lambda proxy integration. The developer enabled CORS on the resource in the console and redeployed the API. The browser preflight request succeeds, but the GET request fails with an error that says the Access-Control-Allow-Origin header is missing. What is the MOST likely cause of this issue?

- **A.** The method has no integration response mapping that adds the CORS header.
- **B.** The Lambda function does not return the Access-Control-Allow-Origin header.
- **C.** The resource has no OPTIONS method set up to answer browser preflight requests.
- **D.** The OPTIONS response allows a different origin than the domain of the app.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

With a Lambda proxy integration, the backend must return the CORS headers itself, because there is no integration response for API Gateway to add them. The function must include the header in its response.
- A: Integration response mappings apply to non-proxy integrations. A proxy integration returns the function's response as it is, so there is no mapping to configure.
- C: The preflight request succeeds, so the OPTIONS method exists and answers correctly. The failure is on the GET response.
- D: If the allowed origin did not match, the preflight request would fail. The browser reports that the header is missing from the GET response, not that it is wrong.
</details>

## Question #14

A developer wrote an AWS Lambda function that calls the Amazon S3 ListObjectsV2 API once to find every object under a prefix and then copies each object to an archive bucket. The prefix holds about 40,000 objects, but each run copies only 1,000 of them. The function must process every object under the prefix. What should the developer do to meet these requirements?

- **A.** Set the MaxKeys parameter to 40,000 in the S3 ListObjectsV2 request.
- **B.** Repeat S3 ListObjectsV2 with each NextContinuationToken until IsTruncated is false.
- **C.** Call S3 ListObjectsV2 again with the StartAfter parameter set to the prefix.
- **D.** Raise the function memory and timeout to give the S3 ListObjectsV2 call more time.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

When the response is truncated, S3 returns a NextContinuationToken. Passing it as ContinuationToken in the next call returns the next page, and an SDK paginator does this loop for the developer.
- A: ListObjectsV2 returns at most 1,000 keys for each call. A larger MaxKeys value does not raise that limit.
- C: StartAfter set to the prefix starts the listing at the same place every time, so each call returns the same first 1,000 keys. The loop would never move past the first page.
- D: The 1,000-key limit is a property of each call, not of the function's resources. More memory or time does not return more keys.
</details>

## Question #15

A video platform runs an upload service on Amazon EC2 that sends recorded files of 2 GB to 4 GB to Amazon S3 in the same AWS Region. The service is written in Java with the AWS SDK and uses a single PutObject call for each file. When the network has a brief error, the whole upload restarts, and some uploads take too long. The developer must make uploads faster and more resilient to network errors. Which solution will meet these requirements?

- **A.** Turn on S3 Transfer Acceleration for the bucket. Send each file with one PutObject call to the accelerated endpoint.
- **B.** Compress each file with gzip before the upload. Keep the single PutObject call and raise the SDK socket timeout.
- **C.** Use S3 multipart upload through the SDK transfer manager to send parts in parallel. Retry only the parts that fail.
- **D.** Generate an S3 presigned URL for each file. Upload each file to that URL with one HTTP PUT request from the service.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Multipart upload sends parts in parallel for better throughput, and a network error only means uploading the interrupted parts again. AWS recommends it for large objects and spotty networks.
- A: Transfer Acceleration helps clients far from the bucket's Region, but this service is in the same Region. A single PUT still restarts from the beginning after an error.
- B: Video files compress poorly, and the upload is still one request. Any network error still restarts the whole file.
- D: A presigned URL grants access but does not change how the data moves. One PUT request still restarts the whole file after an error.
</details>

## Question #16

An IoT application writes sensor readings to an Amazon DynamoDB table in BatchWriteItem calls of 25 items each. During peak hours, every call returns HTTP 200, but some readings never appear in the table, and the application logs no errors. The developer must make sure that every reading gets written. What should the developer do to meet these requirements?

- **A.** Turn on DynamoDB Streams for the table and process the stream with a Lambda function. Compare the stream records with the readings that were sent, and log the missing ones.
- **B.** Check the UnprocessedItems map that DynamoDB returns in each BatchWriteItem response. Send those items again in a new BatchWriteItem call, with exponential backoff between attempts.
- **C.** Add a ConditionExpression to each put request in the BatchWriteItem call. Retry the whole batch whenever DynamoDB reports that one of the condition checks failed.
- **D.** Reduce each BatchWriteItem call to 10 items to stay under the throughput of the table. Keep treating an HTTP 200 response as proof that the whole batch was written.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

When some writes in a batch are throttled, BatchWriteItem still succeeds and returns the failed writes in UnprocessedItems. Resending them with backoff gets every reading into the table.
- A: This only detects missing readings after the fact. It does not write them, so the data is still lost unless more code resends it.
- C: BatchWriteItem does not support conditions on individual put requests. Conditions would not report throttled writes anyway.
- D: Smaller batches can still have throttled writes. A 200 response does not mean every item was written, so readings would still go missing.
</details>

## Question #17

A fleet management company sends GPS readings from 20,000 trucks to an Amazon Kinesis Data Streams stream in provisioned mode with 10 shards. The producer uses the truck model as the partition key, and the fleet has only three truck models. Producers receive ProvisionedThroughputExceededException errors, but the total write rate is well below the capacity of the stream. Readings from each truck must stay in order. The developer must spread writes evenly across all shards. What should the developer do to meet these requirements?

- **A.** Use the truck ID instead of the truck model as the Kinesis partition key.
- **B.** Send each reading with a PutRecord call instead of batching with PutRecords.
- **C.** Double the number of shards in the Kinesis stream from 10 to 20.
- **D.** Set the Kinesis ExplicitHashKey of every record to one fixed value.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

The partition key decides which shard gets each record. With 20,000 distinct truck IDs, records spread across all shards, and records with the same key go to the same shard, so each truck's readings stay in order.
- B: The API call type does not change which shard a record goes to. The same three keys still overload the same shards, with more request overhead.
- C: Three partition key values still map to at most three shards. The new shards would sit idle while the hot shards keep throttling.
- D: One hash value sends every record to the same shard. This makes the hot shard problem worse.
</details>

## Question #18

A media analytics company has five consumer applications that read the same Amazon Kinesis Data Streams stream by polling with GetRecords. Since the fifth application was added, every consumer sees about one second of delay between when a record is written and when it is read. Each consumer must read every record with minimal delay. Which solution will provide the LOWEST latency?

- **A.** Double the number of shards in the stream. Keep each application polling with GetRecords on its existing schedule.
- **B.** Register each application as an enhanced fan-out consumer. Have each application receive records with SubscribeToShard.
- **C.** Deliver the stream to an Amazon Data Firehose stream for each application. Read the records from each Firehose destination.
- **D.** Raise the polling rate of each application to 20 GetRecords calls each second for every shard in the stream.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Enhanced fan-out gives each registered consumer its own read throughput per shard and pushes records to it. AWS documents a typical average delay of about 70 ms, whether there is one consumer or five.
- A: More shards add capacity, but every polling consumer still shares the read limits of each shard. Propagation delay stays high with five shared consumers.
- C: Firehose buffers records before it delivers them, which adds seconds to minutes of delay. This increases latency.
- D: Each shard supports only five read transactions per second, shared by all consumers. A higher polling rate leads to throttling, not lower latency.
</details>

## Question #19

A mobile game sends clickstream events as CSV lines to Amazon Data Firehose. The analytics team needs each event converted to JSON and enriched with the player's region before the data lands in Amazon S3. Delivery within a few minutes is acceptable. Which solution will meet these requirements with the LEAST operational overhead?

- **A.** Deliver the raw CSV data to S3 unchanged. Use an S3 Event Notification to invoke a Lambda function that rewrites each new object as enriched JSON.
- **B.** Replace Firehose with a Kinesis data stream. Run a KCL application on Amazon EC2 that converts the records, enriches them, and writes the JSON to S3.
- **C.** Turn on data transformation in the Firehose stream with an AWS Lambda function. Have the function convert each CSV record to JSON and add the player's region.
- **D.** Turn on record format conversion in the Firehose stream. Configure it to convert each CSV record into JSON before Firehose delivers the data to S3.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Firehose buffers incoming records and invokes the function to transform them before delivery. One function handles the conversion and enrichment inside the managed stream.
- A: This writes each object twice and adds a second pipeline to run. Firehose can do the transformation before the data is written.
- B: This works, but a KCL application on EC2 means servers, scaling, and checkpointing to manage. That is more overhead than a Firehose transformation.
- D: Record format conversion turns JSON input into Apache Parquet or Apache ORC. It does not convert CSV to JSON and cannot add the region field.
</details>

## Question #20

A ticketing company streams purchase events into Amazon Kinesis Data Streams. Traffic stays low for weeks, then rises many times over within a few hours when events go on sale, often with little notice. The team does not want to plan capacity or run scaling scripts. Which solution will meet these requirements?

- **A.** Keep provisioned mode and schedule a job that calls UpdateShardCount an hour before each planned sale. Lower the shard count again with the same job after the sale ends.
- **B.** Keep provisioned mode with enough shards to meet the largest spike that the team expects. Review the shard count with the team every quarter and adjust it.
- **C.** Keep provisioned mode and add an Amazon CloudWatch alarm on write throttling. Have the alarm invoke a Lambda function that splits the hottest shards of the stream.
- **D.** Switch the stream to on-demand capacity mode. Let Kinesis Data Streams add and remove shards on its own as the write and read throughput of the stream changes.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

On-demand mode needs no capacity planning, and Kinesis Data Streams manages the shards as throughput changes. It scales with each new peak, with no scripts.
- A: Scheduled scaling needs a script and only works when sales are known in advance. The spikes here are unpredictable, and the team does not want scaling scripts.
- B: Sizing for the peak is capacity planning, which the team wants to avoid, and it pays for idle shards for weeks. A spike larger than planned still throttles.
- C: This is a custom scaling script that reacts after throttling starts. The team does not want to run scaling code.
</details>

## Question #21

An AWS Lambda function consumes an Amazon Kinesis data stream, and the producers write JSON objects to it. The function calls JSON.parse on record.kinesis.data, and every call fails with SyntaxError: Unexpected token. What should the developer do to resolve this issue?

- **A.** Call JSON.parse twice on record.kinesis.data to remove the extra escaping.
- **B.** Decode record.kinesis.data from Base64 to a UTF-8 string before parsing it.
- **C.** Decrypt record.kinesis.data with the AWS KMS key of the stream before parsing it.
- **D.** Set the batch size of the Kinesis event source mapping to 1 record.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Lambda delivers the data of each Kinesis record as a Base64 encoded string. The function must decode it to text first, and then the JSON parses normally.
- A: The value is Base64 text, not escaped JSON. Parsing it a second time fails in the same way.
- C: Server-side encryption of a stream is transparent to consumers that have permission to read it. The data reaches the function decrypted, so KMS is not the cause.
- D: Batch size controls how many records arrive in each event. Each record's data is still Base64 encoded, so parsing still fails.
</details>

## Question #22

A developer is writing a Node.js service that stores customer profiles in Amazon DynamoDB with the AWS SDK for JavaScript v3. The profiles include nested address objects and lists of saved preferences. The developer wants to pass plain JavaScript objects with strings, numbers, and lists to write calls and get plain objects back from reads. The developer does not want to write attribute type descriptors such as { N: '42' } in the code. What should the developer do to meet these requirements?

- **A.** Keep the low-level DynamoDBClient for all calls. Pass the plain objects directly to PutItemCommand and GetItemCommand without any conversion.
- **B.** Convert each profile to a string with JSON.stringify and store it in one DynamoDB attribute. Parse the string back into an object after each read.
- **C.** Declare every attribute and its DynamoDB data type in the table definition. Create the table with that definition before the service writes any items.
- **D.** Wrap the DynamoDBClient in a DynamoDBDocumentClient from @aws-sdk/lib-dynamodb. Use its PutCommand and GetCommand to read and write plain JavaScript objects.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

The document client marshalls native JavaScript values into DynamoDB attribute values on writes and unmarshalls them on reads. The code works with plain objects only.
- A: The low-level client expects attribute values with type descriptors. Plain objects fail validation instead of being converted.
- B: The low-level client still needs a type descriptor for the string attribute. Storing one string also stops the code from using individual attributes in expressions or indexes.
- C: A table definition declares only the key attributes, and other attributes have no schema. The SDK calls would still need type descriptors.
</details>

## Question #23

A photo-sharing app stores user uploads in an Amazon S3 bucket under the uploads/ prefix. A developer needs to generate a thumbnail with an AWS Lambda function each time a new .jpg file arrives there. The function writes each thumbnail to the thumbnails/ prefix of the same bucket. During testing, a notification for all object-created events in the bucket made the function process its own thumbnails in a loop. The function must run only for new .jpg uploads. Which solution will meet these requirements?

- **A.** Configure the S3 event notification for s3:ObjectCreated:* events with a prefix filter of uploads/ and a suffix filter of .jpg. Keep writing thumbnails to thumbnails/.
- **B.** Configure the S3 event notification for s3:ObjectCreated:* events with only a suffix filter of .jpg. Keep writing thumbnails to thumbnails/ with a .jpg extension.
- **C.** Configure the S3 event notification for s3:ObjectCreated:* events on the whole bucket. Add a check at the start of the function that exits early for keys under thumbnails/.
- **D.** Configure the S3 event notification for s3:ObjectCreated:* events on the whole bucket. Set the reserved concurrency of the function to 1 to stop the loop.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

S3 filters notifications by the prefix and suffix of the object key. Only .jpg objects under uploads/ invoke the function, so thumbnails written to thumbnails/ never trigger it.
- B: The thumbnails also end in .jpg, so each one still matches the filter. The loop continues.
- C: The check stops the loop, but S3 still invokes the function for every thumbnail. The function must not run for anything except new .jpg uploads.
- D: Reserved concurrency of 1 only slows the loop and throttles real uploads. The function still runs for its own thumbnails.
</details>

## Question #24

An ecommerce company publishes order events to an Amazon EventBridge custom event bus (Custom Event Bus - Classic). A fraud check AWS Lambda function must run only for orders where detail.total is greater than 1000 and detail.country is US or CA. Today the rule matches every order event, and the function discards most events in code. Which solution will meet these requirements in the MOST operationally efficient way?

- **A.** Send the EventBridge events to an Amazon SQS queue. Add filter criteria for the total and country to the event source mapping of the Lambda function.
- **B.** Add an input transformer to the target of the EventBridge rule. Use it to prevent orders under 1000 and orders from other countries from reaching the function.
- **C.** Create a second EventBridge event bus for large orders. Change the order service to choose the bus for each event based on the order total.
- **D.** Update the event pattern of the EventBridge rule. Use numeric matching for detail.total greater than 1000 and a list of the allowed values for detail.country.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Event patterns support numeric comparisons and lists of allowed values. The rule invokes the function only for matching orders, with no extra resources or code.
- A: Event source mapping filters can do this, but the design adds a queue and a mapping to run. Filtering in the existing rule does the same with less to manage.
- B: An input transformer changes the shape of the event that the target receives. It cannot drop events, so the function still runs for every order.
- C: This moves routing logic into the publisher and needs a code change. A second bus is more to manage than one updated pattern.
</details>

## Question #25

An order service publishes JSON messages to an Amazon SNS topic, and the messages have no message attributes. An Amazon SQS queue for the shipping service is subscribed to the topic. The shipping queue must receive only messages whose status field in the message body is shipped. The publisher code must not change. Which solution will meet these requirements?

- **A.** Add a filter policy to the subscription that matches status with the value shipped. Keep the default filter policy scope.
- **B.** Set the FilterPolicyScope of the subscription to MessageBody. Add a filter policy that matches status with the value shipped.
- **C.** Create a second SNS topic for shipped orders only. Subscribe the shipping queue to the new topic instead of the existing topic.
- **D.** Turn on raw message delivery for the subscription. Have the shipping service delete messages that have any other status.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

With the MessageBody scope, SNS applies the filter policy to the JSON body. Only messages with a status of shipped reach the shipping queue, and the publisher is unchanged.
- A: The default scope applies the filter policy to message attributes. These messages have no attributes, so no message matches and the queue receives nothing.
- C: The order service would have to publish shipped orders to the new topic, which changes the publisher code. The requirement does not allow that.
- D: Raw message delivery removes the SNS envelope, but the queue still receives every message. The filtering happens in the consumer instead of before delivery.
</details>

## Question #26

A healthcare scheduling app must send each patient a reminder 24 hours before an appointment. The app books thousands of appointments each day, each at its own time and in the patient's time zone. An AWS Lambda function sends the reminders. Which solution will meet these requirements with the LEAST operational overhead?

- **A.** Send each reminder to an Amazon SQS queue with a message timer equal to the time left until it is due. Have the Lambda function poll the queue for due reminders.
- **B.** Create a one-time EventBridge Scheduler schedule for each reminder with an at() expression and the patient's time zone. Set the Lambda function as the target.
- **C.** Store each reminder in an Amazon DynamoDB table with a TTL attribute set to the due time. Invoke the Lambda function from the table's stream when TTL deletes the item.
- **D.** Create an Amazon EventBridge rule with a cron expression for each appointment that targets the Lambda function. Delete each rule with a cleanup job after it runs once.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

A one-time schedule invokes its target only once, at the time in the at() expression, evaluated in the chosen time zone. EventBridge Scheduler is built for large numbers of schedules, and it can delete them after they run.
- A: SQS message timers and delay queues support delays of up to 15 minutes. A reminder due hours or days later cannot wait in the queue this way.
- C: TTL deletes expired items typically within a few days after the expiration time, not at a precise moment. Reminders would arrive at unpredictable times.
- D: Rules are built for recurring patterns on an event bus and have a quota per bus. Thousands of short-lived rules also need cleanup code.
</details>

## Question #27

A development team uses Kiro to build a new loyalty points feature for a retail app. Before any code is written, the team wants the requirements captured as user stories with acceptance criteria, a technical design with sequence diagrams, and a list of discrete implementation tasks that can be tracked as Kiro completes them. Product managers will review the requirements before work starts. The artifacts must be stored in the repository for review in pull requests. What should the developer do to meet these requirements?

- **A.** Generate the foundation steering files product.md, tech.md, and structure.md in .kiro/steering/. Describe the loyalty feature in detail in product.md and then ask Kiro to build it.
- **B.** Add an agent hook with a File Create trigger to .kiro/hooks/. Have the hook prompt Kiro to write a design note each time that it creates a new source file.
- **C.** Create a feature spec for the loyalty feature. Review the requirements.md, design.md, and tasks.md files that Kiro writes to .kiro/specs/, and then run the tasks.
- **D.** Create a bugfix spec for the loyalty feature. Review the bugfix.md file that Kiro writes with the current and expected behavior, and then ask Kiro to run the fix.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

A feature spec produces requirements.md with user stories and acceptance criteria, design.md with the architecture and sequence diagrams, and tasks.md with trackable tasks. The files live in .kiro/specs/ in the repository, so they can be reviewed in pull requests.
- A: Steering files give Kiro persistent context about the product, stack, and structure. They do not produce requirements, a design, or a tracked task list for one feature.
- B: The hook writes notes only after Kiro creates code, which is too late. It also produces no requirements or task list.
- D: Bugfix specs capture the current, expected, and unchanged behavior of a defect. They are for fixing bugs, not for planning a new feature.
</details>

## Question #28

A team keeps API coding conventions, such as the error response format and the approved logging library, in a Git repository that every developer clones. The team wants Kiro to follow these conventions for every developer, but only when Kiro works on files under src/api/. Other sessions must stay free of this context. What should the developer do to meet these requirements?

- **A.** Add an AGENTS.md file with the conventions to the root folder of the repository. Commit the file to the repository with the rest of the code.
- **B.** Add a steering file with the conventions to .kiro/steering/ in the repository. Set inclusion: fileMatch with a fileMatchPattern of src/api/**/*.
- **C.** Add a steering file with the conventions to ~/.kiro/steering/ on the developer's own computer. Leave the inclusion mode of the file at its default setting.
- **D.** Add a steering file with the conventions to .kiro/steering/ in the repository. Set inclusion: always in the front matter of the file.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Workspace steering files in .kiro/steering/ travel with the repository. The fileMatch inclusion mode loads the file only when Kiro works with files that match the pattern.
- A: AGENTS.md files are picked up automatically, but they do not support inclusion modes and are always included. The conventions would load in every session.
- C: Global steering applies to every workspace on that one computer. Other developers do not get it, and it loads for all files.
- D: Workspace steering in the repository reaches every developer, but always inclusion loads the file into every interaction. Sessions that never touch src/api/ would still get the context.
</details>

## Question #29

A team uses Kiro to write TypeScript code. The team wants ESLint with the --fix option to run automatically every time the Kiro agent saves or edits a .ts or .tsx file, without anyone asking the agent to run it. What should the developer do to meet these requirements?

- **A.** Add a hook file to .kiro/hooks/ with a Post Task Execution trigger for spec tasks. Set a command action that runs npx eslint --fix on the files that each task changed.
- **B.** Add a hook file to .kiro/hooks/ with the PostFileSave trigger and a matcher for .ts and .tsx paths. Set a command action that runs npx eslint --fix.
- **C.** Add a steering file to .kiro/steering/ with inclusion: always in its front matter. In the file, tell the agent to run npx eslint --fix after it edits any TypeScript file.
- **D.** Add a hook file to .kiro/hooks/ with the PreToolUse trigger and a matcher for the shell tool category. Set a command action that runs npx eslint --fix.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

A PostFileSave hook fires when the agent saves or edits a file whose path matches the matcher. The command action runs ESLint each time, with no prompt from anyone.
- A: Post Task Execution fires after a spec task completes, not after each file save. Edits outside spec tasks would never be linted.
- C: Steering is guidance that the agent reads, not an event-driven action. Linting would depend on the agent choosing to follow the instruction each time.
- D: PreToolUse fires before the agent runs a tool, such as a shell command. It does not fire when files are saved, so ESLint would run at the wrong times.
</details>

## Question #30

A developer wants Kiro to use the AWS Documentation MCP server, which lets the agent search and read AWS documentation. Every developer who clones the repository must get the same MCP setup automatically. What should the developer do to meet these requirements?

- **A.** Add the server to .kiro/settings/mcp.json in the repository.
- **B.** Start the server from a hook in .kiro/hooks/ on Session Start.
- **C.** Describe the server in a steering file in .kiro/steering/.
- **D.** Add the server to ~/.kiro/settings/mcp.json in the home folder.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

The workspace-level mcp.json is the place for project-specific MCP servers. Committed with the repository, it gives every developer the same server and its tools.
- B: A command hook runs a shell command when the event fires. It does not register the server's tools with the agent.
- C: Steering adds text to the agent's context. It does not configure or connect an MCP server, so the tools would not exist.
- D: The user-level file applies to all workspaces, but only on that developer's computer. Developers who clone the repository do not get it.
</details>

## Question #31

A developer built a summarization feature that calls Amazon Bedrock with InvokeModel from an AWS Lambda function. The request and response bodies follow the native format of one model provider. The team now wants to compare models from three different providers, all available in the function's Region, by changing only a configuration value. Later, the team will send multi-turn messages in the same format to whichever model it chooses. Which solution will meet these requirements with the LEAST operational overhead?

- **A.** Call InvokeModelWithResponseStream with the native body format of each provider. Store a request template for every provider in Amazon S3 and load the templates at startup.
- **B.** Change the function to call the Bedrock Converse API with a messages list. Read the model ID from an environment variable and change that value to switch between models.
- **C.** Create an Amazon Bedrock agent for each model and call InvokeAgent from the function. Switch between the agents by changing the agent ID that is stored in the configuration.
- **D.** Keep calling InvokeModel and write a request and response adapter for the native format of each provider. Select the right adapter from the model ID at run time in the function.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

The Converse API works with all Bedrock models that support messages, so the same code runs with different models. Multi-turn conversations use the same messages list, and switching models is a configuration change.
- A: Streaming does not change the request format, which is still different for each provider. Managing templates for each provider is extra work that Converse removes.
- C: Agents add orchestration, instructions, and resources to manage for each model. That is far more than the feature needs to compare models. This service is now Amazon Bedrock Agents Classic and is closed to new customers.
- D: This works, but the team must write and maintain an adapter for every provider. The Converse API already gives one request and response format.
</details>

## Question #32

A customer support chat widget sends each question to an AWS Lambda function that calls the Amazon Bedrock Converse API. Answers take 10 to 15 seconds to generate, and users see nothing until the full answer arrives. The product team wants text to appear in the widget while the model is still generating it. Which solution will meet these requirements?

- **A.** Call the Bedrock Converse API and split the finished answer into chunks that the widget then shows one at a time.
- **B.** Call the Bedrock ConverseStream API and send the text of each contentBlockDelta event to the widget as it arrives.
- **C.** Submit each question as a Bedrock batch inference job and return the output file to the widget when it is ready.
- **D.** Call the Bedrock Converse API with a lower maxTokens value in inferenceConfig to make each answer shorter.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

ConverseStream returns the response as a stream of events, and each contentBlockDelta carries the next piece of text. The function streams those pieces to the widget, for example with Lambda response streaming.
- A: Splitting starts only after the full answer has been generated. The wait before the first text appears stays the same.
- C: Batch inference is asynchronous and built for large offline jobs. Users would wait longer, not see text sooner.
- D: A lower token limit can cut answers short, but the widget still shows nothing until the whole response is ready. It also changes the answers that users get.
</details>

## Question #33

An AWS Lambda function calls the Amazon Bedrock Converse API for each new support ticket. During daily peaks, some calls fail with ThrottlingException. The developer needs the function to handle these errors in the way that AWS recommends. What should the developer do to meet these requirements?

- **A.** Raise the reserved concurrency of the function to send more requests in parallel during the peaks.
- **B.** Retry each throttled Bedrock call right away in a loop until it succeeds, with no limit on attempts.
- **C.** Switch the Bedrock calls from Converse to InvokeModel, which uses a quota separate from the Converse API.
- **D.** Retry throttled Bedrock calls with exponential backoff and random jitter, up to a set number of attempts.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

AWS recommends retrying throttling errors with exponential backoff and random jitter within a bounded retry budget. The delays spread retries out and give the quota time to recover.
- A: More parallel requests use the quota faster. This increases throttling instead of handling it.
- B: Immediate, unlimited retries add load at the moment the quota is already exceeded. Synchronized retries from many invocations make throttling worse.
- C: Bedrock quotas are scoped to the model and to how it is called, such as on demand or through an inference profile, not to the API operation. Switching operations does not add capacity.
</details>

## Question #34

A media company must create summaries of 80,000 archived articles stored in Amazon S3 by using a foundation model in Amazon Bedrock. The summaries are needed within two days, not in real time. The account's on-demand quota for the model is far below the rate needed to send every article at once. The developer wants to submit the work in a single request and collect the results from S3, without writing code that sends each prompt and handles throttling. Which solution will meet these requirements?

- **A.** Write the prompts as records in JSONL files in an S3 bucket. Create a Bedrock batch inference job that reads those files and writes the responses to an S3 output location.
- **B.** Send one message for each article to an Amazon SQS queue. Have a Lambda function read the queue and call InvokeModel once for each message that it receives.
- **C.** Run an AWS Lambda function that loops through the articles and calls Converse for each one. Configure SDK retries with backoff to handle the throttling errors that the calls return.
- **D.** Run a script on an Amazon EC2 instance that calls ConverseStream for each article. Write each streamed response to an S3 object as the response arrives.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Batch inference takes JSONL input files from S3, processes the prompts asynchronously, and writes the outputs to S3. One job request replaces 80,000 individual calls.
- B: The queue spreads the work out, but each message is still an individual model call. The developer still owns the throttling and retry logic.
- C: This sends 80,000 separate requests from custom code that must handle throttling and resume after failures. The developer wants to avoid that code.
- D: Streaming helps interactive users see text sooner, which this offline job does not need. It is still one call per article from a server to manage.
</details>

## Question #35

A developer is building an AWS Lambda function that reads from an Amazon RDS for PostgreSQL database in private subnets of a VPC. The database security group already allows inbound connections on port 5432 from a security group named app-sg. The function now runs outside the VPC and cannot reach the database. Its execution role has only the AWSLambdaBasicExecutionRole managed policy. The database must not be exposed to the internet. Which combination of steps should the developer take to meet these requirements? (Select TWO.)

- **A.** Configure the VPC settings of the function with the private subnets and app-sg to allow access to the database.
- **B.** Attach the AWSLambdaVPCAccessExecutionRole managed policy to the execution role of the function.
- **C.** Make the database publicly accessible and allow the Lambda service IP ranges in its security group.
- **D.** Create a NAT gateway in a public subnet and send the function's database traffic through the NAT gateway.
- **E.** Connect the function to public subnets of the VPC and turn on a public IP address for the function.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, B

- A (correct): Lambda creates network interfaces in the chosen subnets with the chosen security group. The database security group already trusts app-sg, so the connection is allowed inside the VPC.
- B (correct): The managed policy grants the network interface permissions, such as ec2:CreateNetworkInterface, that Lambda needs to attach the function to a VPC. Without them, the VPC configuration fails.
- C: This exposes the database to the internet, which the requirements forbid. Lambda does not offer a fixed IP range to allow either.
- D: A NAT gateway gives private subnets outbound internet access. The database is inside the VPC, so traffic to it does not need a NAT gateway.
- E: Connecting a function to a public subnet does not give it a public IP address or internet access. It is also not needed to reach a database inside the VPC.
</details>

## Question #36

An AWS Lambda function in private subnets queries an Amazon RDS database, and the subnets have no route to the internet. The function must now also read and write objects in an Amazon S3 bucket in the same Region, but its S3 calls time out. Which solution will meet these requirements MOST cost-effectively?

- **A.** Move the function out of the VPC and use a public endpoint for the database.
- **B.** Add a NAT gateway and a default route to it from the private subnets.
- **C.** Add a gateway VPC endpoint for Amazon S3 to the private route tables.
- **D.** Add an interface VPC endpoint for Amazon S3 in the private subnets.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

A gateway endpoint adds a route to S3 in the subnet route tables, so the function reaches S3 privately. There is no additional charge for gateway endpoints.
- A: The function needs the VPC to reach the private RDS database. Exposing the database through a public endpoint weakens security to fix an S3 routing problem.
- B: A NAT gateway works, but it has an hourly charge and a charge for each gigabyte processed. A gateway endpoint reaches S3 for free.
- D: An interface endpoint also works, but it is billed by the hour and by data processed. The gateway endpoint for S3 has no extra charge.
</details>

## Question #37

A ticketing company has an AWS Lambda function in a VPC that writes orders to an Amazon RDS for MySQL database. The function connects with a MySQL client library and reads the database credentials from AWS Secrets Manager. During flash sales, the function scales to hundreds of concurrent executions, and the database returns too many connections errors while its CPU stays low. The developer must keep the function's concurrency, stop the connection errors, and keep the same database instance class. Which solution will meet these requirements?

- **A.** Set reserved concurrency on the function to 50 to prevent too many database connections. Retry failed connections with exponential backoff in the function code.
- **B.** Open a new database connection at the start of each invocation of the function. Close that connection before the handler returns, and open a new one on the next invocation.
- **C.** Create an Amazon RDS Proxy for the database and give the function access to it. Change the function to connect to the proxy endpoint instead of the database instance endpoint.
- **D.** Create a read replica of the RDS database in the same Region. Send every query from the function to the read replica endpoint instead of to the primary instance.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

RDS Proxy pools and shares database connections, so many function instances reuse a smaller number of connections to the database. Connections that cannot be served right away are queued instead of failing.
- A: Capping concurrency at 50 reduces connections, but the developer must keep the function's concurrency. Orders would also queue or fail during sales.
- B: Opening and closing a connection on every invocation still creates one connection per concurrent execution, and it adds the cost of creating connections at a high rate.
- D: The function writes orders, and a read replica accepts only reads. The replica also has its own connection limit.
</details>

## Question #38

Eight AWS Lambda functions share an internal Python library that the team updates often. The team wants to publish each update once and stop copying the library into every deployment package. What should the developer do to meet these requirements?

- **A.** Copy the library into each deployment package with a build script.
- **B.** Publish the library as a Lambda layer used by each function.
- **C.** Package the library as a Lambda extension beside each function.
- **D.** Download the library from Amazon S3 in each function's handler.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

A layer holds shared dependencies apart from the function code. Each update is published once as a new layer version, and the functions reference it instead of bundling the library.
- A: A build script automates the copying, but every package still contains the library. The team wants to stop copying it.
- C: Extensions integrate with the execution environment for tasks such as monitoring. Shipping a library does not need one.
- D: Downloading code at run time adds latency to invocations and custom loading logic. A layer delivers the library to /opt without code.
</details>

## Question #39

On every invocation, an AWS Lambda function calls GetParameter to read 12 configuration values from AWS Systems Manager Parameter Store. During peaks, these calls are throttled and add latency. The values change a few times each day, and a delay of up to 5 minutes before a change takes effect is acceptable. Which solution will meet these requirements with the LEAST operational overhead?

- **A.** Raise the SDK retry attempts for the Systems Manager client in the function. Keep reading every parameter from Parameter Store on each invocation of the Lambda function.
- **B.** Create a scheduled Lambda function that copies the parameters to an Amazon DynamoDB table every 5 minutes. Read the values from that table at run time.
- **C.** Add the AWS Parameters and Secrets Lambda Extension layer and set SSM_PARAMETER_STORE_TTL to 300. Read the values from the extension's localhost endpoint in the function code.
- **D.** Copy the parameter values into the environment variables of the function during each deployment. Read the values from the environment at run time instead of calling Parameter Store.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

The extension retrieves parameters and caches them for the TTL, so most invocations read from a local cache instead of calling Parameter Store. A 300-second TTL fits the accepted delay with no custom caching code.
- A: More retries make throttled calls succeed more often but add latency, and the call volume stays the same. The root cause, one call for each value on every invocation, remains.
- B: This works, but it adds a scheduled function and a table to build and run. The extension provides the same caching as a managed layer.
- D: Environment variables change only when the function configuration is updated. A parameter change would need a redeployment instead of taking effect within 5 minutes.
</details>

## Question #40

A Node.js AWS Lambda function creates a new AWS SDK client and downloads a 20 MB lookup file from Amazon S3 at the start of every invocation. Invocations stay slow even when one execution environment handles many requests in a row. Which change will make these invocations faster?

- **A.** Raise the ephemeral storage setting of the function to 10,240 MB.
- **B.** Raise the function timeout to the maximum value that Lambda allows.
- **C.** Store the lookup file in an environment variable of the function.
- **D.** Create the client and load the file outside the handler function.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Code outside the handler runs once when the execution environment initializes. Later invocations in the same environment reuse the client and the loaded file.
- A: More /tmp space does not stop the function from downloading the file on every invocation. The download still happens inside the handler.
- B: A longer timeout lets slow invocations finish but does not make them faster. The repeated setup work stays in every invocation.
- C: Environment variables are limited to 4 KB in total for a function. A 20 MB file does not fit.
</details>

## Question #41

An AWS Lambda function downloads video files of up to 4 GB from Amazon S3 to /tmp, converts them with a bundled binary, and writes the output to /tmp before uploading it. Large files fail with a No space left on device error. Memory use stays under 2 GB. The function must process the largest files. What should the developer do to meet this requirement?

- **A.** Increase the Lambda function timeout to the maximum value allowed.
- **B.** Increase the Lambda ephemeral storage of the function to 10,240 MB.
- **C.** Increase the Lambda memory setting of the function to 10,240 MB.
- **D.** Write the downloaded and converted video files to /opt instead of /tmp.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Ephemeral storage sets the size of /tmp, which can be configured between 512 MB and 10,240 MB. That holds a 4 GB input and its converted output.
- A: The error is about disk space, not time. A longer timeout does not add space in /tmp.
- C: Memory and /tmp storage are separate settings. More memory adds CPU but leaves the /tmp space unchanged.
- D: The /opt directory holds layer content and is read-only at run time. The function cannot write the files there.
</details>

## Question #42

An AWS Lambda function, invoked asynchronously by Amazon EventBridge, calls a partner API that can handle at most 20 concurrent requests. The function must never run more than 20 instances at once, without affecting other functions in the account. What should the developer do to meet these requirements?

- **A.** Configure reserved concurrency of 20 on the function.
- **B.** Set MaximumRetryAttempts to 0 for the asynchronous invocations.
- **C.** Request a Lambda concurrency quota of 20 for the account in the Region.
- **D.** Configure provisioned concurrency of 20 on an alias to provide a fixed pool of instances.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Reserved concurrency sets both the maximum and the minimum number of concurrent instances for one function. Events over the limit are throttled and retried by Lambda, and other functions keep the rest of the account's concurrency.
- B: Retry settings control what happens after a failure. They do not limit how many instances run at once.
- C: An account quota applies to every function in the Region. It would limit the other functions too.
- D: Provisioned concurrency keeps environments initialized, but it does not cap scaling. The function can still scale past 20 with standard concurrency.
</details>

## Question #43

An Amazon S3 event notification invokes an AWS Lambda function asynchronously for each uploaded invoice. When an invocation still fails after all retries, the team needs a record in an Amazon SQS queue. The record must include the original event together with the error message and stack trace from the function. Which solution will meet these requirements?

- **A.** Configure the SQS queue as the dead-letter queue for asynchronous invocations of the function. Lambda then sends each event that fails all retries to the queue.
- **B.** Add the SQS queue as a second target of the S3 event notification for the bucket. Compare the messages in the queue with the function logs to find failed events.
- **C.** Add the SQS queue as an on-success destination for the function. Catch every error in the function code and return the error details as a successful result.
- **D.** Add the SQS queue as an on-failure destination for asynchronous invocations of the function. Lambda then sends an invocation record to the queue after the last retry fails.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

An on-failure destination receives an invocation record with the request and the response details, including the error. This gives the team the event and the failure information in one message.
- A: A dead-letter queue receives the content of the event, with only a request ID, an error code, and the first 1 KB of the error message as message attributes. It does not include the function's response, so the stack trace would be missing.
- B: The queue would receive every upload event, with no error details. Matching it against logs is manual and does not capture the stack trace.
- C: Reporting failures as successes hides real errors from metrics and retries. It is a workaround for a feature that destinations already provide.
</details>

## Question #44

A Lambda function sends push alerts for live sports scores. Amazon EventBridge invokes it asynchronously. An alert older than 60 seconds is useless. If an invocation fails, Lambda must retry it at most once. Which configuration will meet these requirements?

- **A.** Set the function timeout to 60 seconds and MaximumRetryAttempts to 1.
- **B.** Set MaximumEventAgeInSeconds to 60 and MaximumRetryAttempts to 1.
- **C.** Set MaximumEventAgeInSeconds to 21600 and MaximumRetryAttempts to 0.
- **D.** Set MaximumEventAgeInSeconds to 60 and MaximumRetryAttempts to 2.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Lambda discards events that wait longer than the maximum event age, which can be as low as 60 seconds. One retry attempt matches the requirement exactly.
- A: The function timeout limits how long one invocation runs. It does not stop Lambda from delivering an event that has waited in the queue for minutes.
- C: Events could be delivered up to 6 hours late, and failed alerts would never be retried. Both settings miss the requirements.
- D: The event age is right, but Lambda would retry a failed invocation twice. The requirement allows at most one retry.
</details>

## Question #45

An AWS Lambda function processes messages from an Amazon SQS standard queue in batches of 10 and writes each message to an external CRM API. When one message in a batch fails, the function throws an error and all 10 messages return to the queue. Messages that already succeeded are then processed again, which creates duplicate records in the CRM. The developer wants only the failed messages to be retried and does not want to reduce the batch size. Which combination of steps will meet these requirements? (Select TWO.)

- **A.** Turn on ReportBatchItemFailures in the FunctionResponseTypes of the event source mapping for the SQS queue.
- **B.** Turn on BisectBatchOnFunctionError in the event source mapping for the SQS queue.
- **C.** Return a batchItemFailures list with the message ID of each failed message instead of throwing.
- **D.** Set the maxReceiveCount of the SQS redrive policy to 1 with a dead-letter queue.
- **E.** Raise the visibility timeout of the SQS queue to six times the timeout of the function.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, C

- A (correct): This setting tells Lambda to read a partial batch response from the function. Without it, Lambda treats the batch as fully successful or fully failed.
- B: Bisecting a batch on error applies to stream sources such as Kinesis and DynamoDB Streams. It is not a setting for SQS event source mappings.
- C (correct): The function catches errors and lists the IDs of the messages that failed. Lambda deletes the rest of the batch and only the listed messages become visible again.
- D: Messages would move to the dead-letter queue after one failed receive, so failed messages lose their retries. When the function throws an error, the messages that already succeeded in that batch would also move to the dead-letter queue.
- E: A longer visibility timeout prevents a message from reappearing while it is still being processed. The whole batch still returns after a failure.
</details>

## Question #46

An AWS Lambda function processes an Amazon Kinesis data stream through an event source mapping that uses the default settings. A malformed record makes the function fail, and Lambda keeps retrying the same batch, so the shard stops making progress and IteratorAge grows. The developer must keep the shard moving and keep a reference to the failed records for later review. Which combination of steps will meet these requirements? (Select TWO.)

- **A.** Raise the batch size of the mapping to 1,000 records.
- **B.** Turn on BisectBatchOnFunctionError and set MaximumRetryAttempts to 2.
- **C.** Change the starting position of the mapping to LATEST.
- **D.** Add an Amazon SQS queue as the on-failure destination of the mapping.
- **E.** Configure a dead-letter queue on the function for async invocations.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B, D

- A: A larger batch does not remove the bad record. The batch that contains it still fails and is retried.
- B (correct): Bisecting splits a failed batch to isolate the bad record, and a retry limit stops Lambda from retrying it until it expires. The shard then moves past the failed record.
- C: LATEST only affects where a new mapping starts reading. It skips data and does not stop a bad record from blocking the shard later.
- D (correct): When records are discarded after the retries, Lambda sends a JSON document with metadata about the failed batch to the destination. The team can use it to find and review the records.
- E: A function's dead-letter queue applies to asynchronous invocations. Event source mappings for streams use their own on-failure destination instead.
</details>

## Question #47

An AWS Lambda function processes the DynamoDB stream of an orders table. It needs only newly inserted items with a status of PENDING, but today it is invoked for every change and discards most records in code. Which solution will meet these requirements in the MOST operationally efficient way?

- **A.** Add filter criteria to the Lambda event source mapping. Match an eventName of INSERT and a status of PENDING in the NewImage of each record.
- **B.** Send the stream to an Amazon EventBridge event bus through EventBridge Pipes. Add a rule on the bus that matches pending orders and invokes the Lambda function.
- **C.** Set the batch size of the Lambda event source mapping to 1. Return early from the function for every record that is not a pending insert.
- **D.** Change the stream view type of the table to KEYS_ONLY. This reduces the size of each record that the Lambda function receives from the stream.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Event source mapping filters can match the event name and attribute values in NewImage. Lambda drops records that do not match before it invokes the function, with no new resources.
- B: This can filter events, but it adds a pipe, a bus, and a rule to manage. The event source mapping can filter the same records by itself.
- C: The function still runs for every record, now one at a time. That adds invocations instead of removing them.
- D: KEYS_ONLY removes the item attributes that the function needs to check the status. The function would still run for every change.
</details>

## Question #48

An AWS Lambda function sits behind an Amazon API Gateway REST API that uses Lambda proxy integration. For a new order, the API must return HTTP 201, a Location header, and the order as a JSON body. Which value should the function return?

- **A.** An object with statusCode set to 201, a headers map that contains Location, and body set to the order as a JSON string.
- **B.** The order object itself, with Location and statusCode added to it as extra top-level properties next to the order fields.
- **C.** An object with statusCode set to 201, a headers map that contains Location, and body set to the order object itself.
- **D.** A JSON string that contains the order, with the 201 status and the Location header set in an integration response mapping.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

This matches the proxy output format: statusCode, an optional headers map, and body as a string. API Gateway sends the status, the Location header, and the serialized order to the client.
- B: API Gateway expects statusCode, headers, and body keys in the output. An order object with extra fields does not match that format, so API Gateway returns a 502 error.
- C: The body field must be a string. Returning an object there does not match the required output format, and API Gateway returns a 502 error.
- D: A proxy integration has no integration response to configure. API Gateway uses the function's output directly as the response.
</details>

## Question #49

A payment provider sends webhooks to one HTTPS endpoint. An AWS Lambda function must check the HMAC signature in each request with a shared secret and record the payment. The endpoint needs no throttling, request validation, API keys, or custom domain. Which solution will meet these requirements with the LEAST operational overhead?

- **A.** Create a Lambda function URL with the auth type NONE to provide a public HTTPS endpoint, and verify the HMAC signature in the function code.
- **B.** Create an Application Load Balancer with an HTTPS listener and the function as a target in a target group.
- **C.** Create a Lambda function URL with the auth type AWS_IAM, and give the payment provider an IAM access key.
- **D.** Create a REST API in Amazon API Gateway with a Lambda proxy integration, a stage, and a deployment for it.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

A function URL is a dedicated HTTPS endpoint for one function, with no extra service to run. The provider cannot sign requests with AWS credentials, so the function checks the shared-secret HMAC signature instead.
- B: A load balancer works, but it is another resource to configure, secure, and pay for. It adds overhead that a function URL avoids.
- C: AWS_IAM requires every request to be signed with SigV4, which a third-party webhook sender does not do. Handing out long-term access keys is also unsafe.
- D: This works, but it adds an API, a stage, and deployments for features that the endpoint does not need. A function URL is simpler for one webhook.
</details>

## Question #50

A developer subscribed an AWS Lambda function to an Amazon SNS topic in the same account by using the AWS CLI. Messages are published to the topic successfully, but the function is never invoked. The delivery status logs for the topic show that SNS was not authorized to invoke the function. The function's execution role already has the permissions that the function code needs. The developer must fix the issue and follow the principle of least privilege. What should the developer do to meet these requirements?

- **A.** Add the lambda:InvokeFunction and sns:Publish actions for the topic ARN to the execution role of the function.
- **B.** Add a statement to the resource-based policy of the function that allows any principal (*) to call lambda:InvokeFunction, to let SNS reach it.
- **C.** Add a statement to the resource-based policy of the function that allows sns.amazonaws.com to invoke it, with the topic ARN as the source ARN.
- **D.** Add a statement to the access policy of the topic that allows lambda.amazonaws.com to call sns:Subscribe and sns:Receive on it.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

SNS needs permission in the function's resource-based policy to invoke it. Scoping the statement to the SNS service principal and the topic ARN allows only this topic.
- A: The execution role controls what the function can do, not who can invoke it. SNS still has no permission to call the function.
- B: This lets SNS invoke the function, but it also opens the function to any principal. That breaks least privilege.
- D: The topic policy controls who can use the topic, not who can invoke the function. The function's resource-based policy must allow SNS.
</details>

## Question #51

A mobile app uploads diagnostic log files to an Amazon S3 bucket. Engineers read the logs often for the first 30 days and rarely between 30 and 90 days. After 90 days, the logs are kept only for audits, and a retrieval time of up to 12 hours is acceptable. All logs must be deleted after 365 days. Which solution will meet these requirements MOST cost-effectively?

- **A.** Keep all objects in the S3 Standard storage class. Run a daily AWS Lambda function on a schedule that deletes the objects that are older than 365 days.
- **B.** Add an S3 Lifecycle rule that transitions objects to S3 Glacier Flexible Retrieval 1 day after creation. Expire the objects after 365 days, and restore objects when engineers need them.
- **C.** Add an S3 Lifecycle rule that transitions objects to S3 Standard-IA after 30 days and to S3 Glacier Deep Archive after 90 days. Expire the objects after 365 days.
- **D.** Add an S3 Lifecycle rule that transitions objects to S3 Standard-IA after 30 days. Keep the objects in Standard-IA until they expire after 365 days.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Each transition matches the access pattern: Standard-IA for rare reads, then Deep Archive, the lowest-cost class, for logs that can wait hours. The expiration action lets S3 delete expired objects with no code.
- A: S3 Standard is the most expensive class for logs that are rarely read, and the cleanup function is custom code to run. A lifecycle expiration action deletes objects with no code.
- B: Archived objects are not available in real time and must be restored before they can be read. Engineers who read logs often in the first 30 days would wait and pay for every retrieval.
- D: Standard-IA fits the 30 to 90 day period, but keeping audit-only logs there for the rest of the year costs more than an archive class.
</details>

## Question #52

A gaming app stores session records in an Amazon DynamoDB table. Each session must expire 24 hours after it is created, and expired sessions must be removed without consuming write capacity. The app must never treat an expired session as valid, even before the item is removed from the table. Which combination of steps will meet these requirements? (Select TWO.)

- **A.** Add a filter expression to queries and scans that excludes items whose expiration time has passed.
- **B.** Run a scheduled AWS Lambda function every hour that scans the DynamoDB table and deletes expired items.
- **C.** Store the expiration time as an ISO 8601 date string attribute and turn on DynamoDB TTL for it.
- **D.** Store the expiration time in Unix epoch milliseconds and turn on DynamoDB TTL for that attribute.
- **E.** Store the expiration time as a Number attribute in Unix epoch seconds and turn on DynamoDB TTL for it.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, E

- A (correct): TTL deletes expired items typically within a few days, not at the exact expiration time. A filter on the expiration time keeps the app from returning sessions that have expired but are still in the table.
- B: Scheduled scans and deletes consume read and write capacity, which the requirement forbids. TTL deletes items at no write cost.
- C: TTL ignores attributes that are not a Number type. These sessions would never be deleted.
- D: A value in milliseconds is read as seconds, which puts the expiration thousands of years in the future. The sessions would never expire.
- E (correct): TTL reads a Number attribute in epoch seconds and deletes expired items without consuming write throughput. This removes sessions automatically.
</details>

## Question #53

A mobile game needs a global leaderboard. Scores change constantly, and the game must return the top 100 players and any player's rank with sub-millisecond latency. Which solution should the developer use?

- **A.** Amazon DynamoDB with a global secondary index on the score attribute
- **B.** Amazon RDS for MySQL with an index on the score column of the table
- **C.** Amazon S3 with one JSON object of scores for each player in a bucket
- **D.** Amazon ElastiCache for Valkey with the scores stored in a sorted set

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Sorted sets keep members ordered by score in memory, so top-N queries and rank lookups are single commands. ElastiCache documents this as a leaderboard use case with in-memory latency.
- A: A GSI can sort scores within each partition key value, but computing a global rank across millions of players is not a native operation. Reads also take single-digit milliseconds, not sub-millisecond.
- B: A relational query can sort and rank players, but ranking every player on each request gets slow as the table grows. It does not deliver sub-millisecond reads.
- C: S3 is object storage with no way to sort or rank across objects. Every rank lookup would read many objects.
</details>

## Question #54

A retail app reads product details from an Amazon DynamoDB table thousands of times each second, and the same popular items are read again and again. The reads are eventually consistent GetItem calls. The team needs response times in microseconds and wants to make as few code changes as possible. Which solution will meet these requirements in the MOST operationally efficient way?

- **A.** Provision DynamoDB Accelerator (DAX) for the table. Switch the app from the DynamoDB client to the DAX client, which accepts the same API calls.
- **B.** Switch the reads to strongly consistent DynamoDB GetItem calls. Raise the read capacity of the table to handle the higher cost of each read.
- **C.** Create a DynamoDB global secondary index that contains the popular items. Change the app to query that index instead of reading the base table.
- **D.** Create an Amazon ElastiCache cluster for product details. Add lazy-loading code that checks the cache before each DynamoDB call and fills it on a miss.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

DAX is an in-memory cache that is API-compatible with DynamoDB. It cuts eventually consistent read times from milliseconds to microseconds, and the code only switches to the DAX client.
- B: Strongly consistent reads cost more and are still served from the table in milliseconds. More capacity does not reach microsecond latency.
- C: A GSI is another table-backed index with the same millisecond latency. It also needs code changes to query it.
- D: ElastiCache can be fast, but the team must write and maintain the caching logic around every call. DAX caches DynamoDB reads with almost no code change.
</details>

## Question #55

A news site uses an Amazon ElastiCache for Valkey cluster in front of an Amazon RDS database. Only a small share of articles is read often, and the team wants the cache to hold only articles that readers actually request. Articles are edited occasionally, and readers may see an older version for up to 10 minutes. If a cache node fails, the site must keep working while the cache refills. Which caching strategy will meet these requirements?

- **A.** Use write-through caching. Write each article to ElastiCache whenever it is saved to the database, and set no TTL on the cache keys.
- **B.** Use lazy loading without a TTL. Rely on the ElastiCache eviction policy to remove older versions of edited articles over time.
- **C.** Use lazy loading. Read from the cache first, and on a miss read the database and write the article to ElastiCache with a 600-second TTL.
- **D.** Preload the cache. Load every article into ElastiCache at deployment time, and serve reads only from the cache with no database fallback.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Lazy loading caches only requested data, and a node failure only causes cache misses that read from the database. A 600-second TTL limits stale articles to 10 minutes.
- A: Write-through puts every saved article in the cache, including articles that nobody reads. The team wants only requested articles cached.
- B: Without a TTL, an edited article can stay stale in the cache indefinitely if it is read often enough to avoid eviction. That breaks the 10-minute limit.
- D: Loading every article fills the cache with data that is rarely read. With no database fallback, a node failure breaks the site.
</details>

## Question #56

A delivery company stores package scan events in an Amazon DynamoDB table in on-demand mode. The partition key is the scan date, and the sort key is a timestamp. On busy days, writes are throttled even though the table is far below its table-level limits, and CloudWatch Contributor Insights shows that one key receives most of the traffic. The app reads events by package ID and in time order. What should the developer do to meet these requirements?

- **A.** Add a DynamoDB Accelerator (DAX) cluster to absorb the write traffic.
- **B.** Switch the table to provisioned mode with much higher write capacity.
- **C.** Add a local secondary index with the package ID as its sort key.
- **D.** Make package ID the partition key and scan time the sort key.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Package IDs have many distinct values, so writes spread across partitions instead of one date, and the key matches how the app reads events. The key schema cannot change in place, so this means a new table and a data copy.
- A: DAX is a read cache and passes writes through to the table. It does not fix throttled writes on a hot key.
- B: Each partition has its own maximum throughput, whatever the table capacity. All of a day's writes still go to one partition key and are throttled.
- C: Local secondary indexes can only be created with the table and share its partition key. The writes still land on the same date key.
</details>

## Question #57

An existing Amazon DynamoDB table with millions of orders uses customerId as the partition key and orderId as the sort key. The app now needs each store's orders sorted by order date, and eventually consistent reads are acceptable. Which solution will meet these requirements?

- **A.** Add a DynamoDB local secondary index with storeId as the sort key of the index and orderDate as a projected attribute.
- **B.** Run a DynamoDB Scan with a filter expression on storeId and sort the orders by orderDate in the application code.
- **C.** Add a DynamoDB global secondary index with storeId as the partition key and orderDate as the sort key, and query it.
- **D.** Query the DynamoDB table with a key condition on storeId and a filter expression that sorts the results by orderDate.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

A GSI can be added to an existing table and can have a different partition key and sort key. Querying it returns a store's orders already sorted by date, with the eventual consistency that GSIs provide.
- A: Local secondary indexes are created when the table is created and cannot be added later. An LSI also keeps customerId as its partition key, so it cannot list orders across customers by store.
- B: A Scan reads the entire table and consumes capacity for every item, even with a filter. Sorting in the application adds more work for each request.
- D: A key condition can only use the table's key attributes, and storeId is not one of them. Filter expressions also cannot sort results.
</details>

## Question #58

A web app writes a user's profile to an Amazon DynamoDB table and then reads it with GetItem. Sometimes the read returns the old values. The app must always return the latest data after a successful write. What should the developer do to meet these requirements?

- **A.** Raise the read capacity of the DynamoDB table to prevent stale reads.
- **B.** Set ConsistentRead to true on the DynamoDB GetItem calls.
- **C.** Send the GetItem calls through a DynamoDB Accelerator (DAX) cluster.
- **D.** Read the profile from a DynamoDB global secondary index instead.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

A strongly consistent read returns the most up-to-date data, reflecting all prior successful writes. Eventually consistent reads, the default, can return older values.
- A: Read capacity affects throttling, not consistency. Eventually consistent reads can still return old data.
- C: DAX serves eventually consistent reads from its cache, which can hold older values. It does not make reads more current.
- D: Reads from a global secondary index are always eventually consistent. The app could still see the old profile.
</details>

## Question #59

A reporting job reads one customer's orders from an Amazon DynamoDB table whose partition key is customerId. The job runs a Scan with a filter expression on customerId and reads every attribute of each item, but it uses only orderId and total. The table is large, and the job consumes too much read capacity and transfers too much data. Which combination of steps will meet these requirements? (Select TWO.)

- **A.** Replace the DynamoDB Scan with a Query that has a key condition on customerId.
- **B.** Keep the DynamoDB Scan and set ConsistentRead to true for each request.
- **C.** Keep the DynamoDB Scan and set the Limit parameter to 100 items per page.
- **D.** Add a filter expression on total to drop orders that the job ignores.
- **E.** Add a projection expression that returns only orderId and total.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, E

- A (correct): A Query reads only the items with the given partition key value instead of the entire table. This cuts the read capacity that the job consumes.
- B: Strongly consistent reads consume twice the read capacity of eventually consistent reads. This makes the problem worse.
- C: Limit only changes the page size. The job still pages through the entire table and consumes the same capacity overall.
- D: Filter expressions are applied after items are read, so they do not reduce read capacity. The Scan still reads the whole table.
- E (correct): A projection expression returns only the listed attributes. It reduces the data sent to the job, although read capacity still depends on item size.
</details>

## Question #60

Two instances of an inventory service sometimes update the same item in an Amazon DynamoDB table at the same time. Each instance reads the item, changes the quantity in memory, and writes the whole item back with PutItem, so one update is sometimes lost. The developer must detect conflicting writes without locking the item for long periods. What should the developer do to meet these requirements?

- **A.** Turn on DynamoDB Streams for the table. Have a Lambda function compare each new image with the old one and undo any update that overwrites a newer value.
- **B.** Switch each write to a BatchWriteItem call. BatchWriteItem applies all the items in a batch as one atomic operation, which stops the two writers from overwriting each other.
- **C.** Add a version attribute to the DynamoDB item. Write with a condition that the version still equals the value that was read, increment it, and retry on ConditionalCheckFailedException.
- **D.** Read the item from DynamoDB with ConsistentRead set to true immediately before each write. Keep the PutItem call as it is, because the read then returns the latest quantity.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

This is optimistic locking: the condition expression rejects a write if another instance changed the item first. The service rereads the item and retries, so no update is lost.
- A: This reacts after data has been overwritten and needs custom logic to decide which value wins. A conditional write prevents the conflict instead.
- B: BatchWriteItem is not atomic and does not support conditions on individual writes. The lost update can still happen.
- D: A strongly consistent read returns current data at read time, but another instance can still write between the read and the write. The second PutItem still overwrites the first.
</details>

## Question #61

A developer is building a mobile app for a fitness company. Users sign in through an Amazon Cognito user pool. After sign-in, the app must upload workout videos directly to an Amazon S3 bucket and read items from an Amazon DynamoDB table. The app must not store any long-term AWS credentials. Which solution will meet these requirements?

- **A.** Create a Cognito identity pool that uses the user pool as an identity provider. Have the app exchange the user pool ID token for temporary AWS credentials after sign-in.
- **B.** Create an IAM user for each person who registers in the user pool. Return the access key of that IAM user to the app after each successful sign-in.
- **C.** Use the access token from the user pool to sign the S3 and DynamoDB requests. Grant the user pool app client an IAM policy for both of these services.
- **D.** Add a Cognito user pool authorizer to an Amazon API Gateway REST API. Have the app send each video through the API to a function that writes to S3.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

An identity pool accepts the user pool token and returns temporary, limited-privilege AWS credentials for an IAM role. The app can then call S3 and DynamoDB directly without any long-term keys.
- B: Access keys for IAM users are long-term credentials, which the app must not store. One IAM user per app user also does not scale and is hard to manage.
- C: User pool tokens are JSON Web Tokens for your own APIs. They cannot sign AWS requests, and an app client cannot have an IAM policy attached, so S3 and DynamoDB would reject the calls.
- D: The authorizer protects the API, but the videos would pass through API Gateway and a function instead of going directly to S3. Large videos would also hit the API payload size limit.
</details>

## Question #62

A company is building a customer portal as a single-page web app. Business customers must sign in with their own corporate identity providers through SAML 2.0. Individual customers must sign in with their Google accounts. The app must receive the same kind of JSON Web Tokens (JWTs) for every user to call the company's APIs. Which solution will meet these requirements with the LEAST operational overhead?

- **A.** Create an Amazon Cognito user pool with a custom authentication flow. Write Lambda triggers that validate the SAML assertions and Google tokens before the user pool issues tokens.
- **B.** Create an Amazon Cognito user pool. Add each SAML identity provider and Google as federated identity providers, and use managed login to host the sign-in pages.
- **C.** Create an Amazon Cognito identity pool. Add each SAML identity provider and Google to the identity pool, and use the identity pool credentials to call the company's APIs.
- **D.** Create an IAM SAML identity provider for each corporate IdP and an IAM OIDC provider for Google. Have the app call AssumeRoleWithSAML or AssumeRoleWithWebIdentity after each user signs in.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

A user pool federates SAML and social providers and then issues its own ID, access, and refresh tokens. Every user ends up with the same JWT format, and managed login supplies the sign-in pages.
- A: Custom authentication flows with Lambda triggers mean writing and maintaining SAML and OIDC validation code. User pools already federate these providers as a built-in feature.
- C: An identity pool returns temporary AWS credentials, not JWTs for the company's own APIs. The app would still need a separate token to call the APIs.
- D: This returns AWS credentials instead of JWTs, and the company would maintain IAM providers for every corporate IdP. It does not give the app one consistent token format.
</details>

## Question #63

A developer is building a mobile app for a media company. The app shows video trailers from an Amazon S3 bucket. Visitors must be able to stream trailers without creating an account. Signed-in users must also be able to save favorites in an Amazon DynamoDB table. Each type of user must receive only the AWS permissions that it needs. What should the developer do to meet these requirements?

- **A.** Use one Amazon Cognito identity pool role for every user. Have the app check whether a user is signed in before it calls DynamoDB to save a favorite.
- **B.** Create an Amazon Cognito user pool with a guest group for visitors. Give the guest group read access to the trailers in the S3 bucket through a group policy.
- **C.** Generate presigned URLs for every trailer and include them in each new app release. Use an Amazon Cognito identity pool for the users who sign in to save favorites.
- **D.** Turn on guest access in an Amazon Cognito identity pool. Give the guest role read access to the trailers and the authenticated role write access to the table.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Identity pools issue temporary credentials to guests (unauthenticated identities) and to signed-in users, each through its own IAM role. Each role carries only the permissions for that type of user.
- A: A check inside the app does not limit the credentials. Visitors would receive DynamoDB write permissions, which breaks least privilege.
- B: User pools authenticate users and issue tokens, but they do not grant AWS credentials to visitors who have not signed in. Groups do not carry IAM policies on their own.
- C: Presigned URLs expire, at most after 7 days, so links shipped in an app release would stop working. New trailers would also need a new app release.
</details>

## Question #64

A development team uses GitHub Actions to deploy an AWS SAM application to a production AWS account. The workflow currently uses an IAM user access key that is stored as a GitHub secret. The team wants to remove the long-term key. Only workflows that run on the main branch of the team's repository must be able to deploy. Which solution will meet these requirements MOST securely?

- **A.** Add GitHub as an IAM OIDC identity provider. Create a deployment role with a trust policy that checks the sub claim for the repository and the main branch.
- **B.** Keep the IAM user for the workflow and rotate its access key every 7 days. Store each new key in AWS Secrets Manager for the workflow to read.
- **C.** Create a deployment role with a trust policy for the existing IAM user. Have the workflow use the stored access key to call AssumeRole before each deployment run.
- **D.** Add GitHub as an IAM OIDC identity provider. Create a deployment role with a trust policy that checks the sub claim for any repository and branch in the organization.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

The workflow exchanges its GitHub OIDC token for temporary role credentials, so no long-term key remains. A sub condition that names the repository and branch limits the role to main branch runs.
- B: Rotation shortens the life of the key, but the workflow still depends on a long-term IAM user key. The team wants to remove the key entirely.
- C: Assuming a role gives temporary credentials, but the workflow still needs the stored long-term key to call AssumeRole. The key has not been removed.
- D: OIDC removes the key, but any repository in the organization and any branch could assume the role. That is broader than the requirement allows.
</details>

## Question #65

A developer is adding an admin feature to an Amazon API Gateway REST API that uses an Amazon Cognito user pool authorizer. Only callers whose tokens carry the custom scope orders/admin can call the DELETE /orders/{id} method. The other methods must keep working with the tokens that the app already sends. What should the developer do to meet these requirements?

- **A.** Add orders/admin as an authorization scope on the DELETE method. Have the app send the signed-in user's access token in the Authorization header for that DELETE call.
- **B.** Add orders/admin as an authorization scope on the DELETE method. Have the app keep sending the signed-in user's ID token in the Authorization header for that DELETE call.
- **C.** Create a usage plan with an API key for each admin user. Require the API key on the DELETE method to provide a second check next to the existing Cognito user pool authorizer.
- **D.** Add a resource policy to the API that allows the orders/admin scope on the DELETE method. Keep sending the same tokens that the app already sends today.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

With scopes on the method, the Cognito authorizer accepts the call only when the access token claims a matching scope. Methods without scopes keep accepting the tokens that the app sends today.
- B: When a method has authorization scopes, API Gateway checks the scope claim, which only access tokens carry. An ID token has no scopes, so every call to the method would fail with 401.
- C: API keys identify callers for usage plans and throttling. AWS advises against using them for authorization, and they do not check OAuth scopes.
- D: API Gateway resource policies control access by principal, source IP address, or VPC endpoint. They cannot evaluate OAuth scopes inside a Cognito token.
</details>

## Question #66

A SaaS company exposes a REST API through Amazon API Gateway. Each request includes a tenant ID in a custom header and an API version in a query string parameter. Authorization depends on both values and on the stage that receives the request. API Gateway must cache each decision for 5 minutes. Which solution will meet these requirements?

- **A.** An Amazon Cognito user pool authorizer with a custom attribute for each tenant ID
- **B.** A TOKEN Lambda authorizer that reads the tenant ID header as its token source
- **C.** A REQUEST Lambda authorizer with the header, query string, and stage variable as identity sources
- **D.** IAM authorization with a resource policy that has conditions on the tenant header and the version query string

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

A REQUEST authorizer receives headers, query string parameters, stage variables, and context variables. With caching on, API Gateway builds the cache key from these identity sources.
- A: A Cognito authorizer validates user pool tokens. It cannot make a decision that combines a custom header, a query string parameter, and the stage.
- B: A TOKEN authorizer receives a single header value as a bearer token. It cannot see the query string parameter or the stage variables that the decision needs.
- D: Resource policies work with conditions such as the source IP address or VPC endpoint, not arbitrary request headers or query strings. The callers would also need to sign requests with SigV4.
</details>

## Question #67

A developer is building a note-taking mobile app. Users sign in through Amazon Cognito and get temporary AWS credentials from an identity pool. The app writes each user's notes directly to one Amazon DynamoDB table. Each user must be able to read and write only that user's own notes. Which combination of steps will meet these requirements? (Select TWO.)

- **A.** Add a dynamodb:Attributes condition that lists the note attributes to the authenticated role.
- **B.** Add a dynamodb:LeadingKeys condition with the ${cognito-identity.amazonaws.com:sub} variable to the authenticated role.
- **C.** Use the user's Cognito identity ID as the partition key value for every note item.
- **D.** Create a local secondary index that uses the identity ID as its sort key for lookups.
- **E.** Create one IAM role for each user and map each user to a role with identity pool rules.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B, C

- A: dynamodb:Attributes limits which attributes a request can read or write. It does not stop a user from reading another user's items.
- B (correct): dynamodb:LeadingKeys checks the partition key of each request. With the identity ID policy variable, one role policy limits every user to the items that carry that user's ID.
- C (correct): Keying each note by the identity ID puts every user's items under a partition key value that belongs to that user. The IAM condition can then match on it.
- D: An index changes how items can be queried, but it does not limit access. Any user could still query any other user's notes.
- E: A role per user does not scale with the number of app users and still needs a policy that names each user's key. One role with a policy variable does the same job.
</details>

## Question #68

A company uses a third-party OpenID Connect (OIDC) identity provider for its partner portal. A developer is building an Amazon API Gateway HTTP API for partners. The API must accept only access tokens that the provider issued for the API's audience and must reject expired tokens. The developer does not want to write or maintain authorization code. Which solution will meet these requirements?

- **A.** Attach a JWT authorizer to the routes. Set the provider's issuer URL as the issuer and the identifier that the provider uses for the API as the audience.
- **B.** Turn on IAM authorization for the routes. Have partners exchange the provider's tokens for temporary AWS credentials and sign each request with SigV4.
- **C.** Create a custom domain name with mutual TLS for the API. Have the identity provider issue a client certificate to each partner and require it on every call.
- **D.** Attach a Lambda authorizer to the routes. Have the function download the provider's signing keys, verify each signature, and check the token's audience and expiry.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

A JWT authorizer validates the signature against the issuer's published keys and checks the issuer, the audience, and the expiry time. API Gateway does this with no custom code.
- B: IAM authorization expects SigV4 signed requests, not OIDC tokens. Partners would need an extra token exchange and signing step.
- C: Mutual TLS authenticates clients with certificates instead of OIDC access tokens. It does not check the token audience or expiry that the requirement names.
- D: A Lambda authorizer can validate the token, but the developer would write and maintain the key download and claim checks. That is the code the developer wants to avoid.
</details>

## Question #69

A developer at a fintech startup manages the Amazon Cognito user pool for the company's web app. A new security rule requires every user to complete multi-factor authentication (MFA) at each sign-in by using an authenticator app. SMS and email codes must not be offered. What should the developer do to meet these requirements?

- **A.** Turn on threat protection with adaptive authentication in the user pool. Require MFA only when Cognito rates a sign-in as high risk.
- **B.** Set MFA to required in the user pool and turn on only TOTP software tokens. Have each user register an authenticator app during onboarding.
- **C.** Set MFA to optional in the user pool and turn on only TOTP software tokens. Prompt each user to set up an authenticator app after the first sign-in.
- **D.** Set MFA to required in the user pool and turn on SMS and TOTP factors. Let each user choose the preferred factor when the user enrolls.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Required MFA makes every user complete a second factor at each sign-in. With only TOTP turned on, users enroll an authenticator app (the app calls AssociateSoftwareToken and VerifySoftwareToken), and no SMS or email codes are offered.
- A: Adaptive authentication asks for MFA only on risky sign-ins. Low-risk sign-ins would skip MFA, which breaks the rule.
- C: With optional MFA, users can skip enrollment and sign in with only a password. The rule requires MFA for every user at every sign-in.
- D: Required MFA covers every user, but turning on SMS offers a factor that the rule forbids.
</details>

## Question #70

A logistics company has an internal mobile app that uses an Amazon Cognito user pool and an identity pool. Drivers upload delivery photos to Amazon S3. Dispatchers also update records in an Amazon DynamoDB table. The app already uses the identity pool to get AWS credentials for each signed-in user. A developer has placed each user in a Drivers group or a Dispatchers group in the user pool. Each user must receive only the permissions for that user's group. Which solution will meet these requirements?

- **A.** Assign an IAM role to each user pool group. In the identity pool, keep the default authenticated role for every user who signs in to the mobile app.
- **B.** Create one IAM role with both sets of permissions for the identity pool. Hide the dispatcher screens in the app from users who are in the Drivers group.
- **C.** Attach IAM policies to each user pool group in the user pool. Have the app send the user's ID token to S3 and DynamoDB with each API request.
- **D.** Assign an IAM role to each user pool group. In the identity pool, set the authenticated role selection to choose the role from the token.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

The user pool adds the group's role to the ID token in the cognito:roles and cognito:preferred_role claims. With role selection from the token, the identity pool issues credentials for that role.
- A: Group roles appear in the token, but the identity pool ignores them when it uses the default authenticated role. Every user would get the same permissions.
- B: Hiding screens does not limit the credentials. Drivers would still receive DynamoDB permissions, which breaks least privilege.
- C: User pool groups hold an IAM role, not attached policies, and S3 and DynamoDB do not accept ID tokens. The app needs AWS credentials from the identity pool.
</details>

## Question #71

A company uses AWS IAM Identity Center for access to a development account and a test account. A developer must run AWS CLI commands against both accounts from a laptop. IAM users and long-term access keys are not allowed. Which solution will meet these requirements with the LEAST operational overhead?

- **A.** Run aws configure sso to create a named profile for each account. Run aws sso login once and pass the profile name with each command.
- **B.** Create an IAM user with access keys in each account. Run aws configure with a named profile for each set of keys on the laptop.
- **C.** Use the portal credentials for the development account only. Run aws sts assume-role into a separate role in the test account at the start of each session.
- **D.** Copy the temporary credentials for each account from the AWS access portal. Paste them into the shared AWS credentials file on the laptop at the start of each work session.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

aws configure sso stores an IAM Identity Center profile for each account. One aws sso login refreshes the session, and the CLI gets temporary credentials for whichever profile a command names.
- B: IAM users with access keys are long-term credentials, which the company does not allow.
- C: This needs an extra role and trust policy in the test account, and the developer must assume it again each session. Identity Center already gives access to both accounts.
- D: The portal credentials work, but they expire and must be copied again for each account and session. That adds daily work that the CLI can handle for the developer.
</details>

## Question #72

A developer is moving a reporting application from a data center to an Amazon EC2 instance. The application uses the AWS SDK for Python (Boto3) to read objects from Amazon S3. In the data center, the application read an access key ID and a secret access key from a configuration file. The developer must remove these keys from the application. Which solution will meet these requirements MOST securely?

- **A.** Save the IAM user's access key and secret as SecureString parameters in Parameter Store. Have the application read both parameters by using the instance's own IAM role at startup.
- **B.** Attach an IAM role with the required S3 permissions to the instance through an instance profile. Let the SDK's default credential provider chain load the role credentials.
- **C.** Put the IAM user's access key and secret in the instance user data as environment variable values. Let the SDK read them from the environment when the application starts.
- **D.** Store the IAM user's access key and secret in AWS Secrets Manager. Have the application read them at startup and pass them to the S3 client in its code.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

The SDK finds the role's temporary credentials through the instance metadata service and refreshes them before they expire. No keys are stored anywhere on the instance.
- A: SecureString encrypts the stored keys, but they remain long-term credentials. If the instance already has a role, that role should hold the S3 permissions itself.
- C: User data is readable by anyone who can view the instance attributes, and the keys are still long-term credentials. This is less secure than a role.
- D: The keys move out of the file, but the application still uses long-term IAM user keys. It would also need a role to read the secret, and that role could call S3 directly.
</details>

## Question #73

A developer's locked-down laptop cannot install software. The developer needs to run AWS CLI commands and short Python scripts with the developer's own console permissions. The scripts must persist between sessions. Which solution will meet these requirements?

- **A.** Paste each script into an AWS Lambda function and run it with a console test event.
- **B.** Open an AWS CloudShell VPC environment and save the scripts in the home directory.
- **C.** Launch AWS CloudShell from the console and save the scripts in the home directory.
- **D.** Launch an Amazon EC2 instance with an instance profile and connect through Session Manager.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

CloudShell runs in the browser with the AWS CLI and Python already installed. It uses the credentials from the console sign-in, and the home directory keeps up to 1 GB per Region between sessions.
- A: The code would run with the function's execution role instead of the developer's own permissions. A Lambda function is also an awkward place to run ad hoc CLI commands.
- B: CloudShell VPC environments do not have persistent storage. The home directory is deleted when the environment times out, so the scripts would be lost.
- D: Session Manager gives a shell without SSH, but commands run with the instance role's permissions, not the developer's console permissions. The developer would also run and pay for an instance.
</details>

## Question #74

A company runs a document-signing service. Customers sign in through the company's own session-based login system, not through AWS. A web app lets customers upload signed contracts of up to 200 MB. Today each file passes through an Amazon API Gateway REST API and an AWS Lambda function before it reaches Amazon S3, and large uploads fail. The browser must upload directly to S3, and customers must never receive AWS credentials. Which solution will meet these requirements in the MOST operationally efficient way?

- **A.** Return AssumeRole credentials that allow s3:PutObject from a Lambda function.
- **B.** Use a Cognito identity pool whose guest role allows s3:PutObject.
- **C.** Return a short-lived S3 presigned PUT URL from a Lambda function.
- **D.** Raise the function's memory and timeout and add binary media types.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

The backend checks the customer's session and signs a URL for one object key with its own role. The browser uploads straight to S3 with that URL and never holds AWS credentials.
- A: The browser would receive temporary AWS credentials, which the requirement forbids. The credentials would also allow uploads to any key the policy covers until they expire.
- B: Guest access hands temporary AWS credentials to anyone who opens the app, without the company's login. Customers must not receive AWS credentials at all.
- D: The upload would still pass through API Gateway, which has a payload limit far below 200 MB. More memory and time do not raise that limit.
</details>

## Question #75

A developer wrote an AWS Lambda function that generates Amazon S3 presigned GET URLs for customer invoices. The code sets the expiration of each URL to 7 days. Customers report that many links stop working after a few hours and return an ExpiredToken error. What is the MOST likely cause of this issue?

- **A.** The URLs were signed with temporary role credentials that expired first.
- **B.** The SDK caps presigned URL expiration at 12 hours.
- **C.** The KMS key material for the invoices rotates every few hours.
- **D.** The bucket policy denies GET requests that do not use HTTPS.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

A presigned URL can't outlive the credentials that signed it. Lambda signs with the execution role's session credentials, so each URL stops working when that session expires, well before 7 days.
- B: The 12-hour cap applies to presigned URLs created in the S3 console. With the SDK or AWS CLI, the expiration can be as long as 7 days.
- C: Rotating a KMS key keeps the older key material available for decryption. Rotation does not break access to existing objects or presigned URLs.
- D: An HTTPS rule would block plain HTTP requests from the start with AccessDenied. It would not make working links fail hours later with ExpiredToken.
</details>

## Question #76

A video platform serves premium courses through Amazon CloudFront. Each course is an HLS stream made of hundreds of small segment files. Only paying subscribers can watch, and the player's existing URLs must not change. Which solution will meet these requirements with the LEAST operational overhead?

- **A.** Issue CloudFront signed cookies scoped to the course path after sign-in.
- **B.** Add an origin access control to the S3 origin and a player sign-in screen.
- **C.** Sign every segment URL with CloudFront and rewrite playlists per viewer.
- **D.** Give the player S3 presigned URLs for each segment in the bucket.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

One set of signed cookies with a custom policy covers every file under the course path. The player keeps its existing URLs, and CloudFront checks the cookies on each segment request.
- B: Origin access control keeps viewers from reaching the bucket directly, but it does not decide which viewers CloudFront serves. A sign-in screen in the player alone does not protect the files.
- C: Signed URLs work, but every segment URL changes and the playlists must be rewritten for each viewer. That breaks the existing URLs and adds work on every request.
- D: This bypasses CloudFront and changes every URL that the player uses. Each segment would also need its own presigned URL.
</details>

## Question #77

A developer serves a single-page app from an Amazon S3 bucket through an Amazon CloudFront distribution. Company policy requires the bucket to use SSE-KMS with a customer managed key. Users must not be able to read objects directly from the bucket, and Block Public Access is turned on for the account. The distribution uses an origin access identity (OAI) today, and requests for the encrypted objects fail with 403 errors. What should the developer do to meet these requirements?

- **A.** Replace the OAI with an origin access control that signs every request. Change the default encryption of the bucket to SSE-S3 and re-encrypt all of the existing objects.
- **B.** Keep the OAI and add a statement to the KMS key policy that grants it kms:Decrypt. Keep the bucket policy statement that allows the OAI to call s3:GetObject.
- **C.** Switch the origin to the S3 website endpoint. In the bucket policy, allow s3:GetObject only for requests that carry a secret Referer header from CloudFront.
- **D.** Replace the OAI with an origin access control that signs every request. Allow the CloudFront service principal for this distribution in the bucket policy and in the KMS key policy.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Origin access control signs each request to S3 and supports SSE-KMS. The bucket policy and key policy allow the CloudFront service principal with the distribution's ARN as the source, so only this distribution can read and decrypt.
- A: Origin access control would work, but SSE-S3 breaks the company policy that requires a customer managed key.
- B: OAI does not support objects encrypted with SSE-KMS without extra workarounds. CloudFront would still fail to read the encrypted objects.
- C: Origin access control and OAI do not work with website endpoints, and a Referer header can be copied by anyone. Users could then read objects from the bucket directly.
</details>

## Question #78

A developer in account A exposes an AWS Lambda function through a function URL that uses the AWS_IAM auth type. A service that runs on Amazon ECS in account B must call the URL. The ECS task role in account B signs each request with SigV4. Calls to the URL require both the lambda:InvokeFunctionUrl and the lambda:InvokeFunction permissions. Only that task role must be able to invoke the function URL. What should the developer do to meet these requirements?

- **A.** Change the function URL auth type to NONE. Have the function check the caller's account ID in a request header.
- **B.** Grant both permissions in the task role's identity policy in account B. Allow the task role ARN in the function's resource-based policy.
- **C.** Add a statement for the task role ARN to the function's resource-based policy in account A only.
- **D.** Grant lambda:InvokeFunctionUrl and lambda:InvokeFunction in the task role's identity policy in account B only.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Cross-account calls need an allow on both sides: the caller's identity policy and the function's resource-based policy. Naming the task role ARN keeps every other principal out.
- A: NONE makes the URL public, and a header is easy to fake. The function would accept requests from anyone on the internet.
- C: For a caller in another account, the resource-based policy alone is not enough. The task role's identity policy in account B must also allow the actions.
- D: For a caller in another account, an identity policy alone is not enough. The function's resource-based policy in account A must also allow the caller.
</details>

## Question #79

An internal inventory service runs behind an Amazon API Gateway HTTP API that uses IAM authorization on its routes. A developer must call the GET /stock route from a new AWS Lambda function in the same account. What should the developer do to meet these requirements?

- **A.** Add a resource policy to the HTTP API that allows the function's execution role. Send unsigned requests to the route.
- **B.** Grant the execution role apigateway:GET on the API. Send the role's credentials in the Authorization header as a bearer token.
- **C.** Create an API key in a usage plan for the function. Send the key in the x-api-key header with each request.
- **D.** Grant the execution role execute-api:Invoke on the route ARN. Sign each request with SigV4 by using the role's credentials.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

With IAM authorization, API Gateway invokes the route only when the SigV4 signed request comes from a principal with execute-api:Invoke on that route. The execution role supplies the credentials for signing.
- A: HTTP APIs do not support resource policies. The caller's identity policy must grant the permission instead.
- B: apigateway actions manage API configuration and do not invoke routes. API Gateway also needs a SigV4 signature, not credentials passed as a bearer token.
- C: API keys meter and throttle callers in usage plans. They do not satisfy IAM authorization, and AWS advises against using them for access control.
</details>

## Question #80

A developer has a new AWS Lambda function that resizes images after users upload them to an Amazon S3 bucket. The function writes metadata for each image to an Amazon DynamoDB table. The S3 event notification cannot invoke the function yet, and the function's execution role allows only writing logs and reading and writing the images in Amazon S3. All permissions must follow least privilege. Which combination of steps should the developer take to meet these requirements? (Select TWO.)

- **A.** Attach the AmazonDynamoDBFullAccess managed policy to the execution role.
- **B.** Add lambda:InvokeFunction on the function ARN to the function's execution role.
- **C.** Add a statement to the function's resource-based policy that allows s3.amazonaws.com to invoke it, with the bucket ARN as the source ARN.
- **D.** Add dynamodb:PutItem on the table ARN to the function's execution role.
- **E.** Add a bucket policy statement that allows the execution role to call lambda:InvokeFunction.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C, D

- A: The managed policy grants every DynamoDB action on every table, which breaks least privilege.
- B: The execution role controls what the function can call, not who can invoke the function. S3 would still be denied.
- C (correct): S3 invokes the function as a service principal, so the permission belongs in the function's resource-based policy. The source ARN condition limits it to this bucket.
- D (correct): The execution role defines what the function can do once it runs. PutItem on one table ARN is the least privilege that the write needs.
- E: A bucket policy controls access to the bucket. It cannot grant a service the right to invoke a Lambda function.
</details>

## Question #81

A developer is writing the execution role policy for an AWS Lambda function. The function runs Query operations on an Amazon DynamoDB table named Orders and on the table's global secondary index named CustomerIndex. The policy must follow least privilege. Which Resource element should the statement for dynamodb:Query use?

- **A.** The table ARN only, because table permissions also cover its indexes
- **B.** An asterisk, because dynamodb:Query does not support resource-level permissions
- **C.** The table ARN and the index ARN, which ends in table/Orders/index/CustomerIndex
- **D.** The index ARN only, which ends in table/Orders/index/CustomerIndex

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Queries on the table are checked against the table ARN, and queries on the index against the index ARN. Naming both grants exactly what the function uses.
- A: A global secondary index has its own ARN under the table. A statement that names only the table ARN denies Query calls on the index.
- B: dynamodb:Query supports resource-level permissions on table and index ARNs. An asterisk would allow queries on every table in the account.
- D: This allows queries on the index but denies the queries that the function runs against the table itself.
</details>

## Question #82

A company's CI system deploys AWS Lambda functions by using an IAM role named ci-deployer. Every function uses the execution role app-lambda-role. Deployments fail with an AccessDenied error for iam:PassRole. The security team requires that ci-deployer can pass only app-lambda-role, and only to Lambda. What should the developer add to the ci-deployer policy?

- **A.** Allow iam:PassRole on app-lambda-role with iam:PassedToService for lambda.amazonaws.com.
- **B.** Allow iam:PassRole on app-lambda-role with aws:CalledVia set to lambda.amazonaws.com.
- **C.** Allow sts:AssumeRole on app-lambda-role and add ci-deployer to that role's trust policy.
- **D.** Allow iam:PassRole on all roles with iam:PassedToService for lambda.amazonaws.com.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

The Resource element limits which role can be passed, and iam:PassedToService limits which service can receive it. Together they meet both rules from the security team.
- B: aws:CalledVia describes requests that a service makes on the principal's behalf. It is not the key that controls which service receives a passed role.
- C: Passing a role is a separate permission from assuming it. The deployment still fails without iam:PassRole, and ci-deployer would gain the role's permissions.
- D: The service condition is right, but ci-deployer could pass any role in the account to Lambda, including roles with broader permissions.
</details>

## Question #83

A company sells a cost-reporting SaaS product that reads billing data from its customers' AWS accounts. A developer at the company is building the onboarding flow. Each customer creates an IAM role in the customer's own account, and the SaaS backend assumes that role from the company's AWS account. The company must prevent one customer from tricking the backend into reading another customer's data by supplying that customer's role ARN. Which solution will meet these requirements MOST securely?

- **A.** Have each customer create an IAM user with read-only billing access. Store the access keys of that IAM user in AWS Secrets Manager in the company's own account.
- **B.** Use the company's own AWS account ID as the external ID for all customers. Have each role trust the company's account with an sts:ExternalId condition for that value.
- **C.** Generate a unique external ID for each customer and store it with the customer record. Have each role trust the company's account with an sts:ExternalId condition.
- **D.** Have each role trust the company's AWS account with no conditions. Store each customer's role ARN in the backend database after the backend checks the format of the ARN.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

The backend always passes the external ID from the calling customer's own record. A role ARN supplied for someone else fails because that role expects a different external ID.
- A: Long-term access keys for every customer are a larger risk to store and rotate. Roles with temporary credentials are the documented approach.
- B: One shared value is the same for every customer, so it cannot tell customers apart. A customer could still point the backend at another customer's role.
- D: Any customer could register another customer's role ARN, and the backend would assume it. This leaves the confused deputy problem open.
</details>

## Question #84

A developer deploys a container to Amazon ECS on AWS Fargate. The task pulls its image from a private Amazon ECR repository and writes reports to an Amazon S3 bucket. The image pull works, but the application gets AccessDenied errors when it calls s3:PutObject. The developer had added the S3 permissions to the task execution role. The application must be able to write the reports. What should the developer do to meet these requirements?

- **A.** Allow the execution role s3:PutObject in the bucket policy.
- **B.** Attach the AmazonECSTaskExecutionRolePolicy managed policy to the task execution role.
- **C.** Set taskRoleArn to a new task role with the S3 permissions.
- **D.** Add the S3 permissions to the Amazon ECS service-linked role.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

The task role's credentials are delivered to the containers, and the SDK picks them up. The execution role is used only by the ECS agent for actions such as pulling images and sending logs.
- A: The application does not run with the execution role's credentials, so a bucket policy for that role has no effect on its calls.
- B: That managed policy covers image pulls and log delivery for the agent. The application still would not receive any S3 permissions.
- D: The service-linked role lets Amazon ECS manage resources such as network interfaces. Its credentials are never given to the application.
</details>

## Question #85

A deployment job runs in an AWS CodeBuild project in a tools account. The project's service role assumes a role named deployer in a production account and then runs an AWS CloudFormation deployment that takes about 45 minutes. A developer changed the job to call AssumeRole with DurationSeconds set to 7200, and the call now fails with a ValidationError. The deployer role has a maximum session duration of 4 hours. The job needs credentials that stay valid for the whole deployment. What should the developer do to meet these requirements?

- **A.** Call GetSessionToken with the service role, then assume the deployer role.
- **B.** Set DurationSeconds to 3600 seconds or less in the AssumeRole call.
- **C.** Raise the deployer role's maximum session duration to 12 hours.
- **D.** Raise the CodeBuild service role's maximum session duration to 12 hours.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

A role session that comes from another role session is limited to one hour. A one-hour session covers the 45-minute deployment, and the call succeeds.
- A: GetSessionToken cannot be called with role credentials. It is meant for IAM users.
- C: The role's maximum session duration does not apply when one role assumes another. Role chaining is capped at one hour no matter what the role allows.
- D: The cap comes from role chaining, not from the first role's settings. Changing the service role does not lift the one-hour limit.
</details>

## Question #86

A healthcare company stores lab results in an Amazon S3 bucket. An audit requires the bucket to reject every request that does not use HTTPS, including requests from principals in the same account. Which solution will meet these requirements?

- **A.** S3 Block Public Access settings for the bucket and for the account
- **B.** A bucket policy that denies all access when aws:SecureTransport is false
- **C.** A bucket policy that allows access only when aws:SecureTransport is true
- **D.** Default encryption with SSE-KMS and an S3 Bucket Key

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

An explicit deny overrides any allow. Every request without TLS fails, whatever permissions the caller has.
- A: Block Public Access stops public grants. It has no effect on whether requests use HTTPS.
- C: An allow statement does not block anything. A principal whose identity policy allows S3 access could still send plain HTTP requests in the same account.
- D: Default encryption protects data at rest. It does not stop requests that are sent without TLS.
</details>

## Question #87

An analytics app writes millions of small objects each day to an Amazon S3 bucket that uses SSE-KMS with a customer managed key. AWS KMS request charges now dominate the bill. The key must stay in use. Which solution will meet these requirements MOST cost-effectively?

- **A.** Switch the bucket to dual-layer encryption with KMS keys (DSSE-KMS).
- **B.** Change the default encryption of the bucket to SSE-S3.
- **C.** Turn on S3 Bucket Keys for SSE-KMS on the bucket.
- **D.** Request a higher KMS request rate quota in Service Quotas.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

A bucket-level key generates data keys inside S3 for a period of time, so S3 calls KMS far less often. The customer managed key still protects every object, and KMS request costs drop sharply.
- A: Dual-layer encryption adds a second layer of encryption and costs more per request than SSE-KMS. It raises the bill instead of lowering it.
- B: SSE-S3 has no KMS charges, but it stops using the customer managed key that the requirement keeps.
- D: A higher quota allows more requests but does not reduce how many are made or what they cost.
</details>

## Question #88

A developer is creating a node-based Amazon ElastiCache (Valkey) cluster to store session data for a web app that runs on Amazon EC2 instances. A security review requires that all traffic between the app and the cache is encrypted. Clients must also authenticate with a password before they can run commands. The developer wants to use only built-in ElastiCache features and keep the existing client library, which supports TLS. Which solution will meet these requirements?

- **A.** Run a TLS proxy such as stunnel on the EC2 instances and on each cache node. Set an AUTH token for the cluster and connect through the proxy.
- **B.** Set an AUTH token on the cluster and leave in-transit encryption turned off. Allow only the security group of the app's instances to reach the cluster on its port.
- **C.** Turn on in-transit encryption and set an AUTH token when creating the cluster. Configure the client library to connect with TLS and to send the token.
- **D.** Turn on encryption at rest with a customer managed KMS key when creating the cluster. Set an AUTH token and connect from the client library with the token.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

In-transit encryption makes the cache accept TLS connections, and AUTH requires a password before any command runs. The client library already supports both.
- A: You cannot install software on ElastiCache nodes, and a proxy is not a built-in feature. In-transit encryption does the same job natively.
- B: ElastiCache allows AUTH only on clusters with in-transit encryption. A security group limits who can connect but does not encrypt traffic.
- D: Encryption at rest protects data on disk, not traffic between the app and the cache. AUTH also requires in-transit encryption to be turned on.
</details>

## Question #89

A developer is adding the custom domain shop.example.com to an Amazon CloudFront distribution. The origin is an Application Load Balancer in eu-west-1. Viewers must use HTTPS, and the certificate must renew without any action from the team. Which solution will meet these requirements?

- **A.** Request a public ACM certificate in us-east-1 with email validation.
- **B.** Request a public ACM certificate in eu-west-1 with DNS validation.
- **C.** Import a certificate from a third-party CA into ACM in us-east-1.
- **D.** Request a public ACM certificate in us-east-1 with DNS validation.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

CloudFront requires the certificate in us-east-1. With DNS validation, ACM renews the public certificate automatically as long as the validation record exists.
- A: The Region is right, but email validation needs someone to approve the renewal email. DNS validation lets ACM renew on its own while the CNAME record stays in place.
- B: CloudFront uses only ACM certificates from the US East (N. Virginia) Region. A certificate in eu-west-1 can serve the load balancer but not the distribution.
- C: ACM does not provide managed renewal for imported certificates. The team would have to get and import a new certificate before each expiry.
</details>

## Question #90

A company runs internal microservices on Amazon ECS behind internal Application Load Balancers. The services use host names under corp.internal, which is not a public domain. A developer must give each load balancer a TLS certificate that the services' clients trust and that renews automatically. Which solution will meet these requirements?

- **A.** Buy certificates for the corp.internal names from a third-party CA and import them into ACM for each load balancer.
- **B.** Request ACM public certificates for the corp.internal names and validate them with DNS records in a private hosted zone.
- **C.** Generate self-signed certificates with OpenSSL and import them into ACM. Add each certificate to the clients' trust stores.
- **D.** Create a private CA in AWS Private CA and request ACM private certificates from it. Add the CA certificate to the clients' trust stores.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

ACM issues private certificates from the private CA and renews them automatically. Clients trust them once the CA certificate is in their trust stores.
- A: Public CAs do not issue certificates for internal names such as corp.internal. Imported certificates would also need renewing by hand each time.
- B: Public certificates need a domain that public DNS can validate. A name that exists only in a private hosted zone cannot be validated for a public certificate.
- C: Imported certificates do not get managed renewal, so someone must replace each one before it expires. Self-signed certificates also have to be trusted one by one.
</details>

## Question #91

A healthcare startup runs a backend service that stores patient scans in an Amazon S3 bucket. A partner contract requires that each scan is encrypted before it leaves the backend servers, and the unencrypted data must never reach AWS storage. The encryption keys must be protected by AWS KMS, and every use of the KMS key must be logged in AWS CloudTrail. The developer wants a library that handles envelope encryption. Which solution will meet these requirements?

- **A.** Turn on default encryption for the bucket with SSE-KMS and a customer managed key. Add a bucket policy that denies uploads that do not include the SSE-KMS header.
- **B.** Add a bucket policy that denies any request that does not use TLS. Turn on default encryption for the bucket with SSE-S3 for every new and existing object.
- **C.** Use SSE-C and send a new 256-bit key that AWS KMS generates with each upload request. Store the encrypted copy of each key next to its object in S3.
- **D.** Encrypt each scan in the backend with the AWS Encryption SDK and a KMS keyring. Upload the encrypted message that the SDK returns to the S3 bucket.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

The Encryption SDK is a client-side library that encrypts data under a data key and wraps that key with the KMS key. S3 only ever stores ciphertext, and each KMS call is logged in CloudTrail.
- A: SSE-KMS is server-side encryption: S3 receives the unencrypted data over TLS and encrypts it on arrival. The contract requires encryption before the data leaves the servers.
- B: TLS protects data in transit and SSE-S3 encrypts it at rest, but S3 still receives the unencrypted data. SSE-S3 also does not use a KMS key that CloudTrail can log.
- C: SSE-C is also server-side encryption. S3 receives the unencrypted object along with the key and does the encryption itself.
</details>

## Question #92

A developer maintains an application that uploads daily reports to an Amazon S3 bucket. A new compliance rule says the reports must be encrypted at rest under a key that the company controls and can disable. Each use of the key must appear in AWS CloudTrail. The upload code must not change. Which solution will meet these requirements with the LEAST operational overhead?

- **A.** Use SSE-C and send the company's key with each upload request.
- **B.** Set default bucket encryption to SSE-S3 and turn on S3 Versioning.
- **C.** Encrypt each report with the AWS Encryption SDK before uploading it.
- **D.** Set default bucket encryption to SSE-KMS with a customer managed key.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Default encryption applies SSE-KMS to every new object without code changes. The company controls the customer managed key, can disable it, and CloudTrail logs each use.
- A: SSE-C requires adding the key to every request, which changes the upload code. The company would also store and manage the keys itself, outside AWS KMS.
- B: SSE-S3 uses keys that S3 manages, so the company cannot disable them and there are no KMS calls to log. Versioning does not change the encryption.
- C: Client-side encryption works but requires changes to the upload code and key handling in the application.
</details>

## Question #93

A developer must encrypt 5 MB JSON documents with an AWS KMS key before an application stores them. The first version of the code sends each document to the KMS Encrypt API, and every call fails. What should the developer do to meet these requirements?

- **A.** Request a larger Encrypt payload size for the account through a Service Quotas increase.
- **B.** Call GenerateDataKey, encrypt each document locally with the returned key, and store the encrypted key with it.
- **C.** Compress each document with gzip, and then call the Encrypt API with the compressed document.
- **D.** Split each document into 4 KB chunks and call the Encrypt API once for each chunk.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Envelope encryption uses a data key from KMS to encrypt the document locally. The encrypted copy of the data key is stored with the document and is decrypted by KMS only when needed.
- A: The 4,096-byte limit for Encrypt is fixed. It cannot be raised through Service Quotas.
- C: Compression does not guarantee that a 5 MB document fits in the 4,096-byte limit of the Encrypt operation.
- D: Chunking would make more than a thousand KMS calls per document and leave the developer to reassemble the pieces safely. Envelope encryption is the documented pattern for large data.
</details>

## Question #94

A payments service in account A encrypts card tokens with a customer managed AWS KMS key that is also in account A. The service sends the ciphertext to an Amazon SQS queue in account B. An AWS Lambda function in account B reads the queue and must decrypt each token by calling the KMS Decrypt API with the key's ARN. No other principal in account B may use the key. The key must stay in account A. Which combination of steps will meet these requirements? (Select TWO.)

- **A.** Add a key policy statement in account A to allow the Lambda execution role from account B to call kms:Decrypt.
- **B.** Attach an SCP to account B that allows kms:Decrypt on the key ARN for the execution role.
- **C.** Add kms:Decrypt on the key ARN to the identity policy of the Lambda execution role in account B.
- **D.** Encrypt the tokens with the AWS managed key for Amazon SQS and share that key with account B.
- **E.** Create an alias for the key in account B and pass the alias name to the Decrypt call.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, C

- A (correct): The key policy decides who can use a key at all. Naming only the execution role from account B keeps every other principal in that account out.
- B: SCPs only limit the maximum permissions in an account. They never grant access to a key.
- C (correct): Cross-account use also needs an IAM policy in the caller's account that delegates the permission. Neither policy alone is enough.
- D: The key policies of AWS managed keys cannot be changed, so these keys cannot be shared with other accounts.
- E: Aliases are local to the account and Region where they are created. An alias in account B cannot point to a key in account A.
</details>

## Question #95

A telemetry service on Amazon ECS encrypts each small message with the AWS Encryption SDK and an AWS KMS key before it writes the message to Amazon S3. At peak load, the service makes thousands of GenerateDataKey calls each second and receives ThrottlingException errors. The developer must cut the number of KMS calls and still encrypt every message. Which solution will meet these requirements?

- **A.** Turn on data key caching in the Encryption SDK. Set limits on the age of each cached key and the number of messages it protects.
- **B.** Replace each GenerateDataKey call with a call to the KMS Encrypt API. Send each message directly to KMS for encryption.
- **C.** Catch each ThrottlingException from KMS in the service. Retry the call with exponential backoff and jitter to prevent lost messages.
- **D.** Request a higher GenerateDataKey quota for the Region in Service Quotas. Keep generating a new data key for every message that the service writes.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Data key caching reuses a data key for several messages within the limits that the developer sets, so the SDK calls KMS far less often. Every message is still encrypted.
- B: Calling Encrypt is still one KMS request per message, and it only works for data up to 4 KB. The number of calls does not go down.
- C: Backoff smooths retries after throttling, but the service still makes one KMS call per message plus the retries.
- D: A higher quota may stop the errors for a while, but it does not reduce the number of KMS calls. The requirement is to cut the calls.
</details>

## Question #96

Developers need shell access to Amazon EC2 instances in private subnets for debugging. The subnets reach the internet through a NAT gateway. The security team does not allow inbound SSH ports, bastion hosts, or shared SSH keys. Which solution will meet these requirements?

- **A.** Use SSH through an EC2 Instance Connect Endpoint in the subnets.
- **B.** Use EC2 Instance Connect to push temporary SSH keys to the instances.
- **C.** Use Session Manager, with the SSM Agent and an instance profile.
- **D.** Give each developer an EC2 key pair and rotate the pairs monthly.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

The SSM Agent opens an outbound connection to Systems Manager, so no inbound ports, bastion hosts, or SSH keys are needed. The instance profile needs the AmazonSSMManagedInstanceCore policy, and IAM policies decide who can start a session.
- A: The endpoint reaches private instances without a bastion host, but it still uses SSH. The instances' security groups must allow inbound SSH from the endpoint.
- B: Instance Connect removes long-lived keys, but the connection is still SSH, so the instances must allow inbound traffic on the SSH port.
- D: Key pairs per developer still require SSH keys and an open inbound SSH port on each instance.
</details>

## Question #97

A company runs about 40 AWS Lambda functions in one account, and teams add new functions every week. A review finds that some functions write customer email addresses and credit card numbers from request payloads to their CloudWatch Logs log groups. Support engineers must keep reading the logs to troubleshoot. Only the security team may see the original values. The developer wants a solution that also covers functions created later. Which solution will meet these requirements in the MOST operationally efficient way?

- **A.** Create an account-level data protection policy in CloudWatch Logs with managed data identifiers for email addresses and credit card numbers. Grant logs:Unmask only to the security team.
- **B.** Add a shared logging library to every function that removes email addresses and card numbers before each log call. Add the library to the team's code review checklist.
- **C.** Create a data protection policy on each existing log group with managed data identifiers for email addresses and credit card numbers. Grant logs:Unmask only to the security team.
- **D.** Add a subscription filter to each log group that sends events to a Lambda function. Have the function remove sensitive values and write the events to new log groups.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

An account-level policy applies to all existing log groups and to log groups created later. Matching values are masked when they are ingested, and only principals with logs:Unmask can see them.
- B: Each function must adopt and keep using the library, and any missed code path still leaks data. This is more work than a managed policy.
- C: Policies on each log group mask the data, but every new function's log group needs its own policy. Functions added later would be missed until someone adds one.
- D: The original events stay unmasked in the source log groups, and the team must run and maintain extra functions and log groups.
</details>

## Question #98

A support portal reads customer items from an Amazon DynamoDB table by using an IAM role. The table's primary key is the customer's email address. Each item includes a national ID number and a date of birth along with the customer's name, email address, and order history. The role must be able to read only the name, email address, and order history attributes. Which solution will meet these requirements?

- **A.** Set a ProjectionExpression with the allowed attributes in every request that the portal sends.
- **B.** Add dynamodb:Attributes conditions for the allowed attributes and require dynamodb:Select to be SPECIFIC_ATTRIBUTES.
- **C.** Create a global secondary index that projects only the allowed attributes, and have the portal query only that index.
- **D.** Add a dynamodb:LeadingKeys condition to the role's policy that lists the allowed attribute names.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

dynamodb:Attributes lists the top-level attributes that a request may access, and the list must include the table's key attributes. Requiring SPECIFIC_ATTRIBUTES blocks requests that would return whole items, so the sensitive attributes stay hidden.
- A: The portal code would limit what it asks for, but IAM does not enforce it. Any request without the expression would return every attribute.
- C: The index helps the portal, but the role can still read the base table and see every attribute. Nothing in IAM limits it.
- D: dynamodb:LeadingKeys matches partition key values, not attribute names. It controls which items a role can read, not which attributes.
</details>

## Question #99

A developer is building an order service that runs on AWS Lambda and connects to an Amazon RDS for PostgreSQL DB instance. Today the master user password is stored in a Lambda environment variable and has not changed in two years. A security review requires the password to rotate at least every 30 days without application downtime. The function opens a new database connection for each invocation and must always use the current password. The team does not want to write or maintain rotation code. Which solution will meet these requirements with the LEAST operational overhead?

- **A.** Store the password in Secrets Manager and write a custom rotation Lambda function for it. Configure the secret to run the new rotation function on a 30-day schedule.
- **B.** Turn on the option for RDS to manage the master user password in Secrets Manager. Have the function read the secret from Secrets Manager when it opens a connection.
- **C.** Store the password as a SecureString parameter in Parameter Store. Create an EventBridge Scheduler schedule that invokes a Lambda function to change the password in both places every 30 days.
- **D.** Keep the password in the encrypted environment variable. Update the variable and the database password with an AWS CloudFormation stack update every 30 days.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

RDS stores the master password in Secrets Manager and rotates it with managed rotation, every seven days by default. The function always reads the current value, and no rotation code is needed.
- A: Secrets Manager rotation works, but the team would write and maintain the rotation function. Managed rotation for RDS removes that work.
- C: The team would write and maintain the function that changes the password in both places. That is the rotation code the team wants to avoid.
- D: Each rotation needs a deployment, and functions that already loaded the old value would fail until they restart. This is neither automatic nor free of downtime.
</details>

## Question #100

A developer needs to store 30 configuration values, including two third-party API keys that never rotate. Several Lambda functions and an Amazon ECS service read the values, which must be updated in one place. All values must be encrypted at rest. Which solution will meet these requirements MOST cost-effectively?

- **A.** Standard-tier SecureString parameters in Parameter Store
- **B.** Advanced-tier SecureString parameters in Parameter Store
- **C.** Lambda environment variables encrypted with a customer managed key
- **D.** One AWS Secrets Manager secret for each configuration value

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Standard parameters have no storage charge, and SecureString encrypts each value with a KMS key. Every function and the ECS service read the same parameters.
- B: Advanced parameters cost money each month and add features such as parameter policies and larger values, which this use case does not need.
- C: Environment variables live in each function, so the values would be updated in many places. The ECS service also cannot read them.
- D: Secrets Manager charges for each secret every month. Its main extra, automatic rotation, is not needed for keys that never rotate.
</details>

## Question #101

A developer is moving a legacy web application into a container that runs on Amazon ECS with AWS Fargate. The application reads its database password from an environment variable named DB_PASSWORD, and the developer must not change the application code. The password is stored in AWS Secrets Manager and is encrypted with a customer managed AWS KMS key. The password must not be stored in the image or in the task definition. Which combination of steps will meet these requirements? (Select TWO.)

- **A.** Allow secretsmanager:GetSecretValue on the secret and kms:Decrypt on the key in the task role.
- **B.** Allow secretsmanager:GetSecretValue on the secret and kms:Decrypt on the key in the task execution role.
- **C.** Add a secrets entry to the container definition with DB_PASSWORD as the name and the secret ARN as valueFrom.
- **D.** Add an environment entry to the container definition with DB_PASSWORD as the name and the secret ARN as the value.
- **E.** Add a sidecar container that calls GetSecretValue at startup and writes the password to a shared volume.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B, C

- A: The task role gives permissions to the application code, but secret injection happens before the containers start and uses the task execution role.
- B (correct): The ECS agent retrieves secrets for injection with the task execution role. It needs to read the secret and decrypt it with the customer managed key.
- C (correct): ECS reads the secret when the task starts and injects its value as the DB_PASSWORD environment variable. Only the ARN is in the task definition.
- D: Values in an environment entry are passed as literal text. The application would receive the ARN instead of the password.
- E: A sidecar writes the password to a file, not to the environment variable that the application reads. It also adds a container to build and maintain.
</details>

## Question #102

An AWS Lambda function in account B must read a database secret that is stored in AWS Secrets Manager in account A. The secret is encrypted with the AWS managed key aws/secretsmanager. Only the function's execution role may read the secret. What should the developer do to meet these requirements?

- **A.** Keep the AWS managed key. Change its key policy to allow the execution role in account B to call kms:Decrypt.
- **B.** Keep the AWS managed key. Add a resource policy to the secret and an identity policy to the execution role in account B.
- **C.** Re-encrypt the secret with a customer managed key that allows the role to decrypt. Add a resource policy to the secret and an identity policy to the role.
- **D.** Replicate the secret to account B with Secrets Manager replication. Grant the execution role access to the replica in account B.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Cross-account access needs an allow in the secret's resource policy and in the role's identity policy. A customer managed key lets the key policy allow the role to decrypt.
- A: The key policies of AWS managed keys cannot be edited. A customer managed key is required for cross-account access.
- B: The resource policy and identity policy are needed, but the AWS managed key cannot be used from another account. Decryption would still fail.
- D: Secrets Manager replication copies a secret to other Regions in the same account. It does not share a secret with another account.
</details>

## Question #103

An AWS Lambda function in us-east-1 calls the Amazon Bedrock Converse API with the US geographic cross-Region inference profile for one Anthropic Claude model. The function's execution role must allow calls through this profile and must not allow any other model. Which permissions should the developer grant to the execution role?

- **A.** bedrock:Converse on the inference profile ARN and on the foundation model ARN in us-east-1
- **B.** bedrock:InvokeModel on the inference profile ARN and on the model ARN in each destination Region
- **C.** bedrock:InvokeModel on the inference profile ARN, with no foundation model ARNs
- **D.** bedrock:InvokeModel on the foundation model ARN in us-east-1 and the other US Regions, with no profile ARN

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Bedrock evaluates the inference profile and the foundation model in each Region that the profile can route to. Granting InvokeModel on exactly these ARNs allows only this model.
- A: Converse calls are authorized with bedrock:InvokeModel. There is no separate permission that this policy could grant instead.
- C: Bedrock also checks the foundation model in the source Region and in every destination Region. Without those resources, the requests are denied.
- D: Bedrock also authorizes the inference profile resource itself. Without the profile ARN, requests are denied even though the model ARNs are allowed.
</details>

## Question #104

A company has 30 member accounts in AWS Organizations. Legal review requires one specific Amazon Bedrock model to be blocked in every member account, including accounts added later, until the review ends. Some accounts have already invoked the model. Which solution will meet these requirements in the MOST operationally efficient way?

- **A.** Open the Model access page of the Amazon Bedrock console in each member account. Remove access to the model on that page.
- **B.** Attach an SCP to the organization root. In the SCP, deny aws-marketplace:Subscribe for the model's product ID.
- **C.** Attach an SCP to the organization root. In the SCP, deny the actions that invoke the model on each Bedrock endpoint.
- **D.** Attach an IAM policy to every role in each member account. In the policy, deny aws-marketplace:Subscribe for the model's product ID.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Denying the invoke actions on the bedrock-runtime and bedrock-mantle endpoints blocks the model whether or not an account is subscribed. An SCP on the root covers all member accounts, including new ones.
- A: Serverless models are enabled by default in commercial Regions, and the Model access page no longer grants or removes that access. It would also be work in every account.
- B: This only stops new subscriptions. Accounts that already invoked the model are subscribed and could keep calling it.
- D: Denying the subscription does not stop invocations in accounts that are already subscribed. It also needs a policy on every role in every account.
</details>

## Question #105

A developer runs an AWS Lambda function in private subnets that have no route to the internet. The function calls the Amazon Bedrock Converse API to summarize insurance claims. Traffic to Bedrock must stay on the AWS network. Only the function's execution role may use Bedrock from the VPC, and only for one approved model. The security team wants a network-level control in addition to the execution role's policy. Which solution will meet these requirements MOST securely?

- **A.** Create an interface VPC endpoint for bedrock-runtime with private DNS turned on. Keep the default endpoint policy and rely on the execution role's policy for the model restriction.
- **B.** Create an interface VPC endpoint for the bedrock service with private DNS turned on. Attach an endpoint policy that allows bedrock:InvokeModel on the approved model ARN for the execution role only.
- **C.** Create an interface VPC endpoint for bedrock-runtime with private DNS turned on. Attach an endpoint policy to allow bedrock:InvokeModel on the approved model ARN for the execution role only.
- **D.** Add a NAT gateway in a public subnet and route the private subnets through it. Allow only outbound HTTPS in the function's security group and limit the model in the role's policy.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

PrivateLink keeps the calls on the AWS network, and private DNS sends the SDK's default endpoint to the VPC endpoint. The endpoint policy adds a network-level limit on which principal and model can be used.
- A: The default endpoint policy allows full access to Bedrock through the endpoint. Any principal in the VPC with Bedrock permissions could use any model, so there is no network-level control.
- B: The bedrock endpoint serves control plane operations. Converse calls go to bedrock-runtime, so they would not use this endpoint and would fail without internet access.
- D: A NAT gateway gives the subnets a path to the internet and to the public Bedrock endpoint. A security group cannot filter by IAM principal or model, so there is no network-level control over who calls Bedrock or which model they use.
</details>

## Question #106

A European insurer's chatbot calls an Anthropic model through a global cross-Region inference profile for higher throughput. A new compliance rule requires that prompts and responses are processed only in EU Regions. The company still wants requests spread across Regions. Which solution will meet these requirements?

- **A.** Keep the global profile and deny non-EU Regions with an SCP.
- **B.** Keep the global profile and log invocations in an EU Region.
- **C.** Switch to the EU geographic inference profile for the model.
- **D.** Keep the global profile and add a denied topic for non-EU data.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

A geographic profile routes requests only among Regions in that geography. The EU profile keeps processing in EU Regions while still spreading the load.
- A: A global profile cannot be limited to EU Regions. Its requests are authorized against an unspecified Region, so an SCP that denies every Region outside the EU blocks the calls instead of keeping them in the EU.
- B: Logging records requests in an EU Region, but the global profile can still process them anywhere. Logging does not change routing.
- D: Guardrails filter the content of prompts and responses. They do not control which Regions process a request.
</details>

## Question #107

A bank's customer chatbot calls a model through the Amazon Bedrock Converse API with a guardrail attached. Model responses sometimes repeat a customer's full email address or phone number. The conversation must continue with placeholders in place of those values. The chatbot must also refuse every request for personal investment recommendations. Which combination of steps will meet these requirements? (Select TWO.)

- **A.** Set the content filter for the misconduct category to HIGH for prompts and responses.
- **B.** Add a sensitive information filter that masks the EMAIL and PHONE PII types in responses.
- **C.** Turn on the prompt attack filter at HIGH strength for the user prompts.
- **D.** Add a denied topic for investment advice with a clear definition and sample phrases.
- **E.** Add a sensitive information filter that blocks the EMAIL and PHONE PII types in responses.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B, D

- A: The misconduct filter targets content about criminal activity. It does not recognize ordinary requests for investment advice.
- B (correct): Masking replaces each detected value with its PII type, such as {EMAIL}, and lets the rest of the response through. The conversation continues with placeholders.
- C: The prompt attack filter detects jailbreaks and prompt injection. A plain request for investment advice is not a prompt attack.
- D (correct): A denied topic defines a subject that the guardrail blocks in prompts and responses. Investment recommendations are a business topic, which denied topics cover.
- E: Block stops the whole response and returns the blocked message. The requirement is to keep the conversation going with placeholders.
</details>

## Question #108

A company runs an open-weight model on its own Amazon EKS cluster and also calls a third-party model API for some tasks. The company already has an Amazon Bedrock guardrail with content filters and PII masking, which the security team versions and owns. A developer must apply that same guardrail to user inputs and to model outputs for both models. The developer does not want to build or maintain separate filtering logic. Which solution will meet these requirements with the LEAST operational overhead?

- **A.** Turn on model invocation logging with the guardrail attached to the logging configuration. Review the logs each day for content that the guardrail flags.
- **B.** Send all requests through the Converse API with the guardrail in guardrailConfig. Set the model ID to the EKS endpoint and to the endpoint of the third-party API.
- **C.** Call the ApplyGuardrail API with the existing guardrail for each user input and each model output. Set the source to INPUT or OUTPUT and act on the returned result.
- **D.** Write a Lambda function with regular expressions for each content category and PII type. Call the function before and after each model request to prevent unsafe content.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

ApplyGuardrail evaluates any text against a guardrail without invoking a Bedrock model. The same guardrail checks inputs and outputs for both models, and no filtering logic needs to be built.
- A: Invocation logging covers only calls to Bedrock models, and daily reviews find problems after users have seen them.
- B: Converse calls only models that Amazon Bedrock serves. It cannot send requests to a model on EKS or to a third-party API.
- D: This is the separate filtering logic that the developer wants to avoid, and regular expressions miss much of what content filters detect.
</details>

## Question #109

A developer calls the Amazon Bedrock InvokeModel API with a guardrail that has the prompt attack filter turned on. Each request contains a long system prompt written by the developer, followed by the user's message. The developer uses InvokeModel because the application needs a model-specific request format. Tests show that injection attempts in user messages are not detected. The filter must evaluate only the user's message, not the developer's instructions. What should the developer do to meet these requirements?

- **A.** Add a denied topic that describes attempts to override the system instructions. Include several sample phrases of such attempts in the topic definition.
- **B.** Wrap the system prompt in guardrail input tags with a fixed tag suffix. Leave the user's message outside the tags.
- **C.** Raise the prompt attack filter strength to HIGH. Apply the filter to both the input and the output of each request.
- **D.** Wrap the user's message in guardrail input tags. Use a new random tag suffix for each request and pass it in the guardrail configuration.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Input tags mark the user's message for evaluation and leave the system prompt out. A random suffix for each request stops users from guessing the tag and closing it early.
- A: Denied topics block subjects, not manipulation techniques, and would also scan the system prompt. The prompt attack filter is the right control once input is tagged.
- B: This evaluates the developer's instructions and skips the user's message, the opposite of what is needed. A fixed suffix is also easier to guess.
- C: Strength does not fix the problem. With InvokeModel, the prompt attack filter skips requests that have no input tags.
</details>

## Question #110

A company already uses Amazon Bedrock Agents Classic. A developer is updating an agent that has an action group whose Lambda function cancels customer orders. The end user must approve each cancellation in the chat before it happens. The existing Lambda function must still perform the cancellation. Which solution will meet these requirements?

- **A.** Instruct the agent in its prompt to ask before canceling.
- **B.** Turn on user confirmation for the action group's cancel function.
- **C.** Attach a guardrail with a denied topic for order cancellations.
- **D.** Configure return of control and cancel orders in the application.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

With user confirmation turned on, the agent returns a confirmation request, and the action group function runs only if the user confirms. A denial means the function does not run.
- A: An instruction in the prompt depends on the model following it. It does not guarantee that the function never runs without approval.
- C: A denied topic would block conversations about cancellations entirely instead of asking the user to approve them.
- D: Return of control sends the action details to the application, which would then perform the cancellation itself instead of the existing Lambda function.
</details>

## Question #111

A travel company runs a customer support agent on Amazon Bedrock AgentCore Runtime. The agent calls tools through an AgentCore Gateway, including an issue_refund tool that a Lambda function implements. The security team requires every refund over 500 USD to be blocked, no matter what the model decides. Several teams build agents with different frameworks. The rule must be enforced outside the agent's code and must apply to every agent that uses the gateway. Which solution will meet these requirements?

- **A.** Add a rule to the system prompt of each agent to prevent refunds over 500 USD. Include several examples of refund requests that the agent must always refuse.
- **B.** Create a policy engine in Policy in AgentCore with Cedar policies that permit the tools and forbid issue_refund over 500. Associate the policy engine with the gateway.
- **C.** Give each user session its own runtime session ID in AgentCore Runtime. Store each user's refund history in AgentCore Memory and have the agent check that history first.
- **D.** Attach an Amazon Bedrock guardrail with a denied topic for large refunds to each agent's model calls. Block the topic in both the prompts and the responses of every agent.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Policy in AgentCore checks each tool call at the gateway and denies by default. Permit rules allow the tools, and a forbid rule, which always wins, blocks large refunds for every agent on the gateway.
- A: Prompt rules depend on the model and are not deterministic. They also live inside each agent instead of at the gateway.
- C: Session isolation and memory keep users' data apart, but neither blocks a tool call. The agent could still issue a large refund.
- D: Guardrails filter the text of prompts and responses. They do not evaluate the parameters of a tool call before the tool runs.
</details>

## Question #112

A developer turned on Amazon Bedrock model invocation logging to a CloudWatch Logs log group. The app's guardrail masks PII in model responses, but the log events still show customers' full names and phone numbers. Only the security team may see the original values. What should the developer do to meet these requirements?

- **A.** Attach a data protection policy to the log group and grant logs:Unmask only to the security team.
- **B.** Encrypt the log group with a customer managed KMS key whose key policy allows only the security team.
- **C.** Send the invocation logs to an Amazon S3 bucket that uses default encryption instead.
- **D.** Add a sensitive information filter with the mask action for prompts to the guardrail.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

A data protection policy masks matching values as events are ingested, and only principals with logs:Unmask can view them. Everyone else sees masked data.
- B: Encrypting the log group protects the data at rest. Anyone allowed to read the log group still sees the full values.
- C: Encryption at rest in S3 does not mask anything. Anyone who can read the objects still sees the full values.
- D: Guardrail masking changes what the model receives and returns, but invocation logs always keep the original request. The names and numbers would still appear in the logs.
</details>

## Question #113

A developer builds a Python AWS Lambda function with AWS SAM on a macOS laptop. A dependency includes natively compiled C extensions. After deployment, every invocation fails with an import error for that module. The function code must not change. What should the developer do to meet these requirements?

- **A.** Change the function's architecture setting from x86_64 to arm64 to match the Apple silicon laptop. Deploy the existing package again.
- **B.** Run sam build --cached to reuse the dependency artifacts from the last build. Deploy the function again with sam deploy.
- **C.** Run sam build --use-container to compile the dependencies in a Lambda-like container. Deploy the function again with sam deploy.
- **D.** Move the library into a Lambda layer that sam build builds on the laptop. Attach the layer to the function and deploy again.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

The --use-container flag compiles the function and its native dependencies inside a container that matches the Lambda environment. The resulting binaries load correctly after deployment, with no code change.
- A: Matching the CPU architecture is not enough, because the library was compiled for the macOS operating system, not Linux. The import error remains.
- B: The cached build reuses the same artifacts that were compiled for macOS. Lambda runs on Amazon Linux, so the compiled module still fails to load.
- D: A layer built on the laptop contains the same macOS binaries. Moving them into a layer changes where they are stored, not whether Lambda can load them.
</details>

## Question #114

A developer packages shared Python utilities as an AWS Lambda layer. The developer zips the utils package folder and its dependency folders at the root of the .zip file and publishes a new layer version. After the functions are updated to use that version, every invocation fails with No module named 'utils'. What is the MOST likely cause of this issue?

- **A.** The packages are not under a python directory in the .zip file. Lambda does not add them to the import path in /opt.
- **B.** The layer content is larger than the layer size quota. Lambda extracts only part of the files into the /opt directory.
- **C.** The functions' execution roles do not allow lambda:GetLayerVersion. Lambda does not mount the layer when the function starts.
- **D.** The functions reference the layer by its unversioned ARN. Lambda keeps loading the files from an older layer version.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Lambda extracts layer content into /opt, and for Python only folders such as python or python/lib/python3.x/site-packages are on the import path. Files at the root of the .zip file are present but cannot be imported.
- B: An oversized layer is rejected when it is published or attached, not partially extracted. The publish and the function update both succeeded.
- C: The GetLayerVersion permission is checked for the principal that adds the layer to the function, not for the execution role at run time. The update already succeeded, so permissions are not the problem.
- D: A function must reference a specific layer version ARN, and the scenario says the functions use the new version. An older version is not being loaded.
</details>

## Question #115

A company's CI pipeline pushes a new container image to an Amazon ECR repository for every commit, about 60 images each day. Release images carry tags that start with release-. Other images become untagged when newer builds take their tags. Developers sometimes pull a recent untagged image by digest to debug a build. Storage costs keep growing. The company must keep only the 20 most recent release images and must delete untagged images that are older than 14 days. Which solution will meet these requirements with the LEAST operational overhead?

- **A.** Add an ECR lifecycle policy with a rule that expires untagged images 14 days after push. Add a second rule that keeps only 20 images that match the release-* tag pattern.
- **B.** Add an ECR lifecycle policy with one rule that uses a tagStatus of any and expires every image 14 days after it is pushed to the repository.
- **C.** Schedule an AWS Lambda function with Amazon EventBridge Scheduler to run every day. Have the function list the images and call the ECR BatchDeleteImage API for the images to remove.
- **D.** Add an Amazon S3 Lifecycle configuration to the bucket that stores the repository's image layers. Expire objects 14 days after creation and keep 20 noncurrent versions.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

ECR lifecycle policies support a sinceImagePushed rule for untagged images and an imageCountMoreThan rule for tagged images that match a pattern. ECR evaluates the rules automatically, with no code to run.
- B: A single any rule also expires release images after 14 days. The company must keep the 20 most recent release images regardless of age.
- C: A scheduled function can delete the right images, but the company would write, test, and maintain custom code that a built-in feature already provides.
- D: ECR manages the storage of image layers itself. Customers do not get access to an S3 bucket for the repository, so an S3 Lifecycle configuration cannot apply.
</details>

## Question #116

A development team deploys an Amazon ECS service from images in an Amazon ECR repository. The task definition references the image tag v2. Last week, a developer pushed a hotfix build with the same v2 tag, and a forced redeployment of the same revision then ran different code than before. The team needs every running task to map to one specific build. A tag must never move to a different image. Which combination of steps will meet these requirements? (Select TWO.)

- **A.** Tag each image with its Git commit SHA and reference that tag.
- **B.** Turn on scan on push for the ECR repository to prevent unsafe deployments.
- **C.** Add an ECR lifecycle policy that expires images whose tag is reused.
- **D.** Turn on tag immutability for the ECR repository to prevent tag overwrites.
- **E.** Tag each image as latest and force a new ECS service deployment.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, D

- A (correct): A commit SHA is unique to each build, so the tag in the task definition identifies exactly which code each task runs. Each new build gets a new tag and a new task definition revision.
- B: Scan on push checks images for software vulnerabilities. It does not stop a tag from being reused or link tasks to builds.
- C: Lifecycle rules can expire images that became untagged, but they run after the tag has already moved. They do not prevent a tag from being reused.
- D (correct): With tag immutability turned on, ECR rejects a push that reuses an existing tag with ImageTagAlreadyExistsException. A tag can then never point to a different image.
- E: The latest tag moves with every push, which is the problem the team wants to remove. Forcing a deployment does not make the tag traceable.
</details>

## Question #117

A company runs an Amazon ECS service on AWS Fargate with x86_64 tasks. A developer is adding a second service that runs on ARM64 Fargate tasks to lower costs. Both services run the same application from one Amazon ECR repository. The developer wants both task definitions to reference one image tag, and each task must pull the image that was built for its CPU architecture. Which solution will meet these requirements?

- **A.** Build and push one image for each architecture under the same tag, pushing the ARM64 image last. ECR keeps both images under the tag and serves the one that matches each task.
- **B.** Build and push only the x86_64 image. Set the CPU architecture in the new task definition's runtime platform to ARM64 and let Fargate translate the image at run time.
- **C.** Build and push one image for each architecture under separate tags. Use the ARM64 tag in both task definitions, because ARM64 images also start on x86_64 Fargate tasks.
- **D.** Build and push one image for each architecture. Create a Docker manifest list that references both images, push it to the repository, and use its tag in both task definitions.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

A manifest list groups images for different architectures under one reference. ECS and Fargate pull the image that matches the task's CPU architecture, so both task definitions can use the same tag.
- A: A tag points to one manifest at a time, so the second push moves the tag (or is rejected if tags are immutable). The x86_64 tasks would then pull the ARM64 image.
- B: Fargate does not translate x86_64 binaries to ARM64. A task on ARM64 needs an image built for ARM64, so this task fails to start.
- C: An image built for ARM64 does not run on x86_64 hosts. The existing x86_64 service would fail when it pulls that image.
</details>

## Question #118

A team moves its source code from an on-premises Git server to a private GitHub repository. A developer must update the team's AWS CodePipeline pipeline to start automatically on each push to the main branch. The company does not want any long-lived GitHub credentials, such as personal access tokens, stored in AWS. What should the developer do to meet these requirements?

- **A.** Create a GitHub personal access token and store it in AWS Secrets Manager. Change the CodePipeline source action to the GitHub version 1 provider, and reference the secret for webhook and repository access.
- **B.** Create a connection in AWS CodeConnections with the AWS CLI and leave it in the Pending state. Add an Amazon EventBridge rule that starts the CodePipeline pipeline when GitHub reports a push.
- **C.** Create a connection in AWS CodeConnections and install the AWS Connector for GitHub app in the organization. Change the CodePipeline source action to the GitHub (via GitHub App) provider that uses the connection.
- **D.** Add a GitHub Actions workflow that uploads the repository to an Amazon S3 bucket by using an IAM user's access keys. Change the CodePipeline source action to Amazon S3 with change detection.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

CodeConnections uses the AWS Connector for GitHub app, so no personal access token is stored in AWS. The GitHub (via GitHub App) source action starts the pipeline on pushes to the configured branch.
- A: This stores a long-lived personal access token in AWS, which the company does not want. The GitHub version 1 action is also not the recommended way to connect GitHub.
- B: A connection created with the AWS CLI stays Pending until someone completes it in the console, and a pending connection cannot be used. GitHub also does not send push events to an EventBridge bus by default.
- D: The IAM user's access keys are long-lived credentials stored in GitHub, and the extra workflow adds work. The company wants to avoid long-lived credentials.
</details>

## Question #119

A team publishes internal npm packages that several Node.js services share, and builds run in AWS CodeBuild. The team wants one private registry in AWS that holds the internal packages and also provides public packages from npmjs.com. Registry credentials for builds must be short-lived. Which combination of steps will meet these requirements? (Select TWO.)

- **A.** Run aws codeartifact login --tool npm in the buildspec pre_build phase.
- **B.** Configure npm with a CodeArtifact authorization token that never expires.
- **C.** Push the internal packages to Amazon ECR and set it as the npm registry.
- **D.** Create an AWS CodeArtifact repository whose upstream has an npmjs.com external connection.
- **E.** Add a long-lived npmjs.com automation token to the CodeBuild environment variables.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, D

- A (correct): The login command fetches a CodeArtifact authorization token with the build role's temporary credentials and writes it to the npm configuration. The token expires after 12 hours by default.
- B: CodeArtifact tokens last between 15 minutes and 12 hours, so a token that never expires is not possible. The requirement is short-lived credentials anyway.
- C: Amazon ECR stores container images and OCI artifacts. It does not serve the npm registry protocol, so npm install cannot use it as a registry.
- D (correct): CodeArtifact stores the internal packages, and the upstream repository with an external connection fetches public npm packages on request. Builds then use only the CodeArtifact endpoint.
- E: A long-lived npmjs.com token does not meet the short-lived credential requirement. It also gives the team no private registry in AWS for the internal packages.
</details>

## Question #120

A developer is adding a new checkout flow to an online store whose backend runs on AWS Lambda. The code for the flow is already deployed behind a flag that is turned off, and the function reads the flag on each request. The flag must be turned on for a growing share of users over 30 minutes, without deploying new code. If the store's error-rate alarm in Amazon CloudWatch enters the ALARM state during the rollout, the flag must be turned off again automatically. Which solution will meet these requirements with the LEAST operational overhead?

- **A.** Create an AWS AppConfig feature flag and deploy it with the AppConfig.Linear20PercentEvery6Minutes strategy. Add the error-rate alarm as a monitor on the AppConfig environment.
- **B.** Create an AWS AppConfig feature flag and deploy it with the AppConfig.AllAtOnce strategy. Add an alarm action that notifies the on-call developers through an Amazon SNS topic.
- **C.** Store the flag in AWS Systems Manager Parameter Store. Add an Amazon EventBridge rule for the alarm that invokes a Lambda function to reset the parameter when the alarm fires.
- **D.** Add the flag as a Lambda environment variable. Publish a new version with the flag turned on and shift traffic to it in steps over 30 minutes with a weighted alias.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

AppConfig deploys the flag to 20% more targets every 6 minutes and watches the alarms set on the environment. If an alarm fires, AppConfig rolls the configuration back automatically, and the function reads the flag without a code deployment.
- B: AllAtOnce turns the flag on for every user immediately instead of over 30 minutes. A notification also leaves the rollback to the team.
- C: Parameter Store has no gradual rollout, so every user gets the flag at once. The rollback also depends on custom code that the developer must maintain.
- D: Publishing a version is a deployment of the function, and shifting alias weights by hand needs a script or manual steps. Nothing reverts the change automatically when the alarm fires.
</details>

## Question #121

A company runs the same AWS Lambda function code in separate development and production stacks in one AWS account. Each function reads about 15 configuration values at startup, including third-party API keys. The values must be managed per environment outside the code. The development function must not be able to read any production values. Which solution will meet these requirements MOST securely?

- **A.** Store the values for both environments in one AWS Secrets Manager secret as a JSON document. Give both execution roles read access to the secret, and have each function read only its own keys.
- **B.** Store the values as Lambda environment variables in each stack, encrypted at rest with the default AWS managed key. Restrict who can update each function's configuration with IAM policies.
- **C.** Store the values in Parameter Store under /orders/dev/ and /orders/prod/. Give both execution roles read access to the parent /orders path, and pass each function its environment name in a variable.
- **D.** Store the values in Parameter Store under /orders/dev/ and /orders/prod/, with the API keys as SecureString parameters. Allow each execution role to read only its own environment's path.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

A path per environment lets each execution role be scoped to its own hierarchy, so the development role cannot read production parameters. SecureString encrypts the API keys with AWS KMS.
- A: Each function's role can read the whole secret, so the development function can read production API keys. Selecting keys in code is not an access control.
- B: Restricting updates does not stop anyone who can view the function configuration from seeing the decrypted values, including the API keys. Parameter Store with KMS encryption and path-scoped read access protects the keys better.
- C: Read access to the parent /orders path lets the development function read production values too. The function only chooses not to, which does not meet the requirement.
</details>

## Question #122

A developer manages an AWS Lambda function with a prod alias that points to version 7. The developer changes the API_URL environment variable in the Lambda console to a new endpoint and saves it. Hours later, requests through the prod alias still call the old endpoint. What is the MOST likely cause of this issue?

- **A.** The prod alias has its own environment variable overrides. Values set on an alias take precedence over the values that are set on the function.
- **B.** Lambda caches environment variables in warm execution environments. The new value is loaded only after the function's reserved concurrency is set to zero and then restored to its previous value.
- **C.** Environment variables are fixed when a function is created. The developer must delete the function and create it again with the new value for the variable.
- **D.** The edit changed only $LATEST. Published versions are immutable, so version 7 keeps its old environment variables until a new version is published and the alias is updated.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

When a version is published, Lambda takes an immutable snapshot of the code and most configuration, including environment variables. The alias still points to version 7, which has the old value.
- A: Aliases do not have environment variables. An alias only points to one version, or splits traffic between two versions.
- B: Execution environments use the configuration of the version they run. Version 7 never received the new value, so recycling environments would not help.
- C: Environment variables on $LATEST can be changed at any time. The change did apply, but only to the unpublished version.
</details>

## Question #123

A developer has an Amazon API Gateway REST API with dev and prod stages. An AWS Lambda function named orders has dev and prod aliases. Each stage must invoke the alias with the same name through one shared integration. Which combination of steps should the developer take to meet these requirements? (Select TWO.)

- **A.** Set an alias environment variable on each alias, and forward requests to that alias.
- **B.** Add lambda:InvokeFunction on each alias ARN to the function's execution role.
- **C.** Add a stage variable named alias, and set the integration to orders:${stageVariables.alias}.
- **D.** Allow apigateway.amazonaws.com to invoke each alias in the alias's resource-based policy.
- **E.** Add a canary to the prod stage that sends all traffic to the prod alias.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C, D

- A: Aliases do not have their own environment variables, and forwarding calls between aliases adds an extra invocation. The stage should choose the alias directly.
- B: The execution role controls what the function can do, not who can invoke it. API Gateway needs permission in the function's resource-based policy.
- C (correct): API Gateway replaces ${stageVariables.alias} at run time, so the dev stage calls orders:dev and the prod stage calls orders:prod through one integration.
- D (correct): When the function name comes from a stage variable, API Gateway cannot add the invoke permission for you. Each alias needs a resource-based policy statement for API Gateway, or calls fail with a 500 error.
- E: A canary splits traffic between deployments of the same stage. It does not map stages to Lambda aliases, and the dev stage would still need its own setting.
</details>

## Question #124

A company has two Amazon API Gateway REST APIs, one for orders and one for users. Mobile clients must reach them at https://api.example.com/orders and https://api.example.com/users. Each path must route to the prod stage of its own API. Which solution will meet these requirements?

- **A.** Create a custom domain name api.example.com and map its empty base path to both APIs.
- **B.** Create a custom domain name api.example.com with API mappings for the orders and users paths.
- **C.** Create custom domain names orders.example.com and users.example.com, one for each API.
- **D.** Create an Amazon Route 53 alias record for api.example.com that targets both default API endpoints.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

API mappings connect API stages to a custom domain name by path, so /orders and /users reach the right API. Routing rules on the same custom domain name can also route requests by path.
- A: One base path can map to only one API stage. Mapping the empty path twice is not possible, and it would not separate requests by path.
- C: Separate host names work technically, but clients must use api.example.com with the /orders and /users paths. This would change the URLs that the mobile clients call.
- D: DNS resolves only the host name and never sees the URL path, so one record cannot send /orders and /users to different APIs. Alias records for API Gateway also target custom domain names, not default endpoints.
</details>

## Question #125

A developer is building an internal inventory API with Amazon API Gateway. Only applications in the company's VPC may call it, and it must not be reachable from the internet. The callers are Amazon ECS tasks in private subnets with no internet route. The API needs REST API features such as request validation. Which solution will meet these requirements?

- **A.** Create a Regional REST API with a public endpoint. Attach an AWS WAF web ACL with an IP set rule to allow only the VPC CIDR range, and block all other source addresses.
- **B.** Create an edge-optimized REST API. Add a resource policy that denies every request unless the aws:SourceVpc condition key matches the ID of the company's VPC.
- **C.** Create an HTTP API with a VPC link to an internal Network Load Balancer in the VPC. Turn off the API's default endpoint and route the tasks through the VPC link.
- **D.** Create a private REST API. Create an interface VPC endpoint for execute-api in the VPC, and add a resource policy to allow only requests that arrive through that endpoint.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

A private API can be reached only from a VPC through an interface VPC endpoint. The resource policy limits access to that endpoint, and REST API features stay available.
- A: A Regional API has a public endpoint, so it stays reachable from the internet. Tasks with no internet route also could not reach it, and traffic from a NAT would not carry the VPC CIDR as its source.
- B: An edge-optimized API is served through public CloudFront edge locations. The tasks cannot reach it without internet access, and aws:SourceVpc applies only to requests through a VPC endpoint.
- C: A VPC link connects an API to private backends, not private callers to the API. HTTP APIs do not offer a private endpoint type, so the API would still be public.
</details>

## Question #126

A developer maintains an AWS CDK application written in TypeScript that defines several AWS Lambda functions. A recent refactoring removed the reserved concurrency setting from the payment function, and nobody noticed until the function overloaded a downstream database in production. The developer wants a unit test that runs in the CI build without deploying anything or calling AWS. The test must fail if the synthesized template no longer sets ReservedConcurrentExecutions to 50 for the function. What should the developer do to meet these requirements?

- **A.** Add cdk diff to the CI build. Fail the build when the command reports any change to the function resource compared with the deployed stack.
- **B.** Write a Jest test with the CDK assertions module that builds the stack with Template.fromStack(). Call hasResourceProperties() with the expected value.
- **C.** Deploy the stack to a test account during the CI build. Call GetFunctionConcurrency for the function and compare the returned value with 50.
- **D.** Run cdk synth in the CI build and check the synthesized template with cfn-lint. Fail the build if the linter reports any warning or error.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Fine-grained assertions synthesize the stack in memory and check that a resource has the expected properties. The test runs in the build with no deployment and fails when the setting disappears.
- A: The diff compares the app with a deployed stack, so the build must call AWS, and it flags every change instead of testing one property. It is a review tool, not a unit test.
- C: This checks the real function, but it deploys resources during the build. The developer wants a test that runs without deploying anything.
- D: The linter checks that the template is valid CloudFormation. A function without reserved concurrency is still a valid template, so no warning appears.
</details>

## Question #127

A front-end developer needs to call a team's serverless API from a laptop browser while the AWS Lambda code keeps changing. The API is defined in an AWS SAM template. Nothing may be deployed to AWS. What should the developer do to meet these requirements?

- **A.** Run sam local start-api to serve the routes on a local HTTP endpoint.
- **B.** Run sam remote invoke against the functions in a development account.
- **C.** Run sam local invoke with a saved event file for each route.
- **D.** Run sam sync --watch to push each change to a development stack.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

The command runs the functions in local Docker containers behind a local HTTP server, so the browser can call the routes. Code changes are picked up without restarting, and nothing is deployed.
- B: Remote invoke calls functions that are already deployed in the AWS Cloud. The team must not deploy anything for this testing.
- C: This runs one function once with one event and then exits. It does not give the browser an HTTP endpoint to call.
- D: SAM sync deploys changes to a stack in AWS. That breaks the requirement to keep the testing local.
</details>

## Question #128

A mobile team and a backend team are building a feature at the same time. The mobile team needs a GET /profile method in an Amazon API Gateway REST API that returns a fixed JSON body with status code 200. The backend service will not be ready for two weeks. Which solution will meet these requirements with the LEAST operational overhead?

- **A.** Run a small container on AWS Fargate that returns the JSON body. Connect it to the API Gateway method with an HTTP proxy integration through a load balancer in front of the task.
- **B.** Create an AWS Lambda function that returns the fixed JSON body. Connect the function to the API Gateway method with a Lambda proxy integration, and grant API Gateway permission to invoke it.
- **C.** Store the JSON body as an object in an Amazon S3 bucket. Add an API Gateway AWS service integration that reads the object with an IAM role that has s3:GetObject permission.
- **D.** Set the method's integration type to Mock in API Gateway. Return the fixed JSON body from the mapping template of the 200 integration response, and add a matching method response.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

A mock integration returns a response from API Gateway itself, without any backend. The team only configures the method, and later swaps in the real integration.
- A: A running container adds compute cost and infrastructure to manage for a fixed response. API Gateway can return the response directly.
- B: A function works, but it adds code, a deployment, and permissions to maintain for a temporary stub. A mock integration needs none of them.
- C: This works, but it needs a bucket, an object, an IAM role, and a service integration. That is more to set up than a mock integration.
</details>

## Question #129

A developer uses a mock integration in an Amazon API Gateway REST API to stand in for a payment provider that is not available yet. Testers need the POST /payments method to return a 200 response for most requests and a 500 response when they add the query string scenario=fail. The testers must switch between the two responses without changing stages, and no backend code may be deployed. What should the developer do to meet these requirements?

- **A.** In the integration request mapping template, set statusCode to 500 when $input.params('scenario') is fail, and 200 otherwise. Add matching integration and method responses.
- **B.** Add a gateway response for the DEFAULT_5XX type. Configure it to be returned whenever the request's query string contains scenario=fail.
- **C.** Create ok and fail stages with a stage variable that sets the status code. Have the testers call the stage that returns the response they need.
- **D.** Add a request validator to the method that rejects requests whose query string contains scenario=fail. API Gateway then returns the 500 response.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

The mapping template can use request data to decide which mock response to return. With 200 and 500 integration responses mapped to method responses, testers choose the outcome per request.
- B: Gateway responses customize errors that API Gateway itself raises. They cannot be selected by a query string value from the client.
- C: The testers would switch stages to change the response, which the requirement rules out. A stage variable also cannot pick a status code per request.
- D: A failed validation returns a 400 Bad Request error, not 500. Validators check whether requests are well formed; they do not choose mock responses.
</details>

## Question #130

Four developers test the same AWS Lambda function from the Lambda console with a set of sample payloads. Each developer currently recreates the payloads by hand. The team wants every developer in the AWS account to use and edit the same saved test events in the console. What should the team do to meet these requirements?

- **A.** Save the payloads as shareable test events with EventBridge schema registry permissions.
- **B.** Save the payloads in an Amazon S3 bucket and point the console test settings at that bucket.
- **C.** Save the payloads in an Amazon EventBridge archive and replay them from the console.
- **D.** Save the payloads as private test events on the function.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Shareable test events are available to other users in the same account, who can use and edit them. Lambda stores them in an EventBridge schema registry, so users need those schema permissions.
- B: The Lambda console does not load test events from Amazon S3. The developers would still copy payloads into the console by hand.
- C: An archive replays events to an event bus and its rules, not to the console's test feature. It also does not let developers edit saved test events.
- D: Private test events are visible only to the developer who created them. Each developer would still keep a separate copy.
</details>

## Question #131

A developer is building an AWS Lambda handler for Amazon S3 object-created notifications. The developer wants to test the handler locally with an event that matches a real S3 notification for a specific bucket and key. What should the developer do to meet these requirements?

- **A.** Run sam logs and copy a recent S3 event from the function's log group.
- **B.** Run sam local start-lambda, then upload an object to the bucket to send a notification to the laptop.
- **C.** Run sam validate with the bucket and key to write a sample S3 event file.
- **D.** Run sam local generate-event s3 put with the bucket and key, then sam local invoke --event.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

The command generates a sample payload in the same structure that S3 sends, with the bucket and key the developer chooses. The file can be edited and passed to a local invocation.
- A: Lambda does not write the incoming event to its logs unless the code logs it, and the function has not been deployed. There may be no event to copy.
- B: Amazon S3 sends notifications only to AWS destinations such as Lambda, SQS, SNS, and EventBridge. It cannot deliver an event to an endpoint on a laptop.
- C: This command checks that the template is valid. It does not generate events.
</details>

## Question #132

A team runs an order service on AWS Lambda behind Amazon API Gateway stages named test and prod. Today the team copies the code into a second function for production and edits the environment-specific settings by hand. Twice this quarter, the production function ended up with code that had never been tested. The team wants the exact code that passed testing to reach production without being rebuilt or copied. The team must also be able to roll back a bad release in seconds. Which solution will meet these requirements in the MOST operationally efficient way?

- **A.** Publish a Lambda version for each release. Point test and prod aliases at versions, and have each stage invoke its own alias. Promote or roll back by updating the prod alias.
- **B.** Publish a Lambda version for each release and set the prod stage integration to that version's ARN. Change the integration and redeploy the stage for every release and rollback.
- **C.** Have both stages invoke $LATEST of one function. Pass the stage name in a request header, and have the function load the matching settings from Parameter Store at startup.
- **D.** Keep separate functions for test and production. Add an AWS CodeBuild job that copies the code package from the test function to the production function after a manual approval step.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

A version is an immutable snapshot of the tested code, and an alias is a pointer to a version that can be updated. Promotion and rollback are a single alias update, with no rebuild. API Gateway stage variables can pass nonsensitive settings that differ between stages.
- B: This pins production to a tested version, but each release needs an integration change, a stage deployment, and a new invoke permission. An alias avoids those steps.
- C: Every code change to $LATEST reaches production immediately, so untested code goes live. Nothing separates the tested release from the production release.
- D: Copying packages between two functions keeps the duplicate function and its hand-edited settings. Rolling back means another copy job.
</details>

## Question #133

A team hosts a React web app on AWS Amplify Hosting, connected to a GitHub repository. Developers create a feature/<ticket> branch for each change. Each new feature branch must be deployed to its own URL as soon as it is pushed, before any pull request exists, with no setup for each branch. Which solution will meet these requirements with the LEAST operational overhead?

- **A.** Create a new Amplify app for each branch with a script that developers run.
- **B.** Create an AWS CodePipeline pipeline for each new branch that deploys the build to Amplify.
- **C.** Turn on branch autodetection in the Amplify app with the pattern feature/*.
- **D.** Turn on web previews for pull requests in the Amplify app settings.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Pattern-based branch deployments connect and deploy every branch that matches the pattern, each with its own URL. Nothing is set up by hand for new branches.
- A: A script per branch is a manual step for every developer and creates many separate apps to manage. Amplify can connect matching branches automatically.
- B: A pipeline per branch must be created for every new branch and maintained. Amplify already deploys connected branches on each push.
- D: Web previews deploy pull requests to unique URLs. Each branch needs a deployment as soon as it is pushed, before a pull request exists.
</details>

## Question #134

A pipeline builds one container image for each commit and pushes it to an Amazon ECR repository with the commit SHA as its tag. Amazon ECS services in the staging environment run that tag. After a release passes testing in staging, the same image must also get a release tag that the production task definition references. The pipeline step runs in an AWS CodeBuild project with limited network bandwidth, so it must not rebuild the image or download the image layers. Tag immutability is turned off for the repository. Which solution will meet these requirements?

- **A.** Run docker pull for the commit SHA tag, docker tag with the release tag, and docker push to send the image back to the ECR repository.
- **B.** Add an ECR replication rule that copies the image to a production repository. Configure the rule to add the release tag to each copy.
- **C.** Run docker build again from the same commit with the release tag. Push the new image to the ECR repository after the build finishes.
- **D.** Call aws ecr batch-get-image to read the image manifest for the commit SHA tag. Call aws ecr put-image with that manifest and the release tag.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

ECR can add a tag to an existing image by putting the same manifest with a new tag. No image is pulled, pushed, or rebuilt, so the tested image gets its release tag.
- A: Pulling the image downloads all of its layers to the build host. The step must not download the layers.
- B: Replication copies images to other Regions or accounts with their existing tags. It cannot add a new tag, and production would use a different repository.
- C: Rebuilding creates a new image that may differ from the tested one and uses the bandwidth the step must save. The tested image must be promoted as is.
</details>

## Question #135

A team uses Kiro to implement features in a TypeScript service. Each time the agent creates a new handler file under src/handlers/, Kiro must also write a unit test file for it. The automation must live in the repository for every team member, without anyone asking for tests in chat. What should the team do to meet these requirements?

- **A.** Add a steering file in ~/.kiro/steering/ with inclusion: always. Tell Kiro in the file to write unit tests for every new handler file that it creates.
- **B.** Add a Git pre-commit hook that runs kiro-cli chat --no-interactive on the staged handler files. Have the prompt ask Kiro to write any missing unit tests.
- **C.** Add a hook file in .kiro/hooks/ with the PostFileCreate trigger and a matcher for src/handlers/. Use an agent action whose prompt asks Kiro to write tests for the file.
- **D.** Add a hook file in .kiro/hooks/ with the PreToolUse trigger. Use a command action that exits with code 2 when a handler file has no matching test file.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Hook files in .kiro/hooks/ are committed with the project. The PostFileCreate trigger fires when the agent creates a matching file, and the agent action injects the prompt to write the tests.
- A: Files in ~/.kiro/steering/ are global to one developer's machine, so the guidance is not shared through the repository. Steering also guides the agent; it does not fire on a file event.
- B: Git hooks in .git/hooks are not versioned with the repository, and the script runs only at commit time with its own credentials. A Kiro hook reacts to the agent's file creation directly.
- D: Exit code 2 blocks the tool call, so the agent would be stopped from creating the handler instead of getting a test. The hook enforces a rule but writes nothing.
</details>

## Question #136

A developer uses a Kiro feature spec to build a discount calculation module for an online store, and the 14 requirements in requirements.md use EARS notation. The example-based unit tests that Kiro wrote all passed, but production still hit edge cases such as empty carts and discounts at exact boundary values. The developer wants tests that come from the spec's requirements, try many generated inputs, and trace each failure back to a requirement. Which solution will meet these requirements?

- **A.** Run kiro-cli chat --no-interactive in the CI build to report line coverage for the module, and fail the build below 90 percent.
- **B.** Add a PostFileSave hook with a command action that reruns the existing unit test suite each time the agent edits the module.
- **C.** Add a steering file that lists the known edge cases. Ask Kiro to write one example-based unit test for each case in the file.
- **D.** Have Kiro extract correctness properties from the requirements in the design phase. Run the property-based tests that it adds to the tasks.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Kiro turns EARS requirements into properties and generates many random inputs to try to break them, shrinking any failure to a small example. Each property links back to its requirement and task.
- A: Line coverage shows which lines ran, not whether the behavior holds for unusual inputs. High coverage can still miss boundary values.
- B: Rerunning the same tests more often adds no new coverage. The edge cases that the current tests miss would still pass unnoticed.
- C: Each new test still checks one example that someone thought of. Edge cases that nobody listed stay untested, and the tests are not derived from the requirements.
</details>

## Question #137

A developer is packaging a Python AWS Lambda function that converts documents to PDF. Its dependencies, including a rendering engine and font files, total 1.8 GB uncompressed. The function must be deployed with all of these dependencies. Which deployment package type should the developer use?

- **A.** A Lambda container image that is stored in Amazon ECR
- **B.** A .zip file archive for the code, with dependencies in layers
- **C.** A .zip file archive uploaded directly with the Lambda API
- **D.** A .zip file archive uploaded through an Amazon S3 bucket

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

A container image can be up to 10 GB uncompressed, including all layers, so 1.8 GB of dependencies fits. The image is built with a Dockerfile and pushed to Amazon ECR.
- B: The 250 MB unzipped quota includes the function code and all of its layers. Splitting the dependencies across layers does not raise it.
- C: A direct upload is limited to a 50 MB .zip file, and the unzipped contents cannot exceed 250 MB. Both limits are too small.
- D: Uploading through Amazon S3 lifts the 50 MB upload limit, but a .zip deployment still cannot exceed 250 MB unzipped. The dependencies are far larger.
</details>

## Question #138

A team deploys 12 Node.js AWS Lambda functions from one repository with AWS SAM. Each function's .zip package contains the same 45 MB of third-party dependencies, which change about once a month. The function code changes several times a day. Every deployment builds and uploads all 12 large packages, and the pipeline now takes 25 minutes. The team wants faster deployments and one place to update the shared dependencies, without changing how the functions are invoked. Which solution will meet these requirements in the MOST operationally efficient way?

- **A.** Upload each Lambda function's full .zip package to Amazon S3 before the deployment. Reference the S3 object in each function's CodeUri property in the SAM template.
- **B.** Have each Lambda function install its dependencies from a private npm registry during its init phase. Keep only the function code in each .zip package for smaller uploads.
- **C.** Move the shared dependencies into a Lambda layer that the SAM template defines and each function references. Package only the function code in each function's .zip file.
- **D.** Copy the shared dependencies to an Amazon EFS file system. Attach every Lambda function to a VPC, mount the file system, and load the dependencies from the mount path.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

A layer holds the dependencies once and is shared by all 12 functions, so routine deployments upload only small code packages. Updating the dependencies means publishing one new layer version.
- A: AWS SAM already uploads packages through Amazon S3. The packages keep the same size, so deployments are no faster.
- B: Installing packages during init adds network calls and seconds to every cold start, and a registry outage would break the functions. It moves the problem from deployment time to run time.
- D: EFS can share files, but every function would need VPC configuration and the team would manage a file system and its access points. A layer gives the same sharing with less to run.
</details>

## Question #139

A developer deploys new revisions of an Amazon ECS service that runs 6 tasks on AWS Fargate behind an Application Load Balancer. The service uses the rolling update deployment type. During the last release, the service dropped to 3 healthy tasks, and a revision with a startup bug kept launching failing tasks until someone stopped the deployment by hand. The service must keep at least 6 healthy tasks during deployments. A revision whose tasks cannot start must be replaced by the last working revision automatically. Which combination of steps should the developer take to meet these requirements? (Select TWO.)

- **A.** Notify the team through Amazon SNS on ECS SERVICE_DEPLOYMENT_FAILED events.
- **B.** Set minimumHealthyPercent to 100 and maximumPercent to 200 on the ECS service.
- **C.** Set minimumHealthyPercent to 50 and maximumPercent to 100 on the ECS service.
- **D.** Raise the ECS service's health check grace period to allow slow starts.
- **E.** Turn on the ECS deployment circuit breaker with the rollback option.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B, E

- A: A notification tells people about the failure, but someone still has to act. The requirement is an automatic return to the last working revision.
- B (correct): With a minimum of 100 percent, ECS keeps all 6 tasks running, and a maximum of 200 percent lets it start the new tasks first. Old tasks stop only after replacements are healthy.
- C: A minimum of 50 percent lets the scheduler stop 3 of the 6 tasks before new ones start, which is what happened in the last release.
- D: A longer grace period gives slow tasks more time before health checks count. It does not stop a bad revision or roll it back.
- E (correct): The circuit breaker detects tasks that fail to reach a steady state and marks the deployment as failed. With rollback selected, ECS returns the service to the last deployment in the COMPLETED state.
</details>

## Question #140

A developer is moving an Amazon ECS service from the EC2 launch type to AWS Fargate. The current task definition uses the bridge network mode with dynamic host port mappings, and it sets CPU and memory only on each container. Which change must the developer make to the task definition?

- **A.** Keep the bridge network mode, and set each hostPort to the container port.
- **B.** Use the awsvpc network mode, and set task-level CPU and memory.
- **C.** Use the host network mode, and add an EC2 instance profile for image pulls.
- **D.** Keep container-level CPU and memory, and add FARGATE to requiresCompatibilities.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Fargate tasks always use the awsvpc network mode, so each task gets its own network interface. Fargate also requires task-level CPU and memory from the supported combinations.
- A: Fargate does not support the bridge network mode. Changing the host ports does not make the task definition valid for Fargate.
- C: Fargate does not support the host network mode, and there are no instances, so an instance profile does not apply. Image pulls use the task execution role.
- D: Declaring Fargate compatibility is needed, but it is not enough. Without task-level CPU and memory and the awsvpc mode, the task definition is rejected for Fargate.
</details>

## Question #141

A developer deploys an application to Amazon EKS with a Deployment of 6 replicas behind a Kubernetes Service. Each new pod needs about 40 seconds to load a cache before it can serve requests. During image updates, at least 6 pods must serve traffic at all times. The cluster has room for only 2 extra pods. Which change to the Deployment manifest will meet these requirements?

- **A.** Use the RollingUpdate strategy with maxUnavailable: 0 and maxSurge: 2. Add a readiness probe on the cache endpoint.
- **B.** Set the strategy type to Recreate. Add a liveness probe that checks the cache endpoint of the container.
- **C.** Use the RollingUpdate strategy with maxUnavailable: 0 and maxSurge: 2. Add a liveness probe on the cache endpoint.
- **D.** Use the RollingUpdate strategy with maxUnavailable: 2 and maxSurge: 0. Add a readiness probe on the cache endpoint.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

With no unavailable pods and a surge of 2, Kubernetes adds up to 2 new pods before removing old ones. The readiness probe keeps a new pod out of the Service until its cache is loaded.
- B: The Recreate strategy stops all old pods before it starts new ones, so the application has no serving pods during the update.
- C: The surge settings are right, but a liveness probe only restarts unhealthy containers. Without a readiness probe, new pods receive traffic before the cache is loaded.
- D: Allowing 2 unavailable pods with no surge removes 2 old pods before replacements exist, which drops below 6 serving pods.
</details>

## Question #142

A platform team manages an AWS CloudFormation stack that creates a VPC and its private subnets for the company. Several application teams deploy their own stacks in the same account and Region, and those stacks must use the subnet IDs. Last month, the platform team replaced a subnet that an application still used, which caused an outage. The platform team must not be able to delete the subnets or change their IDs while any application stack still uses them. Each stack must keep its own lifecycle. Which solution will meet these requirements?

- **A.** Nest each application stack inside the network stack and pass the subnet IDs to them as parameters.
- **B.** Write the subnet IDs to Parameter Store and read them with dynamic references.
- **C.** Export the subnet IDs as stack outputs and use Fn::ImportValue in each application stack.
- **D.** Save the subnet IDs in a parameters file and pass them with --parameter-overrides.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Exported outputs can be imported by any stack in the same account and Region. While a stack imports an export, CloudFormation does not allow the exporting stack to change or delete it.
- A: Nested stacks are created, updated, and deleted with their parent, so the application stacks would lose their own lifecycle.
- B: Dynamic references read the values, but nothing links the stacks. The platform team could still delete or replace the subnets.
- D: Copied values can go stale, and CloudFormation does not know that the application stacks depend on the subnets. Nothing blocks a deletion.
</details>

## Question #143

A developer must update a production AWS CloudFormation stack that includes an Amazon RDS DB instance. Before the template change is applied, the developer must find out whether CloudFormation will replace the DB instance. What should the developer do to meet these requirements?

- **A.** Create a CloudFormation change set and review the DB instance's replacement value.
- **B.** Apply a stack policy that denies Update:Replace on the DB instance.
- **C.** Run cfn-lint on the new template and review its DB instance warnings.
- **D.** Run CloudFormation drift detection on the stack and review the DB instance's drift status.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

A change set previews the update before it runs. For each resource it shows the action and whether the change needs replacement, and nothing changes until the set is executed.
- B: A stack policy can block a replacement, but it does not show in advance whether one will happen. The update would simply fail if a replacement were needed.
- C: The linter checks the template for errors and best practices. It does not compare the template with the running stack to predict replacements.
- D: Drift detection compares the live resources with the current template. It says nothing about what a new template will do.
</details>

## Question #144

A developer uses an AWS SAM template to create a test environment that includes an Amazon DynamoDB table with seeded test data. At the end of each test cycle, the team deletes the whole stack. The table and its data must remain after the stack is deleted, so the next cycle can reuse them. What should the developer do to meet these requirements?

- **A.** Turn on termination protection for the stack to prevent data loss.
- **B.** Add DeletionPolicy: Retain to the table resource in the template.
- **C.** Apply a stack policy that denies all update actions on the table.
- **D.** Add DeletionPolicy: Snapshot to the table resource in the template.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

With Retain, CloudFormation deletes the stack but leaves the table and its data in place. The next cycle can import the existing table into its stack or refer to it by name.
- A: Termination protection stops the stack from being deleted at all. The team needs to delete the stack and keep only the table.
- C: A stack policy protects resources during stack updates. It has no effect when the whole stack is deleted.
- D: The Snapshot policy is supported only for resources such as EBS volumes and RDS databases. DynamoDB tables are not on the list.
</details>

## Question #145

A developer uses AWS CodeDeploy for in-place deployments of a web application to Amazon EC2 instances. After CodeDeploy copies the new files to /var/www/app, a script must change file permissions and render configuration files from templates. The script must finish before the application server starts. In which AppSpec lifecycle event hook should the developer run the script?

- **A.** In the AfterInstall hook of the AppSpec file
- **B.** In the ValidateService hook of the AppSpec file
- **C.** In the ApplicationStop hook of the AppSpec file
- **D.** In the BeforeInstall hook of the AppSpec file

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

AfterInstall runs after the files are copied and before ApplicationStart. It is meant for tasks such as configuring the application and changing file permissions.
- B: ValidateService runs last, after the application has started. It is for checking that the deployment worked.
- C: ApplicationStop runs at the start of the deployment to stop the old version, before any new files arrive.
- D: BeforeInstall runs before the new files are copied, so the files the script must change are not there yet.
</details>

## Question #146

A developer deploys an AWS Lambda function through AWS CodeDeploy. For each release, 10 percent of traffic must move to the new version first, and the remaining traffic must move 10 minutes later if no problems appear. Before any traffic shifts, integration tests must run against the new version, and a failed test must stop the deployment. Which combination of steps will meet these requirements? (Select TWO.)

- **A.** Add a BeforeAllowTraffic hook function that runs the tests and reports the result with PutLifecycleEventHookExecutionStatus.
- **B.** Add an AfterInstall hook to the AppSpec file that runs the test script against the new function version.
- **C.** Add an AfterAllowTraffic hook function that runs the tests and reports the result with PutLifecycleEventHookExecutionStatus.
- **D.** Use the CodeDeployDefault.LambdaLinear10PercentEvery10Minutes deployment configuration for the deployment group.
- **E.** Use the CodeDeployDefault.LambdaCanary10Percent10Minutes deployment configuration for the deployment group.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, E

- A (correct): CodeDeploy calls the BeforeAllowTraffic function before any traffic moves to the new version. If the function reports Failed, the deployment stops and rolls back.
- B: Lambda deployments support only the BeforeAllowTraffic and AfterAllowTraffic hooks. AfterInstall is a hook for EC2 and ECS deployments.
- C: AfterAllowTraffic runs after traffic has already shifted. The tests must run before any users reach the new version.
- D: A linear configuration shifts 10 percent every 10 minutes, so the full shift takes about 90 minutes instead of one step after 10 minutes.
- E (correct): This configuration shifts 10 percent of traffic in the first increment and the remaining 90 percent 10 minutes later. It matches the release pattern exactly.
</details>

## Question #147

A company uses AWS CodeDeploy for in-place deployments to 10 Amazon EC2 instances. At least 8 instances must stay in service at all times during a deployment. Each deployment must finish as quickly as possible within that limit. Which solution will meet these requirements?

- **A.** Create a custom CodeDeploy deployment configuration with minimum healthy hosts of 8.
- **B.** Use the predefined CodeDeployDefault.AllAtOnce configuration to provide the fastest rollout.
- **C.** Use the predefined CodeDeployDefault.HalfAtATime deployment configuration.
- **D.** Use the predefined CodeDeployDefault.OneAtATime deployment configuration.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

A custom configuration with a minimum of 8 healthy hosts (HOST_COUNT) lets CodeDeploy update 2 instances at a time. That is the fastest pace that keeps 8 in service.
- B: All at once tries to deploy to every instance at the same time, so all 10 can be out of service together.
- C: Half at a time can take 5 instances out of service at once, which leaves fewer than 8 in service.
- D: One instance at a time keeps 9 instances in service, but it deploys to the 10 instances in 10 separate steps. It is slower than the limit allows.
</details>

## Question #148

An AWS CodePipeline pipeline deploys an application to a staging environment and then to production. A release manager must review the staging results and explicitly allow each release before production. The release manager wants an email when a release is waiting. What should the developer do to meet these requirements?

- **A.** Split the work into a staging pipeline and a separate production CodePipeline pipeline. Have the release manager start the production pipeline from the console after the review.
- **B.** Disable the CodePipeline transition into the production stage after each release reaches staging. Have the release manager enable the transition again after the review.
- **C.** Add a CodePipeline Lambda invoke action that emails the release manager a link. Have the function wait for the manager's reply before it reports success to the pipeline.
- **D.** Add a CodePipeline manual approval action before the production deploy action. Configure the action to publish to an Amazon SNS topic that emails the release manager.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

The approval action stops the execution until someone with permission approves or rejects it. It can publish a notification to an SNS topic, which emails the release manager.
- A: Starting a separate pipeline loses the link to the artifact that passed staging, and it sends no notification. The release manager could deploy a different revision by mistake.
- B: A disabled transition does hold releases, but nothing tells the release manager that a release is waiting. The approval action adds the notification and a record of the decision.
- C: The developer would write and maintain the email, reply handling, and status reporting, and a Lambda invoke action fails after 24 hours. An approval action is built for this.
</details>

## Question #149

A company keeps three microservices in one GitHub repository, in the folders services/cart, services/search, and services/payments. Each service has its own AWS CodePipeline V2 pipeline with a source action that uses an AWS CodeConnections connection to the repository. Today every push to the main branch starts all three pipelines, even when only one service changed. Each pipeline must start only when files in its own service folder change on main. Which solution will meet these requirements?

- **A.** Add a push trigger to each CodePipeline pipeline with a filter on the main branch and a file path include pattern for its folder, such as services/payments/**.
- **B.** Add a push trigger to each CodePipeline pipeline with a Git tags filter that matches the service name, such as payments-*, for every release.
- **C.** Create a long-lived branch for each service. Change each CodePipeline source action to track that service's branch instead of the main branch.
- **D.** Add a first stage to each CodePipeline pipeline with an AWS CodeBuild action that runs git diff and stops the execution when the service's folder has not changed.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Trigger filters on V2 pipelines can combine branches and file paths with glob patterns. A pipeline starts only when a push to main changes a file in its own folder.
- B: A tag filter starts a pipeline when a matching tag is pushed, not when files in a folder change. Pushes to main would no longer start the pipelines.
- C: Changes merged to main would no longer start any pipeline, and the team would have to keep extra branches in sync. The pipelines must react to changes on main.
- D: Every push would still start all three pipelines, which then stop themselves. The requirement is that a pipeline does not start at all when its folder is unchanged.
</details>

## Question #150

A company runs a web application in an AWS Elastic Beanstalk environment with 8 instances. Deployments use the Rolling policy, which reduces capacity during each release and has caused slow responses during busy hours. The environment must keep full capacity during deployments. A short period with both application versions serving traffic is acceptable. Which deployment policy will meet these requirements MOST cost-effectively?

- **A.** Immutable, which launches a full new set of instances in a temporary group
- **B.** Blue/green, with a cloned Elastic Beanstalk environment and a CNAME swap
- **C.** All at once, which updates every instance in the whole environment at the same time
- **D.** Rolling with additional batch, which launches one extra batch of instances first

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

This policy adds one batch of new instances first, so capacity never drops, and terminates the extra batch at the end. Mixed versions for a short time are acceptable here.
- A: Immutable keeps full capacity, but it doubles the instance count for the deployment. That costs more than adding one batch.
- B: A full second environment doubles the running instances and adds steps for the swap. It keeps capacity but at a higher cost.
- C: All instances are out of service for a short time during the deployment, so the environment loses capacity entirely.
</details>

## Question #151

A developer manages a serverless application with AWS SAM. Each new version of an AWS Lambda function must receive 10 percent of traffic for 5 minutes before it gets all traffic. If a CloudWatch alarm on the function's errors fires during the shift, traffic must return to the previous version automatically. Which solution will meet these requirements with the LEAST operational overhead?

- **A.** Write a deployment script that publishes a version and sets alias routing to 10 percent. Have the script check the alarm after 5 minutes before shifting all traffic.
- **B.** Add AutoPublishAlias to the function in the SAM template. Add a DeploymentPreference with the Canary10Percent5Minutes type, and list the error alarm in its Alarms property.
- **C.** Add AutoPublishAlias to the function in the SAM template. Configure a canary release with 10 percent of traffic on the API Gateway stage.
- **D.** Create a weighted alias that sends 10 percent of traffic to the new version. Add an alarm action that invokes a Lambda function to reset the alias weights.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

AWS SAM publishes a version, updates the alias, and creates a CodeDeploy deployment that shifts traffic in the canary pattern. CodeDeploy rolls back automatically if the listed alarm fires.
- A: A script can shift traffic, but the developer must write, run, and maintain it, including the rollback logic. SAM and CodeDeploy provide this without custom code.
- C: An API Gateway canary splits traffic between API deployments, not Lambda versions, and it does not roll back when an alarm fires.
- D: The custom rollback function and the manual weight changes add code and steps to maintain. A deployment preference handles both.
</details>

## Question #152

A developer changed several request mapping templates in an Amazon API Gateway REST API. The prod stage serves all customer traffic. The developer wants 5 percent of requests to prod to use the new deployment while the rest use the current one, and wants separate metrics and logs for the two. After testing, the change must reach all users without a new stage. What should the developer do to meet these requirements?

- **A.** Publish a new version of the backend AWS Lambda function. Use a weighted alias that sends 5 percent of invocations to the new version, then move the alias fully.
- **B.** Add a stage variable that points 5 percent of requests to the new mapping templates. Update the stage variable to send all requests there after the testing is done.
- **C.** Deploy the change to a new prod-v2 stage. Use Amazon Route 53 weighted records to send 5 percent of the traffic to the URL of the new stage, then retire the old stage.
- **D.** Deploy the change to the prod stage as a canary release with 5 percent of traffic. Compare the canary's metrics and logs, then promote the canary to the stage.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

A canary release sends a set share of traffic on the same stage to the new deployment, with its own logs and metrics. Promoting the canary makes the change the production release.
- A: The mapping templates live in API Gateway, not in the function, so a Lambda alias cannot test them. Every request would still use the new templates.
- B: A stage variable holds one value for all requests in a stage. It cannot send a percentage of requests to different settings.
- C: This creates a new stage, which the developer wants to avoid, and DNS weights cannot split traffic between stages of one API. Clients would also see different base URLs.
</details>

## Question #153

A company uses AWS CodeDeploy for blue/green deployments to Amazon EC2 instances. A CloudWatch alarm tracks the load balancer's HTTP 5xx count. If the alarm fires during a deployment, or if the deployment fails, CodeDeploy must restore the last working version automatically. What should the developer do to meet these requirements?

- **A.** Add a ValidateService hook script to the AppSpec file that reads the alarm state. Have the script exit with an error code when the alarm is in the ALARM state.
- **B.** Add the 5xx alarm to the CodeDeploy deployment group. Turn on automatic rollback both when a deployment fails and when the alarm thresholds are met.
- **C.** Turn on automatic rollback in the CodeDeploy deployment group when a deployment fails. Add an alarm action that notifies the team through an Amazon SNS topic.
- **D.** Add an Amazon EventBridge rule that matches the alarm's state change. Invoke an AWS Lambda function that calls StopDeployment for the deployment that is in progress.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

With alarms on the deployment group and both rollback options turned on, CodeDeploy stops the deployment and redeploys the last known good revision automatically.
- A: In a blue/green deployment, ValidateService runs on the replacement instances before they receive traffic, so the alarm does not reflect the new version yet. It also checks only once.
- C: This covers failed deployments, but an alarm only notifies people. The requirement is an automatic rollback when the alarm fires.
- D: Custom code that stops a deployment adds work to maintain, and stopping alone does not restore the last working version unless rollback is configured.
</details>

## Question #154

A developer updates an AWS CloudFormation stack for a serverless application. Updates often succeed even when the new code causes errors. CloudFormation must roll back automatically if an error alarm fires during the update or within 15 minutes after it. What should the developer do to meet these requirements?

- **A.** Add the alarm as a rollback trigger with a 15-minute monitoring time.
- **B.** Set the stack failure option to roll back all resources on failure.
- **C.** Add a CreationPolicy with a 15-minute timeout to each Lambda function.
- **D.** Turn on termination protection and send stack events to the alarm's topic.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

A rollback trigger makes CloudFormation watch the alarm during the operation and for the monitoring time afterward. If the alarm enters ALARM, CloudFormation rolls back the whole update.
- B: Rolling back on failure applies when a resource fails to update. Here the resources update successfully, so nothing triggers a rollback.
- C: A creation policy waits for success signals during resource creation, mainly for instances and Auto Scaling groups. It does not watch alarms after an update.
- D: Termination protection only blocks stack deletion, and stack event notifications only report progress. Neither rolls back the update.
</details>

## Question #155

A team marks each production release by pushing a Git tag such as v2.4.0 to its GitHub repository. An AWS CodePipeline V2 pipeline with an AWS CodeConnections source action deploys to production. The pipeline must start only when a tag that begins with v is pushed, not on branch commits. Which solution will meet these requirements?

- **A.** Set the source action's branch name to refs/tags/v*.
- **B.** Add a pull request trigger for pull requests into v* that close.
- **C.** Add a push trigger with a Git tags filter that includes v*.
- **D.** Add a push trigger with a branches filter that includes v*.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

V2 pipelines support push triggers filtered on Git tags with glob patterns. Only a pushed tag that matches v* starts the pipeline, and branch pushes are ignored.
- A: The source action's branch setting names a branch to watch for commits. Starting on pushed tags is done with a trigger filter on a V2 pipeline.
- B: Pull request triggers react to pull request events on branches. Release tags are pushed directly, so this would not start the pipeline.
- D: A branches filter matches branch names, not tags. Pushing a tag would not match, and a branch named like v1 would start the pipeline.
</details>

## Question #156

A team adds a post-deployment step to its AWS CodePipeline pipeline. An AWS CodeBuild action runs smoke tests against the staging environment. It then runs Kiro CLI in headless mode to read the test output and write a summary of the likely causes of any failures. Kiro authenticates with an API key. The agent must only be able to read and search files, and the API key must not be visible in the build project's configuration. What should the developer do to meet these requirements?

- **A.** Store the API key in AWS Secrets Manager and map it to KIRO_API_KEY in the buildspec secrets-manager section. Run kiro-cli chat --v3 --no-interactive --trust-tools=read_file,grep_search with the prompt and the test report path.
- **B.** Store the API key in AWS Secrets Manager and map it to KIRO_API_KEY in the buildspec secrets-manager section. Run kiro-cli chat --v3 --no-interactive --trust-all-tools with the prompt and the test report path.
- **C.** Store the API key in AWS Secrets Manager. Run kiro-cli login in the buildspec install phase, then run kiro-cli chat and approve each tool request from the build logs as it appears.
- **D.** Add the API key to the CodeBuild project as an environment variable named KIRO_API_KEY. Run kiro-cli chat --v3 --no-interactive --trust-tools=read_file,grep_search with the prompt and the test report path.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

CodeBuild reads the secret at build time and exposes it to the build as KIRO_API_KEY, which headless mode uses to authenticate. --trust-tools with a comma-separated list approves only the listed read tools, so other tool calls are denied.
- B: The key is protected, but --trust-all-tools approves every tool for the session, including tools that write files and run commands. The agent must only read files.
- C: A build has no person to answer prompts, and an interactive login needs a browser. Headless mode is meant to run with --no-interactive and an API key.
- D: A plain CodeBuild environment variable is shown in the project configuration and in the console. The key must not be visible there.
</details>

## Question #157

A REST API in Amazon API Gateway uses a Lambda proxy integration with a Python AWS Lambda function. The function returns statusCode 200, a headers map, and a body that is a nested dictionary of order details. The function logs show no errors, but every API call returns 502 Bad Gateway. What is the MOST likely cause of this issue?

- **A.** The method response for the resource does not declare a 200 status code, so API Gateway cannot map the status code that the function returns.
- **B.** The function output does not include the isBase64Encoded field, so API Gateway cannot decide how to decode the response body.
- **C.** The integration has no integration response mapping template, so API Gateway cannot convert the dictionary into a JSON payload.
- **D.** The body field is a dictionary instead of a JSON string, so API Gateway treats the function output as a malformed proxy response.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

With a Lambda proxy integration, API Gateway expects statusCode, optional headers, and a body that is a string. A nested dictionary breaks that format, so API Gateway returns 502 Bad Gateway. Serializing the body with json.dumps fixes it.
- A: A proxy integration passes the function output straight to the client, so method response settings do not control which status codes are allowed. A missing method response does not cause a 502 here.
- B: The isBase64Encoded field is optional and only matters for binary payloads. Leaving it out does not make the output invalid.
- C: Proxy integrations do not use integration responses or mapping templates. The function itself must return the documented output format.
</details>

## Question #158

A developer attached an AWS Lambda function to two private subnets so it can reach an Amazon RDS for PostgreSQL database. The subnets have no route to the internet. Now every invocation fails with "Task timed out after 10.01 seconds" while the function calls AWS Secrets Manager for the database credentials. Traffic to Secrets Manager must not use the public internet. Which solution will meet these requirements MOST securely?

- **A.** Create a gateway VPC endpoint for Secrets Manager in the VPC. Add the endpoint to the route tables of the two private subnets that the function uses.
- **B.** Create an interface VPC endpoint for Secrets Manager in the function's subnets with private DNS turned on. Allow HTTPS from the function's security group.
- **C.** Add a NAT gateway in a public subnet and a default route to it from the two private subnets. Keep the function's security group and the database security group as they are.
- **D.** Move the function to public subnets that have a route to an internet gateway. Keep the security group rules that let the function reach the database on port 5432.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

An interface endpoint (AWS PrivateLink) lets the function reach Secrets Manager privately without an internet gateway or NAT device. With private DNS, the SDK keeps using the default endpoint name, and the database access is unchanged.
- A: Gateway endpoints exist only for Amazon S3 and Amazon DynamoDB. Secrets Manager needs an interface endpoint, so this cannot be created.
- C: A NAT gateway restores access to the public Secrets Manager endpoint, but it also gives the function a path to the internet that it does not need. A private interface endpoint meets the requirement without that path.
- D: Lambda does not give a VPC-connected function a public IP address, so a public subnet does not give it internet access. The calls would still time out.
</details>

## Question #159

A video platform sends transcoding jobs to workers on Amazon EC2 through an Amazon SQS standard queue with default settings. Each job takes 3 to 4 minutes, and the worker deletes the message when the job finishes. Many videos are transcoded two or three times. Logs show a second worker picking up the same job about 30 seconds after the first worker started it. What should the developer do to resolve this issue?

- **A.** Turn on long polling by setting the receive message wait time of the SQS queue to 20 seconds.
- **B.** Set the SQS queue's visibility timeout to longer than the maximum job time, such as 6 minutes.
- **C.** Set a delivery delay of 5 minutes on the SQS queue for every message that producers send.
- **D.** Replace the queue with an SQS FIFO queue and turn on content-based deduplication for all messages.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

The default visibility timeout is 30 seconds, so a message becomes visible again while the first worker is still processing it. A timeout longer than the processing time keeps it hidden until the worker deletes it. Workers can also extend it with ChangeMessageVisibility.
- A: Long polling reduces empty responses and API calls. It does not change how long a received message stays hidden, so the jobs still reappear after 30 seconds.
- C: A delivery delay hides a message only before its first delivery. After a worker receives it, the 30-second visibility timeout still applies.
- D: Deduplication only drops duplicate sends within a 5-minute window. A received message in a FIFO queue also becomes visible again when its visibility timeout ends, and an existing standard queue cannot be converted to FIFO.
</details>

## Question #160

An AWS Lambda function with s3:GetObject permission reads objects from an Amazon S3 bucket. The bucket's default encryption recently changed from SSE-S3 to SSE-KMS with a customer managed key. Older objects still download, but GetObject fails with AccessDenied for new objects. What is the MOST likely cause of this issue?

- **A.** The GetObject requests do not include the x-amz-server-side-encryption header.
- **B.** The execution role lacks kms:GenerateDataKey permission for the customer managed key.
- **C.** The bucket policy blocks s3:GetObject on SSE-KMS objects.
- **D.** The execution role lacks kms:Decrypt permission for the customer managed key.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

To download an object encrypted with an AWS KMS key, the caller needs kms:Decrypt on that key. Older SSE-S3 objects need no KMS permission, which is why they still work.
- A: That header is used on uploads to request encryption. GetObject for an SSE-KMS object needs no encryption headers, only permission to use the key.
- B: Amazon S3 needs kms:GenerateDataKey from the caller to encrypt an object during an upload. Downloads need decrypt permission instead.
- C: Nothing in the scenario points to a bucket policy, and older objects in the same bucket still download, so S3 permissions are working. The new objects differ only in their AWS KMS encryption.
</details>

## Question #161

A single-page application at https://app.example.com calls GET /orders on an API Gateway REST API that uses a Lambda proxy integration. The developer enabled CORS on the resource in the console, which added an OPTIONS method. Preflight requests succeed, but the browser blocks each GET response because no Access-Control-Allow-Origin header is present. The browser must be able to read the responses. What should the developer do to meet these requirements?

- **A.** In API Gateway, add an Access-Control-Allow-Origin header mapping to the integration response of the GET method. Set it to https://app.example.com.
- **B.** In API Gateway, add Access-Control-Allow-Origin to the Access-Control-Allow-Headers value that the OPTIONS method returns.
- **C.** Change the Lambda function to add an Access-Control-Allow-Origin header to every response. Set the header value to https://app.example.com.
- **D.** In API Gateway, add a DEFAULT_4XX gateway response that returns an Access-Control-Allow-Origin header. Set it to https://app.example.com.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

A proxy integration has no integration response, so the backend must return the CORS headers itself. When the function adds Access-Control-Allow-Origin to its headers, the browser accepts the GET response.
- A: Proxy integrations pass the function output through without an integration response, so there is nowhere for this mapping to apply. It works only for non-proxy integrations.
- B: Access-Control-Allow-Headers lists request headers that the client may send. It does not add Access-Control-Allow-Origin to the GET response.
- D: Gateway responses add headers only to errors that API Gateway generates itself, such as authorizer failures. Successful responses from the function would still lack the header.
</details>

## Question #162

An IoT company streams sensor readings into an Amazon Kinesis data stream that has 4 shards. An AWS Lambda function processes the records through an event source mapping with a batch size of 100, and each invocation takes about 4 seconds. The Errors metric of the function is zero, but its IteratorAge metric grows steadily during peak hours and reaches more than 2 hours. Records that share a partition key must still be processed in order. No records can be skipped. Which combination of steps will meet these requirements? (Select TWO.)

- **A.** Change the Lambda event source mapping's starting position to LATEST.
- **B.** Raise the Lambda event source mapping's ParallelizationFactor to 5.
- **C.** Add more shards to the Kinesis data stream.
- **D.** Turn on BisectBatchOnFunctionError for the Lambda event source mapping.
- **E.** Set MaximumBatchingWindowInSeconds to 60 on the Lambda event source mapping.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B, C

- A: LATEST starts reading only new records. Lambda would skip the backlog, which the requirements do not allow.
- B (correct): A higher parallelization factor lets Lambda process up to 10 batches from each shard at the same time. Lambda still keeps records with the same partition key in order, so throughput rises and iterator age falls.
- C (correct): Lambda processes each shard with its own batches, so more shards mean more batches in flight at once. Records with the same partition key still land on one shard in order.
- D: Bisecting splits a batch only after the function returns an error. The function has no errors, so this changes nothing.
- E: A batching window makes Lambda wait to fill a batch before it invokes the function. It adds delay and does not add processing capacity.
</details>

## Question #163

A developer monitors an Amazon API Gateway REST API that has a Lambda authorizer and a Lambda proxy integration. Clients report slow responses. The authorizer validates each token by calling an external identity provider. For the past week, the p90 of the API's Latency metric has been about 1,100 ms, and the p90 of its IntegrationLatency metric has been about 120 ms. The backend function's Duration metric matches the integration latency. Which component is responsible for most of the difference between the two metrics?

- **A.** Lambda throttling of the backend function at its concurrency limit
- **B.** Network time between client devices and the API endpoint
- **C.** Cold starts of the backend Lambda function during scale-out
- **D.** The Lambda authorizer that runs before each backend call

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Latency covers the whole time API Gateway handles a request, including integration latency and other API Gateway overhead. IntegrationLatency covers only the backend call, so time spent in the authorizer shows up only in the gap between the two. Authorizer caching would shrink that gap.
- A: Throttling of the backend function would show up as errors or longer integration times. It would not create a gap outside the integration call.
- B: The Latency metric starts when API Gateway receives the request and ends when it returns the response. Time on the client network is not part of it.
- C: Cold starts happen inside the backend call, so they would raise IntegrationLatency and Duration. Both metrics stay low here.
</details>

## Question #164

A payment service invokes an AWS Lambda function synchronously through the AWS SDK. During a 2-hour sales event, many calls fail with TooManyRequestsException. The function's ConcurrentExecutions metric stays flat at exactly 50 while its Throttles metric rises. The account quota is 1,000, and account-wide concurrency peaks at 220. What is the MOST likely cause of this issue?

- **A.** The function has provisioned concurrency set to 50. Lambda rejects invocations after all provisioned environments are busy.
- **B.** The account has reached its concurrency quota. Lambda throttles new invocations of every function in the account.
- **C.** The function has reached its scaling rate limit. Lambda adds at most 1,000 execution environments every 10 seconds.
- **D.** The function has reserved concurrency set to 50. This caps how many instances the function can run at once.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Reserved concurrency is both a lower and an upper bound for the function. A flat line at exactly 50 with rising Throttles while the account has spare capacity points to a reserved concurrency of 50.
- A: When provisioned concurrency is in use, Lambda serves extra traffic with on-demand environments. Provisioned concurrency does not cap the function.
- B: Account-wide concurrency peaks at 220 of the 1,000 quota, so the account still has plenty of unreserved concurrency.
- C: The scaling rate limits only how fast a function adds environments. It would not hold the function at 50 for 2 hours.
</details>

## Question #165

A smart-meter platform writes readings to an Amazon DynamoDB table in on-demand capacity mode. The partition key is the reading date, such as 2026-12-24, and the sort key is the meter ID plus a timestamp. Since the fleet grew to 50,000 meters, CloudWatch shows WriteThrottleEvents and ThrottledRequests for PutItem, even though consumed write capacity is far below the table's throughput limits. The application must keep writing every reading without throttling as the fleet grows. What should the developer do to meet these requirements?

- **A.** Add a DynamoDB Accelerator (DAX) cluster between the application and the table. Send all PutItem calls through DAX.
- **B.** Add a calculated suffix, such as a hash of the meter ID modulo 20, to the DynamoDB partition key. Query all suffixes for a day.
- **C.** Switch the DynamoDB table to provisioned capacity mode. Set the write capacity to twice the current peak consumption.
- **D.** Create a DynamoDB global secondary index with the meter ID as its partition key. Send the PutItem calls for readings to the index.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Every write for a day uses the same date key, so the traffic concentrates on very few partitions and reaches the per-partition limit. DynamoDB can split a hot partition over time, but it does not guarantee that writes to one key value are never throttled. A calculated suffix spreads the writes across many key values, and readers query each suffix and merge the results.
- A: DAX writes through to the table, so every write still reaches the same partition key. DAX speeds up reads, not hot-key writes.
- C: Each partition supports at most 1,000 write units per second. All writes for one day still go to one partition key value, so more table capacity does not remove the hot key.
- D: Applications cannot write to a global secondary index directly. Writes always go to the base table, which keeps the hot date key.
</details>

## Question #166

A developer must find the 20 slowest invocations of an AWS Lambda function in the last 24 hours, with the request ID and duration of each. The developer opens CloudWatch Logs Insights on the function's log group. Which query should the developer run?

- **A.** filter @type = "START" | fields @requestId, @duration | sort @duration desc | limit 20
- **B.** fields @timestamp, @requestId, @duration | sort @timestamp desc | limit 20
- **C.** filter @type = "REPORT" | fields @requestId, @duration | sort @duration desc | limit 20
- **D.** filter @type = "REPORT" | stats max(@duration) as slowest by bin(1h) | sort slowest desc | limit 20

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Each invocation ends with a REPORT line that holds @requestId and @duration. Sorting by duration in descending order and keeping 20 rows returns the slowest invocations with their request IDs.
- A: START lines mark the beginning of an invocation and carry no duration. Lambda writes the duration in the REPORT line.
- B: This returns the 20 most recent events, not the slowest invocations.
- D: This returns the longest duration in each hour, not individual invocations, and it drops the request IDs.
</details>

## Question #167

An order workflow runs across four AWS Lambda functions, each with its own log group. Every JSON log event includes a correlationId field. Support engineers often need every log event for one order across all four functions, in time order, within minutes of a complaint. Which solution will meet these requirements with the LEAST operational overhead?

- **A.** Create a CloudWatch metric filter on each log group that uses the correlationId as a metric dimension. Graph the resulting metrics for each order on a shared dashboard.
- **B.** Export the four CloudWatch log groups to Amazon S3 every hour with a scheduled task. Query the exported files with Amazon Athena and filter by the correlationId value.
- **C.** Run one CloudWatch Logs Insights query against all four log groups that filters on the correlationId value. Sort the matching events by @timestamp in ascending order.
- **D.** Create a CloudWatch Logs subscription filter on each log group that streams events to Amazon OpenSearch Service. Search for the correlationId in OpenSearch Dashboards and sort the matching events by time.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

One Logs Insights query can read several log groups at once, and JSON fields such as correlationId are discovered automatically. Sorting by @timestamp gives the order history in minutes with nothing new to run.
- A: Metric filters produce numbers, not the log events themselves. A dimension per order ID would also create a huge number of metrics.
- B: Hourly exports add delay and extra jobs to maintain. Engineers might wait up to an hour for the latest events.
- D: This works, but the team must run and pay for an OpenSearch domain and four subscriptions. That is more to operate than a query on the existing log groups.
</details>

## Question #168

A company keeps 1 year of Application Load Balancer access logs in an Amazon S3 bucket. A few times each month, a developer must find which client IP addresses got HTTP 5xx responses from one target during a given hour. Which solution will meet these requirements MOST cost-effectively?

- **A.** Copy each new S3 log object into CloudWatch Logs with a Lambda function and use Logs Insights.
- **B.** Load the S3 logs into an Amazon OpenSearch Service domain each night and search them there.
- **C.** Query the S3 logs in place with an Amazon Athena table that uses partition projection by date.
- **D.** Load the S3 logs into an Amazon RDS for PostgreSQL database each day and query them with SQL.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Athena queries the logs where they already are, and the company pays only for the data each query scans. Partition projection by date limits the scan to the day in question, and the query then filters by time for the hour.
- A: This pays for CloudWatch Logs ingestion and storage of a full year of logs that already sit in S3, plus the copy function.
- B: An OpenSearch domain runs and costs money all month for a few searches. The nightly load is also another job to maintain.
- D: A database instance runs and costs money all the time, and the daily load needs its own code. That costs more than querying S3 in place.
</details>

## Question #169

A team uses AWS CodeDeploy in-place deployments to release a web application to an Auto Scaling group of 30 Amazon EC2 instances. The AfterInstall hook runs a shell script that installs dependencies and writes a configuration file. A recent deployment failed with a ScriptFailed error in the AfterInstall lifecycle event on 6 instances, and the console shows only the last few lines of the script output. Instances are often replaced. Developers must be able to read the full output of the deployment scripts for any instance, including replaced instances, without signing in to the instances. What should the developer do to meet these requirements?

- **A.** Turn on AWS CloudTrail data events for the CodeDeploy deployment group. Search the CloudTrail log files for the script output of each lifecycle event on each instance in the group.
- **B.** Create an Amazon EventBridge rule for CodeDeploy deployment and instance state-change events. Send the matching events to a CloudWatch Logs log group that the developers can search later.
- **C.** Add a CodeDeploy ValidateService hook that copies the deployment logs into the /tmp directory on each instance. Have the developers read those copies after each deployment.
- **D.** Install the CloudWatch agent on every instance in the Auto Scaling group. Have the agent send the CodeDeploy agent log and the deployment logs file to CloudWatch Logs.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

The script output is written to the deployment logs file under /opt/codedeploy-agent/deployment-root on each instance. AWS recommends the CloudWatch agent to collect these logs centrally, so they survive instance replacement and need no sign-in.
- A: CloudTrail records API calls. It does not capture what the deployment scripts print on each instance.
- B: State-change events say that a deployment or instance failed, but they do not carry the output of the lifecycle scripts.
- C: The copies stay on the instance, so they disappear when the instance is replaced and still need a sign-in. ValidateService also does not run after AfterInstall fails.
</details>

## Question #170

A developer deploys an AWS SAM application. A stack update fails, and the stack ends in the UPDATE_ROLLBACK_COMPLETE state after more than 200 stack events. The developer must find the error message from the resource that started the failure. What should the developer do to meet these requirements?

- **A.** In the CloudFormation console, open the stack's Events tab and read the status reason of the most recent event, which records why CloudFormation rolled back the whole stack.
- **B.** Create a CloudFormation change set from the same template and review the Replacement column for each resource to find the resource that the update could not change in the stack.
- **C.** In the CloudFormation console, open the stack's Events tab, choose the operation ID of the failed update, select Display failures only, and read the status reason of the earliest failed event.
- **D.** Run CloudFormation drift detection on the stack and review the resources that show a MODIFIED status to find the property change that the update could not apply to the stack.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Stack events are grouped by operation, and the failures-only filter hides the hundreds of successful and rollback events. The earliest failed event holds the status reason from CloudFormation or the service, which names the root cause.
- A: The most recent event is the end of the rollback. Its message says the rollback finished, not which resource failed first.
- B: A change set previews planned changes before an update. It contains no information about errors from an earlier update.
- D: Drift detection compares resources with the template to find changes made outside CloudFormation. It does not report why an update failed.
</details>

## Question #171

A developer adds an env parameter-store section to a buildspec file so an AWS CodeBuild build can read DB_HOST from the SecureString parameter /myapp/prod/db-host. The build now fails in the DOWNLOAD_SOURCE phase with "Parameter does not exist." The parameter exists in the same account and Region. The project uses the service role that the CodeBuild console created. The build must read the value from Parameter Store. What should the developer do to meet these requirements?

- **A.** Change the parameter type from SecureString to String. CodeBuild cannot read encrypted parameter values from Parameter Store.
- **B.** Add a policy to the CodeBuild service role that allows ssm:GetParameters. Scope the policy to the parameters under the /myapp/prod/ path.
- **C.** Remove the env parameter-store entry from the buildspec. Run an aws ssm get-parameter command in the pre_build phase instead.
- **D.** Add a policy to the CodeBuild service role that allows ssm:DescribeParameters. Scope the policy to every parameter in the account and Region.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

The service role that CodeBuild creates allows ssm:GetParameters only for names that start with /CodeBuild/, so the build reports that the parameter does not exist. Granting ssm:GetParameters on the /myapp/prod/ path lets the build read it.
- A: CodeBuild can read SecureString parameters through the parameter-store section. Making the value plain text weakens security and does not add the missing permission.
- C: The CLI call runs with the same service role, so it fails for the same missing permission. It also moves the secret handling into build commands.
- D: DescribeParameters lists parameter metadata. CodeBuild calls GetParameters to read the value, so this permission does not help.
</details>

## Question #172

A developer is on call for a serverless application. When the API's 5XXError alarm goes into ALARM state, the developer wants an analysis to be ready: related metrics, log patterns, recent deployment and configuration changes, and possible root causes. The team does not want to build or maintain custom tooling for this. Which solution will meet these requirements with the LEAST operational overhead?

- **A.** Create an EventBridge rule for the alarm state change that invokes an AWS Lambda function. Have the function send recent logs to Amazon Bedrock and post the summary to SNS.
- **B.** Configure CloudWatch investigations for the account. Add an alarm action to the 5XXError alarm that starts an investigation automatically when the alarm goes into ALARM state.
- **C.** Create a CloudWatch Contributor Insights rule on the API access logs that groups errors by resource. Add the rule's top contributors graph to the on-call dashboard.
- **D.** Turn on CloudWatch anomaly detection for the 5XXError metric. Change the alarm to use the anomaly detection band as its threshold instead of the current static value of 5.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

CloudWatch investigations uses generative AI to scan telemetry and surface metrics, logs, deployment events, and root-cause hypotheses. An alarm action can start an investigation automatically, so the analysis is waiting when the developer responds. AWS now recommends AWS Ops Agent for new setups, but it is not one of the choices here.
- A: This could produce a summary, but the team would build and maintain the rule, function, prompts, and notification flow. That is the custom tooling the team wants to avoid.
- C: Contributor Insights shows the top contributors to a log pattern, such as busy clients. It does not correlate deployments or suggest root causes.
- D: Anomaly detection improves when the alarm fires. It does not gather related telemetry or suggest a root cause.
</details>

## Question #173

A developer receives a production stack trace that shows a discount calculation returning negative prices for some carts. The code path is critical, and two earlier quick fixes caused regressions in other pricing rules. The developer wants Kiro to find the root cause and propose a fix. The developer also wants tests that prove the defect exists, that the fix works, and that existing pricing behavior stays the same. What should the developer do to meet these requirements?

- **A.** Start a Bugfix Spec in Kiro. Describe the current, expected, and unchanged behavior in bugfix.md, and review the root cause analysis in design.md before Kiro runs the tasks.
- **B.** Add the stack trace and the pricing rules to a steering file in .kiro/steering/. Ask Kiro in chat to keep changing the discount function until the error no longer occurs in tests.
- **C.** Start a Quick Spec in Kiro with the stack trace as the description. Let Kiro write the requirements, design, and tasks in one pass and then implement them.
- **D.** Create an agent hook that runs the existing unit tests each time a file is saved. Ask Kiro in chat to edit the discount function until all of the existing tests pass.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

A Bugfix Spec records the defect, the expected behavior, and the behavior that must not change. Kiro then writes a design with the root cause and generates tasks with property-based tests for all three, which guards against the regressions seen before.
- B: Steering files hold lasting project guidance, not a one-off defect. Chat edits without a recorded unchanged behavior give no protection against new regressions.
- C: A Quick Spec generates requirements, design, and tasks in one pass without approval gates between phases. It does not capture the unchanged behavior that the developer needs to protect.
- D: The hook only reruns existing tests, which already missed the defect. It does not produce a root cause analysis or tests for the bug.
</details>

## Question #174

A company runs 40 AWS Lambda functions written in Python. The functions use the standard logging module and set no log level in code. Each function uses the JSON log format with the application log level set to DEBUG, and CloudWatch Logs ingestion costs have grown. In production, only WARN and higher messages should reach CloudWatch Logs. The developer cannot change the function code. Which solution will meet these requirements with the LEAST operational overhead?

- **A.** Add a LOG_LEVEL environment variable with the value WARN to each production function. Publish a new version of each function.
- **B.** Set each production function's application log level to WARN in the Lambda logging configuration of the function.
- **C.** Set each production function's system log level to WARN in the Lambda logging configuration of the function.
- **D.** Create a subscription filter on each Lambda log group that forwards only WARN and higher events to a second log group.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Lambda advanced logging controls filter application logs by level when the function uses the JSON log format. The code sets no level of its own, so the WARN setting applies with no code changes.
- A: The standard logging module does not read a LOG_LEVEL variable on its own. The code would have to read it, which the developer cannot change.
- C: The system log level controls the START and REPORT lines that Lambda writes. The DEBUG and INFO messages from the code are application logs and would still be sent.
- D: Every event is still ingested into the original log group first, so the ingestion cost does not drop. It also adds a second log group per function.
</details>

## Question #175

An AWS Lambda function writes log lines such as "Order 8812 for customer 1043 failed after 2300 ms." Analysts must group these events in CloudWatch Logs Insights by order, customer, status, and duration without a parse expression in every query. What should the developer do to meet these requirements?

- **A.** Write each value on its own log line with a prefix, such as orderId= or customerId=, after the main message.
- **B.** Write each event as one JSON object with named fields, such as orderId, customerId, status, and durationMs.
- **C.** Send each field to a separate log stream that is named after the field, such as orderId or customerId.
- **D.** Create a metric filter for each field, and use the resulting metrics as columns in Logs Insights queries.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Logs Insights discovers fields in JSON log events automatically, and nested fields use dot notation. Analysts can then filter and run stats on orderId, status, or durationMs directly.
- A: Spreading one event across several lines breaks the link between the values, so queries cannot group an order with its status and duration. Each line would still need parsing.
- C: Log stream names do not become query fields, and splitting one event across streams loses the link between its values.
- D: Metric filters turn log data into CloudWatch metrics. Logs Insights queries log events, and metrics cannot act as query fields.
</details>

## Question #176

A developer used the AWS CLI to change the logging configuration of five AWS Lambda functions so that all of them send logs to a shared log group named /orders/app. Each execution role has a policy that allows logs:CreateLogStream and logs:PutLogEvents only on the function's default log group ARN, such as arn:aws:logs:us-east-1:111122223333:log-group:/aws/lambda/orders-api:*. Since the change, no new log events appear in any log group. Logs from all five functions must go to the shared log group. What should the developer do to meet these requirements?

- **A.** Update each execution role policy to allow logs:CreateLogStream and logs:PutLogEvents. Scope it to the /orders/app log group ARN.
- **B.** Change the log format of each function to JSON. Lambda requires the JSON format when several functions share a custom log group.
- **C.** Rename the shared log group to aws/lambda/orders-app. That name starts with the same prefix that the role policies already use.
- **D.** Add a resource policy to the /orders/app log group for the lambda.amazonaws.com service principal. Allow logs:PutLogEvents in the policy.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Lambda writes logs with the function's execution role. When the log group is changed through the AWS CLI, Lambda does not add the permission to the role, so the policy must allow writes to the new log group.
- B: Functions can share a custom log group with either text or JSON format. The format does not grant the missing write permission.
- C: Custom log group names must not begin with aws/, so Lambda could not use that name. The role policies also name exact function log groups, not a shared prefix.
- D: Lambda does not use a log group resource policy to deliver function logs. The execution role still lacks permission to write to the shared group.
</details>

## Question #177

After each checkout request, an AWS Lambda function calls PutMetricData to publish OrderValue and PaymentLatency metrics with Region and PaymentMethod dimensions. At peak load, the calls add about 40 ms to each request, and some are throttled. The developer must publish the same metrics without extra API calls from the function. The request details must stay queryable in CloudWatch Logs Insights. Which solution will meet these requirements?

- **A.** Turn on CloudWatch Lambda Insights for the function. Add the OrderValue and PaymentLatency values, with their dimensions, to the performance events that Lambda Insights writes.
- **B.** Buffer the metric values in the /tmp storage of the function. Call PutMetricData once with a batch of the buffered values after every 100 invocations of the function.
- **C.** Write the metrics to standard output in CloudWatch embedded metric format. Put the Region and PaymentMethod dimensions and the request details in the same log event.
- **D.** Send the metric values to an Amazon SQS queue from the function. Have a second Lambda function read the queue and call PutMetricData with batches of values.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

Embedded metric format lets the function write metrics as structured log events, and CloudWatch extracts them asynchronously. The function makes no metric API calls, and the same events stay queryable in Logs Insights.
- A: Lambda Insights collects system metrics such as CPU and memory through its own extension. It does not accept custom business values.
- B: The function still makes PutMetricData calls, and values in /tmp are lost when the execution environment is recycled.
- D: The function now makes an SQS API call for each request instead, and the team maintains a second function.
</details>

## Question #178

A multiplayer game backend on Amazon EC2 publishes a custom MatchmakingQueueDepth metric with PutMetricData every few seconds. The current alarm on the metric uses a 1-minute period. Operators must be alerted within 30 seconds when the queue depth goes above 500. What should the developer do to meet these requirements?

- **A.** Publish the metric in embedded metric format with default settings. Create an alarm with a period of 10 seconds.
- **B.** Publish the metric with StorageResolution set to 1. Create an alarm on the metric with a period of 10 seconds.
- **C.** Keep publishing the metric at standard resolution. Change the period of the existing alarm from 60 seconds to 10 seconds.
- **D.** Turn on detailed monitoring for the backend's EC2 instances. Create an alarm on the metric with a 1-minute period.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

A StorageResolution of 1 makes it a high-resolution metric stored at 1-second granularity. A high-resolution alarm can then use a 10-second or 30-second period and alert well within 30 seconds.
- A: By default, embedded metric format publishes standard-resolution metrics. A 10-second alarm period needs a high-resolution metric.
- C: Standard-resolution metrics are stored at 1-minute granularity. An alarm with a 10-second period would find no data for most periods and might often go into the INSUFFICIENT_DATA state.
- D: Detailed monitoring changes the EC2 metrics that AWS publishes to 1-minute periods. It does not affect a custom metric, and a 1-minute alarm is still too slow.
</details>

## Question #179

A legacy Java application on Amazon EC2 sends its logs to CloudWatch Logs through the CloudWatch agent. Each declined payment produces a log line that contains PAYMENT_DECLINED. The operations team needs a per-minute count of declined payments and an alarm when the count exceeds 50. The application code cannot change. Which solution will meet these requirements with the LEAST operational overhead?

- **A.** Create a CloudWatch Logs subscription filter that sends matching events to an AWS Lambda function. Have the function call PutMetricData for each event, and create an alarm on the metric.
- **B.** Schedule a CloudWatch Logs Insights query every minute with EventBridge Scheduler and a Lambda function. Have the function publish the count as a metric, and create an alarm on it.
- **C.** Create a CloudWatch Logs metric filter on the log group that matches PAYMENT_DECLINED and publishes a count. Create a CloudWatch alarm on the metric with a threshold of 50.
- **D.** Change the application to write embedded metric format events for each declined payment. Create a CloudWatch alarm on the resulting metric with a threshold of 50.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

A metric filter turns matching log events into a CloudWatch metric as the logs arrive, with no code. An alarm on the metric alerts when the count goes above 50.
- A: This works, but the team must build and run a function just to count lines. A built-in feature does the same with no code.
- B: A scheduled query, a schedule, and a function are three pieces to maintain for a simple count. It also adds query costs every minute.
- D: Embedded metric format needs changes to the application code, which the team cannot make.
</details>

## Question #180

A company uses AWS CodeDeploy with 25 deployment groups, and teams add new groups every month. A release manager must get an email whenever any deployment succeeds or fails. One configuration must also cover groups that are created later. Which solution will meet these requirements?

- **A.** Create a trigger in each CodeDeploy deployment group for deployment success and failure events. Point every trigger to an Amazon SNS topic that has an email subscription.
- **B.** Create a CloudWatch alarm on the CodeDeploy FailedDeployments metric for each application. Set the alarm action to an Amazon SNS topic that has an email subscription.
- **C.** Create an Amazon EventBridge rule that matches CodeDeploy Deployment State-change Notification events with a state of SUCCESS or FAILURE. Target an SNS topic with an email subscription.
- **D.** Create an AWS CloudTrail trail with a metric filter that matches CreateDeployment API calls from CodeDeploy. Send an alarm on the metric to an SNS topic with an email subscription.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

CodeDeploy sends deployment state changes to EventBridge. One rule without a deployment group filter matches success and failure for every group, including groups created later, and SNS delivers the email.
- A: Triggers work, but they are set on each deployment group. Every new group needs its own trigger, which fails the one-configuration requirement.
- B: CodeDeploy reports deployment results through events and triggers, not through a FailedDeployments metric. An alarm for each application would also need updates whenever a new application is added.
- D: CreateDeployment calls show that a deployment started, not whether it succeeded or failed.
</details>

## Question #181

A company runs many AWS Lambda functions in one account. Some functions use reserved concurrency, and others use provisioned concurrency. The developer must get an alert when the concurrency in use or allocated in the account goes above 70% of the account concurrency quota. The alert must stay accurate after future quota increases without anyone updating it. Which solution will meet these requirements in the MOST operationally efficient way?

- **A.** Schedule an AWS Lambda function every 5 minutes that calls GetAccountSettings and compares concurrency use with the quota. Have the function publish an alert to an SNS topic above 70%.
- **B.** Create a CloudWatch alarm on the account-level ConcurrentExecutions metric for Lambda. Set a static threshold equal to 70% of the current account concurrency quota, and send alerts to an SNS topic.
- **C.** Create a CloudWatch alarm on a metric math expression that divides UnreservedConcurrentExecutions by SERVICE_QUOTA(ConcurrentExecutions) and multiplies by 100. Set the threshold to 70 and send alerts to an SNS topic.
- **D.** Create a CloudWatch alarm on a metric math expression that divides ClaimedAccountConcurrency by SERVICE_QUOTA(ConcurrentExecutions) and multiplies by 100. Set the threshold to 70 and send alerts to an SNS topic.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

ClaimedAccountConcurrency counts concurrency that is in use plus concurrency that is allocated to reserved and provisioned settings. Dividing it by SERVICE_QUOTA(ConcurrentExecutions) gives a utilization percentage that follows the quota automatically.
- A: A custom function works, but the team must write, schedule, and maintain it. A metric math alarm gives the same result with no code.
- B: A static threshold must be edited after every quota increase. ConcurrentExecutions also leaves out reserved and provisioned concurrency that is allocated but not in use.
- C: UnreservedConcurrentExecutions covers only functions without reserved concurrency, so the alarm would miss the reserved and provisioned allocations.
</details>

## Question #182

An AWS Lambda function consumes messages from an Amazon SQS queue that has a redrive policy to a dead-letter queue (DLQ). The developer created a CloudWatch alarm on the DLQ's NumberOfMessagesSent metric with a threshold of 1. Last night, hundreds of messages failed processing and moved to the DLQ, but the alarm stayed in the OK state. What is the MOST likely cause of this issue?

- **A.** NumberOfMessagesSent does not count messages that a redrive policy moves to a DLQ. The alarm should use the ApproximateNumberOfMessagesVisible metric of the DLQ instead.
- **B.** SQS does not publish CloudWatch metrics for a queue that is set up as a DLQ in a redrive policy. The alarm should watch the metrics of the source queue instead.
- **C.** The alarm uses the Average statistic, which stays below 1 when messages arrive in short bursts. The alarm should use the Maximum statistic to ensure that each burst is counted.
- **D.** The alarm period is 1 minute, but SQS publishes metrics for a DLQ only once each hour. The alarm needs a period of 1 hour and a threshold of 1.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

NumberOfMessagesSent counts only messages sent with SendMessage or SendMessageBatch. Messages moved by a redrive policy are not included, so AWS recommends ApproximateNumberOfMessagesVisible for watching a DLQ.
- B: A DLQ is a normal SQS queue and publishes the same metrics. The source queue alarm would not show which messages failed.
- C: Changing the statistic does not help, because the metric never counts the redriven messages in the first place.
- D: SQS publishes queue metrics at 1-minute intervals for DLQs too. A longer period would only delay the alarm.
</details>

## Question #183

A developer needs end-to-end traces for an Amazon API Gateway REST API whose backend is an AWS Lambda function. The traces must show the time spent in API Gateway and in the function. The function code cannot change. Which combination of steps should the developer take to meet these requirements? (Select TWO.)

- **A.** Enable X-Ray tracing on the API Gateway stage.
- **B.** Set the Lambda function's tracing mode to PassThrough.
- **C.** Turn on CloudWatch execution logging for the API stage.
- **D.** Add a Lambda layer that runs the AWS X-Ray daemon.
- **E.** Turn on active tracing for the Lambda function.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, E

- A (correct): X-Ray tracing on the stage makes API Gateway record a segment for each sampled request and pass the trace header to the function. No code change is needed.
- B: PassThrough only forwards the tracing header to downstream services. Lambda does not record segments for the function in this mode.
- C: Execution logs record request processing details in CloudWatch Logs. They do not produce traces or a service map.
- D: Lambda runs the trace collection for active tracing itself, so no daemon layer is needed. The X-Ray daemon is also in maintenance mode.
- E (correct): With active tracing, Lambda creates trace segments for each sampled invocation and sends them to X-Ray. Combined with stage tracing, this shows time in API Gateway and in the function.
</details>

## Question #184

A team runs six Java and Node.js microservices as Amazon ECS services on AWS Fargate. The services call each other over HTTP and also call Amazon DynamoDB. The team needs distributed traces in AWS X-Ray that show each hop. The instrumentation must be vendor neutral, because the team might send the same telemetry to another backend later. Which solution will meet these requirements?

- **A.** Instrument each service with OpenTelemetry. Add an AWS Distro for OpenTelemetry (ADOT) collector sidecar to each task definition, and give the task role permission to write to X-Ray.
- **B.** Instrument each service with the AWS X-Ray SDK. Add the AWS X-Ray daemon as a sidecar container to each ECS task definition, and give the task role permission to write to X-Ray.
- **C.** Instrument each service with OpenTelemetry. Add an ADOT collector sidecar to each ECS task definition, and give the task execution role permission to write trace data to X-Ray.
- **D.** Turn on CloudWatch Container Insights for the ECS cluster. Use the Container Insights performance log events to follow each request as it moves across the services.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

OpenTelemetry is a vendor-neutral standard, and ECS integrates with an ADOT collector sidecar that routes trace data to X-Ray. The collector uses the task role, which needs X-Ray write permissions.
- B: The X-Ray SDK and daemon send data only to X-Ray, so the instrumentation is not vendor neutral. Both are also in maintenance mode, and AWS recommends OpenTelemetry instead.
- C: The collector sends traces with the credentials of the task role. The task execution role is used by ECS to pull images and write logs, so the traces would be rejected.
- D: Container Insights collects resource metrics and performance logs for tasks and services. It does not record request traces across services.
</details>

## Question #185

An Amazon API Gateway REST API has X-Ray tracing enabled on its prod stage. An external monitor calls GET /health several times each second, and these requests make up most of the recorded traces. The team wants no traces for /health. For the /payments resources, the team wants at least 5 traced requests each second plus 10% of the remaining requests. The change must not require redeploying the API or changing any code. Which solution will meet these requirements?

- **A.** Create an X-Ray sampling rule for URL path /health with priority 9000, reservoir 0, and rate 0. Create a second rule for URL path * with priority 100, reservoir 5, and a rate of 10 percent.
- **B.** Create an X-Ray sampling rule for URL path /health with priority 10, reservoir 0, and rate 0. Create a second rule for URL path /payments* with priority 20, reservoir 5, and a rate of 10 percent.
- **C.** Turn off X-Ray tracing on the prod stage. Add the X-Ray SDK to the backend function with a local sampling rules file that samples only the requests for the /payments resources.
- **D.** Set the default X-Ray sampling rule to reservoir 0 and rate 0. Set the sampling rate of the backend Lambda function to 5 requests each second plus 10 percent of the remaining requests.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Sampling rules defined in X-Ray change API Gateway sampling on the fly without code or redeployment. The /health rule has the lowest priority number, so it is checked first, and the /payments rule sets the reservoir and rate the team wants.
- A: Rules are evaluated in ascending order of priority. The catch-all rule with priority 100 matches /health before the /health rule at 9000, so health checks are still traced.
- C: This changes and redeploys function code, and the X-Ray SDK is in maintenance mode. Turning off stage tracing also loses the API Gateway segments.
- D: Lambda does not let developers configure the sampling rate for a function, which follows the upstream decision. The default rule set to 0 would also stop all other traces.
</details>

## Question #186

A company runs Java and Python services on an Amazon EKS cluster. Developers want standard call volume, availability, latency, fault, and error metrics for each service and operation, a dependency map, and service level objectives (SLOs) with alarms. They do not want to write custom metric code or build dashboards. Which solution will meet these requirements in the MOST operationally efficient way?

- **A.** Enable CloudWatch Application Signals through the Amazon CloudWatch Observability EKS add-on. Create SLOs for the key service operations in Application Signals.
- **B.** Create an X-Ray group with a filter expression for each service. Create CloudWatch alarms on the error and latency metrics that each X-Ray group publishes.
- **C.** Turn on CloudWatch Container Insights for the cluster. Create CloudWatch alarms on the pod CPU and memory metrics of each service, and add them to a dashboard.
- **D.** Add embedded metric format code to each service for the five metrics. Build a CloudWatch dashboard for each service and create metric math alarms for each SLO.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Application Signals instruments the services automatically and shows call volume, availability, latency, faults, and errors with a service map. It also creates and tracks SLOs, all without custom code or dashboards.
- B: X-Ray groups give some error and latency metrics, but the team would still build the SLO tracking, alarms, and views per service.
- C: Container Insights reports infrastructure metrics such as CPU and memory. It does not give per-operation latency, faults, or SLOs.
- D: This needs custom metric code in every service and hand-built dashboards and alarms, which the developers want to avoid.
</details>

## Question #187

A worker service runs 10 tasks on Amazon ECS with AWS Fargate. The tasks poll an Amazon SQS queue, and the service has no load balancer. The container image has a Dockerfile HEALTHCHECK instruction that runs curl -f http://localhost:8080/health. Sometimes the worker process hangs while the container keeps running. The tasks show a health status of UNKNOWN, and ECS never replaces the hung tasks. ECS must replace a task when its worker stops responding. What should the developer do to meet these requirements?

- **A.** Add a healthCheck to the essential worker container in the task definition. Use a CMD-SHELL curl command against localhost with an interval, retries, and a start period.
- **B.** Add a healthCheck to a new non-essential sidecar container in the task definition. Have the sidecar call the worker's health endpoint on localhost every 30 seconds and exit on failure.
- **C.** Turn on the ECS deployment circuit breaker with automatic rollback for the service. Keep the Dockerfile HEALTHCHECK instruction in the image as the only health check.
- **D.** Increase the healthCheckGracePeriodSeconds value of the ECS service to allow more time for startup. Keep the Dockerfile HEALTHCHECK instruction as the only health check.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

ECS does not monitor Docker health checks that are only in the image. A healthCheck in the essential container's definition lets the agent mark the container UNHEALTHY, and the service replaces the task.
- B: Only essential containers with a health check determine task health. A failing non-essential sidecar would not make ECS replace the task.
- C: The circuit breaker watches deployments that fail to reach a steady state. It does not replace tasks that hang later, and the health status still stays UNKNOWN.
- D: The grace period only delays when the service starts acting on health checks. ECS still ignores the Dockerfile HEALTHCHECK, so the status stays UNKNOWN.
</details>

## Question #188

A Java service runs as six replicas on Amazon EKS behind a Kubernetes Service. At startup, each pod loads a large cache from a database, which takes between 30 seconds and 2 minutes. The Deployment has a liveness probe with initialDelaySeconds set to 20, and pods often restart before they finish loading. New pods also get traffic before the cache is ready. Occasionally a running pod deadlocks and must be restarted. Which combination of steps will meet these requirements? (Select TWO.)

- **A.** Add a startup probe whose failureThreshold multiplied by periodSeconds covers at least 2 minutes.
- **B.** Remove the liveness probe and rely on the readiness probe to restart pods that stop responding.
- **C.** Increase terminationGracePeriodSeconds in the pod spec to 120 seconds for each pod.
- **D.** Change the liveness probe to check the database connection instead of the application process.
- **E.** Add a readiness probe on an endpoint that returns success only after the cache is loaded.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A, E

- A (correct): Until the startup probe succeeds, Kubernetes disables the liveness and readiness probes. A window of 2 minutes covers the slowest cache load, and the liveness probe can still restart deadlocked pods afterward.
- B: A failed readiness probe only stops traffic to a pod. Without a liveness probe, a deadlocked pod would never be restarted.
- C: The termination grace period controls how long a pod gets to shut down. It does not affect startup or probes.
- D: A liveness probe that depends on the database can fail on every pod at once when the database has a problem, which restarts all of them. It also does not fix the slow startup.
- E (correct): A pod receives traffic from the Service only after its readiness probe succeeds. An endpoint that reports ready only after the cache loads keeps traffic away from cold pods.
</details>

## Question #189

A developer deploys a Node.js web application to Amazon ECS behind an Application Load Balancer. The target group uses the default health check settings. The application returns a 302 redirect to a sign-in page for /, and it returns 200 from /healthz. All targets show the reason "Health checks failed with these codes: [302]". What should the developer do to resolve this issue?

- **A.** Allow the application port from the load balancer's security group.
- **B.** Raise the health check timeout to allow slower responses.
- **C.** Increase the ECS service's health check grace period to 300 seconds.
- **D.** Change the target group's health check path to /healthz.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

The default health check requests / and expects a 200 response, so the redirect fails every check. Pointing the check at /healthz, which returns 200, makes the targets healthy.
- A: The load balancer already gets a response code from the targets, so the network path is open. A security group change would not change the 302.
- B: The targets answer quickly with a 302, so they are not timing out. Waiting longer still gets the same redirect.
- C: A longer grace period only delays when ECS acts on failed checks. The targets would still fail with 302.
</details>

## Question #190

A ticketing API runs on AWS Lambda with the nodejs24.x runtime. Sales open at 09:00 every weekday, and traffic stays high until about 11:00, then stays very low. Users see slow first responses from cold starts during the sales window. Responses must be consistently fast during the window. Which solution will meet these requirements MOST cost-effectively?

- **A.** Configure provisioned concurrency on a function alias. Use Application Auto Scaling scheduled actions to raise it before 09:00 and lower it after 11:00 on weekdays.
- **B.** Turn on Lambda SnapStart for the function's published versions. Point the API to an alias for the latest published version, and publish a new version on each deployment.
- **C.** Set reserved concurrency on the function to the peak level. Keep the reserved concurrency at that level for the whole day, including nights and weekends.
- **D.** Configure provisioned concurrency on a function alias at the peak level. Keep the provisioned concurrency at that level for the whole day, including nights and weekends.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Provisioned concurrency keeps environments initialized and ready, which removes cold starts. For a predictable daily pattern, scheduled scaling pays for it only around the sales window.
- B: SnapStart supports Java, Python, and .NET runtimes. It does not support nodejs24.x, so it cannot be turned on for this function.
- C: Reserved concurrency sets aside and caps capacity, but it does not initialize environments in advance. Cold starts would continue.
- D: This removes cold starts, but the company pays for peak provisioned concurrency during the many hours of low traffic.
</details>

## Question #191

An AWS Lambda function connects to an Amazon RDS for MySQL database. During flash sales, invocations fail with "Too many connections" while database CPU stays low. The instance size must not change, and requests must not be throttled. Which solution will meet these requirements?

- **A.** Set reserved concurrency on the function to prevent excess connections.
- **B.** Cache the query results in an ElastiCache for Valkey cluster.
- **C.** Create an RDS Proxy and connect the function through the proxy endpoint.
- **D.** Open and close a connection in the handler on each call.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

RDS Proxy keeps a pool of shared database connections, so many concurrent invocations reuse a small number of connections. The function scales without exhausting the database connection limit.
- A: Capping concurrency avoids the error, but extra invocations would be throttled, which the requirements do not allow.
- B: A cache can cut some reads, but writes and cache misses still open direct connections, so the errors continue at peak.
- D: Opening and closing a connection on every invocation adds latency and connection churn. At high concurrency there are still too many connections at once.
</details>

## Question #192

A Python AWS Lambda function handles about 300 requests each second. A trace shows that each invocation spends about 120 ms creating a boto3 client and downloading a 2 MB configuration file from Amazon S3, then about 30 ms on the actual work. The file changes once a day. Which solution will provide the BEST performance?

- **A.** Move the client creation and file download to init code outside the handler, with a daily refresh.
- **B.** Turn on provisioned concurrency, and keep creating the client and downloading the file in the handler.
- **C.** Raise the memory to 3,008 MB, and keep creating the client and downloading the file in the handler.
- **D.** Mount an Amazon EFS file system with the file, and keep creating the boto3 client in the handler.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** A

Code outside the handler runs once per execution environment, and later invocations reuse the client and the cached file. Each request then spends only the 30 ms of real work.
- B: Provisioned concurrency only speeds up initialization. The 120 ms of setup inside the handler would still run on every invocation.
- C: More memory gives more CPU, but the function still repeats the client setup and the S3 download on every request.
- D: Reading from EFS still happens on every invocation, and the client is still created each time.
</details>

## Question #193

A CPU-bound AWS Lambda function resizes images. It has 256 MB of memory, uses about 140 MB at most, and has a p95 duration of 9 seconds. The developer must reduce the duration without changing code. Which solution will provide the BEST performance?

- **A.** Turn on provisioned concurrency for the function's alias.
- **B.** Raise the ephemeral storage of the function to 10,240 MB.
- **C.** Raise the function timeout and keep the memory at 256 MB.
- **D.** Raise the memory setting, which also raises CPU power.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** D

Lambda allocates CPU power in proportion to memory, so a CPU-bound function runs faster with a higher memory setting even if it does not need the memory itself.
- A: Provisioned concurrency removes cold starts, but each warm invocation still takes 9 seconds of CPU work.
- B: Ephemeral storage is disk space in /tmp. It does not add CPU power.
- C: A longer timeout lets the function run longer. It does not make it run faster.
</details>

## Question #194

A media company runs an AWS Lambda function millions of times each day. The function uses Python with pure-Python libraries and no native binaries built for x86_64. Its memory setting has already been tuned. The company wants to lower the cost without changing the function logic. Which solution will meet these requirements MOST cost-effectively?

- **A.** Double the memory to cut the billed duration per run.
- **B.** Change the function's architecture to arm64 and rebuild the package.
- **C.** Move the libraries into a Lambda layer.
- **D.** Package the function as a container image, not a .zip file.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Functions on arm64 (AWS Graviton) get better price performance than x86_64. Pure-Python code runs on arm64 without changes, so the company only rebuilds the package.
- A: The memory is already tuned to the best cost point, so doubling it would raise the cost of each invocation instead of lowering it.
- C: Layers change how code is packaged and shared. They do not change the compute price.
- D: The packaging format does not change the price of compute time.
</details>

## Question #195

An application on Amazon EC2 calls ReceiveMessage on an Amazon SQS queue in a tight loop. Most responses are empty, and each returns at most one message. The developer must cut the number of SQS requests. Which combination of steps will meet these requirements? (Select TWO.)

- **A.** Set the SQS queue's delivery delay to 15 minutes.
- **B.** Set a 12-hour visibility timeout to prevent repeated receives.
- **C.** Set WaitTimeSeconds to 20 on each ReceiveMessage call.
- **D.** Set MaxNumberOfMessages to 10 and delete with DeleteMessageBatch.
- **E.** Replace the SQS standard queue with a FIFO queue.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C, D

- A: A delivery delay holds new messages before consumers can see them. The loop would still make the same number of empty calls.
- B: The visibility timeout controls how long a received message stays hidden. It does not reduce empty responses.
- C (correct): With a wait time above 0, SQS uses long polling and holds the request until a message arrives or 20 seconds pass. That removes most empty responses.
- D (correct): Receiving up to 10 messages per call and deleting them in batches cuts both receive and delete requests by up to ten times.
- E: FIFO queues add ordering and deduplication. They do not reduce empty responses on their own.
</details>

## Question #196

An ecommerce application publishes order events to one Amazon SNS topic. Each message has an eventType message attribute, such as OrderPlaced or OrderShipped. Three Amazon SQS queues subscribe to the topic, and the AWS Lambda function behind each queue discards most of the messages it receives. About 80% of the invocations end without doing any work. Each queue must receive only the event types that its function handles. The publisher code must not change. Which solution will meet these requirements?

- **A.** Turn on raw message delivery for each SNS subscription, and check the eventType attribute in each function.
- **B.** Create one SNS topic for each event type, and subscribe each queue to the topics that it needs to receive.
- **C.** Add a filter policy to each SNS subscription to allow only the eventType values that the queue's function handles.
- **D.** Add filter criteria to each Lambda event source mapping that match the eventType values that its function handles.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

A filter policy on a subscription makes SNS deliver only messages whose attributes match. Each queue receives only its event types, and the publisher keeps sending to the same topic.
- A: Raw delivery changes the message format, not which messages are delivered. Every queue still receives every event.
- B: Separate topics would work only if the publisher sent each event to a different topic, which needs a code change.
- D: Event source mapping filters reduce function invocations, but SNS still delivers every message to every queue.
</details>

## Question #197

A matchmaking service on Amazon ECS reads the same player profiles from an Amazon DynamoDB table thousands of times each second. Eventually consistent reads are fine. Latency must drop to microseconds with minimal code changes. Which solution will provide the LOWEST latency?

- **A.** Use strongly consistent reads and raise the table's provisioned read capacity.
- **B.** Point the DynamoDB client at a DynamoDB Accelerator (DAX) cluster.
- **C.** Add ElastiCache for Valkey with cache-aside logic on each read.
- **D.** Read from a global tables replica in another Region.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

DAX is an in-memory cache that is API-compatible with DynamoDB, so the service only switches clients. It cuts eventually consistent reads from single-digit milliseconds to microseconds.
- A: Strongly consistent reads are not faster, and more capacity does not lower per-request latency below DynamoDB's normal milliseconds.
- C: ElastiCache can serve fast reads, but the service would need new cache-aside code for every read path, which breaks the minimal-change requirement.
- D: A replica in another Region helps users who are far away. Reads from it still take milliseconds.
</details>

## Question #198

A retailer serves its product catalog API through Amazon CloudFront to users across North America and Europe. The origin returns different content only for the page and lang query string parameters, and its responses carry a Cache-Control max-age of 300 seconds. Last week, the marketing team started adding utm_source, utm_campaign, and gclid parameters to links. Since then, the distribution's CacheHitRate has dropped from 90% to 35%, and origin traffic has doubled. The TTL settings and the origin have not changed. What is the MOST likely cause of this issue?

- **A.** The origin request policy forwards all query strings to the origin. CloudFront stores a separate copy for each value that it forwards.
- **B.** The cache policy has a minimum TTL of 0. CloudFront revalidates each object with the origin on every request that it receives.
- **C.** The cache policy includes all query strings in the cache key. Every tracking value creates a separate cache entry for the same content.
- **D.** The distribution does not use Origin Shield. Every edge location sends its own requests to the origin for the same objects.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** C

When every query string is in the cache key, each new tracking value makes a separate cache entry for the same content. A cache policy that includes only page and lang restores the hit ratio.
- A: An origin request policy controls what CloudFront sends to the origin. Values in it are not part of the cache key, so it does not split the cache.
- B: The TTL settings did not change, so they cannot explain why the hit ratio dropped last week.
- D: Origin Shield can reduce origin load, but its absence does not explain a sudden drop that started with the new link parameters.
</details>

## Question #199

The duration of an AWS Lambda function grows over the life of each execution environment. The developer suspects a memory leak or CPU saturation and needs CPU time, memory, and network use per invocation with minimal setup. Which solution will meet these requirements?

- **A.** Query REPORT lines in Logs Insights for CPU and network use.
- **B.** Turn on CloudWatch Lambda Insights for the function.
- **C.** Turn on CloudWatch Container Insights and filter by function name.
- **D.** Turn on active tracing and review the segment durations.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Lambda Insights uses a Lambda extension that collects system-level metrics such as CPU time, memory, disk, and network for every invocation. Turning it on is a configuration change.
- A: REPORT lines contain duration and maximum memory used, but not CPU time or network bytes.
- C: Container Insights monitors container workloads on Amazon ECS and Amazon EKS. It does not collect Lambda metrics.
- D: Traces show where time is spent across calls. They do not report CPU time, memory use, or network use.
</details>

## Question #200

A team uses Kiro to write and review the Python handlers in the src/handlers/ folder of an AWS Lambda project. Kiro must check handler code against the team's performance rules: create SDK clients outside the handler, use BatchGetItem instead of GetItem calls in a loop, and use Query instead of Scan. The rules must be shared through the Git repository and loaded only when Kiro works on handler files. What should the developer do to meet these requirements?

- **A.** Add a steering file to ~/.kiro/steering/ on each developer's computer. Set inclusion to fileMatch and fileMatchPattern to src/handlers/**/*.py.
- **B.** Add a steering file to .kiro/steering/ in the repository. Set inclusion to fileMatch and fileMatchPattern to src/handlers/**/*.py in its front matter.
- **C.** Add a steering file to .kiro/steering/ in the repository. Set inclusion to always in its front matter, and name the handler folder in the first rule of the file.
- **D.** Add a steering file to .kiro/steering/ in the repository. Set inclusion to manual in its front matter, and reference the file in chat when needed.

<details>
<summary>Solution</summary>

<br>

**Correct Answer:** B

Workspace steering in .kiro/steering/ is committed with the project, so the team shares it. With fileMatch inclusion, Kiro loads the rules only when it works with files that match the handler pattern.
- A: Global steering applies to all workspaces on one computer and is not shared through the repository, so each developer would keep a separate copy.
- C: An always-included steering file loads into every interaction, not only when Kiro works on handlers. Naming a folder in the text does not change when it loads.
- D: Manual inclusion loads the file only when someone references it. Kiro would not apply the rules on its own when it works on handlers.
</details>
