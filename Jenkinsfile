pipeline {
    agent any

    environment {
        IMAGE_NAME = 'my-jenkins-site'
        CONTAINER_NAME = 'live-jenkins-site'
        HOST_PORT = '8081'
    }

    stages {
        stage('Build') {
            steps {
                echo 'Building Docker image from repository...'
                sh "docker build -t ${IMAGE_NAME}:${BUILD_NUMBER} -t ${IMAGE_NAME}:latest ."
            }
        }

        stage('Test') {
            steps {
                echo 'Testing container response...'
                sh """
                    docker rm -f test-${BUILD_NUMBER} || true
                    docker run -d --name test-${BUILD_NUMBER} -p 8082:80 ${IMAGE_NAME}:${BUILD_NUMBER}
                    sleep 2
                    curl -f http://localhost:8082/ > /dev/null
                    docker rm -f test-${BUILD_NUMBER}
                """
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying updated container...'
                sh """
                    docker rm -f ${CONTAINER_NAME} || true
                    docker run -d --restart unless-stopped --name ${CONTAINER_NAME} -p ${HOST_PORT}:80 ${IMAGE_NAME}:latest
                """
            }
        }
    }

    post {
        failure {
            sh "docker rm -f test-${BUILD_NUMBER} || true"
            echo "Build #${BUILD_NUMBER} failed."
        }
    }
}
