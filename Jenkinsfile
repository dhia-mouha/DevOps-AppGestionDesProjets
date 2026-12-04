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

        stage('Docker Build') {
            steps {
                sh 'docker build -t backend-app:latest ./backend'
            }
        }

        stage('Deploy Backend') {
            steps {
                sh '''
                    if docker container inspect backend-app >/dev/null 2>&1; then
                        docker rm -f backend-app
                    fi

                    docker run -d \
                        --name backend-app \
                        --restart unless-stopped \
                        -p 8081:8080 \
                        -e SPRING_DATASOURCE_URL='jdbc:h2:mem:appdb;MODE=MySQL;DB_CLOSE_DELAY=-1' \
                        -e SPRING_DATASOURCE_USERNAME=sa \
                        -e SPRING_DATASOURCE_PASSWORD= \
                        -e SPRING_JPA_HIBERNATE_DDL_AUTO=update \
                        backend-app:latest
                '''
            }
        }

        stage('Verify Deployment') {
            steps {
                sh '''
                    for i in $(seq 1 60); do
                        if curl -fsS http://localhost:8081/entreprise/all; then
                            echo
                            docker ps
                            docker logs --tail=80 backend-app
                            exit 0
                        fi
                        sleep 3
                    done

                    docker ps -a
                    docker logs backend-app
                    echo "Backend did not become ready"
                    exit 1
                '''
            }
        }
    }
}
