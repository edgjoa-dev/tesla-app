pipeline {
agent any

environment {
    CI = 'true'
}

stages {
    stage('Checkout') {
    steps { checkout scm }
    }

    stage('Instalar dependencias') {
    steps { sh 'npm i' }
    }

    stage('Lint') {
    steps { sh 'npm run lint' }
    }

    // stage('Tests + cobertura') {
    // steps { sh 'npx jest --coverage --ci' }
    // }

    // stage('Análisis SonarQube') {
    // steps {
    //     withSonarQubeEnv('sonarqube') {
    //     withCredentials([string(credentialsId:    'sonar-token', variable: 'SONAR_TOKEN')]) {
    //         sh 'npx --yes @sonar/scan -Dsonar.  token=$SONAR_TOKEN'
    //     }
    //     }
    // }
    // }

    stage('Quality Gate') {
    steps {
        timeout(time: 5, unit: 'MINUTES') {
        waitForQualityGate abortPipeline: true
        }
    }
    }

    stage('Build') {
    steps { sh 'npm run build' }
    }
}
}