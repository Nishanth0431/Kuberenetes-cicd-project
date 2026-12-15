pipeline {
    agent any

    stages {

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t YOUR_DOCKERHUB_USERNAME/project-v3:v1 .'
            }
        }

        stage('Push Docker Image') {
            steps {
                sh 'docker push YOUR_DOCKERHUB_USERNAME/project-v3:v1'
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                sh 'kubectl apply -f deployment.yaml'
            }
        }

    }
}

