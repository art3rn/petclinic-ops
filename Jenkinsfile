pipeline {
    agent any

    tools {
        maven 'Maven'
        jdk 'Java'
    }

    environment {
        JAVA_HOME = tool 'Java'
        POSTGRES_URL = 'jdbc:postgresql://127.0.0.1:15432/petclinic'
        SPRING_DOCKER_COMPOSE_FILE = 'docker-compose-ci.yml'
    }

    stages {
        stage('Initialize') {
            steps {
                sh 'echo Pipeline started'
            }
        }

        stage('Checkout') {
            steps {
                git url: 'https://github.com/spring-projects/spring-petclinic.git',
                    branch: 'main'
            }
        }

        stage('Build') {
            steps {
                sh 'chmod +x mvnw'

                // Osobny port testowej bazy PostgreSQL.
                sh '''
                    sed 's/"5432:5432"/"127.0.0.1:15432:5432"/' \
                        docker-compose.yml > docker-compose-ci.yml
                '''

                sh './mvnw clean package'
            }
        }

        stage('Test') {
            steps {
                sh './mvnw test'
            }
            post {
                always {
                    junit 'target/surefire-reports/*.xml'
                }
            }
        }
    }
}
