
pipeline {
    agent any

    stages {

        stage('Git Checkout') {
            steps {
                echo 'Checking out source code...'
                checkout scm
            }
        }

        stage('Check Python Installation') {
            steps {
                echo 'Checking Python version...'
                bat 'py --version'
            }
        }

        stage('Install Dependencies') {
            steps {
                echo 'Installing Python dependencies...'
                bat 'py -m pip install --upgrade pip'
            }
        }

        stage('Run Python Program') {
            steps {
                echo 'Executing Python program...'
                bat 'py exp8.py'
            }
        }
    }

    post {
        success {
            echo 'BUILD SUCCESSFUL!'
        }

        failure {
            echo 'BUILD FAILED! Check Console Output.'
        }

        always {
            echo 'Jenkins Pipeline Execution Completed.'
        }
    }
}
