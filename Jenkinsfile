pipeline {
    agent any
    stages {
        stage('Checkout') {
            steps {
                echo 'Checking out source code from GitHub'
                checkout scm
            }
        }
        stage('Build') {
            steps {
                echo 'Starting Build Stage'
                sh 'echo "Building the sample application..."'
                sh 'ls -la'
            }
        }
        stage('Test') {
            steps {
                echo 'Starting Test Stage'
                sh 'test -f Jenkinsfile'
                sh 'grep -q "pipeline" Jenkinsfile'
                echo 'All tests passed successfully!'
            }
        }
        stage('Notify') {
            steps {
                echo 'SUCCESS: GitHub Webhook Triggered Jenkins Pipeline!'
            }
        }
    }
}
