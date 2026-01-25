pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/DebugDiary/labsheet1-2023VZ70005.git'
            }
        }

        stage('Test') {
            steps {
                // 1. Create a virtual environment named 'venv'
                // This forces Python to create a fresh workspace with its own pip
                sh 'python3 -m venv venv'
                
                // 2. Install pytest inside that virtual environment
                // We access the new pip directly via ./venv/bin/pip
                sh './venv/bin/pip install pytest'
                
                // 3. Run the tests using the virtual environment's pytest
                sh './venv/bin/pytest test_calculator.py'
            }
        }

        stage('Package') {
            steps {
                sh 'python3 setup.py bdist_wheel'
            }
        }
    }
}
