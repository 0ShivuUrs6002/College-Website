pipeline {
    agent any
    triggers { githubPush() }
    stages {
        stage('Checkout') {
            steps {
                checkout scm
                echo 'College Website code downloaded successfully'
            }
        }
        stage('Build') {
            steps {
                sh 'echo Building College Website'
                sh 'ls -la'
                echo 'Build completed successfully'
            }
        }
        stage('Test') {
            steps {
                sh 'test -f index.html'
                sh 'test -f style.css'
                sh 'grep -q "Welcome to ABC College" index.html'
                echo 'Website file validation successful'
            }
        }
        stage('Deploy') {
            steps { echo 'College Website is ready for deployment' }
        }
    }
    post {
        success { echo 'PIPELINE EXECUTED SUCCESSFULLY' }
        failure { echo 'PIPELINE EXECUTION FAILED' }
    }
}
