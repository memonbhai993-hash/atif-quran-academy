# How to Upload Your Quran Academy App to GitHub (Step by Step)

## Method 1: Using GitHub Website (Easiest - No Command Line)

### Step 1: Create GitHub Account
1. Go to **https://github.com**
2. Click **"Sign up"**
3. Fill in:
   - **Username**: Choose a unique name (e.g., "atifquran")
   - **Email**: Your email address
   - **Password**: Create a strong password
4. Complete the verification
5. Click **"Create account"**

### Step 2: Verify Email
1. Check your email inbox
2. Open the verification email from GitHub
3. Click the verification link

### Step 3: Create New Repository
1. After login, click **"+"** (top right corner) → **"New repository"**
2. Fill in the details:
   - **Repository name**: `atif-quran-academy`
   - **Description**: "Quran Academy Android App - Learn Quran Online"
   - **Public** or **Private**: Choose **Public** (free)
   - ☑️ **Add a README file**: ✅ CHECK THIS BOX
3. Click **"Create repository"**

### Step 4: Upload Your Files
1. On your new repository page, click **"uploading an existing file"**
2. Drag and drop ALL files from your project folder
   - Folder: `C:/Users/Atif Ahmed/OneDrive/Desktop/quran acc`
3. Or click **"choose your files"** and select all files
4. Wait for upload to complete (may take 1-2 minutes)
5. Scroll down to **"Commit changes"**
6. Add commit message: `Initial commit - Atif Quran Academy App`
7. Click **"Commit changes"**

### Step 5: Your Project is Now on GitHub!
1. Go to `https://github.com/YOUR_USERNAME/atif-quran-academy`
2. You should see all your files listed

---

## Method 2: Using GitHub Desktop (Recommended)

### Step 1: Download GitHub Desktop
1. Go to **https://desktop.github.com**
2. Click **"Download for Windows"**
3. Run the installer
4. Sign in with your GitHub account

### Step 2: Add Your Repository
1. Open **GitHub Desktop**
2. Click **"Add an Existing Repository"**
3. Navigate to: `C:/Users/Atif Ahmed/OneDrive/Desktop/quran acc`
4. Click **"Add repository"**

### Step 3: Publish to GitHub
1. Click **"Publish repository"** (top right)
2. Repository name: `atif-quran-academy`
3. Description: "Quran Academy Android App"
4. Keep **"Keep this code private"** unchecked (for free public repo)
5. Click **"Publish repository"**

---

## Method 3: Using Command Line (If you have Git installed)

### Step 1: Install Git
1. Go to **https://git-scm.com/download/win**
2. Download **Git for Windows**
3. Run installer with default settings
4. Restart Command Prompt

### Step 2: Open Command Prompt
1. Press **Windows + R**
2. Type **cmd** and press Enter
3. Navigate to your project:
```cmd
cd C:/Users/Atif Ahmed/OneDrive/Desktop/quran acc
```

### Step 3: Run These Commands
```cmd
git init
git add .
git commit -m "Initial commit - Atif Quran Academy App"
```

### Step 4: Create Repository on GitHub
1. Go to **https://github.com/new**
2. Repository name: `atif-quran-academy`
3. Click **"Create repository"**

### Step 5: Connect and Push
```cmd
git remote add origin https://github.com/YOUR_USERNAME/atif-quran-academy.git
git branch -M main
git push -u origin main
```

---

## After Uploading to GitHub

### Connect to Nevercode
1. Go to **https://nevercode.io**
2. Sign up with GitHub
3. Click **"New Project"**
4. Select repository `atif-quran-academy`
5. Nevercode will auto-build your app
6. Download `app-debug.apk` from the build artifacts

---

## Troubleshooting

### "Large Files" Error
GitHub has a 25MB file limit. If you have large files:
- Make sure `google-services.json` is under 25MB
- Don't upload APK files

### Authentication Error
- Make sure you're logged into GitHub in your browser
- For command line, generate a token: GitHub Settings → Developer settings → Personal access tokens

### Files Not Showing
- Refresh the page
- Make sure you clicked "Commit changes" after uploading
- Check you're looking at the correct repository

---

## Your Project Location
- **Local**: `C:/Users/Atif Ahmed/OneDrive/Desktop/quran acc`
- **GitHub**: `https://github.com/YOUR_USERNAME/atif-quran-academy`
