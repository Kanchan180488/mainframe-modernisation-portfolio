pipeline {
    agent any
    stages {
        stage('Check Zowe') {
            steps {
                bat 'zowe --version'
            }
        }
    }
}
