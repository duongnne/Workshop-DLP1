---
title: "DLP System Results"
date: "2025-06-14"
weight: 4
chapter: false
pre: " <b> 4. </b> "
---

After completing all configuration steps, the **DLP (Data Loss Prevention)** system on AWS is now operating stably, with the following capabilities:

- **Detect** sensitive content such as account credentials or personal emails in `.txt`, `.gz`, `.log`, and `.pdf` files  
- **Alert** via Amazon SNS by sending emails to administrators  
- **Move** files containing sensitive data to the `quarantine/` folder  
- **Log** activities through AWS CloudWatch  
- **Prevent file deletion** using CloudTrail to monitor API activities

---

###  Operation Illustration

1. User uploads a sensitive file

Example: A file named `test2.txt.gz` contains the keyword `"gmail.com"`

![Upload S3](/images/5.fwd/5.1.png)

---

2. Sensitive content is detected and actions are taken

- Alert is sent via SNS  
- File is moved to `quarantine/`  
- Event is logged in CloudWatch

![SNS Mail](/images/5.fwd/5.3.png)

---

3. File is successfully quarantined

![S3 Quarantine](/images/5.fwd/5.2.png)

---

###  Conclusion

This DLP system helps organizations:

- **Automate** input file inspection  
- **Protect sensitive data**  
- **Reduce the risk of data leakage**  
- **Meet internal security requirements or compliance regulations**

The system is also extendable to integrate with:

- **Amazon Macie** for advanced PII detection  
- **EventBridge** for handling more complex events  
- **Firewall** or **WAF** if the system is expanded to Web/API

---
