pipeline {
    agent any

    stages {
        stage('Build from git') {
            steps {
                bat '''
                git init
                git add .
                git config --global user.email "mahadevprsd7@gmail.com"
                git config --global user.name "mahadevprsd7"
                git commit -m "First Commit"
                git push -u origin main
                echo Done
                '''
            }
        }
    }
}