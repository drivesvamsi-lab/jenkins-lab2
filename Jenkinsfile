pipeline {
    agent any
    triggers { githubPush() }
    stages {
        stage('Test') {
            steps { sh 'grep -q "<h1>" index.html' }
        }
        stage('Deploy') {
            steps { sh 'cp index.html photo.jpg /usr/share/nginx/html/lab/' }
        }
        stage('Verify') {
            steps { sh 'curl -fs http://localhost/lab/' }
        }
    }
}
