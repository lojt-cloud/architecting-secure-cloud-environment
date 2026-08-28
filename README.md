# Secure Cloud Environment Baseline — Lab M8.08

Builds and verifies a foundational AWS security baseline end to end: least-privilege networking, full traffic logging, encryption by default, and API audit logging, then proves it works against real traffic, not just configuration.

## Scenario

New cloud engineer joins a team with an empty AWS account. Task: implement the security baseline before any workload is deployed, and produce evidence it actually functions.

## What's Implemented

| Control                        | Principle                | Implementation |

| Least-privilege security group | Deny-by-default          | 0 inbound rules except SSH from one `/32` (my IP) |
| VPC Flow Logs                  | Traceability             | `ALL` traffic (accepted + rejected) → CloudWatch Logs |
| EBS encryption by default      | Protect data at rest     | Account/region-level switch, applies to all new volumes |
| CloudTrail                     | Traceability / forensics | Multi-region trail, global service events included, logging to S3 |
| End-to-end verification        | Prove, don't assume      | Real EC2 instance launched, SSH'd into, confirmed in both log sources |

## Repo Contents

```
README.md
security-baseline.md           # verification/evidence report
vpc-flow-logs-trust.json       # IAM trust policy for the Flow Logs role
vpc-flow-logs-permissions.json # IAM permissions policy for the Flow Logs role
screenshots/                   # console/CLI evidence for each control
.gitignore                     # excludes the SSH private key and temp files
```

## Verification Summary

- Security group: single rule, TCP/22, scoped to my public IP and confirmed via `describe-security-groups`.
- VPC Flow Logs: status `ACTIVE`; my SSH session appears as an `ACCEPT` record (matching my IP, dest port 22); unrelated scan attempts from other IPs on the same port appear as `REJECT`. 
Direct proof the security group is enforced against real traffic, not just configured on paper.
- EBS encryption by default: `true`.
- CloudTrail: multi-region trail, `IsLogging: true`, `RunInstances` event captured via `lookup-events`.


## Cleanup

Torn down in dependency order: terminate instance → delete key pair → delete security group → stop/delete CloudTrail trail → empty/delete its S3 bucket → delete the flow log resource → delete the CloudWatch log group → delete the IAM role and its inline policy.

Note: EBS encryption by default is a one-way switch per region — it is not reverted by cleanup, by design.

## Disclaimer

Built and torn down in a personal/lab AWS account for training purposes. No production workloads involved.