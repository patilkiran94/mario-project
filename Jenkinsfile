pipeline {
  agent any
  stages {
    stage('Checkout') {
      steps { checkout scm }
    }
    stage('Apply manifests') {
      steps {
        sh 'kubectl apply -f k8s/'
      }
    }
    stage('Rollout check') {
      steps {
        sh 'kubectl rollout status deploy/mario -n mario --timeout=120s'
      }
    }
    stage('Smoke test') {
      steps {
        sh 'curl -sf -H "Host: devopsbaby.linkpc.net" http://10.51.6.132/ -o /dev/null'
      }
    }
  }
  post {
    success { echo "Mario manifests applied and healthy" }
    failure { echo "Pipeline failed — check the stage logs above" }
  }
}
