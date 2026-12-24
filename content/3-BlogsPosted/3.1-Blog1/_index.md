---
title: "Blog 1"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

# Deploying a Unity WebGL Game to AWS Using Amazon S3 and CloudFront



1. Introduction

During game development, deploying a game to the web allows players to experience it directly through a browser without installing an application. Unity supports this through its WebGL platform.

However, after building a WebGL project, developers need a solution to store and distribute game files over the Internet.

In this article, I will present the process of deploying a Unity WebGL game to AWS using two main services: Amazon S3 and Amazon CloudFront.

2. Architecture Overview

Two AWS services play the main roles in this architecture:

Amazon S3: An object storage service provided by AWS that allows users to store and retrieve data over the Internet. It can store Unity WebGL build files such as HTML, JavaScript, WebAssembly, and game assets.

Amazon CloudFront: A Content Delivery Network (CDN) that distributes content to users through its global network of Edge Locations. It also supports HTTPS and caching.

In addition, the system uses Origin Access Control (OAC) to allow CloudFront to access the S3 bucket without making all stored data publicly accessible.

3. Deployment Process

Step 1: Build the Unity WebGL Project

The first step is to prepare the Unity project for browser deployment.

The process includes:

Open the project in Unity Editor.

Navigate to File → Build Profiles (or Build Settings, depending on the Unity version).

Select the WebGL platform.

Switch platforms if necessary.

Review and configure the settings in Player Settings.

Build the project.

After the build is complete, Unity generates the required files, including index.html, JavaScript, and WebAssembly.

Step 2: Create and Configure an S3 Bucket

Create an S3 bucket in AWS and keep Block Public Access enabled to restrict public access.

Then, upload all files from the WebGL build to the bucket while maintaining the original folder structure.

Step 3: Set Up CloudFront

Create a CloudFront Distribution and select the S3 bucket as the Origin.

Next, configure Origin Access Control (OAC) to allow CloudFront to retrieve files from S3 through the bucket policy.

Step 4: Configure the Default Root Object

Set index.html as the Default Root Object so that when users access the CloudFront URL, the system automatically loads the game's startup page.

Step 5: Test the Deployment

Once the Distribution status becomes Enabled, access the CloudFront URL to test the game.

Also, verify S3 access permissions and ensure that all WebGL resources can be loaded correctly.

4. Challenges and Lessons Learned

• AccessDenied Error When Accessing CloudFront

Initially, accessing the CloudFront Distribution URL directly resulted in an AccessDenied error.

However, adding /index.html to the URL allowed the website to work correctly.

The cause was that the Default Root Object had not been configured. After setting its value to index.html, users could access the game directly through the Distribution's root URL.

• Understanding S3 Permissions and OAC

An important lesson was that uploading files to S3 does not automatically make them publicly accessible.

The Bucket Policy and CloudFront OAC must be configured correctly so that CloudFront can retrieve the required files without enabling public access to the entire bucket.

• Understanding How CloudFront Caching Works

CloudFront does not necessarily retrieve data from S3 for every request.

Its caching mechanism improves content delivery performance. However, this also means that changes made after updating files may not appear immediately.

Therefore, understanding how to use Cache Invalidation is important when deploying new game versions.

5. Conclusion

Through this project, I applied my knowledge of Amazon S3, CloudFront, OAC, and access management to deploy a Unity WebGL game on AWS.

The overall workflow is:

Unity WebGL → Amazon S3 → Amazon CloudFront → Players (Web Users)

This deployment also provides a foundation for building a multiplayer web game using AWS services.

In the next phase, the system can be extended with Amazon EC2 to host a Dedicated Server, manage connections, and handle real-time communication between players.

6. References

1.	Unity – WebGL Deployment Documentation
https://docs.unity.com/en-us/engine/6000.5/manual/platform-specific/webgl/building-distribution/deploying
2.	AWS – Amazon S3 Documentation
https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html
3.	AWS – CloudFront Documentation
https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Introduction.html
4.	AWS – Origin Access Control
https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html
5.	AWS – CloudFront Cache Invalidation
https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Invalidation.html

Link bài viết: https://www.facebook.com/groups/awsstudygroupfcj/posts/2381360039295621