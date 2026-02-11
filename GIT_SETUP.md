# Git Setup Instructions

## Step 1: Install Git
Download and install Git from: https://git-scm.com/download/win

## Step 2: Initialize Repository
Open Command Prompt or Git Bash in the IT_Projects folder and run:

```bash
git init
git add .
git commit -m "Initial commit: Portfolio website"
```

## Step 3: Create GitHub Repository
1. Go to https://github.com/new
2. Create a new repository named "portfolio"
3. Don't initialize with README (we already have one)

## Step 4: Connect to GitHub
```bash
git remote add origin https://github.com/YOUR_USERNAME/portfolio.git
git branch -M main
git push -u origin main
```

## Step 5: Deploy to GitHub Pages
1. Go to your repository settings
2. Navigate to Pages section
3. Select "main" branch as source
4. Your site will be live at: https://YOUR_USERNAME.github.io/portfolio/

## Alternative: Deploy to Vercel
1. Go to https://vercel.com
2. Import your GitHub repository
3. Deploy with one click
4. Your site will be live instantly

---
Files ready for Git:
- index.html (main HTML file)
- style.css (styles)
- script.js (JavaScript)
- README.md (documentation)
- .gitignore (Git ignore rules)
