
pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                echo 'Downloading code from GitHub'
                checkout scm
            }
        }

        stage('Build') {
            steps {
                echo 'Building application'
                sh 'docker build -t flask-app .'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying application'
                sh 'docker run -d -p 5000:5000 --name flask-container flask-demo-app'
            }
        }
    }
}
