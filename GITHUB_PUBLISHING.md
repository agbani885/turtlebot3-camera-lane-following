# Publish this repository on GitHub

Suggested repository name: `turtlebot3-camera-lane-following`

Suggested description:
Camera-based lane following for TurtleBot3 Burger using DeepLabV3-MobileNetV3 and ROS 2 Humble.

## Create the remote repository

1. Sign in to GitHub and choose **New repository**.
2. Enter the suggested name and description.
3. Choose Public or Private according to your course rules.
4. Do not initialise the remote with a README, licence, or `.gitignore`; these files are already present here.

## Push from this folder

```bash
git init
git add .
git commit -m "Initial release: TurtleBot3 camera lane following"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/turtlebot3-camera-lane-following.git
git push -u origin main
```

Replace `YOUR-USERNAME` with your GitHub username and use the exact URL shown by GitHub.

## Before publishing

- Confirm your instructor permits public source-code publication.
- Review the course AI-assistance policy and disclose assistance accurately.
- Confirm you have permission to publish the trained checkpoint and project reports.
- The raw dataset is excluded from this repository. Do not upload it unless you have permission to redistribute it.
- Review all files for private credentials, tokens, personal information, or machine-specific secrets.
