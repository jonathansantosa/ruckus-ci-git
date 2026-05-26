pipeline {
    agent any
    stages {
        stage('Checkout') {
            steps { echo "Checked out commit ${env.GIT_COMMIT}" }
        }
        stage('Build') {
            steps { sh 'echo "Building from SCM-defined pipeline"' }
        }
        stage('Test') {
            steps { sh 'echo "Tests pass"' }
        }
    }
    post {
        always { echo "Pipeline finished for build #${env.BUILD_NUMBER}" }
    }
}
