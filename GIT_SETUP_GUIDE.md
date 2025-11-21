# Git Repository Setup Guide for Vibeai

## ✅ What's Been Done

1. ✅ Git repository initialized
2. ✅ All files added and committed
3. ✅ .gitignore file created

## 📋 Next Steps to Upload to GitHub

### Option 1: Using GitHub Website (Recommended for first-time users)

1. **Go to GitHub**: Open https://github.com in your browser
2. **Sign in** to your GitHub account (or create one if you don't have it)
3. **Create a new repository**:
   - Click the "+" icon in the top right
   - Select "New repository"
   - Repository name: `vibeai-website` (or your preferred name)
   - Description: "Vibeai - AI Innovation Club website for CAS Vattamkulam"
   - Choose "Public" or "Private"
   - **DO NOT** initialize with README, .gitignore, or license (we already have these)
   - Click "Create repository"

4. **Connect your local repository**:
   After creating the repository, GitHub will show you commands. Use these:

   ```powershell
   # In PowerShell, run these commands from e:\projects\aiclub\vibeai2

   # Add the remote repository (replace YOUR_USERNAME with your GitHub username)
   git remote add origin https://github.com/YOUR_USERNAME/vibeai-website.git

   # Rename branch to main (if needed)
   git branch -M main

   # Push your code
   git push -u origin main
   ```

### Option 2: Using GitHub Desktop (Easiest)

1. **Download GitHub Desktop**: https://desktop.github.com/
2. **Install and sign in** to your GitHub account
3. **Add existing repository**:
   - File → Add Local Repository
   - Choose: `E:\projects\aiclub\vibeai2`
4. **Publish repository**:
   - Click "Publish repository" button
   - Name: `vibeai-website`
   - Description: "Vibeai - AI Innovation Club website"
   - Choose Public or Private
   - Click "Publish Repository"

### Option 3: Using Git Command Line

```powershell
# 1. Create repository on GitHub first (via website)
# 2. Then run these commands:

cd e:\projects\aiclub\vibeai2

# Add remote (replace YOUR_USERNAME and REPO_NAME)
git remote add origin https://github.com/YOUR_USERNAME/REPO_NAME.git

# Rename branch to main
git branch -M main

# Push to GitHub
git push -u origin main
```

## 🔐 Authentication

When pushing for the first time, you'll need to authenticate:

- **Personal Access Token** (Recommended):
  1. Go to GitHub → Settings → Developer settings → Personal access tokens → Tokens (classic)
  2. Generate new token with `repo` scope
  3. Use this token as your password when Git asks

- **Or use GitHub Desktop** which handles authentication automatically

## 📁 Repository Contents

Your repository includes:
- ✅ index.html (Main website file)
- ✅ templatemo-neural-style.css (Styles)
- ✅ templatemo-neural-scripts.js (JavaScript)
- ✅ images/ (4 AI-generated images + 3 template images)
- ✅ README.md (Documentation)
- ✅ .gitignore (Git ignore rules)

## 🚀 After Uploading

Once uploaded, you can:
1. **Enable GitHub Pages** to host the website for free:
   - Go to repository Settings → Pages
   - Source: Deploy from branch → main → root
   - Save
   - Your site will be live at: `https://YOUR_USERNAME.github.io/vibeai-website/`

2. **Share the repository** with your team members

## 📝 Future Updates

To update the website after making changes:

```powershell
cd e:\projects\aiclub\vibeai2

# Stage changes
git add .

# Commit with a message
git commit -m "Description of your changes"

# Push to GitHub
git push
```

## ❓ Need Help?

If you encounter any issues:
1. Check that you're signed in to GitHub
2. Verify the repository URL is correct
3. Ensure you have internet connection
4. Try using GitHub Desktop for easier management

---

**Current Status**: Repository is ready to be pushed to GitHub!
**Next Step**: Create a repository on GitHub and connect it using one of the options above.
