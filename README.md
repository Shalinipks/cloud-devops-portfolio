# Shalini S — Cloud Computing & DevOps Task 1

A responsive single-page portfolio created for the Maincrafts Technology Cloud Computing & DevOps Task 1.

## Contents
- `index.html` — portfolio structure and content
- `styles.css` — responsive styling
- `assets/` — folder reserved for optional local images/assets

## Features
- Hero section with call-to-action
- About section and skills
- Three project cards
- Contact section and footer
- Google Fonts (Inter) and Font Awesome icons
- Responsive layout for mobile and desktop

## Run locally
Open `index.html` in a web browser. Internet access is required for Google Fonts and Font Awesome CDN assets.

## GitHub
Create a repository and push these files:
```bash
git init
git add .
git commit -m "Create responsive portfolio website"
git branch -M main
git remote add origin https://github.com/Shalinipks/REPOSITORY-NAME.git
git push -u origin main
```

## AWS deployment outline
1. Create an S3 bucket with a globally unique name.
2. Upload `index.html` and `styles.css` (and any added assets).
3. For the recommended secure setup, keep S3 Block Public Access enabled and use the bucket as a CloudFront origin with Origin Access Control (OAC).
4. Set the CloudFront default root object to `index.html`.
5. Configure the CloudFront viewer protocol policy to redirect HTTP to HTTPS.
6. Wait for the distribution to deploy, then test the `https://` CloudFront domain.

## Before submission
- Replace `your.email@example.com` in `index.html` with your real email address.
- Review the portfolio content and add/adjust projects to match your actual work.
- Add your GitHub repository URL and deployed CloudFront URL to your final submission.
- Capture screenshots of the deployed CloudFront distribution and relevant S3 configuration/policy.


## Live Website
https://Shalinipks.github.io/cloud-devops-portfolio/
