
pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Source code retrieved from GitHub!'
            }
        }

        stage('Build') {
            steps {
                echo 'Building my first CI/CD website...'
                sh 'ls -l'
                sh 'cat index.html'
            }
        }

        stage('Test') {
            steps {
                echo 'Checking website files...'
                sh 'test -f index.html'
                echo 'Website file exists. Test passed!'
            }
        }

        stage('Docker Build') {
            steps {
                echo 'Building Docker image...'

                sh '''
                    docker build -t cicd-website:v1 .
                '''

                echo 'Docker image built successfully!'
            }
        }
        
        stage('ECR Push') {
            steps {
                echo 'Pushing Docker image to AWS ECR...'

                withCredentials([usernamePassword(
                    credentialsId: 'aws-ecr-credentials',
                    usernameVariable: 'AWS_ACCESS_KEY_ID',
                    passwordVariable: 'AWS_SECRET_ACCESS_KEY'
                )]) {
                    sh '''
                        set +x
                        set -eu

                        export AWS_DEFAULT_REGION=ap-southeast-2

                        ECR_REGISTRY=996009836361.dkr.ecr.ap-southeast-2.amazonaws.com
                        ECR_REPOSITORY=my-nginx-website
                        ECR_IMAGE="$ECR_REGISTRY/$ECR_REPOSITORY"

                        echo "Logging in to AWS ECR..."

                        aws ecr get-login-password --region "$AWS_DEFAULT_REGION" | \
                            docker login --username AWS --password-stdin "$ECR_REGISTRY"

                        echo "Tagging Docker image..."

                        docker tag cicd-website:v1 "$ECR_IMAGE:$BUILD_NUMBER"

                        echo "Pushing image to ECR..."

                        docker push "$ECR_IMAGE:$BUILD_NUMBER"

                        docker logout "$ECR_REGISTRY"
                    '''
                }

                echo 'Image successfully pushed to AWS ECR!'
            }
        }

        stage('Docker Push') {
            steps {
                echo 'Pushing Docker image to Docker Hub...'

                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-credentials',
                    usernameVariable: 'DOCKERHUB_USERNAME',
                    passwordVariable: 'DOCKERHUB_TOKEN'
                )]) {
                    sh '''
                        set +x
                        set -eu

                        echo "$DOCKERHUB_TOKEN" | docker login \
                            --username "$DOCKERHUB_USERNAME" \
                            --password-stdin

                        docker tag cicd-website:v1 \
                            "$DOCKERHUB_USERNAME/cicd-website:v1"

                        docker push \
                            "$DOCKERHUB_USERNAME/cicd-website:v1"
                        
                        docker logout
                    
                    '''
                }

                echo 'Docker image pushed successfully!'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying website using Ansible...'

                sh '''
                    ansible-playbook \
                    -i inventory.ini \
                    deploy.yml
                '''
            }
        }
        
        stage('Docker Deploy') {
            steps {
                echo 'Deploying Docker container to server2...'

                sh '''
                    ansible-playbook \
                    -i inventory.ini \
                    deploy-docker.yml
                '''

                echo 'Docker deployment completed!'
            }
        }
 
        
