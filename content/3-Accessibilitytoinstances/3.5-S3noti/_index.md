---
title: "Configure Event Notification for S3"
date: "2025-06-14"
weight: 5
chapter: false
pre: " <b> 3.5. </b> "
---

1. Access the **S3** bucket used for user uploads (e.g., `dlp-upload-staging`)  
+ Click on the created S3 bucket  
+ Navigate to the **Properties** tab  
+ Scroll down to the **Event notifications** section  
+ Click **Create event notification**

![S3 Event](/images/3.connect/s3-en1.png)

2. Enter a name for the notification, e.g., `TriggerDLPScan`  
+ Choose **Event types**: `PUT`  
+ In the **Suffix** field, enter: `.txt, .gz, .log, .pdf`  
+ Choose **Destination type**: `Lambda function`  
+ Select the Lambda function: `DLP-lamb`  
+ Click **Save changes**

![S3 Event](/images/3.connect/S3-En.png)  
![S3 Event](/images/3.connect/S3-en2.png)

3. Test by uploading a `.txt`, `.gz`, or `.log` file containing sensitive keywords (e.g., `password`, `gmail.com`)  
+ Go to **CloudWatch Logs** to verify whether the Lambda function was triggered  
+ If configured correctly, the Lambda function will:  
    - Detect sensitive content  
    - Send alerts via SNS  
    - Move the file to the quarantine folder (`quarantine/`)  
    - Log the process to CloudWatch

![S3 Event](/images/3.connect/S3-en3.png)  
![S3 Event](/images/3.connect/S3-en4.png)
