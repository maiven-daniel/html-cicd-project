pipeline {
    agent any

    environment {
        IMAGE_NAME = "html-website"
    }

    stages {

        stage('Build Image') {
            steps {
                bat 'docker build -t %IMAGE_NAME% .'
            }
        }

        stage('Run Container') {
            steps {
                bat 'docker rm -f test-container || exit 0'
                bat 'docker run -d -p 9091:80 --name test-container %IMAGE_NAME%'
            }
        }

        stage('Test') {
            steps {
                bat 'curl http://localhost:9091'
            }
        }
    }
}