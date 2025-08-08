---
title : "DLP trên AWS"
date: "2025-06-14"
weight : 1 
chapter : false
---

# Triển khai hệ thống DLP trên AWS

### Tổng quan

Trong workshop này, bạn sẽ tìm hiểu cách xây dựng một hệ thống **Data Loss Prevention (DLP)** trên nền tảng **Amazon Web Services (AWS)**. Hệ thống có khả năng kiểm tra nội dung file tải lên S3, xử lý dữ liệu nhạy cảm bằng AWS Lambda, và cảnh báo tự động thông qua Amazon SNS. Toàn bộ hoạt động sẽ được ghi log để phục vụ mục đích giám sát, phân tích và bảo mật.


### Nội dung

+ Giới thiệu về hệ thống DLP và kiến trúc tổng thể
+ Các bước chuẩn bị: tạo VPC, S3, IAM, Lambda
+ Tạo kết nối giữa các thành phần trong hệ thống
+ Thiết lập giám sát với CloudWatch & ghi log hệ thống
+ Triển khai cảnh báo tự động với SNS
+ Kiểm tra hoạt động của hệ thống DLP
+ Dọn dẹp tài nguyên để tránh tốn chi phí
