---
title : "Tạo S3 và VPC Flow logs"
date: "2025-06-14"
weight : 2 
chapter : false
pre : " <b> 2.2 </b> "
---

#### Tạo các S3 Bucket cho **DLP Lab**

1. Truy cập [giao diện quản trị dịch vụ S3](https://console.aws.amazon.com/s3/home)  
   + Click chọn **Create bucket**.

![S3](/images/2.prerequisite/s3-1.png)

2. Tại giao diện **Create bucket**:  
   + Tại ô **Bucket name**, nhập **dlp-s3-317** .   
   + Các phần còn lại giữ mặc định.  
   + Cuộn xuống và click **Create bucket**.
   + **LẬP LẠI TRÌNH TỰ TRÊN VÀ TẠO 1 S3 BUCKET UPLOAD**
   + thế là có 2 bucket S3
   + Bucket S3 upload dùng để upload file lên và nếu file không chứa dữ liệu nhạy cảm thì sẽ được chuyển thẳng qua s3 chính

![S3](/images/2.prerequisite/s3-2.png)


3. Sau khi tạo thành công  bucket
+ chọn vào bucket và chọn **Coppy ARN**

![S3](/images/2.prerequisite/s3-4.png)

4. Quay lại VPC chọn VPC đã tạo 
+ Tiếp theo chọn Flow logs
+ Tiếp tục Create Flow logs 
![S3](/images/2.prerequisite/vpc-5.png)
![S3](/images/2.prerequisite/vpc-6.png)

5. Ở giao diện tạo VPC Flow logs
+ Mục **name** đặt tên cho flow logs
+ Mục **Filter** chọn **ALl**
+ Mục **Maximum aggreation interval** chọn 10minutes
![S3](/images/2.prerequisite/vpc-flow-1.png)

6. Ở mục **Destination** chọn **S3 bucket**
+ phần **ARN** dán **ARN** của **dlp-s3-317**
![S3](/images/2.prerequisite/vpc-flow-2.png)

7. Sau khi đã hoàn thành tất cả 
+ Quay lại **S3** chọn **S3-upload**
+ Tạo **Event notification**
+ Đặt tên cho **Event**
+ Bỏ qua **Prefix**
+ Ở phần **Suffix** nhập **.txt** thôi
+ Phần **Event type** chọn **PUT**
![S3](/images/2.prerequisite/s3.png)
