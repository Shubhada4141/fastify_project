
pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                echo 'Downloading project from GitHub'
                checkout scm
            }
        }

        stage('Install Dependencies') {
            steps {
                echo 'Installing Node.js dependencies'
                sh 'npm ci'
            }
        }

        stage('Build') {
            steps {
                echo 'Building Fastify TypeScript project'
                sh 'npm run build'
            }
        }

    }
}
