Ben Harteis and Bachir Aoude

# Project Overview
Bachir Aoude and Ben Harteis built a serverless web application that allows users to upload images of shopping lists and automatically extract the written items using Amazon Textract. Users can visit the website, upload an image to the inbox, click process, and watch their shopping list items appear in a results table in real time without ever refreshing the page.

The application is built entirely on AWS using SAM (Serverless Application Model) with all infrastructure defined as code. It uses API Gateway to route requests across eight Lambda functions, two S3 buckets for storing the frontend and uploaded images, two DynamoDB tables for tracking job status and storing extracted results, and a Step Functions state machine that coordinates a three stage pipeline of fetching the image, calling Textract, and saving the results. All resources are encrypted, access controlled through IAM LabRole, and monitored through CloudWatch Logs.

The project uses Azure DevOps for tracking work items and GitHub for version control and collaboration. Deployment to AWS is handled manually using SAM CLI commands due to the constraints of the AWS Academy Learner Lab environment, which requires refreshing credentials and redeploying the stack each session. The serverless pay-as-you-go model ensures the application only incurs costs when actively used, making it both scalable and cost efficient for a student project environment.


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
![Devops board](images/devops2.png)



## Well Architected Questions

Question 1 (Operational Excellence)

Ben: The web service demonstrates operational excellence by automating infrastructure and workflows through AWS SAM and event-driven architecture, reducing the need for manual intervention and constant monitoring. All resources are defined as code, allowing consistent and repeatable deployments, while API Gateway, Lambda, and Step Functions automatically handle incoming requests. Daily operations are supported through built-in observability using CloudWatch Logs, which provide visibility into application behavior and simplify debugging.

Bachir: From my experience working on this project, operational excellence showed up in how we structured everything from the start. Instead of manually creating AWS resources one by one through the console, we defined everything in a single SAM template file so anyone on the team could deploy the exact same infrastructure with one command. When something broke, CloudWatch Logs told us exactly which Lambda failed and why, which saved us hours of guessing. Working with Azure DevOps to track our user stories also kept us organized and made it easy to see what was done and what still needed work.

Question 2 (Security IAM)

Ben: The web service demonstrates strong security practices across IAM, data protection, and infrastructure protection. IAM security is handled through the use of a dedicated LabRoleArn that is consistently applied to all Lambda functions and the Step Functions state machine. Data protection is enforced through S3 bucket encryption using AWS KMS (aws:kms) for all buckets. They also have policies that explicitly deny unencrypted requests. Infrastructure protection is strengthened by S3 Public Access Block settings, restricting public exposure of buckets, and by using managed services like Lambda, DynamoDB, and API Gateway, which reduce the level of vulnerability thanks to Amazon's hardware management.

Bachir: Security was built into the project from the beginning rather than added as an afterthought. Every S3 bucket is encrypted using AWS KMS and has public access completely blocked, meaning no one can accidentally expose user uploaded images to the internet. All Lambda functions and the Step Functions state machine use a single IAM LabRole instead of giving each service its own open permissions, which limits what each part of the system can actually do. API Gateway also acts as the only public entry point, so none of our backend services are directly exposed to the internet.

Question 3 (Reliability)

Ben: The web service achieves reliability through a distributed, serverless design that breaks the traditional on premise approach into components. Separated API Gateway, Lambda, S3, DynamoDB, and Step Functions all allow each service to operate independently and scale or fail without impacting the entire system. The Step Functions state machine provides built-in recovery and fault tolerance by implementing multi-step workflows (FetchImage → CallTextract → SaveResults), where each step is tracked and can be retried or inspected if a failure occurs, reducing the risk of lost progress. Recovery planning is supported through durable storage in S3 and DynamoDB, ensuring that job state, uploaded data, and processed results persist even if compute components fail. Additionally, CloudWatch Logs make it easy to see where things failed and make the debugging process a hundred times easier.

Bachir: The application is reliable because each piece is independent of the others. If one Lambda function has an issue it does not bring down the entire application. The Step Functions state machine adds an extra layer of reliability for the image processing pipeline because each stage is tracked individually, so if something fails at the Textract step for example, we can see exactly where it stopped without losing the whole job. DynamoDB and S3 store all job state and uploaded files durably, meaning even if a Lambda crashes mid process the data is not lost and the job status can still be checked.

Question 4 (Performance Efficiency)

Ben: The web service demonstrates performance efficiency by leveraging a fully serverless, event-driven architecture that automatically scales compute resources based on demand. AWS Lambda functions handle API requests and background processing without provisioning servers. Resources are only used when needed, and the API Gateway efficiently routes incoming traffic to the appropriate services. The Step Functions workflow optimizes performance by coordinating asynchronous processing stages like our image fetching, Textract processing, and result storage. Using S3 for storage and DynamoDB further supports the efficiency with fast load/store times and automatic scaling.

Bachir: Performance efficiency in our project comes from only using resources exactly when they are needed. Lambda functions spin up instantly when a request comes in and shut down immediately after, so there is no idle server sitting around wasting compute. The Step Functions state machine handles the heavy image processing asynchronously in the background while the frontend polls for updates every two seconds, which keeps the user experience smooth without blocking or freezing the page. DynamoDB with pay per request billing also scales automatically with zero configuration no matter how many jobs are running at the same time.

Question 5 (Cost Optimization)

Ben: The web service optimizes cost primarily by using serverless and managed AWS services that follow a pay-as-you-go model, meaning you only pay for actual usage and not the unused resources you would have with on premise hardware. Lambda functions, API Gateway, Step Functions, and DynamoDB (PAY_PER_REQUEST) all scale automatically and avoid costs from always-on servers, which significantly reduces baseline expenses. Storage costs are concentrated in S3 buckets which are cheap. Eventually, we could save even more money on storage costs by implementing a more involved lifecycle process with s3 Glacier and a better deletion policy. CloudWatch Logs do incur ongoing storage costs, especially with multiple Lambda log groups, but retention is only set to one day, which helps control long-term logging expenses. Overall, money is primarily spent on request-driven compute, API calls, and storage, while savings come from avoiding provisioned servers, using autoscaling services, and limiting log retention and infrastructure overhead.

Bachir: Because the entire application is serverless we only pay for what we actually use. During development and testing when no one is actively using the app the cost is essentially zero since Lambda, API Gateway, and Step Functions all charge per request rather than per hour. Both DynamoDB tables use pay per request billing which means there is no minimum cost just for having them exist. We also set CloudWatch log retention to only one day which prevents log storage from quietly building up costs over time. The biggest cost saving overall is simply not having any servers running 24 hours a day, which is what would happen with a traditional on premise or EC2 based deployment.

TCO Quote

[View Full AWS Cost](https://calculator.aws/#/estimate?id=3181bff8035e12d0f7b72f34dc8644a50a203599)
Estimated monthly cost for light usage: ~3.36 USD

@import "./template.yaml"


## Website
![Website](images/site.png)




