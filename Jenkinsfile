pipeline {
    agent any

    tools {
        jdk 'Java 21'
        maven 'Maven 3.8.7'
    }

    stages {
        stage('Increment Version') {
            steps {
                sh "mvn versions:set -DnewVersion=1.0.${env.BUILD_NUMBER}"
            }
        }

        stage('Build & Deploy') {
            steps {
                configFileProvider([configFile(fileId: 'nexus-settings', variable: 'MAVEN_SETTINGS')]) {
                    sh 'mvn clean deploy -s $MAVEN_SETTINGS -DskipTests'
                }
            }
        }
    }
}
