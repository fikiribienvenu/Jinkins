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

