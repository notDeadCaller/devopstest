pipeline {
    agent any

    environment {
        IMAGE_NAME = "devopstest-app"
    }

    stages {

        stage('Checkout') {
            steps {
                echo '--- Cloning repository ---'
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                echo '--- Building Docker image ---'
                sh "docker build -t ${IMAGE_NAME}:latest ."
            }
        }

        stage('Test') {
            steps {
                echo '--- Running tests ---'
                // --rm cleans up the container automatically after it exits
                sh "docker run --rm --name devopstest-run ${IMAGE_NAME}:latest"
            }
        }
    }

    post {
        success {
            echo 'Pipeline completed SUCCESSFULLY!'
        }
        failure {
            echo 'Pipeline FAILED. Check logs above.'
        }
        always {
            // Safety cleanup in case container got stuck
            sh "docker rm -f devopstest-run || true"
        }
    }
}
