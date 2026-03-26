# GitHub Setup Instructions

Your code is ready to push to GitHub. Follow these steps:

## Step 1: Create the GitHub Repository

1. Go to **github.com** and log in with your account (dadjokes-84)
2. Click the **+** icon (top right) → **New repository**
3. Fill in:
   - **Repository name:** `techbuddy`
   - **Description:** `Your Tech Support Buddy - Professional IT support service`
   - **Visibility:** Public (helps with SEO, shows your work)
   - **DO NOT initialize with README** (we already have one)
4. Click **Create repository**

## Step 2: Push Code to GitHub

After creating the repo, GitHub will show you commands. Copy/paste these into your terminal:

```bash
cd /home/openclaw/.openclaw/workspace/TechBuddy
git add .
git commit -m "Initial commit: TechBuddy website and project files"
git branch -M main
git remote add origin https://github.com/dadjokes-84/techbuddy.git
git push -u origin main
```

(Replace `dadjokes-84` with your actual GitHub username if different)

## Step 3: Verify on GitHub

1. Go to **github.com/dadjokes-84/techbuddy**
2. You should see all your files there (WEBSITE/, README.md, package.json, etc.)
3. Copy the repo URL (green "Code" button) for next step

## Step 4: Connect to Vercel

1. Go to **vercel.com** and sign up/log in with `gavinflure@gmail.com`
2. Click **Add New** → **Project**
3. Click **Import Git Repository**
4. Paste your GitHub repo URL: `https://github.com/dadjokes-84/techbuddy.git`
5. Click **Import**
6. Vercel will ask for settings — just click **Deploy** (defaults are fine)
7. Wait for deployment to complete (should be ~1-2 minutes)
8. You'll get a Vercel URL like `techbuddy-xxx.vercel.app`

## Step 5: Connect Your Domain

1. In Vercel, go to your project → **Settings** → **Domains**
2. Add domain: `techbuddy.tech`
3. Vercel will show you **nameservers**
4. Go to **Namecheap** → Your domain → **Manage** → **Nameservers**
5. Change nameservers to the ones Vercel provided
6. Wait 24-48 hours for DNS to propagate
7. Visit `techbuddy.tech` — your site should be live! 🎉

---

## Need Help?

If stuck on any step, let me know the error and I'll help troubleshoot.

---

**Timeline:**
- Steps 1-4: ~10 minutes
- Domain propagation: 24-48 hours
- You're live! 🚀
