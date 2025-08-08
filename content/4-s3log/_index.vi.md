---
title : "Kết quả hệ thống DLP"
date: "2025-06-14"
weight : 4
chapter : false
pre : " <b> 4. </b> "
---

Sau khi hoàn tất các bước cấu hình, hệ thống **DLP (Data Loss Prevention)** trên AWS đã hoạt động ổn định, với khả năng:

- **Phát hiện** nội dung nhạy cảm như thông tin tài khoản, email cá nhân trong các file `.txt`, `.gz`, `.log`, `.pdf`
- **Cảnh báo** thông qua dịch vụ Amazon SNS gửi về email quản trị
- **Di chuyển** file chứa dữ liệu nhạy cảm vào vùng cách ly `quarantine/`
- **Ghi nhận log** thông qua AWS CloudWatch
- **Ngăn chặn hành vi xóa file** nhờ tích hợp CloudTrail theo dõi hoạt động API

---

###  Minh họa hoạt động

1. Người dùng upload file nhạy cảm

Ví dụ: file `test2.txt.gz` chứa từ khóa `"gmail.com"`

![Upload S3](/images/5.fwd/5.1.png)


---

2. Phát hiện nội dung nhạy cảm và thực hiện hành động

- Gửi cảnh báo qua SNS
- Di chuyển file vào `quarantine/`
- Ghi log lại trong CloudWatch

![SNS Mail](/images/5.fwd/5.3.png)

---

3. File bị cách ly thành công

![S3 Quarantine](/images/5.fwd/5.2.png)

---

###  Kết luận

Hệ thống DLP được triển khai giúp doanh nghiệp:

- **Tự động hóa** việc kiểm tra file đầu vào
- **Bảo vệ dữ liệu nhạy cảm**
- **Giảm rủi ro rò rỉ thông tin**
- **Đáp ứng yêu cầu bảo mật nội bộ hoặc quy định tuân thủ**

Hệ thống có thể mở rộng để tích hợp thêm:
- Dịch vụ **Macie** để phát hiện dữ liệu PII nâng cao
- **EventBridge** để xử lý các sự kiện phức tạp hơn
- Hoặc **Firewall** / **WAF** nếu triển khai mở rộng lên Web/API.

---

