pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Verify Workspace') {
            steps {
                bat 'type index.html'
            }
        }

        stage('Build Docker Image') {
            steps {
                bat 'docker build --no-cache -t devops-practice:v1 .'
            }
        }

        stage('Stop Old Container') {
            steps {
                bat '''
                docker stop devops-container
                exit /b 0
                '''
            }
        }

        stage('Remove Old Container') {
            steps {
                bat '''
                docker rm devops-container
                exit /b 0
                '''
            }
        }

        stage('Run Docker Container') {
            steps {
                bat 'docker run -d -p 8081:80 --name devops-container devops-practice:v1'
            }
        }

    }
}