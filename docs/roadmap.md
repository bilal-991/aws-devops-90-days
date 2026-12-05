# The 90-Day Roadmap

**Target:** AWS Certified DevOps Engineer – Professional (DOP-C02)
**Pace:** 2–3 hours on weekdays, 4–5 hours on weekends (about 20 hours a week)
**Rhythm:** Monday–Friday learn and lab · Saturday mini project · Sunday review and notes

!!! info "Certification path"
    1. **AWS Solutions Architect – Associate** ($150) around Day 45. Passing gives a 50% voucher for the next exam.
    2. **AWS DevOps Engineer – Professional** ($300) at Day 90.

---

=== "Phase 1 · Foundations"

    **Days 1–15:** Linux, networking, Git, cloud basics, scripting

    | Day | Topic |
    |-----|-------|
    | 1 | [What cloud computing is, plus a secure AWS account setup](day-01/index.md) |
    | 2 | Linux basics: filesystem, navigation, permissions, users and groups |
    | 3 | Linux processes and services: ps, top, systemctl, journalctl, apt, cron |
    | 4 | Networking: IP, CIDR, subnets, DNS, HTTP/HTTPS, ports, TCP vs UDP, SSH keys |
    | 5 | Git: commit, branch, merge, rebase, pull requests, branching strategies |
    | 6 | Bash scripting: variables, loops, conditionals, a backup script |
    | 7 | 🛠 **Project:** first EC2 instance with Nginx |
    | 8 | What DevOps is: CI, CD, IaC, observability, DORA metrics |
    | 9 | AWS CLI v2 and named profiles |
    | 10 | YAML and JSON |
    | 11 | Python for automation and boto3 |
    | 12 | Shared responsibility model and the Well-Architected Framework |
    | 13 | AWS pricing models, Cost Explorer, Budgets |
    | 14 | 🛠 **Project:** boto3 script that reports on EC2 instances and S3 buckets |
    | 15 | Review week |

=== "Phase 2 · Core AWS"

    **Days 16–35:** IAM, VPC, EC2, storage, databases, load balancing, scaling

    | Days | Topic |
    |------|-------|
    | 16–21 | IAM: users, groups, roles, policies, STS, permission boundaries, KMS, Secrets Manager |
    | 22–28 | VPC: subnets, route tables, NAT, security groups vs NACLs, endpoints, Route 53, CloudFront |
    | 29–34 | EC2, ELB, Auto Scaling, S3, RDS/Aurora, DynamoDB, Lambda, API Gateway, SQS, SNS |
    | 35 | 🛠 **Project:** ALB → Auto Scaling group across 2 AZs → RDS Multi-AZ |

=== "Phase 3 · DevOps tooling"

    **Days 36–55:** Docker, CI/CD with Code* services, IaC with CloudFormation and CDK

    | Days | Topic |
    |------|-------|
    | 36–42 | Docker, Compose, ECR, ECS, Fargate, EKS overview, Elastic Beanstalk |
    | 43–49 | CodeBuild, CodeDeploy, CodePipeline, deployment strategies, testing in pipelines |
    | 50–55 | CloudFormation (basic to StackSets), CDK, SAM, Systems Manager |

=== "Phase 4 · Operations"

    **Days 56–72:** Monitoring, logging, incident response, security, multi-account

    | Days | Topic |
    |------|-------|
    | 56–62 | CloudWatch metrics, alarms, logs, X-Ray, CloudTrail, centralized logging |
    | 63–67 | EventBridge, auto-remediation, troubleshooting, disaster recovery |
    | 68–72 | Organizations, Control Tower, Config, GuardDuty, Security Hub, WAF |

=== "Phase 5 · Exam mastery"

    **Days 73–90:** Practice exams, weak domains, exam day

    | Days | Topic |
    |------|-------|
    | 73–79 | Exam guide, practice exams 1–2, full reviews, key whitepapers |
    | 80–86 | Practice exams 3–5, cheat sheet, official practice exam |
    | 87–90 | Light review, rest, exam day |

---

## Milestones

- [ ] Phase 1: can SSH, script and use the AWS CLI
- [ ] Phase 2: built a highly available app with ALB + ASG + RDS
- [ ] Phase 3: working CI/CD pipeline and full stack in CloudFormation
- [ ] Phase 4: monitoring, auto-remediation and Config rules running
- [ ] Solutions Architect – Associate passed
- [ ] 80%+ on three DevOps Pro practice exams in a row
- [ ] DevOps Engineer – Professional passed
