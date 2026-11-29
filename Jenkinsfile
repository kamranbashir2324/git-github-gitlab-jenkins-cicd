pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Validate Website') {
            steps {
                sh '''
                    echo "Checking website files..."
                    test -s app/index.html
                    grep -q "<title>" app/index.html
                    echo "Website validation successful!"
                '''
            }
        }

        stage('Build') {
            steps {
                echo 'DevFlow website build completed.'
            }
        }

        stage('Deploy') {
            steps {
                sh '''
                    echo "Deploying website to Nginx..."
                    sudo -n /usr/local/sbin/deploy-devflow
                '''
            }
        }
    }

    post {
        success {
            echo 'CI/CD Pipeline completed successfully!'
        }

        failure {
            echo 'CI/CD Pipeline failed. Check the build logs.'
        }
    }
}
