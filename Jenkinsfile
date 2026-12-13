pipeline {                                    // Defines the start of the Jenkins pipeline

    agent any                                 // Run the pipeline on any available agent

    environment {                             // Environment variables for the pipeline
        PATH = "/opt/maven/bin:$PATH"         // Add Maven bin directory to the system PATH
    }

    stages {                                  // Start of stages block

        stage('build') {                      // Build stage
            steps {
                sh 'mvn clean deploy'         // Clean, build, and deploy the Maven project
            }
        }

        stage('SonarQube Analysis') {         // SonarQube analysis stage

            environment {
                scannerHome = tool 'SonarQube Scanner'
                                               // go to nanage jenkins tools and Use SonarQubeJenkins configured SonarScanner tool name
            }

            steps {
                withSonarQubeEnv('SonarQube') {
                                               // go to nanage jenkins system and Use SonarQube server configuration from Jenkins

                    sh "${scannerHome}/bin/sonar-scanner"
                                               // Execute SonarScanner
                }
            }
        }
    }
}
