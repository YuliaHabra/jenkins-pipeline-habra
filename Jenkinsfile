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
                sh 'docker build -t myapp:latest .'
            }
        }
        stage('Test') {
            steps {
                echo 'Running tests...'
                // Інтеграційний тест: контейнер з образу має вивести очікуваний рядок
                sh 'docker run --rm myapp:latest | grep -x "Hello from Dockerfile"'
                sh 'echo "Tests passed!"'
            }
        }
        stage('Deploy') {
            steps {
                echo 'Deploy stage (локально)'
                sh 'docker images'
            }
        }
    }
}
