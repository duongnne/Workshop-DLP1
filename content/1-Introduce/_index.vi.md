---
title: "Giới thiệu"
date: "2025-08-03"
weight: 1
chapter: false
pre: "<b> 1. </b>"
---

##  Giới thiệu về  DLP trên AWS

**Hệ Thống DLP này tập trung vào việc xây dựng và triển khai hệ thống DLP (Data Loss Prevention) trên nền tảng đám mây AWS**. Mục tiêu chính là phát hiện, ngăn chặn và cảnh báo kịp thời khi có hành vi tải lên dữ liệu nhạy cảm vào hệ thống lưu trữ.

Trong thời đại số hóa và làm việc từ xa, việc đảm bảo dữ liệu nhạy cảm không bị rò rỉ khi người dùng thao tác với hệ thống cloud là một bài toán thiết yếu. Workshop này mô phỏng một kịch bản thực tế: người dùng upload dữ liệu lên hệ thống — và hệ thống sẽ **tự động kiểm tra nội dung, xử lý dữ liệu phù hợp**, đồng thời **ghi log và gửi cảnh báo nếu phát hiện vi phạm chính sách bảo mật**.

---

##  Tình huống triển khai

Người dùng sẽ upload file vào một **S3 Upload Bucket**. Một hàm **AWS Lambda** được kích hoạt để kiểm tra nội dung file:

- Nếu **file chứa thông tin nhạy cảm** (ví dụ: số CMND, email, mã số thuế, tài liệu mật...), Lambda sẽ:
  - **Tự động xoá** file khỏi S3.
  - **Gửi cảnh báo qua SNS** tới quản trị viên.
  - **Ghi lại sự kiện** trong CloudWatch Logs 

- Nếu **file hợp lệ**, hệ thống sẽ:
  - **Di chuyển file** sang S3 chính để lưu trữ lâu dài.

Toàn bộ hoạt động đều được giám sát và ghi lại bởi các dịch vụ AWS như , **CloudWatch**,  **VPC Flow Logs**.

---

##  Các dịch vụ AWS sử dụng

- **Amazon S3**: Lưu trữ dữ liệu người dùng (Upload & Chính).
- **AWS Lambda**: Kiểm tra và xử lý nội dung file theo thời gian thực.
- **Amazon SNS**: Gửi cảnh báo khi phát hiện dữ liệu nhạy cảm.
- **CloudWatch**: Theo dõi log, hiệu suất và sự kiện hệ thống.
- **IAM**: Kiểm soát phân quyền và truy cập dịch vụ.
- **VPC + VPC Flow Logs**: Giám sát luồng mạng và phát hiện truy cập bất thường.
- **EC2 (tuỳ chọn)**: Môi trường giả lập người dùng hoặc host công cụ kiểm tra.

---

## Mục tiêu của Project

Sau khi hoàn thành Project, người học sẽ:

- Hiểu rõ quy trình phát hiện và ngăn chặn thất thoát dữ liệu trên cloud.
- Nắm được cách phối hợp nhiều dịch vụ AWS để tự động hoá kiểm tra và cảnh báo.
- Thiết kế được kiến trúc DLP đơn giản, ứng dụng được trong thực tế doanh nghiệp.
- Biết cách xây dựng hệ thống log, audit và phản ứng theo sự kiện bảo mật.

---

##  Kiến thức yêu cầu trước khi bắt đầu

- Kiến thức cơ bản về AWS (S3, IAM, Lambda).
- Hiểu khái niệm về dữ liệu nhạy cảm và rò rỉ dữ liệu.
- Biết sử dụng AWS Console hoặc CLI để thao tác dịch vụ.


