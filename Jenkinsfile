pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout([$class: 'GitSCM', branches: [[name: 'main']], extensions: [], userRemoteConfigs: [[url: 'https://github.com/VijetaChoudhary/project204.git']]])
            }
        }
        stage('Build') {
            steps {
              sh'python3 --version'
              sh'python3 hello.py'
            }
        }
        stage('Test') {
            steps {
                echo 'TESTING'
            }
        }
    }
}
