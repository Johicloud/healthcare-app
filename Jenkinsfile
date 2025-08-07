pipeline {
    agent any

    tools {
        maven 'Maven3'
        jdk 'Java17'
    }

    environment {
        // Optional: define environment variables if needed
        PROJECT_NAME = 'healthcare-app'
    }

    stages {
        stage('Checkout Code') {
            steps {
                git url: 'https://github.com/Johicloud/healthcare-app.git', branch: 'main'
            }
        }

        stage('Build') {
            steps {
                sh 'mvn clean compile'
            }
        }

        stage('Test') {
            steps {
                sh 'mvn test'
            }
        }

        stage('Package') {
            steps {
                sh 'mvn package'
            }
        }

        stage('Archive Artifacts') {
            steps {
                archiveArtifacts artifacts: 'target/*.jar', fingerprint: true
            }
        }
    }

    post {
        success {
            echo "✅ Build and tests successful!"
        }
        failure {
            echo "❌ Build failed."
        }
    }
}
