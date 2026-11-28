pipeline {
    agent any

    tools {
        maven 'maven-3.9'
    }

    stages {
        stage('init') {
            steps {
                script {
                    echo 'Testing the application....'
                    echo 'Executing pipeline for branch'
                }
            }
        }
        stage('test') {
            steps {
                script {
                    echo 'Testing the application....'
                }
            }
        }
        stage('build') {
            steps {
                script {
                    echo 'Building the application....'
                }
            }
        }
        stage('deploy') {
            steps {
                script {
                    def dockerCmd = 'docker run -p 3080:3080 docker push aydev123/website:1.0'
                    sshagent(['ec2-server-key']) {
                        sh "ssh -o StrictHostKeyChecking=no ec2-user@51.21.167.214 ${dockerCmd}"
                    }
                }
            }
        }
    }
}
