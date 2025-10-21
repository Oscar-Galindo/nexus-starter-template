# ✅ Pre-GitHub Setup Checklist

**Complete these steps BEFORE pushing to GitHub**

---

## 1. 🧹 Clean Up the Repository

### Remove Client-Specific Content

```bash
# Check for any client-specific references
grep -r "Propellant\|Nexus\|Oscar\|vibe-website" src/ --include="*.ts" --include="*.tsx" --include="*.astro" 2>/dev/null | head -20

# Search for TODOs/FIXMEs that should be removed
grep -r "TODO\|FIXME" src/ --include="*.ts" --include="*.tsx" --include="*.astro"
```

### Remove Build Artifacts

```bash
# Clean build directories
rm -rf dist/
rm -rf .astro/
rm -rf node_modules/

# Verify they're gone
ls -la | grep -E "dist|.astro|node_modules"
# Should show: (no results)
```

### Verify `.gitignore` is Correct

```bash
cat .gitignore
```

**Should contain:**
```
node_modules/
dist/
.astro/
.env
.env.local
.DS_Store
*.log
.vscode/
.idea/
```

---

## 2. 📝 Document Verification

### Check All Required Files Exist

```bash
echo "📋 Checking documentation..."
[ -f "README.md" ] && echo "✅ README.md" || echo "❌ README.md MISSING"
[ -f "TEMPLATE-README.md" ] && echo "✅ TEMPLATE-README.md" || echo "❌ TEMPLATE-README.md MISSING"
[ -f "CLIENT-SETUP.md" ] && echo "✅ CLIENT-SETUP.md" || echo "❌ CLIENT-SETUP.md MISSING"
[ -f "SETUP.md" ] && echo "✅ SETUP.md" || echo "❌ SETUP.md MISSING"
[ -f "DEPLOYMENT.md" ] && echo "✅ DEPLOYMENT.md" || echo "❌ DEPLOYMENT.md MISSING"
[ -f "contentful-setup.md" ] && echo "✅ contentful-setup.md" || echo "❌ contentful-setup.md MISSING"
[ -f ".env.example" ] && echo "✅ .env.example" || echo "❌ .env.example MISSING"
[ -f "package.json" ] && echo "✅ package.json" || echo "❌ package.json MISSING"
[ -f "astro.config.mjs" ] && echo "✅ astro.config.mjs" || echo "❌ astro.config.mjs MISSING"
[ -d "docs" ] && echo "✅ docs/" || echo "❌ docs/ MISSING"
[ -d ".github" ] && echo "✅ .github/" || echo "❌ .github/ MISSING"
```

---

## 3. 🔐 Security Audit

### NO Secrets in Code

```bash
# Search for common secrets
echo "🔒 Scanning for hardcoded secrets..."
grep -r "api[_-]key\|api[_-]secret\|password\|token" src/ --include="*.ts" --include="*.tsx" --include="*.astro" --include="*.js" 2>/dev/null | grep -v "mock\|example\|placeholder" || echo "✅ No secrets found"

# Check .env.example only has empty values
grep -E "^[A-Z_]+=$" .env.example > /dev/null && echo "✅ .env.example has only empty values" || echo "⚠️  .env.example might have sample values"
```

### Git History Clean

```bash
# Verify no secrets in git history
git log --all --oneline --grep="password\|secret\|api.key" 2>/dev/null | wc -l
# Should show: 0

# Check for .env in git
git ls-files | grep "\.env$" 2>/dev/null
# Should show: (no results)
```

---

## 4. ⚙️ Configuration Verification

### `.env.example` Complete

```bash
echo "🔧 Checking .env.example..."
.env.example should have:

# Site
SITE_NAME=
SITE_URL=
SITE_TYPE=

# Contentful  
CONTENTFUL_SPACE_ID=
PUBLIC_CONTENTFUL_ACCESS_TOKEN=
CONTENTFUL_PREVIEW_TOKEN=

# Cloudinary
PUBLIC_CLOUDINARY_CLOUD_NAME=

# GoHighLevel
GHL_API_KEY=
GHL_LOCATION_ID=

# Optional
NEXUS_LICENSE_KEY=
NEXUS_AGENCY_ID=
```

**Run this check:**
```bash
required_vars="SITE_NAME CONTENTFUL_SPACE_ID PUBLIC_CONTENTFUL_ACCESS_TOKEN GHL_API_KEY GHL_LOCATION_ID PUBLIC_CLOUDINARY_CLOUD_NAME"
for var in $required_vars; do
  grep "^$var=" .env.example > /dev/null && echo "✅ $var" || echo "❌ $var MISSING"
done
```

### `package.json` Updated

```bash
# Verify package.json has correct metadata
grep -E '"name"|"version"|"description"' package.json | head -3
```

Should show something like:
```json
"name": "nexus-starter"
"version": "1.0.0"
"description": "Professional website builder..."
```

---

## 5. 🧪 Functionality Test

### Setup Script Works

```bash
# Test the setup script (non-destructive)
bash -n ./setup-client.sh  # Syntax check only
echo "✅ setup-client.sh syntax is valid"
```

### Build Works

```bash
# Quick build test (optional, takes time)
npm install --legacy-peer-deps 2>&1 | tail -5
npm run build 2>&1 | tail -10
# Check for errors
ls -la dist/ > /dev/null && echo "✅ Build successful" || echo "❌ Build failed"
```

