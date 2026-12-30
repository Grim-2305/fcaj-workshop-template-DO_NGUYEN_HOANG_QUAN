---
title: "Blog 2"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 3.2. </b> "
---
# AWS ElastiCache: Is it mandatory when using DynamoDB?

### 1. Introduction
While planning and proposing AWS Services to be used for the workshop product, my team encountered a question that prompted discussion among team members. Specifically, it was about implementing AWS ElastiCache to DynamoDB for faster synchronization. Since the project is a simple 2D web-based multiplayer game, integrating this service can introduce unnecessary complexity and budget. </br>
Thus, the problem created three questions:
* What are DynamoDB and ElastiCache?
* When should we combine ElastiCache with DynamoDB?
* When should we not combine ElastiCache with DynamoDB? 

In the following sections, this blog will go through the introduction of these two services, their main features, and comparison before determining which scenarios should combine ElastiCache with DynamoDB.

### 2. What are DynamoDB and ElastiCache?
#### 2.1. DynamoDB
DynamoDB is a fully managed, serverless, and distributed NoSQL database service, having single-digit milliseconds performance at any scale. It is built to address the complexity of scaling and operations or relational databases. </br>
According to Amazon, whether customers have 10 or 100 million users using their website, the service can run at milliseconds latency.  Thus, it is suitable for applications such as e-commerce platforms and real-time data processing.

#### 2.2. ElastiCache
ElastiCache is a web service that is easy to set up, manage, and scale distributed in-memory data stores or cache environments in cloud networks. The primary goal of this service is to store frequent accessed data in memory to reduce database workloads and enhance application responsiveness.

### 3. Main Features
Before comparing both services side by side, we need to understand what the main functionalities of these two services are.
#### 3.1. DynamoDB
* **Data Persistence:** Store data reliably 
* **Data Consistency:** Supports eventually consistent reads and strongly consistent writes on tables and local secondary indexes.
* **Data Security & Access Control:** Provides encryptions at rest and integrates with AWS IAM (Identity and Access Management) to control access and protect sensitive data. 
* **Scalability:** Supports on-demand and provisioned capacity modes.
* **High Performance:** Delivers single-digit milliseconds latency.
* **High Availability and Disaster Recovery:** Automatically replicates table data across multiple Availability Zones and AWS Regions.
* **ACID Transactions:** Supports reliable and coordinated database operations.
* **Event-driven processing:** DynamoDB Streams captures item-level insertion, updates, and deletions. 
* **Other Service Integration:** Integrating with other services, such as AWS Lambda, databases can automatically respond to real-time changes.

#### 3.2. ElastiCache
* **In-Memory Data Caching:** Stores frequently accessed data for rapid retrievals.
* **Low latency:** Supports microsecond-level cache operations.
* **Database offloading:** Reduce repeated requests to databases.
* **Database integration:** Can be integrated with services, such as DynamoDB, RDS, and Aurora, to speed up performance.
* **Scalability:** Support serverless and node-based deployments.
* **High Availability** and automatic failover: Supports replications, data redundancy management, and configurations across multiple AZs
* **Advanced data structure:** Supports sorted sets, hashes and counters through Valkey and Redis OSS.
* **Cache expiration:** Support Time to Live (TTL) to manage cached data.
* **Memory Management:** Developers can specify eviction policies to 

### 4. When should ElastiCache be combined with DynamoDB?
#### 4.1. Key Differences
* **Primary Goal:**
    * DynamoDB: Persistent data storage
    * ElastiCache: In-memory caching and high-speed data processing
* **Storage mechanism:**
    * DynamoDB: Distributed and persistent storage
    * ElastiCache: Primarily memory-based storage
* **Performance:**
    * DynamoDB: Single-digit milliseconds latency
    * ElastiCache: Microseconds to sub-milliseconds latency
* **Data consistency:**
    * DynamoDB: Supports eventual and strong read consistency where applicable.
    * ElastiCache: Cached data may become outdated depending on caching strategies
* **Pricing model:**
    * DynamoDB: According to read/write requests or provisioned capacity, storage and additional features
    * ElastiCache: Based on node usage, processing consumption, or serverless storage.

#### 4.2. When should ElastiCache be combined with DynamoDB?
* **Read-intensive workload:** Applications repeatedly retrieve the same data, such as product catalogues.
* **Latency-sensitive applications:** Applications require faster response time than databases can handle.
* **Traffic spikes and hot keys:** Cached frequently requested items to reduce rapid database requests and potential throttle.
* **Specialized data processing:** Application requires real-time session management or counters.
* **Cost optimization:** A high cache hit rate may sufficiently reduce database read cost to outweigh its expenses.

#### 4.3. When should ElastiCache not be combined with DynamoDB?
* **Low database traffic:** DynamoDB alone provides sufficient performance.
* **Write-intensive workloads:** Frequently modified data may reduce caching effectiveness.
* **Low cache hit rate:** Infrequently reused data provides limited caching benefits
* **Strict data consistency requirements:** Applications requiring the latest data may need to be retrieved directly from databases.
* **Unnecessary costs and complexity:** Implementing a service without measurable benefits increases operational overhead.

### 5. Conclusion
DynamoDB and ElastiCache are two AWS services built to serve different but complementary purposes in modern cloud architecture. </br>
While DynamoDB provides scalable, reliable, and persistent NoSQL data storage, ElastiCache offers data retrieval speed and specialized in-memory processing. </br>
Combining these two services can significantly benefit applications that require intensive reading and very low latency. However, implementing both services at the same time is not always necessary. </br>
The final objective is not to use multiple services at once, but to design an effective system balancing performance, reliability, and sufficient budget. Therefore, workload characteristics, latency requirements, data consistency, forecast traffic, and budget should be considered and evaluated before combining these two services. 

### References
[What is AWS DynamoDB?](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Introduction.html) </br>
[What is AWS ElastiCache?](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/WhatIs.html ) </br>
[Amazon ElastiCache features.](https://aws.amazon.com/elasticache/features/) </br>
[Amazone DynamoDB features.](https://aws.amazon.com/dynamodb/features/) </br>
[DynamoDB Caching](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/ddb-caching.html) </br>
[How Dynamo Caching Works?](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/ddb-caching-how-it-works.html) </br>
[ElastiCache best practices and caching strategies.](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/BestPractices.html)</br>

### Images

![ElastiCache + DynamoDB (Cache hit)](/images/3-Blogs/Blog-2.1.png)

![ElastiCache + DynamoDB (Cache miss)](/images/3-Blogs/Blog-2.2.png)

### Posted Blog
https://www.facebook.com/groups/awsstudygroupfcj/posts/2380393219392303/