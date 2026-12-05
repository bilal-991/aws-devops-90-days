# Lab 1: Create and Secure Your AWS Account

!!! info ""

    60 minutes · 🛠 Hands-on · Day 1

---

## Why this lab matters more than it looks

Here's something that happens to beginners every single week:

!!! danger "A true story"

    Someone creates an AWS account, uses the root login for everything, skips MFA, and later pastes an access key into a public GitHub repo. Within hours, automated bots find the key and launch dozens of servers to mine cryptocurrency. The owner wakes up to a bill of several thousand dollars.

Bots scan GitHub for AWS keys **constantly**. This is not a rare story.

Today's lab makes sure that never happens to you. When you're done, your account will be set up the way a professional sets up a real company account.

---

## What you'll need

- [ ] An email address you check regularly (don't use one you might lose access to)
- [ ] A phone number
- [ ] A debit or credit card (AWS requires one for verification, even for free usage)
- [ ] An authenticator app on your phone: **Google Authenticator**, **Microsoft Authenticator** or **Authy**

---

## Step 1: Create your AWS account (15 min)

1. Go to **https://aws.amazon.com** and click **Create an AWS Account**.
2. Enter your email and an **account name**, for example `bilal-devops-lab`.
3. Verify your email with the code AWS sends you.
4. Create a **strong root password**: at least 16 characters. Store it in a password manager.
5. Fill in contact information. Choose **Personal** account type.
6. Enter card details. AWS may place a small temporary hold to verify the card.
7. Verify your phone number.
8. **Choose your plan.**

### 💰 Which plan to pick

AWS changed its free tier in July 2025. New accounts now choose between:

| Plan | What it means |
|------|---------------|
| **Free plan** ✅ | You get free credits to explore, and **you cannot be charged** while on this plan. It lasts for a limited period (around 6 months) or until the credits run out, and some services aren't available on it. |
| **Paid plan** | Full access to every service. You still get the free credits, but charges beyond them go to your card. |

**👉 Pick the Free plan if it's offered.** It's the safest choice while you learn. You can upgrade later when a lab needs a service that the free plan doesn't include.

!!! warning ""

    AWS updates these offers from time to time. Read the screen carefully at sign-up and go with whatever option protects you from charges.

9. Choose **Basic support (free)**.
10. Click **Complete sign up**. Account activation can take a few minutes up to a few hours.

---

## Step 2: Understand the root user (2 min, read this)

The email and password you just used belong to the **root user**.

!!! warning "Root has unlimited power"

    **The root user can do *anything* in the account, including closing it and changing payment details. Nothing can restrict it.**

That's why professionals follow this rule:

!!! danger "The professional rule"

    **Use the root user only for the few tasks that require it. Lock it down with MFA. Then use a separate admin user for daily work.**

Tasks that *require* root are rare: changing account settings, closing the account, and a few billing tasks. That's about it.

---

## Step 3: Turn on MFA for the root user (10 min) 🔐

**MFA (multi-factor authentication)** means logging in needs two things: something you **know** (password) and something you **have** (your phone). Even if someone steals your password, they can't log in.

1. Sign in at **https://console.aws.amazon.com** as the root user.
2. Click your **account name** in the top-right corner → **Security credentials**.
3. Under **Multi-factor authentication (MFA)**, click **Assign MFA device**.
4. Device name: `root-phone`. Choose **Authenticator app**. Click **Next**.
5. Open the authenticator app on your phone and **scan the QR code**.
6. Enter **two consecutive codes** from the app (wait for the code to change between them).
7. Click **Add MFA**.

✅ **Check:** sign out and sign back in. AWS should ask for an MFA code after your password.

!!! tip ""

    Save the QR code or secret key somewhere safe and offline. If you lose your phone without a backup, recovering a root account is slow and painful.

---

## Step 4: Let IAM users see billing (3 min)

By default, **only root can see billing**, even if another user is an admin. We'll fix that so your admin user can check costs.

1. As root, click your account name (top right) → **Account**.
2. Scroll to **IAM user and role access to Billing information** → **Edit**.
3. Check **Activate IAM Access** → **Update**.

---

## Step 5: Create your daily admin user (15 min) 👤

Now we create the user you'll actually use every day.

### 5a. Create an admin group

Professionals give permissions to **groups**, not to individual users. Then adding a new team member is just "add them to the right group."

1. In the search bar at the top, type **IAM** and open it.
2. Left menu → **User groups** → **Create group**.
3. Group name: `Admins`
4. In the permissions list, search for and check **`AdministratorAccess`**.
5. Click **Create user group**.

### 5b. Create the user

1. Left menu → **Users** → **Create user**.
2. User name: `bilal-admin` (or your own name plus `-admin`).
3. Check **Provide user access to the AWS Management Console**.
4. If AWS asks whether to use IAM Identity Center, choose **I want to create an IAM user** for now. (We'll learn Identity Center properly on Day 19.)
5. Choose **Custom password** and set a strong one. **Uncheck** "Users must create a new password at next sign-in" (it's just you).
6. **Next** → **Add user to group** → check **Admins** → **Next** → **Create user**.
7. On the final screen, **copy the console sign-in URL**. It looks like:
   ```
   https://123456789012.signin.aws.amazon.com/console
   ```
   Bookmark it. This is your new daily login page.

### 5c. Turn on MFA for the admin user too

1. IAM → **Users** → click `bilal-admin` → **Security credentials** tab.
2. **Assign MFA device** → Authenticator app → device name `admin-phone` → scan → two codes → **Add MFA**.

### 5d. (Optional) Give your account a friendly alias

1. IAM → **Dashboard** → **Account alias** → **Create**.
2. Enter something like `bilal-devops-lab`.
3. Your login URL becomes `https://bilal-devops-lab.signin.aws.amazon.com/console`, which is much easier to remember.

✅ **Check:** sign out of root. Sign in with the new URL as `bilal-admin` + password + MFA code. **From now on, use only this user.**

---

## Step 6: Set up a budget so you're never surprised (10 min) 💰

Even on the free plan, it's a professional habit to always have cost alerts. You'll do this in every real job.

1. Signed in as `bilal-admin`, search for **Budgets** (under Billing and Cost Management) and open it.
2. Click **Create budget**.
3. Choose **Use a template (simplified)**.
4. Select **Zero spend budget**. This emails you the moment you spend even one cent beyond the free tier.
5. Budget name: `zero-spend-alert`. Enter your email. Click **Create budget**.

Now create a second safety net:

6. **Create budget** → **Use a template** → **Monthly cost budget**.
7. Name: `monthly-10-usd`. Amount: **10**. Enter your email.
8. Click **Create budget**.

AWS will now email you when actual spend crosses thresholds of that $10, and when it forecasts you'll go over.

✅ **Check:** go to **Budgets** and confirm you see both `zero-spend-alert` and `monthly-10-usd`.

---

## Step 7: Pick your home Region (2 min) 🌍

1. In the top-right corner of the console, click the **Region selector**.
2. Choose one Region for all your labs. `us-east-1` (N. Virginia) is a good default.
3. Write it in your notes. Whenever you can't find a resource later, **check this selector first**.

---

## 🚫 The security rules you follow from today

| ✅ Always | ❌ Never |
|-----------|---------|
| Use `bilal-admin` for daily work | Use root for daily work |
| Keep MFA on every human user | Create access keys for the root user |
| Delete lab resources when finished | Paste access keys into code, chats or GitHub |
| Check the Region selector | Ignore a billing alert email |

---

## 🏁 Lab completion checklist

- [ ] AWS account created and activated
- [ ] Root user has MFA
- [ ] IAM access to billing is activated
- [ ] `Admins` group exists with `AdministratorAccess`
- [ ] `bilal-admin` user exists, is in `Admins`, and has MFA
- [ ] I can sign in as `bilal-admin` with my sign-in URL
- [ ] `zero-spend-alert` budget created
- [ ] `monthly-10-usd` budget created
- [ ] Home Region chosen and written down

When every box is checked, you've done what many companies fail to do on their production accounts. Seriously.

!!! tip "Portfolio tip"

    take screenshots of your IAM users page and Budgets page. **Before saving them, blur or crop out your 12-digit account ID and email.** Put them in a `screenshots/` folder in this day's directory.

---

## 🧯 Troubleshooting

| Problem | Fix |
|---------|-----|
| "Your account is not yet activated" | Wait up to 24 hours. Check your email for a confirmation. |
| MFA codes rejected | Your phone's clock may be off. Turn on automatic date/time in phone settings. |
| Admin user can't see Billing | Redo Step 4 as root. |
| "Access denied" when creating a budget | Make sure you're signed in as `bilal-admin` and Step 4 is done. |
| Card declined | Some debit cards block international online payments. Enable them in your bank app, or try another card. |

---

⬅️ [Previous lesson](./02-lesson-aws-global-infrastructure.md) · ➡️ **Next:** [04-quiz.md](./04-quiz.md)
