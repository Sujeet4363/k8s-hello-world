pipeline {
    agent any

    environment {
        IMAGE_NAME = 'k8s-hello-world'
        KUBECONFIG = '/var/lib/jenkins/.kube/config'
    }

    stages {

        stage('Build Docker Image') {
            steps {
                sh '''
                    docker build -t ${IMAGE_NAME}:${BUILD_NUMBER} .
                '''
            }
        }

        stage('Load Image into Minikube') {
            steps {
                sh '''
                    docker save ${IMAGE_NAME}:${BUILD_NUMBER} | \
                    docker exec -i minikube sh -c \
                    'cat > /tmp/k8s-hello-world-image.tar && \
                    ctr -n k8s.io images import /tmp/k8s-hello-world-image.tar && \
                    rm -f /tmp/k8s-hello-world-image.tar'

                    docker exec minikube crictl images | grep ${IMAGE_NAME}
                '''
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                sh '''
                    kubectl apply -f kubernetes/

                    kubectl set image deployment/hello-world \
                    hello-web=${IMAGE_NAME}:${BUILD_NUMBER}

                    kubectl rollout status deployment/hello-world \
                    --timeout=120s
                '''
            }
        }

        stage('Verify Deployment') {
            steps {
                sh '''
                    kubectl get deployment hello-world
                    kubectl get pods
                    kubectl get service hello-world-service
                '''
            }
        }
    }
}
