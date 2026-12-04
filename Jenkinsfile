pipeline {
    agent any

    environment {
        APP_NETWORK = 'spring-boot-net'
    }

    stages {
        stage('Build Maven') {
            steps {
                dir('backend') {
                    sh 'mvn -B clean package -DskipTests'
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
                        --network "$APP_NETWORK" \
                        --restart unless-stopped \
                        -p 8081:8080 \
                        -e SPRING_DATASOURCE_URL='jdbc:mysql://mysql:3306/test_db' \
                        -e SPRING_DATASOURCE_USERNAME=root \
                        -e SPRING_DATASOURCE_PASSWORD= \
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
