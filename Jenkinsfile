node {
    def mavenHome = tool name: 'Maven-3.9.9', type: 'maven'
    
    stage("git clone"){
        git branch: 'main', credentialsId: 'gitcreds', url: 'https://github.com/RaavanGokul/std-web-app.git'
    }
    stage("Maven-sonar Test"){
            sh "${mavenHome}/bin/mvn clean verify sonar:sonar"
    }
    stage("mavenBuild-Nexus"){
        sh "${mavenHome}/bin/mvn clean deploy"
    }
     stage("Sopping Tomcat"){
        sshagent(['Tomcat_server']) {
        sh """
           echo "Stopping the tomcat server"
           ssh -o StrictHostKeyChecking=no ec2-user@172.31.7.190 sudo systemctl stop tomcat
           sleep 10
           """
        }
    }
    stage("Deploy WAR to tomcat"){
        sshagent(['Tomcat_server']) {
        sh "scp -o StrictHostKeyChecking=no target/student-reg-webapp.war ec2-user@172.31.7.190:/opt/tomcat/webapps/student-reg-webapp.war" 
        }
    }
    stage("Startin Tomcat"){
        sshagent(['Tomcat_server']) {
        sh """
            echo "Stopping the tomcat server"
            ssh -o StrictHostKeyChecking=no ec2-user@172.31.7.190 sudo systemctl start tomcat
            sleep 10
           """
        }
    }

post {
        always {
            cleanWs()
        }
        success {
        slackSend (channel: 'lic-appteam', color: "good", message: "Build - SUCCESS : ${env.JOB_NAME} #${env.BUILD_NUMBER} - URL: ${env.BUILD_URL}")
          sendEmail(
           "${env.JOB_NAME} - ${env.BUILD_NUMBER} - Build SUCCESS",
           "Build SUCCESS. Please check the console output at ${env.BUILD_URL}",
           'gokulkrishnan3123@gmail.com' )
        }
        failure {
         slackSend (channel: 'lic-appteam', color: "danger", message: "Build - FAILED : ${env.JOB_NAME} #${env.BUILD_NUMBER} - URL: ${env.BUILD_URL}")    
         sendEmail(
           "${env.JOB_NAME} - ${env.BUILD_NUMBER} - Build FAILED",
           "Build FAILED. Please check the console output at ${env.BUILD_URL}",
           'gokulkrishnan3123@gmail.com' )
        }
    }
}

def sendEmail(String subject, String body, String recipient) {
    emailext(
        subject: subject,
        body: body,
        to: recipient,
        mimeType: 'text/html'
    )
}

