pipeline {
    agent any

    stages {

        stage('Welcome') {
            steps {
                echo 'Jenkinsfile loaded from GitHub!'
            }
        }

        stage('Build') {
            steps {
                echo 'Building application...'
                sh 'echo Build Successful'
            }
        }

        stage('Test') {
            steps {
                echo 'Testing application...'
                sh 'echo All Tests Passed'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying application...'
                sh 'echo Deployment Successful'
            }
        }
    }
}
