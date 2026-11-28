pipeline {
    agent any

    environment {
        BUCKET_NAME = 's3-static-host-app'
        AWS_REGION  = 'ap-south-1'
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'master', url: 'https://github.com/praneet999/static-website-example.git'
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
                withAWS(credentials: 'jenkins-s3-creds', region: "${AWS_REGION}") {
                    sh '''
                        aws s3 sync dist/ s3://${s3-static-host-app} --delete
                    '''
                }
            }
        }
    }
}
