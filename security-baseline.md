# AWS Security Baseline — Verification Report

**Date:** 2026-08-28T10:02:31Z
**Engineer:** Balint Lojt
**Account ID:** 743631836010
**Region:** us-east-1

---

## Controls Implemented

|Control                  | Description                       | Status  | Command to Verify |

|Least-privilege SG       |SSH from 143.179.136.227/32 only   | Active  |`aws ec2 describe-security-groups --group-ids sg-00a37f779b29cf748` |
|VPC Flow Logs            | ALL traffic captured to CloudWatch| Active  | `aws ec2 describe-flow-logs` |
|EBS encryption by default| New volumes auto-encrypted        | Enabled | `aws ec2 get-ebs-encryption-by-default` |
|CloudTrail               | All API calls logged to S3        | Logging | `aws cloudtrail get-trail-status --name lab-m8-08-security-trail` |

---

## Resources Created

- Security Group: sg-00a37f779b29cf748
- VPC Flow Logs: /aws/vpc/flow-logs (CloudWatch)
- CloudTrail: lab-m8-08-security-trail → s3://cloudtrail-logs-743631836010-1787908854
- EC2 Instance: i-08538db72a1062bf6 (100.30.218.91)

---

## Test Results

- SSH connection to EC2 instance:  Successful
- SSH ACCEPT event visible in VPC Flow Logs:  Confirmed (srcport 64138 → dstport 22, from 143.179.136.227)
- RunInstances event visible in CloudTrail:  Confirmed
- EBS volume on instance is encrypted:  (default encryption enabled before launch)
- Unrelated port-22 scan attempts from other IPs logged as REJECT:  Confirmed (evidence SG is enforced against real traffic, not just configured)

---

## Security Design Decisions

| Decision                      | Rationale |

| SSH restricted to /32         | Least-privilege: no wider than necessary |
| ALL traffic type in Flow Logs | Capture both accepted and rejected traffic for full visibility |
| Multi-region trail            | CloudTrail covers all regions, not just the one you're working in |
| 30-day log retention          | Balance between cost and forensic investigation windows |
