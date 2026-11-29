# Project 5: Git, GitHub, GitLab & Jenkins – CI/CD

## 1. Project Overview

This project demonstrates an end-to-end DevOps workflow using Git, GitHub, GitLab, Jenkins, and Nginx.

The objective was to implement source code management, continuous integration, automated validation, and continuous deployment of a static website.

## 2. Technologies Used

- Git – Version control
- GitHub – Source code hosting
- GitLab – Repository management and CI/CD
- Jenkins – CI/CD automation server
- Linux (Ubuntu) – Server operating system
- Nginx – Web server
- Bash – Deployment automation
- YAML – GitLab pipeline configuration
- Groovy – Jenkins pipeline configuration

## 3. Project Architecture

1. Website source code is maintained in Git.
2. Code is pushed to GitHub and GitLab.
3. Jenkins retrieves the source code from GitHub.
4. Jenkins executes Checkout, Validate Website, Build, and Deploy stages.
5. GitLab CI/CD independently validates and builds the website.
6. Jenkins deploys the website to the Nginx web root.
7. The website is accessed through the server's public IP.

## 4. Jenkins Pipeline

The Jenkins declarative pipeline contains four stages:

- Checkout: Retrieves source code from GitHub.
- Validate Website: Checks that app/index.html exists and contains a title.
- Build: Executes the website build stage.
- Deploy: Runs the deployment script to publish the website to Nginx.

## 5. GitLab CI/CD Pipeline

The GitLab pipeline contains two stages:

- Validate: Checks the website source file and HTML title.
- Build: Executes the website build stage.

Both jobs were successfully executed.

## 6. Automated Deployment

The Jenkins deployment process uses a Bash script located at:

`/usr/local/sbin/deploy-devflow`

The script validates the source file, tests the Nginx configuration, copies the website to `/var/www/html/index.html`, and reloads Nginx.

A restricted sudo permission was configured for the Jenkins user to execute the deployment script.

## 7. Website

A responsive static website named DevFlow was developed using HTML and CSS.

The website includes:

- Hero section
- Technology stack
- CI/CD workflow
- Learning objectives
- Footer and navigation

## 8. Testing and Results

- GitHub push: Successful
- GitLab push: Successful
- Git working tree: Clean
- Jenkins pipeline: Successful
- GitLab pipeline: Passed
- Nginx deployment: Verified
- Website HTTP response: 200 OK

## 9. Project Repository

GitHub: https://github.com/kamranbashir2324/git-github-gitlab-jenkins-cicd

GitLab: https://gitlab.com/devops7472643/git-github-gitlab-jenkins-cicd

## 10. Screenshots

Implementation screenshots are available in the `screenshots/` directory.

They include the website, workflow architecture, Jenkins pipeline, GitLab pipeline, and repository evidence.

## 11. Skills Gained

- Git version control
- GitHub and GitLab repository management
- Jenkins declarative pipelines
- GitLab CI/CD
- Linux server administration
- Nginx web hosting
- Bash automation
- CI/CD troubleshooting
- Automated deployment

## 12. Conclusion

Successfully implemented and tested an end-to-end DevOps CI/CD workflow integrating GitHub, GitLab, Jenkins, and Nginx. This project provided practical experience in version control, pipeline automation, deployment security, and web server management.
