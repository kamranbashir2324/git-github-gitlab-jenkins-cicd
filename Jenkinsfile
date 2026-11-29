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
    }

    post {
        success {
            echo 'CI Pipeline completed successfully!'
        }

        failure {
            echo 'CI Pipeline failed. Check the build logs.'
        }
    }
}
