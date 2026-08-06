pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Verify Project Files') {
            steps {
                bat 'dir'
            }
        }

        stage('Success') {
            steps {
                echo 'Project downloaded successfully from GitHub.'
            }
        }
    }
}
