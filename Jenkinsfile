pipeline {
    agent any

    environment {
        DOCKER_REPO = 'dhiamouha/backend-app'
        APP_NETWORK = 'spring-boot-net'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build Maven') {
            steps {
                dir('backend') {
                    sh 'mvn -B clean package -DskipTests'
                }
            }
        }

        stage('Docker Build') {
            steps {
                sh '''
                    docker build -t backend-app:latest ./backend
                    docker tag backend-app:latest "$DOCKER_REPO:latest"
                '''
            }
        }

        stage('Docker Push') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-creds',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_TOKEN'
                )]) {
                    sh '''
                        set +x
                        printf '%s' "$DOCKER_TOKEN" |
                            docker login -u "$DOCKER_USER" --password-stdin
                        docker push "$DOCKER_REPO:latest"
                        docker logout
                    '''
                }
            }
        }

        stage('Deploy MySQL') {
            steps {
                withCredentials([string(
                    credentialsId: 'mysql-root-password',
                    variable: 'MYSQL_ROOT_PASSWORD'
                )]) {
                    sh '''
                        docker network inspect "$APP_NETWORK" >/dev/null 2>&1 ||
                            docker network create "$APP_NETWORK"

                        if docker container inspect mysql >/dev/null 2>&1; then
                            docker rm -f mysql
                        fi

                        docker run -d \
                            --name mysql \
                            --network "$APP_NETWORK" \
                            -e MYSQL_ROOT_PASSWORD="$MYSQL_ROOT_PASSWORD" \
                            -e MYSQL_DATABASE=test_db \
                            -v mysql-data:/var/lib/mysql \
                            --health-cmd="mysqladmin ping -h localhost" \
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
        }

        stage('Deploy Backend') {
            steps {
                withCredentials([string(
                    credentialsId: 'mysql-root-password',
                    variable: 'MYSQL_ROOT_PASSWORD'
                )]) {
                    sh '''
                        if docker container inspect backend-app >/dev/null 2>&1; then
                            docker rm -f backend-app
                        fi

                        docker pull "$DOCKER_REPO:latest"

                        docker run -d \
                            --name backend-app \
                            --network "$APP_NETWORK" \
                            --restart unless-stopped \
                            -p 8081:8080 \
                            -e SPRING_DATASOURCE_URL='jdbc:mysql://mysql:3306/test_db' \
                            -e SPRING_DATASOURCE_USERNAME=root \
                            -e SPRING_DATASOURCE_PASSWORD="$MYSQL_ROOT_PASSWORD" \
                            "$DOCKER_REPO:latest"
                    '''
                }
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
