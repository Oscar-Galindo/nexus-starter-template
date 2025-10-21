# 🚀 Push to GitHub: nexus-starter-template

**Repository Created:** `nexus-starter-template`

Follow these steps to push your code and configure it as a template repository.

---

## Step 1: Configure Git Remote

```bash
# Replace YOUR_USERNAME with your actual GitHub username
git remote add origin https://github.com/YOUR_USERNAME/nexus-starter-template.git

# Verify the remote was added
git remote -v
# Should show:
# origin  https://github.com/YOUR_USERNAME/nexus-starter-template.git (fetch)
# origin  https://github.com/YOUR_USERNAME/nexus-starter-template.git (push)
```

---

## Step 2: Clean Up Before Push

```bash
# Remove any build artifacts
rm -rf dist/ .astro/ node_modules/

# Verify they're gone
ls -la | grep -E "dist|.astro|node_modules"
# Should show: (no results)

# Check git status
git status
# Should show: working tree clean
```

---

## Step 3: Push to GitHub

```bash
# Rename branch to main (GitHub default)
git branch -M main

# Push to GitHub
git push -u origin main

# Verify with:
git remote -v
git branch -a
```

**Expected output:**
```
Branch 'main' set up to track remote branch 'main' from 'origin'.
```

---

## Step 4: Verify on GitHub

1. Go to **https://github.com/YOUR_USERNAME/nexus-starter-template**
2. Verify you see:
   - ✅ All your files (README.md, src/, package.json, etc.)
   - ✅ `.env.example` visible
   - ✅ `.github/` folder with templates
   - ✅ Documentation files (TEMPLATE-README.md, CLIENT-SETUP.md, etc.)
   - ✅ NO `node_modules` folder
   - ✅ NO `dist` folder
   - ✅ NO `.env` file (should be hidden by .gitignore)

---

## Step 5: Enable as Template Repository

### In GitHub:

1. Go to **Settings** tab
2. Scroll down to **Template repository** section
3. ✅ Check the box: "Template repository"
4. Click **Save**

**Result:** Users will see "Use this template" button instead of "Fork"

---

## Step 6: Add Repository Description & Topics

### Repository Details:

1. Go to repo main page
2. Click the gear icon (⚙️) next to "About"
3. Fill in:

**Description:**
```
Professional website builder for agencies. Build beautiful, high-performance sites in minutes with Astro, Contentful CMS, and GoHighLevel CRM integration.
```

**Topics:**
Add these tags:
- `astro`
- `react`
- `template`
- `starter-kit`
- `headless-cms`
- `contentful`
- `gohighlevel`
- `website-builder`

4. Click **Save changes**

---

## Step 7: Verify Template Settings

Go back to repo and verify:
- ✅ "Use this template" button appears (instead of Fork)
- ✅ Description is visible
- ✅ Topics are listed
- ✅ All documentation links work

---

## Step 8: Test the Template Workflow

### Test it works by using it:

1. Go to your repo page
2. Click **"Use this template"**
3. Create a test repo name (e.g., `test-nexus-site`)
4. Select Public
5. Click **"Create repository from template"**

**This creates a NEW repo with your code but fresh git history** ✅

---

## ✅ Template Setup Complete!

Your template is now live and ready for clients!

### What clients can do now:

```bash
# Option 1: Use GitHub template button
# On your GitHub repo, click "Use this template"
# Creates new repo automatically

# Option 2: Clone and setup
git clone https://github.com/yourusername/nexus-starter-template.git my-site
cd my-site
./setup-client.sh
nano .env
npm run dev
```

---

## 📋 Quick Reference

| What | Where |
|------|-------|
| Repo URL | `https://github.com/YOUR_USERNAME/nexus-starter-template` |
| Template Button | Yes ✅ |
| Use Cases | Churches, Businesses, Any website |
| Setup Time | ~5 minutes |
| Tech Stack | Astro + React + Contentful + GoHighLevel |

---

## 🎯 Marketing Your Template

Share it at:
- Developer communities (Dev.to, HackerNews, Reddit r/webdev)
- Product Hunt (when ready)
- Your portfolio
- Agency network
- Twitter/X
- LinkedIn

**Example post:**
> Just released Nexus Starter — a production-ready template for building beautiful agency websites in minutes. Built with Astro, Contentful CMS, and GoHighLevel. Check it out! 🚀

---

## 📞 Support Workflow

When clients use your template:

1. They click "Use this template"
2. GitHub creates repo for them
3. They clone locally
4. They run `./setup-client.sh`
5. They add their API keys to `.env`
6. They run `npm run dev`
7. They customize and deploy

**Your docs handle all of this!** Point them to TEMPLATE-README.md for questions.

---

## 🔄 Updating the Template

When you improve the template:

```bash
# Make changes locally
# Edit files, test, etc.

# Commit and push
git add .
git commit -m "feat: add new feature to template"
git push origin main
```

Existing clones won't auto-update, but new projects created from template will have latest version.

---

**Status:** ✅ Template Repository Live

Your nexus-starter-template is now a professional, distributable starter kit!

---

