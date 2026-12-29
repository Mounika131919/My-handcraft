pipeline {
  agent any
  tools { maven 'Maven' }
  stages {
    stage('Checkout') { steps { checkout scm } }
    stage('Build') { steps { sh 'mvn clean package' } }
    stage('Test') { steps { sh 'mvn test' } }
    stage('Archive WAR') { steps { archiveArtifacts artifacts: 'target/*.war', fingerprint: true } }
  }
}
