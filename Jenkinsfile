pipeline {
  agent any
  stages {
    stage('git pull') {
      steps {
        // https://github.com/misterlee10042/GitOps will replace by sed command before RUN
        git url: 'https://github.com/misterlee10042/GitOps', branch: 'main'
      }
    }
    stage('k8s deploy'){
      steps {
        kubernetesDeploy(kubeconfigId: 'kubeconfig',
                         configs: '*.yaml')
      }
    }    
  }
}