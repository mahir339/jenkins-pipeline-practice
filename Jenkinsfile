pipeline {
    agent any

    stages {

        stage('Welcome') {
            steps {
                echo 'My Jenkins pipeline now detects GitHub changes!'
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
