# U-21 Massachusetts Premier League Standings

A website displaying the current standings for the U-21 Massachusetts Premier League.

## Deploying to GitHub Pages

Follow these steps to deploy this website to GitHub Pages:

### Step 1: Install Git (if not already installed)
Download and install Git from: https://git-scm.com/download/win

### Step 2: Create a GitHub Repository
1. Go to [GitHub](https://github.com) and sign in
2. Click the "+" icon in the top right corner
3. Select "New repository"
4. Name it `u21-ma-premier-league` (or your preferred name)
5. Make it **public** (required for free GitHub Pages)
6. **Do NOT** initialize with README, .gitignore, or license
7. Click "Create repository"

### Step 3: Initialize Git and Push Your Code
Open PowerShell or Command Prompt in this directory and run:

```bash
# Initialize git repository
git init

# Add all files
git add .

# Make your first commit
git commit -m "Initial commit: U-21 Massachusetts Premier League Standings"

# Add your GitHub repository as remote (replace YOUR_USERNAME with your GitHub username)
git remote add origin https://github.com/YOUR_USERNAME/u21-ma-premier-league.git

# Push to GitHub
git branch -M main
git push -u origin main
```

**Note:** Replace `YOUR_USERNAME` with your actual GitHub username in the remote URL above.

### Step 4: Enable GitHub Pages
1. Go to your repository on GitHub
2. Click on "Settings" (top menu)
3. Scroll down to "Pages" in the left sidebar
4. Under "Source", select "Deploy from a branch"
5. Select "main" branch and "/ (root)" folder
6. Click "Save"
7. Your site will be available at: `https://YOUR_USERNAME.github.io/u21-ma-premier-league/`

### Step 5: Update Your Site
Whenever you make changes:

```bash
git add .
git commit -m "Description of your changes"
git push
```

GitHub Pages will automatically update your site (may take a few minutes).

