---
title: "Create SNS"
date: "2025-06-14"
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

1. Search for **Amazon Simple Notification Service**  
+ Click **Create Topic**  
![SNS](/images/3.connect/sns1.png)

2. On the Create Topic page:  
+ Select **Standard**  
+ In the **Name** field, enter: `DLP-test`  
+ In the **Display name** field, enter: `Cảnh báo DLP` (DLP Alert)  
+ Finally, click **Create Topic**  
![SNS](/images/3.connect/sns-2.png)

3. Next, create a **subscription**  
+ On the page after successfully creating the topic  
+ Click **Subscriptions**, then click **Create subscription**  
![SNS](/images/3.connect/sns-3.png)

4. In this step:  
+ In the **Topic ARN** field, select the ARN of the topic you just created  
+ For **Protocol**, choose **Email**  
+ In **Endpoint**, enter the email address you want to receive notifications  
+ Then click **Create subscription**  
![SNS](/images/3.connect/sns-4.png)

5. You will now receive a confirmation email  
+ Click the confirmation link in the email  
+ After clicking, you will receive a success notification  
![SNS](/images/3.connect/sns-5.png)  
![SNS](/images/3.connect/sns7.png)

6. The interface after successful confirmation:  
![SNS](/images/3.connect/7.png)
