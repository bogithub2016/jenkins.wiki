Welcome to the jenkins wiki!



pipeline {
  agent any
  
  environment {
    AWS_ACCESS_KEY_ID     = credentials('terraform-tvg-ak')
    AWS_SECRET_ACCESS_KEY = credentials('terraform-tvg-sk')
}
  
    stages {
 
  stage ('aws-env') {
            steps {
              withCredentials([string(credentialsId: 'terraform-tvg-ak', variable: 'AWS_ACCESS_KEY_ID'), string(credentialsId: 'terraform-tvg-sk', variable: 

'AWS_SECRET_ACCESS_KEY')]) {
              sh('apt install awscli -y')