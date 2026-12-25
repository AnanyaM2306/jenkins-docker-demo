
pipeline {
    agent any

    environment {
        DOCKER_IMAGE = "ananyam2306/jenkins-docker-demo"
        DOCKER_CRED = "dockerhub-credentials"
    }

    stages {
        stage('Checkout Source Code') {
            steps {
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                script {
                    appImage = docker.build("${DOCKER_IMAGE}:${BUILD_NUMBER}")
                }
            }
        }

        stage('Push to Docker Hub') {
            steps {
                script {
                    docker.withRegistry('https://registry.hub.docker.com', "${DOCKER_CRED}") {
                        appImage.push("${BUILD_NUMBER}")
                        appImage.push("latest")
                    }
                }
            }
        }
    }

    post {
        success {
            echo 'SUCCESS: Docker image built, tagged, and pushed to Docker Hub!'
        }
        failure {
            echo 'FAILURE: Pipeline failed. Check build logs.'
        }
    }
}
