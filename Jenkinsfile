pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                // Checkout code from your specific repository
                git branch: 'main', url: 'https://github.com/DebugDiary/labsheet1-2023VZ70005.git'
            }
        }

        stage('Test') {
            steps {
                // FIXED: Use python3 specifically to install and run pytest
                // The '||' allows it to try the second command if the first one fails due to flag issues
                sh 'python3 -m pip install pytest --break-system-packages || python3 -m pip install pytest'
                sh 'python3 -m pytest test_calculator.py' 
            }
        }

        stage('Package') {
            steps {
                // Package the python file
                sh 'python3 setup.py bdist_wheel'
            }
        }
    }
}
