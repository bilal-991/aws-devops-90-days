# Lesson 1: What Cloud Computing Really Is

!!! info ""

    60 minutes · 📖 Reading · Day 1

---

## 1. Start with a story

Imagine it's 2005 and you want to launch a website for your small business.

Here's what you'd have to do:

1. **Buy a server.** A physical machine, maybe $3,000.
2. **Wait for delivery.** Two to six weeks.
3. **Find a place to put it.** It needs power, cooling, security and a fast internet connection, so you rent space in a data center.
4. **Install everything yourself.** Operating system, web server, database, security patches.
5. **Guess your traffic.** Buy too small and your site crashes when it gets popular. Buy too big and you've wasted money on a machine that sits idle.
6. **Fix it when it breaks.** A hard disk dies at 2 a.m.? That's your problem now.

Now imagine the same goal today:

1. Log in to AWS.
2. Click a few buttons, or run one command.
3. **Two minutes later**, your server is running.
4. When traffic grows, add more servers automatically. When it drops, remove them.
5. Pay only for the hours you used.

**That difference is cloud computing.**

---

## 2. The definition (worth memorizing)

!!! abstract "Definition (memorize this)"

    **Cloud computing is the on-demand delivery of IT resources (compute, storage, databases, networking and more) over the internet, with pay-as-you-go pricing.**

Break it into pieces:

| Phrase | What it means |
|--------|---------------|
| **On-demand** | You get it when you ask, in minutes, with no human approval and no waiting for hardware. |
| **IT resources** | Servers, storage, databases, networks: anything you'd otherwise buy and run yourself. |
| **Over the internet** | You never touch the hardware. You control it through a website, a command line or code. |
| **Pay-as-you-go** | Like an electricity bill. Use more, pay more. Stop using it, stop paying. |

### 🧠 The analogy I use

Think about **electricity**.

A hundred years ago, factories built their own power generators. Today, nobody does that; you plug into the grid and pay for what you use. The power company handles the generators, the maintenance and the scaling.

**AWS is the power grid for computing.** You plug in, use what you need and pay for what you use.

---

## 3. The six advantages of cloud computing

AWS lists six benefits of the cloud. These show up in exams **and** in interviews, so learn them well.

### 1️⃣ Trade fixed expense for variable expense
**Before:** spend a lot of money up front on servers (called *CapEx*, capital expenditure).
**Cloud:** pay a little each month for what you use (called *OpEx*, operational expenditure).

### 2️⃣ Benefit from massive economies of scale
AWS buys hardware for millions of customers, so it gets much lower prices than you ever could, and passes some of those savings on.

### 3️⃣ Stop guessing capacity
No more "will 2 servers be enough?" Scale up when you need it, scale down when you don't.

### 4️⃣ Increase speed and agility
Trying a new idea used to take weeks of buying hardware. Now it takes minutes, and if the idea fails, you delete it and stop paying.

### 5️⃣ Stop spending money running and maintaining data centers
Focus on **your product**, not on air conditioning, power supplies and broken disks.

### 6️⃣ Go global in minutes
Deploy your app in Europe, Asia and America the same afternoon.

!!! tip "Interview tip"

    If someone asks "Why would a company move to the cloud?", answer with 2–3 of these and a real example. For instance: "An e-commerce site gets 10x traffic during a sale. With the cloud they scale up for that week and scale back down after, instead of buying servers that sit idle all year."

---

## 4. The three service models: IaaS, PaaS, SaaS

This is the single most important idea in today's lesson.

The question is: **How much do *you* manage, and how much does the provider manage?**

### 🍕 The pizza analogy

| Model | Pizza version | Who does what |
|-------|---------------|---------------|
| **On-premises** | Make pizza at home | You buy everything: dough, oven, gas, table. You do it all. |
| **IaaS** | Take-and-bake | The shop gives you the ingredients and the oven. You bake and serve. |
| **PaaS** | Pizza delivery | They make and bake it. You provide the table and drinks. |
| **SaaS** | Dine at a restaurant | You just eat. Everything else is handled for you. |

### The technical version

