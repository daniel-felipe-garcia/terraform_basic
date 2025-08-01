node ('terraform') {    
    stage('checkout') {
        checkout scmGit(branches: [[name: '*/main']], extensions: [], userRemoteConfigs: [[url: 'https://github.com/daniel-felipe-garcia/terraform_basic']])
    }
    stage('terraform init') {
        sh 'terraform init'
    }
    stage('terraform plan') {
        sh 'terraform plan'
    }
}