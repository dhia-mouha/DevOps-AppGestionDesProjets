pipeline {
    agent any

    stages {
        stage('Build and Test Maven') {
            steps {
                dir('backend') {
                    sh 'mvn -B clean verify'
                }
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '''
                    docker build -t backend-app:latest ./backend
                    docker image inspect backend-app:latest
                '''
            }
        }

        stage('Archive JAR') {
            steps {
                archiveArtifacts artifacts: 'backend/target/backend-1.0.0.jar',
                                 fingerprint: true
            }
        }
    }
}
