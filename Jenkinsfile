pipeline {
    agent any

    stages {
        stage('Clone Repo') {
            steps {
                git 'https://github.com/ChaitraBiradar2003/simplecicd.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'sudo docker build -t cicd .'
            }
        }

        stage('Run Docker Container') {
            steps {
                sh '''
                sudo docker rm -f webapp || true
                sudo docker run -d -p 80:80 --name webapp cicd
                '''
            }
        }
    }
}
