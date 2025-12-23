pipeline {
    agent any

    environment {
        // Set your GitHub repository URL and branch
        GIT_REPO = 'git@github.com:yogeshselvarasu/sridhar.git'
        GIT_BRANCH = 'main'  // Branch from which you want to pull the code
        DEPLOY_PATH = 'C:\\inetpub\\wwwroot\\'  // IIS deployment path
    }

    stages {
        stage('Checkout Code') {
            steps {
                // Checkout the code from GitHub using stored credentials
                git credentialsId: 'github-creds', branch: "${GIT_BRANCH}", url: "${GIT_REPO}"
            }
        }

        stage('Deploy to IIS') {
            steps {
                script {
                    echo 'Deploying code to IIS directory...'

                    // Use a Windows batch script to copy files to the IIS directory
                    bat '''
                    echo Copying files to IIS directory...
                    xcopy /E /H /Y /I . "%DEPLOY_PATH%"
                    echo Deployment complete.
                    '''
                }
            }
        }

        stage('Verify Deployment') {
            steps {
                script {
                    // Check if a specific file exists in the deployment directory to verify successful deployment
                    echo 'Verifying deployment on IIS...'

                    def fileExists = bat(script: 'if exist "%DEPLOY_PATH%index.html" (echo exists) else (echo not exists)', returnStdout: true).trim()
                    echo "Deployment status: ${fileExists}"
                }
            }
        }
    }

    post {
        success {
            echo 'Deployment was successful!'
        }
        failure {
            echo 'There was an issue with the deployment.'
        }
    }
}
