# Jenkins Task-2 – Automated CI/CD Pipeline with GitHub and Email Notifications

## Project Overview
This project demonstrates Jenkins automation by integrating a GitHub repository with a Jenkins Pipeline. Whenever changes are pushed to the GitHub repository, Jenkins automatically detects the changes, executes the shell script, and sends build status notifications through Gmail.

## Technologies Used
- Jenkins
- Git and GitHub
- Bash Shell Scripting
- Linux (Ubuntu on WSL)
- Gmail SMTP

## Project Structure
```text
jenkins-task-2/
├── Jenkinsfile
├── script.sh
├── README.md
└── screenshots/
```

## Implementation
1. Created a shell script to display build information.
2. Created a GitHub repository and uploaded the project files.
3. Configured Jenkins to connect to the GitHub repository.
4. Configured automatic source-code polling using `pollSCM`.
5. Created a Jenkins Pipeline to checkout the repository and execute the shell script.
6. Configured Gmail SMTP for email notifications.
7. Added automatic SUCCESS and FAILURE email notifications in the Jenkinsfile.

## Automatic Build Trigger
Jenkins checks the GitHub repository every two minutes for changes using:

```groovy
pollSCM('H/2 * * * *')
```

## Email Notifications
Jenkins sends an email notification to the configured Gmail address after a successful or failed build.

The success notification was tested and verified successfully.

## Verification
- GitHub commit detected by Jenkins.
- Automatic pipeline execution verified.
- Shell script executed successfully.
- Jenkins build completed with SUCCESS status.
- Gmail test email received successfully.
- Automatic build success email received successfully.

## GitHub Repository
https://github.com/ajithblack220-sketch/jenkins-task-2

## Conclusion
Successfully implemented a Jenkins Pipeline integrated with GitHub and Gmail SMTP notifications. Automatic build triggering and successful build email delivery were verified.# jenkins-task-2
Jenkins GitHub Automated Build and Email Notification