---

## 6. 📚 Documentation Quality Check

### README.md is Generic

**Check:**
```bash
grep -i "oscar\|propellant\|vibe\|client\|specific" README.md
```

Should return: **(no results)** ← If you see anything, it needs to be generalized

### Links are Relative

```bash
# Check all markdown links use relative paths
grep -E "\[.+\]\(http" *.md docs/*.md 2>/dev/null | grep -v "https://docs\|https://astro\|https://contentful"
```

Should return: **(no results or only external service links)**

---

## 7. 🎯 Git Preparation

### Create `.gitignore` Entry for Template

Verify these are in `.gitignore`:
```bash
cat .gitignore
```

Should have:
```
# Dependencies
node_modules/

# Build output
dist/
.astro/

# Environment
.env
.env.local

# IDE
.vscode/
.idea/
*.swp
*.swo

# OS
.DS_Store
Thumbs.db

# Logs
*.log
npm-debug.log*
yarn-debug.log*
```

### Initialize Fresh Git (Optional)

If you want a clean history:
```bash
# Backup current .git
cp -r .git .git.backup

# Remove old git history
rm -rf .git

# Start fresh
git init
git add .
git commit -m "Initial commit: Nexus Starter Template"
```

---

## 8. 📋 Final Pre-GitHub Checklist

Run this verification script:

```bash
#!/bin/bash
echo "🚀 PRE-GITHUB VERIFICATION"
echo ""

# 1. Check files
echo "📁 Files..."
[ -f "README.md" ] && echo "  ✅ README.md" || echo "  ❌ README.md"
[ -f ".env.example" ] && echo "  ✅ .env.example" || echo "  ❌ .env.example"
[ -f "package.json" ] && echo "  ✅ package.json" || echo "  ❌ package.json"
[ -f "setup-client.sh" ] && echo "  ✅ setup-client.sh" || echo "  ❌ setup-client.sh"

# 2. Check no secrets
echo ""
echo "🔒 Security..."
if grep -r "api[_-]key.*=" src/ --include="*.ts" --include="*.tsx" 2>/dev/null | grep -v "example\|mock"; then
  echo "  ❌ Found hardcoded secrets!"
else
  echo "  ✅ No hardcoded secrets"
fi

# 3. Check no build artifacts
echo ""
echo "🧹 Cleanup..."
[ ! -d "node_modules" ] && echo "  ✅ node_modules removed" || echo "  ⚠️  node_modules exists"
[ ! -d "dist" ] && echo "  ✅ dist removed" || echo "  ⚠️  dist exists"
[ ! -d ".astro" ] && echo "  ✅ .astro removed" || echo "  ⚠️  .astro exists"

# 4. Git status
echo ""
echo "📦 Git..."
if [ -d ".git" ]; then
  uncommitted=$(git status --short 2>/dev/null | wc -l)
  echo "  Uncommitted files: $uncommitted"
  [ "$uncommitted" -eq 0 ] && echo "  ✅ Everything committed" || echo "  ⚠️  Uncommitted changes"
else
  echo "  ℹ️  No .git directory (will be created on GitHub)"
fi

echo ""
echo "✅ Pre-GitHub checklist complete!"
echo ""
echo "Next: Create GitHub repo and push"
```

Save and run:
```bash
chmod +x pre-github-check.sh
./pre-github-check.sh
```

---

## 9. 🎬 Before You Create the GitHub Repo

**DO THIS:**

1. ✅ Run through checklist above
2. ✅ Fix any issues found
3. ✅ Commit final cleanup: `git add . && git commit -m "chore: final template cleanup"`
4. ✅ Verify `.env` is in `.gitignore` (not accidentally committed)
5. ✅ Make sure no `node_modules/` or `dist/` folders

**THEN:**

1. Go to GitHub
2. Click "New Repository"
3. Name it: `nexus-starter` (or your preferred name)
4. Description: "Professional website builder for agencies. Build beautiful sites in minutes with Astro, Contentful, and GoHighLevel."
5. Public or Private (your choice)
6. DO NOT initialize with README (you already have one)
7. Create repository

**THEN:**

```bash
# Add remote to existing repo
git remote add origin https://github.com/yourusername/nexus-starter.git

# Push to GitHub
git branch -M main
git push -u origin main
```

---

## 10. 📊 Verification After Push

Once on GitHub:

1. ✅ Check repo has all files
2. ✅ Check `.env.example` is visible
3. ✅ Check docs render properly
4. ✅ Check `.env` is NOT visible
5. ✅ Check no `node_modules` folder

**Then:**

1. Go to Settings → Template repository
2. Check the "Template repository" checkbox
3. Add description, topics

---

## 📝 Checklist Summary

Before creating GitHub repo, verify:

- [ ] No client-specific data in code
- [ ] No `node_modules/`, `dist/`, `.astro/`
- [ ] No secrets or API keys hardcoded
- [ ] `.env.example` is complete
- [ ] All documentation files exist
- [ ] `.gitignore` is correct
- [ ] Setup script is executable
- [ ] README is generic
- [ ] package.json metadata correct
- [ ] All files committed to git

---

**Status**: Ready to Create GitHub Repo ✅

Once you've verified all above, you're ready to push to GitHub and enable template repository!

---

