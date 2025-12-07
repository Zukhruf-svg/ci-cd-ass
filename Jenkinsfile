pipeline {
    agent any

    stages {
        
        stage('Clone Repo') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/YOUR_USERNAME/devops-ci-cd-assignment.git'
            }
        }
        
        stage('Install Dependencies') {
            steps {
                sh 'npm install'
            }
        }

        stage('Run Tests') {
            steps {
                sh 'npm test'
            }
        }

        stage('Build Docker Image') {
            steps {
                script {
                    dockerImage = docker.build("yourdockerhub/ci-cd-app:${BUILD_NUMBER}")
                }
            }
        }

        stage('Push to Docker Hub') {
            steps {
                script {
                    docker.withRegistry('https://index.docker.io/v1/', 'dockerhub_credentials') {
                        dockerImage.push()
                    }
                }
            }
        }
    }
}
