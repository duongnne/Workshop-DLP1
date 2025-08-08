---
title: "Create Public Linux EC2"
date: "2025-06-14"
weight: 5
chapter: false
pre: "<b> 2.1.2 </b>"
---

1. Go to the [EC2 service management console](https://console.aws.amazon.com/ec2/v2/home)  
   + Select **Instances**.  
   + Click **Launch instances**.

![EC2](/images/2.prerequisite/ec2.png)

2. On the **Launch an instance** page:  
   + In the **Name and tags** section, enter **DLP-Client**.  
   + Under **Application and OS Images (Amazon Machine Image)**, select **Amazon Linux**.

![EC2](/images/2.prerequisite/ec2-1.png)

3. Under **Instance type**:  
   + Select **t2.micro**.  
   + In the **Key pair name – required** section, click **Create new key pair**.

![EC2](/images/2.prerequisite/ec2-2.png)

4. On the **Create key pair** screen:  
   + Enter **Client-key** in the **Key pair name** field.  
   + Leave all other settings as default.  
   + Click **Create key pair**.

![EC2](/images/2.prerequisite/ec2-3.png)

5. Configure **Network settings**:  
   + Click **Edit**.  
   + For **VPC – required**, choose **DLP-VPC**.  
   + For **Subnet**, choose **project-subnet-public1-us-east-1a**.  
   + For **Firewall (security groups)**, select **Create security group**.  
   + Set the **Security group name** to **SG-client**.  
   + Then click **Launch instance**.

![EC2](/images/2.prerequisite/ec2-4.png)

6. Wait 5–10 minutes until the EC2 instance shows **2/2 checks** – indicating successful launch.

![EC2](/images/2.prerequisite/ec2-6.png)
