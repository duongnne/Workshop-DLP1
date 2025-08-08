---
title : "Tạo CloudWatch"
date: "2025-06-14"
weight : 4
chapter : false
pre : " <b> 3.4. </b> "
---
1. Truy cập vào **CloudWatch**
+ Kiểm tra **Log Group**
+ Nếu thấy file như hình thì đã thành công
+ Nếu chưa thấy thì upload 1 file lên s3 để hiện log hoặc kiểm tra **Vùng**
![SNS](/images/3.connect/log1.png)

2. Upload file lên S3
+ **Lưu ý: Kiểm tra xem cấp quyền cho EC2-Client**
+ Sau khi upload thành công quay lại **log Group** để kiểm tra log
![SNS](/images/3.connect/log2.png)

3. Sau khi đã vào được **Log Group**
+ kiểm tra các Log mới nhất 
![SNS](/images/3.connect/log3.png)

4. Click vào log mới nhất sẽ thấy chi tiết Log
+ Vậy là đã thành công ghi nhận Log
![SNS](/images/3.connect/log4.png)