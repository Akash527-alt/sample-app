pipeline {
  agent any
  parameters {
    choice(name: 'DEPLOY_TYPE', choices: ['private', 'public'], description: 'Where to deploy')
    choice(name: 'CLOUD', choices: ['none', 'aws', 'azure', 'gcp', 'oracle'], description: 'Public cloud provider')
    choice(name: 'COMPUTE', choices: ['ec2', 'lambda'], description: 'AWS compute type')
    choice(name: 'HYPERVISOR', choices: ['docker', 'virtualbox', 'kvm', 'vmware'], description: 'Private hypervisor')
    string(name: 'HOST_PORT', defaultValue: '9090', description: 'Port on the host')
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
            echo "Private deployment using hypervisor: ${params.HYPERVISOR}"
            sh """
              docker rm -f sample-app || true
              docker run -d --name sample-app -p ${params.HOST_PORT}:8081 sample-app:${BUILD_NUMBER}
            """
          } else {
            echo "Public deployment on ${params.CLOUD} (${params.COMPUTE})"
            echo 'Terraform step goes here (added in the AWS phase)'
          }
        }
      }
    }
  }
}