stage('Deploy to AWS EC2') {
    steps {
        echo 'Starting automated Blue-Green deployment...'

        sh '''
            set -eu

            ECR_REGISTRY=996009836361.dkr.ecr.ap-southeast-2.amazonaws.com
            ECR_REPOSITORY=my-nginx-website

            ssh \
            -i /var/lib/jenkins/.ssh/aws_ec2_deploy \
            -o BatchMode=yes \
            -o StrictHostKeyChecking=yes \
            ec2-user@3.107.202.218 \
            "ECR_REGISTRY=$ECR_REGISTRY ECR_REPOSITORY=$ECR_REPOSITORY BUILD_NUMBER=$BUILD_NUMBER bash -s" <<'REMOTE'

            set -euo pipefail

            CONFIG=/etc/nginx/conf.d/blue-green.conf

            # Detect the environment currently receiving traffic.
                        ACTIVE_PORT=$(sudo grep 'proxy_pass' "$CONFIG" |
                grep -o ':[0-9][0-9]*;' |
                head -n 1 |
                tr -d ':;')

            if [ "$ACTIVE_PORT" = "8083" ]; then
                TARGET_PORT=8082
                TARGET_NAME=jenkins-ecr-deploy
                TARGET_ENV=Blue
            elif [ "$ACTIVE_PORT" = "8082" ]; then
                TARGET_PORT=8083
                TARGET_NAME=website-green
                TARGET_ENV=Green
            else
                echo "ERROR: Could not identify active environment."
                exit 1
            fi

            IMAGE="$ECR_REGISTRY/$ECR_REPOSITORY:$BUILD_NUMBER"

            echo "Currently active port: $ACTIVE_PORT"
            echo "Deploying to $TARGET_ENV on port $TARGET_PORT"
            echo "Image: $IMAGE"

            # Authenticate with ECR.
            aws ecr get-login-password \
                --region ap-southeast-2 |
            sudo docker login \
                --username AWS \
                --password-stdin "$ECR_REGISTRY"

            # Pull the new image.
            sudo docker pull "$IMAGE"

            # Replace only the inactive environment.
            sudo docker rm -f "$TARGET_NAME" || true

            sudo docker run -d \
                --name "$TARGET_NAME" \
                --restart unless-stopped \
                -p "$TARGET_PORT:80" \
                "$IMAGE"

            # Health check before switching traffic.
            echo "Checking $TARGET_ENV health..."

            HEALTHY=false

            for attempt in $(seq 1 10); do
                if curl -fsS "http://localhost:$TARGET_PORT/" \
                    -o /dev/null; then
                    HEALTHY=true
                    break
                fi

                echo "Waiting for application... attempt $attempt"
                sleep 3
            done

            if [ "$HEALTHY" != "true" ]; then
                echo "ERROR: $TARGET_ENV health check failed."
                exit 1
            fi

            echo "$TARGET_ENV health check passed!"

            
# Back up proxy configuration before switching.
sudo cp "$CONFIG" "$CONFIG.previous"

# Point Nginx to the new environment.
sudo sed -i \
    "s#proxy_pass http://127.0.0.1:[0-9]*;#proxy_pass http://127.0.0.1:$TARGET_PORT;#" \
    "$CONFIG"

# Validate the new configuration.
if ! sudo nginx -t; then
    echo "ERROR: Nginx configuration invalid. Restoring previous configuration."
    sudo cp "$CONFIG.previous" "$CONFIG"
    exit 1
fi

# Reload Nginx. Restore the old configuration if reload fails.
if ! sudo systemctl reload nginx; then
    echo "ERROR: Nginx reload failed. Restoring previous configuration."
    sudo cp "$CONFIG.previous" "$CONFIG"
    sudo nginx -t && sudo systemctl reload nginx
    exit 1
fi

# Verify the website through the actual traffic entry point.
if ! curl -fsS http://localhost:80/ -o /dev/null; then
    echo "ERROR: Website verification failed. Rolling back."
    sudo cp "$CONFIG.previous" "$CONFIG"
    sudo nginx -t && sudo systemctl reload nginx
    exit 1
fi

echo "Traffic successfully switched to $TARGET_ENV!"

REMOTE
        '''

        echo 'Blue-Green deployment completed!'
    }
}

        stage('Verify Deployment') {
            steps {
                echo 'Verifying both website deployments...'

                sh '''
                    set -eu

                    echo "Checking server1..."
                    response1=$(curl -fsS http://site4.lab.test)
                    echo "$response1" | grep -q '<h1>'
                    echo "server1 website verification passed!"

                    echo "Checking server2 Docker container..."
                    response2=$(curl -fsS http://192.168.58.11:8081)
                    echo "$response2" | grep -q '<h1>'
                    echo "server2 Docker website verification passed!"
                '''
            }
        }
        
stage('Verify AWS EC2') {
    steps {
        echo 'Verifying active Blue-Green deployment through Nginx...'

        sh '''
            set -eu

            ssh \
            -i /var/lib/jenkins/.ssh/aws_ec2_deploy \
            -o BatchMode=yes \
            -o StrictHostKeyChecking=yes \
            ec2-user@3.107.202.218 \
            "curl -fsS -o /dev/null \
            -w 'Active website HTTP: %{http_code}\\n' \
            http://localhost:80"
        '''
    }
}

    }

    post {
        success {
            echo 'SUCCESS: CI/CD Pipeline completed successfully!'
        }

        failure {
            echo 'FAILURE: CI/CD Pipeline failed. Check the Console Output!'
        }

        always {
            echo 'Pipeline execution finished.'
        }
    }
}
