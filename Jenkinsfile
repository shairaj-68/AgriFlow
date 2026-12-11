
pipeline {
    agent any

    options {
        timestamps()
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Backend Dependencies and Tests') {
            steps {
                sh '''
                    /opt/agriflow-venv/bin/python -m pip install \
                    -r backend/requirements.txt

                    /opt/agriflow-venv/bin/python -m pytest -v \
                    backend/tests
                '''
            }
        }

        stage('Frontend Build') {
            steps {
                dir('frontend') {
                    sh '''
                        npm ci
                        npm run build
                    '''
                }
            }
        }

        stage('Build and Push Docker Images') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-credentials',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_PASS'
                    )
                ]) {
                    sh '''
                        set -eu

                        BACKEND_IMAGE="$DOCKER_USER/agriflow-backend"
                        FRONTEND_IMAGE="$DOCKER_USER/agriflow-frontend"

                        echo "$DOCKER_PASS" | docker login \
                            --username "$DOCKER_USER" \
                            --password-stdin

                        docker build -t "$BACKEND_IMAGE:$BUILD_NUMBER" ./backend
                        docker build -t "$FRONTEND_IMAGE:$BUILD_NUMBER" ./frontend

                        docker tag "$BACKEND_IMAGE:$BUILD_NUMBER" "$BACKEND_IMAGE:latest"
                        docker tag "$FRONTEND_IMAGE:$BUILD_NUMBER" "$FRONTEND_IMAGE:latest"

                        docker push "$BACKEND_IMAGE:$BUILD_NUMBER"
                        docker push "$BACKEND_IMAGE:latest"

                        docker push "$FRONTEND_IMAGE:$BUILD_NUMBER"
                        docker push "$FRONTEND_IMAGE:latest"

                        docker logout
                    '''
                }
            }
        }
    }

    post {
        always {
            echo 'AgriFlow CI/CD pipeline execution completed.'
        }
        success {
            echo 'Both AgriFlow Docker images were pushed successfully!'
        }
        failure {
            echo 'Pipeline failed. Check the failed stage and console output.'
        }
    }
}
