pipeline {
  agent any

  environment {
    DOCKER_IMAGE = 'ci-cd-sample-app:latest'
  }

  stages {
    stage('Checkout') {
      steps {
        echo 'Checking out source code from GitHub'
      }
    }

    stage('Install Dependencies') {
      steps {
        sh 'npm install'
      }
    }

    stage('Run Tests') {
      steps {
        sh 'npm test'
      }
    }

    stage('Build Docker Image') {
      steps {
        sh 'docker build -t ${DOCKER_IMAGE} .' 
      }
    }

    stage('Deploy') {
      steps {
        echo 'Deploying container to target environment'
        sh 'docker run -d -p 3000:3000 --name ci-cd-sample-app ${DOCKER_IMAGE}'
      }
    }
  }
}
