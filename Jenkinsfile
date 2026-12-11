
pipeline {
    agent any

    options {
        timestamps()
    }

    environment {
        EC2_HOST = '54.196.154.250'
        EC2_USER = 'ubuntu'
        SSH_KEY = '/var/lib/jenkins/.ssh/aws_deploy'
        REMOTE_DIR = '/home/ubuntu/myportfolio'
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

        stage('Prepare AWS Directory') {
            steps {
                sh '''
                    ssh -i "$SSH_KEY" \
                    -o BatchMode=yes \
                    "$EC2_USER@$EC2_HOST" \
                    "mkdir -p $REMOTE_DIR"
                '''
            }
        }

        stage('Copy Application to AWS') {
            steps {
                sh '''
                    scp -i "$SSH_KEY" \
                    Dockerfile docker-compose.yml \
                    index.html style.css script.js \
                    "$EC2_USER@$EC2_HOST:$REMOTE_DIR/"
                '''
            }
        }

        stage('Deploy on AWS') {
            steps {
                sh '''
                    ssh -i "$SSH_KEY" \
                    "$EC2_USER@$EC2_HOST" \
                    "cd $REMOTE_DIR && docker compose up -d --build --remove-orphans"
                '''
            }
        }

        stage('Verify AWS Deployment') {
            steps {
                sh '''
                    ssh -i "$SSH_KEY" \
                    "$EC2_USER@$EC2_HOST" \
                    "docker ps && curl -fsS http://127.0.0.1:8081/ >/dev/null"
                '''
            }
        }
    }

    post {
        success {
            echo 'MyPortfolio successfully deployed on AWS EC2!'
        }

        failure {
            echo 'AWS deployment failed. Check Console Output.'
        }
    }
}

