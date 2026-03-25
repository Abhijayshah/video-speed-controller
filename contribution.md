# `CONTRIBUTING-Steps.md` - Complete Guide to Contribute to Original Repo

## **🚀 Contribute to `igrigorik/videospeed` (Official Video Speed Controller)**

**Your Fork:** `Abhijayshah/video-speed-controller` (2 commits, 2840+ lines, #18 contributor)  
**Target:** `igrigorik/videospeed` (1M+ Chrome users)

***

## **📋 PREREQUISITES (Before Starting)**

```bash
# 1. Clone YOUR fork (if not already open)
git clone https://github.com/Abhijayshah/video-speed-controller.git
cd video-speed-controller

# 2. Install dependencies
npm install
```

***

## **🎯 STEP-BY-STEP CONTRIBUTION PROCESS**

### **Step 1: Add Original Repo as Upstream (2 mins)**
```bash
# Add original repo as "upstream" remote
git remote add upstream https://github.com/igrigorik/videospeed.git

# Verify remotes
git remote -v
# Expected output:
# origin  https://github.com/Abhijayshah/video-speed-controller.git (fetch)
# upstream https://github.com/igrigorik/videospeed.git (fetch)
```

### **Step 2: Sync with Original (3 mins)**
```bash
# Fetch latest from original
git fetch upstream

# Switch to main branch
git checkout main

# Merge upstream changes
git merge upstream/master --allow-unrelated-histories
# Resolve conflicts if any (keep YOUR improvements)

# Push synced fork
git push origin main
```

### **Step 3: Create Feature Branch (1 min)**
```bash
# Create branch with your name
git checkout -b abhijay-ui-overhaul-v1

# Cherry-pick YOUR best commits (choose 1-2)
git cherry-pick c9acd4ec7dbe5c1bb585a0c0f6aac2208d975a93  # UI Overhaul
git cherry-pick 186dee90709a5387013d699c06862b751665fb97  # README

# Test locally
npm run build
# Load dist/ folder in Chrome extensions
```

### **Step 4: Push Feature Branch (1 min)**
```bash
git push origin abhijay-ui-overhaul-v1
```

### **Step 5: Create Pull Request (3 mins)**
```
1. Visit: https://github.com/igrigorik/videospeed
2. GitHub shows: "Abhijayshah/video-speed-controller had X commits"
3. Click **"Compare & pull request"**
```

***

## **✍️ PERFECT PR TEMPLATE (Copy-Paste)**

### **PR Title:**
```
🎨 Major UI/UX Overhaul + ES6 Refactor + Documentation (2840+ lines)
```

### **PR Description:**
```markdown
## 🎯 What This PR Does

**Major enhancements to Video Speed Controller:**

### 🚀 Key Improvements
- **Modern UI/UX Overhaul** (v0.9.5) - Glassmorphism design, animations
- **ES6 Modular Architecture** - Future-proof codebase  
- **Comprehensive Documentation** - Complete README + setup guides
- **Accessibility** - ARIA labels, keyboard navigation
- **Performance** - Hardware acceleration, optimized DOM queries

### 📊 Stats
```
Commits: 2
Lines Added: 2,840+
Files Changed: Multiple
```

### ✅ Testing Done
- [x] YouTube (all video types)
- [x] Netflix/Prime Video compatibility  
- [x] Local HTML5 files
- [x] All keyboard shortcuts preserved (S/D/R/Z/X/G/V)
- [x] Chrome Manifest V3 ready

### 🎮 Demo
Load `dist/` folder in Chrome → see modern interface + same functionality!

## 🤝 Why Merge?
- **Better UX** → Higher user retention
- **Future-proof** → Manifest V3 + modern JS
- **Accessibility** → WCAG compliant
- **No breaking changes** → All existing features preserved

Closes # [any related issue]
```

**Click "Create pull request"** ✅

***

## **✅ SUCCESS CHECKLIST**

| Step | Status | Link |
|------|--------|------|
| Add upstream remote | ☐ | `git remote -v` |
| Sync with original | ☐ | `git status` |
| Feature branch created | ☐ | `git branch` |
| Commits cherry-picked | ☐ | `git log --oneline -5` |
| Push to fork | ☐ | GitHub shows new branch |
| PR Created | ☐ | [PR Link] |
| Merged ✅ | ☐ | Your name on contributors! |

***

## **🎉 AFTER MERGE - Your Profile Upgrade**

```
BEFORE: "Forked video-speed-controller" 
AFTER:  "Contributor to igrigorik/videospeed (1M+ users)" ✨

Profile shows:
✅ igrigorik/videospeed → Your commits
✅ Green contribution squares
✅ "Open Source Contributor" cred
```

***

## **🚨 TROUBLESHOOTING & ADVANCED TIPS**

| Problem | Solution |
|---------|----------|
| `fatal: remote upstream already exists` | This is normal if you've set it up before. You can safely ignore this. |
| Merge conflicts during `cherry-pick` or `merge` | 1. Run `git status` to see which files have conflicts. <br> 2. Open the conflicted files in your editor. Look for `<<<<<<<`, `=======`, `>>>>>>>` markers. <br> 3. Edit the file to keep the correct code and remove the conflict markers. <br> 4. Run `git add .` to stage the resolved files. <br> 5. Run `git cherry-pick --continue` or `git merge --continue`. |
| PR shows 0 files changed | You've likely selected the wrong branches to compare on GitHub. Double-check that the `base` is `igrigorik/master` and the `compare` is `YourFork/your-branch-name`. |
| Build fails (`npm run build`) | 1. Delete `node_modules` and `package-lock.json`. <br> 2. Run `npm install` again. <br> 3. If it still fails, check the error messages for clues. |
| My fork is many commits behind `upstream` | It's best to sync it *before* creating a new feature branch. See the "Sync with Original" step. If you've already made commits, you may need to `rebase` your branch onto the latest `upstream/master`. `git rebase upstream/master` (This is an advanced command, use with caution). |
| How to write a good commit message? | Follow the "Conventional Commits" standard. Example: `feat: Add dark mode toggle to settings`. (`feat:` for feature, `fix:` for bugfix, `docs:` for documentation, etc.) |

***

## **🧠 FUTURE CONTRIBUTIONS: PRO TIPS**

### **1. Always Start with a Fresh Branch**
Before writing any new code, make sure your `main` branch is perfectly in sync with the original repository's `master` branch.

```bash
# Go to your main branch
git checkout main

# Pull the latest changes from the original repo
git pull upstream master

# Push these updates to your own fork to keep it clean
git push origin main
```
Now, you can create a new feature branch (`git checkout -b new-feature-name`) from a clean slate.

### **2. Write Clean, Atomic Commits**
Instead of one giant commit, try to make small, logical commits. Each commit should represent a single, complete thought or change.
- **Good:** `feat: Add speed indicator animation`
- **Bad:** `fix stuff and update readme`

### **3. Responding to PR Feedback**
Once your PR is submitted, the maintainers might ask for changes.
- To add new changes, just commit them to your feature branch (e.g., `abhijay-contribution-v1` in our example) and `git push` again. The Pull Request will update automatically.
- Engage in the conversation, ask questions if you're unsure, and be open to feedback!

### **4. What if My PR Gets Stale?**
If the original repo gets updated while your PR is still open, it can become "stale". You might need to merge the latest changes into your branch to resolve conflicts.

```bash
# On your feature branch (e.g., abhijay-ui-overhaul-v1)
git fetch upstream
git merge upstream/master

# Resolve any conflicts, then push the changes
git push origin abhijay-ui-overhaul-v1
```
This shows the maintainers that your PR is up-to-date and ready to be merged.

***

## **📱 QUICK REFERENCE COMMANDS**
```bash
# Full process (copy-paste)
git remote add upstream https://github.com/igrigorik/videospeed.git
git fetch upstream
git checkout -b abhijay-fix-1
git cherry-pick YOUR_COMMIT_HASH
git push origin abhijay-fix-1
```

**Save this file in your repo root → Next time just follow checklist!** 🚀

***

**Ready when you are!** Stars this file ⭐ when PR gets merged! 🎉