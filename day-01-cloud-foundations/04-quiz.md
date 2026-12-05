# Day 1 Quiz

> ⏱ 15 minutes · ✅ Self-check · Day 1

Answer every question **before** opening the answer. Getting one wrong is fine; that's how you find what to reread.
Aim for **8 out of 10** or better.

---

### Q1. Which statement best describes cloud computing?
- A) Storing files on a USB drive
- B) On-demand delivery of IT resources over the internet with pay-as-you-go pricing
- C) Buying servers and putting them in your office
- D) Using only free software

<details><summary>Show answer</summary>

**B.** On-demand, over the internet, pay-as-you-go. Those three ideas are the definition.
</details>

---

### Q2. A team wants to deploy their web app code without managing servers or patching operating systems. Which model fits best?
- A) On-premises
- B) IaaS
- C) PaaS
- D) None of these

<details><summary>Show answer</summary>

**C) PaaS.** Examples: AWS Elastic Beanstalk or AWS Lambda. With IaaS (EC2), the team would still patch the OS.
</details>

---

### Q3. Amazon EC2 is an example of:
- A) SaaS
- B) PaaS
- C) IaaS
- D) A deployment model

<details><summary>Show answer</summary>

**C) IaaS.** You get a virtual machine and you manage the OS and everything on it.
</details>

---

### Q4. Under the shared responsibility model, who is responsible for patching the operating system on an EC2 instance?
- A) AWS
- B) The customer
- C) Both equally
- D) Nobody, it's automatic

<details><summary>Show answer</summary>

**B) The customer.** EC2 is IaaS, so the OS is "in the cloud," which is your side. AWS patches the physical hosts and the virtualization layer underneath.
</details>

---

### Q5. What is an Availability Zone?
- A) A country where AWS operates
- B) One or more isolated data centers within a Region, with independent power and networking
- C) A caching site for CloudFront
- D) A billing zone

<details><summary>Show answer</summary>

**B.** A Region contains multiple AZs. C describes an edge location.
</details>

---

### Q6. Your application runs on one server in one Availability Zone. What's the simplest way to survive a data center failure?
- A) Buy a bigger server
- B) Run servers in at least two Availability Zones behind a load balancer
- C) Turn on MFA
- D) Move to a different Region every week

<details><summary>Show answer</summary>

**B.** The golden rule: production runs in at least 2 AZs. A bigger server is still a single point of failure.
</details>

---

### Q7. You created an EC2 server yesterday, but today the console shows no servers. What's the most likely reason?
- A) AWS deleted it
- B) The console is set to a different Region
- C) Your MFA expired
- D) You need to upgrade your support plan

<details><summary>Show answer</summary>

**B.** EC2 is a regional service. Always check the Region selector in the top-right corner first.
</details>

---

### Q8. Which of these is the best practice for the root user?
- A) Use it daily since it has full permissions
- B) Create access keys for it so scripts can use it
- C) Enable MFA and use it only for tasks that require root
- D) Share it with your team

<details><summary>Show answer</summary>

**C.** Lock root down with MFA and use an IAM admin user for daily work. Never create root access keys.
</details>

---

### Q9. A company moves from buying servers every 3 years to paying monthly for what it uses. Which cloud benefit is this?
- A) Go global in minutes
- B) Trade fixed expense (CapEx) for variable expense (OpEx)
- C) Economies of scale
- D) Increase speed and agility

<details><summary>Show answer</summary>

**B.** Up-front capital expense becomes a pay-as-you-go operating expense.
</details>

---

### Q10. What does Amazon CloudFront use to deliver content quickly to users around the world?
- A) Availability Zones
- B) Regions only
- C) Edge locations
- D) IAM users

<details><summary>Show answer</summary>

**C) Edge locations.** They cache content close to users.
</details>

---

## 🎤 Bonus: interview-style questions

Answer these **out loud**, as if an interviewer asked you. Write your answers in [05-my-notes.md](./05-my-notes.md).

1. "Explain cloud computing to someone who isn't technical."
2. "What's the difference between IaaS and PaaS? When would you choose each?"
3. "What's the first thing you do after creating a new AWS account?"
4. "How would you design an application to stay up if a data center fails?"

<details><summary>Show what a strong answer to #3 sounds like</summary>

> "First I secure the root user: strong password and MFA, and I never create access keys for it. Then I create an admin identity for daily work, ideally through IAM Identity Center or at least an IAM user in an admin group with MFA. Then I set up AWS Budgets alerts so unexpected spend is caught immediately. In a company setting I'd also turn on CloudTrail for auditing, but that's the minimum baseline."

Notice it's **specific**, **ordered**, and mentions **why**. That's what interviewers want.
</details>

---

## Score

| Score | What to do |
|-------|-----------|
| 9–10 | 🎉 Excellent. Move on to your notes. |
| 7–8 | 👍 Good. Reread the sections for the questions you missed. |
| 0–6 | 🔁 Reread Lessons 1 and 2 tomorrow morning before Day 2. No shame in it. |

---

⬅️ [Back to the lab](./03-lab-secure-aws-account.md) · ➡️ **Next:** [05-my-notes.md](./05-my-notes.md)
