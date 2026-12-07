pipeline {
    agent { label 'docker-agent' }
    
    environment {
        DOCKER_HUB_USER = 'xsskgdf'
        STACK_NAME = 'app'
    }
    
    stages {
        stage('Checkout') {
            steps {
                echo 'Код успешно скачан из Git'
            }
        }
        
        stage('Build') {
            steps {
                sh 'echo "Сборка образов"'
                sh 'docker build -f php.Dockerfile -t $DOCKER_HUB_USER/crudback:${BUILD_NUMBER} .'
                sh 'docker build -f mysql.Dockerfile -t $DOCKER_HUB_USER/cruddb:${BUILD_NUMBER} .'
            }
        }
        
        stage('Push to Docker Hub') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'docker-hub-credentials', passwordVariable: 'DOCKER_PASS', usernameVariable: 'DOCKER_USER')]) {
                    sh 'echo $DOCKER_PASS | docker login -u $DOCKER_USER --password-stdin'
                }
                sh 'docker push $DOCKER_HUB_USER/crudback:${BUILD_NUMBER}'
                sh 'docker push $DOCKER_HUB_USER/cruddb:${BUILD_NUMBER}'
            }
        }
        
        stage('Deploy to Swarm') {
            steps {
                sh 'docker stack deploy -c docker-compose.yaml $STACK_NAME'
            }
        }
    }
}
