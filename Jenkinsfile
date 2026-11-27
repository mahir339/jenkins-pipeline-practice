
pipeline {
    agent any

    environment {
        APP_NAME = 'jenkins-pipeline-practice'
        ENVIRONMENT = 'development'
    }

    stages {

        stage('Welcome') {
            steps {
                echo 'Welcome to Jenkins!'
            }
        }

        stage('Environment Information') {
            steps {
                echo "Application: ${env.APP_NAME}"
                echo "Environment: ${env.ENVIRONMENT}"
                echo "Build Number: ${env.BUILD_NUMBER}"
                echo "Job Name: ${env.JOB_NAME}"
                echo "Workspace: ${env.WORKSPACE}"
            }
        }

        stage('Build') {
            steps {
                echo 'Building application...'
                sh 'echo "Building $APP_NAME"'
            }
        }

        stage('Test') {
            steps {
                echo 'Running tests...'
                sh 'echo "Testing $APP_NAME"'
            }
        }

        stage('Deploy') {
            steps {
                echo "Deploying to ${env.ENVIRONMENT}"
                sh 'echo "Deployment Successful"'
            }
        }
    }
}
