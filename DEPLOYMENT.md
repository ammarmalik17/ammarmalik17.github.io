# Deployment Instructions for GitHub Pages

## Prerequisites
1. A GitHub account
2. This repository cloned locally

## Deployment Steps

### 1. Create the GitHub Repository
1. Go to GitHub.com and sign in to your account
2. Click the "+" icon in the top right corner and select "New repository"
3. Name your repository exactly `ammarmalik17.github.io` (replace ammarmalik17 with your GitHub username)
4. Set the repository to "Public"
5. Do NOT initialize with a README, .gitignore, or license
6. Click "Create repository"

### 2. Push Your Code to GitHub
If you've already set up the repository locally (which you have if you're reading this), you just need to push:

```bash
git remote add origin https://github.com/ammarmalik17/ammarmalik17.github.io.git
git branch -M main
git push -u origin main
```

If you're setting up from scratch:
```bash
git init
git add .
git commit -m "Initial commit: Complete portfolio website"
git branch -M main
git remote add origin https://github.com/ammarmalik17/ammarmalik17.github.io.git
git push -u origin main
```

### 3. Configure GitHub Pages
1. Go to your repository on GitHub
2. Click on the "Settings" tab
3. Scroll down to the "Pages" section in the left sidebar
4. Under "Source", select "Deploy from a branch"
5. Select "main" branch and "/" (root) folder
6. Click "Save"

### 4. View Your Site
After a few minutes, your site will be available at:
https://ammarmalik17.github.io/

## Custom Domain (Optional)
If you want to use a custom domain:
1. In the GitHub repository settings, go to the Pages section
2. Under "Custom domain", enter your domain name
3. Follow GitHub's instructions for configuring DNS records with your domain provider

## Updating Your Site
To make changes to your site:
1. Make changes to your local files
2. Commit your changes:
   ```bash
   git add .
   git commit -m "Description of changes"
   ```
3. Push to GitHub:
   ```bash
   git push origin main
   ```
4. Your site will automatically update within a few minutes

## Features Included
- Responsive design that works on all devices
- Modern UI with smooth animations and transitions
- Clean, semantic HTML and CSS
- Accessibility features (ARIA labels, keyboard navigation, screen reader support)
- SEO optimization (meta tags, sitemap, robots.txt)
- Performance optimization (lean CSS, efficient structure)