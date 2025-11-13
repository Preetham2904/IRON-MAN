# 🚀 Complete GitHub Upload Guide

## Method 1: Using Git Commands (Recommended)

### Step 1: Install Git
1. **Download Git** from: https://git-scm.com/download/win
2. **Run the installer** with default settings
3. **Restart your command prompt** after installation

### Step 2: Create GitHub Repository
1. Go to **github.com** and sign in/create account
2. Click **"New Repository"** (green button)
3. **Repository name**: `iron-man-website`
4. Make it **Public** (required for free GitHub Pages)
5. **Don't check** "Initialize with README"
6. Click **"Create Repository"**

### Step 3: Upload Your Files
Open Command Prompt in your project folder (`c:\PREETHAM\IRON MAN`) and run:

```bash
# Initialize Git repository
git init

# Configure Git (replace with your info)
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"

# Add all files
git add .

# Create first commit
git commit -m "Initial commit - Iron Man website"

# Connect to your GitHub repository (replace USERNAME and REPO_NAME)
git remote add origin https://github.com/USERNAME/iron-man-website.git

# Push to GitHub
git push -u origin main
```

### Step 4: Enable GitHub Pages
1. Go to your repository on GitHub
2. Click **"Settings"** tab
3. Scroll to **"Pages"** section
4. Under **"Source"**, select **"Deploy from a branch"**
5. Choose **"main"** branch and **"/ (root)"** folder
6. Click **"Save"**
7. Your website will be available at: `https://USERNAME.github.io/iron-man-website`

---

## Method 2: Using GitHub Desktop (Easier)

### Step 1: Install GitHub Desktop
1. Download from: https://desktop.github.com/
2. Install and sign in with your GitHub account

### Step 2: Create Repository
1. Click **"Create a New Repository"**
2. **Name**: `iron-man-website`
3. **Local Path**: Choose a folder
4. Check **"Publish to GitHub.com"**
5. Make it **Public**
6. Click **"Create Repository"**

### Step 3: Add Your Files
1. **Copy all your files** to the repository folder
2. GitHub Desktop will show **"Changes"**
3. **Write a commit message**: "Add Iron Man website"
4. Click **"Commit to main"**
5. Click **"Push origin"**

### Step 4: Enable GitHub Pages (same as Method 1, Step 4)

---

## Method 3: Web Upload (Simplest)

### Step 1: Create Repository on GitHub
1. Go to **github.com** and create repository
2. Name it `iron-man-website`
3. Make it **Public**
4. Check **"Add a README file"**
5. Click **"Create Repository"**

### Step 2: Upload Files
1. Click **"uploading an existing file"** link
2. **Drag and drop** all your files:
   - `index.html`
   - `login.html`
   - `page2.html`
   - `login.css`
   - `style.css`
   - `page2-style.css`
   - `manifest.json`
   - `sw.js`
   - All image files (`.jpg`, `.png`)
3. **Commit message**: "Add Iron Man website files"
4. Click **"Commit changes"**

### Step 3: Enable GitHub Pages (same as above)

---

## 📱 After Upload - Android Access

Once your site is live on GitHub Pages:

1. **Visit the URL** on your Android device: `https://USERNAME.github.io/iron-man-website`
2. **Open in Chrome** browser
3. **Look for "Add to Home Screen"** prompt
4. **Install the PWA** - it will appear as an app icon
5. **Launch like any app** from your home screen!

---

## 🔧 Important Files to Upload

Make sure these files are included:
- ✅ `index.html` - Main page
- ✅ `login.html` - Login page  
- ✅ `page2.html` - Gallery page
- ✅ `login.css` - Login styles
- ✅ `style.css` - Main styles
- ✅ `page2-style.css` - Gallery styles
- ✅ `manifest.json` - PWA configuration
- ✅ `sw.js` - Service worker
- ✅ All image files (Galaxy.jpg, img1.jpg, etc.)

---

## 🎯 Recommended Approach

**Use Method 1 (Git Commands)** if you want to learn proper version control.
**Use Method 3 (Web Upload)** if you want the quickest solution.

Your Iron Man website will be live and accessible on Android devices! 🚀
