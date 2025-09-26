pipeline {
    agent any

    environment {
        MAVEN_OPTS = "-Xmx1024m"
        PATH = "/usr/lib/jvm/java-21-openjdk/bin:/usr/share/maven/bin:${env.PATH}"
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
                archiveArtifacts artifacts: 'target/*.jar', fingerprint: true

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
            echo 'Build failed. Check console output for details.'
        }
    }
}
