# Upload Vibeai to GitHub - Step by Step Guide
# For user: haricm-casv

## 🎯 Quick Start - Follow These Steps

### Step 1: Create Repository on GitHub (Do this first!)

1. Open your browser and go to: https://github.com/new
2. Sign in with username: **haricm-casv**
3. Fill in the repository details:
   - **Repository name**: `vibeai-website`
   - **Description**: `Vibeai - AI Innovation Club website for CAS Vattamkulam with AI-generated images`
   - **Visibility**: Choose "Public" (recommended) or "Private"
   - ⚠️ **IMPORTANT**: Do NOT check any of these boxes:
     - [ ] Add a README file
     - [ ] Add .gitignore
     - [ ] Choose a license
   - Click **"Create repository"**

### Step 2: Connect and Push Your Code

After creating the repository, GitHub will show you some commands. 
**IGNORE THOSE** and use the commands below instead (they're ready to go):

Open PowerShell in the vibeai2 directory and run these commands ONE BY ONE:

```powershell
# Navigate to your project (if not already there)
cd e:\projects\aiclub\vibeai2

# Add the GitHub repository as remote
git remote add origin https://github.com/haricm-casv/vibeai-website.git

# Rename branch to main (GitHub's default)
git branch -M main

# Push your code to GitHub
git push -u origin main
```

### Step 3: Authenticate

When you run `git push`, you'll be asked to authenticate. You have two options:

#### Option A: Use GitHub Desktop (Easier)
1. Download: https://desktop.github.com/
2. Install and sign in
3. It will handle authentication automatically

#### Option B: Use Personal Access Token
1. Go to: https://github.com/settings/tokens
2. Click "Generate new token" → "Generate new token (classic)"
3. Give it a name: "Vibeai Website"
4. Select scope: ✅ **repo** (check this box)
5. Click "Generate token"
6. **COPY THE TOKEN** (you won't see it again!)
7. When Git asks for password, paste this token

### Step 4: Enable GitHub Pages (Make it Live!)

After successfully pushing:

1. Go to: https://github.com/haricm-casv/vibeai-website
2. Click **Settings** tab
3. Click **Pages** in the left sidebar
4. Under "Source":
   - Branch: **main**
   - Folder: **/ (root)**
5. Click **Save**
6. Wait 1-2 minutes
7. Your website will be live at:
   **https://haricm-casv.github.io/vibeai-website/**

## 🔧 Troubleshooting

### If you get "remote origin already exists":
```powershell
git remote remove origin
git remote add origin https://github.com/haricm-casv/vibeai-website.git
```

### If authentication fails:
- Make sure you're using your Personal Access Token as password, NOT your GitHub password
- Or use GitHub Desktop for easier authentication

### If push is rejected:
```powershell
git push -u origin main --force
```

## 📋 What Will Be Uploaded

✅ 12 files total:
- index.html (Main website)
- templatemo-neural-style.css
- templatemo-neural-scripts.js
- README.md
- .gitignore
- GIT_SETUP_GUIDE.md
- images/ai-mission.png (AI-generated)
- images/ai-workshops.png (AI-generated)
- images/ai-hackathon.png (AI-generated)
- images/ai-collaboration.png (AI-generated)
- images/templatemo-neural-01.jpg
- images/templatemo-neural-02.jpg
- images/templatemo-neural-03.jpg

## 🎉 Success Checklist

- [ ] Created repository on GitHub
- [ ] Ran git remote add command
- [ ] Ran git branch -M main command
- [ ] Ran git push -u origin main command
- [ ] Saw "Branch 'main' set up to track remote branch 'main'"
- [ ] Enabled GitHub Pages
- [ ] Visited live website

## 📞 Need Help?

If you encounter any issues, let me know and I'll help you troubleshoot!

---

**Your GitHub Profile**: https://github.com/haricm-casv
**Your Repository** (after creation): https://github.com/haricm-casv/vibeai-website
**Your Live Website** (after Pages enabled): https://haricm-casv.github.io/vibeai-website/
