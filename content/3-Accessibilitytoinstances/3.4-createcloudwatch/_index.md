---
title: "Create CloudWatch"
date: "2025-06-14"
weight: 4
chapter: false
pre: " <b> 3.4. </b> "
---

1. Access **CloudWatch**  
+ Check the **Log Group** section  
+ If you see a file like the one in the image, then it's working correctly  
+ If not, try uploading a file to S3 to trigger logs or verify the **Region** setting  
![SNS](/images/3.connect/log1.png)

2. Upload a file to S3  
+ **Note: Make sure the EC2-Client has the appropriate permissions**  
+ After a successful upload, return to **Log Group** to verify that logs are being recorded  
![SNS](/images/3.connect/log2.png)

3. Once you're in the **Log Group**  
+ Check the most recent logs  
![SNS](/images/3.connect/log3.png)

4. Click the latest log to view the detailed log entry  
+ This confirms that log recording is working successfully  
![SNS](/images/3.connect/log4.png)
