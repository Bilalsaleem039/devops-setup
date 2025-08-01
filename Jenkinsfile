pipeline {
    agent any
    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/your-username/flask-devops-demo.git'
            }
        }
        stage('Build & Push Docker Image') {
            steps {
                script {
                    docker.withRegistry('https://registry.hub.docker.com', 'docker-hub-creds') {
                        docker.build("your-dockerhub/flask-devops-demo:${env.BUILD_NUMBER}").push()
                    }
                }
            }
        }
    }
}