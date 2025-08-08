---
title: "Create S3 and VPC Flow Logs"
date: "2025-06-14"
weight: 2
chapter: false
pre: "<b> 2.2 </b>"
---

#### Create S3 Buckets for the **DLP Lab**

1. Go to the [Amazon S3 Console](https://console.aws.amazon.com/s3/home)  
   + Click **Create bucket**.

![S3](/images/2.prerequisite/s3-1.png)

2. On the **Create bucket** screen:  
   + In the **Bucket name** field, enter **dlp-s3-317**.  
   + Leave all other settings as default.  
   + Scroll down and click **Create bucket**.  
   + **Repeat the steps above to create a second bucket for file uploads**.  
   + Now you should have **two S3 buckets**:  
     - One **upload bucket** for receiving uploaded files  
     - One **main bucket** where valid files will be stored if no sensitive data is found.

![S3](/images/2.prerequisite/s3-2.png)

3. After successfully creating the buckets:  
   + Select a bucket and click **Copy ARN**.

![S3](/images/2.prerequisite/s3-4.png)

4. Go back to the **VPC Dashboard** and select the VPC you created earlier.  
   + Then choose **Flow Logs**.  
   + Click **Create Flow Log**.

![S3](/images/2.prerequisite/vpc-5.png)  
![S3](/images/2.prerequisite/vpc-6.png)

5. On the **Create VPC Flow Log** screen:  
   + In the **Name** field, enter a name for your flow log.  
   + Under **Filter**, select **All**.  
   + Under **Maximum aggregation interval**, choose **10 minutes**.

![S3](/images/2.prerequisite/vpc-flow-1.png)

6. In the **Destination** section, select **S3 bucket**.  
   + Paste the **ARN** of the **dlp-s3-317** bucket into the ARN field.

![S3](/images/2.prerequisite/vpc-flow-2.png)

7. After completing the above steps:  
   + Go back to the **S3 console** and select the **S3-upload** bucket.  
   + Create an **Event notification**:  
     - Set a name for the event  
     - Leave **Prefix** blank  
     - For **Suffix**, enter **.txt**  
     - Under **Event type**, select **PUT**

![S3](/images/2.prerequisite/s3.png)
