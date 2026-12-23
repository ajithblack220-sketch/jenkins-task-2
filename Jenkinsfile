
pipeline {
    agent any

    triggers {
        pollSCM('H/2 * * * *')
    }

    stages {
        stage('Checkout') {
            steps {
                echo 'Checking out GitHub repository'
                checkout scm
            }
        }

        stage('Execute Script') {
            steps {
                sh 'chmod +x script.sh'
                sh './script.sh'
            }
        }
    }

    post {
        success {
            echo 'Build completed successfully!'

            mail(
                to: 'ajithblack220@gmail.com',
                subject: "SUCCESS: ${env.JOB_NAME} - Build #${env.BUILD_NUMBER}",
                body: """Hello,

Your Jenkins build completed successfully!

Job Name: ${env.JOB_NAME}
Build Number: ${env.BUILD_NUMBER}
Build Status: SUCCESS

Build URL: ${env.BUILD_URL}
Console Output: ${env.BUILD_URL}console

Regards,
Jenkins Automation"""
            )
        }

        failure {
            echo 'Build failed!'

            mail(
                to: 'ajithblack220@gmail.com',
                subject: "FAILURE: ${env.JOB_NAME} - Build #${env.BUILD_NUMBER}",
                body: """Hello,

Your Jenkins build has failed.

Job Name: ${env.JOB_NAME}
Build Number: ${env.BUILD_NUMBER}
Build Status: FAILURE

Build URL: ${env.BUILD_URL}
Console Output: ${env.BUILD_URL}console

Please check the console output.

Regards,
Jenkins Automation"""
            )
        }
    }
}
