# Git, GitHub, GitLab & Jenkins – CI/CD Project

## Project Overview
This project demonstrates DevOps practices using Git, GitHub, GitLab, Jenkins, and Nginx. It focuses on source code management, Continuous Integration (CI), Continuous Deployment (CD), automated website validation, and deployment.

A professional static website named **DevFlow** was developed and deployed using an automated Jenkins pipeline.

## Technologies Used
- Git – Version Control
- GitHub – Source Code Repository
- GitLab – Repository Management and CI/CD
- Jenkins – CI/CD Automation
- Linux (Ubuntu) – Operating System
- Nginx – Web Server
- HTML – Static Website Development
- YAML – GitLab Pipeline Configuration
- Bash – Deployment Automation

## Project Objectives
- Practise Git version control.
- Manage source code using GitHub and GitLab.
- Create and execute Jenkins CI/CD pipelines.
- Configure automated website validation.
- Deploy a static website to Nginx.
- Implement GitLab CI/CD validation and build jobs.

## Project Structure
```text
git-github-gitlab-jenkins-cicd/
├── app/
│   └── index.html
├── Jenkinsfile
├── .gitlab-ci.yml
├── gitlab/
├── jenkins/
├── screenshots/
└── scripts/
```

## Jenkins CI/CD Pipeline
The Jenkins pipeline includes four stages:

1. Checkout – Retrieves source code from GitHub.
2. Validate Website – Checks website files and HTML title.
3. Build – Executes the build stage.
4. Deploy – Automatically deploys the website to Nginx.

## GitLab CI/CD Pipeline
The GitLab pipeline includes two stages:

1. Validate – Checks that the website file exists and contains a title.
2. Build – Executes the build job.

Both GitLab CI/CD jobs completed successfully.

## Website Deployment
- Installed and configured Nginx on Ubuntu.
- Created a static DevFlow website.
- Configured a secure deployment script.
- Integrated automated deployment with Jenkins.
- Verified website availability through the browser.

## Project Results
- Successfully managed code using Git.
- Published the project to GitHub and GitLab.
- Executed a successful Jenkins CI/CD pipeline.
- Configured automated Nginx website deployment.
- Successfully executed GitLab CI/CD pipeline jobs.
- Verified the deployed DevFlow website.

## Repository Links
- GitHub: https://github.com/kamranbashir2324/git-github-gitlab-jenkins-cicd
- GitLab: https://gitlab.com/devops7472643/git-github-gitlab-jenkins-cicd

## Conclusion
This hands-on project provided practical experience with version control, repository management, CI/CD automation, Linux administration, and automated web deployment using industry-relevant DevOps tools.
