pipeline {
    agent any

    environment {
        IMAGE_NAME = 'bmi-calculator-node'
        IMAGE_TAG  = "${BUILD_NUMBER}"
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build') {
            steps {
                sh 'npm install'
                sh 'node --check server.js'
            }
        }

        stage('Automated Test') {
            steps {
                sh '''
                    if grep -q '"test"' package.json && ! grep -q 'no test specified' package.json; then
                        npm test
                    else
                        timeout 5 node server.js || [ $? -eq 124 ]
                    fi
                '''
            }
        }

        stage('Security Scan') {
            steps {
                sh '''
                    npm audit --audit-level=high || true
                    grep -rnE "(password|secret|api_key|token|private_key)[[:space:]]*[:=][[:space:]]*['\"][^'\"]{6,}" --exclude-dir={node_modules,.git} . || echo "No hardcoded secrets found"
                '''
            }
        }

        stage('Docker Build & Push') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-creds', usernameVariable: 'DH_USER', passwordVariable: 'DH_PASS')]) {
                    sh '''
                        echo "$DH_PASS" | docker login -u "$DH_USER" --password-stdin
                        docker build -t "${DH_USER}/${IMAGE_NAME}:${IMAGE_TAG}" -t "${DH_USER}/${IMAGE_NAME}:latest" .
                        docker push "${DH_USER}/${IMAGE_NAME}:${IMAGE_TAG}"
                        docker push "${DH_USER}/${IMAGE_NAME}:latest"
                    '''
                }
            }
        }
    }
}