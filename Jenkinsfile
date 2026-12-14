pipeline {                                               // Start of the Jenkins Pipeline

    agent any                                            // Run on any available Jenkins agent

    environment {                                        // Global environment variables
        PATH = "/opt/maven/bin:$PATH"                    // Add Maven path to system PATH
    }

    stages {                                             // Start of stages block

        stage('build') {                                 // Build stage

            steps {                                      // Steps executed during build

                echo "----------- build started -----------"
                                                        // Display build start message
                sh 'mvn clean install -Dmaven.test.skip=true'
                                                        // Clean previous build
                                                        // Build the project
                                                        // Deploy artifact
                                                        // Skip test execution

                echo "----------- build completed -----------"
                                                        // Display build completion message
            }
        }

        stage('test') {                                  // Test stage

            steps {                                      // Steps executed during testing

                echo "----------- unit test started -----------"
                                                        // Display test start message

                sh 'mvn surefire-report:report'
                                                        // Generate Maven Surefire test report

                echo "----------- unit test completed -----------"
                                                        // Display test completion message
            }
        }

        stage('SonarQube analysis') {                    // SonarQube Analysis stage

            environment {                                // Stage-specific environment

                scannerHome = tool 'SonarQube Scanner'
                                                        // Fetch SonarScanner tool configured in Jenkins
            }

            steps {

                withSonarQubeEnv('SonarQube') {
                                                        // Use configured SonarQube server

                    sh "${scannerHome}/bin/sonar-scanner"
                                                        // Run SonarScanner analysis
                }
            }
        }
    }
}

