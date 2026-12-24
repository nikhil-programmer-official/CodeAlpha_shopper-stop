
pipeline {
    agent any

    stages {
        stage('Clone Repository') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/nikhil-programmer-official/CodeAlpha_shopper-stop.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '''
                    docker build -t shopper-stop-backend:v1 ./backend
                    docker build -t shopper-stop-frontend:v1 ./frontend
                '''
            }
        }

        stage('Deploy Application') {
            steps {
                sh '''
                    docker rm -f shopper-stop-backend || true
                    docker rm -f shopper-stop-frontend || true

                    docker run -d \
                        --name shopper-stop-backend \
                        --restart unless-stopped \
                        -p 5000:5000 \
                        shopper-stop-backend:v1

                    docker run -d \
                        --name shopper-stop-frontend \
                        --restart unless-stopped \
                        -p 8000:80 \
                        shopper-stop-frontend:v1
                '''
            }
        }
    }
}
