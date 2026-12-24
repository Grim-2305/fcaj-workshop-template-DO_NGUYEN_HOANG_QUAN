---
title: "Blog 1"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

# Deploying a Unity WebGL Game to AWS Using Amazon S3 and CloudFront



1. Introduction <br>
During game development, deploying a game to the web allows players to experience it directly through a browser without installing an application. Unity supports this through its WebGL platform. <br>
However, after building a WebGL project, developers need a solution to store and distribute game files over the Internet.<br>
In this article, I will present the process of deploying a Unity WebGL Game to AWS using two main services: Amazon S3 and Amazon CloudFront.
<br>
2. Architecture Overview <br>
Two AWS services play the main roles in this system: <br>
* Amazon S3: An object storage service provided by AWS that allows users to store and retrieve data over the Internet. It can store Unity WebGL Build files such as HTML, JavaScript, WebAssembly, and game assets.
* Amazon CloudFront: Acts as a Content Delivery Network (CDN), helping distribute content to users through its global network of Edge Locations, while also supporting HTTPS and caching. <br>
In addition, the system uses Origin Access Control (OAC) to allow CloudFront to access the S3 Bucket without making all stored data publicly accessible.
<br>
3. Deployment Process<br>
Step 1: Build the Unity WebGL Project<br>
The first step is to prepare the Unity project for browser deployment. <br>
The process includes:<br>
* Open the project in Unity Editor.
* Navigate to File → Build Profiles (or Build Settings, depending on the Unity version).
* Select the WebGL platform.
* Switch platforms if necessary.
* Review and configure the settings in Player Settings.
* Build the project. <br>
After the build is complete, Unity generates the required files, such as index.html, JavaScript, and WebAssembly.<br>
Step 2: Create and Configure an S3 Bucket<br>
Create an S3 Bucket on AWS and keep the Block Public Access option enabled to restrict public access. Then, upload all files from the WebGL Build to the Bucket while maintaining the original folder structure.<br>
Step 3: Set Up CloudFront<br>
Create a CloudFront Distribution and select the S3 Bucket as the Origin. Next, configure Origin Access Control (OAC), allowing CloudFront to retrieve data from S3 through the Bucket Policy.<br>
Step 4: Configure the Default Root Object<br>
Set index.html as the Default Root Object so that when users access the CloudFront URL, the system automatically loads the game's startup page.<br>
Step 5: Test the Deployment<br>
Once the Distribution status changes to Enabled, access the CloudFront URL to test the game. Also, check the S3 access permissions and ensure that all WebGL resources can be loaded correctly.<br>
4. Challenges and Lessons Learned<br>
* AccessDenied Error When Accessing CloudFront<br>
Initially, accessing the CloudFront Distribution URL directly resulted in an AccessDenied error.<br>
However, adding /index.html to the URL allowed the website to work normally.<br>
The cause was that the Default Root Object had not been configured. After setting its value to index.html, users could access the game through the root URL of the Distribution.
* Understanding S3 Permissions and OAC<br>
An important lesson was that uploading files to S3 does not mean that those files automatically become publicly accessible.<br>
The Bucket Policy and CloudFront OAC must be configured correctly so that CloudFront can retrieve the required data without enabling public access to the entire Bucket.
* Understanding How CloudFront Caching Works <br>
CloudFront does not necessarily retrieve data from S3 for every request.<br>
Its caching mechanism improves content delivery performance, but it also means that changes made after updating files may not appear immediately.<br>
Therefore, understanding how to use Cache Invalidation is necessary when deploying new game versions.
<br>
5. Conclusion<br>
Through this project, I applied my knowledge of Amazon S3, CloudFront, OAC, and access management to deploy a Unity WebGL Game on AWS.<br>
The overall workflow is:<br>
Unity WebGL → Amazon S3 → Amazon CloudFront → Players (Web Users).<br>
This is also a foundational step toward building a Multiplayer Web Game using AWS services. In the next phase, the system can be extended with Amazon EC2 to deploy a Dedicated Server, manage connections, and handle real-time communication between players.
<br>
6. References<br>
* Unity – WebGL Deployment Documentation<br>
https://docs.unity.com/en-us/engine/6000.5/manual/platform-specific/webgl/building-distribution/deploying
* AWS – Amazon S3 Documentation<br>
https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html
* AWS – CloudFront Documentation<br>
https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Introduction.html
* AWS – Origin Access Control<br>
https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html
* AWS – CloudFront Cache Invalidation<br>
https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Invalidation.html

![Images 1:](/images/3-Blogs/BLOG-case1.draw.io.png)

![Images 2:](/images/3-Blogs/BLOG-case2.draw.io.png)

![IoT Weather Station Architecture](/images/2-Proposal/edge_architecture.jpeg)

Article Link: https://www.facebook.com/groups/awsstudygroupfcj/posts/2381360039295621