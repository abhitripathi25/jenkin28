pipeline {
    agent any

    stages {
        stage('build') {
            steps {
                echo 'Hello build World'
                sh 'hostname'
            }
        }
        stage('test') {
            steps {
                echo 'Hello test World'
                sh 'pwd'
            }
        }
        stage('deploy') {
            steps {
                echo 'Hello deploy World'
                sh 'date'
            }
        }
    }
}

