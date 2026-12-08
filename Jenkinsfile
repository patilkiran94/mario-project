pipeline {
  agent any
  environment {
    ARGOCD_PASS = credentials('argocd-creds')
    ARGOCD_SERVER = "10.51.5.134:<ARGOCD_PORT>"
  }
  stages {
    stage('Checkout') {
      steps { checkout scm }
    }
    stage('Validate manifests') {
      steps {
        sh 'kubectl apply --dry-run=client -f k8s/'
      }
    }
    stage('Trigger ArgoCD sync') {
      steps {
        sh '''
          argocd login $ARGOCD_SERVER --username admin --password "$ARGOCD_PASS" --insecure
          argocd app sync mario
          argocd app wait mario --health --timeout 120
        '''
      }
    }
    stage('Smoke test') {
      steps {
        sh 'curl -sf -H "Host: devopsbaby.linkpc.net" http://10.51.6.132/ -o /dev/null'
      }
    }
  }
  post {
    success { echo "Mario manifests validated and synced via ArgoCD" }
    failure { echo "Pipeline failed — check the stage logs above" }
  }
}
