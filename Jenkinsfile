pipeline {
    agent any

    stages {

        stage('Build') {
            steps {
                sh 'mvn clean'
                sh 'mvn compile'
            }
        }

        stage('Package') {
            steps {
                sh 'mvn package'
            }
        }

    }
}