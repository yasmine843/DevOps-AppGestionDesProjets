
pipeline {
    agent any

    tools {
        maven 'Maven'
jdk 'JDK-21'
    }

    environment {
        SONAR_PROJECT_KEY = 'DevOps-AppGestionDesProjets'
        SONAR_HOST_URL = 'http://localhost:9000'
    }

    stages {
        stage('Checkout SCM') {
            steps {
                checkout scm
            }
        }

        stage('Git Checkout') {
            steps {
                echo 'Source code checked out from GitHub'
                sh 'git branch --show-current'
            }
        }

        stage('Build Maven') {
            steps {
                dir('backend') {
                    sh 'mvn clean compile'
                }
            }
        }

        stage('Tests') {
            steps {
                dir('backend') {
                    sh 'mvn test'
                }
            }
        }

        stage('SonarQube Analysis') {
            steps {
                dir('backend') {
                    withSonarQubeEnv('SonarQube') {
                        sh '''
                            mvn org.sonarsource.scanner.maven:sonar-maven-plugin:5.0.0.4389:sonar \
                            -Dsonar.projectKey=${SONAR_PROJECT_KEY} \
                            -Dsonar.host.url=${SONAR_HOST_URL}
                        '''
                    }
                }
            }
        }
        stage('Quality Gate') {
            steps {
                timeout(time: 5, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: true
                }
            }
        }

        stage('Package') {
            steps {
                dir('backend') {
                    sh 'mvn package -DskipTests'
                }
            }
        }

        stage('Build Frontend') {
            steps {
                dir('frontend') {
                    sh 'npm install'
                    sh 'npm run build'
                }
            }
        }

        stage('Build Docker Images') {
            steps {
                sh 'docker build -t gestionpro-backend:1.0 ./backend'
                sh 'docker build -t gestionpro-frontend:1.0 ./frontend'
            }
        }
    }

    post {
        success {
            echo 'Pipeline CI terminé avec succès !'
        }
        failure {
            echo 'Pipeline CI échoué. Vérifier les logs.'
        }
    }
}
