pipeline {
    agent any

    tools {
        // Make sure these names exactly match what you configured in Jenkins Global Tool Configuration
        jdk 'Java 21'       
        maven 'Maven 3.9.9'
    }

    environment {
        MAVEN_OPTS = "-Xmx1024m"
    }

    stages {
        stage('Checkout') {
            steps {
                echo 'Checking out source code...'
                git branch: 'main', url: 'https://github.com/bhargavpr99-sudo/hello.git'
            }
        }

        stage('Build') {
            steps {
                echo 'Building project with Maven...'
                sh 'mvn clean package'
            }
        }

        stage('Run Tests & Generate Coverage') {
            steps {
                echo 'Running tests and generating JaCoCo coverage report...'
                sh 'mvn test'
            }
        }

        stage('Archive Artifacts & Coverage') {
            steps {
                echo 'Archiving artifacts and publishing JaCoCo report...'

                // Archive the built JAR
                archiveArtifacts artifacts: 'target/*.jar', fingerprint: true

                // Publish JaCoCo report as HTML in Jenkins
                publishHTML([
                    reportDir: 'target/site/jacoco',
                    reportFiles: 'index.html',
                    reportName: 'JaCoCo Coverage Report',
                    allowMissing: true,
                    alwaysLinkToLastBuild: true
                ])
            }
        }
    }

    post {
        success {
            echo 'Build completed successfully!'
        }
        failure {
            echo 'Build failed. Check the console output for details.'
        }
    }
}
