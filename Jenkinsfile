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
        REGISTRY     = 'ghcr.io'
        REPO_OWNER   = 'ajay12yadav'
        SONAR_URL    = 'http://sonarqube:9000'
        ENFORCE_GATE = 'false'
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
                        stage('Vote: SonarQube') {
                            steps {
                                withCredentials([string(credentialsId: 'sonar-token', variable: 'SONAR_TOKEN')]) {
                                    sh '''
                                        docker run --rm --network ci-net \
                                          -u "$(id -u):$(id -g)" \
                                          -e SONAR_TOKEN \
                                          -e SONAR_HOST_URL="${SONAR_URL}" \
                                          -e SONAR_USER_HOME=/tmp/.sonar \
                                          -v jenkins_home:/var/jenkins_home \
                                          -w "$WORKSPACE/${SERVICE}" \
                                          sonarsource/sonar-scanner-cli:12.5.0.4351_8.5.0 \
                                          -Dsonar.projectKey=${SERVICE} \
                                          -Dsonar.projectName=${SERVICE} \
                                          -Dsonar.projectBaseDir="$WORKSPACE/${SERVICE}" \
                                          -Dsonar.sources=. \
                                          -Dsonar.working.directory="$WORKSPACE/${SERVICE}/.scannerwork"
                                    '''
                                }
                            }
                        }
                        stage('Vote: Quality Gate') {
                            steps {
                                withCredentials([string(credentialsId: 'sonar-token', variable: 'SONAR_TOKEN')]) {
                                    sh '''
                                        REPORT="$WORKSPACE/${SERVICE}/.scannerwork/report-task.txt"
                                        CE_URL=$(grep '^ceTaskUrl=' "$REPORT" | cut -d= -f2-)
                                        ANALYSIS_ID=""
                                        for i in $(seq 1 60); do
                                          CE=$(curl -sf -u "${SONAR_TOKEN}:" "$CE_URL")
                                          case "$CE" in
                                            *'"status":"SUCCESS"'*)
                                              ANALYSIS_ID=$(echo "$CE" | grep -o '"analysisId":"[^"]*"' | cut -d'"' -f4)
                                              break ;;
                                            *'"status":"FAILED"'*|*'"status":"CANCELED"'*)
                                              echo "Sonar analysis task failed"; exit 1 ;;
                                          esac
                                          sleep 3
                                        done
                                        [ -n "$ANALYSIS_ID" ] || { echo "Timed out waiting for Sonar analysis"; exit 1; }
                                        GATE=$(curl -sf -u "${SONAR_TOKEN}:" "${SONAR_URL}/api/qualitygates/project_status?analysisId=${ANALYSIS_ID}")
                                        STATUS=$(echo "$GATE" | grep -o '"status":"[A-Z]*"' | head -1 | cut -d'"' -f4)
                                        echo "Quality Gate for ${SERVICE}: ${STATUS}"
                                        if [ "$STATUS" != "OK" ] && [ "${ENFORCE_GATE}" = "true" ]; then exit 1; fi
                                    '''
                                }
                            }
                        }
                        stage('Vote: Build') {
                            steps {
                                sh 'docker build --pull -t ${SERVICE}:${BUILD_NUMBER} ./${SERVICE}'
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
                        stage('Result: SonarQube') {
                            steps {
                                withCredentials([string(credentialsId: 'sonar-token', variable: 'SONAR_TOKEN')]) {
                                    sh '''
                                        docker run --rm --network ci-net \
                                          -u "$(id -u):$(id -g)" \
                                          -e SONAR_TOKEN \
                                          -e SONAR_HOST_URL="${SONAR_URL}" \
                                          -e SONAR_USER_HOME=/tmp/.sonar \
                                          -v jenkins_home:/var/jenkins_home \
                                          -w "$WORKSPACE/${SERVICE}" \
                                          sonarsource/sonar-scanner-cli:12.5.0.4351_8.5.0 \
                                          -Dsonar.projectKey=${SERVICE} \
                                          -Dsonar.projectName=${SERVICE} \
                                          -Dsonar.projectBaseDir="$WORKSPACE/${SERVICE}" \
                                          -Dsonar.sources=. \
                                          -Dsonar.working.directory="$WORKSPACE/${SERVICE}/.scannerwork"
                                    '''
                                }
                            }
                        }
                        stage('Result: Quality Gate') {
                            steps {
                                withCredentials([string(credentialsId: 'sonar-token', variable: 'SONAR_TOKEN')]) {
                                    sh '''
                                        REPORT="$WORKSPACE/${SERVICE}/.scannerwork/report-task.txt"
                                        CE_URL=$(grep '^ceTaskUrl=' "$REPORT" | cut -d= -f2-)
                                        ANALYSIS_ID=""
                                        for i in $(seq 1 60); do
                                          CE=$(curl -sf -u "${SONAR_TOKEN}:" "$CE_URL")
                                          case "$CE" in
                                            *'"status":"SUCCESS"'*)
                                              ANALYSIS_ID=$(echo "$CE" | grep -o '"analysisId":"[^"]*"' | cut -d'"' -f4)
                                              break ;;
                                            *'"status":"FAILED"'*|*'"status":"CANCELED"'*)
                                              echo "Sonar analysis task failed"; exit 1 ;;
                                          esac
                                          sleep 3
                                        done
                                        [ -n "$ANALYSIS_ID" ] || { echo "Timed out waiting for Sonar analysis"; exit 1; }
                                        GATE=$(curl -sf -u "${SONAR_TOKEN}:" "${SONAR_URL}/api/qualitygates/project_status?analysisId=${ANALYSIS_ID}")
                                        STATUS=$(echo "$GATE" | grep -o '"status":"[A-Z]*"' | head -1 | cut -d'"' -f4)
                                        echo "Quality Gate for ${SERVICE}: ${STATUS}"
                                        if [ "$STATUS" != "OK" ] && [ "${ENFORCE_GATE}" = "true" ]; then exit 1; fi
                                    '''
                                }
                            }
                        }
                        stage('Result: Build') {
                            steps {
                                sh 'docker build --pull -t ${SERVICE}:${BUILD_NUMBER} ./${SERVICE}'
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
                        stage('Worker: SonarQube') {
                            steps {
                                withCredentials([string(credentialsId: 'sonar-token', variable: 'SONAR_TOKEN')]) {
                                    sh '''
                                        docker run --rm --network ci-net \
                                          -u "$(id -u):$(id -g)" \
                                          -e SONAR_TOKEN \
                                          -e SONAR_HOST_URL="${SONAR_URL}" \
                                          -e SONAR_USER_HOME=/tmp/.sonar \
                                          -v jenkins_home:/var/jenkins_home \
                                          -w "$WORKSPACE/${SERVICE}" \
                                          sonarsource/sonar-scanner-cli:12.5.0.4351_8.5.0 \
                                          -Dsonar.projectKey=${SERVICE} \
                                          -Dsonar.projectName=${SERVICE} \
                                          -Dsonar.projectBaseDir="$WORKSPACE/${SERVICE}" \
                                          -Dsonar.sources=. \
                                          -Dsonar.working.directory="$WORKSPACE/${SERVICE}/.scannerwork"
                                    '''
                                }
                            }
                        }
                        stage('Worker: Quality Gate') {
                            steps {
                                withCredentials([string(credentialsId: 'sonar-token', variable: 'SONAR_TOKEN')]) {
                                    sh '''
                                        REPORT="$WORKSPACE/${SERVICE}/.scannerwork/report-task.txt"
                                        CE_URL=$(grep '^ceTaskUrl=' "$REPORT" | cut -d= -f2-)
                                        ANALYSIS_ID=""
                                        for i in $(seq 1 60); do
                                          CE=$(curl -sf -u "${SONAR_TOKEN}:" "$CE_URL")
                                          case "$CE" in
                                            *'"status":"SUCCESS"'*)
                                              ANALYSIS_ID=$(echo "$CE" | grep -o '"analysisId":"[^"]*"' | cut -d'"' -f4)
                                              break ;;
                                            *'"status":"FAILED"'*|*'"status":"CANCELED"'*)
                                              echo "Sonar analysis task failed"; exit 1 ;;
                                          esac
                                          sleep 3
                                        done
                                        [ -n "$ANALYSIS_ID" ] || { echo "Timed out waiting for Sonar analysis"; exit 1; }
                                        GATE=$(curl -sf -u "${SONAR_TOKEN}:" "${SONAR_URL}/api/qualitygates/project_status?analysisId=${ANALYSIS_ID}")
                                        STATUS=$(echo "$GATE" | grep -o '"status":"[A-Z]*"' | head -1 | cut -d'"' -f4)
                                        echo "Quality Gate for ${SERVICE}: ${STATUS}"
                                        if [ "$STATUS" != "OK" ] && [ "${ENFORCE_GATE}" = "true" ]; then exit 1; fi
                                    '''
                                }
                            }
                        }
                        stage('Worker: Build') {
                            steps {
                                sh 'docker build --pull -t ${SERVICE}:${BUILD_NUMBER} ./${SERVICE}'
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