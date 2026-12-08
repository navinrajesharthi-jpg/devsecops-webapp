pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                echo 'Source code checkout completed'
            }
        }

        stage('Code Quality') {
            steps {
                echo 'SonarQube scanning will be configured here'
            }
        }

        stage('Security Scan') {
            steps {
                sh 'trivy fs --severity HIGH,CRITICAL .'
            }
        }

        stage('Docker Build') {
            steps {
                sh 'docker build -t devsecops-webapp:latest .'
            }
        }

        stage('Docker Image Scan') {
            steps {
                sh 'trivy image --severity HIGH,CRITICAL devsecops-webapp:latest'
            }
        }

        stage('Deploy') {
            steps {
                sh '''
                    docker rm -f devsecops-webapp || true
                    docker run -d \
                    --name devsecops-webapp \
                    -p 8080:80 \
                    devsecops-webapp:latest
                '''
            }
        }
    }
}
