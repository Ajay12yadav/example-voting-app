pipeline {
    agent any

    options {
        skipDefaultCheckout(true)
        timestamps()
        timeout(time: 30, unit: 'MINUTES')
        buildDiscarder(logRotator(numToKeepStr: '10'))
        disableConcurrentBuilds()
    }

    parameters {
        booleanParam(name: 'FORCE_BUILD', defaultValue: false,
                     description: 'Build and push every service, ignoring changeset filtering')
    }

    environment {
        REGISTRY   = 'ghcr.io'
        REPO_OWNER = 'ajay12yadav'
        SONAR_URL  = 'http://sonarqube:9000'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
                sh 'git log --oneline -n 1'
            }
        }

        stage('Services') {
            parallel {
                stage('Vote') {
                    when {
                        anyOf {
                            changeset "vote/**"
                            expression { return params.FORCE_BUILD }
                        }
                    }
                    environment { SERVICE = 'vote' }
                    stages {
                        stage('Vote: Build') {
                            steps {
                                sh 'docker build --pull -t ${SERVICE}:${BUILD_NUMBER} ./${SERVICE}'
                            }
                        }
                        stage('Vote: SonarQube') {
                            steps {
                                withCredentials([string(credentialsId: 'sonar-token', variable: 'SONAR_TOKEN')]) {
                                    sh '''
                                        docker run --rm --network ci-net \
                                          -e SONAR_HOST_URL="${SONAR_URL}" \
                                          -e SONAR_TOKEN="${SONAR_TOKEN}" \
                                          -v "$WORKSPACE/${SERVICE}:/usr/src" \
                                          sonarsource/sonar-scanner-cli \
                                          -Dsonar.projectKey=${SERVICE} \
                                          -Dsonar.projectName=${SERVICE} \
                                          -Dsonar.sources=. \
                                          -Dsonar.host.url=${SONAR_URL} \
                                          -Dsonar.token=${SONAR_TOKEN}
                                    '''
                                }
                            }
                        }
                        stage('Vote: Quality Gate') {
                            steps {
                                withCredentials([string(credentialsId: 'sonar-token', variable: 'SONAR_TOKEN')]) {
                                    sh '''
                                        for i in $(seq 1 30); do
                                          STATUS=$(curl -sf -u "${SONAR_TOKEN}:" \
                                            "${SONAR_URL}/api/qualitygates/project_status?projectKey=${SERVICE}" \
                                            | sed -n 's/.*"status":"\([^"]*\)".*/\1/p')
                                          if [ "$STATUS" = "OK" ]; then
                                            echo "Quality Gate passed for ${SERVICE}"
                                            exit 0
                                          elif [ "$STATUS" = "ERROR" ]; then
                                            echo "Quality Gate FAILED for ${SERVICE}"
                                            exit 1
                                          fi
                                          sleep 2
                                        done
                                        echo "Timed out waiting for Quality Gate status on ${SERVICE}"
                                        exit 1
                                    '''
                                }
                            }
                        }
                        stage('Vote: Scan') {
                            steps {
                                sh 'trivy image --scanners vuln --severity HIGH,CRITICAL --exit-code 0 --no-progress ${SERVICE}:${BUILD_NUMBER}'
                            }
                        }
                        stage('Vote: Push') {
                            steps {
                                withCredentials([usernamePassword(
                                        credentialsId: 'ghcr-credentials',
                                        usernameVariable: 'GHCR_USER',
                                        passwordVariable: 'GHCR_PASS')]) {
                                    sh '''
                                        export DOCKER_CONFIG="$WORKSPACE/.docker-${SERVICE}"
                                        mkdir -p "$DOCKER_CONFIG"
                                        printf '%s' "$GHCR_PASS" | docker login ${REGISTRY} -u "$GHCR_USER" --password-stdin
                                        docker tag  ${SERVICE}:${BUILD_NUMBER} ${REGISTRY}/${REPO_OWNER}/${SERVICE}:${BUILD_NUMBER}
                                        docker push ${REGISTRY}/${REPO_OWNER}/${SERVICE}:${BUILD_NUMBER}
                                        docker logout ${REGISTRY}
                                    '''
                                }
                            }
                        }
                    }
                }

                stage('Result') {
                    when {
                        anyOf {
                            changeset "result/**"
                            expression { return params.FORCE_BUILD }
                        }
                    }
                    environment { SERVICE = 'result' }
                    stages {
                        stage('Result: Build') {
                            steps {
                                sh 'docker build --pull -t ${SERVICE}:${BUILD_NUMBER} ./${SERVICE}'
                            }
                        }
                        stage('Result: SonarQube') {
                            steps {
                                withCredentials([string(credentialsId: 'sonar-token', variable: 'SONAR_TOKEN')]) {
                                    sh '''
                                        docker run --rm --network ci-net \
                                          -e SONAR_HOST_URL="${SONAR_URL}" \
                                          -e SONAR_TOKEN="${SONAR_TOKEN}" \
                                          -v "$WORKSPACE/${SERVICE}:/usr/src" \
                                          sonarsource/sonar-scanner-cli \
                                          -Dsonar.projectKey=${SERVICE} \
                                          -Dsonar.projectName=${SERVICE} \
                                          -Dsonar.sources=. \
                                          -Dsonar.host.url=${SONAR_URL} \
                                          -Dsonar.token=${SONAR_TOKEN}
                                    '''
                                }
                            }
                        }
                        stage('Result: Quality Gate') {
                            steps {
                                withCredentials([string(credentialsId: 'sonar-token', variable: 'SONAR_TOKEN')]) {
                                    sh '''
                                        for i in $(seq 1 30); do
                                          STATUS=$(curl -sf -u "${SONAR_TOKEN}:" \
                                            "${SONAR_URL}/api/qualitygates/project_status?projectKey=${SERVICE}" \
                                            | sed -n 's/.*"status":"\([^"]*\)".*/\1/p')
                                          if [ "$STATUS" = "OK" ]; then
                                            echo "Quality Gate passed for ${SERVICE}"
                                            exit 0
                                          elif [ "$STATUS" = "ERROR" ]; then
                                            echo "Quality Gate FAILED for ${SERVICE}"
                                            exit 1
                                          fi
                                          sleep 2
                                        done
                                        echo "Timed out waiting for Quality Gate status on ${SERVICE}"
                                        exit 1
                                    '''
                                }
                            }
                        }
                        stage('Result: Scan') {
                            steps {
                                sh 'trivy image --scanners vuln --severity HIGH,CRITICAL --exit-code 0 --no-progress ${SERVICE}:${BUILD_NUMBER}'
                            }
                        }
                        stage('Result: Push') {
                            steps {
                                withCredentials([usernamePassword(
                                        credentialsId: 'ghcr-credentials',
                                        usernameVariable: 'GHCR_USER',
                                        passwordVariable: 'GHCR_PASS')]) {
                                    sh '''
                                        export DOCKER_CONFIG="$WORKSPACE/.docker-${SERVICE}"
                                        mkdir -p "$DOCKER_CONFIG"
                                        printf '%s' "$GHCR_PASS" | docker login ${REGISTRY} -u "$GHCR_USER" --password-stdin
                                        docker tag  ${SERVICE}:${BUILD_NUMBER} ${REGISTRY}/${REPO_OWNER}/${SERVICE}:${BUILD_NUMBER}
                                        docker push ${REGISTRY}/${REPO_OWNER}/${SERVICE}:${BUILD_NUMBER}
                                        docker logout ${REGISTRY}
                                    '''
                                }
                            }
                        }
                    }
                }

                stage('Worker') {
                    when {
                        anyOf {
                            changeset "worker/**"
                            expression { return params.FORCE_BUILD }
                        }
                    }
                    environment { SERVICE = 'worker' }
                    stages {
                        stage('Worker: Build') {
                            steps {
                                sh 'docker build --pull -t ${SERVICE}:${BUILD_NUMBER} ./${SERVICE}'
                            }
                        }
                        stage('Worker: SonarQube') {
                            steps {
                                withCredentials([string(credentialsId: 'sonar-token', variable: 'SONAR_TOKEN')]) {
                                    sh '''
                                        docker run --rm --network ci-net \
                                          -e SONAR_HOST_URL="${SONAR_URL}" \
                                          -e SONAR_TOKEN="${SONAR_TOKEN}" \
                                          -v "$WORKSPACE/${SERVICE}:/usr/src" \
                                          sonarsource/sonar-scanner-cli \
                                          -Dsonar.projectKey=${SERVICE} \
                                          -Dsonar.projectName=${SERVICE} \
                                          -Dsonar.sources=. \
                                          -Dsonar.host.url=${SONAR_URL} \
                                          -Dsonar.token=${SONAR_TOKEN}
                                    '''
                                }
                            }
                        }
                        stage('Worker: Quality Gate') {
                            steps {
                                withCredentials([string(credentialsId: 'sonar-token', variable: 'SONAR_TOKEN')]) {
                                    sh '''
                                        for i in $(seq 1 30); do
                                          STATUS=$(curl -sf -u "${SONAR_TOKEN}:" \
                                            "${SONAR_URL}/api/qualitygates/project_status?projectKey=${SERVICE}" \
                                            | sed -n 's/.*"status":"\([^"]*\)".*/\1/p')
                                          if [ "$STATUS" = "OK" ]; then
                                            echo "Quality Gate passed for ${SERVICE}"
                                            exit 0
                                          elif [ "$STATUS" = "ERROR" ]; then
                                            echo "Quality Gate FAILED for ${SERVICE}"
                                            exit 1
                                          fi
                                          sleep 2
                                        done
                                        echo "Timed out waiting for Quality Gate status on ${SERVICE}"
                                        exit 1
                                    '''
                                }
                            }
                        }
                        stage('Worker: Scan') {
                            steps {
                                sh 'trivy image --scanners vuln --severity HIGH,CRITICAL --exit-code 0 --no-progress ${SERVICE}:${BUILD_NUMBER}'
                            }
                        }
                        stage('Worker: Push') {
                            steps {
                                withCredentials([usernamePassword(
                                        credentialsId: 'ghcr-credentials',
                                        usernameVariable: 'GHCR_USER',
                                        passwordVariable: 'GHCR_PASS')]) {
                                    sh '''
                                        export DOCKER_CONFIG="$WORKSPACE/.docker-${SERVICE}"
                                        mkdir -p "$DOCKER_CONFIG"
                                        printf '%s' "$GHCR_PASS" | docker login ${REGISTRY} -u "$GHCR_USER" --password-stdin
                                        docker tag  ${SERVICE}:${BUILD_NUMBER} ${REGISTRY}/${REPO_OWNER}/${SERVICE}:${BUILD_NUMBER}
                                        docker push ${REGISTRY}/${REPO_OWNER}/${SERVICE}:${BUILD_NUMBER}
                                        docker logout ${REGISTRY}
                                    '''
                                }
                            }
                        }
                    }
                }
            }
        }
    }

    post {
        always {
            sh '''
                for s in vote result worker; do
                    docker rmi ${s}:${BUILD_NUMBER} || true
                    docker rmi ${REGISTRY}/${REPO_OWNER}/${s}:${BUILD_NUMBER} || true
                done
            '''
            cleanWs()
        }
    }
}