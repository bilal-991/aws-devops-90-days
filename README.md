# AWS DevOps Engineer: 90 Days, Zero to Hero

> A public learning log of my journey from zero to **AWS Certified DevOps Engineer – Professional (DOP-C02)**.
> Every day: learn a concept, build it hands-on, write it down.

![Status](https://img.shields.io/badge/Day-1%20of%2090-orange)
![Phase](https://img.shields.io/badge/Phase-1%20Foundations-blue)
![AWS](https://img.shields.io/badge/AWS-Cloud-FF9900?logo=amazonaws&logoColor=white)
[![Deploy site](https://github.com/bilal-991/aws-devops-90-days/actions/workflows/deploy-site.yml/badge.svg)](https://github.com/bilal-991/aws-devops-90-days/actions/workflows/deploy-site.yml)

## 📖 Read it as a website: **[bilal-991.github.io/aws-devops-90-days](https://bilal-991.github.io/aws-devops-90-days/)**

---

## Why this repo exists

I'm training to work as a **Cloud / DevOps Engineer**. This repo is my proof of work: notes, labs, scripts and projects, committed daily. If you're a recruiter or engineer reading this, the commit history shows what I've learned and when.

## Certification path

| Step | Certification | Cost | Target |
|------|---------------|------|--------|
| 1 | AWS Certified Solutions Architect – Associate (SAA-C03) | $150 | ~Day 45 |
| 2 | AWS Certified DevOps Engineer – Professional (DOP-C02) | $300 (50% off with the Associate voucher) | ~Day 90 |

## The 5 phases

| Phase | Days | Focus |
|-------|------|-------|
| 1. Foundations | 1–15 | Cloud basics, Linux, networking, Git, Bash, Python |
| 2. Core AWS | 16–35 | IAM, VPC, EC2, S3, RDS, load balancing, auto scaling |
| 3. DevOps tooling | 36–55 | Docker, ECS, CI/CD (Code* services), CloudFormation, CDK |
| 4. Operations | 56–72 | CloudWatch, CloudTrail, EventBridge, Config, security, multi-account |
| 5. Exam mastery | 73–90 | Practice exams, weak areas, exam day |

## Daily log

| Day | Topic | Lesson | Status |
|-----|-------|--------|--------|
| 01 | What cloud computing is, plus a secure AWS account setup | [day-01](./docs/day-01/) | 🟡 In progress |
| 02 | Linux basics: filesystem, permissions, users | — | ⬜ |
| 03 | Linux processes, services, packages, cron | — | ⬜ |
| 04 | Networking: IP, CIDR, DNS, HTTP, ports, SSH | — | ⬜ |
| 05 | Git and GitHub workflows | — | ⬜ |
| 06 | Bash scripting | — | ⬜ |
| 07 | 🛠 Project: first EC2 web server with Nginx | — | ⬜ |

## Milestones

- [ ] Phase 1: can SSH, script and use the AWS CLI
- [ ] Phase 2: built a highly available app with ALB + ASG + RDS
- [ ] Phase 3: working CI/CD pipeline and full stack in CloudFormation
- [ ] Phase 4: monitoring, auto-remediation and Config rules running
- [ ] Solutions Architect – Associate passed
- [ ] 80%+ on three DevOps Pro practice exams in a row
- [ ] DevOps Engineer – Professional passed

## How this repo is built

The lessons are Markdown files in [`docs/`](./docs). On every push to `main`, a **GitHub Actions** pipeline ([`deploy-site.yml`](./.github/workflows/deploy-site.yml)) builds them into a website with **MkDocs Material**, fails the build on broken links, and deploys it to **GitHub Pages**.

```
git push → GitHub Actions → mkdocs build --strict → GitHub Pages
```

Run it locally:

```bash
pip install -r requirements.txt
mkdocs serve
```

## Rules I follow

1. **Build everything.** Watching without building doesn't stick.
2. **Clean up every lab.** Unused resources cost money.
3. **Commit daily**, even when it's a small note.
4. **Never commit secrets.** No access keys, passwords or `.pem` files in this repo.
