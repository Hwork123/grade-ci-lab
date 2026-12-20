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
        stage('Install') {
            steps { bat 'npm.cmd ci' }
        }
        stage('Build') {
            steps { bat 'npm.cmd run build' }
        }
        stage('API tests') {
            steps { bat 'npm.cmd test' }
            post {
                always { junit 'reports/newman.xml' }
            }
        }
        stage('Archive') {
            steps { archiveArtifacts artifacts: 'dist/**', fingerprint: true }
        }
        stage('对比SHA') {
            steps {
                bat '''
git rev-parse HEAD
if exist revision.txt (type revision.txt) else (echo revision.txt 尚未生成)
                '''
            }
        }
        stage('Deploy to staging') {
            when {
                success()
            }
            steps { bat 'npm.cmd run deploy' }
        }
    }
}
