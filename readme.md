Ben Harteis and Bachir Aoude

# Project Overview


```mermaid
graph TD
    User[User browser] --> APIG[API Gateway\nPublic entry point]

    APIG -->|GET /| L0[Lambda\nFetch and return index.html]

    APIG -->|GET POST DELETE /api/inbox| LInbox[Lambda\nManage S3 inbox files]

    APIG -->|POST /api/submit| startExecution
    APIG -->|GET /api/jobs/jobId| LPoll[Lambda\nPoll job status]

    APIG -->|GET DELETE /api/records| LRecords[Lambda\nFetch and delete results]

    L0 --> S3Web[S3 Bucket\nindex.html, JS, CSS]

    LInbox --> S3Store[S3 Bucket\nInbox images]
    LSubmit -->|startExecution| SF
    LPoll --> DDB[DynamoDB\nJob state]
    LRecords --> Aurora[Aurora RDS\nResults]

    subgraph Serverless[Serverless Domain]
        SF[Step Functions State Machine]

        SF --> L1[Lambda\nFetch image from S3]
        SF --> L2[Lambda\nCall Textract]
        SF --> L3[Lambda\nSave Results]

        L2 --> Textract[Amazon Textract\nReplaces Bedrock]
    end

    L1 --> S3Store
    L3 --> Aurora
    L3 -.-> DDB

    CW[CloudWatch] -.-> SF
```




## Devops
![Devops board](images/devops.png)



## Well Architected Questions

Question 1 (Operational Excellence)

Ben:
The web service demonstrates operational excellence by automating infrastructure and workflows through AWS SAM and event-driven architecture, reducing the need for manual intervention and constant monitoring. All resources are defined as code, allowing consistent and repeatable deployments, while API Gateway, Lambda, and Step Functions automatically handle incoming requests. Daily operations are supported through built-in observability using CloudWatch Logs, which provide visibility into application behavior and simplify debugging.

Bachir:

Question 2 (Security IAM)

Ben:
The web service demonstrates strong security practices across IAM, data protection, and infrastructure protection. IAM security is handled through the use of a dedicated LabRoleArn that is consistently applied to all Lambda functions and the Step Functions state machine. Data protection is enforced through S3 bucket encryption using AWS KMS (aws:kms) for all buckets. They also have policies that explicitly deny unencrypted requests. Infrastructure protection is strengthened by S3 Public Access Block settings, restricting public exposure of buckets, and by using managed services like Lambda, DynamoDB, and API Gateway, which reduce the level of vulnerability thanks to Amazon's hardware management.

Bachir:

Question 3 (Reliability)

Ben:
The web service achieves reliability through a distributed, serverless design that breaks the traditional on premise approach into components. Separated API Gateway, Lambda, S3, DynamoDB, and Step Functions all allow each service to operate independently and scale or fail without impacting the entire system. The Step Functions state machine provides built-in recovery and fault tolerance by implementing multi-step workflows (FetchImage → CallTextract → SaveResults), where each step is tracked and can be retried or inspected if a failure occurs, reducing the risk of lost progress. Recovery planning is supported through durable storage in S3 and DynamoDB, ensuring that job state, uploaded data, and processed results persist even if compute components fail. Additionally, CloudWatch Logs make it easy to see where things failed and make the debugging process a hundred times easier.
Bachir:

Question 4 (Performance Efficiency)

Ben:
The web service demonstrates performance efficiency by leveraging a fully serverless, event-driven architecture that automatically scales compute resources based on demand. AWS Lambda functions handle API requests and background processing without provisioning servers. Resources are only used when needed, and the API Gateway efficiently routes incoming traffic to the appropriate services. The Step Functions workflow optimizes performance by coordinating asynchronous processing stages like our image fetching, Textract processing, and result storage. Using S3 for storage and DynamoDB  further supports the efficiency with fast load/store times and automatic scaling.

Bachir:

Question 5 (Cost Optimization)

Ben:
The web service optimizes cost primarily by using serverless and managed AWS services that follow a pay-as-you-go model, meaning you only pay for actual usage and not the unused resources you would have with on premise hardware. Lambda functions, API Gateway, Step Functions, and DynamoDB (PAY_PER_REQUEST) all scale automatically and avoid costs from always-on servers, which significantly reduces baseline expenses. Storage costs are concentrated in S3 buckets which are cheap. Eventually, we could save even more money on storage costs by implementing a more involved lifecycle process with s3 Glacier and a better deletion policy. CloudWatch Logs do incur ongoing storage costs, especially with multiple Lambda log groups, but retention is only set to one day, which helps control long-term logging expenses. Overall, money is primarily spent on request-driven compute, API calls, and storage, while savings come from avoiding provisioned servers, using autoscaling services, and limiting log retention and infrastructure overhead.
Bachir:



## TCO Quote




@import "./template.yaml"

## Website
![Website](images/site.png)