```
                 On-Premises   IaaS        PaaS        SaaS
                 ───────────   ────        ────        ────
Applications     YOU           YOU         YOU         Provider
Data             YOU           YOU         YOU         Provider
Runtime          YOU           YOU         Provider    Provider
Operating System YOU           YOU         Provider    Provider
Virtualization   YOU           Provider    Provider    Provider
Servers          YOU           Provider    Provider    Provider
Storage          YOU           Provider    Provider    Provider
Networking       YOU           Provider    Provider    Provider
```

### With real examples

**IaaS: Infrastructure as a Service**
You rent raw building blocks: virtual machines, disks, networks. You install and manage the operating system and everything above it.
- AWS example: **Amazon EC2** (virtual servers)
- You get: the most control and flexibility
- You manage: OS updates, security patches, software

**PaaS: Platform as a Service**
You bring your code; the platform runs it. No servers to patch.
- AWS examples: **AWS Elastic Beanstalk**, **AWS Lambda** (often called "serverless")
- You get: speed. Push code and it runs.
- You manage: your application and your data

**SaaS: Software as a Service**
Finished software you simply use.
- Examples: **Gmail**, **Zoom**, **Dropbox**, **Microsoft 365**
- You manage: your account and your data

!!! success "Why a DevOps engineer cares"

    Your job is often choosing the right level. A team that doesn't want to patch servers? Move them toward PaaS or containers. A legacy app that needs a specific OS setting? IaaS. You'll make these calls every week.

---

## 5. The three deployment models

Where does the cloud actually live?

| Model | What it is | Example |
|-------|-----------|---------|
| **Public cloud** | Everything runs on a provider's infrastructure, shared securely with other customers | A startup running fully on AWS |
| **Private cloud (on-premises)** | Infrastructure used by one organization only, usually in its own data center | A bank running VMware in its own building |
| **Hybrid cloud** | A mix: some systems on-premises, connected to the public cloud | A hospital keeping patient records on-site and running its website on AWS |

---

## 6. The shared responsibility model

Security in AWS is **shared** between AWS and you. This is tested on every AWS exam, so learn this one sentence:

!!! abstract "Remember this one sentence"

    **AWS is responsible for security *OF* the cloud. You are responsible for security *IN* the cloud.**

| AWS handles (OF the cloud) | You handle (IN the cloud) |
|----------------------------|---------------------------|
| Physical data centers, guards, cameras | Who can log in to your account (IAM) |
| Hardware, cables, power | Your data and whether it's encrypted |
| The virtualization layer | Operating system patches on your EC2 servers |
| The global network | Firewall rules (security groups) |
| | Your application code |

### Real-world lesson

Most cloud data leaks are **not** because AWS was hacked. They happen because a customer:
- left a storage bucket publicly readable,
- put an access key in a public GitHub repo, or
- didn't turn on MFA.

All three are on the **customer** side. That's why the lab today starts with security, before anything else.

---

## 7. A quick look at AWS itself

**Amazon Web Services (AWS)** launched in 2006 and is the largest cloud provider in the world. It offers over 200 services. **Don't panic about that number.** A working DevOps engineer uses maybe 30–40 regularly, and we'll learn the important ones one by one.

The main competitors you'll hear about:
- **Microsoft Azure**
- **Google Cloud Platform (GCP)**

The concepts you learn on AWS (VMs, networks, IAM, containers, CI/CD) transfer to all of them.

---

## ✅ Lesson summary

1. **Cloud computing** = on-demand IT resources over the internet, pay-as-you-go.
2. **Six benefits:** variable expense, economies of scale, stop guessing capacity, speed, no data centers to run, go global in minutes.
3. **IaaS** (EC2) → **PaaS** (Elastic Beanstalk, Lambda) → **SaaS** (Gmail): each step up, you manage less.
4. **Deployment models:** public, private, hybrid.
5. **Shared responsibility:** AWS secures the cloud; you secure what you put in it.

---

⬅️ [Back to Day 1](./index.md) · ➡️ **Next:** [02-lesson-aws-global-infrastructure.md](./02-lesson-aws-global-infrastructure.md)
