pipeline {
    agent any

    stages {

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t nishanth0431/project-v3:v1 .'
            }
        }

        stage('Push Docker Image') {
            steps {
                sh 'docker push nishanth0431/project-v3:v1'
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                sh 'kubectl apply -f deployment.yaml'
            }
        }

    }
}

