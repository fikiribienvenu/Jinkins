pipeline {
  agent any

  stages {
    stage('Checkout') {
      steps { checkout scm }
    }

    stage('Build') {
      steps {
        echo 'Building on Windows...'
        bat 'dir'   // example: replace with your actual build command
      }
    }

    stage('Test') {
      steps {
        bat 'echo Running tests...'
        // bat 'pytest' or other test commands
      }
    }
  }
}

pipeline {
    agent any

    environment {
        // Change this to your Docker Hub repo
        DOCKER_IMAGE = 'dockerhub_username/my-web-app'
        // Use your Jenkins credentials ID
        DOCKER_CREDENTIALS_ID = 'docker-hub-credentials'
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
                    echo "Building Docker image..."
                    dockerImage = docker.build("${DOCKER_IMAGE}:latest")
                }
            }
        }

        stage('Login & Push to Docker Hub') {
            steps {
                script {
                    echo "Pushing Docker image to Docker Hub..."
                    docker.withRegistry('https://index.docker.io/v1/', DOCKER_CREDENTIALS_ID) {
                        dockerImage.push('latest')
                    }
                }
            }
        }
    }

    post {
        success {
            echo "🎉 Build and Push completed successfully!"
        }
        failure {
            echo "❌ Build failed — check console output."
        }
    }
}
