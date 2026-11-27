pipeline {
    agent any
    environment {
        IMAGE = 'eyakhemissi/tutorials-backend:1.0.0'
    }
    stages {
        stage('Git') {
            steps { checkout scm }
        }
        stage('Maven Build') {
            steps { sh 'mvn -f spring-boot-server/pom.xml clean package -DskipTests' }
        }
        stage('Building image') {
            steps {
                dir('spring-boot-server') {
                    sh 'docker build -t $IMAGE .'
                }
            }
        }
        stage('Deploy Image') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub',
                                 usernameVariable: 'DH_USER', passwordVariable: 'DH_PWD')]) {
                    sh '''
                        echo "$DH_PWD" | docker login -u "$DH_USER" --password-stdin
                        docker push $IMAGE
                    '''
                }
            }
        }
        stage('Docker Compose') {
            steps { sh 'docker compose up -d' }
        }
    }
}
