
pipeline {
    agent any

    options {
        skipDefaultCheckout(true)
    }

    stages {

        stage('Checkout Source Code') {
            steps {
                echo 'Fetching source code from GitHub'
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                echo 'Building Docker Image'
                sh 'sudo docker build -t simplewebsite:latest .'
            }
        }

        stage('Verify Docker Image') {
            steps {
                echo 'Verifying Docker Image'
                sh 'sudo docker images'
            }
        }

        stage('Push Image to Docker Hub') {
            steps {
                echo 'Pushing image to Docker Hub'
                sh '''
                    sudo docker tag simplewebsite:latest trivenib19/simplewebsite:latest
                    sudo docker push trivenib19/simplewebsite:latest
                '''
            }
        }

        stage('Deploy Docker Container') {
            steps {
                echo 'Deploying Website Container'
                sh '''
                    sudo docker stop simplewebsite || true
                    sudo docker rm simplewebsite || true

                    sudo docker run -d \
                    --name simplewebsite \
                    -p 8081:80 \
                    simplewebsite:latest
                '''
            }
        }

        stage('Verify Deployment') {
            steps {
                echo 'Checking Running Container'
                sh 'sudo docker ps'
            }
        }
    }
}
