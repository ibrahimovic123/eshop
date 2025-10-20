pipeline {
  agent any
  stages {
    stage('Build ') {
      steps {
        sh 'dotnet build eShopOnWeb.sln'
      }
    }

    stage('test') {
      steps {
        sh 'dotnet test test/UnitTests'
      }
    }

    stage('publish') {
      steps {
        sh 'dotnet publish eShopOnWeb -o /var/aspnet'
      }
    }

  }
}