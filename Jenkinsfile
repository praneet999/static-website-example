pipeline {
    agent {
        label 'agent1'
    }

    environment {
        BUCKET_NAME = 's3-static-host-app'
        AWS_REGION = 'ap-south-1'
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'master',
                    url: 'https://github.com/praneet999/static-website-example.git'
            }
        }

        stage('Build') {
            steps {
                sh '''
                    rm -rf dist
                    mkdir -p dist
                    cp -r index.html assets error images dist/
                '''
            }
        }

        stage('Deploy') {
            steps {
                sh '''
                    set -e

                    aws --version
                    aws sts get-caller-identity

                    aws s3 sync dist/ s3://${BUCKET_NAME} \
                        --delete \
                        --region ${AWS_REGION}
                '''
            }
        }
    }
}
