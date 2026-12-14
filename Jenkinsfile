
pipeline {
    agent any

    environment {
        REGISTRY = "localhost:5000"
        IMAGE_NAME = "abh-app"
        DOCKER = "C:/Users/ganav/AppData/Local/Programs/DockerDesktop/resources/bin/docker.exe"
    }

    stages {

        stage('1. Checkout Code') {
            steps {
                checkout scm
            }
        }

        stage('2. Application Build & Test') {
            steps {
                bat 'C:/Users/ganav/AppData/Local/Programs/Python/Python313/python.exe app.py'
            }
        }

        stage('3. Build Docker Image') {
            steps {
                bat '"%DOCKER%" build -t localhost:5000/abh-app:%BUILD_NUMBER% -t localhost:5000/abh-app:latest .'
            }
        }

        stage('4. Push Docker Image') {
            steps {
                bat '"%DOCKER%" push localhost:5000/abh-app:%BUILD_NUMBER%'
                bat '"%DOCKER%" push localhost:5000/abh-app:latest'
            }
        }
    }

    post {
        success {
            echo 'Docker image pushed successfully!'
        }
    }
}
