pipeline {
    agent {
        label 'fa23-bai-063-agent'
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/Malaika-Naz315/assignment-submission-portal'
            }
        }

        stage('Check Node and npm') {
            steps {
                sh 'node --version'
                sh 'npm --version'
            }
        }

        stage('Install Dependencies') {
            steps {
                sh 'npm install'
            }
        }

        stage('Run Tests') {
            steps {
                sh 'npm test'
            }
        }

        stage('Build Successful') {
            steps {
                echo 'FA23-BAI-063 DevOps Assignment 3 Completed Successfully!'
            }
        }
    }
}