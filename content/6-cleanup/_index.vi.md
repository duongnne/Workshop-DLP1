---
title : "Dọn dẹp tài nguyên DLP"
date : "2025-06-14"
weight : 5
chapter : false
pre : "<b> 5. </b>"
---

Sau khi hoàn tất bài lab triển khai **Hệ thống DLP (Data Loss Prevention)** trên AWS, bạn cần thực hiện dọn dẹp tài nguyên để tránh phát sinh chi phí không cần thiết.

---

###  Xóa EC2 Instance (nếu có sử dụng client EC2 để upload file)

1. Truy cập [giao diện quản trị dịch vụ EC2](https://console.aws.amazon.com/ec2/v2/home).
2. Chọn **Instances**, đánh dấu instance client (nếu có).
3. Chọn **Instance state** > **Terminate instance** > **Xác nhận Terminate**.
4. Xoá **Security Group**
![Delete](/images/6.clean/1.png)
![Delete](/images/6.clean/4.png)

### Xoá VPC
1. Truy cập [VPC Console](https://console.aws.amazon.com/vpc/home).
2. Chọn **Your VPCs** từ menu bên trái.
3. Chọn VPC bạn đã tạo cho hệ thống DLP (ví dụ tên là `DLP-VPC`).
4. Chọn **Actions** > **Delete VPC**.
5. Nhấn **Delete VPC** để xác nhận.

![Delete](/images/6.clean/2.png)
![Delete](/images/6.clean/3.png)
---



###  Xóa Lambda Function

1. Truy cập [giao diện AWS Lambda](https://console.aws.amazon.com/lambda/).
2. Tìm function có tên `DLP-lamb`.
3. Chọn function > **Actions** > **Delete** > xác nhận.
![Delete](/images/6.clean/7.png)
---

###  Xóa SNS Topic & Subscription

1. Truy cập [SNS Console](https://console.aws.amazon.com/sns/).
2. Chọn **Topics** > chọn topic `DLP-Alert-Topic`.
3. Chọn **Delete** topic.
> Nếu bạn có tạo email subscription, hãy xóa cả phần subscription trước nếu không xóa được topic.
![Delete](/images/6.clean/9.png)

---

###  Xoá CloudWatch Logs
1. Truy cập [CloudWatch Logs](https://console.aws.amazon.com/cloudwatch/home#logsV2).
2. Chọn Log Group `/aws/lambda/DLP-lamb` và `/aws/cloudtrail/DLP` > **Actions** > **Delete log group**.
![Delete](/images/6.clean/8.png)
---

###  Xóa S3 Buckets

1. Truy cập [S3 Console](https://s3.console.aws.amazon.com/s3/home).
2. Lần lượt xóa các bucket:
   - `dlp-upload-staging`
   - `dlp-s3-307` (bucket chính)
   - Các bucket lưu session logs nếu có
>  Lưu ý: Bạn cần **Empty** bucket trước khi xóa hoàn toàn.
![Delete](/images/6.clean/5.png)

---

###  Xóa IAM Role

1. Truy cập [IAM Console](https://console.aws.amazon.com/iamv2/home#/roles).
2. Tìm role tên `DLP-lamb-role-xxxxx`.
3. Chọn role > **Delete** > xác nhận tên role.
![Delete](/images/6.clean/6.png)

---


