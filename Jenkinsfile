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
    
    stages {
        stage('Increment verion'){
            steps{
                script{
                    echo 'incrementing app version...'
                    sh '''
                        mvn -B build-helper:parse-version versions:set \
                            -DnewVersion=\\${parsedVersion.majorVersion}.\\${parsedVersion.minorVersion}.\\${parsedVersion.nextIncrementalVersion} \
                            versions:commit
                    '''
                    def matcher = readFile('pom.xml') =~ '<version>(.+)</version>'
                    def version = matcher[0][1]
                    env.IMAGE_NAME = "$version-$BUILD_NUMBER"
                }
            }
        }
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
                    def ec2Instance = 'ec2-user@51.21.167.214'
                    sshagent(['ec2-server-key']) {
                        sh "scp server-cmds.sh ${ec2Instance}:/home/ec2-user"
                        sh "scp docker-compose.yaml ${ec2Instance}:/home/ec2-user"
                        sh "ssh -o StrictHostKeyChecking=no ${ec2Instance}  ${shellCmd}"
                    }
                }
            }
        }
        stage ('commit version update'){
            steps{
                script{
                    withCredentials([
                        usernamePassword(credentialsId: 'github-token', passwordVariable: 'PASS', usernameVariable: 'USER')
                     ]) {
                        sh "git remote set-url origin https://${USER}:${PASS}@github.com/Ayobami-ANDROID/08-jenkins.git"
                        sh 'git add .'
                        sh 'git commit -m "ci:version bump"'
                        sh 'git push origin HEAD:jenkins-jobs'
                    }
                }
            }
        }
    }
}
