
pipeline {
    agent any

    options {
        skipDefaultCheckout(true)
    }

    stages {
        stage('Clone Repository') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/nikhil-programmer-official/CodeAlpha_shopper-stop.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t shopper-stop:v1 .'
            }
        }

        stage('Deploy Application') {
            steps {
                sh '''
                    docker rm -f shopper-stop-container || true

                    docker run -d \
                        --name shopper-stop-container \
                        --restart unless-stopped \
                        -p 8000:80 \
                        shopper-stop:v1
                '''
            }
        }
    }
}
