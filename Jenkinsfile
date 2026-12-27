

pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Checking out source code'
            }
        }

        stage('Risk Configuration Check') {
            steps {
                sh '''
                    if grep -Fxq "RISK_TRIGGER=HIGH" backend/health_config.txt; then
                        echo "HIGH RISK DETECTED - Pipeline Failed!"
                        exit 1
                    elif grep -Fxq "RISK_TRIGGER=LOW" backend/health_config.txt; then
                        echo "LOW RISK - Pipeline Can Continue."
                    else
                        echo "INVALID RISK CONFIGURATION!"
                        exit 1
                    fi
                '''
            }
        }

        stage('Install Dependencies') {
            steps {
                sh 'npm ci'
            }
        }

        stage('Lint') {
            steps {
                sh 'npm run lint'
            }
        }

        stage('Build') {
            steps {
                sh 'npm run build'
            }
        }

        stage('Docker Build') {
            steps {
                sh 'docker build -t risk-aware-dashboard:${BUILD_NUMBER} .'
            }
        }

        stage('Trivy Vulnerability Scan') {
            steps {
                sh '''
                    trivy --config "" \
                    --cache-dir /var/lib/jenkins/.cache/trivy \
                    image \
                    --skip-java-db-update \
                    --ignorefile /dev/null \
                    --scanners vuln \
                    --severity CRITICAL,HIGH,MEDIUM,LOW \
                    risk-aware-dashboard:${BUILD_NUMBER}
                '''
            }
        }

        stage('Docker Deploy') {
            steps {
                sh '''
                    docker rm -f risk-aware-dashboard || true

                    docker run -d \
                    --name risk-aware-dashboard \
                    --restart unless-stopped \
                    -p 3000:3000 \
                    risk-aware-dashboard:${BUILD_NUMBER}
                '''
            }
        }
    }

    post {
        success {
            echo 'Docker application deployed successfully!'
        }
        failure {
            echo 'Pipeline failed. Check Jenkins console output.'
        }
    }
}
