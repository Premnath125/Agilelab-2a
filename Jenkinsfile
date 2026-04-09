pipeline {
    agent any
    stages {
        stage('Build') {
            steps {
                echo 'Building the Docker Image...'
                // This builds your Dockerfile into an image
                sh 'docker build -t student-results-app:latest .'
            }
        }
        stage('Deploy to K8s') {
            steps {
                echo 'Deploying to Kubernetes...'
                // This applies your deployment.yaml to the cluster
                sh 'kubectl apply -f deployment.yaml'
            }
        }
    }
}
