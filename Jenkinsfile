
pipeline {
    agent any

    options {
        timestamps()
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Validate Docker Compose') {
            steps {
                sh 'docker compose config -q'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker compose build'
            }
        }

        stage('Deploy Application') {
            steps {
                sh 'docker compose up -d --remove-orphans'
            }
        }

        stage('Test Application') {
            steps {
                sh 'curl --fail --retry 10 --retry-delay 2 http://localhost:8081/'
            }
        }
    }

    post {
        success {
            echo 'MyPortfolio deployed successfully!'
        }

        failure {
            echo 'Pipeline failed. Check the console output.'
        }
    }
}
