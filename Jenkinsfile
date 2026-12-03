pipeline {
    agent any

    environment {
        IMAGE_NAME = 'k8s-hello-world'
        KUBECONFIG = '/var/lib/jenkins/.kube/config'
        NODE_IMAGE_TAR = '/tmp/k8s-hello-world-image.tar'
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
                    docker save -o image.tar ${IMAGE_NAME}:${BUILD_NUMBER}

                    docker cp image.tar minikube:${NODE_IMAGE_TAR}

                    docker exec minikube ctr -n k8s.io images import ${NODE_IMAGE_TAR}

                    docker exec minikube rm -f ${NODE_IMAGE_TAR}

                    rm -f image.tar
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
