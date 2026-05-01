pipeline {
    agent any

    environment {
        IMAGE_NAME = "html-website"
    }

    stages {

        stage('Build Image') {
            steps {
                sh "docker build -t ${IMAGE_NAME} ."
            }
        }

        stage('Run Container') {
            steps {
                sh 'docker rm -f test-container || true'
                sh "docker run -d -p 9091:80 --name test-container ${IMAGE_NAME}"
            }
        }

        stage('Test') {
            steps {
                sh 'sleep 5'
                sh 'curl http://localhost:9091'
            }
        }
    }
}