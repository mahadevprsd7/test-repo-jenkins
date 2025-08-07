pipeline {
    agent any

    stages {
        stage('Build from git') {
            steps {
                bat '''
                git init
                git add .
                git commit -m "First Commit"
                git push origin master
                echo Done
                '''
            }
        }
    }
}