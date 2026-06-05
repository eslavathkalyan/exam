pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                git 'https://github.com/eslavathkalyan/exam'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t myapp:latest .'
            }
        }
    }
}