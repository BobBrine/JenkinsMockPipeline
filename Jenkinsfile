pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                echo 'Task: Build the code'
                echo 'Tool: Maven'
            }
        }

        stage('Unit and Integration Tests') {
            steps {
                echo 'Task: Run unit tests and integration tests'
                echo 'Tool: JUnit and Selenium'
            }
        }

        stage('Code Analysis') {
            steps {
                echo 'Task: Check code quality'
                echo 'Tool: SonarQube or SonarCloud'
            }
        }

        stage('Security Scan') {
            steps {
                echo 'Task: Find security problems'
                echo 'Tool: OWASP Dependency-Check or npm audit'
            }
        }

        stage('Deploy to Staging') {
            steps {
                echo 'Task: Deploy app to staging server'
                echo 'Tool: AWS EC2'
            }
        }

        stage('Integration Tests on Staging') {
            steps {
                echo 'Task: Test app on staging'
                echo 'Tool: Postman or Selenium'
            }
        }

        stage('Deploy to Production') {
            steps {
                echo 'Task: Deploy app to production server'
                echo 'Tool: AWS EC2'
            }
        }
    }
}