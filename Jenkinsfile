pipeline {
    agent any

    tools {
       
        jdk 'Java 21'
        maven 'Maven 3.8.7'
    }

    stages {
        stage('Build') {
            steps {
                
                sh 'mvn clean package -DskipTests'
            }
        }

        stage('Deploy to Nexus') {
            steps {
                
                configFileProvider([configFile(fileId: 'nexus-settings', variable: 'MAVEN_SETTINGS')]) {
                    
                    sh 'mvn deploy -s $MAVEN_SETTINGS -DskipTests'
                }
            }
        }
    }

    post {
        success {
            echo "Artifact successfully deployed to Nexus!"
        }
        failure {
            echo "Build failed. Check the Console Output for 401 (Auth) or 404 (Path) errors."
        }
    }
}
