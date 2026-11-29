pipeline {
    agent any

    options {
        skipDefaultCheckout(true)
        timestamps()
        timeout(time: 15, unit: 'MINUTES')
        buildDiscarder(logRotator(numToKeepStr: '10'))
        disableConcurrentBuilds()
    }

    environment {
        IMAGE_NAME = 'vote'
        REGISTRY   = 'ghcr.io'
        REPO_OWNER = 'ajay12yadav'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
                sh 'git log --oneline -n 1'
            }
        }

        stage('Vote') {
            when { changeset "vote/**" }
            stages {
                stage('Build Vote Image') {
                    steps {
                        sh 'docker build --pull -t ${IMAGE_NAME}:${BUILD_NUMBER} ./vote'
                    }
                }

                stage('Trivy Scan') {
                    steps {
                        sh 'trivy image --scanners vuln --severity HIGH,CRITICAL --exit-code 0 --no-progress ${IMAGE_NAME}:${BUILD_NUMBER}'
                    }
                }

                stage('Push Image') {
                    steps {
                        withCredentials([usernamePassword(
                                credentialsId: 'ghcr-credentials',
                                usernameVariable: 'GHCR_USER',
                                passwordVariable: 'GHCR_PASS')]) {
                            sh '''
                                export DOCKER_CONFIG="$WORKSPACE/.docker"
                                mkdir -p "$DOCKER_CONFIG"
                                printf '%s' "$GHCR_PASS" | docker login ${REGISTRY} -u "$GHCR_USER" --password-stdin
                                docker tag  ${IMAGE_NAME}:${BUILD_NUMBER} ${REGISTRY}/${REPO_OWNER}/${IMAGE_NAME}:${BUILD_NUMBER}
                                docker push ${REGISTRY}/${REPO_OWNER}/${IMAGE_NAME}:${BUILD_NUMBER}
                                docker logout ${REGISTRY}
                            '''
                        }
                    }
                }
            }
        }
    }

    post {
        always {
            sh '''
                docker rmi ${IMAGE_NAME}:${BUILD_NUMBER} || true
                docker rmi ${REGISTRY}/${REPO_OWNER}/${IMAGE_NAME}:${BUILD_NUMBER} || true
            '''
            cleanWs()
        }
    }
}