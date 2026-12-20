pipeline {
    agent any

    options {
        disableConcurrentBuilds()
        timeout(time: 15, unit: 'MINUTES')
    }
    triggers {
        pollSCM('H/2 * * * *')
    }
    stages {
        stage('Checkout 拉取代码') {
            steps { 
                checkout scm
            }
        }
        stage('Install') {
            steps { bat 'npm.cmd ci' }
        }
        stage('Build') {
            steps { bat 'npm.cmd run build' }
        }
        stage('API tests') {
            steps { 
                bat 'npm.cmd test' 
            }
        }
        stage('记录SHA') {
            steps {
                bat 'git rev-parse HEAD > revision.txt'
            }
        }
        stage('Archive') {
            steps { 
                archiveArtifacts artifacts: 'dist/**, revision.txt', fingerprint: true 
            }
        }
        stage('Deploy to staging') {
            steps { bat 'npm.cmd run deploy' }
        }
    }
    post {
        always {
            junit 'reports/newman.xml'
        }
    }
}
