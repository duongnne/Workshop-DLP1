---
title: "Create Lambda"
date: "2025-06-14"
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

1. Create a **Lambda function**  
+ Search for the **Lambda** service  
+ Click **Create a function**  
![SNS](/images/3.connect/lambda1.png)

2. On the function creation page:  
+ Choose **Author from scratch**  
+ Enter a name for the Lambda function  
+ Select **Python 3.13** or the latest version  
+ Select **x86_64**, then click **Create function**  
![SNS](/images/3.connect/lambda2.png)

3. After successfully creating the function, go to the top menu and select **Configuration > Permissions**  
+ Click on the Lambda **execution role** that was automatically created  
![SNS](/images/3.connect/lambda3.png)

4. You will be redirected to the IAM service to update permissions  
+ Click **Add permissions** > **Attach policies**  
+ Search for **AmazonS3ReadOnlyAccess**, select it, then click **Add permissions**  
![SNS](/images/3.connect/lambda4.png)  
![SNS](/images/3.connect/lambda5.png)

5. Go back to **Lambda > Configuration > Triggers**  
+ Click **Add trigger**  
![SNS](/images/3.connect/lambda6.png)

6. Add **S3** as a trigger  
+ Choose **S3**  
+ Select the existing S3 bucket  
+ Choose the event type: **PUT**  
+ In the optional **Suffix** field, enter: `.txt`  
+ Check the box and click **Add**  
+ Repeat this process to add the **s3-upload** bucket  
![SNS](/images/3.connect/lambda7.png)  
![SNS](/images/3.connect/lambda8.png)

7. Add code to the Lambda function  
+ In the **Code** section, paste your code  
+ Make sure to update the **S3 bucket name** and **SNS topic ARN** accordingly  
+ Click **Deploy** to apply changes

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