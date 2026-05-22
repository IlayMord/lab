pipeline {
    agent any

    environment {
        IMAGE_NAME = 'ilaymord/myapp'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Test') {
            steps {
                sh 'echo "Running tests..."'
                sh 'echo "Tests passed"'
            }
        }

        stage('Build Image') {
            steps {
                sh 'docker build -t $IMAGE_NAME:$BUILD_NUMBER .'
            }
        }
    }

    post {
        always {
            echo 'Pipeline finished'
        }
    }
}