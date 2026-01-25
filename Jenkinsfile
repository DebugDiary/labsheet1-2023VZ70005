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
                // Install pytest and run the tests from Step A [cite: 44]
                sh 'pip install pytest'
                sh 'pytest test_calculator.py' 
            }
        }

        stage('Package') {
            steps {
                // Package the python file into a wheel file under dist folder 
                sh 'python3 setup.py bdist_wheel'
            }
        }
    }
}
