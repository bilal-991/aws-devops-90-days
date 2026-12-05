# Lesson 2: AWS Global Infrastructure

!!! info ""

    30 minutes · 📖 Reading · Day 1

---

## Why should you care where the computers are?

Three reasons, and you'll hear them in every architecture discussion for the rest of your career:

1. **Speed (latency).** Data travels at a finite speed. A user in Karachi gets a faster response from a server in Mumbai or Bahrain than from one in Virginia.
2. **Resilience.** Buildings lose power. Floods happen. Fiber cables get cut. If your app runs in only one place, it goes down with that place.
3. **Law (data residency).** Some countries and industries require that data stays inside a specific country.

AWS solves all three with three building blocks: **Regions**, **Availability Zones** and **edge locations**.

---

## 1. Regions 🌍

!!! abstract "Definition"

    **A Region is a separate geographic area where AWS has a cluster of data centers.**

Examples:

| Region code | Location |
|-------------|----------|
| `us-east-1` | N. Virginia, USA |
| `eu-west-1` | Ireland |
| `ap-south-1` | Mumbai, India |
| `me-south-1` | Bahrain |
| `ap-southeast-1` | Singapore |

AWS has more than 30 Regions around the world, and keeps adding more.

### Key facts about Regions

- **Regions are isolated from each other.** A problem in one Region doesn't affect another. That's on purpose.
- **Your data stays in the Region you choose**, unless you explicitly copy it somewhere else.
- **Most AWS services are regional.** If you create a server in `ap-south-1`, you won't see it while the console is set to `us-east-1`. (This confuses every beginner at least once. "Where did my server go?!" Check the Region selector in the top-right corner.)
- **A few services are global**, like IAM (users and permissions) and Route 53 (DNS).

### How to choose a Region

Ask four questions, in this order:

1. **Compliance.** Does the law require data to stay in a certain country?
2. **Latency.** Where are most of my users?
3. **Service availability.** Does this Region offer the services I need? (New services launch in some Regions first.)
4. **Price.** Prices differ slightly between Regions.

!!! info "For learning"

    `us-east-1` (N. Virginia) is a common choice. It's usually among the cheapest and gets new services first. Just stick with **one Region** for all your labs so you always know where your resources are.

---

## 2. Availability Zones (AZs) 🏢🏢🏢

!!! abstract "Definition"

    **An Availability Zone is one or more separate data centers inside a Region, with its own power, cooling and networking.**

Each Region has **at least 3 AZs** (most new Regions launch with 3).

```
            Region: ap-south-1 (Mumbai)
   ┌───────────────────────────────────────────────┐
   │                                               │
   │   ┌───────────┐  ┌───────────┐  ┌───────────┐ │
   │   │   AZ a    │  │   AZ b    │  │   AZ c    │ │
   │   │ ap-south- │  │ ap-south- │  │ ap-south- │ │
   │   │    1a     │  │    1b     │  │    1c     │ │
   │   │ 🏢 🏢     │  │ 🏢        │  │ 🏢 🏢     │ │
   │   └─────┬─────┘  └─────┬─────┘  └─────┬─────┘ │
   │         └──── fast private fiber ─────┘       │
   └───────────────────────────────────────────────┘
```

### Key facts about AZs

- AZs in the same Region are **far enough apart** that a fire, flood or power cut in one shouldn't affect the others.
- They're **close enough** and connected by fast private fiber, so data moves between them with very low delay (single-digit milliseconds).
- AZ names look like the Region plus a letter: `us-east-1a`, `us-east-1b`, and so on.

### ⭐ The golden rule of high availability

!!! success "The golden rule"

    **Always run production workloads in at least 2 Availability Zones.**

If you run one server in one AZ and that AZ fails, your app is down. If you run servers in two AZs behind a load balancer, one AZ can fail and your users won't even notice.

You'll build exactly this on **Day 35**: a load balancer in front of servers spread across 2 AZs. Then you'll deliberately kill a server and watch AWS heal it. That's one of the best feelings in this whole course.

---

## 3. Edge locations ⚡

!!! abstract "Definition"

    **An edge location is a small AWS site, placed in many cities around the world, that caches content close to users.**

There are hundreds of edge locations, far more than Regions.

They're used by:
- **Amazon CloudFront**, AWS's content delivery network (CDN). It caches images, videos and web pages near your users so they load fast.
- **Amazon Route 53**, AWS's DNS service.

### Example

Your website runs in `us-east-1`. A user in Lahore opens it.
- **Without CloudFront:** every image travels from Virginia to Lahore. Slow.
- **With CloudFront:** the first request fetches the image from Virginia and caches it at a nearby edge location. Everyone in the area after that gets it from the nearby edge. Fast.

---

## 4. Putting it together

```
AWS Global Infrastructure
│
├── Regions (30+)              ← Where you choose to run your resources
│   └── Availability Zones     ← 3+ per Region, for high availability
│       └── Data centers       ← Physical buildings (AWS manages these)
│
└── Edge locations (hundreds)  ← Cache content near users (CloudFront, Route 53)
```

| Concept | What it is | You use it for |
|---------|-----------|----------------|
| **Region** | A geographic area | Compliance, latency, disaster recovery across Regions |
| **Availability Zone** | Isolated data center(s) in a Region | High availability, surviving a data center failure |
| **Edge location** | Small cache site near users | Fast content delivery and DNS |

---

## 🏆 How this shows up in the DevOps Pro exam

You won't be asked "what is an AZ?" at the Professional level. You'll get scenarios like:

!!! question "Exam-style scenario"

    *"A company's application runs on EC2 in a single Availability Zone. Last month an AZ outage caused 4 hours of downtime. What should a DevOps engineer do to improve availability with the LEAST operational overhead?"*

The answer will involve an **Auto Scaling group across multiple AZs behind a load balancer**. Today you learned *why* that's the answer. By Day 35 you'll have built it.

---

⬅️ [Previous lesson](./01-lesson-cloud-computing.md) · ➡️ **Next:** [03-lab-secure-aws-account.md](./03-lab-secure-aws-account.md)
