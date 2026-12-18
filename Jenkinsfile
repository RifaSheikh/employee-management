
pipeline {

    agent any

    triggers {
        pollSCM('H/2 * * * *')
    }

    stages {

        stage('Checkout Code') {
            steps {
                echo 'Pulling code from GitHub'
                checkout scm
            }
        }

        stage('Validate Files') {
            steps {
                sh '''
                    echo "Checking application files"

                    ls -la

                    test -f employee.html
                '''
            }
        }

        stage('Deploy to Apache') {
            steps {
                sh '''
                    echo "Deploying application"

                    install -m 0644 employee.html \
                    /var/www/html/index.html
                '''
            }
        }

        stage('Verify Deployment') {
            steps {
                sh '''
                    echo "Checking deployed application"

                    test -s /var/www/html/index.html

                    curl -f http://localhost/
                '''
            }
        }
    }

    post {
        success {
            echo 'Employee application deployed successfully!'
        }

        failure {
            echo 'Deployment failed. Check Jenkins console output.'
        }
    }
}
