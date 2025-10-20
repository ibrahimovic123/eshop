pipeline {
  agent any
  stages {
    stage('Build') {
      steps {
        sh 'dotnet build eShopOnWeb.sln '
      }
    }

    stage('Unit') {
      parallel {
        stage('Test') {
          steps {
            sh 'dotnet test tests\\UnitTests'
          }
        }

        stage('Integration') {
          steps {
            sh 'dotnet test tests\\IntegrationTests'
          }
        }

        stage('Functional') {
          steps {
            sh 'dotnet test tests\\FunctionalTests'
          }
        }

      }
    }

    stage('Deploy') {
      steps {
        sh 'dotnet publish eShopOnWeb.sln -o /var/aspnet'
      }
    }

  }
}