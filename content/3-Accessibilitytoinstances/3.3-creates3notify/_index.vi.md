---
title : "Tạo IAM"
date: "2025-06-14"
weight : 3 
chapter : false
pre : " <b> 3.3. </b> "
---
1. Cài đặt IAM
+ Vào **IAM** vào **Role**
+ Chọn **Create Role**
![SNS](/images/3.connect/iam-1.png)

2. Tại trang **Create Role** 
+ Chọn **AWS Serviecs**
+ Chọn **EC2**
+ Chọn **Next**
![SNS](/images/3.connect/iam-2.png)

3. Tiếp tục chọn **Next**
+ Ở phần tên đặt tên là **dlp-flow-role**
+ Cuối cùng **Create Role**
![SNS](/images/3.connect/iam-3.png)

4. Chọn Role **dlp-flow-role**
+ Chọn **Add Permissions**, **create inline policy**
+ Chọn **Json**
+ Và thêm code sau, sửa lại Resource
![SNS](/images/3.connect/iam-5.png)
![SNS](/images/3.connect/iam-6.png)
```
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowVPCTrafficLogsToS3",
      "Effect": "Allow",
      "Action": "s3:PutObject",
      "Resource": "arn:aws:s3:::dlp-s3-317/*"
    }
  ]
}
```
5. Tiếp theo đặt tên cho **Policy** cuối cùng **Create policy**
![SNS](/images/3.connect/iam-7.png)

6. Tiếp tục ở **IAM** tìm **DLP-lambda-xxx** khi tạo Lambda đã có sẵn
+ Chọn **Add Permissions**, **create inline policy**
+ Chọn **Json**
![SNS](/images/3.connect/iam-8.png)
![SNS](/images/3.connect/iam-json1.png)

7. tạo các **Policy**
+ **role-s3**
+ **role-s3-file**
+ **role-sns**
![SNS](/images/3.connect/iam-9.png)
```
**code S3**
{
	"Version": "2012-10-17",
	"Statement": [
		{
			"Effect": "Allow",
			"Action": [
				"s3:GetObject",
				"s3:PutObject",
				"s3:DeleteObject"
			],
			"Resource": [
				"arn:aws:s3:::dlp-upload-staging/*"
			]
		}
	]
}
```
```
**code role-s3-file**
{
	"Version": "2012-10-17",
	"Statement": [
		{
			"Effect": "Allow",
			"Action": [
				"s3:GetObject",
				"s3:DeleteObject"
			],
			"Resource": "arn:aws:s3:::dlp-upload-staging/*"
		},
		{
			"Effect": "Allow",
			"Action": "s3:PutObject",
			"Resource": "arn:aws:s3:::dlp-s3-307/*"
		}
	]
}
```
```
**code sns**
**chỉnh lại Resource** 
{
	"Version": "2012-10-17",
	"Statement": [
		{
			"Effect": "Allow",
			"Action": "sns:Publish",
			"Resource": "arn:aws:sns:ap-southeast-1:xxxx:DLP-test"
		}
	]
}
```
