
pipeline {
    agent any

    stages {

        stage('Git Checkout') {
            steps {
                echo 'Checking out source code...'
                git branch: 'main',
                    url: 'https://github.com/Badami22/exp8'
            }
        }

        stage('Check Python Installation') {
            steps {
                echo 'Checking Python version...'
                bat '''
                "C:\\Users\\VVCE\\AppData\\Local\\Programs\\Python\\Python314\\python.exe" --version
                '''
            }
        }

        stage('Install Dependencies') {
            steps {
                echo 'Installing Python dependencies...'
                bat '''
                "C:\\Users\\VVCE\\AppData\\Local\\Programs\\Python\\Python314\\python.exe" -m pip install --upgrade pip
                '''
            }
        }

        stage('Run Python Program') {
            steps {
                echo 'Executing Python program...'
                bat '''
                "C:\\Users\\VVCE\\AppData\\Local\\Programs\\Python\\Python314\\python.exe" exp8.py
                '''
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
