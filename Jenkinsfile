pipeline {
  agent { label 'docker-agent-1' }

  stages {
    stage('Checkout') {
      steps { checkout scm }
    }

    stage('Build') {
      steps {
        sh '''
          mkdir -p build
          cp src/app.txt build/
        '''
      }
    }

    stage('Package') {
      steps {
        sh 'tar -czf telecom-app.tar.gz build/'
      }
    }
  }

  post {
    success {
      archiveArtifacts artifacts: '*.tar.gz'
    }
  }
}

