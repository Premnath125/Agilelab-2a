pipeline {
    agent any
    stages {
        stage('Build') {
            steps {
                echo 'Building the Docker Image...'
                bat 'docker build -t my-image .' // Fixed for Windows
            }
        }
        stage('Deploy to K8s') {
            steps {
                echo 'Deploying to Kubernetes...'
                bat 'kubectl apply -f deployment.yaml' // Fixed for Windows
            }
        }
    }
}
