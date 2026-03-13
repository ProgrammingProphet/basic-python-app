pipeline {
    agent any

    environment {
        APP_NAME = "basic-python-app"
    }

    stages {
        stage('Checkout') {
            steps {
                echo 'Step 1: Checking out code from Version Control (Git)...'
                // checkout scm  // Uncomment in a real Git repo context
                echo 'Simulating checkout...'
            }
        }

        stage('Install & Test') {
            agent {
                docker {
                    // Running tests inside a Python container
                    image 'python:3.9-slim'
                    reuseNode true
                }
            }
            steps {
                echo 'Step 2: Installing dependencies and running unit tests...'
                sh 'pip install -r requirements.txt'
                sh 'pytest test_app.py'
            }
        }

        stage('Build Docker Image') {
            steps {
                echo 'Step 3: Building a Docker image to package our application...'
                // If using Jenkins on Windows, you might use 'bat' instead of 'sh'. For standard Linux agents, use 'sh'.
                sh "docker build -t ${APP_NAME}:latest ."
            }
        }

        stage('Deploy (Simulated)') {
            steps {
                echo 'Step 4: Deploying the application...'
                echo "In a real environment, you to stop the old container and start the new one."
                echo "Example: docker run -d -p 5000:5000 ${APP_NAME}:latest"
            }
        }
    }
    
    post {
        always {
            echo 'Cleaning up resources...'
        }
        success {
            echo 'Awesome! The pipeline completed successfully.'
        }
        failure {
            echo 'Oops! The pipeline failed. Please check the logs.'
        }
    }
}
