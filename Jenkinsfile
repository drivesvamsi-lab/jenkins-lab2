pipeline {
    agent any
    triggers { githubPush() }
    stages {
        stage('Test') {
            steps { sh 'grep -q "<h1>" index.html' }
        }
        stage('Deploy') {
            steps { sh 'cp index.html Screenshot 2026-12-26 104426.png /usr/share/nginx/html/lab/' }
        }
        stage('Verify') {
            steps { sh 'curl -fs http://localhost/lab/' }
        }
    }
}
