library identifier: 'jenkins-shared-library@main', retriever: modernSCM(
    [$class: 'GitSCMSource',
    remote: 'https://github.com/Ayobami-ANDROID/jenkins-shared-library.git',
    credentialsID: 'github-token'
    ]
)

pipeline {
    agent any
    tools {
        maven 'maven-3.9'
    }
    environment {
        IMAGE_NAME = 'aydev123/demo-app:java-maven-1.0'
    }
    stages {
        stage('build app') {
            steps {
                script {
                    echo 'building the application...'
                    buildjar()
                }
            }
        }
        stage('build image') {
            steps {
                script {
                    echo 'building the docker image...'
                    buildimage(env.IMAGE_NAME)
                    dockerLogin()
                    dockerPush(env.IMAGE_NAME)
                }
            }
        }
        stage('deploy') {
            steps {
                script {
                    echo 'deploying the docker image to EC2'
                    def shellCmd = "bash ./server-cmds.sh ${IMAGE_NAME}"
                    sshagent(['ec2-server-key']) {
                        sh 'scp server-cmds.sh ec2-user@51.21.167.214:/home/ec2-user'
                        sh 'scp docker-compose.yaml ec2-user@51.21.167.214:/home/ec2-user'
                        sh "ssh -o StrictHostKeyChecking=no ec2-user@51.21.167.214 ${shellCmd}"
                    }
                }
            }
        }
    }
}
