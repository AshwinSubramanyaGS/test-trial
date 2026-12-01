pipeline {

    agent any

    options {
        timestamps()
        skipDefaultCheckout(true)
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build') {
            steps {
                sh 'mvn -B -DskipTests compile'
            }
        }

        stage('Test') {
            steps {
                sh 'mvn -B test'
            }
        }

        stage('Package') {
            steps {
                sh 'mvn -B -DskipTests package'
            }
        }

        stage('Local Deployment Demo') {
            steps {

                sh 'mkdir -p deploy-demo'

                sh 'cp target/*.jar deploy-demo/'

                archiveArtifacts artifacts: 'deploy-demo/*.jar',
                                 fingerprint: true
            }
        }

    }

    post {

        always {
            junit allowEmptyResults: true,
                  testResults: 'target/surefire-reports/*.xml'
        }

        success {
            echo 'CI pipeline completed successfully'
        }

        failure {
            echo 'Pipeline failed. Check the console output.'
        }

    }

}