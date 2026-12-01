pipeline {
    agent any

    options {
        timestamps()
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build') {
            steps {
                sh 'docker compose -p noc-inventory build'
            }
        }

        stage('Deploy') {
            steps {
                sh 'docker compose -p noc-inventory up -d'
            }
        }

        stage('Verify') {
            steps {
                sh 'docker compose -p noc-inventory ps'
                sh 'for i in $(seq 1 15); do curl -fsS http://localhost:5000/ > /dev/null && exit 0; sleep 2; done; exit 1'
            }
        }
    }

    post {
        success { echo 'Deployed successfully.' }
        failure { echo 'Pipeline failed. Check the stage logs above.' }
    }
}