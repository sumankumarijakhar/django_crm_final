pipeline {
    agent any
    environment {
        // REPLACE with your Gitea Docker registry URL
        REGISTRY = "gitea.example.com:3000"
        // REPLACE with your Docker image name
        IMAGE_NAME = "group5-django-crm"
        // Jenkins credentials ID for Docker registry login
        REGISTRY_CREDENTIALS = "gitea-docker-creds"
    }
    stages {
        stage('Build') {
            steps {
                script {
                    sh 'docker build -t $REGISTRY/$IMAGE_NAME:latest .'
                }
            }
        }
        stage('Push') {
            steps {
                script {
                    withCredentials([usernamePassword(credentialsId: REGISTRY_CREDENTIALS, usernameVariable: 'USER', passwordVariable: 'PASS')]) {
                        sh 'echo $PASS | docker login $REGISTRY -u $USER --password-stdin'
                        sh 'docker push $REGISTRY/$IMAGE_NAME:latest'
                    }
                }
            }
        }
    }
}
