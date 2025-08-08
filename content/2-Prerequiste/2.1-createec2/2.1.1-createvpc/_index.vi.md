---
title : "Tạo VPC "
date: "2025-06-14"
weight : 1 
chapter : false
pre : " <b> 2.1.1 </b> "
---

#### Tạo VPC **Lab VPC**
1. Truy cập [VPC service management console](https://console.aws.amazon.com/vpc/home)
   + Chọn **Your VPC**.
   + Chọn **Create VPC**.

![VPC](/images/2.prerequisite/vpc.png)

2. Tại trang giao diện **Create VPC**.
   + Tại Mục **Resources to create** tích vào ô **VPC and more**.
   + Tại ô **Name tag**, điền **DLP-VPC**.
   + Tại ô **IPv4 CIDR**, điền: **10.0.0.0/16**.
   + Những thứ khác để mặc định.
   
![VPC](/images/2.prerequisite/vpc-1.png)
3. Chọn **Create VPC**.

![VPC](/images/2.prerequisite/vpc-2.png)

4. Tạo VPC thành công.

![VPC](/images/2.prerequisite/vpc-2.1.png)

5. Setting các Subnet
+ Vào Subnet của VPC.
+ Chọn **Subnet Public** .
+ Chọn **Edit subnet setting**.

![VPC](/images/2.prerequisite/vpc-3.png)

5. Bặt **Enable auto-assign public Ipv4 address**
+ Chọn **Save**

![VPC](/images/2.prerequisite/vpc-4.png)
