---
title : "Tạo Public Linux EC2"
date: "2025-06-14"
weight : 5
chapter : false
pre : " <b> 2.1.2 </b> "
---

1. Truy cập [giao diện quản trị dịch vụ EC2](https://console.aws.amazon.com/ec2/v2/home)
  + Chọn **Instances**.
  + Chọn **Launch instances**.
  
![EC2](/images/2.prerequisite/ec2.png)

2. Tại trang **Launch an instance**.
  + Ở mục **Name and tags** điền **DLP-Client**.
  + Tại mục **Application and OS Images (Amazon Machine Image)**, Click chọn **Amazon Linux**.
  
![EC2](/images/2.prerequisite/ec2-1.png)

3. Tại mục **Instance type**.
 + Click chọn **t2.micro**.
 + Tại mục **Key pair name - required** chọn **Create new key pair**.
![EC2](/images/2.prerequisite/ec2-2.png)

4. Tại giao diện **Create key pair**.
  + **Key pair name** điền **Client-key**.
  + Còn lại để mặc định.
  + Nhấn **Create key pair**.

![EC2](/images/2.prerequisite/ec2-3.png)

5. Cấu hình **Network settings**.
  + Chọn **Edit**.
  + **VPC - required** chọn **DLP-VPC**.
  + **Subnet** chọn **project-subnet-public1-us-east-1a**.
  + **Firewall (security groups)** chọn **Create sercurity group**.
  + **security groups name** đặt tên **SG-client**.
  + Sau đó nhấn **Launch instance**.

![EC2](/images/2.prerequisite/ec2-4.png)

6. Đợi 5-10p các EC2 **2/2 checks** là khởi tạo thành công


![EC2](/images/2.prerequisite/ec2-6.png)
