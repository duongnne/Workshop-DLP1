---
title: "Create VPC"
date: "2025-06-14"
weight: 1
chapter: false
pre: "<b> 2.1.1 </b>"
---

#### Create a VPC named **Lab VPC**

1. Go to the [VPC service management console](https://console.aws.amazon.com/vpc/home)  
   + Select **Your VPCs**.  
   + Click **Create VPC**.

![VPC](/images/2.prerequisite/vpc.png)

2. On the **Create VPC** screen:  
   + Under **Resources to create**, check the **VPC and more** box.  
   + In the **Name tag** field, enter **DLP-VPC**.  
   + In the **IPv4 CIDR** field, enter: **10.0.0.0/16**.  
   + Leave other settings as default.

![VPC](/images/2.prerequisite/vpc-1.png)

3. Click **Create VPC**.

![VPC](/images/2.prerequisite/vpc-2.png)

4. VPC is successfully created.

![VPC](/images/2.prerequisite/vpc-2.1.png)

5. Configure Subnet settings:  
   + Navigate to the Subnets section under your VPC.  
   + Select the **Public Subnet**.  
   + Click **Edit subnet settings**.

![VPC](/images/2.prerequisite/vpc-3.png)

6. Enable **Auto-assign public IPv4 address**  
   + Click **Save**.

![VPC](/images/2.prerequisite/vpc-4.png)
