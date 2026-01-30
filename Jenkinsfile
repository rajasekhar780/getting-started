pipeline {
    agent any

    stages {

        stage('Checkout Code') {
            steps {
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t nginx-jenkins-demo:1.0 .'
            }
        }

        stage('Run Container') {
            steps {
                sh '''
                  docker stop nginx-demo || true
                  docker rm nginx-demo || true

                  docker run -d \
                    --name nginx-demo \
                    -p 9090:80 \
                    nginx-jenkins-demo:1.0
                '''
            }
        }
    }
}
