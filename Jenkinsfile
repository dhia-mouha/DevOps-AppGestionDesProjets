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

        stage('Deploy MySQL') {
            steps {
                sh '''
                    docker network inspect "$APP_NETWORK" >/dev/null 2>&1 ||
                        docker network create "$APP_NETWORK"

                    if docker container inspect mysql >/dev/null 2>&1; then
                        docker rm -f mysql
                    fi

                    docker run -d \
                        --name mysql \
                        --network "$APP_NETWORK" \
                        -e MYSQL_ALLOW_EMPTY_PASSWORD=yes \
                        -e MYSQL_DATABASE=test_db \
                        -v jenkins-mysql-data:/var/lib/mysql \
                        --health-cmd='mysqladmin ping -h localhost' \
                        --health-interval=10s \
                        --health-timeout=5s \
                        --health-retries=12 \
                        mysql:8.0

                    for i in $(seq 1 60); do
                        status=$(docker inspect --format='{{.State.Health.Status}}' mysql)
                        if [ "$status" = "healthy" ]; then
                            exit 0
                        fi
                        sleep 2
                    done

                    docker logs mysql
                    echo "MySQL did not become healthy"
                    exit 1
                '''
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
