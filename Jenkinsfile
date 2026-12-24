
pipeline {
    agent any

    environment {
        DOCKER_CREDENTIALS = 'dockerhub-credentials'
        DOCKER_USERNAME = 'karuna0007'

        BACKEND_IMAGE = 'shopper-stop-backend'
        FRONTEND_IMAGE = 'shopper-stop-frontend'
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Backend Dependencies') {
            steps {
                dir('backend') {
                    sh 'npm install'
                }
            }
        }

        stage('Code Validation') {
            steps {
                dir('backend') {
                    sh 'node --check server.js'
                }
            }
        }

        stage('Build Docker Images') {
            steps {
                sh '''
                    docker build \
                      -t $DOCKER_USERNAME/$BACKEND_IMAGE:latest ./backend

                    docker build \
                      -t $DOCKER_USERNAME/$FRONTEND_IMAGE:latest ./frontend
                '''
            }
        }

        stage('Push to Docker Hub') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: "${DOCKER_CREDENTIALS}",
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_PASS'
                    )
                ]) {
                    sh '''
                        set +x
                        echo "$DOCKER_PASS" | docker login \
                            -u "$DOCKER_USER" --password-stdin

                        docker push $DOCKER_USERNAME/$BACKEND_IMAGE:latest
                        docker push $DOCKER_USERNAME/$FRONTEND_IMAGE:latest

                        docker logout
                    '''
                }
            }
        }

        stage('Deploy') {
            steps {
                sh 'docker compose up -d --build'
            }
        }
    }

    post {
        success {
            echo 'Shopper Stop pipeline completed successfully!'
        }

        failure {
            echo 'Shopper Stop pipeline failed!'
        }

        always {
            echo 'Pipeline execution finished.'
        }
    }
}
