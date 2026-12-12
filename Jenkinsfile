pipeline {
  agent any
  parameters {
    choice(name: 'DEPLOY_TYPE', choices: ['private', 'public'], description: 'Where to deploy')
  }
  stages {
    stage('Checkout') {
      steps { checkout scm }
    }
    stage('Build image') {
      steps { sh 'docker build -t sample-app:${BUILD_NUMBER} .' }
    }
    stage('Deploy') {
      steps {
        script {
          if (params.DEPLOY_TYPE == 'private') {
            sh '''
              docker rm -f sample-app || true
              docker run -d --name sample-app -p 9090:8081 sample-app:${BUILD_NUMBER}
            '''
          } else {
            echo 'Public deployment will be added in a later phase'
          }
        }
      }
    }
  }
}