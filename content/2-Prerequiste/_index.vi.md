---
title : "Các bước chuẩn bị"
date: "2025-06-14"
weight : 2 
chapter : false
pre : " <b> 2. </b> "
---

##  Mục tiêu phần này
Trong phần này, chúng ta sẽ tiến hành thiết lập các dịch vụ cần thiết để triển khai hệ thống **DLP trên AWS**, bao gồm các thành phần như: S3, Lambda, SNS, IAM Role, CloudWatch, EC2, VPC và VPC Flow Logs.

Hệ thống giúp phát hiện và xử lý dữ liệu nhạy cảm khi người dùng tải lên thông qua S3 Bucket. Nếu phát hiện dữ liệu vi phạm, Lambda sẽ tự động xoá và gửi cảnh báo qua SNS.

###  Danh sách các bước thực hiện:
- Tạo  VPC và SG
- Tạo EC2
- Tạo S3 Buckets
- Bật VPC Flow Logs (tuỳ chọn)
- Tạo IAM Role cho Lambda
- Tạo Lambda Function xử lý dữ liệu
- Tạo SNS Topic gửi cảnh báo
- Bật CloudWatch Logs 
 

{{% notice info %}}
 Bạn cần có tài khoản AWS với quyền admin hoặc tối thiểu để thao tác với IAM, S3, Lambda, SNS, CloudWatch và VPC.
{{% /notice %}}