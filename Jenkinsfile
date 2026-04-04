pipeline {
    agent any
 
    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }
 
        stage('Build and Test') {
            steps {
                bat 'mvn clean test'
            }
            post {
                always {
                    archiveArtifacts artifacts: 'target/*.jar', allowEmptyArchive: true
                }
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying to staging environment...'
                bat 'if not exist staging mkdir staging'
                bat 'xcopy /Y target\\*.class staging\\ || echo No artifacts to copy'
            }
        }
    }
}