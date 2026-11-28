pipeline {
    agent any

    triggers {
        // Приблизно кожні 2 хвилини Jenkins перевіряє GitHub і запускає pipeline, якщо є нові коміти
        pollSCM('H/2 * * * *')
    }

    stages {
        stage('Build') {
            steps {
                echo 'Building Docker image...'
                sh 'docker build -t habraapp:latest .'
            }
        }
        stage('Test') {
            steps {
                echo 'Running tests...'
                // Інтеграційний тест: контейнер з образу має вивести очікуваний рядок
                sh 'docker run --rm habraapp:latest | grep -x "Hello from Dockerfile"'
                sh 'echo "Tests passed!"'
            }
        }
        stage('Deploy') {
            steps {
                echo 'Pushing Docker image to DockerHub...'
                // Логін і токен беруться з Jenkins Credentials, у коді їх немає
                withCredentials([usernamePassword(credentialsId: 'dockerhub-credentials', usernameVariable: 'DOCKER_USER', passwordVariable: 'DOCKER_PASS')]) {
                    sh 'echo "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin'
                    sh 'docker tag habraapp:latest "$DOCKER_USER/habraapp:latest"'
                    sh 'docker push "$DOCKER_USER/habraapp:latest"'
                }
            }
        }
    }

    post {
        always {
            // Виходимо з DockerHub, щоб дані входу не лишалися в контейнері
            sh 'docker logout'
        }
    }
}
