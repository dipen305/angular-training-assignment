pipeline {
    agent { docker { image 'node:26.13.1-alpine3.24' } }
    stages {
        stage('build') {
            steps {
                sh 'node --version'
                sh 'npm i'
            }
        }
        stage('Test') {
            steps {
                sh './jenkins/scripts/test.sh'
            }
        }
    }
}