---
title : "Cấu hình Event Notification cho S3"
date: "2025-06-14"
weight : 5
chapter : false
pre : " <b> 3.5. </b> "
---

1. Truy cập vào **S3** Bucket dùng để người dùng upload file (ví dụ: `dlp-upload-staging`)  
+ Click vào S3 đã tạo
+ Chọn tab **Properties**  
+ Kéo xuống phần **Event notifications**  
+ Nhấn **Create event notification**

![S3 Event](/images/3.connect/s3-en1.png)

2. Đặt tên cho notification, ví dụ: `TriggerDLPScan`  
+ Chọn **Event types**: `PUT`  
+ Trong phần **Suffix**, điền: `.txt, .gz, .log, .pdf`  
+ Chọn **Destination type**: `Lambda function`  
+ Chọn hàm Lambda: `DLP-lamb`  
+ Nhấn **Save changes**

![S3 Event](/images/3.connect/S3-En.png)
![S3 Event](/images/3.connect/S3-en2.png)

3. Upload thử một file dạng `.txt`, `.gz`, hoặc `.log` chứa từ khóa nhạy cảm (ví dụ: `password`, `gmail.com`)  
+ Truy cập **CloudWatch Logs** để xem Lambda có được kích hoạt hay chưa  
+ Nếu cấu hình đúng, Lambda sẽ:  
    - Phát hiện nội dung nhạy cảm  
    - Gửi cảnh báo qua SNS  
    - Di chuyển file sang vùng cách ly (`quarantine/`)  
    - Ghi log vào CloudWatch

![S3 Event](/images/3.connect/S3-en3.png)
![S3 Event](/images/3.connect/S3-en4.png)