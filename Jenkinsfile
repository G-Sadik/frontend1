pipeline {
    agent any
    environment {
        SCANNER_HOME = tool 'sonar'
    }
    stages {
        stage('clean') {
            steps {
                cleanWs()
            }
        }
        stage('code') {
            steps {
                git 'https://github.com/G-Sadik/frontend1'
            }
        }
        stage('qat') {
            steps {
                withSonarQubeEnv('sonar') {
                    sh """$SCANNER_HOME/bin/sonar-scanner \
                    -Dsonar.projectName=frontend \
                    -Dsonar.projectKey=frontend"""
                }
            }
        }
        stage('dp-check') {
            steps {
                dependencyCheck additionalArguments: '--scan ./', odcInstallation: 'dp-check', nvdCredentialsId: 'nvd-key'
                dependencyCheckPublisher pattern: '**/dependency-check-report.xml'
            }
        }
        stage('image_build') {
            steps {
                sh 'docker build -t sadik18/frontend:v1 .'
            }
        }
        stage('img_scan') {
            steps {
                sh 'trivy image sadik18/frontend:v1'
            }
        }
        stage('img_push') {
            steps {
                script {
                    withDockerRegistry(credentialsId: 'dockerhub') {
                        sh 'docker push sadik18/frontend:v1'
                    }
                }
            }
        }
        stage('deploy') {
            steps {
                sh '''
                    docker rm -f waf || true
                    docker run -d --name waf -p 1000:80 sadik18/frontend:v1
                '''
            }
        }
    }
}
