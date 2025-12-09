---
title: "Event 6"
date: 2025-09-08T00:00:00+07:00
weight: 1
chapter: false
pre: " <b> 4.6. </b> "
---


# Bài thu hoạch “AWS Cloud Mastery Series 3”

### Mục Đích Của Sự Kiện

- Giúp người tham dự hiểu sâu về **Security Pillar** trong AWS Well-Architected Framework
- Trang bị kiến thức và tư duy thiết kế hệ thống **an toàn, tuân thủ và có khả năng chống chịu rủi ro**
- Hướng dẫn cách xây dựng chiến lược bảo mật nhiều lớp theo mô hình **Defense in Depth**
- Nâng cao nhận thức về các mối đe doạ phổ biến trong môi trường Cloud

### Danh Sách Diễn Giả

- **Bao Huynh** – AWS Community Builders  
- **Thinh Nguyen** – AWS Community Builders  
- **Vi Tran** – AWS Community Builders  


### Nội Dung Nổi Bật

#### Security Foundation
- Vai trò của Security Pillar trong AWS Well-Architected
- Nguyên tắc cốt lõi: **Least Privilege, Zero Trust, Defense in Depth**
- Mô hình **Shared Responsibility**

#### Identity & Access Management
- Kiến trúc IAM hiện đại: Users, Roles, Policies
- IAM Identity Center (SSO), Permission Sets
- SCP và Permission Boundaries cho multi-account
- MFA, credential rotation và Access Analyzer
- Demo validate IAM Policy và simulate quyền truy cập

#### Detection & Monitoring
- AWS CloudTrail (org-level), GuardDuty, Security Hub
- Logging đa tầng: VPC Flow Logs, ALB logs, S3 logs
- Tự động hoá cảnh báo với EventBridge
- Detection-as-Code

#### Infrastructure Protection
- VPC segmentation và thiết kế private/public subnet
- Security Groups vs NACLs
- AWS WAF, AWS Shield, AWS Network Firewall
- Bảo mật workload cho EC2, ECS/EKS

#### Data Protection
- AWS KMS: key policies, grants, key rotation
- Mã hoá at-rest và in-transit cho S3, EBS, RDS, DynamoDB
- AWS Secrets Manager & Parameter Store
- Data classification và access guardrails

#### Incident Response
- Vòng đời Incident Response theo AWS
- IR playbook cho:
  - Compromised IAM key  
  - S3 public exposure  
  - EC2 malware detection  
- Snapshot, isolation và evidence collection
- Tự động hoá phản ứng bằng Lambda và Step Functions

---

### Những Gì Học Được

#### Kiến thức tổng quan
- Hiểu rõ cấu trúc và tư duy bảo mật của AWS Well-Architected Framework
- Nắm được vai trò của từng trụ cột trong hệ thống bảo mật Cloud

#### Kỹ thuật & Công nghệ
- Biết cách thiết kế IAM theo nguyên tắc least privilege
- Hiểu cách triển khai logging và monitoring tập trung
- Nắm được cách mã hoá dữ liệu và quản lý secrets

#### Tư duy an toàn thông tin
- Tư duy **security-by-design** thay vì vá lỗi sau khi xảy ra sự cố
- Luôn thiết kế hệ thống theo hướng phòng thủ nhiều lớp

---

### Ứng Dụng Vào Công Việc

- Áp dụng nguyên tắc least privilege cho IAM policies trong project
- Kích hoạt CloudTrail và GuardDuty cho môi trường test
- Sử dụng KMS và Secrets Manager để bảo vệ dữ liệu nhạy cảm

---

### Trải nghiệm trong sự kiện

Tham gia sự kiện **AWS Well-Architected – Security Pillar** là một trải nghiệm chuyên sâu và rất thực tế.

#### Nội dung
- Nội dung sát thực tế doanh nghiệp, nhiều tình huống cụ thể
- Demo trực quan về bảo mật và phản ứng sự cố

#### Kết nối
- Trao đổi với các chuyên gia bảo mật AWS
- Học hỏi kinh nghiệm thực tế từ các case thực

#### Cảm nhận cá nhân
- Nâng cao đáng kể tư duy về bảo mật hệ thống Cloud
- Có thêm định hướng rõ ràng về lộ trình học Security trên AWS
