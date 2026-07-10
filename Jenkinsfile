pipeline {
agent any
tools { maven 'Maven-3.9' jdk 'JDK-17' }
environment { BASE_URL = 'https://staging.example.com' }
stages {
stage('Checkout') { steps { checkout scm } }
stage('Build & Unit Tests') {
steps { sh 'mvn clean test -Dgroups=unit -q' }
post { always { junit 'target/surefire-reports/*.xml' } }
}
stage('E2E Tests') {
when { anyOf { branch 'main'; branch 'develop' } }
steps { withCredentials([...]) {
sh 'mvn test -Dgroups=e2e -Dbase.url=${BASE_URL}'
} }
}
}
post { failure { emailext(...) } always { cleanWs() } }
}