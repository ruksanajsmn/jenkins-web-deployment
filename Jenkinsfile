
pipeline {
    agent any

    options {
        skipDefaultCheckout(true)
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
                echo 'Source code retrieved from GitHub.'
            }
        }

        stage('Build') {
            steps {
                bat 'if not exist index.html exit /b 1'
                echo 'Build completed successfully.'
            }
        }

        stage('Test') {
            steps {
                bat 'findstr /C:"Hello from Jenkins" index.html'
                echo 'Application test passed.'
            }
        }

        stage('Deploy') {
            steps {
                bat 'xcopy /Y /I /E "%WORKSPACE%\\*" "C:\\inetpub\\wwwroot\\"'
                echo 'Deployment completed successfully.'
            }
        }
    }

    post {
        success {
            echo 'Pipeline completed successfully!'
        }
        failure {
            echo 'Pipeline failed. Check the console output.'
        }
    }
}
