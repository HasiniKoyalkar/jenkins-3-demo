pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo "Jenkins 3 Pipeline - Multibranch Checkout"
            }
        }
        stage('Build & Test') {
            parallel {
                stage('Build') {
                    steps {
                        echo "Building…"
                    }
                }
                stage('Test') {
                    steps {
                        echo "Testing…"
                    }
                }
            }
        }
        stage('Deploy') {
            steps {
                echo "Deploying Production Build"
            }
        }
    }

    post {
        success { echo "Jenkins 3 Pipeline Success" }
        failure { echo "Jenkins 3 Pipeline Failed" }
    }
}
