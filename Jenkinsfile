pipeline {
    agent any

    stages {

        stage('Build Docker Image') {
            steps {
                bat 'docker build -t proj2 .'
            }
        }

        stage('Run Container') {
            steps {
                bat 'docker run -d --name proj2-container -p 2001:80 proj2'
            }
        }

    }
}