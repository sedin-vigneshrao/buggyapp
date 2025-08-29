// Jenkinsfile

pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                // Jenkins automatically handles cloning the repository when configured in the job
                echo 'Cloning repository...'
            }
        }

        stage('Run Tests') {
            steps {
                echo 'Running tests...'
                // Execute your Rails test suite
                sh 'bundle install'
                sh 'bundle exec rails db:create'
                sh 'bundle exec rails db:migrate'
                sh 'bundle exec rails test'
            }
        }

        stage('Build Docker Image') {
            steps {
                echo 'Building Docker image...'
                sh 'docker build -f Dockerfile.app -t buggyapp:latest .'
            }
        }
    }
}