
pipeline {
    agent any

    environment {
        CI = 'true'
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Checking out project from GitHub'
                checkout scm
            }
        }

        stage('Install Dependencies') {
            steps {
                echo 'Installing Node dependencies'
                sh 'npm ci'
            }
        }

        stage('Install Playwright Browsers') {
            steps {
                echo 'Installing Playwright browsers'
                sh 'npx playwright install'
            }
        }

        stage('Execute Tests') {
            steps {
                echo 'Running Playwright tests'
                sh 'npx playwright test'
            }
        }
    }

    post {
        always {
            echo 'Publishing test reports'

            archiveArtifacts artifacts:
                'playwright-report/**, test-results/**',
                allowEmptyArchive: true
        }

        success {
            echo 'Playwright tests passed!'
        }

        failure {
            echo 'Playwright tests failed!'
        }
    }
}
