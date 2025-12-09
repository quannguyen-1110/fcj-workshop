---
title: "Event 6"
date: 2025-09-08T00:00:00+07:00
weight: 1
chapter: false
pre: " <b> 4.6. </b> "
---


# Reflection Report “AWS Cloud Mastery Series 3”

### Purpose of the Event

- Help participants gain deep understanding of the **Security Pillar** in the AWS Well-Architected Framework
- Equip attendees with the mindset and skills to design **secure, compliant, and resilient systems**
- Provide guidance on building **multi-layer security strategies** using the **Defense in Depth** approach
- Raise awareness of common security threats in cloud environments

### Speakers

- **Bao Huynh** – AWS Community Builders  
- **Thinh Nguyen** – AWS Community Builders  
- **Vi Tran** – AWS Community Builders  


### Key Highlights

#### Security Foundations
- The role of the Security Pillar in the AWS Well-Architected Framework
- Core principles: **Least Privilege, Zero Trust, Defense in Depth**
- **Shared Responsibility Model**

#### Identity & Access Management (IAM)
- Modern IAM architecture: Users, Roles, and Policies
- IAM Identity Center (SSO) and Permission Sets
- Service Control Policies (SCPs) and permission boundaries for multi-account environments
- Multi-Factor Authentication (MFA), credential rotation, and Access Analyzer
- Mini demo: IAM policy validation and access simulation

#### Detection & Continuous Monitoring
- AWS CloudTrail (organization-level), GuardDuty, and Security Hub
- Multi-layer logging: VPC Flow Logs, ALB logs, and S3 logs
- Alerting and automation with EventBridge
- Detection-as-Code (infrastructure and rule-based monitoring)

#### Infrastructure Protection
- VPC segmentation and private vs public network placement
- Security Groups vs Network ACLs
- AWS WAF, AWS Shield, and AWS Network Firewall
- Workload protection basics for EC2, ECS, and EKS

#### Data Protection
- AWS KMS: key policies, grants, and key rotation
- Encryption at rest and in transit for S3, EBS, RDS, and DynamoDB
- AWS Secrets Manager and Parameter Store
- Data classification and access guardrails

#### Incident Response
- AWS-style Incident Response (IR) lifecycle
- IR playbooks for:
  - Compromised IAM keys  
  - Publicly exposed S3 buckets  
  - Malware detection on EC2  
- Snapshotting, isolation, and evidence collection
- Automated response using AWS Lambda and Step Functions

---

### What I Learned

#### General Knowledge
- A clear understanding of the AWS Well-Architected Security Pillar
- A deeper view of security architecture in cloud environments

#### Technical Skills
- How to design IAM policies following the principle of least privilege
- How to implement centralized logging and continuous monitoring
- How to encrypt data and securely manage secrets

#### Security Mindset
- Practicing **security-by-design** instead of reactive security
- Always designing systems with a defensive, multi-layered approach

---

### Application to Work

- Applied least privilege principles when designing IAM policies for projects
- Enabled CloudTrail and GuardDuty in test environments
- Used AWS KMS and Secrets Manager to protect sensitive data

---

### Event Experience

Participating in the **AWS Well-Architected – Security Pillar** event was a highly valuable experience.

#### Content
- Practical, enterprise-focused security scenarios and demos
- Realistic incident response simulations

#### Networking
- Connected with AWS security experts
- Learned from real-world enterprise security case studies

#### Personal Reflections
- Significantly improved my cloud security mindset
- Gained a clear learning roadmap for AWS security certifications
