
pipeline {
    agent any

    environment {
        CI = 'true'
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Checking out code from GitHub'
                checkout scm
            }
        }

        stage('Install Dependencies') {
            steps {
                echo 'Installing Node dependencies'
                bat 'npm ci'
            }
        }

        stage('Install Playwright Browsers') {
            steps {
                echo 'Installing Playwright browsers'
                bat 'npx playwright install'
            }
        }

        stage('Execute Tests') {
            steps {
                echo 'Executing Playwright test cases'
                bat 'npx playwright test'
            }
        }
    }

    post {
        always {
            echo 'Archiving Playwright reports'

            archiveArtifacts artifacts:
                'playwright-report/**, test-results/**',
                allowEmptyArchive: true
        }

        success {
            echo 'Playwright execution completed successfully'
        }

        failure {
            echo 'Playwright execution failed. Check console output.'
        }
    }
}
