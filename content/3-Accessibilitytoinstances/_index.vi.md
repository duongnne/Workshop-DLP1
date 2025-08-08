---
title: "Tạo kết nối"
date: "2025-06-14"
weight: 3
chapter: false
pre: " <b> 3. </b> "
---

Trong bước này, chúng ta sẽ thiết lập phương thức **kết nối an toàn đến các máy chủ EC2** trong cả **public** và **private subnet**, sử dụng **AWS Session Manager** – một công cụ mạnh mẽ không yêu cầu mở cổng SSH hay sử dụng Bastion Host.

Việc cấu hình kết nối như vậy giúp tăng cường bảo mật, tuân thủ chính sách nội bộ, đồng thời đơn giản hoá việc quản trị hệ thống.

---

###  Mục tiêu
- Kết nối đến EC2 **public** thông qua Session Manager
- Kết nối các dịch vụ để tạo thành hệ thống DLP