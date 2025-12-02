pipeline {
    agent any

    environment {
        DEPLOY_DIR = 'C:\\Deploy\\BigBasketSite'
    }

    stages {
        stage('Checkout from GitHub') {
            steps {
                git branch: 'main', url: 'https://github.com/Surya17200/BigBasket-Clone.git'
            }
        }

        stage('Prepare Deploy Folder') {
            steps {
                bat '''
                if exist "C:\\Deploy\\BigBasketSite" (
                  echo Cleaning deploy folder...
                  del /Q "C:\\Deploy\\BigBasketSite\\*" 2>nul
                  for /d %%D in ("C:\\Deploy\\BigBasketSite\\*") do rd /S /Q "%%D"
                ) else (
                  echo Creating deploy folder...
                  mkdir "C:\\Deploy\\BigBasketSite"
                )
                '''
            }
        }

        stage('Deploy Static Files') {
            steps {
                bat '''
                echo Copying files to %DEPLOY_DIR% ...
                xcopy "%WORKSPACE%\\*" "%DEPLOY_DIR%\\" /E /I /Y
                '''
            }
        }
    }

    post {
        success {
            echo "✅ Deployment complete! Open: C:\\Deploy\\BigBasketSite\\index.html"
        }
        failure {
            echo "❌ Deployment failed. Check console output in Jenkins."
        }
    }
}
