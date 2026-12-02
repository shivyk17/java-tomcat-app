pipeline {
    agent any

    environment {
        AWS_REGION = 'ap-southeast-2'
        ECR_REPOSITORY = 'java-tomcat-app'
        AWS_ACCOUNT_ID = '697961193667'
        IMAGE_TAG = 'v2'
        ECR_REGISTRY = "${AWS_ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com"
    }

    stages {

        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/shivyk17/java-tomcat-app.git'
            }
        }

        stage('Build') {
            steps {
                sh 'mvn clean package'
            }
        }

        stage('Docker Build') {
            steps {
                sh 'docker build -t java-tomcat-app:${IMAGE_TAG} .'
            }
        }

        stage('ECR Login') {
            steps {
                sh '''
                aws ecr get-login-password --region $AWS_REGION |
                docker login --username AWS --password-stdin $ECR_REGISTRY
                '''
            }
        }

        stage('Push to ECR') {
            steps {
                sh '''
                docker tag java-tomcat-app:${IMAGE_TAG} \
                $ECR_REGISTRY/$ECR_REPOSITORY:${IMAGE_TAG}

                docker push $ECR_REGISTRY/$ECR_REPOSITORY:${IMAGE_TAG}
                '''
            }
        }
    }
}
