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
    environment{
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
                    def dockerCmd = "docker run -d -p 8080:8080 ${env.IMAGE_NAME}"
                    sshagent(['ec2-server-key']){
                        sh "ssh -o StrictHostKeyChecking=no ec2-user@51.21.167.214 ${dockerCmd}"

                    }
                }
            }
        }
       
    }
}
