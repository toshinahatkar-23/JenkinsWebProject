pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build') {
            steps {
                sh 'mkdir -p dist && cp index.html dist/'
            }
        }

        stage('Archive') {
            steps {
                archiveArtifacts artifacts: 'dist/*'
            }
        }

        stage('Deploy') {
            steps {
                sh 'sudo cp dist/* /var/www/html/'
            }
        }
    }
post {
    always {
        step([$class: 'GitHubCommitStatusSetter'])
    }
}
}
