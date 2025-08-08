---
title : "Tạo SNS"
date: "2025-06-14"
weight : 1 
chapter : false
pre : " <b> 3.1. </b> "
---
1. Tìm **Amazon Simple Notification Service**
+ Chọn **Create Topic**
![SNS](/images/3.connect/sns1.png)

2. Tại trang Create Topic
+ Chọn **Standrad**
+ Phần Name nhập DLP-test
+ Phần Display name nhập Cảnh báo DLP
+ Cuối cùng chọn **Create Topic**
![SNS](/images/3.connect/sns-2.png)

3. Tiếp theo **Create subscription**
+ Ở giao diện sau khi tạo thành công Topic
+ Chọn **subscription** và **Create subscription**
![SNS](/images/3.connect/sns-3.png)

4. Ở đây Mục đầu tiên tìm ARN của Topic vừa tạo
+ Mục **Protocol** chọn **Email**
+ Mục **Endpoint** nhập mail muốn nhận thông báo vào
+ Cuối cùng chọn **Create subscription**
![SNS](/images/3.connect/sns-4.png)

5. Bây giờ bạn sẽ nhận được mail xác nhận 
+ Click vào link đã nhận được để xác nhận
+ Sau khi click sẽ nhận được thông báo thành công
![SNS](/images/3.connect/sns-5.png)
![SNS](/images/3.connect/sns7.png)

6. Giao diện khi thành công
![SNS](/images/3.connect/7.png)
