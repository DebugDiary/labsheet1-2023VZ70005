stage('Test') {
            steps {
                // Use python3 -m pip to ensure we use the correct pip
                // Added --break-system-packages just in case the lab environment is strict
                sh 'python3 -m pip install pytest --break-system-packages || python3 -m pip install pytest' 
                sh 'python3 -m pytest test_calculator.py' 
            }
        }
