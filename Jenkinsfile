pipeline {
    agent any

    stages {
        stage('Test') {
            steps {
                echo 'running unit test'
            }
        }

        stage('Build') {
            when {
                branch 'dev'
            }
            steps {
                echo 'building the final version'
            }
        }
    }
}
