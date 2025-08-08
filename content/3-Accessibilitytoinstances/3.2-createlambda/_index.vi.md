---
title : "Tạo Lambda"
date: "2025-06-14"
weight : 2 
chapter : false
pre : " <b> 3.2. </b> "
---
1. Tạo **Lambda**
+ Tìm dịch vụ **Lambda**
+ Chọn **Create a function**
![SNS](/images/3.connect/lambda1.png)

2. Tại giao diện tạo Lambda
+ Chọn Author from scatch
+ Tiếp theo đặt tên cho Lambda
+ Chọn ngôn ngữ **python 3.13** hoặc mới nhất
+ Chọn **x86_64** -> chọn **Create function**
![SNS](/images/3.connect/lambda2.png)

3. Sau khi tạo thành công Lambda ở thanh công cụ chọn **Configuration-Permissions**
+ Click vào Role Lambda đã được tạo
![SNS](/images/3.connect/lambda3.png)

4. Chúng ta sẽ được chuyển qua IAM để cập nhật các quyền
+ Ở đây Chọn **Add permissions**-**attach policies**
+ Tìm **AmzonS3ReadOnlyAccess** và chọn rồi add permissions
![SNS](/images/3.connect/lambda4.png)
![SNS](/images/3.connect/lambda5.png)

5. Tiếp tục quay lại **Lambda-Configuration-trigges** Chọn **add trigger**
![SNS](/images/3.connect/lambda6.png)

6. Add **S3**
+ Chọn **S3**
+ Chọn **S3 đã tạo** 
+ Chọn **Put**
+ Phần **Suffix-optional**  **ghi .txt**
+ Chọn tích và add
+ Tiếp tục quy trình add thêm **s3-upload**
![SNS](/images/3.connect/lambda7.png)
![SNS](/images/3.connect/lambda8.png)

7. Thêm code vào Lambda
+ Ở phần code, dán đoạn code sau vào
+ Lưu ý chỉnh sửa lại tên **S3** và **ARN SNS**
+ Nhấn **Deploy code**
```
import boto3
import gzip
import json
from io import BytesIO

s3 = boto3.client('s3')
sns = boto3.client('sns')

SNS_TOPIC_ARN = 'abc'
SAFE_BUCKET = 'dlp-s3-307'  # Bucket đích chứa file hợp lệ

def lambda_handler(event, context):
    for record in event['Records']:
        bucket = record['s3']['bucket']['name']
        key = record['s3']['object']['key']
        print(f"[INFO] Đang xử lý file: {key} từ bucket: {bucket}")
        
        try:
            response = s3.get_object(Bucket=bucket, Key=key)
            file_data = response['Body'].read()

            # Giải nén nếu file là .gz
            if key.endswith('.gz'):
                print("[INFO] File là định dạng .gz, tiến hành giải nén")
                with gzip.GzipFile(fileobj=BytesIO(file_data)) as f:
                    lines = f.read().decode('utf-8')
            else:
                lines = file_data.decode('utf-8')
            
            # Kiểm tra nội dung nhạy cảm
            if 'password' in lines or 'gmail.com' in lines:
                print(f"[ALERT] Phát hiện nội dung nhạy cảm trong file: {key}")
                
                # Gửi cảnh báo SNS
                sns.publish(
                    TopicArn=SNS_TOPIC_ARN,
                    Subject="CẢNH BÁO DLP",
                    Message=f"Phát hiện nội dung nhạy cảm trong file '{key}' ở bucket '{bucket}'!"
                )
                
                # Di chuyển sang quarantine
                safe_key = f"quarantine/{key}"
                s3.copy_object(Bucket=bucket, CopySource={'Bucket': bucket, 'Key': key}, Key=safe_key)
                s3.delete_object(Bucket=bucket, Key=key)
                print(f"[INFO] File {key} đã bị xoá và di chuyển sang {safe_key}")
            else:
                # Nếu an toàn, chuyển sang bucket chính (dlp-s3-307)
                s3.copy_object(
                    Bucket=SAFE_BUCKET,
                    CopySource={'Bucket': bucket, 'Key': key},
                    Key=key
                )
                s3.delete_object(Bucket=bucket, Key=key)
                print(f"[OK] File {key} là an toàn → đã chuyển sang bucket '{SAFE_BUCKET}'")

        except Exception as e:
            print(f"[ERROR] Xảy ra lỗi khi xử lý file {key}: {str(e)}")

```
![SNS](/images/3.connect/lambda9.png)