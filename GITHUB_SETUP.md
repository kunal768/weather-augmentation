# GitHub Setup Instructions

Follow these steps to push the Weather Augmentation Framework to GitHub.

## Step 1: Initialize Git Repository

```bash
cd /Users/kunalsahni/Desktop/287_extra_pts
git init
```

## Step 2: Add Files to Git

```bash
# Add all files
git add README.md
git add weather_augmentation_framework.ipynb
git add images/
git add .gitignore

# Verify what will be committed
git status
```

## Step 3: Create Initial Commit

```bash
git commit -m "Initial commit: Weather Augmentation Framework"
```

## Step 4: Create GitHub Repository

1. Go to [GitHub.com](https://github.com) and sign in
2. Click the **+** icon in the top right → **New repository**
3. Repository name: `weather-augmentation` (GitHub will convert spaces to hyphens)
4. Description: "A Python framework for applying weather effects to images using Keras/TensorFlow"
5. Choose **Public** or **Private**
6. **DO NOT** initialize with README, .gitignore, or license (we already have these)
7. Click **Create repository**

## Step 5: Connect Local Repository to GitHub

After creating the repository, GitHub will show you commands. Use these:

```bash
# Add the remote repository (replace YOUR_USERNAME with your GitHub username)
git remote add origin https://github.com/YOUR_USERNAME/weather-augmentation.git

# Or if using SSH:
# git remote add origin git@github.com:YOUR_USERNAME/weather-augmentation.git

# Verify remote was added
git remote -v
```

## Step 6: Push to GitHub

```bash
# Push to main branch
git branch -M main
git push -u origin main
```

## Step 7: Verify Upload

1. Go to your repository on GitHub: `https://github.com/YOUR_USERNAME/weather-augmentation`
2. Verify you see:
   - README.md
   - weather_augmentation_framework.ipynb
   - images/ folder with all image files

## Quick Command Summary

```bash
cd /Users/kunalsahni/Desktop/287_extra_pts
git init
git add README.md weather_augmentation_framework.ipynb images/ .gitignore
git commit -m "Initial commit: Weather Augmentation Framework"
git remote add origin https://github.com/YOUR_USERNAME/weather-augmentation.git
git branch -M main
git push -u origin main
```

## Troubleshooting

- **If you get authentication errors**: Use GitHub CLI (`gh auth login`) or set up SSH keys
- **If repository name has spaces**: GitHub automatically converts to hyphens (weather-augmentation)
- **If you need to update files**: Make changes, then `git add .`, `git commit -m "Update message"`, `git push`

