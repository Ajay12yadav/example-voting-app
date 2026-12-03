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
        booleanParam(name: 'SKIP_SONAR', defaultValue: false,
                     description: 'Skip SonarQube scan/gate temporarily while testing Argo CD auto-sync')
    }

    environment {
        REGISTRY       = 'ghcr.io'
        REPO_OWNER     = 'ajay12yadav'
        SONAR_URL      = 'http://sonarqube:9000'
        ENFORCE_GATE   = 'false'
        MANIFESTS_REPO = 'https://github.com/Ajay12yadav/voting-app-manifests.git'
        DEPLOY_BRANCH  = 'ci/milestone-0'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
                sh '''
                    set -e
                    git log --oneline -n 1
                    CURRENT_BRANCH="${BRANCH_NAME:-$(git rev-parse --abbrev-ref HEAD)}"
                    echo "Current branch detected: ${CURRENT_BRANCH}"
                    printf '%s' "${CURRENT_BRANCH}" > .detected-branch
                '''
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
                            when { expression { return !params.SKIP_SONAR } }
                            steps {
                                withCredentials([string(credentialsId: 'sonar-token', variable: 'SONAR_TOKEN')]) {
                                    sh '''
                                        docker run --rm --network ci-net \
                                          -u "$(id -u):$(id -g)" \
                                          -e SONAR_TOKEN \
                                          -e SONAR_HOST_URL="${SONAR_URL}" \
                                          -e SONAR_USER_HOME=/tmp/.sonar \
                                          -e SONAR_SCANNER_OPTS="-Xmx1024m" \
                                          -v jenkins_home:/var/jenkins_home \
                                          -w "$WORKSPACE/${SERVICE}" \
                                          sonarsource/sonar-scanner-cli:12.5.0.4351_8.5.0 \
                                          -Dsonar.projectKey=${SERVICE} \
                                          -Dsonar.projectName=${SERVICE} \
                                          -Dsonar.projectBaseDir="$WORKSPACE/${SERVICE}" \
                                          -Dsonar.sources=. \
                                          -Dsonar.working.directory="$WORKSPACE/${SERVICE}/.scannerwork" \
                                          -Dsonar.exclusions="**/*.js,**/*.jsx,**/*.ts,**/*.tsx,**/node_modules/**"
                                    '''
                                }
                            }
                        }
                        stage('Vote: Quality Gate') {
                            when { expression { return !params.SKIP_SONAR } }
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
                                        touch "$WORKSPACE/.built-${SERVICE}"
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
                            when { expression { return !params.SKIP_SONAR } }
                            steps {
                                withCredentials([string(credentialsId: 'sonar-token', variable: 'SONAR_TOKEN')]) {
                                    sh '''
                                        docker run --rm --network ci-net \
                                          -u "$(id -u):$(id -g)" \
                                          -e SONAR_TOKEN \
                                          -e SONAR_HOST_URL="${SONAR_URL}" \
                                          -e SONAR_USER_HOME=/tmp/.sonar \
                                          -e SONAR_SCANNER_OPTS="-Xmx1024m" \
                                          -v jenkins_home:/var/jenkins_home \
                                          -w "$WORKSPACE/${SERVICE}" \
                                          sonarsource/sonar-scanner-cli:12.5.0.4351_8.5.0 \
                                          -Dsonar.projectKey=${SERVICE} \
                                          -Dsonar.projectName=${SERVICE} \
                                          -Dsonar.projectBaseDir="$WORKSPACE/${SERVICE}" \
                                          -Dsonar.sources=. \
                                          -Dsonar.working.directory="$WORKSPACE/${SERVICE}/.scannerwork" \
                                          -Dsonar.exclusions="**/*.js,**/*.jsx,**/*.ts,**/*.tsx,**/node_modules/**"
                                    '''
                                }
                            }
                        }
                        stage('Result: Quality Gate') {
                            when { expression { return !params.SKIP_SONAR } }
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
                                        touch "$WORKSPACE/.built-${SERVICE}"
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
                            when { expression { return !params.SKIP_SONAR } }
                            steps {
                                withCredentials([string(credentialsId: 'sonar-token', variable: 'SONAR_TOKEN')]) {
                                    sh '''
                                        docker run --rm --network ci-net \
                                          -u "$(id -u):$(id -g)" \
                                          -e SONAR_TOKEN \
                                          -e SONAR_HOST_URL="${SONAR_URL}" \
                                          -e SONAR_USER_HOME=/tmp/.sonar \
                                          -e SONAR_SCANNER_OPTS="-Xmx1024m" \
                                          -v jenkins_home:/var/jenkins_home \
                                          -w "$WORKSPACE/${SERVICE}" \
                                          sonarsource/sonar-scanner-cli:12.5.0.4351_8.5.0 \
                                          -Dsonar.projectKey=${SERVICE} \
                                          -Dsonar.projectName=${SERVICE} \
                                          -Dsonar.projectBaseDir="$WORKSPACE/${SERVICE}" \
                                          -Dsonar.sources=. \
                                          -Dsonar.working.directory="$WORKSPACE/${SERVICE}/.scannerwork" \
                                          -Dsonar.exclusions="**/*.js,**/*.jsx,**/*.ts,**/*.tsx,**/node_modules/**"
                                    '''
                                }
                            }
                        }
                        stage('Worker: Quality Gate') {
                            when { expression { return !params.SKIP_SONAR } }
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
                                        touch "$WORKSPACE/.built-${SERVICE}"
                                    '''
                                }
                            }
                        }
                    }
                }
            }
        }

        stage('Update Manifests') {
            steps {
                withCredentials([usernamePassword(
                        credentialsId: 'manifests-git',
                        usernameVariable: 'GIT_USER',
                        passwordVariable: 'GIT_PASS')]) {
                    sh '''
                        set -e
                        CURRENT_BRANCH=$(cat .detected-branch 2>/dev/null || echo "")
                        if [ "$CURRENT_BRANCH" != "${DEPLOY_BRANCH}" ]; then
                          echo "Skipping manifest update on branch '${CURRENT_BRANCH}' (expected '${DEPLOY_BRANCH}')"
                          exit 0
                        fi

                        BUILT=""
                        for f in .built-*; do
                          [ -e "$f" ] || continue
                          BUILT="$BUILT ${f#.built-}"
                        done
                        if [ -z "$BUILT" ]; then
                          echo "No services were pushed in this build; manifests unchanged"
                          exit 0
                        fi

                        LIST=$(echo $BUILT)
                        SRC=$(git rev-parse --short HEAD)
                        echo "Updating manifests for: $LIST -> tag ${BUILD_NUMBER}"

                        rm -rf manifests-repo
                        AUTH_URL="https://${GIT_USER}:${GIT_PASS}@github.com/Ajay12yadav/voting-app-manifests.git"
                        git clone --depth 1 --branch main "$AUTH_URL" manifests-repo
                        cd manifests-repo
                        git remote set-url origin "$AUTH_URL"
                        git config user.name  "jenkins-ci"
                        git config user.email "jenkins-ci@users.noreply.github.com"

                        for svc in $LIST; do
                          sed -i "s|\\(image: ${REGISTRY}/${REPO_OWNER}/${svc}:\\).*|\\1${BUILD_NUMBER}|" voting/${svc}.yaml
                        done

                        for svc in $LIST; do
                          grep -qE "image: ${REGISTRY}/${REPO_OWNER}/${svc}:${BUILD_NUMBER}[[:space:]]*$" voting/${svc}.yaml \
                            || { echo "Tag update did not apply to voting/${svc}.yaml"; exit 1; }
                        done

                        if git diff --quiet; then
                          echo "Manifests already at the desired tags; nothing to commit"
                          exit 0
                        fi
                        git diff
                        git commit -am "deploy: $LIST -> build ${BUILD_NUMBER} (app ${SRC})"

                        for i in 1 2 3; do
                          if git push origin main; then
                            echo "Pushed manifests update"
                            exit 0
                          fi
                          echo "Push rejected (attempt $i); rebasing"
                          git pull --rebase origin main
                        done
                        echo "Could not push manifests after 3 attempts"
                        exit 1
                    '''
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