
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
                sh 'docker build -t simplewebsite:latest .'
            }
        }

        stage('Verify Docker Image') {
            steps {
                echo 'Verifying Docker Image'
                sh 'docker images'
            }
        }

        stage('Push Image to Docker Hub') {
                steps {
                    echo 'Pushing image to Docker Hub'

                    withCredentials([usernamePassword(
                        credentialsId: 'dockerhub-credentials',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_PASSWORD'
                    )]) {
                        sh '''
                            docker login -u trivenib19 -p "$DOCKER_PASSWORD"
                            docker tag simplewebsite:latest trivenib19/simplewebsite:latest
                            docker push trivenib19/simplewebsite:latest
                        '''
                    }
            }
        }

        stage('Deploy Docker Container') {
            steps {
                echo 'Deploying Website Container'
                sh '''
                    docker stop simplewebsite || true
                    docker rm simplewebsite || true

                    docker run -d \
                    --name simplewebsite \
                    -p 8081:80 \
                    simplewebsite:latest
                '''
            }
        }

        stage('Verify Deployment') {
            steps {
                echo 'Checking Running Container'
                sh 'docker ps'
            }
        }
    }
}
