pipeline {
    agent any

    stages {
        stage('Test') {
            steps {
                sh 'run_unit_test_command'
            }
        }

        stage('Build') {
            steps {
                echo 'Building final version'
            }
        }
    }
}
