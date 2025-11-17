pipeline {
  agent any
  environment {
    MY_VERSION = "1.0.0"
  }
  parameters {
    booleanParam(name: 'executeTests', defaultValue: true, description: 'Run tests?')
  }
  stages {
    stage('Build') {
      steps {
        echo "Building version ${env.MY_VERSION}"
        sh 'echo build step'
      }
    }
    stage('Test') {
      when {
        expression { return params.executeTests }
      }
      steps {
        echo 'Testing...'
        sh 'echo test step'
      }
    }
    stage('Deploy') {
      steps {
        echo 'Deploying...'
        sh 'echo deploy step'
      }
    }
  }
  post {
    success { echo 'Pipeline succeeded' }
    failure { echo 'Pipeline failed' }
  }
}

stage('Extra') {
  steps {
    echo 'Extra stage in feature branch'
  }
}
