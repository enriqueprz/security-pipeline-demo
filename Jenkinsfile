pipeline {
    agent any

    stages {
        stage('Instalar dependencias') {
            steps {
                sh '''
                python3 -m venv venv
                source venv/bin/activate
                pip install -r requirements.txt || true
                pip install safety trufflehog
                '''
            }
        }

        stage('Security Scan - Safety') {
            steps {
                sh '''
                source venv/bin/activate
                safety check --file=requirements.txt --json > safety-report.json || true
                '''
            }
            post {
                always {
                    archiveArtifacts artifacts: 'safety-report.json', fingerprint: true
                }
            }
        }

        stage('Secret Scan - TruffleHog') {
            steps {
                sh '''
                source venv/bin/activate
                mkdir -p reports
                trufflehog filesystem . --json > reports/trufflehog_report.json || true
                '''
            }
            post {
                always {
                    archiveArtifacts artifacts: 'reports/trufflehog_report.json', fingerprint: true
                }
            }
        }
    }
}
