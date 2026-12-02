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

        stage('Kubernetes Authentication') {
            steps {
                withCredentials([
                    string(credentialsId: 'k8s-jenkins-token', variable: 'K8S_TOKEN'),
                    string(credentialsId: 'k8s-ca-cert', variable: 'K8S_CA_CERT')
                ]) {
                    sh '''
                        set +x
                        printf '%s' "$K8S_CA_CERT" | base64 -d > "$WORKSPACE/k8s-ca.crt"

                        kubectl \
                          --server=https://172.31.8.176:6443 \
                          --certificate-authority="$WORKSPACE/k8s-ca.crt" \
                          --token="$K8S_TOKEN" \
                          get deployments -n java-app
                    '''
                }
            }
        }

        stage('Deploy to Kubernetes') {
    steps {
        withCredentials([
            string(credentialsId: 'k8s-jenkins-token', variable: 'K8S_TOKEN'),
            string(credentialsId: 'k8s-ca-cert', variable: 'K8S_CA_CERT')
        ]) {
            script {
                try {
                    sh '''
                        set +x
                        printf '%s' "$K8S_CA_CERT" | base64 -d > "$WORKSPACE/k8s-ca.crt"

                        kubectl \
                          --server=https://172.31.8.176:6443 \
                          --certificate-authority="$WORKSPACE/k8s-ca.crt" \
                          --token="$K8S_TOKEN" \
                          set image deployment/java-tomcat-app \
                          java-tomcat=$ECR_REGISTRY/$ECR_REPOSITORY:$IMAGE_TAG \
                          -n java-app

                        kubectl \
                          --server=https://172.31.8.176:6443 \
                          --certificate-authority="$WORKSPACE/k8s-ca.crt" \
                          --token="$K8S_TOKEN" \
                          rollout status deployment/java-tomcat-app \
                          -n java-app --timeout=180s
                    '''
                } catch (err) {
                    echo 'Deployment failed! Starting automatic rollback.'

                    sh '''
                        set +x

                        kubectl \
                          --server=https://172.31.8.176:6443 \
                          --certificate-authority="$WORKSPACE/k8s-ca.crt" \
                          --token="$K8S_TOKEN" \
                          rollout undo deployment/java-tomcat-app \
                          -n java-app

                        kubectl \
                          --server=https://172.31.8.176:6443 \
                          --certificate-authority="$WORKSPACE/k8s-ca.crt" \
                          --token="$K8S_TOKEN" \
                          rollout status deployment/java-tomcat-app \
                          -n java-app --timeout=180s
                    '''

                    throw err
                }
            }
        }
    }
}
    }
}
